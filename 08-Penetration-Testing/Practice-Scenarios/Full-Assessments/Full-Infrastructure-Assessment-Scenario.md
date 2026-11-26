---
title: Full Infrastructure Assessment Scenario
aliases:
  - Infrastructure Assessment Lab
  - Mixed OS Assessment Scenario
tags:
  - penetration-testing
  - scenario
  - full-assessment
  - infrastructure
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Full-Assessments
difficulty: advanced
---

# Full Infrastructure Assessment Scenario

> [!info]+ Key idea
> In this scenario the learner assesses a mixed Linux and Windows infrastructure in an isolated lab and produces a consolidated report that combines network, host, and configuration findings.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Full Infrastructure Assessment Scenario. This scenario asks the learner to assess a mixed infrastructure lab that contains Linux servers, Windows servers, network services, and containerized applications. The learner must apply the full lifecycle across different platform types and produce one consolidated report. The scenario emphasizes breadth and consistency rather than depth in a single technology.

An infrastructure assessment differs from a single host exercise. The tester must keep a common method across platforms, use comparable evidence standards, and report findings in one risk ranked list. The learner must also respect a scope that includes some hosts and excludes others. The scenario builds on [[Full-Network-Pentest-Scenario]] and adds platform diversity.

The deliverable is a consolidated report using [[Internal-Infrastructure-Report-Template]] or [[External-Infrastructure-Report-Template]] as appropriate, with an inventory, findings, and remediation plan. The scenario contains no solution note, so the learner self-reviews against the Expected Observations and the quality checklist.

## Difficulty Level

Advanced. The learner must be comfortable with both Linux and Windows enumeration concepts and with reading output from multiple tools. The learner should have completed the network, enumeration, vulnerability, and privilege modules. No new exploit technique is required. The difficulty comes from managing a broad surface and keeping evidence consistent across platforms.

A common failure is to use one tool's output as truth for every host. The learner must choose platform appropriate commands and explain each choice. Another failure is to write findings in platform specific language that a business reader cannot follow. The learner should read [[Introduction-to-Penetration-Testing-Reports]] and [[Technical-Summary]] before drafting.

## Estimated Completion Time

Seven to nine hours across two sessions. Scoping and setup take one hour. Inventory and host discovery take one hour. Platform specific enumeration takes two hours. Vulnerability review and verification take ninety minutes. Safe validation takes one hour. Evidence organization takes forty five minutes. Report writing takes ninety minutes. Cleanup takes thirty minutes. A team can divide platform work but must use one evidence standard.

## Learning Objectives

After completing this scenario the learner can:

1. Define a scope that covers multiple platforms and excludes named assets.
2. Build a single asset inventory from mixed platform discovery data.
3. Enumerate Linux and Windows hosts with native and standard tools.
4. Review network services and containerized components consistently.
5. Verify findings manually on each platform before reporting.
6. Rate findings with CVSS v4.0 and present them in one ranked list.
7. Keep evidence naming and interpretation consistent across platforms.
8. Write remediation advice that is specific to each affected platform.

Each objective is checked by a reviewer who verifies that the inventory and findings cover every in-scope asset.

## Background Story

Northwind Labs builds a fictional branch infrastructure in an isolated virtual network. The branch runs a Linux file server, a Windows file server, a Linux web host, a Windows application host, and a small container platform. A domain controller and a public facing router are explicitly out of scope. The company wants a single assessment that covers the in-scope assets and ranks the risks together.

The engagement letter authorizes scanning and read-only enumeration of the named hosts, authenticated checks with lab accounts where stated, harmless validation, and documentation. It prohibits denial of service, credential harvesting, log deletion, and testing the out-of-scope assets. The learner must keep all activity inside the letter.

The story is fictional and local. All names and addresses are lab reserved. The learner should treat the engagement letter as the authority and write the scope before touching a host.

## Lab Architecture

The lab uses an internal-only virtual switch on `192.168.56.0/24`. In-scope hosts are a Linux file server at `192.168.56.60`, a Windows file server at `192.168.56.62`, a Linux web host at `192.168.56.61`, a Windows application host at `192.168.56.64`, and a container host at `192.168.56.65`. Out-of-scope assets are a domain controller at `192.168.56.20` and a simulated router at `192.168.56.1`.

