---
title: Enumeration Reporting
aliases:
  - Scanning and Enumeration Reporting
  - Service Enumeration Report
tags:
  - scanning
  - enumeration
  - reporting
  - documentation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Enumeration Reporting

> [!info]+ Key idea
>
> Enumeration reporting presents validated findings with evidence, confidence, scope, and remediation in a form a reader can act on. It is the final stage of the scanning phase and turns the output of Nmap, Gobuster, and Netcat into a professional record that supports decisions and verification.

## Introduction and purpose

The value of scanning is realised when the results are communicated. A report tells a reader what was tested, what was found, how confident the tester is, what the impact could be, and what to do next. Without that structure, a collection of tool outputs is difficult to use and easy to misread.

Enumeration reporting has a specific scope. It covers facts discovered during scanning and enumeration: live hosts, open ports, services, versions, paths, shares, and configuration details. Vulnerability exploitation and post-exploitation findings belong in later phases and in `05-Linux-and-Ethical-Hacking-Tools/Exploitation-Tools/`. Keeping the phases separate makes a report honest about what was actually tested.

The audience matters. A technical reader wants commands and raw evidence. A manager wants impact and priority. A good report serves both by separating a short summary from detailed appendices. This note describes that structure and the habits that keep it trustworthy.

## Principles of trustworthy reporting

Four principles guide the work.

Evidence first. Every finding is accompanied by the exact command, tool version, flags, timestamp, and raw output that produced it. A reader should be able to reproduce the observation.

Confidence stated. A confirmed observation is labelled differently from a probable one. Uncertainty is written down rather than hidden. See [[Scan-Result-Analysis]] for the classification scheme.

Scope recorded. The authorized ranges and domains are stated at the top. Any address discovered outside scope is noted and not probed. This protects both the tester and the reader.

Remediation specific and verified. A recommendation names the control, not a vague instruction to "harden the service." Where the change was applied in the lab, the before-and-after evidence is included. See [[Network-Service-Misconfiguration]].

## A report structure

A clear structure follows the order of work. The sections below map to the scanning funnel.

- Executive summary: a short paragraph stating scope, method, number of hosts examined, and the most important findings.
- Scope and authorization: exact IP ranges, domains, testing window, named exclusions, and the source address used.
- Methodology and tools: tool names, versions, and the reason each was used.
- Host inventory: live hosts with addresses, host names, and how liveness was determined.
- Port and service inventory: open ports with service names, versions, and confidence.
- Enumeration findings: paths, shares, users, records, and configuration facts grouped by service.
- Credentials and access notes: only the fact that anonymous or default access worked, never real credentials.
- Detection observations: which probes were logged and how quickly, if the lab was monitored.
- Risk and impact: what each finding enables, stated carefully without overclaiming.
- Remediation and verification: specific controls and before-and-after evidence.
- Limitations: what was not scanned, wordlists used, time constraints, and known blind spots.
- Appendices: raw tool output, commands, and hashes of evidence files.

This structure is a guide, not a rigid template. A small lab exercise may need fewer sections. The rule is to include enough that a reader can reproduce and judge the work.

```mermaid
flowchart TD
    A["Validated findings from analysis"] --> B["Summary and scope"]
    B --> C["Host and service inventory"]
    C --> D["Enumeration findings with evidence"]
    D --> E["Risk and remediation"]
    E --> F["Limitations"]
    F --> G["Appendices with raw output"]
```

The diagram shows that the report grows from the validated findings, not directly from tool output. Analysis must happen first.

## Writing findings that are useful

A finding has four parts: a statement of fact, the evidence, the implication, and the recommendation. Keeping them separate prevents exaggeration.

A fact statement is precise and narrow: "TCP port 445 is open and anonymous share listing succeeded." It does not say "the host is compromised."

Evidence is the command and its relevant output. Include enough to show the result without pasting thousands of lines into the main body. Large output belongs in an appendix.

The implication explains what the fact enables: "A user on the lab network can list shares without credentials, which could expose configuration files." State it as a possibility, not a certainty, unless access to a specific file was demonstrated.

The recommendation names a control: "Disable guest access on the Samba server, restrict the share to an authenticated group, and require signing. Re-run `smb-enum-shares` to verify." A before-and-after pair completes the finding.

Severity is a judgement that depends on context. An anonymous share on an isolated lab host has low real-world impact but high educational value. State the context alongside any severity label.

## Practical: assembling a lab report

The following uses the lab evidence gathered earlier from a target at 192.168.56.10. All output shown is illustrative and not a recording of a specific assessment.

Collect evidence files into one directory and record their hashes:

