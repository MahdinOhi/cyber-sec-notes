---
title: Distinguished Names
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - ldap
  - dn
  - naming
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - MS-ADTS specification
  - Microsoft Learn - Searching in Active Directory Domain Services
  - Microsoft Learn - Active Directory schema
---

# Distinguished Names

> [!info]+ Key idea
>
> A distinguished name (DN) is the full path to an object in the directory tree. It is built from relative distinguished names that name each step from the object up to the domain root. DNs identify objects for LDAP operations, but GUIDs are the stable identifiers that applications should store.

## 1. What a distinguished name is

Every object in Active Directory has a position in a tree. A distinguished name describes that position exactly. It is a string made of comma-separated components. Each component is an attribute name and a value, such as `CN=Alice Example` or `OU=People` or `DC=com`.

A complete example is `CN=Alice Example,OU=People,DC=lab,DC=example,DC=com`. The string names an object and every container that leads to it. The order is significant. The leftmost component names the object itself. The rightmost component names the top of the tree.

Reading a DN from right to left is often easiest. Start with `DC=com`. Move to `DC=example`, then `DC=lab`. Those three components identify the domain. Then move to `OU=People`, a container inside the domain. Finally reach `CN=Alice Example`, the object itself. This direction mirrors the way DNS domains are named and the way the directory is structured.

A DN is not a path in a file system, although the analogy helps at first. A file path uses slashes and directories. A DN uses commas and directory objects. A file path has a single root. A forest has many domain roots, each with its own DN.

> [!note]+ Where DNs appear
>
> DNs appear in LDAP search bases, in PowerShell path parameters, in group membership values, in replication metadata, and in many event log entries. Learning to read them quickly is one of the most useful directory skills.

## 2. Relative distinguished names

A relative distinguished name (RDN) is one component of a DN. More precisely, it is the leftmost component when the object is considered inside its parent. The RDN must be unique among the siblings in the parent container. You cannot create two objects with the same RDN in the same OU.

The RDN for `CN=Alice Example,OU=People,DC=lab,DC=example,DC=com` is `CN=Alice Example`. The RDN of the parent is `OU=People`. An object's RDN may be changed through a rename operation. The object keeps its GUID and its SID when renamed.

Multi-valued RDNs exist but are uncommon in AD DS. A multi-valued RDN combines two attributes in one component, separated by a plus sign. Most administrative tools avoid them because they complicate scripting.

### 2.1 Common RDN attribute types

Several attribute types appear repeatedly in DNs.

- `CN` is the common name. It is used for users, groups, computers, and many other objects.
- `OU` is the organisational unit name. It is used for OU containers.
- `DC` is the domain component. It is used for domain naming contexts.
- `UID` is a user identifier. It appears in some directory systems and in AD LDS more often than in AD DS.
- `O` is an organisation name. It appears in X.500-style directories.

The choice of attribute in an RDN is part of the schema. Not every attribute may be used as a naming attribute. The schema defines which attributes can form an RDN for a given class.

## 3. Escaping special characters

A DN value may contain characters that also have meaning in DN syntax. Those characters must be escaped. The list includes a comma, a plus sign, a double quote, a backslash, a less-than sign, a greater-than sign, and a semicolon. A leading or trailing space and a leading number sign also need special handling.

The escape character is the backslash. A comma inside a value becomes `\,`. A literal backslash becomes `\\`. An escaping mistake produces a DN that points to a different object or to no object at all.

For example, a group named `Sales, Europe` has an RDN of `CN=Sales\, Europe`. A script that forgets the backslash will treat `Europe` as a separate component and fail.

> [!warning]+ Escape before building filters
>
> LDAP filters have their own escape rules, which are different from DN escape rules. A value used in a filter must be escaped for filter syntax. A value used in a DN must be escaped for DN syntax. Using one set of rules for both is a common bug.

## 4. Case sensitivity and normalisation

Directory names are generally case-insensitive for comparison. A DN written with different capitalisation refers to the same object. The directory may return a canonical form that differs from the form that was written. Applications must not compare DN strings as case-sensitive exact matches.

Normalisation also affects whitespace. Spaces around the equals sign and the comma are not part of the value. Extra spaces inside a value are significant. A value with two spaces is different from a value with one space.

