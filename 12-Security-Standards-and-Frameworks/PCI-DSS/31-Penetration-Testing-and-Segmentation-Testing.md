---
title: Penetration Testing and Segmentation Testing
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - penetration-testing
  - segmentation-testing
  - rules-of-engagement
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-115
---

# Penetration Testing and Segmentation Testing

> [!info]+ Key idea
>
> Penetration testing simulates an attacker to find exploitable weaknesses. Segmentation testing verifies that the controls isolating the cardholder data environment actually work. Both are recurring obligations in a PCI DSS program.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce standard text. Consult the official PCI DSS v4.0.1 document for exact frequencies, applicability, and testing procedures.

## Introduction

Scanners find known weaknesses. They do not chain findings together, exploit business logic, or ask whether a network boundary can be bypassed. Penetration testing adds human analysis and controlled exploitation. Segmentation testing asks a narrower question with high compliance value: can a system outside the cardholder data environment reach systems inside it?

Both activities are sensitive. They involve active probing and sometimes exploitation. They must be authorized, scoped, and conducted under rules that protect production services. This note explains how to plan, execute, report, and remediate them within a payment environment.

This note connects to [[22-Network-Segmentation]] for the design being tested, [[30-Internal-and-External-Scanning]] for scanning, and [[26-Vulnerability-Management-PCI]] for remediation. Detailed offensive technique belongs in the penetration testing domain and is not repeated here.

## Historical background

Penetration testing began as a manual exercise to prove that defenses could be bypassed. Early tests were informal and sometimes disruptive. Standards later defined a structured methodology with rules of engagement and reporting. Payment programs adopted penetration testing because a clean scan did not guarantee a secure environment.

Segmentation testing emerged from scope disputes. Organizations claimed that their card data environment was isolated, and assessors needed a way to verify the claim. A dedicated test from out-of-scope networks toward the CDE became the accepted proof. The test is narrower than a full penetration test but more focused on the boundary.

## Core concepts

- Penetration test. An authorized, controlled exercise that simulates attacker behaviour to find exploitable weaknesses.
- Segmentation test. A focused test that checks whether network controls prevent unauthorized communication between out-of-scope and in-scope zones.
- Rules of engagement. The written agreement that defines scope, methods, timing, contacts, and limits.
- Scope. The systems, networks, and behaviours the test may cover.
- Black box. A test where the tester has no prior knowledge of the environment.
- Grey box. A test with partial knowledge.
- White box. A test with full knowledge and configuration access.
- Exploit. Code or a technique that takes advantage of a vulnerability.
- Pivot. Using a compromised system as a base to reach further systems.
- Finding. A documented weakness with evidence and impact.

> [!warning]+ Authorization is mandatory
>
> Never perform these tests without explicit written permission from the system owner. Use an isolated lab for learning. Unauthorized testing can cause outages and legal consequences.

## Frequency and scope expectations

Payment programs commonly expect a penetration test at least annually and a segmentation test at least every six months for entities that rely on segmentation to reduce scope. Treat these as widely used program targets and verify the exact current requirement and applicability in the official standard.

The penetration test scope covers the cardholder data environment, systems connected to it, and the boundaries that protect it. It should include applications, networks, and in some cases physical and social controls. The segmentation test scope covers every path from an out-of-scope network toward the CDE, including wireless, virtual private network, cloud peering, and third-party connections.

## Penetration testing versus scanning

| Aspect | Vulnerability scan | Penetration test |
|---|---|---|
| Method | Automated pattern matching | Human-led analysis and controlled exploitation |
| Depth | Known vulnerabilities with recognizable signatures | Chained weaknesses, logic flaws, configuration errors |
| Disruption | Usually low | Potentially higher without careful rules |
| Output | List of findings with scores | Narrative findings with evidence and impact |
| Frequency | Typically quarterly or continuous | Typically annual |
| Goal | Breadth of coverage | Proof of exploitability |

Neither replaces the other. Scanning gives repeatable breadth. Testing gives depth and context. A mature program runs both.

## Penetration test methodology

A structured test has six phases.

1. Planning. Define scope, objectives, rules of engagement, contacts, and schedule.
2. Reconnaissance. Gather information about the target environment from allowed sources.
3. Enumeration. Identify hosts, services, accounts, and application features.
4. Vulnerability analysis. Identify weaknesses and decide which are worth testing.
5. Exploitation. Demonstrate controlled impact without exceeding the rules.
6. Reporting. Document findings, evidence, impact, and remediation guidance.

