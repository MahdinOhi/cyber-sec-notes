---
title: Scan Result Analysis
aliases:
  - Scan Analysis
  - Interpreting Scan Results
tags:
  - scanning
  - analysis
  - reporting
  - validation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Scan Result Analysis

> [!info]+ Key idea
>
> Scan result analysis turns raw tool output into reliable findings by classifying evidence, separating false positives, correlating multiple sources, and recording confidence. It is the quality-control stage that prevents a report from presenting guesses or tool artefacts as facts.

## Introduction and purpose

A scanner does not produce findings. It produces observations: a port replied, a header appeared, a path returned 200. Turning those observations into conclusions is analysis. Without it, a report is a dump of tool output that mixes certainties with guesses and wastes the reader's time.

Analysis has three jobs. The first is validation: checking whether an observed result is real and in scope. The second is interpretation: deciding what the observation means in context. The third is prioritisation: ranking findings by impact and confidence so the reader knows what matters.

This note sits between enumeration and [[Enumeration-Reporting]]. It consumes output from all the scanning tools in this domain and produces a clean, evidenced set of facts for the report. [[False-Positives-Gobuster]] covers one specific source of error in depth; this note covers the general method.

## Why analysis is needed

Tool output is imperfect for several reasons. A scan is a snapshot under specific network conditions, so a host that was down at scan time is not necessarily safe. Firewalls alter replies, producing filtered states that may hide open ports. Banners are configurable, so a version string may be wrong. Web servers return soft 404 pages that look like successful responses. Wordlists are incomplete, so absence of a path does not prove absence of content.

Correlation fixes many of these problems. A port reported open by Nmap and reachable by a Netcat zero-I/O check is stronger evidence than either alone. A version string from an HTTP header that agrees with the SSH banner and the package signature is more reliable than a single source. A path found by Gobuster that opens correctly in a browser is a fact; a path found only in tool output is a lead.

```mermaid
flowchart TD
    A["Raw tool output"] --> B["Normalise into observations"]
    B --> C["Check scope and conditions"]
    C --> D["Correlate with second source"]
    D --> E{"Agreement?"}
    E -->|"Yes"| F["Raise confidence"]
    E -->|"No"| G["Mark as unverified"]
    F --> H["Interpret and prioritise"]
    G --> I["Investigate or discard"]
    H --> J["Prepare evidence for report"]
```

The diagram shows that confidence is assigned explicitly. A result that cannot be corroborated is not silently promoted to a finding.

## A classification scheme for observations

A useful scheme separates observations into four levels.

Confirmed observations are directly observed and in scope, such as an open port verified by two tools or a banner read twice. They can be reported as facts with the evidence attached.

Probable observations are consistent with several sources but not directly verified, such as a version inferred from a single header. They should be reported with a confidence note and a recommended verification step.

Unverified observations come from one tool, come from an out-of-scope address, or conflict with another source. They should be listed separately, not mixed with confirmed facts.

Artefacts are results produced by the tool or the environment rather than by the target, such as a wildcard DNS answer, a catch-all web server, or a proxy that replies on behalf of the target. These should be discarded and the reason recorded.

Recording this classification in a working table prevents drift between analysis and reporting. Each row should contain the observation, source, evidence, scope check, confidence, and next action.

## Correlating sources

Correlation compares independent views of the same fact. Useful pairs include:

- Nmap SYN scan with a Netcat zero-I/O check for port state; see [[Port-Discovery]] and [[Port-Connectivity-Testing]].
- Version detection with a manual banner read; see [[Version-Detection-Scanning]] and [[Banner-Grabbing]].
- Gobuster path discovery with a manual curl request; see [[Directory-Enumeration]].
- DNS brute force with an authoritative lookup; see [[DNS-Enumeration-Scanning]].
- A virtual host candidate with a baseline comparison; see [[Virtual-Host-Discovery]].

Independence matters. Two outputs from the same tool using the same method are not independent. Reading a banner with Netcat and then with Nmap version detection is partly independent because Nmap sends multiple probes, but both read the same banner field. A stronger cross-check is behaviour, such as confirming a claimed web server by its error page format.

Scope checking is part of correlation. An address discovered by DNS may resolve outside the authorized range. An HTTP redirect may lead to a different host. A virtual host may point to a shared provider. Every candidate target must be checked against the scope statement before further probing.

## Practical: analysing a set of lab results

The following continues the example of a lab target at 192.168.56.10. All output is illustrative and not a recording of a specific machine.

Start from saved outputs. Keeping each tool's output in a separate file makes analysis reproducible:

```bash
mkdir -p lab_evidence
sudo nmap -sS -sV -oX lab_evidence/nmap.xml -oN lab_evidence/nmap.txt 192.168.56.10
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -o lab_evidence/gobuster_dirs.txt -t 15
```

