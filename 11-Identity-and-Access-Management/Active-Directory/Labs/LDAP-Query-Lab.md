---
title: LDAP Query Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Intermediate
tags:
  - active-directory
  - ldap
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4511
---

# LDAP Query Lab

> [!info]+ Key idea
>
> Write LDAP filters, run them against an isolated domain, inspect the traffic in Wireshark, and enable auditing so you can see how directory reads appear to a defender.

## Lab Title

LDAP Query Lab: construct LDAP search filters, query synthetic directory objects, capture the protocol exchange, and review directory access events in an isolated domain.

## Objective

By the end of this lab you can explain the parts of an LDAP search request, write filters for users and groups, run queries with PowerShell and `ldapsearch`, interpret the results, capture and read LDAP in Wireshark, and enable directory service auditing to observe the same activity from the defensive side.

## Difficulty

Intermediate. You should understand basic LDAP concepts from `Active-Directory/17-LDAP-Fundamentals.md` and have the isolated domain available.

## Estimated Duration

Three hours.

## Prerequisites

- An isolated domain with synthetic users and groups from the User and Group Lab.
- A domain controller and a joined client in the lab.
- PowerShell with the `ActiveDirectory` module on a management machine.
- Wireshark installed on the lab client.
- Optional: OpenLDAP `ldapsearch` installed for a second query tool.
- Permission to enable auditing in the lab only.

## Environment

All queries target the lab domain controller. Use only synthetic accounts. Do not point any tool at a production directory. Keep captures and query results inside the lab because they reveal directory structure.

```mermaid
sequenceDiagram
    participant C as Lab client
    participant D as Lab domain controller
    C->>D: LDAP bind with synthetic credentials
    D->>C: Bind result
    C->>D: Search request base scope filter attributes
    Note over D: Apply ACL and evaluate filter
    D->>C: Search result entries
```

The diagram shows the LDAP exchange you will capture. Explain each message: the bind establishes identity, the search request states what to find, and the result entries return matching objects.

## Required Tools

- Windows PowerShell with `ActiveDirectory` module.
- Wireshark with the LDAP dissector.
- Active Directory Users and Computers for verifying results graphically.
- Optional: `ldapsearch` from the OpenLDAP suite.
- A text editor for recording filters and observations.

## Setup Instructions

Confirm the target domain before every query session.

```powershell
Get-ADDomain | Select-Object DNSRoot, DistinguishedName
```

Purpose: confirm the lab domain. Expected output: your lab suffix. Stop if another domain appears.

Enable directory service access auditing on a specific lab object. Auditing every object creates too much noise.

```powershell
Set-ADOrganizationalUnit -Identity 'OU=LAB People,DC=lab,DC=local' -Replace @{
  nTSecurityDescriptor = (Get-Acl 'AD:OU=LAB People,DC=lab,DC=local').SecurityDescriptor
}
```

Purpose: illustrate that auditing is controlled by the object's system access control list. Prerequisites: rights to modify the OU security descriptor. Limitation: the practical way to add an audit rule is through the Advanced Security Settings dialog or `dsacls`; use the graphical tool in the lab for this step. Do not enable broad auditing in a production domain.

## Test Identities

| Account | Use |
|---|---|
| `LAB\labuser1` | Low-privilege synthetic account for queries |
| `LAB\labadmin` | Used only if a query needs elevated rights |
| `LAB\labguest1` | Negative control object in query results |

All accounts are synthetic and exist only in the lab.

## Step-by-Step Procedure

1. Start Wireshark on the lab client and set a capture filter for the lab domain controller address.
2. Run a simple PowerShell query that lists users in the lab OU.
3. Stop the capture and inspect the bind and search request packets.
4. Repeat with a filter that selects only enabled accounts.
5. Run a query that lists groups and their members.
6. If `ldapsearch` is available, run one equivalent query from the client.
7. Review the directory service audit events on the domain controller for the lab OU.
8. Build a table that maps each filter to the objects it returned.
9. Confirm no query was sent to an address outside the lab range.

## Commands and Code

### Basic User Query

```powershell
Get-ADUser -Filter * -SearchBase 'OU=LAB People,DC=lab,DC=local' |
  Select-Object Name, SamAccountName, Enabled
```

Purpose: list all users in the lab OU. Prerequisites: domain read rights. Expected output: a table of synthetic users. Error handling: if nothing appears, check the search base distinguished name. Limitation: the `-Filter *` is broad; use narrower filters as a habit.

### Filter for Enabled Accounts

```powershell
Get-ADUser -Filter {Enabled -eq $true} -SearchBase 'OU=LAB People,DC=lab,DC=local' |
  Select-Object Name, SamAccountName
```

