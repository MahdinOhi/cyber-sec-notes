---
title: CIS Control 6 — Access Control Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-06
  - access-control
  - least-privilege
  - privilege-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 6: Access Control Management

> [!info]+ Key idea
>
> CIS Control 6 asks an organization to create, assign, manage, and revoke access credentials and privileges. It enforces least privilege so that identities can do only what their role requires.

> [!note]+ Naming note
>
> The file name uses the earlier label "Access Control Administration." The official v8.1 name is Access Control Management. This note covers Control 6 under its official name.

## Purpose and scope

The official description of Control 6 asks the organization to use processes and tools to create, assign, manage, and revoke access credentials and privileges for user, administrator, and service accounts across enterprise assets and software.

Control 5 manages the existence of accounts. Control 6 manages what those accounts can do. The distinction is important because an account can be legitimate and still have excessive permissions.

The core principle is least privilege. Least privilege means giving an identity only the access needed to perform its approved task, and no more. A second principle is need to know, which limits access to data. A third is separation of duties, which prevents one person from completing a sensitive task alone.

## Threat scenarios

1. A user in finance is accidentally given administrative access to a server. Malware running under that user's session spreads widely.
2. A service account has write access to every repository. A compromised token lets an attacker alter source code.
3. A project team keeps access after the project ends. A later breach uses that unused access.
4. An administrator uses a single high-privilege account for email and browsing. Phishing leads directly to domain compromise.
5. No review occurs, so role changes accumulate privileges over years.

Control 6 addresses these paths through assignment rules, approval, and review.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Define | Define access roles and entitlement rules | Role matrix |
| Assign | Grant access by approved role | Approval ticket |
| Limit | Apply least privilege to accounts and services | Permission export |
| Separate | Separate administrative duties | Role comparison |
| Review | Review privileges on a schedule | Review record |
| Revoke | Remove access when it is no longer needed | Revocation ticket |
| Protect | Protect privileged credentials | Vault configuration |
| Monitor | Detect privilege changes | Audit log entries |

The official document gives numeric identifiers. This note does not reproduce them.

### Role-based access control

Role-based access control, often abbreviated RBAC, assigns permissions to roles rather than individuals. A user receives a role based on a job function. When the user leaves the role, the role is removed.

RBAC reduces errors because permissions are defined once. It also supports review. An assessor can check a role definition instead of hundreds of individual grants.

A synthetic role matrix follows.

| Role | Read | Write | Admin | Scope |
|---|---|---|---|---|
| viewer | yes | no | no | Reports only |
| operator | yes | yes | no | Lab systems |
| admin | yes | yes | yes | Lab systems |
| auditor | yes | no | no | Logs only |

The values are illustrative. A real matrix must match business processes.

### Privileged access

Privileged accounts deserve extra controls.

- Use separate accounts for administrative work and daily work.
- Store privileged credentials in a vault.
- Require justification and approval for elevation.
- Time-limit elevation where possible.
- Record all privileged sessions.
- Alert on new privileged group membership.

## Architecture and workflow

```mermaid
flowchart TD
  A["Role request"] --> B["Approval"]
  B --> C["Assign least privilege"]
  C --> D["Entitlement register"]
  D --> E["Periodic review"]
  E --> F{"Access still required?"}
  F -->|"yes"| D
  F -->|"no"| G["Revoke access"]
  G --> D
  H["Privileged session logging"] --> D
```

The diagram shows assignment and review as a loop. Session logging feeds the register with real use data. Unused access is a strong signal for revocation.

## Implementation steps

1. Define roles and their entitlements.
2. Map each account to a role.
3. Remove direct grants where a role can be used.
4. Create an approval workflow for changes.
5. Set review frequency by risk. Privileged access deserves monthly review.
6. Implement time-limited elevation for sensitive tasks.
7. Log privileged sessions.
8. Revoke access on role change and departure.
9. Report unused entitlements.
10. Investigate any new privileged grant immediately.

Step 3 is often disruptive. Direct grants accumulate over years. Move gradually and test each role.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Directory groups | Active Directory, LDAP groups | Carry role permissions |
| Identity governance | IGA platform | Approval and certification |
| Privileged access management | PAM vault | Store and broker admin credentials |
| Cloud IAM | Provider policy engine | Enforce cloud roles |
| Database grants | SQL roles | Control data access |
| Log analysis | SIEM | Detect privilege changes |

## Linux implementation

The following Bash script lists members of the sudo group on a Linux lab host and checks for the root account in unexpected groups.

```bash
#!/usr/bin/env bash
# Review selected privileged groups on a Linux lab host.
set -euo pipefail

printf 'group,members\n'
for group in sudo wheel adm; do
  members="$(getent group "$group" | awk -F: '{print $4}')"
  printf '%s,%s\n' "$group" "${members:-none}"
done

printf '\nsudoers entries referencing ALL:\n'
grep -RhE '^[^#].*ALL=\(ALL' /etc/sudoers /etc/sudoers.d 2>/dev/null || printf 'none or unreadable\n'
```

