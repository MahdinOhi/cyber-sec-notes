---
title: SID and GUID
module: Identity and Access Management
category: Active Directory
difficulty: Intermediate
tags:
  - active-directory
  - sid
  - guid
  - identifiers
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Security identifiers
  - Microsoft Learn - MS-ADTS specification
  - Microsoft Learn - Object identifiers
---

# SID and GUID

> [!info]+ Key idea
>
> A security identifier (SID) is the value Windows uses in access control decisions. A globally unique identifier (GUID) is the immutable identifier of a directory object. One identifies a security principal to the operating system, and the other identifies an object to the directory.

## 1. Two identifiers, two purposes

Active Directory assigns several identifiers to an object. Two of them appear constantly in administration and security work. Confusing them leads to incorrect automation and broken references.

A SID identifies a security principal. A security principal is an entity that can be granted rights, such as a user, a group, or a computer. Windows builds access tokens with SIDs. Access control lists contain SIDs. When a service checks whether a user may read a file, it compares SIDs.

A GUID identifies a directory object. The GUID is a 128-bit value assigned when the object is created. It never changes. LDAP clients use the GUID to find an object even if the object has been renamed or moved.

> [!note]+ Simple rule
>
> Use a SID when you are discussing permissions. Use a GUID when you are discussing directory objects. A user object has both.

## 2. The structure of a SID

A SID is a variable-length value written in a standard string form. A typical example begins with `S-1-5-21`. The parts have meaning.

- The `S` marks the string as a SID.
- The `1` is the revision level.
- The `5` is the identifier authority. A value of 5 indicates the NT authority.
- The remaining integers are subauthorities. In a domain SID, the next three values identify the domain and the last value is a relative identifier.

A relative identifier (RID) is the final component. It identifies an account or group inside a domain. RIDs are allocated by the domain controller that holds the RID master role. See [[14-FSMO-Roles]].

A domain SID is shared by all accounts in a domain. The RID makes each account unique. A SID such as `S-1-5-21-1111111111-2222222222-3333333333-1001` identifies one account in one domain.

## 3. Well-known SIDs

Windows defines SIDs that have fixed meanings. These are called well-known SIDs. They do not depend on a particular domain.

Examples include the following.

- `S-1-1-0` means Everyone.
- `S-1-5-11` means Authenticated Users.
- `S-1-5-18` means Local System.
- `S-1-5-32-544` means the built-in Administrators group.

Well-known SIDs appear in default access control lists. Administrators use them when building groups and policies. An attacker who adds a well-known SID to a sensitive access control list can create a broad exposure. Monitoring changes to access control lists on high-value objects is therefore important.

> [!warning]+ Everyone is not anonymous
>
> The Everyone group includes authenticated users and, in some configurations, anonymous users. Its exact membership depends on security settings. Prefer Authenticated Users when a broad but authenticated group is intended.

## 4. The structure of a GUID

A GUID is a 128-bit value. It is usually written as eight hexadecimal digits, followed by three groups of four digits, then three groups of four digits, and finally twelve digits. An example is `1a2b3c4d-5e6f-7890-abcd-ef1234567890`.

The directory exposes the GUID through the `objectGUID` attribute. The attribute has a special syntax, so LDAP filters require a byte-string representation. Most applications read the GUID from a search result rather than constructing a filter on it.

The GUID is assigned at creation and never changes. This makes it the correct key for an application that needs a durable reference to an object. A distinguished name may change during a move. A UPN may change when a user is renamed. The GUID does not.

## 5. Reading SIDs and GUIDs

Purpose: read the SID and GUID of synthetic lab objects.

Prerequisites: the ActiveDirectory module and a lab domain.

```powershell
Import-Module ActiveDirectory

Get-ADUser -Identity alice -Properties objectGUID, SID, SIDHistory |
    Select-Object Name, SID, objectGUID, SIDHistory

Get-ADGroup -Identity "Lab Readers" -Properties objectGUID, SID |
    Select-Object Name, SID, objectGUID
```

Explanation: `SID` returns the string form of the security identifier. `objectGUID` returns the directory identifier. `SIDHistory` shows any old SIDs retained after a migration. Expected output format is a table with string values.

Error handling: a missing user produces an object-not-found error. Confirm the account name first.

Security considerations: SID values are not secrets, but they reveal account structure. Keep output inside the lab.

Limitations: the SID property is not available on every directory object type. Computer objects have SIDs; OUs do not. Testing: compare the values after renaming a user.

## 6. SID history

SID history is an attribute that holds SIDs from an account's previous domain. It supports migration. When an account moves from one domain to another, the new account receives a new SID. Resources that still grant rights to the old SID would stop working. SID history lets the new account retain those rights.

SID history is powerful and dangerous. An attacker who can write SID history to an account may grant it the rights of a highly privileged account from another domain. Monitoring changes to SID history is a high-value detection task.

> [!important]+ SID filtering
>
> Trusts can be configured with SID filtering, which prevents SIDs from outside the trusted domain from being accepted. This reduces the risk of SID history abuse across a trust. See [[11-Trust-Relationships]].

## 7. RID allocation

