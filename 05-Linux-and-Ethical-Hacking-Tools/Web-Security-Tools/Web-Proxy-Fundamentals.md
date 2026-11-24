---
title: Web Proxy Fundamentals
aliases:
  - Web-Proxy-Fundamentals
  - Intercepting Proxy Basics
tags:
  - web-security
  - proxy
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Proxy Fundamentals

> [!info]+ Key idea
>
> An intercepting proxy is a middleman between a browser and a web server. It receives requests, can pause and change them, forwards them, and records responses, which makes it the central tool of manual web testing.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What a proxy does

A proxy is a program that accepts network connections on behalf of another client and forwards them to a destination. An ordinary forward proxy is used for caching or access control. An intercepting proxy used in security testing has a more specific purpose: it lets a human inspect and modify messages while they are in transit.

Burp Suite is an intercepting proxy combined with several other tools. The proxy component listens on a local address, commonly 127.0.0.1 port 8080. The browser is configured to send all HTTP and HTTPS traffic to that address. Burp reads each request, optionally pauses it, and forwards it to the real server. Responses travel back through the same path.

> [!note]+ Scope of this note
>
> The networking theory of proxies is in `01-Networking-Fundamentals/`. This note explains the tool specific behaviour. The vulnerabilities discovered with a proxy are in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## Types of proxy relevant to testing

Several proxy roles appear in web architecture.

A forward proxy sits near the client and forwards requests to the internet. This is the role Burp plays during a test.

A reverse proxy sits near the server and receives requests on its behalf. It may perform TLS termination, load balancing, or caching. A tester may encounter one in front of the lab application.

A transparent proxy intercepts traffic without the client being configured for it. This is common in corporate networks. Burp supports a mode called invisible proxying for unusual situations, which is documented by PortSwigger.

A local listener on the loopback interface is the normal lab setup. It avoids sending traffic over a shared network and keeps the test contained.

## How a request moves through the proxy

The diagram below shows the path of one request.

```mermaid
flowchart TD
    A["Browser creates a request"] --> B["Request goes to the proxy listener"]
    B --> C{"Intercept enabled"}
    C -->|yes| D["Request waits in the Intercept tab"]
    D --> E["Tester edits the message"]
    E --> F["Tester forwards the request"]
    C -->|no| F
    F --> G["Proxy connects to the destination"]
    G --> H["Server processes the request"]
    H --> I["Server sends a response"]
    I --> J["Proxy records and may pause the response"]
    J --> K["Browser receives the response"]
```

The pause at step D is the essential feature. While the request waits, the server has seen nothing. Any edit made at this point becomes part of the request the server receives. This is why client side restrictions cannot protect an application from a proxy user.

Step J is equally useful. A response can be modified before the browser renders it, which matters when testing client side controls or security headers.

## Configuring a browser to use the proxy

The lab workflow has two paths.

The simplest path is Burp's browser. Open it from the Proxy Intercept tab. It is already configured to work with Burp and has the CA certificate handled, so no manual setup is needed. PortSwigger documents this as the recommended option.

The alternative is an external browser. Set the HTTP proxy and the HTTPS proxy fields to the listener address, usually 127.0.0.1 and port 8080. Many browsers have separate fields, and setting only one leaves HTTPS traffic going directly. Then install Burp's CA certificate into that browser's trust store, as described in [[Certificate-Installation]]. Restart the browser and confirm that requests appear in HTTP history.

> [!warning]+ Isolate the lab browser
>
> Use a dedicated browser profile for testing. A proxy configured in your personal browser may capture personal credentials. Never install a test CA into a browser used for real accounts.

## HTTPS and the intercepting CA

Plain HTTP needs no special setup because there is no encryption. HTTPS is different. The browser expects a certificate signed by a trusted authority and matching the hostname. Burp cannot present the real server certificate because it does not have the private key, so it generates its own certificate for the host and signs it with a locally generated CA.

PortSwigger documents that this CA is created on first launch, stored locally, and unique to each installation. Installing it as a trusted root in the lab browser makes the generated certificates acceptable. Without that step, the browser shows a warning and may refuse the connection. The CA handling is not edition dependent; it works in Community and Professional.

## The proxy user interface

Burp's Proxy tab contains several sub tabs.

The Intercept tab shows the currently paused message and controls such as Forward, Drop, and Action. Forward sends the message onward. Drop discards it. Action offers options such as sending the message to another tool.

The HTTP history tab lists every HTTP request and response that passed through the proxy. Each row can be selected to view the full messages. Filters narrow the list by MIME type, status code, or scope.

The WebSockets history tab records messages after an HTTP upgrade. The Match and replace tab holds rules that rewrite messages automatically. The Settings tab controls the listener and proxy behaviour.

## Practical verification

A short command line check confirms that the listener is active.

```bash
# Check whether something is listening on the Burp port
ss -ltnp | grep 8080

# Send a request through the proxy explicitly with curl
curl -i --proxy http://127.0.0.1:8080 http://127.0.0.1:8081/

# Send an HTTPS request through the proxy, trusting the lab CA only for this call
curl -i --proxy http://127.0.0.1:8080 --cacert burp-lab-ca.crt https://lab.local:8443/
```

The `ss -ltnp` command lists listening TCP sockets with process information. The `--proxy` flag tells curl to use the proxy. The `--cacert` flag trusts a single CA file for that request. Port numbers depend on your lab setup; the examples assume a proxy on 8080 and a lab application on 8081.

> [!warning]+ Illustrative ports
>
> The exact ports depend on your configuration. Check Burp's Proxy settings and your application before running these commands. Do not assume the example values match your lab.

