---
title: In-Scope and Out-of-Scope Assets
aliases:
  - Asset Boundaries
  - In Scope and Out of Scope
tags:
  - penetration-testing
  - rules-of-engagement
  - scope
  - assets
type: concept
category: Core Rules of Engagement
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# In-Scope and Out-of-Scope Assets

> [!info]+ Key idea
>
> In-scope assets are the exact systems a test may touch. Out-of-scope assets are everything else, including shared infrastructure, providers, discovered hosts, and third parties. Write both lists with technical identifiers and treat silence as exclusion.

> [!warning]+ Authorization boundary
>
> Only isolated lab assets or systems with written permission may be tested. A host that appears in a certificate, a redirect, or a scan result is not in scope until the written document is changed.

---

## Why Asset Boundaries Matter

An engagement fails at the boundary more often than it fails at the technical work. A tester can produce excellent findings and still cause a serious incident by touching one system that was never approved. Asset boundaries exist to prevent that outcome. They translate a general business intention into a list that a scanner, a proxy, and a human can all follow.

The problem is that a modern environment does not look like a list. It looks like a web of dependencies. A web application calls an API. The API reads a database. The database runs on a virtual machine. The virtual machine shares a host with other tenants. The domain name is registered through a registrar. Email alerts pass through a provider. Each of these elements has an owner, and the client may own only a few of them. A boundary that ignores this web will be crossed accidentally.

This note explains how to classify assets, how to write inclusions and exclusions, and how to handle the cases that commonly cause trouble. It builds on [[Scope-Definition]], which explains the scope statement as a whole.

---

## Fundamentals: Classifying Assets

### Asset categories

A tester starts by sorting the environment into categories. Each category has a natural identifier and a natural owner.

| Category | Natural identifier | Typical owner | Boundary risk |
|---|---|---|---|
| Network ranges | CIDR notation | Network team | Ranges broader than intended |
| Individual hosts | Address or hostname | System owner | Shared hosting with other tenants |
| Domains and subdomains | Fully qualified domain name | Domain owner | Undiscovered or newly created names |
| Web applications | Base URL | Application owner | Redirects to other hosts |
| APIs | Host, base path, methods | API owner | Multiple versions and undocumented endpoints |
| Databases | Connection endpoint and name | Data owner | Replicas and backups outside the list |
| Cloud resources | Account, subscription, tags | Cloud team | Auto-scaling and managed services |
| User endpoints | Device identifier | Endpoint team | Personal devices in a bring your own device program |
| Physical spaces | Site name and area | Facilities team | Shared buildings and public areas |
| People | Named roles or groups | Human resources and legal | Consent and privacy duties |

### What in scope means

An asset is in scope only when three conditions hold at once. It appears in the written scope document, the document is currently valid, and the activity planned against it is permitted. An asset can be in scope for service enumeration but out of scope for exploitation. An asset can be in scope during one window and out of scope outside it. Scope is therefore a set of conditions, not a permanent label.

### What out of scope means

Out of scope means do not touch. It does not mean ignore as evidence. A tester may record that an out-of-scope asset exists, because that observation can be important to the client. The tester does not probe it, scan it, authenticate to it, or send it crafted traffic. Recording an observation is passive and safe. Acting on it is not.

The distinction matters in reporting. A finding that a production database is reachable from the lab may be valuable, but the tester reports it based on passive evidence only. To confirm it actively would require permission. [[Testing-Boundaries]] explains how to act when an observation suggests a broader problem.

---

## Core Theory: Ownership Layers and Shared Infrastructure

### The layer model

Every technical asset can be viewed as a stack of layers. A web application runs on a runtime, which runs on an operating system, which runs on a virtual machine, which runs on a hypervisor, which sits in a data center. Each layer may have a different owner. The client may own the application and the virtual machine, while a provider owns the hypervisor and the data center.

