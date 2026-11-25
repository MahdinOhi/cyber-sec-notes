---
title: NTLM
aliases:
  - NT LAN Manager
  - Windows NTLM Authentication
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NTLM

> [!info]+ Key idea
> NTLM is a legacy Windows challenge-response authentication protocol that still supports local and fallback logons, but its lack of mutual authentication and its reliance on password-derived hashes make relay and cracking attacks practical.

## 1. Fundamentals

NTLM stands for NT LAN Manager. It is a family of challenge-response protocols used by Windows for authentication when Kerberos is unavailable. Common cases include local accounts,authentication to an IP address, workgroup environments and legacy applications that require it.

The protocol uses a password-derived hash rather than the password itself. The client does not send the hash over the network. Instead it uses the hash as a key to encrypt a server-supplied challenge. The server checks the result against its own calculation or forwards it to a domain controller.

There are three main versions. LM is the oldest and is obsolete. NTLM version 1 improved the hashing but remains weak. NTLM version 2 added a client challenge and stronger key derivation and is the only version that should be accepted today. Windows can be configured to refuse LM and NTLMv1 responses.

NTLM does not provide mutual authentication by default. The server verifies the client, but the client does not cryptographically verify the server. This is the core reason NTLM relay attacks work: an attacker can position themselves as a man in the middle and forward the response to a real server.

> [!note]+ Hash as credential
> Because NTLM uses a password-derived hash as the secret, an attacker who obtains that hash can authenticate without knowing the password. This is called pass-the-hash.

## 2. Technical Internals

The NTLM exchange uses three messages. The client sends a negotiate message that lists supported options. The server replies with a challenge, which is a random number. The client computes a response using the NT hash as a key and sends an authenticate message that includes the response and information such as the user name and workstation name.

In NTLMv2 the client also contributes its own challenge and a timestamp. The response is computed from a value that combines the server challenge, the client challenge and other data. This design makes simple replay harder and prevents the server from choosing a challenge that leaks information.

The server validates the response. For a local account it uses the verifier from the local Security Accounts Manager database. For a domain account it forwards the verification to a domain controller through the Netlogon secure channel. The result determines whether LSASS builds a token for the session.

NTLM has an optional integrity feature called NTLMv2 session security, which can sign and seal traffic. SMB signing uses this to protect against relay. When SMB signing is required on both client and server, a relay attacker cannot complete the session because they cannot produce valid signatures. Extended Protection for Authentication binds the authentication to the TLS channel and prevents relay across connections.

LM hashes are particularly weak. The password is uppercased, truncated to fourteen characters and split into two seven-character halves. Each half is used as a key to encrypt a fixed constant. Modern Windows does not store LM hashes by default, but a machine configured to send LM responses can still expose them.

```mermaid
flowchart TD
    A["Client sends negotiate message"] --> B["Server generates random challenge"]
    B --> C["Client computes response with NT hash"]
    C --> D["Client sends authenticate message"]
    D --> E{"Local or domain account"}
    E --> F["SAM verifies local verifier"]
    E --> G["Domain controller verifies via Netlogon"]
    F --> H{"Response matches"}
    G --> H
    H --> I["Authentication fails"]
    H --> J["LSASS builds token"]
    J --> K["Session established"]
```

The diagram shows where the hash is used. It never crosses the network, but it is used as a key. An attacker who captures the response can relay it, and an attacker who steals the hash can compute a fresh response.

## 3. Security Analysis

NTLM has three major weaknesses. First, it lacks mutual authentication by default, which enables relay. Second, the verifier is password-equivalent, so theft enables pass-the-hash. Third, the response can be captured and attacked offline if the encryption is weak or the password is guessable.

Relay attacks are the most common. An attacker intercepts an NTLM authentication attempt and forwards it to a target where the same credentials are valid. If signing is not required, the attacker establishes an authenticated session without ever knowing the password. Tools that automate this are widely available. Defences include SMB signing, LDAP signing, Extended Protection for Authentication and disabling NTLM where it is not needed.

Pass-the-hash works because the NT hash is the credential. Credential Guard and LSA protection reduce hash exposure in memory. Unique local administrator passwords prevent a hash from one machine working elsewhere. See [[SAM-Database]] and [[Credential-Guard]].

Downgrade attacks force a client to use an older protocol. If a server advertises only LM or NTLMv1, some clients will comply. Setting the LmCompatibilityLevel policy to require NTLMv2 and refuse LM prevents this. Audit events can reveal servers that still request weak responses.

> [!warning]+ NTLM is not encrypted authentication
> NTLM protects the password hash in transit through challenge response, but it does not authenticate the server and it does not sign traffic unless additional features are configured. Treat it as a legacy compatibility protocol.

## 4. Practical Implementation

These commands inspect NTLM policy safely. They do not capture or compute credentials.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LmCompatibilityLevel'
```

Get-ItemProperty reads a single registry value. The Name parameter selects LmCompatibilityLevel, which controls which NTLM versions clients accept and send. A value of 5 means send NTLMv2 responses only and refuse LM and NTLMv1. A missing value means the system default applies. This command is read-only.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' -Name 'RequireSecuritySignature' -ErrorAction SilentlyContinue
```

