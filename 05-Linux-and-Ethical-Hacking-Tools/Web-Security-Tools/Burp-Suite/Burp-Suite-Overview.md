---
title: Burp Suite Overview
aliases:
  - Burp-Suite-Overview
  - Burp Suite Introduction
tags:
  - burp-suite
  - web-security
  - tools
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Suite Overview

> [!info]+ Key idea
>
> Burp Suite is an integrated platform for web application testing. Its Community Edition provides a manual toolkit built around an intercepting proxy, while Professional adds automation, scanning, collaboration, and saved projects.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What Burp Suite is

Burp Suite is a set of tools packaged into one application, developed and maintained by PortSwigger. It is used by security professionals, bug bounty hunters, and students to test web applications. The central component is an intercepting proxy that sits between a browser and a web server. Around that proxy are tools for repeating requests, fuzzing parameters, decoding data, comparing messages, and testing randomness.

Burp first appeared in 2003 as a Java application created by James Kettle's colleague Dafydd Stuttard, who continues to be associated with the project through PortSwigger. It has since grown into a family of products. This textbook covers Burp Suite Community Edition and Burp Suite Professional Desktop. Burp Suite DAST is a separate enterprise product and is not the subject of these notes.

The official website is portswigger.net, the documentation is at portswigger.net/burp/documentation, and the source is not open. Installation packages are distributed from the official releases page. Install only from that source.

> [!note+] Authorized use only
>
> Every example in this series uses a local intentionally vulnerable application such as DVWA or Juice Shop on an isolated network. Never point Burp at a system you do not own or have written permission to test. Use dummy credentials and private lab ranges.

## The two desktop editions

PortSwigger's official comparison page states the following clearly.

Burp Suite Community Edition includes:

- HTTP and HTTPS proxying with HTTP and WebSockets history.
- Essential tools, namely Repeater, Decoder, Sequencer, and Comparer.
- Burp Intruder in a demo form with a deliberately slow request rate.

Burp Suite Professional includes everything in Community, plus:

- Project files, so work can be saved and reopened.
- The full version of Burp Intruder for orchestrating custom attacks.
- A web vulnerability scanner.
- Pro exclusive BApp extensions.
- A global search function.
- Burp Collaborator for out of band testing.
- Automatic crawling and content discovery.
- Additional features not listed on the summary page.

This distinction matters throughout the textbook. A note or lab instruction must not assume that a Pro feature is present in Community.

> [!warning]+ Verify against your version
>
> Feature sets change between releases. The list above reflects the official comparison page accessed 2026-11-25. Check the page again and inspect your own installation before relying on a feature in an exercise.

## Installation and requirements

Burp is distributed as an installer that bundles a Java runtime, so a separate Java installation is usually unnecessary. Download from the official releases page and follow the installer for your platform. Kali Linux includes Burp Suite Community Edition in its repositories, but the version may lag behind the official release; check the version before following a lab that depends on recent behaviour.

Dependencies are minimal. A supported operating system, enough memory for the JVM, and a browser are the main requirements. Burp's browser is included with the desktop installation and is the simplest way to begin.

To confirm the installation, launch Burp and choose a temporary project. The startup dialog offers project options; Community Edition uses temporary projects, while saved project files are a Professional capability. Open the Proxy tab and confirm that a listener exists, usually on 127.0.0.1 port 8080.

```bash
# Confirm that the Burp listener is active after launch
ss -ltnp | grep 8080
```

The `ss` command lists listening sockets. The `-l` flag shows listening sockets, `-t` shows TCP, `-n` shows numeric addresses, and `-p` shows the process. If nothing appears, Burp may not be running or the listener may use another port.

## The tool set

The main tools a beginner will use are listed below.

Proxy is the intercepting component and the entry point for manual testing. It records HTTP history and supports match and replace rules.

Target contains the site map and scope. The site map groups discovered requests by host and path. Scope defines which hosts the tools treat as in scope.

Repeater holds a copy of a request that can be edited and resent repeatedly. It is the main tool for careful manual experiments.

Intruder substitutes values into a request template. The Community demo is slow by design. Professional provides the full version.

Decoder transforms encoded data, such as base64 and URL encoding.

Comparer highlights differences between two messages.

Sequencer tests the randomness of tokens.

Scanner is the web vulnerability scanner and is a Professional feature.

Collaborator provides out of band interaction detection and is a Professional feature.

Other tools appear in the official documentation, including Inspector, Logger, Organizer, Clickbandit, DOM Invader, and engagement tools. Treat any of them as Professional unless you confirm them in your own Community installation, because the official comparison does not list them as Community features.

