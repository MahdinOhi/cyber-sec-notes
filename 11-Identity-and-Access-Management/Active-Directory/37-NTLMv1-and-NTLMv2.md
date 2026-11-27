---
title: NTLMv1 and NTLMv2
module: Identity and Access Management
category: Active Directory - NTLM and GPO
difficulty: Intermediate
tags:
  - active-directory
  - authentication
  - ntlm
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-NLMP
---

# NTLMv1 and NTLMv2

> [!info]+ Key idea
>
> NTLMv1 uses weak DES-based responses and only the eight-byte server challenge, while NTLMv2 adds a client nonce, a timestamp, and HMAC-MD5 over structured data. The version difference decides how quickly a captured exchange can be guessed offline.

## Introduction

The NTLM family has two versions that matter in practice: NTLMv1 and NTLMv2. Understanding the difference is essential for two reasons. First, the version decides how resistant a captured exchange is to offline password guessing. Second, the negotiation flags decide which version is used, and a misconfigured system can be forced or tricked into the weaker one.

This note builds on [[36-NTLM-Fundamentals]]. It explains how each version constructs its response, what the flags do, how downgrade works, and how to measure and enforce version use in a lab. It does not implement cryptographic primitives from scratch. Use maintained libraries and real Windows systems for any experimental work.

## Why Versions Exist

NTLMv1 was designed when threats were different. Its response construction relies on DES, an old block cipher with a small key space in this usage. NTLMv2 was introduced to fix specific weaknesses. It uses HMAC-MD5, includes data chosen by the client, and binds the response to the target name. The goal was to make simple capture-and-crack attacks much harder and to provide a path to extended session security features such as signing and sealing.

> [!important]+ Version names in the wild
>
> You may see the terms NetNTLMv1 and NetNTLMv2 in security tools. They refer to the same version distinction applied to captured network exchanges. TheLM hash is a separate, older value and should not be confused with either version.

## NTLMv1 Response Construction

NTLMv1 derives a response from the NT hash and the eight-byte server challenge. At a high level, the NT hash is split into three seven-byte pieces. Each piece is used as a DES key to encrypt the challenge. The three results are concatenated into a 24-byte response.

The important properties are these.

- The only fresh input from the server is an eight-byte challenge.
- The computation is fast and highly parallelizable.
- The same NT hash produces predictable results for the same challenge, which enables precomputation attacks.
- There is no client nonce and no timestamp, so there is no freshness from the client side.

NTLMv1 also has a variant called NTLM2 Session Response. This mode was added as an interim improvement. It uses an extra client nonce in a way that changes the session key handling, but it still carries the older response structure in many implementations. It is not a substitute for NTLMv2.

Because DES keys derived from a password hash have limited entropy in each piece, an attacker with captured NTLMv1 responses can use specialized hardware and precomputed tables to recover passwords very quickly. This is the main practical reason to eliminate NTLMv1.

## NTLMv2 Response Construction

NTLMv2 keeps the three-message flow but changes the client response. The client builds a structure that includes a timestamp, a client nonce, the target name, and other fields. It computes an HMAC-MD5 using a key derived from the NT hash over that structure. The result is the NT proof string. The client then combines this with the server challenge to form the final response sent in the Type 3 message.

The added elements change the security properties.

- The client nonce means two authentications with the same password and challenge produce different responses. Precomputed tables against the server challenge alone no longer work.
- The timestamp gives the server a way to detect very old responses in some configurations, although NTLMv2 does not provide strong replay protection by itself.
- The target name binds the response to a specific server or domain, which helps against cross-target reuse.
- HMAC-MD5 is stronger than the DES construction in NTLMv1, though MD5 is still considered obsolete for new designs.

The extra data in the response also makes captured values larger. In packet captures you will see a longer NT response field and a separate LM response field that is often set to a disabled value rather than a real LM response.

## Comparison Table

