---
title: Directory Services Fundamentals
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - directory-services
  - ldap
  - identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - Searching in Active Directory Domain Services
  - Microsoft Learn - Active Directory schema
---

# Directory Services Fundamentals

> [!info]+ Key idea
>
> A directory service is a specialised database that stores information about network objects and makes that information easy to find. Active Directory Domain Services (AD DS) is a distributed directory service that stores identities, resources, and policy in one hierarchical store that many domain controllers share.

## 1. What a directory is

A directory is an organised list of information about objects. A telephone book is a simple directory. It lists people and their numbers. A directory service is software that stores such information in a structured form and provides methods to read, search, and change it.

In a network, the objects are users, computers, groups, printers, shared folders, applications, and policy settings. Each object has attributes. A user object has attributes such as a display name, an account name, a membership list, and a last logon time. A computer object has attributes such as a host name and an operating system version.

A directory differs from a general relational database in four important ways.

1. A directory is optimised for reading and searching. Most directory traffic consists of lookups, not transactions.
2. A directory uses a hierarchical namespace. Objects sit in a tree. The path to an object carries meaning.
3. A directory has a schema. The schema defines which object classes and attributes may exist.
4. A directory is distributed. Copies of the data live on several servers, and those servers keep the copies in sync.

> [!note]+ Terminology
>
> An object class is a named template that defines which attributes an object may hold. An attribute is a single named piece of data, such as `displayName`. A schema is the full collection of object classes and attribute definitions. A namespace is the set of names that the directory can resolve.

### 1.1 A short history

Directory services grew out of the X.500 standard from the International Telecommunication Union. X.500 defined a global, hierarchical directory with a rich naming model. The protocol used to query X.500 directories was the Directory Access Protocol (DAP). DAP was heavy and difficult to implement on personal computers.

The Lightweight Directory Access Protocol (LDAP) was created as a simpler alternative. LDAP kept the hierarchical model but ran over TCP/IP with a compact text-and-binary encoding. LDAP became the dominant way to query directories. AD DS exposes an LDAP interface. Many tools that read AD DS speak LDAP.

Microsoft introduced AD DS with Windows 2000 Server. It replaced the earlier Windows NT domain model. The new model brought LDAP, Kerberos, hierarchical domains, and a flexible schema. Later versions added forests, trusts, sites, the global catalog, and many schema extensions.

## 2. Why organisations use a directory service

An organisation needs one authoritative place that answers three questions.

1. Who exists? This includes people, service accounts, and machines.
2. What do they belong to? This includes groups and organisational units.
3. What may they access? This includes permissions stored in access control lists.

Without a directory, every application keeps its own user list. Passwords must be changed in many places. Deleting a departed employee becomes a manual task across dozens of systems. Audits become slow and unreliable.

A directory service centralises these facts. One account can sign in to many systems. One group change can grant or remove access across many resources. One disable action can stop access everywhere. This is the foundation of single sign-on (SSO), which means one authentication event grants access to several systems.

> [!important]+ Security value
>
> Centralisation helps security only when the central store is well protected. A compromised directory can give an attacker access to every system that trusts it. Directory security is therefore a core security discipline, not merely an IT convenience.

## 3. The AD DS logical model

AD DS organises data in layers. Understanding the layers prevents confusion later.

- Objects are the individual records. A user, a group, and a printer are objects.
- Organisational units (OUs) are containers that hold objects. OUs let administrators delegate authority and apply policy.
- Domains are security and replication boundaries. A domain shares a common database and a common Kerberos realm.
- Trees are one or more domains that share a contiguous DNS name.
- Forests are one or more trees that share a schema, a configuration partition, and a global catalog. A forest is the top security boundary.

These layers connect naturally. A user object lives in an OU. The OU lives in a domain. The domain belongs to a tree. The tree belongs to a forest.

```mermaid
flowchart TD
  F["Forest lab.example.com"] --> T1["Tree lab.example.com"]
  F --> T2["Tree widgets.example.net"]
  T1 --> D1["Domain lab.example.com"]
  T1 --> D2["Domain emea.lab.example.com"]
  D1 --> OU1["OU People"]
  D1 --> OU2["OU Servers"]
  OU1 --> U1["User alice"]
  OU2 --> C1["Computer srv01"]
```

