---
title: Third-Party Infrastructure
aliases:
  - Third Party Testing Limits
  - External Infrastructure Boundaries
tags:
  - penetration-testing
  - rules-of-engagement
  - third-party
  - cloud
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Third-Party Infrastructure

> [!info]+ Key idea
>
> Permission from a client covers only what the client owns or controls. Infrastructure run by a provider, a supplier, a registrar, or another tenant needs its own permission. Testing that reaches those parties crosses the boundary even when the target is in scope.

> [!warning]+ Authorization boundary
>
> Stay inside an isolated lab or systems you control. Never scan a shared host, probe a provider layer, or test a supplier's estate without that owner's written permission.

---

## Why Third Parties Matter

A modern application is a chain of services owned by different organizations. A company may own the application code but rent the server from a cloud provider. The domain name may be held by a registrar. Email may be delivered by a messaging provider. Authentication may be delegated to an identity service. Payment processing may be handled by a payment company. Monitoring may be provided by a security service. Each link in that chain belongs to someone else.

A penetration test that stays inside the client's part of the chain is straightforward. A test that crosses into a provider's part is not. The client cannot grant permission for infrastructure it does not control. The provider has its own terms, its own customers, and its own duty to protect them. A tester who ignores this can cause an abuse report, a service disruption, or a legal dispute.

Third party infrastructure also creates evidence problems. A log file from a shared service may contain data about other customers. A screenshot of a management console may reveal another tenant's information. The tester must handle such material under the agreed data rules and may have to discard it. [[Data-Handling-and-Privacy]] covers that subject.

---

## Fundamentals: Who Is a Third Party

### Categories of third parties

| Category | Example | Permission source |
|---|---|---|
| Cloud provider | Virtual machines, storage, managed databases | Provider policy plus tenant permission |
| Hosting provider | Shared web server or container platform | Hosting terms |
| Domain registrar | Registration and DNS records | Registrar terms |
| Identity provider | Single sign on service | Provider terms and client agreement |
| Payment provider | Card processing integration | Provider terms |
| Email and messaging provider | Mail delivery and notifications | Provider terms |
| Managed service provider | Systems operated for the client | Contract between client and provider |
| Other tenants | Other customers on shared infrastructure | No permission from the client |
| Suppliers and partners | Integrated services and APIs | Their own authorization |

The table shows a key pattern. Most third parties have their own permission source. Other tenants have no relationship with the client at all. They are never in scope by implication.

### What the client can and cannot authorize

A client can authorize tests of systems it owns or controls. It can often authorize tests of a managed service to the extent its contract allows. It cannot authorize tests of the provider's infrastructure, other tenants, or a supplier's systems. When a client says test everything connected to us, the tester must translate that into a precise list and exclude everything the client does not control.

This translation is a professional duty. A tester who accepts a broad instruction literally is not being helpful. They are setting up an incident. The response is to list the assets the client actually controls, confirm each one, and state that everything else is excluded.

---

## Core Theory: Shared Responsibility

### The responsibility model

Cloud providers describe a shared responsibility model. The provider secures the underlying infrastructure. The customer secures what it places on that infrastructure. The exact dividing line depends on the service model. In infrastructure as a service, the customer manages the operating system and above. In platform as a service, the provider manages the runtime and the customer manages the application. In software as a service, the provider manages nearly everything and the customer manages accounts and data.

Testing follows the same division. A customer may scan its virtual machines but not the hypervisor. It may test its application but not the platform runtime. It may test its own accounts but not probe other tenants. The activity list must reflect the service model. [[Cloud-Provider-Restrictions]] develops this model further.

### Why provider rules override client permission

A provider has obligations to all of its customers. An action that a client approves may harm another customer or the platform itself. The provider therefore publishes rules that apply to everyone. These rules sit above the client's permission. A tester who violates them can have the client's account suspended. The client's authorization letter does not protect against that outcome.

Provider rules also change. A service that was permitted last year may be restricted today. The tester checks the current policy at planning time and again before any simulated event. Record the policy URL and the date checked in the rules document. This is a small step that prevents a large misunderstanding.

### Neighbor effects

Shared hosting creates neighbor effects. A port scan against a shared address reaches the platform and possibly other tenants. A load test can consume resources that other customers need. A vulnerability in a neighboring tenant can be observed from the client's system, but testing that neighbor is not permitted. The safe rule is to scope by application identity rather than by shared address.

When a client insists on host-level testing, the tester asks whether the host is dedicated. A dedicated virtual machine may be safe to scan. A shared container platform is not. The answer determines whether the activity is allowed at all.

---

## Technical Internals: Identifying Third Party Dependencies

### Discovery through passive observation

Testers identify third parties without active probing. The methods include reading the application's HTML and headers, examining DNS records, reviewing certificates, and observing outbound connections from a lab application. Each method produces information without sending crafted traffic to the third party.