## Security analysis

A proxy gives the tester power, and that power has risks.

It can capture credentials. A dedicated browser profile and lab-only accounts reduce the risk. It can alter traffic in ways that break an application, so snapshots are important. It can store sensitive data in its project history, so evidence must be handled carefully.

From a defensive perspective, the existence of intercepting proxies is why applications must never trust the client. Every value that reaches the server may have been changed. Validation, authorization, and output encoding must happen on the server.

Detection of proxy use on a network includes looking for unusual connection patterns or TLS fingerprints, but a local proxy on a tester's own machine generates no network visible evidence beyond ordinary requests to the target.

## Edition specific capabilities

The proxy, Intercept, HTTP history, WebSockets history, and match and replace rules are part of Burp Suite Community Edition according to the official product comparison. Automatic crawling, the web vulnerability scanner, Collaborator, saved project files, and the global search function are Professional features. Burp's browser is available in both editions and is the easiest way to start. Do not assume that a Community user can scan automatically or search across all captured traffic with the built in search tool.

## Advanced topics

Proxy chaining occurs when one proxy forwards to another. Burp supports upstream proxy settings, which are documented under network connections. This matters in an organisation that requires all traffic to pass through a corporate proxy.

Invisible proxying handles clients that cannot be configured to use a proxy, such as some mobile applications or non browser clients. It is an advanced configuration and is not needed for a beginner lab.

HTTP/2 changes the wire format but Burp still presents messages in a readable form. Confirm support before assuming a tool failure.

WebSockets begin with a handshake that can be intercepted and edited. After the upgrade, frames appear in a separate history. The server must validate the handshake because browser origin rules differ from ordinary requests.

## Common mistakes

The most common error is configuring only the HTTP proxy field and forgetting HTTPS. The second is leaving interception on when finished, which blocks browsing in other tabs. The third is assuming that a browser warning is a Burp bug when it is simply a missing CA. The fourth is using a personal browser profile and capturing private data.

## Cleanup

Turn off interception, close the lab browser profile, stop or close Burp, delete captured sensitive data, and restore the virtual machine snapshot. Remove the CA from the trust store when the course ends.

## Historical background

Intercepting proxies grew from ordinary forward proxies. A forward proxy was originally used to cache pages and control outbound access in organisations. Security testers realised that the same position in the network was ideal for inspecting and modifying traffic, and purpose built tools appeared in the late 1990s and early 2000s. Burp Suite became one of the most widely used, and its design of a listener plus shared tools is now familiar to generations of testers.

The idea also shaped browser security. Once it was clear that a middleman could modify any request, developers could no longer treat the client as trusted. Server side validation and cryptographic protections such as TLS became essential. Understanding that history explains why a proxy is both a testing tool and a reason for many security controls.

## Proxy roles compared

The word proxy is used for several different roles, and confusing them causes configuration mistakes.

A forward proxy serves clients and forwards their requests to the internet. Burp plays this role in a test.

A reverse proxy serves a server and receives requests on its behalf. It may hide the application, terminate TLS, or balance load. A tester may encounter one in front of a lab application.

A transparent proxy intercepts traffic without client configuration. It is common in networks and is not the normal lab setup.

A debugging proxy such as Burp is designed for inspection and modification rather than caching or access control.

## A local lab topology

A simple topology keeps everything contained.

The attacker machine runs Burp and a browser configured to use the listener. The target machine runs the intentionally vulnerable application. Both are on a host only network such as 192.168.56.0/24. No traffic needs to leave that network.

```bash
# On the attacker machine, confirm the lab network address
ip addr show

# Confirm the target application is reachable before configuring the proxy
curl -i http://192.168.56.10:8080/
```

The exact address depends on the lab. The point is that the proxy listener and both applications are local. Use a snapshot so that any state change can be undone.

## What the proxy cannot do

A proxy cannot see traffic that does not pass through it. A browser extension that makes its own connections, a mobile application that ignores proxy settings, or a background service that connects directly will be invisible. Verifying with HTTP history is the only reliable check.

A proxy cannot decrypt TLS unless the client trusts its CA. Installing the certificate is not optional for HTTPS traffic.

A proxy does not fix application security. It reveals what the application does with untrusted input, but the fix must be implemented on the server.

## Common misconceptions

A frequent misconception is that a proxy changes the target application. It does not; it changes the messages the application receives. The application's code is unchanged, but its input is different.

Another is that a blocked response means the server rejected the request. The browser may have blocked it after the server answered. Burp shows the server's real response.

A third is that a proxy is only for attackers. Developers and defenders use the same tools to verify fixes and understand traffic. In a lab, learning both sides is part of the exercise.

## Background and development

the intercepting proxy is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. The proxy makes browser traffic visible and editable, which is the foundation of manual testing. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. the intercepting proxy fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Send a request through the listener with curl and confirm that it appears in HTTP history.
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

the intercepting proxy produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. The proxy makes browser traffic visible and editable, which is the foundation of manual testing. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Traffic that bypasses the listener is invisible, whatever the tool's interface appears to show. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does the intercepting proxy answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Proxy-Burp]], [[Request-Interception]], [[Response-Analysis]], and [[Match-and-Replace]]. Transport theory is in `01-Networking-Fundamentals/`.

## References

- [Burp Proxy documentation](https://portswigger.net/burp/documentation/desktop/tools/proxy) — PortSwigger, current. Accessed 2026-11-25.
- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp invisible proxying](https://portswigger.net/burp/documentation/desktop/tools/proxy/invisible) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
