---
title: Weak Authentication
aliases:
  - Authentication Weaknesses
  - Broken Network Authentication
tags:
  - network-security
  - credential-attacks
  - authentication
  - identity
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Weak Authentication

> [!info]+ Key idea
>
> Authentication is weak when the proof of identity can be forged, replayed, guessed, or intercepted more easily than the value of the asset it protects. The weakness can sit in the protocol design, in the configuration, or in the absence of a second factor. A long password does not compensate for a protocol that sends it in the clear or accepts a reusable token.

> [!note]+ Prerequisites
>
> Read [[TCP]], [[HTTP]], [[TLS]], [[SSH]], and [[DNS]] first. This note is the conceptual bridge between `[[Password-Sniffing]]`, `[[Password-Guessing]]`, `[[Credential-Replay]]`, and `[[Weak-Network-Authentication]]`. Identity and access management design lives in `11-Identity-and-Access-Management/` and Active Directory material is planned in the same area; both are path text only because those directories are empty.

---

## 1. Authentication and Why It Fails

Authentication is the process of proving that a user, device, or service is who it claims to be. It is different from authorization, which decides what an already-identified party is allowed to do. An authentication failure means the wrong party is accepted as the right one; an authorization failure means the right party is given too much access. Both matter, and they are often confused.

Authentication evidence comes in three classic factors.

- Something you know: a password, PIN, or passphrase.
- Something you have: a smart card, hardware token, or private key stored on a device.
- Something you are: a fingerprint, face, or other biometric property.

Multi-factor authentication, often shortened to MFA, requires evidence from two or more different categories. Two passwords are not MFA because they are the same category. A password plus a one-time code from an authenticator app is MFA.

Weakness appears at four levels.

1. The secret is weak, for example a short or default password.
2. The protocol protecting the secret is weak, for example cleartext FTP.
3. The implementation has a flaw, for example a challenge-response that accepts an old challenge.
4. The surrounding policy is weak, for example no lockout, no MFA, or no rotation after exposure.

A system is only as strong as its weakest of these levels. This is why protocol designers, system administrators, and identity teams all own part of the problem.

---

## 2. Protocol-Level Weaknesses

### 2.1 No confidentiality on the channel

If the credential is sent in cleartext, every observer can read it. Telnet, FTP, HTTP Basic over port 80, SNMPv1 and v2c community strings, and unencrypted POP3 and IMAP all fall into this group. The mechanism is explained in `[[Password-Sniffing]]` and the protocol list in `[[Weak-Network-Authentication]]`.

### 2.2 No mutual authentication

Many protocols authenticate the client to the server but never authenticate the server to the client. A user may send a password to a server that has not proved it is the real server. TLS with a validated certificate provides mutual assurance when both sides present certificates; many deployments only authenticate the server, which is acceptable for web browsing but not for a network service where client identity matters.

802.1X and EAP methods illustrate the problem clearly. A supplicant (the client software) that does not validate the authenticator's certificate can be tricked by an evil-twin access point into sending credentials to a fake authenticator. This is why enterprise wireless configurations must pin the server certificate.

### 2.3 Reusable credentials and replay

A bearer credential is anything that grants access simply by being presented. Passwords are bearer credentials. So are session cookies, API tokens, and many network hashes. If an attacker captures one, no cracking is needed.

Challenge-response schemes try to avoid sending the reusable secret. The server sends a random challenge, and the client proves knowledge by computing a response. This only works if the challenge is fresh and cannot be reused. NTLMv1 and NTLMv2 are challenge-response protocols; their weaknesses and relay behaviour are covered in `[[NTLM-Relay-Fundamentals]]`. Kerberos uses tickets and authenticators with timestamps; their theft and forgery are covered in `[[Kerberos-Attack-Fundamentals]]`.

### 2.4 Weak or missing freshness

Freshness means that a authentication exchange cannot be replayed later. Protocols provide it with nonces (numbers used once), timestamps, or sequence numbers. A protocol that omits freshness allows a recorded message to be replayed. Kerberos authenticators include a timestamp and a replay cache on the server (RFC 4120); removing that check would allow ticket replay.

### 2.5 Offline-verifiable material

If a protocol gives an observer a value that can be tested against a guessed password without further network interaction, the attacker can guess offline at high speed. Examples include a captured NTLM response, a Kerberos service ticket encrypted with a service account key (Kerberoasting, see `[[Kerberos-Attack-Fundamentals]]`), and a password hash stored in a database. This connects weak authentication directly to `[[Brute-Force-Attacks]]` and `[[Dictionary-Attacks]]`.

### 2.6 Missing rate limiting and lockout

An online authentication service that accepts unlimited guesses is weak even if every individual password is strong. Rate limiting slows guessing; account lockout stops it after a threshold. Both have side effects: lockout enables denial of service against a user, and aggressive rate limiting can hurt legitimate users. NIST SP 800-63B discusses these trade-offs and advises against overly restrictive composition rules in favour of long secrets and throttling.

