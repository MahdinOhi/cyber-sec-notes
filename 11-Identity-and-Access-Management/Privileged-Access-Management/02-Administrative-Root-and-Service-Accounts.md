---
title: Administrative, Root, and Service Accounts
module: Identity and Access Management
category: Privileged Access Management
difficulty: Beginner
tags:
  - privileged-access-management
  - administrative-account
  - service-account
  - root-account
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: gMSA
  - NIST SP 800-53 Rev. 5
---

# Administrative, Root, and Service Accounts

> [!info]+ Key idea
>
> Administrative accounts are powerful accounts used by people, root accounts hold near-unlimited authority in an operating system or cloud platform, and service accounts are powerful accounts used by software instead of people. Each type needs a different control strategy because the way it authenticates and the way it is misused are different.

> [!warning]+ Authorized practice
>
> All names in this note are synthetic, for example `lab-admin-02@example.invalid` and `svc-lab-backup@example.invalid`. Never place real passwords, keys, tokens, or production account names in notes, scripts, or command examples.

## Introduction

This note separates three categories of privileged accounts that are often confused. An administrative account is an account created for a human who performs management tasks. A root account is the most powerful account in a system, named after the traditional superuser account on Unix-like operating systems. A service account is an account created for a program, service, or scheduled task rather than a person.

The categories overlap in practice. A cloud root account may be used by a person at first and later by a deployment pipeline. A local administrator account may be used interactively by an engineer and also by an automation tool. Clear classification still matters because the controls differ. A human can answer a multi-factor authentication (MFA, verification using two or more independent proofs) challenge. A service account running at 03:00 cannot.

The root account deserves special attention. On a Unix-like system, root has user identifier 0 and bypasses ordinary permission checks. In many cloud platforms, the root account of the tenant or subscription has full authority over billing, identity, and resources. Because root cannot be restricted by ordinary policy, the standard advice is to protect it heavily and avoid using it for daily work. Microsoft, Amazon Web Services, and other providers all publish guidance to this effect; the references section points to official documentation.

## Categories and characteristics

The table below compares the three categories across the dimensions that matter for PAM design.

| Dimension | Administrative account | Root account | Service account |
|---|---|---|---|
| Holder | A named person | A system or tenant owner | A program or job |
| Authentication | Interactive, can use MFA | Often certificate or offline key | Certificate, managed identity, or vault secret |
| Typical scope | One system or domain | Entire system or tenant | One application or function |
| Human presence | Yes | Rarely | No |
| Rotation method | User-driven or scheduled | Manual, highly controlled | Automated through a vault |
| Main risk | Credential theft, misuse | Catastrophic blast radius | Hardcoded secret, over-broad rights |
| Best control | JIT and JEA, session recording | Restricted use, offline storage | Managed identity, short-lived credentials |

## The administrative account in detail

An administrative account is a named identity with elevated rights. Good practice gives each administrator two accounts: a standard account for email, browsing, and ordinary work, and a separate administrative account for management tasks. The standard account is where phishing and malicious links arrive. The administrative account is used only after a deliberate switch, ideally from a dedicated privileged access workstation (a hardened machine reserved for sensitive work).

This separation is called account separation, and it is covered in detail in `[[23-Privileged-Account-Separation]]`. The reason is simple. If an administrator opens a malicious document in a browser while signed in with full administrative rights, the resulting code runs with those rights. Keeping the two roles apart removes that direct path.

Administrative accounts also need tiering. Tiering means grouping accounts and systems by sensitivity and preventing higher-tier credentials from being used on lower-tier machines. A domain administrator credential should never be typed into a workstation that an ordinary user can touch. If it is, malware on that workstation may capture it. Note `[[22-Least-Privilege-for-Admin]]` gives concrete tiering patterns.

## The root problem

Root is useful because it solves a real problem: someone must be able to install software, create accounts, and recover a broken system. The problem is that root has no internal limits. A command typed with root authority succeeds unless the operating system itself refuses. An attacker who obtains root can disable logging, install persistence (a mechanism that survives restart), and hide their tracks.

