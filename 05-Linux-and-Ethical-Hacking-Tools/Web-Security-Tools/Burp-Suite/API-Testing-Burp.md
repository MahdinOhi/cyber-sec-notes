---
title: API Testing with Burp Suite
aliases:
  - API-Testing-Burp
  - Burp API Testing
tags:
  - burp-suite
  - api
  - web-security
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# API Testing with Burp Suite

> [!info]+ Key idea
>
> API testing with Burp follows the same message model as ordinary web testing, but the messages are usually JSON and the surface is a set of documented or discovered endpoints rather than pages.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What changes when testing an API

An application programming interface responds with structured data instead of rendered HTML. The tester sends requests with methods such as GET, POST, PUT, PATCH, and DELETE, and reads status codes and JSON documents. There is no browser interface to guide the tester, so the request itself becomes the primary object of study.

PortSwigger documents a dedicated testing workflow for GraphQL and scanning workflows for API only targets. Those advanced workflows depend on Professional features. The manual techniques described here work in Community Edition.

> [!note+] Authorized lab only
>
> Use a local API in an intentionally vulnerable application such as Juice Shop. Never send API requests to a system you do not own.

## The API request model

An API request usually contains the following elements.

The method selects the operation. GET reads, POST creates, PUT replaces, PATCH modifies, and DELETE removes.

The path identifies the resource and may contain identifiers, such as `/api/v1/users/42`.

Query parameters filter or paginate results.

Headers carry authentication, content type, and sometimes a version. The Authorization header commonly contains a bearer token.

The body carries a JSON document describing the data to create or change.

The response usually contains a status code and a JSON document. Error responses may contain a structured error object.

## Mapping an API

There are several ways to discover endpoints in a lab.

Browse the application with Burp running and read HTTP history. Single page applications make API calls in the background, so wait for them to complete.

Look for a documentation endpoint. Many APIs publish an OpenAPI document that lists every route, method, and parameter. In a lab this is the fastest and most accurate map.

Read JavaScript files for path strings. A text search over saved files often reveals endpoints.

Use the site map to group discovered paths. In Community Edition the map is built from observed traffic only.

## How a request moves through Burp

```mermaid
flowchart TD
    A["API request from a browser or script"] --> B["Proxy listener"]
    B --> C["Intercept and HTTP history"]
    C --> D["Repeater for controlled edits"]
    D --> E["Lab API processes the request"]
    E --> F["JSON response returns through the proxy"]
    F --> G["Tester reads status and parsed body"]
```

There is no rendering layer, so the response in Burp is what the client receives. This makes response analysis simpler than for HTML pages.

## Practical workflow

1. Capture an API request in HTTP history.
2. Send it to Repeater.
3. Read the method, path, headers, and body.
4. Keep a baseline tab unchanged.
5. Change one parameter in the JSON body or path.
6. Send and compare status, length, and returned fields.
7. Test methods that the documentation does not intend, such as changing GET to DELETE on a read endpoint.
8. Remove the Authorization header and confirm that access is denied.
9. Change an identifier to another lab user's value and check the response.
10. Record evidence and replay interesting results.

## JSON manipulation

Burp's message editor has a pretty view that formats JSON. Edit in the raw view when exact bytes matter, and confirm that the Content-Length remains correct.

```json
{
  "username": "test",
  "role": "user",
  "owner_id": 1
}
```

Changing `role` to an administrative value tests whether the API trusts client supplied role data. Changing `owner_id` tests horizontal access control. Both are legitimate only in the lab.

## Verification commands

Curl is well suited to API testing because it handles JSON directly.

```bash
# A JSON POST with an explicit content type
curl -i -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer dummy" \
  -d '{"username":"test","role":"user"}' \
  http://127.0.0.1:8081/api/users

# Read another user's object with the same token
curl -i -H "Authorization: Bearer dummy" \
  http://127.0.0.1:8081/api/users/2

# Test a method the endpoint may not intend to support
curl -i -X DELETE -H "Authorization: Bearer dummy" \
  http://127.0.0.1:8081/api/users/2
```

The token value dummy stands in for a lab token. Obtain the real lab token from the application and keep it out of reports.

Python can parse responses for comparison.

```python
import requests

base = requests.get("http://127.0.0.1:8081/api/items/1").json()
test = requests.get("http://127.0.0.1:8081/api/items/2").json()

for key in sorted(set(base) | set(test)):
    if base.get(key) != test.get(key):
        print(key, "changed")
```

This prints only the fields that differ, which is more useful than a raw text comparison for JSON.

## Security analysis

APIs have the same vulnerability classes as HTML applications, but some issues are more common. Broken object level authorization appears when an identifier is changed and another user's record is returned. Mass assignment appears when a request field such as role is bound directly to an internal object. Excessive data exposure appears when the response contains fields the client should not see.

Rate limiting matters because APIs are often called by scripts. A tester should keep request rates low in the lab.

Mitigations are server side authorization on every endpoint, explicit allow lists for fields that may be set by clients, minimal response documents, and rate limits. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## Edition specific capabilities

Proxy, history, Repeater, Decoder, and Comparer are Community features and cover manual API testing. Intruder in Community is a slow demo but can still fuzz a small list. PortSwigger documents API only scans and GraphQL workflows; these require the Professional scanner and are not available in Community. Burp Collaborator is Pro only. The global search function is Pro, so finding a field across many responses must be done manually in Community.