Scope must state which layers are included. Testing the application with HTTP requests is a different permission from testing the operating system with local commands. Testing the virtual machine is different from testing the hypervisor. A tester who gains a shell on a virtual machine and then probes the hypervisor has crossed a layer boundary, even though the hardware is physically connected. [[Cloud-Provider-Restrictions]] covers provider-owned layers in detail.

### Shared hosting

Shared hosting is the most common source of accidental boundary crossing. In a shared environment, many customers use the same physical server or the same container platform. A port scan of the host address touches the platform, not just the client's application. A vulnerability in a neighboring tenant can affect the client, but testing that neighbor is not permitted.

The safe rule is to scope shared environments by application identity, not by host address. Use the hostname or the URL, and avoid scanning the underlying address. If the client insists on host-level testing, the hosting provider must approve it and the window must account for other tenants. Many providers forbid this outright. [[Third-Party-Infrastructure]] discusses the general problem.

### The default exclusion rule

Anything not listed is excluded. This rule handles all edge cases without a special clause. If a new subdomain is discovered, it is excluded. If a backup server is found in a configuration file, it is excluded. If an API endpoint appears in traffic, it is excluded. The tester records each discovery and requests a written change if testing it is needed.

The rule also protects against stale scope. An address that was once in scope but has been reassigned remains in the document until someone removes it. A tester who checks only the document may test the new owner's system. Good practice adds an expiry date to every scope entry and requires reconciliation before each engagement.

---

## Technical Internals: Writing Inclusions and Exclusions

### Writing inclusions precisely

Network inclusions use CIDR notation. A single host uses a `/32` prefix in IPv4 or a `/128` prefix in IPv6. A small lab network may use a `/24` prefix, but the tester should confirm that every address in that range belongs to the client. Private ranges are defined in RFC 1918, documentation ranges in RFC 5737, and the `.test` suffix in RFC 2606. These reserved values are ideal for examples and labs.

Hostnames should be fully qualified. A short name such as `web` is ambiguous because it depends on the resolver's search suffix. A fully qualified name such as `lab.example.test` has one meaning. The tester should also record the address to which the name resolves at the time of scoping, because a name can be changed later.

Application inclusions state the scheme, host, port when nonstandard, and base path. `https://lab.example.test/` is precise. `the lab site` is not. API inclusions state the version and the permitted methods. A scope that lists `https://api.example.test/v1/` with GET and POST does not permit PUT or DELETE. This level of detail prevents accidental data modification.

### Writing exclusions precisely

Exclusions repeat the same precision as inclusions. A good exclusion list contains the following categories.

- Infrastructure that supports the target but is owned by a provider or a shared tenant.
- Management interfaces such as out-of-band controllers and hypervisor consoles.
- Production systems when the engagement is limited to a staging copy.
- Third party services reached through integration, such as payment gateways or identity providers.
- Backup and archival systems unless specifically approved.
- Address ranges adjacent to the target that belong to other owners.
- Any asset discovered during the test but not listed in the original scope.

A useful safety net is a broad exclusion that overrides a broad inclusion. For example, if the scope lists `192.168.56.0/24` but only two hosts are intended, add an explicit exclusion for the rest of the range. The override rule must be stated clearly: exclusions win over inclusions.

### Representing both lists

The illustrative document below shows how inclusions and exclusions appear together. It contains no real private data.

```text
Asset boundary version 2.0 dated 2026-11-26
Override rule: exclusions take precedence over inclusions

Included networks:
  192.168.56.10/32
  192.168.56.20/32

Included applications:
  https://lab.example.test/
  https://api.example.test/v1/ methods GET and POST

Excluded:
  192.168.56.1/32 host interface
  192.168.56.0/24 except the two included hosts
  any address outside 192.168.56.0/24
  any subdomain not listed above
  any management interface
  any third party service
```

---

## Mermaid: Asset Boundary Decision

The diagram shows how a tester decides whether an observed asset may be touched. The decision is made for each proposed action, not once for the whole engagement.

