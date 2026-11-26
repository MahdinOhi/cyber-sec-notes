---
title: Version-Based Vulnerability Solution
aliases:
  - Version Vulnerability Walkthrough
tags:
  - penetration-testing
  - solution
  - vulnerability-analysis
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# Version-Based Vulnerability Solution

> [!info]+ Key idea
> This walkthrough shows how to turn a software version string into a verified finding using advisories, threat context, and CVSS v4.0 without performing destructive exploitation.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[Version-Based-Vuln-Scenario]]. The learner had to compare observed software versions with advisory data and decide which findings were real. The scenario asked for version collection, advisory lookup, threat context, manual verification, and a CVSS v4.0 score. It did not ask for a working exploit.

The lab uses a Linux host at `192.168.56.60` with an SSH service and a web service. The attacker workstation is `192.168.56.10`. Only the named host is in scope. Confirm isolation and snapshots before starting.

## Prerequisites and Lab Setup

You need Nmap, `curl`, and a browser for advisory lookup. Record tool versions. You also need internet access only for reading public advisory data if the instructor allows it. If the lab has no internet, use the offline advisory export supplied by the instructor. Never use a public target as a test host. Advisory reading is passive research, not testing.

Read [[Software-Version-Analysis]] and [[Vulnerability-Research]] before starting. You should understand that a version string is a claim by the service and that a vulnerability claim needs a vendor source. An unknown version is not a vulnerability.

## Validation Approach

The method has four stages. Collect versions, match them to advisories, verify the affected configuration read only, and score the result. The diagram shows the flow.

```mermaid
flowchart TD
  A["Collect version strings"] --> B["Match to vendor advisory"]
  B --> C["Check KEV and EPSS context"]
  C --> D["Verify configuration read-only"]
  D --> E["Assign CVSS v4.0 Base"]
  E --> F["Write finding with limitation"]
```

Do not skip verification. A scanner that reports a version based CVE without confirming the configuration is producing a lead, not a finding.

## Step 1: Collect version strings

### Why this step

You need the exact version before you can match an advisory. Use version detection on the open services and a header read for the web service. Two sources reduce the chance of a wrong match.

### Command

```bash
nmap -sV -sT -p 22,80 192.168.56.60
curl -sI http://192.168.56.60/ | head -n 5
```

### Illustrative output (NOT_TESTED)

```text
22/tcp open ssh OpenSSH 8.9p1
80/tcp open http lab-web/1.0
HTTP/1.1 200 OK
Server: lab-web/1.0
```

### Interpretation

The SSH version and web version are consistent across both observations. Record each string with its source. If the two sources disagree, treat the version as ambiguous and do not match an advisory to it.

### Common errors and limits

A banner can be customized. A version string is evidence of what the service says, not proof of the installed package.

## Step 2: Match versions to advisories

### Why this step

Advisories describe which versions are affected. Use the vendor advisory or a trusted database entry. In this lab use the offline export if no internet is available. Match the exact version range, not just the product name.

### Command

```bash
grep -A 3 'LAB-2026-001' offline-advisories.txt
```

### Illustrative output (NOT_TESTED)

```text
Product: lab-web
Affected: versions before 1.1
Observed: 1.0
Source: offline advisory export, entry LAB-2026-001
```

### Interpretation

The observed version 1.0 falls in the affected range. Record the advisory identifier and the date you checked it. If the observed version were 1.1 or later, the finding would be rejected and recorded as a false positive with a reason.

### Common errors and limits

Do not match a CVE to a product solely because the names are similar. Read the affected version statement.

## Step 3: Add threat context

### Why this step

Threat context helps prioritize but does not prove exploitability. Check the CISA Known Exploited Vulnerabilities catalog for the advisory identifier. Check EPSS as a prediction. Never quote a fixed catalog count because it changes daily.

### Command

```text
KEV lookup: LAB-2026-001
EPSS lookup: lab-web 1.0
```

### Illustrative output (NOT_TESTED)

```text
KEV entry: not present at time of check
EPSS: illustrative low prediction
Checked: 2026-11-26
```

### Interpretation

The absence from KEV means the catalog did not list it on the check date. It does not mean the issue is harmless. Record the check date so the result can be rechecked later. Use EPSS as one input among several.

### Common errors and limits

An advisory identifier may appear in KEV after your check. Recheck time sensitive information before updating a report.

## Step 4: Verify the configuration read-only

### Why this step

Manual verification confirms that the vulnerable feature is reachable. Read the specific endpoint or setting that the advisory describes. Do not run an exploit or a payload. A harmless request is enough to show that the affected component is present.

### Command

```bash
curl -s http://192.168.56.60/status | head -n 3
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
{"module":"lab-web","version":"1.0"}
```

### Interpretation

