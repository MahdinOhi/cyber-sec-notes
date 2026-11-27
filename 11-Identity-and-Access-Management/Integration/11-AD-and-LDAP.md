---
title: Active Directory and LDAP
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - active-directory
  - ldap
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4511 Lightweight Directory Access Protocol
  - Microsoft Learn AD DS
  - Microsoft Learn LDAP over SSL
---

# Active Directory and LDAP

> [!info]+ Key idea
>
> Active Directory exposes its directory through the Lightweight Directory Access Protocol. LDAP is the protocol used to read and modify directory objects; AD is the product that stores them. AD adds schema, naming contexts, replication, and access control around the LDAP interface.

> [!warning]+ Authorized practice
>
> Query only an isolated lab domain with synthetic users. Never enumerate a production directory or record real directory data, credentials, or bind passwords in a note.

## 1. Introduction

Active Directory (AD) is often described as an LDAP directory. That statement is useful but incomplete. AD is a directory service product that implements a domain model, replication, group policy, and Kerberos authentication. LDAP is a standardized protocol for accessing directory information. AD exposes a LDAP interface so that applications can query and modify directory objects. [[02-AD-Domain-Services]] introduces AD; [[17-LDAP-Fundamentals]] introduces LDAP.

The distinction matters for design and security. When an application reads a user's group membership from AD, it uses LDAP. When a user logs on to a domain workstation, the authentication uses Kerberos, not LDAP. Confusing the two leads to incorrect statements about how AD works and to incorrect defenses. [[10-AD-and-Kerberos]] explains the Kerberos side.

This note connects [[01-Directory-Services-Fundamentals]] and [[02-AD-Domain-Services]] with [[17-LDAP-Fundamentals]]. It explains how AD organizes data, how LDAP operations reach it, what controls protect the interface, and how to query a lab directory safely.

## 2. Definitions and Boundaries

A directory is a hierarchical store of objects with attributes. AD organizes objects in a directory information tree. [[18-LDAP-Directory-Structure]] explains the structure. A distinguished name uniquely identifies an object by its path in the tree. [[07-Distinguished-Names]] covers DN syntax. An object class defines which attributes an object may hold, and the schema is the collection of object class definitions. [[06-Schema-and-Object-Attributes]] explains the schema.

LDAP operations include bind, search, modify, add, delete, and compare. [[20-LDAP-Search-Operations]] and [[21-LDAP-Modify-Operations]] cover search and modify. A filter is an expression that selects objects during a search. [[19-LDAP-Filters]] explains filter syntax.

AD adds naming contexts, which are partitions of the directory replicated between domain controllers. [[15-Naming-Contexts]] explains them. [[13-Replication]] covers replication. AD also adds security descriptors on every object. [[07-Access-Control-Lists-and-Security-Descriptors]] explains access control lists.

> [!note]+ Protocol versus product
>
> LDAP defines operations, filters, and encodings. AD defines a schema, a forest, domains, replication, and group policy. A Microsoft domain controller is a product that speaks LDAP. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 LDAP Compared With Directory Access Methods

| Method | Purpose | Protocol or product |
|---|---|---|
| LDAP search | Read directory objects | Protocol operation |
| LDAP bind | Authenticate a directory client | Protocol operation |
| Kerberos logon | Authenticate a domain user | Protocol |
| LDAPS | LDAP over TLS | Protocol protection |
| AD UC tool | Administer AD objects | Product tool |

LDAP bind authenticates a client to the directory. It is not the same as a domain logon. An application that uses a service account and a simple bind is authenticating to LDAP, not performing an interactive domain logon. [[22-LDAPS-StartTLS]] explains transport protection. [[16-Integrated-Windows-Authentication]] covers integrated authentication.

### 2.2 What LDAP Does Not Provide

LDAP does not define replication, group policy, or a forest trust model. Those are AD features. LDAP also does not define how authorization decisions are made from directory attributes. It can return group membership, but the application decides what that membership means. [[13-AD-and-RBAC]] explains the mapping to roles. [[08-Authorization-and-RBAC-ABAC]] explains the authorization models.

LDAP also does not guarantee confidentiality by itself. LDAP simple bind sends credentials in a form that must be protected by TLS. [[22-LDAPS-StartTLS]] explains LDAPS and StartTLS. [[23-LDAP-Signing-and-Channel-Binding]] explains signing requirements.

## 3. Background and Evolution

