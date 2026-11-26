---
title: Scope Definition
aliases:
  - Defining Test Scope
  - Engagement Scope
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

# Scope Definition

> [!info]+ Key idea
>
> Scope is the exact list of assets, addresses, applications, interfaces, and activities that a test covers. A good scope is written in identifiers a tool can check. Anything not written down is out of scope by default.

> [!warning]+ Authorization boundary
>
> Use only isolated lab assets or systems with written permission. Finding a new host, subdomain, or API endpoint never places it in scope. Request a written change before acting.

---

## Why Scope Must Be Defined

A permission without a scope is a permission without an edge. The tester would have to guess where the client's rights end and where someone else's begin. Guessing is unacceptable when the activity is intrusive. Scope fixes that problem by naming the boundary in advance.

Scope also protects the tester. If a scan sends traffic to a system that was never approved, the tester may face a complaint even when the intent was good. A written scope shows what was agreed. It protects the client too, because it prevents a testing team from spending effort on systems the client did not intend to include. Finally, it protects third parties who share infrastructure with the target. Their systems must be excluded explicitly.

Scope definition happens before testing and is revisited whenever the environment changes. It is not a one-time formality. In a long engagement, assets are added and removed, applications are redeployed, and cloud resources are resized. A scope that was correct on day one may be wrong on day ten. The tester compares the current environment with the written scope at the start of each phase.

---

## Fundamentals: What a Scope Contains

### The scope statement

A scope statement is a structured description of what will be tested. It normally contains four parts.

1. In-scope assets. The systems, addresses, applications, and interfaces that may be tested.
2. Out-of-scope assets. The systems that must not be touched, named with the same precision.
3. Permitted activities. The types of testing allowed against in-scope assets.
4. Constraints. Time windows, rate limits, and special conditions that apply to the work.

A statement that omits the second part is incomplete. Exclusions are not the same as silence. A tester reads silence as exclusion.

### Categories of in-scope assets

| Category | Identifier format | Example |
|---|---|---|
| Networks and hosts | CIDR notation or single addresses | `192.168.56.0/24` |
| Domains and subdomains | Fully qualified domain names | `lab.example.test` |
| Web applications | Exact base URL | `https://lab.example.test/` |
| APIs | Host plus path prefix and methods | `https://api.example.test/v1/` GET and POST |
| Cloud resources | Account or subscription identifier plus resource names | Tenant `lab-tenant`, storage account `labstore` |
| Mobile applications | Package name or bundle identifier | `com.example.labapp` |
| Physical locations | Site name and address of the testing area | Lab room A |
| People | Roles or named groups for social engineering | Defined in a separate authorization |

Each category needs a different identifier. An IP range cannot identify an API path. A domain name cannot identify a physical site. Using the wrong identifier is a common source of ambiguity.

### The rule of default exclusion

Professional testing applies a simple rule. If an asset is not named in the scope document, it is out of scope. This rule removes arguments about implication. A tester never expands scope by inference, because an inferred boundary is not a boundary at all.

The rule applies to discovered assets. A scan may reveal an unlisted subdomain. A certificate may reveal another hostname. A redirect may lead to a different domain. All of these are observations to record, not targets to test. [[In-Scope-and-Out-of-Scope-Assets]] gives a method for handling discoveries safely.

---

## Core Theory: How Boundaries Are Constructed

### Ownership and control

Scope follows ownership and control. A tester starts by asking who controls each asset. An application team may control a web application but not the domain name. A cloud tenant owner may control virtual machines but not the shared platform. A facilities manager may control a building but not the computers inside it. Each controller must agree to the part they control.

This leads to the principle of layered scope. A single logical target can have several layers, each with a different owner. A web application sits on a virtual machine, which sits on a hypervisor, which sits in a data center. Testing the application is one permission. Testing the virtual machine is another. Testing the hypervisor is a third that belongs to the provider. The scope must state which layers are included.

### Network boundaries

