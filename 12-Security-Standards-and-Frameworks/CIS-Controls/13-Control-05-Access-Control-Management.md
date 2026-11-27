---
title: CIS Control 5 — Account Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-05
  - account-management
  - identity
  - service-accounts
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 5: Account Management

> [!info]+ Key idea
>
> CIS Control 5 asks an organization to use processes and tools to assign and manage credentials for user, administrator, and service accounts. It answers who exists in the system, not what they may do.

> [!note]+ Naming note
>
> The file name uses the earlier label "Access Control Management." In v8.1, Control 5 is Account Management. Access Control Management is official Control 6 and is covered in [[14-Control-06-Access-Control-Administration]].

## Purpose and scope

The official description of Control 5 asks the organization to use processes and tools to assign and manage authorization to credentials for user accounts, administrator accounts, and service accounts across enterprise assets and software.

The key idea is identity lifecycle. An account is created, used, changed, and eventually removed. Each stage needs a rule. A stale account is a common entry point because it carries old privileges with no legitimate user.

Control 5 focuses on the account itself. Control 6 focuses on the permissions assigned to it. Keeping the two separate helps an organization answer two different questions. Control 5 asks "does this identity still exist and is it legitimate?" Control 6 asks "is this identity allowed to do this?"

### Account types

- User accounts belong to a named person.
- Administrator accounts carry elevated privileges.
- Service accounts are used by applications and processes rather than people.
- Guest and default accounts are built into products.
- Emergency accounts are held for break-glass use.

Each type needs different rules. A user account should map to one person. A service account should map to one workload. A shared account breaks accountability and should be avoided.

## Threat scenarios

1. A former employee's account remains active. An attacker reuses it after a password leak.
2. A service account has a password that never changes. The credential appears in a public code repository.
3. A default administrator account is never renamed or disabled. An attacker guesses the password.
4. An attacker creates a new account to maintain persistence after a breach.
5. A contractor account is reused by several people. Investigators cannot tell who performed an action.

Control 5 reduces these risks through lifecycle management and review.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Inventory | Maintain an inventory of all account types | Account export |
| Define | Define processes for account creation | Written procedure |
| Authorize | Require approval for new accounts | Request ticket |
| Unique | Use unique identifiers for users | Identity provider record |
| Disable | Disable accounts when no longer needed | Deprovisioning record |
| Review | Review accounts on a schedule | Review sign-off |
| Protect | Protect credential storage | Password policy export |
| Monitor | Detect account changes | Identity audit logs |

The official document provides numeric identifiers. This note does not reproduce them.

### Lifecycle stages

1. Request. A sponsor asks for an account and states the business reason.
2. Approve. An authorized person approves the request.
3. Create. The identity team creates the account with the least privileges.
4. Use. Normal operation occurs under monitoring.
5. Change. Role changes trigger a permission review.
6. Disable. Departure or role change disables the account.
7. Remove. The account is deleted after a retention window.

The disable and remove stages are often confused. Disabling blocks login. Removing deletes the record. Disable first, then remove after logs are preserved.

## Architecture and workflow

```mermaid
flowchart TD
  A["Account request"] --> B["Approval"]
  B --> C["Create with least privilege"]
  C --> D["Identity register"]
  D --> E["Scheduled review"]
  E --> F{"Still needed?"}
  F -->|"yes"| D
  F -->|"no"| G["Disable"]
  G --> H["Retain logs then remove"]
  H --> D
```

The loop shows review as a recurring event. A one-time creation process without review will accumulate stale accounts.

## Implementation steps

1. Define account types and ownership.
2. Build an authoritative account inventory across systems.
3. Require a ticket for creation and elevation.
4. Enforce unique named accounts.
5. Set a password or passkey policy appropriate to the platform.
6. Define deprovisioning triggers from HR and contract systems.
7. Schedule quarterly reviews of privileged and service accounts.
8. Disable accounts that fail review.
9. Preserve logs before deletion.
10. Report metrics such as stale account count.

Step 6 is a common gap. Manual deprovisioning depends on someone remembering. Integrate HR events with identity systems where possible.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Directory service | Active Directory, LDAP | Central user accounts |
| Identity provider | Cloud IdP | Federated authentication |
| Privileged access management | PAM vault | Manage admin credentials |
| Identity governance | IGA platform | Request and approval workflow |
| Local account audit | PowerShell, osquery | Find local accounts |
| Log analysis | SIEM | Detect account changes |

## Linux implementation

The following Bash script lists human and service accounts on a Linux lab host using a synthetic UID threshold.

```bash
#!/usr/bin/env bash
# List local accounts above a synthetic UID threshold on a lab host.
set -euo pipefail

THRESHOLD="${1:-1000}"
printf 'user,uid,gid,home,shell\n'
awk -F: -v min="$THRESHOLD" '
  $3 >= min && $1 != "nobody" {
    printf "%s,%s,%s,%s,%s\n", $1, $3, $4, $6, $7
  }
' /etc/passwd
```

