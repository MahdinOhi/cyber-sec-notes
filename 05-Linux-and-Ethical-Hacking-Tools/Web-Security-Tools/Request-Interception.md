---
title: Request Interception
aliases:
  - Request-Interception
  - Intercepting HTTP Requests
tags:
  - web-security
  - proxy
  - burp-suite
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Request Interception

> [!info]+ Key idea
>
> Request interception pauses a message inside the proxy before it reaches the server. This pause is what allows a tester to edit any part of a request, turning the browser's hidden behaviour into observable and controllable input.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What interception really means

When interception is enabled, Burp holds matching requests in the Intercept tab. The browser is waiting for a response that has not been produced yet, because the request has not been forwarded. Nothing has reached the application. The tester can read the message, edit it, forward it, or drop it.

This is different from filtering. A filter decides which messages are displayed or logged. Interception decides which messages stop moving. Confusing the two leads to surprising behaviour, such as a message that is hidden by a filter but still forwarded normally.

> [!note]+ Related notes
>
> The proxy as a whole is described in [[Web-Proxy-Fundamentals]] and [[Proxy-Burp]]. Editing technique is in [[Request-Manipulation]]. This note concentrates on the act of pausing and controlling requests.

## The interception control loop

The normal loop has five steps.

1. Enable interception in the Proxy Intercept tab.
2. Cause the browser to send a request, for example by submitting a form.
3. Read the paused message and decide what to change.
4. Edit the message in the raw view.
5. Press Forward to send it, or Drop to discard it.

The diagram below shows where the pause sits.

```mermaid
flowchart TD
    A["Browser sends a request"] --> B["Proxy listener receives it"]
    B --> C["Intercept rule matches"]
    C --> D["Request is paused and displayed"]
    D --> E["Tester reads and edits"]
    E --> F["Forward sends the edited request"]
    E --> G["Drop discards the request"]
    F --> H["Server responds through the proxy"]
    G --> I["Browser receives an error or nothing"]
```

## What can be changed

Almost every byte of a request can be edited.

The method can be changed from GET to POST or another verb. The path and query can be altered, including identifiers and hidden parameters. Headers can be added, removed, or rewritten, including Host, Referer, Origin, Cookie, and custom headers. The body can be replaced with a different structure, such as changing form data to JSON.

Derived fields need attention. Content-Length must describe the body accurately. Burp updates it automatically when you edit in its message editor, but hand written requests do not. If a request uses a CSRF token tied to the session, changing other values may invalidate it.

## Intercept rules

Burp allows rules that decide which requests are paused automatically. A rule can match on the URL, the method, the presence of a parameter, a header value, or a content type.

Rules are useful when a page generates dozens of background requests and you only care about one form submission. Without a rule, every request stops and testing becomes tedious.

In a lab exercise, a simple rule that matches the login path is enough. Be careful to remove or disable rules afterwards, because an old rule can silently affect later work.

> [!warning]+ Do not leave stale rules
>
> A match rule from an earlier exercise may pause requests you expected to pass through, or rewrite a header without your noticing. Review the rule list at the start of every session.

## Practical example with curl and netcat

To understand what interception edits, it helps to write a request by hand.

```bash
nc 127.0.0.1 8080
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded
Content-Length: 27
Cookie: session=demo
Connection: close

username=test&password=test
```

In Burp, the same request appears in the Intercept tab and the body can be edited by typing. After pressing Forward, Burp recalculates the length and sends it.

To send a modified request without a browser, curl is convenient.

```bash
# Remove a cookie by simply not supplying it
curl -i -d "username=test&password=test" http://127.0.0.1:8080/login

# Change the method and parameter location
curl -i -X GET "http://127.0.0.1:8080/login?username=test&password=test"

# Add a custom header that a browser would not normally send
curl -i -H "X-Lab-Role: admin" -d "username=test" http://127.0.0.1:8080/login
```

All targets are local lab addresses and credentials are dummy values. The third command tests whether the application trusts a client supplied role, which is a legitimate lab exercise.

## Interception workflow for a login form