LDAP evolved from earlier directory access protocols and was standardized in a series of RFCs, including RFC 4511. It was designed to be simpler than its predecessors and to work over TCP/IP. AD adopted LDAP as its primary access protocol, which made it possible for many applications to read directory data without proprietary interfaces. [[17-LDAP-Fundamentals]] covers the protocol history.

AD added features that LDAP does not define. The schema is extensible, so applications can add attributes and object classes. Naming contexts partition the directory, and replication keeps domain controllers synchronized. [[13-Replication]] explains replication. Group Policy is an AD feature delivered through SMB and LDAP, not a core LDAP capability. [[39-Group-Policy-Fundamentals]] covers it.

The security model evolved in response to abuse. Early deployments allowed anonymous binds and unsigned traffic, which enabled directory enumeration and credential interception. Current hardening disables anonymous access where possible, requires signing, and uses LDAPS or StartTLS. [[59-LDAP-Enumeration]] describes the attack, and [[23-LDAP-Signing-and-Channel-Binding]] describes the defenses. These controls change the AD configuration and the client behavior; they do not change the LDAP standard.

## 4. Architecture: AD as an LDAP Directory

The following diagram shows the components involved in an LDAP query.

```mermaid
flowchart LR
  APP["Application with a directory client"] -->|"bind and search"| DC["Domain controller LDAP service"]
  DC -->|"evaluates filter"| DIT["Directory information tree"]
  SCHEMA["Schema"] -->|"defines attributes"| DIT
  ACL["Object security descriptors"] -->|"controls visibility"| DIT
  DC -->|"returns entries"| APP
  TLS["LDAPS or StartTLS"] -->|"protects transport"| DC
  REP["Replication partner"] -->|"directory updates"| DC
  LOG["Directory logs"] -->|"query events"| MON["Monitoring"]
```

The diagram shows that a query is evaluated against the tree, constrained by schema and access control. Transport protection is a separate layer. Replication keeps the tree current across domain controllers.

### 4.1 Naming and the Directory Tree

Objects are named by distinguished names built from relative distinguished names. A synthetic example is `CN=alice,OU=LabUsers,DC=lab,DC=example`. The suffix `DC=lab,DC=example` corresponds to the domain naming context. [[07-Distinguished-Names]] explains the structure. A search base determines where a query starts, and the search scope determines how deep it goes. [[20-LDAP-Search-Operations]] covers scope.

Choosing a narrow search base improves both performance and security, because it reduces the amount of data an over-privileged account can see. [[59-LDAP-Enumeration]] explains how broad queries expose the directory to an attacker.

### 4.2 Bind and Search Operations

A bind establishes the identity of the LDAP client. A search sends a base, a scope, a filter, and a list of requested attributes. [[19-LDAP-Filters]] explains filters. A filter such as `(sAMAccountName=alice)` selects an object by attribute value. More complex filters combine conditions with AND and OR operators.

The search result is controlled by the access rights of the bound identity. An object that the identity cannot read is not returned, even if the filter matches. [[07-Access-Control-Lists-and-Security-Descriptors]] explains the descriptors. This is why a service account with excessive directory read rights is a security issue: it can enumerate more of the directory. [[27-Service-Account-Governance]] covers the governance.

```mermaid
sequenceDiagram
  participant APP as Application
  participant DC as Domain controller
  APP->>DC: "Bind with service identity over TLS"
  DC-->>APP: "Bind result"
  APP->>DC: "Search with base, scope, filter, attributes"
  DC->>DC: "Evaluate filter and access control"
  DC-->>APP: "Matching entries"
  Note over APP,DC: "No password is sent without TLS"
```

The sequence shows that bind precedes search and that access control is applied during the search. A client that skips TLS risks exposing bind credentials.

## 5. Security Analysis

### 5.1 Assets

The assets are the directory objects, the attributes they contain, the schema, the service accounts used for binds, and the LDAP logs. Directory data often includes usernames, group memberships, email addresses, and descriptions that help an attacker plan further attacks. [[59-LDAP-Enumeration]] explains why enumeration is valuable to an attacker.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Anonymous enumeration | Directory objects | Disable anonymous binds |
| Credential interception | Simple bind traffic | LDAPS or StartTLS |
| Relay attacks | Unsigned LDAP | Require signing and channel binding |
| Over-privileged service account | Directory data | Least privilege on read rights |
| Filter injection | Search operation | Validate and escape filter input |
| Schema abuse | Directory schema | Restrict schema changes |