## Architecture in one paragraph

Traffic flows from Burp's browser to the proxy listener. The proxy can pause a request for editing, then forwards it to the target application. Responses pass back through the proxy and are recorded in HTTP history and the site map. From any message, a tester can send the request to Repeater, Intruder, Decoder, Comparer, or Sequencer. Professional adds scanning, which uses the site map and scope to decide what to test, and Collaborator, which receives callbacks from the target. The full architecture is described in [[Burp-Suite-Architecture]].

## How a request moves through Burp

This is the core workflow to memorise.

1. The browser sends a request to the proxy listener, commonly 127.0.0.1:8080.
2. The Proxy Intercept tab may pause the message. Interception is a stop, not a filter.
3. The tester edits the raw request, changing a parameter, header, method, or body.
4. Pressing Forward sends the edited message to the application server.
5. The server builds a response, which travels back through the proxy.
6. The response may also be paused if a response intercept rule matches.
7. Both messages are stored in HTTP history and added to the site map.
8. The tester can right click the entry and send it to another tool.

The practical consequence is that the application responds to what the tester sent, not to what the browser intended. Any client side validation has already been bypassed at step three.

## A first lab session

A short routine builds confidence.

Start Burp and open Burp's browser from the Proxy Intercept tab. Confirm that Intercept is off. Browse to the local lab application. Confirm that requests appear in HTTP history. Find the login request and send it to Repeater. In Repeater, change one parameter and resend. Compare the response with the original.

Next, turn Intercept on and submit the login form again. Read the paused request in the Intercept tab. Change a header, then press Forward. Turn Intercept off again.

Finally, set the target scope to the lab host and confirm that in scope entries are marked in history. Close the browser and Burp when finished.

## Security analysis

Burp is a powerful tool, so its use has boundaries. It captures credentials and tokens, so use lab accounts only. It can send many requests, so keep rates low in the lab. It holds sensitive data in memory and, in Professional, on disk in a project file. Delete projects containing real data.

Defensively, the existence of tools like Burp is why applications must validate on the server. Every request field is untrusted. This principle underlies most of the vulnerability classes in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## Advanced topics

Burp can be extended through BApp extensions, which are a Pro capability in current versions according to the official comparison. The Montoya API is the current extension interface and the older Extender API is legacy. Bambdas are small scripts that automate tasks inside Burp. Burp AT is a newer agentic feature documented separately; treat it as an advanced topic and verify its edition availability before planning a lab.

Command line launching and Java options are documented in the troubleshooting section of the official documentation. Automation through the REST API is a Suite setting and is available to scripts, but the exact permissions should be checked in your edition.

## Common mistakes

A frequent error is assuming that every tool mentioned in the documentation is available in Community. Another is leaving Intercept on for an entire session. A third is installing Burp CA into a personal browser profile. A fourth is running a large Intruder attack before understanding the request template.

## Cleanup

Turn off interception, close the lab browser, close Burp without saving sensitive data, and restore the virtual machine snapshot. Remove the lab CA from the browser trust store when the course ends.

## History and project status

Burp Suite was created by Dafydd Stuttard and first released in 2003. It began as a small Java proxy with a few supporting tools and grew into a platform used by professional testers, bug bounty hunters, and students. PortSwigger, the company behind it, continues to maintain the product and publishes frequent releases with new features and changes to the edition boundaries. The release notes are the authoritative source for what changed in a particular version.

The tool is proprietary rather than open source. Source code is not available, so the documentation and the official Web Security Academy are the primary references. Installation packages come from the official releases page. A tester should avoid third party installers, which may be modified or outdated.

Kali Linux includes a package for Burp Suite Community Edition. It is convenient but may lag behind the current release. Before following a lab that depends on a recent feature, check the About dialog and compare with the release notes.

## A full first session walkthrough

A beginner session can be completed in about half an hour on a local lab application.

Start Burp and choose a temporary project. Open the Proxy tab and confirm that the listener is on 127.0.0.1 port 8080. Open Burp's browser from the Intercept tab. Confirm that interception is off.

Browse the lab application and confirm that rows appear in HTTP history. Select the login request and read the request and response. Note the status, the Set-Cookie header, and the body length.

Send the login request to Repeater. In Repeater, change the password to a wrong dummy value and resend. Compare the status and length with the baseline. Then restore the correct value and confirm that the original response returns.

Set the target scope to the lab host. Confirm that the requests in history are marked in scope.

Turn interception on and submit the login form again. Read the paused request. Change one header and press Forward. Turn interception off.

Review the sequence of request numbers in history and write a short note describing what was observed. Close the browser and Burp. This single session covers capture, reading, editing, replay, scope, and evidence.