Purpose. The script exposes privileged group membership and broad sudo rules. Prerequisites. A Linux lab host with `getent`, `awk`, and `grep`. Dependencies. Standard utilities. Installation. Save and mark executable. Explanation. `getent group` resolves local and directory groups. The loop covers common admin groups. The final grep finds broad sudo grants and ignores comments. Execution. Run `./review_privileges.sh`. Expected output. A CSV of groups and members, followed by any matching sudoers lines. Error handling. Unreadable sudoers files yield a message. Security considerations. Run on authorized hosts. Do not publish the member list widely. Limitations. The script cannot judge whether a grant is appropriate. It only lists state. Validation. Add a synthetic user to `sudo` in the lab and confirm the list changes. Code status: NOT_TESTED.

## Windows implementation

PowerShell can query privileged local groups.

```powershell
# Review privileged local groups on a Windows lab host.
$groups = @('Administrators', 'Remote Desktop Users', 'Power Users')
foreach ($group in $groups) {
  $members = Get-LocalGroupMember -Group $group -ErrorAction SilentlyContinue
  [pscustomobject]@{
    group   = $group
    members = if ($members) { ($members.Name -join '; ') } else { 'none or missing' }
  }
} | Format-Table -AutoSize -Wrap
```

Run with rights to read group membership. Review membership against the approved role matrix. Export results to a controlled file.

## Cloud implementation

Cloud access is defined by policies. A synthetic policy snippet follows.

```json
{
  "role": "lab-operator",
  "permissions": ["read:instance", "start:instance", "stop:instance"],
  "deny": ["write:iam", "delete:bucket"],
  "scope": "project=synthetic-lab",
  "review_due": "2027-02-27"
}
```

Use the real provider policy syntax in production. This example shows the idea of explicit allow and deny with a bounded scope.

## Verification and monitoring

Verification compares effective permissions with the approved role matrix. Effective permissions include nested groups and inherited grants. Tools that show only direct membership will miss inherited access.

Monitoring should alert on five events.

1. A new member is added to a privileged group.
2. A role definition changes.
3. An administrator logs in from an unusual location.
4. A service account performs an interactive login.
5. An entitlement has gone unused for a defined period.

> [!warning]+ Nested groups hide access
>
> A user may gain admin rights through three group layers. Always check effective access, not only direct membership.

## Common mistakes

- Granting admin rights to solve a temporary problem.
- Reviewing group names but not their effective permissions.
- Letting service accounts hold broad rights.
- Forgetting cloud IAM roles in the review.
- Keeping a shared break-glass account always available.

## Limitations

Least privilege increases operational friction. A strict policy may slow incident response. Time-limited elevation helps balance this. No role matrix covers every edge case, so an exception process is needed.

## Related controls

Control 5 defines the accounts governed here. Control 8 logs access decisions. Control 13 monitors privileged activity. Control 16 manages application permissions. Control 17 uses privilege data during response.

Read [[13-Control-05-Access-Control-Management]], [[16-Control-08-Audit-Log-Management]], [[20-Control-12-Boundary-Protection]], and [[24-Control-16-Secure-Account-Practices]] in this domain.

## Advanced entitlement management

### Effective permissions

An entitlement report that lists direct group membership is incomplete. Users gain access through nested groups, inherited roles, and defaults. The effective permission is the result after all of these are applied.

A mature program uses tools that compute effective access. When such tools are unavailable, sample a few privileged accounts and trace every group relationship by hand. The exercise usually reveals at least one unexpected path.

### Role design

A good role has a clear purpose and a bounded scope. A bad role accumulates permissions because adding one is easier than creating a new role. Over time, a role named "operator" may grant nearly everything.

A useful rule is to review role size. If a role has more than a small number of permissions, consider splitting it. If only one person holds a role, question whether it should exist.

### Just-in-time elevation

Standing administrative access creates a permanent target. Just-in-time elevation grants privileged rights for a limited period with approval. It reduces the window in which a stolen credential is useful.

A simple synthetic record follows.

```json
{
  "request": "synthetic-elevation-001",
  "role": "server-admin",
  "duration_minutes": 60,
  "approver": "lab-owner",
  "reason": "scheduled maintenance",
  "session_logged": true
}
```

Use real approval systems in production. Never store credentials in the record.

### Provider and service access

Third-party support accounts are a common source of excessive access. Grant the minimum scope, require time limits, and log sessions. Remove access when the support case closes. Control 15 covers the governance side of this relationship.

### Measurement

Useful metrics include the following.

- Count of accounts with standing administrative rights.
- Percentage of privileged sessions with logs.
- Count of entitlements unused for 90 days.
- Median time to revoke access after role change.
- Number of roles exceeding the agreed permission limit.

A falling number of standing administrators is a good sign only if support still works. Balance is part of the control.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Get-LocalGroupMember documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember) — Microsoft. Accessed 2026-11-27.
- [Linux sudoers manual](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-27.