Three patterns reduce root risk. First, use root only for bootstrapping. Create a less powerful administrator account immediately and use that for daily management. Second, require multi-person control for root credential retrieval, so no single person can obtain it alone. Third, store the root credential offline or in a vault with strict retrieval logging, and rotate it after any suspected exposure.

Unix-like systems offer a middle path through `sudo`, which allows a defined user to run a defined command with elevated rights after authentication. Instead of sharing the root password, an administrator receives a narrow rule such as "may restart the web service as root". This is just-enough-administration in practice; see `[[06-Just-Enough-Administration]]` and `[[35-Linux-Sudo-Configuration]]` in the Implementation section of this folder.

## Service accounts in detail

A service account is a non-human identity used by software. Examples include a backup job that reads all files, a web application that connects to a database, a monitoring agent that queries every host, and a deployment pipeline that changes cloud resources. These accounts are often privileged because the software must do things ordinary users cannot.

Service accounts create a difficult authentication problem. The program must obtain a credential without a person typing it. Common approaches include:

- A password stored in configuration. This is the weakest approach because configuration files are often copied into source control, logs, and container images.
- A password stored in a vault and fetched at startup. This is better because the secret is not in the code, but the program still needs a way to authenticate to the vault.
- A managed identity provided by the cloud or directory platform. The platform supplies a short-lived credential automatically, with no static secret to manage.
- A certificate with a private key stored in a protected keystore. The program proves possession of the key without sending it.
- A short-lived token issued by a vault through a dynamic secret role. The credential exists only for the lifetime of the task.

Managed identities and dynamic secrets are preferred because they remove long-lived static credentials. HashiCorp Vault documentation calls these dynamic secrets, and Microsoft Entra and cloud providers offer managed identities. Note `[[15-Secrets-Management-and-PIG]]` and `[[27-Service-Account-Governance]]` extend this discussion.

> [!important]+ Non-human authentication rule
>
> Do not require an interactive MFA challenge from a service account. Use a managed identity, a certificate, or a vault-issued short-lived credential instead.

## Architecture: two paths to privileged access

The diagram below contrasts an interactive administrative path with a non-human service path. It shows why the controls diverge even when the target is the same.

```mermaid
flowchart TD
  H["Human administrator"] --> W["Privileged access workstation"]
  W --> G["Access gateway"]
  G --> P["Policy and approval service"]
  P --> V["Vault releases credential"]
  G --> T["Target system"]
  S["Service or scheduled job"] --> I["Workload identity or certificate"]
  I --> Q["Authorization policy check"]
  Q --> V2["Dynamic short-lived credential"]
  V2 --> T
  G --> L["Audit log"]
  V2 --> L
```

The human path begins at a hardened workstation and passes through a gateway that can enforce approval and record the session. The service path begins with a workload identity, which is a cryptographic identity assigned to software rather than a person. The policy check decides whether that workload may receive a credential. The vault issues a short-lived credential, and both paths write to the same audit log. The convergence at the target and the log is deliberate: privilege must be observable regardless of who or what holds it.

## Practical example: listing local administrators with PowerShell

This example reads local administrator membership on a lab Windows host. It produces an inventory row for each member, without reading or printing any secret.

Purpose: show how to collect privileged account membership for a synthetic inventory.

Prerequisites: a lab Windows machine, PowerShell 5.1 or newer, and an account allowed to query local groups. Do not run against production.

Dependencies and installation: no extra modules are required. The built-in `Get-LocalGroupMember` cmdlet is used.

```powershell
# Collect local administrators from a synthetic lab host.
# No credentials are read, stored, or printed.
$groupName = "Administrators"
$labHost = $env:COMPUTERNAME
$asOf = "2026-11-27"

$members = Get-LocalGroupMember -Group $groupName -ErrorAction Stop

$rows = foreach ($member in $members) {
    [pscustomobject]@{
        Host        = $labHost
        Group       = $groupName
        Principal   = $member.Name
        PrincipalType = [string]$member.PrincipalSource
        CollectedOn = $asOf
        Owner       = "unassigned"
        ReviewDue   = "2026-12-27"
    }
}

$rows | Format-Table -AutoSize
```

