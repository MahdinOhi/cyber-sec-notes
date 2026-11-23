---
title: Credential Replay
aliases:
  - Replay Attacks with Credentials
  - Pass-the-Hash and Token Reuse
tags:
  - network-security
  - credential-attacks
  - ntlm
  - kerberos
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Credential Replay

> [!info]+ Key idea
>
> Credential replay reuses a captured authentication value without knowing the underlying password. Passwords, hashes, session cookies, and Kerberos tickets are all bearer credentials: whoever presents them is accepted. Replay is why a captured NTLM hash or ticket can be as useful as the password itself.

> [!note]+ Prerequisites
>
> Read `[[Password-Sniffing]]`, `[[Weak-Authentication]]`, and `[[Credential-Interception]]` first. This note introduces pass-the-hash and previews Kerberos ticket theft; both are expanded in `[[NTLM-Relay-Fundamentals]]` and `[[Kerberos-Attack-Fundamentals]]`. Identity controls live in `11-Identity-and-Access-Management/` (path text; domain empty).

---

## 1. What Replay Means

A replay attack records a valid authentication exchange or credential and uses it again later, outside its original context. The attacker does not derive the password and does not need to break cryptography. The attack succeeds when the receiving system accepts the value without checking that it is being presented by the same party, at the same time, in the same session.

The general shape is:

1. The attacker obtains a credential value by capture, dumping memory, or stealing a token.
2. The attacker presents that value to a service that accepts it.
3. The service treats the presentation as proof of identity.

The key weakness is the absence of binding. A value is bound to a context when the verifier checks something beyond the value itself: the source address, the TLS channel, a fresh challenge, a short expiry, or a device identity. When no binding exists, the value becomes a bearer token.

---

## 2. Categories of Replayed Credentials

| Category | Example | How obtained | Why it works | Main countermeasure |
|---|---|---|---|---|
| Password | Plaintext password from a cleartext protocol | Sniffing or phishing | Passwords are reusable by design | MFA, encrypted transport |
| Password hash | NTLM password-derived key | Memory dump, captured response | The hash is the password equivalent in NTLM | Disable NTLM, Credential Guard, signing |
| Session token | Web cookie, OAuth access token | Browser theft, proxy capture | Tokens are bearer credentials | Short lifetime, TLS binding, re-auth |
| Kerberos ticket | TGT or service ticket | Memory dump, ticket export | Tickets are valid until expiry | Protect LSASS, limit lifetime, monitor |
| API key | Static key in a request | Log file, source code | Keys are long-lived bearer secrets | Rotation, scoping, secret management |

This note focuses on network-relevant replay: NTLM hashes and Kerberos tickets. Web session token theft is mentioned because it follows the same principle and is often the result of the interception techniques in `[[Credential-Interception]]`.

---

## 3. NTLM and Pass-the-Hash

### 3.1 Why a hash can replace a password

NTLM is a challenge-response protocol specified by Microsoft in MS-NLMP, not by an IETF RFC. RFC 4178 (SPNEGO) and RFC 4757 (RC4-HMAC Kerberos encryption types) are related standards, but they do not define NTLM itself. This distinction is worth stating clearly because NTLM is often wrongly described as an RFC protocol.

In the NTLM exchange, the client does not send its password. It computes a response from a server challenge and a key derived from the password. That derived key, commonly called the NTLM hash, is effectively the password equivalent: anyone who holds it can compute a valid response to any challenge. The server cannot tell whether the response came from someone who knows the password or from someone who holds the derived key.

### 3.2 Message structure

The three NTLM messages have the following simplified structure. The fields below are from the Microsoft specification and are described conceptually; exact offsets and flags depend on the version and flags negotiated.

| Message | Direction | Key fields | Replay relevance |
|---|---|---|---|
| Type 1 Negotiate | Client to server | Flags, domain and workstation names, version | Advertises capabilities |
| Type 2 Challenge | Server to client | Target name, challenge (nonce), flags | The random value to respond to |
| Type 3 Authenticate | Client to server | Domain, user, workstation, LM response, NT response, session key | Contains the proof that can be captured and replayed |

In pass-the-hash, the attacker skips the step of deriving the key from a password and uses the captured NT response or the underlying hash directly when responding to a new challenge. Because the challenge is fresh each time, simply copying a Type 3 message to the same server would not work; the attacker must recompute the response using the captured key. This is an important nuance: replay of the hash, not of the whole message.

### 3.3 Replay flow

```mermaid
sequenceDiagram
    participant C as "Lab client 192.168.56.10"
    participant A as "Attacker lab VM 192.168.56.20"
    participant S as "Lab server 192.168.56.30"
    Note over A: Already holds the NTLM hash from a lab dump
    A->>S: Type 1 Negotiate
    S->>A: Type 2 Challenge with random nonce
    Note over A: Compute Type 3 response using captured hash
    A->>S: Type 3 Authenticate, valid for this nonce
    S->>A: Access granted, no password check performed
    Note over S: Log shows a normal NTLM logon for the stolen identity
```

