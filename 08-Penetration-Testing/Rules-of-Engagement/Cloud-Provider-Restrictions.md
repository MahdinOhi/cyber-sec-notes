---
title: Cloud Provider Restrictions
aliases:
  - Cloud Testing Rules
  - Provider Testing Policy
tags:
  - penetration-testing
  - rules-of-engagement
  - cloud
  - third-party
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cloud Provider Restrictions

> [!info]+ Key idea
>
> A cloud provider's policy is an upper limit on testing. The client can permit only the layers it controls, and the provider can forbid techniques even on those layers. Check the current policy before planning and again before any simulated event.

> [!warning]+ Authorization boundary
>
> Work only in a lab or a tenancy you own. Never test provider infrastructure, other tenants, or prohibited services. Provider rules override client permission.

---

## Why Provider Rules Are a Separate Boundary

A cloud tenancy is not a private data center. It is a shared environment operated by a company that has obligations to many customers. The client owns its data and configurations, but the provider owns the platform. A test that is safe in a privately owned server room can be disruptive in a shared platform. A scan can consume platform resources. A simulated phishing campaign can use provider mail infrastructure. A proof of concept can touch a managed service that serves other customers.

Provider rules exist to manage those risks. They are published as acceptable use policies, penetration testing policies, and rules of engagement documents. They are contractual, and they are enforced. A violation can lead to an abuse report, a suspended account, or legal action. The client's authorization letter does not protect the tester from these outcomes.

This note explains how provider rules interact with client permission, what the major providers publish, and how to build a cloud test that stays inside both boundaries. It builds on [[Third-Party-Infrastructure]], which covers third parties in general. The same discipline applies whether the environment is a tiny lab or a global multi-cloud estate.

---

## Fundamentals: Shared Responsibility

### The responsibility model

Cloud providers describe security as a shared responsibility. The provider secures the infrastructure that delivers the service. The customer secures what it puts into the service. The dividing line depends on the service model.

| Service model | Provider manages | Customer manages | Testing implication |
|---|---|---|---|
| Infrastructure as a service | Hardware, storage, networking fabric | Operating system, applications, data | Customer may test its virtual machines |
| Platform as a service | Runtime and operating system | Application and data | Customer tests the application, not the runtime |
| Software as a service | Application and infrastructure | Accounts, configuration, data | Customer tests its own account only |
| Function as a service | Runtime and isolation | Function code and configuration | Customer tests its functions, not the platform |

The table shows why a single permission cannot cover all layers. A customer with virtual machines may scan those machines. The same customer may not scan the hypervisor. A customer with a managed database may test queries but not the database engine. The activity list must name the layer.

### Provider rules as an upper bound

Client permission and provider rules intersect. An activity is allowed only when both permit it. If the client permits a technique but the provider forbids it, the answer is no. If the provider permits a technique but the client does not list it, the answer is no. The conjunction rule from [[Testing-Boundaries]] applies exactly.

Providers also set lead times. Some activities need advance notification and approval. A tester who ignores the lead time cannot perform the activity at the planned date, even if everything else is approved. Lead time is part of scheduling.

---

## Core Theory: How Provider Policies Work

### Permitted services

Some providers publish a list of services that customers may test without prior approval. AWS, for example, states that customers may test listed services such as EC2 instances, WAF, NAT gateways, elastic load balancers, RDS, CloudFront, Aurora, API Gateway, AppSync, Lambda, Lightsail, Elastic Beanstalk, ECS, Fargate, OpenSearch Service, FSx, Transit Gateway, and Global Accelerator. Services not on the list require contact with support or an account representative. This is a clear allow list. The tester checks the current page because the list changes.

### Prohibited activities

Providers also publish prohibitions. AWS prohibits denial of service and distributed denial of service, simulated denial of service, port flooding, protocol flooding, request flooding, DNS zone walking through hosted zones, DNS hijacking, DNS pharming, S3 bucket takeover, and subdomain takeover. It states that customers may not test AWS infrastructure or the AWS services themselves. It requires that any vulnerability found in an AWS service be reported to AWS security immediately.

