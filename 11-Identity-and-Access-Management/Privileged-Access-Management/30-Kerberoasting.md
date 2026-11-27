---
title: Kerberoasting
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - kerberoasting
  - kerberos
  - attack
  - detection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - Microsoft Learn
  - IETF RFC 4120
---

# Kerberoasting

> [!info]+ Key idea
>
> Kerberoasting requests a Kerberos service ticket for an account with a service principal name, then cracks the ticket offline to recover that account's password. It turns a weak service account password into a domain foothold without sending a single wrong password to the domain controller.

> [!warning]+ Authorized practice only
>
> This note explains the mechanism so defenders can detect and prevent it. Use only an isolated lab domain with synthetic service accounts. Do not request tickets or crack material from systems you do not own or have written permission to test.

## Introduction

Kerberoasting is one of the most common ways attackers escalate from a standard domain account to a privileged service account. It was first described publicly in 2014 and remains effective because many organizations still use user accounts to run services and give those accounts weak, static passwords.

The attack exploits a normal feature of Kerberos. Any authenticated domain user can request a service ticket for any service principal name (SPN) in the domain. The domain controller issues the ticket without checking whether the requester actually uses the service. Part of the ticket is encrypted with the service account's key. An attacker captures that portion and guesses the service account password offline.

Because the guessing happens offline, the domain controller never sees failed logons. There is no account lockout and no obvious brute-force signal. Detection therefore depends on spotting unusual ticket requests.

MITRE ATT&CK classifies Kerberoasting as T1558.003 under Steal or Forge Kerberos Tickets. Related variants and defenses appear in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]], [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]], and [[27-Service-Account-Governance|Service Account Governance]].

## Background: Service Principal Names and TGS-REP

A service principal name (SPN) uniquely identifies an instance of a service in a directory. Kerberos uses the SPN to map a requested service to the account that runs it. For example, a database service might have an SPN of the form `MSSQLSvc/server.lab.local:1433`. An account that runs the service has that SPN registered on it.

The relevant Kerberos message is the TGS-REP, the reply to a ticket-granting service request. When a client asks for a service ticket, the ticket-granting service (TGS) on the domain controller builds a ticket for the target service. The TGS encrypts the ticket with the service account's long-term key, derived from that account's password. The client receives the ticket.

The crucial weakness: the encrypted portion is visible to the client, and it can be tested offline. If the service account password is weak, an attacker can guess it by trying candidate passwords and checking whether the resulting key decrypts the ticket correctly.

> [!note]+ RC4 is the classic target
>
> Historically, many service tickets were encrypted with RC4 (Kerberos etype 23). RC4 key derivation is fast, which makes offline guessing practical. Moving service accounts to AES (etypes 17 and 18) raises the cost, but a weak password is still a weak password.

## Attack Prerequisites

- A valid domain account and a ticket-granting ticket (TGT). Any authenticated user can request service tickets, so no administrative rights are required to start.
- At least one account in the domain with an SPN registered. This is typically a service account.
- The account with the SPN must be a user account, not a computer account, because computer passwords are long and random and change automatically.
- The ticket must use an encryption type the attacker can crack. RC4 is the common case.
- Offline cracking hardware or software, and time proportional to password strength.

> [!important]+ Why privileged service accounts matter
>
> Many organizations place service accounts in privileged groups such as Domain Admins or give them broad rights on servers. A cracked service account password then becomes a domain administrator password. This is why service account governance in [[27-Service-Account-Governance|Service Account Governance]] is a direct defense.

## Attack Mechanism

The attack proceeds in stages.

1. Enumeration. The attacker finds accounts with SPNs. This can be done through directory queries available to any authenticated user.
2. Ticket request. For each SPN, the attacker asks the domain controller for a service ticket using their own valid TGT. The request is normal Kerberos traffic.
3. Extraction. The attacker takes the encrypted portion of the TGS-REP and formats it for offline cracking.
4. Offline guessing. The attacker tries candidate passwords. Each candidate is converted to the service account's key, and the ticket is tested for successful decryption.
5. Use. Once the password is recovered, the attacker authenticates as the service account and inherits its rights.

