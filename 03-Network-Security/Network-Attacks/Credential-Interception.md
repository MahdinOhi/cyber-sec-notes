---
title: Credential Interception
aliases:
  - Man-in-the-Middle Credential Theft
  - Intercepting Proxy Credential Capture
tags:
  - network-security
  - credential-attacks
  - man-in-the-middle
  - tls
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Credential Interception

> [!info]+ Key idea
>
> Credential interception places the attacker in the middle of a login conversation so that the credential is delivered to the attacker instead of, or in addition to, the real server. The attacker can do this by redirecting the path, by impersonating the destination with a fake portal, or by proxying the connection and terminating encryption. The defence is authenticated encryption with correct certificate validation, not a stronger password.

> [!note]+ Prerequisites
>
> Read [[DNS]], [[ARP]], [[TLS]], [[HTTP]], [[HTTPS]], and [[Man-in-the-Middle-Attacks]] first. This note builds directly on `[[Password-Sniffing]]` and leads into `[[Weak-Network-Authentication]]` and `[[NTLM-Relay-Fundamentals]]`. Active manipulation is confined to an isolated lab. Identity controls are documented in `11-Identity-and-Access-Management/` (path text only; that domain is empty).

---

## 1. Interception Versus Sniffing

Password sniffing, described in `[[Password-Sniffing]]`, is primarily about listening to a secret that is already exposed on the wire. Credential interception is about changing the conversation so the attacker becomes a party to it.

The distinction matters because interception works even when the original protocol uses encryption, provided the attacker can break the trust relationship that makes the encryption meaningful. If a client is willing to accept the attacker's certificate, the encrypted connection is encrypted to the attacker, and the credentials inside it are readable.

Three broad families of interception exist.

- Path redirection. The attacker changes addressing or name resolution so traffic flows through them. Examples include ARP spoofing, DNS spoofing, rogue DHCP, and rogue routing advertisements.
- Impersonation. The attacker creates a service that looks like the real one, such as a fake captive portal or an evil-twin wireless access point.
- Proxying. The attacker accepts a connection from the victim, opens a second connection to the real server, and relays bytes in both directions while reading or modifying them.

These families overlap. A rogue access point both redirects the path and impersonates the network; an intercepting proxy both redirects and terminates encryption.

---

## 2. Network Layers Where Interception Happens

| Layer | Mechanism | Example | Relevant note |
|---|---|---|---|
| Data link | Forge address resolution so frames go to the attacker | ARP spoofing on the local segment | `[[ARP-Spoofing]]` |
| Network | Change routing or DHCP defaults | Rogue DHCP handing out the attacker as gateway | `[[Rogue-DHCP-Server]]` |
| Network / application | Change name resolution | DNS spoofing, cache poisoning | `[[DNS-Spoofing]]` |
| Application | Offer a false login page | Fake captive portal, phishing page | This note |
| Session / presentation | Terminate and re-encrypt TLS | Intercepting proxy with a locally trusted CA | `[[TLS]]` |

The lower the layer, the more traffic the attacker can see, but the more difficult the attack is to keep hidden. An application-level fake portal affects only the victim who visits it, while a rogue gateway can intercept every connection from a segment.

---

## 3. Mechanisms in Detail

### 3.1 Path redirection

Path redirection makes the attacker an on-path device without changing the application. With ARP spoofing, the attacker sends forged address resolution replies claiming that the gateway's IP address belongs to the attacker's MAC address. The victim then sends frames to the attacker, who forwards them to the real gateway. With DNS spoofing, the victim resolves the legitimate name to the attacker's address, so the victim opens a connection to the attacker directly.

Both techniques are described fully in their own notes. Their shared weakness is that they depend on an identity check that is either absent or weak: ARP has no authentication, and traditional DNS has no built-in validation of answers. DNSSEC (RFC 4033 and related RFCs) and secure DNS transports such as DNS over TLS and DNS over HTTPS improve this, but do not fix a compromised local device.

### 3.2 Fake portals and captive portals

A captive portal is a web page that a network forces a user to visit before granting internet access, often to accept terms or authenticate. Captive portal detection is standardised; RFC 8908 describes the architecture, and operating systems probe for a portal by requesting a known URL and checking whether the response is intercepted.

An attacker runs an evil-twin access point with the same network name as the legitimate one, then presents a fake portal asking for credentials. Because the user believes they are connecting to a trusted network, they may enter a corporate username and password. The attack is especially effective when the portal uses plain HTTP, because the user has no cryptographic way to tell who owns the page.

The same pattern appears outside wireless: a local DNS or DHCP change can redirect a browser to a fake login page whenever the user opens any website.