```mermaid
flowchart TD
  A["Observed asset"] --> B{"Name or address in included list"}
  B -->|No| C["Treat as out of scope and record only"]
  B -->|Yes| D{"Matches an exclusion"}
  D -->|Yes| E["Treat as out of scope and record only"]
  D -->|No| F{"Activity is permitted"}
  F -->|No| G["Do not perform that activity"]
  F -->|Yes| H{"Document version current"}
  H -->|No| I["Stop and request renewal"]
  H -->|Yes| J["Proceed and log the action"]
```

The order of checks matters. An asset that matches an exclusion is out of scope even if it also appears in the included list. A permitted activity is not enough on its own if the document has expired. Each check is cheap and should be done every time.

---

## Historical Context and Standards

Asset boundaries became prominent when testing moved from small networks to large enterprises. Early tests often used broad ranges because the client owned the whole address block. As organizations moved to shared hosting and public cloud, the assumption that an address belongs to one owner stopped being true. Standards and provider policies responded by requiring more precise asset identification.

NIST SP 800-115 asks testers to identify the systems that will be assessed during planning. OWASP WSTG requires agreed scope before testing web applications. Cloud providers publish permitted service lists that act as an additional boundary above the client's list. AWS, for example, publishes a penetration testing policy with permitted services and prohibited activities. Microsoft publishes a unified rules of engagement document for security testing of its online assets. These provider rules are third-party boundaries that the client cannot override.

The practical result is that a modern scope statement is a set of intersecting boundaries. An asset must be included by the client, not excluded by the client, permitted by the provider, and reachable without affecting another tenant. Only then may testing begin.

### Comparison of boundary styles

| Style | Best used for | Main risk |
|---|---|---|
| Address only | Isolated lab or dedicated server | Misses dependencies and shared hosting |
| Hostname only | Shared web hosting | Name can change or resolve unexpectedly |
| Application URL only | Single web application | Redirects and APIs cross the boundary |
| Cloud tags only | Auto-scaling environments | Missing or incorrect tags |
| Combined with exclusions | Real engagements | Requires careful review |

The combined style is the only one that handles the general case. It uses several identifiers and a single override rule.

---

## Legal and Contractual Basis for Exclusions

Exclusions are not a matter of tester preference. They usually reflect a legal or contractual fact. Understanding why an exclusion exists helps a tester resist the temptation to widen it.

The first common source is ownership. If the client rents infrastructure from a provider, the client cannot authorize tests of the provider's layer. The exclusion appears because the client lacks the right to permit the activity. The second source is law. Some systems hold regulated data, such as health records or payment card data, and intrusive testing may require additional controls or notices. The client may exclude them from a general test and handle them in a separate, more tightly governed exercise. The third source is operational risk. A system may be too fragile or too important to test during a given window. The exclusion is a risk decision by the owner.

The fourth source is third-party consent. A system may be used by customers, partners, or suppliers who did not agree to be tested. Even when the client owns the system, testing can generate traffic that reaches those parties. An exclusion protects them. The fifth source is scope economy. A bounded test produces better findings because the team spends its time on the agreed target. Adding systems mid-engagement without adjusting the plan often reduces quality.

A tester should ask the client to state the reason for a major exclusion when the reason affects technique choice. If a production database is excluded because of fragility, the tester may suggest testing a restored copy instead. If it is excluded because of regulation, the tester must respect that and not propose workarounds. The point is to understand, not to negotiate around a boundary.

### When an exclusion conflicts with an inclusion

Conflicts happen. A hostname appears in the included list, and its address appears in the excluded range. Or a cloud tag includes a resource that the client also listed as excluded. The professional rule is that exclusions win. This rule should be written in the document, but even without it, the safer interpretation is to avoid the asset. A tester who touches a conflicting asset because one list seemed more specific has chosen the risky path.

Record the conflict and ask for clarification. The client may issue a corrected version. Until then, do not test the asset. This is a case where a short pause protects everyone. [[Scope-Change-Request-Template]] provides a structure for the clarification.