Explanation of the code. `Get-LocalGroupMember` queries the named local group and returns objects with a `Name` and a `PrincipalSource`. The loop builds one output object per member with synthetic metadata fields. `Owner` is set to `unassigned` so it is obvious that a human must complete the inventory. The `-ErrorAction Stop` parameter turns a query failure into a terminating error instead of silently continuing.

Execution. Open PowerShell in the lab and run `.\collect-local-admins.ps1`. To export the result for review, append `| Export-Csv -Path .\lab-admins.csv -NoTypeInformation`.

Expected output format. A table with columns `Host`, `Group`, `Principal`, `PrincipalType`, `CollectedOn`, `Owner`, and `ReviewDue`. The exact member names depend on the lab image, so no captured output is shown. This code is NOT_TESTED; treat any displayed table as illustrative until you run it.

Error handling. If the group does not exist or the caller lacks permission, the script stops with an error. In a production collector, catch that error, record it as a collection gap, and continue with other hosts. A missing collection is itself a security finding because it means visibility is incomplete.

Security considerations. Never include passwords or hashes in the export. Limit read access to the output file. Be aware that a local administrator on a host can often elevate to higher tiers if the host is shared; this is why tiering matters.

Limitations. `Get-LocalGroupMember` reports direct members, not transitive membership through nested groups. A full audit must expand nested groups. The script also does not query domain groups, remote hosts, or cloud role assignments.

Testing. Create a synthetic local group in the lab with two synthetic users, run the script, and confirm two rows appear. Add a third user and confirm the row count increases. Remove group read permission temporarily and confirm the script fails loudly rather than returning an empty list.

## Comparison of control strategies

| Control | Human administrator | Root account | Service account |
|---|---|---|---|
| Strong authentication | Phishing-resistant MFA | Certificate plus dual control | Managed identity or certificate |
| Approval | Required for elevation | Required for retrieval | Required at provisioning, then automated |
| Time limit | Short JIT window | Single use window | Lifetime of the job or token |
| Credential storage | Vault, never on workstation | Offline or highly restricted vault | Vault or platform-managed |
| Monitoring | Session recording | Retrieval alert plus command log | API audit log and anomaly detection |
| Rotation | On schedule and after events | After any exposure | Automated, frequent |

## Security analysis

Assets. The credentials of these accounts, the role assignments that define their power, and the logs that record their use are the assets to protect.

Threats. An attacker may phish a human administrator, dump credentials from memory, read a password from a configuration file, steal a service account token from a container, or exploit a root process. Insiders may misuse legitimate access. Misconfiguration may give a service account far more rights than its job needs.

Trust boundaries. Boundaries exist between the user workstation and the gateway, between the service runtime and the vault, and between the vault and the target. Each boundary must authenticate both parties and protect the integrity of requests.

STRIDE summary. Spoofing is addressed by strong authentication. Tampering with membership is addressed by approval and change logging. Repudiation is addressed by command auditing tied to a named identity. Information disclosure is addressed by keeping secrets out of logs and configuration. Denial of service is addressed by availability planning for the gateway and vault. Elevation of privilege is addressed by least privilege, JIT, and tiering.

Residual risk. A fully compromised privileged workstation can still capture what the administrator sees. A stolen short-lived token is dangerous during its lifetime. A service account with excessive rights remains dangerous even if its credential is well protected. These risks are why rights review and behavior monitoring remain necessary.

## Common mistakes

Mistake one: using the root account for routine administration. Create a lesser administrator and reserve root for recovery.

Mistake two: embedding a service account password in source code. Source control systems keep history, so deleting the line later does not remove the secret. Use a vault or managed identity.

Mistake three: sharing one service account across many applications. This destroys attribution and forces over-broad rights. Give each workload its own identity.

