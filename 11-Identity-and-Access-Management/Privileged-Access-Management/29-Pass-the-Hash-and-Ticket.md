---
title: Pass-the-Hash and Pass-the-Ticket
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - pass-the-hash
  - pass-the-ticket
  - attack
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - Microsoft Learn
  - IETF RFC 4120
---

# Pass-the-Hash and Pass-the-Ticket

> [!info]+ Key idea
>
> Pass-the-Hash and Pass-the-Ticket reuse stolen authentication material without knowing the password. The attacker presents a hash or a ticket directly, so the system sees a valid identity and grants access.

> [!warning]+ Authorized practice only
>
> This note is written for detection and defense in an isolated Windows lab domain with synthetic accounts. Do not attempt these techniques on systems without written permission. No real hashes, tickets, or credentials appear in any example.

## Introduction

Pass-the-Hash (PtH) and Pass-the-Ticket (PtT) are lateral movement techniques. They follow credential theft in the attack chain. The attacker already holds a password hash or a Kerberos ticket. Instead of cracking the hash to recover a password, the attacker replays the material as-is.

The importance of these techniques is hard to overstate. They explain why an attacker can move across a network even when passwords are long and complex. Password complexity does not help if the hash is accepted directly. This is one of the key reasons privileged access management emphasizes isolation, unique local credentials, and short-lived access.

MITRE ATT&CK classifies both under Use Alternate Authentication Material. Pass-the-Hash is T1550.002 and Pass-the-Ticket is T1550.003. Overpass-the-Hash, a related variant, uses a hash to obtain a Kerberos ticket. The defensive goal is to make stolen material hard to obtain, hard to reuse, and visible when used.

## Background: Why Hashes and Tickets Work

To understand replay, you must understand what the authentication protocol actually checks.

### NTLM and the Hash

NT LAN Manager (NTLM) is a challenge-response authentication protocol. The client does not send the password or the hash over the network. Instead, the server sends a random challenge. The client computes a response using the NT hash of the password as a key. The server verifies the response.

The critical detail is that the response depends only on the hash, not on the plaintext password. If an attacker possesses the hash, they can compute a valid response to any challenge. The attacker never needs the password. This is the entire basis of Pass-the-Hash.

The NT hash is an MD4-based digest of the password. It is not a salted, slow password hash designed for storage. It is a credential that the protocol uses directly. That is why it is dangerous.

### Kerberos and the Ticket

Kerberos is a ticket-based authentication protocol defined in RFC 4120. The message sequence is AS-REQ and AS-REP to obtain a ticket-granting ticket (TGT), then TGS-REQ and TGS-REP to obtain a service ticket, then AP-REQ and AP-REP to use the service ticket.

A ticket is encrypted with a key that the ticket-granting service or the target service can decrypt. The client does not need its password to use a ticket. It only needs to present the ticket and prove possession through an authenticator. If an attacker steals a ticket from memory, they can present it. This is Pass-the-Ticket.

> [!note]+ Bearer-like behavior
>
> Both hashes and tickets behave like bearer credentials once captured. Possession is enough. That is why protection focuses on where the material lives and how long it remains valid.

## Attack Prerequisites

For Pass-the-Hash:

- The attacker must first obtain a valid NT hash. Common sources are LSASS memory, the SAM database, or a previous DCSync operation. See [[28-Credential-Theft|Credential Theft]].
- The attacker needs code execution on a host from which the target is reachable.
- The target must accept NTLM authentication. Many environments still allow NTLM for compatibility.
- For remote interactive use, the account must have the right to log on from the network. Local accounts are affected by User Account Control (UAC) remote restrictions, which are controlled by `LocalAccountTokenFilterPolicy`.

For Pass-the-Ticket:

- The attacker must obtain a valid ticket, usually a TGT or a service ticket, from memory or a cached credential file.
- The ticket must still be within its lifetime.
- The attacker must reach a service that accepts Kerberos authentication.
- For a service ticket, the ticket must be for the target service. A TGT is more flexible because it can be used to request further service tickets.