The diagram shows a forest that contains two trees. The first tree holds two domains whose DNS names are contiguous. The `lab.example.com` domain holds two organisational units. One holds a user object. The other holds a computer object. The forest is the widest boundary. Objects inside a domain are managed together.

## 4. The physical model

The logical model describes how data is organised. The physical model describes where the data runs.

A domain controller (DC) is a server that holds a writable copy of the domain database. The database file is usually called `ntds.dit`. Every domain has at least one domain controller. Most production domains have two or more for resilience.

A domain controller runs several services.

1. The AD DS service answers LDAP queries and applies changes.
2. The Kerberos Key Distribution Center (KDC) issues tickets.
3. The replication service copies changes to other domain controllers.
4. DNS often runs on the same server and publishes service records.
5. The global catalog service may run on the server if it is marked as a global catalog server.

Clients discover a domain controller through DNS. They query service location records, such as `_ldap._tcp.lab.example.com`. The returned records point to domain controllers in the site. This process is covered in more detail in [[05-Domain-Controllers-and-Global-Catalog]].

```mermaid
flowchart TD
  C["Client computer"] --> D["DNS resolver"]
  D --> SRV["Service location record"]
  SRV --> DC["Domain controller"]
  DC --> K["Kerberos KDC"]
  DC --> L["LDAP service"]
  DC --> DB["Directory database ntds.dit"]
  DC --> R["Replication partner"]
```

The diagram shows a typical read path. The client asks DNS where the LDAP service lives. DNS returns a domain controller. The client contacts the LDAP service on that server. The service reads the directory database. The Kerberos KDC on the same server handles authentication. Replication keeps other domain controllers aware of changes.

## 5. How the directory stores information

AD DS stores objects as records with attributes. Each object has a distinguished name (DN). A DN is the full path to the object. A relative distinguished name (RDN) is the part of the path that identifies the object inside its parent.

Example DN: `CN=Alice Example,OU=People,DC=lab,DC=example,DC=com`.

Read a DN from right to left. `DC=com` is the top. `DC=example` and `DC=lab` identify the domain. `OU=People` is a container. `CN=Alice Example` names the object. Distinguished names are covered in [[07-Distinguished-Names]].

Every object also has two immutable identifiers.

1. A Globally Unique Identifier (GUID), which is a 128-bit value assigned when the object is created.
2. A Security Identifier (SID), which is a variable-length value used by Windows access control.

A GUID never changes. A DN can change when an object moves. Systems that need a stable reference should store the GUID, not the DN. These identifiers are covered in [[08-SID-and-GUID]].

### 5.1 The schema

The schema defines the rules of the directory. It contains class definitions and attribute definitions. A class definition lists the attributes that instances may hold. An attribute definition lists the data type, the syntax, and whether the attribute is single-valued or multivalued.

The schema is itself stored in the directory as the schema naming context. It replicates to every domain controller in the forest. Only members of the Schema Admins group can change it in a default forest. Schema changes affect the whole forest, so they require careful planning. See [[06-Schema-and-Object-Attributes]].

> [!warning]+ Schema changes are high impact
>
> Schema changes are hard to reverse. A new attribute definition stays in the forest even if the application that needed it is removed. Test schema extensions in an isolated lab forest first.

## 6. Reading the directory with LDAP

LDAP is the main protocol for directory reads and writes. A client opens a connection, binds (which means it authenticates), sends a search request, and receives results.

A search request contains five key parts.

1. The base distinguished name, which is where the search starts.
2. The scope, which may be `base`, `onelevel`, or `subtree`.
3. The filter, which describes which objects to return.
4. The attributes to return.
5. Size and time limits.

LDAP filters use a prefix notation. `(objectClass=user)` matches user objects. `(&(objectCategory=person)(objectClass=user))` matches both conditions. `(|(sn=Smith)(sn=Johnson))` matches either condition. Microsoft documents these filters in its ADSI search filter reference. See [[19-LDAP-Filters]] and [[20-LDAP-Search-Operations]].

### 6.1 A practical PowerShell example

PowerShell includes an Active Directory module. The module uses ADSI and LDAP underneath. The following example reads user objects from a synthetic lab domain. It does not contain secrets.

Purpose: list enabled user accounts in one organisational unit and show a small set of attributes.

Prerequisites: a Windows client joined to a lab domain, the Remote Server Administration Tools or the AD DS role, and an account with read permission. Dependencies: the `ActiveDirectory` PowerShell module.

