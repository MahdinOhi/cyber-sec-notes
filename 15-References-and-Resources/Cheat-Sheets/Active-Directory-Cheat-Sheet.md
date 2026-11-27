---
title: Active Directory Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: advanced
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - active-directory
  - identity
url: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
related_modules:
  - 06-Operating-System-Security/
  - 11-Identity-and-Access-Management/
  - 15-References-and-Resources/
---

# Active Directory Cheat Sheet

> [!info]+ Key idea
>
> Active Directory is Microsoft's directory service for Windows domains. It stores objects such as users, groups, and computers in a hierarchical LDAP database and provides authentication through Kerberos.

## 1. Topic and Purpose

Active Directory Domain Services (AD DS) centralizes identity and policy for a Windows network. A forest is the top-level boundary and contains one or more domains. A domain is a security boundary with its own account database. Organizational units (OUs) are containers inside a domain used to organize objects and apply policy. Domain controllers (DCs) host the directory and answer authentication requests.

AD uses Lightweight Directory Access Protocol (LDAP) for directory queries and Kerberos for authentication. DNS is tightly integrated: clients locate domain controllers through DNS service records. Group Policy, covered in [[Group-Policy-Cheat-Sheet]], is delivered through AD.

This cheat sheet gives the vocabulary, object naming rules, common PowerShell cmdlets, LDAP filter syntax, group types and scopes, and safe lab procedures. It supports identity studies in `11-Identity-and-Access-Management/Active-Directory/` and Windows security in `06-Operating-System-Security/Windows-Security/`.

> [!warning]+ Authorized lab only
>
> Administer only a domain you own or are explicitly authorized to manage. Directory changes affect every object that inherits from them.

## 2. Prerequisites

- A Windows Server lab domain with at least one domain controller.
- A domain account with appropriate rights for the task.
- RSAT (Remote Server Administration Tools) installed on the management host for the AD PowerShell module.
- Understanding of DNS from [[DNS-Cheat-Sheet]] and Kerberos concepts from `11-Identity-and-Access-Management/`.

## 3. Command Summary

| Command or cmdlet | Purpose | Basic syntax |
|---|---|---|
| `Get-ADDomain` | Show domain information | `Get-ADDomain` |
| `Get-ADForest` | Show forest information | `Get-ADForest` |
| `Get-ADUser` | Query users | `Get-ADUser -Identity labuser` |
| `Get-ADUser -Filter` | Search users | `Get-ADUser -Filter "Name -like 'lab*'"` |
| `New-ADUser` | Create a user | `New-ADUser -Name labuser -Enabled $true` |
| `Set-ADUser` | Modify a user | `Set-ADUser labuser -Department Lab` |
| `Disable-ADAccount` | Disable an account | `Disable-ADAccount labuser` |
| `Get-ADGroup` | Query groups | `Get-ADGroup -Filter *` |
| `New-ADGroup` | Create a group | `New-ADGroup -Name LabTeam -GroupScope Global -GroupCategory Security` |
| `Add-ADGroupMember` | Add a member | `Add-ADGroupMember LabTeam labuser` |
| `Get-ADComputer` | Query computers | `Get-ADComputer -Filter *` |
| `Get-ADOrganizationalUnit` | List OUs | `Get-ADOrganizationalUnit -Filter *` |
| `repadmin /replsummary` | Check replication | `repadmin /replsummary` |
| `dcdiag` | Diagnose a domain controller | `dcdiag /v` |

## 4. Syntax and Parameters

### Object model

| Object | Purpose |
|---|---|
| Forest | Top-level container and trust boundary |
| Domain | Account and policy boundary |
| Organizational unit | Container for delegation and Group Policy linking |
| User | Security principal representing a person or service |
| Computer | Security principal representing a joined machine |
| Group | Collection of principals used for access control |
| Service principal name (SPN) | Maps a service to an account for Kerberos |

A distinguished name (DN) uniquely identifies an object, for example `CN=labuser,OU=LabUsers,DC=lab,DC=example`. A relative distinguished name (RDN) is the first component, such as `CN=labuser`. `Get-ADUser labuser -Properties DistinguishedName` shows the DN.

### LDAP filters

PowerShell AD cmdlets accept LDAP filter strings with `-LDAPFilter`. Common operators are `=`, `*`, `>=`, `<=`, `&`, `|`, and `!`. The wildcard `*` matches any substring.

