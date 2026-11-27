---
title: Service Account Audit
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - service-accounts
  - audit
  - powershell
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn
  - MITRE ATT&CK
  - NIST
---

# Service Account Audit

> [!info]+ Key idea
>
> A service account audit finds non-human identities, measures their privileges and exposure, and removes access that is no longer needed. It reduces the standing power of accounts that are common targets for Kerberoasting and credential theft.

> [!warning]+ Authorized practice only
>
> All examples use an isolated lab domain and synthetic accounts such as `svc_backup` and `svc_report`. Do not modify real service accounts. Verify scripts in the lab before any production use.

## Introduction

Service accounts run services, scheduled tasks, and applications. They are non-human identities, but they often hold significant privileges. They are also easy to forget. A service account created for a migration may remain a domain administrator years later.

Service accounts are attractive to attackers for three reasons:

- They often have static passwords that are rarely changed.
- They are frequently over-privileged.
- Many register service principal names, which makes them targets for Kerberoasting in [[30-Kerberoasting|Kerberoasting]].

A regular audit answers four questions: which service accounts exist, what can they do, where can they log on, and when were they last used. This note shows how to answer those questions with PowerShell and Python, and how to act on the results. Governance context is in [[27-Service-Account-Governance|Service Account Governance]], and the hands-on exercise is [[Privileged-Account-Audit-Lab|Privileged Account Audit Lab]].

## Audit Dimensions

| Dimension | Question | Why it matters |
|---|---|---|
| Existence | Which accounts are service accounts | Unknown accounts cannot be governed |
| Privilege | Are they in privileged groups | Excessive rights increase blast radius |
| Authentication | Do they use gMSA or a static password | Static passwords are reusable |
| Exposure | Can they log on interactively | Interactive logon widens attack surface |
| SPNs | Which SPNs are registered | SPNs make accounts roastable |
| Activity | When did they last authenticate | Stale accounts should be removed |
| Ownership | Who owns the account | No owner means no review |
| Password age | When was the password last changed | Old static passwords are risky |

## Building an Inventory

### Example: List Accounts with Service Principal Names

```powershell
# Purpose: inventory lab accounts that have SPNs.
# Prerequisites: RSAT ActiveDirectory module; lab domain; read rights.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only audit; does not expose passwords.
Import-Module ActiveDirectory
Get-ADUser -Filter {servicePrincipalName -like "*"} `
    -Properties servicePrincipalName, MemberOf, LastLogonDate, PasswordLastSet |
    Select-Object SamAccountName, LastLogonDate, PasswordLastSet,
        @{Name = "SPNs"; Expression = { $_.servicePrincipalName -join "; " }} |
    Format-Table -AutoSize
```

Explanation of the code: the LDAP filter selects user accounts with any service principal name. The properties include group membership, last logon, and password set date. Output is a table with SPNs joined into one string. Expected output is a list of synthetic service accounts. Common errors include insufficient rights or a missing module. Limitations: `LastLogonDate` is not replicated across all domain controllers; check the PDC emulator for an accurate value. Code validation: `NOT_TESTED`.

### Example: Find Service Accounts in Privileged Groups

```powershell
# Purpose: find lab accounts with SPNs that are also privileged.
# Prerequisites: RSAT; lab domain; read rights.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only; synthetic groups only.
Import-Module ActiveDirectory
$adminGroups = @("Domain Admins", "Enterprise Admins")
$spnAccounts = Get-ADUser -Filter {servicePrincipalName -like "*"} `
    -Properties MemberOf, servicePrincipalName
foreach ($account in $spnAccounts) {
    foreach ($group in $adminGroups) {
        if ($account.MemberOf -match [regex]::Escape($group)) {
            Write-Output "$($account.SamAccountName) is in $group"
        }
    }
}
```

Explanation: the script collects accounts with SPNs and checks whether their membership matches a privileged group name. Output is one line per finding. Expected output is empty in a healthy lab, or a list of accounts to review. Limitations: nested group membership is not expanded; use `-Recursive` lookups if needed. Code validation: `NOT_TESTED`.

### Example: Detect Likely Static Passwords

```powershell
# Purpose: list lab accounts with SPNs that are not managed service accounts.
# Prerequisites: RSAT; lab domain; read rights.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only; no passwords displayed.
Import-Module ActiveDirectory
Get-ADUser -Filter {servicePrincipalName -like "*" -and msDS-ManagedServiceAccount -notlike "*"} `
    -Properties servicePrincipalName, PasswordLastSet |
    Select-Object SamAccountName, PasswordLastSet |
    Format-Table -AutoSize
