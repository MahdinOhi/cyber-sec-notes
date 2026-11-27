---
title: Requirement 11 — Test Security
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - requirement-11
  - vulnerability-scanning
  - penetration-testing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 11 — Test Security

Requirement 11 asks the organization to find weaknesses before an attacker does. It covers vulnerability scanning, penetration testing, segmentation testing, web application testing, and continuous integrity monitoring. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Testing is a cycle. Scan, find, prioritize, remediate, re-test, and record. A scan result without remediation is not security, and a test performed once is not assurance.

## Objective

The objective is to test security of systems and networks regularly. The organization must identify vulnerabilities, test whether controls work, and verify that weaknesses are fixed.

The requirement recognizes several kinds of test. A vulnerability scan looks for known issues. Authenticated scanning uses credentials to inspect the inside of a system. A penetration test uses human creativity to chain weaknesses. Segmentation testing checks that the intended boundary holds. Web application testing looks for flaws in custom code. File integrity monitoring detects unexpected changes.

## Risk addressed

New vulnerabilities appear every week. A system that was secure at the last assessment may be exposed today. A firewall rule added last month may have opened a path. A new web page may contain a flaw. A service may be deployed with a default credential. Regular testing finds these changes.

Attackers test continuously. They scan for exposed services, try known exploits, and probe web applications. An organization that tests less often than the attacker is always behind. Testing also provides evidence that controls operate between assessment dates.

A specific risk is false assurance from shallow testing. An unauthenticated scan can report a clean result while missing thousands of internal issues. A penetration test that assumes segmentation without testing it can miss the easiest path. A file integrity tool that nobody reviews generates alerts that nobody sees.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Run vulnerability scans on internal and external systems on a defined cycle and after significant changes. Use a scanner that can detect relevant issues. Authenticate to systems where possible so that the scan sees more.

Remediate findings based on risk. Prioritize high-severity issues and those exposed to attack. Re-scan to verify that fixes worked. Document exceptions with a reason and an owner.

Conduct penetration testing on a defined cycle and after significant changes. Use a tester with appropriate skill and independence. Test from both outside and inside the environment.

Test segmentation. Confirm that systems outside the payment environment cannot reach systems inside it. Test after network changes.

Test web applications. Look for common flaws such as injection, broken access control, and insecure configuration. Test both automated and manual where appropriate.

Monitor file integrity. Detect unauthorized changes to critical files. Review alerts and investigate them.

Keep records. Every test should produce a dated report, a list of findings, remediation actions, and re-test results.

## Technical components and interactions

```mermaid
flowchart TD
  A["Asset inventory"] --> B["External scan"]
  A --> C["Internal authenticated scan"]
  B --> D["Finding register"]
  C --> D
  D --> E["Prioritize"]
  E --> F["Remediate"]
  F --> G["Re-scan"]
  G --> D
  A --> H["Segmentation test"]
  H --> I{"Boundary holds"}
  I --> J["Record pass"]
  I --> K["Fix and re-test"]
  A --> L["Penetration test"]
  L --> D
  A --> M["File integrity monitoring"]
  M --> N["Alert review"]
```

The diagram shows a test ecosystem fed by the asset inventory. Scans and tests produce findings. Findings are prioritized and remediated. Re-testing closes the loop. Segmentation tests and penetration tests feed the same register. File integrity monitoring produces alerts that need review.

The inventory is the starting point. A scan that covers only the systems someone remembers will miss gaps. Reconcile the scan target list with the scope inventory before each cycle. Include cloud addresses, temporary environments, and new acquisitions.

## Implementation guidance

1. Maintain an authoritative asset list. Link it to the scope inventory.
2. Schedule external scans from an approved scanning vendor where the program requires it. Track results and passing status.
3. Run internal scans with credentials where possible. Confirm that the credentials are limited to scanning and protected.
4. Triage findings. Group duplicates and decide priority based on severity and exposure.
5. Assign owners and due dates. Re-scan after remediation.
6. Plan penetration tests with a defined scope and rules of engagement. Include authorization in writing.
7. Test segmentation from outside toward payment systems. Include cloud and remote access paths.
8. Test web applications for common flaws. Use automated tools and manual review.
9. Enable file integrity monitoring on critical systems. Review alerts on a defined cycle.
10. Keep all reports, tickets, and re-test results in a single register.