[[23-LDAP-Signing-and-Channel-Binding]] explains the signing controls. [[49-AdminSDHolder-and-Security-Descriptors]] covers protected objects. [[34-XML-Parser-Security]] is an unrelated parser example, but the same principle of untrusted input applies to LDAP filters.

### 5.3 STRIDE View

Spoofing appears when a client binds with stolen credentials. Tampering targets directory objects through modify operations; object access control addresses it. Repudiation requires directory logs that record which identity performed a query or modification. Information disclosure is the primary risk because LDAP exposes structured data. Denial of service can target the LDAP service with expensive filters. Elevation of privilege appears when a service account can modify groups that grant access.

### 5.4 Residual Risk and Trust Boundaries

LDAP access control protects the directory, but a legitimate query by an over-privileged account is not detectable as an attack without behavioral monitoring. [[29-Identity-Audit-Trails]] covers the logging. Residual risk also includes stale replication: a change made at one domain controller may not be visible at another immediately. [[13-Replication]] explains the behavior.

```mermaid
flowchart LR
  CLIENT["Client is untrusted"] -->|"bind and search"| DC["Domain controller boundary"]
  TLS["TLS protects transport"] -->|"encrypted channel"| DC
  ACL["Access control limits results"] -->|"visibility rules"| DC
  DC -->|"query events"| LOG["Audit system"]
  REPL["Replication"] -->|"directory changes"| DC
```

The client is untrusted, TLS protects the channel, and access control limits what the directory returns. Logging is essential because a valid query can still be abusive.

## 6. Practical Implementation

### 6.1 Purpose

The example queries a synthetic lab user with Python and the `ldap3` library over TLS. It demonstrates a narrow search base, a simple filter, and minimal attribute selection.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with `pip install ldap3`. The server address, bind identity, bind credential reference, and search base come from environment variables. No real credential is stored in the file.

### 6.3 Code

```python
import os
from ldap3 import Server, Connection, Tls, SUBTREE

SERVER = os.environ["LAB_LDAP_SERVER"]
BIND_DN = os.environ["LAB_BIND_DN"]
BIND_SECRET = os.environ["LAB_BIND_SECRET"]
SEARCH_BASE = os.environ["LAB_SEARCH_BASE"]

tls = Tls(validate=2)
server = Server(SERVER, use_ssl=True, tls=tls)
conn = Connection(server, user=BIND_DN, password=BIND_SECRET, auto_bind=True)

conn.search(
    search_base=SEARCH_BASE,
    search_filter="(sAMAccountName=lab-user-01)",
    search_scope=SUBTREE,
    attributes=["sAMAccountName", "memberOf"],
)
for entry in conn.entries:
    print({"sam": str(entry.sAMAccountName), "groups": len(entry.memberOf)})
conn.unbind()
```

### 6.4 Explanation

`Tls(validate=2)` requires certificate validation, which prevents a man-in-the-middle from presenting a fake certificate. `use_ssl=True` selects LDAPS on the standard LDAPS port. The search base is narrow, the filter is simple, and only two attributes are requested. This minimizes exposure if the bind identity has broad rights. [[20-LDAP-Search-Operations]] covers search options. [[19-LDAP-Filters]] covers filters.

### 6.5 Execution and Expected Output

Set the environment variables to an isolated lab domain and run. Expected output is a small object with the synthetic account name and a group count. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The connection fails closed if certificate validation fails or the bind is rejected. Limitations are that paging and referral handling are not shown. A small test should assert that a missing certificate trust produces an error and that a query outside the search base returns no entries. Never place the bind secret in source code.

### 6.7 Modification Caution

Modify operations change directory objects and can grant access. [[21-LDAP-Modify-Operations]] covers them. In a lab, a modification should be performed through a dedicated service identity with narrow rights and a recorded approval. Production changes belong in a managed workflow with review, not in an ad hoc script. [[28-Access-Request-and-Approval-Workflows]] explains the workflow.

## 7. Advanced Topics

### 7.1 Schema and Extensibility

The AD schema defines object classes and attributes. Extending it is a forest-wide change that replicates to every domain controller. [[06-Schema-and-Object-Attributes]] explains the model. Schema changes should be rare, reviewed, and tested in a lab. A wrongly defined attribute can break applications that expect a specific syntax. [[02-AD-Domain-Services]] context helps here.

### 7.2 Naming Contexts and Replication

