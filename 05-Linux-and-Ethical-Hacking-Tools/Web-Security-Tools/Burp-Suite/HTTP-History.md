---
title: Burp HTTP History
aliases:
  - HTTP-History
  - Burp HTTP History
tags:
  - burp-suite
  - proxy
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Burp HTTP History

> [!info]+ Key idea
>
> HTTP history is the ordered record of every request and response that passed through Burp Proxy. It is the primary evidence store for manual testing and the starting point for sending messages to other tools.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What HTTP history is

HTTP history is a table maintained by the Proxy tool. Each row represents one request and its response. The table records the order of messages, which makes it possible to reconstruct a user's browsing session. Selecting a row shows the full request and response in the message viewer.

History is populated automatically as traffic passes through the proxy. There is no need to enable recording; it is the default behaviour. The only requirement is that the browser actually sends traffic through the listener.

> [!note+] Authorized lab only
>
> All traffic shown in these examples comes from a local intentionally vulnerable application. Configure a dedicated browser profile so that personal browsing is never recorded.

## Reading the table

A typical row contains several columns.

The number is a sequential identifier for the request. It is useful for referring to a specific message in notes.

The method shows GET, POST, or another verb.

The URL shows the host and path, including the query string.

The status column shows the response status code, such as 200 or 302.

The length column shows the response size in bytes. This is one of the main signals in response analysis.

The MIME type shows the declared content type, such as HTML or JSON.

Additional columns such as time, cookies, and parameters may be available depending on the version. Columns can be customised in many installations.

## Filtering

A busy application produces hundreds of rows. Filtering makes the list usable.

Filters can restrict by MIME type, status code, file extension, host, path, or time. A common filter hides static resources such as images and stylesheets so that only dynamic requests remain. Another common filter shows only in scope items.

To filter for a specific test, use the path field. For example, entering `/login` shows only login requests. This is especially useful in Community Edition, where the global search function is not available.

> [!warning]+ Filters change what you see
>
> A filter does not delete traffic. If a request seems to be missing from history, clear the filters before concluding that it was never captured.

## How messages arrive in history

The diagram shows the relationship between the proxy and history.

```mermaid
flowchart TD
    A["Browser sends a request"] --> B["Proxy listener accepts it"]
    B --> C["Intercept may pause the message"]
    C --> D["Request is forwarded to the server"]
    D --> E["Server returns a response"]
    E --> F["Proxy records request and response"]
    F --> G["HTTP history row is created"]
    G --> H["Row can be sent to Repeater or Intruder"]
```

Notice that recording happens after the response arrives. If a request is dropped at interception, no complete row is created. If a response never returns, the row may be incomplete.

## Common workflows

History supports several recurring tasks.

To inspect a request, click the row and read the request pane and response pane. Use the raw view for exact bytes and the pretty view for structured content.

To repeat a request, right click the row and choose Send to Repeater. The original row remains unchanged; Repeater works on a copy.

To fuzz a parameter, right click and choose Send to Intruder.

To decode a value, select the text in the message editor and send it to Decoder.

To compare two messages, send each to Comparer.

To mark a row for later, add a comment or highlight if your edition supports it. Otherwise keep a separate note with the request number.

## Practical example

A login test produces a useful history sequence.

The first row is a GET of the login page, returning 200. The second row is a POST to `/login` with dummy credentials, returning 302 with a Set-Cookie header. The third row is a GET of the dashboard with the new cookie, returning 200. The fourth row is a POST with an incorrect password, returning 200 with an error page.

Reading these four rows in order explains the authentication flow completely. The status, length, and headers show where the session was created and how failure differs from success.

## Verification commands

Curl can confirm that a specific request appears in history.

```bash
# Generate a distinctive request through the proxy
curl -i --proxy http://127.0.0.1:8080 "http://127.0.0.1:8081/?labmark=abc123"

# Confirm a local server is reachable without the proxy for comparison
curl -i "http://127.0.0.1:8081/?labmark=abc123"
```

After the first command, filter history for `labmark` and confirm that the request appears. This is a quick way to verify that the browser or command line client is really using the proxy.

## Security analysis

History contains evidence, and evidence can be sensitive. Session cookies, tokens, and submitted form values are stored in the messages. In Community Edition the history lives in memory and disappears when Burp closes. In Professional, a saved project preserves it on disk. Either way, do not share a raw history export without redaction.

