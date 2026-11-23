---
title: Captive Portal Abuse
aliases:
  - Captive Portal Phishing
  - HoTx Attack
  - Fake Login Page
tags:
  - network-security
  - wireless-security
  - phishing
  - attack-technique
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Captive Portal Abuse

> [!info]+ Key idea
>
> A captive portal is a web page that guests must visit before gaining network access. Attackers abuse the pattern by operating a fake portal on an [[Evil-Twin-Attacks|evil twin]] and asking for credentials or payment details, or by tampering with the redirect and session mechanisms of a real portal.

> [!warning]+ Authorized use only — own AP or prepared captures
>
> Operate captive portals only on access points and lab servers you own, and use dummy accounts such as `labuser` with `Lab-Only-Password-123`. Never clone a public or third-party portal, never harvest real credentials, and never steer clients you do not own to your page.

## 1. What a captive portal is

A captive portal (a web-based login gate for network access) is common in hotels, cafés, airports, and guest WLANs. When a device associates with the open or guest SSID, the network deliberately blocks normal traffic and intercepts the first web request. The user is redirected to a local or hosted login page. Only after accepting terms, entering credentials, or paying does the network allow general access.

The mechanism has several parts:

- The wireless association itself may be open (no WPA password) or use a separate guest PSK.
- DHCP gives the client an IP address, default gateway, and DNS server.
- DNS answers for requested names may be intercepted, or HTTP requests are redirected by the gateway. A "walled garden" permits access to the portal server while blocking everything else.
- The portal authenticates the user through a local database, a [[RADIUS]] server, or an external identity provider, then installs an allow rule for that client's MAC or IP.

Captive portals are useful but they train users to enter credentials into a web page after connecting to an unfamiliar network. That learned behaviour is what attackers exploit. Modern operating systems probe for a portal by requesting a known URL and checking whether the response is intercepted, then display a sign-in prompt. This helps users in legitimate deployments, but it also reinforces the expectation that a login page after joining Wi-Fi is normal, which is exactly the expectation a fake portal abuses.

## 2. Prerequisites and related notes

Read [[Evil-Twin-Attacks]], [[Wireless-Eavesdropping]], [[Guest-Network-Isolation]], and [[Wireless-Client-Isolation]] first. Understanding of HTTP, DNS, and TLS from [[DNS]] and [[TLS]] helps.

## 3. Protocols and fields involved

| Stage | Protocol or frame | Relevant fields | Role in abuse |
|---|---|---|---|
| Association | 802.11 management subtype 0/1 | `wlan.ssid`, `wlan.bssid` | Fake AP uses a trusted-looking SSID |
| Address setup | DHCP | Client MAC, offered IP | Gateway becomes the attacker's device |
| Name lookup | DNS | Query name, answer address | Attacker answers with portal server IP |
| Redirect | HTTP | Host header, 30x Location | Sends victim to fake login page |
| Login | HTTP/HTTPS form | Username, password, cookies | Credentials or session tokens captured |
| Allow decision | Portal backend / RADIUS | Session token, MAC | Attacker decides whether to grant access |

From the 802.11 perspective, no special frame is required: the abuse happens above the link layer, after a normal association. The attacker's AP may be an [[Evil-Twin-Attacks|evil twin]] that copies the guest SSID, or a genuinely open rogue AP. The Frame Control fields of the wireless frames are therefore ordinary; the anomaly is in DNS answers, HTTP redirects, and the certificate presented by the portal.

Normal behaviour: a real portal uses HTTPS with a certificate valid for the hostname, redirects only the first request, and issues a session cookie after authentication. Abnormal behaviour: an HTTP (unencrypted) login page, a certificate warning, a portal hostname that does not match the brand, or a request for sensitive credentials such as a corporate email password on a network that has no relationship with the employer.

## 4. Attack mechanism and prerequisites

Two common attack patterns exist.

Portal phishing on an evil twin: the attacker runs an AP with the same SSID as a legitimate guest network, provides Internet access so the victim sees a working connection, and presents a cloned login page. Because the user expects a portal, they enter credentials without suspicion. The page can also request payment card data, a common attack in public places.

Portal tampering on a real network: if the portal uses weak session tokens, predictable identifiers, or unencrypted HTTP, an attacker who can observe or guess the token can hijack another user's session, bypass payment, or inject content into the redirect.

Prerequisites: the ability to attract clients (an evil twin with a strong signal or control of the local gateway), a web server for the fake page, and optionally DNS interception. Root cause: the user is asked to authenticate to an untrusted network using a web form whose identity is not cryptographically anchored to the network operator.

```mermaid
flowchart TD
    A["Client associates with guest SSID"] --> B["DHCP provides IP and gateway"]
    B --> C["Client requests http://example.com"]
    C --> D{"Who controls the gateway?"}
    D -- "Legitimate portal" --> E["HTTPS redirect to valid portal hostname"]
    E --> F["User authenticates, session cookie issued"]
    D -- "Attacker AP" --> G["HTTP redirect to cloned portal"]
    G --> H["Fake page asks for credentials or payment"]
    H --> I["Attacker logs data, optionally grants access"]
```

The diagram highlights the fork. The first three steps look identical in both cases. Only the redirect target and the TLS certificate differ, which is why checking the address bar and certificate is the user's last line of defence.

## 5. Security weakness and impact

