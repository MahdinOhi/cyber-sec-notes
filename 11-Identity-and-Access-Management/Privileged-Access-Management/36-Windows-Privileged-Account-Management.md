---
title: Windows Privileged Account Management
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - windows
  - active-directory
  - tiering
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn
  - MITRE ATT&CK
  - CISA
---

# Windows Privileged Account Management

> [!info]+ Key idea
>
> Windows privileged account management reduces the number and reach of powerful accounts, separates administrative work from daily work, and protects the remaining accounts with strong authentication and monitoring. The goal is to make a stolen credential useful in only one place for a short time.

> [!warning]+ Authorized practice only
>
> All examples target an isolated lab domain with synthetic accounts such as `lab_admin` and `svc_backup`. Do not modify real directory accounts or group memberships. Verify every command in the lab before using any documented procedure elsewhere.

## Introduction

Windows environments concentrate privilege in a few powerful accounts and groups. Domain Admins can change the directory. Enterprise Admins can change the forest. Local administrators can change a single host. If these accounts are shared, overused, or used on the wrong devices, a single compromise becomes a domain-wide incident.

The attacks in this module exploit exactly that. Pass-the-Hash spreads through reused local administrator passwords. Kerberoasting exploits weak service account passwords. Golden Ticket requires a KRBTGT hash that a domain administrator can obtain through DCSync. Each attack becomes far less damaging when privileged accounts are few, separated, and well protected.

This note describes the practical controls: the tiered administration model, separate administrative accounts, local administrator password management, the Protected Users group, privileged access workstations, and auditing. The companion lab is [[Privileged-Account-Audit-Lab|Privileged Account Audit Lab]].

## The Tiered Administration Model

Microsoft's tiered model classifies assets by sensitivity and matches accounts to tiers.

- Tier 0 controls the identity infrastructure. This includes domain controllers, the KRBTGT account, Domain Admins, Enterprise Admins, and identity management systems. Compromise of Tier 0 means compromise of the whole environment.
- Tier 1 controls servers and applications. This includes server local administrators and service accounts that run on servers.
- Tier 2 controls user workstations and devices. This includes workstation local administrators and helpdesk accounts.

The central rule is that a higher-tier credential must never be used on a lower-tier device. A Tier 0 administrator signing in to a Tier 2 workstation exposes the credential to whatever malware is on that workstation. This one rule prevents many of the attack chains described in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]] and [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

```mermaid
flowchart TD
  T0["Tier 0: identity infrastructure"] --> T1["Tier 1: servers and applications"]
  T1 --> T2["Tier 2: workstations and devices"]
  A0["Tier 0 admin accounts"] -->|"may manage"| T0
  A1["Tier 1 admin accounts"] -->|"may manage"| T1
  A2["Tier 2 admin accounts"] -->|"may manage"| T2
  X["No downward credential use"] --> T0
```

The diagram shows the trust direction. Management flows downward, but credentials must not flow down with it. A Tier 0 account used on a Tier 2 device breaks the model because the device may be compromised.

## Separate Administrative Accounts

Every administrator should have two accounts:

- A standard user account for email, browsing, and daily work.
- A privileged account used only for administrative tasks, with no email and no internet browsing.

This separation means that phishing a user's daily account does not yield administrative access. It also makes logs clear: privileged activity comes from a dedicated identity. See [[23-Privileged-Account-Separation|Privileged Account Separation]].

### Naming and Inventory

Use a consistent naming convention that identifies the tier, such as `t0_lab_admin`. Keep an inventory of all privileged accounts with an owner and a purpose. Accounts without an owner should be removed. The audit lab in [[Privileged-Account-Audit-Lab|Privileged Account Audit Lab]] practices this inventory.

### Removing Daily Rights

Remove users from local administrator groups on their workstations. Where users need specific tasks, grant narrower rights or use a just-in-time elevation process. Broad local administrator rights make Pass-the-Hash trivial when one password is reused.

## Local Administrator Password Management

The local Administrator account exists on every Windows host. If all hosts share the same password, one stolen hash unlocks the entire fleet. Windows LAPS (Local Administrator Password Solution) solves this by setting a unique, random password on each managed host and storing it in the directory or in Microsoft Entra ID.

Key points:

- Each managed device has a different password.
- The password changes automatically on a schedule.
- Authorized users read the password from a protected directory attribute.
- Access to read the password is itself a privileged action and is audited.

This directly breaks the credential overlap that Pass-the-Hash depends on. See [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]] for the attack and [[38-Secret-Rotation|Secret Rotation]] for the general rotation principle.