AD partitions the directory into naming contexts, and each domain controller holds replicas of the contexts for its domain. [[15-Naming-Contexts]] and [[13-Replication]] explain the model. An application that queries a domain controller in a remote site may see slightly stale data. Designers should decide whether freshness matters for a given query. For group membership used in authorization, a delay can grant access after a removal. [[21-Suspension-and-Deprovisioning]] covers the lifecycle issue.

### 7.3 Group Membership Analysis

LDAP returns attributes such as `memberOf`, which may be nested. A service that reads only direct membership misses nested groups and makes incorrect decisions. [[02-User-Role-Permission]] explains role mapping. [[10-Role-Mining-and-Explosion]] discusses the complexity of large group structures. [[13-AD-and-RBAC]] maps AD groups to roles.

### 7.4 Failure Modes and Audit

Failures include bind rejection, certificate mismatch, referral loops, and expensive filters. Directory logs should record the bound identity, search base, filter, and result count. Filters may contain sensitive values, so logging should be reviewed. [[29-Identity-Audit-Trails]] explains the general model. [[42-Service-Account-Audit]] covers service account review.

### 7.5 Scale Considerations

Large directories require paged searches and careful attribute selection. A query that requests all attributes for all users can overwhelm both client and server. Search bases should be as narrow as possible, and indexes should support common filters. [[20-LDAP-Search-Operations]] covers search behavior. Monitoring should flag unusually large result sets. [[59-LDAP-Enumeration]] explains why they matter.

### 7.6 LDAP in Federation and Applications

Many applications use LDAP as a directory source for identity and attributes. An identity provider may read group membership from AD through LDAP to populate claims. [[10-Identity-Providers-and-Service-Providers]] explains the IdP role. [[18-Attribute-Sources]] discusses authoritative attributes. The IdP becomes a consumer of directory data, so the service account it uses needs careful governance. [[30-Service-Accounts-and-Workload-Identity]] covers service identities.

### 7.7 Relationship to Kerberos

LDAP and Kerberos serve different roles in AD. LDAP reads and modifies directory objects. Kerberos authenticates principals. A user logon uses Kerberos; an application that looks up group membership uses LDAP. [[10-AD-and-Kerberos]] explains the Kerberos side. [[16-Integrated-Windows-Authentication]] shows how Windows systems combine them. Keeping the roles separate prevents incorrect designs such as using a simple bind for interactive login.

## 8. How AD and LDAP Depend on Each Other

AD needs LDAP to expose directory data to applications and administrators. LDAP needs AD (or another directory) to have data to access. AD adds schema, naming contexts, replication, and access control on top of the protocol. The protocol can be used with other directory products, and AD can be accessed through other interfaces, but the pairing is the common enterprise case.

The dependency has a security consequence. An attacker with LDAP read access can enumerate the directory and learn the structure of the domain. An attacker with LDAP write access can change group membership and escalate privilege. [[13-AD-and-RBAC]] explains the group-to-role mapping. [[11-AD-and-LDAP]] returns to the pair from the integration side.

> [!important]+ Design rule
>
> Protect LDAP with TLS and signing, bind with a least-privilege service identity, use narrow search bases and filters, and log queries that return unusual volumes of data.

## 9. Common Mistakes and Misconceptions

- Treating LDAP as an authentication protocol equivalent to a domain logon.
- Allowing simple binds without TLS.
- Using a highly privileged service account for routine directory reads.
- Requesting all attributes when only two are needed.
- Assuming group membership from one domain controller is current everywhere.
- Ignoring nested groups when mapping AD groups to roles.

## 10. Summary

AD is a directory product that exposes data through LDAP. LDAP defines bind, search, and modify operations over a hierarchical tree. AD adds schema, naming contexts, replication, and object access control. LDAP reads directory data; Kerberos authenticates domain principals. TLS, signing, least-privilege bind identities, and narrow queries keep the interface safe.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Query Scenario

A synthetic application needs to know whether a user belongs to a lab group. It binds over LDAPS with a read-only service account, searches from `OU=LabUsers` with the filter `(sAMAccountName=lab-user-01)`, and requests only `memberOf`. The directory applies access control and returns two groups. The application maps those groups to roles using [[13-AD-and-RBAC]]. A second query for all users in the domain would return far more data and would be flagged by monitoring if it is unusual.

### 11.2 Attack Scenario

An attacker with a stolen service account bind credential performs broad searches to enumerate users, groups, and computers. The directory returns data because the identity is legitimate. Detection depends on volume and pattern, not on validity. [[59-LDAP-Enumeration]] explains the attack. [[42-Service-Account-Audit]] covers the review that reduces the exposed data.

