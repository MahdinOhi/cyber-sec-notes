---
title: Organizational Units
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - organizational-unit
  - delegation
  - group-policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - Group Policy overview
  - Microsoft Learn - MS-ADTS specification
---

# Organizational Units

> [!info]+ Key idea
>
> An organisational unit (OU) is a container inside a domain that holds users, groups, computers, and other OUs. OUs let administrators delegate limited authority and link Group Policy objects to a specific part of the directory.

## 1. What an organisational unit is

An organisational unit is a directory object of class `organizationalUnit`. It is a container, which means it can hold other objects. It lives inside a domain and forms part of the distinguished name of every object it contains. A user in an OU named People in the domain `lab.example.com` has a distinguished name such as `CN=Alice Example,OU=People,DC=lab,DC=example,DC=com`.

The OU is the smallest unit to which an administrator can delegate authority in a clean way. Delegation means granting a person or group the right to perform specific actions on a specific set of objects. A help desk team might be allowed to reset passwords for users in one OU but not in another. A regional team might be allowed to create computer objects in its own OU but not in the rest of the domain.

The OU is also a link point for Group Policy. A Group Policy object (GPO) can be linked to a site, a domain, or an OU. When a GPO is linked to an OU, it applies to users and computers in that OU and its child OUs unless inheritance is blocked. This makes the OU the main tool for delivering different settings to different groups of machines.

> [!note]+ OU compared with a group
>
> An OU is a container and a policy boundary. A group is a security principal that appears in access control lists. OUs organise objects for administration. Groups grant rights and permissions. A user belongs to groups and sits inside an OU. The two concepts solve different problems.

## 2. Why OUs matter in security

OUs support the principle of least privilege. Least privilege means giving an account only the rights it needs to do its work. Without OUs, an administrator who must reset passwords may need domain-wide rights. With OUs, that administrator can receive rights scoped to one container. A mistake or a compromise then has a limited blast radius.

OUs also support separation of duties. Separation of duties means splitting a sensitive task so that no single person can complete it alone. One team may create accounts while another approves group membership. OU-level delegation makes this split practical.

Finally, OUs make auditing clearer. When a change occurs, the location of the object tells an investigator which team owns it. A consistent OU structure turns the directory into a map of administrative responsibility.

## 3. Default containers and why they are different

A new domain contains several default containers. The Users container and the Computers container are the most visible. These are containers of class `container`, not organisational units. That distinction matters for two reasons.

1. Group Policy objects cannot be linked directly to a default container. To apply policy, objects must be moved into an OU.
2. Delegation settings on default containers are less flexible than on OUs.

A common best practice is to leave the default containers mostly empty and create a clear OU structure for real objects. The Builtin container holds built-in groups and should not be reorganised.

## 4. Designing an OU structure

A good OU structure follows the way the organisation is administered, not the way the org chart is drawn on paper. A structure that matches administrative ownership stays stable when departments change. A structure that mirrors every department tends to churn.

Three common patterns appear in real environments.

1. Function-based design. OUs are named for functions such as People, Servers, Workstations, and Service Accounts. This is simple and works well for small organisations and labs.
2. Location-based design. OUs are named for sites or regions. This works when regional teams have independent administration and when policy differs by location.
3. Hybrid design. Top-level OUs are function-based and child OUs are location-based, or the reverse. This works in larger environments but needs clear documentation.

A design should be shallow. Deep nesting makes policy inheritance hard to predict and slows troubleshooting. Three levels are usually enough. A level might be a top-level function, a child for a region, and a child for a specific server class.

> [!warning]+ Avoid OU anarchy
>
> Creating an OU for every project leads to a forest of containers that nobody understands. Each OU adds delegation and policy complexity. Create an OU only when a distinct administrative or policy need exists.

```mermaid
flowchart TD
  D["Domain lab.example.com"] --> P["OU People"]
  D --> S["OU Servers"]
  D --> W["OU Workstations"]
  P --> HR["OU HR"]
  P --> ENG["OU Engineering"]
  S --> DC["OU Domain Controllers"]
  S --> APP["OU Application Servers"]
  W --> L1["OU Site One"]
  W --> L2["OU Site Two"]
```

The diagram shows a shallow function-based design. The domain holds three top-level OUs. People holds two child OUs. Servers separates domain controllers from application servers. Workstations is divided by site. Each OU is a possible delegation and policy point.

## 5. Delegation in practice

The Delegation of Control Wizard is the graphical tool for granting OU-level rights. It guides an administrator through selecting an OU, selecting users or groups, and choosing a task such as reset passwords or create and delete user objects. Under the surface, the wizard writes access control entries to the OU security descriptor. Those entries are inherited by child objects.

