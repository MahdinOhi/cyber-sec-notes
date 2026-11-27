---
title: Active Directory Domain Services
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - ad-ds
  - domain-controller
  - windows-server
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - Planning domain controller placement
  - Microsoft Learn - Active Directory functional levels
---

# Active Directory Domain Services

> [!info]+ Key idea
>
> Active Directory Domain Services (AD DS) is the Windows Server role that provides a distributed directory, authentication through Kerberos, authorisation data, and policy delivery. Installing the role on a server and promoting that server to a domain controller turns the server into the identity hub for a domain.

## 1. What the AD DS role provides

AD DS is a server role in Windows Server. A role is a packaged set of services, management tools, and configuration that performs a specific function. When an administrator installs the AD DS role, Windows adds the files and services needed to host a directory. The role alone does not create a domain. The server must then be promoted to a domain controller.

Promotion creates the directory database, configures the Kerberos Key Distribution Center (KDC), sets up replication, and registers DNS records. The server begins to answer Lightweight Directory Access Protocol (LDAP) queries and issue Kerberos tickets.

AD DS provides five groups of functions.

1. Identity storage. User, computer, group, and service accounts live in the directory.
2. Authentication. The KDC on a domain controller issues tickets that prove identity.
3. Authorisation data. Group memberships and access control information support resource decisions.
4. Policy delivery. Group Policy objects stored in the directory configure computers and users.
5. Discovery. DNS service records help clients find domain controllers and services.

> [!note]+ Distinguishing AD DS from related products
>
> AD DS is the on-premises directory role discussed here. Azure Active Directory, now called Microsoft Entra ID, is a cloud identity service. Active Directory Lightweight Directory Services (AD LDS) is a stand-alone LDAP directory that does not use Kerberos domains. Active Directory Certificate Services issues certificates. This note covers AD DS only.

## 2. The services inside a domain controller

A domain controller is not a single program. It is a collection of cooperating services. Understanding the parts helps when reading event logs and troubleshooting failures.

The AD DS service, often called NTDS, manages the directory database and answers LDAP requests. The database file is stored on disk and is called `ntds.dit`. The Extensible Storage Engine (ESE) manages the file. ESE is a database engine that supports transactions and crash recovery.

The KDC service issues tickets. In Windows, the KDC runs inside the domain controller process and uses the directory database as its account store. The Kerberos client on a workstation contacts the KDC on a domain controller. See [[25-KDC-AS-and-TGS]].

The replication service copies changes between domain controllers. It uses a component called the Directory Replication Agent (DRA). Replication is multi-master, which means any writable domain controller can accept a change. See [[13-Replication]].

DNS often runs on the same server. DNS hosts the service location records that clients use to find domain controllers. DNS also stores application partitions that AD DS can replicate.

The Net Logon service maintains secure channels, handles legacy authentication, and publishes service records. It is also involved in domain controller discovery.

```mermaid
flowchart TD
  CL["Client workstation"] --> DNS["DNS service records"]
  DNS --> DC["Domain controller"]
  DC --> AD["AD DS service and ntds.dit"]
  DC --> KDC["Kerberos KDC"]
  DC --> REP["Replication agent"]
  DC --> NL["Net Logon service"]
  REP --> DC2["Other domain controller"]
```

The diagram places a client on the left. The client first resolves a service record through DNS. The record points to a domain controller. On that server, four functions run side by side. The AD DS service owns the database. The KDC issues tickets. The replication agent exchanges changes with a partner. Net Logon supports secure channels and registration.

## 3. Domains, forests, and functional levels

A domain is a group of objects that share a common directory database, a common DNS name, and a common Kerberos realm. A forest is a collection of one or more domains that share a schema and a global catalog. The forest is the security boundary.

Functional levels set the available features of a domain or forest. A functional level corresponds to the oldest Windows Server version that domain controllers in the domain may run. Raising a functional level unlocks newer features but prevents older servers from joining as domain controllers.