Authorization matters. Scanning and penetration testing can disrupt services. A written scope, a test window, an emergency contact, and a stop condition should be agreed before work begins. Only test systems you are authorized to test. A lab environment is the right place for practice.

Scanning windows should avoid peak payment times. A scan can consume resources and slow a busy terminal. If a scan must be interrupted, record the reason and reschedule. An incomplete scan reported as complete is a common evidence problem.

## Scanning types and coverage

Vulnerability scanners come in several forms. Network scanners probe services for known issues. Web application scanners crawl pages and test inputs. Authenticated scanners log in to a host and inspect installed packages and settings. Cloud configuration scanners read platform settings. Each finds a different class of problem.

External scanning answers the question of what an attacker on the internet can see. It discovers exposed services, weak protocols, and missing patches on public systems. An approved scanning vendor may be required by the program for this view. The report should include a clear target list and a passing status where applicable.

Internal scanning answers the question of what an attacker inside the network can find. It covers servers, workstations, terminals, and internal services. Authenticated scanning is more thorough because it can read local configuration. The credential used should be dedicated and restricted.

Coverage is the recurring challenge. New hosts appear, addresses change, and cloud environments scale. A static target list becomes wrong. Generate the list from the asset inventory and reconcile before each scan. Track hosts that were unreachable. An unreachable host is not the same as a clean host.

False positives and false negatives both occur. A reported issue may not apply. A missing issue may be a scanning gap. Review findings with the system owner. Document why a finding was dismissed. A dismissal with no reason is a common assessment finding.

## Penetration testing methodology

A penetration test is a structured exercise, not an unstructured attack. It begins with scoping. The parties agree which systems are in scope, which methods are allowed, the test window, and the contact for stopping work. Written authorization protects both sides.

The test then moves through reconnaissance, scanning, exploitation, and reporting. Reconnaissance collects information about the target. Scanning identifies possible weaknesses. Exploitation confirms whether a weakness can be used. Reporting records what was found, how it was reached, and what should be fixed. A good report explains the business impact in plain language.

Independence matters. A tester who designed the system may miss its flaws. An external tester brings a fresh view. An internal team can still be effective if it is trained and given independence from the implementation team. The organization should keep evidence of the tester's qualifications.

Retesting closes the exercise. Critical findings should be fixed and retested to confirm. A report that lists issues without a retest leaves the program uncertain. Record the retest result and the date.

## Segmentation and web testing

Segmentation testing answers a narrow question. Can a system outside the payment environment reach a system inside it in a way that the design says should be blocked? A good test starts from several outside positions, includes cloud and remote paths, and targets representative payment systems. It records the source, the destination, the protocol, and the result. A blocked path is a pass. An unexpected connection is a finding.

Run the test after network changes. A firewall change made for a project can open a path that nobody intended. A new virtual private cloud peering can bypass a firewall. A new remote access gateway can reach the payment zone. Each change is a reason to re-test.

Web application testing looks for flaws in custom code. Common groups include injection, broken access control, security misconfiguration, and authentication weaknesses. Automated tools find many issues and produce false positives. Manual testing finds logic flaws that tools miss. The two approaches complement each other.

A payment page deserves special attention. Test that data is submitted over a protected channel, that scripts come from approved sources, and that error messages do not expose sensitive values. A page that is correct on the day of launch can change when a third-party tag is added. Monitor production as well as test releases.

## Relevant systems

Systems include all in-scope assets. External scans focus on internet-facing addresses. Internal scans cover servers, workstations, terminals, and cloud instances. Web application testing focuses on custom applications and payment pages. File integrity monitoring focuses on critical system files and configuration files.

Supporting systems include the scanner, the scanning credentials vault, the finding register, the ticketing system, and the log platform. Approved scanning vendors produce external results. Penetration testers may be internal or external, but they need clear authorization.

## Evidence to collect

Useful evidence includes scan reports with dates and target lists, passing external scan results where applicable, remediation tickets, re-scan reports, penetration test reports with scope and authorization, segmentation test results, web application test results, file integrity alerts with review records, and a consolidated finding register.

Evidence should show a closed loop. A scan with findings but no remediation record is incomplete. A penetration test with no re-test of critical issues is weak. A segmentation test result with no target list does not show what was tested.