Record the commands and tool versions alongside the files:

```bash
nmap --version | head -n 2 > lab_evidence/tool_versions.txt
gobuster version >> lab_evidence/tool_versions.txt
```

Confirm a port with a second tool:

```bash
nc -nvz -w 2 192.168.56.10 8080
echo "exit status: $?"
```

An exit status of zero with a verbose open message agrees with Nmap. A non-zero status disagrees and must be investigated before reporting.

Verify a discovered path:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' http://192.168.56.10/admin
```

Compare the status and size with Gobuster's output. A match confirms the observation. A different result may mean the server changed, the path needs authentication, or the tool followed a redirect differently.

Filter the Nmap XML with a short Python script to extract confirmed open ports:

```python
import xml.etree.ElementTree as ET

tree = ET.parse("lab_evidence/nmap.xml")
for port in tree.findall(".//host/ports/port"):
    state = port.find("state")
    service = port.find("service")
    if state is not None and state.get("state") == "open":
        name = service.get("name") if service is not None else "unknown"
        version = service.get("version", "") if service is not None else ""
        print(port.get("portid"), name, version)
```

The script reads the XML with the standard library, selects elements whose state is open, and prints port number, service, and version. It does not decide whether a version is a vulnerability; that interpretation belongs to the next step.

Keep a working table with a line for each candidate. A minimal example in Markdown:

```text
| Observation | Source | Evidence | Confidence | Action |
| 8080 open | Nmap + nc | Nmap open, nc exit 0 | confirmed | report |
| nginx 1.24.0 | Nmap -sV | banner | probable | verify advisory |
| /admin 301 | Gobuster | curl 301 | confirmed | report and follow redirect |
| 20 paths 200 | Gobuster | all size 1245 | artefact | discard, catch-all |
```

This is illustrative and not a recording of a specific assessment.

## Security analysis: risks of poor analysis

Poor analysis has real consequences. Reporting a false positive damages credibility and wastes remediation effort. Missing a true finding leaves exposure in place. Presenting a guess as a fact can lead to an inappropriate change, such as patching based on a banner that was changed by an administrator.

The attack surface relevant to analysis is the trust placed in tool output. An attacker who knows a tester relies on a banner can change it. A wildcard DNS record can inflate a subdomain list. A catch-all web server can inflate a directory list. Recognising these adversarial possibilities is part of defensive thinking.

Detection and verification are the same activity from different sides. Confirming a finding with a second method is how an analyst avoids being misled, and it is also how a defender confirms that an alert is real. The discipline of recording evidence supports both.

> [!warning]+ Authorized use only
>
> Analyse results only from authorized scans of local VMs, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable applications, or systems with written permission. Do not probe additional addresses discovered in output unless they fall inside the scope statement. Use dummy credentials and synthetic data.

> [!important]+ Absence of evidence is not evidence of absence
>
> A scan that found no web paths means no paths were found with that wordlist and those filters at that time. Do not write "no hidden content exists" in a report.

## Advanced: automation, confidence scoring, and integration

Automation scales analysis but must not remove judgement. A script can normalise outputs from Nmap, Gobuster, and dns tools into a single CSV with columns for host, port, service, evidence, and source count. It can flag rows with only one source for manual review. It should never automatically assign severity, because impact depends on context that a script does not have.

Confidence scoring makes subjectivity explicit. A simple scheme adds one point for each independent source, one for a live cross-check, and subtracts one for a known artefact pattern. A score threshold decides whether a row is confirmed or unverified. The exact weights matter less than applying them consistently and documenting them.

Integration with reporting is direct. Analysis output becomes the findings table in [[Enumeration-Reporting]], with evidence attached. Scheduled scans feed a baseline, and diffs between baselines become change findings. A version-control system stores both raw output and analysis, so a future reader can reproduce the conclusion.

Failure scenarios include partial scans interrupted by a timeout, tools run with different flag sets, and targets that changed state between scans. Record the tool version, flags, and timestamps with every output set so these differences are traceable. When two scans disagree, the older result is not automatically wrong; the environment may have changed.

## Common mistakes and misconceptions

Believing that tool output equals findings is the central error. Believing that one source is enough is risky for anything that will be reported. Believing that a filtered port is closed is wrong; filtered means unknown. Assuming a scan is complete because it exited cleanly is wrong; check the host and port counts. Treating a wordlist miss as proof of absence is wrong.

Another mistake is discarding an unexpected result without investigation. A surprising open port is often the most important finding. Verify it rather than deleting it to make the report look tidy.

## Summary

Scan result analysis converts raw observations into reliable findings through validation, correlation, interpretation, and prioritisation. A four-level classification of confirmed, probable, unverified, and artefact keeps confidence explicit. Correlating independent sources and checking scope remove the most common errors, and a working table with evidence carries the result into the report. Automation can normalise data but must not replace judgement. All analysis must stay within authorized scope, and absence of a result must never be reported as proof of safety. Continue with [[Enumeration-Reporting]].

## Building a working evidence table

The working table is the central artefact of analysis. A useful table has columns for observation, source tool, raw evidence reference, scope check, corroborating source, confidence, and action. Filling it forces each observation through the same checks and prevents the most interesting result from bypassing validation because it looked important.

The raw evidence reference is a file name and, ideally, a hash. A reader must be able to open the exact output that produced the observation. The scope check records whether the address or name is inside the written authorization. The corroborating source names the second method, or states that none was available. The action says report, investigate, discard, or re-scan.

A small table is better than a large one. If a scan produced hundreds of results, group them: one row for all paths that matched the soft-404 size, one row for the three distinct pages, and so on. Grouping keeps the analysis readable and forces a decision about each class of result.

## Techniques for corroboration

Independent verification does not require a second full tool. For a port, a Netcat zero-I/O check is enough. For a version, a manual banner read plus an HTTP header check is stronger than two automated scans. For a path, curl with the same Host header as Gobuster is a clean cross-check. For a discovered name, an authoritative lookup with dig confirms what the brute-force resolver reported.

The key is independence of method, not just of invocation. Running the same Nmap command twice confirms stability but not correctness. Using a different protocol interaction tests the conclusion from another angle. Record which method produced each piece of evidence so a reader can judge independence.

Where corroboration is impossible, say so. A single-source observation is not worthless, but it must be labelled unverified and phrased carefully in the report. A finding that will drive a remediation decision deserves a second source whenever the scope permits one.

## Recognising tool artefacts

Some results are produced by the environment rather than the target. A proxy can answer on behalf of a web server, making paths appear that the backend never serves. A wildcard DNS record makes every guessed name resolve. A catch-all web server returns 200 for everything. A rate limiter returns uniform 429 responses. A load balancer can present a different service depending on source address.

The common signal is uniformity. If many different candidates produce identical responses, the observation is about the infrastructure, not about each candidate. Investigate the pattern first, then decide whether any candidate differs enough to be interesting. [[False-Positives-Gobuster]] covers the HTTP version of this problem in detail.

Time-dependent behaviour is another artefact class. A page with a timestamp changes size on every request, defeating size comparison. A service that starts conditionally may appear during one scan and not another. Repeating a surprising result after a short interval distinguishes stable findings from transient artefacts.

## Scope discipline during analysis

Analysis often discovers new addresses through redirects, CNAME chains, and certificate names. These are leads, not permissions. Each new address must be checked against the written scope statement before any further probe. Record out-of-scope discoveries in the report as observations, noting that they were not tested.

This discipline protects both the tester and the reader. A report that silently probed an out-of-scope address is evidence of poor process even if the finding was harmless. A report that notes the discovery and stops is professional and gives the client information to act on through proper authorization.

## Advanced: confidence scoring in practice

A simple scoring scheme adds one point for each independent source, one for a direct verification, and subtracts one for a known artefact pattern. A score of two or more is confirmed, one is probable, zero or less is unverified. The exact weights are less important than applying them consistently and documenting them in the report.

Apply the scheme before writing findings, not after. Scoring after the prose is written invites bias toward conclusions you already prefer. Keep the score in the working table and carry it into the finding heading so confidence is visible without reading the evidence.

A trend across scans is itself evidence. A port that has been open in three consecutive weekly scans is more reliable than one observed once. A version that changes between scans may indicate an update or a different host behind a load balancer. Record the history with the finding.

## Integration with detection and reporting

Analysis is the same discipline a defender uses when triaging an alert. Correlate sources, check scope, assess confidence, and decide whether to act. A lab exercise can take a scan result, build the working table, and then ask the defender to reproduce the same conclusion using only logs. Comparing the two paths shows what telemetry is missing.

The working table feeds [[Enumeration-Reporting]] directly. Each confirmed row becomes a finding with evidence, implication, and recommendation. Probable rows become recommendations to verify. Artefacts become a limitations paragraph. This mapping keeps the report faithful to the analysis and prevents a conclusion from growing stronger as it moves into prose.

## Common mistakes extended

Treating tool output as findings is the central error. Relying on one source for a reported fact is risky. Interpreting filtered as closed is wrong. Assuming a clean exit means a complete scan is wrong. Treating a wordlist miss as proof of absence is wrong. Discarding a surprising result without investigation can hide the most important finding. Scoring confidence after writing conclusions invites bias.

## References

- [Nmap Reference Guide — Output formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Gobuster repository and documentation](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
- [OWASP Testing Guide — Reporting](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-115: Technical Guide to Information Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [Python xml.etree.ElementTree documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-25.