---

## 3. Default and Hard-Coded Credentials

A default credential is a username and password or community string set by the manufacturer and shipped with the product. Common examples in labs and legacy devices include `admin` with `admin`, `root` with `password`, and SNMP community strings `public` and `private`. These values are public knowledge, so anyone who reaches the service can authenticate.

Default credentials are dangerous for three reasons.

- They are known without any reconnaissance.
- They often grant administrative privileges, because they are intended for initial setup.
- They persist when devices are deployed without a hardening step, especially in printers, cameras, routers, industrial controllers, and lab images.

Hard-coded credentials are similar but embedded in firmware or source code and cannot be changed through the normal interface. They are a design defect and require a vendor fix.

Detection of default credentials in your own lab is straightforward: compare the configured accounts and community strings against a list of manufacturer defaults, and check whether any device still uses them. Do not probe devices you do not own.

---

## 4. Missing Multi-Factor Authentication

MFA changes the economics of credential attacks. A stolen password is no longer sufficient, and an offline cracking result may be useless without the second factor. The most common second factors in networks are:

- one-time passwords generated by an app or hardware token, based on time (TOTP, RFC 6238) or a counter (HOTP, RFC 4226);
- push notifications to a registered device;
- smart cards or FIDO2 security keys, which use public-key cryptography and are resistant to phishing because they bind the assertion to the relying party;
- client certificates presented during TLS or 802.1X.

Not all MFA is equal. SMS codes can be intercepted through SIM swapping or signalling weaknesses. Push approval is vulnerable to fatigue attacks, where an attacker repeatedly sends requests until the user approves. Phishing-resistant methods, especially FIDO2 and client certificates, bind the authentication to the real service name and cannot be relayed to a lookalike site.

> [!important]+ Where identity controls matter
>
> Network controls such as firewalls and IDS reduce exposure, but they cannot fix a credential that is valid everywhere. Centralised identity, MFA, conditional access, short-lived tokens, and privileged account separation are the controls that limit the blast radius of a stolen secret. These belong to `11-Identity-and-Access-Management/` (path text; domain currently empty). On Windows networks, Active Directory group policy, Protected Users, and Credential Guard are the corresponding platform controls.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour for a service with strong authentication:

- the transport is encrypted with a validated certificate;
- each login is checked against a central identity service with MFA for privileged accounts;
- failed attempts are logged and throttled;
- devices have no manufacturer-default administrative credentials after commissioning;
- administrative access comes from a dedicated management network.

Abnormal behaviour:

- a service accepts a password over an unencrypted channel;
- a login succeeds without any second factor for a privileged account;
- a device answers to a well-known default community string or account;
- authentication attempts continue at a steady high rate from one source, or at a carefully spaced low rate across many accounts;
- a protocol version is negotiated far below the version both endpoints support;
- a single account authenticates from geographically or topologically impossible locations in a short time.

---

## 6. Attack Surface, Prerequisites, and Root Cause

Prerequisites for exploiting weak authentication are usually small: network reach to the service, a credential or a guess, and sometimes a position on the path. Default credentials need only reach. Cleartext protocols need a view of the traffic. Missing MFA needs only a valid password from any source.

Root cause is a trust decision based on insufficient evidence. The system treats "this value was presented" as "this identity is present", without checking that the value is fresh, was sent over a protected channel, and cannot be reused elsewhere.

Impact follows from privilege. A weak user account may expose email and files. A weak administrative account on a network device can change routing or firewall rules, which enables traffic redirection, interception, and wider compromise. A weak service account may allow lateral movement to many hosts.

---

## 7. Detection

Detection combines protocol auditing, log analysis, and traffic inspection.

### 7.1 Wireshark and TShark

```text
ftp.request.command == "USER" || ftp.request.command == "PASS"
http.authorization
snmp.community
tls.handshake.version < 0x0304
```

The first two filters expose cleartext credentials. `snmp.community` shows the community string. The version filter highlights TLS versions below 1.3; note that TLS 1.2 is still acceptable when configured correctly, so this is an inventory filter rather than an alert by itself.

```bash
# Purpose: inventory Services and credential-bearing protocols in a lab capture.
tshark -r lab-capture.pcapng -q -z io,phs
```

The `-z io,phs` option prints a protocol hierarchy statistics tree, showing which protocols are present and how many packets each contributed. It needs no privileges and gives a fast answer to "is anything speaking Telnet here?"

### 7.2 Zeek

Zeek logs authentication events at a high level. In `ftp.log` each command appears with its argument; in `http.log` the `Authorization` header may be recorded depending on configuration. A script that flags an absent second factor is not something a network sensor can know, so detection of missing MFA belongs in identity logs rather than packet logs. What Zeek can detect is the protocol weakness.

