---
title: Port Scan Report Template
aliases:
  - Port Scan Report Template
  - Scan Report Template
tags:
  - template
  - report
  - scanning
  - nmap
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Port Scan Report Template

> [!info]+ Key idea
> A port scan report records which ports and services were found on an authorized host, proves each result with command output, explains the risk in plain language, and tells the defender what to close or harden. This template supplies that structure with scope, methodology, findings with evidence, severity with rationale, remediation, and appendix.

> [!warning]+ Authorized scope
> Scan only lab systems you own or have written permission to test. Use private ranges such as 192.168.56.0/24 and prepared targets. Never scan public addresses, shared networks, or systems outside the stated scope.

## 1. Purpose of this template

A port scan answers a narrow question: which network services on a host are reachable, and in what state. The answer is easy to generate and easy to misread. An open port is not automatically a vulnerability, and a closed port is not automatically safe. A report adds the interpretation that raw tool output lacks.

This template separates the fact from the judgement. Findings with evidence state what the scanner observed. Severity with rationale states why a particular observation matters in this environment. Remediation states what to change. Because these are separate sections, a reader can challenge the judgement without disputing the data.

The report also documents the conditions of the scan. Scan type, timing, port range, and tool version all affect results. A SYN scan run as root behaves differently from a TCP connect scan run as a normal user. Recording those details makes the report reproducible and prevents a later reader from comparing incompatible results.

## 2. When to use this template

Use this template after any Nmap or equivalent port scanning exercise in the domain, including the practical Nmap path in the scanning module. It fits a single host or a small lab range. Use [[Reconnaissance-Report-Template]] when the focus is discovery and OSINT rather than port states, and [[Vulnerability-Assessment-Report-Template]] when findings are mapped to known weaknesses or CVEs.

Do not use this template for a troubleshooting note about why a scan failed; that belongs in [[Troubleshooting-Guide-Template]]. Do not use it for the lab procedure itself, which uses [[Practical-Lab-Template]].

## 3. The template structure

The block below is a complete worked skeleton using a fictional lab host. It contains all six required parts plus the supporting sections. Keep the headings in a real report.

```text
# Port Scan Report: 192.168.56.20

## 1. Executive Summary
An authorized port scan of lab host 192.168.56.20 identified two open TCP
ports, one filtered port, and no confirmed vulnerability. The host is a local
test VM in the 192.168.56.0/24 lab range.

## 2. Scope
Target: 192.168.56.20 only.
Excluded: all other hosts, the lab gateway, and any public address.
Ports: TCP 1-1000. No UDP scan was performed.
Window: 2026-11-25 10:15 to 10:20 lab time.
Permission: lab exercise sheet LABS-09.

## 3. Methodology
Tool: Nmap 7.95 on Ubuntu 24.04.
Scan type: TCP SYN scan with -sS, version probing with -sV.
Timing: default template. Verbose mode enabled.
Output: normal and XML formats saved to the evidence folder.
Command: nmap -sS -sV -p 1-1000 -oX scan-20.xml 192.168.56.20
Assumptions: the target is a lab VM and ICMP filtering may affect discovery.

## 4. Findings and Evidence
P-01: TCP port 22 is open and runs an SSH service.
Evidence: version probe returned an SSH banner. Raw output in Appendix A.
P-02: TCP port 80 is open and runs an HTTP service.
Evidence: version probe returned an HTTP server header. Appendix A.
P-03: TCP port 3306 was not in the scanned range and was not assessed.
Evidence: the command used -p 1-1000. Appendix B command list.

## 5. Severity and Rationale
P-01: Low. An SSH service is expected on an admin host but should be restricted
to known management addresses. Rationale: exposure increases the login attack
surface, but no weak credential was demonstrated.
P-02: Low. An HTTP service is expected on the lab web host. Rationale: the
service itself is not a weakness until a version or configuration flaw is
confirmed.
P-03: Informational. This is a coverage note rather than a finding about the
host. Rationale: the port was outside the authorized range.

## 6. Remediation
Restrict SSH access to the management subnet and disable password login where
keys are available. Confirm the HTTP service is required in the lab segment and
remove it if not. Extend the scope in a new authorized exercise before scanning
ports above 1000.

## 7. Limitations
Results are a snapshot at scan time. A SYN scan can be affected by packet
filtering. Version detection relies on banners and may be inaccurate if the
service is configured to hide them. UDP was not tested.

## 8. Appendix
Appendix A: full Nmap output.
Appendix B: chronological command list with timestamps.
Appendix C: XML file name and checksum recorded in the evidence folder.
```

## 4. How to fill each section

### 4.1 Executive summary and scope

The summary states the target, the headline counts, and what was not confirmed. Keep it free of option names. Scope must be exact: one host or a named range, the port range, the protocol, the time window, and the source of permission. State exclusions explicitly, especially the gateway and other lab machines, because a scanner typo can easily widen a scan. If UDP was not scanned, say so in scope rather than leaving the reader to infer it from the findings.

### 4.2 Methodology

Record the tool, version, operating system, scan type, timing template, and output formats. Explain what each option did in one sentence. A SYN scan sends a SYN packet and observes the reply without completing the TCP handshake; this is quieter than a full connect scan but still generates logs. Note whether the scan ran as root, because that changes which scan types are available. Include the exact command so the exercise can be repeated. State assumptions about filtering and banner accuracy.

