---
title: File Integrity Monitoring
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - fim
  - change-detection
  - monitoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-53 Rev. 5 (SI-7)
---

# File Integrity Monitoring

> [!info]+ Key idea
>
> File integrity monitoring detects unauthorized changes to critical files. In a cardholder data environment it alerts on changes to system binaries, configuration, and payment application files that could indicate tampering.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

An attacker who compromises a server often changes files. They may replace a binary, add a backdoor script, alter a configuration file, or modify an application that handles payments. File integrity monitoring (FIM) detects those changes by comparing current files to a trusted baseline.

PCI DSS expects a mechanism that alerts personnel to unauthorized changes in the cardholder data environment. FIM is the usual implementation. It does not prevent change. It makes change visible so the organization can respond.

This note explains what to monitor, how baselines work, how alerts are generated, and how to handle legitimate change. It connects to [[25-Logging-and-Monitoring-PCI]] for alert review and [[27-Secure-Software-Development-PCI]] for change control.

## Historical background

Early FIM tools were host-based agents that computed checksums of files and compared them daily. They produced long reports that operators learned to ignore. Tripwire and AIDE became well-known implementations. Modern platforms integrate FIM into endpoint detection and log management systems, with central policy and correlation.

The field learned an important lesson: an alert that fires on every legitimate patch is useless. Effective FIM requires integration with change control so expected changes are known and suppressed, while unexpected changes are escalated.

## Core concepts

- Baseline. A recorded snapshot of file attributes and hashes at a trusted point in time.
- Hash. A fixed-length digest computed from file content. A change in content changes the hash.
- Attribute. A file property such as owner, permissions, size, or modification time.
- Alert. A notification that a monitored file changed relative to the baseline or policy.
- Allowlist. A list of files or paths whose changes are expected.
- Agent. Software installed on a host that performs monitoring.
- Agentless monitoring. Monitoring performed from a remote scanner without a local agent.
- Drift. Accumulated deviation from the expected configuration.

> [!important]+ Hashes prove change, not intent
>
> A changed hash means the file differs. It does not prove malice. A legitimate patch, a configuration update, and an attacker modification all produce changes. Investigation determines which.

## What to monitor

Monitoring everything produces noise. Choose files whose change matters to payment security.

- Operating system binaries and libraries in system directories.
- Security tool binaries and their configuration.
- Payment application code and configuration files.
- Web server configuration and public-facing scripts.
- Database configuration and stored procedure definitions where applicable.
- Startup scripts, scheduled tasks, and service definitions.
- Authentication configuration such as password policy and access control files.
- Certificate and key files, where monitoring the file metadata is appropriate.
- Log rotation and logging configuration files.

Exclude files that change constantly by design, such as temporary files, caches, and application logs. Include their parent directories with narrow exclusions so an attacker cannot hide a file in an excluded path.

## How FIM works

1. Define policy. List the paths to monitor and the attributes to check.
2. Establish a baseline. On a trusted system, compute hashes and record attributes.
3. Protect the baseline. Store it off-host or in a protected database so an attacker cannot rewrite it.
4. Run checks on a schedule or in real time.
5. Compare current state to the baseline and generate alerts for differences.
6. Triage each alert against change records.
7. Update the baseline after an approved change.

```mermaid
flowchart TD
    A["Trusted system state"] --> B["Compute baseline hashes"]
    B --> C["Store baseline off host"]
    D["Scheduled or real-time check"] --> E["Compare files to baseline"]
    E --> F{"Difference found"}
    F -->|"No"| G["Record clean check"]
    F -->|"Yes"| H["Generate alert"]
    H --> I{"Approved change"}
    I -->|"Yes"| J["Update baseline with record"]
    I -->|"No"| K["Open security incident"]
```

The diagram shows the loop. The baseline is created from a trusted state and stored away from the host. Checks generate alerts on differences. An approved change updates the baseline with a record. An unexpected change opens an incident.

## Implementation approaches

- Host agent. Installed on each CDE server. Provides detailed monitoring and immediate alerts. Requires deployment and maintenance.
- Agentless scanner. Connects remotely and checks files. Easier to deploy but less frequent and may lack coverage of local changes.
- Central platform. Collects events from agents, correlates with change records, and stores baselines centrally. Common in larger environments.