The Linux hosts expose SSH, HTTP, and SMB through a compatible service. The Windows hosts expose SMB and remote procedure call. The container host exposes a management API on a local port and one application container. The lab uses fictional data and benign configuration weaknesses such as verbose banners, permissive shares, and unauthenticated management endpoints.

Snapshots exist for all virtual machines. The container platform can be reset with a documented command. The learner verifies isolation and records snapshot names before starting.

## Required Software

The attacker workstation needs Nmap, `dig`, `curl`, `smbclient`, `enum4linux-ng`, a browser, a proxy, and optional PowerShell or Windows management tools supplied by the instructor. A vulnerability scanner may be used if configured only for the named hosts. The learner records tool versions and reads help output before use.

Illustrative inventory command:

```bash
nmap -sV -sT -p 22,80,135,139,443,445,5985 192.168.56.60 192.168.56.61 192.168.56.62 192.168.56.64 192.168.56.65
```

The learner explains that an explicit host list prevents accidental scanning of the out-of-scope router and controller. The learner should never use a whole-subnet range in this scenario. All tools are legitimate and are used only in the lab.

## Network Topology

All in-scope and out-of-scope assets share the segment. The diagram marks the boundary so the learner can see which hosts are permitted.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|In scope| B["Linux File Server 192.168.56.60"]
  A -->|In scope| C["Linux Web Host 192.168.56.61"]
  A -->|In scope| D["Windows File Server 192.168.56.62"]
  A -->|In scope| E["Windows App Host 192.168.56.64"]
  A -->|In scope| F["Container Host 192.168.56.65"]
  A -->|Out of scope| G["DC and Router"]