PowerShell can achieve the same result, but it requires care. The `dsacls` command is often clearer for delegation work because it operates directly on security descriptors. The following example grants a synthetic help desk group the right to reset passwords for users in one OU.

Purpose: delegate password resets in the People OU of the synthetic lab domain.

Prerequisites: a promoted lab domain controller, domain administrator rights, and a synthetic group named `Lab Help Desk`.

Installation: `dsacls` is included with Windows Server administrative tools.

```powershell
$Ou = "OU=People,DC=lab,DC=example,DC=com"
$Group = "LAB\Lab Help Desk"

dsacls $Ou /G "${Group}:RPWP;" "userAccountControl"
dsacls $Ou /G "${Group}:CA;" "user"
```

Explanation: the first command grants read and write property rights on the `userAccountControl` attribute. The second grants create rights for user objects. Real password reset delegation usually targets the `unicodePwd` attribute through the Reset Password control right. Use the Delegation of Control Wizard to confirm the exact rights needed in the target environment, because the correct entries depend on the task.

Expected output format: `dsacls` prints the modified access control list. Verify with `dsacls $Ou` and read the entries for the group.

Error handling: a syntax error in the trustee name is common. Use the `DOMAIN\Group` form. Check that the group exists before running the command.

Security considerations: delegate only the minimum task. Never grant full control on an OU to a broad group. Test with a synthetic user in the lab.

Limitations: delegated rights can be overridden by explicit denials elsewhere. Use effective permission tools to confirm. Testing: sign in as a member of the help desk group and attempt a password reset on a synthetic account.

## 6. Creating and moving OUs with PowerShell

Purpose: build a small OU structure and move a synthetic computer object into it.

Prerequisites: the ActiveDirectory module and domain administrator rights in the lab.

```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "Servers" -Path "DC=lab,DC=example,DC=com" `
    -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "Application Servers" `
    -Path "OU=Servers,DC=lab,DC=example,DC=com"

$Computer = Get-ADComputer -Identity "srv01"
Move-ADObject -Identity $Computer.DistinguishedName `
    -TargetPath "OU=Application Servers,OU=Servers,DC=lab,DC=example,DC=com"

Get-ADOrganizationalUnit -Filter * -SearchBase "DC=lab,DC=example,DC=com" |
    Select-Object Name, DistinguishedName
```

Explanation: `New-ADOrganizationalUnit` creates containers. `-ProtectedFromAccidentalDeletion` writes a security setting that prevents a simple delete. `Move-ADObject` changes the distinguished name of the computer and therefore its parent. The final command lists the OUs.

Expected output format: no output from the creation and move commands, then a table of OU names and distinguished names.

Error handling: moving an object fails if the target path does not exist or if the caller lacks rights on both source and target. A protected OU must be unprotected before deletion.

Security considerations: protection from accidental deletion is a low-cost safeguard. Keep it enabled unless automation requires removal.

Limitations: moving a computer does not immediately change which GPOs apply. The computer reads policy at its next refresh. Testing: run `gpupdate /force` on the lab machine and check applied policy.

## 7. Group Policy linkage and inheritance

A GPO is a set of configuration settings stored in the directory and in the SYSVOL folder. Linking a GPO to an OU makes those settings apply to objects in that OU. The order of application is site, then domain, then OU from the highest parent to the lowest child. Later settings usually win when two GPOs configure the same setting.

Three controls modify inheritance.

1. Block inheritance. An OU can block GPOs from parent containers. The block applies to the OU and its children.
2. Enforced. A GPO link can be marked enforced, which makes it apply even through a block. Enforced links also change precedence.
3. Security filtering. A GPO can apply only to specified groups, using the `Apply group policy` right.

> [!important]+ Order matters
>
> A setting that appears correct in a GPO may be overridden by a later GPO. Use the Group Policy Results wizard or `gpresult /h` on a lab client to see the settings that actually applied. See [[16-SYSVOL-and-Group-Policy]].

Loopback processing changes how user settings are applied on a computer. It is useful for shared laboratory machines and kiosk systems. It is described in [[42-Loopback-Processing-and-Precedence]].

## 8. A Python inventory of OU structure

Purpose: list OUs and their parents from a lab domain using LDAP.

Prerequisites: Python 3.10 or later, `ldap3`, and a lab domain controller that permits reads.

Installation: `python -m pip install ldap3`.

```python
from ldap3 import Server, Connection, SUBTREE