## Advanced topics

GraphQL accepts structured queries in a JSON body. Testing it involves introspection queries and field level authorization checks. PortSwigger has a dedicated workflow for it.

WebSockets may carry API data after an HTTP upgrade. Burp records frames in a separate history.

API versioning means that the same logical endpoint exists under several paths. Test every version that is reachable, because older versions often lack newer checks.

## Common mistakes

A common error is assuming that a 200 status means the operation succeeded; APIs often return 200 with an error object in the body. Another is ignoring response fields that the client never displays. A third is sending a JSON body with a form content type, which makes the server parse nothing.

## Cleanup

Revoke lab tokens, close Repeater tabs, delete saved response files, close the lab browser, and restore the virtual machine snapshot.

## Background and development

API testing with Burp is best understood as part of the wider evolution of web security tooling. Early applications were simple enough that a tester could read every request by eye. As applications grew, tools were created to capture, replay, and compare messages at scale. API testing focuses on structured endpoints rather than rendered pages. This history explains why the feature set is organised as it is and why some capabilities are shared between tools while others are separated by edition.

The current implementation reflects years of feedback from professional testers. PortSwigger organises its documentation around a testing workflow that moves from defining scope, through mapping and analysis, to testing and reporting. API testing with Burp fits into that workflow at a particular point. Knowing the point makes it possible to use the feature deliberately rather than by accident.

## Practical workflow in a local lab

A reliable lab session follows a similar pattern regardless of the feature involved.

1. Confirm that the scope names only the local application and that the proxy listener is running.
2. Capture a genuine request from the browser through the proxy.
3. Keep an untouched baseline copy before changing anything.
4. Change exactly one property of the request or configuration.
5. Capture a JSON request, change one field, and read the returned status and document.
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

API testing with Burp produces observations that become evidence only when they are recorded precisely. Save the request and response pair, note the exact value that changed, and describe the difference in words. A screenshot shows what the browser displayed but not what the server received, so it should accompany the raw message rather than replace it.

Redact cookies and tokens before sharing any captured message. A token pasted into a report may still be usable, and a report containing real credentials is a liability. Keep evidence in the lab folder and delete it when the exercise is complete. State the Burp edition in the report, because the available features differ between Community and Professional.

## Interaction with other tools

No tool works alone. A message captured by the proxy can be edited in Repeater, decoded in Decoder, compared in Comparer, or used as a template in Intruder. API testing focuses on structured endpoints rather than rendered pages. Knowing which tool answers which question is part of the skill. Use the simplest tool that answers the question and move to a more powerful one only when the simple answer is insufficient.

The edition boundary is part of this picture. Community Edition provides the proxy, HTTP history, Repeater, Decoder, Comparer, Sequencer, and a demo Intruder. Professional adds the full Intruder, the web vulnerability scanner, Collaborator, saved project files, the global search function, and automatic content discovery. A lab exercise must state which edition it assumes so that no reader is asked to use a missing feature.

## Limitations and misconceptions

An API may return 200 with an error object, so the status code alone is not enough. A tool reports what it can observe, not the whole truth about an application. A blocked response in a browser may still have reached the server. A status code may be misleading. A token that looks random may be predictable. The tester's job is to interpret observations in context and to say clearly what is known and what is only suspected.

Another common misconception is that automation replaces understanding. It does not. Automated results are leads that require manual validation. A tester who cannot explain a result in plain language should not present it as a finding. The learning objective is understanding, not the accumulation of tool screenshots.

## Common errors and their fixes

Several errors recur across sessions. A stale filter hides traffic that was captured normally; clear the filters before concluding that a request is missing. A left over match and replace rule rewrites messages in every tool; disable the rules and resend. An old cookie in a Repeater tab makes a response reflect the wrong account; capture a fresh request. Interception that remains enabled blocks browsing; forward or drop the paused messages and turn it off.

Each error has the same remedy in principle. Return to a known baseline, remove the most recent change, and retest. Working one change at a time makes this straightforward. Working quickly with many changes makes it almost impossible.

## Review questions

1. What question does API testing with Burp answer that an ordinary browser cannot?
2. Which edition features does the lab exercise rely on, and are they present in Community Edition?
3. What would you change to confirm that an observed difference was caused by your edit rather than by background noise?
4. How would you verify that a fix worked after the issue was reported?

Answering these without looking at the tool is a useful test of understanding. If an answer is unclear, revisit the relevant section of the note before continuing.

## Safety recap

Keep every exercise inside an authorised lab. Use a host only network, an intentionally vulnerable application, and dummy credentials. Never point a proxy, a scanner, or a fuzzing tool at a system you do not own. Take a snapshot before any active test and restore it afterwards. Remove the CA certificate from the lab browser when the course ends. These habits are part of the technique rather than administrative overhead, and they are the reason the whole module can be practised safely.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. API testing is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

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

Read [[Repeater]], [[Authorization-Web]], [[Response-Analysis]], and [[Automation-Burp]]. The GraphQL workflow is linked in the references.

## References

- [Burp: Working with GraphQL](https://portswigger.net/burp/documentation/desktop/testing-workflow/working-with-graphql) — PortSwigger, current. Accessed 2026-11-25.
- [Burp: Running API-only scans](https://portswigger.net/burp/documentation/desktop/running-scans/api-scans) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP API Security Top 10](https://owasp.org/API-Security/) — OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