Choose the approach that matches the platform and operational capacity. A small environment can use an open-source agent on each server with alerts forwarded to the log collector. A large environment benefits from a central platform with policy management.

## Practical example with AIDE

AIDE is an open-source host-based integrity tool. The following commands illustrate a lab baseline and check. They are NOT_TESTED and use synthetic paths.

```bash
# Illustrative only, NOT_TESTED.
# Initialize an AIDE database on a lab host.
sudo apt-get install -y aide
sudo aide --init
sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Check the system against the baseline.
sudo aide --check
```

Purpose: create a trusted baseline and check for changes. Prerequisites: Debian or Ubuntu lab host with sudo. Dependencies: the `aide` package. Installation: shown in the first command. Execution: run the init step on a freshly built, trusted system, then check periodically. Expected output: the init command creates a database file; the check reports added, removed, or changed files, or states that nothing changed. Error handling: a missing database causes an error; run init first. Security considerations: store the database outside the monitored host where possible, because an attacker may alter a local copy. Limitations: AIDE checks at scheduled times, not continuously, and the default configuration may be noisy. Testing method: create a synthetic file in a monitored directory and confirm the check reports it.

## Baseline management in detail

A baseline is only as good as the moment it was created. Build systems from a trusted image, apply patches, and verify that no unexpected software is present before initialization. Record the host name, the image identifier, the patch level, and the name of the person who created the baseline. This record lets an assessor judge whether the starting state was trustworthy.

Store the baseline database in a location the monitored host cannot modify. A central management server or a controlled repository is preferable. If the tool stores a local copy, protect it with file permissions and monitor it as a critical file. An attacker who can rewrite the baseline can hide all changes.

Rebuild the baseline after approved changes. Bundle the update with the change record so the reason is documented. Never rebuild a baseline simply to silence an alert. That practice destroys the evidence and defeats the control.

Define a naming convention for baselines that includes the date and system role. Keep previous versions for a defined period. If a change is later found to be malicious, an older baseline helps determine what changed.

## Platform comparison

| Approach | Strength | Limitation |
|---|---|---|
| Host agent with central console | Real-time alerts and central policy | Requires deployment and a management platform |
| Open-source host tool | Low cost and transparent operation | Needs scripting for central collection |
| Endpoint detection platform | Correlates file changes with other signals | May be complex and costly |
| Agentless scan | No agent to deploy on fragile systems | Lower frequency and limited depth |

Choose based on the platform and the team's ability to operate it. A small environment can use an open-source agent per host with alerts forwarded to the log platform. A larger environment benefits from central policy and correlation.

## Worked example: detecting an unexpected change

A fictional merchant receives a file integrity alert at 02:14 on a CDE application server. The changed file is a script in the application directory. The reviewer checks the change calendar and finds no approved deployment in that window.

They preserve the alert record and copy the current file hash into the incident ticket. They compare the file to the known good version from the build repository and find that a new line writes transaction data to a temporary file. The team treats it as a security incident, isolates the host, and begins an investigation using the logging program.

The root cause proves to be a compromised deployment credential used by a former contractor. The team rotates the credential, rebuilds the host from a trusted image, and reviews other systems for the same credential. The baseline for the rebuilt host is created with a record. The incident record links to the alert and the change review. This example shows how FIM becomes valuable when it is connected to logging and incident response.

## Alert triage

Every alert needs an outcome. Triage asks three questions. Was there an approved change record? Does the change match the record exactly? Could an attacker have made the change?

If the answer to the first two is yes, update the baseline and close the alert with a reference to the change record. If not, open an incident and preserve evidence before investigating. Do not simply accept an unexpected change and rebuild the baseline. That destroys the evidence of what happened.

Track alert volume and the proportion that are expected. A high expected rate means the policy is too broad or change control is not feeding the FIM process. Tune the policy by adding narrow exclusions, not by disabling monitoring.

## Integration with change control

FIM works best when the change process notifies it. A change record that modifies a monitored file should automatically create an expected-change entry with a window. Alerts inside that window match the record. Alerts outside it escalate.

