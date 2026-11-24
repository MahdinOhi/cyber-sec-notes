---
title: HTTP Status Codes for Gobuster
aliases:
  - Status Code Filtering in Gobuster
  - Gobuster Status Codes
tags:
  - gobuster
  - http
  - status-codes
  - command-reference
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Status Codes for Gobuster

> [!info]+ Key idea
>
> Status codes are Gobuster's primary filter: a candidate is reported when its code is in the accepted set. The default set of 200, 204, 301, 302, 307, and 403 deliberately includes successful responses, redirects, and forbidden paths because each can prove that a resource exists.

## Introduction and purpose

When Gobuster sends a request, the first line of the response contains a three-digit status code. That code tells the tool how the server classified the request. A brute-force scan generates thousands of responses, most of which are uninteresting, so status codes are the first and cheapest way to decide what to keep.

Understanding the codes explains why Gobuster's defaults look unusual to a beginner. A 403 is reported even though access was denied, because a denial still means the path is known to the server. A 301 is reported because a redirect reveals a real resource. A 404 is not reported by default because it usually means the path does not exist.

This note explains the codes Gobuster encounters, how the `-s` and `-b` options work, and how version differences affect ranges. Authoritative HTTP semantics are in RFC 9110 and 9112; this note covers only the enumeration meaning.

## Status code classes

HTTP status codes are grouped by their first digit.

- 1xx are informational, such as 100 Continue. They are rare in completed Gobuster responses.
- 2xx mean success. 200 OK is the normal result with a body. 204 No Content means success with no body, which is why it is in the default set.
- 3xx mean redirection. 301 Moved Permanently, 302 Found, and 307 Temporary Redirect are in the default set because they prove a path exists. 304 Not Modified relates to caching and is rarely useful in brute force.
- 4xx mean client error. 400 Bad Request and 401 Unauthorized can indicate a real endpoint that needs credentials. 403 Forbidden is in the default set because it proves existence. 404 Not Found is excluded by default. 405 Method Not Allowed indicates the path exists but the method is wrong. 429 Too Many Requests means rate limiting is active.
- 5xx mean server error. 500 Internal Server Error can appear when a fuzzed value triggers a fault. This may be interesting in a lab but is often noise.

```mermaid
flowchart TD
    A["HTTP response"] --> B["Read three digit status code"]
    B --> C{"In accepted set?"}
    C -->|"Yes"| D["Apply size filter"]
    C -->|"No"| E["Discard candidate"]
    D --> F{"Size passes?"}
    F -->|"Yes"| G["Report path"]
    F -->|"No"| E
```

The diagram shows that the status filter is the first gate. Size filtering is applied only to responses that pass this gate.

## Gobuster's default accepted codes

The default in directory mode is `200,204,301,302,307,403`. Each entry has a reason.

200 means a resource was returned. It is the most common finding but can be a soft 404, so size filtering is still needed.

204 means success with no body. It can indicate an endpoint that exists but returns nothing for the request.

301, 302, and 307 are redirects. Gobuster does not follow them by default, which preserves the structure of the application. A redirect to a login page is a useful finding.

403 means the server understood the path and refused access. This proves existence and often identifies an administrative area that should be restricted.

404 is not in the set because most guesses produce it. Including it would flood the output.

A 405 is not in the default set. If a fuzz test suggests an endpoint exists but rejects the method, add 405 with `-s`.

## Configuring accepted and excluded codes

The `-s` or `--status-codes` option sets accepted codes. The default is replaced, not extended:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -s 200,301,302,403,405
```

Purpose: include 405 so endpoints that reject the default method are reported.

Version 3.5 added ranges. A value such as `200,300-305,404` accepts 200, every code from 300 to 305, and 404. This is useful when exploring an unusual server.

The `-b` or `--status-codes-blacklist` option excludes codes. Configuring it changes the filtering logic; consult `gobuster dir --help` for the exact interaction with `-s` in your version. A common use is to exclude a known noisy code:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -b 404
```

Purpose: remove 404 responses explicitly. In practice this is already the default.

## Practical examples in the lab

All examples target an intentionally vulnerable local application at http://192.168.56.10. Output is illustrative and not a recording of a specific run.

Measure codes for a few paths before a full scan:

```bash
for path in / /admin /no-such-path-12345; do
  printf '%s ' "$path"
  curl -s -o /dev/null -w '%{http_code} %{size_download}\n' "http://192.168.56.10$path"
done
```

