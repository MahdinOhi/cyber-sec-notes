---
title: Internal and External Scanning
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - scanning
  - vulnerability
  - asv
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-115
---

# Internal and External Scanning

> [!info]+ Key idea
>
> Internal vulnerability scans and external scans by an Approved Scanning Vendor answer different questions. Internal scans find weaknesses reachable from inside the network. External scans show what an outsider can see. PCI DSS expects both on a regular schedule.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact frequencies and applicability.

## Introduction

A vulnerability scanner probes systems for known weaknesses. When used well, it provides a repeatable measurement of exposure. When used badly, it produces a report nobody trusts. The difference lies in scope, credentials, scheduling, and follow-through.

PCI DSS expects two scanning perspectives. Internal scans are performed by the entity or its chosen personnel against systems inside the cardholder data environment. External scans are performed by an authorized scanning vendor against systems visible from the internet. Both are recurring activities, not one-time events before an assessment.

This note explains how to design and operate both programs. It connects to [[26-Vulnerability-Management-PCI]] for remediation, [[29-QSA-and-ASV]] for the vendor role, and [[22-Network-Segmentation]] for scope.

## Historical background

Early scanning tools were simple port probes. They reported open services and guessed versions. Payment programs accepted vendor-produced reports for external scanning, but quality varied. The Approved Scanning Vendor program created a recognized set of providers whose reports would be accepted.

Internal scanning received less attention at first because internal networks were considered trusted. Breaches showed that attackers frequently start with a foothold on an internal workstation and then move laterally. Standards began to require internal scans as well, and later added a preference for authenticated scans that log in to inspect configuration deeply.

## Core concepts

- Internal scan. A vulnerability scan run from inside the network against internal CDE systems.
- External scan. A scan run from outside the entity's network against internet-facing systems.
- Authenticated scan. A scan using credentials to inspect installed software and configuration.
- Unauthenticated scan. A scan that sees only network-visible services.
- Scan policy. The configured set of checks, ports, credentials, and timing options.
- Asset list. The set of targets the scanner is authorized to test.
- False positive. A reported finding that is not a real vulnerability.
- Remediation scan. A follow-up scan confirming that a finding was fixed.

> [!important]+ Authority to scan
>
> Only scan systems you own or have explicit written permission to test. This rule applies even inside a lab. Unauthorized scanning can disrupt services and may be illegal.

## Internal scanning program

Begin with the asset list. It must cover every in-scope system, including servers, network devices, workstations with administrative access, and cloud workloads. Compare the scanner's discovered hosts to the authoritative inventory. Any gap is a coverage problem.

Choose credentialed scanning where possible. A credentialed scan can detect missing patches and weak local configuration. Use a dedicated read-only account and store credentials in the scanner's protected credential store. Rotate them and alert on authentication failures. If a system cannot be scanned with credentials, document why and use an alternative such as an agent-based check.

Schedule scans on a defined cadence, with a common baseline of quarterly plus a scan after any material change. A material change includes a new server, a firewall rule exposing a service, a major application release, or a cloud migration. Align the scan window with maintenance periods to avoid disrupting payment processing.

Review findings promptly. A scan report that sits unread provides no value. Assign ownership, validate findings, remediate, and rescan. The workflow is described in [[26-Vulnerability-Management-PCI]].

## External scanning program

External scanning starts with an accurate list of publicly reachable addresses. Include only addresses the entity controls. A missing address means an untested system; an incorrect address can cause a scan of someone else's system.

Engage an authorized vendor under a contract that defines the target list, scan window, report format, and confidentiality. See [[29-QSA-and-ASV]] for vendor selection. Provide a emergency contact in case a scan affects a service.

The vendor performs the scan and issues a report. The entity reviews findings, remediates them, and requests a rescan. The final accepted report is kept with the earlier versions. Acceptance depends on the absence of unacceptable findings under current program rules; confirm the criteria with the vendor and official documents.

External scans have blind spots. A system behind a restrictive firewall may appear clean. A service that only opens during business hours may be missed. A web application behind a content delivery network may hide the origin server. Internal scanning and penetration testing fill these gaps.

## Comparing the two perspectives