Because DNs can be written in several equivalent forms, storing a DN as a permanent key is risky. If an object is renamed or moved, the DN changes. A system that stored the old DN now points to nothing. This is the strongest argument for storing the GUID.

## 5. Distinguished names and GUIDs

Every directory object has a GUID, which is a 128-bit value assigned at creation. The GUID never changes. The DN may change at any time. Applications that need a durable reference should store the GUID as a string and resolve the DN when needed.

PowerShell exposes the GUID through the `ObjectGUID` property. A filter on `objectGUID` requires a special byte-string representation in LDAP. Most applications resolve the GUID to a DN through a supported API rather than constructing a raw filter.

```mermaid
flowchart TD
  U["User object"] --> DN["DN CN=Alice Example,OU=People,DC=lab,DC=example,DC=com"]
  U --> G["ObjectGUID stable 128-bit value"]
  DN --> M["Move or rename changes the DN"]
  G --> S["GUID remains identical"]
  S --> R["Application resolves GUID to current DN"]
```

The diagram shows one object with two identifiers. The DN changes when the object moves. The GUID does not change. An application that stores the GUID can resolve the current DN later.

## 6. Canonical names and UPNs

A canonical name is a display form of the DN that reads from the domain root to the object. It uses slashes instead of commas. A canonical name such as `lab.example.com/People/Alice Example` is easier for humans to read. It is an operational attribute, which means the directory computes it.

A user principal name (UPN) is a different kind of name. It looks like an email address, such as `alice@lab.example.com`. A UPN is not a DN. It is a convenience for logon. The part after the at sign is a UPN suffix, which usually matches the domain DNS name but may be an alternate suffix. Kerberos principal names are related but not identical to UPNs. See [[28-Realm-and-Principal]].

## 7. Inspecting DNs with PowerShell

Purpose: read distinguished names and GUIDs for synthetic lab objects.

Prerequisites: a domain-joined machine and the ActiveDirectory module.

```powershell
Import-Module ActiveDirectory

Get-ADUser -Identity alice -Properties canonicalName, ObjectGUID, DistinguishedName |
    Select-Object Name, DistinguishedName, canonicalName, ObjectGUID

Get-ADOrganizationalUnit -Identity "OU=People,DC=lab,DC=example,DC=com" |
    Select-Object Name, DistinguishedName, ObjectGUID
```

Explanation: `Get-ADUser` reads a user object and requests three naming properties. `DistinguishedName` is the full path. `canonicalName` is the display form. `ObjectGUID` is the stable identifier. The OU command reads the parent container.

Expected output format: a property list with the exact strings from the lab directory. Copy the GUID string and compare it after a move operation to confirm that it does not change.

Error handling: a wrong base DN produces an object-not-found error. Verify the name with a search before using it in a path parameter.

Security considerations: this is a read operation with synthetic data. Do not export real identity data.

Limitations: the output shows the string form of the GUID. LDAP filters need a different representation. Testing: move the user to another OU and repeat the command.

## 8. A Python example with escaping

Purpose: build a safe LDAP filter from a synthetically supplied object name.

Prerequisites: Python 3.10 or later and the `ldap3` package.

Installation: `python -m pip install ldap3`.

```python
from ldap3 import Server, Connection, SUBTREE
from ldap3.utils.conv import escape_filter_chars

server = Server("dc01.lab.example.com")
conn = Connection(server, auto_bind=True)

raw_name = "Sales, Europe"
safe_name = escape_filter_chars(raw_name)

conn.search(
    search_base="OU=People,DC=lab,DC=example,DC=com",
    search_filter=f"(cn={safe_name})",
    search_scope=SUBTREE,
    attributes=["distinguishedName", "objectGUID"],
)
for entry in conn.entries:
    print(entry.distinguishedName, entry.objectGUID)
conn.unbind()
```

Explanation: `escape_filter_chars` converts special characters into filter escape sequences. The search then uses the safe value. Expected output format is a distinguished name and a GUID per matching entry.

Error handling: if the name contains a null byte or another unsupported character, the helper may raise an error. Validate input at the application boundary.

Security considerations: never build a filter by string concatenation with untrusted input. Filter injection is a real problem in directory-backed applications.

Limitations: this example escapes filter values, not DN values. Use a dedicated DN escaping helper when constructing DNs.

## 9. Security analysis

### 9.1 Assets