### 11.3 Review Questions

1. What is the difference between AD and LDAP?
2. Which protocol authenticates a domain logon?
3. What does a distinguished name identify?
4. Why is TLS required for simple binds?
5. How does replication affect authorization decisions?
6. Why should search bases be narrow?

### 11.4 Detailed Trust Model

The client is untrusted, the transport is protected by TLS, and the directory enforces access control on each object. A bind establishes an identity, not a trust relationship in the federation sense. The directory trusts the bound identity to act according to its rights. Those rights are stored in security descriptors, which are themselves directory objects. [[49-AdminSDHolder-and-Security-Descriptors]] explains protected descriptors. An attacker who can modify rights can grant themselves visibility, which is why schema and ACL changes are privileged operations.

### 11.5 Relationship to Broader IAM

LDAP is a source of attributes for identity providers and authorization systems. [[18-Attribute-Sources]] explains attribute origins. [[10-Identity-Providers-and-Service-Providers]] explains the IdP. [[14-Provisioning-and-Federation-Services]] explains provisioning. An IAM program treats directory data as authoritative and protects the interfaces that read it. [[24-Identity-Governance-and-Administration]] explains the governance function.

## 12. Detailed Directory Concepts

### 12.1 The Directory Information Tree

The tree organizes objects by distinguished names. Each container adds a relative distinguished name to the path. A query starts at a base and descends according to its scope. A base that is too broad increases result size and exposure; a base that is too narrow misses objects. [[07-Distinguished-Names]] and [[18-LDAP-Directory-Structure]] explain the structure. Graphing the tree in a lab helps learners understand why a DN is a path rather than a simple name.

### 12.2 Filters and Input Handling

Filters are expressions with attribute comparisons and logical operators. A filter built from user input must be escaped, otherwise an attacker can change its meaning. [[19-LDAP-Filters]] explains the syntax. [[33-Kerberos-Attacks-and-Pass-the-Hash]] is unrelated to filters, but the broader lesson about untrusted input applies. A test should confirm that a special character in a synthetic username does not alter the filter structure. This is a small validation step at a trust boundary and should never be skipped.

### 12.3 Modification Workflows

Modification operations change directory state. AD applies access control and replication to each change. [[21-LDAP-Modify-Operations]] covers the operations. A modification performed by automation should have a recorded requester, an approval, and a rollback plan. [[28-Access-Request-and-Approval-Workflows]] covers the workflow. [[17-Joiner-Mover-Leaver]] connects modifications to the identity lifecycle. A leaver's group removal is a directory modification whose delay can leave access alive.

### 12.4 Monitoring LDAP Use

Monitoring should distinguish routine reads from enumeration. Routine reads have small result sets and predictable filters. Enumeration has broad bases, large result sets, and many object classes. [[59-LDAP-Enumeration]] describes the pattern. [[29-Identity-Audit-Trails]] covers collection. A lab can generate both patterns synthetically and confirm that the monitoring rule separates them. This is preferable to tuning detection rules against production data.

### 12.5 Directory Access Control

AD stores a security descriptor on each object. The descriptor lists who may read, write, or perform specific operations. LDAP queries are filtered by these rights, so a result set is a reflection of the bound identity's privileges. [[07-Access-Control-Lists-and-Security-Descriptors]] explains the structure. An administrator who grants broad read rights to a service account effectively exposes the directory to anyone who can steal that account's credentials. [[27-Service-Account-Governance]] covers the governance. [[49-AdminSDHolder-and-Security-Descriptors]] explains why some objects have special protection.

### 12.6 Directory-Enabled Applications

Applications that use LDAP fall into three groups. Directory browsers read broadly and are used by administrators. Identity providers read specific attributes to populate sessions. Provisioning systems write objects to reflect changes in a source of truth. Each group needs a different service identity and a different privilege set. [[14-Provisioning-and-Federation-Services]] explains provisioning. [[10-Identity-Providers-and-Service-Providers]] explains the IdP. A single shared service account across all three is a common design error because it gives the least-trusted application the most privilege.

### 12.7 Relationship to Kerberos and SSO

AD uses LDAP for directory access and Kerberos for authentication. These roles are complementary. [[10-AD-and-Kerberos]] explains the Kerberos flow. [[15-Kerberos-SSO]] explains domain SSO. [[17-SSO-Protocol-Comparison]] compares SSO protocols. A learner who understands both sees that AD is an architecture composed of a directory, an authentication protocol, replication, and policy, while LDAP is one standardized interface into that architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the category distinction.

