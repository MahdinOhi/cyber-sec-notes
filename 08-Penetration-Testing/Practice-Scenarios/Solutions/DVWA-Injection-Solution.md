---
title: DVWA Injection Solution
aliases:
  - DVWA Walkthrough
  - Injection Validation Walkthrough
tags:
  - penetration-testing
  - solution
  - web
  - injection
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# DVWA Injection Solution

> [!info]+ Key idea
> This walkthrough validates injection weaknesses in a local DVWA instance using harmless inputs, explains each response difference, and records evidence without modifying application data.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[DVWA-Injection-Scenario]]. The learner had to validate injection weaknesses in a deliberately vulnerable local application. The scenario asked for a baseline request, harmless payloads, response comparison, and a finding. It prohibited destructive payloads and any change to application records.

Read the scenario first. The lab runs DVWA on `192.168.56.61` in the isolated network. The attacker workstation is `192.168.56.10`. The only in-scope target is the DVWA host. Use the lab account supplied by the instructor and do not attempt to obtain other credentials.

## Prerequisites and Lab Setup

You need a browser, an intercepting proxy such as Burp Suite Community or OWASP ZAP, and `curl`. Configure the browser to send traffic only to `192.168.56.61`. Set the proxy scope to that host so unrelated traffic is not captured. Record tool versions.

DVWA must be reset to a known state. The instructor provides a reset procedure. Confirm the security level is set to low for this lab exercise. A different level will change the responses. Record the level in the activity log. Verify that the application contains only fictional data.

Read [[SQL-Injection-Validation]] and [[Command-Injection-Validation]] before starting. Understand that a harmless payload demonstrates a response difference and does not delete or alter data.

## Validation Approach

The method compares a baseline response with a response to a harmless input. A difference that matches an injection pattern is evidence. The diagram shows the flow.

```mermaid
flowchart TD
  A["Set proxy scope"] --> B["Capture baseline request"]
  B --> C["Send harmless input"]
  C --> D["Compare response"]
  D --> E["Confirm with second input"]
  E --> F["Record evidence and finding"]
```

Never use a payload that changes data. In this lab a harmless input is a string that affects a query or output without modifying records. If an input would delete or write, skip it.

## Step 1: Capture a baseline request

### Why this step

You need a known good response before you can compare anything. Send a normal request through the proxy and record the status code and body. The baseline shows how the application behaves with expected input.

### Command

```http
GET /vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1
Host: 192.168.56.61
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Content-Type: text/html
First name: admin
Surname: admin
```

### Interpretation

The baseline returns a user record for id 1. Record the exact request and response. This becomes evidence file one. Any later comparison is meaningless without this baseline.

### Common errors and limits

If the response is a login redirect, the session is not established. Log in with the lab account and repeat.

## Step 2: Send a harmless injection input

### Why this step

A harmless input can show that user text reaches a query. In this lab the input closes a quoted string and adds a condition that is always true. It reads data only. It does not delete, update, or insert anything.

### Command

```http
GET /vulnerabilities/sqli/?id=1%27%20OR%20%271%27%3D%271&Submit=Submit HTTP/1.1
Host: 192.168.56.61
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Content-Type: text/html
First name: admin
Surname: admin
First name: labuser
Surname: user
```

### Interpretation

The response lists more than one record. The input changed the query logic. This is evidence of an injection weakness. Record the request exactly as sent. Do not claim that data was stolen. The observation is that the application returned more records for the crafted input.

### Common errors and limits

URL encoding is used so the proxy and server treat the characters as data. If you send the raw characters in a browser, the encoding happens automatically.

## Step 3: Confirm with a second harmless input

### Why this step

One response difference could be a quirk. A second input that produces a different, predictable result raises confidence. Use a condition that is always false. The application should return no records. This confirms that the input controls the query.

### Command

```http
GET /vulnerabilities/sqli/?id=1%27%20AND%20%271%27%3D%272&Submit=Submit HTTP/1.1
Host: 192.168.56.61
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Content-Type: text/html
No results found
```

### Interpretation

The empty result matches the false condition. Together with the earlier true condition, this confirms that user input affects query logic. Record both requests as separate evidence items.

### Common errors and limits

If the second response is an error rather than an empty result, record the error. The exact behavior depends on the lab build.

## Step 4: Validate command injection read-only

### Why this step

A second injection type may exist in the lab application. Use a harmless command that produces a visible string but does not alter the host. In this lab a ping with a single packet is the standard benign marker. It demonstrates that input reaches a shell.

### Command

```http
POST /vulnerabilities/exec/ HTTP/1.1
Host: 192.168.56.61

ip=127.0.0.1%20-c%201&Submit=Submit
```

### Illustrative output (NOT_TESTED)

```text
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
1 packets transmitted, 1 received
```

### Interpretation

The response includes command output. That shows the input reached a command interpreter. Record it. Do not use commands that write files, open sessions, or affect other hosts. This lab is about demonstration, not access.

