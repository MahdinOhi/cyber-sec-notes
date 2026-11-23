---
title: RADIUS Configuration
aliases:
  - FreeRADIUS for Wi-Fi
  - RADIUS Server Setup
  - AAA Server Configuration
tags:
  - wireless-security
  - defense
  - radius
  - freeradius
  - aaa
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# RADIUS Configuration

> [!info]+ Key idea
>
> The RADIUS server is the brain of enterprise Wi-Fi: it validates credentials, decides policy, returns VLAN assignments, and records accounting. A working configuration defines trusted clients (the APs), an authentication method, an identity source, and explicit attributes that tell the AP what access to grant.

> [!warning]+ Authorized use only
>
> Configure and test RADIUS only on servers and APs you own, in an isolated lab using `10.0.0.0/24` or `192.168.56.0/24`. Use the dummy credentials shown here and never point a lab server at a production identity source.

## What RADIUS does in the Wi-Fi architecture

[[RADIUS]] explains the protocol and packet structure; [[Enterprise-Wi-Fi-Security]] shows where it sits. This note covers the server configuration. RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol defined in RFC 2865 and extended for [[EAP]] in RFC 3579. In Wi-Fi, the AP is the RADIUS client and the server is the authentication server.

Three functions, often called AAA, are involved:

- Authentication: is this user or device who it claims to be?
- Authorisation: what network access should be granted? This is expressed as attributes such as a VLAN number or an access-control list.
- Accounting: record session start, end, and usage for audit and billing (RFC 2866).

The AP sends an Access-Request containing EAP messages relayed from the client. The server replies with Access-Accept (with attributes), Access-Reject, or Access-Challenge (for multi-round EAP methods). Authentication traffic normally uses UDP port 1812 and accounting UDP port 1813.

> [!important]+ RADIUS is not encrypted end to end
>
> Classic RADIUS obfuscates only the password attribute with a shared secret and MD5; the rest of the packet is readable. Protect the management network, use a strong random shared secret per client (AP), and use RadSec (RADIUS over TLS, RFC 6614) where both ends support it. Never send RADIUS across an untrusted network in the clear.

## Lab architecture and prerequisites

Assume Ubuntu 24.04, FreeRADIUS 3.x, a lab AP at `10.0.0.2`, an AP management network of `10.0.0.0/24`, and a test user `labuser`. The AP uses [[hostapd]] as authenticator ([[802.1X-Deployment]]).

Install the packages:

```bash
sudo apt update
sudo apt install freeradius freeradius-utils
```

The main configuration lives in `/etc/freeradius/3.0/`:

| File | Purpose |
|---|---|
| `clients.conf` | Defines RADIUS clients (APs) and their shared secrets |
| `users` | Local user definitions and reply attributes |
| `sites-enabled/default` | Virtual server defining authentication and accounting sections |
| `mods-enabled/eap` | EAP method configuration (certificates, allowed methods) |
| `mods-enabled/sql` | Optional SQL backend for users and accounting |
| `radiusd.conf` | Global settings such as listen addresses and logging |

Back up the directory before editing:

```bash
sudo cp -a /etc/freeradius/3.0 /etc/freeradius/3.0.backup
```

## Step 1: define the AP as a RADIUS client

Edit `/etc/freeradius/3.0/clients.conf`:

```ini
# /etc/freeradius/3.0/clients.conf - lab AP client definition
client lab_ap_01 {
    ipaddr          = 10.0.0.2
    secret          = Lab-Only-Password-123
    shortname       = lab-ap-01
    nastype         = other
}
```

Explanation:

- `client lab_ap_01` names the client block. Each AP should have its own entry and its own secret so one compromised AP does not expose others.
- `ipaddr` is the source IP the AP uses for RADIUS. On a multi-SSID AP this is usually a management interface address. Confirm it with a packet capture or the AP's status page.
- `secret` is the shared secret. Use a long random value in production; the displayed value is a lab-only dummy. It must match the AP configuration exactly.
- `shortname` is a friendly label that appears in logs.
- `nastype` identifies the device type; `other` is fine for a generic AP.

If the AP uses IPv6, use `ipv6addr = ...` instead. If RADIUS arrives from a subnet rather than a fixed IP, a `client` block can specify a network with a mask, but a fixed address is safer.

## Step 2: define users and policy

For a simple lab, local users in the `users` file are enough. In production, use LDAP or SQL; see the identity-source discussion below.