```mermaid
flowchart TD
  A["Attacker holds valid TGT"] --> B["Enumerate accounts with SPNs"]
  B --> C["Request service tickets via TGS-REQ"]
  C --> D["Receive TGS-REP encrypted with service key"]
  D --> E["Export encrypted ticket portion"]
  E --> F["Guess passwords offline"]
  F["Guess passwords offline"] --> G{"Password recovered"}
  G -->|"Yes"| H["Authenticate as service account"]
  G -->|"No"| I["Continue guessing or choose another SPN"]
  H --> J["Privilege escalation and lateral movement"]
```

The diagram shows why the domain controller sees nothing abnormal at the cracking stage. All traffic ends at step D. Everything after that is offline on the attacker's machine. Defenders must therefore detect at steps B and C, which are visible in directory service logs.

### Variants

- AS-REP roasting (MITRE T1558.004) targets accounts with Kerberos preauthentication disabled. The attacker sends an AS-REQ without the encrypted timestamp and receives an AS-REP that contains data encrypted with the user's password. This is similar in spirit but uses a different message. Verify that all accounts have preauthentication enabled.
- Password spraying against service accounts is a noisy alternative. Kerberoasting is quieter because it generates no failed logons.

## Security Impact

- Recovery of a service account password that was never sent over the network.
- Privilege escalation if the service account is over-privileged.
- Lateral movement to servers where the service account can log on.
- Persistent access that survives a user password reset, because the service account is separate.
- Enablement of further attacks such as Pass-the-Ticket or forged tickets.

The business impact depends on the service account's rights. A cracked account that only reads a reporting database is a limited problem. A cracked account in Domain Admins is a domain compromise.

## Indicators of Compromise

- A single account requesting many different service tickets in a short period. This is the strongest indicator.
- Service ticket requests using RC4 encryption where AES is the norm.
- Requests for SPNs that the account's owner never uses.
- Enumeration of accounts with SPNs through directory queries.
- A service account authenticating interactively or from an unusual workstation after a ticket request spike.
- Unusual process execution on a host that then begins requesting tickets, such as a scripting host.
- A service account password change followed by renewed logons from unexpected hosts.

> [!note]+ Baseline first
>
> Some applications legitimately request many service tickets. Backup systems, monitoring tools, and management servers are common examples. Build a baseline of normal ticket volume per account before alerting.

## Detection Sources

| Data source | What it reveals |
|---|---|
| Domain controller Security log, Event 4769 | Service ticket requests with account name, SPN, and encryption type |
| Domain controller Security log, Event 4768 | TGT requests, useful for AS-REP roasting detection |
| Directory service access logs | Enumeration of SPN attributes |
| Sysmon Event ID 1 | Process creation on hosts that then request tickets |
| EDR telemetry | Script execution and directory query behavior |
| Identity governance tools | Changes to SPNs and privileged group membership |

Event 4769 fields of interest include the account name, service name, ticket encryption type, and source IP. In many environments, ticket encryption type `0x17` indicates RC4. Verify the exact mapping on your Windows version.

### Example: Counting Service Tickets per Account

This PowerShell snippet reads Event 4769 from a domain controller log and counts service tickets by requested account. Run it in a lab with synthetic data. It is a defensive query.

