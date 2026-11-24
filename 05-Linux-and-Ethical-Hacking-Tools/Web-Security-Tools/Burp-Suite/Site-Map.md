---
title: Burp Site Map
aliases:
  - Site-Map
  - Burp Target Site Map
tags:
  - burp-suite
  - mapping
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Site Map

> [!info]+ Key idea
>
> The Target site map is a tree view of discovered hosts and paths. In Community Edition it is built from browsing traffic, so the map is a record of what the tester actually visited.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

The site map turns a flat HTTP history into a structured view. It groups requests by host, then by path segments, so a tester can see which areas of an application were discovered and which requests belong to each path.

PortSwigger documents the site map under the Target tool, including workflow tools, filtering, and comparing site maps. The official edition comparison lists automatic crawling as a Professional capability, which means a Community user builds the map by browsing.

> [!note+] Authorized lab only
>
> The map should contain only the local lab application. Configure the scope first, as described in [[Target-Scope]].

## How the map is populated

Every response that passes through the proxy adds its path to the site map. The tree grows as the tester browses. If a path is never requested, it never appears.

This is different from a crawler. A crawler can guess or derive paths and request them automatically. In Community Edition that behaviour is absent, so completeness depends on the tester's browsing.

The diagram shows the relationship.

```mermaid
flowchart TD
    A["Tester browses the lab application"] --> B["Proxy captures requests"]
    B --> C["HTTP history records each message"]
    B --> D["Site map groups paths into a tree"]
    D --> E["Tester expands nodes to inspect endpoints"]
    E --> F["Requests are sent to Repeater or Intruder"]
```

## Reading the tree

The left pane shows hosts and paths. Each node can be expanded to reveal deeper paths. Selecting a node shows the requests associated with it in the right pane.

The right pane lists requests with method, status, length, and other columns. Selecting one shows the full message in the viewer, just as in HTTP history.

A node may contain both in scope and out of scope items. Colour coding or icons usually distinguish them. Confirm the exact display in your version.

## Building a complete map

A useful map requires deliberate browsing.

Visit every page linked from the application. Submit every form, including search, login, and profile updates, with dummy values. Exercise buttons that call APIs. Wait for background requests from single page applications to finish.

Then look for hidden paths in page source and JavaScript. In a lab, use a text search on saved page content. Send requests to those paths through the browser or curl with the proxy, and confirm that the map grows.

Compare the map with the application's visible navigation. Any gap is either hidden functionality or a missed area.

> [!warning]+ Automatic discovery is Pro
>
> PortSwigger's edition comparison lists automatic content discovery as a Professional feature. Do not write a Community lab that assumes the map will fill itself. Manual browsing is the exercise.

## Filtering the map

A busy application produces a large tree. Filters narrow what is displayed.

Filters can restrict by MIME type, status code, extension, or path. Hiding static resources makes dynamic endpoints easier to find.

PortSwigger documents site map filters and filtering with scripts. Script based filtering may depend on an extension feature that is edition specific, so verify before using it in Community.

## Practical example

Consider a lab application with pages for login, dashboard, profile, and admin.

After browsing as a normal user, the map contains those four paths and supporting assets. The admin node shows requests returning 403. The tester expands profile and sees two endpoints, one for viewing and one for updating.

The tester sends the update request to Repeater and changes the identifier. This workflow, from tree node to targeted test, is the main value of the site map.

## Verification commands

Curl can add a specific path to the map through the proxy.

```bash
# Request a path so it appears in the site map
curl -s --proxy http://127.0.0.1:8080 "http://127.0.0.1:8081/admin" -o /dev/null

# Check that a second path is requested
curl -s --proxy http://127.0.0.1:8080 "http://127.0.0.1:8081/api/items" -o /dev/null
```

Then expand the host node in the site map and confirm both paths appear. This is a quick way to verify that traffic is reaching Burp.

## Security analysis

The map is a record of the attack surface discovered during the test. An incomplete map leads to incomplete testing. A map that includes out of scope hosts is a sign that browsing discipline needs improvement.

From a defensive view, the map mirrors what an attacker can discover by crawling. Reducing unnecessary endpoints and restricting administrative paths reduces the surface.

## Edition specific capabilities

The site map is available in both desktop editions and is populated from proxy traffic in Community. Automatic crawling, comparing site maps in a saved project, and advanced workflow tools should be treated as Professional features unless confirmed in your installation. The global search function is Pro, so finding a specific path in a large tree must be done by expanding nodes manually in Community.

## Advanced topics

Comparing site maps can show what changed after a code deployment, which helps verify a fix. This is documented by PortSwigger and may depend on saved project files, a Professional feature.

Unrequested items are paths that appear in responses but were not requested, such as links to other pages. Reviewing them helps find missed areas.

Hostname discovery extends the map to subdomains. This is an active discovery activity and must stay within scope.

## Common mistakes

A common error is assuming the map is complete after visiting only the home page. Another is forgetting that static assets clutter the tree and should be filtered. A third is editing a request in the map view and expecting the original to change; as with history, tools work on copies.

## Cleanup

Close lab browser tabs, clear filters, close Burp without saving sensitive data, and restore the virtual machine snapshot.

## Background and development

the Burp site map is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. The site map turns a flat history into a structured view of hosts and paths. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. the Burp site map fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Expand a host node and record the methods and parameters of each endpoint under test.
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

the Burp site map produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. The site map turns a flat history into a structured view of hosts and paths. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

In Community Edition the map contains only paths that were actually browsed. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does the Burp site map answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. the site map is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Target-Scope]], [[Attack-Surface-Mapping]], [[HTTP-History]], and [[Scanner-Burp]]. Testing workflow is in [[Web-Security-Testing-Methodology]].

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Target site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map) — PortSwigger, current. Accessed 2026-11-25.
- [Burp site map workflow tools](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/workflow-tools) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Setting the target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Attack Surface Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