```powershell
Get-ADUser -LDAPFilter '(sAMAccountName=labuser)'
Get-ADUser -LDAPFilter '(department=Lab)' -Properties Department
Get-ADComputer -LDAPFilter '(operatingSystem=Windows*Server*)'
```

The `-Properties` parameter requests additional attributes beyond the default set. Requesting all properties with `-Properties *` is heavy and should be avoided on large directories.

### Group types and scopes

| Scope | Typical use |
|---|---|
| Domain Local | Assign permissions to resources in one domain |
| Global | Group users from the same domain; can be a member of domain local groups |
| Universal | Group objects across domains in a forest |

Group types are Distribution, used for mail, and Security, used for access control. A nested group is a group that contains another group. Nesting reduces duplication but increases complexity.

```powershell
New-ADGroup -Name LabTeam -GroupScope Global -GroupCategory Security
Add-ADGroupMember -Identity LabTeam -Members labuser
Get-ADGroupMember -Identity LabTeam
```

### User management

`New-ADUser` requires at least a name; most labs also set `SamAccountName`, `UserPrincipalName`, and `Enabled`. `Set-ADUser` modifies attributes. `Enable-ADAccount` and `Disable-ADAccount` change account state. `Unlock-ADAccount` clears a lockout. Resetting a password requires secure handling.

```powershell
New-ADUser -Name "Lab User" -SamAccountName labuser -UserPrincipalName labuser@lab.example -Enabled $true -AccountPassword (Read-Host -AsSecureString "Password")
Set-ADUser -Identity labuser -Department "Lab"
Disable-ADAccount -Identity labuser
```

`-AccountPassword` requires a `SecureString`. Never store plaintext passwords in a script. Use synthetic lab accounts only.

### Discovery and health

`Get-ADDomain` returns domain name, domain controllers, and functional level. `Get-ADForest` returns the forest and domains. `dcdiag` runs a set of domain controller tests. `repadmin /replsummary` summarizes replication health between domain controllers.

```powershell
Get-ADDomain | Select-Object DNSRoot,DomainControllers
Get-ADForest | Select-Object Name,Domains
```

```cmd
dcdiag /v
repadmin /replsummary
```

### Kerberos and SPNs

Kerberos authentication uses tickets issued by a domain controller. A service principal name identifies a service instance. Incorrect or duplicate SPNs cause authentication failures for services such as SQL Server or web applications. `setspn -L account` lists SPNs; `setspn -Q pattern` searches for duplicates.

```cmd
setspn -L labsvc
setspn -Q HTTP/labhost.lab.example
```

Edit SPNs only in the lab and only when the service account is understood.

## 5. Practical Examples

### Example 1 — List users in an OU

```powershell
Get-ADUser -Filter * -SearchBase "OU=LabUsers,DC=lab,DC=example" |
  Select-Object Name,SamAccountName,Enabled
```

`-SearchBase` restricts the query to a subtree. Use a synthetic domain such as `lab.example`.

### Example 2 — Create a lab security group and add a member

```powershell
New-ADGroup -Name LabTeam -GroupScope Global -GroupCategory Security -Path "OU=LabGroups,DC=lab,DC=example"
Add-ADGroupMember -Identity LabTeam -Members labuser
Get-ADGroupMember -Identity LabTeam | Select-Object Name
```

Purpose: demonstrate group management. Prerequisites: rights to create groups in the OU. Output: member names. Error handling: an existing group name causes a conflict.

### Example 3 — Find disabled accounts

```powershell
Get-ADUser -Filter {Enabled -eq $false} -Properties LastLogonDate |
  Select-Object Name,LastLogonDate
```

`-Filter` uses PowerShell-like syntax for AD cmdlets; `-LDAPFilter` uses LDAP syntax. Do not mix the two forms.

### Example 4 — Check replication

```cmd
repadmin /replsummary
```

The summary shows source and destination domain controllers, largest delta, failed attempts, and total attempts. A nonzero failure count needs investigation in the lab.

### Example 5 — Inspect group membership for a user

```powershell
Get-ADUser -Identity labuser -Properties MemberOf |
  Select-Object -ExpandProperty MemberOf
```

`MemberOf` lists distinguished names of groups. Nested membership is not expanded automatically; use `Get-ADGroupMember -Recursive` where needed.

## 6. Output Format

Illustrative `Get-ADUser` output:

```text
Name       SamAccountName Enabled
----       -------------- -------
Lab User   labuser        True
```

Illustrative distinguished name:

```text
CN=Lab User,OU=LabUsers,DC=lab,DC=example
```

Illustrative replication summary line:

```text
DC01     DC02     15mns   0/10      0%
```

All names, domains, and values are synthetic and were not generated in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `The term 'Get-ADUser' is not recognized` | RSAT or AD module missing | Install RSAT or import the module in the lab |
| `Cannot find an object with identity` | Wrong username or DN | Confirm with `Get-ADUser -Filter` |
| Access denied | Insufficient directory rights | Use an authorized account |
| `The server is unwilling to process the request` | Constraint violation | Check password policy or attribute rules |
| Filter syntax error | LDAP and PowerShell filter forms mixed | Use `-Filter` or `-LDAPFilter` consistently |
| Duplicate SPN error | SPN registered on two accounts | Identify and correct in the lab with `setspn -Q` |
| Replication failure | DNS or connectivity issue | Check DNS records and `dcdiag` |
| Empty `MemberOf` | User has no direct group membership | Check nested groups |

## 8. Troubleshooting

1. Confirm the module with `Get-Module -ListAvailable ActiveDirectory`.
2. Confirm connectivity to a domain controller with DNS and ping tests.
3. Identify the domain with `Get-ADDomain`.
4. Locate the object with a broad filter before using its DN.
5. Inspect all properties of one object with `Get-ADUser -Properties *`.
6. Check group membership with both direct and recursive queries.
7. Check replication health with `repadmin` and `dcdiag`.
8. Record account names, DNs, and changes in a lab change log.

## 9. Security Considerations

- Use least privilege. Administrative accounts should not be used for daily work.
- Protect privileged groups such as Domain Admins and Enterprise Admins. Membership changes are high impact.
- Disable accounts that are no longer needed rather than deleting them immediately in a learning lab.
- Do not store passwords in scripts. Use `SecureString` and synthetic credentials.
- Kerberos depends on time synchronization. Large clock skew causes authentication failures.
- Duplicate SPNs can cause service authentication failures and are a common misconfiguration.
- Monitor directory changes through event logs, as described in [[Windows-Event-Logs-Cheat-Sheet]].
- This sheet does not cover credential theft, ticket manipulation, or attack techniques. Those belong only in authorized engagement material.

## 10. Related Notes

- [[Group-Policy-Cheat-Sheet]] — policy delivery through AD.
- [[DNS-Cheat-Sheet]] — service records used to locate domain controllers.
- [[Windows-Administration-Cheat-Sheet]] — local accounts comparison.
- [[Windows-Event-Logs-Cheat-Sheet]] — directory audit events.
- `Cheat-Sheets/Kerberos-Cheat-Sheet.md` — authentication protocol detail when that note is available.

## 11. Additional Directory Concepts

A forest is the security boundary for schema and trust. Domains inside a forest share a schema and a global catalog but maintain separate account databases. A tree is a contiguous set of domains that share a name suffix. A trust allows users in one domain to access resources in another; the default parent-child trust within a forest is automatic and transitive.

Flexible Single Master Operations (FSMO) roles assign five specific tasks to domain controllers. The schema master controls schema changes. The domain naming master controls domain additions and removals. The infrastructure master updates cross-domain group-to-user references. The relative identifier master allocates security identifier suffixes. The primary domain controller emulator handles password updates and time synchronisation for the domain. In a small lab, one domain controller usually holds all five roles, which is acceptable for study but not for a resilient design.

Replication copies directory changes between domain controllers. A write to one domain controller is replicated to its partners using the directory replication agent. Clients may read from any domain controller, so a change made at one site may not be visible immediately at another. This eventual consistency explains why a newly created account can fail a logon attempt for a short period. `repadmin` is the diagnostic tool for replication health.

Naming contexts are the partitions of the directory. The domain naming context holds users, groups, and computers. The configuration naming context holds site and service data. The schema naming context holds class and attribute definitions. The application naming context can hold application-specific data. Knowing which partition an object lives in helps interpret LDAP paths and replication scope.

For lab documentation, record the forest functional level, domain functional level, domain controller names, OU layout, and the account used for each exercise. A small diagram of the OU tree prevents confusion when linking Group Policy. Keep all names synthetic and restore any changes after the exercise.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Active Directory PowerShell module documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [LDAP filter syntax documentation](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Kerberos RFC 4120](https://www.rfc-editor.org/rfc/rfc4120.txt) — IETF, July 2005. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Microsoft Kerberos documentation](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
