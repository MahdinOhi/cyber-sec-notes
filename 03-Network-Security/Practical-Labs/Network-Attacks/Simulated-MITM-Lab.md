---
title: Simulated Man-in-the-Middle Lab
aliases:
  - MITM Simulation Lab
  - On-Path Interception Exercise
tags:
  - network-security
  - network-attacks
  - mitm
  - tls
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Simulated Man-in-the-Middle Lab

> [!info]+ Key idea
>
> A man-in-the-middle (MITM) attack places the attacker in the path between two communicating hosts so traffic can be read or changed. In this lab you simulate that position by configuring a lab VM as the victim's gateway and running a local intercepting proxy. You observe what an on-path attacker can and cannot see, then detect the interception through TLS certificate warnings and mitigate it with validation, HSTS, and segmentation.

## Title

Simulated MITM with lab tools: redirecting a victim through an intercepting proxy, observing plaintext and TLS, then detecting and mitigating the interception.

## Objective

By the end of this lab you will be able to:

1. Explain what "on-path" means and how an attacker reaches that position (for example after ARP or DHCP spoofing).
2. Configure a lab VM as a simulated on-path proxy using `mitmproxy` in transparent mode.
3. Observe an HTTP request passing through the proxy and a TLS connection failing certificate validation.
4. Detect the interception from certificate details, connection logs, and gateway changes.
5. Mitigate it with certificate validation, HSTS, DNSSEC/DAI where relevant, and network segmentation.

The theory behind this exercise is in [[Man-in-the-Middle-Attacks]], [[TLS]], and [[ARP-Spoofing]].

## Difficulty

Intermediate. You need Linux command-line skills, basic TLS concepts, and the ability to read a proxy log. The simulation itself involves no attack packet injection.

## Learning Outcomes

After this lab you can describe the difference between passive sniffing and active on-path interception, explain why TLS blocks a naive interception, interpret a certificate warning, list three independent detections for an on-path attacker, and explain why defence in depth (segmentation plus authenticated encryption) is stronger than any single control.

## Prerequisites

- [[TCP]], [[TLS]], and [[ARP]] from `01-Networking-Fundamentals/`.
- [[ARP-Spoofing-Lab]] and [[Rogue-DHCP-Lab]] for how an attacker might first gain the on-path position.
- Basic Linux networking: `ip route`, `sysctl`, and command-line package installation.
- Familiarity with `curl` and its TLS options.

## Required Tools

- Three Ubuntu 24.04 LTS VMs on one host-only network: `victim-vm` (`192.168.56.20`), `proxy-vm` (`192.168.56.10`), and `server-vm` (`192.168.56.80`).
- `mitmproxy` (`sudo apt install mitmproxy` or pip inside a virtual environment) on the proxy VM.
- `nftables` or `iptables` on the proxy for transparent redirection, `curl`, and `tcpdump`/Wireshark.
- Optional: a local web server such as `python3 -m http.server` on the server VM.
- Dummy credentials `labuser` / `Lab-Only-Password-123` on all VMs.

## Lab Environment

> [!warning]+ Isolation is mandatory
>
> Use only a host-only virtual network. Take snapshots (`mitm-lab-clean`) before starting. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never intercept real user traffic, never install the proxy's certificate authority on a machine you use for real work, never target a public IP or third-party system, and never collect real credentials. The TLS names and pages used here are fictional lab services. This lab simulates the on-path position by configuration; it does not inject spoofing packets.

The victim's default gateway is set statically to the proxy VM, which simulates the outcome of the spoofing attacks in the earlier labs. The proxy forwards traffic to the real server so the victim still works, exactly as a real MITM would while remaining invisible at Layer 3.

## Network Topology

```mermaid
flowchart LR
    V["Victim 192.168.56.20"] -->|"default gateway = .10"| P["Proxy VM 192.168.56.10<br/>mitmproxy transparent mode"]
    P -->|"forwarded request"| S["Lab server 192.168.56.80"]
    S -->|"response"| P
    P -->|"relayed response"| V
    Note["Layer 3 addresses are unchanged,<br/>the proxy simply sits in the path"]
```

The important point in the diagram is that the victim still believes it is talking directly to `192.168.56.80`. Only its gateway setting has changed, which is why checking the routing table is a useful detection step.

## IP Addressing Plan

