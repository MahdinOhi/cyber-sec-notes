---
title: Domain Controllers and Global Catalog
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - domain-controller
  - global-catalog
  - dns
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Active Directory Domain Services overview
  - Microsoft Learn - Global catalog
  - Microsoft Learn - Planning domain controller placement
---

# Domain Controllers and Global Catalog

> [!info]+ Key idea
>
> A domain controller holds a copy of the directory database and runs the Kerberos Key Distribution Center. A global catalog server additionally holds a partial copy of every object in the forest so that users and applications can search across domains.

## 1. The role of a domain controller

A domain controller is a server that runs AD DS and holds a copy of the domain naming context. It answers LDAP queries, issues Kerberos tickets, processes changes, and replicates those changes to other domain controllers. Every writable domain controller can accept a change. This property is called multi-master replication.

A domain should have at least two domain controllers. One provides resilience if the other fails. Additional servers may be placed in remote sites to reduce logon latency and wide area network traffic.

The domain controller is a high-value target. It holds the account database, the Kerberos keys derived from account passwords, and the private keys needed to decrypt tickets. Compromise of a domain controller usually means compromise of the whole domain. Physical and logical protection is therefore essential.

> [!important]+ Every domain controller is a KDC
>
> In a Windows domain, the KDC runs on each domain controller. Clients may contact any domain controller that DNS returns. This is why clock synchronisation and replication health matter for authentication.

## 2. What a domain controller actually runs

Several services cooperate on a domain controller.

1. NTDS, the directory service, manages the database and LDAP traffic.
2. The KDC issues ticket-granting tickets and service tickets.
3. The replication agent exchanges directory changes with partners.
4. DNS often runs locally and hosts service location records.
5. Net Logon maintains secure channels and registers service records.
6. The File Replication Service or Distributed File System Replication copies SYSVOL content.

The directory database file is `ntds.dit`. It contains the domain naming context and, depending on server roles, the configuration and schema naming contexts. A global catalog server also holds a partial replica of other domains.

```mermaid
flowchart TD
  C["Client"] --> DNS["DNS service record _ldap._tcp"]
  DNS --> DC1["Domain controller dc01"]
  DC1 --> NTDS["NTDS LDAP service"]
  DC1 --> KDC["Kerberos KDC"]
  DC1 --> REP["Replication agent"]
  REP --> DC2["Partner domain controller"]
  DC1 --> GC["Global catalog role"]
  GC --> OTHER["Partial replicas of other domains"]
```

The diagram shows a client that discovers a domain controller through DNS. On the server, NTDS answers directory requests and the KDC issues tickets. The replication agent exchanges changes with a partner. The global catalog role adds a partial replica of other domains.

## 3. Discovery through DNS

Clients do not usually know the name of a domain controller. They ask DNS. AD DS registers service location records that describe where services run. A record such as `_ldap._tcp.lab.example.com` points to domain controllers that host LDAP in the domain. A record such as `_kerberos._tcp.lab.example.com` points to KDCs.

Site-specific records let clients prefer a nearby server. A client in a site queries a record that includes the site name. DNS returns only domain controllers in that site if records exist. If none are available, the client may fall back to other sites. Sites and subnets are covered in [[12-Sites-and-Subnets]].

Verify discovery in the lab with a command-line resolver.

```powershell
nslookup -type=SRV _ldap._tcp.lab.example.com
nslookup -type=SRV _ldap._tcp.Default-First-Site-Name._sites.lab.example.com
nslookup -type=SRV _kerberos._tcp.lab.example.com
```

Explanation: the first command lists LDAP servers in the domain. The second lists LDAP servers in a specific site. The third lists KDCs. Expected output format is a set of SRV records with priority, weight, port, and target host name. LDAP usually uses port 389 and LDAPS uses 636. Kerberos uses port 88.

Error handling: no records means dynamic registration failed. Check the Net Logon service and DNS zone configuration.

Security considerations: DNS records are not access control. A record tells a client where a service lives, not whether the client may use it. Protect DNS against unauthorised updates.

## 4. The global catalog

A global catalog server holds a full replica of its own domain and a partial replica of every other domain in the forest. The partial replica contains a subset of attributes known as the partial attribute set. That set includes common attributes such as display name, account name, and group membership information.

The purpose of the global catalog is forest-wide search. Without it, a client searching for a user in another domain would need a referral to a domain controller in that domain. With it, the client can ask one server and receive results from across the forest.

