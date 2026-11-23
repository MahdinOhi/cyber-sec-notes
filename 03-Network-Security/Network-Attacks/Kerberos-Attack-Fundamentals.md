---
title: Kerberos Attack Fundamentals
aliases:
  - Kerberos Ticket Attacks
  - Kerberoasting and Golden Tickets
tags:
  - network-security
  - credential-attacks
  - kerberos
  - active-directory
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Kerberos Attack Fundamentals

> [!info]+ Key idea
>
> Kerberos replaces passwords on the wire with encrypted tickets issued by a trusted Key Distribution Centre. That design defeats simple sniffing, but it creates new targets: tickets can be stolen and replayed, service tickets can be cracked offline, and a Ticket Granting Ticket can be forged if the domain's `KRBTGT` key is stolen. Detection depends on correlating ticket issuance events with ticket use.

> [!note]+ Prerequisites
>
> Read `[[Credential-Replay]]` and `[[NTLM-Relay-Fundamentals]]` first. Read `[[DNS]]` and `[[TLS]]` for naming and channel protections. Kerberos cryptography is treated more deeply in `04-Cryptography/` (path text; domain empty), and Active Directory identity design belongs in `11-Identity-and-Access-Management/` (path text; domain empty). All exercises run in an isolated lab domain.

---

## 1. Kerberos in One Paragraph

Kerberos is a network authentication protocol standardised in RFC 4120. Its central idea is a trusted third party called the Key Distribution Centre, usually shortened to KDC. The KDC knows a long-term secret for every principal (a user or service identity) in a realm (an administrative domain). A client proves its identity once to the KDC and receives a Ticket Granting Ticket, usually shortened to TGT. It then uses the TGT to request short-lived tickets for individual services. Services never need the user's password; they trust tickets issued by the KDC. In Microsoft Active Directory, the KDC runs on domain controllers, and the special account whose key signs all TGTs is named `KRBTGT`.

---

## 2. The AS and TGS Exchange

### 2.1 Key terms

| Term | Meaning |
|---|---|
| Principal | A named identity: a user, a service, or a host |
| Realm | The Kerberos administrative domain, normally an uppercase DNS name in Active Directory |
| KDC | Key Distribution Centre, the trusted issuer of tickets |
| AS | Authentication Service, which issues the initial TGT |
| TGS | Ticket Granting Service, which issues service tickets |
| TGT | Ticket Granting Ticket, used to request service tickets |
| ST | Service Ticket, presented to a service |
| SPN | Service Principal Name, identifies a service instance |
| PAC | Privileged Attribute Certificate, carries group membership and privileges |
| kvno | Key version number, identifies which key encrypted a ticket |

### 2.2 The message flow

```mermaid
sequenceDiagram
    participant C as "Client 192.168.56.10"
    participant K as "KDC / domain controller 192.168.56.30"
    participant S as "Service 192.168.56.40"
    C->>K: AS-REQ with pre-authentication timestamp encrypted from password
    K->>C: AS-REP with TGT and client/TGS session key
    Note over C: TGT encrypted with KRBTGT key, unreadable to client
    C->>K: TGS-REQ with TGT and authenticator, plus requested SPN
    K->>C: TGS-REP with service ticket and client/service session key
    Note over C: Service ticket encrypted with service account key
    C->>S: AP-REQ with service ticket and authenticator
    S->>C: AP-REP confirming mutual authentication
```

The diagram contains three exchanges.

1. AS-REQ and AS-REP. The client asks for a TGT. Pre-authentication (normally an encrypted timestamp) proves that the client knows the password before the KDC replies. The reply contains the TGT and a session key the client can read.
2. TGS-REQ and TGS-REP. The client presents the TGT and requests a ticket for a specific service, identified by its SPN. The reply contains a service ticket encrypted with the service account's key.
3. AP-REQ and AP-REP. The client presents the service ticket to the service. The service decrypts it, validates the authenticator, and optionally replies to prove its own identity.