---

## Handling Discoveries During a Test

Discovery is the normal output of reconnaissance. Each new item creates a decision. The tester follows a repeatable process.

1. Record what was observed, where it was observed, and when.
2. Classify it by asset category and by owner if the owner is known.
3. Compare it with the included and excluded lists.
4. If it is not included, take no further technical action.
5. Decide whether the observation is itself a finding worth reporting.
6. Send a written change request if testing the asset is needed.
7. Wait for written approval before acting.

The seventh step is the one that testers most often want to skip. The discovery is frequently the most interesting part of the engagement. An exposed admin interface or an undocumented API may be exactly the weakness the client hoped to find. But a finding based on passive observation is still useful. It tells the client where to look next. A finding based on unauthorized active testing can destroy trust and create legal exposure.

### Evidence from out-of-scope assets

Evidence rules apply to out-of-scope observations as well. Record only what is needed to describe the observation. A screenshot of a page title may be enough. Do not download files, copy data, or capture credentials from an out-of-scope asset. Apply the classification rules from [[Data-Handling-and-Privacy]] and the sharing labels from FIRST Traffic Light Protocol version 2.0. The four labels are red, amber, green, and clear, with amber plus strict available when sharing must stay inside one organization.

### Communicating a discovery

A short message to the client contact is usually sufficient. It states the observed asset, the source of the observation, the current scope status, and the question of whether to include it. It avoids technical detail that would require active testing to obtain. The message goes through the agreed communication channel, not through a personal account. [[Communication-and-Escalation]] covers the channel rules.

---

## Worked Scenarios

### Scenario one: the shared host

A client asks for a web assessment of an application at a shared hosting address. The scope lists the hostname but not the address. A tester considers scanning the address to find other services. That would touch the hosting platform and possibly other tenants. The correct action is to test only the hostname through HTTP and to record the shared hosting observation. If host-level testing is required, the provider must approve it in writing.

### Scenario two: the backup replica

A tester reads a configuration file on an in-scope application server and finds a database connection string pointing to a replica host. The replica is not listed. The tester records the hostname as evidence of a potential data exposure. The tester does not connect to the replica. A scope change request is sent if the client wants that checked. This pattern keeps the finding while respecting the boundary.

### Scenario three: the acquired subdomain

During an engagement, the client acquires a company and its domain. The new domain appears in DNS near the in-scope domain. Nobody updates the scope. The tester notices the change and asks for a written decision. Until the decision arrives, the new domain stays out of scope. Acquisition does not transfer testing permission automatically.

### Scenario four: the expired entry

A standing scope lists an address used by a lab in the previous quarter. The address has been reassigned to a different department. The tester checks the current inventory before testing and finds the mismatch. The entry is removed and no traffic is sent. This is why reconciliation matters more than the document's age.

---

## Five Depth Levels Applied to Assets

1. Fundamentals. In-scope assets are listed and out-of-scope assets are everything else. The rule of default exclusion removes ambiguity.
2. Core theory. Assets sit in layers with different owners. Shared infrastructure creates duties to third parties. Exclusions override inclusions.
3. Technical internals. Use CIDR notation, fully qualified names, exact URLs, API methods, resource tags, and explicit exclusion lists.
4. Practical implementation. Build both lists, mark the override rule, generate tool target files, and check each observed asset before acting.
5. Advanced practice. Programs store assets in a database with expiry dates, generate scope dynamically, and reconcile continuously with cloud and inventory data.

---

## Practical Implementation in an Authorized Lab

### Exercise: build and test an asset boundary

1. Create an isolated lab network using `192.168.56.0/24`.
2. Deploy two hosts at `192.168.56.10` and `192.168.56.20`. Keep the host interface at `192.168.56.1`.
3. Write inclusions for the two hosts using `/32` prefixes.
4. Write an exclusion for the host interface and for the rest of the range.
5. Write an application inclusion for a locally hosted test page. Use a fully qualified name that resolves locally.
6. Write exclusions for any external address and any management interface.
7. Generate a target file from the inclusions.
8. Verify manually that the host interface does not appear in the file.
9. Run a slow version scan against the target file only.
10. Record the result and note any service that belongs to a layer you did not intend to test.