Network scope is expressed with CIDR notation, a compact way of writing an address range. A prefix such as `/24` covers 256 addresses. A prefix such as `/32` covers one address. The tester should use the narrowest range that covers the intended assets. A broad range increases the chance of touching an unowned system.

Private address ranges are defined in RFC 1918. They include `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. These ranges are not routable on the public internet, which makes them suitable for labs. Documentation ranges are defined in RFC 5737 and include `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24`. The suffix `.test` is reserved for testing by RFC 2606. Using these reserved values in examples avoids accidental reference to real systems.

### Application boundaries

Application scope is harder than network scope because an application can span many hosts. A single web application may call an authentication service, a database, a message queue, and a third party payment service. Only the parts named in the scope may be tested. The tester records dependencies during reconnaissance and compares them with the scope before testing them.

API scope needs special precision. An API may have several versions, and only one may be in scope. A host may serve both a public API and an internal API. Methods matter too. A scope that permits GET requests does not permit DELETE requests. Writing methods explicitly prevents accidental data changes.

### Time and activity boundaries

Scope is not only about assets. It also includes activities and timing. A scope may permit unauthenticated scanning but not authenticated testing. It may permit validation of a known weakness but not exploitation of a new one. These activity limits are part of scope because they define what may be done to an in-scope asset. [[Testing-Windows-and-Scheduling]] and [[Allowed-and-Prohibited-Activities]] cover the operational side.

---

## Technical Internals: Building a Scope List

### Step-by-step construction

1. Collect the asset inventory from the client. Ask for addresses, hostnames, application URLs, API base paths, and cloud resource identifiers.
2. Group assets by owner and by technical layer.
3. Convert addresses into the narrowest accurate CIDR ranges.
4. Write hostnames as fully qualified names.
5. Record application URLs with the scheme, host, port if nonstandard, and base path.
6. Record API paths, versions, and permitted methods.
7. List exclusions with the same precision.
8. Add constraints such as windows, rate limits, and prohibited techniques.
9. Assign a version number and date.
10. Obtain written agreement from the client and from any other owner whose layer is included.

### A worked scope list

The following is illustrative and contains only reserved addresses and names.

```text
Scope version 1.0 dated 2026-11-26

In scope networks:
  192.168.56.10/32 lab-web
  192.168.56.20/32 lab-client

In scope applications:
  https://lab.example.test/ base path only
  https://api.example.test/v1/ GET and POST methods only

Out of scope:
  192.168.56.1 host interface
  192.168.56.0/24 except the two listed hosts
  any external address
  any subdomain not listed above

Constraints:
  Saturday 09:00 to 12:00 local time
  maximum 100 requests per second
  no denial of service and no destructive payloads
```

Note that the exclusion of `192.168.56.0/24 except the two listed hosts` is a safety net. It prevents a tester from widening a range later. Such explicit negative statements are useful whenever a range is broader than the intended assets.

### Scope representation in structured form

A machine-readable scope reduces mistakes in tool configuration. The example below is illustrative and NOT_TESTED because it was not executed in this environment.

```yaml
scope:
  version: "1.0"
  networks:
    include:
      - 192.168.56.10/32
      - 192.168.56.20/32
    exclude:
      - 192.168.56.1/32
  applications:
    - base_url: https://lab.example.test/
      methods: GET, POST
    - base_url: https://api.example.test/v1/
      methods: GET, POST
  constraints:
    window: Saturday 09:00-12:00 local
    max_requests_per_second: 100
    prohibited:
      - denial_of_service
      - destructive_payloads
