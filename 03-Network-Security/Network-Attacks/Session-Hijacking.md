---
title: Session Hijacking
aliases:
  - Session Hijacking
  - TCP Session Hijacking
  - Cookie Hijacking
tags:
  - network-security
  - tcp
  - authentication
  - man-in-the-middle
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Session Hijacking

> [!info]+ Key idea
>
> Session hijacking means taking over an established conversation between a user and a service by stealing or predicting the identifier that proves identity within that session. At the network level this can involve predicting TCP sequence numbers; at the web level it usually means stealing a session cookie and replaying it.

> [!warning]+ Authorized use only
>
> Perform hijacking experiments only against your own lab services and accounts (for example a local test web app on `192.168.56.10` with a dummy account `labuser` / `Lab-Only-Password-123`). Never steal or replay real users' sessions. Redirecting traffic for capture is access-affecting; snapshot the VMs and clean up afterwards.

## What session hijacking is

A session is a period of interaction between a user and an application, identified by some token. In TCP, the session is identified by the connection tuple (source IP, source port, destination IP, destination port) and maintained by sequence numbers. In web applications, the user is usually identified by a cookie containing a random session ID.

Session hijacking occurs when an attacker obtains enough of that state to impersonate the user:

- TCP-level: guess or observe sequence numbers and inject packets into the connection.
- Application-level: steal a session cookie (from cleartext HTTP traffic, logs, or malware) and present it to the server.

The attacker does not need the user's password if the session token is sufficient.

## Prerequisites

- TCP sequence numbers, acknowledgements, and the three-way handshake, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- HTTP cookies and session state, from [[HTTP]] and [[HTTPS]].
- [[Packet-Sniffing]] for capturing tokens.
- [[Man-in-the-Middle-Attacks]] and [[ARP-Spoofing]] for positioning.
- Cross-site scripting (XSS) concepts are covered in Module 7 (Web Security), a separate domain.

## Network layer and protocol

TCP-level hijacking operates at layer 4; web session hijacking operates at layer 7. The TCP header fields that matter for connection-level hijacking are defined in RFC 793.

### TCP header fields for hijacking

| Field | Size (bits) | Role |
|---|---|---|
| Source port | 16 | Part of the connection identifier |
| Destination port | 16 | Part of the connection identifier |
| Sequence number | 32 | Tracks the sender's byte stream; must be correct for injected data to be accepted |
| Acknowledgment number | 32 | Confirms bytes received |
| Flags | 8+ | RST can tear down a session; PSH/ACK can deliver injected data |
| Window size | 16 | Flow control state |

### Web session token flow

| Step | Direction | Content (illustrative) |
|---|---|---|
| 1 | Client to server | `POST /login` with `labuser` and lab password |
| 2 | Server to client | `Set-Cookie: SESSION=abc123...` over cleartext HTTP |
| 3 | Client to server | `GET /profile` with `Cookie: SESSION=abc123...` |
| 4 | Attacker to server | Same cookie replayed from another IP |

If step 2 travels over cleartext HTTP, a sniffer ([[Packet-Sniffing]]) can read the cookie and replay it in step 4. HTTPS with the Secure and HttpOnly flags prevents this specific path.

## Communication flow

The diagram shows passive cookie theft followed by replay, the most common practical form.

```mermaid
sequenceDiagram
    participant User as "Lab user 192.168.56.10"
    participant Attacker as "Lab attacker 192.168.56.20"
    participant App as "Lab web app 10.0.0.10"
    Note over User,Attacker: "On-path positioning via ARP spoofing"
    User->>App: "Login over HTTP (cleartext)"
    App-->>User: "Set-Cookie: SESSION=abc123"
    Attacker->>Attacker: "Sniff and record the cookie"
    User->>App: "Normal requests with cookie"
    Attacker->>App: "GET /profile with stolen cookie"
    App-->>Attacker: "User's data returned (hijack succeeded)"
    User->>App: "Later request"
    App-->>User: "Session may still be valid, user notices nothing"
```

The attacker never needs the password. The cookie is a bearer token: whoever presents it is treated as the user. This is why cookie confidentiality and binding to the client matter.

## Normal versus abnormal flow

Normal: a user's requests come from one IP and user-agent with consistent timing, and the session ends with a logout or timeout. Abnormal:

- The same session cookie used from two different IPs or user-agents.
- Requests with unusual timing, rapid enumeration of pages, or changed device fingerprints.
- TCP packets with sequence numbers outside the expected window (connection injection attempts).
- Unexpected RST packets terminating sessions.

## Attack mechanisms

1. Capture: sniff cleartext HTTP ([[Packet-Sniffing]]), read cookies from logs, or obtain them via cross-site scripting (covered in Module 7) or malware.
2. Replay: send requests with the stolen cookie before the session expires.
3. TCP injection: if the attacker can observe a connection's sequence numbers (on-path), they can inject data with correct sequence/ack values, or send a RST to tear it down. Historically, blind prediction was possible when sequence numbers were generated predictably; modern systems use strong random initial sequence numbers.
4. Session fixation: force a user to use a session ID known to the attacker, then reuse it after login.