A beginner benefits from a concrete routine.

Open Burp's browser and navigate to the lab login page. Turn on interception. Fill in the form with dummy credentials and click submit. The request appears paused. Read the request line, note the path and method, and read the body.

Make one change, such as adding an extra parameter. Press Forward. Turn interception off and watch the browser's response. Find the request in HTTP history and compare it with a baseline captured earlier.

Then send the request to Repeater for careful experiments. Repeater lets you replay without involving the browser, which is cleaner and faster. The interception step is mainly for capturing a genuine request and for observing how a real browser builds it.

## Security analysis

Interception demonstrates that client side controls are not security controls. A disabled button, a maximum length attribute, a hidden field, and a JavaScript validation routine all exist on the client. A proxy user ignores them.

From the server's perspective, every intercepted value is untrusted input. Validation must be repeated on the server. This applies to length limits, allowed characters, role flags, prices, and any other value that affects a decision.

The tester's own security responsibilities are also real. Interception captures credentials and tokens. Use lab accounts, delete captured traffic after the exercise, and never store real credentials in a project file.

Detection of interception on a network is difficult when the proxy runs locally. Server side logs show only the modified requests. Defenders therefore rely on validating input rather than on detecting proxies.

## Edition specific capabilities

The Intercept tab and its controls are part of Burp Suite Community Edition. PortSwigger's official comparison lists the HTTP and HTTPS proxy and history in Community. Automatic scanning, Collaborator, saved project files, and the global search function are Professional features. Interception technique itself is identical in both editions.

Burp's browser is available in both and is preconfigured for the proxy. If using an external browser, install the CA certificate as described in [[Certificate-Installation]].

## Advanced topics

Response interception is the mirror image of request interception. It pauses the server's answer before the browser receives it. It is useful for testing client side validation or observing temporary values. It is configured through intercept rules rather than the main Intercept toggle in current versions.

Drop is not the same as a failed request. When you drop a request, the browser may retry or show a connection error. Do not interpret a dropped request as a server denial.

Interception and WebSockets differ. The HTTP upgrade request can be intercepted, but after the switch, frames are handled in a separate history and editing model.

Performance matters when interception is left on during a busy page load. Many paused requests can accumulate. Turn interception off during general browsing and enable it only for the request you want.

## Common mistakes

The most common error is forgetting to press Forward, then assuming the application is broken. The second is editing a request while interception is off and expecting the change to appear. The third is changing several fields at once, which makes results ambiguous. A fourth is leaving a response intercept rule active, so every page appears to hang.

## Cleanup

Turn off interception, remove custom rules, close the lab browser, delete captured traffic, and restore the virtual machine snapshot.

## Historical background

The ability to pause and edit a request is the defining feature that separated security testing proxies from ordinary network proxies. Early tools were simple relays with a text box. Modern tools such as Burp integrate interception with a history, a site map, and a set of tools that consume captured messages. The underlying idea has not changed: hold the message before it reaches the server and let a human decide what to do with it.

That pause is why client side controls are not security controls. A disabled form field, a maximum length attribute, or a JavaScript check exists in the browser. Once the request is paused in a proxy, none of those restrictions apply. The server receives exactly what the tester typed.

## Interception versus filtering

These two features are often confused. A filter changes which messages are displayed or logged. Interception changes whether a message continues toward the server.

A hidden request is still forwarded. A paused request is not. If a tester cannot find a request in history, the likely cause is a filter. If the browser has stopped responding, the likely cause is interception.

The distinction matters in troubleshooting. Clear filters to find missing traffic. Turn off interception to unblock a frozen browser. Doing the opposite wastes time.

## A complete interception exercise

A useful beginner exercise has six parts.

First, confirm the listener and open the lab application with interception off. Confirm that requests appear in history.

Second, turn interception on and submit a form. Read the paused request and identify the method, path, headers, and body without changing anything. Press Forward and observe the result.

Third, repeat the form submission and change one body parameter before forwarding. Compare the response with the baseline.

Fourth, repeat and change a header such as Referer. Observe whether the application behaves differently.