Common signals include a login page that redirects to an identity provider, a payment form that posts to a different domain, an email header that shows a delivery service, and a CDN hostname in the response headers. Each signal is recorded as a dependency. The tester compares it with the scope and marks it as excluded unless the client provides written permission.

### Active checks that require permission

Some checks require contacting the third party. Testing an integration endpoint, validating a webhook, or confirming a trust relationship sends traffic to another organization. These checks need that organization's written permission. The tester requests it through the client, because the client has the contractual relationship. A direct approach to the third party without the client's knowledge is inappropriate.

### Documenting dependencies

A dependency table is a useful artifact. The illustrative table below uses reserved names.

```text
Dependency        Owner type     Evidence source          Test status
Identity service  Provider       Login redirect           Excluded
Payment service   Provider       Form action URL          Excluded
DNS registrar     Provider       WHOIS record             Excluded
CDN               Provider       Response header          Excluded
Lab application   Client         Listed in scope          Included
```

The test status column is decisive. A dependency can be observed but not tested. The table also shows why evidence collection must be minimal. Reading a response header is fine. Capturing a full response body from a third party may breach data rules.

### Exclusion statements

The rules document should name third parties explicitly. A good statement reads: all infrastructure owned or operated by parties other than the client is excluded, including cloud provider services, shared hosting platforms, registrars, identity providers, payment providers, other tenants, and any service discovered during testing that is not listed in the scope annex. This broad wording prevents arguments about whether a particular service was obvious.

---

## Mermaid: Third Party Decision

The diagram shows how a tester handles a dependency discovered during an engagement.

```mermaid
flowchart TD
  A["Dependency observed"] --> B{"Owned or controlled by client"}
  B -->|No| C["Mark excluded and record only"]
  B -->|Yes| D{"Listed in scope annex"}
  D -->|No| E["Request written change"]
  D -->|Yes| F{"Provider rules allow activity"}
  F -->|No| C
  F -->|Yes| G{"Other tenants unaffected"}
  G -->|No| C
  G -->|Yes| H["Test within agreed limits"]
  H --> I["Log observation and limits"]
```

The order matters. Ownership is checked first because it determines who can permit the test. Provider rules are checked before the effect on other tenants. Both must be satisfied. A dependency that fails any check is recorded but not touched.

---

## Legal and Regulatory Context

Third party testing raises legal issues that go beyond the client relationship. Data protection law may restrict what a tester can do with information that belongs to another organization. Contract law may forbid interference with a supplier's service. Computer misuse law applies to access without authorization regardless of who owns the target.

Cross border issues are common. A cloud resource may be hosted in a different country from the client. A test that reads data in that country may trigger local rules. The rules document should name the regions involved and record who reviewed them. If the test moves to a new region, the review repeats.

Provider acceptable use policies are contractual rather than statutory, but they have real consequences. Google Cloud's acceptable use policy, for example, prohibits unauthorized access, disruption, and testing to find vulnerabilities except as expressly permitted in the agreement. Microsoft's rules prohibit accessing data you do not own and using credentials that are not your own. AWS prohibits denial of service and several specific techniques. These policies are part of the boundary.

### The duty to report accidental access

A tester may accidentally reach a third party system. The correct response is immediate. Stop the activity, record what happened, notify the client contact, and follow any provider reporting requirement. Microsoft's rules, for example, instruct researchers who accidentally access data they do not have rights to, to stop immediately, notify the security response center, delete the data, and acknowledge it in any report. Do not share the accessed information. [[Incident-Handling-During-Testing]] covers the general process.

---

## The Contractual Chain in Detail

A third party relationship always rests on a contract. The client may have a service agreement with a cloud provider, a hosting contract with a platform, or a data processing agreement with a supplier. The tester does not need to read every contract, but the tester needs to know which rights the client actually has. The client's security team or legal team can summarize the relevant clauses.

Three clauses matter most. The first is the permitted use clause, which states what the client may do with the service. Testing may be allowed, restricted, or forbidden. The second is the data ownership clause, which states who owns data stored in the service. This affects what the tester may capture. The third is the audit clause, which may allow the client to perform assessments under defined conditions. If an audit clause exists, the tester follows its notification rules.

A managed service agreement adds another layer. The provider may operate security controls on the client's behalf. A penetration test could interfere with those controls or trigger a response. The client must notify the managed provider so that the test is not treated as an attack. The tester records the notification in the communication plan. Without it, the provider's security team may block the tester or escalate to the client's executives.

### When the client is the provider

Sometimes the client is itself a service provider. A company may run a platform used by its own customers. A test of that platform can affect those customers. The client may own the infrastructure, but its customers have rights under the service agreement. The rules document should state whether customer data and customer workloads are excluded. In most cases they are. Testing the provider's own management layer is permissible only when it does not touch customer environments.