Naming information reveals the structure of an organisation. A DN can expose departments, locations, and service accounts. Group membership DNs reveal relationships between people and systems.

### 9.2 Threats

- DN injection through an application that builds LDAP filters from user input.
- Enumeration of the directory tree through unrestricted search bases.
- Misbinding to the wrong object because two DNs differ only in escaped characters.
- Broken authorisation when an application stores a DN that later changes.

### 9.3 Mitigations

- Escape every untrusted value before placing it in a filter or DN.
- Store GUIDs as durable references.
- Restrict search bases to the smallest useful container.
- Validate DNs against the directory rather than accepting them blindly.
- Enforce LDAP signing and channel binding. See [[23-LDAP-Signing-and-Channel-Binding]].

Residual risk remains when an application exposes a general search interface. Monitor query patterns where possible.

## 10. Common mistakes

1. Writing a DN from left to right as if it were a file path.
2. Forgetting to escape a comma in a value.
3. Using a DN as a permanent foreign key in an application database.
4. Confusing a UPN with a DN.
5. Assuming that case differences create different objects.
6. Using filter escaping rules inside a DN.

## 11. Troubleshooting

If a bind fails with an invalid DN syntax error, inspect escaping first. If a search returns no results, confirm the base DN with a `base` scope search. If an object appears to be in two places, check whether the application is following a referral.

If a rename breaks an application, the application probably stored the old DN. Replace that storage with the GUID. If a group membership value contains a DN that no longer resolves, the referenced object was deleted or moved.

## 12. Advanced considerations

Referrals use DNs to tell a client where to continue a search. A referral string is usually an LDAP URL that contains a base DN. Clients that do not follow referrals may report incomplete results. See [[20-LDAP-Search-Operations]].

Application partitions may have naming contexts that are not domain DNS names. Their DNs still follow the same component rules. The configuration naming context begins with `CN=Configuration,CN=Sites` and the domain components. The schema naming context begins with `CN=Schema,CN=Configuration`. See [[15-Naming-Contexts]].

## 13. Deep dive: how the directory stores names

A DN is not stored as one string in the database. The directory stores the RDN of each object and a link to its parent. The full DN is constructed when a client requests it. This design has several consequences that explain observed behaviour.

First, moving an object is cheap. The directory changes one parent link rather than rewriting a long string on the object and all its descendants. Children follow the parent automatically because their chain changes with it.

Second, renaming an object changes only its RDN. The GUID and SID remain the same. Access control entries that reference the SID continue to work. Applications that reference the DN do not.

Third, the directory enforces uniqueness only among siblings. Two objects in different OUs may have the same common name. A filter that searches by common name alone may return several entries. A DN or a GUID is needed to identify one object exactly.

Fourth, name resolution can involve referrals. When a client asks for a DN in another domain, the local server may return a referral rather than the object. The client must follow the referral to the domain that owns the object.

### 13.1 Canonical form and display form

The directory may return a DN in a canonical form. Attribute names are written in a standard case. Multi-valued RDNs are ordered. Escape sequences are normalised. A client that compares a returned DN with the string it wrote may see differences that are not meaningful.

The canonical name attribute solves the human-readable problem. It presents the chain from the domain root to the object with slashes. It is useful in reports and logs. It is computed for the object and returned only when requested.

## 14. A worked lab scenario

A synthetic lab has an OU named `Sales, Europe` under the domain `lab.example.com`. A group named `App Readers` lives in that OU. A user named `alice` is a member.

The lab exercises are as follows.

1. Create the OU with the escaped comma in its name. Confirm the exact distinguished name with PowerShell.
2. Create the group and the user inside that OU.
3. Build an LDAP filter with a properly escaped common name and find the group.
4. Read the `member` attribute of the group and observe that it contains a DN.
5. Move the user to a different OU. Observe that the group membership value changes to the new DN.
6. Read the user's GUID before and after the move. Confirm that it is unchanged.
7. Rebuild an application reference that used the old DN so that it uses the GUID.

This scenario shows why DN handling is a programming problem as well as a directory problem. A correct filter is not enough if the application stores the result as a permanent key.

## 15. Operational procedures

- When writing a script that accepts object names, escape every value before use.
- When storing a reference to an object, store the GUID.
- When displaying a reference to a human, show the canonical name.
- When debugging a failed lookup, start with a `base` scope search on the exact DN.
- When a move occurs, identify all applications that cache DNs and update them.

