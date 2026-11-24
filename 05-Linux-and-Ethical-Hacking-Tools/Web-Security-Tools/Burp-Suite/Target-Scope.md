---
title: Burp Target Scope
aliases:
  - Target-Scope
  - Burp Scope
tags:
  - burp-suite
  - configuration
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Target Scope

> [!info]+ Key idea
>
> Target scope defines which hosts and URLs Burp treats as in scope. It controls highlighting and limits automated tools, so setting it correctly is the first safety step in any test.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Scope is a boundary. It tells Burp which targets belong to the engagement and which do not. Correct scoping prevents an accidental scan of an unrelated host and makes a large HTTP history easier to read.

PortSwigger's getting started guide includes setting the target scope as step four of the basic workflow, which indicates it is available in both desktop editions. The official comparison lists automatic crawling as a Professional feature, but the scope setting itself is part of the shared configuration.

> [!warning+] Authorized lab only
>
> Set the scope to your local lab host before browsing. Never leave the scope broad enough to include personal sites, because a configured browser will send everything through the proxy.

## What a scope rule contains

A scope rule is defined by an include or exclude filter. It can specify a host, a port, a URL path, or a protocol. Include rules say what is in scope. Exclude rules remove specific items from the included set.

A beginner lab rule is simple: include the lab hostname and port, such as `127.0.0.1:8080`, and exclude nothing else. If the lab uses a local name such as `lab.local`, include both the name and its address.

> [!warning]+ Illustrative addresses
>
> The address 127.0.0.1:8080 is an example. Confirm the actual host and port of your lab application before writing the rule.

## How scope affects Burp

Scope has several effects.

It marks in scope entries in HTTP history and the site map, usually with a distinct colour or icon.

It controls which requests automated tools are allowed to test. A scanner should not leave scope.

It may control what is captured or displayed, depending on configuration. Traffic to out of scope hosts can still pass through the proxy, so scope is not a complete barrier.

The diagram shows where scope sits.

```mermaid
flowchart TD
    A["Request passes through the proxy"] --> B{"Matches the scope rules"}
    B -->|yes| C["Marked as in scope"]
    B -->|no| D["Marked as out of scope"]
    C --> E["Available to automated tools"]
    D --> F["Excluded from automated tools"]
    E --> G["Recorded in history either way"]
    F --> G
```

The last node matters. Out of scope traffic is still recorded. Dedicated browser profiles are therefore necessary even with a narrow scope.

## Setting the scope

The workflow is short.

1. Open the Target tab and the Scope sub tab, or the project settings for scope.
2. Add an include rule for the lab host and port.
3. Add exclude rules only when you need to remove a specific path.
4. Confirm that the rule list shows exactly what you intend.
5. Browse the lab application.
6. In HTTP history, confirm that lab requests are marked in scope.
7. Confirm that any unrelated traffic is marked out of scope.

## Practical verification

A curl request through the proxy can confirm scoping.

```bash
# Generate an in scope request
curl -s --proxy http://127.0.0.1:8080 "http://127.0.0.1:8081/index.html" -o /dev/null

# Generate a request to a different local port
curl -s --proxy http://127.0.0.1:8080 "http://127.0.0.1:9999/" -o /dev/null
```

After running these, check HTTP history. Only the first should be in scope if the rule names port 8081. The second still appears but should be marked out of scope.

## Security analysis

Scope is a safety control, not a technical defence. It depends on the tester writing the rule correctly. A typo in a hostname can include an unrelated system. A wildcard that is too broad can include a whole network.

The main risk is automated tooling. A scan with a bad scope can send active payloads to a system outside the engagement. Always read the scope summary before starting a scan.

Defensive relevance is limited, but the principle generalises. Systems that accept requests should enforce their own authorization rather than relying on a client to restrict where requests go.

## Edition specific capabilities

Scope configuration is available in both desktop editions; PortSwigger's getting started workflow includes it as a general step. Automated crawling and scanning that consume the scope are Professional features. In Community Edition, scope mainly affects display and highlighting, so a tester must still exercise discipline when browsing. The global search function is also Professional, so finding out of scope entries manually may be needed.

## Advanced topics

Advanced scope rules can target a specific path prefix, which is useful when only part of an application is authorised. Excluding logout or password change paths protects against accidental state changes during a scan.

Scope interacts with virtual hosts. A single address may host several applications selected by the Host header. Include rules may need to account for hostnames rather than addresses only.

Scope interacts with redirects. A redirect from an in scope page to an out of scope host should not be followed by automated tools, but the request may still appear in history.

## Common mistakes

A common error is assuming out of scope traffic is not captured. It is. Another is writing a rule with a hostname that does not match the browser's address, so everything appears out of scope. A third is leaving a broad rule from a previous engagement in place on a shared machine.

## Cleanup

Remove lab scope rules at the end of the course, close the lab browser, and restore the virtual machine snapshot. If the machine is shared with Professional scans, confirm no saved project retains the scope.

## Background and development

Burp target scope is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Scope defines the boundary that keeps automated tools inside the authorised lab. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp target scope fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Add an include rule for the lab host and confirm that in scope entries are marked in history.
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

Burp target scope produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Scope defines the boundary that keeps automated tools inside the authorised lab. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Out of scope traffic is still captured, so scope does not replace a dedicated browser profile. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp target scope answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. target scope is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Site-Map]], [[Scanner-Burp]], [[Proxy-Burp]], and [[Web-Security-Testing-Methodology]]. Engagement boundaries are in `08-Penetration-Testing/`.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp: Setting the target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Target scope](https://portswigger.net/burp/documentation/desktop/tools/target/scope) — PortSwigger, current. Accessed 2026-11-25.
- [Burp project settings: scope](https://portswigger.net/burp/documentation/desktop/settings/project/scope) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger testing workflow: setting the test scope](https://portswigger.net/burp/documentation/desktop/testing-workflow/test-scope) — PortSwigger, current. Accessed 2026-11-25.