```

A tool-specific adapter can read this file and build target lists. The benefit is that the same file can be checked by a human and parsed by a script. The risk is that a parser may treat a typo as valid. Always review generated target lists manually.

---

## Standards and Historical Context

The idea of a defined scope comes from several sources. Early security consulting had little formal structure. Testers often worked from a verbal brief and a network diagram. As the profession matured, three influences shaped the modern scope statement.

The first influence was standards work. NIST SP 800-115, published in 2008, treats planning as the initial phase of technical testing and asks the organization to define the goals, the systems, and the limits before work starts. The OWASP Web Security Testing Guide places pre-engagement interaction at the start of its model and requires agreed scope. These documents did not invent scope, but they made it a professional expectation rather than an optional habit.

The second influence was law. Computer misuse statutes made unauthorized access a serious matter. A written scope became evidence that the tester had stayed inside permission. Courts and regulators began to treat the document as a control, not a formality. Organizations that could show a signed scope and an activity log were in a much better position after an incident than organizations that could not.

The third influence was cloud computing. In a traditional data center, the owner of a server was usually clear. In a shared cloud environment, a single physical host serves many tenants. A scan that is safe in a private data center can violate a provider's policy in a public cloud. Scope therefore had to expand from a list of assets to a statement about layers and providers. Modern scope documents name the account, the resource group, and the permitted service list.

### Comparison of scope styles

Different engagements use different scope styles. The table below compares the common ones.

| Style | How it describes assets | Strength | Weakness |
|---|---|---|---|
| Address based | CIDR ranges and single addresses | Precise for network testing | Misses applications spread across hosts |
| Application based | Base URLs and API paths | Matches the logical target | Ambiguous about underlying hosts |
| Asset inventory based | Entries from a configuration database | Scales to large estates | Depends on inventory accuracy |
| Tag based | Cloud or host tags with approved values | Adapts to changing resources | Fails if tags are missing or wrong |
| Hybrid | Combines the above with explicit exclusions | Most robust | Requires more review effort |

A hybrid style is the professional default. It uses addresses for network layers, URLs for applications, and tags for cloud resources, then adds exclusions that override all of them. The override rule is essential. If a tag matches but the asset appears in the exclusion list, the exclusion wins.

---

## Worked Scenarios: Three Scope Decisions

The following scenarios are fictional and use reserved addresses. They illustrate how the rule of default exclusion works in practice.

### Scenario one: the discovered subdomain

A tester is authorized to test `https://lab.example.test/` and the host `192.168.56.10/32`. During certificate inspection, the tester discovers `admin.lab.example.test` resolving to `192.168.56.30`. The new host is not in the scope list. The correct action is to record the hostname and address in the evidence log, take no further technical action against it, and send a scope change request. Testing the login page of the discovered host without permission would breach the scope even though it belongs to the same organization. This is the most common scope mistake in web assessments.

### Scenario two: the application that calls an API

A tester is authorized to test a web application at `https://lab.example.test/`. The application sends requests to `https://api.example.test/v1/orders`. The API host is not listed. The tester observes the traffic in a local proxy and records it. Before sending any crafted request to the API, the tester asks the client to add it to scope. The observation itself is harmless and useful. The crafted request is a new activity that needs permission.

### Scenario three: the cloud auto-scaling event

A tester has permission to test two virtual machines in a cloud account. During the window, a load rule creates a third instance. The new instance carries the same tag but was not present when the scope was written. The rules document states that newly created resources with an approved tag are included only after written confirmation. The tester stops testing the new instance, sends a confirmation request, and continues testing the original two. Without that clause, the tester would have to stop the whole engagement. This shows why scope should anticipate change rather than ignore it.

---

## Tool Configuration and Scope Enforcement

Scope becomes real when a tool obeys it. Two practical mechanisms enforce it: target lists and exclusion lists.

### Target lists

A target list is a plain text file with one address or hostname per line. Many scanning tools accept such a file as input. The tester generates it from the scope document and reviews it before use. The example below is illustrative and NOT_TESTED.

```bash
# Build a target list from the written scope, then review it.
cat > lab-targets.txt <<'EOF'
192.168.56.10
192.168.56.20
EOF

# Feed the list to a slow enumeration profile inside the lab only.
nmap -sV -T2 -iL lab-targets.txt -oN lab-scan.txt
```

