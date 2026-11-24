---
title: Response Size Filtering in Gobuster
aliases:
  - Gobuster --exclude-length
  - Content Length Filtering
tags:
  - gobuster
  - http
  - filtering
  - false-positives
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Response Size Filtering in Gobuster

> [!info]+ Key idea
>
> Response size filtering discards candidates whose response body has a known length, which removes soft 404 pages and other uniform responses that status codes alone cannot distinguish. It is the main defence against a web server that answers every guessed path with 200.

## Introduction and purpose

Status code filtering is effective when a server returns 404 for missing paths. Many modern applications do not. A single-page application, a front-controller framework, or a custom error handler may return status 200 with a standard "page not found" body for every unknown path. A status-only scan then reports the entire wordlist as found.

Response size filtering solves this by comparing the length of the response body with a value measured from a known missing path. If a candidate returns the same length, it is discarded. If it returns a different length, it is reported for review. Gobuster implements this with `--exclude-length`, and the measured length appears in output as `[Size: N]`.

The purpose is to turn a wall of false positives into a short list of candidates. It is a filter, not a verdict: a different size still needs manual verification because dynamic content can change the length of an otherwise identical page. [[False-Positives-Gobuster]] covers the wider category of error.

## How body length is measured

Gobuster reads the response body and counts the bytes. The count is the body length, not the total HTTP response or the `Content-Length` header value, although the two usually agree for simple static responses. Compression, chunked transfer, and dynamic content can make them differ, so measure the value the tool reports rather than relying on a header alone.

The filter is applied after the status filter. A response must first pass the accepted status codes, then its size is compared. If the size matches an excluded value, the candidate is discarded. Version 3.6 allowed multiple values and ranges for `--exclude-length`, which supports applications with several standard error pages.

```mermaid
flowchart TD
    A["Candidate passes status filter"] --> B["Read response body"]
    B --> C["Count body bytes"]
    C --> D{"Length excluded?"}
    D -->|"Yes"| E["Discard candidate"]
    D -->|"No"| F["Report path with size"]
```

The diagram shows why this filter is cheap once a response has passed the status gate: a byte count is a simple comparison.

## Measuring the baseline

Before filtering, measure what the server returns for a path that certainly does not exist. Use a long random name to avoid collision with a real path:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/nonexistent-path-9f3a2c1b
```

The `%{http_code}` variable prints the status, and `%{size_download}` prints the number of body bytes curl received. Illustrative output:

```text
200 1245
```

This is illustrative and not a recording of a specific server. A status of 200 with a fixed size confirms a soft 404.

Repeat the measurement twice to check stability:

```bash
curl -s -o /dev/null -w '%{size_download}\n' http://192.168.56.10/nonexistent-path-9f3a2c1b
curl -s -o /dev/null -w '%{size_download}\n' http://192.168.56.10/another-random-4d8e7f22
```

If the sizes differ, the page contains dynamic content such as a timestamp or a request identifier. Size filtering will be unreliable, and you should look for another distinguishing signal or a stable element to filter on.

Use Gobuster's own precheck as a second source. Before the main run it requests a random path and warns when the response looks like a catch-all. Version 3.8 added `--force` to continue despite that warning, which is appropriate once you intend to filter by size.

## Practical examples in the lab

All examples target an intentionally vulnerable local application at http://192.168.56.10. Output is illustrative and not a recording of a specific run.

Run with a single excluded size:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt --exclude-length 1245 -t 15
```

Purpose: remove the soft 404 page. Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 15
[+] Wordlist: common.txt
[+] Excluded length: 1245
---------------------------------------------------------------
/login                (Status: 200) [Size: 1523]
/admin                (Status: 403) [Size: 289]
/robots.txt           (Status: 200) [Size: 44]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific scan.

Exclude multiple sizes when the application has several error pages:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --exclude-length 1245,842 -t 15
```

Exclude a range of sizes, supported from version 3.6:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --exclude-length 1200-1300 -t 15
```

Check the installed help text for exact range syntax, because the CLI was rewritten in version 3.7.

Use the filter in virtual host mode, where it was allowed from version 3.7:

```bash
gobuster vhost -u http://192.168.56.10 -w hosts.txt --append-domain --exclude-length 1245 -t 15
```

Purpose: remove the default virtual host's response by size.

Use the filter in fuzz mode to remove the baseline parameter response:

```bash
gobuster fuzz -u 'http://192.168.56.10/index.php?page=FUZZ' -w common.txt --exclude-length 842 -t 10
```

Verify a remaining result:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' http://192.168.56.10/login
```

A size different from the excluded value confirms the observation. Open the page to decide what it actually is.

## Common failure patterns

A wall of results after filtering means the excluded size is wrong or the server varies the body length for the error page. Re-measure with random paths and check version-specific syntax.

No results after filtering can mean the real pages share the excluded size, which happens when the application uses a common template of the same length. Use a second distinguishing signal, such as a header or a redirect target, instead of relying only on size.

Dynamic content defeats filtering. A body containing a timestamp, a session identifier, or a random token changes length between requests. Compare two random-path measurements; if they differ, note that size filtering is not usable for this target.

## Security analysis and authorized use

Uniform error responses are a legitimate hardening choice because they reduce information disclosure. An application that returns identical status and size for all unknown paths makes enumeration harder. The tester's response is to use other signals, not to assume the application has no hidden content.

> [!warning]+ Authorized use only
>
> Filter and probe only local VMs, intentionally vulnerable applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never brute-force public websites or third-party services. Use dummy credentials and synthetic data.

> [!important+] A different size is a lead, not a finding
>
> Dynamic content can change a body length without indicating a real resource. Confirm each candidate by opening it and comparing content, not just bytes.

## Advanced: automation and detection engineering

A Python script can measure a baseline automatically. Using `requests`, send three requests to random paths, collect the response lengths, and print the most common value as a suggested exclusion. Keep the script small and run it only against the lab target. Record the measured values in the report so the filter is reproducible.

Combine size filtering with header filtering where the application supports it. A custom header or cookie may produce a different response only for real paths; Gobuster's `-H` and `-c` options allow such probes. This is more robust than size alone when templates are uniform.

Detection engineering uses the lab web server log. A size-filtered scan looks identical on the wire to an unfiltered one, so alerts must rely on request rate and path diversity. Measure whether a smaller filtered scan still triggers the alert, which demonstrates that filtering changes the tester's view but not the defender's.

## Summary

Response size filtering discards candidates whose body length matches a known error-page length. Measure the baseline with a random path using curl, verify that the size is stable, then use `--exclude-length` with a value, multiple values, or a range. The filter runs after status filtering and applies in directory, vhost, and fuzz modes. A different size is a lead to verify, not a conclusion. Keep all activity in authorized labs. Continue with [[Extensions]].

## Measuring a reliable baseline

A baseline is reliable only when it is stable. Measure a random path twice and compare the sizes. Measure a second random path and compare again. Three identical values, including both status and size, give confidence that the error page is uniform. If any value differs, the page contains dynamic content and exact size filtering will not work.

Use a path name that cannot plausibly exist, such as `nonexistent-path-9f3a2c1b`. A word-like name might accidentally match a real route. Record the exact paths used for measurement in the evidence so a reader can reproduce the baseline.

The size printed by Gobuster is a body byte count. The `size_download` variable in curl reports the same quantity for a simple response. Compression can change what each tool sees: curl without `--compressed` reports the compressed size, while a client that decompresses may report a different value. If sizes seem inconsistent, compare with `curl --compressed` and note the difference.

## Multiple error pages and ranges

Some applications have several standard error pages. A 404 page for a static path may differ from a 403 page for a protected path or a framework-specific error for a malformed request. Version 3.6 allowed multiple values and ranges in `--exclude-length`, which supports these cases. Measure each distinct error page and exclude all of them.

A range is useful when the error page embeds a value that varies within a narrow band, such as a request identifier of fixed length. Excluding a range removes the whole band. Be careful: a wide range can also remove genuine findings whose pages happen to fall inside it. Record the range and the reason.

Version 3.8 added `--exclude-hostname-length` to adjust the exclusion dynamically by host name length. This is relevant in vhost mode when the default response length depends on the length of the requested host name. Check the installed help before relying on it.

## Filtering in vhost and fuzz modes

The same principle applies when the changing field is the Host header or a substituted value. In vhost mode, an invalid host establishes the default response. Excluding its size removes default-site answers. Version 3.7 allowed status and length exclusions in vhost mode, and 3.8 extended them.

In fuzz mode, a value that the application ignores produces the default response. Excluding that size removes the noise and leaves values that changed behaviour. This is often the only practical way to make a parameter fuzz run readable. [[Fuzzing-Fundamentals]] covers the template side.

## When size filtering fails

Dynamic content is the main failure. A body containing a timestamp, a token, or a counter changes length between requests. Excluding one size removes only the responses that happened to match at measurement time. The result is either a flood of near-identical findings or a set that still hides real pages. The remedy is a different signal, such as a header, a redirect target, or a stable portion of the body.

Uniform templates cause the opposite problem. If every real page uses the same layout and length, excluding the error size may also exclude real content. Compare a known real path with the error baseline before running the full scan. If they are the same size, size filtering cannot separate them.

Rate limiting produces uniform 429 responses that may pass a widened status filter. Lower the thread count and add delay rather than excluding the size. [[Threads]] and [[Timeouts]] cover the load controls.

## Verification and reporting

Every candidate that survives filtering must be opened manually. Record the status, size, and a short description of the content. A difference in size alone is not a finding. Compare the page with the baseline and note what changed. If the difference is only a dynamic element, discard the candidate and record the reason.

The report should state the excluded sizes and how they were measured. This lets a reader judge whether a real page might have been removed. A filter decision is part of the method, not a hidden implementation detail. [[Enumeration-Reporting]] covers the reporting structure.

## Extended detection context

Size filtering changes only what the tester sees; it does not change the traffic. A web server log records the same requests whether or not the tool discarded responses. A defender's alert should therefore rely on request rate and path diversity, not on the number of results the scanner printed. This is a useful teaching point: offensive filtering and defensive detection operate on different data.

In the lab, run a filtered and an unfiltered scan against the same application and compare the access logs. The logs should look almost identical. That observation is the basis for a detection rule that works regardless of how a scanner filters.

## Common mistakes extended

Using one measurement of a dynamic page as the baseline is unreliable. Excluding a wide range can remove real findings. Forgetting that compression affects byte counts leads to confusion. Assuming the same excluded size works on another host is wrong; each application needs its own baseline. Treating a different size as proof of a resource is premature. Hiding the exclusion decision makes the result unauditable.

## Evidence and reproducibility

The excluded sizes are part of the method, not incidental settings. Keep the random paths used for measurement, the exact responses, the tool version, and the mode in the evidence directory. A reader should be able to see that size 1245 was excluded because two random paths both returned 200 with that size.

A manifest entry:

```text
tool: gobuster 3.x
mode: dir
baseline path 1: /random-7c2a91 -> 200 size 1245
baseline path 2: /random-b8e4d3 -> 200 size 1245
excluded length: 1245
```

Purpose: make the filter decision auditable. Values are illustrative.

## Worked detection exercise

A server that returns 200 with size 1245 for every unknown path is a catch-all. Before filtering, a scan with a 500-word list might report all 500 entries. After excluding 1245, only the pages with different lengths remain. Capture both scans in the web log and confirm that the request pattern is identical. The defender's alert cannot rely on the number of reported results, only on the requests themselves.

This exercise demonstrates a general principle: offensive filtering changes the tester's view, not the target's traffic. Detection engineering must therefore use network and server telemetry, not scanner output. Record the observation in the lab report.

## When to abandon size filtering

If two measurements of the same random path differ, or if a known real page has the same size as the error page, size filtering is not usable. Use status codes, headers, redirect targets, or manual browsing instead. Continuing to tune an unreliable filter wastes time and creates false confidence.

State the abandonment and the reason in the limitations section. A reader who knows that size filtering was not used can interpret the larger result set correctly. [[False-Positives-Gobuster]] covers the broader classification of error patterns.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics — Content-Length](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [curl documentation — write out variables](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
