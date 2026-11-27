---
title: Kerberos Inspection Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Advanced
tags:
  - active-directory
  - kerberos
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120
---

# Kerberos Inspection Lab

> [!info]+ Key idea
>
> Observe the AS-REQ, AS-REP, TGS-REQ, TGS-REP, AP-REQ, and AP-REP exchanges in an isolated domain, then explain how tickets and session keys protect authentication.

## Lab Title

Kerberos Inspection Lab: capture and interpret a complete Kerberos authentication in a lab domain, and review ticket contents with `klist` and domain controller events.

## Objective

By the end of this lab you can describe the three Kerberos exchanges, identify each message in Wireshark, explain the role of the ticket-granting ticket and service ticket, read cached tickets with `klist`, and correlate the exchange with events 4768 and 4769 on the domain controller.

## Difficulty

Advanced. You should have read the Kerberos notes from `Active-Directory/24-Kerberos-Fundamentals.md` through `Active-Directory/35-AP-REQ-and-AP-REP.md`, and have the isolated domain available.

## Estimated Duration

Three to four hours.

## Prerequisites

- An isolated Windows domain with a synthetic user and a service principal name on a lab service account.
- A joined lab client with Wireshark installed.
- Domain controller Security log accessible for review.
- A synthetic user account with a strong lab-only password.
- Permission to generate and inspect authentication traffic in the lab only.

## Environment

All traffic stays inside the lab. Use only synthetic accounts and a lab service principal name. Do not capture traffic on a production network.

```mermaid
sequenceDiagram
    participant C as Lab client
    participant K as Lab KDC
    C->>K: AS-REQ with preauthentication
    Note over K: Verify user key and issue TGT
    K->>C: AS-REP with TGT and session key
    C->>K: TGS-REQ with TGT and SPN
    Note over K: Verify TGT and issue service ticket
    K->>C: TGS-REP with service ticket
    C->>K: AP-REQ to service
    Note over K: Service validates ticket
    K->>C: AP-REP mutual authentication
```

The diagram shows the full message sequence. Explain to a learner that AS and TGS involve the KDC, while AP is between the client and the service. The `Note over` lines use only two participants.

## Required Tools

- Wireshark on the lab client with the Kerberos dissector.
- PowerShell with `klist`, `setspn`, and the `ActiveDirectory` module.
- Event Viewer on the domain controller.
- A lab service account with a service principal name.
- A text editor for recording observed message fields.

## Setup Instructions

Create or confirm a synthetic service account with a service principal name.

```powershell
setspn -S HOST/labsvc.lab.local LAB\labsvc1
```

Purpose: register a service principal name on a synthetic service account in the lab. Prerequisites: rights to modify the account. Expected output: a confirmation that the SPN was added. Error handling: a duplicate SPN error means another account already holds it; choose a different name. Limitation: use a lab-only name that is not routed outside the domain.

Purge existing tickets on the lab client so the capture starts cleanly.

```powershell
klist purge
```

Purpose: clear cached Kerberos tickets for the current logon session. Prerequisites: a domain logon session. Expected output: a message that tickets were purged. Error handling: if access is denied, run in the correct user context. Limitation: this affects only the current session.

## Test Identities

| Identity | Use |
|---|---|
| `LAB\labuser1` | Synthetic client user requesting tickets |
| `LAB\labsvc1` | Synthetic service account with an SPN |
| `LAB\labadmin` | Used only for domain controller log review |

All identities are synthetic and exist only in the lab.

## Step-by-Step Procedure

1. Start Wireshark on the lab client with a capture filter for the lab domain controller address.
2. Purge tickets with `klist purge`.
3. Trigger a new authentication by accessing a lab service that requires Kerberos, or by requesting a ticket with `klist get`.
4. Stop the capture and locate the AS-REQ and AS-REP pair.
5. Locate the TGS-REQ and TGS-REP pair for the lab SPN.
6. If the service supports mutual authentication, locate the AP-REQ and AP-REP.
7. Run `klist` and record the ticket-granting ticket and service ticket with their encryption types and times.
8. On the domain controller, review events 4768 and 4769 and note the account, service, and client address.
9. Build a table mapping each captured message to its event log counterpart.

## Commands and Code

### Request a Ticket

```powershell
klist get HOST/labsvc.lab.local
```

Purpose: request a service ticket for the lab SPN. Prerequisites: the SPN exists and the user has a ticket-granting ticket. Expected output: a message that a new ticket was retrieved. Error handling: if the SPN is not found, confirm it with `setspn -Q`. Limitation: `klist get` may first need a ticket-granting ticket; a logon or `klist get krbtgt` can establish one.

### List Cached Tickets

```powershell
klist
```