```powershell
# Purpose: count service ticket requests per account in the last day.
# Prerequisites: audit policy "Audit Kerberos Service Ticket Operations" enabled.
# Dependencies: built-in PowerShell only.
# Security: read-only; point at lab data or a SIEM export.
$filter = @{
    LogName   = "Security"
    Id        = 4769
    StartTime = (Get-Date).AddDays(-1)
}
Get-WinEvent -FilterHashtable $filter -ErrorAction SilentlyContinue |
    ForEach-Object {
        $xml = [xml]$_.ToXml()
        $d = @{}
        foreach ($item in $xml.Event.EventData.Data) { $d[$item.Name] = $item."#text" }
        [pscustomobject]@{
            Time     = $_.TimeCreated
            Account  = $d.TargetUserName
            SPN      = $d.ServiceName
            Etype    = $d.TicketEncryptionType
            SourceIp = $d.IpAddress
        }
    } |
    Group-Object Account |
    Sort-Object Count -Descending |
    Select-Object Count, Name |
    Format-Table -AutoSize
```

Explanation of the code: the filter selects Event 4769 from the past day. Each event is parsed from XML to read named fields reliably. The output objects capture the requesting account, requested SPN, ticket encryption type, and source address. Results are grouped by account and sorted by count, so an account with an unusual spike appears at the top. Expected output is a table of counts and account names; an empty table means no events. Errors occur if the channel is unavailable or auditing is disabled. Limitations: the query does not identify which SPNs are unusual, and legitimate high-volume applications will appear. Add an SPN-level breakdown and tune thresholds. Code validation: `NOT_TESTED`.

### Example: Splunk-Style Alert

```text
index=windows EventCode=4769 TicketEncryptionType=0x17
| stats count dc(ServiceName) as distinct_spns by TargetUserName, IpAddress
| where distinct_spns > 5 AND count > 10
```

Explanation: this search selects service ticket requests using RC4, counts them, and counts distinct SPNs per account and source address. It flags accounts that request more than five distinct SPNs and more than ten tickets. Expected output is a short list of candidate accounts for investigation. Limitations: thresholds are illustrative and must be baselined; AES-only environments would produce no results. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

### Eliminate Weak Service Account Passwords

- Replace user accounts used as service accounts with group managed service accounts (gMSA) where possible. gMSA passwords are long, random, and rotated automatically by Windows.
- If a user service account is required, use a long password of at least 25 characters with high entropy, as recommended in MITRE mitigation M1027.
- Use a password vault as described in [[08-Credential-Vault-Architecture|Credential Vault Architecture]] and rotate on a schedule in [[38-Secret-Rotation|Secret Rotation]].

### Reduce Privilege

- Never place service accounts in Domain Admins unless there is no alternative, and document the exception.
- Grant only the rights the service needs. See [[22-Least-Privilege-for-Admin|Least Privilege for Admin]].
- Deny interactive logon to service accounts where possible.

### Strengthen Kerberos

- Move service accounts to AES encryption and disable RC4 where compatibility allows. Verify that all relying services support AES before enforcing the change.
- Enable Kerberos preauthentication for all accounts and audit changes. Kerberos preauthentication is enabled by default; accounts with it disabled are open to AS-REP roasting.
- Monitor for SPN changes, which can indicate an attacker preparing a target.

### Detect

- Forward Event 4769 and 4768 to a central SIEM that attackers cannot modify.
- Alert on the patterns above with baselined thresholds.
- Correlate ticket spikes with process creation on the requesting host.

## Incident Response

1. Identify the account whose password was likely cracked. Look for the ticket spike in Event 4769.
2. Reset that service account password immediately and restart the associated service so it uses the new credential. Coordinate with application owners.
3. Review the account's privileges and remove unnecessary rights.
4. Search for logons by that account from unexpected hosts.
5. Investigate the host that requested the tickets. Look for LSASS access, unusual processes, and other credential theft indicators from [[28-Credential-Theft|Credential Theft]].
6. If the service account was privileged, treat the domain as compromised and follow the more extensive response in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].
7. Convert the service account to a gMSA if feasible, or place its secret in a vault with rotation.
8. Update detection thresholds with the observed baseline.

> [!warning]+ Service disruption
>
> Resetting a service account password can stop a production service until its configuration is updated. In a lab, this is harmless. In production, plan the reset with the service owner and rotate dependent secrets first.

## Advanced Considerations

### RC4 versus AES Cost

