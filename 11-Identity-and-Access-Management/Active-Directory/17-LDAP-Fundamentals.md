---
title: LDAP Fundamentals
module: Identity and Access Management
category: Active Directory
difficulty: Beginner
tags:
  - active-directory
  - ldap
  - protocol
  - bind
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn - Searching in Active Directory Domain Services
  - Microsoft Learn - Search Filter Syntax
  - Microsoft Learn - MS-ADTS specification
---

# LDAP Fundamentals

> [!info]+ Key idea
>
> LDAP is a client-server protocol for reading and changing directory entries. AD DS exposes LDAP on port 389 and LDAPS on port 636. Every LDAP session has a bind, one or more operations, and an unbind.

## 1. What LDAP does

The Lightweight Directory Access Protocol is the standard way applications talk to a directory. A client opens a connection to a server, authenticates with a bind operation, sends requests such as search or modify, and receives responses with result codes. When finished, the client sends an unbind.

LDAP is a protocol, not a product. AD DS implements it. Many other directories implement it too. Because the protocol is standard, a tool written for one directory often works with AD DS after the naming conventions are adjusted.

Messages are encoded using Basic Encoding Rules, a binary format. Users rarely see the encoding because tools present it as text. Learning the logical operations is more useful than learning the byte layout.

> [!note]+ Ports
>
> Cleartext LDAP uses port 389. LDAPS uses port 636. The global catalog uses 3268 and 3269. Kerberos uses port 88. DNS uses port 53.

```mermaid
flowchart TD
  A["Client resolves domain controller through DNS"] --> B["Client opens LDAP connection on port 389"]
  B --> C["Client sends bind request with identity"]
  C --> D["Server returns bind result"]
  D --> E["Client sends search with base scope filter and attributes"]
  E --> F["Server evaluates filter against the directory tree"]
  F --> G["Server returns matching entries and a result code"]
  G --> H["Client sends unbind and closes the connection"]
```

The diagram shows a complete LDAP query flow. The client discovers a server through DNS, binds, searches, receives results with a result code, and closes the session. Each step is a separate protocol operation. A failure at any step produces a different symptom, which is why the flow is useful during troubleshooting.

## 2. Core operations

The protocol defines several operations.

1. Bind establishes the identity of the client. A simple bind sends a name and password. A SASL bind can use stronger mechanisms.
2. Search retrieves entries that match a filter.
3. Add creates an entry.
4. Delete removes an entry.
5. Modify changes attribute values.
6. Modify DN renames or moves an entry.
7. Compare tests an attribute value without returning it.
8. Extended request carries optional features such as StartTLS.
9. Unbind closes the connection.

Every response carries a result code. Success is only one possible value. Applications must check result codes rather than assuming that an empty result means success.

## 3. A first LDAP session

Purpose: bind to a lab domain controller and read the Root DSE.

Prerequisites: Python 3.10 or later and the `ldap3` package.

Installation: `python -m pip install ldap3`.

```python
from ldap3 import Server, Connection, BASE

server = Server("dc01.lab.example.com")
conn = Connection(server, auto_bind=True)
print("bound:", conn.bound)
conn.search(search_base="", search_filter="(objectClass=*)", search_scope=BASE,
            attributes=["rootDomainNamingContext"])
print(conn.entries[0].entry_to_json())
conn.unbind()
```

Explanation: `Server` names the target. `Connection` with `auto_bind` performs the bind immediately. The search reads the Root DSE with base scope. The last line closes the connection. Expected output format is a boolean and a JSON-like entry.

Error handling: a bind error means anonymous binding is disabled or the server is unreachable. Configure a read-only account in the lab and use an environment variable for its credential.

Security considerations: never send a real password over an unsigned connection. Use TLS for any environment that matters.

Limitations: the example uses cleartext LDAP only because the lab permits it. Testing: confirm that the returned naming context matches the domain name.

## 4. Security analysis

LDAP exposes directory data to any client that can reach the port. Without signing or TLS, credentials and query results travel in cleartext. Anonymous binds may expose large parts of the directory.

Controls include enforcing signing and channel binding, disabling anonymous binds where possible, restricting network access to domain controllers, and monitoring query volume. See [[22-LDAPS-StartTLS]] and [[23-LDAP-Signing-and-Channel-Binding]].

Residual risk remains because applications need directory access. Narrow service accounts and query limits reduce the impact of a compromise.

## 5. Common mistakes

1. Treating LDAP as encrypted by default.
2. Ignoring result codes.
3. Requesting all attributes when only two are needed.
4. Using subtree scope at the domain root for routine queries.
5. Confusing DN escaping with filter escaping.