The global catalog also supports user logon in a multi-domain forest. During logon, a domain controller may contact a global catalog server to expand universal group membership. Universal groups can contain users from any domain in the forest. If no global catalog is available in the site, logon may fail for accounts that rely on universal groups.

> [!note]+ Ports
>
> LDAP to the directory uses port 389. Global catalog LDAP uses port 3268. Secure LDAP to the global catalog uses port 3269. These ports are distinct from the standard LDAPS port 636.

### 4.1 What the partial attribute set omits

The partial attribute set is deliberately limited. Attributes that are rarely needed for search, or that are large or sensitive, are omitted. An application that needs an omitted attribute must query the object's home domain directly. This is why a forest-wide search may return an entry but not the desired attribute.

Administrators can add attributes to the partial attribute set through the schema. This increases replication volume across the forest. Add an attribute only when a concrete application requirement exists.

## 5. Promoting and inspecting a global catalog server

Purpose: configure a lab domain controller as a global catalog server and confirm the role.

Prerequisites: at least one additional domain controller in the lab forest and domain administrator rights.

```powershell
Import-Module ActiveDirectory

$Site = (Get-ADReplicationSite -Filter * | Select-Object -First 1).Name
Set-ADServerSettings -PreferredServer dc01.lab.example.com

Get-ADServerSettings | Select-Object PreferredServer, CurrentServer

Get-ADObject -SearchBase "CN=Sites,CN=Configuration,DC=lab,DC=example,DC=com" `
    -LDAPFilter "(objectClass=server)" -Properties options |
    Select-Object Name, options