| Property | NTLMv1 | NTLMv2 |
|---|---|---|
| Core response primitive | DES encryption of challenge | HMAC-MD5 over structured blob |
| Client nonce | No | Yes |
| Timestamp | No | Yes |
| Target binding | Weak | Included in blob |
| Offline guessing resistance | Very low | Low to moderate |
| Replay protection | Server challenge only | Challenge plus client data |
| Recommended use | Never | Acceptable only when Kerberos is impossible |
| Flag controlling it | Negotiate NTLM | Negotiate Extended Session Security or Negotiate NTLM2 |

## Negotiation Flags

Flags are negotiated in the Type 1 and Type 2 messages. The client lists what it supports; the server selects. The most important flags for version selection are the following.

- `Negotiate Unicode`: use Unicode strings for names.
- `Negotiate OEM`: use original equipment manufacturer string encoding, older behavior.
- `Negotiate NTLM`: allow NTLM authentication at all.
- `Negotiate Extended Session Security`: request the stronger session security features and NTLMv2 behavior.
- `Negotiate NTLM2 Key`: request NTLM2 session response behavior.
- `Negotiate Always Sign`: require message signing.
- `Negotiate Target Type`: include the target name type in the challenge.

A server that does not set `Negotiate Extended Session Security` can cause a client that supports NTLMv2 to fall back. A client can also be influenced by a malicious server that advertises only weak options. This is the basis of downgrade attacks observed in adversary-in-the-middle scenarios.

## Downgrade Behavior

A downgrade attack makes two systems use a weaker protocol than both support. In NTLM, an attacker positioned between client and server can alter the Type 2 challenge to remove the flag that requests extended session security. If the client accepts, it may produce an NTLMv1 response. The attacker can then crack that response offline much faster.

> [!warning]+ Downgrade matters even with strong passwords
>
> A strong password reduces risk but does not remove it. A downgrade to a weak construction plus a large precomputation effort can still expose a password. Enforce NTLMv2 at policy level so negotiation cannot silently fall back.

The Windows policy `Network security: LAN Manager authentication level` controls this. The recommended setting in modern environments is `Send NTLMv2 response only. Refuse LM and NTLM`. This makes the client refuse to answer challenges that request the older versions, and it makes the server reject older responses. Set it through Group Policy in a lab and verify with the registry value it writes.

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LmCompatibilityLevel |
  Select-Object LmCompatibilityLevel
```

Purpose: read the current LAN Manager compatibility level on a lab machine. Prerequisites: local administrator rights on an isolated lab host. The value `5` corresponds to `Send NTLMv2 response only. Refuse LM and NTLM`. Expected output: a single numeric property. If the property is missing, the default applies. Do not run this on production systems without change approval.

## Setting the Policy in a Lab

The following commands configure a lab server and client to use only NTLMv2. Use them only inside your isolated Windows domain.

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LmCompatibilityLevel -Value 5
Restart-Computer
```

Purpose: force NTLMv2-only behavior. Prerequisites: an isolated lab domain, local administrator rights, and a maintenance window. The command writes the compatibility level to the local security authority settings and restarts the host so the change takes effect. Expected result: a reboot and subsequent NTLM exchanges using NTLMv2. Common error: an access denied message means the shell is not elevated. Limitation: this setting does not stop NTLM use, it only raises the version. Pair it with Kerberos configuration and NTLM auditing.

## Observing Version Differences in Wireshark

Capture authentication in a lab and inspect the NTLMSSP Type 3 message. Focus on response lengths and the presence of extended session security flags.

```text
ntlmssp && ntlmssp.messagetype == 0x00000003
```

The display filter shows only the Authenticate messages. In NTLMv1 the NT response is typically 24 bytes. In NTLMv2 it is longer because it contains the structured blob. Expand the `NTLM Response` fields and look at the flags in the earlier Negotiate and Challenge packets to see which version was selected.

Expected output format: a short packet list with one or more Type 3 messages. Error handling: if no packets match, confirm the capture filter is `ntlmssp` first and that authentication actually occurred. Security note: never publish captures that contain real credentials or real internal names. Lab captures with synthetic accounts are acceptable for study.

## Offline Guessing: Why the Difference Matters

An attacker who captures a response can test password guesses without further network access. The cost per guess depends on the version.

