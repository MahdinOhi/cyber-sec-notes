---
title: Attack Surface Mapping
aliases:
  - Attack-Surface-Mapping
  - Web Application Mapping
tags:
  - web-security
  - mapping
  - methodology
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Attack Surface Mapping

> [!info]+ Key idea
>
> Attack surface mapping is the process of discovering every reachable entry point of a web application. In Burp it relies mainly on the Target site map built from browsing, with automatic crawling available only in Professional Edition.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What an attack surface is

The attack surface of a web application is the set of places where an untrusted user can send input. It includes pages, endpoints, parameters, headers, cookies, uploaded files, and network interfaces. Anything the application reads from a request is part of the surface, whether or not the browser interface exposes it.

Mapping comes before testing because you cannot test what you have not found. A missed endpoint is a missed finding. A tester who only visits the pages linked from the home page will never see an old administrative path that still works.

> [!note]+ Domain boundaries
>
> Reconnaissance theory is in `02-Reconnaissance-Tools/` and the vulnerability classes are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note explains how to build a map with the tools in this module.

## What to map

A useful map records several properties for each endpoint.

The path and method identify the endpoint. The same path may behave differently for GET and POST, so record both. The parameters and their locations matter, because a value in a JSON body is tested differently from a value in the URL. The content type of the request and response matters for parsing. The authentication state matters, since an endpoint may be reachable only while logged in.

Also note which endpoints change state. A request that only reads data is lower risk to repeat than one that creates, updates, or deletes a record. In a lab you may test state changing endpoints, but you must know which they are so you can reset the application afterwards.

## Using the Target site map

Burp's Target tab contains a site map. It groups discovered hosts into a tree of paths. Each node shows the requests and responses observed for that path.

The mapping workflow in Burp Suite is as follows.

1. Set the target scope to the lab application hostname and port.
2. Open the application in Burp's browser and browse every visible page.
3. Submit every form, including search and login, with dummy values.
4. Watch the site map fill in as requests pass through the proxy.
5. Expand each node and read the list of methods and parameters.
6. Mark interesting nodes with comments or highlights if your edition supports them.

How the request moves through Burp explains why the map grows. Every response passing through the proxy is recorded and added to the site map. There is no separate crawl in Community Edition, so if you do not browse a path, it does not appear.

> [!warning]+ Community limitation
>
> PortSwigger's official edition comparison lists automatic content discovery and crawling as Professional capabilities. In Community Edition, build the map by browsing manually. Do not write instructions that assume an automatic crawl will run.

## Hidden content

Visible content is easy. Hidden content requires deliberate discovery.

Common sources of hidden paths include links in JavaScript files, references in CSS, comments in HTML, API documentation endpoints, backup files with extensions such as `.bak` or `.old`, and directory listings. A single page application may reveal dozens of API routes in its JavaScript bundle.

In a lab, search the captured traffic for strings that look like paths. Burp's global search function would make this quick, but it is a Professional capability. A Community user can use the HTTP history filter and an external text search on saved traffic. Reading the page source in the browser is also effective.

Content discovery tools exist in Burp's engagement tools and in standalone utilities. Use them gently in the lab. A large wordlist against a small application can cause errors that look like findings.

## Diagram of the mapping process

```mermaid
flowchart TD
    A["Set the target scope"] --> B["Browse visible pages"]
    B --> C["Submit every form"]
    C --> D["Read the site map tree"]
    D --> E["Find paths in scripts and comments"]
    E --> F["Record parameters and methods"]
    F --> G["Prioritise high impact functionality"]
```

The final step is a judgement call. Not every endpoint deserves equal attention. Focus on functionality that handles authentication, money, files, external addresses, or privileged actions.

## Practical commands

Curl can confirm that a discovered path exists.

```bash
# Check a discovered path with a HEAD request
curl -I http://127.0.0.1:8080/admin

# Fetch a JavaScript file and look for path strings
curl -s http://127.0.0.1:8080/static/app.js | grep -oE "/[a-zA-Z0-9_/-]{3,}"

# Compare the response for a path with and without a trailing slash
curl -i http://127.0.0.1:8080/api/items
curl -i http://127.0.0.1:8080/api/items/
```

The `grep -oE` command extracts strings that look like paths from a script. This is a simple discovery technique for a local lab. The trailing slash comparison matters because some frameworks route the two forms differently.

## Security analysis

Mapping itself is passive when it consists of browsing and reading captured traffic. It becomes active when requests are sent to guessed paths. Active discovery creates log entries and may trigger error handling. In a lab this is harmless; in a real engagement it needs explicit permission.

The value of mapping is that it reveals the true size of the application. A small site with one visible page may have a large API behind it. A forgotten administrative endpoint may have no authentication. A staging directory may contain configuration files.