Installation: on a modern Windows client, install RSAT Active Directory Domain Services and Lightweight Directory Services tools from Windows Settings, then import the module in the session.

```powershell
Import-Module ActiveDirectory

$SearchBase = "OU=People,DC=lab,DC=example,DC=com"

Get-ADUser -SearchBase $SearchBase -Filter 'Enabled -eq $true' -Properties DisplayName, mail, memberOf |
    Select-Object SamAccountName, DisplayName, mail, @{Name = 'GroupCount'; Expression = { $_.memberOf.Count }} |
    Sort-Object SamAccountName
```

Explanation of the key parts:

- `Import-Module ActiveDirectory` loads the cmdlets.
- `$SearchBase` sets the LDAP base DN to the People OU.
- `-Filter` becomes an LDAP filter. `Enabled -eq $true` maps to a flag test on `userAccountControl`.
- `-Properties` requests extra attributes beyond the default set.
- `Select-Object` shapes the output. The calculated property counts group memberships.

Expected output format: a table with four columns, one row per enabled user. The exact names depend on the lab data. The command does not modify the directory.

Common errors: the module may be missing, the base DN may be wrong, or the account may lack read rights. A wrong base DN returns no results rather than an error. Verify the DN with `Get-ADOrganizationalUnit`.

Security considerations: run this in an isolated lab domain with synthetic accounts. Do not export real personal data. Limit the attributes you request.

Limitations: the cmdlet hides low-level LDAP details. For protocol-level work, use a raw LDAP client. Testing: confirm that the count matches the expected number of lab users.

### 6.2 A Python example

Python needs a third-party LDAP library. The `ldap3` package is maintained and widely used. It is an HTTP-accessible package from the Python Package Index.

Purpose: bind anonymously to a lab domain controller and read user names.

Prerequisites: Python 3.10 or later, network access to a lab domain controller, and permission to bind.

Installation: `python -m pip install ldap3`. No secrets appear in the code.

```python
from ldap3 import Server, Connection, SUBTREE

server = Server("dc01.lab.example.com", get_info=None)
conn = Connection(server, auto_bind=True)

base = "OU=People,DC=lab,DC=example,DC=com"
conn.search(
    search_base=base,
    search_filter="(&(objectCategory=person)(objectClass=user))",
    search_scope=SUBTREE,
    attributes=["sAMAccountName", "displayName"],
    size_limit=50,
)

for entry in conn.entries:
    print(entry.sAMAccountName, entry.displayName)

conn.unbind()
```

Explanation: `Server` names the domain controller. `Connection` with `auto_bind=True` opens an anonymous bind. `search` sends the LDAP search request with base, scope, filter, attributes, and a size limit. The loop prints two attributes per entry. `unbind` closes the connection.

Expected output format: one line per user with an account name and a display name. If anonymous binding is disabled, the script raises a bind error. Many hardened domains disable anonymous binding, so a service account with read rights is the usual choice. Store that account in an environment variable and use a secure bind method with Transport Layer Security (TLS).

Security considerations: never send credentials over an unsigned LDAP connection. Use LDAPS or StartTLS, described in [[22-LDAPS-StartTLS]]. Keep results inside the lab.

Limitations: this example uses a plain connection only because the lab permits it. Production code must validate the server certificate and enforce signing.

## 7. Security analysis

### 7.1 Assets

The directory holds several valuable assets.

- Identity data, which includes names, account names, and group memberships.
- Authentication material, which includes password hashes and ticket keys held by domain controllers.
- Authorization data, which includes access control lists that reference directory objects.
- Policy data, which includes group policy settings that configure clients and servers.

### 7.2 Threats and trust boundaries

The main trust boundary sits between clients and domain controllers. Any client that can reach LDAP ports can attempt to read the directory. Another boundary sits between domains in a forest. Trusts define how identity information crosses that boundary. See [[11-Trust-Relationships]].

Common threats include the following.

1. Enumeration, where an attacker reads user, group, and computer objects to map the environment.
2. Credential attack, where an attacker guesses passwords or captures authentication traffic.
3. Privilege abuse, where an delegated administrator changes objects outside the intended scope.
4. Replication attack, where an attacker with replication rights pulls secret data from the database.
5. Availability attack, where an attacker exhausts domain controller resources.

### 7.3 Mitigations

