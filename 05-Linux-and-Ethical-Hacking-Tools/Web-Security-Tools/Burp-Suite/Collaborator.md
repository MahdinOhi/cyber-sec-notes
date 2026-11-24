---
title: Burp Collaborator
aliases:
  - Collaborator
  - Burp Collaborator OAST
tags:
  - burp-suite
  - oast
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Collaborator

> [!info]+ Key idea
>
> Burp Collaborator is an out of band application security testing service that records interactions with a unique external address. It is used to confirm vulnerabilities where the application does not return a direct response.

> [!warning]+ Professional only
>
> Burp Collaborator is a Professional feature. PortSwigger's official comparison lists auto and manual out of band security testing under Collaborator as a Professional capability, and the documentation marks the tool Pro only. It is not available in Community Edition.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Some vulnerabilities cannot be confirmed from the immediate response. A blind server side request forgery may cause the server to fetch a URL without showing the result. A blind injection may trigger a delay or an outbound connection. Collaborator provides a unique hostname that the tester can place in a request. If the target interacts with that hostname, Collaborator records the interaction.

This class of testing is called out of band application security testing, often shortened to OAST. It is different from a time based test, which relies on a delay in the response.

> [!note+] Authorized lab only
>
> Only use Collaborator against a local application you control. Although the service is external to your lab, the interaction is triggered by your own target. Never use it to probe third party systems.

## How it works

Burp generates unique interaction identifiers. Each identifier corresponds to a subdomain under a Collaborator domain controlled by PortSwigger. When a request containing that identifier reaches the lab application and causes it to make a network call, the call arrives at the Collaborator server. Burp polls that server and displays the interaction.

The diagram shows the path.

```mermaid
flowchart TD
    A["Tester places a unique Collaborator hostname in a request"] --> B["Lab application receives the request"]
    B --> C["Application makes an outbound interaction"]
    C --> D["Collaborator server records it"]
    D --> E["Burp polls the server"]
    E --> F["Interaction appears in the Collaborator tab"]
```

The key point is step C. The tester sees evidence of a server side action that the browser never displayed.

## Typical uses

Blind server side request forgery is the classic case. A tester replaces a URL parameter with the Collaborator hostname. If an HTTP request or DNS lookup arrives, the application fetched the address.

Blind cross site scripting can be confirmed when a payload executes in another context and causes a callback.

Blind injection can sometimes be confirmed with a payload that triggers an outbound connection rather than a delay.

Out of band interactions also help test asynchronous behaviour, where the response returns before the vulnerable action happens.

## Workflow in the lab

1. Confirm that your edition is Professional and that Collaborator is available.
2. Open the Collaborator tab and generate a unique payload if needed.
3. Copy the hostname.
4. Place it into a parameter in Repeater, such as a URL or callback field.
5. Send the request to the local lab application.
6. Poll for interactions in the Collaborator tab.
7. Read the interaction type, such as DNS or HTTP.
8. Validate the finding by repeating the test with a different unique identifier.

The last step matters. An interaction proves that the application reached out, but the tester must confirm that the behaviour is caused by the tested parameter rather than by background activity.

## Reading interactions

Collaborator reports the type of interaction and its time. A DNS lookup shows that the application resolved the hostname. An HTTP request shows that it made a web request, often including the path and headers.

Match the interaction time with the request time. A close match supports the hypothesis. An interaction long after the test may be from a scheduled job or another process.

> [!warning]+ Interpret carefully
>
> An interaction does not automatically prove a vulnerability. It proves network activity. Confirm that the activity is caused by your input and that it has a meaningful impact.

## Community alternatives in a lab

Community Edition has no Collaborator. A learner can still study the concept with a local listener on an isolated network. Start a simple HTTP listener on a second lab virtual machine, place its address in the request, and check the listener log.

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

This starts a basic HTTP server that logs incoming requests to the terminal. Use it only on an isolated host-only network. Stop it after the exercise.

```text
127.0.0.1 - - [25/Nov/2026 10:00:00] "GET /test HTTP/1.1" 404 -
```

The line above is illustrative output showing the form of a log entry, not a captured result. Record what your own listener prints.

This local method lacks the unique identifier isolation and polling features of Collaborator, but it teaches the underlying idea.

## Security analysis

Out of band testing is powerful because it bypasses response filtering. An application that hides errors may still make a network call. Detection on the defender side means monitoring outbound connections from web servers to unexpected hosts. Egress filtering is a strong mitigation: a server that should not make arbitrary outbound requests should be blocked from doing so.

The vulnerability classes that Collaborator confirms are documented in `07-Web-Security/ (see 07-Web-Security/README.md)`, especially blind server side request forgery and blind injection.

## Edition specific capabilities

Collaborator is Pro only in current versions. The official comparison lists auto and manual OAST testing under Collaborator as Professional. The documentation marks the tool Pro only and includes settings under project settings. Project settings that persist between sessions are also tied to saved project files, a Pro feature. A Community lab must use a local listener instead.

## Advanced topics

Collaborator can be used manually or automatically by the scanner. Automatic OAST is part of Professional scanning and therefore unavailable in Community.

Unique identifiers prevent confusion when several testers or several tests run at once. Each payload should be distinct.

Polling interval and Collaborator server configuration are documented under settings. In an engagement with strict data handling rules, the use of an external service may be restricted, and a private Collaborator server may be required.

## Common mistakes

The most common error is assuming that any interaction proves a vulnerability. The second is using the same identifier for several tests, which makes attribution impossible. A third is placing the hostname in a parameter the application never uses.

## Cleanup

Stop any local listener, close Repeater tabs containing identifiers, close the lab browser, and restore the virtual machine snapshot. Do not paste live identifiers into a shared report without redacting them.

## Background and development

Burp Collaborator is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Collaborator reveals server side interactions that never appear in the immediate response. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Collaborator fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Place a unique identifier in a lab request and read any interaction recorded in the tool.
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

Burp Collaborator produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Collaborator reveals server side interactions that never appear in the immediate response. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

An interaction proves network activity, not a vulnerability, until it is attributed to the tested input. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Collaborator answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. out of band testing is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Scanner-Burp]], [[API-Testing-Burp]], [[Response-Analysis]], and [[Automation-Burp]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Collaborator documentation](https://portswigger.net/burp/documentation/desktop/tools/collaborator) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Collaborator: Getting started](https://portswigger.net/burp/documentation/desktop/tools/collaborator/getting-started) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Blind SSRF](https://portswigger.net/web-security/ssrf/blind) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Python http.server documentation](https://docs.python.org/3/library/http.server.html) — Python Software Foundation, current. Accessed 2026-11-25.
