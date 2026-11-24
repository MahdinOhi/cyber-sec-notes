---
title: Automating Burp Suite Workflows
aliases:
  - Automation-Burp
  - Burp Automation
tags:
  - burp-suite
  - automation
  - web-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Automating Burp Suite Workflows

> [!info]+ Key idea
>
> Automation in Burp ranges from built in features such as match and replace and Intruder to scripts that parse saved traffic. The right level is the smallest one that removes repetition without losing control of what is sent.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Why automate

Manual testing is precise but slow. A task that must be repeated hundreds of times, such as trying every identifier in a range, is better handled by a tool. Automation also improves reproducibility: a scripted request can be pasted into a report and replayed later.

The risk is scale. An automated request loop can generate a great deal of traffic, change application state, and produce results that no one has validated. The guiding rule is to automate the repetitive part and keep the judgement manual.

> [!warning+] Authorized lab only
>
> Automate only against the local lab application. Keep request rates low and validate any interesting result by hand. Never automate against a system you do not own.

## Levels of automation

Burp offers several levels.

Match and replace rules apply a change to every message automatically. They are a Community feature.

Intruder substitutes payloads into a template. Community provides a slow demo; Professional provides the full tool.

Session handling rules maintain tokens automatically. They are listed under session settings and should be treated as Professional unless confirmed.

Extensions and Bambdas add custom logic inside Burp. Current edition comparisons describe BApp extensions as Pro exclusive.

The REST API lets external scripts interact with Burp. It is configured in Suite settings and its exact capabilities should be verified in your edition.

External scripts can parse saved requests or generate curl commands. This approach works in every edition because it does not depend on Burp internals.

## Intruder as the first automation step

For a beginner, Intruder is the main automation tool.

1. Capture a request in HTTP history.
2. Send it to Intruder.
3. Mark only the parameter under test.
4. Load a short payload list.
5. Keep the rate low.
6. Run the attack and review results.
7. Replay interesting requests in Repeater.

The Community demo is deliberately slow, which is useful for learning. The full Professional version offers multiple threads, resource pools, and advanced payload types. See [[Intruder]].

## Script based automation

A Python script with the requests library can reproduce a small set of requests.

```python
import requests

base = "http://127.0.0.1:8081/profile"
for identifier in range(1, 6):
    response = requests.get(base, params={"id": identifier})
    print(identifier, response.status_code, len(response.content))
```

The script sends five requests to a local lab endpoint and prints the status and body length. It is deliberately small and easy to read. The results should be confirmed manually before any conclusion is drawn.

A shell loop with curl achieves the same result.

```bash
for id in 1 2 3 4 5; do
  size=$(curl -s -b lab-jar.txt "http://127.0.0.1:8081/profile?id=$id" | wc -c)
  echo "id=$id bytes=$size"
done
```

Both examples use local addresses and no real credentials. The output depends on the lab application and must not be copied as evidence.

## Parsing captured traffic

Burp can save selected requests, and Professional can save a project file. A script can parse saved request files to extract parameters.

```python
from pathlib import Path

for path in Path("captured").glob("*.txt"):
    text = path.read_text(encoding="utf-8", errors="replace")
    first_line = text.splitlines()[0] if text else ""
    print(path.name, first_line)
```

This reads each saved request and prints its request line. It is a simple way to organise evidence before writing a report.

## How requests move in automated flows

```mermaid
flowchart TD
    A["Template request"] --> B["Automation replaces one value"]
    B --> C["Request is sent to the lab application"]
    C --> D["Response is captured"]
    D --> E["Result is compared with a baseline"]
    E --> F{"More values remain"}
    F -->|yes| B
    F -->|no| G["Tester validates interesting results by hand"]
```

The final step is the safeguard. Without it, automation produces a list of unexplained numbers.

## Security analysis

Automation increases speed and therefore risk. A loop that changes state, such as deleting records, can cause damage even in a lab. A loop with a large wordlist can overwhelm a small application and produce misleading errors.

Rate limits and lockouts are both defences and sources of interference. If an automated run suddenly returns 429 responses, the application has started limiting. Stop and reduce the rate.

Testers must also protect their own evidence. Automated logs can contain cookies and tokens. Store them only in the lab folder and delete them after use.

## Edition specific capabilities

The Community Edition supports match and replace, the demo Intruder, and external scripts. Full Intruder, extensions, project files, the REST API details, scheduled tasks, and scanning based automation are Professional capabilities or should be verified in your installation. PortSwigger's official comparison lists full Intruder, Pro exclusive BApp extensions, project files, Collaborator, automatic crawling, and the search function as Professional features.

## Advanced topics

Burp's REST API allows external programs to retrieve issues and trigger actions. It is configured in Suite settings and is documented by PortSwigger. Exact availability should be checked in your edition.

Bambdas are small scripts that run inside Burp to automate custom actions. They are documented under Extending Burp and may depend on Professional features.

Custom actions in Repeater can run automated transformations before sending. PortSwigger documents creating and loading custom actions; treat them as version dependent.

Continuous integration scanning belongs to Burp Suite DAST rather than the desktop editions and is outside the scope of this textbook.

## Common mistakes

The most common error is automating before understanding the request template. The second is using a payload list that is far too large. The third is treating the result table as a finding without manual validation. A fourth is leaving the automation running after the exercise.

## Cleanup

Stop all running tasks, delete payload lists and logs containing tokens, close the lab browser, and restore the virtual machine snapshot.

## Background and development

automating Burp workflows is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Automation removes repetition but must leave the judgement with the tester. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. automating Burp workflows fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Run a short loop of five requests and validate any outlier by hand in Repeater.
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

automating Burp workflows produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Automation removes repetition but must leave the judgement with the tester. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Automating before understanding the request template produces a list of unexplained numbers. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does automating Burp workflows answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. workflow automation is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Intruder]], [[Match-and-Replace]], [[Extensions-Burp]], and [[Web-Security-Testing-Methodology]]. Broader Bash and Python practice belongs in the command line and scripting notes of `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Intruder documentation](https://portswigger.net/burp/documentation/desktop/tools/intruder) — PortSwigger, current. Accessed 2026-11-25.
- [Burp REST API settings](https://portswigger.net/burp/documentation/desktop/settings/suite/rest-api) — PortSwigger, current. Accessed 2026-11-25.
- [Burp match and replace rules](https://portswigger.net/burp/documentation/desktop/tools/proxy/match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Python requests documentation](https://requests.readthedocs.io/) — Requests contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