The response confirms the affected module is reachable at version 1.0. This supports the version based finding. Record the request and response as evidence. Do not probe beyond the documented endpoint.

### Common errors and limits

If the endpoint is absent, the finding may not apply. Record that and downgrade the finding to a lead.

## Step 5: Assign a CVSS v4.0 Base vector

### Why this step

A CVSS score communicates severity consistently. Use the official calculator and current metric names. The Base vector includes Attack Requirements. User Interaction uses Passive or Active. There is no Scope metric in v4.0.

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N
Base score: illustrative low to medium depending on impact details
```

### Interpretation

The vector describes a remotely reachable issue with low attack complexity and limited confidentiality impact. You must recompute the score for your actual finding rather than copying this example. Write a justification that explains each nontrivial metric in words.

### Common errors and limits

Do not copy an illustrative vector into a report. It is shown only to illustrate syntax. Use the official calculator with your own metric choices.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `nmap -sV ...` | Collect versions | `-sV` version probe |
| 1 | `curl -sI ...` | Confirm header | `-I` headers only |
| 2 | advisory lookup | Match version range | none |
| 3 | KEV and EPSS lookup | Add threat context | none |
| 4 | `curl -s .../status` | Verify affected component | none |
| 5 | CVSS calculator | Score finding | none |

Keep this table in your notebook and mark each row with the evidence file it produced.

## Findings and Severity

Write one finding for the verified version issue. Include the affected asset, the precondition that the service is reachable, the observed version, the advisory identifier, the impact described by the vendor, the evidence reference, and the CVSS v4.0 Base vector with justification.

State clearly that exploitation was not performed. The finding is based on version and configuration evidence. If the lab includes a harmless marker, you may read it to confirm the component but you must describe it as a lab marker. Do not claim that an attacker executed code.

## Evidence and Reporting

Capture version output, advisory export lines, threat context check date, verification response, and the CVSS vector in separate files. Each file has a note with command or source, target, time, and interpretation. Keep advisory sources as URLs or document identifiers.

The report contains a scope section, a version table, an advisory table, findings, and limitations. The limitations section states that no exploit was run and that advisory data was checked on a specific date. Read [[Scanner-Output-Interpretation]] and [[Exploitability-Assessment]].

## Remediation and Verification

Recommend upgrading to a fixed version or disabling the affected module if upgrade is not immediately possible. Verify after remediation with the same version command and confirm the version is outside the affected range. Verify the configuration with the same read only request.

A verification step is read only and repeatable. Do not recommend a destructive test to prove the fix.

## Cleanup

Close tools and stop sessions. The instructor restores the snapshot. Record snapshot name and time. Do not clear logs. Confirm isolation and write the cleanup note.

## Common Pitfalls

Matching a CVE by product name alone is the most common mistake. Using an old CVSS v3 vector is the second. Quoting a fixed KEV count is the third. Running a destructive exploit to prove a version finding is the fourth and is out of scope.

Learners also forget to record the advisory check date. Threat intelligence changes, so the date matters.

## Discussion Questions

1. Why is a version string not proof of a vulnerability?
2. How does a KEV entry change the priority of a finding?
3. Why should EPSS be treated as a prediction rather than proof?
4. What belongs in the justification of a CVSS vector?
5. How would you verify remediation without running an exploit?

## Why the Method Works

A version based vulnerability assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.60` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. Version collection creates a string, advisory matching gives that string meaning, threat context helps rank it, and a read only check confirms the affected component is reachable. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-sV` | Version detection on open ports |
| `-I` | Header only request for a second source |
| `-A 3` | Show lines after a match in an offline advisory file |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A version string from a banner can be customized. A CVE name that resembles a product name is not a match. A KEV absence on one date is not proof of safety on another date.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If an advisory export is unavailable, record that limitation rather than guessing. If the affected endpoint is absent, downgrade the finding to a lead. If two sources disagree, mark the version ambiguous.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

A patch inventory and a software bill of materials let an administrator match versions quickly. Limiting banner disclosure raises attacker effort but is not a substitute for patching.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After an upgrade, the same version command should return a version outside the affected range. The same read only request should confirm the new module version.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the version based vulnerability work on `192.168.56.60`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the version based vulnerability observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

A version issue has a precondition that the affected component is reachable and an observation that the version falls in an affected range. The impact follows the vendor advisory. The CVSS vector must reflect that impact, not the existence of the version string.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the version based vulnerability findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[Version-Based-Vuln-Scenario]]
- Concepts: [[Software-Version-Analysis]], [[Vulnerability-Research]], [[Exploitability-Assessment]]
- Priority: [[CISA-KEV-Catalog]], [[EPSS-and-Exploit-Prediction]], [[CVSS-v4.0]]

## References

- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/) - FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [MITRE CVE Program](https://www.cve.org/) - MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) - Nmap Project. Accessed 2026-11-26.