### Service Accounts

Service accounts are a common source of excessive privilege. Apply these rules:

- Prefer group managed service accounts (gMSA) where supported. Windows manages the password automatically.
- Never use a domain administrator account as a service account.
- Grant only the rights the service needs, on only the hosts where it runs.
- Deny interactive logon where possible.
- Register service principal names deliberately and review them, because they are the target of Kerberoasting in [[30-Kerberoasting|Kerberoasting]].

## Protected Users and Credential Protection

The Protected Users security group applies protections to its members:

- Kerberos uses AES rather than weaker algorithms.
- Credentials are not cached for offline logon.
- NTLM authentication is not available for protected accounts in many scenarios.
- Tickets have shorter lifetimes.

Placing privileged accounts in Protected Users reduces exposure to credential theft. Test application compatibility first, because some legacy systems cannot authenticate these accounts. This is a lab-first change.

Additional protections:

- Enable Credential Guard and LSASS protection on privileged devices to make memory capture harder. See [[28-Credential-Theft|Credential Theft]].
- Enable multi-factor authentication for interactive privileged sign-in.
- Disable WDigest cleartext caching where it is not needed.
- Use smart cards or Windows Hello for Business for strong authentication where supported.

## Privileged Access Workstations

A privileged access workstation (PAW) is a dedicated device used only for administrative tasks. It has no email, no general browsing, and restricted software. Because it is not used for daily work, its exposure to malware is much lower.

A PAW supports the tiering model:

- Tier 0 administrators use a Tier 0 PAW to manage identity infrastructure.
- Tier 1 administrators use a Tier 1 PAW for servers.
- Daily work happens on a separate Tier 2 device.

The PAW is not a product you buy; it is a design pattern. Implementation varies by organization. See [[24-Session-Isolation|Session Isolation]] for the broader principle.

## Implementation with PowerShell

The following examples use an isolated lab domain. They assume the RSAT ActiveDirectory module is installed and the operator has appropriate rights in the lab.

### Example: List Members of Privileged Groups

```powershell
# Purpose: inventory members of key lab privileged groups.
# Prerequisites: RSAT ActiveDirectory module; lab domain; read rights.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only; synthetic groups only.
Import-Module ActiveDirectory
$groups = @("Domain Admins", "Enterprise Admins", "Administrators")
foreach ($group in $groups) {
    Write-Output "-- $group --"
    Get-ADGroupMember -Identity $group -ErrorAction SilentlyContinue |
        Select-Object Name, SamAccountName, ObjectClass |
        Format-Table -AutoSize
}
```

Explanation of the code: the script loops over three well-known privileged groups and prints their members. `Get-ADGroupMember` reads group membership. Output is a table per group. Expected output is a short list of synthetic lab accounts. Errors occur if a group is absent or rights are insufficient. Limitations: nested groups require `-Recursive`. Code validation: `NOT_TESTED`.

### Example: Find Accounts with Interactive Logon on Many Hosts

```powershell
# Purpose: locate lab accounts that can log on interactively to many hosts.
# Prerequisites: RSAT; lab domain; read rights on computer objects.
# Dependencies: ActiveDirectory PowerShell module.
# Security: read-only audit.
Import-Module ActiveDirectory
Get-ADUser -Filter * -Properties MemberOf, LastLogonDate |
    Where-Object { $_.MemberOf -match "Admins" } |
    Select-Object SamAccountName, LastLogonDate |
    Sort-Object LastLogonDate |
    Format-Table -AutoSize
```

