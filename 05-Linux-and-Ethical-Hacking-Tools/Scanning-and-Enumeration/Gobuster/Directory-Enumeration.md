---
title: Gobuster Directory Enumeration
aliases:
  - Gobuster dir Mode
  - Gobuster Directory Mode Reference
tags:
  - gobuster
  - directory
  - http
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Gobuster Directory Enumeration

> [!info]+ Key idea
>
> Gobuster's `dir` mode sends GET requests for each wordlist entry appended to a base URL, then reports paths whose status code and response size pass the configured filters. This note is the complete option reference and workflow for that mode.

## Purpose and scope

Directory mode is the most used Gobuster mode. It finds directories and files that are not linked from the application's visible pages. General background on the technique is in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/Directory-Enumeration.md`; this note focuses on the tool's options and behaviour. The internal pipeline is described in [[Gobuster-Architecture]].

All examples use an intentionally vulnerable local web application at http://192.168.56.10 on a private lab range. Output shown is illustrative and not a recording of a specific run. Gobuster 3.x is assumed, and options are confirmed with `gobuster dir --help`.

## Syntax and required privileges

The basic syntax is:

```text
gobuster dir -u URL -w WORDLIST [options]
```

No special privilege is required. The tool sends ordinary HTTP requests and works as a normal user. Root is not needed and should not be used.

Run the minimal scan:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

## Core options

- `-u` or `--url`: the base URL. It must include the scheme, either `http` or `https`.
- `-w` or `--wordlist`: path to the wordlist file. Use `-` to read standard input.
- `-x` or `--extensions`: comma-separated extensions appended to each word, for example `php,txt,html`. An extensions file can be used in newer versions.
- `-t` or `--threads`: number of concurrent workers, default 10.
- `-s` or `--status-codes`: comma-separated list or range of accepted status codes. The default is `200,204,301,302,307,403`. Version 3.5 added ranges such as `200,300-305,404`.
- `-b` or `--status-codes-blacklist`: codes to exclude. Configuring this replaces the default accepted set logic.
- `--exclude-length`: exclude responses whose body length matches a value or range. Version 3.6 allowed multiple values and ranges.
- `--exclude-hostname-length`: introduced in 3.8 to adjust exclusion dynamically by host name length.
- `-o` or `--output`: write results to a file.
- `-q` or `--quiet`: suppress banners and progress.
- `--no-progress`: hide the progress display only.
- `-k` or `--insecure`: skip TLS certificate verification.
- `-m` or `--method`: HTTP method, default GET.
- `-a` or `--useragent`: custom user agent string.
- `--random-agent`: select a random user agent.
- `-H` or `--headers`: add a header such as `Authorization: Bearer token`.
- `-c` or `--cookies`: add a cookie value.
- `--timeout`: request timeout as a duration such as `5s`.
- `--delay`: delay between requests.
- `--offset`: skip a number of wordlist lines, added in 3.6.
- `--pattern` and `-p`: apply a pattern file to each word, added in 3.1. Note that in version 2 `-p` meant proxy.
- `--append-slash`: append a slash to each word.
- `--retry-on-timeout` behaviour exists in recent versions; check help for the exact flag.
- `--force`: continue if the precheck reports an error, added in 3.8.
- `--debug`: log HTTP requests, introduced in 3.7 to replace the older verbose flag.

The CLI library changed in version 3.7, adding many short options and more friendly error messages. Check the installed binary rather than trusting an older reference.

## Practical examples

### Basic path scan

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -t 10
```

Purpose: a fast first pass using common paths. Expected output lists paths with accepted status codes and sizes. Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 10
[+] Wordlist: common.txt
[+] Status codes: 200,204,301,302,307,403
---------------------------------------------------------------
/admin                (Status: 301) [Size: 0]
/login                (Status: 200) [Size: 1523]
/robots.txt           (Status: 200) [Size: 44]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific scan.

### Scan with extensions

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,txt,html -t 20 -o lab_dirs.txt
```

Purpose: find files as well as directories. Each word generates a request for the bare word and for each extension. Expected output includes paths such as `/config.php`. A PHP application benefits most from `php,inc,txt,bak`; a Java application from `jsp,do,action`.

### Include or exclude specific status codes

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -s 200,301,302,403 -t 15
```

Purpose: focus on successful and protected resources. A 403 is valuable because it proves a path exists even though access is denied.

### Filter a catch-all error page by size

First measure the error page:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' http://192.168.56.10/no-such-path-98765
```