Defensive points:

- A legitimate portal should use HTTPS with a certificate valid for the hostname, and the user should see the correct name.
- Enterprise wireless should use 802.1X with server certificate validation so a client refuses to authenticate to a rogue authenticator. See `[[WPA2-Enterprise]]` in the planned `04-Wireless-Security/` module (path text; domain currently empty).
- Users should be trained to treat credential prompts after joining a new network as suspicious.

### 3.3 TLS downgrade and SSL stripping

The phrase "TLS downgrade" covers two different things, and confusing them causes errors in both attack and defence.

The first is a protocol-version downgrade. An active attacker modifies the version negotiation so two parties that both support TLS 1.3 end up using an older version with known weaknesses. Modern TLS makes this detectable. TLS 1.3 defines a `supported_versions` extension and a downgrade sentinel in the server random (RFC 8446). RFC 7507 defines TLS_FALLBACK_SCSV, which a client sends on a fallback connection so a server that supports a higher version can reject the downgrade. Older problems such as POODLE affected SSLv3, which is now prohibited (RFC 7568). A correctly configured modern client and server will not silently downgrade.

The second is application-level stripping, often called SSL stripping. This is not a cryptographic downgrade at all. The attacker connects to the victim over plain HTTP and separately connects to the real site over HTTPS. The victim sees `http://` in the address bar and never runs a TLS handshake with the real site. This works when a user types a bare hostname, when a site redirects from HTTP to HTTPS without HTTP Strict Transport Security, or when a link uses HTTP. HSTS (RFC 6797) tells browsers to use HTTPS only for a host, and preloading HSTS removes the first vulnerable request. In a lab you can demonstrate why the redirect is replaceable; outside a lab you should only verify that your own sites enforce HSTS.

A related case is STARTTLS stripping in email and FTP. Protocols such as SMTP (RFC 3207) begin with a plain command channel and advertise an upgrade command. An on-path attacker can remove that advertisement, so the client never upgrades and the session stays in cleartext. This is an active downgrade of the security layer, and it is one reason opportunistic TLS is weaker than implicit TLS on a dedicated port.

> [!important]+ Certificate validation is the control
>
> An intercepting proxy can only read TLS if the client trusts a certificate issued by the proxy. Enterprise TLS inspection therefore installs a private root certificate authority on managed endpoints and is an intentional, governed configuration. An attacker who can add a root certificate to a victim's trust store has already won; this is why modern browsers warn about locally installed roots and why certificate transparency logs exist.

### 3.4 Proxying

A proxy is a service that accepts a client connection and makes a corresponding connection on the client's behalf. A forward proxy is a normal, legitimate tool. When used without the client's informed consent to read credentials, it becomes an interception technique.

The message sequence for a TLS-intercepting proxy is shown below. The proxy holds two TLS connections: one with the victim, one with the real server. Each connection has its own keys.

```mermaid
sequenceDiagram
    participant V as "Victim browser"
    participant P as "Attacker proxy in lab"
    participant R as "Real lab server"
    V->>P: TCP connect, then TLS ClientHello
    P->>V: Server certificate from proxy CA
    Note over V: Accepts only if proxy CA is trusted
    V->>P: HTTP login inside TLS to proxy
    P->>R: Separate TLS connection to real server
    P->>R: Forward login with captured credential
    R->>P: Session response
    P->>V: Forward response, possibly modified
    Note over P: Credential visible in memory here
```

The important detail is that there are two handshakes. If the victim's trust store does not contain the proxy's CA, the browser shows a certificate warning. A user who clicks through that warning destroys the protection TLS was providing.

---

## 4. Message Structures Worth Recognising

### 4.1 An HTTP redirect from HTTP to HTTPS

```text
HTTP/1.1 301 Moved Permanently
Location: https://lab-portal.lab.local/login
Content-Length: 0
```

In a legitimate deployment this response moves the user to a protected page. An attacker controlling the plain HTTP connection can rewrite the `Location` value to a lookalike host, or simply not send the redirect. In Wireshark, the `http.response.code` and `http.location` fields expose both.

### 4.2 A TLS ClientHello

| Field | Purpose | Interception relevance |
|---|---|---|
| Legacy version / `supported_versions` | Advertises supported TLS versions | Downgrade attempts appear as unexpectedly low values |
| Random | Client random for key derivation | Used in downgrade detection comparisons |
| Cipher suites | Algorithms the client accepts | An unusual or minimal set can identify a non-browser client |
| Extensions | Server name, signature algorithms, supported groups | Server Name Indication reveals the destination hostname |
| Key share | Ephemeral public key for the chosen group | Required in TLS 1.3 |