Explanation: the script finds users whose group membership includes an admin group and shows their last logon. Stale privileged accounts appear near the top. Expected output is a table of accounts and dates. Limitations: `LastLogonDate` is not fully replicated, so verify with the domain controller that holds the PDC emulator role. Code validation: `NOT_TESTED`.

### Example: Add a Lab Account to Protected Users

```powershell
# Purpose: add one synthetic admin to Protected Users in the lab.
# Prerequisites: RSAT; write rights in lab domain.
# Dependencies: ActiveDirectory PowerShell module.
# Security: changes lab state only; test compatibility first.
Import-Module ActiveDirectory
Add-ADGroupMember -Identity "Protected Users" -Members "lab_admin"
Get-ADGroupMember -Identity "Protected Users" |
    Select-Object SamAccountName |
    Format-Table -AutoSize
```

Explanation: `Add-ADGroupMember` adds the synthetic account to the group. The second command verifies membership. Expected output is a table that includes `lab_admin`. Errors occur if the group does not exist or rights are insufficient. Security consideration: test application compatibility before applying this to production accounts. Code validation: `NOT_TESTED`.

## Auditing and Detection

Enable audit policies for account management, logon, and directory service access. Forward events to a central store that administrators cannot edit from their daily accounts.

Watch for:

- Changes to privileged group membership, especially outside change windows.
- Privileged accounts signing in to workstations instead of administrative hosts.
- Local administrator logons across multiple hosts.
- Service accounts used interactively.
- Replication activity from non-domain controllers, as described in [[32-DCSync|DCSync]].
- Ticket spikes as described in [[30-Kerberoasting|Kerberoasting]].

PowerShell can read recent security events, as shown in [[28-Credential-Theft|Credential Theft]]. Correlate directory changes with logon events for stronger detection.

## Common Mistakes and Misconceptions

- Using a domain administrator account for daily email and browsing.
- Reusing one local administrator password across the fleet.
- Leaving service accounts in privileged groups after a project ends.
- Giving helpdesk staff Tier 0 rights because it is faster than granting scoped rights.
- Assuming Protected Users is compatible with every legacy application without testing.
- Ignoring stale privileged accounts in access reviews.

## Advanced Considerations

### Just-in-Time Membership

Instead of permanent membership in a privileged group, add the account only for an approved window and remove it automatically. This reduces the chance that a compromised account is privileged at the moment of use. See [[05-Just-in-Time-Access|Just-in-Time Access]] and [[40-Temporary-Privileged-Access|Temporary Privileged Access]].

### Break-Glass Accounts

Emergency accounts must exist, but they need extra controls: offline storage of credentials, sealed procedures, and alerts on any use. See [[03-Shared-and-Break-Glass-Accounts|Shared and Break-Glass Accounts]] and [[20-Emergency-Access|Emergency Access]].

### Hybrid Environments

Cloud privileged roles are a bridge back to the on-premises directory. A cloud global administrator may be able to reset on-premises credentials through synchronization. Treat cloud privileged roles as Tier 0 and protect them with the same care.

### Tiering Enforcement

Enforce tiering technically where possible. Restrict which hosts a Tier 0 account can log on to through user rights assignment and authentication policies. Technical enforcement beats policy alone because it stops accidental misuse.

## Relationship to Other Controls

This note implements the separation and least-privilege principles in [[22-Least-Privilege-for-Admin|Least Privilege for Admin]] and [[23-Privileged-Account-Separation|Privileged Account Separation]]. It defends against the attacks in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]], [[30-Kerberoasting|Kerberoasting]], and [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]]. Service account specifics are in [[27-Service-Account-Governance|Service Account Governance]] and [[42-Service-Account-Audit|Service Account Audit]]. Session controls are in [[24-Session-Isolation|Session Isolation]] and [[41-Administrative-Session-Logging|Administrative Session Logging]].

## Tiers in Practice

The tier model is simple to state but requires concrete decisions about every asset. Tier 0 includes domain controllers, the KRBTGT account, certificate authorities, identity management systems, and the groups that administer them. Domain Admins, Enterprise Admins, and equivalent cloud global administrators belong here. A compromise of any Tier 0 asset is a compromise of the identity infrastructure.

