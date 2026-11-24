---
title: Burp Intruder
aliases:
  - Intruder
  - Burp Intruder Tool
tags:
  - burp-suite
  - fuzzing
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Intruder

> [!info]+ Key idea
>
> Intruder automates substitution of values into a request template. Community Edition provides a deliberately slow demo version, while Professional provides the full multi threaded tool with advanced payload handling.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Intruder answers questions that require many similar requests. If a tester wants to try fifty candidate values for a parameter, sending each by hand in Repeater is slow. Intruder takes a template, marks positions where values change, and sends one request per payload.

The tool is included in Community Edition in a demo form. PortSwigger's official comparison describes it as Burp Intruder with the note demo, and describes the full version as a Professional capability for orchestrating custom attacks.

> [!warning+] Rate discipline in the lab
>
> Even against your own lab, keep attacks small and slow. A large wordlist can overwhelm a small application, trigger lockouts, or produce misleading error pages. The Community demo rate is intentionally low and is useful for learning restraint.

## The four tabs

A typical Intruder session has four stages shown as tabs.

Target specifies the host and port of the destination. These are usually filled automatically when a request is sent from history.

Positions shows the request template with markers around the parts that will change. Burp inserts payload markers automatically around parameter values, and the tester can add or remove them.

Payloads defines the values to substitute, one or more payload sets, and any processing rules.

Settings controls request headers, request engine behaviour, attack results, and error handling. The full set of options is larger in Professional.

## Attack types

The attack type decides how multiple payload sets are combined. The full set of attack types is a Professional feature, but the concepts are worth understanding.

Sniper uses one payload set and places one payload at a time into each marked position, leaving the others at their original values. It is the simplest and safest starting point.

Battering ram uses one payload set and puts the same value into every position at once.

Pitchfork uses several payload sets and moves through them together, pairing the first value of each set, then the second, and so on.

Cluster bomb uses several payload sets and tries every combination. This generates many requests and should be used with great care.

> [!warning]+ Verify available attack types
>
> The Community demo Intruder is heavily restricted, including limits on concurrency and payload options. Confirm which attack types your installation offers before designing a lab exercise. Do not assume that cluster bomb or multiple payload sets are available in Community.

## Payloads and processing

A payload set is a list of values. Simple lists can be typed directly. Larger lists come from files. Payload processing rules can encode, hash, prefix, or suffix each value before it is sent.

Useful processing steps include URL encoding, base64 encoding, adding a prefix, and appending a suffix. A tester should understand each step before enabling it, because an unexpected transformation changes what the application receives.

Payload encoding controls whether Burp URL encodes the final value. This matters when a payload contains special characters.

## How a request moves through Intruder

The diagram shows the transformation loop.

```mermaid
flowchart TD
    A["Template copied from history"] --> B["Payload positions marked"]
    B --> C["Payload set supplies a value"]
    C --> D["Burp builds a request"]
    D --> E["Request is sent to the lab server"]
    E --> F["Response is recorded"]
    F --> G{"More payloads remain"}
    G -->|yes| C
    G -->|no| H["Tester analyses the result table"]
```

Each generated request is independent. There is no browser involved, so JavaScript state and client side validation are irrelevant.

## A safe lab workflow

1. Capture a request in HTTP history and send it to Intruder.
2. Confirm the target host and port are the lab application.
3. In Positions, clear all markers and mark only the one parameter under test.
4. In Payloads, load a short list of five to ten values.
5. In Settings, keep the request rate low.
6. Start the attack and watch the first few requests in HTTP history.
7. Stop the attack if responses become anomalous.
8. Analyse results by status, length, and response content.
9. Replay any interesting request in Repeater to confirm manually.

The last step is essential. Intruder produces leads, not findings.

## Reading results

The results table shows one row per request with the payload, status code, response length, and timing where available.

Sort by length to find outliers. Sort by status to group errors. Click a row to read the full response.

A length that differs by a small amount may still be important, such as a single changed character in a message. A length that differs greatly may simply be an error page. Read the body.

Timing differences matter in blind tests but can also be caused by a busy lab machine. Confirm a timing based lead by repeating the request.

## Verification commands

A short shell loop reproduces a small fuzz test.

```bash
for value in 1 2 3 4 5; do
  code=$(curl -s -o /dev/null -w "%{http_code}" -b lab-jar.txt "http://127.0.0.1:8080/profile?id=$value")
  size=$(curl -s -b lab-jar.txt "http://127.0.0.1:8080/profile?id=$value" | wc -c)
  echo "id=$value status=$code bytes=$size"
done
```

The loop sends five requests to a local lab endpoint and prints the status and size for each. It is deliberately small. The `wc -c` command counts bytes. This command is a verification aid, not a substitute for careful analysis.