> [!important]+ Overpass-the-Hash
>
> With a hash, an attacker can request a Kerberos TGT as if they knew the password. This is called overpass-the-Hash. It converts an NTLM hash into a Kerberos ticket, which then enables Pass-the-Ticket. Defenders should detect the combination of NTLM-style logons and unusual ticket issuance.

## Attack Mechanism

### Pass-the-Hash Flow

1. The attacker captures an NT hash for a user or service account.
2. The attacker presents the hash in an NTLM authentication exchange with a target host.
3. The target sends a challenge.
4. The attacker computes the correct response using the stolen hash.
5. The target accepts the response and creates a logon session.
6. The attacker uses that session to access files, execute commands, or move further.

### Pass-the-Ticket Flow

1. The attacker extracts a ticket from memory or from a credential cache.
2. The attacker injects the ticket into a logon session on a host they control.
3. The attacker requests a service ticket using the stolen TGT, or presents a stolen service ticket directly.
4. The target service accepts the ticket and grants access.
5. The attacker operates as the ticket's identity until the ticket expires.

```mermaid
flowchart TD
  A["Attacker captures hash or ticket"] --> B{"Material type"}
  B -->|"NT hash"| C["Compute NTLM response to challenge"]
  B -->|"Kerberos ticket"| D["Inject ticket into logon session"]
  C --> E["Target creates logon session"]
  D --> F["Request or present service ticket"]
  F --> G["Target service grants access"]
  E --> H["Lateral movement"]
  G["Target service grants access"] --> H["Lateral movement"]
```

The diagram shows the two branches. An NT hash is used in an NTLM challenge-response exchange. A Kerberos ticket is injected and then used to obtain or present a service ticket. Both branches end in lateral movement. The defensive takeaway is that you must break the chain at the capture step or detect the unusual use at the session step.

### Difference from Cracking

Cracking converts a hash into a password through guessing. It is slow and may never succeed. Pass-the-Hash skips that step entirely. It is fast and reliable. This is why focusing only on password policy misses the real risk.

## Security Impact

- Lateral movement across hosts using the same local administrator hash. This is possible when local administrator passwords are reused.
- Privilege escalation when the stolen hash belongs to a privileged account.
- Access to services and data using a service account ticket.
- Persistence through tickets that remain valid for hours, or through forged tickets described in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].
- Audit confusion, because the resulting sessions appear to belong to a legitimate identity.

The scale of impact depends on credential overlap. If the same account is administrator on many hosts, one hash opens all of them. Microsoft guidance has long recommended limiting local administrator membership and using unique local passwords to break this overlap.

## Indicators of Compromise

- NTLM network logons (LogonType 3) by administrative accounts from unexpected workstations.
- A logon session that appears without a corresponding interactive logon or credential entry.
- An account authenticating to a host where it has no business reason to log on.
- Use of a service account from an interactive or workstation context.
- Kerberos service ticket requests that follow an NTLM logon from the same host shortly before.
- A process with LSASS handle access followed by new remote logons.
- Tickets with unusual lifetimes or encryption types, which may indicate forgery.
- Authentication from a source host at an unusual time.

> [!note]+ Correlation is essential
>
> A single NTLM network logon is normal. A suspicious pattern is an NTLM network logon using a privileged account, from a workstation that rarely hosts that account, with no matching interactive logon. Build rules that combine signals.

## Detection Sources

| Data source | What it reveals |
|---|---|
| Windows Security log, Event 4624 | Logon type, authentication package, source host |
| Windows Security log, Event 4768 and 4769 | Kerberos ticket issuance and service ticket requests |
| Sysmon Event ID 10 | Process access to LSASS, a likely source of material |
| Sysmon Event ID 1 | Process creation, including unusual tools |
| Directory service logs | Ticket requests and replication activity |
| Identity provider logs | Cloud sign-ins and token issuance |
| EDR telemetry | In-memory ticket injection and credential theft behavior |

### Example: Finding NTLM Network Logons by Privileged Accounts

