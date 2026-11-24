---
title: Burp Match and Replace
aliases:
  - Match-and-Replace
  - Burp Match and Replace Rules
tags:
  - burp-suite
  - proxy
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Match and Replace

> [!info]+ Key idea
>
> Match and replace rules rewrite parts of requests or responses automatically as they pass through Burp. They are useful for applying a change to every message, but they are also a common source of silent contamination.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

A tester sometimes needs the same change on every request. Adding a header, removing a cookie, or replacing a user agent by hand in every message is tedious. A match and replace rule does it once and applies it consistently.

The feature is available in Burp Suite Community Edition. PortSwigger documents match and replace rules under the Proxy tool, including creating rules, creating rules with scripts, and testing rules. Script based rules may depend on edition specific features, so verify before relying on them.

> [!warning+] Authorized lab only
>
> Use rules only against the local lab application. A rule left active can silently alter unrelated traffic in a personal browser profile.

## What a rule contains

A rule has several fields.

The direction says whether it applies to requests or responses.

The match condition specifies what to look for. It can be a literal string or a regular expression. A literal match is safer for beginners.

The replacement value is the text inserted in place of the match.

The match type may target the request line, a header, the body, or a specific parameter.

Enabled controls whether the rule currently runs.

Rules are processed in order, so a later rule may act on the output of an earlier one.

## How rules affect traffic

The diagram shows where rewriting happens.

```mermaid
flowchart TD
    A["Browser sends a request"] --> B["Proxy applies request rules"]
    B --> C["Intercept may pause the modified message"]
    C --> D["Tester may edit further"]
    D --> E["Request is forwarded to the server"]
    E --> F["Server returns a response"]
    F --> G["Proxy applies response rules"]
    G --> H["Browser receives the modified response"]
```

Notice that rules are applied before interception for requests. The message shown in the Intercept tab has already been rewritten. A tester who forgets the rule may interpret the rewritten value as what the browser sent.

## Common uses in a lab

Adding a custom header is a frequent use. For example, a rule can add `X-Lab-Role: user` to every request to see whether the application trusts the header.

Removing a cookie is another. A rule that replaces the Cookie header with an empty value simulates an anonymous user across all requests.

Changing a user agent helps test whether the application behaves differently for a particular client.

Replacing a value in responses helps test client side controls. For example, a rule can change a price displayed in a page before the browser renders it, to see whether the server enforces the real price on submission.

PortSwigger documents a specific access control workflow that spoofs an IP address using match and replace, typically by adding or changing a forwarding header. That technique is legitimate in a lab where the tester controls the application.

## Creating a rule

The workflow is short.

1. Open the Proxy tab and the Match and replace sub tab.
2. Add a new rule.
3. Choose the direction, such as request header.
4. Enter the exact text to match.
5. Enter the replacement text.
6. Leave the rule enabled.
7. Generate a request through the browser.
8. Read the request in HTTP history to confirm the change.

> [!tip]+ Test each rule immediately
>
> Create one rule and verify it with a single request before adding another. Several interacting rules are hard to debug.

## Verification commands

Curl can send a request with the same header to confirm what the application sees.

```bash
# Confirm the application's behaviour with the header added manually
curl -i -H "X-Lab-Role: user" http://127.0.0.1:8080/dashboard

# Confirm baseline behaviour without the header
curl -i http://127.0.0.1:8080/dashboard
```

Compare the two responses. If they differ, the application reads the header. Remember that curl does not use Burp's rules unless routed through the proxy, so add `--proxy http://127.0.0.1:8080` when testing the rule itself.

## Security analysis

Match and replace shows why header trust is dangerous. If an application makes a decision based on a header that the client can add, a tester can change that decision with a rule. The correct defence is to derive identity from the session and to validate forwarding headers at the trust boundary.

Rules also create operational risk. A rule that rewrites an Authorization token can invalidate every request. A response rule that changes a script can break a page without an obvious cause. When a test result seems impossible, inspect the rule list first.

## Edition specific capabilities

Match and replace rules are a Community Edition feature under the Proxy tool. PortSwigger documents them without a Pro only marker. Automatic search across rules is not the same as the global search function, which is a Professional capability. Rules can be saved in a project file, which is a Professional feature, so a Community user must re-enter them after restarting Burp.

## Advanced topics

Regular expression rules allow pattern based replacement. They are powerful and easy to misuse. A pattern that matches too broadly can alter unrelated headers. Beginners should use literal strings.

Response rules can drop a message or replace a status code in some configurations. Confirm the exact capabilities in your version before planning a lab around them.

Rules interact with session handling. A rule that removes a cookie may fight a session handling rule that adds one, producing confusing results. Disable one system while testing the other.

## Common mistakes

The most common error is leaving a rule enabled after the exercise. The second is assuming the browser sent the original value when the Intercept view already shows the rewritten one. The third is using a regular expression that matches more than intended.

## Cleanup

Disable or delete every rule at the end of the exercise, confirm that a normal request passes unchanged, close the lab browser, and restore the virtual machine snapshot.

## Background and development

Burp match and replace rules is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Rules apply a consistent rewrite to every matching message without manual editing. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp match and replace rules fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Add one header rule, send a request, and confirm the rewritten header in HTTP history.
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

Burp match and replace rules produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Rules apply a consistent rewrite to every matching message without manual editing. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A rule left enabled silently changes later tests and produces results no one can explain. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp match and replace rules answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. match and replace rules is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Proxy-Burp]], [[Request-Manipulation]], [[Authorization-Web]], and [[HTTP-Headers]]. Access control theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp match and replace rules](https://portswigger.net/burp/documentation/desktop/tools/proxy/match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Creating match and replace rules](https://portswigger.net/burp/documentation/desktop/tools/proxy/match-and-replace/creating) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Spoofing an IP address using match and replace](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/access-controls/using-match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Access Control Testing](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