## Security analysis

Intruder demonstrates why rate limiting matters. An application that allows unlimited requests can be enumerated or brute forced. Defences include rate limits, account lockout with care, progressive delay, and multi factor authentication.

The tool also shows why uniform responses matter. If valid and invalid usernames produce different lengths, enumeration is trivial. Uniform error pages reduce the signal.

Testers must keep attacks within scope. A payload list that contains real usernames or passwords from other sources is unacceptable. Use generated values for lab work.

## Edition specific capabilities

Community Edition provides a demo Intruder with a slow request rate and restricted options. Professional provides the full version with multiple threads, resource pools, advanced payload types, and more attack types. The official comparison explicitly states this distinction. Scanning and Collaborator are Pro only, so a Community tester cannot combine an Intruder attack with an out of band callback through Burp. Always state the edition in a lab report.

## Advanced topics

Resource pools manage concurrency between attacks and scans and are a Professional feature. Payload processing chains allow several transformations in sequence. Grep match rules highlight responses containing a marker. Recursion and nested attacks belong to advanced usage and are not needed for a beginner lab.

## Common mistakes

The most common error is leaving default payload markers in place and fuzzing a cookie or CSRF token unintentionally. The second is using a wordlist that is far too large. The third is trusting the result table without replaying an interesting request. A fourth is forgetting that the Community demo is slow and assuming the tool is broken.

## Cleanup

Delete payload lists containing sensitive values, clear result tabs, close the lab browser, and restore the virtual machine snapshot.

## History and design intent

Intruder was created to automate the repetitive part of manual testing: sending a request many times with one value changed. The design keeps a single template and replaces marked positions with payloads. That simplicity is why the tool has remained central even as Burp added a full scanner.

The Community version is deliberately limited. PortSwigger describes it as a demo with a slow request rate. This is not a defect. It reflects the edition boundary that separates the manual toolkit from the professional automation toolkit. A beginner benefits from the limit because it enforces small, thoughtful attacks.

## Payload position strategy

Choosing positions is the most important configuration step. A beginner should clear all automatic markers and mark exactly one parameter. Automatic markers often include cookies and tokens, which should not be fuzzed in a first exercise.

If two positions are needed, decide whether the values are independent or paired. Independent values call for a sniper style approach, while paired values call for a pitchfork style approach. The full set of attack types is a Professional feature, so confirm what your edition supports.

A position that contains a CSRF token will usually produce failures because the token must match the session. Exclude it unless the test is specifically about token validation.

## Paylist sources

Payload lists can be typed, loaded from a file, or generated by rules. For a lab, a short list of five to twenty carefully chosen values is enough. Long wordlists belong in a controlled password audit, not in a first web exercise.

Never load a list of real usernames or passwords from an external source. Use generated values or the dummy accounts supplied with the lab application. The learning plan forbids leaked credential databases.

Payload processing rules transform each value before sending. URL encoding, prefixing, and suffixing are common. Each rule should be verified with a single request before starting the full attack.

## Reading results carefully

The result table is a triage tool. Sort by length to find outliers and by status to group errors. Click a row to read the full response.

A single outlier may be meaningful or may be noise. Replay the exact request in Repeater and confirm the result twice. Look at the body, not only the length.

Timing columns are useful for blind tests but noisy on a shared machine. A timing lead should be confirmed with a control request that should not cause a delay.

## Safety and rate control

An Intruder attack sends many requests. In a lab, keep the count low and the rate gentle. A small vulnerable application can be overwhelmed, and the resulting errors look like findings.

Stop an attack if the application becomes unresponsive or if responses change in an unexpected way, such as a sudden 429 status. Restore the snapshot if state changed.

## Edition boundaries in detail

Community provides the demo Intruder. Professional provides the full version with multiple threads, resource pools, advanced payload types, and more attack modes. The official comparison states this explicitly. Scanning and Collaborator are also Professional, so a Community tester cannot automatically follow up a fuzz result with an out of band check.

## Background and development

Burp Intruder is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Intruder automates substitution of values into a request template. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp Intruder fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Mark one parameter, load a short list, run the attack, and replay the outlier in Repeater.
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

Burp Intruder produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Intruder automates substitution of values into a request template. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A large wordlist against a small lab application produces errors that look like findings. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp Intruder answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Repeater]], [[Authentication-Web]], [[Automation-Burp]], and [[Web-Security-Testing-Methodology]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Intruder documentation](https://portswigger.net/burp/documentation/desktop/tools/intruder) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Intruder: configuring attacks](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Brute Force Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/04-Testing_for_Brute_Force) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