Then filter that size:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt --exclude-length 1245 -t 15
```

Purpose: remove soft 404 responses that return 200 with a fixed body size. See [[Response-Size-Filtering]].

### HTTPS with a self-signed lab certificate

```bash
gobuster dir -u https://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -k
```

Purpose: scan a local HTTPS application with a self-signed certificate. `-k` must never be used to hide a real certificate error on an authorized production engagement.

### Custom headers and cookies

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -H 'Authorization: Bearer dummy-token' -c 'session=dummy'
```

Purpose: enumerate paths that are visible only to an authenticated session. Use dummy tokens in the lab. Adding a real credential would violate the lab policy described below.

### Change method and user agent

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -m POST -a 'LabScanner/1.0'
```

Purpose: probe endpoints that respond differently to POST. Sending POST without a body may produce empty results, so combine with `-d` style options where the mode supports them and check help.

### Quiet output for scripting

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -q -o lab_results.txt
```

Purpose: produce clean lines suitable for parsing. See [[Output-Formats-Gobuster]] and [[Automation-Gobuster]].

## Verification of results

Every result must be verified with an independent request:

```bash
curl -i -s http://192.168.56.10/admin | head -n 20
```

Compare the status and body size with Gobuster's report. A 200 that is actually a soft 404 is a false positive; a 403 may be a genuine restricted resource. Open interesting paths in a browser on the lab network for a visual check. Record the verification alongside the output.

## Security analysis and authorized use

Gobuster's requests are logged. A burst of varied paths with a high 404 ratio is a recognisable signature, and the default user agent adds another indicator. Rate limiting and web application firewalls can block the scan, and high thread counts can overwhelm a small lab server.

> [!warning]+ Authorized use only
>
> Use directory mode only on local VMs, intentionally vulnerable applications such as DVWA or Juice Shop running locally, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never scan public websites or third-party servers. Use dummy credentials and synthetic data.

> [!important+] Found is not vulnerable
>
> A discovered path is exposure, not a vulnerability. Test impact separately in the web-security phase and record the distinction.

## Common errors and troubleshooting

An unknown flag such as `-m` for mode indicates version 2 syntax; use a mode subcommand instead. A precheck warning about catch-all behaviour means the root path returns 200 for everything; use `--force` with size filtering or choose a different approach. Timeouts indicate an overloaded or rate-limited target; lower `-t` and raise `--timeout`. A wall of 200 results usually means a soft 404; measure the error size and use `--exclude-length`. No results at all can mean the wrong scheme, a blocked port, or a status filter that excludes everything; check with curl first. See [[Troubleshooting-Gobuster]] for a full decision tree.

## Advanced: performance and integration

A two-pass strategy is usually best: a small common-path list first to learn the application's behaviour, then a technology-specific list with extensions. Increasing threads beyond the target's capacity reduces accuracy, so tune with observation rather than assumption. Patterns can combine prefixes and suffixes, but they multiply request count sharply and must be used deliberately.

Results feed the web-security phase. Paths discovered here become the targets for manual testing with Burp Suite or ZAP in `05-Linux-and-Ethical-Hacking-Tools/Web-Security-Tools/`. Pass verified findings, not raw output, so the next phase starts cleanly. [[Automation-Gobuster]] shows how to parse results and enforce scope.

## Summary

Gobuster directory mode builds one request per wordlist entry and optional extension, then reports paths whose status code and body size pass the filters. The core options control URL, wordlist, extensions, status codes, sizes, threads, timeouts, headers, and output. Version 3.x uses a mode subcommand and changed several flags from version 2. Verify every result with curl, keep all activity in authorized labs, and treat discovered paths as exposure rather than proven vulnerabilities. See [[HTTP-Status-Codes]], [[Response-Size-Filtering]], and [[False-Positives-Gobuster]] for the supporting concepts.

## The precheck in detail

Before the main run, directory mode requests a randomly generated path. The reply establishes what the server does for a name that does not exist. A 404 is the clean case. A 200 or a redirect means the server uses a catch-all, and a warning is printed. Version 3.8 added `--force` to continue despite the warning, which is appropriate once you have measured the error page and intend to filter by size.

The precheck also serves a second purpose: it confirms connectivity and warms the HTTP connection pool. A target that cannot be reached fails here, before thousands of requests are scheduled. A first run that stops at the precheck is therefore useful information, not a failure of the tool.