No password guessing occurs. The defender sees a successful logon that is indistinguishable from a legitimate one unless additional context, such as an unexpected source address or workstation name, is checked.

---

## 4. Kerberos Ticket Replay (Preview)

Kerberos (RFC 4120) avoids sending passwords by issuing tickets. A client authenticates to the Key Distribution Centre, receives a Ticket Granting Ticket, then requests service tickets. Tickets contain a session key and are encrypted with the service's key; the client presents them to a service.

A stolen ticket is a bearer credential until it expires. Two patterns matter.

- Pass-the-ticket: export a ticket from memory and present it from another machine. The ticket remains valid because it is not bound to the original host.
- Golden ticket: forge a Ticket Granting Ticket using the domain's `KRBTGT` key. This is a forgery rather than a simple replay, and it is covered in `[[Kerberos-Attack-Fundamentals]]`.

Kerberos has more binding than NTLM: tickets have lifetimes, authenticators include timestamps, and servers keep a replay cache. Those controls limit the window but do not stop theft and immediate reuse.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- a user authenticates from their usual workstation to services on the expected servers;
- NTLM logon events show the correct workstation name and source address for that user;
- Kerberos ticket requests and service ticket requests are balanced, with a TGT request preceding service use;
- a session cookie is used from the device and network where it was issued.

Abnormal behaviour:

- a successful NTLM logon for a user from a machine that is not their workstation;
- a logon where the workstation name in the NTLM message does not match the source address;
- a user authenticating from two distant locations within a short time;
- a Kerberos service ticket used without a preceding TGT request from the same host;
- tickets with unusually long lifetimes or unusual encryption types;
- a privileged account authenticating to a workstation it never uses;
- a spike in type 3 (network) logons using NTLM where Kerberos is expected.

---

## 6. Prerequisites, Root Cause, and Impact

Prerequisites:

- a credential value obtained through sniffing, memory dumping, phishing, or token theft;
- network reach to a service that accepts that credential type;
- no effective binding check at the service.

Root cause is the bearer nature of the credential combined with missing context validation. A challenge-response protocol without channel binding proves possession of a key, not presence of a particular device. Kerberos tickets without endpoint binding are valid wherever they are presented.

Impact:

- unauthorised access to services without any password cracking;
- lateral movement across a network using one stolen credential, described in `[[Lateral-Movement]]`;
- persistence, because a stolen ticket or hash can be reused until it is rotated or expires;
- difficulty of detection, because the resulting logon looks successful and valid.

---

## 7. Detection

### 7.1 Windows event logs

The most useful sources are Windows Security logs on the target and on domain controllers.

- Event 4624, successful logon. Look at Logon Type 3 (network) and the Authentication Package field. An unexpected NTLM logon for a privileged account is suspicious.
- Event 4624 fields `WorkstationName` and `IpAddress`. A mismatch between these is a strong indicator of a replayed NTLM response from a different host.
- Event 4648, explicit credentials, which often precedes a replay attempt.
- Event 4768, Kerberos TGT issued, and event 4769, service ticket requested. Comparing these reveals ticket use without a corresponding issuance.
- Event 4672, special privileges assigned, following a suspicious logon.

### 7.2 Wireshark and TShark

```text
ntlmssp
ntlmssp.messagetype == 3
kerberos
```

`ntlmssp` shows NTLM negotiation, challenge, and authenticate messages. Message type 3 is the authenticate message containing the response. `kerberos` shows Kerberos traffic on port 88.

```bash
# Purpose: list NTLM authenticate messages and their user and workstation fields.
tshark -r lab-capture.pcapng -Y 'ntlmssp.messagetype == 3' \
  -T fields -e ip.src -e ntlmssp.auth.username -e ntlmssp.auth.workstation
```

The command needs only read access to your own capture. Expected output is one line per Type 3 message. Compare the workstation field with the source address. In a legitimate lab login they agree; in a replay demonstration they differ. This is a practical illustration, not a universal rule, because NAT and proxying can also create mismatches.

### 7.3 Zeek

Zeek has NTLM and Kerberos analysers that produce `ntlm.log` and `kerberos.log` in many distributions. A script that flags an NTLM success from an unexpected host can compare the client address to an allow-list.

```zeek
@load base/protocols/ntlm

const allowed_clients: set[addr] = { 192.168.56.10, 192.168.56.11 };

event ntlm_authenticate(c: connection, request: ntlm::Message)
{
    if ( c$id$orig_h !in allowed_clients )
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("NTLM authenticate from unexpected host %s", c$id$orig_h),
                $conn=c]);
}
```