> [!warning]+ Functional levels are difficult to lower
>
> Raising a functional level is usually a one-way change. Confirm that all domain controllers run a supported version before raising the level. In a lab, raise the level only after the design is settled.

Microsoft documents functional levels and their feature sets in its Windows Server documentation. The note on [[03-Domain-Tree-and-Forest]] explains the relationships between domains, trees, and forests in more detail.

## 4. Installing AD DS in a lab

The following example builds a synthetic lab domain. All names are reserved example names. No real credentials appear in the text. Use an isolated virtual machine with no production network access.

Purpose: install the AD DS role and promote a server to a domain controller for the synthetic domain `lab.example.com`.

Prerequisites: Windows Server installed on a virtual machine, a static IP address, a local administrator account, and a network isolated from production.

Dependencies: the `ServerManager` and `ADDSDeployment` PowerShell modules, which ship with Windows Server.

Installation: no package download is needed. The role is available in the operating system image.

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

$Domain = "lab.example.com"
$Netbios = "LAB"
$SafeModeCredential = Get-Credential -Message "Local administrator credential for the lab"

Install-ADDSForest `
    -DomainName $Domain `
    -DomainNetbiosName $Netbios `
    -ForestMode "WinThreshold" `
    -DomainMode "WinThreshold" `
    -InstallDns `
    -SafeModeAdministratorPassword $SafeModeCredential.Password `
    -NoRebootOnCompletion:$false
```

Explanation:

- `Install-WindowsFeature` adds the role and management tools.
- `Install-ADDSForest` creates a new forest and its first domain.
- `-ForestMode` and `-DomainMode` select the functional level. `WinThreshold` corresponds to a modern level. Check the current documentation before using a specific value in a production build.
- `-InstallDns` installs and configures DNS on the same server.
- `Get-Credential` collects the Directory Services Restore Mode (DSRM) password at run time. The password is never written in the script.
- The server restarts after promotion.

Expected output format: the command reports warnings about DNS delegation and then restarts the server. After the restart, the logon screen uses the `LAB` domain.

Error handling: promotion fails if the server uses a dynamic address, if a conflicting DNS zone exists, or if the DSRM password does not meet complexity rules. Read the `dcpromo.log` file for details.

Security considerations: keep this virtual machine isolated. The DSRM password is a break-glass credential. Store it according to the lab policy and never reuse it elsewhere.

Limitations: this example creates a single domain controller. A resilient design needs at least two. Testing: after restart, run `Get-ADForest` and `Get-ADDomain` to confirm the names.

### 4.1 Verifying the installation

Purpose: confirm that the directory service and its supporting services are healthy.

Prerequisites: log on as a domain administrator in the lab.

```powershell
Get-Service -Name NTDS, KDC, DNS, NetLogon | Select-Object Name, Status, StartType

Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainSID
Get-ADForest | Select-Object Name, ForestMode, Domains
```

Explanation: `Get-Service` shows the core services. `Get-ADDomain` reads domain properties from the directory. `Get-ADForest` reads forest properties. Expected output is a set of running services and the names chosen during promotion.

A deeper check uses `dcdiag`, a command-line diagnostic tool. Run `dcdiag /v` and read the test results. Common failures involve DNS registration and replication.

## 5. Creating objects in the new domain

Once the domain exists, administrators create users and groups. The following example uses only synthetic identities.

Purpose: create an organisational unit, a security group, and a user account in the lab domain.

Prerequisites: a promoted domain controller and domain administrator rights in the lab.

```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "People" -Path "DC=lab,DC=example,DC=com"

New-ADGroup -Name "Lab Readers" -GroupScope Global -GroupCategory Security `
    -Path "OU=People,DC=lab,DC=example,DC=com"

$Password = Read-Host -AsSecureString -Prompt "Temporary lab password"
New-ADUser -Name "Alice Example" -SamAccountName "alice" `
    -UserPrincipalName "alice@lab.example.com" `
    -AccountPassword $Password -Enabled $true `
    -Path "OU=People,DC=lab,DC=example,DC=com" `
    -ChangePasswordAtLogon $true

