---
title: Burp Proxy Configuration
aliases:
  - Proxy-Configuration-Burp
  - Burp Listener Configuration
tags:
  - burp-suite
  - proxy
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Proxy Configuration

> [!info]+ Key idea
>
> Proxy configuration defines where Burp listens, which interfaces are used, and how browsers connect. Getting it right is the difference between complete traffic capture and silent bypass.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose

The proxy listener is the entry point for all manual traffic. It has an address and a port, and it may be bound to loopback only or to a network interface. Default settings work for most local labs, but a misconfiguration can cause a browser to send traffic directly to the application instead of through Burp.

PortSwigger documents proxy settings under the Proxy tool and network settings under connections, DNS, TLS, and HTTP.

> [!note+] Authorized lab only
>
> Keep the listener bound to 127.0.0.1 for local labs. Binding to a network interface exposes the proxy to others and is unnecessary for a beginner exercise.

## The default listener

A fresh Burp installation usually has one listener on 127.0.0.1 port 8080. This address is the loopback interface, which means only programs on the same machine can connect. It is the safest default.

To confirm the listener, open the Proxy tab and the Settings sub tab. Check that the listener is running. Then verify from the command line.

```bash
# List listening TCP sockets
ss -ltnp

# Filter for the Burp port
ss -ltnp | grep 8080
```

The `ss` command lists sockets. `-l` shows listening sockets, `-t` TCP, `-n` numeric output, and `-p` the owning process. If the port is absent, Burp may not be running or another port may be configured.

## Browser configuration

Burp's browser is preconfigured to use the listener and to trust Burp's CA. It is the simplest path. Open it from the Proxy Intercept tab.

An external browser needs manual settings. Both the HTTP proxy and the HTTPS proxy fields must point to the listener address. Many browsers keep them separate, so setting only one leaves HTTPS traffic bypassing the proxy. After setting the proxy, install the CA certificate as described in [[Certificate-Installation]].

The in browser interface is available at `http://burpsuite` or the listener address, according to the official certificate documentation. It provides a download link for the CA certificate.

## Listener options

Several options may be available depending on the version.

Running controls whether the listener is active.

Bind to address chooses the interface. Loopback is preferred for local labs.

Port chooses the listening port. If another service uses 8080, choose a different port and update the browser.

Intercept client requests controls whether requests pause automatically.

And URL allows rules that route traffic based on the destination, which is an advanced feature.

> [!warning]+ Port conflicts
>
> If another process owns port 8080, Burp may fail to bind. Use `ss -ltnp` to identify the owner. Do not stop unrelated services on a shared machine without permission.

## Verification workflow

A short routine confirms the configuration.

1. Start Burp and confirm the listener is running.
2. Open Burp's browser and visit the lab application.
3. Confirm requests appear in HTTP history.
4. For an external browser, confirm both proxy fields and CA installation.
5. Visit a local HTTPS page and confirm no warning.
6. Send a curl request through the proxy explicitly.
7. Confirm that request appears in history.

```bash
curl -i --proxy http://127.0.0.1:8080 http://127.0.0.1:8081/
```

The `--proxy` flag tells curl to use the listener. Replace ports with your lab values.

## How traffic moves

```mermaid
flowchart TD
    A["Browser configured with the listener address"] --> B["Proxy listener accepts the connection"]
    B --> C["Request may pause at interception"]
    C --> D["Burp opens a connection to the lab server"]
    D --> E["Server response returns to the listener"]
    E --> F["History records the exchange"]
    F --> G["Browser receives the response"]
```

If the browser sends traffic directly to the server, none of the steps after A occur. That is why verification through HTTP history is essential.

## Security analysis

A misconfigured listener has two failure modes. It may fail to receive traffic, so the tester believes the application is not responding to tests. Or it may receive traffic from unintended sources, which can capture data the tester should not see.

Bind to loopback for local work. Use a dedicated browser profile. Close other applications that route through the same proxy port.

From a defensive view, a proxy is a legitimate tool. Networks that want to detect it look for unusual TLS certificates or repeated connections to a listener address, but a local proxy leaves little externally visible evidence.

## Edition specific capabilities

The proxy listener and its configuration are available in Burp Suite Community Edition. PortSwigger's comparison lists HTTP and HTTPS proxying with history in Community. Invisible proxying and upstream proxy settings are documented as advanced configurations and should be confirmed in your version. Automatic scanning and Collaborator are Professional features and do not change the basic listener setup.

## Advanced topics

Upstream proxy chaining sends Burp's outbound traffic through another proxy. It is configured in network connections and is relevant in corporate environments.

Invisible proxying handles clients that cannot be configured to use a proxy. PortSwigger documents it as an advanced proxy feature.

Multiple listeners can be used when testing several applications on different interfaces. Keep them bound to loopback where possible.

HTTP/2 support depends on the browser and server configuration. Burp presents HTTP/2 messages in a readable form, but confirm support before assuming a tool failure.

## Common mistakes

The most common error is setting only the HTTP proxy field in an external browser. The second is a port conflict. The third is installing the CA into the wrong browser profile. A fourth is assuming a request reached the target when it never passed through the proxy.

## Cleanup

Stop the listener or close Burp, close the lab browser, remove the CA from the trust store when the course ends, and restore the virtual machine snapshot.

## Background and development

Burp proxy configuration is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Correct listener and browser settings determine whether traffic reaches Burp at all. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp proxy configuration fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Set both HTTP and HTTPS proxy fields and confirm the listener with a socket listing command.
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

Burp proxy configuration produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Correct listener and browser settings determine whether traffic reaches Burp at all. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Configuring only the HTTP proxy field leaves HTTPS traffic bypassing the proxy. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp proxy configuration answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. proxy configuration is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Proxy-Burp]], [[Certificate-Installation]], [[HTTP-History]], and [[Troubleshooting-Burp]]. Networking background is in `01-Networking-Fundamentals/`.

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Proxy settings](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy) — PortSwigger, current. Accessed 2026-11-25.
- [Burp network connections](https://portswigger.net/burp/documentation/desktop/settings/network/connections) — PortSwigger, current. Accessed 2026-11-25.
- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Burp invisible proxying](https://portswigger.net/burp/documentation/desktop/tools/proxy/invisible) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