## Deep dive: how the Lightweight Directory Access Protocol is implemented

The directory service does not expose the Lightweight Directory Access Protocol as a single setting. It is implemented through several cooperating mechanisms. Each mechanism has its own storage, its own management interface, and its own failure modes. Understanding those mechanisms is what separates a descriptive understanding from an operational one.

LDAP is a client-server protocol. A client opens a connection, performs a bind, sends operations such as search or modify, and receives result codes. Messages are encoded with Basic Encoding Rules. AD DS listens on port 389 for LDAP and 636 for LDAPS. The protocol itself does not provide confidentiality unless TLS is used.

A useful mental model is to separate the control plane from the data plane. The control plane is where administrators define rules and where the domain controllers exchange metadata. The data plane is where clients and services consume the result. A fault in the control plane often appears later as a confusing data plane symptom. This is why administrators are asked to check replication and DNS before they investigate an application error.

> [!note]+ Reading the implementation from logs
>
> Directory logs describe operations in terms of the underlying mechanism rather than the friendly name in a management console. Learning the vocabulary of the implementation makes logs far easier to interpret.

## Worked lab scenario

The following scenario uses only synthetic identities in an isolated lab domain. It is designed to expose cause and effect rather than to reproduce a production environment.

1. Establish a baseline. Record the current state of the Lightweight Directory Access Protocol with a read-only command and save the result in a lab folder.
2. Make one deliberate change. Change only one setting so that the effect can be attributed to that change.
3. Observe the result from a client. Use the client's perspective, because that is how users experience the directory.
4. Observe the result from a domain controller. Compare the server view with the client view.
5. Reverse the change and confirm that the environment returns to the baseline.

Use a raw LDAP client in the lab to bind, read the Root DSE, perform a search, and close the connection. Observe the result code for each operation.

This sequence teaches a habit that matters more than any single command. Change one thing, observe, and record. A learner who follows this habit can debug unfamiliar problems without guessing.

## Operational checklist

Routine administration of the Lightweight Directory Access Protocol benefits from a fixed checklist. A checklist removes the need to remember steps under pressure and produces evidence that work was performed.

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

Failures around the Lightweight Directory Access Protocol rarely announce their cause directly. Work from the dependencies toward the symptom.

If a bind fails, check the credentials and the signing requirement. If a search returns nothing, check the base, scope, and filter.

Start with the simplest explanation. A name that cannot be resolved, a clock that has drifted, or a service that has stopped explains more incidents than a subtle protocol defect. Once the simple causes are eliminated, move to replication state and access control. Keep a written record of what was checked, because repeated checks waste time during an incident.

## Comparison with related concepts

| Concept | Scope | Primary purpose | Common confusion |
|---|---|---|---|
| the Lightweight Directory Access Protocol | Application protocol | Read and write directory data | People assume LDAP includes encryption by default |
| Forest | Security boundary | Complete trust unit | Often mistaken for a domain boundary |
| Domain | Replication and realm boundary | Management unit | Often mistaken for a security boundary |
| Organisational unit | Container inside a domain | Delegation and policy | Often mistaken for a security group |

The table places the Lightweight Directory Access Protocol beside the structures that surround it. A concept is understood when a learner can say which layer it belongs to and which layer it is not.

## Practice exercises

1. Explain the Lightweight Directory Access Protocol in three sentences without using an acronym that has not been defined.
2. Perform the read-only baseline command and annotate every field in the output.
3. Make one controlled change and describe which dependency must be healthy for it to take effect.
4. Induce one common failure in the lab and write down the exact error that appears.
5. Teach the concept to another learner and record the questions they ask.

List four LDAP operations and describe what each does.

Use synthetic identities and isolated virtual machines for every exercise. Do not connect the lab to a production network and do not reuse real credentials.

## Security analysis in depth

Every directory feature has two sides. It exists to make administration possible, and it creates a surface that an attacker may use. For the Lightweight Directory Access Protocol, the useful side is described above. The risky side deserves its own analysis.

The assets are the data and the control over the data. An attacker who changes the Lightweight Directory Access Protocol can alter authentication results, authorisation decisions, or the configuration that clients receive. The trust boundary sits wherever a less trusted party can submit a request that affects the feature. In most directory designs that boundary is the network path between a client and a domain controller, plus the administrative path through delegated groups.

Common threats include information disclosure through broad reads, tampering through excessive delegated rights, denial of service through expensive requests, and elevation of privilege through misplaced trust. Defences include least privilege, transport protection, auditing, and topology limits. No single defence is sufficient. A layered approach assumes that one control will fail and keeps the damage small.