This PowerShell query reads successful network logons that used NTLM and filters for a synthetic lab administrative account. It is a defensive hunt, not an attack.

```powershell
# Purpose: list recent NTLM network logons for a lab admin account.
# Prerequisites: security auditing enabled, rights to read the log.
# Dependencies: built-in PowerShell cmdlets only.
# Security: read-only; run against synthetic lab data.
$filter = @{
    LogName   = "Security"
    Id        = 4624
    StartTime = (Get-Date).AddHours(-12)
}
Get-WinEvent -FilterHashtable $filter -ErrorAction SilentlyContinue |
    ForEach-Object {
        $xml = [xml]$_.ToXml()
        $data = @{}
        foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d."#text" }
        [pscustomobject]@{
            Time        = $_.TimeCreated
            User        = $data.TargetUserName
            LogonType   = $data.LogonType
            AuthPackage = $data.AuthenticationPackageName
            Source      = $data.WorkstationName
        }
    } |
    Where-Object {
        $_.LogonType -eq "3" -and
        $_.AuthPackage -eq "NTLM" -and
        $_.User -eq "lab_admin"
    } |
    Format-Table -AutoSize
```

Explanation of the code: the filter selects Event ID 4624 from the last 12 hours. Each event is converted to XML so that named fields can be read reliably. The object output shows time, user, logon type, authentication package, and source workstation. The final filter keeps only NTLM network logons for the synthetic account `lab_admin`. Expected output is a table of matching logons or an empty table. Errors occur if the log is not readable or auditing is disabled. Limitations: the account name is lab-specific and must be replaced with a real baseline; the query does not prove an attack. Code validation: `NOT_TESTED`.

### Example: Correlation Rule Concept

A detection rule with higher confidence looks like this pseudo-query. It is illustrative and uses no real data.

```text
Event 4624 LogonType=3 AuthPackage=NTLM TargetUser in privileged_set
  within 10 minutes of
Sysmon Event 10 TargetImage=lsass.exe GrantedAccess includes read
  on the same WorkstationName
```

Explanation: the rule requires both an NTLM network logon by a privileged account and a prior LSASS access on the same host. This is stronger than either event alone. Expected output is a short list of high-confidence alerts. Limitations: timing windows and privileged sets need tuning. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

### Break Credential Overlap

- Remove domain users from local administrator groups on multiple hosts. Microsoft guidance treats broad local administrator membership as equivalent to a domain-wide credential.
- Deploy Windows LAPS so that every local administrator account has a unique, rotating password. A hash stolen from one host then fails elsewhere.
- Apply KB2871997 or later guidance on supported systems to reduce default local administrator access over the network.

### Apply UAC Remote Restrictions

