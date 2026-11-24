---
title: Burp Repeater
aliases:
  - Repeater
  - Burp Repeater Tool
tags:
  - burp-suite
  - web-security
  - tools
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Repeater

> [!info]+ Key idea
>
> Repeater keeps an editable copy of a request and sends it on demand. It is the main tool for careful manual testing, because it removes the browser from the loop and lets one change be tested at a time.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Repeater lets a tester take a captured request, modify any part of it, and resend it repeatedly. Each tab holds one request and its most recent response. The tester can compare the result with the original message and with other tabs.

The tool is available in Burp Suite Community Edition. PortSwigger's official comparison lists Repeater among the essential tools in Community.

> [!note+] Authorized lab only
>
> All examples use a local intentionally vulnerable application on an isolated network. Use dummy credentials and avoid state changing requests unless you can restore the lab.

## Getting a request into Repeater

The usual path starts in HTTP history or the intercept view.

1. Find a request in HTTP history.
2. Right click it and choose Send to Repeater, or press the appropriate keyboard shortcut.
3. A new tab opens containing a copy of the request.
4. Press Send to obtain a fresh response.

The copy behaviour matters. Editing a Repeater request does not change the original entry in HTTP history. This is useful because the original remains as a baseline.

## The interface

A Repeater tab has several areas.

The request pane shows the message with a method and URL field at the top. The raw view allows direct editing of the request line, headers, and body. Other views format structured content.

The response pane shows the server's answer, with status and length shown near the top.

The Send button transmits the request. The response replaces the previous one in that tab.

Tabs can be renamed and grouped, which helps when many requests are under test. PortSwigger documents tab groups and sending grouped requests. Availability should be confirmed in your version, but multiple tabs are a long standing feature.

## How a request moves through Repeater

The diagram shows the loop.

```mermaid
flowchart TD
    A["Request copied from history or intercept"] --> B["Repeater tab holds an editable copy"]
    B --> C["Tester edits one field"]
    C --> D["Send forwards the request to the target"]
    D --> E["Server processes the request"]
    E --> F["Response appears in the response pane"]
    F --> G["Tester compares with baseline"]
    G --> C
```

Unlike intercepted requests, a Repeater request does not originate from the browser. There is no JavaScript state to preserve, which is why Repeater is the cleaner tool for controlled experiments.

## Editing technique

A reliable technique has four rules.

Keep a baseline tab untouched. Use it as the reference point for every comparison.

Change one thing per send. If you change a parameter and a cookie together, the result cannot be attributed.

Watch dependent fields. Burp usually recalculates Content-Length when the body changes, but confirm when using unusual content types.

Record each result. Note the status, length, and a short description of the body before moving to the next test.

## Practical example

Assume a local lab application with a profile endpoint.

Send the original request to Repeater and press Send. Record a 200 status and a body containing the user's name.

Create a second tab with the same request and change the identifier in the path from 1 to 2. Send it. If another user's name appears, record the observation as a possible access control issue.

Create a third tab and remove the Cookie header. Send it. A redirect to the login page confirms that the session is required.

Create a fourth tab and change the method from GET to POST while leaving the identifier in the path. Send it. If the response is unchanged or different in an informative way, record it.

Each tab is independent, so the baseline remains available throughout.

## Verification commands

The equivalent command line tests are straightforward.

```bash
# Baseline request
curl -i -b lab-jar.txt "http://127.0.0.1:8080/profile?id=1"

# Change only the identifier
curl -i -b lab-jar.txt "http://127.0.0.1:8080/profile?id=2"

# Remove the cookie
curl -i "http://127.0.0.1:8080/profile?id=1"

# Compare two saved responses
curl -s -b lab-jar.txt "http://127.0.0.1:8080/profile?id=1" -o base.txt
curl -s -b lab-jar.txt "http://127.0.0.1:8080/profile?id=2" -o test.txt
diff -u base.txt test.txt
```

These commands mirror the Repeater tabs and provide reproducible evidence for a report.

## Security analysis

Repeater demonstrates that authentication state is carried in the request, not in the browser. Any request captured while logged in can be replayed later from Repeater. This is why logout must invalidate the session on the server, and why tokens should expire.

The tool also shows why client side controls fail. A value that the browser would not allow can be typed directly into the request.