### 2.3 Why pre-authentication matters

Without pre-authentication, anyone can send an AS-REQ for any username and receive an AS-REP encrypted with that user's key. An attacker can then test guessed passwords offline against the response. This is AS-REP roasting, described in section 4.2. Microsoft enables pre-authentication by default for domain accounts; disabling it for an account is a significant weakness.

---

## 3. Normal and Abnormal Behaviour

Normal behaviour:

- a TGT is issued at logon, followed by service ticket requests for services the user actually uses;
- service tickets for a host are requested by the host's own account;
- ticket encryption types match the domain policy, normally AES-based in a modern domain;
- ticket lifetimes are within the domain maximum;
- a service ticket request follows a TGT issuance from the same client.

Abnormal behaviour:

- a service ticket presented with no matching TGT issuance event;
- TGTs with extremely long lifetimes or unusual encryption types, especially RC4 where AES is expected;
- many service ticket requests for different SPNs from one host in a short time;
- a user requesting service tickets for services they never use;
- authentication from a host that is not the user's workstation;
- Ticket Granting Ticket use from multiple machines at once;
- Kerberos traffic on port 88 from unexpected sources.

---

## 4. Attack Techniques

### 4.1 Pass-the-ticket

A TGT or service ticket is a bearer credential. If an attacker exports a ticket from memory on a compromised host, they can inject it into another session and use it until it expires. No password is needed. The KDC cannot distinguish the original host from the one presenting the ticket, because tickets are not bound to a device by default.

Detection: a ticket used from a new host, event 4768 from one address followed by service use from another, and unusual kerberos traffic patterns.

### 4.2 AS-REP roasting

If an account has pre-authentication disabled, an attacker can request an AS-REP for it without proving knowledge of the password. The returned data is encrypted with a key derived from the account's password, so it can be cracked offline using the techniques in `[[Dictionary-Attacks]]`. MITRE ATT&CK classifies this as T1558.004.

Detection: event 4768 with pre-authentication type indicating none, and any account flagged with `DONT_REQ_PREAUTH`. Audit for the account property regularly.

### 4.3 Kerberoasting

A service ticket is encrypted with the service account's key. Any authenticated user can request a service ticket for a service with an SPN, and the KDC does not check whether the user actually uses the service. An attacker can therefore request service tickets for many SPNs and take the encrypted portion offline to crack the service account password. This is Kerberoasting, MITRE ATT&CK T1558.003.

It succeeds when service accounts have weak passwords and when RC4 encryption is available, because RC4-based tickets are faster to test offline than AES-based ones. Strong random passwords or group managed service accounts make the recovered value useless.

Detection: event 4769 with a high rate of distinct SPNs from one account, use of RC4 encryption where AES is normal, and requests for SPNs that the account never uses.

### 4.4 Golden ticket

A golden ticket is a forged TGT. If an attacker obtains the `KRBTGT` account key, they can construct a TGT for any identity, with an arbitrary lifetime and an arbitrary PAC that can include administrative group membership. The KDC trusts it because it appears to be signed with the domain's own key. This is a forgery, not a replay of a real ticket.

Prerequisites:

- the `KRBTGT` key, in the form of its password-derived hash or AES key;
- the domain name and domain SID;
- the identity of a user or administrator to impersonate.

The attack produces a powerful and persistent foothold. A ticket with a ten-year lifetime survives password changes for ordinary accounts. Microsoft recommends resetting the `KRBTGT` password twice to invalidate forged tickets, because the KDC keeps the current and previous key versions.

Detection ideas:

- service ticket requests (event 4769) for which no matching TGT issuance (event 4768) exists;
- TGTs with lifetimes far beyond the domain maximum;
- tickets using RC4 in a domain that enforces AES;
- unusual group membership in the PAC;
- unexpectedly high kvno values;
- logon events for a privileged identity from a host that never authenticated as that identity.

