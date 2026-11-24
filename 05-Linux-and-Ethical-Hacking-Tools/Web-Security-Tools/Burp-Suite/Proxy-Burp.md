---
title: Burp Proxy
aliases:
  - Proxy-Burp
  - Burp Proxy Tool
tags:
  - burp-suite
  - proxy
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp Proxy

> [!info]+ Key idea
>
> Burp Proxy is the intercepting component at the centre of the toolkit. It listens for browser traffic, can pause messages for editing, and records everything in HTTP history for later analysis.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## Purpose and place in the toolkit

Burp Proxy is the first tool a tester uses. It is the component that makes browser traffic visible and editable. Everything else in Burp depends on it, because the other tools receive messages that the proxy captured.

The proxy is available in Burp Suite Community Edition. PortSwigger's official comparison lists HTTP and HTTPS proxying with history as a Community feature. The listener, intercept controls, history, and match and replace rules are all part of the Community toolkit.

> [!note+] Authorized lab only
>
> All examples assume a local intentionally vulnerable application on an isolated network. Configure a dedicated browser profile. Never test a system you do not own.

## Installation and requirements

Burp is installed from the official releases page and bundles its own Java runtime. No separate Java installation is usually needed. After launching, choose a temporary project in Community Edition. Open the Proxy tab and confirm that a listener exists, typically on 127.0.0.1 port 8080.

```bash
# Verify that the listener is active
ss -ltnp | grep 8080
```

The `ss` command shows listening sockets. If the expected port is absent, check the Proxy settings in Burp rather than assuming a firewall problem.

## Listener and browser configuration

The listener defines an address and port on which Burp accepts connections. The default is 127.0.0.1:8080. This loopback address keeps traffic on the tester's machine.

Burp's browser is preconfigured to use the listener and to trust Burp's CA, so it is the recommended option. If using an external browser, set both the HTTP and HTTPS proxy fields to the listener address. Many browsers keep separate fields, and configuring only one leaves HTTPS traffic bypassing the proxy. Then install the CA certificate as described in [[Certificate-Installation]].

The proxy also offers an in browser interface. Visiting `http://burpsuite` or the listener address while the proxy is active shows a page from which the CA certificate can be downloaded. PortSwigger documents this in the certificate installation guide.

## The Proxy user interface

The Proxy tab contains several sub tabs.

Intercept shows the currently paused message. The main controls are Forward, which sends the message onward, and Drop, which discards it. Additional actions send the message to other tools or change the request method.

HTTP history is a table of captured messages. Columns include the request number, method, host, path, status, length, MIME type, and extension. Columns can be filtered and, in many versions, customised.

WebSockets history records frames after an HTTP upgrade.

Match and replace holds rules that rewrite messages automatically.

Settings controls the listener, intercept behaviour, and miscellaneous options.

## How traffic moves through the proxy

The diagram shows the core path.

```mermaid
flowchart TD
    A["Browser sends a request"] --> B["Proxy listener accepts it"]
    B --> C{"Should it be paused"}
    C -->|yes| D["Intercept tab shows the message"]
    D --> E["Tester edits and presses Forward"]
    C -->|no| F["Request is forwarded immediately"]
    E --> G["Target application receives the request"]
    F --> G
    G --> H["Response returns through the proxy"]
    H --> I["HTTP history records both messages"]
    I --> J["Browser receives the response"]
```

The paused state at D is the source of the tester's power. Until Forward is pressed, the server has seen nothing.

## Intercept behaviour

Interception is controlled by a toggle and by rules. A rule can match on URL, method, parameter, header, or content type. When a rule matches, the message pauses even if the main toggle is off in some configurations, so review rules carefully.

Turn interception off during general browsing. Beginners often leave it on and find that the browser appears to hang while dozens of requests wait.

Response interception pauses the server's answer before the browser receives it. It is configured through rules and is useful for testing client side behaviour or observing temporary values.

## Practical workflow

A first session follows a short script.

1. Start Burp and open Burp's browser.
2. Confirm the listener is running and Intercept is off.
3. Browse the local lab application.
4. Confirm requests appear in HTTP history.
5. Select a request and read both the request and response.
6. Right click and send it to Repeater.
7. Turn Intercept on, submit a form, and read the paused request.
8. Change one header and press Forward.
9. Turn Intercept off and review the result in history.

## Verification with curl

Curl can be pointed at the listener directly.

```bash
# Send an HTTP request through the proxy
curl -i --proxy http://127.0.0.1:8080 http://127.0.0.1:8081/

# Send an HTTPS request through the proxy with an explicit lab CA
curl -i --proxy http://127.0.0.1:8080 --cacert burp-lab-ca.crt https://lab.local:8443/

# Display the certificate presented by the proxy
openssl s_client -proxy 127.0.0.1:8080 -connect lab.local:8443 </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject
```

The `--proxy` flag supplies the listener. `--cacert` trusts a single CA for the request. The `openssl s_client -proxy` form shows the certificate chain seen through the proxy. Ports are illustrative and must be checked against your lab.

> [!warning]+ Illustrative output
>
> Certificate subjects and port numbers depend on your setup. Record what you observe. Do not copy example values into a report.

## Security analysis

The proxy captures everything, including credentials. Use lab accounts and dummy data. Delete captured traffic after the exercise. A shared machine requires extra care because the CA private key is stored locally.