Tier 1 includes servers, applications, and the service accounts that run on them. A server local administrator belongs here. A service account with rights to several servers belongs here unless it also has directory-wide rights. Tier 2 includes user workstations, laptops, and helpdesk accounts that manage them.

The rule about credential direction is the operational heart of the model. A Tier 0 account must never authenticate to a Tier 1 or Tier 2 device. A Tier 1 account must never authenticate to a Tier 2 device. Higher tiers may manage lower tiers from a device at the same or higher tier. This prevents a compromised lower-tier device from capturing a higher-tier credential.

Apply the rule technically where possible. User rights assignment on servers can restrict which accounts may log on interactively or over the network. Authentication policies can restrict where a privileged account may sign in. Where technical enforcement is not possible, monitor with alerts and treat violations as incidents.

## Implementing LAPS in a Lab

Deploying Windows LAPS in a lab follows a clear sequence. First, update the schema if the domain uses the directory-based mode. Second, enable LAPS on the lab organizational unit. Third, configure a policy that sets the password age and complexity. Fourth, grant read access to the lab administrators who need the password. Fifth, allow the client to update its password. Sixth, verify that each host has a different password and that the password changes on schedule.

Review who can read the LAPS password attribute. This is a privileged read because the value grants local administrator access. Grant it to a dedicated group, not to all domain users. Audit every read. In a cloud-backed mode, review the equivalent role assignments.

The operational benefit is visible in a Pass-the-Hash exercise. With unique local passwords, a hash captured on one host does not authenticate to another. With a shared password, it works everywhere. Run both cases in the lab so the difference is concrete for administrators.

## Protected Users Compatibility

The Protected Users group applies protections that can break legacy applications. Members use stronger Kerberos encryption, do not cache credentials for offline logon, and have restrictions on NTLM use. Tickets have shorter lifetimes. These are good properties for privileged accounts, but an application that relies on cached credentials or NTLM may fail.

Test each privileged account in the lab before adding it to the group. Start with accounts that are used only for modern administrative tools. Verify that sign-in works, that scheduled tasks still run, and that required applications authenticate. Document exceptions with a reason and a review date.

Do not treat Protected Users as a complete defense. It reduces credential exposure but does not protect against a stolen session token or a compromised identity provider. Combine it with Credential Guard, separate accounts, and monitoring.

## Building a Privileged Access Workstation

A privileged access workstation is a dedicated device for administrative work. Start with a clean operating system image. Install only the tools needed for administration. Do not install email, general browsing, or productivity software. Restrict outbound network access to the management systems required for the role.

Use a separate account for the workstation. The account should be at the same tier as the systems it manages. A Tier 0 workstation uses a Tier 0 account and manages only Tier 0 systems. Keep the workstation physically or logically separate from the daily-use device.

Protect the workstation with strong authentication, full disk encryption, and endpoint detection. Keep it patched. Do not allow general web browsing from it. Where administrators need to consult documentation, provide a separate device for that purpose.

## Enforcing Tiering with User Rights

Policy alone is easy to violate. Enforce tiering with technical controls. On Tier 1 servers, configure user rights assignment so that Tier 2 accounts cannot log on. On Tier 0 systems, restrict interactive logon to a small set of dedicated accounts. Use firewall rules to limit management ports to approved administrative hosts.

Monitor violations. A Tier 0 account signing in to a workstation is a high-priority alert even if no malicious action follows. The sign-in itself is a policy breach because it exposes the credential. Investigate the source host for credential theft indicators from [[28-Credential-Theft|Credential Theft]].

## Access Review Cadence

Privileged rights should be reviewed often enough to catch drift. A practical cadence is monthly for Tier 0 membership, quarterly for Tier 1 rights, and semi-annually for Tier 2. Review after every major project, because projects often leave temporary rights behind.

Each review should produce evidence: the list of accounts, the decision for each, the approver, and the date. Remove accounts with no owner or no documented task. Convert permanent grants to temporary grants where possible, using [[05-Just-in-Time-Access|Just-in-Time Access]].

