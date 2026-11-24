---
title: Burp Project Settings
aliases:
  - Project-Settings
  - Burp Project Configuration
tags:
  - burp-suite
  - configuration
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Project Settings

> [!info]+ Key idea
>
> Project settings control scope, tasks, logging, backup, and Collaborator for the current Burp project. Some of these settings depend on Professional features, so a Community user must know which options apply.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

Burp separates settings into several groups. Suite settings affect the whole application, such as updates and performance. Project settings affect the current testing project. Session settings control how authenticated sessions are maintained. Understanding the split prevents a tester from changing a global option when a project option was intended.

PortSwigger documents project settings under scope, Collaborator, tasks, automatic backup, and logging.

> [!warning]+ Professional dependencies
>
> Saved project files, Collaborator, and some project features are Professional capabilities according to the official edition comparison. Community Edition uses a temporary project. Verify each option in your installation before relying on it.

## The setting groups

The main project settings are listed below.

Scope defines which hosts and URLs are in scope. It is described in [[Target-Scope]].

Collaborator configures out of band testing and is a Professional feature.

Tasks configure live tasks and scheduled activity, which depend on scanner functionality in many workflows.

Automatic backup controls periodic saving of the project, which requires a saved project file.

Logging controls records of Burp's own activity and errors.

> [!note]+ Community behaviour
>
> In Community Edition, the project is temporary and data is lost on exit. This makes explicit note taking essential. Do not rely on backup or restore features that require a saved project.

## Starting a project

On launch, Burp offers project options. Community Edition uses a temporary project. Professional can create a project file on disk or open an existing one.

A beginner lab should use a temporary project and write notes externally. Record the Burp version, the target address, the date, and the list of tests performed in a separate document. This compensates for the loss of captured state on exit.

## Scope configuration in project settings

The scope section can be reached from the Target tab or from project settings. Both edit the same rules.

A narrow scope is the primary safety control. Add an include rule for the lab host and confirm that no broader rule exists. Exclude paths that should not be changed, such as logout or destructive actions.

Confirm the result by browsing and checking HTTP history for in scope markers.

## Logging and backup

Logging records Burp events and errors. Reviewing the log helps troubleshoot listener failures and proxy errors. It is not the same as HTTP history, which records application traffic.

Automatic backup is a Professional feature tied to saved project files. In Community, plan to finish each exercise in one session, or export the evidence you need by saving individual requests to files.

## Session settings

Session settings are separate from project settings but related to project work. They control session handling rules and macros, which maintain authenticated state across tools. PortSwigger documents them under settings, including the session handling rule editor and macro editor.

Treat session handling rules and macros as Professional capabilities unless confirmed in your Community installation. In Community, switch cookie values manually in Repeater or use two browser profiles for two accounts.

## Practical verification

A short check confirms that settings are applied.

1. Add an in scope rule for the lab host.
2. Send a request through the proxy with curl.
3. Confirm the entry is marked in scope in HTTP history.
4. Remove the rule.
5. Send a second request and confirm the marker changes.

```bash
curl -s --proxy http://127.0.0.1:8080 "http://127.0.0.1:8081/" -o /dev/null
```

This command generates a request through the proxy. The exact host and port must match your lab.

## Security analysis

Settings are a source of cross exercise contamination. A scope from a previous engagement, an enabled Collaborator configuration, or a session rule that injects a token can change the meaning of a test. Review the settings at the start and end of every session.

Sensitive data can be stored in project files. In Professional, a project file contains captured requests including cookies. Store it only in the lab folder and delete it when the exercise ends.

## Edition specific capabilities

Scope configuration is available in both editions. Saved project files, automatic backup, Collaborator, live tasks, and many session handling features are Professional. The official comparison explicitly lists project files and Collaborator as Pro capabilities. The global search function is also Pro. A Community user should build the lab workflow from the proxy, history, Repeater, and manual notes.

## Advanced topics

The configuration library stores reusable settings for scans and tasks and is documented by PortSwigger. It depends on scanning and is therefore a Professional topic.

Response extraction rules define how values are pulled from responses for use in later requests. They interact with session handling and should be treated as edition dependent.

Suite settings such as performance, temporary files, and Java options affect the whole application. They are documented in the troubleshooting section of the official documentation.

## Common mistakes

A common error is changing a suite setting when a project setting was intended. Another is assuming that a temporary project preserves work after closing Burp. A third is leaving a scope rule from a previous lab active.

## Cleanup

Remove lab scope rules, close the lab browser, close Burp without saving sensitive data, and restore the virtual machine snapshot. Delete any project file containing real data.

## Background and development

Burp project settings is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Project settings define the boundary and behaviour of the current testing project. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp project settings fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Add a narrow scope rule and verify that a lab request is marked in scope in history.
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

Burp project settings produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Project settings define the boundary and behaviour of the current testing project. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Community Edition uses a temporary project, so settings and evidence do not survive a restart. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp project settings answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. project settings is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Target-Scope]], [[Collaborator]], and [[Burp-Suite-Architecture]]. The engagement framework is in `08-Penetration-Testing/`.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp project settings](https://portswigger.net/burp/documentation/desktop/settings/project) — PortSwigger, current. Accessed 2026-11-25.
- [Burp project files](https://portswigger.net/burp/documentation/desktop/projects) — PortSwigger, current. Accessed 2026-11-25.
- [Burp scope settings](https://portswigger.net/burp/documentation/desktop/settings/project/scope) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger testing workflow](https://portswigger.net/burp/documentation/desktop/testing-workflow) — PortSwigger, current. Accessed 2026-11-25.