Testers must handle the evidence carefully. Saved tabs may contain tokens. In Professional, project files preserve them on disk. In Community, they disappear when Burp closes, which is another reason to write notes explicitly.

## Edition specific capabilities

Repeater is a Community Edition tool. The official comparison lists it among the essential manual tools. PortSwigger documents additional features such as custom actions and Burp AI integration in Repeater; treat these as version and edition dependent and verify before relying on them in a lab. The global search function is Professional, so finding a particular request across a large session must be done from history manually in Community.

## Advanced topics

Sending grouped requests lets a tester submit several tabs as a batch. This is documented in the official Repeater documentation. It is useful for testing sequences, such as a state change followed by a verification request.

Session handling rules can update tokens automatically before each send. They are listed under session settings and should be treated as a Professional capability unless verified in your installation.

Repeater can also handle WebSocket messages after the handshake, with a separate editing model. This is an advanced topic in the official documentation.

## Common mistakes

The most common error is editing the baseline tab and losing the reference. The second is resending a state changing request many times without realising that the application changed each time. The third is assuming that the response pane always shows the newest data when a request failed to send; check the status and any error message.

## Cleanup

Close Repeater tabs containing tokens, clear saved comparison files, close the lab browser, and restore the virtual machine snapshot.

## History and design intent

Repeater was designed to remove the browser from the testing loop. In early testing workflows, a tester had to resubmit a form in the browser for every variation, which was slow and depended on the browser's state. Repeater changed that by storing a copy of a message and sending it directly. The design intent is careful comparison: one hypothesis, one change, one response.

That intent explains the interface. A tab holds one request and its latest response. There is no navigation, no JavaScript, and no rendering. The tester sees exactly what the application received and returned.

## Tab management

Multiple tabs are the normal way to organise work. A useful scheme is to keep one baseline tab untouched and create a new tab for each hypothesis. Name tabs clearly, for example baseline, id2, no-cookie, and method-post.

Tab groups help when testing a large application. PortSwigger documents managing tab groups and sending grouped requests. Availability should be confirmed in your version, but the basic practice of named tabs works everywhere.

Closing a tab loses its request. If a test is important, save the request to a file or record it in notes before closing.

## Repeater compared with other tools

Repeater and Intruder both send modified requests, but they serve different purposes. Repeater is for one request at a time with careful attention. Intruder is for many values with automated substitution. A good workflow uses Repeater first to understand the request and Intruder only after the template is understood.

Repeater and Intercept also differ. Intercept pauses a live browser request before it reaches the server. Repeater sends a stored copy on demand. Use Intercept to capture a genuine request and Repeater for the detailed experiments.

Repeater and curl overlap in capability, but Repeater keeps the message and response together in a session, while curl produces output that must be saved manually. Use curl for reproducible commands in a report.

## Practical limitations

Repeater does not maintain browser state. A token generated by JavaScript immediately before submission will be stale in a stored copy. If a request fails for that reason, capture a fresh one through Intercept.

Repeater does not follow redirects automatically in the way a browser does. The response shows the redirect. To test the destination, copy the Location path into a new request.

Repeater sends requests in sequence. It is not a load testing tool. Keep the number of sends reasonable in a lab.

## Verification and evidence

After an interesting result, send the request again to confirm it is stable. A result that changes between two identical sends is probably caused by a rotating token or background activity.

Save the baseline and test requests with descriptive names. Record the status, length, and a short interpretation in a table. These artefacts become the evidence section of a report.

Redact cookies and tokens before sharing saved requests. A token pasted into a report may still be usable.

## Background and development

Burp Repeater is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Repeater provides a controlled environment for changing one value at a time. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Repeater fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Create a baseline tab and a second tab with a single changed parameter, then compare responses.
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

Burp Repeater produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Repeater provides a controlled environment for changing one value at a time. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Editing the baseline tab destroys the reference point for every later comparison. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Repeater answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Request-Manipulation]], [[Response-Analysis]], [[Intruder]], and [[HTTP-History]]. Testing workflow is in [[Web-Security-Testing-Methodology]].

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Reissuing HTTP requests](https://portswigger.net/burp/documentation/desktop/getting-started/reissuing-http-requests) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