Purpose: return only enabled synthetic accounts. Expected output: a shorter table. Explain that the LDAP filter is translated into a directory query; the server performs the filtering, not the client.

### Group Membership Query

```powershell
Get-ADGroup -Filter {Name -like 'LAB*'} -Properties Member |
  ForEach-Object {
    [pscustomobject]@{
      Group = $_.Name
      Members = ($_.Member -join ', ')
    }
  }
```

Purpose: list lab groups and their members. Expected output: a table of groups and distinguished names. Error handling: an empty member list means no direct members; check nested groups separately. Limitation: this shows direct members only; use `Get-ADGroupMember -Recursive` for effective membership.

### Raw LDAP Filter with ldapsearch

```bash
ldapsearch -H ldap://<lab-dc-ip> -D 'LAB\labuser1' -W \
  -b 'OU=LAB People,DC=lab,DC=local' \
  '(objectClass=user)' sAMAccountName displayName
```

Purpose: perform a raw LDAP search against the lab domain controller. Prerequisites: `ldapsearch` installed and a synthetic account. The `-H` gives the server, `-D` the bind distinguished name or account, `-W` prompts for a password, `-b` the search base, then the filter and attributes. Expected output: LDIF entries with the requested attributes. Replace the placeholder with your lab address. Error handling: an invalid credentials error means the bind name format is wrong for your environment. Limitation: some domain configurations require a distinguished name rather than a logon name in `-D`.

### Wireshark Display Filter

```text
ldap && ip.addr == <lab-dc-ip>
```

Purpose: show LDAP packets to the lab domain controller. Expected output: bind request, bind response, search request, and search result entries. Expand the search request to read the base object, scope, filter, and attributes. Error handling: if no packets appear, confirm the capture interface and that LDAPS is not encrypting the traffic.

### Reviewing Audit Events

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4662} -MaxEvents 30 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list directory service access events on the lab domain controller. Prerequisites: `Audit Directory Service Access` enabled with a system access control list on the lab OU. Expected output: event records with object names and property lists. Error handling: if no events appear, auditing is not enabled for that object. Limitation: enabling broad auditing produces large logs; scope it to the lab OU.

## Expected Results

Each query returns only synthetic objects from the lab OU. Wireshark shows a bind followed by a search request with a readable filter and requested attributes. Audit events show that the synthetic account read objects in the lab OU. No traffic leaves the lab address range.

Expected output format: a filter table with columns for filter text, object count, and notable attributes returned. A separate table should map Wireshark fields to their meaning.

## Technical Explanation

LDAP searches contain a base distinguished name that sets the starting point, a scope that controls whether only the base, one level, or the whole subtree is searched, a filter that selects objects, and a list of attributes to return. Active Directory evaluates the filter on the server and applies access control to attributes. A client cannot read an attribute that its account is denied.

Enumeration is not an exploit. It uses normal reads. Defenders detect abuse through unusual query volume, broad subtree searches, and requests for sensitive attributes such as `servicePrincipalName` or `msDS-AllowedToDelegateTo`. This lab shows both the client-side and server-side view.

### Extended Background on Search Requests

A search request contains four parts. The base distinguishes where the search starts. The scope controls whether only the base object, its immediate children, or the entire subtree is considered. The filter selects objects by attribute conditions. The attribute list controls what the server returns. Each part affects both the result and the load on the directory.

Active Directory processes the filter on the server. That means a narrow filter reduces network traffic and server work. It also means the client cannot read an attribute that access control denies. A learner should think of a query as a question asked of the directory under the authority of the bind account.

The bind establishes identity. An anonymous bind returns little information. An authenticated bind as a synthetic domain user returns the attributes that users are allowed to read. This is why enumeration from a standard account is possible and why attribute-level access control matters.

### Extended Query Practice

Write five filters that answer specific questions. Find users whose names begin with lab. Find enabled accounts. Find groups whose names contain Pilot. Find computers with an operating system attribute. Find accounts that have a service principal name. For each filter, predict the number of results before running it, then compare.

```powershell
Get-ADUser -Filter {Name -like 'lab*'} | Select-Object Name
Get-ADComputer -Filter {OperatingSystem -like '*Server*'} | Select-Object Name, OperatingSystem
Get-ADUser -Filter {servicePrincipalName -like '*'} | Select-Object Name
```

Purpose: practice filters with different attribute types. Prerequisites: domain read rights and synthetic objects. Expected output: three short lists. Error handling: an invalid filter syntax error means the property name is wrong for your schema. Limitation: the service principal name filter requires at least one lab account with an SPN.

### Interpreting the Capture

In Wireshark, the bind request shows the account used. The search request shows base, scope, filter, and attributes. The search result entry shows the returned values. Compare the attributes requested with those returned. If one is missing, access control likely denied it. This is a direct demonstration that directory reads are subject to authorization.