The RID master allocates blocks of relative identifiers to domain controllers. Each domain controller uses its block when creating new accounts. This design prevents two domain controllers from issuing the same RID.

If the RID master is unavailable, domain controllers can continue creating objects until their allocated block is exhausted. After that, object creation fails until the role is restored. This is one reason the RID master is important. See [[14-FSMO-Roles]].

## 8. Security analysis

### 8.1 Assets

SIDs on privileged accounts and groups are assets because they appear in access control lists. The RID master is an asset because it controls allocation. SID history values are assets because they can carry old rights.

### 8.2 Threats

- SID history injection to inherit privileged rights.
- SID spoofing in environments where external identities are trusted without filtering.
- GUID reuse or confusion in applications that store identifiers incorrectly.
- Enumeration of accounts through SID walking.

### 8.3 Mitigations

- Monitor changes to SID history on all accounts.
- Enable SID filtering on trusts where appropriate.
- Protect the RID master and monitor its health.
- Store GUIDs, not DNs, in application databases.
- Restrict rights to modify security-sensitive attributes.

Residual risk remains during migrations, when SID history is intentionally used. Review and remove old SIDs after migration completes.

## 9. Common mistakes

1. Using a GUID where an access control list expects a SID.
2. Assuming an OU has a SID. It does not have a security principal SID.
3. Forgetting to remove SID history after a migration.
4. Treating a SID as a secret. It is an identifier, not a credential.
5. Building LDAP filters with a GUID string in the usual text form.

## 10. Troubleshooting

If an account cannot access a resource after a migration, check SID history and trust filtering. If object creation fails across a domain, check the RID master. If an application loses an object after a rename, it probably stored a DN instead of a GUID.

## 11. Deep dive: how SIDs reach an access token

When a user signs in to a domain, the KDC constructs a ticket that includes a privilege attribute certificate. That certificate contains the user's SID and the SIDs of the groups to which the user belongs. When the user connects to a service, the service decodes the ticket and builds an access token. The token contains those SIDs.

The access token is the basis of every later access check. A file server compares the SIDs in the token with the SIDs in the file's security descriptor. If a matching allow entry exists and no deny entry blocks it, access is granted. The directory is consulted when the ticket is issued, not for every file operation. This design is efficient and it explains why group changes may not take effect until a new ticket is obtained. See [[30-PAC]].

Local SIDs work similarly. A local account on a standalone machine has a SID based on the machine identifier. Built-in groups have well-known SIDs that are identical on every Windows installation.

### 11.1 SID decoding

A SID string can be decoded to reveal its parts. PowerShell can convert a binary SID to string form and back. Security tools often display both forms. An analyst who can read a SID can tell whether it belongs to a domain, which domain it came from, and whether it is a well-known SID.

The domain portion of a SID is the same for all accounts in that domain. A RID of 500 traditionally identifies the built-in administrator account. A RID of 1000 and above is commonly assigned to created accounts, though this is a convention rather than a rule.

## 12. A worked lab scenario

A synthetic migration moves a user from domain `old.lab.example.com` to `lab.example.com`. The new account has a new SID. A file share still grants rights to the old SID.

The lab exercises are as follows.

1. Create the user in the new domain and note the new SID.
2. Add the old SID to the SID history attribute of the new account.
3. Confirm that the user can access the share that grants rights to the old SID.
4. Inspect the ticket and observe both SIDs.
5. Remove SID history from the account.
6. Confirm that access to the share is now denied.
7. Update the share permissions to use a group from the new domain.

This exercise shows both the value and the risk of SID history. It also shows why a migration plan must finish the permission update work.

## 13. Operational procedures

- Record the SIDs of privileged accounts in a secure inventory.
- Review SID history values after every migration.
- Check SID filtering settings on every trust.
- Monitor changes to security descriptors on high-value objects.
- Confirm RID master health during account creation incidents.
- Use GUIDs in application databases and document the choice.

Each procedure should produce a record. A record turns a one-time check into evidence that can be reviewed later.

## 14. Failure analysis

If a new user cannot access a resource, compare the SIDs in the token with the SIDs in the resource's access control list. A missing SID is the most common cause.

If many users cannot access a resource after a trust change, check SID filtering. A filtered SID will not be accepted even if it appears in the token.

If object creation fails across a domain, check the RID master and the allocated RID blocks. A domain controller that has exhausted its block cannot create security principals.

If an application cannot find an object after a rename, the application stored a DN or a UPN. Replace that with the GUID.

## 15. Comparison of identifiers

| Identifier | Scope | Changes on rename | Used in access control | Used by LDAP |
|---|---|---|---|---|
| SID | Security principal | No | Yes | No |
| objectGUID | Directory object | No | No | Yes |
| Distinguished name | Directory object | Yes | No | Yes |
| UPN | User account | Sometimes | No | Sometimes |

The table shows why both identifiers are needed. A SID is a security identity. A GUID is a directory identity.

## 16. Practice exercises

1. Read the SID and GUID of a synthetic user and explain every part of the SID.
2. Identify three well-known SIDs and find where they appear in default groups.
3. Add a synthetic SID to SID history and observe the effect on access.
4. Rename a user and confirm that the SID and GUID do not change.
5. Explain why an application should store a GUID rather than a distinguished name.