Mistake four: never rotating a service account credential because "it might break something". Rotation should be automated and tested in a lab; see `[[09-Password-Rotation]]`.

Mistake five: forgetting nested group membership when auditing. A user may be privileged through a group inside a group.

## Advanced considerations

Cloud platforms provide native tools for these problems. Managed identities remove static credentials from code. Role-based access control scopes a workload to a single resource group or a single key vault. Just-in-time virtual machine access limits when a management port is open. Conditional access policies can require a compliant device before administrative sign-in. Each of these is a platform feature rather than a PAM product, and a mature design combines them.

Certificate authentication is another strong pattern. A private key stored in a hardware-backed store proves identity without sending a reusable password. Short certificate lifetimes reduce the value of a stolen key. Certificate issuance and renewal must be automated, or the system will fail when certificates expire.

At scale, discovery becomes continuous. New virtual machines, containers, and serverless functions appear constantly, each with its own identity. A discovery engine queries platform APIs on a schedule and compares the result with the approved inventory; see `[[14-Discovery-Engine]]`.

## Background: how administrative models evolved

Early multi-user systems had a simple model. One superuser account could do everything, and all other accounts were ordinary. The superuser was necessary because installation, account creation, and recovery required unrestricted authority. There was little concept of a separate service identity, because software usually ran as part of a user session or as a small number of system processes.

As networks expanded, two pressures changed this model. The first was scale. No single administrator could manage hundreds of machines by typing at each console, so remote administration tools appeared. The second was accountability. Auditors and incident responders needed to know who changed a setting, which pushed organizations toward named accounts instead of a single shared superuser.

Unix-like systems introduced a middle layer with `sudo`. Instead of giving a person the root password, an administrator grants a specific command to a specific user or group. The user authenticates with their own password or a second factor, and the system runs the approved command with elevated rights. This is an early form of just-enough-administration, and it remains widely used. Its weakness is configuration complexity: a careless wildcard rule can grant far more than intended. The sudoers manual, listed in the references, is the authoritative source for rule syntax.

Windows systems developed a different model based on groups and privileges. Membership in the built-in Administrators group grants broad rights, while individual privileges such as "log on as a service" can be assigned separately. Managed service accounts and group managed service accounts, shortened to gMSA, were introduced to handle password rotation for services automatically. The domain manages the password and the member server retrieves it, so no human ever knows the secret.

Cloud platforms pushed the model further. Because resources are created and destroyed by software, cloud providers introduced managed identities and short-lived role credentials. The identity belongs to the workload, and the platform handles credential issuance and renewal. This removes the oldest problem in service accounts: a static secret that must be stored somewhere.

## Unix privilege models in more detail

Understanding the Unix model helps when reading PAM policies for Linux and macOS hosts. A process carries a real user identifier and an effective user identifier. The effective identifier decides most permission checks. A set-user-identifier (setuid) program is one that runs with the effective identifier of its owner, which may be root. This mechanism allows an ordinary user to run a controlled privileged operation, such as changing their own password, without receiving full root rights.

The risk is that a setuid program with a flaw may be tricked into performing unintended actions. For this reason, PAM programs focus on controlling who may start elevated processes and on recording what those processes do. Auditing frameworks on Linux can record command execution and system calls; the practical details are covered in `[[25-Command-Auditing]]`.

Root access also has a special relationship with logging. A root process can modify or delete log files. A mature design sends logs to a remote collector immediately, so tampering on the local host does not erase the evidence. This is an example of placing a trust boundary around the audit trail.

## Service account design patterns

Service account design benefits from a few repeatable patterns. The first pattern is one identity per workload. A backup job, a monitoring agent, and a web application should not share an account. Separate identities allow separate rights and separate logs.

The second pattern is least function. If a job only reads from a database, it should not have write permission. If a service only needs to read one secret, it should not be able to read the whole vault. Scope rights to the smallest object that works.