If integration is not possible, require the change owner to notify the security team before deployment. The security team records the window and the files affected. This manual link is weaker but workable for small environments.

## Evidence and assessment

An assessor expects the FIM policy, a baseline creation record, a sample of alerts, triage records, and evidence that alerts reach personnel. They may ask how a change to a critical file would be detected. Demonstrate by creating a synthetic change in a lab and showing the alert.

Include the policy scope in the evidence pack. If the policy excludes a directory that contains payment application code, the assessor will question it. Document why each exclusion is safe.

## Failure modes and limitations

- Baseline created after a compromise, capturing the attacker's changes as normal.
- Baseline stored on the monitored host and altered by an attacker.
- Monitoring too many files and drowning in alerts.
- Alerts not reviewed.
- Expected changes not communicated, causing false incidents.
- Agent disabled during maintenance and never re-enabled.
- Exclusions broad enough to hide malicious files.

FIM detects file changes but not memory-only attacks, legitimate abuse of access, or changes made by an authorized administrator through an approved process. It complements logging and access control rather than replacing them.

## Common mistakes

- Monitoring logs and temporary files.
- Ignoring alerts because they are usually benign.
- Rebuilding the baseline to silence an alert.
- Forgetting to monitor configuration files.
- Allowing the same account to modify files and approve baseline updates.
- Storing the baseline without protection.

## Detailed configuration example

A lab configuration shows how policy choices become checks. The following is a simplified AIDE configuration fragment. It is illustrative and NOT_TESTED.

```text
# Illustrative AIDE configuration fragment.
/etc  R+sha256
/usr/bin  R+sha256
/usr/sbin  R+sha256
/opt/payapp  R+sha256
/var/log  !
/tmp  !
```

The `R` flag checks file attributes and contents. `sha256` selects the hash algorithm. The `!` entries exclude directories that change constantly. In a real configuration, exclusions must be narrow and justified. Excluding an entire directory can hide a malicious file placed there.

After editing the configuration, initialize the database on a trusted system and store it off host. Run a check and confirm that a synthetic change in a monitored directory produces an alert. Test that a change in an excluded directory does not produce noise, then review whether that exclusion is truly safe.

## Common mistakes in detail

- Creating the baseline after a compromise. If the host was already altered, the altered state becomes normal. Build from a trusted image.
- Rebuilding the baseline to close an alert. This destroys evidence. Investigate first.
- Monitoring high-churn directories. Logs and temporary files generate noise that hides real alerts.
- Storing the baseline on the host. An attacker can rewrite it.
- Ignoring configuration files. Binaries matter, but so do the files that configure authentication and payment behavior.
- Treating an alert as a finding without investigation. Most changes are legitimate; the point is to know which.
- Failing to connect FIM to incident response. An alert with no response path is just noise.

## Policy documentation

Write the FIM policy as a short document with four parts. First, list the paths and attributes monitored on each platform. Second, state the check frequency. Third, describe how alerts reach personnel and how they are triaged. Fourth, explain how baselines are updated and who approves it.

Review the policy when applications change. A new payment service adds new file paths that need monitoring. A retired service leaves paths that can be removed from the policy. The review record shows that the policy follows the architecture.

## Case: rebuilding a baseline safely

A fictional service provider completes an approved patching change on a CDE server. The change record lists the affected files and the maintenance window. Before the window, the security team exports the current baseline for reference. During the window, the patch modifies monitored binaries. FIM alerts appear as expected.

The reviewer matches each alert to the patch inventory. All changes correspond to the approved packages. The team updates the baseline and records the change identifier and the approver. They keep the previous baseline for a defined period.

A week later, an alert appears for a configuration file that was not part of the patch. The reviewer finds no change record. Investigation shows that an administrator edited the file directly to fix a problem during the incident. The team treats it as an unauthorized change, reverts it through change control, and records a lesson: emergency fixes must still produce a change record. This case shows how a trusted baseline and disciplined triage work together.

## FIM and the assessment

An assessor may ask how unauthorized changes to critical files are detected. A complete answer names the tool, the monitored paths, the check frequency, the alert path, and the triage process. It points to a sample alert and its record. It explains how baselines are updated and who approves.