Purpose: show cached tickets with encryption types and validity times. Expected output: entries for `krbtgt` and the lab service. Record the encryption type names rather than copying ticket bytes. Error handling: an empty list means the purge succeeded and no authentication has occurred.

### Wireshark Display Filter

```text
kerberos && ip.addr == <lab-dc-ip>
```

Purpose: show Kerberos packets to and from the lab domain controller. Expected output: AS-REQ, AS-REP, TGS-REQ, and TGS-REP. Expand each message to see the principal names, encryption types, and ticket fields. Replace the placeholder with your lab address. Error handling: if messages are missing, trigger authentication again without purging.

### Domain Controller Events

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768,4769} -MaxEvents 40 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list Kerberos ticket events on the lab domain controller. Prerequisites: audit logon events enabled. Expected output: event 4768 for the ticket-granting ticket and event 4769 for the service ticket. Error handling: if events are missing, enable `Audit Kerberos Authentication Service`. Limitation: event text varies by version; read the account name, service name, and client address fields.

### Checking Supported Encryption Types

```powershell
Get-ADUser -Identity labuser1 -Properties msDS-SupportedEncryptionTypes |
  Select-Object Name, msDS-SupportedEncryptionTypes
```

Purpose: inspect the encryption types configured for the synthetic user. Expected output: a numeric bitmask. Explain that AES types are preferred and RC4 is weaker. Limitation: confirm the meaning of the bitmask in Microsoft documentation for your version.

## Expected Results

Wireshark shows an AS-REQ with preauthentication data and an AS-REP containing a ticket-granting ticket. A TGS-REQ names the lab SPN, and a TGS-REP returns a service ticket. `klist` shows both tickets with AES encryption types. Domain controller events 4768 and 4769 correspond to the captured messages with matching account and client address.

Expected output format: a table with columns for message, participants, key fields, and matching event ID. Include the encryption type names you observed, not raw ticket values.

## Technical Explanation

Kerberos avoids sending passwords over the network. In the AS exchange, the client proves knowledge of its key through a preauthenticated timestamp and receives a ticket-granting ticket. In the TGS exchange, the client presents that ticket and requests a service ticket for a specific service principal name. In the AP exchange, the client presents the service ticket to the service, which validates it. Session keys protect the confidentiality and integrity of these exchanges.

The ticket-granting ticket is reusable until it expires, which is why purging tickets changes what appears in a capture. Service tickets are scoped to one service. Understanding the sequence makes later attack notes clearer, because many attacks target one specific exchange.

### Extended Background on Ticket Structure

A Kerberos ticket is a credential issued by the Key Distribution Center. It contains the client identity, a session key, a validity window, and other data, all protected so the client cannot alter it. The ticket-granting ticket is used to request service tickets. The service ticket is presented to a specific service. Both are encrypted with keys that the intended recipient can decrypt.

Pre-authentication is the step that proves the client knows its key before the KDC issues a ticket-granting ticket. Without it, an attacker can request an AS-REP for any account and test guesses offline. This is why accounts with pre-authentication disabled are a finding in privileged access reviews.

Encryption types matter. AES is preferred. RC4 is weaker and makes offline guessing cheaper. The supported encryption types attribute on an account influences what the KDC issues. Review it when a capture shows an unexpected type.

### Extended Verification Practice

Build a table with one row per message captured. For each row, record the message type, the client and server principals, the encryption type, and the event ID on the domain controller. Then explain how the messages depend on each other. The ticket in the TGS-REP could not be issued without the ticket-granting ticket from the AS-REP, and the AP exchange uses the service ticket from the TGS-REP.

```powershell
klist get krbtgt
klist get HOST/labsvc.lab.local
klist | Select-String -Pattern 'krbtgt','labsvc'
```

Purpose: request and confirm both ticket types in the lab. Prerequisites: a logon session and a registered lab SPN. Expected output: entries for the ticket-granting ticket and the service ticket with encryption types and times. Error handling: if the service ticket request fails, confirm the SPN exists with setspn -Q.

### Common Observation Mistakes

Purging tickets and then expecting a service ticket without first obtaining a ticket-granting ticket is a common error. Capturing on the wrong interface produces an empty trace. Reading encryption type names as raw bytes is a mistake; record names, not keys or ticket data. Assuming every service supports mutual authentication leads to confusion when no AP-REP appears.

### Cleanup and Sensitivity

Purge tickets from the lab session and remove the lab SPN you created. Delete captures after recording the field names. Never paste ticket bytes, session keys, or hashes into notes. Kerberos material is sensitive even in a lab because it can be replayed inside that lab.

### Extension Idea