## How testing works conceptually

An assessor examines scan reports, checks that findings were addressed, reviews penetration test scope and results, inspects segmentation test evidence, and asks how file integrity alerts are handled. Exact testing procedure identifiers are not reproduced here.

Internal testing should verify that the register is complete. Pick a finding from a scan and confirm that it has an owner, a status, and a re-test result. Pick a remediation ticket and confirm that the fix is still in place. Pick an alert and confirm that it was reviewed. These checks are simple and revealing.

## Common findings

Common findings include an incomplete scan target list, a scan that is not passing, findings with no owner, re-tests that were never performed, a penetration test older than the program expects, segmentation testing that never tested from outside, web applications with known flaws, and file integrity alerts with no review record.

Another pattern is a scanner credential with broad permanent privileges. A third is an external scan that excludes a newly added address. A fourth is a finding marked as false positive with no explanation.

## Remediation

Remediate by fixing the highest-risk findings first and re-scanning to verify. Add missing targets to the scan list. Assign owners to open findings. Document false positives with a reason. Conduct a new penetration test if the environment changed significantly. Test segmentation from all relevant outside positions. Configure file integrity monitoring on critical files and review alerts.

Process fixes matter as much as technical fixes. Schedule scans automatically. Link finding creation to the ticket system. Require a re-test before closure. Review the target list monthly. These habits keep the cycle running between assessments.

## Practical example: summarizing a synthetic scan report

Purpose: build a prioritized remediation list from a synthetic JSON report. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All findings are invented.

```python
import json

REPORT = """
[
  {"host": "web-01", "issue": "weak cipher", "severity": "high", "exposed": true},
  {"host": "db-01", "issue": "missing patch", "severity": "high", "exposed": false},
  {"host": "pos-04", "issue": "default account", "severity": "critical", "exposed": true}
]
"""

def rank(findings):
    severity = {"critical": 0, "high": 1, "medium": 2, "low": 3}
    return sorted(findings, key=lambda f: (severity.get(f["severity"], 9), not f["exposed"]))

if __name__ == "__main__":
    for item in rank(json.loads(REPORT)):
        label = "external" if item["exposed"] else "internal"
        print(f"{item['severity']:8s} {label:8s} {item['host']}: {item['issue']}")
```

Explanation: the script sorts findings by severity and then by whether the system is externally exposed. In a real program, exploit availability, asset criticality, and compensating controls would also affect priority. The data is invented and no network activity occurs.

Execution: save as `scan_summary.py` and run `python scan_summary.py`. Expected output format: one line per finding with severity, exposure label, host, and issue. Error handling: malformed JSON raises a parser error. Security considerations: the script handles only synthetic text. Limitations: sorting is not risk analysis and the script does not remediate anything. Testing method: add a synthetic critical internal finding and confirm that it ranks below the critical external one. Code validation status: NOT_TESTED.

## Operational considerations

A scan is a snapshot. Continuous monitoring complements it. File integrity monitoring detects changes between scans. Alerting detects suspicious activity between reviews. A mature program combines scheduled tests with continuous signals.

Scanning credentials should be dedicated and protected. Use an account that can read configuration but cannot change production data. Store the credential in a vault. Rotate it when the scanning team changes. An attacker who obtains a scanning credential gains broad visibility, which is useful for reconnaissance.

Coordination with operations prevents friction. Tell the team when scans will run. Define a contact for stopping a scan that causes problems. Record interruptions honestly. A scan that was stopped halfway does not provide coverage.

## File integrity monitoring

File integrity monitoring detects changes to files that should not change. It computes a value for each watched file and compares it over time. A change to a system binary, a configuration file, or a payment application script can indicate a compromise or an unauthorized update.

A useful monitoring program starts with a baseline. Establish the expected state on a known-good system. Define which files matter. Operating system files, application binaries, configuration files, and web page content are common choices. A log file changes constantly and should not be watched in the same way.

Alerts need context. A file change during an approved deployment is expected. A change outside a change window is suspicious. Correlate alerts with the change ticket system. A monitor that flags every deployment will be ignored. A monitor that is tuned to the change process becomes a control.

Protect the baseline and the alert records. If an attacker can change the baseline, the monitor can be defeated. Keep reference data on a system the application team cannot alter. Review alerts on a defined cycle and record the outcome. A clean review record with a date is useful evidence.

