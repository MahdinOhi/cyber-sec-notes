---
title: Reconnaissance Report Template
aliases:
  - Reconnaissance Report Template
  - Recon Report Template
tags:
  - template
  - report
  - reconnaissance
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Reconnaissance Report Template

> [!info]+ Key idea
> A reconnaissance report presents what passive and active discovery revealed about an authorized target, connects each fact to evidence, and explains what the information means. This template gives a reusable structure with scope, methodology, findings with evidence, severity with rationale, remediation, and appendix already in place.

> [!warning]+ Authorized scope
> Reconnaissance here is limited to lab targets, private ranges, owned domains, and prepared data. Never gather information about public third-party systems or real people. All names, addresses, and domains in the examples are fictional lab values.

## 1. Purpose of this template

Reconnaissance is the phase where an analyst learns about a target before touching services in depth. The output is not an exploit and not a vulnerability score. It is a structured picture of what exists: hosts, domains, subdomains, registered records, exposed services, and likely technologies. A report turns that picture into something a reader can check and act on.

This template enforces six required parts. Scope states exactly what was in bounds. Methodology records how information was gathered so the work can be reproduced. Findings present facts with evidence. Severity with rationale explains which discoveries matter and why. Remediation tells the defender what to change. The appendix holds raw data that would clutter the main body. Leaving out any of these produces a report that looks complete but cannot be trusted.

The report also draws a line between passive and active work. Passive reconnaissance uses existing public records and does not send packets to the target. Active reconnaissance sends probes and can be logged. A reader must be able to tell which produced each finding, because that affects both risk and repeatability.

## 2. When to use this template

Use this template after a reconnaissance lab or a discovery exercise in the domain. It fits the work of theHarvester, Amass, Whois and RDAP, DNS queries, and the discovery half of Nmap. Use the [[Port-Scan-Report-Template]] instead when the main subject is port states and service versions, and the [[Vulnerability-Assessment-Report-Template]] when findings are mapped to known weaknesses.

Do not use this template for a lab procedure; that belongs in [[Practical-Lab-Template]]. Do not present it as a penetration test report, because reconnaissance is only one phase of the work described in the final assessment of the learning plan.

## 3. The template structure

The block below is a complete worked skeleton. It uses a fictional lab domain and private addresses so every field contains realistic text. Keep the required headings and their order in a real report.

```text
# Reconnaissance Report: lab-example.local

## 1. Executive Summary
This report records passive and active reconnaissance of the authorized lab
domain lab-example.local and its host-only network 192.168.56.0/24. Discovery
identified one web host, one mail host, and three subdomains. No exploitation
was performed.

## 2. Scope
Authorized targets: lab-example.local and hosts 192.168.56.10 to .30.
Out of scope: all other addresses, public internet hosts, and third-party
domains. Testing window: 2026-11-25 09:00 to 11:00 in the lab timezone.
Written permission: lab exercise sheet LABS-09 signed by the instructor.

## 3. Methodology
Passive: Whois and RDAP queries, DNS record enumeration, and local OSINT using
theHarvester against the lab domain only.
Active: Nmap host discovery with -sn, then service version probing on hosts
found alive. Each command was recorded with a timestamp.
Tools and versions: theHarvester, Amass, Whois, Nmap 7.95.
Assumptions: the lab domain resolves internally and no live internet lookup
was required.

## 4. Findings and Evidence
Finding R-01: Three subdomains were discovered.
Evidence: Amass output lists www, mail, and dev under lab-example.local. The
raw output is in Appendix A.
Finding R-02: Host 192.168.56.20 responded to discovery and advertises a web
service.
Evidence: nmap -sn returned one host up. A version probe returned an HTTP
service banner. Illustrative excerpt in Appendix B.

## 5. Severity and Rationale
R-01: Informational. Subdomain names are useful to an attacker but do not by
themselves grant access. Rationale: no credential or vulnerability was exposed.
R-02: Low. A reachable web service increases the visible attack surface.
Rationale: exposure alone is not a weakness until a version or configuration
flaw is confirmed.

## 6. Remediation
Remove development subdomains from public DNS if they are not needed. Keep
inventory records of authorized hosts and review them each month. Limit which
services respond on the lab network to those required for the exercise.

## 7. Limitations
Only the lab range was examined. Results are a snapshot at the testing time and
may change when VMs are restarted. No attempt was made to validate credentials.

## 8. Appendix
Appendix A: full Amass output.
Appendix B: illustrative Nmap discovery output with command lines and timestamps.
Appendix C: list of commands executed in chronological order.
```

## 4. How to fill each section

### 4.1 Executive summary and scope

The executive summary is a short paragraph that a manager could read in isolation. It names the target, the phase performed, the headline result, and what was not done. Avoid technical detail here. Scope is where precision matters more than readability. List the authorized targets, the explicit out-of-scope items, the testing window, and the source of permission. If a target was excluded because it was fragile, say so. A scope that is vague is the most common reason a report becomes unsafe to act on.

### 4.2 Methodology

Methodology must be reproducible. Separate passive from active techniques and explain why each was used. Record tool names and versions, because output formats differ between releases. State assumptions such as internal DNS resolution or a prepared data set. Include the order of operations: discovery before enumeration, for example. A reader should be able to repeat the exercise and compare results. If a command failed and was retried with different options, note that too, since it explains differences in the evidence.