This case shows that ownership alone is not enough. Control over a system does not grant a right to harm the people who depend on it. The tester and client identify the affected parties and write exclusions accordingly. A safe approach is to test a dedicated tenant created for the engagement rather than a shared production tenant.

---

## Detailed Dependency Investigation

The following steps show how to investigate a dependency without crossing the boundary. They assume an isolated lab with a locally hosted application.

1. Review the application's login page for an external redirect. Record the destination hostname only.
2. Review response headers for content delivery network or hosting identifiers. Record the identifiers, not the full response body.
3. Review DNS records for the lab domain using a local resolver. Record the record types and values.
4. Observe outbound connections from the lab application using a local proxy. Record destination hosts and ports.
5. Compare each destination with the scope annex.
6. Mark all unlisted destinations as excluded.
7. Configure the proxy to block any request to an excluded destination.
8. Rerun the observation and confirm that no excluded destination receives traffic.

The output of this process is a dependency table with an inclusion decision for each row. The table becomes part of the rules document. It helps the tester avoid accidental contact and helps the client understand the application's external relationships.

### Evidence from dependencies

Evidence about a third party must be minimal. A hostname, a redirect destination, or a header value is usually enough to support a finding. A full page capture may include content owned by the third party. If such content is captured accidentally, the tester applies the classification rules, limits access, and seeks guidance from the client before including it in a report. FIRST TLP version 2.0 provides labels for sharing. Red restricts information to individual recipients. Amber restricts it to need-to-know within an organization and its clients. Green allows community sharing. Clear allows public sharing.

Do not publish third party details in a report without checking the client's permission. A report is a shared artifact and may be distributed widely inside the client organization. A detail that seems technical, such as a provider account identifier, may be sensitive. The reporting phase applies the same data rules as testing.

---

## Operational Checklist for Third Party Safety

1. Identify all dependencies before active testing begins.
2. Confirm ownership and control for each dependency.
3. Mark unowned dependencies as excluded in the rules document.
4. Check the current provider policy for every included service.
5. Record lead times for simulated events.
6. Configure tools to block redirects and links to excluded hosts.
7. Keep the client contact informed of any dependency discovered mid test.
8. Stop immediately on accidental access to third party data.
9. Record the event, the time, and the contact notified.
10. Review the dependency table at the end of the engagement.

This checklist is short enough for daily use. It reinforces the idea that dependency management is an ongoing activity rather than a planning step.

---

## Review and Improvement

At the end of the engagement, the tester reviews how well the third party boundaries held. Questions include: were all dependencies found early, did any tool reach an excluded host, was the provider policy current, and did the client confirm the ownership of each included asset. The answers are recorded in the engagement notes. They feed the next planning cycle.

A missed dependency usually indicates that reconnaissance relied on a single source. Combining DNS, certificates, response headers, and proxy observation is more reliable. An accidental contact usually indicates that a tool followed a redirect or a link. The fix is a configuration change plus a check before the next run. A stale provider policy indicates a gap in the register. Assigning an owner and a review date solves that.

### Lessons for the lab

A lab can model a third party with a second isolated network. Route traffic between the two through a single controlled point. Practice identifying the boundary and configuring a proxy to enforce it. Then deliberately allow a request to cross and observe how quickly the controls detect it. This exercise shows that technical enforcement and documentation must work together. Neither is sufficient alone.

---

## Worked Scenarios

### Scenario one: the shared web host

A client requests an assessment of a web application on shared hosting. The tester observes that the address hosts other sites. The scope lists the hostname only. The tester tests through HTTP using that hostname and does not scan the address. The shared host is recorded as an exclusion. This keeps the test inside the application layer.

### Scenario two: the identity provider redirect

A login page redirects to a well known identity service. The tester records the redirect and stops. The client confirms that the identity service is managed by the provider and cannot be tested. The finding notes that authentication is delegated, but the tester does not probe the provider.

### Scenario three: the managed service

A client owns an application but a managed service provider operates the servers. The client authorizes application testing. The tester asks the client to confirm whether server level checks are covered by the managed service contract. The answer is no. Server level checks are excluded. The test proceeds at the application layer only.

### Scenario four: the other tenant

A scan reveals a hostname belonging to another company on the same network segment. The tester records the observation and does not probe it. The client is informed that the environment is shared. No further action is taken without the other company's permission.

---

## Five Depth Levels Applied to Third Parties

1. Fundamentals. Third parties own or operate infrastructure the client does not control. Their permission is separate.
2. Core theory. Shared responsibility divides security duties by service model. Provider rules override client permission, and other tenants never become in scope by discovery.
3. Technical internals. Dependencies are identified through passive signals such as redirects, headers, DNS records, and certificates, then recorded in a dependency table with a test status.
4. Practical implementation. Mark third parties as excluded, avoid shared addresses, do not follow redirects outward, and report accidental access immediately.
5. Advanced practice. Programs maintain a dependency register, pre-clear providers, and use contract review to identify which layers the client may actually test.