- Enforce LDAP signing and channel binding where clients support them. See [[23-LDAP-Signing-and-Channel-Binding]].
- Disable anonymous binds unless a specific application requires them.
- Delegate administration with OUs and limited groups instead of broad domain-wide rights.
- Monitor directory access events and replication events.
- Place domain controllers on a protected network segment.
- Keep the schema stable and review every extension.

Residual risk remains. A valid privileged account can still make harmful changes. Directory monitoring reduces detection time but does not prevent every misuse.

## 8. Common mistakes

1. Treating a domain as the security boundary. In AD DS, the forest is the security boundary. A domain is a management and replication boundary.
2. Using a DN as a permanent identifier. Use the GUID instead.
3. Assuming LDAP traffic is encrypted because the client signed in. Signing and encryption are separate settings.
4. Placing all users in the default Users container. OUs give better delegation and policy control.
5. Forgetting that a global catalog holds a partial copy of objects from other domains. It is not a full backup.

## 9. How the pieces fit together

A sign-in starts with Kerberos, which is covered in [[24-Kerberos-Fundamentals]]. The KDC runs on a domain controller and reads account data from the directory database. After sign-in, an application may query LDAP to learn group memberships. Group memberships then feed access decisions. Group Policy, described in [[16-SYSVOL-and-Group-Policy]], delivers configuration to computers and users. Replication, described in [[13-Replication]], keeps all domain controllers consistent.

This flow explains why directory services are a foundation of enterprise identity. Authentication, authorisation, policy, and auditing all depend on the same store.

## 10. Deeper theory: the directory information tree

LDAP clients see the directory as a tree. This tree is called the Directory Information Tree, often shortened to DIT. Each node in the tree is an entry. Each entry holds a set of attributes. The parent-child relationships in the tree reflect administrative and naming structure, not physical storage.

A relational database stores rows in tables. A query joins tables to assemble an answer. A directory stores entries in a tree. A query walks a subtree and tests each entry against a filter. This difference explains why directories are fast at reads and slower at complex writes. It also explains why directory design focuses on tree shape. A shallow, well-organised tree produces fast searches. A deep, irregular tree produces slow and confusing searches.

The tree has two kinds of nodes. Container nodes hold other entries. Leaf nodes hold the objects that represent real things. `DC=lab,DC=example,DC=com` is a container. `CN=Alice Example,OU=People,DC=lab,DC=example,DC=com` is a leaf. Some containers are built into the directory and cannot be removed. The Users container and the Computers container are examples. Organisational units are containers that administrators create.

Because the tree is hierarchical, a search needs a starting point. That starting point is the base DN. Scope controls how far the server walks from the base.

- `base` examines only the base entry itself.
- `onelevel` examines the direct children of the base entry.
- `subtree` examines the base entry and every descendant.

Choosing the narrowest useful scope reduces server load. A search that starts at the domain root with subtree scope can touch every object in the domain. A search that starts at the correct OU touches far fewer objects. This matters on busy domain controllers.

### 10.1 Referrals and the global catalog

A single domain controller does not hold every object in a forest. It holds a full copy of its own domain and a partial copy of other domains. When a client asks for an object in another domain, the server may return a referral. A referral tells the client to try a different server. The client then follows the referral and repeats the search.

The global catalog is a special role. A global catalog server holds a full copy of its own domain and a partial set of attributes for every object in the forest. The partial set is chosen for common search operations. It includes attributes such as a display name and an account name. The global catalog answers forest-wide searches without referrals. It is described in [[05-Domain-Controllers-and-Global-Catalog]].

> [!note]+ Why the partial set matters
>
> The global catalog intentionally omits many attributes. This keeps replication volume manageable. An application that needs an omitted attribute must query the object's home domain.

### 10.2 Object lifecycle

An object is created with a DN and a set of mandatory attributes. The schema checks the request. If an attribute is missing or has the wrong syntax, the create operation fails. After creation, the directory assigns a GUID. Access control entries may be inherited from the parent container.

Modification requests change attributes. Each change is written to the local database and then replicated. Deletion does not always remove the object immediately. AD DS supports a recycle bin, which keeps deleted objects for a configurable period. After that period, the object is removed permanently.

Renaming an object changes its RDN. Moving an object changes its DN. Change is normal in a directory. Any system that stores a DN as a foreign key must handle moves. Storing the GUID avoids this problem.