| Aspect | Internal scan | External scan |
|---|---|---|
| Who performs it | The entity or designated personnel | An authorized external vendor |
| Vantage point | Inside the network, often credentialed | Outside the network, unauthenticated |
| Typical cadence | Quarterly and after changes | Quarterly under program rules |
| Primary goal | Find local weaknesses and missing patches | Show what an outsider can exploit |
| Scope source | Asset inventory of in-scope systems | Declared public address list |
| Acceptance | Internal review and remediation record | Vendor report accepted by the acquirer |

The two perspectives are complementary. An internal-only program misses exposed services. An external-only program misses internal weaknesses. Most entities need both.

## Scan pipeline

```mermaid
flowchart TD
    A["Asset list and credentials"] --> B["Configure scan policy"]
    B --> C["Run internal scan"]
    C --> D["Validate findings"]
    A --> E["Declare external addresses"]
    E --> F["ASV performs external scan"]
    F --> D
    D --> G["Assign owner and severity"]
    G --> H["Remediate"]
    H --> I["Rescan"]
    I --> J{"Accepted"}
    J -->|"Yes"| K["Archive report and evidence"]
    J -->|"No"| G
```

The diagram shows both scan streams merging into a common validation and remediation workflow. Closure requires a rescan. A report is archived only after acceptance. Failed reports are retained because they show the discovery and fix history.

## Scan policy and tuning

A scan policy controls what the tool does. Define the port range, the checks enabled, the credentials used, the timing, and whether intrusive tests are allowed. Broad port ranges increase coverage and time. Intrusive tests may disrupt fragile services and should run in a lab or maintenance window.

Tune false positives with evidence. A web server may report an old version because it returns a legacy banner. Record the verification and suppress the finding with an approver and a date. Do not suppress an entire class of findings because one was wrong.

Credential health deserves a pre-flight check. Before each scheduled scan, verify authentication against a sample of targets. A failed login may cause the scanner to fall back to unauthenticated mode silently. Treat that as a coverage failure and rerun the scan.

## Practical scan inventory check

The following Python script compares an asset inventory to a list of scanned hosts and reports unscanned assets. It is illustrative and NOT_TESTED.

```python
import csv
from pathlib import Path

# Synthetic scan coverage checker.
INVENTORY = Path("synthetic_inventory.csv")
SCANNED = Path("synthetic_scanned_hosts.csv")

with INVENTORY.open(newline="", encoding="utf-8") as handle:
    in_scope = {row["hostname"] for row in csv.DictReader(handle)
                if row["in_cde"].strip().lower() == "yes"}
with SCANNED.open(newline="", encoding="utf-8") as handle:
    scanned = {row["hostname"] for row in csv.DictReader(handle)}

print("unscanned:", ", ".join(sorted(in_scope - scanned)) or "none")
```

Purpose: find in-scope assets absent from a scan report. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: CSV files with a `hostname` column; the inventory also has `in_cde`. Execution: `python scan_coverage.py` with both CSV files present. Expected output: a comma-separated list of host names or `none`. Error handling: missing files raise `FileNotFoundError`. Security considerations: inventories are sensitive architecture data. Limitations: the script compares names only; address changes and aliases can cause false gaps. Testing method: create synthetic files with one deliberately missing host and confirm it appears.

## Authenticated scan mechanics

An authenticated scan logs in to a target and reads local state. This lets the scanner compare installed versions to advisories, inspect configuration files, and check account settings. The information is far richer than a banner grabbed over a network connection.

Set up the account carefully. Use a dedicated service identity with read-only access where the tool permits. Place it in a group that can read configuration but cannot change it. Store the password in the scanner's credential store with rotation. Restrict the scanner's source address so the credentials are useful only from that host.

Different platforms need different credential types. Windows hosts often use a domain account with remote access. Linux hosts use secure shell keys or an account with a password. Network devices use a read-only community string or an authorized key. Document each type and its rotation schedule.

Verify credentials before each run. A failed authentication may produce a report that looks normal but lacks depth. Include a credential health check in the scan procedure and rerun the scan if any critical target did not authenticate.

> [!warning]+ Protect scan credentials
>
> Scan credentials can read large parts of the environment. Never place them in a shared script, a ticket, or a chat message. If a credential is exposed, rotate it immediately and review the scanner logs for unexpected use.

## Coverage validation and gap handling

Coverage is the most common weakness in a scanning program. Validate it in three ways. First, compare the scan report's target list to the asset inventory. Second, check that each target returned results rather than a timeout or an authentication error. Third, sample a few known services and confirm the scanner reported them.