---

## Practical Implementation in an Authorized Lab

### Exercise: map third party dependencies safely

1. Deploy a local application in an isolated lab network using `192.168.56.0/24`.
2. Configure the application with a local hostname that imitates an external service. Do not contact a real external service.
3. Use a browser or proxy in the lab to observe where the application sends requests.
4. Record each destination in a dependency table.
5. Mark the lab hosts as included and the imitated external services as excluded.
6. Configure the proxy scope to include only the lab hosts.
7. Run a slow test and confirm that no request leaves the lab.
8. Write a short log entry describing the dependency map.

### Illustrative command

The following command is illustrative and NOT_TESTED. It inspects DNS records for a reserved test domain without sending traffic to a third party service beyond a normal resolver query in the lab.

```bash
dig +short lab.example.test
```

The `dig` tool queries the domain name system. The `+short` flag reduces the output to the answer lines. Expected output is the address configured for the lab hostname. A common error is querying a real public domain by accident. Use only reserved names in examples. Defensively, this passive observation identifies dependencies without intrusive contact.

### Troubleshooting

- If a proxy captures traffic to a personal account, stop and clear the session data.
- If a hostname resolves outside the lab, stop and correct the lab configuration.
- If a provider policy has changed, update the rules document before continuing.
- If a third party sends an abuse report, stop and notify the client contact immediately.
- If a dependency appears mid test, record it and mark it excluded.

---

## Advanced Practice: Dependency Registers

A mature organization keeps a register of third parties and the rules that apply to each. The register records the provider name, the services used, the regions, the contract owner, the current policy URL, and the date last checked. Before an engagement, the tester receives the relevant register entries. Any service without an entry is treated as excluded.

The register is reviewed on a schedule because policies and regions change. A service that was permitted may become restricted. A tenant may move to a different region. The test lead checks the register at planning time and again before any simulated event. Automation can flag stale entries, but a human confirms the result.

### Provider lead times

Some activities need advance notice to the provider. AWS requires a simulated event form at least two weeks before activities such as phishing simulations, malware testing, and command and control hosting. The register records these lead times so that the engagement schedule includes them. A tester who promises a date without checking the lead time creates a conflict with the provider and the client.

---

## Review and Improvement

After the engagement, review the dependency table. Were all dependencies identified before testing? Did any observation touch a third party unexpectedly? Was the provider policy current? The answers feed the next plan. A missed dependency usually means reconnaissance was too narrow. An unexpected contact usually means a tool followed a redirect or a link. In both cases the fix is a configuration change and a clearer exclusion statement.

### Lessons for lab practice

A lab can imitate a third party safely. Create a second isolated network that represents an external service and connect it through a controlled router. Practice identifying the dependency and refusing to test it. Then deliberately misconfigure a tool so that it reaches the imitation, and observe how the controls fail. This teaches that exclusions must be enforced in the tool, not only in the document.

---

## Defensive Relevance and Detection

The client's security team benefits from a clear third party map. It knows which traffic is internal and which is external. Alerts that involve an external dependency can be treated differently during the window. The tester shares the map through the agreed channel and marks each dependency as included or excluded.

The tester must not hide activity from monitoring or delete logs to avoid an abuse report. Doing so breaches the rules and destroys the measurement. Detection and remediation remain part of the exercise. [[Communication-and-Escalation]] covers the contact structure.

---

## Common Mistakes and Misconceptions

- Assuming that the client's signature covers the provider's infrastructure.
- Scanning a shared host address instead of the approved hostname.
- Following a redirect to an identity provider during automated testing.
- Treating a discovered subdomain owned by another company as in scope.
- Forgetting that provider policies change over time.
- Capturing data from a shared service that includes other customers' information.
- Testing an integration endpoint without the provider's permission.

---

## Summary

Third party infrastructure is outside the client's authority. Cloud providers, hosting companies, registrars, identity services, suppliers, and other tenants all have separate permission requirements. Test only the layers the client controls, mark dependencies as excluded, and stop on accidental access. Check current provider policies and lead times before planning. The related rules are in [[Cloud-Provider-Restrictions]] and [[Rules-of-Engagement-Template]].

## Related Notes

- [[In-Scope-and-Out-of-Scope-Assets]]
- [[Cloud-Provider-Restrictions]]
- [[Data-Handling-and-Privacy]]
- [[Incident-Handling-During-Testing]]
- [[Technical-Access-vs-Authorization]]

## References

- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Google Cloud Acceptable Use Policy](https://cloud.google.com/terms/aup) — Google. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
