---
title: Response Analysis
aliases:
  - Response-Analysis
  - Analysing HTTP Responses
tags:
  - web-security
  - burp-suite
  - analysis
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Response Analysis

> [!info]+ Key idea
>
> Response analysis is the discipline of comparing the server's answers before and after a controlled change. Status code, length, headers, body content, and timing together form the evidence that a test succeeded or failed.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## The purpose of response analysis

A request change alone proves nothing. What matters is how the application answered. Response analysis turns a stream of HTTP messages into observations that can be reported. It is a skill rather than a single tool feature, and it applies equally to a proxy, a command line client, or a script.

The basic method is always the same. Establish a baseline response. Change one thing in the request. Send the modified request. Compare the two responses across every observable dimension. Decide whether the difference is meaningful.

> [!note]+ Related notes
>
> Raw response structure is in [[HTTP-Responses]]. Burp specific views are in [[Response-Analysis-Burp]]. This note explains the analysis method itself.

## The dimensions of comparison

There are five useful dimensions.

Status code is the first signal. A change from 200 to 403 or from 302 to 200 often indicates that a control fired or was bypassed.

Response length is the second. A large change suggests different content. A tiny change may matter too, such as one character in an error message.

Headers are the third. A new Set-Cookie header, a changed Location, or a different Content-Type can be the whole finding.

Body content is the fourth. Read enough of the page to know what the difference means. A longer error page is not a success.

Timing is the fifth. A consistent delay can reveal a blind condition where the body gives nothing away.

A table helps when comparing many tests.

| Dimension | Where to read it in Burp | Where to read it in curl |
|---|---|---|
| Status code | HTTP history column | `-w "%{http_code}"` |
| Length | HTTP history column | `-w "%{size_download}"` |
| Headers | Message viewer | `-i` or `-I` |
| Body | Message viewer | Standard output or `-o` file |
| Timing | Not shown directly | `-w "%{time_total}"` |

## Establishing a reliable baseline

The baseline must be stable. Send the same request twice and compare. If the body contains a timestamp, a random token, or a changing advertisement, mark those regions as noise before drawing conclusions.

A stale session is a common source of instability. If the browser continues making background requests, it may rotate a token and invalidate your Repeater copy. Close unnecessary tabs and disable polling in the lab application.

Caching is another source. A cached response may hide a server side change. Add a cache busting query parameter or disable caching in the lab browser profile.

## A step by step analysis example

Imagine a lab application with a profile page. The baseline request returns a 200 response of 4200 bytes containing the text `Welcome test`. The tester changes an identifier from 1 to 2 and resends.

The new response is also 200 and also 4200 bytes, so length gives no signal. The body reads `Welcome test2`, which shows the identifier affected the page. The tester then removes the session cookie and resends. The response is a 302 to the login page with a length of zero. This shows that the session is required.

The tester now adds a second identifier parameter with the original value. The response shows the second user's data. This indicates that the application reads one occurrence while an earlier component validated the other, a subtle parsing issue.

Each step changes one feature and records one observation. That is the essence of good response analysis.

## Tools for comparison

Burp includes Comparer, which compares two messages word by word or byte by byte. It is part of the Community Edition toolkit. Send a request to Comparer through the context menu, then load a second message and run the comparison. Differences are highlighted.

Command line diff is equally precise for saved files.

```bash
curl -s "http://127.0.0.1:8080/profile?id=1" -o a.txt
curl -s "http://127.0.0.1:8080/profile?id=2" -o b.txt
diff -u a.txt b.txt
```

The `-u` flag produces a unified diff with context lines. This makes it easy to see where the change occurred. Save both files with descriptive names so a report can reference them.

Python can compare structured responses.

```python
import requests

base = requests.get("http://127.0.0.1:8080/api/items/1").json()
test = requests.get("http://127.0.0.1:8080/api/items/2").json()

for key in sorted(set(base) | set(test)):
    if base.get(key) != test.get(key):
        print(key, "changed", repr(base.get(key)), repr(test.get(key)))
```

This prints only the fields that differ, which is far more useful than a raw text diff for JSON APIs. The target is a local lab address.

## Security analysis

Response analysis is how findings are confirmed. A potential SQL injection is confirmed when a boolean condition changes the body in a predictable way or a time delay appears. A potential access control flaw is confirmed when another user's data is returned. A potential cross site scripting issue is confirmed when a marker appears in the response in a context where it can execute.

Almost every apparent failure of response analysis is caused by an uncontrolled variable. The fix is to slow down and test one hypothesis at a time.

Defenders use the same signals in reverse. Uniform error pages reduce the information available. Constant time comparisons reduce timing leaks. Rate limits reduce the value of repeated probing.

## Edition specific capabilities

HTTP history, Repeater, and Comparer are all available in Burp Suite Community Edition, so the full manual analysis workflow works there. The global search function is a Professional capability, so searching all captured responses for a marker must be done manually in Community. The web vulnerability scanner is also Pro only. Organizer, which helps group related messages, should be treated as a Professional capability unless confirmed in your installation.

## Advanced topics

Blind tests rely on timing or out of band callbacks. A time based test measures a delay. A callback based test uses an external service to record a connection. Burp Collaborator provides this in Professional Edition; a Community user can build a simple local listener for lab work but must set it up manually.

Error based analysis uses deliberately malformed input to make the application reveal internal information in an error message. Read the raw response, because the browser may hide details.

Differential analysis compares many responses at once, looking for the one that differs. This is useful when testing a list of identifiers. Record the position of the outlier and retest it by hand.

## Common mistakes

A common mistake is treating a longer response as a better result. Error pages are often longer than success pages. Another is comparing responses taken at different times with different cookies. A third is ignoring headers, where the interesting Set-Cookie or Location value lives.