The registry value `LocalAccountTokenFilterPolicy` under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` controls whether local accounts get full administrative tokens on network logon. Keeping UAC restrictions in place limits Pass-the-Hash with local accounts. Group Policy provides a setting described as applying UAC restrictions to local accounts on network logons. Verify the exact policy name on your version.

### Reduce What Can Be Stolen

- Enable Credential Guard and LSASS protection to make memory capture harder.
- Limit the number of accounts with privileged rights.
- Use group managed service accounts for services so that passwords are managed automatically.
- Avoid caching domain credentials where not required.

### Limit Ticket Reuse

- Keep ticket lifetimes short where policy allows.
- Disable RC4 encryption for Kerberos where possible and move to AES. RC4-based tickets are easier to abuse and are a focus of Kerberoasting detection.
- Reset the KRBTGT password twice, with replication in between, after a suspected domain compromise.

### Detect and Respond Fast

- Centralize logs so the attacker cannot delete local evidence.
- Alert on the correlated patterns described above.
- Use just-in-time privilege from [[05-Just-in-Time-Access|Just-in-Time Access]] and [[40-Temporary-Privileged-Access|Temporary Privileged Access]] to reduce the number of standing privileged accounts.

## Incident Response

1. Identify the source host where the material was captured. Isolate it and preserve memory and logs.
2. Determine which account was reused and where it authenticated.
3. Reset the affected account password and any related service credentials.
4. If a ticket was stolen, purge tickets on affected hosts and reset the relevant account so issued tickets become invalid.
5. If a KRBTGT compromise is suspected, perform the documented double reset with replication between resets.
6. Search for further LSASS access and for new privileged group memberships.
7. Rebuild compromised hosts from known-good media rather than trusting in-place cleanup.
8. Update detection rules and reduce credential overlap to prevent recurrence.

> [!warning]+ Reset coordination
>
> Resetting a widely used service account can break applications. Coordinate the reset with service owners and rotate dependent secrets in the correct order. See [[38-Secret-Rotation|Secret Rotation]] for a safe rotation pattern.

## Advanced Considerations

### RestrictedAdmin and Remote Interactive Use

Some remote desktop configurations allow logon with a hash through a RestrictedAdmin mode. This removes the need for a plaintext password but increases risk if an attacker holds the hash. Evaluate whether this mode is required in your environment and restrict it to dedicated administrative jump hosts.

### Pass-the-Ticket in Cloud and Hybrid Settings

Hybrid identity introduces device identities and cloud-issued tickets. A stolen ticket may be usable against a cloud service without touching the on-premises domain. Monitor the identity provider as carefully as the domain controller.

### Kerberos Encryption Types

Tickets encrypted with older algorithms such as RC4 are weaker and easier to forge or crack. Modern environments should prefer AES encryption types. When you change encryption support, verify that all services still authenticate before enforcing the change.

### Detection Trade-offs

A rule that alerts on every NTLM privileged logon will flood analysts. Tune with a baseline of normal administrative behavior. Prefer correlation with process-level telemetry. Record known-good management systems and exclude them carefully so that exclusions do not hide real attacks.

## Common Mistakes and Misconceptions

- Assuming a strong password policy prevents Pass-the-Hash. It does not; the hash is used directly.
- Reusing one local administrator password across the fleet. This maximizes blast radius.
- Treating MFA as a defense against replay of an existing session or ticket.
- Disabling UAC remote restrictions for convenience.
- Forgetting that tickets remain valid after a password change until purged or expired.

## Relationship to Other Controls

The foundation is credential theft in [[28-Credential-Theft|Credential Theft]]. Ticket forging builds on the same stolen material in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]]. Service ticket abuse is described in [[30-Kerberoasting|Kerberoasting]]. Directory replication as a source of hashes is in [[32-DCSync|DCSync]]. Session reuse against applications is in [[33-Session-Hijacking|Session Hijacking]].

Defensive implementation is covered in [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]], [[23-Privileged-Account-Separation|Privileged Account Separation]], [[26-Secrets-Protection|Secrets Protection]], and [[41-Administrative-Session-Logging|Administrative Session Logging]]. For Kerberos protocol mechanics, see the Active Directory notes under `Active-Directory/`; the style guide confirms Kerberos is RFC 4120 with the AS-REQ/AS-REP, TGS-REQ/TGS-REP, and AP-REQ/AP-REP message sequence.

## NTLM Challenge-Response in More Detail

To understand why a hash is enough, look at the NTLM exchange. The client sends a negotiation message that declares supported options. The server replies with a challenge, a random number chosen for this authentication. The client computes a response using a key derived from the NT hash of the password together with the challenge. The server sends the challenge and response to a domain controller or verifies them locally for a local account. The domain controller recomputes the expected response from the stored hash and compares.

The password never appears in this exchange. Neither does the hash itself. What crosses the network is a response that is valid only for this challenge. But an attacker who holds the hash can compute the same response for any challenge. That is the entire weakness. The protocol treats the hash as the secret, so replaying the hash is equivalent to knowing the password for authentication purposes.

Newer NTLM versions use stronger response construction than the original protocol, but the core property remains. The response is derived from the password hash. Defenders therefore cannot rely on the protocol to distinguish the real user from someone holding the hash. They must rely on context: where the logon came from, which account was used, and what happened next.

## Kerberos Ticket Lifecycle and Reuse

Kerberos tickets have a lifetime set by policy. A ticket-granting ticket is used to request service tickets. A service ticket is used to access one service. Both are stored in a credential cache on the client. In Windows, much of this material lives in memory and can be read by a process with sufficient rights.

A stolen TGT is more valuable than a stolen service ticket because it can produce more service tickets. A stolen service ticket is already scoped to one service but can be used without contacting a domain controller, which makes it quieter. Renewal extends a ticket within limits, and a stolen renewable ticket can therefore remain useful longer than a casual reading of the lifetime suggests.

Password reset does not always end ticket reuse immediately. Existing tickets remain valid until they expire or are purged. This is why incident response includes purging tickets on affected hosts and, for domain-wide incidents, resetting the KRBTGT account twice with replication in between.

## Lab Scenario Walkthrough

In an isolated lab, create two workstations and a synthetic domain. Give a standard user local administrator rights on the first workstation. From that workstation, demonstrate that a hash captured from memory can authenticate to the second workstation when the same local password is used. Then change the local password on the second workstation through the lab's password management tool and show that the same hash no longer works. This exercise makes credential overlap visible.

Next, use a dedicated administrative account that is not a local administrator on either workstation. Show that the same hash capture does not grant administrative access on the second host. This demonstrates the value of account separation from [[23-Privileged-Account-Separation|Privileged Account Separation]].

For the ticket side, obtain a TGT for a synthetic user on one host and show that it can be used from another host in the lab. Then shorten the ticket lifetime through policy in the lab and observe that the reuse window shrinks. Record each observation as your own lab result. Do not transfer any material out of the lab.

## Building High-Confidence Detections

A useful detection rule for these techniques combines events across sources. Start with an authentication event that uses NTLM and has logon type 3. Add a condition that the account is in a privileged set. Add a condition that the source workstation is not an approved administrative host. Finally, add a process-level signal from the same host, such as a handle to LSASS or an unusual script interpreter. Each condition reduces false positives.

For overpass-the-hash, look for a sequence: NTLM-based activity followed closely by Kerberos ticket issuance for the same account from the same host. This pattern is unusual because a normal user obtains a TGT through an interactive sign-in, not through an NTLM network logon.

For ticket reuse, look for the same ticket or account appearing from two source addresses in a short window, especially when one is a workstation and the other is a server. Correlate with group membership changes that occur shortly after.

## Control Effectiveness Metrics

Measure whether the defenses are working. Useful indicators include the percentage of hosts with unique local administrator passwords, the percentage of privileged accounts that are members of the Protected Users group, the median ticket lifetime for privileged accounts, and the number of domain user accounts with local administrator rights on more than one host. Track these over time. A downward trend in credential overlap means the same stolen hash causes less damage.

Also measure detection: the percentage of Tier 0 hosts forwarding process telemetry, the number of tested detection rules, and the time from alert to triage. These numbers tell you whether you would see a replay attack and how quickly you could respond.

## Summary

Pass-the-Hash and Pass-the-Ticket replay stolen authentication material instead of cracking it. NTLM accepts a hash as proof because the response depends only on the hash. Kerberos accepts a valid ticket until it expires. The main defenses are to break credential overlap with unique local passwords and LAPS, protect memory with Credential Guard and LSASS protection, reduce standing privilege with just-in-time access, and detect correlated behavior across logon and process events.

## References

- [MITRE ATT&CK: Pass the Hash (T1550.002)](https://attack.mitre.org/techniques/T1550/002/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: Pass the Ticket (T1550.003)](https://attack.mitre.org/techniques/T1550/003/) — The MITRE Corporation. Accessed 2026-11-27.
- [IETF RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK Mitigation: Privileged Account Management (M1026)](https://attack.mitre.org/mitigations/M1026/) — The MITRE Corporation. Accessed 2026-11-27.
- [Microsoft: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Use Alternate Authentication Material (T1550)](https://attack.mitre.org/techniques/T1550/) — The MITRE Corporation. Accessed 2026-11-27.