- Users are conditioned to trust portals and may ignore certificate warnings.
- Many portals historically used HTTP or mixed content, enabling observation and modification.
- Session tokens may be predictable or not bound to the client's MAC/IP.
- Guest networks are often isolated from internal resources, but the credentials typed into a portal may be reused elsewhere.

Impact: credential theft, financial fraud from fake payment pages, session hijacking, malware delivery through injected content, and privacy loss. Captive portals do not replace proper [[WPA2-Enterprise]] authentication; they are an access-control convenience.

## 6. Detection methods

Network-side detection on a portal you operate:

- Monitor DNS queries and HTTP redirects for unexpected hostnames.
- Require HTTPS and a valid certificate; alert on any portal request arriving over plain HTTP.
- Track session tokens for randomness and bind them to client MAC/IP; alert on reuse from different addresses.
- Run a WIDS such as [[Kismet]] to detect duplicate SSIDs that could be evil twins feeding fake portals. See [[Evil-Twin-Attacks]] and [[Wireless-Intrusion-Detection]].

Wireshark filters on your own capture:

```text
wlan.ssid == "LabGuest"
http
http.response.code >= 300 && http.response.code < 400
dns
tls.handshake.type == 11
wlan.sa == 00:11:22:33:44:55
wlan.da == aa:bb:cc:dd:ee:ff
wlan.fc.type == 0
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

`wlan.ssid` scopes the capture to your lab guest network. `http` shows unencrypted web requests; redirects are visible in HTTP response codes 300–399. `dns` reveals whether the network is intercepting name resolution. `tls.handshake.type == 11` shows server certificates, which you can inspect for validity and hostname. `wlan.sa` and `wlan.da` identify the client and AP of interest. The management-frame filters (`wlan.fc.type == 0` and subtype 12) reveal an evil twin forcing clients off the real network toward the fake portal. A portal that redirects over HTTP, or a certificate whose name does not match the portal hostname, is a strong indicator of abuse.

Monitor mode is needed to observe the wireless side; a managed client will not show other clients' association or DNS traffic. Lock the adapter to the guest SSID's channel.

## 7. Prevention and mitigation

- Serve the portal only over HTTPS with a certificate from a trusted authority, and enable HSTS (HTTP Strict Transport Security, a header that tells browsers to use only HTTPS) where possible.
- Use [[WPA2-Enterprise]] or [[WPA3-Enterprise]] with [[IEEE-802.1X]] instead of a portal where strong identity is required; see [[Strong-Wireless-Authentication]].
- Never ask for corporate credentials or payment details on a guest portal without a clear, authenticated relationship.
- Generate cryptographically random session tokens and bind them to the client address; expire them promptly.
- Isolate guest users with [[Guest-Network-Isolation]] and [[Wireless-Client-Isolation]] so a compromised portal session cannot reach internal systems.
- Educate users to verify the address bar and reject certificate warnings.
- Monitor for duplicate SSIDs and rogue APs with [[Rogue-AP-Detection]].

## 8. Defensive detection and mitigation exercise

Objective: build a lab captive portal, observe its traffic, then harden it and verify the weaknesses are removed.

1. Configure a lab AP with SSID `LabGuest`, channel 6, open or guest PSK, connected to an isolated lab network with a DHCP server. Host a simple portal page on a lab web server using a dummy account `labuser` / `Lab-Only-Password-123`. Do not expose this to any external network.
2. Start a monitor-mode capture locked to channel 6: `sudo tshark -i wlan0mon -w /tmp/lab-portal.pcapng`.
3. Associate your own client and open a harmless HTTP address. In Wireshark apply `http` and the redirect filter; confirm the client is redirected to the portal and record the hostname and whether HTTPS is used.
4. Apply `dns` and `tls.handshake.type == 11`; note which DNS answers point to the portal and whether the certificate matches the hostname. Record any weaknesses you find, such as an HTTP-only login form.
5. Detection: deliberately create a second AP you own with SSID `LabGuest` pointing to a cloned lab portal page, and confirm that a WIDS or a beacon capture filtered by `wlan.fc.type == 0 && wlan.fc.subtype == 8 && wlan.ssid == "LabGuest"` reveals two BSSIDs with one name.
6. Mitigate: enable HTTPS with a valid certificate on the real portal, force redirects to HTTPS, randomise session tokens, and bind them to client MAC/IP. Associate again and verify that no credentials are sent over HTTP and that the certificate matches.
7. Document the before-and-after evidence and remove the fake AP.

Verification: you should be able to show a capture of the HTTP redirect, the certificate details, and a hardened repeat with no cleartext login. Cleanup: stop the portal and web server if they were temporary, stop capture, delete `wlan0mon` with `sudo iw dev wlan0mon del`, restore `wlan0`, and delete the dummy account.

## 9. Limitations and current practice

Client operating systems now probe for captive portals and may warn about unsecure networks; browsers increasingly mark HTTP pages as insecure. These are helpful but not sufficient, because users can ignore warnings. Modern guest networks increasingly use enhanced Open ([[OWE]]) or enterprise authentication instead of portals, reducing the attack surface. Where portals remain, HTTPS, validated certificates, and network segmentation are the standard defences.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, February 2012. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: IEEE 802.11 wireless LAN](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [RFC 5247: Extensible Authentication Protocol (EAP) Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — IETF, August 2008. Accessed 2026-11-23.
- [MITRE ATT&CK — Adversary-in-the-Middle, Technique T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
- [Kismet Documentation](https://www.kismetwireless.net/docs/) — Kismet Project, current. Accessed 2026-11-23.