## Questions readers often ask

Does an external scan cover internal systems? No. External scans see only exposed services. Internal scans require separate tools and credentials. Both are part of a complete program.

Who may perform a penetration test? A qualified tester with written authorization. Internal staff can perform one if they have the skill and independence. The scope and rules should be documented.

What is authenticated scanning? A scan that logs in to systems to inspect settings that are invisible from the network. It usually finds more issues but needs protected credentials.

Does a passing scan mean no vulnerabilities? No. It means no findings of the defined severity at that time on those targets. New issues can appear the next day.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. Frequencies and severity labels in the example are illustrative. The current standard and program rules decide what is expected.

Testing can disrupt payment processing. Plan windows carefully and communicate. A test that takes down a checkout page causes real harm. The right response is scope control and a stop condition, not avoiding testing altogether.

A testing program should also keep the rules of engagement. A written document that names the authorized systems, the permitted methods, the window, and the stop contact protects the tester and the organization. It also makes the results meaningful, because the scope of the test is known. File it with the report.

The sample report and severity ordering are synthetic. The script demonstrates sorting only. It does not verify that a vulnerability applies or that a fix works. A real testing program uses approved tools, authorized targets, and documented procedures. The current standard decides which tests are required, how often they occur, and what records must be kept.

An audit of the testing program itself is worthwhile once a year. Ask whether every target in the inventory was scanned, whether every high-severity finding was closed, whether the penetration test scope matched the current architecture, and whether segmentation was tested after the last network change. These questions find process gaps that a single report cannot show. Record the answers as a short program review.

Keep the results of repeated scans together. A single report shows one moment. A year of reports shows whether findings are recurring. A recurring high-severity issue usually means the fix is not reaching every system or the same configuration is being rebuilt. The trend is more useful than any individual report.

File the rules of engagement with the corresponding report, and record the authorization date. A test performed outside an agreed window should be noted and explained. An assessor who sees a clear scope and a dated authorization can focus on the findings. A test with no written scope raises questions about what was actually covered and whether production systems were at risk. The stop condition deserves a line in that document. It names the person who can pause the test if a payment service slows down. A tester who knows there is a stop condition will work more confidently. An operations team that knows who to call will respond faster. Record any use of the stop condition in the test report.

## A short case study

A fictional merchant runs its quarterly scan cycle. The internal authenticated scan reports a missing patch on a payment application server. The finding is assigned to the application owner with a due date. The owner applies the patch in a change window and opens a re-scan. The second report shows the issue closed. The vulnerability register records both reports and the ticket.

The external scan from an approved vendor reports a weak protocol on a public address. The network team disables the protocol on the load balancer and re-scans. The new report shows a passing result. The scan report, the change ticket, and the passing result are filed together.

Segmentation testing follows. The tester connects from a corporate workstation and attempts to reach the payment database. The attempt is blocked. The tester then tries from a cloud workload that was added last month. The connection succeeds because a security group was copied from a development environment. The team narrows the group, re-tests, and records the result. The test found a path that the diagram did not show.

A penetration test later in the year finds a logic flaw in the checkout application that no scanner reported. The developer fixes it and the tester retests. The report includes the original finding, the fix, and the retest result. The assessor sees a complete cycle across four kinds of test.

## Building a test calendar

A test calendar keeps the program predictable. List each test type, the target scope, the owner, the planned window, and the expected evidence. Add entries for significant changes, because a change can trigger a test outside the calendar. Review the calendar monthly. A missed window should be rescheduled and recorded.

The calendar also prevents tests from colliding. A penetration test during a major release can produce confusing results and operational risk. Coordinate windows with the change calendar. A scanner running during a backup can slow both. A few minutes of scheduling prevents hours of explanation.

## Related requirements and notes

Requirement 1 relies on segmentation testing. Requirement 6 creates the software that application testing examines. Requirement 10 supplies logs for detection. See also [[30-Internal-and-External-Scanning]], [[31-Penetration-Testing-and-Segmentation-Testing]], and [[26-Vulnerability-Management-PCI]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Approved Scanning Vendors](https://www.pcisecuritystandards.org/assessors_and_solutions/approved_scanning_vendors) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