The third pattern is short lifetime. A credential that exists for minutes is less valuable to an attacker than one that exists for years. Dynamic secrets and managed identities implement this pattern. When a short-lived credential is stolen, the attacker has a small window in which to use it.

The fourth pattern is automated rotation. Rotation should not depend on a person remembering a calendar entry. Automation also makes the change auditable: the system records when it happened and whether it succeeded. Note `[[09-Password-Rotation]]` describes rotation mechanics and `[[38-Secret-Rotation]]` in the Implementation section gives a worked example.

The fifth pattern is explicit ownership. Every service account needs a human owner who is responsible for its purpose and its rights. Without an owner, nobody dares to remove an old account, and it becomes permanent.

## Practical example: finding interactive service accounts on Linux

This example lists system accounts that have a login shell, which is a common sign of a service account that could be used interactively. It is a lab-only check and reads no secrets.

Purpose: identify service accounts that are more powerful or more exposed than intended.

Prerequisites: a Linux lab host and a shell. Do not run against production.

Dependencies and installation: uses only standard utilities `awk` and `getent`, present on typical Linux distributions.

```bash
# List system accounts with an interactive shell in a lab.
# UID below 1000 indicates a system account on this lab image.
getent passwd | awk -F: '$3 < 1000 && $7 !~ /(nologin|false)$/ {print $1, $3, $7}'
```

Explanation of the command. `getent passwd` reads the account database, which may include local files and directory services. `awk` splits each line on the colon character. Field 3 is the user identifier, field 1 is the account name, and field 7 is the login shell. The condition selects accounts with a low identifier whose shell is neither `nologin` nor `false`. Those accounts can start an interactive session, which may be unnecessary for a service.

Execution. Run the command in a lab terminal. To review only the account names, append `| cut -d' ' -f1`.

Expected output format. One line per matching account with three whitespace-separated columns: name, identifier, and shell. The specific accounts depend on the lab image, so no captured output is presented. This command is NOT_TESTED; treat any displayed result as illustrative until you run it.

Error handling. If `getent` is unavailable, the command fails immediately. If the account database is empty, the command returns nothing, which should be treated as a collection failure rather than a clean result.

Security considerations. Do not copy real account names from a production host into notes. Review each finding with the account owner before changing the shell, because some services legitimately need a shell for maintenance.

Limitations. The identifier threshold of 1000 is a convention, not a standard. Some distributions use a different boundary. The check also ignores directory-based accounts and container images.

Testing. Create a synthetic lab account with identifier 900 and shell `/bin/sh`, then run the command and confirm it appears. Change the shell to `/usr/sbin/nologin` and confirm it disappears.

## Cloud root accounts

Cloud root accounts deserve separate treatment because their blast radius can include billing, identity, and every resource in a tenant. Providers recommend locking root credentials away, enabling multi-factor authentication on them, and avoiding their use for daily tasks. Daily administration should happen through named roles with limited scope.

Organizations often create a synthetic break-glass role in the cloud platform with just enough permission to restore identity administration, then keep the true root credential offline. This mirrors the design in `[[03-Shared-and-Break-Glass-Accounts]]`. audits should confirm that root sign-ins are rare and that each one has an associated incident record.

A common mistake is using the root account in automation because it is the simplest way to make an application programming interface call succeed. The correct alternative is a workload identity or a role assumed for a short period. This removes a static, high-value credential from the pipeline.

## Key takeaways

1. Administrative accounts are for people, service accounts are for software, and root accounts hold near-unlimited authority.
2. Separate standard and administrative accounts for every human administrator.
3. Reserve root for bootstrapping and recovery, with dual control and heavy logging.
4. Prefer managed identities, certificates, and dynamic short-lived credentials for software.
5. Give each workload its own identity to preserve attribution.
6. Combine platform-native controls with PAM processes rather than relying on one layer.

## References

- [Microsoft Learn: Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/concepts/dynamic-secrets) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 Account Management](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [sudoers manual](https://www.sudo.ws/man/1.9.14/sudoers.man.html) — sudo project. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