Use synthetic accounts in an isolated lab. Do not modify production access control lists.

## Deep dive: how security identifiers and globally unique identifiers is implemented

The directory service does not expose security identifiers and globally unique identifiers as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

A SID is generated from a domain identifier and a relative identifier allocated by the RID master. The objectGUID is generated by the directory when the object is created. Kerberos tickets carry SIDs inside the privilege attribute certificate so that a service can build an access token without querying the directory for every access check. LDAP clients use the objectGUID when they need a reference that survives a rename or move. These two identifiers therefore travel on different paths through the system and reappear at different layers.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of security identifiers and globally unique identifiers with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Create a synthetic user and record the SID and GUID. Rename the user and move it to another OU. Confirm that both identifiers are unchanged while the distinguished name changes. Then add a synthetic SID to SID history and observe how it appears in a ticket.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of security identifiers and globally unique identifiers benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

- Record the current state before making a change.
- Confirm that the change is authorised and scoped to the lab or approved production window.
- Identify the dependency chain. DNS, time, replication, and permissions usually come before application behaviour.
- Apply the change through a supported interface rather than by editing internal storage.
- Verify the result from at least two perspectives, typically a client and a server.
- Record the time, the account used, and the observed result.
- Check logs for errors generated by the change.
- Schedule a follow-up check after replication has settled.

A checklist that is never written down is a checklist that will be skipped. Keep it short enough to use.

## Failure analysis

Failures around security identifiers and globally unique identifiers rarely announce their cause directly. Work from the dependencies toward the symptom.

If an account loses access after a migration, check SID history and trust filtering. If object creation fails, check the RID master. If an application loses an object after a rename, it stored a DN. If a SID appears in a token unexpectedly, inspect group membership and SID history.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| security identifiers and globally unique identifiers | Security principal and directory object | Identify principals and objects | People use a GUID where an access control list expects a SID |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places security identifiers and globally unique identifiers beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain security identifiers and globally unique identifiers in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Decode a SID into its parts and explain which portion identifies the domain and which identifies the account.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. security identifiers and globally unique identifiers contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[30-PAC]] for how SIDs travel in tickets, [[14-FSMO-Roles]] for the RID master, and [[11-Trust-Relationships]] for SID filtering across trusts.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.



## Detailed command walkthrough

A walkthrough turns the abstract description into a repeatable procedure. The commands below are illustrative and use synthetic names. They are labelled as not tested because they were not executed for this note. Run them only in the lab.

```powershell
Import-Module ActiveDirectory
Get-ADRootDSE | Select-Object rootDomainNamingContext, configurationNamingContext
```

Read the naming contexts first. Every later command needs a correct base or target name. A wrong base does not always raise an error; it often returns an empty result, which is harder to notice.

```powershell
Get-ADDomain -Identity lab.example.com | Format-List DNSRoot, DomainSID
```

Record the domain SID and DNS root. These values appear in tickets, trust objects, and access control entries. Knowing them makes later output readable.

```powershell
Get-ADObject -LDAPFilter "(objectClass=*)" -SearchBase "OU=People,DC=lab,DC=example,DC=com" -ResultSetSize 20
```

A small result set confirms that the base and filter work before a larger query is attempted. Add attributes explicitly when needed. Requesting every attribute is wasteful and may reveal data that the task does not require.

The expected output of each command is a structured object or a short table. If the output is empty, check the base first, then the filter, then permissions. If the command raises an error, read the whole message. Directory errors usually identify the missing object or the denied right.

## Threat model summary

| Threat | Entry point | Impact | Control |
|---|---|---|---|
| Enumeration | Broad LDAP reads | Identity data exposed | Narrow bases and read restrictions |
| Tampering | Delegated write rights | Directory state changed | Least privilege and auditing |
| Spoofing | Unprotected bind | Wrong identity accepted | Signing and TLS |
| Denial of service | Expensive queries | Server resources exhausted | Limits and monitoring |
| Elevation of privilege | Misplaced trust | Rights cross a boundary | Filtering and review |

The table is a reminder that security is not one control. Each row needs an owner and a verification step. A control that is configured but never checked tends to drift.

## Decision checklist

Before a change affecting the topic of this note, answer these questions.

1. What is the exact scope of the change, and is that scope written down?
2. Which systems depend on the current state?
3. Is there a tested rollback path?
4. What observation will prove that the change succeeded?
5. Which log entries will record the change?
6. Who reviews the result after replication has settled?

If any answer is missing, the change is not ready. A decision checklist is not bureaucracy; it is the difference between a controlled change and an outage.

## 17. Summary

A SID identifies a security principal and appears in access tokens and access control lists. A GUID identifies a directory object and never changes. Domain SIDs contain a domain portion and a relative identifier allocated by the RID master. SID history supports migration but creates risk. Use SIDs for permissions and GUIDs for durable object references.

## References

- [Security identifiers](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-identifiers) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Object identifiers](https://learn.microsoft.com/en-us/windows/win32/ad/object-identifiers) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