Microsoft publishes unified rules for security testing of its online assets. The rules prohibit accessing customer or Microsoft data without permission, using credentials that are not your own, interacting with storage accounts you do not own, denial of service testing, network intensive fuzzing that generates excessive traffic, phishing or social engineering targeting employees, and post-compromise actions such as internal enumeration, secret dumping, lateral movement, and pivoting beyond an initial proof of concept. The rules encourage testing within your own tenant, fuzzing and scanning your own virtual machines, generating traffic to test surge capacity, and testing detection systems with harmless markers.

Google Cloud's acceptable use policy prohibits using the services to violate legal rights, engage in illegal activity, distribute destructive items, gain unauthorized access, disrupt or impair services, circumvent security controls, generate unsolicited mass email, or test or reverse engineer services to find limitations or vulnerabilities except as expressly permitted in the agreement.

### Provider rules for automated tooling

AWS places responsibility on the customer for tool configuration. It states that tools with denial of service capability must have that capability disabled, and that the customer must validate before testing that the tool does not perform denial of service. A tool that only queries a service to determine a version for comparison with known vulnerabilities is permitted. A tool that crashes a process as part of exploitation is permitted, but it may not flood protocols or resources. This level of detail shows why a tester must understand the behavior of every tool, not just its advertised purpose.

---

## Technical Internals: Building a Cloud-Compliant Test

### Pre-test checks

A cloud engagement requires a specific set of checks.

1. Identify the provider and every service in scope.
2. Confirm that each service appears on the provider's permitted list or has approval.
3. Read the current policy and record the URL and date.
4. Compare the client's activity list with the provider's prohibition list.
5. Disable tool features that perform prohibited actions.
6. Confirm that all targets belong to the client's tenancy.
7. Confirm that no target is a managed platform component.
8. Confirm that rate limits satisfy both documents.
9. Submit any required simulated event form with the required lead time.
10. Record the approval in the engagement file, including the approval identifier and the person who granted it.

### Tags and resource scope

Cloud resources change quickly. Auto scaling can create instances during a test. Containers can be replaced within minutes. A static address list becomes wrong. Programs therefore scope by tags and account identifiers. A resource is in scope only if it carries an approved tag and belongs to the approved account. The tester verifies both before acting. A new resource with the tag is not tested until the client confirms it in writing.

### Outbound restrictions

Some providers restrict outbound testing. AWS lists API Gateway and Bedrock AgentCore as prohibited services for outbound penetration testing. This means a tester may not use those services as a launch point for tests against other targets. The rule protects other customers. A tester who needs outbound testing chooses an approved service in a lab environment instead.

### Reporting provider vulnerabilities

If a tester finds a weakness in a provider service, the rule is usually to stop and report it, not to explore it. AWS asks for reports to AWS security. Microsoft asks for reports through its security response center and requires coordinated disclosure. The tester does not continue testing the provider layer. [[Incident-Handling-During-Testing]] covers unexpected findings.

---

## Mermaid: Cloud Permission Decision

The diagram shows the combined decision for a cloud activity. Both client and provider checks must pass.

```mermaid
flowchart TD
  A["Proposed cloud activity"] --> B{"Client permits it"}
  B -->|No| C["Do not perform"]
  B -->|Yes| D{"Service on provider allowed list"}
  D -->|No| E["Request provider approval or choose another service"]
  D -->|Yes| F{"Activity on provider prohibited list"}
  F -->|Yes| C
  F -->|No| G{"Targets in client tenancy"}
  G -->|No| C
  G -->|Yes| H{"Lead time satisfied"}
  H -->|No| E
  H -->|Yes| I{"Tool features configured safely"}
  I -->|No| C
  I -->|Yes| J["Test within limits and log"]
```

The prohibition check comes after the allowed list because a service can be permitted while a specific technique is forbidden. Lead time is a separate gate. Tool configuration is the last gate because a safe technique can be made unsafe by a hidden feature.

---

## Legal and Contractual Context