Purpose. The script produces a simple account inventory. Prerequisites. A Linux lab host with `awk`. Dependencies. Standard utilities. Installation. Save and mark executable. Explanation. `/etc/passwd` stores local account definitions. The UID threshold separates system accounts from likely human accounts. The `nobody` account is excluded. Execution. Run `./list_accounts.sh 1000`. Expected output. A CSV header and one row per account with UID at or above the threshold. Error handling. The script assumes `/etc/passwd` is readable. Security considerations. Do not publish the output widely. It reveals account names and home paths. Limitations. The check is heuristic. It omits domain accounts and cloud identities. Validation. Add a synthetic lab user with UID 1500 and confirm it appears. Code status: NOT_TESTED.

## Windows implementation

PowerShell can list local accounts and identify disabled ones.

```powershell
# List local accounts on a Windows lab host.
Get-LocalUser |
  Select-Object Name, Enabled, LastLogon, PasswordLastSet, AccountExpires |
  Format-Table -AutoSize
```

Run with rights to read local users. Export the result to a controlled file. Review accounts with old `LastLogon` values. Note that `LastLogon` is not replicated across domain controllers, so use domain tools for domain accounts.

## Cloud implementation

Cloud identity centers hold users, groups, and service principals. A synthetic review record follows.

```json
{
  "account": "svc-lab-backup",
  "type": "service_principal",
  "owner": "lab-team",
  "last_used": "2026-11-20T03:00:00Z",
  "credential_type": "managed-identity",
  "review_status": "approved",
  "review_due": "2027-02-27"
}
```

Use managed identities where possible. They avoid long-lived secrets. Never store keys in the record.

## Verification and monitoring

Verification asks whether the inventory matches reality. Compare the identity provider list with local account lists on endpoints. Investigate accounts that exist locally but not centrally.

Monitoring should alert on four events.

1. A new privileged account is created.
2. A disabled account is re-enabled.
3. A service account logs in interactively.
4. An account has not been used for a defined period.

> [!warning]+ Emergency accounts
>
> Break-glass accounts must exist but should be heavily controlled. Store credentials offline, alert on any use, and test them on a schedule.

## Common mistakes

- Sharing one administrator account among several people.
- Letting service accounts have interactive logon.
- Removing accounts before preserving audit logs.
- Reviewing only user accounts and ignoring service accounts.
- Treating a disabled account as harmless forever.

## Limitations

An account inventory does not reveal compromised credentials. A valid account used by an attacker looks normal in a list. Pair Control 5 with log analysis in Control 8 and monitoring in Control 13.

## Related controls

Control 6 assigns permissions to these accounts. Control 8 logs account use. Control 13 monitors account activity. Control 16 manages application credentials. Control 17 uses account data during response.

Read [[14-Control-06-Access-Control-Administration]], [[16-Control-08-Audit-Log-Management]], [[20-Control-12-Boundary-Protection]], and [[24-Control-16-Secure-Account-Practices]] in this domain. For practice see `CIS-Controls/Labs/SSH-and-Password-Policy-Lab.md`.

## Advanced account governance

### Identity sources of truth

An organization usually has several account stores. A central directory holds employees. Local accounts exist on servers. Cloud services have their own identities. Service accounts live in applications. Without a source of truth, reviews miss accounts.

A practical approach names one authoritative store for each account type. Employee identities come from the directory. Local accounts are allowed only where required and are reported into the register. Service accounts are registered with an owner and a purpose.

Reconciliation compares the sources. An account present locally but absent centrally needs investigation. It may be a legitimate break-glass account or a leftover from a project.

### Joiner, mover, leaver

Account lifecycle is often described with three events.

- Joiner. A new person joins and receives a baseline account.
- Mover. A person changes role and permissions change.
- Leaver. A person departs and access is removed.

The mover event is the most commonly missed. Organizations handle new hires and departures well but let permissions accumulate during internal moves. A role change should trigger a review of all entitlements, not only the new ones.

### Service accounts

Service accounts need special treatment. They do not represent a person, so there is nobody to review them during an HR event. Each service account should have a named owner, a documented purpose, and a rotation schedule.

Managed identities are preferable where the platform supports them. They remove long-lived secrets from configuration. Where secrets are necessary, store them in a vault and restrict retrieval.

### Authentication policy

Account management includes credential policy. Current guidance favors long unique passwords, resistance to guessing, and multi-factor authentication. Forced frequent rotation is less favored than it once was because it encourages predictable patterns.

The exact policy should follow current official guidance and organizational requirements. NIST SP 800-63B is a useful source for digital identity guidance. Record the chosen policy and the reason for each rule.

### Measurement

Useful metrics include the following.

- Count of accounts without a named owner.
- Count of disabled accounts older than a defined period.
- Percentage of service accounts with a rotation date.
- Time from departure event to disablement.
- Count of accounts with administrative rights.

A high count of stale accounts usually means the HR integration is missing. Fix the process, not just the list.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-63B](https://csrc.nist.gov/pubs/sp/800/63/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Get-LocalUser documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft. Accessed 2026-11-27.
- [Linux passwd file manual](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Accessed 2026-11-27.