RC4 key derivation from a password is fast. AES key derivation through the Kerberos string-to-key function is slower, especially with iterated salt. This is why AES tickets resist offline guessing better. It is not a substitute for a strong password.

### Computer Accounts Are Poor Targets

Computer account passwords are long random values that Windows changes automatically. An attacker gains little from roasting a computer account. This is one reason gMSA is a strong defense: it turns a user service account into a managed machine-like identity.

### Detection Limits

Kerberoasting traffic is indistinguishable from legitimate ticket requests at the protocol level. The only difference is volume and pattern. An attacker who requests one ticket per hour from a quiet account may evade a simple threshold rule. Behavior analytics and correlation with endpoint telemetry improve detection.

### Relationship to Golden Ticket

Kerberoasting recovers a service account password. Golden Ticket forging requires the KRBTGT key. These are different secrets. A Kerberoasting compromise can still lead to a Golden Ticket if the roasted account is privileged enough to perform DCSync. The attack chain is described in [[32-DCSync|DCSync]] and [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

## Common Mistakes and Misconceptions

- Believing that account lockout policy stops Kerberoasting. It does not; there are no failed logons.
- Assuming any authenticated user cannot request tickets for services they do not use. Kerberos allows it.
- Thinking AES alone fixes the problem. A weak password is still weak.
- Leaving preauthentication disabled on accounts for compatibility reasons without documenting and monitoring the exception.
- Ignoring service accounts in access reviews because they are not people.

## Relationship to Other Controls

Kerberoasting begins with a valid identity and a weak service secret. Credential theft in [[28-Credential-Theft|Credential Theft]] is the broader context. Reuse of the cracked material is covered in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. Forged tickets are in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]]. Service account hardening is implemented in [[42-Service-Account-Audit|Service Account Audit]] and [[27-Service-Account-Governance|Service Account Governance]], with a hands-on exercise in [[Privileged-Account-Audit-Lab|Privileged Account Audit Lab]]. For protocol detail, see the Active Directory domain notes under `Active-Directory/`; Kerberos is RFC 4120 with the AS-REQ/AS-REP, TGS-REQ/TGS-REP, and AP-REQ/AP-REP sequence.

## The SPN Lifecycle

Every service account that registers a service principal name becomes a potential target. The lifecycle has four stages. An administrator registers the SPN when the service is deployed. The account authenticates to the directory when the service starts. Clients request tickets for the SPN when they use the service. Eventually the service is retired, but the SPN often remains registered on the account.

That last stage is where risk accumulates. An abandoned SPN on a forgotten service account still allows any domain user to request a service ticket for it. If the account password is weak and unchanged, the ticket can be cracked long after the service was decommissioned. Regular review of SPNs is therefore part of a Kerberoasting defense.

Enumeration is easy for an attacker because directory attributes are readable by authenticated users. A single query can list every account with an SPN. Defenders can use the same query to build their inventory. The PowerShell example in the audit note [[42-Service-Account-Audit|Service Account Audit]] does exactly that.

## Offline Cracking Economics

The cost of guessing a password offline depends on password entropy and on the speed of key derivation. RC4 tickets are favorable to an attacker because deriving the key is fast. AES tickets are slower to test. This is why moving service accounts to AES increases resistance.

Speed is only part of the story. A long, random password makes the search space enormous. This is why MITRE mitigation M1027 recommends passwords of at least 25 characters for service accounts. A 25-character random password is far beyond practical offline guessing, even with fast key derivation.

Group managed service accounts are better still. Their passwords are long, random, and changed automatically by Windows. An attacker cannot feasibly guess them, and the rotation removes the value of any captured ticket. When a service account cannot be converted to gMSA, place its password in a vault and rotate it on a schedule as described in [[38-Secret-Rotation|Secret Rotation]].

## Detailed Event 4769 Analysis

Event 4769 records a service ticket request. The fields most useful for detection are the requesting account, the service name or SPN, the ticket encryption type, the source address, and the result code. Build a baseline by collecting several weeks of events and grouping them by requesting account and SPN.