A proxy that terminates TLS produces a ClientHello of its own toward the real server. Its fingerprint often differs from the victim browser's, which is the basis of JA3-based detection discussed in `[[Command-and-Control-Traffic]]`.

### 4.3 A proxy request line

When a browser uses an explicit HTTP proxy it sends an absolute URI:

```text
GET http://lab-server.lab.local/ HTTP/1.1
Host: lab-server.lab.local
Proxy-Connection: Keep-Alive
```

For HTTPS through a proxy the client sends `CONNECT lab-server.lab.local:443 HTTP/1.1`, after which the proxy relays an encrypted channel it cannot read unless it performs interception. Seeing `CONNECT` to many destinations from one host is normal for a corporate proxy and abnormal elsewhere.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour in a well-configured network:

- browser requests to sensitive services use HTTPS with a valid certificate from a trusted public or enterprise CA;
- HTTP requests to a site that requires authentication redirect to HTTPS and set HSTS;
- the TLS certificate name matches the hostname the user typed;
- DNS answers come from the expected resolver and match DNSSEC validation where enabled;
- a user joining corporate Wi-Fi authenticates through 802.1X with server certificate validation.

Abnormal behaviour:

- a login page delivered over plain HTTP for a service that normally uses HTTPS;
- a certificate chain with an unfamiliar issuer, especially one issued by a private CA on an endpoint that should not have one;
- a hostname that resolves to an unexpected address, or frequent changes of the address for a stable name;
- a captive portal requesting a corporate password rather than accepting terms or using a guest voucher;
- a workstation that acts as a gateway for other workstations;
- a sudden change in the TLS fingerprint of traffic leaving a single host.

---

## 6. Prerequisites, Root Cause, and Impact

Prerequisites:

- the ability to influence the path, the name resolution, or the wireless network; or an already-trusted position such as a managed proxy;
- a credential prompt that the victim will satisfy;
- for TLS interception, either a trusted certificate or a client that ignores the warning.

Root cause: identity is being asserted by something the attacker can control. The client trusts a name, a MAC address, a certificate chain, or a network name without sufficient verification. When the verification is weak, the attacker can stand in for the real party.

Impact:

- direct loss of usernames and passwords;
- session token theft, which can be as damaging as password theft;
- silent modification of traffic, including injected content or redirections;
- loss of confidence in the secure channel, because users learn to click through warnings;
- a foothold for relay, replay, and lateral movement described in `[[Credential-Replay]]`, `[[NTLM-Relay-Fundamentals]]`, and `[[Lateral-Movement]]`.

---

## 7. Detection

### 7.1 Wireshark and TShark

```text
tls.handshake.type == 1
tls.handshake.extensions_server_name
http.location
http.request.method == "CONNECT"
x509sat.uTF8String contains "Lab-CA"
```

- `tls.handshake.type == 1` selects ClientHello messages.
- The server name extension filter shows which hostnames clients request; repeated connections to lookalike domains are suspicious.
- `http.location` reveals redirects, including rewritten ones.
- `CONNECT` shows proxy use.
- The certificate filter searches certificate contents for a specific issuer name; replace `Lab-CA` with the name of your lab CA.

```bash
# Purpose: list TLS server names and certificate issuers seen in a lab capture.
tshark -r lab-capture.pcapng -Y 'tls.handshake.extensions_server_name' \
  -T fields -e frame.number -e tls.handshake.extensions_server_name
```

The command needs only read access to the file. Expected output is a numbered list of hostnames. In the lab you compare it against the names you expect; a lookalike name is the indicator.

### 7.2 Zeek

Zeek's `ssl.log` records certificates, issuers, and JA3 hashes by default in many configurations. A script that flags a private issuer on an endpoint should look like this.

```zeek
@load base/protocols/ssl

event ssl_established(c: connection)
{
    if ( c$ssl?$cert_chain && |c$ssl$cert_chain| > 0 )
    {
        local issuer = c$ssl$cert_chain[0]$issuer;
        if ( /Lab-CA/ in issuer )
            NOTICE([$note=Notice::ACTION_NOTE,
                    $msg=fmt("Unexpected lab CA issuer seen for %s", c$id$resp_h),
                    $conn=c]);
    }
}
```

The event fires when a TLS session is established. The script checks the first certificate in the chain and compares its issuer string to the lab CA name. In production you would compare against an allow-list of approved issuers rather than a single string.

### 7.3 Suricata