| Role | Hostname | IP address | Function | Note |
|---|---|---|---|---|
| Victim | `victim-vm` | `192.168.56.20` | Generates requests | Gateway set to `.10` |
| On-path proxy | `proxy-vm` | `192.168.56.10` | Intercepts and relays | Runs `mitmdump` |
| Lab server | `server-vm` | `192.168.56.80` | Serves HTTP and HTTPS | Local test content only |
| Subnet | — | `192.168.56.0/24` | Host-only network | No path to the internet |

All addresses are private lab addresses; the "server" is a VM you control, not an external website.

## Safety Requirements

- Keep all traffic inside `192.168.56.0/24`; do not give the proxy a route to the internet.
- Snapshot all VMs before starting and restore them at the end.
- Do not install `mitmproxy`'s generated CA certificate on any host used for real browsing. In this lab you deliberately leave it uninstalled so you can observe the validation failure.
- Do not capture real credentials; use only `labuser` / `Lab-Only-Password-123` and fictional test pages.
- Do not run a continuous ARP poisoning loop or any flooding tool; the on-path position is simulated by configuration only.
- Never reuse this setup against a network or users you do not own.

## Initial Configuration

On `server-vm`, start a simple HTTP service with a dummy page:

```bash
# Purpose: serve a fictional lab page for the interception demo.
mkdir -p ~/mitm-site
echo "<html><body><h1>Lab-only test page</h1></body></html>" > ~/mitm-site/index.html
cd ~/mitm-site
python3 -m http.server 80 --bind 192.168.56.80
```

`python3 -m http.server` starts a basic web server; `--bind` restricts it to the lab address. Expected output: `Serving HTTP on 192.168.56.80 port 80`. Requires no root because 80 is above 1024 on many distributions, but if you get `Permission denied`, use port 8080 and adjust the URLs.

On `proxy-vm`, install and start mitmproxy in transparent mode:

```bash
# Purpose: install the intercepting proxy and prepare its certificate store.
sudo apt install -y mitmproxy
mkdir -p ~/mitm-certs
mitmdump --mode transparent --listen-port 8080 --set confdir=~/mitm-certs
```

`mitmdump` is the non-interactive form of mitmproxy; `--mode transparent` tells it to accept connections redirected by the firewall, and `--set confdir` keeps generated certificates in the lab folder. On first run it generates its own CA certificate in `~/mitm-certs`, which is the certificate the victim will correctly reject. Expected output includes `Proxy server listening at ... 8080`.

Configure transparent redirection so traffic to port 80 arriving at the proxy is handed to `mitmdump`:

```bash
# Purpose: redirect intercepted HTTP traffic to the local proxy.
sudo sysctl -w net.ipv4.ip_forward=1
sudo nft add table inet mitm
sudo nft add chain inet mitm prerouting '{ type nat hook prerouting priority -100; }'
sudo nft add rule inet mitm prerouting tcp dport 80 redirect :8080
```

`ip_forward` lets the VM relay traffic. The nftables `prerouting` NAT hook with `redirect :8080` sends destination port 80 traffic to the local proxy process. Requires root. Expected verification: `sudo nft list table inet mitm` shows the rule; an error about "table exists" means you should delete the table first with `sudo nft delete table inet mitm`.

On `victim-vm`, simulate the compromised gateway position:

```bash
# Purpose: point the victim at the on-path proxy (simulation only).
sudo ip route replace default via 192.168.56.10 dev enp0s8
ip route show
curl -s http://192.168.56.80/index.html
```

Expected output shows the default route via `.10` and the HTML of the test page, proving the proxy is relaying successfully.

## Step-by-Step Procedure

