---
title: Request Manipulation in Burp
aliases:
  - Request-Manipulation
  - Editing Requests in Burp
tags:
  - burp-suite
  - web-security
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Request Manipulation in Burp

> [!info]+ Key idea
>
> Request manipulation means changing the method, path, headers, or body of a captured message before it reaches the server. Burp makes this possible in Intercept and Repeater, and every client side restriction is bypassed in the process.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What manipulation means

A browser builds requests according to its own rules and the application's JavaScript. A proxy user is not bound by those rules. Any byte in a request can be changed, added, or removed before the message is forwarded.

This is the practical heart of web security testing. Vulnerabilities are discovered by asking what happens when a value the application trusts is changed. Without manipulation, a tester can only observe the application's intended behaviour.

> [!note+] Authorized lab only
>
> All examples assume a local intentionally vulnerable application. Never manipulate requests to a system you do not own or have written permission to test.

## Where manipulation happens

There are three main places.

Intercept edits a live request while it is paused. The browser waits until Forward is pressed.

Repeater edits a copy of a captured request and sends it on demand. This is the cleanest place for careful experiments.

Match and replace rewrites every matching message automatically. It is useful for applying a change broadly, but it is also easy to forget.

The diagram shows how the same request can be changed in two places.

```mermaid
flowchart TD
    A["Captured request from HTTP history"] --> B["Intercept edit before forwarding"]
    A --> C["Repeater copy edited and resent"]
    C --> D["Modified request reaches the lab server"]
    B --> D
    D --> E["Response returns through Burp"]
    E --> F["Tester compares with the baseline"]
```

## What can be changed

The method can be changed from GET to POST, PUT, DELETE, or OPTIONS. Applications often protect one method and forget another.

The path and query can be altered, including identifiers, file names, and parameters. Adding a parameter that the browser never sends can reveal hidden functionality.

Headers can be added, removed, or rewritten. Common targets include Host, Referer, Origin, Cookie, Authorization, Content-Type, and custom headers such as X-Forwarded-For.

The body can be replaced with a different structure. A form encoded body can become JSON, or a new field can be added.

## Dependent fields

Some values must stay consistent with the rest of the message.

Content-Length must equal the number of bytes in the body. Burp normally updates it when editing in the message editor, but hand written requests do not.

Content-Type must describe the body format. Sending JSON with a form content type may cause the server to parse nothing.

CSRF tokens may be bound to a session or to other values. Changing the request may invalidate them, so a tester should confirm the token is still accepted.

Cookies and session identifiers must match the account being tested. Mixing values from two sessions produces meaningless results.

## A disciplined editing routine

A reliable routine has five habits.

First, keep a baseline. Send the original request to a dedicated Repeater tab and leave it untouched.

Second, change one thing at a time. If the result changes, the cause is known.

Third, record the change. Write down the exact before and after value, not just a description.

Fourth, read the full response. Status, length, headers, and body all matter.

Fifth, replay interesting results. A stable result is evidence; a one time result may be noise.

## Practical examples

Changing a parameter value is the simplest manipulation.

```text
GET /profile?id=1 HTTP/1.1
Host: 127.0.0.1:8081
Cookie: session=demo
Connection: close
```

Change `id=1` to `id=2` in Repeater and resend. If another user's data appears, an access control problem is indicated.

Adding a header tests trust in client supplied information.

```text
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8081
X-Lab-Role: admin
Cookie: session=demo
Connection: close
```

If the response differs, the application reads the header. This is a legitimate lab test because the target is local.

Changing the method tests inconsistent protection.

```text
POST /profile HTTP/1.1
Host: 127.0.0.1:8081
Content-Type: application/x-www-form-urlencoded
Content-Length: 11
Cookie: session=demo
Connection: close

id=2&view=1
```

If the POST returns data that the GET version denied, the authorization rule is incomplete.

## Verification with curl

Curl reproduces the same manipulations.

```bash
# Baseline
curl -i -b lab-jar.txt "http://127.0.0.1:8081/profile?id=1"

# Change only the identifier
curl -i -b lab-jar.txt "http://127.0.0.1:8081/profile?id=2"

# Add a custom header
curl -i -b lab-jar.txt -H "X-Lab-Role: admin" "http://127.0.0.1:8081/dashboard"

# Change the method
curl -i -X PUT -b lab-jar.txt "http://127.0.0.1:8081/profile"
```

All targets are local lab addresses and credentials are dummy. These commands document exactly what was sent, which makes them useful in a report.

## Security analysis

Manipulation proves that the client is untrusted. Every value arriving at the server may have been changed by an attacker. Server side validation, authorization, and output encoding are therefore mandatory.

Common findings that manipulation reveals include access control failures, injection issues, client side control bypass, and method handling mistakes. The vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

Defenders reduce the attack surface by validating every parameter location, rejecting unexpected methods, ignoring client supplied identity headers, and issuing uniform errors.

## Edition specific capabilities

Intercept, Repeater, and match and replace are Community Edition features. PortSwigger's official comparison lists the proxy, history, and essential manual tools in Community. Session handling rules that can update tokens automatically are listed under session settings and should be treated as Professional unless confirmed. The global search function is Pro, so finding a particular request in a large session must be done through history filters in Community.

## Advanced topics

Parameter pollution sends two parameters with the same name. Different components may read different occurrences, which can bypass a check. Test it only in the lab by adding a duplicate field in the raw request.

Content type confusion changes how a server parses a body. JSON and form encodings are handled differently, and some applications accept both inconsistently.

Opaque data should be decoded with Decoder before manipulation. A base64 value may contain a role or an identifier that can be changed directly.

HTTP/2 pseudo headers such as `:method` and `:path` are presented in a readable form by Burp and can be edited, though the wire format differs.

## Common mistakes

The most common error is changing several things at once. The second is forgetting a stale cookie or token. The third is assuming that a browser would never send the edited request; the proxy is exactly what makes that possible. A fourth is leaving a match and replace rule active, which silently rewrites the edited message again.

## Cleanup

Close Repeater tabs, remove match rules, clear the lab browser, and restore the virtual machine snapshot. Redact tokens from any saved requests.

## Background and development

request manipulation in Burp is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Changing a request is how a tester asks what the application does with untrusted input. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. request manipulation in Burp fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Change one identifier in Repeater, resend, and compare the response with the baseline.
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

request manipulation in Burp produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Changing a request is how a tester asks what the application does with untrusted input. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Changing several values at once makes the result impossible to attribute. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does request manipulation in Burp answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. request manipulation is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Request-Interception]], [[Repeater]], [[Match-and-Replace]], and [[Response-Analysis]]. Testing workflow is in [[Web-Security-Testing-Methodology]].

## References

- [Burp: Modifying requests](https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater) — PortSwigger, current. Accessed 2026-11-25.
- [Burp match and replace rules](https://portswigger.net/burp/documentation/desktop/tools/proxy/match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