> [!important]+ Demonstrate, do not expand
>
> A test should prove that a weakness is real, not maximize access. If a tester gains a foothold, the goal is to document that fact and stop. Expanding into unrelated systems adds risk without adding compliance value.

## Segmentation test methodology

A segmentation test is a connectivity and bypass exercise. The tester starts from systems that should be outside the CDE and attempts to reach inside.

1. Identify every out-of-scope network: corporate, guest wireless, vendor virtual private network, cloud accounts, and branch offices.
2. Identify representative CDE targets: an application server, a database, a management interface, and a log collector.
3. Test direct connections to expected ports from each source zone.
4. Test alternate paths: virtual private networks, tunnels, proxy servers, and cloud peering.
5. Test administrative paths: management interfaces, jump hosts, and remote support tools.
6. Test that deny traffic is logged.
7. Record every result with source, destination, protocol, and outcome.

A passing test shows that no unauthorized path exists. A failing test identifies the exact route that must be closed. The test is repeated after remediation.

```mermaid
flowchart TD
    A["Corporate workstation"] --> B{"Segment control"}
    C["Guest wireless"] --> B
    D["Vendor VPN"] --> B
    E["Cloud peered account"] --> B
    B -->|"Blocked and logged"| F["Pass"]
    B -->|"Reachable"| G["Fail and record path"]
    G --> H["Remediate control"]
    H --> I["Retest"]
    I --> B
```

The diagram shows multiple source zones attempting to cross a single logical control. Traffic that is blocked and logged is a pass. Traffic that reaches the CDE is a failure with a recorded path. Remediation feeds back into a retest.

## Detailed test planning

Planning begins with a question: what must the test prove? For a penetration test, the question may be whether an external attacker can reach card data. For a segmentation test, it is whether a specific out-of-scope network can reach a CDE resource. Write the question down. Everything else follows from it.

Build a target list from the asset inventory and data flow diagram. Include representative systems from each zone rather than every device. A representative sample reduces risk and still answers the question. Record why each target was chosen. If the test includes applications, list the specific functions that handle payment data.

Define the tester's starting position. A black box test starts with no internal knowledge and models an outsider. A grey box test gives partial information such as a user account, which models a compromised insider. A white box test uses full configuration knowledge and is efficient for segmentation checks. Choose the position that answers the question with the least risk.

Agree on evidence handling. Screenshots and logs may contain sensitive information. Store them in a controlled location and describe card data by type rather than value. Retain them according to policy.

## Common test paths in payment environments

Several paths appear often in assessments. Understanding them helps testers focus.

- Web application to database. A flaw in the payment application exposes a direct query path to stored account data.
- Corporate workstation to CDE. An administrator's workstation has an unfiltered management path to a CDE server.
- Vendor connection to management interface. A support tunnel terminates too close to the CDE and reaches administrative ports.
- Guest wireless to internal network. A bridge or misconfigured access point creates an unintended route.
- Cloud peering. A peered account has a route to the CDE subnet through a transit gateway.
- Backup restore. A restored CDE image lands in a less protected environment with the same credentials.
- Third-party integration. Application programming interface credentials issued to a partner are broader than needed.

Each path should be visible in the architecture and covered by the rules of engagement. A tester who finds a path outside the declared scope should report it and stop rather than follow it.

## Evidence pack and reporting details

The assessment evidence pack contains the rules of engagement, the scope statement, the test plan, the tester's notes, the final report, and the remediation and retest records. Include dates and named contacts. An assessor should be able to reconstruct the exercise from the pack.

A good finding has five parts. State the condition observed, the evidence that supports it, the impact in business terms, the root cause if known, and the recommended fix. Avoid exaggeration. A finding that proves access to a test account is not the same as proof of card data theft. Precise language builds trust.

Prioritize findings with severity and exploitability. A demonstrated remote compromise outranks a theoretical weakness. Assign owners and deadlines. Track closure with a retest result, not a ticket status.

## Rules of engagement

The rules document is the safety boundary for the exercise. It should state:

- The exact systems and address ranges in scope.
- Explicit exclusions, such as payment processing during peak hours.
- Allowed techniques and prohibited techniques.
- Testing windows and stop conditions.
- Named contacts on both sides with phone numbers.
- How findings and evidence are handled and stored.
- Whether exploitation is permitted and to what depth.
- Who may authorize an emergency stop.