### Common Mistakes

Using a subtree search from the domain root for every question is inefficient and noisy. Requesting all attributes when only one is needed creates unnecessary exposure. Capturing with LDAPS and expecting readable application data ignores encryption. Pointing a tool at a directory outside the lab violates the safety boundary.

### Cleanup and Data Handling

Delete captures after recording the field names you observed. Do not save LDIF output containing synthetic account data outside the lab. Disable the auditing change you made during the exercise. Keep the filter list as a study artifact because the same filter logic appears in many later topics.

### Extension Idea

Enable LDAP signing in the lab and repeat the capture. Confirm the bind and search requests still work but that integrity features are negotiated. Compare the configuration with and without signing and record the difference in behavior.

### The Bind Is Part of the Query

A search request is always performed in the context of a bind. An anonymous bind returns very little. An authenticated bind as a synthetic domain user returns the attributes that users are allowed to read. This is why a low-privilege account can enumerate much of a directory: the default permissions are broad by design.

When reviewing a capture, identify the bind account before interpreting the results. The same filter returns different data for a standard user and an administrator. This is access control in action, and it is the reason attribute-level permissions matter in a security review.

### Server-Side Filtering

The server applies the filter, so a narrow filter reduces both network traffic and server load. A subtree search from the domain root with a broad filter is expensive and noisy. In a large environment, such a query from an unexpected host is a detection signal. In the lab, compare the volume generated by a narrow OU query and a broad domain query to see the difference.

### What Auditing Records

Directory service access auditing records operations on objects whose system access control list includes an audit entry. Event 4662 includes the object and the properties accessed. Enabling auditing on the domain root generates enormous volume, so scope it to a lab organizational unit. The purpose of the exercise is to learn what the event contains, not to reproduce a production logging configuration.

### LDAPS and Visibility

LDAPS encrypts the session with TLS. Wireshark can still show the connection, but it cannot read the application data without keys. This is a useful lesson: encryption protects the channel but does not prevent authorized reads. A defender must rely on directory auditing and endpoint telemetry when queries are encrypted, because network content will not reveal the filter.

### Handling Collected Data

Query results and captures reveal directory structure even when accounts are synthetic. Keep them inside the lab and delete them after recording the observations. If you use a relationship-mapping tool, treat its output the same way. The habit matters because the same workflow with real data would produce sensitive material.

## Verification

Confirm the audit event corresponds to the query by comparing timestamps.

```powershell
Get-Date
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4662} -MaxEvents 5 |
  Select-Object TimeCreated, Message
```

Expected output: recent timestamps close to the query time. If the times do not match, auditing may be scoped to a different object.

Confirm no external address appears in the capture by reviewing the packet list. All conversations should be between the lab client and the lab domain controller.

## Troubleshooting

- A query returns nothing: check the search base and confirm objects exist in that OU.
- Wireshark shows encrypted traffic: the client used LDAPS; use LDAP on port 389 in the lab or accept that the application data cannot be read.
- `ldapsearch` bind fails: try the fully qualified distinguished name of the synthetic account or the UPN, depending on your configuration.
- No audit events: enable auditing with the correct system access control list on the lab OU and generate a new query.
- Too many events: scope auditing to the lab OU rather than the domain root.

## Security Considerations

Run queries with a synthetic low-privilege account. Do not enumerate a production directory, even read-only, without written permission. Keep captures and results inside the lab because they reveal identity structure. When you enable auditing, scope it narrowly and turn it off during cleanup. Remember that tools such as BloodHound Community Edition generate many LDAP queries; use them only in the lab and under their license.

## Cleanup

Stop the Wireshark capture and delete capture files after recording the observations. Disable the auditing change you made on the lab OU. Remove any `ldapsearch` configuration files containing synthetic credentials. Leave the directory objects in place for later labs unless you are ending the course.

## Review Questions

1. What four parts does an LDAP search request contain?
2. What is the difference between a base, one-level, and subtree scope?
3. Why does the server apply access control to attributes?
4. Which attributes are common targets in attacker enumeration?
5. Why should auditing be scoped to a lab OU rather than the domain root?

## References

- [RFC 4511: LDAP Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.
- [Microsoft: LDAP search](https://learn.microsoft.com/en-us/windows/win32/ad/ldap-search) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Access](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-access) — Microsoft. Accessed 2026-11-27.
- [Wireshark: LDAP](https://www.wireshark.org/docs/dfref/l/ldap.html) — Wireshark. Accessed 2026-11-27.
- [OpenLDAP ldapsearch](https://www.openldap.org/software/man.cgi?query=ldapsearch) — OpenLDAP. Accessed 2026-11-27.