Provider policies are part of the contract between the client and the provider. The client agreed to them when it opened the account. The tester is an agent of the client and is bound by the same terms. A client cannot waive a provider rule for the tester. This is why the tester checks the policy directly rather than relying on the client's summary.

Regulatory duties add another layer. Data residency rules may restrict where test evidence may be stored. Sector rules may restrict what a tester can do with regulated data. The rules document should name the regions and data classes involved. If a test creates a new resource in a different region, the analysis must be repeated.

Cross provider testing is common. A client may use several clouds. Each has its own policy, its own allowed service list, and its own lead times. The tester builds a per provider matrix and keeps it with the rules document. A single test plan cannot safely assume that all providers have the same rules.

### Verifying the current policy

Provider pages change. A tester should fetch the live policy at planning time and record the date. The reference list at the end of this note gives the canonical pages used for this module. The facts presented here were verified on 2026-11-26. Recheck before applying them to a real engagement. Never rely on a copied list from a previous project.

---

## Detailed Policy Comparison

The table below summarizes the provider facts verified for this module. It is orientation only. Always read the live policy before an engagement.

| Topic | AWS policy | Microsoft rules | Google Cloud AUP |
|---|---|---|---|
| Baseline | Customer testing allowed on listed services without prior approval | Testing allowed under unified rules with encouraged and prohibited lists | Testing allowed only as expressly permitted in the agreement |
| Provider infrastructure | Not permitted, report findings to AWS security | Not permitted, report through MSRC | Not permitted |
| Denial of service | Prohibited including simulated denial of service | Prohibited, distributed denial of service strictly prohibited | Disruption and impairment prohibited |
| Other tenants | Protected by policy | Accessing customer data prohibited | Unauthorized access prohibited |
| Credentials | Customer responsible for tool behavior | Credentials not your own may not be used | Unauthorized access prohibited |
| Post compromise | Tool may crash a process as part of exploitation but may not flood | Actions beyond initial proof of concept prohibited | Circumvention prohibited |
| Simulated events | Form required at least two weeks in advance | Responsible reporting required | Agreement terms apply |
| Tool responsibility | Customer must validate tools before use | Tester responsible for compliance | User responsible for compliance |

The differences matter. A technique that is permitted under one policy may be prohibited under another. A tester who works across clouds must maintain a per provider view rather than a single generic rule.

### Interpreting permitted service lists

A permitted service list names services, not techniques. A service can be allowed while a technique against it is forbidden. For example, a virtual machine service may be permitted for scanning, but request flooding against it is still prohibited. A tester reads both the allowed list and the prohibited list before acting. The conjunction rule prevents a mistaken inference from one to the other.

Another subtlety is the difference between testing a service and testing from a service. AWS distinguishes between testing customer assets hosted on a service and using a service as a source for outbound testing. A service that is permitted as a target may be prohibited as a source. The activity list should state the direction of traffic.

---

## Detailed Test Planning Example

The following fictional plan shows how provider rules shape a cloud engagement. It uses reserved names and no real account data.

```text
Engagement: cloud application assessment
Providers involved: Provider A for compute, Provider B for email
Provider A policy checked: 2026-11-26, URL recorded
Provider B policy checked: 2026-11-26, URL recorded

In scope:
  Compute instances tagged lab-approved in account lab-account
  Application at https://lab.example.test/

Excluded:
  Provider managed services
  Other tenants in the same host group
  Email delivery service operated by Provider B

Allowed activities:
  Slow service enumeration on tagged instances
  Application testing within the agreed rate limit

Activities requiring approval:
  Simulated phishing through Provider B, form submitted two weeks ahead

Prohibited:
  Denial of service, request flooding, credential reuse
  Outbound testing from restricted services
```

This plan demonstrates four habits. Policies are checked and dated. Scope uses tags and account identifiers. Exclusions name provider layers. Activities that need approval are separated from activities that are immediately allowed.

### Handling a provider abuse report

If a provider receives an abuse report about the test, it may forward it to the customer. The tester should be prepared to provide approved language that describes the use case and a point of contact. AWS describes this process explicitly. The client should prepare the language before the test begins, and the tester keeps a copy in the engagement file. A fast, clear response prevents escalation. A slow or evasive response confirms the provider's concern.

