---
title: NTLM Relay Fundamentals
aliases:
  - SMB Relay
  - NTLM Challenge-Response Relay
tags:
  - network-security
  - credential-attacks
  - ntlm
  - active-directory
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# NTLM Relay Fundamentals

> [!info]+ Key idea
>
> NTLM relay does not crack a password. The attacker stands between a client and a server, forwards the three NTLM messages, and uses the client's own response to authenticate to a target the client did not intend to reach. The attack fails when the target requires SMB signing or when authentication is bound to the client's channel with Extended Protection for Authentication.

> [!note]+ Prerequisites
>
> Read `[[Credential-Replay]]`, `[[Weak-Authentication]]`, and `[[Man-in-the-Middle-Attacks]]` first, plus `[[ARP-Spoofing]]` and `[[DNS-Spoofing]]` for how the on-path position is obtained. Active Directory material and identity policy are planned in `11-Identity-and-Access-Management/` and are referenced here as path text only. All examples are confined to an isolated lab.

---

## 1. What NTLM Relay Is

NTLM relay is an adversary-in-the-middle attack against the NT LAN Manager authentication protocol. The attacker relays authentication messages between a client that is willing to authenticate and a server that will accept NTLM. From the server's point of view, the attacker has proved knowledge of the user's secret. From the client's point of view, it has authenticated to a service it believes is legitimate.

The defining feature is that the attacker never obtains the plaintext password and usually never obtains the password hash either. The attacker only forwards messages at the right time. This distinguishes relay from pass-the-hash, described in `[[Credential-Replay]]`, where the attacker holds the derived key and computes responses independently.

NTLM is specified by Microsoft in MS-NLMP, not in an IETF RFC. RFC 4178 defines SPNEGO, which can carry NTLM, and RFC 4757 defines RC4-HMAC Kerberos encryption types used by Microsoft Windows; neither defines NTLM itself. Stating this precisely avoids a common documentation error.

---

## 2. The NTLM Challenge-Response Protocol

### 2.1 Why challenge-response exists

Sending a password over the network exposes it to sniffing. Challenge-response avoids this: the server sends a random number, called a challenge or nonce, and the client proves knowledge of a secret by computing a response from that challenge. An observer who records the exchange cannot reuse the same response later, because the next challenge will be different.

The security depends on three properties.

- The challenge must be fresh and unpredictable. A predictable challenge allows precomputation.
- The response must not reveal the secret. It should be a one-way function of the secret and the challenge.
- The client must be talking to the real server. This is the property NTLM does not enforce by default, and it is what makes relay possible.

### 2.2 The three messages

| Step | Message | Direction | Important fields | Purpose |
|---|---|---|---|---|
| 1 | NTLM Negotiate (Type 1) | Client to server | Flags, domain, workstation | Announces supported features |
| 2 | NTLM Challenge (Type 2) | Server to client | Target name, 8-byte challenge, flags | Supplies fresh nonce and server identity hints |
| 3 | NTLM Authenticate (Type 3) | Client to server | Domain, user, workstation, LM response, NT response, encrypted session key | Proves knowledge of the secret |

The message begins with the ASCII signature `NTLMSSP` followed by a message type field. This signature is what Wireshark and Suricata match on. The LM and NT response fields contain the proof. In NTLMv1 the NT response uses DES-based computation over the challenge; in NTLMv2 the response uses HMAC-MD5 with the challenge, a client-generated challenge, and a blob containing a timestamp and other data. NTLMv2 is substantially stronger against offline cracking and precomputation, but it does not by itself prevent relay, because a relayed response is valid for the relayed challenge.

### 2.3 The session key

The Type 3 message carries a session key encrypted with the user's password-derived key. The server can decrypt it because it knows that key. This detail matters for SMB signing: a relay attacker who does not know the user's key cannot derive the session key, so the attacker cannot produce valid signatures for a signed SMB session.

---

## 3. Relay Mechanism

### 3.1 Basic flow

The attacker needs an on-path position or a way to make a client authenticate to them. Common triggers include:

- a UNC path placed in an email or document that causes a client to connect to the attacker's SMB service;
- name resolution poisoning so a legitimate name resolves to the attacker;
- a rogue service that requests authentication, such as a malicious web server using NTLM over HTTP;
- LLMNR or NetBIOS name service poisoning on the local segment.

Once a client connects, the attacker opens a separate connection to the target and shuttles the messages between them.

