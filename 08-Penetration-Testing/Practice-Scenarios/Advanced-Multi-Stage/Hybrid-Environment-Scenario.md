---
title: Hybrid Environment Scenario
aliases:
  - Hybrid Lab
  - Hybrid Assessment Scenario
tags:
  - penetration-testing
  - scenario
  - advanced
  - hybrid
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Advanced-Multi-Stage
difficulty: advanced
---

# Hybrid Environment Scenario

> [!info]+ Key idea
> In this scenario the learner assesses a fictional hybrid lab that combines on-premises hosts, a simulated cloud artifact set, and a containerized application, using one scope and one evidence standard.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Hybrid Environment Scenario. This scenario presents a fictional hybrid environment built entirely in a local lab. It combines on-premises style virtual machines, a simulated cloud artifact folder, and a containerized web application. The learner must apply consistent scope, evidence, and reporting across all three parts. No real cloud service and no public network are involved.

Hybrid environments are common in real organizations. The tester must understand trust boundaries between on-premises systems, cloud resources, and containers. This lab models those boundaries safely. The learner reviews configuration, enumerates local services, and validates harmless findings. The learner does not attempt to cross a boundary in a destructive way.

The deliverable is a single hybrid assessment report with a boundary diagram, findings grouped by environment, and a remediation roadmap. The scenario has no solution note, so the learner self-reviews against Expected Observations.

## Difficulty Level

Advanced. The learner must integrate skills from the network, web, cloud, and infrastructure scenarios. The technical actions are familiar. The difficulty is consistency. A learner must use the same evidence standard for a Windows host, a cloud policy file, and a container route. Mixing standards makes the report unreadable.

The learner should read [[Full-Infrastructure-Assessment-Scenario]] and [[Cloud-Exposure-Assessment-Scenario]] before starting. For boundary concepts use path text to `03-Network-Security/` and `04-Cryptography/` where identity and trust are discussed.

## Estimated Completion Time

Six to eight hours across two sessions. Scope and isolation checks take one hour. On-premises enumeration takes ninety minutes. Cloud artifact review takes ninety minutes. Container application review takes ninety minutes. Consolidation takes one hour. Reporting takes ninety minutes. Cleanup takes thirty minutes. Snapshots between parts make the work easy to split.

## Learning Objectives

After completing this scenario the learner can:

1. Define a single scope that covers three environment types.
2. Describe the trust boundary between each pair of environments.
3. Enumerate on-premises style hosts with native and standard tools.
4. Review simulated cloud configuration files read-only.
5. Review a containerized application with a proxy and harmless inputs.
6. Keep one evidence standard across all parts.
7. Rank findings together while grouping them by environment in the report.
8. State that no real cloud resource or public target was contacted.

Each objective is checked by a reviewer who inspects the scope, the evidence index, and the report.

## Background Story

Northwind Labs models a fictional company that runs part of its services on premises and part in a simulated cloud. The company wants a single assessment of the lab. The engagement letter names three groups of assets: two on-premises style virtual machines, a local folder of cloud configuration artifacts, and a containerized web application. It excludes a domain controller and any real provider endpoint.

The letter authorizes scanning of the named hosts, read-only file review, browser and proxy testing of the application, and harmless validation. It prohibits credential harvesting, destructive actions, container escape, and internet access. The learner must keep all activity inside the letter and must record a boundary note whenever an observation suggests crossing between environments.

The story is fictional. All names and addresses are lab reserved. The learner should treat the letter as the authority for every action. The exercise is designed so that each environment teaches a different kind of boundary. The on-premises hosts show process and permission boundaries. The simulated cloud artifacts show policy boundaries. The container application shows isolation boundaries. The learner should keep those three ideas distinct when writing the report.

A second purpose of the story is to practice consistent communication. A real hybrid assessment produces one report for several technical teams. The learner should write findings that a Windows administrator, a cloud engineer, and an application developer can each act on. Avoiding platform-only jargon in the executive summary is part of that skill.

## Lab Architecture