Review the rules with operations before the test. An organization that forgets to exclude a production batch job may experience a payment outage. A tester who cannot reach a contact during an incident may continue probing when they should stop.

## Reporting and remediation

A report contains an executive summary, the scope, the method, findings with evidence, and a prioritized remediation plan. Each finding should state what was observed, how it was demonstrated, what impact it could have, and how to fix it. Include dates, tool versions, and the names of the testers.

Findings enter the vulnerability register with an owner and deadline. Critical findings from a penetration test often warrant faster remediation than scanner findings because exploitability has been demonstrated. After remediation, retest the specific finding. A clean retest closes it.

The report is sensitive. Store it with restricted access and include it in the evidence inventory. Do not include real cardholder data as evidence; use synthetic values or describe the data type.

## Practical segmentation check helper

The following Python script performs simple TCP connection tests from a synthetic list of sources to CDE targets. It is illustrative and NOT_TESTED. Run it only in an authorized lab.

```python
import socket
from pathlib import Path

# Synthetic segmentation connectivity checker.
TARGETS = Path("synthetic_targets.txt")

for line in TARGETS.read_text(encoding="utf-8").splitlines():
    host, port = line.split()
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
        sock.settimeout(2)
        result = sock.connect_ex((host, int(port)))
        state = "REACHABLE" if result == 0 else "BLOCKED"
        print(f"{host}:{port} {state}")
```

Purpose: check whether a source zone can open a connection to representative CDE targets. Prerequisites: Python 3.9 or newer and authorization to test the targets. Dependencies: none. Installation: none. Input format: text file with one `host port` pair per line. Execution: `python seg_check.py` from the directory containing the target file. Expected output: one line per target with `REACHABLE` or `BLOCKED`. Error handling: a malformed line raises `ValueError`; a timeout is treated as blocked. Security considerations: use only lab addresses and written authorization. Limitations: a blocked port does not prove the absence of an alternate path; combine with firewall review. Testing method: use a lab host with one open and one closed port and confirm the output.

## Failure modes and audit limits

- Testing from only one source zone and missing a vendor path.
- Excluding the management network from the test.
- Running the test once and never retesting after changes.
- Using a tester who also built the segmentation.
- Reports that describe tools but not results.
- Findings never remediated.
- Exploitation that exceeds the rules and disrupts service.

An assessor examines the report, the rules of engagement, the scope, the dates, and the remediation records. They may ask whether segmentation testing covered every path shown in the data flow diagram. A test that ignored cloud peering will not satisfy a reviewer who sees a peered account in the architecture.

## Worked example

A fictional retailer relies on segmentation to keep 150 corporate workstations out of scope. It schedules a segmentation test twice a year. The tester starts from a sample workstation, a guest wireless client, and a vendor virtual private network account.

From the workstation, all connections to the CDE application and database are blocked and logged. From guest wireless, no route to the CDE exists. From the vendor connection, the tester reaches the CDE application on the approved port, which is expected, but also discovers an administrative port on the same host. That port should have been restricted to the management jump host.

The team records the finding, restricts the port at the CDE firewall, and retests from the vendor source. The second test shows only the approved port reachable. The report, rules, and retest result are added to the evidence pack.

## Common mistakes

- Treating a scan as a penetration test.
- Testing without written rules of engagement.
- Forgetting guest, vendor, and cloud paths.
- Omitting management interfaces.
- Keeping the report without a remediation record.
- Allowing the tester to expand beyond scope.
- Using real card data as evidence.

## Legal and ethical boundaries

All testing described here assumes written authorization and an isolated scope. Learning should happen in personal virtual machines, intentionally vulnerable applications, local containers, or sanctioned environments. Never probe a system you do not own or have permission to test.

The rules of engagement are a legal document as much as a technical one. They define consent. Keep them signed and dated. If an unexpected system appears during testing, stop and ask before continuing. If a test reveals a real vulnerability in a production system, follow the incident process rather than exploring further.

## Retesting and change triggers

Retest after remediation and after significant architectural change. A new firewall, a new payment provider, a cloud migration, or a new virtual private network can alter the boundary. Treat each as a trigger for a focused segmentation check rather than waiting for the next scheduled cycle.

Keep a register of test dates and the changes that occurred between them. The register helps an assessor see that testing follows the environment. A test from before a major migration provides little assurance about the current design.

## Tools and techniques overview