### 4.3 Findings and evidence

Number findings with a P prefix so they remain distinct across reports. A finding states a port state and, where known, a service and version. Evidence is the command, the timestamp, and a pointer to the raw output in the appendix. Do not describe an open port as a vulnerability here. If a version string suggests an outdated product, record the observation and move the interpretation into severity or into a vulnerability report. Coverage notes, such as a port range that was not scanned, can be findings when they affect what the reader can conclude.

### 4.4 Severity and rationale

Port state findings are usually low or informational. That is correct and should not be inflated. The rationale explains the condition that would change the rating. For example, port 22 is low because no weak authentication was proven, but it would rise if a default credential were demonstrated in an authorized test. Use the same scale across all reports in the domain so ratings remain comparable. Never attach a severity to a finding you did not actually observe.

### 4.5 Remediation, limitations, and appendix

Remediation converts observations into action: close unneeded ports, restrict management services, remove unused software, and add monitoring for new listening ports. Write each action as a sentence a defender can follow. Limitations cover snapshot timing, filtering effects, banner reliability, protocol coverage, and anything not tested. The appendix stores the full scan output, the command list, and file checksums. A checksum matters because it proves the evidence file was not altered after the report was written.

## 5. Worked example

The skeleton above models careful language. P-02 reports an HTTP service but refuses to call it a flaw, and the rationale explains exactly what evidence would be needed to raise the severity. P-03 is a coverage note rather than a claim about the host, which shows that a report can honestly describe its own gaps. The remediation section proposes concrete actions without claiming a breach occurred.

When adapting the example, keep the separation between observation and judgement. If your scan found a service with a known weak version, the port scan report should record the version and point to [[Vulnerability-Assessment-Report-Template]] for the deeper analysis rather than duplicating the vulnerability write-up.

A short Mermaid flowchart can show how scan input becomes evidence in the methodology section. Keep labels short and quoted and avoid semicolons.

```mermaid
flowchart TD
    n26["Authorized target list"] --> n27["Port scan"]
    n28["Port scan"] --> n29["Version probe"]
    n30["Version probe"] --> n31["Evidence files"]
    n32["Evidence files"] --> n33["Findings"]
```

## 6. Common mistakes to avoid

The most common mistake is equating open ports with vulnerabilities. The second is omitting scope details such as protocol and port range, which makes the result impossible to reproduce. A third is presenting unlabelled output as if it were captured during writing. A fourth is scanning beyond the stated range and then reporting it. A fifth is giving a high severity to a normal service to make the report look impressive. Honest reports are more useful than dramatic ones.

## 7. Safety and ethics reminder

Place the authorized scope statement near the top and repeat the private range in the methodology. Remind the reader that a SYN scan still sends packets and may be logged by the target, so detection belongs in the security analysis of the related lab. Where a finding suggests an exposed management service, pair it with remediation. Link to [[Command-Reference-Template]] for the exact options used and to [[Practical-Lab-Template]] for the exercise that produced the evidence.

## Handling different port states and scan types

Port states are not all the same. An open port has a service that accepted a connection attempt. A closed port replied but has no listening service. A filtered port produced no useful reply, which means a firewall or other device may be dropping the probe. A beginner often reads filtered as closed and misses the distinction. Write the state exactly as the tool reported it and explain what that state means in your own words. If the tool reports a state you do not recognise, look it up in the official manual rather than guessing.

The scan type changes what the result can mean. A SYN scan is fast and does not complete the handshake, but it needs raw socket privileges and still sends packets that a defender can log. A TCP connect scan works without special privileges because it asks the kernel to open a normal connection, which is noisier. A UDP scan probes a protocol that does not guarantee a reply, so an open UDP port may appear as open-filtered when no response arrives. Record which type you used in Methodology and avoid comparing results from different types as if they were identical.

Version detection is a separate stage from port discovery and can be wrong. A service may be configured to send a misleading banner, or may return a generic string that the tool cannot narrow down. Write version strings as observations and say that they were not independently verified unless you checked the running software on the lab VM yourself. If a version suggests a known weakness, record it in the finding and point the reader to [[Vulnerability-Assessment-Report-Template]] for the deeper analysis.

## Pre-save validation checklist

Confirm Scope lists the target, protocol, port range, time window, and permission source. Check that Methodology names the tool version, scan type, privileges, and exact command. Verify that every finding cites evidence in the appendix and that severity entries include a written rationale. Check that Remediation proposes concrete changes and that Limitations covers protocol gaps and banner reliability. Confirm the appendix stores full output and a command list, and that every reference ends with Accessed 2026-11-25.

## References

- Nmap Reference Guide — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-25.
- Nmap man page — Nmap Project, current. https://nmap.org/man/nmap/manpage.html. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
- MITRE ATT&CK Network Service Discovery — MITRE, current. https://attack.mitre.org/techniques/T1046/. Accessed 2026-11-25.
- OWASP Web Security Testing Guide — OWASP, current. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-11-25.
- IANA Service Name and Transport Protocol Port Number Registry — IANA, current. https://www.iana.org/assignments/service-names-port-numbers/. Accessed 2026-11-25.
- RFC 9293 Transmission Control Protocol — IETF, 2022. https://www.rfc-editor.org/rfc/rfc9293. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
