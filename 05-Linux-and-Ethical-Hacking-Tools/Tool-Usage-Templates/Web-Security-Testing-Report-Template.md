---
title: Web Security Testing Report Template
aliases:
  - Web Security Testing Report Template
  - Web App Test Report Template
tags:
  - template
  - report
  - web-security
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Security Testing Report Template

> [!info]+ Key idea
> A web security testing report records what was found in a local web application, proves each finding with an HTTP request and response, assigns severity with a written rationale, gives a fix a developer can apply, and keeps raw traffic in the appendix. This template supplies all of that structure.

> [!warning]+ Authorized scope
> Test only local, intentionally vulnerable applications such as DVWA or Juice Shop running on your own lab VM. Never test a live website, a third-party service, or a system you do not own. Use dummy accounts and generated data only.

## 1. Purpose of this template

Web application testing produces findings that are easy to misunderstand. A reflected value in a response is not automatically a cross-site scripting flaw, and an error message is not automatically a SQL injection. The report is where an analyst shows the evidence that turns a suspicion into a finding and explains why it does or does not matter.

This template requires the six standard parts: scope, methodology, findings with evidence, severity with rationale, remediation, and appendix. It adds an executive summary and limitations. Each finding follows the pattern used across the domain: what was observed, what caused it, what an attacker would need, what evidence proves it, what the impact is, and what a defender can watch for. Because web testing involves both automated tools and manual validation, the methodology section separates the two and records which produced each finding.

The report must also be careful with payloads. A teaching report should include the minimum request needed to prove a condition, and it should keep that request inside the lab. Full exploit chains and real credentials never belong in a report of this kind.

## 2. When to use this template

Use this template after a Burp Suite, OWASP ZAP, Nikto, or SQLMap exercise against a local vulnerable application. It fits passive browsing, active scanning, and manual validation of a finding. Use [[Vulnerability-Assessment-Report-Template]] when the work is version and configuration assessment of a host rather than application behaviour, and [[Port-Scan-Report-Template]] for port state results.

Do not use this template for a lab procedure, which uses [[Practical-Lab-Template]]. Do not use it as a penetration test report covering a full engagement; this domain treats that in the final assessment of the learning plan.

## 3. The template structure

The block below is a complete worked skeleton using a fictional local application. Keep the required headings in a real report.

```text
# Web Security Testing Report: DVWA on 192.168.56.30

## 1. Executive Summary
An authorized test of a locally hosted vulnerable web application identified
one confirmed reflected input handling issue and one configuration observation.
All traffic stayed inside the host-only lab network. No live site was tested.

## 2. Scope
Target: DVWA running at http://192.168.56.30/dvwa on a local VM.
Excluded: the internet, the lab gateway, and all other applications.
Test window: 2026-11-25 16:00 to 17:30 lab time.
Permission: lab exercise sheet LABS-14 signed by the instructor.
Accounts: one dummy lab account with a generated password.

## 3. Methodology
Passive: browse the local application through a proxy and record requests and
responses. Note cookies, parameters, and response headers.
Active: run ZAP active scan against the local host only, then manually validate
each alert with a harmless crafted request.
Tools: OWASP ZAP 2.16.x and a local browser, both on the attack VM.
Validation rule: an automated alert is confirmed only after a manual request
reproduces the behaviour in the lab.

## 4. Findings and Evidence
W-01: A search parameter is reflected in the HTML response without context
appropriate encoding.
Root cause: the application writes user input directly into the page body.
Prerequisites: a browser and access to the lab web service.
Evidence: a request with a harmless marker string returned the same string
inside the response body. Full request and response in Appendix A.
Impact: an attacker could inject markup that executes in another user's browser.
Detection: web server logs show requests containing unusual markup characters.

W-02: The application displays a server banner in HTTP responses.
Status: observation. No version specific weakness was confirmed.
Evidence: response header recorded in Appendix B.

## 5. Severity and Rationale
W-01: Medium. Rationale: the reflected value can reach another browser, but the
lab has no real users and no session theft was demonstrated. Severity would
rise if a stored variant or a real victim were involved.
W-02: Informational. Rationale: a banner alone is not a weakness without a
confirmed vulnerable version.

## 6. Remediation
W-01: apply context aware output encoding on the server side and validate input
length. Verify by repeating the request and confirming the marker is rendered
as text rather than markup.
W-02: remove unnecessary version details from response headers where the
application allows configuration.

## 7. Limitations
Automated scanning can produce false positives. Only the listed application and
account were tested. No denial of service, no real credential, and no public
target was used. Results are a snapshot at test time.

## 8. Appendix
Appendix A: full HTTP request and response for W-01.
Appendix B: response headers for W-02.
Appendix C: automated alert list with tool name and timestamp.
Appendix D: chronological command and click log.
```

## 4. How to fill each section

### 4.1 Executive summary and scope

The summary names the application, the headline finding count, the environment, and the safety boundary. Scope is explicit about the scheme and path, for example an http address on a private host, and about the exclusions. State the testing window and the permission source. Name the account type: a dummy lab account with a generated password, never a real user credential. If some features were not tested because they were out of scope, list them here.

### 4.2 Methodology

Separate passive from active testing. Passive work records the application's normal behaviour through a proxy, including parameters, cookies, and headers. Active work sends crafted requests and scans the local host. Name the tools and versions, and state the validation rule: an automated alert is not a finding until a manual request reproduces it in the lab. This rule protects the report from false positives, which are common in web scanning. Record whether authentication was used and how the session was represented in the tool.

