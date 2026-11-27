---
title: Burp Suite Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, web-security, proxy, burp-suite, portswigger]
url: https://portswigger.net/burp/documentation
related_modules: ["07-Web-Security", "08-Penetration-Testing", "05-Linux-and-Ethical-Hacking-Tools"]
---

# Burp Suite Cheat Sheet

> [!info]+ Key idea
>
> Burp Suite is an integrated platform for testing web applications. It places an intercepting proxy between your browser and the target so you can view, repeat, and modify requests. Use it only in a lab or against systems with written permission.

## 1. Topic and purpose

Burp Suite is a Java application developed by PortSwigger. It has a free Community edition and paid Professional and Enterprise editions. The Community edition includes the Proxy, Repeater, Decoder, Comparer, Sequencer, and a limited active scanner. The Professional edition adds a full scanner, an unlimited Intruder, and extra collaboration tools.

The purpose of Burp Suite is to make HTTP traffic visible and controllable. A browser normally hides the requests it sends. Burp shows each request and response as plain text. You can stop a request, edit a parameter, and forward it. This lets you test how an application responds to unusual input.

Burp also works as a web vulnerability scanner. Passive scanning watches traffic without sending new requests. Active scanning sends crafted requests to look for issues such as SQL injection or cross-site scripting. Always point the scanner at an authorized target.

## 2. Prerequisites

- A 64-bit operating system with a current Java runtime or the bundled installer.
- A local web application or an intentionally vulnerable lab. Good choices include OWASP Juice Shop, DVWA, or a PortSwigger Web Security Academy lab.
- A browser that can use a local HTTP proxy. Firefox has its own proxy settings. Chrome can inherit system proxy settings.
- Basic knowledge of HTTP requests, responses, headers, status codes, and cookies. See `07-Web-Security/` in this vault.
- Written permission for any target that is not your own lab.

> [!warning]+ Legal boundary
>
> Do not intercept, scan, or attack systems you do not own. Burp logs full request and response bodies. Those bodies may contain personal data. Store project files securely and delete them when the test ends.

## 3. Architecture and traffic flow

Burp starts a local proxy listener. By default it listens on `127.0.0.1:8080`. You configure your browser to send traffic to that address. Burp then forwards the traffic to the real destination.

```mermaid
flowchart TD
  A["Browser on port 8080"] --> B["Burp Proxy listener"]
  B --> C["Proxy intercepts request"]
  C --> D["Repeater or Intruder modifies request"]
  D --> E["Burp sends request to target"]
  E --> F["Target returns response"]
  F --> G["Burp shows response in HTTP history"]
```

The diagram shows the path of a request. The browser hands traffic to Burp. Burp can stop the request so you can edit it. The target response returns through Burp and appears in the HTTP history. This design is why Burp sees both sides of the conversation.

## 4. Command and feature summary

Burp is mainly a graphical tool. It also offers a headless mode for automation. The table lists the main components and how you start them.

| Component or command | Syntax or location | Purpose |
|---|---|---|
| Start Burp GUI | `java -jar burp-suite.jar` | Launch the desktop application |
| Headless scan | `java -jar burp-suite.jar --headless` | Run without a graphical interface |
| Project file | `java -jar burp-suite.jar project.burp` | Open a saved project |
| Proxy | Proxy > Intercept | Stop and edit requests |
| HTTP history | Proxy > HTTP history | Review all traffic |
| Repeater | Repeater tab | Send one request repeatedly |
| Intruder | Intruder tab | Fuzz a parameter with a payload list |
| Decoder | Decoder tab | Encode and decode data |
| Comparer | Comparer tab | Diff two requests or responses |
| Sequencer | Sequencer tab | Test token randomness |
| Scanner | Dashboard > Scan | Find vulnerabilities automatically |

## 5. Syntax and basic invocation

The graphical application needs no command syntax. You install it and start it. The examples below show the launcher forms and the proxy address format.

```bash
# Start the Community edition from the jar file.
java -jar /opt/burp/burp-suite.jar

# Open an existing project file.
java -jar /opt/burp/burp-suite.jar /labs/shop.burp

# Run a headless scan with a configuration file (Professional only).
java -jar /opt/burp/burp-suite.jar --headless --project-file=/labs/shop.burp --config-file=/labs/scan.json
```

```text
Proxy address format: 127.0.0.1:8080
Browser HTTP proxy:   http://127.0.0.1:8080
Browser HTTPS proxy:  http://127.0.0.1:8080
```

The `--headless` flag removes the graphical window. The `--project-file` flag opens a saved project. The `--config-file` flag loads scan settings. These flags are available in the Professional edition. Syntax may change between releases. Check the official documentation before relying on a flag in a script.

## 6. Parameters and settings explained

| Setting | Default | Meaning |
|---|---|---|
| Proxy listener port | 8080 | Port the browser connects to |
| Proxy listener interface | 127.0.0.1 | Loopback address only |
| Intercept on | Enabled by default | Requests stop for manual review |
| And URL match | Blank | Only stop requests whose URL contains this text |
| And method | Blank | Only stop requests with this HTTP method |
| TLS certificate | Burp CA certificate | Certificate presented to the browser |
| Upstream proxy | None | Another proxy Burp forwards to |
| Threads (Intruder) | Limited in Community | Parallel request count |