### 4.3 Findings and evidence

Each finding is a numbered statement of fact, followed immediately by the evidence that supports it. Evidence means the command, the tool, the timestamp, and the relevant output, with the full output in the appendix. Use lab-only addresses and fictional names. Never write a finding without evidence, and never promote an assumption into a finding. If a service banner suggests a product but does not prove it, say that it suggests rather than confirms. Keep findings factual at this stage; interpretation belongs in severity.

### 4.4 Severity and rationale

Reconnaissance findings are usually informational or low, but they still need a severity and a reason. Use a simple four-level scale such as Informational, Low, Medium, and High, and apply it consistently. The rationale is mandatory because a number without reasoning is not useful. Explain what an attacker could do with the information and what condition would raise or lower the severity. For example, a discovered subdomain is informational until it hosts a reachable service, at which point it becomes low.

### 4.5 Remediation, limitations, and appendix

Remediation for reconnaissance is about reducing exposed information and keeping an accurate inventory. Write actions that a defender can take, such as removing stale DNS records or restricting which services respond in a lab segment. Limitations record what was not examined and why results are time bound. The appendix holds raw output, command lists, and timestamps. It exists so the body of the report stays readable while the evidence remains available for review.

## 5. Worked example

The skeleton above is already a small filled report. Its strongest feature is the pairing of each finding with a named evidence location. Finding R-01 does not merely claim that subdomains exist; it points to Appendix A. Finding R-02 does not claim a vulnerability; it describes a reachable service and labels the output illustrative. That discipline is what makes the report reusable as a teaching model.

When you adapt it, keep the numbering scheme. Prefix reconnaissance findings with R so they remain distinct from port scan findings such as P-01 or vulnerability findings such as V-01. If the report grows beyond six findings, move the detailed evidence entirely into the appendix and keep one sentence of evidence in the body.

A short Mermaid flowchart can clarify the workflow in the methodology section when passive and active phases are both present. Keep node labels short and quoted, and avoid semicolons inside any node.

```mermaid
flowchart TD
    n34["Passive sources"] --> n35["Record findings"]
    n36["Authorized scope"] --> n37["Passive sources"]
    n38["Record findings"] --> n39["Active discovery"]
    n40["Active discovery"] --> n41["Evidence files"]
    n42["Evidence files"] --> n43["Report findings"]
```

The diagram shows that scope governs both phases and that all findings pass through recorded evidence before reaching the report.

## 6. Common mistakes to avoid

The most serious mistake is writing findings without evidence. The second is mixing passive and active results without labelling them, which hides the difference in risk. A third is giving a severity with no rationale. A fourth is including real public domains or addresses in an example report, which teaches unsafe habits. A fifth is omitting the appendix and stuffing raw output into the body. Finally, do not claim that a tool confirmed something when it only suggested it.

## 7. Safety and ethics reminder

State at the top of every reconnaissance report that the work was authorized and confined to the lab. Remind the reader that reconnaissance data about real systems or people is out of scope, even when it is publicly available. Where a finding could be used to plan an attack, pair it with remediation in the same report. Link to [[Practical-Lab-Template]] from related labs and to [[Port-Scan-Report-Template]] when discovery leads into active scanning.

## Adapting the report to passive and active phases

A purely passive report has a different evidence profile from an active one. Passive findings come from records and existing data, so evidence means the source, the query, and the time the query was made. Active findings come from packets you sent, so evidence means the command, the target, and the response. Mixing the two without labels hides that difference and makes the report harder to trust. Put a phase label at the start of every finding, or group findings under two subheadings while keeping the required top-level structure intact.

For domain discovery work, record which source produced each name. A subdomain found in a certificate record and one found in a DNS zone transfer are not the same evidence, even if the name is identical. State whether a result was confirmed by a second source. For local network discovery, record the address range and the discovery method, and remember that a host that does not answer is not proof that no host exists. Firewalls and filtering can suppress replies, so write absence carefully.

The remediation section of a reconnaissance report is often the weakest part of a beginner report. Make it concrete. Recommend removing stale records, reducing unnecessary detail in public records, keeping an owned-asset inventory, and reviewing which services respond on the lab segment. Each recommendation should name an action a defender can take and a way to check that it was applied. This turns the report from a list of facts into a useful document.

## Pre-save validation checklist

Check that Scope names both authorized targets and exclusions and that the permission source is recorded. Confirm Methodology separates passive from active work and lists tool versions. Verify that every finding has a named evidence location and that severity entries include a rationale. Check that Remediation contains actions rather than observations, that Limitations records untested areas, and that the appendix holds raw output. Confirm all reference entries end with Accessed 2026-11-25.

## References

- OWASP Web Security Testing Guide — OWASP, current. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-11-25.
- MITRE ATT&CK Reconnaissance Tactic — MITRE, current. https://attack.mitre.org/tactics/TA0043/. Accessed 2026-11-25.
- Nmap Reference Guide — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-25.
- Amass documentation — OWASP Amass Project, current. https://github.com/owasp-amass/amass/blob/master/doc/. Accessed 2026-11-25.
- theHarvester documentation — OWASP theHarvester Project, current. https://github.com/laramies/theHarvester. Accessed 2026-11-25.
- ICANN RDAP information — ICANN, current. https://www.icann.org/rdap. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