Get-ItemProperty reads the SMB server signing setting. ErrorAction with SilentlyContinue handles a missing value. A value of 1 means SMB signing is required. This is a key relay defence. Do not change it in production without testing legacy clients.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters' -Name 'RequireSecuritySignature' -ErrorAction SilentlyContinue
```

This reads the SMB client signing requirement. Both sides matter because a relay attacker exploits whichever connection is unsigned.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4776 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the Security log. Identifier 4776 records credential validation, commonly NTLM. MaxEvents limits output. This is a read-only query that requires auditing to be enabled.

```powershell
Get-Command Get-ItemProperty -Syntax
```

Get-Command prints syntax for Get-ItemProperty so you can confirm how to use Name and Path in audit scripts.

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Domain, PartOfDomain
```

Get-CimInstance queries domain membership. A machine that is not part of a domain will rely on local accounts and therefore on NTLM for many operations.

> [!important]+ Policy changes
> The commands above only read configuration. Enforcing signing or disabling NTLM can break legacy applications. Test in a lab and roll out through Group Policy in stages.

## 5. Advanced Topics

NTLMv2 response computation uses HMAC-MD5 over a blob that includes the server challenge, a client challenge, a timestamp and target information. The design prevents a malicious server from replaying a challenge to obtain a useful response for another server. It does not fix relay, because a relayed response is valid for the same target.

Extended Protection for Authentication binds authentication to the transport channel through channel binding tokens. If an attacker terminates a TLS connection and relays the credentials to another server, the channel binding values will not match and authentication fails. This is an important defence for IIS, Exchange and LDAP over TLS.

Credential Guard changes NTLM behaviour on protected hosts. When enabled, NTLM-derived secrets used for single sign-on are kept in an isolated process, so a dump of normal LSASS does not yield them. NTLM still works, but it is harder to steal the material locally.

Microsoft has announced plans to disable NTLM by default in future Windows releases. Administrators should treat this as a migration deadline. Inventory NTLM usage through events 4776 and 4769, identify applications that depend on it, and move them to Kerberos or certificate-based authentication. Verify current timelines from official Microsoft documentation before planning.

For detection, monitor NTLM authentication from unusual sources, logon type 10 remote interactive events, and service accounts authenticating to multiple hosts. [[Windows-Event-Log-Analysis-PS]] builds queries for these patterns.

## 6. Relay and Downgrade Worked Example

A user connects to a file server using a workstation application that does not support Kerberos. The client sends a negotiate message listing NTLM. The server replies with a random challenge. The client computes a response using the NT hash derived from the user's password and sends the authenticate message. The server forwards the challenge and response to a domain controller, which verifies them and returns a result.

An attacker who can intercept this exchange can act as a man in the middle. Instead of connecting directly to the file server, the victim connects to the attacker. The attacker forwards the negotiate message to the real server, receives its challenge and passes that challenge back to the victim. The victim computes a valid response, which the attacker forwards to the real server. The server accepts it because the response is genuine. The attacker now has an authenticated session without knowing the password.

This works because NTLM does not authenticate the server by default. SMB signing stops it. When signing is required, the attacker cannot produce valid signatures for messages after authentication because they do not have the session key material. Extended Protection for Authentication adds channel binding so that a relay to a different transport channel fails.

Downgrade is the second common path. A malicious server can advertise only LM or NTLMv1, and some clients will respond with the weaker protocol. The LmCompatibilityLevel setting controls this. A value of 5 requires NTLMv2 responses and refuses LM and NTLMv1. Legacy systems that cannot send NTLMv2 must be identified before enforcement.

Pass-the-hash is different from relay. An attacker who has already obtained the NT hash can compute a fresh response for any challenge without interacting with the victim. Credential Guard and LSA protection reduce hash exposure in memory. Unique local administrator passwords prevent a hash captured on one machine from working elsewhere.

NTLM is still used for local accounts because there is no domain KDC to issue tickets. It is also used when a service is addressed by IP address rather than by name, because service principal names are normally based on names. Environments that plan to disable NTLM must inventory these cases first.

## 7. Verification Steps

Read LmCompatibilityLevel on a lab machine and confirm the value matches policy. Check SMB signing on both server and client with Get-ItemProperty on the LanmanServer and LanmanWorkstation parameters keys. A value of 1 means signing is required.

Review event 4776 to see which accounts still use NTLM validation. A sudden increase after a policy change indicates an application that fell back. Compare with events 4768 and 4769 to see the balance between Kerberos and NTLM in the environment.

> [!warning]+ Test before disabling
> Disabling NTLM globally can break local account access and legacy applications. Move to audit and inventory first, then restrict in phases.

## Summary

NTLM is a challenge-response protocol used for local and fallback authentication. It uses a password-derived hash as the credential and lacks server authentication by default. Relay, pass-the-hash and downgrade are the main risks. Require NTLMv2, enable signing and Extended Protection, and move to Kerberos where possible.

## Cross-Links

- [[Kerberos-Windows]] is the preferred domain protocol.
- [[SAM-Database]] stores the local verifier NTLM uses.
- [[Credential-Guard]] reduces verifier exposure in memory.
- [[Security-Baselines-Windows]] covers policy enforcement.

## References

- [NTLM overview](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/ntlm-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [NTLM security policy settings](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-minimum-session-security-for-ntlm-based-connections) — Microsoft. 2026. Accessed 2026-11-25.
- [Extended Protection for Authentication](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/extended-protection-for-authentication-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [RFC 2743 GSS-API](https://www.rfc-editor.org/rfc/rfc2743) — IETF. 1999. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