## Hybrid Considerations Expanded

Hybrid identity creates bridges between on-premises and cloud privilege. A cloud global administrator may be able to reset credentials that synchronize back to the directory. A cloud application may hold a credential that grants access to on-premises resources. Treat any role that can influence directory credentials as Tier 0.

Protect synchronization accounts as privileged identities. They often hold replication rights, which makes them targets for the technique in [[32-DCSync|DCSync]]. Restrict where they can run, store their credentials in a vault, and monitor their behavior. Review cloud role assignments with the same care as directory group membership.

## Operational Judgements

Several decisions in Windows privileged account management involve trade-offs rather than fixed answers.

How many domain administrators are enough? The right number is the smallest that still allows operations to continue during an incident. Too few creates pressure to share credentials. Too many creates exposure. A practical target is a small group of dedicated accounts plus a controlled break-glass path. Measure the number over time and remove accounts that are no longer used.

Should administrators have email on their privileged account? No. Email is a primary phishing channel. A privileged account used for email is one successful phish away from domain compromise. Use a separate account for daily work and keep the privileged account out of the inbox.

How strict should logon restrictions be? Strict enough that a Tier 0 credential cannot reach a workstation. Start with monitoring to discover where privileged accounts actually sign in, then apply restrictions to the unexpected paths. Applying restrictions without discovery can break legitimate administration.

When should an exception be allowed? When there is a documented task, a named owner, an expiry date, and a compensating control such as session recording. An exception without these elements is an unmanaged risk. Review exceptions more often than normal access.

What is the first thing to fix in an environment that has never done this work? Remove domain users from local administrator groups on workstations. This single change breaks the most common lateral movement path described in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. It is usually less disruptive than restructuring directory groups, and its security benefit is immediate.

How do you know the program is improving? Track the number of privileged accounts, the number of hosts with unique local administrator passwords, the number of Tier 0 logons from lower-tier devices, and the time to remove access after a role change. All four should trend in the right direction.


## Final Review Points

The tier model is a way of making a decision repeatable. Instead of asking whether a specific login is dangerous, ask which tier the account belongs to and which tier the device belongs to. If the account is higher than the device, the answer is no. This simple test catches many of the conditions that enable the attacks in this module.

Separate accounts are the next decision. A person may have a daily account and one or more administrative accounts, each scoped to a tier. The daily account carries email and browsing risk. The administrative accounts carry privilege but avoid those channels. This separation is what makes a phishing compromise of a daily account much less damaging.

The remaining controls protect the accounts that must exist. Unique local administrator passwords break lateral movement. Managed service accounts remove static service secrets. Protected Users and Credential Guard raise the cost of memory capture. Privileged access workstations reduce exposure to malware. Monitoring ties it together.

Measure progress with counts rather than feelings. Fewer standing privileged accounts, fewer local administrators across the fleet, fewer tier violations, and shorter time to remove access after a role change. All four should move in the right direction over a quarter.


One more operational hint for the lab: after you change group membership or a logon restriction, verify the result from a different host rather than from the same session. A session that was already authenticated may continue to work even though a new logon would be denied. Sign out and sign back in, or use a fresh synthetic account, to confirm that the policy change has the intended effect. This simple check prevents the common mistake of believing a restriction worked when only existing sessions were unaffected. Record the fresh-session result as your verification evidence, and repeat it after every privileged access change.

## Summary

Windows privileged account management relies on tiered administration, separate administrative accounts, unique local administrator passwords through LAPS, managed service accounts, the Protected Users group, and privileged access workstations. Reducing where privileged credentials can be used is as important as reducing how many exist. Audit group changes and logon locations, and forward logs to a central store.

## References

- [Microsoft: Securing privileged access](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Privileged Access Workstations](https://learn.microsoft.com/en-us/security/privileged-access-workstations/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts (T1078)](https://attack.mitre.org/techniques/T1078/) — The MITRE Corporation. Accessed 2026-11-27.
- [CISA: Secure by Design guidance](https://www.cisa.gov/securebydesign) — CISA. Accessed 2026-11-27.