```bash
mkdir -p lab_report/evidence
cp lab_evidence/* lab_report/evidence/
sha256sum lab_report/evidence/* > lab_report/evidence/SHA256SUMS.txt
```

Hashes let a reader confirm that the evidence files were not altered after analysis.

Record the tool versions and scope in a metadata file:

```bash
cat > lab_report/metadata.txt <<'EOF'
Scope: 192.168.56.10 only
Authorized range: 192.168.56.0/24
Testing window: 2026-11-25 10:00 to 11:30 UTC
Source address: 192.168.56.20
Tools: Nmap 7.94, Gobuster 3.x, OpenBSD nc, curl
EOF
```

The heredoc writes a plain text record. Use the real versions and times from your lab; the values shown are illustrative.

A concise finding written in Markdown:

```text
### Finding 1: Anonymous SMB share listing

Evidence: `sudo nmap -p 445 --script smb-enum-shares 192.168.56.10`
reported `shared` accessible anonymously. Verified with
`smbclient //192.168.56.10/shared -N -L`.

Implication: Any host on the lab network can list this share
without credentials.

Recommendation: Disable guest access, restrict the share to an
authenticated group, and require SMB signing. Verify by repeating
the Nmap command after reloading the service.

Confidence: confirmed by two methods.
```

This is an illustrative report fragment, not a real finding.

Summarise the inventory with a table generated from parsed Nmap XML:

```python
import xml.etree.ElementTree as ET

tree = ET.parse("lab_evidence/nmap.xml")
print("| Port | Service | Version |")
print("|---|---|---|")
for port in tree.findall(".//host/ports/port"):
    state = port.find("state")
    service = port.find("service")
    if state is not None and state.get("state") == "open":
        name = service.get("name", "") if service is not None else ""
        version = service.get("version", "") if service is not None else ""
        print(f"| {port.get('portid')} | {name} | {version} |")
```

The script prints a Markdown table from the XML. Check the generated table against the raw output before inserting it into the report, because parsing can drop fields that matter.

State limitations explicitly:

```text
## Limitations