### Common errors and limits

A command that hangs indicates a missing count flag. Stop the request and use a bounded command. Never send an unbounded command in a lab.

## Step 5: Redact and export evidence

### Why this step

Proxy requests contain session cookies. You must not reproduce session values in the report. Export only the request and response pairs you need and redact the cookie header. Keep the raw proxy project inside the lab.

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
GET /vulnerabilities/sqli/?id=1... HTTP/1.1
Host: 192.168.56.61
Cookie: <redacted>
```

### Interpretation

The exported evidence shows the request without a live session value. The report can cite the file safely. Confirm that no cookie value appears anywhere in the evidence folder.

### Common errors and limits

A redacted copy is for the report. The original proxy project stays in the lab and is not shared.

## Consolidated Command Reference

| Step | Request | Purpose | Evidence |
|---|---|---|---|
| 1 | baseline `id=1` | Known good response | baseline.txt |
| 2 | true condition input | Demonstrate logic change | inject-true.txt |
| 3 | false condition input | Confirm control | inject-false.txt |
| 4 | bounded command input | Demonstrate shell reach | exec.txt |
| 5 | export with redaction | Safe evidence | exported pair |

Use one evidence file per request. Do not combine several requests into one file because a reviewer needs to match a claim to a single observation.

## Findings and Severity

Write one finding for SQL injection and one for command injection if both were confirmed. Each finding needs an affected route, a precondition that the user can send a request, an observation of the response difference, an impact in business language, an evidence reference, a CVSS v4.0 Base vector, and a remediation.

For a web finding also record the OWASP Top 10 2025 category. The current edition places injection in its own category. Do not use the older edition numbering. Keep the vector and the category separate because they answer different questions.

## Evidence and Reporting

The report contains scope, methodology, limitations, findings, and a role note. State that the application was a local DVWA instance with fictional data. State that no destructive payload was used. State that session values were redacted.

Reproduction steps must use only harmless inputs. They should be repeatable after a DVWA reset. Read [[Proof-of-Concept]] and [[Evidence-and-Screenshots]]. A proof of concept here is a response difference, not a working exploit against a real system.

## Remediation and Verification

For SQL injection recommend parameterized queries so user input is never concatenated into SQL. Verify after remediation by repeating the same two harmless inputs and confirming the response no longer changes. For command injection recommend removing shell calls and using safe APIs. Verify with the same bounded input and confirm no command output appears.

Verification must be read only and repeatable. Do not recommend a destructive test.

## Cleanup

Stop the proxy and close browser sessions. Reset DVWA with the instructor procedure so test inputs do not persist. The instructor restores the snapshot. Record the reset command, snapshot name, and time. Do not clear logs. Confirm isolation and write the cleanup note.

## Common Pitfalls

Using a destructive payload is the most serious mistake. Forgetting to redact cookies is the second. Treating one response difference as proof without a second input is the third. Using an outdated OWASP category list is the fourth.

Learners also copy the illustrative output from this note into evidence. That is fabrication. Capture your own output. Finally, some learners leave DVWA in a changed state. Always reset.

## Discussion Questions

1. Why do you need a baseline before sending a crafted input?
2. What does a true condition and a false condition together prove?
3. Why must session cookies be redacted from evidence?
4. How does business impact differ from the technical observation of extra records?
5. Why is a bounded command important in a command injection check?

## Why the Method Works

A web injection assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.61` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. A baseline establishes normal behavior, a harmless input shows a difference, a second input confirms control, and redaction makes the evidence safe to share. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-sk` | Insecure request with a checked lab certificate fingerprint |
| `-I` | Headers only response |
| `-X` | Explicit method for an OPTIONS request |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A changed response may reflect application state rather than injection. Confirm with a second input. A reflection of a marker is not proof of code execution. A verbose error is a clue, not a finding.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If the response is a login redirect, establish the lab session first. If a request times out, use a bounded command. If the application resets, note that the baseline must be recaptured.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Parameterized queries, output encoding, and removal of shell calls address the root causes. Access logs and application logs can show the crafted requests. An administrator should review unexplained response differences.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After remediation the same two harmless inputs should produce the baseline response with no extra records. The same bounded command input should produce no command output.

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
- Is the activity log complete for the web injection work on `192.168.56.61`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the web injection observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

An injection finding has a precondition that the user can send a request and an observation that a crafted input changed the response. The impact depends on what the input controls. State that impact precisely rather than assuming the worst case.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the web injection findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[DVWA-Injection-Scenario]]
- Validation: [[SQL-Injection-Validation]], [[Command-Injection-Validation]], [[Burp-Suite-and-ZAP-for-Validation]]
- Reporting: [[Proof-of-Concept]], [[Evidence-and-Screenshots]]

## References

- [Damn Vulnerable Web Application](https://dvwa.co.uk/) - DVWA Project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) - OWASP. 2025. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - IETF. 2022. Accessed 2026-11-26.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - PortSwigger. Accessed 2026-11-26.