Gaps need documented treatment. Some systems cannot be scanned because an agent is not supported, a device is too fragile, or an air gap prevents access. For each gap, record the reason, an alternative check such as a manual configuration review, the person responsible, and the next review date. An undocumented gap is treated as a coverage failure during assessment.

Cloud environments add a twist. Assets appear and disappear quickly. Use the cloud provider's API to generate the target list at scan time rather than maintaining a static file. Tag in-scope resources consistently so the query is reliable.

## Scheduling and operational safety

Scans consume bandwidth and can affect fragile services. Schedule them in a maintenance window agreed with operations. Notify the payment operations team so an unusual alert is not mistaken for an attack. Define a stop condition: if checkout latency exceeds a threshold, halt the scan.

Start with a small pilot on a non-production representation of the environment. Confirm the scan policy does not disrupt services. Then expand to the full target list. Keep intrusive checks disabled in production unless the tool's safe mode cannot provide adequate coverage and a window has been approved.

Coordinate the external scan with the vendor. The vendor needs the correct address list and a contact who can authorize a stop. After the scan, confirm that no service was affected and record the outcome.

## Reporting and metrics

A scan program should produce a short management report each cycle. State the number of targets, the coverage percentage, the count of findings by severity, the number closed, and the number of exceptions past expiry. Note any gap and its treatment. Keep the detailed findings in the working register.

Track trends rather than single snapshots. A coverage percentage that falls over several quarters suggests the inventory is drifting. A rising count of reopened findings suggests remediation is not durable. A fall in reported findings paired with lower coverage is a warning sign, not an improvement.

## Evidence and record keeping

Keep the asset list, scan policy, credential rotation record, raw reports, remediation records, and final accepted reports. Record the date of each scan and the identity of the person or vendor who ran it. Link each remediation to the finding identifier. A reviewer should be able to trace a finding from discovery to closure.

## Failure modes and limitations

- Scanning an outdated asset list.
- Credential expiry causing silent degradation.
- Scans run during peak payment hours and affecting service.
- Failed reports discarded instead of retained.
- External address list missing a public endpoint.
- Findings marked false positive without evidence.
- Treating a clean scan as proof of no vulnerabilities.

Scanners find known issues with recognizable signatures. They do not find business logic flaws, chained attacks, or many configuration weaknesses that require context. Penetration testing and secure development cover those gaps.

## Worked example: a quarterly cycle

A fictional merchant runs its internal scan in the first week of each quarter using a credentialed policy. The scan covers forty in-scope assets. Three findings appear: one missing patch on a CDE server, one weak configuration on a network device, and one false positive caused by a banner.

The team verifies the false positive with a configuration export and suppresses it with an approver. They patch the server and correct the device configuration through change control. A rescan shows no open findings. The external scan by the authorized vendor runs in the same month and finds one exposed administrative port. The team restricts it at the edge firewall and obtains a passing report.

The evidence pack contains both reports, the remediation records, the suppression note, and the coverage check output. The assessor can see that the program ran and that findings were handled.

## Common mistakes

- Scanning only once a year.
- Using a single unauthenticated policy for everything.
- Letting credentials expire unnoticed.
- Omitting network devices and workstations.
- Failing to rescan after remediation.
- Running intrusive checks against production without a window.
- Discarding failed scan reports.

## Tool selection and maintenance

Choose a scanner that supports the platforms in the environment and produces reports in a usable format. Evaluate it in a lab with synthetic systems. Check how it handles authentication, how it reports confidence, and whether it can export findings for automation. Avoid tools whose reports cannot be parsed, because manual analysis does not scale.

Keep the tool and its vulnerability data current. An outdated ruleset will miss recent issues. Record the version used for each scan. If the tool is cloud-based, confirm where scan data is stored and who can access it.

## External scan engagement in detail

The external scan engagement begins with a declaration. The entity lists every public address and domain that falls within the validation scope. Each entry has an owner and a business purpose. The list is reconciled with the asset inventory and with public DNS records so an old endpoint is not forgotten.

The vendor then confirms the target list and the testing window. The entity confirms that scanning is permitted for those addresses. This written confirmation matters because an address may be hosted by a provider whose acceptable use policy restricts scanning. The vendor performs the scan and delivers a preliminary report.

The entity reviews each finding. Some findings apply to a service that is intentionally public, such as the storefront. Others point to a forgotten administrative interface. The team remediates, submits the fixes, and requests a rescan. The final accepted report and the earlier report are stored together.