The `cat` command writes the two approved addresses to a file. The `-iL` flag tells the scanner to read targets from that file. The `-sV` flag requests service version detection. The `-T2` flag selects a slow timing profile that respects the agreed rate limit. The `-oN` flag writes results in normal format. Expected output is a text file listing ports and services for the two hosts. A common error is leaving a stale target in the file from a previous engagement. Review the file every time. Another error is forgetting that a hostname can resolve to a different address than expected. Verify resolution before testing.

### Exclusion lists

An exclusion list tells the tool what to skip even if it appears in a target list or is discovered later. Many scanners support an exclude file. When available, use it. When a tool does not support exclusions, do not use that tool against a mixed environment. A tool that cannot honor an exclusion cannot enforce the scope.

Redirect handling deserves attention. A web proxy or crawler may follow a redirect from an approved URL to an unapproved host. Configure the tool to stop at the boundary. If the tool cannot stop, test only with manual requests. The cost in speed is small compared with the risk of touching a third party.

### Defensive relevance of enforcement

A tool that respects scope produces clean logs that defenders can read. The security team sees traffic only to approved assets during the approved window. This makes detection meaningful. If a test generates traffic to excluded assets, defenders may treat the whole event as an attack and escalate. Enforcement therefore protects the measurement as well as the legal position.

---

## Mermaid: Scope Construction Flow

The diagram shows how a raw asset list becomes an agreed scope. Each stage narrows the list. The final check ensures that no excluded asset survives.

```mermaid
flowchart TD
  A["Raw asset inventory"] --> B["Group by owner and layer"]
  B --> C["Convert addresses to CIDR ranges"]
  C --> D["Name applications and APIs"]
  D --> E["List exclusions explicitly"]
  E --> F["Add windows and rate limits"]
  F --> G["Client and owner review"]
  G --> H{"All owners agree"}
  H -->|No| I["Resolve disagreement in writing"]
  I --> G
  H -->|Yes| J["Version and store scope"]
  J --> K["Tool target list generated"]
  K --> L["Manual check against exclusions"]
```

The loop for disagreement is important. A scope is not valid until every owner whose layer is included agrees. A single dissenting owner can make an otherwise correct scope unsafe.

---

## Five Depth Levels Applied to Scope

1. Fundamentals. Scope is the written boundary of a test. It matters because permission needs an edge and because unlisted assets are out of scope by default.
2. Core theory. Scope follows ownership and control across layers. A logical application can span several owners, and each layer needs explicit inclusion.
3. Technical internals. Networks use CIDR notation, applications use exact URLs, APIs use base paths and methods, and exclusions repeat the same precision.
4. Practical implementation. Build the list from the inventory, write exclusions, add constraints, version the document, and check tool target lists against it before every run.
5. Advanced practice. Programs maintain scope as version-controlled data, generate tool configurations automatically, and reconcile the list whenever infrastructure changes.

---

## Practical Implementation in an Authorized Lab

### Exercise: define a lab scope

1. Create an isolated virtual network with the address range `192.168.56.0/24`.
2. Deploy a web virtual machine at `192.168.56.10` and a client virtual machine at `192.168.56.20`.
3. Write the two hosts as individual `/32` entries rather than the whole `/24`.
4. Exclude the host interface at `192.168.56.1` and all other addresses in the range.
5. List the application at `https://lab.example.test/` only if you actually host that name locally. Otherwise use a local hostname and record it exactly.
6. Set a window and a request rate limit.
7. Generate a target list and compare it with the written scope line by line.
8. Run one slow service enumeration against each in-scope host and record the result.
9. Attempt a connection to an excluded address from a separate diagnostic tool and confirm that your process forbids it. Do not scan it.

### Common errors

- Listing the whole subnet when only two hosts are intended.
- Forgetting to exclude the host machine interface.
- Writing a hostname that resolves to a public address because of a misconfigured DNS entry.
- Permitting an application URL but not the API it calls, then testing the API anyway.
- Allowing a crawler to follow a redirect into an out-of-scope domain.
- Treating a discovered subdomain as in scope.

### Troubleshooting