```

Explanation: the filter looks for SPN-bearing accounts that are not managed service accounts. These are candidates for password rotation or conversion to gMSA. Expected output is a table of account names and password dates. Limitations: the attribute filter may need adjustment depending on the account type; verify against the lab schema. Code validation: `NOT_TESTED`.

## Analysis with Python

The following script reads a CSV export from the PowerShell inventory and produces a simple risk summary. It uses synthetic data and prints no secrets.

```python
# Purpose: rank lab service accounts by audit risk indicators.
# Prerequisites: Python 3.11+; a CSV export from the audit commands.
# Dependencies: standard library only.
# Security: reads inventory metadata only; no credentials.
import csv
from pathlib import Path

report = Path("lab_service_accounts.csv")
if not report.exists():
    raise SystemExit("lab_service_accounts.csv not found")

with report.open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    score = 0
    reasons = []
    if row.get("privileged", "").lower() == "true":
        score += 3
        reasons.append("privileged")
    if row.get("interactive_logon", "").lower() == "true":
        score += 2
        reasons.append("interactive logon")
    if row.get("managed", "").lower() != "true":
        score += 1
        reasons.append("static password")
    if row.get("last_logon_days", "999") .isdigit():
        if int(row.get("last_logon_days", "999")) > 90:
            score += 2
            reasons.append("stale")
    print(f"{row.get('name', 'unknown')}: score={score} reasons={','.join(reasons)}")