Defenders reduce their attack surface by removing unused endpoints, restricting administrative interfaces, and keeping error pages uniform. Detection of mapping attempts includes many requests to nonexistent paths, unusual user agents, and sequential identifier probes.

## Edition specific capabilities

Community Edition includes the Target tab, site map, and scope, and these are populated from proxy traffic. The official comparison lists automatic crawling and discovery as Professional features. Burp Scanner is Pro only, so automated mapping through scanning is unavailable in Community. The global search function is also Pro. All manual techniques described here work in Community.

## Advanced topics

Virtual hosts can make one server look like several applications. Changing the Host header in Repeater may reveal a different site. Record the Host value with each mapped path, because the same path on a different virtual host may behave differently.

Subdomains are separate origins and separate entries in the site map. In a lab you may run several local names using a hosts file. Map each one.

API documentation formats such as OpenAPI list every route in a machine readable file. If the lab application exposes one, read it. This is the fastest and most accurate mapping source available.

WebSockets do not appear as ordinary paths after the upgrade. Burp records a WebSockets history separately. Include it in the map.

## Common mistakes

A frequent error is mapping only while logged out, which misses authenticated functionality. Another is forgetting to submit forms, which leaves POST endpoints undiscovered. A third is treating a 404 as proof that a path does not exist; some applications return 200 with an error page for unknown routes.

## Cleanup

Close lab browser tabs, clear site data, delete saved traffic files, and restore the virtual machine snapshot. Do not keep a map of a real system in your notes.

## What PortSwigger's mapping workflow contains

The official Burp testing workflow separates mapping into visible attack surface and hidden content discovery. Visible mapping means following links, submitting forms, and observing the application as a normal user. Hidden content discovery means finding paths that are not linked, such as backup files, old versions, and administrative endpoints.

The workflow then moves to analyzing the attack surface. That includes scoping the effort to audit a website, identifying high risk functionality, identifying supported HTTP methods, checking for hidden inputs, evaluating inputs, and analyzing opaque data. Each of these is a deliberate step rather than an incidental observation.

A beginner can turn that list into a lab checklist. For each item, record what was found in the local application. If an item produced nothing, write that down too, because an explicit negative is better than an omission.

## Techniques for finding hidden content in a lab

Several techniques work well on a local application.

Read the page source and look for comments. Developers sometimes leave notes about old endpoints or configuration details in comments that the browser still receives.

Read JavaScript files for path strings. A single page application often contains a routing table listing every API path. Search for strings that begin with a slash.

Check common backup names for a file you already know exists. A path such as `index.html.bak` may return an older version with different logic. Use a very short list in the lab and record every response.

Check directory listings. A directory without an index file may expose its contents on a misconfigured server.

Check error pages. A stack trace or a template error may reveal file paths and framework names.

Compare the site map with the navigation menu. Any path in the map that is not in the menu is either hidden functionality or a static asset worth understanding.

## Recording the map

A map is useful only if it can be read later. Keep a simple table with the path, method, parameters, authentication state, and a short note about what the endpoint does. Mark endpoints that change state, because they require care when retesting.

In Burp, the site map provides the tree. External notes add the meaning. A path alone does not tell a future reader why it mattered.

## Prioritising the mapped surface

After mapping, rank the endpoints. Highest priority goes to endpoints that authenticate users, change privileges, accept file uploads, fetch external addresses, or handle money. Next come endpoints that reflect input into HTML or include input in database queries. Static assets come last.

This ranking keeps a limited lab session focused. It also teaches a professional habit, because real engagements have time limits.

## Limitations

A map built by browsing is never complete. Paths that require a specific state, a particular header, or a rare action may be missed. Automatic discovery helps but is a Professional feature in Burp and is noisy in a small application.

A map is also a snapshot. A deployment can add or remove endpoints. If a lab application is reset between sessions, remap it rather than relying on old notes.

## Background and development

mapping an application's attack surface is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. The map defines the set of endpoints and parameters that the rest of the test will examine. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. mapping an application's attack surface fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Expand a host node in the site map and list the method and parameters of each discovered endpoint.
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

mapping an application's attack surface produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. The map defines the set of endpoints and parameters that the rest of the test will examine. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A map built only from the home page omits most of the application's real functionality. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does mapping an application's attack surface answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Site-Map]], [[Target-Scope]], and [[Web-Security-Testing-Methodology]]. Content discovery through engagement tools is described in the official Burp testing workflow linked in the references. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Target site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map) — PortSwigger, current. Accessed 2026-11-25.
- [Burp testing workflow: mapping the website](https://portswigger.net/burp/documentation/desktop/testing-workflow/mapping) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Attack Surface Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
