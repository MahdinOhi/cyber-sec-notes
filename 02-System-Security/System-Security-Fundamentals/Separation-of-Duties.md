---
title: Separation of Duties
aliases:
  - Separation of Duty
  - Dual Control
tags:
  - system-security
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Separation of Duties

> [!info]+ Key idea
>
> Separation of duties splits a sensitive operation so that no single person can complete it alone. It is a defence against insider misuse, stolen credentials, and honest mistakes, and it is enforced by splitting permissions and requiring two independent actors.

## Definition and origin

Separation of duties is the practice of dividing a critical task among two or more people, each holding only part of the authority required to complete it. Saltzer and Schroeder included it among their eight principles in 1975, and it is now a standard requirement in financial, healthcare, and security frameworks.

The related term dual control describes a specific form: two people must act together, often at the same time, such as two officers inserting separate keys to open a vault. Separation of duties is broader and can be sequential — one person creates a request, another approves it, a third executes it.

The underlying assumption is realistic: people can be coerced, bribed, careless, or compromised. A design that requires collusion between two people is much harder to abuse than one that trusts a single individual. It also creates a natural audit trail, because two identities appear in the record.

> [!note+] What it is not
>
> Separation of duties is not the same as [[Principle-of-Least-Privilege]]. Least privilege limits how much one identity can do; separation of duties ensures that even several limited identities must cooperate for a sensitive outcome. They reinforce each other.

## Why it matters for system security

On a host, the most dangerous capabilities are concentrated: installing software, changing firewall rules, modifying accounts, disabling logs, and restoring backups. If one account can do all of these, an attacker who steals that account's credentials inherits complete control. [[Accountability]] will record the actions, but only after the damage is done.

Splitting these capabilities creates checkpoints. A developer may submit code but not deploy it to production. An operator may deploy an approved build but not change the build itself. A security administrator may review logs but not disable them. A backup operator may create backups but not delete them.

This structure also protects against error. A person who writes a destructive script is less likely to run it unchallenged when a second person must review and approve the action.

## Classic examples

- Finance: the person who creates a payment request cannot approve it. A threshold may require two approvers.
- Development: a developer cannot push directly to the production branch; a reviewer must approve a merge, and a release pipeline performs deployment.
- Backups: the account that writes backups cannot delete or modify them, protecting against ransomware that captures admin credentials.
- Cryptography: two people each hold part of a key or passphrase, so no single person can use the key alone.
- Access management: one team creates accounts and another approves privileged group membership.
- Logging: administrators of a system cannot erase its audit records, which are sent to a protected collector managed by a different team.

The pattern is always the same: identify the outcome you fear, list the steps needed to achieve it, and ensure no single identity controls all of them.

## Implementing separation of duties on hosts

### Split administrative roles

A small environment may have only one administrator, but it can still separate roles using distinct accounts:

- `labops` manages services and patches.
- `labsec` reviews logs and manages firewall rules.
- `labbackup` runs backup jobs with no delete rights.

On Linux, delegate specific commands through sudoers rather than granting `ALL`:

```text
# /etc/sudoers.d/lab-roles — lab example
# Operator may restart one service only.
labops ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx

# Security reviewer may read audit logs but cannot modify them.
labsec ALL=(root) NOPASSWD: /usr/bin/journalctl -u auditd
```

These entries make the split explicit and sudo logs every use, supporting [[Accountability]]. Edit with `visudo -f /etc/sudoers.d/lab-roles` so syntax is checked before saving. A typo can lock out administration.

Verify the effective delegation with:

```bash
sudo -l -U labops
# Example output on Ubuntu 24.04 (illustrative)
# User labops may run the following commands on lab-host:
#     (root) NOPASSWD: /usr/bin/systemctl restart nginx
```

`-U` names another user. Review regularly, because temporary grants tend to persist.

On Windows, Group Policy can restrict which accounts are local administrators, and separate groups can be created for backup operators, server operators, and event log readers:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-LocalGroupMember -Group "Backup Operators" | Select-Object Name
# Name
# ----
# LABHOST\labbackup

Get-LocalGroupMember -Group "Administrators" | Select-Object Name
# Name
# ----
# LABHOST\labadmin
```

If the same name appears in both lists, the separation is not real. Built-in groups such as Backup Operators have powerful rights by default, so review their membership carefully.

### Protect backups from administrators

A common ransomware technique is to use stolen administrative credentials to delete volume shadow copies or backup files. Separation of duties addresses this by giving the backup system its own credentials with write-only access to the backup target, while deletion rights are held by a different, tightly controlled identity. Offline or immutable copies provide a further boundary that no host account can cross.

### Code and change control

A development pipeline is a familiar application:

1. A developer writes code in a branch.
2. A second person reviews and approves the change.
3. Automated tests and scanning run.
4. A release pipeline deploys using a service account the developers do not control.

The developer cannot deploy directly, and the deployment account cannot author code. A compromise of one account does not yield the whole chain. Module 7 covers the secure software lifecycle in [[Secure-Software-Development-Lifecycle]].

### Database example

A database can enforce separation with separate roles:

```sql
-- Lab example (PostgreSQL syntax): split creation from approval.
CREATE ROLE lab_preparer;
CREATE ROLE lab_approver;