server = Server("dc01.lab.example.com")
conn = Connection(server, auto_bind=True)
conn.search(
    search_base="DC=lab,DC=example,DC=com",
    search_filter="(objectClass=organizationalUnit)",
    search_scope=SUBTREE,
    attributes=["name", "distinguishedName"],
)
for entry in conn.entries:
    print(entry.distinguishedName)
conn.unbind()
```

Explanation: the filter selects only OU objects. The subtree scope walks the whole domain. Each result prints its distinguished name, which reveals the hierarchy. Expected output format is one distinguished name per line.

Error handling: a bind error means the server refuses anonymous access. Configure a read-only service account and store its credential in an environment variable. Never place a password in the source file.

Security considerations: an OU inventory reveals administrative structure. Keep the output inside the lab and do not publish it.

Limitations: the LDAP view does not show delegation rights. Use a security descriptor tool for that. Testing: compare the list with the PowerShell output.

## 9. Security analysis

### 9.1 Assets

The OU tree itself is an asset because it encodes administrative ownership. The security descriptors attached to OUs are assets because they define delegated rights. GPO links are assets because they control configuration applied to many machines.

### 9.2 Threats

- Over-delegation. A broad group receives rights on a container that includes privileged accounts.
- Privileged accounts in the wrong OU. A domain administrator account that sits in a workstation OU may inherit the wrong policy.
- Accidental deletion. An OU with many objects can be removed by mistake.
- Policy conflict. Conflicting GPOs produce unpredictable settings and security gaps.
- Nested group surprises. Delegation granted through a nested group may reach more users than intended.

### 9.3 Mitigations

- Use dedicated administrative OUs for privileged accounts and apply stricter policy there.
- Protect OUs from accidental deletion.
- Review delegated rights on a schedule with a security descriptor report.
- Document every GPO link and its purpose.
- Test policy changes in a lab OU before linking them to production containers.

Residual risk remains because delegation is inherently a grant of power. Monitoring changes to OU security descriptors is the main detection control.

## 10. Common mistakes

1. Putting users in the default Users container and then wondering why GPOs do not apply.
2. Granting delegation at the domain root when one OU would be enough.
3. Creating deep OU trees that nobody can document.
4. Blocking inheritance without checking which enforced GPOs still apply.
5. Forgetting that moving an object changes its policy scope.
6. Using an OU as if it were a group in an access control list.

## 11. Troubleshooting OU and policy issues

When a setting does not appear on a client, start with the object's location. Confirm the distinguished name of the user or computer. Confirm the OU path. Confirm that a GPO is linked to that OU or an ancestor.

Next, run `gpresult /h report.html` on the client and read the applied GPO list. Check whether a GPO was denied by security filtering or by a WMI filter. Check whether a later GPO overrides the setting.

When a delegated administrator cannot perform a task, check the effective permissions on the object. Use the Advanced Security Settings dialog or a security descriptor command. Remember that explicit deny entries override allow entries.

When an OU cannot be deleted, check the protection flag. Unprotect it with the graphical console or with PowerShell, then delete it only after confirming that the move target is correct.

## 12. Advanced considerations

Large environments often use a delegation model with tiers. Tier zero OUs hold domain controllers and privileged accounts. Tier one OUs hold server objects. Tier two OUs hold workstation and user objects. Administrative accounts are placed in the tier they manage. This prevents a compromised workstation administrator from reaching domain controller credentials.

Some organisations use an OU for service accounts and apply a distinct password rotation policy there. Others use a separate managed service account type that does not require manual rotation.

OU design also interacts with replication. Because OUs live in the domain naming context, a new OU replicates to every domain controller in the domain. A large number of object moves generates replication traffic. Plan bulk moves for maintenance windows in production.

## 13. Deep dive: how OU delegation is stored

Delegation is not a special database field. It is an access control list attached to the OU object. Understanding this fact removes much of the mystery.

A security descriptor contains two access control lists. The discretionary access control list (DACL) lists trustees and their allowed or denied rights. The system access control list (SACL) defines which actions generate audit events. A trustee is a user, group, or special identity such as Authenticated Users.

When the Delegation of Control Wizard grants a right, it adds an access control entry to the OU's DACL. By default that entry is inheritable. Inheritance means child objects receive the entry when they are created. A user object created later in the OU inherits the right automatically.

Rights come in two forms. Object rights allow actions on the container itself, such as creating a child. Property rights allow reading or writing a specific attribute, such as a telephone number or a password-related attribute. Extended rights allow high-level operations such as Reset Password or Change Schema Master. The wizard maps a friendly task name to the correct combination of rights.

Inheritance can be blocked on individual objects, and explicit deny entries override allow entries. This is why delegation sometimes behaves in surprising ways. An effective permission report is the reliable way to answer the question of who can do what.

> [!note]+ Delegation and group nesting
>
> If a delegated group contains nested groups, the effective set of users may be larger than the administrator expects. Review nested membership before granting rights on an OU that contains privileged accounts.

### 13.1 Protected from accidental deletion

The protection flag on an OU is implemented with two deny access control entries. One denies delete on the OU itself and one denies delete on the parent. This is why removing the flag is required before deletion. The mechanism is simple but effective against accidental clicks.

## 14. A worked lab scenario

Consider a synthetic lab with three top-level OUs: People, Servers, and Workstations. The organisation has a help desk that may reset passwords for ordinary users, a server team that may create computer objects in Servers, and a security team that manages all GPO links.

The design steps are as follows.

1. Create the three top-level OUs and enable deletion protection.
2. Create synthetic groups named `Lab Help Desk`, `Lab Server Team`, and `Lab Security Team`.
3. Delegate password reset on the People OU to the help desk group.
4. Delegate create and delete computer objects on the Servers OU to the server team.
5. Grant the security team rights to link GPOs, but not to modify GPO content.
6. Place a synthetic user named `alice` in People and a synthetic computer named `srv01` in Servers.
7. Verify each delegation by signing in with a member of the relevant group and performing the task.

This scenario teaches an important lesson. Delegation is tested from the perspective of the delegated user, not from the perspective of the administrator who granted it. A right that looks correct in the console may be ineffective because of a deny entry, a missing extended right, or a group membership that has not replicated.

## 15. Operational procedures

Several recurring tasks appear in OU administration.

- Creating an OU. Use `New-ADOrganizationalUnit` with protection enabled and a clear naming convention.
- Moving an object. Use `Move-ADObject` and record the old and new distinguished names.
- Reviewing delegation. Export security descriptors and compare them with the documented model.
- Auditing changes. Enable auditing on OU security descriptors and collect Directory Service events.
- Retiring an OU. Move all objects first, verify that no GPO links remain, unprotect the OU, and delete it.

Each task should be scripted when repeated. Scripts are reviewable and produce consistent results. Interactive console work is useful for learning but difficult to audit at scale.

## 16. Failure analysis

A delegated administrator who cannot reset a password may be missing the extended right, the target user may sit outside the delegated OU, or the group membership may not have replicated to the domain controller that handled the request. Check each possibility in order.

A GPO that does not apply may be linked to the wrong OU, filtered by security, blocked by inheritance, or overridden by a later link. The applied GPO list on the client is the authoritative source.

An OU that appears empty in the console may have child objects hidden by a filter. Check the View menu and confirm that the correct domain and console are in use.

A move that fails may be blocked by protection on the source object, by insufficient rights on the target container, or by a naming conflict. Read the full error message rather than relying on the dialog title.

## 17. Comparing OUs with other boundaries

| Boundary | Controls administration | Controls policy | Appears in access control lists | Security boundary |
|---|---|---|---|---|
| Organisational unit | Yes, through delegation | Yes, through GPO links | No | No |
| Group | No | Through security filtering | Yes | No |
| Domain | Yes | Yes | Indirectly | No |
| Site | No | Yes | No | No |
| Forest | Yes, forest-wide | Through configuration | Indirectly | Yes |

The table shows why OUs and groups must be used together. An OU scopes administration and policy. A group carries permissions. A site influences policy and logon behaviour. Only the forest is a security boundary.

## 18. Practice exercises

1. Build a three-level OU tree in the lab and document the purpose of each container.
2. Delegate password reset to a synthetic group and verify it from a delegated account.
3. Link a harmless GPO to a child OU, block inheritance at that OU, and observe the applied settings with `gpresult`.
4. Move a computer between OUs and confirm that the applied GPO set changes after a policy refresh.
5. Export the security descriptor of an OU and identify the inherited access control entries.

Each exercise uses synthetic objects only. Do not connect the lab to a production network.

## 19. Summary

An organisational unit is a container inside a domain. It provides a scope for delegation and a link point for Group Policy. OUs differ from groups, which are security principals. A good design is shallow and follows administrative ownership. Default containers are not OUs and cannot hold GPO links. PowerShell and LDAP make OU inventory and changes repeatable. Security depends on least-privilege delegation, protected containers, and well-understood policy order.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Searching in Active Directory Domain Services](https://learn.microsoft.com/en-us/windows/win32/ad/searching-in-active-directory-domain-services) — Microsoft. Accessed 2026-11-27.
- [All Attributes](https://learn.microsoft.com/en-us/windows/win32/adschema/attributes-all) — Microsoft. Accessed 2026-11-27.
