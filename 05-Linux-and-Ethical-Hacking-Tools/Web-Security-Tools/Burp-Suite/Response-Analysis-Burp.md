---
title: Response Analysis in Burp
aliases:
  - Response-Analysis-Burp
  - Analysing Responses in Burp
tags:
  - burp-suite
  - analysis
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Response Analysis in Burp

> [!info]+ Key idea
>
> Burp presents every response through shared views and tools. Knowing which view to use, and how to compare two responses, turns a large amount of captured traffic into clear evidence.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Response analysis in Burp is about using the message editor, HTTP history, Comparer, and Repeater together. Each has a role. History provides the list and the length column. The message editor shows the exact message. Comparer highlights differences. Repeater produces controlled new responses.

The general analysis method is in [[Response-Analysis]]. This note focuses on the Burp specific views and workflow.

> [!note+] Authorized lab only
>
> All responses shown in this note come from a local lab application. Redact tokens before copying any message into a report.

## The message views

Burp's message editor offers several views.

The raw view shows exact text. Use it when byte level accuracy matters, such as reading a Set-Cookie header or a hidden error string.

The pretty view formats HTML, JSON, or XML. Use it to understand the structure of a response quickly.

The hex view shows bytes. Use it for binary files or unusual encodings.

For HTTP/2 traffic, Burp presents messages in a readable form even though the wire format is binary. Confirm exact behaviour in your version.

The Inspector panel presents details in a structured form and can support modifying requests. Its availability should be confirmed in your edition.

## The history columns as triage

HTTP history shows status and length for each response. These two columns are the fastest way to find interesting messages.

Sort by length to find outliers. A response that differs greatly from its neighbours deserves attention, but read it before deciding what it means. Error pages are often longer than success pages.

Sort by status to group 302 redirects or 500 errors. A cluster of 500 responses after a parameter change may indicate that the input reached a fragile code path.

> [!warning]+ Length is a hint only
>
> Random tokens and timestamps change response length. Establish which parts of a response are stable before treating a length difference as evidence.

## Comparison workflow

A structured comparison follows a short script.

1. Capture a baseline response in HTTP history.
2. Send the request to Repeater.
3. Change one field and send.
4. Note the status and length in Repeater.
5. Send both messages to Comparer.
6. Choose words mode for text or bytes mode for exact comparison.
7. Read the highlighted difference.
8. Replay the interesting request again to confirm it is stable.

Comparer is a Community Edition tool. See [[Comparer]] for more detail.

## Reading headers in a response

Some of the most important evidence lives in headers rather than the body.

Set-Cookie shows session creation or rotation. Read the attributes as well as the value.

Location shows a redirect target. If it contains user input, an open redirect may exist.

Content-Type determines how the browser interprets the body. A mismatch can matter for script execution.

Strict-Transport-Security, Content-Security-Policy, and X-Frame-Options show browser defences. A missing header is a configuration observation.

Vary affects caching. A missing Vary: Origin can cause cached CORS responses to be reused incorrectly.

## Practical example

A login test produces four responses in history.

The login page returns 200 with a form. A valid login returns 302 with a Location header and a Set-Cookie header. The dashboard request with the new cookie returns 200. An invalid login returns 200 with an error page.

A tester selects the valid and invalid login responses and sends them to Comparer. Words mode highlights the error message and the difference in headers. The tester records that the session token was issued only on success.

Next the tester removes the cookie in Repeater and sends the dashboard request again. A 302 back to login confirms that the token is required.

## Verification commands

Curl confirms the same observations.

```bash
# Capture two responses for comparison
curl -s -i "http://127.0.0.1:8081/profile?id=1" -o resp-a.txt
curl -s -i "http://127.0.0.1:8081/profile?id=2" -o resp-b.txt
diff -u resp-a.txt resp-b.txt
```

Including headers with `-i` makes the diff cover both header and body changes. The target is a local lab address.

## Security analysis

Response analysis is where leads become findings. A potential vulnerability must be confirmed by a meaningful difference after a controlled change. If the difference is caused by a token that changes on every request, it is noise. If it is caused by the tested parameter, it is evidence.

Defenders benefit from the same discipline. Uniform errors, stable responses, and consistent headers reduce the information an attacker can gather.

## Edition specific capabilities

HTTP history, Repeater, Comparer, and the message editor are Community Edition features. The global search function is Professional, so searching all responses for a marker must be done through history filters in Community. The web vulnerability scanner is Pro. Tools such as Logger and Organizer appear in the documentation but should be treated as Professional unless confirmed in your installation.

## Advanced topics

Blind tests rely on timing or external callbacks. Burp does not show timing as a prominent history column in every version, so a stopwatch or curl may be needed. Collaborator provides callbacks in Professional; a local listener is a Community alternative for lab work.

Streaming responses may never appear complete in the editor. Check the Content-Type before assuming a hang.

Compressed bodies are usually decompressed for display. Confirm whether reported lengths are compressed or decoded before comparing them with command line results.

## Common mistakes

A common error is comparing responses from different browser states. The difference is then caused by a cookie rather than the parameter. Another is using bytes mode on a page with random tokens. A third is treating a 200 status as proof of success without reading the body.

## Cleanup

Close Repeater tabs, delete saved response files, clear the lab browser, and restore the virtual machine snapshot. Redact tokens.

## Background and development

response analysis in Burp is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Response analysis turns captured messages into observations that support a finding. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. response analysis in Burp fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Send a baseline and a modified response to Comparer and read the highlighted difference.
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

response analysis in Burp produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Response analysis turns captured messages into observations that support a finding. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A difference caused by a changing token is noise rather than evidence. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does response analysis in Burp answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. response analysis is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[HTTP-History]], [[Comparer]], [[Response-Analysis]], and [[Security-Testing-Reports]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Comparer](https://portswigger.net/burp/documentation/desktop/tools/comparer) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