---

## Operational Checklist for Cloud Work

1. Confirm the provider and account for every target.
2. Verify the live policy and record the date.
3. Confirm the service appears on the allowed list.
4. Confirm the activity is not on the prohibited list.
5. Confirm that rate limits satisfy both documents.
6. Confirm that all target resources carry approved tags.
7. Confirm that no target is a provider managed component.
8. Submit any required form and wait for approval.
9. Configure tools and disable dangerous features.
10. Log the policy version and the tool settings for each session.

This checklist belongs in the runbook. It turns a complex policy into repeatable actions. In a lab, use the same checklist with an imaginary provider policy so that the habit forms before client work.

---

## Review and Improvement

At the end of the engagement, compare the provider matrix with the log. Identify any activity performed without a policy entry, any tool feature that was not understood before use, and any lead time that was planned incorrectly. Record the findings in the engagement notes and update the program's provider register.

A provider policy page that changed during the engagement is a useful signal. It means the register needs a shorter review cycle. A tool with an undocumented feature is another signal. It should be removed from the approved catalog until its behavior is understood. These improvements are small but material.

### Lessons for the lab

Model a provider policy in writing and enforce it with a second network. Practice checking the policy, configuring tools, and refusing a prohibited activity. Then simulate an abuse report and practice the response. This exercise covers the operational side of cloud restrictions without any risk to a real provider.

---

## Worked Scenarios

### Scenario one: the prohibited technique

A client permits a load test of an application hosted on a cloud provider. The provider prohibits request flooding and simulated denial of service. The tester consults the provider's stress test policy and submits the required form. The test proceeds only after approval and with limits that satisfy both documents.

### Scenario two: the phishing simulation

A client wants a phishing campaign. The provider requires a simulated event form at least two weeks in advance. The tester schedules the submission, waits for approval, and then runs the campaign under the separate social engineering authorization. The activity does not begin on the client's requested date because the lead time was not satisfied.

### Scenario three: the discovered provider issue

During an authorized scan of a client virtual machine, the tester observes behavior that suggests a flaw in a managed service. The tester stops that line of testing, records the observation, and reports it to the client and the provider through the agreed channel. The tester does not probe the service further.

### Scenario four: the auto scaling event

A test begins with two approved instances. A scaling rule creates a third. The scope states that new resources require written confirmation. The tester excludes the new instance and continues with the original two. The client confirms the new instance later through a scope change.

---

## Five Depth Levels Applied to Cloud Restrictions

1. Fundamentals. Provider rules are a separate boundary that overrides client permission.
2. Core theory. Shared responsibility divides layers. Client permission and provider rules form a conjunction. Lead times are part of permission.
3. Technical internals. Use allowed service lists, prohibited activity lists, tags, account identifiers, and tool feature checks.
4. Practical implementation. Verify the live policy, configure tools, submit forms, and stop on provider findings.
5. Advanced practice. Programs maintain per provider matrices, automate policy checks, and integrate approvals with scheduling.

---

## Practical Implementation in an Authorized Lab

### Exercise: simulate a provider boundary

1. Build an isolated lab with two networks. The first represents the client tenancy. The second represents the provider layer.
2. Place a test application on `192.168.56.10` in the client network.
3. Place a simulated management service on `192.168.56.1` in the provider network.
4. Write a policy that permits scanning the application but forbids scanning the management service.
5. Configure a scanner with a target file that contains only the application address.
6. Add the management address to an exclusion file.
7. Run a slow scan and confirm that only the application received traffic.
8. Record the result and the tool settings.
9. Write a note on what would happen if the exclusion were omitted.

### Illustrative command

The following command is illustrative and NOT_TESTED. It runs inside the isolated lab.

```bash
nmap -sV -T2 --max-rate 50 -iL client-targets.txt --excludefile provider-excludes.txt -oN cloud-lab-scan.txt
```