```

Explanation: `Set-ADServerSettings` selects a preferred server for the session. `Get-ADObject` reads server objects from the configuration naming context. The `options` attribute indicates whether the server is a global catalog. A value of 1 typically indicates that the global catalog is enabled. Use the Active Directory Sites and Services console to change the role if needed.

Expected output format: a preferred server name and a list of server objects with option values.

Error handling: a wrong configuration naming context produces no results. Read it from `Get-ADRootDSE`.

Security considerations: this is a read operation plus a session setting. No directory change is made by `Set-ADServerSettings`.

Limitations: the attribute value is an integer flag. Confirm meaning with official documentation before automating a change. Testing: query port 3268 from the lab client to confirm the global catalog responds.

## 6. Read-only domain controllers

A read-only domain controller (RODC) holds a read-only copy of the domain data. It does not accept direct writes. Changes arrive through replication from a writable domain controller. An RODC is useful in a branch office where the server may not have strong physical security or where local administrators must not gain domain-wide power.

Password caching on an RODC is controlled by a policy. By default, an RODC does not cache user passwords. When a user authenticates through an RODC, the server forwards the request to a writable domain controller. If the account is allowed by the password replication policy, the RODC may cache the credential for later use.

> [!warning]+ An RODC is still a domain controller
>
> An RODC holds directory data and runs a KDC. Protect it and monitor it. Its read-only nature reduces risk but does not eliminate it.

## 7. Placing domain controllers

Good placement balances resilience, latency, and security.

- Place at least two domain controllers in each domain.
- Place a domain controller in each site that has a significant user population.
- Place global catalog servers where universal group expansion is needed.
- Keep flexible single master operation roles on healthy, well-connected servers.
- Avoid placing all roles on one server when resilience is required.

Microsoft documents domain controller placement planning in its Windows Server guidance. Read that guidance before changing a production topology.

## 8. Security analysis

### 8.1 Assets

The database, Kerberos keys, service private keys, and SYSVOL content are assets on a domain controller. The global catalog adds forest-wide object data to the asset list.

### 8.2 Threats

- Credential dumping from a compromised domain controller.
- Replication abuse through an account with replication rights.
- Denial of service against LDAP or Kerberos ports.
- DNS spoofing that redirects clients to a fake domain controller.
- Theft of a backup that contains the directory database.

### 8.3 Mitigations

- Restrict interactive logon to domain controllers.
- Use dedicated administrative accounts and tiered administration.
- Enable LDAP signing and channel binding. See [[23-LDAP-Signing-and-Channel-Binding]].
- Protect backups with encryption and strict access control.
- Monitor replication and authentication events.
- Keep the server patched and limit installed roles.

Residual risk remains high if physical access is lost. BitLocker and tamper controls reduce offline attacks.

## 9. Common mistakes

1. Assuming a single domain controller is enough for a production domain.
2. Placing a global catalog on every server without considering replication volume.
3. Forgetting that universal group expansion may need a global catalog during logon.
4. Using port 389 when querying the global catalog instead of 3268.
5. Treating DNS service records as a security control.
6. Allowing broad logon rights to domain controllers.

## 10. Troubleshooting

If clients cannot find a domain controller, check DNS SRV records and registration. If clients find a server but cannot bind, check LDAP signing requirements and firewall rules. If sign-in fails only for some users, check universal group membership and global catalog availability.

If replication is stale, check the replication agent and site links. Use `repadmin /replsummary` and `repadmin /showrepl`. If Kerberos fails across domains, check time synchronisation and trust health.

## 11. Advanced topics

A global catalog in multiple domains supports forest-wide search with local performance. A partial attribute set change replicates to every global catalog server in the forest, so plan carefully.

Read-only domain controllers can be delegated to local administrators without giving them domain-wide rights. This is a common pattern in perimeter networks.

Domain controller cloning is available in virtualised environments. It reduces deployment time but requires careful preparation and source server selection.

## 12. Deep dive: the directory database on a domain controller

The database on a domain controller is not a simple file that can be copied and opened. It is a structured store managed by the Extensible Storage Engine. Understanding the store explains several operational rules.

The main tables include a data table for object records, a link table for relationships between objects, a security descriptor table, and index tables. When an administrator changes a group membership, the directory writes a link row. When an administrator changes an access control list, the directory writes a security descriptor. Transaction logs record the change before it is committed to the main file.

This structure has consequences for backups. A consistent backup must include the database and its log files. Windows Server Backup includes a writer that understands AD DS and produces a usable image. A file-level copy of `ntds.dit` while the server is running is not a reliable backup.

Database size also behaves differently from a typical application database. Deleting objects does not necessarily shrink the file. The space is marked reusable. Offline defragmentation can reclaim it, but that operation requires downtime and should be planned carefully.

> [!warning]+ Protect database backups
>
> A backup of a domain controller contains credential material. Store it encrypted, restrict access, and test restores in an isolated lab. Never place a backup on a shared folder that ordinary users can read.

### 12.1 How global catalog replication stays bounded

A global catalog server holds a partial replica of every domain. If it held every attribute of every object, replication volume would be enormous. The partial attribute set solves this problem by limiting the attributes that cross domain boundaries.

Attribute selection is a trade-off. Adding an attribute makes forest-wide searches more useful but increases replication traffic and storage. Removing an attribute may break an application that assumed it was present. Any change to the partial attribute set replicates to every global catalog server in the forest.

## 13. A worked lab scenario

A synthetic lab forest has a root domain `lab.example.com` and a child domain `emea.lab.example.com`. The lab has two domain controllers in the root domain and one in the child domain. One root domain controller is a global catalog server.

The lab exercises are as follows.

1. Verify DNS SRV records for LDAP and Kerberos in both domains.
2. Confirm that the global catalog responds on port 3268 from a client in the child domain.
3. Search for a user by display name against the global catalog and observe that the result includes objects from both domains.
4. Request an attribute that is not in the partial attribute set and observe that the global catalog cannot return it.
5. Query the object's home domain directly and retrieve the attribute.
6. Stop the global catalog role temporarily and observe logon behaviour for a user who relies on universal groups.

This sequence teaches the practical difference between a full domain replica and a partial forest replica. It also shows why global catalog availability matters during logon.

## 14. Operational procedures

Regular health checks keep domain controllers reliable.

- Run `dcdiag /v` on each domain controller and review test results.
- Run `repadmin /replsummary` to see replication success rates.
- Check that required services are running.
- Confirm DNS registration after network changes.
- Monitor free disk space on the volume that holds the database.
- Review security events for failed logons and privileged changes.
- Confirm that time synchronisation is working.

Each check should have a documented expected result. A check without an expected result produces data but no decision.

## 15. Failure analysis

When a client cannot sign in, determine whether the problem is discovery, network reachability, authentication, or authorisation. A missing SRV record breaks discovery. A firewall rule can block port 88 or 389. Clock skew breaks Kerberos. A missing global catalog can break universal group expansion.

When LDAP searches fail, check the port. Port 389 reaches the directory. Port 3268 reaches the global catalog. Using the wrong port may produce an empty result or a referral rather than an error.

When replication fails, check site links and network connectivity. A domain controller that is isolated may still accept changes locally, but those changes will not reach other servers until connectivity returns.

## 16. Comparison of server roles

| Role | Database content | Accepts writes | Typical placement |
|---|---|---|---|
| Writable domain controller | Full domain plus configuration and schema | Yes | Main sites |
| Global catalog server | Full own domain plus partial forest replica | Yes for own domain | Sites needing forest search |
| Read-only domain controller | Read-only domain replica | No | Branch offices |
| Application partition server | Application-specific data | Depends on partition | Selected servers |

The table shows that roles can be combined. A server may be a writable domain controller and a global catalog server at the same time. A read-only domain controller may also host a global catalog replica.

## 17. Practice exercises

1. List all SRV records for the lab domain and identify the target servers.
2. Query the global catalog on port 3268 and compare the results with a query on port 389.
3. Confirm which domain controllers hold the global catalog role.
4. Create a synthetic user with a universal group membership and verify logon with and without a reachable global catalog.
5. Review a `dcdiag` report and explain each passing test.

Use only synthetic identities and isolated virtual machines. Do not connect the lab to a production network.

## 19. Kerberos and the domain controller

The KDC on a domain controller is the centre of Kerberos authentication. When a client requests a ticket-granting ticket, the KDC reads the account object from the directory database. It checks whether the account is enabled, whether the requested encryption types are supported, and whether the supplied pre-authentication data is valid. It then constructs a ticket that contains the client identity, group information, and a session key.

When the client requests a service ticket, the KDC reads the service principal name to find the service account. It encrypts the service ticket with that account's long-term key. The client cannot read the ticket content. It simply presents the ticket to the service. The service decrypts it and verifies the authenticator. The full exchange is described in [[25-KDC-AS-and-TGS]] and [[34-TGS-REQ-and-TGS-REP]].

This design explains two operational facts. First, a domain controller must be reachable during initial sign-in and service ticket requests. Second, the service itself does not need to contact the domain controller for every connection, though Windows services often validate the privilege attribute certificate. See [[30-PAC]].

### 19.1 Service tickets and service accounts

A service ticket is encrypted for a specific service account. If the service uses a user account as its service account, the account's password determines the long-term key. If the service uses the computer account, the machine password determines the key. Both are managed by the directory.

Duplicate service principal names cause problems. If two accounts hold the same SPN, the KDC may encrypt the ticket for the wrong account. The service then cannot decrypt the ticket. See [[29-SPN]].

## 20. Monitoring and auditing

Domain controllers generate several useful event logs.

- Directory Service events report replication problems and database errors.
- Security events report logons, account changes, and privileged group changes.
- DNS events report registration and zone issues.
- System events report service failures.

Collect these logs centrally. Define alerts for failed logons at high volume, changes to privileged groups, replication failures, and service stops. Retention should support incident investigation.

> [!note]+ Audit limits
>
> Logging every LDAP query is not practical in a large environment. Focus on high-value changes and anomalous patterns. A snapshot of normal query volume makes anomalies visible.

## 21. Design review questions

Before changing a domain controller topology, answer these questions in writing.

1. How many domain controllers serve each site, and what happens if one fails?
2. Which servers hold the global catalog role, and can users reach one during logon?
3. Which servers hold flexible single master operation roles, and are they healthy?
4. How are backups protected and tested?
5. Who may log on interactively to a domain controller?
6. What is the time synchronisation source for each server?
7. How are LDAP signing and channel binding configured?
8. How are replication failures detected and escalated?

A design that cannot answer these questions is incomplete. Write the answers down and review them after every major change. This habit prevents the slow drift that makes environments hard to secure.

## 22. Where to go next

The domain controller is only one part of the identity infrastructure. The schema that defines the objects is covered in [[06-Schema-and-Object-Attributes]]. The naming contexts that determine which data lives where are covered in [[15-Naming-Contexts]]. Replication between servers is covered in [[13-Replication]]. The special roles that must not be absent are covered in [[14-FSMO-Roles]]. Together these notes explain how a domain controller is more than a server with a role installed.

A learner should finish this note able to answer three questions. Where does a client find a domain controller? What data does a global catalog hold? Why does logon depend on a reachable global catalog in some forests? If any answer is unclear, revisit the DNS and global catalog sections before moving on.

## 23. Summary

A domain controller hosts the directory database and the KDC and is discovered through DNS service records. A global catalog server adds a partial replica of all forest domains for forest-wide search and universal group expansion. Ports 3268 and 3269 serve the global catalog. Read-only domain controllers reduce risk in exposed locations. Resilience, placement, and protection of these servers are central to directory security.

## References

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
- [Planning domain controller placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-domain-controller-placement) — Microsoft. Accessed 2026-11-27.
- [Searching in Active Directory Domain Services](https://learn.microsoft.com/en-us/windows/win32/ad/searching-in-active-directory-domain-services) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Kerberos authentication overview in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) — Microsoft. Accessed 2026-11-27.
