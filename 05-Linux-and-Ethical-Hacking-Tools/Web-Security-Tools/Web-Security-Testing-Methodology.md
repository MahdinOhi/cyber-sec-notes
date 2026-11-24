---
title: Web Security Testing Methodology
aliases:
  - Web-Security-Testing-Methodology
  - Web Application Testing Process
tags:
  - web-security
  - methodology
  - testing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Security Testing Methodology

> [!info]+ Key idea
>
> A structured methodology turns random clicking into repeatable testing. It moves from scope definition and mapping through passive analysis, active tests, manual validation, and reporting, with evidence captured at every step.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Why a methodology is needed

A beginner often opens a proxy, browses a few pages, and declares the application safe. That approach misses whole categories of functionality and produces findings that cannot be reproduced. A methodology solves both problems. It gives a checklist that covers the application systematically and a record that lets another person repeat the work.

The methodology described here is aligned with the official Burp testing workflow, which begins with setting the test scope, mapping the website, analyzing the attack surface, testing for vulnerabilities, and producing a report. It also follows the structure of the OWASP Web Security Testing Guide. The vulnerability theory itself is in `07-Web-Security/ (see 07-Web-Security/README.md)`, and the broader engagement process is in `08-Penetration-Testing/`.

> [!warning+] Authorized lab only
>
> Every step described here assumes a local intentionally vulnerable application such as DVWA or Juice Shop on an isolated network such as 192.168.56.0/24. Never test a system you do not own or have written permission to assess. Use dummy credentials and never collect real data.

## The phases at a glance

The process can be shown as a simple flow.

```mermaid
flowchart TD
    A["Define scope and rules"] --> B["Configure proxy and browser"]
    B --> C["Map the application"]
    C --> D["Analyze the attack surface"]
    D --> E["Passive review of traffic"]
    E --> F["Active tests in the lab"]
    F --> G["Manual validation of findings"]
    G --> H["Write the report"]
```

Each phase produces evidence that the next phase uses. Skipping a phase usually shows up later as an unexplained result or a finding that cannot be reproduced.

## Phase one: scope and rules

Before opening a tool, write down what is in scope. For a lab, this is simple: the application address, the virtual machine, and the network segment. State which accounts may be used and which actions are allowed. Decide whether automated scans are permitted, even in the lab, to practise making that decision.

Scope discipline matters because tools make it easy to wander. A browser configured to use a proxy will send every visited site through Burp. If you browse a personal site during a test, you may capture credentials. Use a dedicated browser profile and close it when the session ends.

## Phase two: configuring the proxy

Start Burp, confirm the Proxy listener, and open Burp's browser. If using an external browser, set both the HTTP and HTTPS proxy fields to the listener address and install Burp's CA certificate as described in [[Certificate-Installation]]. Confirm the setup by visiting a local HTTPS page and checking that it appears in HTTP history without a certificate warning.

Set the target scope to the lab application. Scope controls which requests are highlighted, recorded, and included in automated work. It does not make other traffic disappear from history, so discipline is still required. See [[Target-Scope]].

> [!tip]+ Start with interception off
>
> Leave Intercept off while mapping. Turn it on only when you want to pause a specific request. Beginners often leave it on and wonder why the browser appears frozen.

## Phase three: mapping the application

Browse every page and exercise every control with Burp running. HTTP history becomes a list of endpoints. The Target site map groups them by host and path. In Community Edition, the site map is populated from your browsing; automatic crawling is a Professional capability. That difference is important when writing lab instructions.

Mapping includes visible content and hidden content. Visible content comes from links and forms. Hidden content includes backup files, old API versions, administrative paths, and files referenced in scripts. Content discovery tools exist, but in a beginner lab manual mapping is enough and produces less noise. The formal process is in [[Attack-Surface-Mapping]].

## Phase four: analyzing the attack surface

For each endpoint, record the method, parameters, parameter locations, cookies, and content type. Look for functionality that handles money, identity, files, or external addresses, since these tend to have the greatest impact when flawed.

Classify parameters by what they might influence. A numeric identifier suggests an access control test. A search term suggests an injection test. A redirect target suggests an open redirect or a server side request forgery test. A file name suggests a path traversal test. A JSON body suggests an API test.

Analyze opaque data with Decoder. A value that looks like base64 may contain structured information. A JSON Web Token has three parts that can be decoded and examined. Record what each part appears to do.

## Phase five: passive analysis

Passive analysis means reviewing captured traffic without sending new requests. It is safe and can be done in almost any scope where browsing is permitted.

Look at response headers for security settings, at cookies for attributes, at status codes and lengths for inconsistencies, and at URLs for identifiers. Look for error messages that reveal technology versions. Look for comments in HTML that mention internal paths.

Passive rules in Burp Scanner are a Professional capability, so a Community user performs this review manually. The manual process is valuable because it forces understanding of each observation.

## Phase six: active tests

Active tests send crafted requests. They must stay inside the lab. Start with Repeater so that each change is controlled and observable.

A typical sequence tests one parameter at a time. Keep a baseline request in one tab, then create copies for each hypothesis. Change only one field per copy. Compare status, length, headers, and body with the baseline.

When many values must be tried, use Intruder. Community Edition provides a deliberately limited demo Intruder with a slow rate and restricted options. That is sufficient for a small lab list. Professional Edition provides the full tool. Keep wordlists short in the lab and record the exact request template.

Automated scanning belongs in this phase when available. PortSwigger's getting started guide marks running a scan and generating a report as Pro only. A Community exercise produces equivalent evidence through manual work and HTTP history.

## Phase seven: manual validation

A tool output is a lead, not a finding. Validate every lead by hand.