The exact event signature varies between Zeek versions, so verify it against the installed documentation. The logic is what matters: compare the source of an authentication to the set of hosts expected to use that identity.

### 7.4 Suricata

```suricata
alert tcp any any -> $HOME_NET 445 (msg:"LAB NTLMSSP authenticate toward file server"; flow:established,to_server; content:"NTLMSSP"; depth:8; content:"|03 00 00 00|"; distance:8; sid:1000801; rev:1;)
```

This rule matches an NTLMSSP signature followed by a message type of 3 in an SMB session. The byte offsets are illustrative; verify them against a lab capture with Wireshark before relying on the rule. Test with `suricata -T` and replay the capture.

---

## 8. Prevention and Mitigation

1. Disable NTLM where possible and prefer Kerberos. Microsoft provides guidance on restricting NTLM through policy.
2. Require SMB signing on both clients and servers. Signing prevents a relay from modifying or forwarding SMB sessions to a different target; see `[[NTLM-Relay-Fundamentals]]`.
3. Enable Extended Protection for Authentication where the platform supports it, which binds authentication to the TLS channel.
4. Enable Windows Credential Guard and LSA Protection to make LSASS memory theft harder.
5. Use Protected Users for privileged accounts and restrict where privileged accounts may log on.
6. Prefer phishing-resistant MFA so a stolen password or hash is insufficient for new interactive access. See `11-Identity-and-Access-Management/` (path text).
7. Give session tokens short lifetimes, bind them to device or TLS channel where possible, and revoke them on suspicious activity.
8. Monitor the log patterns in section 7.1 and correlate across hosts.
9. Rotate a credential immediately when theft is suspected, and reset the `KRBTGT` account twice if a golden ticket is suspected, following Microsoft's published procedure.
10. Remove local administrator privileges from ordinary users so one stolen hash does not grant administrative access everywhere.

---

## 9. Safe Lab Example

Assumed versions: Windows Server 2022 domain controller in a lab, Windows 11 23H2 client, Ubuntu 24.04 capture host, Wireshark 4.x, Nmap 7.9x. Network `192.168.56.0/24`. Dummy account `labuser` / `Lab-Only-Password-123`.

1. Snapshot every VM and confirm the lab is not bridged to a production network.
2. Create a lab domain user and confirm a normal SMB login to a lab file server. Capture it and identify the Type 1, 2, and 3 messages.
3. In the lab only, export the credential material from a memory dump you created yourself. Do not use material from any other system.
4. From a second lab VM, authenticate to the same server using the captured material. Capture this session too.
5. Run the TShark command in section 7.2 on both captures and compare the `WorkstationName` field with the source address. Confirm the replay shows a mismatch.
6. Check Windows event 4624 on the server and confirm the authentication package and workstation fields.
7. Enable SMB signing on the lab server and repeat. Record what changes.
8. Clean up: delete the dumps and captures, restore the signing setting if desired, delete the lab accounts, and restore snapshots.

> [!warning]+ Credential handling
>
> All material must come from VMs you created. Never dump LSASS on a machine you do not own, never store real hashes, and delete all lab credential material at the end. Changing SMB signing affects connectivity; keep an alternative administrative path and a snapshot.

---

## 10. Limitations

- A captured hash only helps against protocols that accept that hash as the credential. Kerberos environments reduce NTLM exposure but do not eliminate it.
- Kerberos replay is time-limited by ticket lifetimes and replay caches, but stolen tickets used quickly still work.
- Detection based on workstation-name mismatch has false positives in environments with proxies, NAT, or unusual naming.
- Credential Guard raises the cost of theft but does not protect credentials typed into a fake portal.
- MFA protects new authentication, but an already-valid session token may remain usable; revoke sessions as part of incident response.

---

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft, current. Accessed 2026-11-23.
- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF, July 2005. Accessed 2026-11-23.
- [RFC 4178: The Simple and Protected GSS-API Negotiation Mechanism (SPNEGO)](https://www.rfc-editor.org/rfc/rfc4178) — IETF, July 2005. Accessed 2026-11-23.
- [RFC 4757: The RC4-HMAC Kerberos Encryption Types Used by Microsoft Windows](https://www.rfc-editor.org/rfc/rfc4757) — IETF, December 2006. Accessed 2026-11-23.
- [Microsoft Learn, Mitigating Pass-the-Hash and Pass-the-Ticket](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/mitigating-pass-the-hash-and-pass-the-ticket) — Microsoft, 2014 (version 2). Accessed 2026-11-23.
- [MITRE ATT&CK, Pass the Hash, T1550.002](https://attack.mitre.org/techniques/T1550/002/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Pass the Ticket, T1550.003](https://attack.mitre.org/techniques/T1550/003/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
