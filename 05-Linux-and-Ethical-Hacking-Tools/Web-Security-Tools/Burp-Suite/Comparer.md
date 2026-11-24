---
title: Burp Comparer
aliases:
  - Comparer
  - Burp Comparer Tool
tags:
  - burp-suite
  - analysis
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Comparer

> [!info]+ Key idea
>
> Comparer highlights the differences between two requests, two responses, or two arbitrary pieces of text. It turns a subtle change that is hard to spot by eye into a visible result.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Response analysis often comes down to finding a small difference between two large messages. A single character in an error string or one changed header value can be the whole finding. Comparer does that work mechanically.

The tool is available in Burp Suite Community Edition. PortSwigger's official comparison lists Comparer among the essential tools in Community.

> [!note+] Authorized lab only
>
> Compare data captured from your local lab application only. Redact tokens before copying comparisons into a report.

## Getting messages into Comparer

There are two common paths.

Select two messages in HTTP history, right click each, and send them to Comparer.

Open Comparer and paste two pieces of text directly into the panels.

Once both panels are populated, choose a comparison mode and run it. The result highlights differences in a structured view.

## Comparison modes

Comparer supports two main modes.

Words mode compares text word by word. It is best for HTML and other human readable content, because it ignores differences in whitespace and shows meaningful changes.

Bytes mode compares the underlying bytes. It is best for binary data, exact header comparison, or when encoding differences matter.

Choosing the right mode matters. A bytes comparison of two HTML pages may highlight dozens of differences caused by random tokens, while a words comparison may show the one meaningful string.

## How a comparison works

The diagram shows the flow.

```mermaid
flowchart TD
    A["First message captured from history"] --> B["Comparer panel A"]
    C["Second message captured from history"] --> D["Comparer panel B"]
    B --> E["Choose words or bytes mode"]
    D --> E
    E --> F["Run the comparison"]
    F --> G["Differences are highlighted"]
    G --> H["Interpret the change in context"]
```

The final step cannot be automated. A highlighted difference is only useful when the tester understands why it occurred.

## A practical comparison

Imagine two responses from a profile endpoint. The first is the baseline. The second was produced after changing an identifier.

A words comparison may show that the name changed from one lab user to another. That is a meaningful access control observation. A bytes comparison may show additional differences in a hidden token that changes on every request, which is noise.

A second example compares responses before and after removing a Cookie header. The words comparison may show that the body changed from a dashboard to a login form. The status and length columns in history support the same conclusion.

## Verification commands

The command line diff tool performs a similar job.

```bash
curl -s -b lab-jar.txt "http://127.0.0.1:8080/profile?id=1" -o a.txt
curl -s -b lab-jar.txt "http://127.0.0.1:8080/profile?id=2" -o b.txt
diff -u a.txt b.txt

# Compare only the response headers
curl -s -D - -o /dev/null "http://127.0.0.1:8080/profile?id=1" -o a.h
curl -s -D - -o /dev/null "http://127.0.0.1:8080/profile?id=2" -o b.h
diff -u a.h b.h
```

The `-u` flag prints a unified diff with context. The second pair of commands saves only headers using `-D -`. These commands provide reproducible evidence for a report.

> [!warning]+ Illustrative commands
>
> Paths and parameters depend on your lab application. Confirm that the target is local before running any comparison.

## Security analysis

Comparer supports the validation step of testing. A lead from an automated tool is not a finding until a tester confirms that a controlled change produced a meaningful difference. Comparer makes that confirmation precise.

The tool also helps identify noise. If two identical requests produce different responses, the difference is caused by something that changes on its own, such as a timestamp or a nonce. Recognising noise prevents false findings.

Defenders can use similar reasoning. An application that changes its response in a regular way when a parameter changes may be leaking information. Uniform responses reduce the signal available to an attacker.

## Edition specific capabilities

Comparer is a Community Edition tool. The official comparison lists it among the essential manual tools. The global search function is Professional, so finding two comparable responses in a large session must be done by filtering history manually in Community. Autosaving comparisons in a project file is tied to project files, which are a Professional capability.

## Advanced topics

Comparing requests rather than responses is useful when checking whether a client generated the same message twice. Comparing a request before and after editing confirms exactly what changed.

Comparing headers only avoids noise from dynamic bodies. Burp allows selecting the header section in a message editor before sending to Comparer.

Comparing across sessions requires capturing both messages, which is simpler in Professional with saved project files. In Community, save the two messages to files before closing Burp.

## Common mistakes

A frequent error is comparing messages taken at different times with different cookies. The highlighted difference then reflects session state rather than the tested change. Another is choosing bytes mode for a text difference and getting lost in token noise. A third is treating any highlighted difference as a finding without interpreting it.

## Cleanup

Close comparison tabs, delete saved message files, close the lab browser, and restore the virtual machine snapshot.

## Background and development

Burp Comparer is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Comparer makes a small difference between two large messages visible. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Comparer fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Send two responses to Comparer and choose words mode for readable content.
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

Burp Comparer produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Comparer makes a small difference between two large messages visible. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Bytes mode highlights random token noise and can hide the one meaningful change. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Comparer answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. the Comparer tool is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Response-Analysis]], [[Response-Analysis-Burp]], [[HTTP-Responses]], and [[Security-Testing-Reports]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Comparer documentation](https://portswigger.net/burp/documentation/desktop/tools/comparer) — PortSwigger, current. Accessed 2026-11-25.
- [Burp HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [GNU diffutils manual](https://www.gnu.org/software/diffutils/manual/) — GNU project, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