- NTLMv1: each guess is a small number of DES operations. Specialized hardware can test enormous numbers of guesses. Precomputed tables target the fixed challenge space.
- NTLMv2: each guess is an HMAC-MD5 over a longer blob with a per-authentication client nonce. Precomputation against the server challenge alone does not help. Guessing is still possible but costs more per candidate and cannot reuse tables across sessions.

This is not a claim that NTLMv2 is strong against a weak password. A short or common password will still be recovered. The correct conclusion is that NTLMv2 removes the worst structural weakness of NTLMv1 while keeping the same protocol flow.

## Extended Session Security

Extended Session Security is a set of behaviors tied to the `Negotiate Extended Session Security` flag. It includes stronger session key handling and support for signing and sealing. Signing protects message integrity, which helps against relay because a relayed session cannot easily produce valid signatures without the session key.

> [!note]+ Signing breaks many relay paths
>
> SMB signing is one of the most effective defenses against NTLM relay. When both client and server require signing, an attacker who relays the authentication cannot read or modify subsequent traffic. Enable it in a lab and observe the change in behavior.

Sealing provides confidentiality for the session. In many deployments signing is the practical control because it is simpler to enable and broadly supported.

## Detection Sources

Defenders can detect weak version use and downgrade attempts from several sources.

1. Windows NTLM operational log on domain controllers, events 8001 through 8004, which record NTLM authentications and the version-related details of the exchange.
2. Security log event 4624 on member servers, where the authentication package field shows `NTLM` or `Negotiate`.
3. Network monitoring with Wireshark or a sensor that parses NTLMSSP flags and response lengths.
4. Sysmon events for process creation and network connection, useful for tying an authentication to a process on the client.
5. Domain controller event 4776 for credential validation, useful for correlating a server-side authentication back to the domain.

Build detections around anomalies: NTLM from a server that normally uses Kerberos, a sudden drop in extended session security flags, or an unexpected increase in NTLMv1 responses. A single event is rarely conclusive; correlate source host, account, and process.

## Incident Response

If weak NTLM use is confirmed, take these steps in order. Identify the client and server pair and the account involved. Preserve the NTLM operational log and relevant Security logs. Determine whether the traffic was generated by a legitimate legacy application or by an attacker positioned in the middle. If an attacker is suspected, check the client for adversary-in-the-middle indicators and process creation events. Rotate the affected account password because a captured response may have been cracked. Then remediate the configuration by enforcing NTLMv2 and enabling signing.

## Safe Lab Exercise

Build an isolated Windows domain with one domain controller, onemember server, and one client using synthetic accounts. Enable NTLM auditing on the domain controller. Set the LAN Manager compatibility level to 3 on one client to allow older responses and to 5 on another. Capture authentication with Wireshark from each client and compare the negotiated flags and response lengths. Confirm that the level 5 client refuses a challenge that requests older versions. Then set both to level 5 and enable SMB signing. Re-capture and confirm that NTLMv2 is used. Record only the flag names and response lengths, never the raw response bytes.

## Summary

NTLMv1 and NTLMv2 share the three-message flow but differ sharply in response construction. NTLMv1 uses DES over the server challenge and is dangerously weak. NTLMv2 adds a client nonce, timestamp, and HMAC-MD5, which removes precomputation against the challenge alone. Negotiation flags decide which version is used, so policy enforcement matters as much as client support. Enforce NTLMv2, enable signing, audit use, and move to Kerberos wherever possible.

## Downgrade Mechanics in More Detail

A downgrade attack is possible because the client trusts the server's advertised flags. The Type 2 challenge contains the flags the server selected from the client's Type 1 list. An attacker in the middle can clear the bit that signals extended session security. If the client is willing to negotiate down, it produces the older response. The attacker then tests guesses offline against a construction that is much cheaper to attack.

The practical consequence is that client support for NTLMv2 is not enough. The server must also refuse weaker responses. The `LmCompatibilityLevel` value on each system controls both sides of the exchange. Level 5 means send NTLMv2 only and refuse LM and NTLM. Level 3 sends NTLMv2 but may accept older responses from a server. A domain that mixes levels produces inconsistent behavior, which is why a lab should test each level separately.