```

Explanation of the code: the script reads a CSV and adds points for privilege, interactive logon, static passwords, and staleness. It prints a score and reasons per account. Expected output is one ranked line per account. Common errors include a missing file or unexpected column names. Limitations: the scoring is a simple heuristic and needs tuning to the environment. Code validation: `NOT_TESTED`.

## Remediation Actions

Audit findings lead to specific actions:

- Convert suitable accounts to gMSA so passwords rotate automatically. See [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]].
- Remove privileged group membership that is not required.
- Deny interactive logon where the service does not need it.
- Remove stale SPNs and stale accounts.
- Rotate static passwords and place them in a vault. See [[38-Secret-Rotation|Secret Rotation]] and [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]].
- Assign an owner and a review date to every remaining account.

> [!warning]+ Test before removing
>
> Removing a service account or its rights can stop an application. Test in a lab, coordinate with owners, and monitor for failures after each change.

## Detection and Monitoring

Continuous monitoring supplements the periodic audit. Alert on:

- A service account signing in interactively.
- A service account authenticating from an unexpected host.
- A new SPN registered on a privileged account.
- Password changes to a service account outside a change window.
- A service account with no activity for 90 days.
- Ticket request spikes for service accounts, as described in [[30-Kerberoasting|Kerberoasting]].

## Common Mistakes and Misconceptions

- Reviewing only human accounts and ignoring machine identities.
- Assuming a service account is harmless because nobody logs in with it.
- Leaving service accounts in privileged groups after a project completes.
- Ignoring SPN hygiene, which enables Kerberoasting.
- Using one service account for many applications, which destroys attribution.
- Treating a static password in a configuration file as acceptable because the account is not a person.

## Relationship to Other Controls

This audit implements service account governance in [[27-Service-Account-Governance|Service Account Governance]] and least privilege in [[22-Least-Privilege-for-Admin|Least Privilege for Admin]]. It defends against [[30-Kerberoasting|Kerberoasting]] and [[28-Credential-Theft|Credential Theft]]. Windows account controls are in [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]]. Discovery of accounts is in [[16-Account-Discovery|Account Discovery]]. Excessive permissions are analyzed in [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]].

## A Service Account Taxonomy

Not all non-human identities are the same. A taxonomy helps you apply the right control to each type.

A group managed service account has a managed password that changes automatically. It is the preferred type for Windows services. A standard user service account is a user account used by a service. It has a static password unless you rotate it manually, so it needs the most attention. A computer account authenticates a machine rather than a service. A cloud service principal or role authenticates an application to a cloud API. A workload identity in a container platform is tied to a pod or deployment. A local service account on Linux runs a daemon and may or may not be allowed to sign in.

Each type has its own audit question. For gMSA, ask whether it has excessive rights. For a standard user service account, ask whether it can be converted to gMSA and whether its password is rotated. For a cloud role, ask whether its policy uses wildcards. For a workload identity, ask whether the namespace or deployment that can use it is appropriate.

## Building the Complete Inventory

An inventory built only from directory SPNs is incomplete. Combine several sources. Query accounts with service principal names. Search for accounts with non-interactive logon patterns in security events. Review scheduled tasks and services on member servers to find the accounts they run under. Review cloud role assignments and service principals. Review container workload identities. Ask application owners for accounts they manage.

Deduplicate the results into one record per identity. Record the type, owner, systems used, privileges, authentication method, last activity, and review date. Note where the credential is stored. A service account whose password sits in a configuration file is a different risk from one stored in a vault.

Compare the inventory with reality on a schedule. Accounts that appear on a host but not in the inventory are findings. Accounts in the inventory with no activity for an agreed period are candidates for removal.

## Risk Scoring Model

A simple scoring model helps prioritize. Assign points for each condition: membership in a privileged group, ability to log on interactively, a static password, no named owner, no activity for more than ninety days, a registered service principal name, and a password older than the rotation policy. Weight privileged membership and static passwords most heavily.

The score is a triage aid, not a verdict. A high score means investigate first. A low score does not mean safe. Always read the underlying facts before deciding. Record the model and its weights so results are repeatable and can be improved over time.

Apply the model in the lab with the synthetic CSV from the lab note. Change one value at a time and observe how the score changes. This teaches you which factors dominate and where the model might mislead.

## gMSA Migration Plan

Migrating a standard service account to a gMSA follows a pattern. Confirm application support. Identify every host where the account runs. Create the gMSA and grant the host computer accounts the right to retrieve its password. Reconfigure the service. Verify startup and authentication. Monitor for failures. Disable the old account, then delete it after a retention period.

Watch for applications that require a password rather than integrating with Windows authentication. These cannot use gMSA directly. For them, store the password in a vault and retrieve it at runtime, as described in [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]]. Add rotation to the schedule in [[38-Secret-Rotation|Secret Rotation]].

Do not skip the monitoring period. A service that fails only at a monthly batch job may appear healthy for weeks. Keep the old account disabled rather than deleted so that recovery is quick.

## SPN Hygiene

A service principal name should be registered only where needed and should be removed when a service is retired. Duplicate SPNs cause authentication failures and confuse ownership. Review SPNs with the same discipline as group membership.

Check that each SPN maps to an account that actually runs the service. An SPN on a privileged user account is a high-priority finding because it makes that account a Kerberoasting target. Where possible, move the service to a gMSA and register the SPN on it.

Monitor for new SPN registrations. An attacker with sufficient rights can add an SPN to an account they control to make it roastable. Alert on changes outside a change window and require an owner for every new SPN.

## Audit Cadence and Ownership

Set a cadence by risk. Review Tier 0 service accounts monthly. Review other privileged service accounts quarterly. Review the full inventory semi-annually. Run an event-based review after any incident, any major application change, and any personnel change affecting owners.

Every account needs a named owner and a purpose. An account without an owner should be disabled after an agreed period. Treat ownership as part of the account record, not as tribal knowledge. When an owner leaves, reassign the account before the next review.

## Reporting Template

A useful audit report contains the scope and date, the number of accounts reviewed, the number of findings by severity, the top findings with evidence, the recommended remediation for each, the owner, and a target date. It also records what was not reviewed and why, so that gaps are visible.

Write findings in plain language. State what was found, why it matters, and what to do. Avoid vague wording such as "excessive permissions" without naming the specific right. Link each finding to the relevant note in this domain so the reader can learn the underlying risk.

## Common Findings and Fixes

The most common finding is a service account in a privileged group that does not need that membership. Remove the membership and test the service. The second is a static password that has not changed in a long time. Rotate it and move it into a vault. The third is an account that can log on interactively but only runs a service. Deny interactive logon. The fourth is a stale account for a retired application. Disable and then delete it. The fifth is an undocumented SPN. Remove it or assign an owner.

Track each finding to closure. An audit that lists problems without tracking remediation has little value. Review open findings at every cadence and escalate overdue items.

## Extended Discussion

A service account audit is a governance activity, not a one-time script. The script produces data; the governance process turns data into decisions. Without an owner, a deadline, and a follow-up review, findings remain on a list. Build the review into a recurring calendar item and require evidence of closure.

Consider the tension between availability and restriction. Removing a privileged right from a service account may break an application. The right approach is to test in a lab, agree a change window with the owner, and monitor after the change. Keep the old configuration available for a short rollback period. Do not leave the right in place indefinitely because removal is inconvenient; that converts a temporary exception into permanent exposure.

Consider discovery gaps. A directory query finds accounts with SPNs but not a cloud service principal with a wildcard role. A log review finds interactive use but not a dormant account that has never been used. Combine sources and accept that the inventory is always incomplete. Ask owners to certify that their accounts are listed, and treat missing accounts as a finding.

Consider the value of a simple score. It helps triage a large inventory, but it can mislead. A gMSA with broad rights may score low on password-related factors but still be dangerous. A static account with no privilege and no owner may score medium but be abandoned and forgotten. Always read the underlying facts. Use the score to order the work, not to make the decision.

Consider the relationship to incident response. When an incident involves a service account, the audit record tells responders what that account could reach and who owns it. Without an inventory, responders must discover this during the incident, which costs time. Treat the audit as preparation for response.

Consider how to report results. A good report states what was reviewed, what was found, why each finding matters, and what action is proposed. It names an owner and a date for each action. It also states what was not reviewed, so gaps are visible. Write findings in plain language that a service owner can act on without translating security jargon.

## Extended Lab Scenario

Extend the lab inventory by adding a fifth synthetic account with no SPN but membership in `LAB_ServerOps`. Run the inventory query and confirm that it is not returned by the SPN filter. Then use a group membership query to find it. This demonstrates why an audit must combine multiple queries rather than rely on a single filter.

Next, change the synthetic CSV so that `svc_report` has a managed value of true and a last logon age of ten days. Run the Python scorer and observe that its score falls. Confirm that `svc_backup` still ranks highest because of privileged membership and stale activity. Record the scores as your own lab observations.

Finally, write a remediation entry for each account in the lab. For `svc_backup`, name the conversion to gMSA, the group removal, and the password rotation. For `svc_report`, name the SPN review and the logon restriction. For `bob`, confirm that no action is needed. This converts findings into a plan, which is the purpose of the audit.


## Final Review Points

A service account audit is complete only when findings are assigned and closed. The queries produce data; governance produces change. Keep the inventory current, give every identity an owner, and review on a cadence that matches the risk of the account type. Tier 0 service accounts deserve monthly attention.

Combine sources because no single query is complete. Directory SPN queries find roastable accounts. Group membership queries find over-privileged accounts. Logon events find interactive use. Service and scheduled task configuration finds accounts that were never registered. Cloud and container inventories find identities outside the directory. The union is the inventory.

Judge findings in context. A gMSA with broad rights can be more dangerous than a static account with none. A dormant account with no owner is a risk because nobody will notice its misuse. A score orders the work but does not replace reading the facts.

The most valuable remediation is often structural. Convert suitable accounts to managed identities. Scope rights to the task. Deny interactive logon. Remove stale SPNs. Rotate static secrets. Each change reduces a class of findings rather than fixing one instance.

Report in plain language with an owner and a date for each action. State what was not reviewed. An honest gap is more useful than an assumption of completeness, and it tells the next reviewer where to start.


A final practical hint for the lab report: write one sentence for each finding that states the risk in business terms, such as the ability of a single leaked credential to reach many servers. Technical detail belongs in the evidence section, but the summary must be understandable to the person who owns the service and must approve the change. A report that only lists attribute values will not lead to remediation. Pair each sentence with an action, an owner, and a target date. Then close the loop at the next review by checking that the action actually happened. This turns the audit from a snapshot into a managed control that improves over time.

Consider the first audit you would run in a new environment. Start with the highest-risk combination rather than trying to review everything at once. Find accounts with service principal names that are also members of privileged groups, because that combination enables the chain described in [[30-Kerberoasting|Kerberoasting]]. Remove or justify each finding before moving to the rest of the inventory. This produces a quick, visible reduction in risk and builds credibility for the wider program. Then expand to static passwords, interactive logon rights, stale accounts, and cloud roles. Keep the same evidence format throughout so results can be compared over time. Record the baseline you found at the start, because showing improvement is much easier when you can point to the original numbers. An audit that produces a baseline, a prioritized set of fixes, and a measured improvement is a control; an audit that produces only a spreadsheet is not.

One last practical point: keep the audit queries themselves under version control. A query that finds privileged service accounts today may need adjustment when the directory schema or the platform changes. Recording the exact filters and their authors lets the next reviewer reproduce the same result and understand why a value was chosen. Store the queries with the report so that the method and the findings travel together. This is a small habit that makes a recurring audit consistent and defensible.

## Summary

A service account audit inventories non-human identities and checks privilege, authentication method, interactive logon, SPNs, activity, and ownership. Accounts with SPNs and static passwords in privileged groups are the highest priority. Convert suitable accounts to gMSA, remove unnecessary rights, rotate passwords, and monitor for interactive or unusual use.

## References

- [Microsoft: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Service Principal Names](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names) — Microsoft. Accessed 2026-11-27.
- [Microsoft: ActiveDirectory PowerShell module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/) — The MITRE Corporation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK Mitigation: Privileged Account Management (M1026)](https://attack.mitre.org/mitigations/M1026/) — The MITRE Corporation. Accessed 2026-11-27.