The `-sV` flag requests version detection. The `-T2` and `--max-rate` flags keep traffic low. The target file contains only the client application. The exclude file contains the simulated provider address. Expected output lists services on the application host. Common errors include an empty exclude file and a target file that includes the provider address. Defensively, the configuration produces a clear record of the boundary.

### Troubleshooting

- A provider policy page has changed. Update the matrix and recheck the activity.
- A service is not on the allowed list. Ask for provider approval before acting.
- A tool has a hidden denial of service feature. Disable it or replace the tool.
- A required form was not submitted. Do not perform the activity.
- A provider sends an abuse report. Stop, notify the client, and follow the provider's instructions.

---

## Advanced Practice: Multi-Cloud Governance

A mature program manages provider rules centrally. Each provider has an entry with the current policy URL, the allowed service list, the prohibitions, the lead times, and the reporting contact. A scheduled review checks each entry monthly. The test lead selects entries into the engagement plan. Automation flags activities that are not covered by an entry.

Standing permissions reduce delay but increase risk. Cloud services change often. A service that was permitted may move to a restricted category. A region may be added. An account may be restructured. The program requires a reconciliation step before each engagement, comparing the live environment with the approved entries. New resources without an approved tag are excluded until confirmed.

### Provider approved programs

Some providers operate their own testing programs or bug bounty arrangements. These grant permission within a defined scope and may offer legal safe harbor. A tester who uses such a program follows its rules exactly. The program's scope may be narrower than a client engagement. Do not assume that participation in one program covers another activity. [[Social-Engineering-Authorization]] and [[Denial-of-Service-Restrictions]] cover activities that often need special approval.

---

## Review and Improvement

After the engagement, compare the provider matrix with the activity log. Every cloud action should have a matching provider entry. Any action performed without an entry is a deviation to report. Review also asks whether lead times were planned correctly, whether tool features were fully understood, and whether any provider finding was handled properly. The answers improve the next plan.

### Lessons for the lab

A lab can imitate provider rules with a simple written policy and a second network. Practice checking the live policy page before each exercise. Then deliberately propose a prohibited activity and work through the process of refusing it and offering a safe alternative. This teaches that refusal is a normal professional action, not a failure.

---

## Defensive Relevance and Detection

Cloud providers generate their own telemetry. The client's security team may have limited visibility into the provider layer. The tester records which actions were performed in the client tenancy and which were excluded. This helps defenders interpret provider alerts. An alert from the provider about activity in another tenant is a strong signal that something crossed the boundary.

The tester must not disable provider logging or hide activity. Doing so breaches the policy and destroys the measurement. Detection and remediation remain part of the exercise. [[Communication-and-Escalation]] covers the contact structure for provider notifications.

---

## Common Mistakes and Misconceptions

- Assuming that client permission overrides provider policy.
- Using a stale copy of an allowed service list.
- Forgetting lead times for simulated events.
- Scanning managed services that the provider owns.
- Using a tool with a hidden denial of service feature.
- Testing other tenants discovered during reconnaissance.
- Continuing to probe a provider service after finding a suspected flaw.
- Treating all clouds as having the same rules.
- Forgetting to record the policy URL and the date it was checked.
- Assuming that a permitted service may be used as a source for outbound testing.

---

## Summary

Cloud testing is bounded by both the client's permission and the provider's policy. Shared responsibility determines which layers the client may test. Providers publish allowed services, prohibited activities, and lead times for simulated events. Verify the live policy, configure tools to disable prohibited features, and stop when a provider layer is reached. Report provider findings through the agreed channel. Related rules are in [[Third-Party-Infrastructure]] and [[Denial-of-Service-Restrictions]]. A cloud test is safe only when the client document and the provider policy agree, so treat any mismatch as a stop condition rather than a detail to work around.

## Related Notes

- [[Third-Party-Infrastructure]]
- [[Allowed-and-Prohibited-Activities]]
- [[Denial-of-Service-Restrictions]]
- [[Testing-Windows-and-Scheduling]]
- [[Incident-Handling-During-Testing]]

## References

- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Google Cloud Acceptable Use Policy](https://cloud.google.com/terms/aup) — Google. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