A penetration test uses a mix of tools. Network scanners identify hosts and services. Web application proxies inspect requests and responses. Credential testing tools check account strength under controlled conditions. Manual analysis ties the results together. In a payment environment, the tester should avoid automated credential attacks against production accounts because lockouts can disrupt operations.

Segmentation testing often uses simple connectivity tools. A connection attempt to a specific port answers a narrow question. Traceroute and routing table review reveal paths. Firewall configuration review confirms why a path is blocked. Combining observed traffic with configuration evidence is stronger than either alone.

Tool versions matter. Record them in the report so results can be reproduced. A test that used an outdated ruleset may miss recent issues. Keep the tooling in a controlled image with known versions.

## Test team organization

A test team has a lead, one or more testers, and a entity-side coordinator. The lead owns the plan and the report. Testers perform the work and keep notes. The coordinator arranges access, confirms contacts, and can authorize a stop. Separate these roles even in a small team.

The entity should also name a technical contact who understands the environment and a decision maker who can approve emergency changes. If the test reveals a critical issue at midnight, someone must be able to act. Document escalation paths in the rules.

## Segmentation test plan template

A written plan keeps the test consistent across cycles.

- Objective. Confirm that no unauthorized path exists from declared out-of-scope zones to CDE resources.
- Sources. List each zone and a representative host: corporate, guest, vendor, branch, cloud, and management where applicable.
- Targets. List a representative application server, database, management interface, and log collector.
- Methods. State the connection tests, routing review, configuration review, and any credentialed checks.
- Schedule. Give dates and a window that avoids peak payment activity.
- Contacts. Name the test lead, the entity coordinator, and an emergency decision maker.
- Stop conditions. Define the conditions that require the test to pause.
- Evidence. State how results are recorded and where they are stored.

Fill the plan once and reuse it with updated dates and hosts. A consistent plan lets an assessor compare cycles and see that coverage did not shrink.

## Report structure in detail

A report that an assessor can use has a predictable structure.

- Executive summary. Two pages stating the objective, the scope, the overall result, and the most important findings.
- Scope and method. The systems tested, the starting position, the tools, and the dates.
- Findings. Each with condition, evidence, impact, root cause, and recommendation.
- Positive observations. Controls that worked, which helps the organization understand what to preserve.
- Appendices. Tool output, target lists, and the rules of engagement.

Write findings in plain language. Avoid exaggeration and uncertainty. If a finding is theoretical, label it as such. If exploitability was demonstrated, include the evidence that proves it. Never include real card data.

The report is a working document for remediation, not only an artifact for the assessor. Give it to the application and network owners so they can act.

## Common mistakes in detail

- Skipping rules of engagement because the tester is an employee. Authorization must still be explicit.
- Testing from a single source and claiming full coverage.
- Excluding management and vendor paths from the segmentation test.
- Following a discovered path beyond the authorized scope.
- Writing reports that list tools but not results.
- Closing a finding without a retest.
- Scheduling the test during a major payment promotion.

## Case: a management path gap

A fictional retailer runs a segmentation test from corporate workstations and guest wireless. Both pass. A reviewer asks about the support team, which connects through a vendor tunnel. The tester starts from that tunnel and finds that the support gateway can reach a CDE server's remote management port, not only the approved application port.

The team reviews the gateway policy and discovers that a rule added during an incident was never narrowed. They restrict the port to the jump host, remove the broad rule, and retest from the vendor source. The second test shows only the approved application port. The report includes both results. The lesson is that every third-party path needs its own test.

## Glossary for testing engagements

A test is an authorized exercise. Scope names what may be tested. Rules of engagement are the written agreement. A target is a system in scope. A path is a route from one zone to another. A finding is a documented weakness with evidence. Exploitability means the weakness was demonstrated. A retest confirms a fix. A stop condition ends the test early. Use these terms consistently in the plan, the report, and the evidence inventory.

## Review questions with model answers

Why have rules of engagement? They define authorization, scope, timing, and limits. Without them a tester has no safety boundary.

Why test from multiple source zones? A path from guest, vendor, or cloud may bypass the control that blocks corporate access.

Why is a segmentation test different from a scan? It checks paths between zones, not just vulnerabilities on hosts.

Why retest after remediation? A change may not have worked. A retest closes the finding with evidence.

## Summary

Penetration testing demonstrates exploitability across the CDE and its boundaries. Segmentation testing proves that out-of-scope networks cannot reach the CDE. Authorize both, define rules, test all paths, report evidence, remediate, and retest.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC Information Supplement on Segmentation Testing](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/) — MITRE. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