### 12.8 Lab Validation Checklist

A lab exercise should verify five properties: anonymous binds fail, clear-text simple binds are rejected, LDAPS with a valid certificate succeeds, a narrow search returns only the expected object, and a write with a read-only bind identity fails. Each property maps to a control described above. [[22-LDAPS-StartTLS]] covers the transport controls. [[19-LDAP-Filters]] covers filter behavior. Recording the results as evidence makes the exercise repeatable and gives a future reviewer a baseline.

### 12.9 Cost of Excessive Visibility

Directory visibility is a force multiplier for an attacker. Usernames support password spraying, group names reveal privileged roles, computer names reveal targets, and descriptions often contain internal information. [[29-Brute-Force-and-Spraying]] explains password spraying. [[59-LDAP-Enumeration]] explains enumeration. A read-only compromise can therefore become a full domain compromise when combined with weak credentials elsewhere. This is why directory read rights deserve the same review attention as write rights, even though they appear passive.

### 12.10 Final Relationship Summary

AD and LDAP are inseparable in enterprise practice but distinct in kind. AD is a product and an architecture; LDAP is a protocol. AD uses LDAP to expose data and Kerberos to authenticate principals. LDAP can be used with other directories, and AD can be managed through other tools. Governance decides who may bind, what they may read, and how changes are approved. [[24-Identity-Governance-and-Administration]] explains the governance discipline. [[11-AD-and-LDAP]] returns to the same pair from the integration index.

A final practical note concerns naming consistency. Applications that build distinguished names from strings must handle escaping correctly, or a value containing a comma or equals sign can change the meaning of the DN. This is a small parsing detail at a trust boundary. [[07-Distinguished-Names]] explains the syntax. A test with a synthetic value containing special characters should confirm that the DN is encoded as intended.

The same care applies to filters. A username that contains a closing parenthesis can alter a filter if it is inserted without escaping. [[19-LDAP-Filters]] gives the syntax, and a negative test should confirm that such a value cannot broaden the query. These details are small, but they sit at the boundary between untrusted input and a privileged directory, which is exactly where validation matters most.

## 13. Self-Check Questions and Answers

1. What is the difference between AD and LDAP? AD is a directory product; LDAP is a protocol for accessing directory data. [[02-AD-Domain-Services]]
2. Which protocol authenticates a domain logon? Kerberos, not LDAP. [[10-AD-and-Kerberos]]
3. What does a distinguished name identify? An object's unique path in the directory information tree. [[07-Distinguished-Names]]
4. Why is TLS required for simple binds? A simple bind sends credentials in a form that must be protected in transit. [[22-LDAPS-StartTLS]]
5. How does replication affect authorization decisions? A change at one domain controller may not be visible at another immediately. [[13-Replication]]
6. Why should search bases be narrow? A narrow base reduces result size and limits what an over-privileged bind identity can expose. [[59-LDAP-Enumeration]]
7. What does a bind establish? The identity of the LDAP client, which controls what the directory will show it. [[20-LDAP-Search-Operations]]
8. Why must filter input be escaped? A value containing a closing parenthesis can change the meaning of a filter. [[19-LDAP-Filters]]
9. What does the schema define? Object classes and attributes, including which attributes an object may hold. [[06-Schema-and-Object-Attributes]]
10. Why is LDAP not SSO? It reads and modifies directory data; an SSO system needs a shared authentication session. [[01-SSO-Fundamentals]]
11. What are naming contexts? Partitions of the directory that are replicated between domain controllers. [[15-Naming-Contexts]]
12. Why should service accounts have narrow read rights? Broad read rights turn a stolen bind credential into a directory-wide enumeration capability. [[27-Service-Account-Governance]]
13. What should LDAP logging include? The bound identity, search base, filter, and result count, with sensitive values handled carefully. [[29-Identity-Audit-Trails]]

## References

- [RFC 4511: Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.
- [Microsoft Learn: Active Directory Domain Services](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: LDAP over SSL](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/ldap-over-ssl) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: LDAP signing and channel binding](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/ldap-signing-and-channel-binding) — Microsoft. Accessed 2026-11-27.
- [RFC 4514: String Representation of Distinguished Names](https://www.rfc-editor.org/rfc/rfc4514) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