## 11. The other LDAP operations

Search is the most common operation, but LDAP defines more. Understanding the full set helps when reading tool output and application logs.

1. Bind authenticates the client. A simple bind sends a name and a password. A Simple Authentication and Security Layer (SASL) bind can use stronger mechanisms. Kerberos can be used through SASL in some environments.
2. Search reads entries. It carries base, scope, filter, attributes, and limits.
3. Add creates a new entry.
4. Delete removes an entry.
5. Modify changes attributes. It can add, remove, or replace values.
6. Modify DN renames or moves an entry.
7. Compare tests whether an entry has a particular attribute value without returning the value.
8. Extended request carries operations that are not part of the original protocol. StartTLS is an extended request.
9. Unbind closes the connection. It is not the reverse of bind in a strict sense.

Each operation can return a result code. Common result codes include success, no such object, insufficient access, and invalid syntax. An application must check result codes. Treating an empty result set as success can hide a permission error.

Practical LDAP work is covered in [[17-LDAP-Fundamentals]]. Write operations are covered in [[21-LDAP-Modify-Operations]].

## 12. Security analysis in STRIDE terms

STRIDE is a threat model that groups threats into six categories: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. Applying it to a directory service clarifies where controls belong.

| Category | Directory example | Primary control |
|---|---|---|
| Spoofing | An attacker binds as another user | Kerberos pre-authentication, TLS, strong password policy |
| Tampering | An attacker changes a group membership | Access control lists, auditing, delegation limits |
| Repudiation | An administrator denies making a change | Directory service auditing and log retention |
| Information disclosure | An attacker enumerates all users | Restrict anonymous reads, enforce signing, monitor queries |
| Denial of service | An attacker floods LDAP with broad searches | Size and time limits, connection limits, rate controls |
| Elevation of privilege | An attacker adds an account to a privileged group | Privileged group monitoring, tiered administration |

No single control covers every category. Effective defence uses several layers. For example, LDAP signing addresses tampering and some disclosure risks. Auditing addresses repudiation. Group membership monitoring addresses elevation of privilege.

### 12.1 Troubleshooting a directory read

When a query returns nothing, work through a short checklist.

1. Confirm the base DN exists. Use a `base` scope search on the DN itself.
2. Confirm the scope. A `onelevel` search misses grandchildren.
3. Confirm the filter syntax. Escape special characters such as asterisks and parentheses.
4. Confirm the attributes. Some attributes are not returned unless requested.
5. Confirm permissions. An insufficient access result is different from an empty result.
6. Confirm the server. A global catalog may omit the attribute you need.

This checklist is useful in [[19-LDAP-Filters]] and in the LDAP query lab listed in the inventory.

## 13. Large-scale considerations

A small lab has one domain controller. A large enterprise has many domains, many sites, and hundreds of domain controllers. Several design rules keep such an environment manageable.

- Place domain controllers near users. Site-aware clients prefer local servers.
- Use OUs to mirror administrative ownership. Delegation becomes simpler.
- Avoid deep OU nesting. Deep trees complicate policy and delegation.
- Keep group nesting shallow and documented. Nested groups are hard to audit.
- Standardise attribute use. An application that invents a new attribute should follow a naming convention.
- Review replication health continuously. A failed link can leave a domain controller stale.

Auditing is a particular challenge. Directory changes generate many events. Collect events centrally and filter for high-value changes, such as membership changes in privileged groups. Retention should match the organisation's incident response needs.

## 14. Summary

A directory service stores network objects in a hierarchical, schema-driven store that is optimised for reads. AD DS implements that model in a distributed way across domain controllers. Objects live in OUs, OUs live in domains, domains form trees, and trees form forests. LDAP provides the query interface. Kerberos provides authentication. GUIDs and SIDs provide stable identifiers. Security depends on protecting the directory, limiting delegation, and securing LDAP traffic.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Searching in Active Directory Domain Services](https://learn.microsoft.com/en-us/windows/win32/ad/searching-in-active-directory-domain-services) — Microsoft. Accessed 2026-11-27.
- [Active Directory schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [All Attributes](https://learn.microsoft.com/en-us/windows/win32/adschema/attributes-all) — Microsoft. Accessed 2026-11-27.
- [Search Filter Syntax](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) — Microsoft. Accessed 2026-11-27.