If the tool is agentless and checks weekly, say so. The assessor will judge whether weekly detection is adequate for the risk. If certain directories are excluded, explain why an attacker cannot hide payment application changes there. Honest limitations are easier to defend than vague claims.

## Glossary and operating principles

A baseline is a trusted snapshot of file attributes and hashes. A hash is a digest of file content. An attribute is a property such as owner or permissions. A check compares current state to the baseline. An alert reports a difference. An exclusion is a path the policy ignores. An allowlist is a set of expected changes. A verifier is the person who confirms an alert. A custodian protects the baseline.

Four principles guide the program. First, build the baseline on a trusted system. A compromised starting point makes every later check meaningless. Second, protect the baseline away from the host. Third, keep the policy narrow. Monitoring high-churn paths creates noise that hides real events. Fourth, connect alerts to change control. An expected change should be identifiable without an investigation.

Record the tool version and the policy version with every check. A change in either can alter results. When the tool is upgraded, run a comparison against the previous tool on the same host to confirm consistent behaviour.

## Review questions with model answers

Why build the baseline on a trusted system? If the system was already compromised, the attacker's changes become the accepted normal state. A baseline created after an incident is not evidence of integrity.

Why store the baseline off host? An attacker who gains administrative access can rewrite a local baseline and hide all changes. A protected central store removes that option.

Why avoid monitoring high-churn directories? Logs, caches, and temporary files change constantly. Alerts from those paths bury meaningful changes in noise.

What does a changed hash prove? Only that the file differs from the baseline. A patch, an administrator fix, and an attacker modification all produce changes. Investigation determines which.

Why connect FIM to change control? An expected change should be identifiable without an investigation. When change control feeds the tool, alerts inside an approved window can be matched to a record.

Why retain previous baseline versions? If a change is later found malicious, an older baseline helps reconstruct what changed. It also supports incident investigation.

Why investigate before updating a baseline? Updating to silence an alert destroys evidence. Investigate first, then update with a record if the change was approved.

What can FIM not detect? Memory-only attacks, misuse through legitimate access, and changes made through approved processes. It complements logging and access control.

## Study checklist

Confirm that you can explain what a baseline is, why it must be built on a trusted system, and why it should be stored off host. Name three file classes worth monitoring and two classes to exclude. Describe the triage decision tree: approved change, update baseline; unexpected change, open incident. Explain why rebuilding a baseline to silence an alert is harmful.

Think through a failure scenario. An attacker changes a payment script at 03:00. The tool checks at 06:00 and alerts. The reviewer finds no change record and opens an incident. The investigator preserves the alert and the file hash before touching the host. The team rebuilds from a trusted image and creates a new baseline with a record. Every step leaves evidence. This is the outcome the control exists to produce.

A second scenario is a legitimate patch. The change record lists the affected files and the window. Alerts appear during that window and match the package inventory. The reviewer updates the baseline with the change identifier. No incident is opened. Both scenarios are normal; the difference is the change record.

## Final notes

Document the check frequency in the policy and confirm the tool actually runs at that frequency. A missed scheduled check is a gap, not a clean result. Monitor the scheduler itself. Record the outcome of each check even when nothing changed, because the record proves the control ran. Keep these records with the same retention discipline as other audit evidence so an assessor can review a full history of checks.

FIM is most valuable when it is boring. A well-tuned program produces few alerts, each with a clear outcome. A noisy program produces many alerts that nobody reads. If your alert volume is high, tune the policy by narrowing exclusions and by linking expected changes, rather than by turning monitoring off.

Keep a short record of every baseline rebuild with the reason and the approver. Over time the rebuild history shows whether change control is working. Frequent unexplained rebuilds indicate a problem with the process.

Test the alert path periodically with a synthetic change in a lab. Confirm that the alert reaches a person and that the person can find the triage procedure. A control that works on paper but not in practice is a common assessment finding.

## Summary

Define a narrow policy, build the baseline on a trusted system, protect it off host, review alerts, and connect expected changes to the change process. Record the policy, alerts, and triage as evidence. Remember that a changed hash proves difference, not intent.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, SI-7 Software, Firmware, and Information Integrity](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [AIDE documentation](https://aide.github.io/) — AIDE Project. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CISA Supply Chain guidance](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