1. On `victim-vm`, request the HTTP page with `curl -v http://192.168.56.80/index.html`. Observe that it succeeds.
2. On `proxy-vm`, read the `mitmdump` log. It should show the victim's IP, the requested URL, and the response status — this is what an on-path attacker can read on plaintext HTTP.
3. On `victim-vm`, run `curl -v https://192.168.56.80/` (or use `openssl s_client`). Because no HTTPS service exists on the lab server this may fail to connect; the teaching point is the next step with a generated certificate.
4. Alternative TLS check: run `curl -v https://193.168.56.10:8080` only if you configured a TLS listener; otherwise use `openssl s_client -connect 192.168.56.10:8080 -servername lab.example.test` and observe that the presented certificate is signed by the proxy's own CA, not a trusted public CA.
5. Detection exercise A: on the victim, run `curl --cacert ~/mitm-certs/mitmproxy-ca-cert.pem https://...` only to see that trust would require deliberately installing the attacker's CA. Without that flag, `curl` reports `SSL certificate problem: self-signed certificate` or `unable to get local issuer certificate`. This warning is the primary user-visible detection.
6. Detection exercise B: check `ip route show` on the victim and compare with the snapshot baseline. An unexpected default gateway is a strong local indicator.
7. Detection exercise C: on a lab switch (Cisco IOS in Packet Tracer) inspect the MAC address table and ARP bindings for the gateway IP; an unexpected MAC indicates the on-path position was gained by spoofing (link to [[ARP-Spoofing-Lab]]).
8. Mitigation exercise: explain and, where possible, demonstrate each control — strict TLS validation (no `--cacert` bypass), HSTS (RFC 6797) forcing HTTPS so plaintext interception is useless, DAI and DHCP snooping preventing the position from being gained, and segmentation reducing who shares the broadcast domain.
9. Restore the victim's original gateway and stop the proxy. Confirm plain connectivity returns to direct server-to-client traffic.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `mitmdump --mode transparent --listen-port 8080` | Run the intercepting proxy | `--mode` selects operation mode, `--set confdir` sets certificate folder | User | `Proxy server listening`; `Address already in use` if port 8080 is taken |
| `nft add rule ... redirect :8080` | Send intercepted traffic to the proxy | `tcp dport 80 redirect :8080` in a NAT prerouting chain | `sudo` | No output; verify with `nft list table inet mitm` |
| `sysctl -w net.ipv4.ip_forward=1` | Allow relaying | `-w` writes a runtime value | `sudo` | `net.ipv4.ip_forward = 1` |
| `curl -v URL` | Make a verbose HTTP/TLS request | `-v` shows headers and TLS details; `-k` disables validation (do not use) | User | HTTP `200 OK`; for TLS, a certificate verification error |
| `openssl s_client -connect HOST:PORT -servername NAME` | Inspect the presented certificate | `-connect` sets endpoint, `-servername` sets SNI | User | Certificate subject/issuer; error 20 if self-signed |
| `ip route show` | Inspect the default gateway | No flags | User | `default via 192.168.56.10 dev enp0s8` |

Verification after each command: the proxy log must show the request, the victim must receive the page, and the TLS client must reject the proxy certificate unless explicitly told to trust it.

## Scripts

A small verification script `~/mitm-check.sh` on the victim makes the detections repeatable:

```bash
#!/usr/bin/env bash
# Purpose: show the two most useful local signs of on-path interception.
echo "Default gateway:"
ip route show | grep '^default'
echo
echo "TLS check against the proxy (expected to fail validation):"
openssl s_client -connect 192.168.56.10:8080 -servername lab.example.test </dev/null 2>&1 \
  | grep -E 'subject=|issuer=|Verify return code'
```

`grep '^default'` isolates the routing line; `s_client` opens a TLS connection and prints certificate details; `Verify return code` is nonzero when the chain is untrusted. Expected illustrative output:

```text
Default gateway:
default via 192.168.56.10 dev enp0s8

TLS check against the proxy (expected to fail validation):
subject=CN = mitmproxy
issuer=CN = mitmproxy
Verify return code: 18 (self signed certificate)
```

If the output shows a trusted issuer instead, you have accidentally installed the proxy CA on the victim — remove it and repeat the lab.

## Expected Output

On the proxy, `mitmdump` prints a line per request (illustrative output):

```text
192.168.56.20:43210: GET http://192.168.56.80/index.html HTTP/1.1
              << 200 OK 62b
```

On the victim, `curl -v http://192.168.56.80/index.html` succeeds and returns the lab page. On a TLS request through the proxy, `curl` prints (illustrative):

```text
curl: (60) SSL certificate problem: self-signed certificate
```

These two results together demonstrate the core lesson: plaintext is readable by an on-path observer, while properly validated TLS stops the observer unless the victim is tricked into trusting the attacker's certificate authority.

## Packet-Level Explanation

The interception changes routing, not packet headers. The table below compares what the victim sees before and after the simulation.

| Field | Direct connection | Through simulated proxy |
|---|---|---|
| Ethernet destination MAC | server MAC | proxy MAC (next hop) |
| IP source | `192.168.56.20` | `192.168.56.20` (unchanged) |
| IP destination | `192.168.56.80` | `192.168.56.80` (unchanged) |
| IP TTL | `64` | `63` after one router hop |
| TCP source/dest port | ephemeral / `80` | ephemeral / `80`, then proxy to `8080` locally |
| HTTP Host header | `192.168.56.80` | unchanged, logged by proxy |
| TLS SNI | `lab.example.test` | visible in the ClientHello |
| TLS certificate issuer | trusted CA | proxy's own CA — validation fails |