The listener address matters. A value of `0.0.0.0` exposes the proxy to your local network. Keep the default loopback value unless you have a specific lab reason.

## 7. Practical examples in an authorized lab

### Example A: intercept and edit a request

1. Start Burp and leave Intercept on.
2. Set your browser proxy to `127.0.0.1:8080`.
3. Browse to `http://lab-app.local/login`.
4. In Burp, find the POST request to `/login`.
5. Change the `username` field to a test value such as `testuser-lab`.
6. Click Forward. The browser shows the server response.

### Example B: replay a request with Repeater

1. Right-click a request in Proxy > HTTP history.
2. Choose Send to Repeater.
3. Open the Repeater tab.
4. Edit the parameter value.
5. Click Send.
6. Compare the status code and body with the original response.

### Example C: fuzz a parameter with Intruder

```text
POST /login HTTP/1.1
Host: lab-app.local
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=§guest§&password=test
```

The `§` marks mark the payload position. Intruder replaces the marked text with each item in your payload list. Use a small synthetic word list in your own lab. Do not run Intruder against a public site.

### Example D: decode data

1. Copy a Base64 value from a request.
2. Open the Decoder tab.
3. Paste the value.
4. Choose Decode as Base64.
5. Read the plain text result.

## 8. Output format and interpretation

Burp shows requests and responses in the HTTP history table. Each row has an index, method, URL, status, length, MIME type, and time. A longer response length often means a different page. Check the body before you draw conclusions.

Repeater shows the raw request on the left and the raw response on the right. A status of `200 OK` means the request succeeded. A status of `302 Found` means a redirect. A status of `403 Forbidden` means access was denied. A `500 Internal Server Error` can reveal a stack trace. Treat any trace as sensitive data.

Scanner findings appear on the Dashboard. Each issue has a name, severity, confidence, and affected URL. Manual verification is required. A scanner reports possibilities, not proof.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Browser shows proxy error | Burp is not running or port is wrong | Start Burp and check port 8080 |
| `ERR_CONNECTION_REFUSED` | Listener bound to a different interface | Set listener to `127.0.0.1` |
| HTTPS certificate warning | Burp CA certificate not trusted | Install the Burp CA in the browser |
| Intercept queue grows | Intercept left on | Turn Intercept off after editing |
| Empty HTTP history | Browser bypasses the proxy | Check browser and system proxy settings |
| Scanner makes no requests | Target out of scope | Add the target to the scope settings |
| Intruder is slow | Too many threads or large list | Reduce threads and payload size |

## 10. Troubleshooting

Work through these checks in order. First confirm Burp is running. Second confirm the listener is active under Proxy settings. Third confirm the browser proxy address matches the listener. Fourth clear the browser cache and reload. Fifth install the Burp CA certificate for HTTPS traffic.

If HTTPS still fails, check the site uses certificate pinning. Some applications reject any certificate except their own. Burp cannot inspect that traffic without extra tooling. Note the limitation in your report instead of forcing it.

If requests appear but responses do not, check for an upstream proxy. Corporate networks sometimes require one. Enter it under Project options > Upstream proxy servers.

## 11. Security considerations

- Burp stores everything in the project file. Use a strong password for Professional projects.
- Do not share project files. They contain cookies, tokens, and personal data.
- Keep scope tight. Add only the lab host to the target scope.
- Turn off passive and active scanning when you finish. A running scanner keeps sending traffic.
- Burp updates often. Check release notes before using a new version in a test.
- Install the Burp CA certificate only in a test browser profile. Do not trust it in your main profile.

## 12. Limitations

The Community edition limits scan speed and Intruder threads. It does not include the full active scanner. Automated results need manual confirmation. Burp cannot test protocols it does not understand, such as custom binary protocols. Single-page applications that rely heavily on WebSockets need extra configuration.

## 13. A repeatable learning workflow

Use the same workflow every time you practise in a lab. Repetition builds speed and reduces mistakes.

1. Define the scope. Write down the host names and paths you are allowed to test.
2. Configure the browser profile. Use a separate profile with the proxy set.
3. Visit the application once with Intercept off. This populates the HTTP history.
4. Review the history. Identify parameters, cookies, headers, and API calls.
5. Pick one parameter. Send the request to Repeater.
6. Change one value at a time. Observe the status code, length, and body.
7. Record what you changed and what happened. Use a plain text notebook.
8. Turn Intercept off and close the browser profile when you finish.

This workflow teaches observation before automation. Beginners often jump straight to the scanner. That habit hides how the application works. Repeater gives faster feedback because you control each change. Use the scanner only after you understand the request structure.

## 14. Key terms

An intercepting proxy is a program that sits between a client and a server and relays traffic. A payload is a piece of data you send to test how an application reacts. A parameter is a named value in a request, such as `username=guest`. A scope is the set of targets you are allowed to test. A finding is a possible security issue reported by a tool.

A cookie is a small piece of data stored by the browser and sent with later requests. A token is a value that proves identity or state. A status code is a three-digit number in the response line that describes the result. A header is a name and value pair in the request or response metadata.

## References

- [Burp Suite Documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. URL not fetched during this session, marked `UNVERIFIED`.

Related vault paths: `07-Web-Security/`, `08-Penetration-Testing/`, `15-References-and-Resources/Cheat-Sheets/OWASP-ZAP-Cheat-Sheet.md`. Use these paths to connect this cheat sheet to the wider vault.
