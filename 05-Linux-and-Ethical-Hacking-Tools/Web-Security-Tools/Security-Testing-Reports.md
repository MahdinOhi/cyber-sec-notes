---
title: Web Security Testing Reports
aliases:
  - Security-Testing-Reports
  - Web Test Reporting
tags:
  - web-security
  - reporting
  - methodology
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Security Testing Reports

> [!info]+ Key idea
>
> A report converts captured requests and responses into a decision. It must say what was tested, what was found, how to reproduce each finding, what impact it has, and how to fix it, with evidence that another person can replay.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Why reporting is part of the skill

A finding that exists only in a tester's memory has no value. Developers need a reproduction path, managers need a risk statement, and future testers need a baseline. Writing the report while testing, rather than afterwards, keeps the evidence accurate and prevents misremembering which change produced which response.

This note covers the structure of a web security test report. The broader engagement process is in `08-Penetration-Testing/`, and reusable templates live in `09-Tool-Usage-Templates/`. The vulnerability classifications are in `07-Web-Security/ (see 07-Web-Security/README.md)`.

> [!note]+ Community Edition consequence
>
> Burp Suite Professional can generate a scanner report, and PortSwigger's getting started guide marks report generation as a Pro only step. A Community Edition tester builds the report by hand from HTTP history, Repeater tabs, and notes. That is not a disadvantage if the evidence is captured properly.

## What goes into a report

A complete report has several sections.

The scope statement defines the application, addresses, accounts, dates, and allowed techniques. It states clearly that testing was authorised and limited to the lab.

The methodology section describes the tools and the approach, including the Burp version and the edition used. It notes whether scanning was performed or whether all work was manual.

The summary gives a short overview of what was found and the overall risk level.

The findings section contains one entry per issue. Each finding has a title, a severity, a description, a reproduction path, evidence, impact, and a remediation suggestion.

The appendix holds raw requests and responses, wordlists used, and configuration details.

## Anatomy of a good finding

Each finding should stand alone. A reader who opens only that section should understand the issue.

The title names the issue and the location, such as broken access control on the profile endpoint.

The description explains the mechanism in plain English. State which parameter or header is involved and what the application did with it.

The reproduction section gives exact steps. Include the request method, path, headers, and body. If a cookie or token is needed, describe how to obtain it in the lab rather than pasting a real value.

The evidence section includes the before and after responses, or a clear description of the difference. Redact tokens and personal data.

The impact section states what an attacker could achieve. Avoid exaggeration. A reflected value in a plain text response is not the same as script execution.

The remediation section suggests a concrete fix. Parameterised queries, server side authorization checks, output encoding, and secure cookie attributes are examples.

## Severity ratings

Severity is a combination of impact and ease of exploitation. A common scheme uses critical, high, medium, low, and informational.

Critical issues allow full compromise of the application or data with little precondition. High issues allow significant access or damage. Medium issues have meaningful but limited impact. Low issues are minor or require unusual conditions. Informational items are observations that do not directly harm the system but may aid an attacker.

Always state the preconditions. A flaw that requires an authenticated administrator is different from one reachable by an anonymous visitor. State whether the finding was manually validated.

> [!warning]+ No invented evidence
>
> Never paste output you did not actually observe. If a teaching example is used to illustrate a structure, label it clearly as illustrative. Never invent a CVE, a version, or a scanner result. This rule is central to the vault's accuracy standard.

## Capturing evidence during testing

Good reports start with good notes.

In Burp, send interesting requests to Repeater and keep separate tabs for the baseline and the modified request. Add comments to HTTP history entries if your edition supports them. Save the project only if your edition supports saved project files; Community Edition is documented as temporary project only.

On the command line, redirect verbose output to files with descriptive names. A name such as `profile-id2-resp.txt` tells a future reader what the file contains.

Keep a simple log table while testing.

| Time | Request | Change made | Observation |
|---|---|---|---|
| 10:05 | GET /profile?id=1 | None, baseline | 200, 4200 bytes |
| 10:07 | GET /profile?id=2 | id changed | 200, other user data |
| 10:09 | GET /profile?id=2 no cookie | Cookie removed | 302 to login |

This table often becomes the backbone of the findings section.

## Redaction

Reports travel. A file may be shared with a teacher, a teammate, or a future employer. Remove real credentials, session tokens, and personal data. In a lab, dummy values are fine, but a token captured from a real browser session should be replaced with a redaction marker such as `REDACTED`.

Keep the structure of the token if it matters to the explanation. For example, showing that a token was sequential is important, but the exact value is not.

## Edition specific capabilities

Burp's report generation is tied to the Professional scanner and is documented as a Pro only step. It produces formalised reports from scan results. Community users should write reports manually from HTTP history and notes. OWASP provides guidance on reporting and risk rating that is useful in both cases.