A tester can reproduce the precheck manually:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/random-path-7c2a91
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/random-path-b8e4d3
```

Matching status and size across two random paths indicate a stable baseline. If they differ, the page contains dynamic content and size filtering will be unreliable. Record the baseline values in the evidence.

## URL construction and normalisation

Gobuster joins the base URL with each candidate and, where configured, appends extensions. Version 3.6 fixed double slashes in this process, so a trailing slash on the base URL and a leading slash in a word no longer produce a malformed request on current versions. A debug run shows the exact URLs, which is the reliable way to check construction on your installation.

Case sensitivity depends on the server. On Linux a request for `/Admin` and `/admin` may return different resources, while a case-insensitive server returns the same page. Wordlists usually contain one case form, so a negative result on a Linux target does not prove the other case is absent. A small case-variation list is a reasonable second pass in a lab where the technology suggests it.

Query strings in the base URL are unusual for directory mode. Path-based routing and rewrite rules can change how an extended word is interpreted. Test a small list manually before committing to a large scan.

## Working with large scans

A wordlist of 20,000 lines with three extensions generates about 80,000 requests. At twenty concurrent workers on a local lab server this is manageable; across a slow or rate-limited service it is not. Estimate the count before starting:

```bash
wc -l /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

The offset option, added in version 3.6, skips a number of lines. It supports resuming a scan or splitting a list across runs. Patterns apply a template containing `{GOBUSTER}` to each word, which multiplies requests and should be estimated carefully.

Save output to a file rather than relying on the terminal. Quiet mode produces clean lines suitable for parsing, and progress output is automatically disabled when output is redirected from version 3.7 onward. Store the command and wordlist hash alongside the results.

## Beyond the first level

Directory mode is not recursive. Finding `/admin` does not enumerate paths beneath it. A second scan with the discovered directory as the base URL is needed:

```bash
gobuster dir -u http://192.168.56.10/admin -w common.txt -t 15
```

Record the base URL with every result so that a path named `login` is not confused with `/login` at the root. Some tools add recursion automatically, but the request and response behaviour is the same.

Gobuster also does not parse HTML links or JavaScript. A path referenced only in a script will not appear. Browser crawling and web-testing tools fill that gap, so a clean directory scan is not a complete map of the application.

## Extended detection and verification

Access logs are the primary detection source. A brute-force run shows a high request rate, path diversity, and a high proportion of negative responses. A user agent change removes one signal but not the pattern. In the lab, enable logging, run a scan, and build an alert from request rate combined with path diversity. Test it against ordinary browsing to measure false positives.

Verify every result with curl and, where useful, a browser on the lab network. Record the status, size, and what the page actually is. A 301 that redirects to a login page is a different finding from a 200 that returns a file listing. [[Scan-Result-Analysis]] explains how to carry the evidence forward.

## Common mistakes extended

Believing 200 proves a real file is wrong. Ignoring the precheck warning produces meaningless results from a catch-all. Forgetting extensions misses files. Assuming recursion is wrong. Trusting one case form on a Linux server can miss paths. Treating a found path as a vulnerability is premature. Using excessive threads distorts results.

## Evidence to keep for each scan

A directory scan is reproducible only if the evidence set is complete. Keep the raw output file, the wordlist path and hash, the tool version, the exact command, the base URL, the accepted status codes, the excluded lengths, the extensions, the thread count, and the timestamp. The baseline measurements from random paths belong in the same directory because they explain the filters.

A short evidence manifest in text form is enough:

```text
tool: gobuster 3.x
mode: dir
url: http://192.168.56.10
wordlist: common.txt sha256:<hash>
extensions: none
status codes: default
excluded length: 1245 measured from /random-path-7c2a91
threads: 15
```

Purpose: make the run reproducible without requiring the reader to infer settings from output. The values are illustrative.

## When to stop scanning

More requests do not always mean better results. Stop a scan when the same wordlist and extensions have been run at a reasonable thread count with a stable baseline and no new classes of response appear. Repeating a large scan with only a higher thread count usually produces timeouts rather than discoveries.

If a scan is producing thousands of identical results, stop and fix the baseline rather than waiting for it to finish. A catch-all server will not reveal more paths by being asked more questions. The useful response is a different filter or a different technique, such as virtual host discovery or manual browsing of the application.

## Relating results to the wider engagement

Directory enumeration produces exposure facts. A path that returns 200 is a place to test, not a vulnerability. Record the path, the status, the size, and what the page actually contains. Pass verified paths to the web-testing phase in `05-Linux-and-Ethical-Hacking-Tools/Web-Security-Tools/`, where Burp Suite or ZAP can examine behaviour in detail.

The same discipline supports defence. A server owner can run the identical scan against their own application and remove anything that should not be reachable. Before-and-after output is the evidence that the cleanup worked. This is why the lab rules require both detection and remediation for every demonstrated technique.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [SecLists Web Content wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content) — Daniel Miessler and contributors, current. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