The lab uses an internal-only virtual switch. Two virtual machines at `192.168.56.60` and `192.168.56.62` represent on-premises servers. A local artifact folder on the attacker workstation represents the simulated cloud control plane. A containerized web application at `192.168.56.61` represents the application layer. A domain controller at `192.168.56.20` is out of scope.

The artifacts include a policy file and a container definition. The web application contains fictional records and a role boundary flaw. The on-premises hosts expose SSH, SMB, and HTTP. The lab uses benign configuration weaknesses only.

Snapshots exist for the virtual machines and the container can be reset. The learner verifies that no component has an internet route before starting.

## Required Software

The attacker workstation needs Nmap, `dig`, `curl`, `jq`, `smbclient`, a browser, a proxy, and a Markdown editor. Optional tools include `enum4linux-ng` and a read-only container inspection command. The learner records tool versions and reads help output before use.

Illustrative boundary check:

```bash
ip route
```

The learner explains that the routing table shows whether a public route exists. If a default route is present, the learner checks with the instructor before any network activity. The scenario requires no internet access. All tools stay inside the lab.

## Network Topology

The diagram shows three environment groups and the boundary between them. The out-of-scope controller is isolated from the tested assets in the diagram to reinforce the limit.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|Scan| B["On-prem VM 192.168.56.60"]
  A -->|Scan| C["On-prem VM 192.168.56.62"]
  A -->|Read local files| D["Simulated Cloud Artifacts"]
  A -->|Proxy requests| E["Container Web App 192.168.56.61"]
  D -->|No live provider| F["Real Cloud"]
  E -->|No internet route| G["Public Network"]
  H["Out-of-scope controller"] -->|Never tested| I["Report Limitations"]