```mermaid
sequenceDiagram
    participant C as "Victim client 192.168.56.10"
    participant A as "Attacker 192.168.56.20"
    participant T as "Target server 192.168.56.30"
    C->>A: Type 1 Negotiate for attacker service
    A->>T: Open connection, forward Type 1
    T->>A: Type 2 Challenge, nonce N
    A->>C: Forward Type 2 Challenge, nonce N
    Note over C: Computes Type 3 from nonce N and its secret
    C->>A: Type 3 Authenticate
    A->>T: Forward same Type 3 Authenticate
    T->>A: Session established as the victim user
    Note over T: No SMB signing, no channel binding
    A->>T: Use the session to access files or run remote operations
```

The diagram shows why the attack is subtle. The client really did authenticate, and the target really did receive a valid response. What is missing is any check that the client intended to authenticate to that particular target.

### 3.2 Variants

- Same-protocol relay: client connects to attacker over SMB, attacker relays to another SMB server.
- Cross-protocol relay: client authenticates to an attacker-controlled HTTP service, and the attacker relays the NTLM response to SMB. Cross-protocol relay works because the response is computed from the challenge and the user's key, not from the service name.
- Reflection: the attacker relays the response back to the client's own SMB service. Microsoft patched the classic same-machine reflection issue in MS08-068, but relay to a different machine remained possible.
- Automatic triggers: features that cause a system to authenticate on its own, such as name resolution fallbacks, make the attack practical without user interaction.

---

## 4. Relay Prerequisites

A successful relay generally needs all of the following.

1. A client that will perform NTLM authentication. NTLM is still enabled in many environments as a fallback, even where Kerberos is preferred.
2. A way to make the client authenticate to the attacker, such as a crafted link, name resolution poisoning, or a hostile service.
3. A target that accepts NTLM and does not require signing or channel binding.
4. The ability to reach both client and target from the attacker position.
5. A user account with useful privileges on the target. Relaying a low-privilege user may yield little.

If any one of these is absent, the attack fails. This is good news for defenders: several independent controls can each break the chain.

---

## 5. SMB Signing

### 5.1 What signing does

SMB signing adds a cryptographic signature to each SMB message using a key derived from the session key established during authentication. If a message is modified in transit, the signature fails and the session is rejected. Microsoft specifies SMB in MS-SMB2.

For relay, the critical effect is earlier than message modification. A relay attacker forwards the Type 3 message but does not know the user's password-derived key, so the attacker cannot decrypt the encrypted session key carried in Type 3 and therefore cannot compute the signing key. When the target requires signing, the attacker cannot complete the session setup. Relay fails at session establishment.

### 5.2 Configuration considerations

- Enforce signing on servers by policy, not only on clients. A setting that merely allows signing does not stop a relay, because the attacker can negotiate the unsigned option.
- Microsoft documents SMB signing policy settings in Windows Security policy and in its SMB guidance. Verify the exact policy names for your Windows version.
- Signing has a small performance cost. Modern hardware makes this negligible for most workloads, but measure it in your lab before a broad rollout.
- Legacy systems may not support signing. Document exceptions and compensate with segmentation and NTLM restrictions.
- Signing protects SMB. It does not protect every protocol that uses NTLM, such as HTTP-based NTLM authentication, which is why EPA is also needed.

> [!important]+ Signing and EPA solve different halves
>
> SMB signing breaks relay to file and print services. Extended Protection for Authentication breaks relay against other NTLM-authenticated services by binding the authentication to the client's channel. Deploy both; relying on only one leaves a relay path open.

---

## 6. Extended Protection for Authentication

Extended Protection for Authentication, usually shortened to EPA, is a Microsoft mechanism that binds an authentication exchange to the connection over which it arrives. It was introduced to address relay attacks and is documented in Microsoft Learn and in Microsoft security bulletins from 2009.

EPA uses two related checks.

- Channel binding: the client includes a channel binding token derived from the outer secure channel, typically TLS. If an attacker relays the authentication to a different TLS connection, the token will not match the target's view of the channel, and authentication fails.
- Service binding: the client identifies the intended service, commonly through the service principal name. If the attacker redirects the authentication to a different service, the binding check fails.

EPA requires both client and server to support it. It applies to NTLM, Kerberos, and Negotiate authentication in supported Microsoft products. Some legacy clients and third-party implementations do not support channel binding, so deployment requires an inventory and often a phased rollout with audit mode first.