Residual risk remains because directory administration must be delegated to be usable. The practical answer is to make delegation narrow, make changes visible in logs, and review access on a schedule.

## Command reference with explanations

A short command reference helps a learner move from theory to practice. The commands below are read-oriented and safe to run in the lab.

| Command | Purpose | What to look for |
|---|---|---|
| Get-ADForest | Forest-wide inventory | Root domain, domains, role holders |
| Get-ADDomain | Domain inventory | DNS root, SID, role holders |
| Get-ADRootDSE | Server metadata | Naming contexts and supported capabilities |
| repadmin /replsummary | Replication health | Failures and stale servers |
| dcdiag /v | Domain controller health | Failed tests |
| Get-ADTrust | Trust inventory | Direction and type |
| Get-ADReplicationSite | Site topology | Site names and links |

Before running any command, confirm that the target is the lab. Read-only commands still reveal internal information. When a command produces an error, read the full message rather than the dialog title. Directory errors usually name the missing object, the denied right, or the unreachable server.

## Review questions with answers

Question one: which layer owns the Lightweight Directory Access Protocol? Answer: identify whether the structure is forest-wide, domain-wide, or contained inside an organisational unit. The layer determines who may change it and where the change replicates.

Question two: what breaks if the feature is unavailable? Answer: name the client operation that depends on it and the visible symptom. A good answer mentions discovery or authentication before application behaviour.

Question three: how is a change verified? Answer: read the state before and after, from both a client and a domain controller, and record the result.

Question four: which control limits abuse? Answer: name at least one least-privilege control and one detection control.

Question five: what is the most common misconfiguration? Answer: describe the mistake in terms of scope, naming, or dependency rather than a specific command typo.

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

Before a change affecting the Lightweight Directory Access Protocol, answer these questions.

1. What is the exact scope of the change, and is that scope written down?
2. Which systems depend on the current state?
3. Is there a tested rollback path?
4. What observation will prove that the change succeeded?
5. Which log entries will record the change?
6. Who reviews the result after replication has settled?

If any answer is missing, the change is not ready. A decision checklist is not bureaucracy; it is the difference between a controlled change and an outage.

## Extended worked example

A second example shows the same principle from the client side. The following PowerShell snippet is illustrative and not tested. It reads state and prints a short report. Use synthetic names and run it only in the lab.

```powershell
Import-Module ActiveDirectory
$Target = "lab.example.com"
$Report = [ordered]@{
    Domain    = (Get-ADDomain -Identity $Target).DNSRoot
    Forest    = (Get-ADForest).Name
    Context   = (Get-ADRootDSE).rootDomainNamingContext
    Roles     = (Get-ADDomain -Identity $Target).PDCEmulator
}
$Report.GetEnumerator() | ForEach-Object {
    "{0}: {1}" -f $_.Key, $_.Value
}
```

Explanation: the script builds an ordered map of four facts and prints them as labelled lines. Each fact comes from a different cmdlet, which mirrors the way a real investigation assembles evidence from several sources. Expected output format is four labelled lines. If a command fails, the map still prints the values that were read before the failure.

Security considerations: the report reveals internal names. Store it in the lab and do not paste it into public documents. Testing: compare the printed values with the values in this note's examples.

## Common misconceptions

- Misconception one: the feature is configured in one place. In practice, metadata and data are often stored separately and must agree.
- Misconception two: a successful command proves the design is correct. A command proves only that one operation succeeded at one moment.
- Misconception three: replication will fix any inconsistency. Replication propagates both correct and incorrect changes.
- Misconception four: a graphical console shows the whole state. Consoles hide attributes and apply filters.
- Misconception five: an error message names the root cause. Error messages usually name the first failed dependency.

Each misconception leads to a specific troubleshooting mistake. Recognising the pattern saves time during an incident.

## Further practice

Extend the lab exercise by changing one variable at a time. Record the result after each change. Try to predict the outcome before running the command. When the prediction is wrong, write down why.

Read the logs generated by the exercise. Logs are the bridge between the conceptual model and the actual behaviour of the service. A learner who reads logs early develops intuition faster than one who relies only on console output.

## Where this fits in the identity flow

Identity systems are layered. DNS publishes where services run. the Lightweight Directory Access Protocol contributes one part of the identity or policy data that those services consume. Kerberos provides authentication, LDAP provides directory access, and authorisation decisions use the resulting security identifiers. A defect at one layer surfaces at another layer, which is why a broad mental model is valuable.

See [[18-LDAP-Directory-Structure]] for the tree and [[22-LDAPS-StartTLS]] for transport protection.