Another downgrade path involves the flag that requests NTLM2 session response. This mode was introduced as an interim improvement and can appear in captures where full NTLMv2 is not negotiated. It is not equivalent to NTLMv2 and should not be treated as a secure endpoint.

> [!warning]+ Do not rely on negotiation alone
>
> A protocol that negotiates security can be influenced by the party that controls the negotiation. Enforce the version through policy so that a malicious server cannot select a weaker mode.

## Reading Version Information in Captures

The most reliable indicators in a capture are response length and flag values. NTLMv1 produces a 24-byte NT response derived from DES operations. NTLMv2 produces a longer response that contains a structured blob with a timestamp, a client nonce, and the target name. The LM response field is also informative: a disabled value suggests modern configuration, while a populated value suggests LM compatibility.

In Wireshark, expand the Type 1 message and read the negotiated flags. Look for `Negotiate Extended Session Security` and `Negotiate NTLM2 Key`. Expand the Type 2 message and check which flags the server kept. If the client requested extended security but the server cleared it, investigate whether a real legacy server or an attacker is responsible.

Create a lab table with these columns: client, server, requested flags, granted flags, NT response length, and inferred version. Fill it from two lab scenarios, one with level 3 and one with level 5. The exercise makes negotiation behavior concrete.

## Why HMAC-MD5 Was an Improvement

HMAC is a keyed hash construction. It combines a secret key with a message in a way that resists several classes of attack that affect plain hashes. Using HMAC-MD5 over a blob that includes a client nonce means the same password and the same server challenge produce different responses on different attempts. Precomputed tables built against the challenge alone are no longer useful.

MD5 itself is considered obsolete for new cryptographic designs. In HMAC construction it has historically been more resilient than as a plain hash, but modern systems should prefer stronger primitives. The lesson is not that NTLMv2 is modern. The lesson is that NTLMv2 removed the worst structural problem of NTLMv1 while keeping compatibility.

For a broader treatment of hash design, see the cryptography domain by path text in the vault. Do not implement these primitives from scratch in production examples.

## Compatibility Testing Matrix

Before changing the compatibility level in an environment, test the following application classes in a lab.

- File and print access from domain-joined clients.
- Legacy applications that call the Windows authentication APIs directly.
- Services that use local accounts on member servers.
- Remote access and virtual desktop infrastructure.
- Line-of-business applications that use integrated authentication over HTTP.
- Cross-domain and workgroup access.

For each class, record whether NTLMv2 succeeds and whether any workflow fails. A failure that appears after enforcement is evidence that the inventory missed something. Return to audit mode, fix the dependency, and retest.

## Incident Scenario

Consider a synthetic incident. An attacker positions between a lab client and a legacy server and clears the extended session security flag. The client produces a response using the older construction. The attacker captures it and tests guesses offline. Because the lab account uses a short password, the guess succeeds within the exercise window. The attacker then uses the recovered password to authenticate elsewhere.

The defensive review identifies three failures: the client allowed a downgrade, the server accepted the older response, and the password was weak. The remediation addresses all three. Set the compatibility level to 5, enable signing, and use a long password. Then repeat the exercise and confirm the attacker cannot obtain a usable response. This scenario shows why layered controls matter.

## Common Mistakes and Misconceptions

- NTLMv2 makes NTLM safe. It improves response construction but keeps the lack of mutual authentication.
- Extended Session Security is the same as signing. It enables stronger session behavior, but signing must still be configured and negotiated.
- A client that supports NTLMv2 always uses it. Negotiation can select a weaker mode if the server requests it.
- LM responses are harmless because LM is disabled. A populated LM response field is a finding worth investigating.
- The compatibility level affects only the client. It also controls what a system accepts as a server.

## Advanced Consideration: Mixed Functional Levels

Older domains and legacy member servers may not support every flag. In a mixed environment, a phased approach works best. Inventory first, then raise the compatibility level on clients, then on servers, and finally on domain controllers. At each phase, read the NTLM operational log and check for failures. Keep a rollback plan for each phase. Never change the entire fleet at once.

## Summary of Key Takeaways