```suricata
alert http any any -> any any (msg:"LAB HTTP login form over cleartext"; flow:established,to_server; http.method; content:"POST"; http.uri; content:"/login"; nocase; sid:1000201; rev:1;)

alert tls any any -> any any (msg:"LAB TLS session with lab interception CA"; tls.cert_subject; content:"Lab-CA"; nocase; reference:url,www.rfc-editor.org/rfc/rfc8446; sid:1000202; rev:1;)
```

The first rule matches a login POST over plain HTTP. The second requires TLS certificate logging to be enabled in `suricata.yaml` and matches the lab CA string. Test with `suricata -T -c /etc/suricata/suricata.yaml` before loading rules; a syntax error stops the engine.

### 7.4 Network-level indicators

- ARP tables with multiple owners for one IP address.
- DHCP logs showing an unexpected server or an unusual default gateway.
- DNS logs with a lookalike domain, a high rate of NXDOMAIN responses, or answers pointing to private addresses for public names.
- A host that receives traffic from many other hosts on ports it does not serve.
- Repeated TLS certificate warnings reported by users or by endpoint telemetry.

---

## 8. Prevention and Mitigation

1. Enforce HTTPS with HSTS and preloading for all authentication endpoints. This addresses stripping.
2. Validate certificates correctly in every client; never disable validation to make a lab work outside the lab.
3. Use 802.1X with server certificate validation on wired and wireless networks so clients reject rogue authenticators.
4. Enable DHCP snooping, Dynamic ARP Inspection, and DNSSEC validation where the platform supports them.
5. Remove legacy cleartext services and opportunistic TLS upgrades where implicit TLS is available.
6. Add multi-factor authentication so an intercepted password alone is not sufficient. See `11-Identity-and-Access-Management/` (path text).
7. If enterprise TLS inspection is used, govern it explicitly: restrict the inspection CA to managed devices, log every issuance, protect the CA private key in a hardware security module, and document the legal and privacy basis.
8. Monitor certificate transparency logs for certificates issued for your domains by authorities you do not control.
9. Train users to stop when a certificate warning appears or when a network asks for corporate credentials before authentication has occurred.

> [!warning]+ Lab safety
>
> Fake portals, rogue access points, and intercepting proxies affect every device that connects to them. Run them only on an isolated virtual network or against your own access point, with no bridge to a production network. Snapshot the VMs first. Restore the original DNS, DHCP, and ARP state during cleanup, and delete any captured credentials. Dummy credential only: `labuser` / `Lab-Only-Password-123`.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 for the proxy and capture host, Windows 11 23H2 for the client, Wireshark 4.x, Suricata 7.x, Zeek 6.x. Network: `192.168.56.0/24`, host-only.

1. Build a lab web server on HTTPS with a self-signed certificate issued by a lab CA you create yourself.
2. Install that lab CA into the client trust store only, and confirm the browser shows no warning.
3. Place a lab proxy between client and server, with a second certificate signed by the same lab CA for the server name.
4. Generate a login with the dummy credential and capture the traffic.
5. Confirm in Wireshark that two separate TLS sessions exist: client-to-proxy and proxy-to-server.
6. Run the Zeek and Suricata detections from section 7 and confirm one notice and one alert.
7. Remove the lab CA from the client trust store and confirm the browser now rejects the proxy certificate. This step is the proof that certificate validation, not encryption alone, is the control.
8. Clean up: remove the CA, delete certificates, restore snapshots, and stop the proxy service.

---

## 10. Limitations

- An intercepted password protected by multi-factor authentication may not be reusable without the second factor, although session tokens may still be stolen.
- TLS interception is invisible to a passive sniffer; you must observe the certificate chain, endpoint behaviour, or the proxy itself.
- HSTS prevents stripping only after the browser has seen the policy or has it preloaded. A first visit over HTTP can still be vulnerable.
- Detecting a fake portal by its appearance is unreliable; look for certificate and name evidence instead.
- DNSSEC validates answers but does not protect the last hop to a host that is legitimately malicious, nor does it help if the client ignores validation failures.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-23.
- [RFC 7507: TLS Fallback Signaling Cipher Suite Value (SCSV)](https://www.rfc-editor.org/rfc/rfc7507) — IETF, April 2015. Accessed 2026-11-23.
- [RFC 6797: HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797) — IETF, November 2012. Accessed 2026-11-23.
- [RFC 8908: Captive Portal Architecture](https://www.rfc-editor.org/rfc/rfc8908) — IETF, September 2020. Accessed 2026-11-23.
- [RFC 3207: SMTP Service Extension for Secure SMTP over Transport Layer Security](https://www.rfc-editor.org/rfc/rfc3207) — IETF, February 2002. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Adversary-in-the-Middle, T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