### 4.3 Findings and evidence

Each finding uses the standard pattern. Root cause explains the development mistake. Prerequisites describe what an attacker needs, such as a victim who clicks a link. Evidence gives the request, the response detail, and a pointer to the appendix. Impact is written for a non-specialist. Detection names a log or monitoring signal. Use harmless marker strings rather than working payloads where a marker proves the point. If a payload is necessary to demonstrate behaviour, keep it minimal and place it in the appendix with a clear note that it was used only against the lab.

### 4.4 Severity and rationale

Severity should reflect real impact, not tool scoring. Use the domain scale and justify it. For web findings, the main factors are whether authentication is required, whether the issue affects other users, whether data is disclosed or modified, and whether a working chain was demonstrated. State what would raise or lower the rating. An automated scanner may label something high; your rationale may correctly lower it to informational when manual validation fails.

### 4.5 Remediation, limitations, and appendix

Remediation is written for a developer. Name the change, such as context aware output encoding, and state how to verify it by repeating the original request. Avoid vague advice like "sanitize input" without saying where. Limitations cover false positives, scope gaps, the absence of real users, and snapshot timing. The appendix holds full requests and responses, alert lists with timestamps, and the command or click log.

## 5. Worked example

The skeleton above shows the validation rule in action. W-01 is confirmed because a marker string was reflected and the behaviour was observed directly. W-02 is demoted to an observation because a banner is not a weakness on its own. The remediation for W-01 includes a verification step, which is what makes the fix actionable rather than decorative.

When adapting the example, keep payloads harmless and local. If your lab used SQLMap against a local application, describe the parameter and the confirmed behaviour in the finding and keep the tool output in the appendix. Point readers to [[Vulnerability-Assessment-Report-Template]] when they need the broader host view.

A short Mermaid flowchart can show the validation path from passive recording to confirmed finding. Keep labels short and quoted and avoid semicolons.

```mermaid
flowchart TD
    n74["Passive recording"] --> n75["Automated alert"]
    n76["Automated alert"] --> n77["Manual validation"]
    n78["Manual validation"] --> n79["Confirmed finding"]
    n80["Manual validation"] --> n81["False positive"]
```

## 6. Common mistakes to avoid

The most common mistake is promoting a scanner alert to a finding without manual validation. The second is using a real target or real credentials in an example. A third is attaching a payload that could damage the application, even in a lab, without explaining the safety boundary. A fourth is writing severity without rationale. A fifth is omitting remediation verification. Finally, do not paste large tool dumps into the body; keep them in the appendix.

## 7. Safety and ethics reminder

State clearly that all testing happened on a local vulnerable application inside an isolated network. Use dummy credentials and generated data. Never include real cookies, tokens, or personal data in a report. Where a finding demonstrates browser-side execution, pair it with remediation and detection so the example is balanced. Link to [[Practical-Lab-Template]] for the exercise and to [[Exploit-Analysis-Report-Template]] if the lab continues into exploitation.

## Validating common web finding classes

Different classes of web finding need different proof, and a report should say which proof was obtained. For reflected input handling, the proof is a harmless marker appearing in the response inside the HTML body. For a missing access control, the proof is a request to a protected path without a session returning protected content. For a server misconfiguration, the proof is a response header or an error page that exposes internal detail. For an injection related issue, the proof is a controlled difference in response behaviour that the lab application produced. In every case, describe the proof in words before showing any request.

Manual validation matters because automated scanners produce false positives. A scanner may flag a value simply because it appeared twice in a response. Your report should say that the alert was reviewed and either confirmed or rejected, with the reason. Keeping a table of alerts and outcomes in the appendix is a clean way to show this work without cluttering the findings. If an alert was rejected, do not silently drop it; record why, because that teaches the reader how to think about scanner output.

Payload handling deserves care in a teaching report. Use the smallest input that demonstrates the behaviour and explain why it is safe in the local lab. Keep session cookies and tokens out of the report body. If a request must be shown in the appendix, replace generated session identifiers with a clearly labelled placeholder and state that this was done. Never include data from a real user or a live site. The goal is to teach the mechanism, not to publish a reusable attack.

## Pre-save validation checklist

Confirm Scope names the local application, the private address, the exclusions, and the dummy account. Check that Methodology separates passive from active testing, names tool versions, and states the validation rule. Verify that each finding has a root cause, prerequisites, evidence, impact, and detection, and that severity includes a rationale. Check that remediation names a specific change and a verification request. Confirm Limitations records false positives and scope gaps, and that every reference ends with Accessed 2026-11-25.

## References

- OWASP Web Security Testing Guide — OWASP, current. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-11-25.
- OWASP Top 10 — OWASP, 2021. https://owasp.org/www-project-top-ten/. Accessed 2026-11-25.
- OWASP ZAP User Guide — OWASP ZAP Project, current. https://www.zaproxy.org/docs/. Accessed 2026-11-25.
- Burp Suite Documentation — PortSwigger, current. https://portswigger.net/burp/documentation. Accessed 2026-11-25.
- Nikto documentation — Sullo, current. https://github.com/sullo/nikto/wiki. Accessed 2026-11-25.
- SQLMap User Manual — SQLMap Project, current. https://github.com/sqlmapproject/sqlmap/wiki. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
- MITRE ATT&CK — MITRE, current. https://attack.mitre.org/. Accessed 2026-11-25.