Look for three patterns. First, one account requesting many distinct SPNs in a short window. Second, an account requesting an SPN it has never requested before, especially a high-value SPN. Third, requests that use an encryption type inconsistent with your policy, such as RC4 in an AES-only environment.

Compare the requesting account with the source host. A service account used interactively from a workstation is suspicious. A standard user account requesting a database service ticket from a host that never runs the client application is suspicious. Combine these with process creation telemetry on the source host for stronger confidence.

## Migration to gMSA: A Practical Plan

Converting a user service account to a group managed service account takes planning. First, confirm that the application supports gMSA. Most Windows services do, but some cross-platform or third-party applications do not. Second, identify every host where the account runs. Third, create the gMSA in the lab domain and grant the host computer accounts permission to retrieve its password. Fourth, reconfigure the service to use the gMSA. Fifth, verify that the service starts and authenticates. Sixth, remove the old account after a monitoring period.

Do this in a lab first. A failed conversion can stop a service. Monitor authentication failures during the overlap. Keep the old account disabled rather than deleted until you are confident, so it can be restored if needed.

## Detection Tuning and False Positives

The most common false positives are backup systems, monitoring agents, and management servers that legitimately request many service tickets. These systems often have a small set of accounts and a predictable list of SPNs. Add them to an allowlist with an owner and a review date, and alert if their behavior changes.

Another source of noise is application startup. A service that restarts frequently may request the same ticket many times. Distinguish repeated requests for one SPN from requests for many different SPNs. The latter is much more indicative of Kerberoasting.

Tune thresholds with real data rather than guesses. Start with a high threshold to limit noise, then lower it while monitoring alert quality. Record every false positive and the reason, so future tuning is evidence-based.

## Questions Practitioners Ask

Does enabling AES stop Kerberoasting? It raises the cost of offline guessing, but it does not fix a weak password. A short password can still be guessed with AES, just more slowly. Treat AES as one layer and combine it with long passwords or gMSA.

Can an attacker Kerberoast without a domain account? No. The attacker needs a valid ticket-granting ticket, which requires an authenticated account. Any standard user will do, which is why the technique is so widely available. This also means that reducing the number of accounts is less effective than making service credentials strong.

Why do service accounts end up in privileged groups? Usually because a deployment needed rights quickly and nobody removed them afterward. This is an ownership problem more than a technical problem. Assign an owner to every service account and review membership on a schedule.

What if the service cannot use gMSA? Store the password in a vault, retrieve it at runtime, and rotate it on a schedule. Use a password of at least 25 random characters. Deny interactive logon and restrict the hosts where the account can authenticate.

Can detection be perfect? No. Ticket requests are normal traffic. Detection depends on patterns and baselines, so it will always have false positives and false negatives. Combine it with prevention so that a missed alert does not mean a domain compromise.

How do I test my detection? In the lab, request tickets for several SPNs from a synthetic user and confirm that your rule fires. Then run a legitimate application that requests tickets and confirm that your allowlist prevents a false alert. Record both results.


## Summary

Kerberoasting exploits the fact that any domain user can request a service ticket for any SPN. The ticket portion is encrypted with the service account's key, so an attacker can guess the password offline without generating failed logons. Defenses are managed service accounts, long strong passwords, AES encryption, least privilege, and monitoring of ticket request patterns. Detection relies on Event 4769 analysis because the cracking itself is invisible to the network.

## References

- [MITRE ATT&CK: Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: AS-REP Roasting (T1558.004)](https://attack.mitre.org/techniques/T1558/004/) — The MITRE Corporation. Accessed 2026-11-27.
- [IETF RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Service principal names](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Kerberos authentication and ticket encryption](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK Mitigation: Password Policies (M1027)](https://attack.mitre.org/mitigations/M1027/) — The MITRE Corporation. Accessed 2026-11-27.