```

The learner should read the diagram as a boundary map. Each arrow from the attacker is an authorized activity. The arrows to real cloud and public network are marked as absent. The controller appears only in limitations.

## Scope and Authorization

The letter names the two virtual machines, the artifact folder, and the container application as in scope. It authorizes scanning, read-only enumeration, file review, proxy testing with two lab accounts, and harmless validation. It prohibits credential access, destructive actions, container escape, internet access, and testing the controller.

The learner writes the scope once and then adds an environment table with three rows. Each row lists the assets, the authorized actions, and the prohibited actions for that environment. This prevents a technique authorized for one part from leaking into another.

Data handling follows [[Data-Handling-and-Privacy]] and [[Credential-Handling]]. No credential value is recorded. Session values from the proxy are redacted in evidence. The learner keeps all files in the lab folder. See [[Scope-Definition]] and [[In-Scope-and-Out-of-Scope-Assets]].

## Initial Conditions

All virtual machines and the container are running. The artifact folder is present. Snapshots and a container reset procedure exist. The learner has the letter and empty evidence folders for each environment. No testing has occurred.

The learner verifies isolation with a routing check and records it. The learner records snapshot names and the start time. The learner creates one evidence index with environment as a column. This single index enforces the common standard.

The learner prepares a boundary log. Each time an observation suggests a link between environments, the learner writes the observation and states that no crossing action was taken. The log becomes part of the report.

## Starting Information

The learner starts with the asset groups, the two lab account role labels, and the letter. No service list or policy summary is provided. The learner must discover everything.

The first action is a narrow host discovery and service scan of the two on-premises style hosts. The learner records the output in the on-premises evidence folder. The learner then lists the artifact folder contents without opening files. The learner records the file list.

The learner should not open a cloud artifact and assume it applies to the on-premises hosts. The environments are separate in the simulation. A link between them is a finding only if an observation supports it.

## Reconnaissance Tasks

For the on-premises part the learner uses DNS and a narrow Nmap scan to build an attack surface map. The learner records host names, services, and banners. The learner does not probe the controller.

For the simulated cloud part the learner reads the artifact folder names and the text network diagram. The learner records what each artifact represents. The learner confirms that no file contains a live provider endpoint. If a file looks like it does, the learner stops and asks the instructor.

For the container part the learner loads the application through the proxy, records headers and routes, and builds a role matrix. The learner records a baseline request for each role. Reconnaissance ends with a short paragraph per environment and a phase completion note.

## Enumeration Tasks

On-premises enumeration uses `smbclient`, `enum4linux-ng`, and SSH banner reads. The learner records service versions and marks each as confirmed. The learner writes a service table with evidence references.

Cloud artifact enumeration uses `jq` to extract policy statements and a read-only container inspection command to extract settings. The learner writes a plain English sentence for each statement and each setting. The learner saves extracted output to evidence files.

Container application enumeration lists routes, parameters, and cookie names. The learner records role differences in the role matrix. The learner does not reproduce cookie values. The learner saves a representative request and response for each role.

The learner ends with three tables and one shared evidence index. Every table row cites a file. The tables drive analysis.

## Vulnerability Analysis Tasks

The learner reviews each environment for candidates. On-premises candidates include verbose banners and permissive shares. Cloud candidates include overbroad policy statements and risky container settings. Application candidates include a role boundary issue. The learner requires two observations or one observation plus a documented precondition for each candidate.

The learner assigns CVSS v4.0 Base vectors with current metric names and writes justifications in words. The learner records business context separately. The learner checks product versions against the CISA Known Exploited Vulnerabilities catalog without quoting a fixed entry count. EPSS is used as a prediction only.

The learner records false positives per environment with reasons. The learner also records boundary observations that are not findings but may matter. For example, a shared naming convention across environments is an observation, not a vulnerability, unless it creates a demonstrated risk.

The learner follows [[Manual-Vulnerability-Verification]] and [[Vulnerability-Prioritization]].

## Exploitation Validation Tasks

Validation is harmless in every environment. On-premises the learner repeats a banner read and a share listing. The learner does not write to a share. Cloud validation repeats the `jq` extraction and container inspection. The learner does not change a container setting. Application validation sends one benign request with the two lab accounts and observes the role difference. The learner does not enumerate many identifiers or change records.

If a finding would require a destructive action or a boundary crossing to prove, the learner records it as configuration review only and states the limitation. The report does not claim exploitation that did not occur. The learner records a validation statement per environment.

The boundary log is updated with any observation that suggests a link between environments. The learner states that no crossing action was taken. See [[Safe-Validation-in-Labs]] and [[Demonstrating-Access-vs-Impact]].

## Privilege Analysis Tasks

The learner analyzes privilege in each environment. On-premises the learner records account context read-only and states what it allows. No escalation is attempted. Cloud privilege is analyzed through policy statements. The learner explains that an overbroad role increases the impact of a compromised principal. Application privilege is analyzed through the role matrix. The learner labels any boundary failure as horizontal or vertical and states exactly what was observed.

The learner writes a boundary summary that describes trust between the environments. The learner explains that a simulated cloud artifact does not grant access to an on-premises host, and that a container application is separated from the host by the container runtime. These statements prevent the report from implying a chain that was not tested.

The learner recommends least privilege in each environment and a read-only verification step per recommendation. See [[Privilege-Boundary-Analysis]] and [[Container-Privilege-Boundaries]].

## Evidence Collection Tasks

The learner uses one naming scheme across environments. A file name starts with the environment label, then the target, tool, and topic. Each file has a note with command, target, timestamp, and interpretation. The learner records tool versions.

The learner verifies that every in-scope asset has an evidence item. The learner checks for credential-like values and excludes them. The learner does not edit captured files. The learner follows [[Evidence-Collection-PE]] and [[Evidence-Management-ROE]].

The boundary log and the activity log are included as evidence. The learner verifies that the consolidated index maps every finding to an environment and a file. The phase ends when a reviewer can trace any claim to raw output.

## Reporting Tasks

The report contains an executive summary, scope with an environment table, methodology, a boundary diagram, limitations, findings grouped by environment, a consolidated risk ranking, and a remediation roadmap. The learner states in the executive summary that the environment was simulated locally and that no real cloud resource or public target was contacted.

Each finding includes environment, asset, precondition, observation, impact, evidence reference, CVSS v4.0 Base vector, and remediation with verification. The learner reads [[Findings-Structure]] and [[Severity-Classification]]. The consolidated ranking uses both score and business context.

The limitations section states that no credential access, destructive action, container escape, or boundary crossing occurred. It states that the controller was out of scope. It states that results apply to the lab snapshot from a specific date.

A peer reviewer checks that the evidence standard is consistent across environments and that every finding cites a file. The learner revises and saves a final version.

## Expected Observations

A typical lab produces illustrative output like the following.

```text
# On-premises: nmap -sV -sT -p 445 192.168.56.62
PORT    STATE SERVICE      VERSION
445/tcp open  microsoft-ds Windows Server SMB
```

The learner interprets this as a file sharing service and records the version. A version string alone is not a finding.

```text
# Cloud artifact: jq statement
{"Effect":"Allow","Action":"lab:Read","Resource":"*"}
```

The learner interprets the wildcard resource as broad scope. The finding is configuration exposure. The learner does not claim that any resource was read.

## Hints

If a scan returns an unexpected host, do not probe it. Record it and check the scope. If a policy file uses unfamiliar fields, record the raw statement and describe only what is clear. If a role matrix looks identical for both roles, check that the accounts are correct before recording a negative result.

If evidence naming drifts, pause and standardize. If a finding spans environments, name both and cite both files. If the report implies a chain across environments, rewrite it to state only what was observed.

When writing the executive summary, describe the three environments in one short paragraph and list the top risks in plain language.

## Common Mistakes

The first mistake is treating a simulated cloud artifact as a live provider target. The second mistake is applying a technique authorized for one environment to another. The third mistake is inconsistent evidence naming.

A fourth mistake is claiming a cross-environment chain without evidence. A fifth mistake is attempting a container escape. A sixth mistake is omitting the statement that no public target was contacted. A seventh mistake is presenting three separate reports instead of one consolidated ranking.

Learners also forget to verify isolation before starting. Finally, some learners skip the boundary log and lose the record of why they stopped at a boundary.

## Cleanup Instructions

The learner closes tools and sessions. The learner resets the container application and restores virtual machine snapshots. The learner records snapshot names, reset command, and times. The learner does not clear logs. The learner verifies baseline with read-only checks.

The learner confirms the out-of-scope controller was not tested and that no real cloud endpoint was contacted. The learner confirms that no evidence left the lab and that the virtual switch is internal only. The cleanup note states that no boundary was crossed destructively.

The learner writes the cleanup summary into the report appendix. Cleanup standards are in [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why is one evidence standard important in a hybrid assessment?
2. What is a trust boundary, and how does the learner document one without crossing it?
3. How does an overbroad role in a simulated cloud artifact compare to a permissive share on a host?
4. Why should a container application be tested with harmless requests only?
5. How does a consolidated risk ranking help a hybrid environment owner?
6. What limitations are unique to a simulated hybrid lab?
7. What would change if the letter authorized a live but isolated provider sandbox?

## Further Learning Resources

The learner should read [[Full-Infrastructure-Assessment-Scenario]], [[Cloud-Exposure-Assessment-Scenario]], [[Cloud-Exposure-Assessment-Scenario]]'s related concepts [[Cloud-Penetration-Testing]], [[Container-Privilege-Boundaries]], [[Trust-Relationship-Analysis]], [[Evidence-Collection]], and [[Risk-Prioritization-Report]]. For background use path text to `03-Network-Security/` and `06-Operating-System-Security/`.

For standards, consult NIST SP 800-115, FIRST CVSS v4.0, OWASP Web Security Testing Guide, and official container documentation. The learner should also review [[Scope-Definition]] and [[Testing-Limitations]].

## Cross-References

- Prior work: [[Full-Infrastructure-Assessment-Scenario]], [[Cloud-Exposure-Assessment-Scenario]]
- Boundaries: [[Trust-Relationship-Analysis]], [[Container-Privilege-Boundaries]], [[Cloud-Penetration-Testing]]
- Reporting: [[Evidence-Collection]], [[Risk-Prioritization-Report]], [[Testing-Limitations]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [Docker Documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-26.
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) - CNCF. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
