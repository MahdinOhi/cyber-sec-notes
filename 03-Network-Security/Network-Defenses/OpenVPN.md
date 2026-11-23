---
title: OpenVPN
aliases:
  - OpenVPN VPN
  - OpenVPN TLS auth
  - tun and tap
tags:
  - network-security
  - vpn
  - openvpn
  - tls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# OpenVPN

> [!info]+ Key idea
>
> OpenVPN is an open-source VPN that uses Transport Layer Security ([[TLS]]) to authenticate peers and protect traffic. It can operate over UDP or TCP, supports both routed (tun) and bridged (tap) interfaces, and is widely used for remote access because it works through most firewalls and proxies.

> [!important]+ Where this note sits
>
> [[VPN-Technologies]] compares VPN options, [[IPsec]] is the network-layer alternative, and [[WireGuard]] is the modern minimalist alternative. [[Network-TLS-Deployment]] covers TLS configuration and [[Network-Encryption]] covers the primitives. This note covers OpenVPN architecture, TLS authentication, tun/tap, configuration, and verification.

---

## 1. Architecture

OpenVPN has two main parts:

- The server (daemon) listens for client connections, authenticates them, and manages the virtual network interface.
- The client connects to the server, authenticates, and establishes the encrypted tunnel.

It uses SSL/TLS for the control channel: mutual certificate authentication and key exchange establish a secure channel, and a symmetric cipher protects the data channel. The TLS protocol itself is in [[TLS]] and is not repeated here.

A distinctive feature is that OpenVPN runs entirely in user space using the TUN/TAP virtual network interfaces provided by the operating system. This makes it portable across Linux, Windows, and macOS.

---

## 2. tun versus tap

The type of virtual interface determines what the tunnel carries.

| Interface | OSI layer | Carries | Use |
|---|---|---|---|
| tun | Layer 3 (network) | IP packets | Routing; most deployments |
| tap | Layer 2 (data link) | Ethernet frames | Bridging; needed for some legacy protocols |

A tun interface creates a point-to-point IP link: the VPN assigns IP addresses and routes networks through it. It is efficient and is the default choice.

A tap interface is a virtual Ethernet adapter. It carries complete Ethernet frames, including Media Access Control (MAC) addresses, so hosts on both sides appear to be on the same broadcast domain. This is needed for protocols that rely on layer 2 broadcasts, such as some discovery protocols, but it is less efficient and can carry broadcast noise.

> [!tip]+ Choose tun unless you need tap
>
> Most modern use cases only need IP routing. tun is simpler, more efficient, and avoids layer 2 complications. Use tap only when an application genuinely requires Ethernet-level bridging.

---

## 3. TLS Authentication and the Control Channel

OpenVPN normally uses mutual TLS authentication: the server presents a certificate that clients validate, and clients present certificates that the server validates. This proves the identity of both sides.

A common hardening addition is `tls-auth` (or its successor `tls-crypt`), which adds an extra HMAC (keyed hash) to every TLS handshake packet using a shared secret known as the TLS-auth key.

Purpose:

- It acts as a second factor: an attacker needs both a valid certificate and the TLS-auth key.
- It protects against unauthenticated attackers reaching the TLS stack, reducing exposure to TLS implementation vulnerabilities and denial-of-service attempts.
- It can drop packets from unauthorized sources before expensive TLS processing.

Generate a TLS-auth key:

```bash
openvpn --genkey secret /lab/keys/ta.key
```

Explanation: `openvpn --genkey secret` generates a random shared key file used by `tls-auth` or `tls-crypt`. Protect it like a private key and distribute it securely to clients. The file contains key material and must never be published.

In the server configuration:

```text
tls-auth /lab/keys/ta.key 0
```

The `0` indicates the server side; clients use `1`. In newer configurations `tls-crypt /lab/keys/tc.key` is preferred because it also encrypts the control channel, hiding TLS handshake metadata.

> [!warning+] tls-auth direction matters
>
> Using the wrong direction value (`0` on a client or `1` on the server) causes handshake failures that can be confusing to diagnose. Check it first when a connection fails.

---

## 4. Certificates and a Lab PKI

OpenVPN deployments use a public key infrastructure (PKI): a certificate authority (CA) issues certificates for the server and each client. The easy-rsa tool is commonly used to build a lab PKI.

Typical certificate roles:

- CA certificate and key. The root of trust; signs all other certificates. Protect the CA key extremely carefully, ideally keep it offline.
- Server certificate and key. Presented by the server; must have appropriate extended key usage for TLS server authentication.
- Client certificate and key. One per client; identifies that client.

Server configuration excerpt:

```text
port 1194
proto udp
dev tun

ca /lab/pki/ca.crt
cert /lab/pki/server.crt
key /lab/pki/server.key
dh /lab/pki/dh.pem
tls-auth /lab/keys/ta.key 0

server 10.8.0.0 255.255.255.0
ifconfig-pool-persist /lab/ipp.txt
push "route 10.0.0.0 255.255.255.0"
keepalive 10 120
cipher AES-256-GCM
auth SHA256
user nobody
group nogroup
persist-key
persist-tun
status /var/log/openvpn/status.log
verb 3
```

Explanation of key directives:

- `port 1194` and `proto udp` — the conventional OpenVPN port and transport. UDP is preferred; TCP is an option when firewalls block UDP but can suffer from TCP-over-TCP performance problems.
- `dev tun` — use a routed layer-3 tunnel.
- `ca`, `cert`, `key` — the CA certificate, server certificate, and server private key.
- `dh` — Diffie-Hellman parameters for the key exchange. With modern TLS using elliptic curves this may be unnecessary, but many configurations still include it.
- `tls-auth` — the extra HMAC key described above.
- `server 10.8.0.0 255.255.255.0` — assigns addresses to clients from this network.
- `push "route 10.0.0.0 255.255.255.0"` — tells clients to route the lab server network through the tunnel.
- `keepalive 10 120` — sends pings every 10 seconds and assumes the peer is down after 120 seconds.
- `cipher AES-256-GCM` — an AEAD data-channel cipher.
- `auth SHA256` — the HMAC algorithm for the control channel.
- `user nobody` and `group nogroup` — drop privileges after startup, reducing the impact of a compromise.
- `persist-key` and `persist-tun` — avoid re-reading keys and re-creating the interface on restart.
- `status` — writes a status file useful for monitoring.
- `verb 3` — a moderate logging level.

Client configuration excerpt:

```text
client
dev tun
proto udp
remote 192.168.56.10 1194
resolv-retry infinite
nobind

ca /lab/pki/ca.crt
cert /lab/pki/client1.crt
key /lab/pki/client1.key
tls-auth /lab/keys/ta.key 1

cipher AES-256-GCM
auth SHA256
remote-cert-tls server
verb 3
```

Explanation: `client` marks this as a client configuration; `remote` gives the server address and port; `remote-cert-tls server` checks that the server certificate has server extended key usage, preventing a client certificate from being used as a server (a useful validation check). The `tls-auth ... 1` direction complements the server's `0`.

---

## 5. Starting and Verifying

On the server:

```bash
sudo openvpn --config /etc/openvpn/server/lab.conf
```

Purpose: start the OpenVPN daemon with the given configuration. It normally runs in the foreground unless configured as a service. Run as root because it creates network interfaces and reads privileged keys; it drops privileges via `user`/`group` after startup. Expected output includes TLS handshake messages and a line noting that the server is up and the tun interface is opened.

On the client:

```bash
sudo openvpn --config /lab/client1.ovpn
```

Expected output includes a successful TLS handshake, a line stating that the TLS state is `ESTABLISHED`, and assignment of a virtual address such as `10.8.0.2`.

Verify the interface and route:

```bash
ip addr show dev tun0
ping -I tun0 10.8.0.1
```

Explanation: `ip addr show dev tun0` displays the assigned tunnel address; `ping -I tun0 10.8.0.1` tests connectivity to the server's tunnel endpoint through the tunnel. Use the interface name present on your system.

Status logging:

```bash
cat /var/log/openvpn/status.log
```

Shows connected clients, their virtual addresses, and bytes transferred.

> [!warning+] Access-affecting command
>
> Starting OpenVPN changes interfaces and routes. Use lab ranges such as `10.8.0.0/24` and `192.168.56.0/24`. Stop with Ctrl+C or `sudo systemctl stop openvpn@lab`. Keep out-of-band access if the tunnel carries your management traffic.

---

## 6. Common Errors

| Error | Consequence | Fix |
|---|---|---|
| Wrong tls-auth direction | Handshake fails | Server 0, client 1 |
| Client certificate without proper usage | Server rejects client | Issue with client extended key usage |
| Missing `remote-cert-tls server` | Client may accept wrong certificate | Add the directive |
| Firewall blocks UDP 1194 | No connection | Permit the port |
| `proto tcp` with high latency | Poor throughput | Prefer UDP |
| Using tap when tun suffices | Broadcast noise, lower performance | Use tun |
| CA key exposed | Attacker can issue certificates | Protect CA offline; rotate PKI |

---

## 7. Security Considerations

- Protect private keys and the CA key. Anyone with the CA key can issue a certificate and impersonate any client.
- Validate certificates properly. Check chains, names, and extended key usage; do not disable verification.
- Keep OpenVPN and its TLS library patched, since it is internet-facing.
- Use AEAD ciphers and strong authentication settings.
- Apply least privilege: `user`/`group` dropping, restricted configuration file permissions, and minimal pushed routes.
- Log and monitor. Authentication failures and unusual client addresses are useful detection signals ([[Network-Security-Monitoring]]).

> [!note]+ Comparison with WireGuard
>
> OpenVPN is mature, flexible, and works well through restrictive networks, but its configuration has many options and it runs in user space. WireGuard ([[WireGuard]]) is smaller and faster but less flexible about authentication models. The choice depends on the environment and the team's operational comfort.

---

## References

- OpenVPN Inc. *OpenVPN Community Documentation and Manual*. OpenVPN, current. https://openvpn.net/community-resources/. Accessed 2026-11-23.
- OpenVPN Project. *openvpn(8) manual page*. OpenVPN, current. https://community.openvpn.net/openvpn/wiki/Openvpn24ManPage. Accessed 2026-11-23.
- Rescorla, E. *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
- Donenfeld, J. A. *WireGuard: Next Generation Kernel Network Tunnel*. NDSS Symposium, 2017. https://www.wireguard.com/papers/wireguard.pdf. Accessed 2026-11-23.
- OpenVPN Inc. *easy-rsa Documentation*. OpenVPN, current. https://github.com/OpenVPN/easy-rsa. Accessed 2026-11-23.