### 4.5 Silver ticket

A silver ticket is a forged service ticket rather than a forged TGT. It uses the key of a service account instead of `KRBTGT`, so it is limited to one service but does not need to contact the KDC at all. That absence of KDC interaction is the main detection clue: service access with no corresponding 4769 event.

---

## 5. Mechanism, Prerequisites, and Root Cause

Prerequisites across these attacks range from a single compromised account for AS-REP roasting and Kerberoasting, to administrative compromise for `KRBTGT` theft. The common root cause is that bearer tickets are valid wherever presented and that long-term keys protect many tickets at once.

A second root cause is weak long-term keys. Service accounts with human-chosen passwords make Kerberoasting practical; RC4 makes it faster. A third is missing validation of the PAC signature at the service, which allows forged group membership in some configurations.

Impact includes unauthorised access, privilege escalation, persistence, and lateral movement across the whole domain in the golden ticket case. See `[[Lateral-Movement]]` and `[[Advanced-Persistent-Threats]]`.

---

## 6. Detection

### 6.1 Windows events

| Event | Meaning | What to look for |
|---|---|---|
| 4768 | TGT requested | Pre-auth type, encryption type, lifetime, source address |
| 4769 | Service ticket requested | SPN, encryption type, source, rate per account |
| 4770 | TGT renewed | Renewal patterns |
| 4767 | Account unlocked | Context around suspicious logons |
| 4624 | Successful logon | Logon type, workstation, authentication package |
| 4672 | Special privileges assigned | Privileged use after suspicious ticket activity |

Golden ticket hunting compares 4768 and 4769 events. A service ticket used by a client with no TGT request from that client is a strong signal. Long lifetimes and RC4 in an AES domain are additional signals.

### 6.2 Wireshark and TShark

Kerberos runs on UDP or TCP port 88. Wireshark can parse the protocol and show principal names and encryption types.

```text
kerberos
kerberos.msg_type == 10 || kerberos.msg_type == 11
kerberos.etypes
```

Kerberos message type 10 is AS-REQ and 11 is AS-REP. Types 12 and 13 are TGS-REQ and TGS-REP. The filter selects the initial authentication exchange, where pre-authentication and encryption-type choices are visible. Actually in Wireshark `kerberos.msg_type == 10 || kerberos.msg_type == 11` for AS exchange. Let me use that. 

```bash
# Purpose: list Kerberos AS and TGS exchanges from a lab capture.
tshark -r lab-capture.pcapng -Y 'kerberos.msg_type >= 10 && kerberos.msg_type <= 13' \
  -T fields -e frame.number -e ip.src -e kerberos.msg_type -e kerberos.CNameString
```

The command needs only read access to your capture. Field names vary between Wireshark versions, so verify with `tshark -G fields | grep kerberos` on your system. Expected output is a small list of AS and TGS messages; a large number of TGS-REP messages to different SPNs is the Kerberoasting shape.

### 6.3 Zeek

Zeek's Kerberos analyser writes `kerberos.log`. A script can flag a high number of distinct service names requested by one client.

```zeek
@load base/protocols/kerberos

global svc_seen: table[addr] of set[string] &create_expiry=10min;

event zeek_init()
{
    print "Lab Kerberos monitor loaded";
}
```

The complete detector depends on the fields exposed in `kerberos.log` in your Zeek version; verify them with `zeek -r lab-capture.pcapng local` and inspect the log before writing the full script. Stating this explicitly avoids presenting unverified field names as fact.

### 6.4 Suricata

```suricata
alert udp any any -> any 88 (msg:"LAB Kerberos AS-REQ observed"; flow:to_server; content:"|6e 82|"; depth:2; sid:1001001; rev:1;)
alert tcp any any -> any 88 (msg:"LAB Kerberos TCP traffic observed"; flow:to_server; sid:1001002; rev:1;)
```