Document the naming convention for the lab. A convention that forbids commas and other special characters in object names reduces escaping bugs. Production environments cannot always enforce this, so applications still need correct escaping.

## 16. Failure analysis

A wrong escape sequence usually produces a invalid DN syntax error rather than an empty result. Check the value for commas, plus signs, and backslashes.

A base DN that does not exist produces a no-such-object result. A base DN that exists but has the wrong scope produces an empty result. These are different problems and need different fixes.

A search that uses a common name filter may return several objects. Narrow the search base to the correct OU or add a second condition.

An application that loses track of an object after a rename is storing the DN. Replace that storage with the GUID. An application that cannot resolve a GUID is probably constructing the filter incorrectly. Use a supported API to resolve the identifier.

## 17. Comparison of identifier forms

| Form | Example | Stable across moves | Human readable | Typical use |
|---|---|---|---|---|
| Distinguished name | `CN=Alice,OU=People,DC=lab,DC=example,DC=com` | No | Moderately | LDAP bases, membership values |
| Object GUID | `1a2b3c4d-5e6f-7890-abcd-ef1234567890` | Yes | No | Durable application references |
| SID | `S-1-5-21-...-1001` | Yes | No | Access control decisions |
| UPN | `alice@lab.example.com` | Usually | Yes | Interactive logon |
| Canonical name | `lab.example.com/People/Alice` | No | Yes | Reports and logs |

The table shows that no single identifier serves every purpose. Applications choose based on whether stability or readability matters most.

## 18. Practice exercises

1. Write the DN for a user in a nested OU structure and identify each RDN.
2. Escape a common name that contains a comma and a plus sign.
3. Use a `base` scope search to verify that a DN exists.
4. Move a synthetic user and compare the DN and GUID before and after.
5. Build a filter from an untrusted string and confirm that escaping prevents injection.

Use synthetic names only. Do not connect the lab to production.

## Deep dive: how distinguished names is implemented

The directory service does not expose distinguished names as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

A distinguished name is assembled from the relative distinguished name of the object and the relative distinguished names of every ancestor. The directory stores the relative name and a parent link rather than a full string, so a full DN is constructed when a client asks for it. This is why a move is a cheap operation and why every descendant follows automatically. Escaping is applied at each component when the string is built. Filter escaping is a separate mechanism applied at search time. Applications that confuse the two produce queries that either fail or return the wrong object.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of distinguished names with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Create an OU whose name contains a comma. Build a filter that matches an object inside it, then move that object to another OU and compare the old and new distinguished names with the unchanged object GUID.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of distinguished names benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around distinguished names rarely announce their cause directly. Work from the dependencies toward the symptom.

If a bind reports invalid DN syntax, inspect escaping first. If a search returns nothing, verify the base with a base scope query. If a common name filter returns several objects, narrow the base. If an application loses an object after a rename, it stored the DN instead of the GUID.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| distinguished names | Directory tree | Identify and locate objects | People confuse a DN with a UPN or a file path |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places distinguished names beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain distinguished names in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

Write a DN for an object in a nested OU and mark each relative distinguished name. Then escape a value containing a plus sign.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. distinguished names contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[08-SID-and-GUID]] for stable identifiers, [[18-LDAP-Directory-Structure]] for the tree that DNs describe, and [[20-LDAP-Search-Operations]] for the use of DNs as search bases.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.


## 19. Summary

A distinguished name is the full path to a directory object, built from relative distinguished names. Components use attribute types such as CN, OU, and DC. Special characters require escaping. DNs are case-insensitive for comparison and may change when an object moves. GUIDs are the stable identifiers that applications should store. UPNs and canonical names are alternative forms for different purposes.

## References

- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Searching in Active Directory Domain Services](https://learn.microsoft.com/en-us/windows/win32/ad/searching-in-active-directory-domain-services) — Microsoft. Accessed 2026-11-27.
- [Search Filter Syntax](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [All Attributes](https://learn.microsoft.com/en-us/windows/win32/adschema/attributes-all) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Object identifiers](https://learn.microsoft.com/en-us/windows/win32/ad/object-identifiers) — Microsoft. Accessed 2026-11-27.