```ini
# /etc/freeradius/3.0/users - lab users
labuser Cleartext-Password := "Lab-Only-Password-123"
        Tunnel-Type = VLAN,
        Tunnel-Medium-Type = IEEE-802,
        Tunnel-Private-Group-ID = "10"

guestuser Cleartext-Password := "Lab-Only-Password-123"
        Tunnel-Type = VLAN,
        Tunnel-Medium-Type = IEEE-802,
        Tunnel-Private-Group-ID = "20"
```

Explanation of the attributes returned on success:

- `Cleartext-Password` is the check attribute used by simple methods such as PAP or by the inner method of PEAP. For EAP-TLS you do not need a password entry; the certificate is validated instead.
- `Tunnel-Type = VLAN` tells the AP that a tunnel attribute carries a VLAN assignment (RFC 2868).
- `Tunnel-Medium-Type = IEEE-802` specifies the medium as 802.x.
- `Tunnel-Private-Group-ID = "10"` is the VLAN ID as a string. The AP places the client into VLAN 10. The second user is assigned VLAN 20 (guest). This is the dynamic VLAN assignment described in [[Wireless-Network-Segmentation]].

> [!note]+ Attribute names vary slightly by vendor
>
> Some APs expect `Airespace-Interface-Name` (Cisco) or `Tunnel-Type` plus `Filter-Id` rather than the generic RFC attributes. Check the AP documentation. If the client authenticates but lands in the wrong VLAN, the RADIUS log will show an Accept with attributes, and the problem is almost always a vendor-specific attribute mismatch.

## Step 3: configure EAP

Edit `/etc/freeradius/3.0/mods-enabled/eap`. The file is long; the essential parts for a lab PEAP/MSCHAPv2 setup are:

```ini
# /etc/freeradius/3.0/mods-enabled/eap - key sections (abbreviated)
eap {
    default_eap_type = peap
    timer_expire     = 60
    ignore_unknown_eap_types = no

    tls-config tls-common {
        private_key_file = /etc/ssl/private/radius-server.key
        certificate_file = /etc/ssl/certs/radius-server.pem
        ca_file = /etc/ssl/certs/lab-ca.pem
        dh_file = /etc/freeradius/3.0/certs/dh
        cipher_list = "HIGH:!aNULL:!MD5"
        min_tls_version = "1.2"
    }

    peap {
        tls = tls-common
        default_eap_type = mschapv2
    }

    tls {
        tls = tls-common
    }
}
```

Explanation:

- `default_eap_type = peap` selects PEAP as the default outer method. PEAP creates a TLS tunnel; an inner method validates the credentials. For stronger security use `default_eap_type = tls` (EAP-TLS) with client certificates; see [[Strong-Wireless-Authentication]].
- `tls-config tls-common` holds the server certificate, private key, CA certificate, and DH parameters. The server certificate must be trusted by clients and its name must match what they expect. This is the setting that prevents [[Evil-Twin-Attacks|evil twin]] credential harvesting when clients validate correctly.
- `cipher_list` and `min_tls_version` set a cryptographic floor.
- The `peap` block selects `mschapv2` as the inner method. For lab users defined with `Cleartext-Password`, this works.

Generate a lab CA and server certificate with OpenSSL if you do not have a lab PKI (document the commands and store keys securely). In production, use your organisation's CA and a certificate with the correct subject alternative name.

## Step 4: listening, firewall, and service

Confirm the virtual server listens on the right addresses in `sites-enabled/default`, then allow the RADIUS ports through the host firewall only from the management network:

```bash
# Allow RADIUS from the AP management subnet only (nftables example)
sudo nft add table inet radius_lab
sudo nft add chain inet radius_lab input '{ type filter hook input priority 0 ; }'
sudo nft add rule inet radius_lab input ip saddr 10.0.0.0/24 udp dport 1812 accept
sudo nft add rule inet radius_lab input ip saddr 10.0.0.0/24 udp dport 1813 accept

# Restart the server
sudo systemctl restart freeradius
sudo systemctl status freeradius
```

Rollback for the firewall rules:

```bash
sudo nft delete table inet radius_lab
sudo systemctl restart freeradius
```

> [!warning]+ Access-affecting change
>
> Restricting RADIUS to the management subnet can lock out APs whose source address is different from what you expect. Confirm the AP's source IP first with `tcpdump -i any udp port 1812` during a test association, and keep the `nft` table name handy for the rollback command above.

## Step 5: testing and interpreting output

FreeRADIUS has a debug mode that prints the full decision process:

```bash
# Stop the service and run in foreground debug mode
sudo systemctl stop freeradius
sudo freeradius -X
```

For a quick PAP-style test of local users:

```bash
# Test a local user from the server itself
echo "User-Name = labuser, User-Password = Lab-Only-Password-123" | \
  sudo radclient -x 127.0.0.1 auth testing123
```

Illustrative output:

```text
# Example output (illustrative), FreeRADIUS 3.x radclient
Received Access-Accept Id 123 from 127.0.0.1:1812 to 0.0.0.0:0 length 38
        Tunnel-Type = VLAN
        Tunnel-Medium-Type = IEEE-802
        Tunnel-Private-Group-ID = "10"
```

`Access-Accept` with the three tunnel attributes confirms both authentication and authorisation. `Access-Reject` means the credentials did not match; `no reply from server` means a network, firewall, or shared-secret problem.

For full EAP testing without a real client, use `eapol_test` (part of the `wpa_supplicant` test utilities):

```bash
# eapol_test configuration snippet saved as /tmp/eapol-test.conf
cat > /tmp/eapol-test.conf <<'EOF'
network={
    key_mgmt=IEEE8021X
    eap=PEAP
    identity="labuser"
    password="Lab-Only-Password-123"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    phase2="auth=MSCHAPV2"
}
EOF

eapol_test -c /tmp/eapol-test.conf -a 10.0.0.10 -s Lab-Only-Password-123 -r 1
```

`-a` is the RADIUS server address, `-s` is the shared secret, and `-r 1` sets retries. A result of `SUCCESS` confirms the EAP exchange end to end. Common failures: `FAILURE` with TLS errors (certificate problem), or no response (secret or firewall problem).

## Accounting and monitoring

Enable the `detail` module in the accounting section of `sites-enabled/default` to write session records to disk, or configure SQL. Each accounting record contains user name, session time, AP identifier, and assigned VLAN. These records support:

- [[Wireless-Monitoring]] dashboards of active users and bandwidth.
- Security investigations: which identity was on which AP at a given time.
- Capacity planning and billing.

Protect accounting logs as sensitive data and apply a retention policy. Feed failures into alerting; repeated Access-Reject events for one identity may indicate password guessing, and rejects across many identities may indicate a misconfigured supplicant or an attack.

## Identity sources and scaling

For production, replace the local `users` file with:

- LDAP or Active Directory via the `ldap` module, so existing accounts and groups drive Wi-Fi access.
- SQL via the `sql` module, for dynamic VLANs based on a database and for scalable accounting.
- A PKI with EAP-TLS, where certificate validation replaces passwords entirely.

Use groups to map policy: for example, members of `staff` receive VLAN 10, members of `guests` receive VLAN 20. Deploy at least two RADIUS servers and configure both on the APs, as discussed in [[Enterprise-Wi-Fi-Security]].

## Common errors and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| AP shows `RADIUS: no response` | Wrong secret, firewall, or wrong IP | `tcpdump udp port 1812`, verify `clients.conf` |
| Access-Reject for valid user | Wrong password or user not defined | `freeradius -X` shows the check item that failed |
| Client joins but no network | VLAN does not exist on AP/trunk | `bridge vlan show`, AP logs |
| TLS validation failure on client | Wrong CA or server name | Client debug log; check `ca_file` and certificate SAN |
| Accounting records missing | Accounting section disabled or port 1813 blocked | Virtual server config, firewall |

## Summary

A correct RADIUS configuration defines trusted AP clients with unique secrets, an authentication method with a trusted server certificate, explicit authorisation attributes such as VLAN assignment, and accounting. Test with `freeradius -X`, `radclient`, and `eapol_test`, and interpret Access-Accept, Access-Reject, and the returned attributes. Protect the AP-to-server path, plan for redundancy, and integrate logs with monitoring.

## References

- [RFC 2865: Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865) — IETF, 2000. Accessed 2026-11-23.
- [RFC 3579: RADIUS Support for Extensible Authentication Protocol (EAP)](https://www.rfc-editor.org/rfc/rfc3579) — IETF, 2003. Accessed 2026-11-23.
- [RFC 2866: RADIUS Accounting](https://www.rfc-editor.org/rfc/rfc2866) — IETF, 2000. Accessed 2026-11-23.
- [RFC 2868: RADIUS Attributes for Tunnel Protocol Support](https://www.rfc-editor.org/rfc/rfc2868) — IETF, 2000. Accessed 2026-11-23.
- [FreeRADIUS documentation](https://freeradius.org/documentation/) — FreeRADIUS Project, current. Accessed 2026-11-23.
- [RFC 6614: Transport Layer Security (TLS) Encryption for RADIUS](https://www.rfc-editor.org/rfc/rfc6614) — IETF, 2012. Accessed 2026-11-23.