Limitations are worth stating plainly. EPA does not help if the attacker operates at the application layer as a legitimate proxy whose certificate the client trusts, because the channel then legitimately terminates at the proxy. It also does not protect protocols that do not implement it. It is a strong control where supported, not a universal one.

---

## 7. Normal and Abnormal Behaviour

Normal behaviour:

- clients authenticate to file servers using Kerberos where possible;
- SMB sessions require signing;
- a workstation's NTLM authentications come from that workstation and name that workstation;
- authentication events on a server correspond to connections the user actually initiated.

Abnormal behaviour:

- a client initiates SMB connections to unusual hosts, especially hosts that are not file servers;
- NTLM authentication appears from a host that does not match the workstation name in the Type 3 message;
- a server receives an authentication for a user who never connected to it;
- unsigned SMB sessions to servers that should require signing;
- a sudden increase in NTLM use where Kerberos is the norm;
- name resolution traffic such as unexpected LLMNR or NetBIOS name service responses.

---

## 8. Impact

- Unauthorised access to file shares and other network services with the victim's privileges.
- Execution of remote operations, depending on the protocol and privileges, which supports lateral movement described in `[[Lateral-Movement]]`.
- Credential exposure if the relayed session is used to retrieve further secrets.
- Persistence and evasion, because the resulting logon looks like a normal successful authentication.
- Wider compromise if the relayed account is privileged.

---

## 9. Detection

### 9.1 Windows logs

- Event 4624, successful logon, with Logon Type 3 and authentication package `NTLM`. Compare `WorkstationName` with `IpAddress` and with the account's normal workstation.
- Event 4648, a logon using explicit credentials, which may precede relay.
- Event 4688, process creation, for tools that trigger authentication.
- Event 3 in the Microsoft-Windows-SmbClient operational log can indicate failed signing negotiation.
- Group policy audit results that show SMB signing disabled on a server.

### 9.2 Wireshark and TShark

```text
ntlmssp
ntlmssp.auth.username
smb2.session.flags & 0x8
```

The first filter shows the NTLM exchange. The second shows usernames. The third is an illustrative attempt to inspect SMB2 session flags for the signing-related bit; verify the exact field name and bit position against Wireshark for your version before using it as a detection rule.

```bash
# Purpose: summarise NTLM clients and workstation names from a lab capture.
tshark -r lab-capture.pcapng -Y 'ntlmssp.messagetype == 3' \
  -T fields -e ip.src -e ip.dst -e ntlmssp.auth.username -e ntlmssp.auth.workstation \
  | sort -u
```

Read access to your own capture is enough. In the lab, compare the source address with the workstation field to see the mismatch created by relay.

### 9.3 Zeek

Zeek's NTLM analyser records authentication details in `ntlm.log` when loaded. A notice can be raised for NTLM authentications from hosts outside an expected set.

```zeek
@load base/protocols/ntlm

const expected_clients: set[addr] = { 192.168.56.10, 192.168.56.11 };

event zeek_init()
{
    print "Lab NTLM relay monitor loaded";
}

hook Notice::policy(n: Notice::Info)
{
    if ( n$note == Notice::ACTION_NOTE && /NTLM/ in n$msg )
        add n$actions[Notice::ACTION_EMAIL];
}
```

This sketch shows the policy hook pattern rather than a complete detector; the event signature for NTLM authentication varies by Zeek version, so verify it locally. The logic remains: compare the authentication source to an allow-list.

### 9.4 Suricata

```suricata
alert tcp any any -> $HOME_NET 445 (msg:"LAB NTLM Negotiate on SMB"; flow:established,to_server; content:"NTLMSSP|00 01 00 00|"; depth:12; sid:1000901; rev:1;)

alert tcp any any -> $HOME_NET 445 (msg:"LAB NTLM Authenticate on SMB"; flow:established,to_server; content:"NTLMSSP|00 03 00 00|"; depth:12; sid:1000902; rev:1;)
```

The first rule matches a Type 1 message and the second a Type 3 message, using the NTLMSSP signature and the message type field at a fixed offset. Confirm the byte pattern against a lab capture. These rules identify NTLM use, not relay specifically; correlation with host context is required. Validate with `suricata -T` and a PCAP replay.

### 9.5 Configuration audit