Fifth, drop a request rather than forwarding it. Observe that the browser receives an error or no response. Confirm that no matching response appears in history.

Sixth, turn interception off and send one more request to confirm that normal browsing resumes.

Each part teaches a different property: capture, reading, editing, header trust, dropping, and restoration.

## Response interception

The mirror of request interception pauses a response before the browser receives it. It is configured through rules rather than the main toggle in current Burp versions.

Response interception is useful for testing client side behaviour. A tester can change a value in the page before JavaScript reads it, or remove a security header and see how the browser reacts. It is also useful for observing temporary values that appear only in transit.

The response is recorded in history after the modification, so the raw message in Burp is the edited one. A report must state that a response was modified by the proxy if that fact matters to the finding.

## Practical limits

Interception does not scale. A page that makes fifty background requests will produce fifty pauses. Use rules to narrow what is paused, and leave interception off while browsing normally.

Interception requires the traffic to pass through the proxy. If the browser bypasses the listener, there is nothing to pause. Verify through HTTP history before assuming interception is broken.

Interception is not the same as editing a stored copy. For careful comparison, Repeater is the better tool. Use interception to capture a genuine request and to observe how a real browser builds it.

## Command reference for interception support

Several commands help verify what interception changed. Each is described with its purpose and the condition under which it is useful.

The `ss -ltnp` command lists listening TCP sockets with process names. Use it when a browser cannot connect to the listener. If the expected port is absent, Burp may not be running or may use a different port.

The `curl --proxy` option sends a single request through the listener. Use it to generate a predictable request when verifying that interception captures traffic. Confirm that the request appears in HTTP history.

The `curl -v` option prints both the request and response headers. Use it when a hand written request behaves unexpectedly and you need to see exactly what was sent.

The `nc` command opens a raw connection. Use it for learning the exact bytes of a request, not for routine testing. Always finish with a blank line after the headers.

The `openssl s_client` command shows the certificate presented on a TLS connection. Use it when interception works for HTTP but produces warnings for HTTPS.

> [!warning]+ Privileges and scope
>
> None of these commands require root privileges for a listener on a high port. All examples assume a local lab address. Do not point them at public systems.

## Troubleshooting interception

When a request does not pause, check four things in order. Confirm that interception is enabled. Confirm that the browser is using the listener. Confirm that no intercept rule excludes the path. Confirm that the message is HTTP rather than a WebSocket frame, which uses a different history.

When a browser appears frozen, check the Intercept tab for queued requests. Forward or drop them, then disable interception. A response intercept rule can cause the same symptom; review the rule list.

When an edited request produces an unexpected response, check whether a match and replace rule rewrote it after editing. Rules are applied before the Intercept view, so the displayed message is already modified.

When HTTPS produces a warning, the CA trust is the cause, not interception. Install the certificate in the lab browser profile and restart it.

## Interception in a professional workflow

A professional tester uses interception sparingly. It is for capturing genuine browser requests and for observing how a client builds a message. Most detailed experiments happen in Repeater, where requests are stored copies and can be replayed without a browser.

Interception is also used when a request must be changed at the exact moment it is sent, such as when a token is generated by JavaScript immediately before submission. In that case the live pause is essential because a stored copy would contain a stale token.

The disciplined pattern is capture, pause, edit once, forward, then move to Repeater for the real experiments. This keeps the browser state realistic while giving the tester full control for the detailed work.

## Quick reference summary

Interception pauses a message before the server sees it. Forward sends the edited message, Drop discards it. A filter hides a row but does not stop it. Use interception briefly to capture genuine requests, then move to Repeater for careful experiments. Turn interception off when finished.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. request interception is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

Read [[Proxy-Burp]], [[HTTP-History]], [[Request-Manipulation]], and [[Match-and-Replace]]. The testing process is in [[Web-Security-Testing-Methodology]].

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Proxy intercept messages](https://portswigger.net/burp/documentation/desktop/tools/proxy/intercept-messages) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Getting started with intercepting HTTP traffic](https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Modifying requests](https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