## Choosing the right tool for each question

New users often wonder which tool to use. The table below is a practical guide.

| Question | Tool | Reason |
|---|---|---|
| What did the browser send | Proxy HTTP history | Captures the exact message |
| What happens if I change one value | Repeater | Stores an editable copy |
| What happens across many values | Intruder | Automates substitution |
| What does this encoded value mean | Decoder | Applies transformations |
| How do two responses differ | Comparer | Highlights differences |
| Is this token predictable | Sequencer | Tests randomness |
| Can a scanner find issues | Scanner, Pro only | Automated coverage |
| Can I detect a blind callback | Collaborator, Pro only | Out of band interaction |

Keeping this mapping in mind prevents the common mistake of using a heavy tool for a simple question.

## Operational security for the tester

Burp captures credentials and tokens. A professional treats that data as sensitive. Use a dedicated browser profile, lab accounts, and dummy credentials. Delete captured traffic at the end of an engagement. In Professional, a saved project file contains the data, so store it only in an authorised location.

The CA certificate is another responsibility. PortSwigger warns that a trusted root can be abused by anyone holding its private key. Install it only in an isolated browser profile and remove it when the work ends.

Extensions can read and modify captured traffic. Treat them as code with the same trust requirements as any other software. The official BApp Store applies acceptance criteria, which is one reason to prefer it over unverified sources.

## Limitations

Burp does not replace understanding. A scanner report is a list of leads. A proxy cannot show what happens inside the application unless the application reveals it in responses or logs. A tester who does not understand HTTP will misread the messages even with the best tool.

Some traffic is outside Burp's view. Applications that pin certificates, use non HTTP protocols, or bypass the proxy settings will not appear. Mobile testing and WebSockets require additional configuration and are documented separately.

## Installation details and verification

Burp is distributed as a full installer that bundles the Java runtime, so a separate installation is normally unnecessary. Download from the official releases page and verify that the file comes from that source. Kali Linux users may have a repository package, but its version can lag behind the current release. Check the About dialog after launching.

After installation, launch Burp and choose a temporary project. The startup dialog offers options that differ by edition. Community uses a temporary project; Professional can create or open a saved project file. The difference matters because a Community tester loses all captured traffic on exit and must keep external notes.

Verification is quick. Open Proxy settings and confirm the listener, usually on 127.0.0.1 port 8080. Run a socket listing command to confirm the port is bound.

```bash
ss -ltnp | grep 8080
```

If the port is absent, another process may own it or Burp may use a different value. Do not stop unrelated services on a shared machine without permission.

## Dependencies and platform notes

The main requirements are a supported operating system, enough memory for the Java virtual machine, and a browser. Burp's browser is included and is preconfigured for the proxy, which removes most setup errors. An external browser needs manual proxy settings and CA installation.

On Linux, Chrome may use the system trust store while Firefox often keeps its own. The official certificate documentation has platform specific pages. Use the page that matches your exact platform rather than following a generic guide.

On a memory constrained virtual machine, close unused Repeater tabs and restart Burp between exercises. Large HTTP history consumes memory, and a small lab machine may become slow.

## Official documentation map

The documentation is organised into several areas that a beginner should know. Getting started covers download, intercepting traffic, modifying requests, setting scope, reissuing requests, and the Pro only steps of scanning and reporting. Testing workflow covers scope, mapping, analysis, and vulnerability classes. Tools documents each component. Settings covers tool, project, session, network, and suite options. Troubleshooting covers common errors and performance.

Reading the getting started section in order gives a reliable foundation. The testing workflow section then explains how to use the tools systematically. The Web Security Academy provides lab exercises that reinforce the theory; those exercises should be done only in the official controlled environment or in your own local lab.

## Alternatives and how they relate

OWASP ZAP is another intercepting proxy and is open source. Nikto focuses on web server misconfiguration. SQLMap specialises in SQL injection. These tools are covered in their own directories in this module. Learning Burp first is useful because the message model transfers directly to the others.

A tester should not treat one tool as complete. A Burp exercise can be confirmed with curl, and a ZAP finding can be validated in Burp Repeater. Cross checking is a good habit and is another reason to understand HTTP rather than a single interface.

## Where to go next

Read [[Burp-Suite-Architecture]], [[Proxy-Burp]], [[Repeater]], and [[Web-Security-Testing-Methodology]]. Web vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Documentation](https://portswigger.net/burp/documentation) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite: Getting started](https://portswigger.net/burp/documentation/desktop/getting-started) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite tools](https://portswigger.net/burp/documentation/desktop/tools) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