A reader who can connect this note to the adjacent notes has moved from memorising facts to understanding the system. That is the goal of the module.



## Additional considerations for large environments

Small labs hide problems that appear at scale. A domain with one domain controller and ten users behaves predictably. A forest with dozens of domains and thousands of domain controllers does not. Several effects deserve attention.

The first effect is replication latency. A change made on one server takes time to reach the others. During that interval, different users may see different answers. A password changed at one site may not yet be accepted at another. A group added on one server may not be visible in a ticket issued by a different server. Good design places frequently used servers close to users and keeps replication paths healthy.

The second effect is query cost. A filter that is fast on a small directory may be slow on a large one. Unindexed attributes require many comparisons. Ancestry matching with a high fan-out can consume significant processor time. Applications should request only the attributes they need and use the narrowest useful base.

The third effect is administrative drift. Over time, delegations accumulate, groups gain nested members, and exceptions become permanent. A control that was correct on the day it was deployed may no longer reflect the organisation. Regular review is the only practical response. A review should compare the documented design with the live state and record every difference.

> [!note]+ Evidence over memory
>
> An environment is understood through recorded evidence, not through recollection. Keep a current inventory of domains, domain controllers, role holders, delegated rights, and trusts.

## Investigation workflow

A structured workflow makes troubleshooting repeatable. The steps below apply to most directory problems, regardless of the specific feature.

1. Define the symptom precisely. State which user, which client, and which operation failed.
2. Record the exact error. A result code or event identifier is more useful than a paraphrase.
3. Establish the scope. Determine whether one user, one client, one site, or the whole environment is affected.
4. Check the dependency chain in order. DNS, network reachability, time, service health, replication, and permissions precede application behaviour.
5. Compare working and failing cases. The difference between them usually points to the cause.
6. Make one change at a time and observe the result.
7. Record the finding and update the inventory if the live state differed from the documented state.

This workflow is deliberately boring. Boring workflows produce consistent results. A learner who follows it will solve unfamiliar problems faster than one who relies on intuition.

## Threat scenarios to consider

Several scenarios recur in identity environments. Each one begins with a valid capability that has been misused.

- A delegated administrator grants rights to a group that contains more members than intended. The fix is a narrower delegation and a membership review.
- A service account holds duplicate names with another account. The KDC selects the wrong key and authentication fails. The fix is unique registration and an audit.
- A stale domain controller continues to answer queries after replication fails. Users receive old group data. The fix is replication health monitoring.
- A legacy client cannot use modern security settings. An administrator disables the requirement globally. The fix is isolation of the client and a migration plan.
- A time source drifts. Many authentications fail at once. The fix is a defined and monitored time hierarchy.

Each scenario illustrates the same lesson. A security control is only as strong as the operational discipline behind it.

## Verification checklist

Before concluding that a directory task is complete, verify all of the following.

1. The intended object or setting exists with the expected name.
2. The change is visible from at least two domain controllers.
3. A client can observe the expected behaviour.
4. No unexpected error appears in the relevant event log.
5. The result was recorded in the lab notes.
6. The change did not affect objects outside the intended scope.

A task that passes these checks is finished. A task that passes only the first check is unproven.

## Connecting the topic to security governance

Directory features do not exist in isolation from governance. Identity data supports audits, access reviews, and incident response. A design that is difficult to inspect is also difficult to govern.

Keep naming consistent. A naming convention makes reports readable and automation reliable. Keep ownership explicit. Every group, service account, and delegated right should have a named owner. Keep changes visible. Logging and retention turn a configuration history into evidence.

When an incident occurs, these habits pay off. An investigator can answer who changed a setting, when it changed, and which systems were affected. Without them, the investigation becomes a reconstruction exercise with incomplete data.

## Final practice suggestion

Return to the worked example in this note and repeat it from memory. Then explain it to another learner without looking at the commands. When the explanation is clear, read the official references listed below and note any point where the documentation is more precise than this note. That habit keeps the knowledge current as products change.

## 6. Summary

LDAP is a standard client-server protocol for directory access. A session consists of a bind, operations, and an unbind. Search is the most common operation. Result codes must be checked. Security depends on TLS, signing, and least privilege.

## References

- [Searching in Active Directory Domain Services](https://learn.microsoft.com/en-us/windows/win32/ad/searching-in-active-directory-domain-services) — Microsoft. Accessed 2026-11-27.
- [Search Filter Syntax](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax) — Microsoft. Accessed 2026-11-27.
- [MS-ADTS specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Global catalog](https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog) — Microsoft. Accessed 2026-11-27.