The first rule is a deliberately loose ASN.1-based matcher for Kerberos over UDP; confirm the byte pattern against a lab capture because encoding length varies. The second simply flags TCP Kerberos. These inventory rules help you learn what normal looks like; they do not detect forgery by themselves.

---

## 7. Prevention and Mitigation

1. Protect all domain controller administrative access and monitor it closely. The `KRBTGT` key is the crown jewel.
2. Reset the `KRBTGT` password twice following Microsoft's published procedure if a golden ticket is suspected, allowing replication between resets.
3. Disable RC4 encryption for Kerberos where possible and move to AES. This makes Kerberoasting far slower.
4. Use group managed service accounts or long random passwords for service accounts so Kerberoasting yields nothing useful.
5. Keep pre-authentication enabled for every account and audit for `DONT_REQ_PREAUTH`.
6. Enable Credential Guard and LSA Protection to make ticket extraction from memory harder.
7. Use privileged access workstations and tiered administration so domain administrator credentials never appear on ordinary hosts.
8. Monitor 4768 and 4769 for the patterns in section 6, and forward events to a central collector.
9. Validate the PAC signature at services where supported, and keep systems patched.
10. Apply short ticket lifetimes where operationally acceptable, and revoke sessions during incident response.
11. Restrict SPN creation and review service accounts regularly.
12. Consider Microsoft's Enhanced Security Administrative Environment and identity tiering model for high-value domains.

---

## 8. Safe Lab Example

Assumed versions: Windows Server 2022 domain controller, Windows 11 23H2 client, Ubuntu 24.04 capture VM, Wireshark 4.x and TShark 4.x. Network `192.168.56.0/24`. Dummy account `labuser` / `Lab-Only-Password-123`.

1. Snapshot every VM and confirm the lab domain is isolated from any production network.
2. Create a lab user and a lab service account with an SPN. Log on and capture a normal AS and TGS exchange.
3. Run the TShark command in section 6.2 and identify AS-REQ, AS-REP, TGS-REQ, and TGS-REP messages.
4. Create a second service account with a deliberately weak lab password, request its service ticket using a lab tool, and take only the resulting value offline into your own cracking environment. Confirm that a short lab wordlist finds it. Use no real accounts or real breach data.
5. Enable the audit events 4768 and 4769 on the domain controller and confirm the corresponding events for your requests.
6. Demonstrate the detection idea by comparing the number of distinct SPNs requested by the two accounts.
7. Change the weak service account to a long random password or a group managed service account and repeat the offline step with the same time budget. Record the difference.
8. Clean up: delete the accounts and SPNs, restore audit settings if changed, delete captures and derived values, and restore snapshots.

> [!warning]+ Domain safety
>
> Never request tickets for accounts outside your lab domain, never export tickets from a real machine, and never attempt `KRBTGT` retrieval outside an isolated domain you own. Resetting `KRBTGT` in a real domain is a major operational event; do not practice it there. Keep a snapshot of the domain controller.

---

## 9. Limitations

- A golden ticket requires high privilege to obtain `KRBTGT` material; it is usually a post-compromise technique, not an initial access method.
- Kerberos is not vulnerable to simple network sniffing because tickets and pre-authentication are encrypted. This is a strength of the protocol.
- Silver tickets bypass the KDC, so KDC logs alone will not reveal them; service-side logs are required.
- Detection based on encryption type produces false positives where legacy systems legitimately require RC4.
- Event correlation requires centralised, time-synchronised logging. Without it, the strongest detections are unavailable.

---

## References

- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF, July 2005. Accessed 2026-11-23.
- [MS-KILE: Kerberos Protocol Extensions](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-kile/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn, KRBTGT account password reset](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-krbtgt) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn, Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Kerberoasting, T1558.003](https://attack.mitre.org/techniques/T1558/003/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Steal or Forge Kerberos Tickets: AS-REP Roasting, T1558.004](https://attack.mitre.org/techniques/T1558/004/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