UDP was scanned only on ports 53 and 161. Directory enumeration
used `common.txt` without recursive discovery, so deeper paths may
exist. IPv6 was not scanned. Results reflect the state of the lab
at the recorded testing window.
```

This honesty is a strength, not a weakness. It tells the reader exactly what the result covers.

## Security analysis: ethics, data handling, and verification

A report must not expose sensitive data collected during testing. Do not include real credentials, personal data, or production paths that were found accidentally. If such data appears, stop testing, note that sensitive material was encountered, and follow the engagement's handling procedure. In a lab, use synthetic names and dummy credentials throughout so this problem cannot arise.

Detection observations are worth including when the lab was monitored. Record which probes generated log entries and how quickly an alert fired. This turns a scan into a measurement of detection coverage and supports the defensive recommendations. It also demonstrates that every offensive action in this domain is paired with a detection perspective.

Verification closes the loop. Before issuing the report, re-run a sample of findings to confirm they are still valid, and check that every command written in the report is one that was actually run. Never fabricate output. If a command was not tested, say so. If a version assumption was used, list it in the limitations.

> [!warning]+ Authorized use only
>
> Report only work performed on local VMs, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable applications, or systems with written permission. Do not include data from unauthorized targets. Use dummy credentials and synthetic data, and clean up any files created during lab tests.

> [!important+] Never invent output
>
> Every command and result in a report must be traceable to a saved evidence file or a clearly labelled illustrative example. Fabricated output destroys trust and is a serious professional failure.

## Advanced: automation and integration

Automation can assemble the mechanical parts of a report: inventory tables from Nmap XML, path lists from Gobuster output, and hashes of evidence files. A Python script can read the parsed data and fill a Markdown template, leaving the analysis and recommendations for the tester. This saves time without removing judgement.

Templates belong in `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/`, which defines reusable report formats. Using a template keeps sections consistent across engagements and makes comparisons possible. Customise only what the target requires.

Integration with baselines turns a report into a trend. Store each report with its evidence in a version-controlled directory, and compare successive inventories to show new hosts, changed versions, and reappearing misconfigurations. A diff is often more useful than a single snapshot because it shows what changed.

Cleanup belongs at the end of the process. Remove test files created on lab servers, stop any listeners started for demonstrations, and restore snapshots if the lab is shared. Record the cleanup in the log so a later tester does not mistake leftover artefacts for findings.

## Common mistakes and misconceptions

Pasting raw tool output into the main body is a common mistake; it hides the conclusions. Reporting a probable observation as a fact is worse. Omitting scope leaves the reader unsure what was tested. Forgetting limitations creates an impression of completeness that the scan did not achieve. Including real credentials or personal data is a serious ethical failure.

Another mistake is writing a recommendation that cannot be verified, such as "improve security." A recommendation must name a control and a way to check it.

## Summary

Enumeration reporting presents validated findings with evidence, confidence, scope, impact, and specific remediation. A clear structure separates a short summary from detailed inventories and appendices. Each finding states a fact, shows evidence, explains the implication, and names a control that can be verified by repeating the probe. Automation can assemble tables and hashes, but analysis and judgement remain human. Reports must handle data ethically, state limitations honestly, never invent output, and end with cleanup. This completes the scanning and enumeration phase described from [[Scanning-Fundamentals]] onward.

## Reporting confidence honestly

Confidence language is the most important quality control in a report. A reader who cannot tell a confirmed fact from a guess will treat the whole document as equally reliable, which is dangerous. Use consistent terms. "Confirmed" means two independent methods agreed and the observation is in scope. "Probable" means several sources point the same way but no direct check was possible. "Unverified" means one tool reported it or a source conflicted. "Artefact" means the result was produced by the environment rather than the target.

Apply the terms in the finding heading, not only in a footnote. A heading such as "Probable nginx 1.24.0 on port 8080" tells the reader exactly how much weight to give the statement. Keep the raw evidence beside it so a reader can upgrade or downgrade the confidence later.

Avoid language that implies more than was observed. "The service is vulnerable" is a conclusion that requires a verified exploit. "The service reports version X, which has known advisories" is an observation plus a lead. "Anonymous login succeeded on the lab share" is a fact if it was directly demonstrated. Precision costs a few words and prevents serious misunderstanding.

## Handling sensitive material

An authorized test can uncover information that should not be reproduced. Real credentials, personal data, internal host names outside scope, and proprietary content all fall into this category. The correct response is to record that sensitive material was encountered, where it was found, and how it was handled, without reproducing it. In the lab, synthetic names and dummy credentials avoid the problem entirely.

If personal data appears in a banner or a contact field, redact it in the report and note the redaction. Do not place it in appendices or evidence files that will be shared. A report that leaks the data it discovered has caused a new incident.

## Structuring the executive summary

The summary is read by people who will not read the appendices. It should answer five questions in a short paragraph: what was in scope, what method was used, how many hosts and services were examined, what the most important findings were, and what the reader should do next. A second short paragraph states the limitations so the summary is not overconfident.

A useful summary avoids jargon that the reader may not know. If it mentions SNMP community strings or virtual hosts, it briefly says why those matter. It does not list every port. Detailed inventories belong in the body.

Include the testing window and the source address. A reader who knows when and from where the scan ran can correlate it with logs. This is especially valuable when the report supports a detection exercise.

## Verification before issue

Before issuing a report, perform a final pass. Re-run a sample of findings to confirm they still hold. Check that every command printed in the report was actually executed and that output is traceable to a saved file. Confirm that all addresses are inside the scope statement. Check that every limitation is stated and that no probability has been silently promoted to a fact. Verify that cleanup was completed and recorded.

A checklist is useful:

- Each finding has evidence, confidence, implication, and a specific control.
- Raw output files exist and their hashes are recorded.
- Tool versions and wordlist paths are recorded.
- No real credentials or personal data are reproduced.
- Out-of-scope discoveries are noted and were not probed.
- Cleanup is documented with verification commands.

## Advanced: baselines and trend reporting

A single report is a snapshot. Repeated reports form a trend that is often more useful. Store each report and its evidence in a version-controlled directory with the date in the name. Compare inventories between runs and report changes as findings: a new host, a newly open port, a changed version, a reappearing default community string. A diff is a high-signal way to detect drift.

Trend reporting requires consistent methodology. Use the same tools, versions where possible, wordlists, and timing settings across runs, or record the differences. A change in results may reflect a change in method rather than a change in the target. [[Scan-Result-Analysis]] explains why reproducibility matters.

Integration with detection engineering is natural. Include a section recording which probes generated log entries and how quickly alerts fired. Over several runs, a rising detection coverage is evidence that the defensive programme is improving. This turns the report from a one-off document into a measurement record.

## Common mistakes extended

Pasting thousands of raw lines into the main body hides conclusions. Reporting a probable observation as a fact damages trust. Omitting scope leaves the reader unsure what was tested. Claiming completeness when only common ports were scanned is misleading. Including real credentials or personal data is an ethical failure. Writing a recommendation such as "improve security" gives the reader nothing actionable.

## References

- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide — Reporting](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Nmap Reference Guide — Output formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-25.
- [Gobuster repository and documentation](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-25.