Read the exact request and response. Confirm that the response difference is caused by your change and not by a stale cookie, a cache, or a random token. Replay the request to confirm the result is stable. Check that the behaviour matters in context; a reflected string in a plain text response is not necessarily script execution.

Grade the finding by impact. Ask what an attacker could actually achieve with it. Record the precondition, such as a logged in user or a specific role.

## Phase eight: reporting

A report states what was tested, what was found, how it was reproduced, what the impact is, and how to fix it. Include the exact request and response, with sensitive values redacted. Include the date, the tool versions, and the scope. [[Security-Testing-Reports]] covers the structure.

## Security analysis of the process

Every phase has a failure mode. Poor scope leads to accidental testing of out of scope systems. Poor mapping leads to missed endpoints. Poor analysis leads to testing the wrong parameters. Over reliance on automation leads to findings that no one can reproduce. Missing validation leads to false positives.

The defence is discipline: write things down, keep one variable per test, and replay evidence before reporting. These habits also make the work safe, because they limit how much traffic is generated and where it goes.

## Edition specific capabilities

The Community Edition toolkit supports the entire manual methodology. Proxy, HTTP history, Repeater, Decoder, Comparer, and Sequencer are included. The demo Intruder works for small exercises. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. Do not write a lab exercise that depends on those features unless every student has Pro.

## Advanced topics

Large applications benefit from a configuration library and saved scans, which are Pro features. Bug bounty work adds rules of engagement that limit request rates and allowed techniques. Continuous testing integrates scans into a build pipeline, which belongs to Burp Suite DAST rather than the desktop editions. Detection engineering uses the same evidence to build rules that catch real attackers repeating the tester's requests.

## Common mistakes

The most frequent error is starting to fuzz before understanding the application. The second is using a wordlist that is far too large for a lab. The third is trusting a tool label without manual validation. A fourth is failing to clean up, leaving intercept rules or CA certificates that affect later sessions.

## Cleanup

Turn off interception, remove match and replace rules, close the lab browser profile, delete captured credentials, and restore the virtual machine snapshot. Remove the CA from the browser trust store when the course ends.

## How the methodology maps to Burp's workflow

PortSwigger's published testing workflow follows the same sequence as this note. It begins by setting the test scope, then mapping the website, then analyzing the attack surface, then testing for vulnerabilities. The official mapping section separates visible attack surface from hidden content discovery. The analyzing section includes scoping the effort, identifying high risk functionality, checking supported HTTP methods, examining hidden inputs, and decoding opaque data. The vulnerability section covers authentication, session management, access control, input validation, clickjacking, server side request forgery, and WebSockets.

A learner can use that structure as a checklist. For each item, ask whether the local lab application has been examined with Burp. If the answer is no, the exercise is incomplete. This is more reliable than relying on memory, because a busy session makes it easy to forget a whole category.

## Keeping a test log

A test log is a plain document with a timestamp, the request number from HTTP history, a short hypothesis, the change made, and the observed result. It is written during testing, not afterwards.

The log prevents three common failures. It stops a tester from repeating the same test. It preserves the reasoning behind an experiment, which is impossible to reconstruct later from a response alone. It provides the raw material for the findings section of the report.

A compact format works well.

| Time | Request | Hypothesis | Change | Result |
|---|---|---|---|---|
| 10:12 | 42 | IDs may be user controlled | id 1 to 2 | Other user data returned |
| 10:18 | 55 | Cookie may be required | Removed Cookie | 302 to login |

Each row is short enough to write quickly but complete enough to replay.

## Prioritising effort

Not every endpoint deserves the same time. Prioritise functionality that handles identity, money, files, external addresses, or privileged actions. A search box that reflects text is worth testing, but a password reset flow that issues tokens is usually more important.

Prioritise also by exposure. An endpoint reachable without authentication has a larger audience than one behind a login. An administrative function that can be reached through a forgotten API route is more serious than one hidden behind a menu.

The OWASP risk rating methodology combines impact and likelihood. A beginner does not need a complex scoring system, but should state the preconditions for each finding. That makes the severity defensible.

## Adapting the method to Community Edition

A Community user performs the whole methodology manually. There is no automatic crawler, no scanner, no Collaborator, and no global search. In practice this means spending more time on steps two and three and recording evidence carefully.

The manual method has an advantage for learning. Because every request is browsed and every change is made by hand, the tester understands the application rather than trusting a tool. Later, when automation becomes available, that understanding is what makes the results interpretable.

## Common process failures

A process fails when scope is vague, when mapping is incomplete, when a tool is trusted without validation, or when cleanup is skipped. Each failure has a simple remedy: write the scope down, browse every control, replay every lead, and restore the snapshot.

Another failure is testing too quickly. A tester who changes three values at once cannot explain the result. Slow, deliberate testing with one variable per request is faster in the end because it avoids repeating experiments.

## Background and development

a structured web testing methodology is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. The methodology converts random browsing into a repeatable process with evidence at every stage. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. a structured web testing methodology fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Fill one row of a test log with the request number, the hypothesis, the change, and the observed result.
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

a structured web testing methodology produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. The methodology converts random browsing into a repeatable process with evidence at every stage. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Skipping the mapping phase produces a test that is fast but incomplete. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does a structured web testing methodology answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Attack-Surface-Mapping]], [[Request-Manipulation]], [[Response-Analysis]], and [[Security-Testing-Reports]]. The engagement framework is in `08-Penetration-Testing/`.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Burp testing workflow](https://portswigger.net/burp/documentation/desktop/testing-workflow) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp getting started: setting the target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope) — PortSwigger, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) — OWASP, current. Accessed 2026-11-25.