Illustrative output:

```text
/ 200 1450
/admin 403 289
/no-such-path-12345 200 1245
```

This is illustrative and not a recording of a specific server. The third line shows a soft 404: status 200 with a fixed size. Status alone would mislead; size filtering is required.

Run with an expanded accepted set:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -s 200,204,301,302,307,403,405 -t 15
```

Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Status codes: 200,204,301,302,307,403,405
---------------------------------------------------------------
/admin                (Status: 403) [Size: 289]
/api                  (Status: 405) [Size: 0]
/login                (Status: 200) [Size: 1523]
---------------------------------------------------------------
```

Filter the soft 404 by size:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --exclude-length 1245 -t 15
```

See [[Response-Size-Filtering]] for the full method.

Check rate limiting by watching for 429:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 50 --debug
```

`--debug` logs requests, introduced in version 3.7. A wall of 429 responses means the target is rate limiting; reduce threads and add `--delay`.

## Interpretation and verification

A status code is a classification by the server, not a fact about the resource. A 200 can be a custom error page. A 403 can be a deliberate denial for a path that does not exist. A 301 can redirect every unknown path to the home page. Verify each result with an independent request and inspect the body:

```bash
curl -i -s http://192.168.56.10/admin | head -n 20
```

Record the status, size, and a short note about what the page actually is. This turns a raw code into an enumeration finding. See [[False-Positives-Gobuster]] and [[Scan-Result-Analysis]].

## Security analysis and authorized use

Status codes are information the server returns to any client. Verbose or inconsistent codes help an attacker map an application. A uniform error response reduces the signal, which is a legitimate hardening measure.

> [!warning]+ Authorized use only
>
> Send status-probing requests only to local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never brute-force paths on public websites or third-party services. Use dummy credentials and synthetic data.

> [!important+] A code is not a conclusion
>
> Add a 403 to your accepted set because it proves existence, not because it proves a vulnerability. Follow the redirect, open the page, and record what is actually there.

## Common errors and troubleshooting

If no results appear, the accepted set may exclude the code your target uses; check with curl. If every word appears found, the server returns 200 for unknown paths; use size filtering. If 429 appears, reduce concurrency. If a range such as `300-305` is rejected, the installed version predates 3.5. See [[Troubleshooting-Gobuster]].

## Advanced: automation and detection engineering

A script can measure the status code and size of a set of random paths before a scan and use those values as the filter baseline. This is more robust than guessing. A Python example using `requests` can send three random paths, collect `(status, size)` pairs, and print a suggested `--exclude-length` value. Use it only against the lab target.

Detection engineering uses access logs. A scan with an expanded status set produces the same request pattern; alerts should rely on request rate and path diversity rather than on which codes the scanner accepted. Test the alert with a small scan and confirm it fires.

## Summary

Status codes are Gobuster's primary filter. The default accepted set of 200, 204, 301, 302, 307, and 403 captures successful responses, redirects, and forbidden paths, while 404 is excluded. `-s` sets accepted codes, `-b` excludes codes, and version 3.5 added ranges. A code is a classification, not a conclusion, so verify results with curl and combine with response-size filtering. Keep all probing in authorized labs. Continue with [[Response-Size-Filtering]].

## Codes that deserve special attention

Some codes are more informative than their class suggests. A 401 Unauthorized means the path exists and requires credentials, which is different from a 404. A 403 Forbidden is in the default set for the same reason. A 405 Method Not Allowed means the resource exists but rejects the method used; adding it to `-s` can reveal endpoints that the default GET request would miss. A 429 Too Many Requests is a rate-limit signal, not a content finding.

A 500 Internal Server Error is normally excluded, but in fuzz mode it can mark an input that triggers a fault. Treat it as a lead for the web-testing phase, not as a vulnerability proof. A 200 with an unusually small or large body relative to the baseline deserves inspection because it may be a custom error page or a genuine file.

A 204 No Content is in the default set because it indicates success with an empty body. It commonly appears for endpoints that accept a request without returning data. A 304 Not Modified relates to caching and is rarely useful in a brute-force run; if conditional headers are involved, results can be misleading.

Redirect codes have distinct meanings. 301 means permanent, 302 and 307 are temporary, and 308 is permanent with method preservation. Gobuster does not follow redirects by default, which preserves structure. A 300 Multiple Choices can indicate content negotiation worth investigating manually.