NTLMv1 uses DES over the server challenge and is very weak. NTLMv2 adds a client nonce, timestamp, and HMAC-MD5 over structured data. Negotiation flags decide the version, so policy enforcement prevents downgrade. Verify versions in Wireshark by flags and response length. Test compatibility before enforcement, and treat NTLMv2 as a temporary compatibility measure rather than a final state.

## Detailed Response Construction

To understand why the versions differ, follow the inputs to each response. In NTLMv1 the client has two inputs: the NT hash of the password and the eight-byte challenge from the server. The hash is split into three seven-byte pieces. Each piece is used with DES to encrypt the challenge. The results are concatenated. Because DES in this construction uses only seven meaningful bytes per key, each piece has limited entropy. Specialized hardware can test large numbers of candidates, and because the challenge is the only variable, precomputed tables are effective.

NTLMv2 changes the inputs. The client builds a blob containing a structure version, a timestamp, a client-generated nonce, the target name, and several reserved fields. It derives a key from the NT hash and computes HMAC-MD5 over the challenge concatenated with the blob. The final response includes the blob and the computed value. The server can recompute the same value because it holds the account hash and knows the challenge it issued.

Three differences matter operationally. First, the client nonce makes every response unique, so a table built for one session cannot be reused. Second, the timestamp gives the server a way to notice stale responses in some implementations. Third, the target name binds the response to a particular server, which limits cross-target reuse. None of these changes makes a weak password safe, but together they remove the worst properties of the older construction.

## Negotiation Walkthrough

Read a capture as a conversation about capabilities. The client lists what it can do in Type 1. The server chooses in Type 2. The client then obeys the server's choice in Type 3.

1. The client sets `Negotiate Unicode`, `Negotiate NTLM`, and `Negotiate Extended Session Security`.
2. The server reads those flags. If the server supports them, it repeats them in Type 2 and includes a challenge.
3. If the server is old or misconfigured, it clears the extended security bit.
4. The client, if willing to fall back, produces the older response. If policy forbids fallback, the client rejects the exchange.
5. The attacker or legacy server learns which behavior the client accepts.

This is why the `LmCompatibilityLevel` value is a security control rather than a compatibility toggle. Level 5 makes the client refuse to produce the older response. It also makes the system reject older responses from others. Level 3 only controls what the client sends and may still accept a weak response. In a lab, compare behavior at both levels.

## Extended Lab Exercises

### Exercise A: Force a Downgrade in the Lab

Use a lab tool that can modify the Type 2 flags. Place it between a lab client and a lab server. Clear the extended session security bit and observe which response the client produces. Repeat with the client policy set to level 5. Record the event results on both systems. Use only synthetic accounts and keep the activity inside the lab.

### Exercise B: Response Length Comparison

Capture two authentications, one at level 3 and one at level 5. In Wireshark, expand the Type 3 messages and record the NT response length in each. Explain the difference using the response construction described above. Confirm that the LM response field is not carrying real data.

### Exercise C: Compatibility Matrix

Build a table of five lab application classes and test each at both compatibility levels. For each class, record success or failure and the NTLM version observed. Identify which classes require remediation before enforcement. This matrix is the evidence base for a real reduction project.

## Large-Scale Deployment

Raise compatibility levels in phases. Inventory clients and servers first. Move clients that have no legacy dependencies to level 5. For servers that must support older clients, isolate them and plan replacement. Use the domain controller NTLM operational log to detect remaining weak versions after each phase. Document exceptions with an owner and an expiry date. Review them quarterly.

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft. Accessed 2026-11-27.
- [Network security: LAN Manager authentication level](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level) — Microsoft. Accessed 2026-11-27.
- [Microsoft Security Advisory: NTLM and NTLMv2](https://learn.microsoft.com/en-us/windows/win32/secauthn/ntlm) — Microsoft Learn. Accessed 2026-11-27.
- [NTLM Extended Protection for Authentication](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/extended-protection-for-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) — MITRE. Accessed 2026-11-27.
- [Wireshark: NTLMSSP](https://www.wireshark.org/docs/dfref/n/ntlmssp.html) — Wireshark. Accessed 2026-11-27.
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