Change the supported encryption types on the synthetic account to allow only AES, purge tickets, and capture again. Confirm the tickets now show AES types. This connects the account configuration to the protocol observation and prepares for the roasting attacks described later.

### The Three Exchanges as Dependencies

The AS exchange establishes a ticket-granting ticket and a session key. The TGS exchange uses that ticket to obtain a service ticket. The AP exchange presents the service ticket to the service. Each step depends on the previous one, which is why purging tickets changes what a capture contains. A learner who follows the dependency chain will find the later attack notes much easier to understand.

### Pre-Authentication

Pre-authentication proves that the client knows its key before the KDC issues a ticket-granting ticket. The normal flow includes an initial request without pre-auth data, an error from the KDC indicating that pre-authentication is required, and a second request carrying an encrypted timestamp. When pre-authentication is disabled, the KDC skips this check and returns a response encrypted with the user key. That behavior is the basis of AS-REP roasting, which is covered in a later note.

### Ticket Contents and Trust

A ticket contains the client identity, a session key, a validity window, and additional data. The client cannot alter the ticket because it is protected with a key the client does not hold. The service can decrypt it and trust its contents. This is why a stolen ticket is a bearer credential: the service validates the ticket, not the person presenting it.

### Encryption Types

The encryption type determines how expensive offline guessing is. AES is preferred. RC4 is weaker. The supported encryption types attribute on the account and the domain configuration influence what the KDC issues. In the lab, compare the types shown by klist with the account attribute. A mismatch is a finding worth investigating.

### Correlation with Events

Event 4768 records the ticket-granting ticket request. Event 4769 records the service ticket request. Compare the account, service name, and client address with the captured messages. If an event is missing, the audit subcategory is not enabled. If the client address is unexpected, the request did not come from the lab client you are watching.

## Verification

Confirm the exchange is complete by matching the message order in Wireshark with the events on the domain controller.

```powershell
klist | Select-String -Pattern 'krbtgt','labsvc'
```

Expected output: lines for the ticket-granting ticket and the lab service ticket. If the service ticket is absent, trigger it again with `klist get`.

Confirm the client address in event 4769 matches the lab client address. A mismatch means a different host generated the request; investigate before continuing.

## Troubleshooting

- No AS exchange appears: the client already had a ticket; purge and trigger a new logon.
- The SPN is not found: confirm with `setspn -Q` and check for duplicate SPNs.
- Events 4768 or 4769 are missing: enable the Kerberos audit subcategory on the lab domain controller.
- Encryption types show RC4: review the account's supported encryption types and domain settings in the lab.
- Wireshark shows only encrypted application data: confirm you are capturing Kerberos on port 88, not LDAPS.

## Security Considerations

Use synthetic accounts and a lab-only service principal name. Do not capture production authentication. Do not paste ticket values, session keys, or hashes into notes. Record only field names, principal names, encryption types, and times. Kerberos material is sensitive even in a lab because it can be replayed inside that lab. Keep captures local and delete them during cleanup.

## Cleanup

Purge tickets from the lab client and remove the lab service principal name if you created it for this exercise.

```powershell
klist purge
setspn -D HOST/labsvc.lab.local LAB\labsvc1
```

Purpose: remove lab tickets and the lab SPN. Prerequisites: the same rights used to add the SPN. Expected output: confirmation messages. Limitation: if the SPN was pre-existing from another lab, do not remove it. Delete Wireshark capture files after recording observations.

## Review Questions

1. What is the purpose of the AS exchange?
2. What does the TGS exchange produce?
3. Why is the AP exchange between the client and the service?
4. Which event IDs correspond to the AS and TGS exchanges?
5. Why should you record encryption type names rather than ticket bytes?

## References

- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Kerberos authentication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/security/kerberos-authentication) — Microsoft. Accessed 2026-11-27.
- [Microsoft: klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) — Microsoft. Accessed 2026-11-27.
- [Microsoft: setspn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Kerberos Authentication Service](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-kerberos-authentication-service) — Microsoft. Accessed 2026-11-27.
- [Wireshark: Kerberos](https://www.wireshark.org/docs/dfref/k/kerberos.html) — Wireshark. Accessed 2026-11-27.

### Extending the Observation

Add a second domain controller to a later version of the lab and repeat the capture with the client contacting each one. Confirm that ticket requests succeed through both and that the events record the correct server. This prepares for topics such as replication and site awareness.

Change the service principal name to one that does not exist and observe the failure. The client cannot obtain a service ticket for an unknown service. This demonstrates why service principal names matter and why missing ones cause fallback to NTLM, which connects back to the NTLM notes.

Purge tickets between every experiment. A cached ticket hides the AS exchange and makes the capture look incomplete. Record in the lab journal which ticket types were present at the start of each test so that later results can be interpreted correctly.