## Status code ranges and version behaviour

Version 3.5 added range syntax such as `200,300-305,404`. This is convenient for broad exploration but should be used deliberately: accepting a wide range can produce a flood of results that are hard to interpret. Check the installed help because the CLI was rewritten in version 3.7 and short option names changed.

The `-b` blacklist option excludes codes. When both `-s` and `-b` are used, the interaction depends on the version; consult help and verify with a small test run. A common safe pattern is to set an explicit accepted list with `-s` and avoid `-b` unless you have a specific code to suppress.

## Server-specific error behaviour

Different servers return different codes for the same situation. A framework may return 200 for a missing route, another may return 404, and a third may return 302 to a login page. A fronting proxy may return 403 for paths it refuses to forward. This is why baseline measurement matters more than a universal rule about which codes are interesting.

Measure the negative response before the scan and compare. If the target returns 200 for a random path, status filtering cannot separate results and size filtering is required. If it returns 404, status filtering works and a 403 or 301 stands out clearly. Record the baseline with the evidence so the choice of accepted codes is auditable.

## Security analysis of code disclosure

Status codes are information the server returns to any client. Consistent, uninformative responses reduce what enumeration can learn. Verbose codes and distinct error pages help an attacker map an application. Uniform error handling is a legitimate hardening measure, though it does not fix real vulnerabilities.

Detection relies on request patterns rather than on which codes a scanner accepts. A web server log showing many different paths from one source, regardless of the codes returned, is the signal. Rate limiting that returns 429 is visible in both the log and the scanner's error rate. In the lab, build an alert from path diversity and request rate, then test it with a small scan.

## Advanced interpretation and automation

A script can measure status codes for a set of random paths and suggest an accepted set for the main run. Using `requests`, send three requests with random paths, record the status codes, and print a short list. Use it only against the lab target. Record the measurement because it explains the filter choice.

Automation that parses Gobuster output should group results by status code before interpreting them. A hundred 200 responses with the same size are one class, not a hundred findings. [[Output-Formats-Gobuster]] shows the line format and [[Automation-Gobuster]] shows parsing.

Failure scenarios include a proxy that rewrites status codes, a rate limiter that replaces normal responses with 429, and a load balancer that returns different codes depending on the backend. Each can make a scan look empty or noisy. Cross-check surprising results with curl and note the limitation.

## Common mistakes extended

Including 404 in the accepted set floods output. Excluding 403 discards a useful existence signal. Treating 200 as proof of content ignores soft 404s. Ignoring 429 misses rate limiting. Assuming status meanings are universal across frameworks is wrong. Using a wide range without a baseline produces noise. Forgetting to record the accepted set makes a result less reproducible.

## Evidence and reproducibility

Status codes are only meaningful in the context of the tool settings. Keep the accepted code list, the excluded code list, the version, and the baseline measurements with every result. A reader who sees `Status: 403` should be able to tell whether 403 was explicitly requested or accepted by default.

A manifest entry:

```text
tool: gobuster 3.x
mode: dir
accepted codes: 200,204,301,302,307,403,405
baseline random path: 200 size 1245
excluded length: 1245
```

Purpose: make the classification auditable. Values are illustrative.

## Codes in the wider assessment

A status code is a fact about the server's response, not about security. A 200 discovered path is exposure that needs review. A 403 proves existence and may be the correct state for an administrative resource. A 301 reveals a canonical destination. A 429 tells you that the target is protecting itself, which is a useful observation about rate limiting.

Carry the code and the interpretation separately into the report. "Path /admin returned 403; the resource exists but access was denied" is clearer than "found admin panel." Precision prevents a reader from assuming more than was observed.

## Defensive verification

A defender can repeat the same code probes after a configuration change. Disabling directory listing should turn a 200 index into a 403. Removing an administrative file should turn a 200 into a 404 or the uniform error response. Enabling rate limiting should introduce 429 responses under a fast scan. Each change is verified by the live response, not by reading a configuration file.

Detection should use request patterns rather than specific codes, because a server can be configured to return any code for any condition. Request rate, path diversity, and source concentration are more robust signals. Test alert rules in the lab with both a normal and an expanded status set.

## References

- [RFC 9110: HTTP Semantics — Status Codes](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [MDN HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) — Mozilla, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