Add-ADGroupMember -Identity "Lab Readers" -Members "alice"
```

Explanation:

- `New-ADOrganizationalUnit` creates a container for delegation and policy.
- `New-ADGroup` creates a security group with global scope.
- `Read-Host -AsSecureString` collects a password without echoing it. The value is held in memory only.
- `New-ADUser` creates the account. `-ChangePasswordAtLogon` forces a change at first sign-in.
- `Add-ADGroupMember` adds the user to the group.

Expected output format: no output on success. Verify with `Get-ADUser -Identity alice -Properties memberOf`.

Error handling: the commands fail if the OU path is wrong or if the password does not meet policy. Check the exact distinguished name before retrying.

Security considerations: use synthetic names only. Do not paste a real password into a script. The example prompts for it at run time.

Limitations: the account is a standard user. No administrative rights are granted. Testing: sign in as `alice` on a lab workstation and confirm access.

## 6. How AD DS supports authentication

When a user signs in to a domain-joined computer, the Kerberos client sends an authentication request to the KDC. The KDC looks up the account in the directory database. It checks whether the account is enabled and whether the supplied proof matches the stored long-term key. If the checks pass, the KDC issues a ticket-granting ticket (TGT).

The user then uses the TGT to request service tickets. A service ticket is encrypted with a key that only the target service knows. The service can verify the ticket without contacting a domain controller for each connection. This design gives Kerberos its efficiency and its support for mutual authentication. The full message sequence is described in [[24-Kerberos-Fundamentals]] and [[33-AS-REQ-and-AS-REP]].

AD DS also stores service principal names (SPNs). An SPN identifies a service instance. Clients use an SPN when requesting a service ticket. See [[29-SPN]].

> [!important]+ The directory is the account database
>
> The KDC does not keep a separate user list. It reads the same directory that LDAP clients query. A change to an account takes effect after replication to the domain controller that handles the sign-in.

## 7. How AD DS supports authorisation

Authentication answers who a user is. Authorisation answers what the user may do. AD DS contributes to authorisation in three ways.

1. Security principals such as users, groups, and computers can appear in access control lists on files, registry keys, and other resources.
2. Group membership is stored in the directory and carried in the Kerberos ticket through a Privilege Attribute Certificate (PAC). See [[30-PAC]].
3. User rights and privileges assigned through policy are evaluated by the operating system at logon.

A resource server usually uses the group security identifiers (SIDs) in the ticket to build an access token. It does not need to query the directory for every request. This reduces load and supports offline operation for the lifetime of the ticket.

## 8. Security analysis

### 8.1 Assets and trust boundaries

The most valuable assets are the directory database, the Kerberos keys derived from passwords, the private key of the domain controller certificate, and the privileged groups such as Domain Admins.

Trust boundaries exist between the client and the domain controller, between domains linked by a trust, between the domain controller and applications that read LDAP, and between the domain controller and backup systems.

### 8.2 Threats

- Credential theft. An attacker who obtains a privileged account can change the directory directly.
- Ticket theft. A stolen ticket can be replayed until it expires.
- LDAP enumeration. An unauthenticated or low-privileged client may map users and groups.
- Replication abuse. An account with replication rights can request directory data that includes sensitive attributes.
- Availability failure. Loss of all domain controllers prevents new sign-ins and blocks many applications.

### 8.3 Mitigations

- Enforce LDAP signing and channel binding. See [[23-LDAP-Signing-and-Channel-Binding]].
- Use protected accounts for administrative work and keep them off ordinary workstations.
- Restrict replication rights and monitor changes to access control lists.
- Deploy at least two domain controllers and test restore procedures.
- Keep the domain controller patch level current.
- Monitor security events for privileged group changes and failed logons.

Residual risk remains. A domain controller that is physically compromised can be attacked offline. BitLocker and strict physical controls reduce that risk but do not remove it.

## 9. Common mistakes

1. Installing the AD DS role on a server that will never be promoted. The role without promotion does not create a domain.
2. Placing the directory database and log files on the same slow disk as other workloads.
3. Using a single domain controller in a design that claims high availability.
4. Choosing a forest name that will later conflict with a public DNS name.
5. Raising functional levels without checking every domain controller.
6. Granting domain-wide delegation when an OU would be sufficient. See [[04-Organizational-Units]].

## 10. Troubleshooting a new domain

Start with DNS. Run `nslookup -type=SRV _ldap._tcp.lab.example.com` and confirm that the record points to the domain controller. If the record is missing, Net Logon registration failed.

Next, check services. The NTDS, KDC, DNS, and Net Logon services should be running. Check the Directory Service and System event logs for errors.

Next, check replication. With one domain controller there is no inbound partner, but `repadmin /replsummary` should still report a healthy server.

Finally, check authentication. Sign in with a synthetic user on a lab workstation. If sign-in fails, inspect the KDC events and confirm that the account is enabled and the clock is correct. Clock skew is covered in [[32-Ticket-Lifetime-and-Clock-Skew]].

## 11. Advanced considerations

A mature AD DS deployment uses several domain controllers per domain, places them in sites, and designates one site per physical location. Sites and subnets are covered in [[12-Sites-and-Subnets]]. Read-only domain controllers (RODCs) can serve branch offices where physical security is weaker. An RODC holds a filtered copy of the directory and caches only approved credentials.

Application partitions let applications store data in AD DS without replicating it to every domain controller. Naming contexts are covered in [[15-Naming-Contexts]].

Some organisations adopt a multi-forest design to separate administrative boundaries. Each forest is a separate security boundary. Trusts connect forests where identity must cross. See [[09-Forest-Architecture]].

## 12. Inside the directory database

The directory database deserves a closer look. Understanding its structure explains why some operations are cheap and others are expensive.

The file `ntds.dit` contains several tables. The `datatable` holds object records. The `link_table` holds references between objects, such as group membership links. The `sd_table` holds security descriptors. Index tables speed up common searches. The Extensible Storage Engine writes changes in transactions and records them in log files before they are committed to the database file.

This design has three practical effects.

1. Writes are durable. A power failure should not leave the database inconsistent because the log records allow recovery.
2. Database size does not shrink automatically when objects are deleted. Space is reused for new objects, but the file may stay large. Offline defragmentation can reclaim the space.
3. Link values are separate from objects. A group with thousands of members stores thousands of link rows. Queries that expand nested groups can become expensive.

Backups must include the database and the log files. A copy of `ntds.dit` without its logs may not be usable. Windows Server Backup includes a component that understands AD DS and produces a consistent backup. Copying the file with a file utility is not a supported backup method.

> [!warning]+ Never modify the database file directly
>
> Do not edit `ntds.dit` with a third-party tool. Use supported management interfaces. Direct edits can corrupt the directory and destroy the forest.

### 12.1 Directory Services Restore Mode

Every domain controller has a local administrator account with a special password set during promotion. This is the Directory Services Restore Mode (DSRM) administrator. The account allows an administrator to start the server with the AD DS service stopped. In that state, the database can be repaired or restored.

DSRM is a break-glass path. The password should be long, unique, and stored securely. It should be changed on a schedule and after any administrator who knew it leaves. An attacker with the DSRM password and console access can offline attack the database.

### 12.2 Installation from media

A large organisation may promote additional domain controllers using installation from media. This method uses a backup of the directory database to seed a new server. It reduces replication traffic across a slow wide area network. The media must be current and protected. After promotion, normal replication brings the server up to date.

Read-only domain controllers use a different approach. They hold a read-only copy of most naming contexts and do not accept direct writes. An RODC is useful in a branch office where the server may be physically exposed. Password caching on an RODC is controlled by a policy, so only approved accounts may be cached.

## 13. Management tools and where they fit

Administrators interact with AD DS through several tools. Each tool suits a different task.

| Tool | Primary use | Notes |
|---|---|---|
| Active Directory Users and Computers | Day-to-day object management | Graphical console |
| Active Directory Domains and Trusts | Trust management | Graphical console |
| Active Directory Sites and Services | Replication topology and sites | Graphical console |
| ADSI Edit | Low-level attribute editing | Powerful and risky |
| PowerShell ActiveDirectory module | Automation and bulk changes | Preferred for repeatable tasks |
| `repadmin` | Replication diagnostics | Command line |
| `dcdiag` | Health checks | Command line |
| `ldp.exe` | Raw LDAP queries | Useful for learning filters |
| Event Viewer | Auditing and troubleshooting | Directory Service log |

A learner should start with the graphical tools to build a mental model, then move to PowerShell for automation. ADSI Edit should be used only when no supported cmdlet exists.

### 13.1 Choosing a management identity

Administrative work should follow the principle of least privilege. A dedicated administrative account for directory work reduces exposure. That account should not be used for email or web browsing. It should sign in only to trusted administrative workstations.

Tiered administration divides accounts by the scope of systems they may touch. Tier zero accounts manage the directory and domain controllers. Tier one accounts manage servers and applications. Tier two accounts manage workstations and users. This model limits the damage from a compromise at a lower tier. See [[44-Domain-Administrator-Security]] in the Security section of this domain.

## 14. Authentication and authorisation compared

Learners often mix the two concepts. A concrete example helps.

Alice signs in to her workstation. Her client contacts the KDC and proves her identity. The KDC returns a TGT. This is authentication. Alice then opens a shared folder on a file server. Her client requests a service ticket for the file server. The service ticket contains group SIDs from her directory account. The file server builds an access token and compares those SIDs with the folder's access control list. This is authorisation.

The directory supports both steps. The KDC reads account data from it during authentication. The file server uses group data from the ticket during authorisation. If Alice is removed from a group, her existing ticket may still carry the old group SID until the ticket expires. This is one reason ticket lifetimes matter. See [[32-Ticket-Lifetime-and-Clock-Skew]].

## 15. Failure scenarios

Understanding failure modes prepares an administrator to respond calmly.

1. One domain controller fails. Clients discover another through DNS. Directory changes continue on the remaining servers.
2. All domain controllers in a site fail. Clients in that site may fall back to a domain controller in another site if the network path allows it. Sign-in may be slower.
3. DNS registration fails. Clients cannot find a domain controller by name. Manual checks with `nslookup` reveal the missing record.
4. Replication stops. Changes made on one domain controller do not appear on others. Group changes may take effect on some servers but not others.
5. Time synchronisation fails. Kerberos rejects requests when clocks differ by more than the allowed skew. See [[32-Ticket-Lifetime-and-Clock-Skew]].
6. The functional level is raised too far. Older domain controllers can no longer replicate and must be upgraded or removed.

Each scenario has a diagnostic path. Start with DNS, then services, then replication, then authentication events. This order follows the dependency chain.

## 16. Comparing directory options

| Feature | AD DS | AD LDS | Microsoft Entra ID |
|---|---|---|---|
| Host | Windows Server domain controllers | Windows Server stand-alone instances | Cloud service |
| Authentication | Kerberos and NTLM | LDAP bind options | Cloud authentication protocols |
| Security boundary | Forest | Instance | Tenant |
| Group Policy | Yes | No | Device management policies |
| Typical use | Enterprise on-premises identity | Application-specific directory | Cloud and hybrid identity |

Choosing the right service avoids unnecessary complexity. An application that needs only an LDAP store may use AD LDS. An enterprise that needs Kerberos single sign-on and Group Policy uses AD DS. Cloud-first organisations use Microsoft Entra ID and connect to on-premises AD DS where needed.

## 17. Summary

AD DS is the Windows Server role that hosts a directory, issues Kerberos tickets, stores authorisation data, and delivers policy. Promotion creates a domain controller with a database, a KDC, a replication agent, and DNS records. Functional levels control available features. A lab build with synthetic names lets a learner practise installation, object creation, and verification safely. Security depends on protecting the database, securing LDAP, limiting privileged access, and keeping multiple healthy domain controllers.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Planning domain controller placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services functional levels](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-functional-levels) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