## Common mistakes

The most common error is writing a report days after testing, when the exact request is forgotten. The second is including a tool screenshot without the raw request, which makes reproduction impossible. The third is overstating severity. A fourth is failing to state that the target was a local lab, which can make the work look like an unauthorised test.

## Cleanup

Remove captured credentials from report drafts, store evidence in the lab folder only, and restore the virtual machine snapshot after the exercise. Keep the report itself, since it is the learning artefact.

## The relationship between evidence and claims

A report makes claims. Each claim must be supported by evidence that a reader can inspect. The strongest evidence is a request and response pair that can be replayed, together with a short explanation of what changed and what the application answered.

A screenshot supports a claim about what the user saw. It does not support a claim about what the server received. A log excerpt supports a claim about timing or frequency. A raw header supports a claim about configuration. Choose the evidence that matches the claim.

This discipline also prevents overclaiming. If the evidence shows that a value was reflected into a response but does not show script execution, the report should say reflected, not executed. If the evidence shows that another user's record was returned, the report can say access control failure. Precision builds trust.

## Structuring a lab report

A beginner lab report can be short but should contain the same parts as a professional one.

The title names the application and the date. The scope statement names the address and the accounts used. The tools section states the Burp edition and version, because edition determines which features were available. The methodology section summarises the phases followed.

The findings section contains one entry per issue. Each entry has a title, a severity, a description, a reproduction path, evidence, impact, and remediation. The reproduction path is written as steps that another student can follow in the same lab.

The conclusion summarises what was learned and which fixes were verified. The appendix contains raw requests and responses with tokens redacted.

## Writing a clear reproduction path

A reproduction path is a numbered sequence, not a narrative. State the starting state, the exact request, the changed value, and the observed result. Include the request method and path, and describe any cookie or token in words rather than pasting a live value.

For example, a reproduction path for an access control finding might state: log in as lab user A, request the profile endpoint with identifier 1, change only the identifier to the value for lab user B, and observe that B's details are returned. Repeat with the session cookie removed to confirm that the session is otherwise valid.

A reader who can follow those steps without asking questions will be able to verify the fix later.

## Severity in a learning context

In a lab, severity is partly educational. A finding that demonstrates a classic vulnerability class deserves a clear explanation even if the data is fictional. State the real world impact without pretending that the lab data was sensitive.

Use preconditions to calibrate. An issue reachable by an anonymous user is more serious than one requiring an authenticated administrator. An issue that exposes another user's fictional record is more serious than one that changes a displayed string.

## Common reporting errors

The most frequent error is copy and paste without redaction. A token pasted into a report can remain valid and may be reused accidentally. Replace tokens with a clear marker.

The second is a severity that does not match the evidence. The third is a tool output with no explanation, which leaves the reader to guess what it means. The fourth is a report written days later, when the exact request is forgotten.

## Background and development

writing a web security test report is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. A report turns captured messages into a decision that a developer or manager can act on. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. writing a web security test report fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Write one finding with a title, severity, description, reproduction path, evidence, impact, and remediation.
6. Compare the new result with the baseline using status, length, headers, and body where relevant.
7. Record the request number and a short note in a test log.
8. Restore the lab snapshot when the exercise ends.

This pattern is deliberately conservative. It is slow enough to keep the tester in control and it produces evidence that can be replayed later. Automating the same steps before understanding them is the most common cause of meaningless results.

## Command and verification reference

The command line complements the graphical interface and provides reproducibility.

| Command | Purpose | When to use |
|---|---|---|
| `curl -i URL` | Show headers and body | Reading the full response |
| `curl -X METHOD URL` | Change the request method | Testing method handling |
| `curl -H "Name: value" URL` | Add a request header | Testing header trust |
| `ss -ltnp` | List listening sockets | Confirming the listener |
| `openssl x509 -in FILE -noout -text` | Read a certificate file | Checking certificate fields |

Every command assumes a local lab address and dummy credentials. Record the exact commands used in a report so that another person can repeat them. Do not copy output from a textbook into evidence, because values depend on the machine and the application.

## Evidence and reporting

writing a web security test report produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. A report turns captured messages into a decision that a developer or manager can act on. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A report that contains a tool screenshot but no raw request cannot be replayed by a reader. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does writing a web security test report answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Web-Security-Testing-Methodology]], [[Response-Analysis]], and [[HTTP-History]]. The engagement framework is in `08-Penetration-Testing/` and templates are in `09-Tool-Usage-Templates/`.

## References

- [OWASP Web Security Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) — OWASP, current. Accessed 2026-11-25.
- [Burp: Generating a report](https://portswigger.net/burp/documentation/desktop/getting-started/generate-reports) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