### Illustrative command with explanation

The following command is illustrative and NOT_TESTED. It reads a target file and performs a slow service scan inside an isolated lab.

```bash
nmap -sV -T2 -iL lab-targets.txt --exclude 192.168.56.1 -oN lab-services.txt
```

The `-sV` flag asks the scanner to probe open ports for service and version information. The `-T2` flag selects a slow timing profile. The `-iL` flag reads targets from a file. The `--exclude` flag removes a specific address even if it appears in the target file. The `-oN` flag saves normal-format output. Expected output is a text file with port states and service names for the two lab hosts. Common errors include a malformed exclude address, which the tool reports immediately, and a stale target file, which produces traffic to unintended hosts. The defensive relevance is that these options create a traceable, bounded event that a defender can recognize.

### Troubleshooting

- If a hostname resolves to an unexpected address, stop and investigate before testing.
- If a tool ignores the exclude flag, do not use that tool in the mixed environment.
- If an application redirects outside the listed URL, stop following redirects.
- If a service belongs to a provider layer, record it and do not probe it.
- If an asset appears in both lists, treat the exclusion as controlling.

---

## Advanced Practice: Continuous Reconciliation

Large organizations change faster than documents can be signed. A mature program reconciles scope daily. It reads the configuration database and the cloud inventory, compares them with the approved scope data, and flags differences. New assets are not tested until they are approved. Removed assets are marked expired. The tester receives a daily scope snapshot with a version number and records that number in the activity log.

This model requires discipline in the data. Each asset entry needs an owner, an expiry date, and a layer classification. Tags must be enforced by policy so that a new resource cannot be created without them. Automated checks confirm that no tool configuration contains an address outside the approved set. The tester still performs a manual review, because automation can miss context such as a recent acquisition or a shared tenancy change.

---

## Defensive Relevance and Detection

A clear asset boundary makes detection meaningful. The security team loads the included list into monitoring rules and knows which traffic is expected. Traffic to an excluded asset during the window is a strong signal of a mistake or an attacker. The tester reports any such traffic immediately, even when it came from a tool configuration error.

Testers should also note which in-scope assets produced no alerts. A gap in monitoring is a finding in its own right. The tester records it without exploiting it beyond the agreed activities. [[Incident-Handling-During-Testing]] explains the handling of unexpected events.

---

## Common Mistakes and Misconceptions

- Listing a whole subnet when only a few hosts belong to the client.
- Treating a discovered subdomain as included.
- Scanning the address of a shared host instead of the approved hostname.
- Forgetting provider rules that sit above the client's permission.
- Ignoring API versions and methods.
- Allowing an exclusion to be overridden by a later inclusion. State and enforce the override rule.
- Testing a replica or backup because it holds the same data as an approved system.
- Deleting an exclusion from a newer document without understanding why it was added.

---

## Summary

Asset boundaries turn a general permission into a checkable list. Inclusions name assets precisely by address, hostname, URL, API path, or cloud tag. Exclusions name everything that must not be touched, including shared infrastructure, providers, management interfaces, and discoveries. Exclusions override inclusions. Anything unlisted is out of scope by default. Reconcile the lists against the live environment before every phase. The related scope template is [[Scope-Definition-Template]]. An asset boundary that is easy to read but hard to check is only a statement of intent, so verify it against every tool configuration before use.

## Related Notes

- [[Scope-Definition]]
- [[Testing-Boundaries]]
- [[Third-Party-Infrastructure]]
- [[Cloud-Provider-Restrictions]]
- [[Technical-Access-vs-Authorization]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Google Cloud Acceptable Use Policy](https://cloud.google.com/terms/aup) — Google. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