- If a hostname resolves to an unexpected address, stop and correct the scope. Do not test the unexpected address.
- If a tool reports targets outside the list, clear its cache and regenerate the target file.
- If an in-scope application redirects to an external service, record the redirect and stop following it.
- If the client adds a new asset during the test, use [[Scope-Change-Request-Template]] before testing it.

---

## Advanced Practice: Scope in Large Programs

Enterprise tests often cover thousands of assets. Manual lists become unmanageable. Mature programs store scope in a configuration management database or a version-controlled repository. Each entry carries an owner, a type, a criticality rating, and an expiry date. A script generates tool target lists from the current approved entries. A second script checks that no generated target is outside the approved set.

This automation improves consistency but introduces new risks. A stale repository entry can authorize testing of a decommissioned address that has been reassigned to another organization. A missing expiry can keep permission alive after the engagement ends. A wildcard can expand to unintended hosts. The controls are an expiry date on every entry, a review cycle, and a final manual review of generated lists.

Cloud environments change faster still. Auto-scaling can create new instances during a test. Containers can be replaced within minutes. Scope expressed as a fixed address list becomes wrong quickly. Programs therefore scope by resource tags and account identifiers, with rules that new resources inherit scope only when they carry an approved tag. The tests confirm the tag before acting. [[Cloud-Provider-Restrictions]] develops this approach.

---

## Defensive Relevance and Detection

A precise scope helps defenders. When a test begins, the security team can load the in-scope list into monitoring rules and recognize approved activity. Exclusions are equally useful. Traffic to an excluded asset during the window is a strong signal of either a mistake or a real attacker. The tester should report both cases immediately.

Testers should also record which in-scope assets produced no alerts. That observation is as valuable as a detected test, because it reveals a monitoring gap. The tester must not exploit the gap beyond the agreed scope. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] explains what to do when an unexpected event occurs.

---

## Review Cadence and Sign-off

A scope is valid only while it matches reality. Assign an owner to the document and set a review date. For a short engagement, review at the start of every phase. For a standing program, review monthly and after any major infrastructure change. The review asks four questions. Has any listed asset been decommissioned? Has any new asset appeared that should be included? Has ownership changed? Have the constraints, such as windows and rate limits, been respected?

Sign-off is the formal act that makes the scope authoritative. Sign-off comes from each owner whose layer is included. In a lab, the owner signs as both owner and tester, which is a useful exercise in explicit decision making. In a client engagement, the signatory must have authority over the asset. Record the date and version at sign-off. If the scope changes after sign-off, the change receives a new version and a new sign-off before work continues.

A practical habit is to read the scope aloud at the kickoff meeting. This surfaces misunderstandings early. A client who hears that their production database is excluded may realize they intended to include a copy of it instead. A tester who hears that only GET methods are permitted will configure the tool accordingly. The few minutes spent on this prevent disputes later.

## Common Mistakes and Misconceptions

- Assuming that a broad scope is more thorough. A broad scope increases legal and operational risk without improving quality.
- Treating exclusions as optional. An exclusion is a hard boundary.
- Using a public address in an example. Use reserved documentation ranges instead.
- Forgetting that a discovered asset is an observation, not a target.
- Allowing tool defaults to override the written scope.
- Failing to version the scope after a change.
- Relying on memory of the scope instead of the current signed version.

---

## Summary

Scope is the boundary of the test and must be written with technical precision. It includes in-scope assets, explicit exclusions, permitted activities, and constraints. It follows ownership across layers and defaults to exclusion for anything unlisted. Build it from an inventory, convert addresses to CIDR notation, name applications and APIs exactly, and verify tool target lists against it. New discoveries require a written change. A scope that cannot be checked by a tool is not yet a useful scope. The tester who follows the boundary exactly is not being cautious beyond reason, but is doing the core professional duty. The reusable form is in [[Scope-Definition-Template]].

## Related Notes

- [[In-Scope-and-Out-of-Scope-Assets]]
- [[Authorization-and-Written-Permission]]
- [[Testing-Boundaries]]
- [[Scope-Definition-Template]]
- [[Scope-Change-Request-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-26.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
