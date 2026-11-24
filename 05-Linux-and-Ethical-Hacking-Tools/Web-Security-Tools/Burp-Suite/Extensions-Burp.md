---
title: Burp Suite Extensions
aliases:
  - Extensions-Burp
  - Burp BApp Extensions
tags:
  - burp-suite
  - extensions
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Suite Extensions

> [!info]+ Key idea
>
> Extensions add features to Burp through an API. PortSwigger's current edition comparison describes BApp extensions as Pro exclusive, so a Community user should not assume that extensions can be loaded.

> [!warning]+ Professional capability
>
> The official comparison page lists Pro exclusive BApp extensions as a Professional feature. The documentation has a full Extending Burp section, but availability in Community must be verified in your own installation. Do not design a Community lab that requires an extension.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Extensions extend Burp's behaviour. They can add new tabs, modify messages, add scan checks, or integrate external tools. PortSwigger maintains a BApp Store where vetted extensions are published, and the documentation covers installing from the store and manual installation.

The ability to customise a toolkit is valuable in professional testing, because no single tool covers every application. For a beginner, the main value is understanding that Burp can be extended and that the Enterprise and Professional products use the same extension concepts.

> [!note+] Authorized lab only
>
> Extensions can send traffic and read captured data. Install only extensions from trusted official sources and use them only against the local lab application.

## Installation

PortSwigger documents installing extensions from the BApp Store and manually from a file. The general workflow is as follows.

1. Confirm that your edition supports extensions.
2. Open the Extender or Extensions settings area.
3. Browse the BApp Store or choose manual installation.
4. Select the extension and install it.
5. Check the output or error panel for load messages.
6. Exercise the extension against the lab application.
7. Remove it when the exercise ends.

Manual installation requires a file in the expected language. Current Burp documentation describes the Montoya API as the modern interface and the Extender API as legacy. Java is the traditional language, and more recent tooling includes Bambdas written in a scripting language.

## Architecture of an extension

An extension registers with Burp through the API and receives callbacks for events such as a request passing through the proxy or a message being displayed. It can then read or modify messages, add UI panels, or call other tools.

The diagram shows the relationship.

```mermaid
flowchart TD
    A["Burp core message pipeline"] --> B["Extension API callbacks"]
    B --> C["Extension logic"]
    C --> D["Modified message or new UI panel"]
    D --> A
    C --> E["External tool or service"]
```

The last branch is a reminder that an extension can send data outside Burp. Review what an extension does before installing it, especially if the project contains sensitive data.

## Common extension categories

Extensions typically fall into several categories.

Scanner extensions add checks or change scan behaviour.

Utility extensions decode formats, display JWTs, or add custom search.

Integration extensions connect Burp to external tools or version control.

Productivity extensions add shortcuts, custom columns, or improved logging.

For a beginner lab, none of these are required. The built in Repeater, Decoder, Comparer, and Sequencer cover the learning objectives.

## Verification and troubleshooting

If an extension does not load, check the error output in the extensions panel. Common causes include a version mismatch between the extension and Burp, a missing dependency, and a language runtime that is not present.

If an extension loads but has no visible effect, confirm that it is enabled and that its UI tab is not hidden among the top level tabs. Burp allows customising top level tabs, which can hide an extension panel.

```bash
# Check the Burp version before selecting an extension
java -jar burpsuite_community.jar --version
```

The command form depends on the distribution and installer. If it fails, read the version from Burp's About dialog instead. Do not assume a command works in your installation.

## Security analysis

Extensions are code running inside a security tool. They can read every captured request, including cookies and credentials. Install only from the official BApp Store or a source you trust and have reviewed.

From a testing perspective, an extension can change evidence. If a message looks different from what the browser sent, disable extensions and retest. This is a common debugging step in professional engagements.

Defensively, organisations that allow Burp in a corporate environment often restrict which extensions may be installed, for the same data exposure reason.

## Edition specific capabilities

The current official comparison lists Pro exclusive BApp extensions as a Professional benefit, while the Community list mentions only the proxy, essential tools, and demo Intruder. Treat extension support as a Professional capability unless you confirm it in your version. Bambdas and custom scan checks are documented under Extending Burp and depend on the scanner in many workflows, which is also Pro. The global search function is Pro.

## Advanced topics

The Montoya API is documented with JavaDoc and example repositories on PortSwigger's GitHub. Writing an extension requires a development environment and an understanding of Burp's callback model. It is an advanced topic beyond the beginner lab.

Custom scan checks written in BCheck language extend the scanner and therefore require Professional. Burp AT is a newer agentic capability documented separately; verify edition and licence availability before planning any exercise around it.

## Common mistakes

A common error is assuming that an extension shown in the documentation will load in Community. Another is installing an extension from an unverified source. A third is leaving an extension enabled after the exercise, where it continues to modify traffic in later sessions.

## Cleanup

Disable and remove installed extensions, close the lab browser, close Burp, and restore the virtual machine snapshot. Review any project file for data an extension may have written.

## Background and development

Burp extensions is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Extensions add functionality through an API and can change how messages are processed. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp extensions fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Confirm the edition supports extensions, install one from the official store, and exercise it in the lab.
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

Burp extensions produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Extensions add functionality through an API and can change how messages are processed. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

BApp extensions are described as Pro exclusive in the current official edition comparison. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp extensions answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. Burp extensions is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Burp-Suite-Overview]], [[Scanner-Burp]], [[Automation-Burp]], and [[Burp-Suite-Architecture]]. Official extension documentation is linked in the references.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp: Extending Burp](https://portswigger.net/burp/documentation/desktop/extend-burp) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Installing extensions](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/installing) — PortSwigger, current. Accessed 2026-11-25.
- [Burp BApp Store](https://portswigger.net/bappstore) — PortSwigger, current. Accessed 2026-11-25.
- [Montoya API documentation](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/MontoyaApi.html) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