The root cause is that bearer tokens and early TCP implementations did not prove that the party presenting them was the original endpoint.

## Security weakness and root cause

- Cookies sent over HTTP are exposed to anyone on the path.
- Session IDs can be predictable if generated poorly.
- Sessions may not be bound to client-specific properties such as IP or device fingerprint.
- Long session lifetimes give stolen tokens a long useful life.
- Early TCP implementations used predictable initial sequence numbers; RFC 6528 now guides robust generation.

## Impact

- Account takeover without knowing the password.
- Data theft and unauthorized actions performed as the victim.
- Loss of non-repudiation: actions appear to come from the legitimate user.
- For TCP-level attacks, connection disruption or injected commands.
- Compliance and trust damage.

## Detection methods

- Detect cookie reuse from multiple IPs or changed user-agents.
- Monitor for impossible travel or unusual session timing.
- Alert on TCP packets with invalid sequence numbers or unexpected RSTs.
- Check for session IDs appearing in logs or referrer headers where they should not.
- Use IDS signatures for session hijacking tools.

Lab capture filters:

```bash
# Capture HTTP traffic where cookies are visible
sudo tcpdump -i eth0 -n -A 'tcp port 80'

# Capture TCP RST packets that could be session termination attacks
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-rst != 0'
```

Wireshark display filters: `http.cookie` to find requests carrying cookies, `http.set_cookie` for responses issuing them, and `tcp.flags.reset == 1` for reset packets. Follow the TCP stream to read the full exchange.

## Prevention and mitigation

- Enforce HTTPS everywhere with HSTS so cookies are never sent in cleartext.
- Set the Secure, HttpOnly, and SameSite attributes on cookies.
- Generate long, random session IDs from a cryptographically secure source.
- Rotate the session ID on login and privilege change; expire sessions promptly.
- Bind sessions to additional client properties where appropriate (with care for mobile IP changes).
- Use modern TCP stacks with random initial sequence numbers (RFC 6528).
- Deploy IDS detection for cookie reuse and anomalous session behaviour.
- Use mutual TLS or signed tokens where stronger assurance is needed.

## Authorized lab example

Assume a lab web app on `10.0.0.10` reachable from an attacker VM `192.168.56.20` on Ubuntu 24.04, and a test account `labuser` / `Lab-Only-Password-123`. Only use this dummy account.

```bash
# 1) Enumerate lab services first with Nmap (private range only)
sudo nmap -sS -sV -p 22,80 10.0.0.10

# 2) Capture HTTP traffic while logging in as labuser on your own test VM
sudo tcpdump -i eth0 -n -A 'tcp port 80'

# 3) Replay a captured cookie from the attacker VM (illustrative; use your own token)
curl -s -b 'SESSION=lab-token-from-capture' http://10.0.0.10/profile

# 4) Verify server-side logs show the token used from two lab IPs
```

Purpose: Nmap identifies the lab web service. tcpdump `-A` prints ASCII so the `Set-Cookie` header is visible. `curl -b` sends a cookie header; replace the illustrative token with the one from your own capture. This demonstrates that possession of the token is enough. Only replay tokens belonging to your own lab account.

Expected output (illustrative): Nmap shows port 80 open; tcpdump shows `Set-Cookie: SESSION=...`; `curl` returns the profile page of `labuser`. Errors: "Connection refused" means the web service is down; if the app requires HTTPS, use `curl -k` only against your own lab certificate (never ignore certificate errors on real sites). Verification: check the app's log for two different source IPs using the same session token.

## Limitations and misconceptions

- HTTPS with valid certificates prevents passive cookie theft; most real applications are therefore harder to hijack this way.
- Predicting TCP sequence numbers is no longer practical against modern operating systems.
- A stolen cookie works only until the session expires or is invalidated by logout.
- Session hijacking differs from credential theft: the attacker uses a token, not a password.

## Relationship to the rest of this module

Session hijacking builds on [[Packet-Sniffing]], [[ARP-Spoofing]], and [[Man-in-the-Middle-Attacks]], and relates to [[Password-Sniffing]] and [[Credential-Replay]] in the credential section. TCP internals are in [[TCP]] and [[TCP-Three-Way-Handshake]].

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 6528: Defending against Sequence Number Attacks](https://www.rfc-editor.org/rfc/rfc6528) — IETF, 2012. Accessed 2026-11-23.
- [RFC 6265: HTTP State Management Mechanism (Cookies)](https://www.rfc-editor.org/rfc/rfc6265) — IETF, 2011. Accessed 2026-11-23.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Steal Web Session Cookie (T1539)](https://attack.mitre.org/techniques/T1539/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