```zeek
@load base/protocols/snmp

event zeek_init()
{
    Notice::register_policy_hook(function(n: Notice::Info)
    {
        if ( n$note == SNMP::Community_String && /public|private/ in n$msg )
            return Notice::ACTION_LOG;
    });
}
```

This sketch shows the idea: route a notice about a well-known community string to the log. The exact notice name and fields vary by Zeek version, so verify against the installed documentation before using it. That uncertainty is stated deliberately rather than presented as verified.

### 7.3 Suricata

```suricata
alert udp any any -> any 161 (msg:"LAB SNMP default community public"; content:"public"; depth:16; sid:1000301; rev:1;)

alert tcp any any -> $HOME_NET 23 (msg:"LAB Telnet session observed"; flow:to_server; sid:1000302; rev:1;)
```

The first rule matches the string `public` early in an SNMP packet; it is a starting point that will need tuning because the community string can appear at different offsets. The second alerts on any Telnet traffic toward the protected network. Validate both with `suricata -T` and replay a lab PCAP before deploying.

### 7.4 Log-based detection

- Identity provider logs: failed-then-successful sequences, impossible travel, authentication from new devices, and privileged accounts without MFA.
- Windows Security logs: event 4624 for successful logons with logon type 3 for network access, event 4625 for failures, and event 4656 or 4663 for sensitive object access.
- Network device logs: successful administrative login from an unexpected source, configuration changes, and use of default accounts.
- Configuration audits: automated checks that no device retains a manufacturer default credential.

---

## 8. Prevention and Mitigation

1. Eliminate cleartext authentication protocols. Replace Telnet with [[SSH]], FTP with SFTP or FTPS, HTTP Basic with [[HTTPS]], and SNMPv1 or v2c with SNMPv3.
2. Enforce MFA for all remote and privileged access, preferring phishing-resistant methods.
3. Change default credentials during commissioning and verify with an audit. Remove or disable unused accounts.
4. Use long, unique passwords or passphrases and a password manager. Follow NIST SP 800-63B guidance: favour length, avoid forced composition rules and frequent rotation, and screen against known-compromised values.
5. Throttle authentication attempts and use progressive delay or lockout with careful operational design. Avoid lockout settings that let an attacker deny service to users.
6. Prefer public-key or certificate authentication over shared secrets. This applies to [[SSH]], 802.1X, and service-to-service authentication.
7. Centralise identity so access can be revoked in one place and MFA policy applied consistently. See `11-Identity-and-Access-Management/` (path text).
8. Separate privileged accounts from daily-use accounts and restrict where they may log in.
9. Monitor and alert on the abnormal behaviours listed in section 5.
10. Rotate any credential that may have been exposed, and review whether it was reused elsewhere.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04, Windows Server 2022, Cisco IOS 15.x in Packet Tracer or GNS3, Nmap 7.9x, Wireshark 4.x. Use `192.168.56.0/24` and dummy credentials only.

1. Snapshot the lab VMs and confirm host-only networking.
2. Stand up a lab FTP service with `labuser` / `Lab-Only-Password-123` and confirm the credential is visible in a capture, as shown in `[[Password-Sniffing]]`.
3. Replace FTP with SFTP using [[SSH]] keys, and confirm the capture now shows an encrypted channel with no password.
4. On a lab Cisco router, set a non-default enable secret and restrict VTY access to the management subnet with an access control list. Verify with a login from the management VM and a refused login from another VM.
5. Audit the lab with `nmap -sV --script banner 192.168.56.0/24` against your own hosts only, and list any service still offering cleartext authentication.
6. Write the Suricata rule from section 7.3, replay the capture, and confirm an alert for the cleartext service before the change and no alert after.
7. Clean up: remove the lab accounts, restore snapshots, and delete captures containing the dummy credential.

> [!warning]+ Access-affecting changes
>
> Changing an enable secret or applying an access control list to VTY lines can lock you out of a device. Keep a console connection, verify the new credential before saving the configuration, and have a snapshot or rollback configuration ready. Never apply these changes to a device you do not own.

---

## 10. Limitations and Misconceptions

- MFA reduces risk but does not eliminate session token theft or approval fatigue.
- A strong password policy does not fix a protocol that transmits the password in the clear.
- Mobility and convenience sometimes force a trade-off; document any exception and compensate with network segmentation and monitoring.
- Detection of missing MFA requires identity-provider telemetry, not network traffic. A packet sensor cannot know whether a second factor was required.
- Default credential scans against systems you do not own are unauthorized. Restrict audits to inventory you are responsible for.

---

## References

- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017 (revision 3, 2024). Accessed 2026-11-23.
- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF, July 2005. Accessed 2026-11-23.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF, December 2005. Accessed 2026-11-23.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF, May 2011. Accessed 2026-11-23.
- [RFC 5247: Extensible Authentication Protocol (EAP) Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — IETF, August 2008. Accessed 2026-11-23.
- [MITRE ATT&CK, Valid Accounts, T1078](https://attack.mitre.org/techniques/T1078/) — MITRE, current. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