## Internal scan implementation in detail

Internal scanning is usually run by the security team. Build a dedicated scan host inside the network with a controlled source address. Give it a route to each in-scope zone through the firewall, but restrict it to scanning purposes. Log connections from the scanner so its activity is distinguishable from an attacker.

Define scan policies per zone. A policy for servers may use credentials and broad port checks. A policy for network devices may use device-specific checks and read-only credentials. A policy for fragile appliances may use safe checks only. Keeping policies separate avoids a single setting that is unsafe for one class of device.

Store scan results in a central register with stable finding identifiers. When the same finding recurs across quarters, the register shows the history. Recurrence is a signal that remediation was not durable or that a build image still contains the flaw.

## Scan policy template

Document each scan policy in a short record with these fields: policy name, target group, credential type, port range, enabled checks, timing, intrusive settings, owner, and review date. Keep one policy per platform class so settings are appropriate.

A sample policy for CDE servers uses a read-only domain account, ports 1 through 65535, current vulnerability checks, safe checks enabled in production, and a maintenance window. A policy for network devices uses device-specific credentials and a narrower check set. A policy for the external engagement is owned by the vendor but should be described in the contract.

Review policies after a tool upgrade and at least annually. A policy that has not been reviewed may contain disabled checks that were turned off for a temporary reason.

## Common mistakes in detail

- Treating a clean scan as proof of security. A scanner finds known signatures with recognizable patterns.
- Scanning from a source that cannot reach the targets. The report will show clean systems that were never tested.
- Using one credential for every platform. A single exposed credential then opens all of them.
- Running scans during peak payment windows. Availability incidents are a real risk.
- Suppressing findings without evidence. Record the reason and the approver.
- Forgetting to include network devices and workstations in the target list.
- Keeping only the final external report. The failed reports show that remediation happened.

## Case: a coverage gap

A fictional merchant runs its quarterly internal scan and receives a clean report. A coverage check compares the report to the inventory and finds four CDE servers absent. Investigation shows that a firewall change placed those servers behind a different route that the scanner could not reach.

The team corrects the scan source, reruns the policy, and finds two missing patches on the previously unreachable servers. They remediate and rescan. The evidence pack now contains the first incomplete report, the coverage check, the corrected report, and the remediation records. The assessor sees a program that detects its own gaps. This is stronger evidence than a perfect report with no explanation.

## Glossary for scanning programs

A target is a system or address the scanner tests. A credential is a set of authentication values used for deeper inspection. A policy is the configured set of checks. A finding is a reported weakness. Coverage is the proportion of the intended targets actually tested. A rescan confirms remediation. An acceptance rule decides whether an external scan passes. A gap is a target that could not be scanned. Keep these terms consistent in the register, the report, and the management summary.

## Review questions with model answers

Why use credentials? A credentialed scan reads installed versions and local configuration. An unauthenticated scan sees only network-visible services.

Why compare the target list to the inventory? A scan that misses a CDE asset gives false assurance. Coverage is as important as findings.

Why keep failed reports? They show that problems were found and remediated. A clean report without history is less convincing.

Why schedule scans outside peak payment hours? Scans consume resources and can disrupt fragile services. A maintenance window reduces risk.

What does a passing external scan prove? It proves that no unacceptable findings were reported for the declared targets at that time. It does not prove the absence of all vulnerabilities.

## Study checklist

Confirm that you can explain why internal and external scans answer different questions. Describe how credentials change scan depth. Name two coverage checks. Explain why scans run outside peak payment hours. State what a passing external scan does and does not prove.

## Final notes

Scanning is a measurement, not a fix. The value comes from the actions that follow a report. A program that scans quarterly and remediates quickly reduces exposure. A program that scans quarterly and files the reports does not. Keep the focus on closure and verification.

A final practical rule: never let a scan be the only evidence that a control works. Pair reports with configuration review, access review, and testing. Each method has blind spots. Together they form a more reliable picture.

## Summary

Run credentialed internal scans and authorized external scans on a recurring schedule. Keep target lists accurate, validate findings, remediate, and rescan. Preserve all report versions as evidence and remember that scanning finds known issues, not every flaw.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC Approved Scanning Vendors](https://www.pcisecuritystandards.org/assessors_and_solutions/approved_scanning_vendors/) — PCI Security Standards Council. Accessed 2026-11-27.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP Foundation. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