From the application's perspective, the proxy proves that client side validation is not a security control. Any header, cookie, method, or body value can be changed before the request reaches the server. Server side validation is therefore mandatory.

## Edition specific capabilities

The proxy and its core features are Community capabilities. Automatic scanning, Collaborator, saved project files, the global search function, and automatic crawling are Professional features. The "Explain selected text" feature in the message editor is marked Pro only in the official documentation. Do not write a Community lab that depends on it.

## Advanced topics

Invisible proxying supports clients that cannot be configured to use a proxy, such as some non browser applications. It is documented by PortSwigger as an advanced proxy configuration. Upstream proxy chaining sends Burp's traffic through another proxy, which is configured in network settings.

HTTP/2 support lets Burp display messages that use the binary protocol in a readable form. WebSockets are handled through a separate history after the upgrade handshake.

## Common mistakes

The most common error is configuring only the HTTP proxy field. The second is leaving interception enabled after finishing. The third is assuming a host entry is sufficient for HTTPS without installing the CA. The fourth is running a personal browser through the proxy and capturing private data.

## Cleanup

Turn off interception, remove match rules, close the lab browser, close Burp, delete captured sensitive data, and restore the virtual machine snapshot.

## History and role in the product family

The proxy was the original component of Burp Suite and remains the entry point for manual testing. PortSwigger built the rest of the toolkit around the messages it captures. That design is why almost every workflow begins with browsing through the proxy and ends with a message being sent to another tool.

The proxy is available in both desktop editions. The official comparison states that Community includes HTTP and HTTPS proxying with HTTP and WebSockets history. Professional adds automation around the captured traffic but does not change the basic proxy behaviour. A learner can therefore master the proxy in Community and carry the skill directly into Professional.

## Detailed listener behaviour

When the browser connects to the listener, Burp accepts the TCP connection and reads the request. If TLS is involved, Burp presents a certificate it generated for that host and signed with its local CA. The browser must trust that CA for the connection to proceed. PortSwigger documents that this CA is generated on first launch and stored locally.

After the request is complete, Burp decides whether to pause it. The decision depends on the Intercept toggle and on intercept rules. If the message is forwarded, Burp opens a separate connection to the real server and sends the edited request. The response comes back on that connection and is then sent to the browser on the original one. Two TLS sessions exist for HTTPS, not one.

This separation explains several observations. A server may see a different User-Agent from the browser if a rule rewrote it. A packet capture shows two connections rather than one. A certificate inspection through the proxy shows Burp's issuer rather than the application's.

## Interface details

The Intercept tab provides Forward and Drop plus an action menu. Forward sends the message. Drop discards it. The action menu allows the message to be sent to other tools or to change its request method.

HTTP history provides a filter bar and a table. The filter bar accepts MIME types, status codes, extensions, and scope. The table columns can be customised in many versions. Selecting a row shows the request and response.

The WebSockets history tab appears when WebSocket traffic is present. The handshake is in HTTP history; frames are in the WebSockets history.

The Match and replace tab holds rewriting rules. The Settings tab controls listeners and miscellaneous proxy behaviour.

## A structured lab exercise

The following exercise builds competence with the proxy in a single session.

Phase one sets up. Start Burp, confirm the listener, and open Burp's browser. Confirm that HTTP history is initially empty for the lab host.

Phase two captures. Browse the login page and submit dummy credentials. Identify the POST request in history and read the Set-Cookie header in its response.

Phase three edits. Send the request to Repeater and change one parameter. Resend and compare the response.

Phase four intercepts. Enable interception, submit the form again, and read the paused request. Change one header and forward it. Disable interception.

Phase five verifies. Use curl with the proxy flag to send a request with a distinctive query value. Filter history for that value and confirm the entry.

Phase six cleans up. Remove any rules, close the browser, close Burp, and restore the lab snapshot.

## Security considerations

The proxy stores credentials. Use lab accounts only. The CA private key is stored locally and must be protected. The captured traffic is evidence and should be redacted before sharing.

From an application perspective, the proxy shows that the client is untrusted. Any header, cookie, method, or body field can be changed. Server side validation is mandatory. This is the link between the proxy and every vulnerability class in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## Edition boundaries

Proxy, Intercept, HTTP history, WebSockets history, and match and replace are Community features. The global search function, the web vulnerability scanner, Collaborator, saved project files, and automatic crawling are Professional. The "Explain selected text" feature in the message editor is marked Pro only in the official documentation. A Community lab must not depend on those features.

## Background and development

the Burp Proxy tool is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. Proxy captures and controls the messages that every other tool consumes. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. the Burp Proxy tool fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Enable interception, edit one header in a paused request, and forward it to the lab application.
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

the Burp Proxy tool produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. Proxy captures and controls the messages that every other tool consumes. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

Interception that is left enabled makes the browser appear frozen and blocks later work. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does the Burp Proxy tool answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Proxy-Configuration-Burp]], [[HTTP-History]], [[Request-Interception]], and [[Certificate-Installation]]. Testing workflow is in [[Web-Security-Testing-Methodology]].

## References

- [Burp Proxy documentation](https://portswigger.net/burp/documentation/desktop/tools/proxy) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Intercepting HTTP traffic](https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic) — PortSwigger, current. Accessed 2026-11-25.
- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