The most reliable preventive detection is an inventory: list every server accepting NTLM, check whether SMB signing is required, and check whether EPA is enabled. A relay cannot succeed against a properly configured target regardless of what the client does.

---

## 10. Prevention and Mitigation

1. Enforce SMB signing on all domain members where legacy systems permit. Use group policy and audit compliance.
2. Enable Extended Protection for Authentication on services that support it, starting in audit mode.
3. Restrict or disable NTLM through policy, preferring Kerberos. Microsoft documents NTLM restriction settings in its security guidance.
4. Disable NTLMv1 and require NTLMv2 where NTLM cannot be removed.
5. Enable Credential Guard and LSA Protection on Windows endpoints to reduce credential theft that can feed relay and replay.
6. Use Protected Users and restrict privileged accounts to dedicated administrative hosts.
7. Disable or limit LLMNR and NetBIOS name service where possible, because they provide easy authentication triggers.
8. Remove local administrator rights from ordinary users so a relayed session has limited value.
9. Restrict SMB access with firewalls and segmentation so clients cannot reach servers they have no business contacting.
10. Monitor the events and traffic described in section 9 and alert on unsigned SMB sessions and workstation mismatches.
11. Review and retire legacy systems that cannot sign SMB or support EPA, documenting compensating controls in the meantime.

---

## 11. Safe Lab Example

Assumed versions: Windows Server 2022 domain controller, two Windows 11 23H2 clients, Ubuntu 24.04 attacker VM with capture tools, Wireshark 4.x, Suricata 7.x. Network `192.168.56.0/24`. Dummy account `labuser` / `Lab-Only-Password-123`.

1. Snapshot all VMs and confirm the lab has no bridge to a production network.
2. Create a lab domain user and a lab file share. Confirm a normal Kerberos or signed SMB login and capture it.
3. Temporarily allow unsigned SMB on one lab server and confirm the setting with a policy audit. Keep this change confined to the lab.
4. From the attacker VM, trigger a client authentication and relay it to the lab server using lab tooling. Capture both legs of the session.
5. Run the TShark command in section 9.2 and confirm the workstation-name mismatch.
6. Check Windows event 4624 on the target and confirm the NTLM logon and logon type.
7. Load the Suricata rules from section 9.4, replay the capture, and confirm alerts for Type 1 and Type 3 messages.
8. Require SMB signing on the target, repeat the relay attempt, and confirm it fails. Record the change in outcome as the mitigation proof.
9. Clean up: remove the lab accounts and share, restore the original signing policy, delete captures, and restore snapshots.

> [!warning]+ Active redirection and policy changes
>
> Authentication relay changes how sessions are established and can interrupt connectivity. Never run it outside the isolated lab, never relay credentials belonging to real accounts, and always keep a snapshot and an out-of-band administrative path. Restoring signing policy incorrectly can block file access; verify after rollback.

---

## 12. Limitations

- Kerberos is not relay-proof; a captured ticket can be replayed, as covered in `[[Kerberos-Attack-Fundamentals]]`. Relay specifically exploits NTLM's lack of server authentication and channel binding.
- SMB signing protects SMB only. NTLM over HTTP or other protocols needs EPA or removal of NTLM.
- EPA requires support on both sides and can break legacy clients; inventory before enforcement.
- NTLMv2 prevents many offline attacks but does not stop relay, because the attacker forwards a response valid for the relayed challenge.
- A successful relay against an account with no privileges on the target yields little, so impact depends on the account and target.

---

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft, current. Accessed 2026-11-23.
- [MS-SMB2: Server Message Block (SMB) Protocol Versions 2 and 3](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn, Extended Protection for Authentication overview](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/extended-protection-for-authentication-overview) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn, SMB signing overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing) — Microsoft, current. Accessed 2026-11-23.
- [RFC 4178: The Simple and Protected GSS-API Negotiation Mechanism (SPNEGO)](https://www.rfc-editor.org/rfc/rfc4178) — IETF, July 2005. Accessed 2026-11-23.
- [RFC 4757: The RC4-HMAC Kerberos Encryption Types Used by Microsoft Windows](https://www.rfc-editor.org/rfc/rfc4757) — IETF, December 2006. Accessed 2026-11-23.
- [MITRE ATT&CK, LLMNR/NBT-NS Poisoning and SMB Relay, T1557.001](https://attack.mitre.org/techniques/T1557/001/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