Normal behaviour: the victim's ARP table maps the default gateway IP to the real router MAC, and TLS presents a certificate chaining to a trusted CA. Abnormal behaviour: the gateway IP maps to an unexpected MAC, the TTL decreases by one for what should be a local subnet, and the certificate issuer is unknown. TLS 1.3 (RFC 8446) encrypts the application data but still exposes the SNI in the ClientHello unless encrypted client hello is used; the certificate is sent encrypted but an interposing proxy must still present a chain the client accepts, which it cannot do without a trusted CA. HSTS (RFC 6797) instructs browsers to use only TLS, so a proxy that cannot present a valid certificate cannot downgrade the connection to plaintext.

## Security Analysis

The root cause of MITM is that lower-layer positioning (ARP, DHCP, routing) can be gained without the communicating parties noticing, and plaintext protocols offer no integrity or confidentiality. Prerequisites are on-path access, which the earlier spoofing labs show is realistic on a flat LAN. Impact includes credential theft on plaintext HTTP, session hijacking, and silent modification of responses. TLS with proper validation breaks passive interception; an active attacker must obtain a certificate the victim trusts, which is why CA compromise and malicious CA installation are high-value attack goals.

Detection layers include local routing/ARP checks, switch-port and DAI logs, certificate warnings, and HSTS preload lists. Mitigation layers include DAI and DHCP snooping to prevent gaining the position, segmentation to reduce the number of hosts that share a broadcast domain, and authenticated encryption (TLS with valid certificates, HSTS, certificate pinning for critical applications) to make interception useless even if positioning succeeds. No single control is sufficient, which is why defence in depth is the standard recommendation.

## Verification

- The victim's default route points to `192.168.56.10` during the simulation and returns to baseline afterwards.
- `mitmdump` logs the victim's HTTP request and response status.
- `openssl s_client` shows the proxy's self-signed certificate and a nonzero verify return code.
- `curl` rejects TLS without the attacker CA flag and succeeds only when the flag is used, demonstrating that trust is the deciding factor.
- After restoring the gateway, `ip route show` matches the snapshot baseline and HTTP still works.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Victim cannot reach the server | Proxy forwarding not enabled | Set `net.ipv4.ip_forward=1` and check nftables rules |
| `mitmdump` sees no requests | Redirect rule missing or wrong port | Verify `nft list table inet mitm` and that `curl` uses port 80 |
| TLS check returns a trusted certificate | Proxy CA installed on the victim | Remove the CA from the victim's trust store and repeat |
| HTTP server returns 403 | Wrong directory permissions | Check the `~/mitm-site` folder and `python3 -m http.server` output |
| `nft` reports "table exists" | Previous run left state behind | `sudo nft delete table inet mitm` and recreate |

## Cleanup

1. On the victim, restore the original default route: `sudo ip route replace default via <original-gateway> dev enp0s8`. If there was no gateway, delete it with `sudo ip route del default`.
2. On the proxy, stop `mitmdump` with Ctrl-C and delete the lab table: `sudo nft delete table inet mitm`; restore forwarding with `sudo sysctl -w net.ipv4.ip_forward=0`.
3. On the server, stop the HTTP server with Ctrl-C and remove `~/mitm-site`.
4. Delete `~/mitm-certs` if you do not need the report evidence, and remove `~/mitm-check.sh`.
5. Shut down all VMs and restore the `mitm-lab-clean` snapshot. Confirm no proxy CA remains in any trust store.

## Questions

1. Why do the IP source and destination addresses stay the same in an on-path MITM?
2. What does a TLS certificate warning actually prove to the user?
3. How would HSTS have changed the outcome of the HTTP part of this lab?
4. Name two detections that work even when the attacker forwards traffic perfectly.
5. Why is segmentation useful if TLS already provides confidentiality?

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-23.
- [RFC 6797: HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797) — IETF, 2012. Accessed 2026-11-23.
- [mitmproxy documentation](https://docs.mitmproxy.org/stable/) — mitmproxy project, current. Accessed 2026-11-23.
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — netfilter project, current. Accessed 2026-11-23.
- [Cisco: Dynamic ARP Inspection Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/12-2_55_se/configuration/guide/scg3560/swdynarp.html) — Cisco Systems, IOS 12.2/15.x era. Accessed 2026-11-23.
- [OWASP: Man-in-the-Middle Attack](https://owasp.org/www-community/attacks/Man-in-the-middle_attack) — OWASP, current. Accessed 2026-11-23.
