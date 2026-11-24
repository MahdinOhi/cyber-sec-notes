---
title: Burp Scanner
aliases:
  - Scanner-Burp
  - Burp Web Vulnerability Scanner
tags:
  - burp-suite
  - scanning
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Scanner

> [!info]+ Key idea
>
> Burp Scanner is the automated web vulnerability scanner in Burp Suite Professional. It crawls a target and tests discovered requests for issues, then presents findings that a tester must still validate manually.

> [!warning]+ Professional only
>
> Burp Scanner is not available in Burp Suite Community Edition. PortSwigger's official comparison lists the web vulnerability scanner as a Professional feature, and the getting started guide marks running a first scan and generating a report as Pro only steps. A Community user must perform the equivalent work manually with Repeater and HTTP history.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Scanner automates two activities that a tester would otherwise do by hand. Crawling discovers content by following links and forms. Auditing sends crafted requests to discovered endpoints and looks for evidence of vulnerabilities.

Automation is useful for coverage. A large application may have hundreds of endpoints, and manual testing of each one is slow. Scanner can find candidates quickly, but it cannot replace judgement. Every reported issue needs manual confirmation.

> [!note+] Authorized lab only
>
> Scan only a local intentionally vulnerable application on an isolated network. Do not scan public systems or systems you do not own. Configure the scope correctly before starting.

## Installation and prerequisites

Scanner is part of Burp Suite Professional and requires a valid licence. Install from the official releases page. No separate scanner component is needed.

Before scanning, set the target scope to the lab application. Confirm that the listener and browser are working and that the application is reachable. Take a snapshot of the lab virtual machine, because an active scan sends state changing requests.

## Passive and active scanning

Burp distinguishes two kinds of scanning.

Passive scanning analyses traffic that has already passed through the proxy. It does not send new requests, so it is safe in almost any scope where browsing is allowed. It looks for missing headers, insecure cookie attributes, and similar observations.

Active scanning sends crafted requests to the target. It can test for injection and other vulnerability classes. It is intrusive and must be limited to the lab.

> [!warning]+ Active scans change state
>
> An active scan may create records, trigger emails, or alter data in the lab application. Snapshot the virtual machine first and review the scan configuration before starting.

## Crawl and audit

A full scan combines crawling and auditing.

Crawling starts from seed URLs, which can come from the site map or from specific messages sent to Scanner. It follows links, submits forms, and discovers new paths. Automatic crawling is listed as a Professional capability in the official edition comparison.

Auditing takes each discovered request and inserts test values into parameters and headers. It observes responses and reports issues where the evidence matches a known pattern.

The diagram shows the loop.

```mermaid
flowchart TD
    A["Seed URLs from the site map"] --> B["Crawler follows links and forms"]
    B --> C["Discovered requests are added to the site map"]
    C --> D["Auditor inserts test values"]
    D --> E["Responses are analysed"]
    E --> F["Candidate issues are reported"]
    F --> G["Tester validates each issue manually"]
```

The last step cannot be skipped. A scanner report is a list of leads.

## Configuring a scan

The main configuration choices are scope, scan type, and authentication.

Scope determines which hosts and paths may be scanned. Keep it as narrow as possible and confirm that it names only the lab application.

Scan type determines whether crawling, auditing, or both run. A crawl only scan maps content without active tests. An audit only scan tests specific requests.

Application login settings tell Burp how to authenticate. Credentials must be dummy lab accounts. PortSwigger documents adding usernames and passwords and recorded login sequences.

Resource pools control concurrency. Keep the rate low in a small lab to avoid overwhelming the application.

## Running a scan in the lab

A safe beginner sequence is as follows.

1. Snapshot the lab virtual machine.
2. Confirm the scope contains only the lab host.
3. Browse the application so that the site map has seed URLs.
4. Select the host in the site map and choose scan.
5. Choose a crawl and audit configuration with a low request rate.
6. Configure a dummy application login if needed.
7. Start the scan and watch the Dashboard for events.
8. Stop the scan if the application becomes unstable.
9. Review issues and validate each one in Repeater.
10. Restore the snapshot when finished.

## Reading results

The Dashboard shows scan progress and event logs. Results include a summary, audit items, issues, and a live crawl view.

Each issue has a name, a severity, a path, and evidence. Clicking an issue shows the request and response that produced it. Copy the request into Repeater and replay it to confirm.

Look carefully at the evidence. A scanner may report cross site scripting when a value is reflected but not executable, or report an information disclosure for a harmless string. Manual validation separates real findings from noise.

PortSwigger provides a sample scanner report in the official documentation, which is useful for learning the structure before writing your own.

## Verification commands

A manual confirmation of a scanner finding can use curl.

```bash
# Replay a reported request with a distinctive marker
curl -i "http://127.0.0.1:8080/search?q=labmarker123"

# Confirm the marker appears in the response body
curl -s "http://127.0.0.1:8080/search?q=labmarker123" | grep -n "labmarker123"
```

The output depends on the application. If the marker appears in a context where it could execute as script and no encoding is applied, the finding may be real. If it appears as plain text in a safe context, the report should be downgraded or dismissed.

## Security analysis

Scanner demonstrates the value and limits of automation. It finds coverage quickly but does not understand business logic. It cannot decide whether an identifier belongs to another user unless the evidence is obvious. It cannot judge the real impact of a reflected string.

Defenders can use the same scan patterns to test their own applications. Running an authorised scan in a staging environment is a good practice. Fixing all reported issues and rescanning verifies the change, a workflow highlighted in the learning plan.

## Operational considerations

Large scans consume memory and CPU. Burp's performance settings and resource pools help manage this. In a small lab, a narrow scope and low rate are more reliable than aggressive settings.

Scanning through an upstream proxy requires network configuration. Scanning applications that use WebSockets or heavy JavaScript requires care, because the crawler may not reproduce all client side behaviour.

Scanning authenticated areas needs a login configuration. A recorded login sequence is more robust than a simple username and password when the application uses multi factor steps.

## Common mistakes

The most common error is scanning the wrong scope. The second is trusting scanner severity without validation. The third is running an active scan against a production system, which is both unsafe and unauthorised. A fourth is forgetting to snapshot the lab before a scan that changes data.

## Cleanup

Stop any running tasks, restore the virtual machine snapshot, review and redact scan results, and close the lab browser. Delete any saved project containing real data.

## Background and development

Burp Scanner is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Scanner automates crawling and auditing to provide coverage of a large application. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Scanner fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Review one reported issue, copy its request into Repeater, and confirm the evidence by hand.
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

Burp Scanner produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Scanner automates crawling and auditing to provide coverage of a large application. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A scanner report is a list of leads rather than a set of confirmed findings. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Scanner answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. the Scanner tool is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

## Where to go next

Read [[Target-Scope]], [[Site-Map]], [[Response-Analysis]], and [[Web-Security-Testing-Methodology]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Scanner documentation](https://portswigger.net/burp/documentation/desktop/running-scans) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Running your first scan](https://portswigger.net/burp/documentation/desktop/getting-started/running-your-first-scan) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Scanner sample report](https://portswigger.net/burp/samplereport/burpscannersamplereport.html) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