From a testing viewpoint, history prevents the most common analysis error: losing track of what was sent. Always refer back to the exact row when writing a finding.

## Edition specific capabilities

HTTP history is a Community feature according to the official product comparison. WebSockets history is also listed under proxy history in Community. The global search function, which would find a string across all history entries at once, is a Professional capability. Community users should filter history manually. Adding custom columns and filtering with scripts are documented features, but availability should be confirmed in your version.

## Advanced topics

WebSockets history records frames after an HTTP upgrade. The handshake appears in HTTP history, while the frames appear in the separate WebSockets history.

Filtering with scripts allows custom logic to decide which rows are shown. This is documented by PortSwigger and requires an extension or script feature that may be edition dependent.

Annotations and comments help organise a large test. If your edition does not support them, an external note keyed by request number works just as well.

## Common mistakes

A common error is assuming that a hidden row was not captured; the filter is usually the cause. Another is sending a request to Repeater and then editing the history row by mistake. A third is writing a report from memory instead of from the recorded messages.

## Cleanup

Clear filters, close the lab browser, close Burp without saving sensitive traffic, and restore the virtual machine snapshot. Delete any exported history files after use.

## History as evidence

HTTP history is more than a display. It is the chronological record of a test session and the source of most evidence. Because it records exact bytes, a reader can replay a message later and confirm what happened. This is why a report should reference request numbers rather than descriptions alone.

In Community Edition the history exists only in memory and disappears when Burp closes. A tester who relies on it without taking notes will lose the evidence. Save interesting requests to files or record the exact values in a log. In Professional, a project file preserves history, but it must be handled as sensitive data because it contains cookies and tokens.

## Filtering strategies

A large session produces a large table. Filtering is the skill that makes it usable.

Filter by host first, then by path. Excluding static extensions such as css, js, png, and ico often removes most of the noise.

Filter by status when hunting errors. A cluster of 500 responses after a parameter change deserves attention.

Filter by MIME type when looking for API responses. JSON entries are usually more interesting than images.

Filter by time when a background process changed state. A request that appeared exactly when a token rotated may explain an anomaly.

Clear all filters before concluding that a request was not captured. A hidden row is not a missing row.

## Annotating entries

Comments and highlighting help organise a large history. Where the edition supports them, use a short consistent scheme. Mark the baseline request, the successful test, and the failed control. Avoid marking everything, because then nothing stands out.

If annotations are unavailable, keep an external table keyed by request number. Include the hypothesis and the observed result. This works in every edition and survives Burp closing.

## Common workflows in detail

Sending to Repeater creates a copy for controlled experiments. The history entry remains unchanged. This is useful because the original records the true browser request.

Sending to Intruder uses the message as a template. Payload markers are added automatically around parameter values and can be adjusted.

Sending to Decoder applies transformations to a selected string, such as a cookie value.

Sending to Comparer loads the message as one side of a comparison.

Requesting a scan is a Professional action and uses the message as a seed. It is not available in Community.

## Troubleshooting history

If history is empty, check that the browser uses the listener and that the listener is running. Confirm with curl through the proxy.

If some requests are missing, clear filters. Check whether the requests were HTTPS and whether the browser's HTTPS proxy field is set.

If an entry shows no response, the connection may have failed or the request may have been dropped. Repeat it.

If a request appears twice with different values, a match and replace rule or a browser extension may be modifying it. Inspect the raw messages.

## Limitations

History records what passed through the proxy, not everything the browser did. Connections that bypass the proxy are invisible. WebSocket frames are in a separate history. Server side activity that produces no HTTP response is not visible.

History also reflects the edited message, not the original browser intent. The tester sees what was forwarded. That is exactly what the server received, which is what matters for testing.

## Background and development

Burp HTTP history is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. History is the chronological evidence store for a manual test session. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. Burp HTTP history fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Filter history for a distinctive query value and confirm that the request was captured.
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

Burp HTTP history produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. History is the chronological evidence store for a manual test session. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

A hidden row caused by a filter is not a request that was never captured. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does Burp HTTP history answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Where to go next

## Where to go next

Read [[Proxy-Burp]], [[Response-Analysis-Burp]], [[Repeater]], and [[Security-Testing-Reports]]. Testing process is in [[Web-Security-Testing-Methodology]].

The vulnerability theory that gives this tool its purpose is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Filtering HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history/filter-settings) — PortSwigger, current. Accessed 2026-11-25.
- [Burp WebSockets history](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