## Cleanup

Delete saved response files, clear Repeater tabs, close the lab browser, and restore the virtual machine snapshot. Redact tokens before copying any response into a report.

## Historical background of response comparison

Early security testers compared responses by eye, scrolling through two browser windows. Proxies made the raw messages available, and simple diff tools were adopted from software development. Modern tools such as Burp Comparer automate the comparison and highlight differences. The method has not changed: take a baseline, change one input, and see what moved.

Automation changed the scale but not the reasoning. A scanner can compare thousands of responses, yet it still cannot decide whether a difference is meaningful. That decision requires understanding the application's purpose, which is why manual validation remains essential.

## A longer worked example

Consider a local application with a search function. The tester sends the word demo and receives a 200 response of 5200 bytes containing a results table. The tester then sends a single quote and receives a 500 response of 800 bytes with a stack trace. This is a strong lead because the input changed the server's behaviour dramatically.

The tester captures both responses and uses Comparer in words mode. The differences include the status line, the error page body, and a header naming the framework. The tester then sends a backslash, which produces the same 500 response. Two different special characters causing the same error suggests that input reaches a parser.

The tester now tries a payload designed to close a query and produce a valid response. When the response length returns to roughly 5200 bytes and the results table reappears, the hypothesis gains support. The tester replays the exact request twice to confirm stability.

Finally the tester writes the finding with the three request and response pairs as evidence. The status, length, and body differences are described in words, not assumed to be self evident. This is the full analysis loop in a compact example.

## Comparing structured data

HTML pages are not the only responses. JSON and XML documents require a different approach because a raw text diff may highlight formatting changes rather than meaningful ones.

Parse the document and compare fields. In Python, the json module turns a response body into a dictionary. Compare the values of selected keys, such as role, balance, or owner. A change in one of these fields is far more important than a change in whitespace.

For XML, the standard library contains parsing modules, though third party libraries are often easier. Confirm that any library is installed from an official package source in the lab environment.

## Timing analysis in practice

Timing is the hardest dimension because it is noisy. A virtual machine under load produces random delays. A reliable timing observation must be repeated several times and compared with a control request that should not cause a delay.

The usual method is to send a fast control request and a conditional request that should sleep when a condition is true. If the conditional request is consistently slower by a measurable amount, the lead is worth investigating. Use curl's write out format to print the total time.

A Community user performs this manually. Collaborator in Professional offers a different way to confirm blind conditions through callbacks, but a local listener on the lab network can teach the same concept.

## Common interpretation errors

A longer response is not necessarily a successful one. Error pages are frequently longer than success pages because they contain navigation and diagnostics.

A changed token is not evidence of a vulnerability. Many applications regenerate a token on every request. Establish the normal variation before treating a change as meaningful.

A single surprising response is not a finding. Replay the request and confirm that the result is stable. A one time result may have been caused by a background process or a stale cache.

## Command reference for response analysis

The following commands support the analysis workflow. Each is given with its purpose and the question it answers.

`curl -i` prints headers and body together. Use it when headers may contain the finding, such as a Set-Cookie or Location value.

`curl -I` sends a HEAD request and prints headers only. Use it for a quick configuration check, but confirm important results with a GET because some applications handle HEAD differently.

`curl -w` prints a formatted summary after the request. The variables for status code, downloaded size, and total time provide three of the five comparison dimensions in one line.

`curl -o` writes the body to a file. Use it to save baseline and test responses for later comparison.

`diff -u` compares two saved files and prints a unified diff with context. Use it for precise evidence.

`grep -n` searches a saved response for a marker and prints the line number. Use it to confirm that a test value appeared in the body.

> [!warning]+ Version differences
>
> Command output formats vary between curl releases. Confirm the variables supported by your version before relying on a format string in a report.

## Building a comparison table

A comparison table is the clearest way to present several tests. Columns include the test number, the changed value, status, length, and a short interpretation. Rows are filled in during testing.

A well kept table reveals patterns that are invisible when reading one response at a time. A set of ten tests where only one produces a 500 response points to a specific input. A set where length increases steadily as an identifier grows suggests that the identifier controls the amount of data returned.

The table also stops a tester from repeating work. Each row records what was already tried, which is valuable in a long session.

## Response analysis for defenders

A defender can apply the same method to verify a fix. Capture the original vulnerable response before the change, apply the fix, then replay the exact request. The response should change in the expected way. If it does not, the fix may be incomplete.

This workflow is emphasised in the learning plan, which requires fix verification after each demonstrated issue. It turns a report from an opinion into a measured result.

Logs provide the defender's version of response analysis. Repeated requests with small variations, unusual error rates, and consistent timing patterns are the server side equivalents of the signals a tester watches in Burp.

## Limitations

Response analysis cannot reveal everything. Business logic flaws may produce identical responses for correct and incorrect behaviour. Authorization issues may require comparing two different sessions rather than two different requests. Blind conditions may produce no response difference at all.

In those cases the tester must change the comparison strategy rather than the analysis method. Compare across sessions, across time, or through an external callback. The principle of controlled change remains the same.

## Quick reference summary

Compare status, length, headers, body, and timing in that order. Establish a stable baseline first. Change one variable per test. Treat a length change as a hint, not a conclusion. Replay any interesting result to confirm it is stable. A difference caused by a rotating token is noise, not a finding.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. response comparison is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

Read [[HTTP-Responses]], [[Response-Analysis-Burp]], [[Comparer]], and [[Security-Testing-Reports]]. Vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Burp Comparer documentation](https://portswigger.net/burp/documentation/desktop/tools/comparer) — PortSwigger, current. Accessed 2026-11-25.
- [Burp HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
- [Python requests documentation](https://requests.readthedocs.io/) — Requests contributors, current. Accessed 2026-11-25.