```

The learner should read the diagram as a target list. The out-of-scope group is visible but is never probed. If a scan returns a response from an out-of-scope address, the learner records it as incidental and does not investigate further.

## Scope and Authorization

The letter names five in-scope hosts and explicitly excludes the controller and router. It authorizes scanning, service enumeration, read-only configuration review, authenticated checks with provided lab accounts, and harmless validation. It prohibits credential harvesting, destructive actions, log modification, and container escapes that affect the host.

The learner writes the scope, exclusions, test window, and emergency stop in the activity log. The learner configures the scanner target list with the five named addresses. The learner verifies the list twice before starting. Scope errors in mixed environments are common because tools often default to subnet ranges.

Data handling follows [[Data-Handling-and-Privacy]]. Lab accounts are used by role label only. No credential value appears in notes or reports. Evidence stays in the lab folder. See [[In-Scope-and-Out-of-Scope-Assets]] for the planning method.

## Initial Conditions

All virtual machines are powered on. Snapshots and the container reset procedure exist. The attacker workstation has the listed tools. The learner has the letter and an empty activity log. No testing has occurred.

The learner verifies isolation with a routing table check and records that no adapter is bridged. The learner records snapshot names and the start time. The learner writes the phase order into the activity log with placeholders for completion times. This supports [[Phase-Completion-Criteria]].

The learner prepares a single inventory table with columns for host, platform, role, in-scope status, evidence file, and verification. The table is filled as hosts are discovered. A consistent table prevents platform specific notes from drifting apart.

## Starting Information

The learner starts with the five in-scope addresses, the two out-of-scope addresses, and the platform hints from the story. No service list is provided. The learner must discover everything.

The first action is DNS and host discovery limited to the in-scope list. The learner records which addresses respond. The learner then performs a service scan on each named host. The learner writes raw output to files before interpretation.

The learner should not assume that the platform hint is correct. A host reported as Linux might run a Windows compatible service. The directory is the authority. The learner records any mismatch as an observation.

## Reconnaissance Tasks

The learner gathers DNS data for the in-scope hosts using `dig` against the lab resolver. The learner records A and PTR records and any SRV records that hint at services. The learner checks zone transfer behavior and records the result.

The learner then performs host discovery with a scan limited to the named addresses. The learner builds an attack surface map that lists each live host, its names, and its likely role. The learner records the out-of-scope addresses in a separate row marked excluded, without probing them.

The learner reviews HTTP headers on the web host and container management endpoint with `curl -I`. Headers are clues about technology and version. The learner records them as observations. Reconnaissance ends with a phase completion note and a short paragraph that describes the environment.

## Enumeration Tasks

The learner enumerates each platform with appropriate commands. On Linux hosts the learner records SSH banners with `nc` or `curl`, lists SMB shares with `smbclient -L`, and reviews HTTP routes with a browser and proxy. On Windows hosts the learner uses `enum4linux-ng`, `smbclient`, and read-only registry or service views if the letter allows.

On the container host the learner reviews the management endpoint with `curl` and records which API routes respond. The learner does not attempt to escape the container or access the host filesystem through the container. That would exceed the activity list.

The learner records service versions and compares them across hosts. Consistency matters because the report will rank findings together. A version string is recorded with its source command. The learner marks each service as confirmed or ambiguous.

The learner ends with a consolidated service table that covers every in-scope host. Each row cites an evidence file. The table is the input to vulnerability analysis.

## Vulnerability Analysis Tasks

The learner reviews the consolidated inventory for weaknesses. The learner groups candidates into categories such as information disclosure, weak configuration, missing authentication, and outdated components. The learner uses the OWASP Top 10 2025 for web components and vendor advisories for platform components. SSRF is inside A01:2025, not a standalone category.

For each candidate the learner requires two observations or one observation plus a vendor documented precondition. The learner verifies a version based finding by comparing the exact version string to the advisory. The learner verifies a configuration finding by repeating the read-only check. The learner records false positives with reasons.

The learner assigns CVSS v4.0 Base vectors using the current metric names. The learner remembers that Attack Requirements is part of Base, Scope is retired, and User Interaction uses Passive or Active. The learner adds business context separately because a score alone does not tell a client what to fix first.

The learner checks the CISA Known Exploited Vulnerabilities catalog for observed product versions and records identifiers without quoting a fixed entry count. The learner uses EPSS as a prediction only. Manual verification follows [[Manual-Vulnerability-Verification]].

## Exploitation Validation Tasks

Validation is harmless. The learner demonstrates each finding with the smallest safe observation. A verbose banner is shown by reading it. A permissive share is shown by listing it. An unauthenticated management endpoint is shown by a read-only request. The learner does not write files, delete records, or cause a denial of service.

Where a web component is involved, the learner sends a benign input and records the response difference. The learner does not use a destructive payload. Where a container management API is involved, the learner reads a status endpoint and stops. The learner does not attempt container escape.

If a finding cannot be validated without a prohibited action, the learner records it as configuration review only and states the limitation. The report does not claim exploitation that did not occur. The learner cites [[Safe-Validation-in-Labs]] and [[Exploit-Validation-Methods]].

The learner records that all validation stayed inside the five named hosts. The activity log shows the exact commands and their times.

## Privilege Analysis Tasks

Privilege analysis is read-only. On each platform the learner records the current account context and group memberships where a lab account exists. The learner explains what those contexts allow and does not attempt to change them. The learner notes any obvious exposure such as a broadly writable directory, but does not test writability by creating a file.

The learner compares privilege models across platforms in plain language. Linux uses user identifiers, group identifiers, and file permission bits. Windows uses access tokens that contain user and group security identifiers and privileges. These models are described in [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]].

The learner states that no escalation was attempted and that any deeper path is a lead for a separate authorized engagement. The report separates observed exposure from theoretical escalation. This keeps the assessment honest and inside the letter.

## Evidence Collection Tasks

The learner uses one naming scheme for all platforms. Files are named with target, platform, tool, and topic, such as `winsrv01-smb-sharelist.txt`. Each file has a note with command, target, timestamp, and interpretation. The learner records tool versions in a metadata file.

The learner stores evidence in phase subfolders under one evidence root. The index maps each item to a report section. The learner checks that every in-scope host has at least one evidence item. A host with no evidence is either down or was not tested. Both cases must be explained.

The learner checks for accidental sensitive content and excludes credential-like values. The learner does not edit captured files. The learner follows [[Evidence-Collection-PE]] and [[Evidence-Management-ROE]].

The phase ends when a reviewer can trace every finding to a raw file and every in-scope host to the inventory.

## Reporting Tasks

The learner writes one consolidated report. It contains an executive summary, scope and exclusions, methodology, limitations, a full asset inventory, findings ranked by risk, and remediation advice grouped by platform. The learner uses [[Internal-Infrastructure-Report-Template]] as the structure.

Each finding states the affected host, platform, precondition, observation, impact, evidence reference, CVSS v4.0 Base vector, and remediation with a verification method. The learner reads [[Findings-Structure]] and [[Severity-Classification]]. Remediation is platform specific so that an administrator can act on it.

The executive summary uses business language and states that the out-of-scope assets were not tested. The learner avoids claiming compromise. The limitations section states that no credential access, destructive validation, or log modification occurred.

A peer reviewer checks that the inventory covers all five hosts and that every finding has evidence. The reviewer also checks that CVSS vectors use current nomenclature. The report is finalized only after those checks.

## Expected Observations

A typical lab produces illustrative output like the following.

```text
# nmap -sV -sT -p 445 192.168.56.62
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Windows Server SMB
```

The learner interprets this as a file sharing service on the Windows host. The learner records the version and checks it against advisories. A version string alone is not a finding.

```text
# curl -s http://192.168.56.65:8080/status
{"state":"running","containers":1}
```

The learner interprets the response as an unauthenticated status endpoint on the container management service. The finding is information exposure. The learner does not call any state changing endpoint.

## Hints

If a host does not respond, verify the address against the letter before assuming it is down. If a Windows service appears filtered, confirm the virtual machine is powered on. If a container endpoint returns an error, record the status code rather than guessing a cause. If a scanner produces many leads, start with services confirmed in enumeration.

If evidence naming becomes inconsistent, pause and rename files before continuing. Consistency is easier early than late. If a finding spans two hosts, describe both hosts in one finding rather than writing duplicates.

When ranking findings, combine CVSS with business context. A high score on an isolated lab host may matter less than a medium score on a reachable service in a real branch.

## Common Mistakes

The first mistake is scanning the whole subnet and touching the out-of-scope controller or router. The second mistake is using Windows commands on Linux hosts and treating errors as findings. The third mistake is inconsistent evidence naming, which breaks traceability.

A fourth mistake is treating an unauthenticated status endpoint as full administrative control. A fifth mistake is omitting a host from the inventory because it had no open ports. A dead or closed host is still an in-scope asset and must be recorded. A sixth mistake is using old CVSS nomenclature.

Learners also forget to reset the container platform after validation. Finally, some reports read like separate mini reports glued together. The learner must present one consolidated risk ranking.

## Cleanup Instructions

The learner closes sessions and stops tools. The learner resets the container platform with the documented command and restores all virtual machine snapshots. The learner records snapshot names, reset command, and time. The learner does not clear logs on any host.

The learner verifies the baseline with read-only checks on each in-scope host. The learner confirms the out-of-scope assets were not touched. The learner confirms that no evidence left the lab and that the virtual switch is internal only. The cleanup note states that no credential access or destructive action occurred.

The learner writes the cleanup summary into the report appendix. Cleanup standards are in [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why is a single inventory table important in a mixed platform assessment?
2. How does the evidence standard change when several platforms are involved?
3. What is the risk of scanning a subnet range instead of an explicit host list?
4. Why should a container management endpoint be tested only with read-only requests?
5. How do Linux and Windows privilege models differ in the evidence they produce?
6. Why must the report rank findings together rather than by platform?
7. What would the tester do if an out-of-scope host responds during a permitted scan?

## Further Learning Resources

The learner should read [[Full-Network-Pentest-Scenario]], [[Internal-Infrastructure-Report-Template]], [[Linux-Privilege-Model]], [[Windows-Security-Token-Model]], [[Evidence-Collection]], [[Severity-Classification]], and [[Quality-Checklist]]. For platform background use path text to `06-Operating-System-Security/` and `05-Linux-and-Ethical-Hacking-Tools/`.

For standards, consult NIST SP 800-115, FIRST CVSS v4.0, CISA KEV, and OWASP Web Security Testing Guide. The learner should also review [[Scope-Definition]] and [[Testing-Limitations]]. Repeating the assessment after remediation is a safe retest exercise.

## Cross-References

- Prior work: [[Full-Network-Pentest-Scenario]]
- Models: [[Linux-Privilege-Model]], [[Windows-Security-Token-Model]]
- Reporting: [[Internal-Infrastructure-Report-Template]], [[Severity-Classification]], [[Quality-Checklist]]
- Method: [[Evidence-Collection]], [[Manual-Vulnerability-Verification]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/) - FIRST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [Docker Documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-26.
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) - CNCF. Accessed 2026-11-26.