GRANT INSERT ON payroll_changes TO lab_preparer;
GRANT UPDATE(status) ON payroll_changes TO lab_approver;
-- The preparer can insert a change but cannot set it to 'approved'.
```

`GRANT INSERT` lets the preparer add a row; `GRANT UPDATE(status)` lets the approver change only the status column. A CHECK constraint or trigger should additionally prevent a preparer from setting status directly. This illustrates that separation must be enforced at the data layer, not merely suggested by a workflow.

## Insider risk

Separation of duties is primarily an insider-risk control. An insider has legitimate access, which makes many perimeter defences irrelevant. The control works by ensuring that misuse requires cooperation, which is more likely to be noticed, or by limiting any one person's blast radius.

Related measures include mandatory vacations (another person takes over the role and may notice irregularities), rotation of duties, and two-person integrity for highly sensitive operations. These are organisational controls, described alongside technical ones in [[Administrative-Technical-and-Physical-Controls]].

> [!warning]+ Collusion remains possible
>
> If two people conspire, separation of duties fails. It raises the cost and visibility of abuse but does not eliminate it. Rotation, monitoring, and anomaly detection are needed alongside it.

## Limitations and failure modes

- Small teams: with three people, informal collusion or mutual cover-up is easy. The control is weaker than the paperwork suggests.
- Privilege overlap: a person with a second, more powerful account defeats the split. Regular review of group membership is essential.
- Emergency access: break-glass accounts that bypass the split are necessary but dangerous; they need strict logging, sealed credentials, and post-use review.
- Automation: a CI/CD service account that can both build and deploy concentrates the very privileges the design separated.
- Process bypass: an administrator who can edit the approval system can approve their own request.
- Complexity: too many approvals slow operations and encourage workarounds, an instance of the usability principle in [[Security-Principles]].

A useful test is to trace a sensitive outcome end to end and list every identity with the power to complete a required step. If one identity appears twice in a way that lets it finish alone, the separation is incomplete.

## Separation in DevOps and cloud

Modern delivery pipelines can accidentally undo separation. A single CI/CD service account that builds, tests, and deploys holds the whole chain, so compromising it gives an attacker production access. The pattern to aim for is separate stages with separate identities: a build identity that can write artifacts but not deploy, a deployment identity that can read approved artifacts but not author code, and an approval step recorded with the approver's identity. [[Non-Repudiation]] explains why signed artifacts and signed approvals strengthen this design.

Cloud platforms offer a clean way to enforce the split: development, staging, and production should be separate accounts or projects with distinct roles, and humans should not hold standing production deployment rights. The pipeline assumes a role in the target account, and that role is limited to what deployment requires.

The cost is real. More stages mean more approvals and more chances for delay, which is why emergency paths exist. Keep them narrow, time-limited, and heavily logged. [[Security-Principles]] reminds us that a control people route around provides no protection.

## Detection and verification

- Alert when a user belongs to two roles that should be separate.
- Review sudoers, Group Policy, and cloud policies for broad grants.
- Verify that break-glass account use generates an alert and a review ticket.
- Check that log collectors are administered by a different team from the hosts they monitor.
- Test the negative path: in a lab, confirm that a preparer account cannot approve its own request.

## Advanced considerations

In distributed systems, separation of duties is often implemented as a workflow with signed approvals. Each approval is a signed record, tying it to an identity with [[Non-Repudiation]]. The workflow engine must itself be protected; if its administrators can forge approvals, the design collapses.

Cloud platforms offer separation through separate projects or accounts: development, staging, and production with distinct identities and roles. A deployment pipeline assumes a role in the target account that no human holds directly. This is a strong pattern because the boundary is enforced by the cloud control plane rather than by application code.

The principle also intersects with [[Complete-Mediation]]. Splitting permissions only helps if every path to the sensitive operation consults the split policy. An alternate interface that ignores it restores single-person control.

## Summary

Separation of duties prevents any one identity from completing a sensitive operation alone. It is implemented with distinct roles, narrow sudo or Group Policy grants, protected backups, and approval workflows. It limits insider abuse and accidental damage, but it can be defeated by overlapping privileges, emergency accounts, and collusion, so it must be combined with least privilege, logging, and regular review.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [sudoers manual page](https://www.sudo.ws/docs/man/sudoers.man/) — sudo Project, current. Accessed 2026-11-23.
- [Microsoft Learn: Privileged access management](https://learn.microsoft.com/en-us/security/privileged-access-workstations/) — Microsoft, current. Accessed 2026-11-23.
