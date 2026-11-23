---
title: Network Security Assessment
aliases:
  - Network Security Audit
  - Assessing Network Controls
tags:
  - network-security
  - fundamentals
  - assessment
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Assessment

> [!info]+ Key idea
>
> A network security assessment gathers evidence about whether controls match the design and the risk. It combines scanning, configuration review, traffic testing, and reporting, all bounded by a written scope and conducted with authorisation.

## Types of assessment

| Type | Question it answers | Typical method |
|---|---|---|
| Architecture review | Does the design address the threat model? | Diagram and policy review, STRIDE walkthrough |
| Configuration audit | Do devices match the intended standard? | Running configuration versus baseline, rule review |
| Vulnerability assessment | Are known weaknesses present? | Authorised scanning, version checks, advisory mapping |
| Control effectiveness test | Does a control actually block or detect? | Allowed and denied traffic tests, alert verification |
| Compliance assessment | Do controls satisfy a standard? | Evidence mapped to NIST CSF, CIS, ISO 27001, PCI DSS |
| Penetration test | Can an attacker achieve a defined objective? | Authorised exploitation in an agreed scope |

The general vocabulary is in [[Security-Assessment-Fundamentals]] and the vulnerability process in [[Vulnerability-Scanning]] and [[Vulnerability-Management-Lifecycle]] from the companion series. Network assessment differs mainly in evidence sources: running configurations, packet captures, flow records, and active tests from defined vantage points.

> [!warning+] Authorisation and scope first
>
> Every assessment must have a written scope: exact IP ranges, device names, dates, allowed techniques, and a stop condition. Use only lab ranges (`192.168.56.0/24`, `10.0.0.0/24`, `172.16.0.0/16`) unless you hold explicit permission. Never scan public addresses, third-party systems, or nearby wireless networks. Testing without permission can be illegal and can disrupt services.

## The assessment process

1. Define scope and objectives. State which zones, devices, and flows are in scope and which are excluded.
2. Build the evidence plan. For each objective, name the source: configuration, log, capture, scan result, or active test.
3. Collect evidence passively first: read configurations, export logs, review the zone matrix from [[Security-Zones]].
4. Perform active tests from each relevant vantage point, using authorised tools at a controlled rate.
5. Analyse findings against both the design and the implementation.
6. Report with evidence, severity, impact, and remediation.
7. Retest after changes and record closure.

[[Threat-Modeling-for-Networks]] supplies the design baseline; [[Network-Security-Policies]] supplies the intended rules; [[Network-Security-Lifecycle]] places assessment in the operating cycle.

## Scanning in the lab

An authorised service scan against a lab host:

```bash
nmap -sV -sT -p 1-1000 192.168.56.20
```

Purpose: identify open TCP ports and service versions on a single lab host. Flags: `-sV` version detection, `-sT` TCP connect scan (works without raw packet privileges), `-p 1-1000` port range. Privileges: normal user. Expected output: a port table with states and service guesses; exact text depends on Nmap version and host responses. A common error is interpreting a `filtered` port as safe; it may simply be dropped by a rule that will change later.

Scanning with raw SYN packets (`-sS`) requires root and produces different output; it is appropriate only in the lab. Aggressive options such as `-A` can crash fragile services and should be avoided unless explicitly in scope.

> [!warning+] Access-affecting and legal limits
>
> Scanning can disrupt devices and generates logs. Keep the rate low, restrict the target list to owned addresses, and have a stop condition. Take a snapshot before testing. Do not scan outside the lab. Clean up any files and temporary accounts created for the test.

Complementary Windows verification:

```powershell
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

Compare the listening ports with the scan result. A port that is listening but not visible in the scan may be blocked by a host firewall or an upstream ACL, which is itself a finding to document.

## Configuration review

Review at least these items for each in-scope device:

- Running configuration versus approved baseline, including rule order and direction.
- Interfaces: addresses, administrative and operational status, VLAN membership, trunk allowed lists, native VLAN.
- Management services: which protocols are enabled, which addresses they bind to, and which sources are permitted.
- Accounts, password policy, and privilege levels; no shared administrative accounts.
- Logging: destinations, retention, time synchronisation via [[NTP]].
- Routing: default routes, redistribution, and any path that bypasses the firewall.
- Redundancy and failure behaviour: failover configuration and fail-open or fail-closed choices.

Read-only commands used earlier in the module are the evidence source:

```cisco
show running-config
show ip access-lists
show vlan brief
show ip interface brief
show logging
```

Output formatting is illustrative and version-dependent. Record the command, device, timestamp, and a short interpretation for each item. A conclusion without a command and timestamp is an opinion, not evidence.

## Evidence quality

Good evidence is specific, reproducible, and tied to a control:

- Specific: "ACL STAFF-POLICY line 8 has 412 hits from source 192.168.56.20" rather than "ACL seems fine".
- Reproducible: another person can run the same command from the same vantage point.
- Tied to a control: the finding names the policy statement or design element that was violated.
- Time-bound: collected at a stated time with synchronised clocks, so it can be correlated with other logs.

Packet captures are strong evidence for traffic tests but must be handled carefully: they may contain credentials or personal data. Restrict access, store them securely, and delete them after the retention period. [[Network-Monitoring]] covers capture mechanics and the legal boundary.

## Reporting a finding

A consistent finding structure:

1. Identifier and title: `NS-001: Guest VLAN can reach NAS management`.
2. Affected assets and zone: VLAN 20, NAS `10.0.99.10`.
3. Evidence: command output, capture excerpt, scan result, timestamp.
4. Expected state: zone matrix row, policy reference.
5. Root cause: implementation (wrong ACL) or design (zone matrix allows it).
6. Impact: which objective is violated and how an attacker could use it.
7. Severity: based on likelihood and impact; use [[CVSS]] where applicable and explain the scoring.
8. Recommendation: specific change, not "improve security".
9. Owner and due date.
10. Retest result and closure evidence.

Distinguish design findings from implementation findings explicitly. A bad design requires a change to the architecture and policy documents; a bad implementation requires a configuration fix. [[Network-Security-Architecture]] explains why the distinction determines the remedy.

## Small office and enterprise assessments

Small office: a half-day review can cover the router configuration, VLAN assignments, host listening ports, guest isolation test, patch status, and backup verification. Findings are usually configuration gaps: default credentials, missing VLAN separation, or an overly broad rule. Evidence is a short report with command output.

Enterprise: assessment is continuous and layered. Automated scanners check configurations nightly, vulnerability scans run weekly in maintenance windows, an independent team tests the zone matrix quarterly, and a penetration test exercises a defined scenario annually. Evidence is aggregated into dashboards mapped to [[Network-Security-Standards]], with trend analysis across quarters. [[Network-Attack-Surfaces]] provides the exposure metrics.

## Design versus implementation in assessment

Architecture review tests the design against the threat model. Configuration audit and active testing test the implementation against the design. An assessment that only scans hosts will miss a design that permits too much; an assessment that only reads diagrams will miss a misapplied ACL. Both halves are required, and the report should say which one produced each finding.

## References

- "Guide to Conducting Risk Assessments" (SP 800-30 Rev. 1) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-30r1. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Nmap Reference Guide" — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-23.
- "CIS Critical Security Controls Version 8.1" — Center for Internet Security, current. https://www.cisecurity.org/controls/v8. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
