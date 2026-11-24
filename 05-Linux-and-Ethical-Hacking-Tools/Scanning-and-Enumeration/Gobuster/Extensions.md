---
title: Extensions in Gobuster
aliases:
  - Gobuster -x Option
  - File Extension Enumeration
tags:
  - gobuster
  - extensions
  - directory
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Extensions in Gobuster

> [!info]+ Key idea
>
> The `-x` option appends file extensions to each wordlist entry, turning a directory-name scan into a file-name scan. Each extension multiplies the number of requests, so extension choice is a trade-off between coverage and load that should match the target technology.

## Introduction and purpose

Directory mode guesses names such as `admin` or `config`. Many interesting resources are files whose names include an extension, such as `config.php`, `backup.zip`, or `index.html`. Without extensions, a scan finds the directory but misses the file. Adding `-x php,txt,html` causes Gobuster to request both the bare name and each extended form.

The purpose is to find files that reveal configuration, credentials, or application structure. A backup file in the web root is a common source of findings in a lab. A source file with a `.bak` extension may be served as plain text rather than executed, exposing its contents.

Extensions are not limited to web files. Any suffix can be supplied, including `.old`, `.orig`, and `~`. Knowledge of the target stack guides the choice: PHP applications use `php` and `inc`, Java applications use `jsp` and `do`, and ASP.NET uses `aspx` and `asp`.

## How extension multiplication works

For each wordlist line, Gobuster builds one request for the bare word and one request per extension. With N words and E extensions, the approximate request count is N times (1 + E). A 20,000-word list with four extensions produces about 100,000 requests.

```mermaid
flowchart TD
    A["Wordlist entry admin"] --> B["Request /admin"]
    A --> C["Request /admin.php"]
    A --> D["Request /admin.txt"]
    A --> E["Request /admin.html"]
    B --> F["Apply filters"]
    C --> F
    D --> F
    E --> F
```

The diagram shows why extensions increase load linearly. Worker pool behaviour and request construction are described in [[Gobuster-Architecture]].

Version 3.6 fixed double slashes when building URLs in directory mode, so leading slashes in words or extensions do not normally create malformed requests. Check the installed version if you see odd paths in `--debug` output.

## Options

- `-x` or `--extensions`: comma-separated extension list, for example `php,txt,html`.
- An extensions file can be loaded in recent versions; check `gobuster dir --help` for the exact flag.
- `-m` or `--method`: HTTP method applied to all generated requests.
- `-t` or `--threads`: worker count; raise with care when extensions multiply requests.
- `--timeout` and `--delay`: timing controls for a loaded target.
- `--exclude-length` and status filters apply to every generated request.

## Practical examples in the lab

All examples target an intentionally vulnerable local application at http://192.168.56.10. Output is illustrative and not a recording of a specific run.

Add common web extensions:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt -x php,txt,html -t 15
```

Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 15
[+] Wordlist: common.txt
[+] Extensions: php,txt,html
---------------------------------------------------------------
/config.php           (Status: 200) [Size: 812]
/backup.txt           (Status: 200) [Size: 2401]
/index.html           (Status: 200) [Size: 1450]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific scan.

Target backup and source suffixes:

```bash
gobuster dir -u http://192.168.56.10 -w words.txt -x bak,old,orig,save,~ -t 10 -o backups.txt
```

Purpose: find files that a web server may serve as text. Keep the worker count modest because this pass is exploratory.

Use a technology-specific set for a PHP application:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,inc,txt -t 20 --exclude-length 1245
```

Purpose: cover likely source and configuration files while filtering the known error page. See [[Response-Size-Filtering]].

Estimate the request count:

```bash
wc -l /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

Multiply the line count by one plus the number of extensions before choosing threads. A large list with many extensions against a small lab server can produce timeouts and distorted results.

Verify a discovered file:

```bash
curl -i -s http://192.168.56.10/config.php | head -n 30
```

Check whether the file is executed or served as text. A `.bak` file returned as plain text is a different finding from a running PHP file. Record what was actually observed.

## Security analysis and authorized use

Extension scanning exposes files that were left in the web root by mistake. These files often contain credentials, connection strings, or source code. The exposure is a configuration problem, not a vulnerability in the application logic, but its impact can be high.

Detection is straightforward: web server logs show the extended path names, and a burst of requests with many suffixes from one source is distinctive. Rate limiting and a web application firewall can slow the scan. A defender can reduce exposure by removing build artefacts and backup files from the document root and by configuring the server not to serve source files as text.

> [!warning]+ Authorized use only
>
> Scan extensions only on local VMs, intentionally vulnerable applications running locally, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never scan public websites or third-party services. Use dummy credentials and synthetic data.

> [!important+] A file found is not automatically sensitive
>
> Open the file and record its content classification. A `.txt` file may be harmless documentation; a `.bak` file may contain a password. Do not report impact you have not observed.

## Common errors and troubleshooting

If no extended files appear, the extensions may not match the target stack or the file may return the same size as the error page. If many timeouts appear, the request count is too high for the server; reduce threads or extensions. If every extended word is reported, the error page size is not filtered; measure and exclude it. See [[Troubleshooting-Gobuster]] and [[Wordlists]].

## Advanced: extension discovery and automation

Choose extensions from evidence rather than habit. The `X-Powered-By` header, cookie names, and error page formats identify the framework, which narrows the likely file types. Combine this with a small extension list and a targeted wordlist for a faster, cleaner result.

Automation can run several extension sets in separate passes and merge the results, recording which set found each path. A Python script can parse Gobuster output into a table of path, extension, status, and size. Store the extension list with the output so the scan is reproducible.

Detection engineering uses the lab server logs to measure whether extended-path requests trigger an alert. Because each extension multiplies traffic, this is a good exercise in tuning a request-rate threshold that still detects a careful scan.

## Summary

Gobuster's `-x` flag appends extensions to each wordlist entry, finding files as well as directories. Requests grow by a factor of one plus the extension count, so list size and thread count must be chosen together. Match extensions to the target technology, filter the error-page size, and verify each discovered file by opening it. All scanning must stay in authorized labs. Continue with [[Threads]].

## Choosing extensions from evidence

Extension selection should follow what the target actually runs, not a habit. The `X-Powered-By` header, cookie names, error page format, and discovered paths often identify the technology. A PHP application benefits from `php`, `inc`, `phtml`, and `bak`. A Java application benefits from `jsp`, `do`, and `action`. An ASP.NET application benefits from `aspx`, `asp`, and `config`. A static site may need only `html`, `txt`, and `json`.

A small evidence-driven list is usually more effective than a large generic one. Each extension multiplies the request count, so breadth has a real cost in time and load. Start with four or five likely suffixes, examine the results, and add more only if the technology suggests they matter.

Backup and source suffixes deserve a separate pass. Files such as `config.php.bak`, `index.php.orig`, and `site.zip` may be served as plain text by a misconfigured server, exposing source or configuration. In a lab with synthetic files this is a valuable finding to practise. In production, discovered secrets must be redacted from the report.

## Extensions and status codes interact

An extension changes not only the path but also how the server handles it. A request for `/config.php` may be executed by the application server, while `/config.php.bak` may be served as a static file. The same word can therefore produce very different status codes and body sizes across suffixes. A 200 for the executed file and a 200 for the static backup are both interesting but mean different things.

When a server returns 403 for many extended paths, the extension set may be triggering a security rule rather than revealing real files. Check a random word with the same extensions. If it also returns 403, the pattern is a policy response, not evidence of content. [[HTTP-Status-Codes]] covers code interpretation.

Redirects with extensions can reveal canonical file types. A request for `/index` returning 301 to `/index.php` tells you the server's preferred suffix, which is useful information for a second pass. Record the Location header.

## Request count and performance

The approximate request count is the number of words multiplied by one plus the number of extensions. A 20,000-word list with four extensions creates 100,000 requests. This affects both runtime and the likelihood of timeouts or rate limiting. Estimate before running:

```bash
words=$(wc -l < words.txt)
echo "$words words with 4 extensions => approximately $((words * 5)) requests"
```

Purpose: print the estimated request count so the thread and timeout settings can be chosen sensibly. If the number is large, use a smaller wordlist first or split the run with `--offset`.

Thread count and timeout interact with extensions. Too many workers increase load; a timeout that is too short discards slow responses. [[Threads]] and [[Timeouts]] cover the tuning. A two-pass approach with a small list and a few extensions followed by a targeted list is usually clearer than one enormous run.

## File handling and verification

Verify a discovered file by opening it, not by trusting its name. Compare the body with what you would expect for that extension. A `.bak` file returned as HTML is probably a soft 404; a `.txt` file containing configuration text is a real exposure. Use curl with `-i` to see headers and the beginning of the body:

```bash
curl -i -s http://192.168.56.10/config.php.bak | head -n 30
```

Record the status, size, and a short description of the content. If a file contains credentials, do not reproduce them in the report; note that a configuration file was readable and redact the values. Synthetic lab values avoid this problem.

Cleanup matters. A backup file created for a lab test should be removed at the end, or later scans will report it as a finding. Record what was created and what was removed.

## Extended detection and remediation

Web logs record every extended path. A burst of requests where the same word appears with many suffixes is a distinctive pattern that a defender can alert on. Changing the user agent removes one signal but not the repetition of the base word. Test an alert on the lab server and measure false positives against ordinary traffic.

Remediation is to remove build artefacts and backup files from the document root, configure the server not to serve source files as text, and restrict or remove default administrative files. Verify by repeating the same extension scan and confirming the files no longer appear. A file that is still reachable after a configuration change means the change did not take effect.

## Advanced: patterns and custom transformations

Patterns apply a template containing `{GOBUSTER}` to each word at run time. They can add prefixes or suffixes without changing the wordlist, which is useful when testing several naming conventions. Because patterns multiply requests, estimate the total before running. A pattern that adds three variants to a word with four extensions multiplies the count by twelve.

Automation can run separate extension sets and merge the results, recording which set found each path. A Python script can parse output into a table of path, extension, status, and size. Preserve the raw output beside the parsed table because a filter decision may need to be revisited.

## Common mistakes extended

Using a generic extension list on a technology where it does not fit wastes time. Estimating request count incorrectly leads to timeouts. Treating a 200 with a `.bak` suffix as proof of sensitive content is wrong; open the file. Forgetting case sensitivity on Linux can miss files. Leaving synthetic test files behind creates false findings later.

## Evidence and reproducibility

Record the extension list with every scan. A result line shows the discovered path but not which suffixes were tested, so two runs with different `-x` values cannot be compared without metadata. Keep the wordlist path and hash, the extension list, the thread count, and the excluded lengths together.

A manifest entry might read:

```text
tool: gobuster 3.x
mode: dir
url: http://192.168.56.10
extensions: php,txt,html,bak
excluded length: 1245
threads: 20
```

Purpose: make the scan reproducible and the filter decisions visible. Values are illustrative.

## Common file types worth testing in a lab

A lab web application built in PHP often leaves `index.php`, `config.php`, and backup copies such as `config.php.bak`. A Java application may expose `web.xml`, `.jsp` files, and framework descriptors. A Node application may expose `package.json` and source maps. A static site may expose `.git` directories and `.env` files. These are examples of what to look for, not a universal checklist.

Choose suffixes from the technology you observed in the banner, cookies, and error pages. A small targeted list finds more than a large generic one because it concentrates requests where they matter. Test a few suffixes manually with curl before committing to a full run.

## Defensive verification

After removing exposed files, repeat the exact extension scan and confirm they no longer appear. Configure the web server not to serve source or backup files as text, because a file that is executed may be harmless while the same file with a different suffix is readable. Record both observations as before-and-after evidence.

Detection uses the pattern of the same word requested with many suffixes. A defender can alert on that repetition from one source. Test the alert in the lab with a small scan and measure false positives from legitimate requests for multiple file types.

## Extending the lab exercise

A useful follow-up exercise is to compare the same wordlist with no extensions, with three common extensions, and with three backup suffixes. Record the number of results and the distinct file types found in each pass. The comparison shows how each extension set changes both coverage and load, and it gives concrete evidence for the choice made in a later scan.

Another exercise places a synthetic backup file in the lab web root, runs a scan that finds it, then removes it and re-runs the identical command. The before-and-after output is a compact demonstration of remediation verification. Record the hash of the synthetic file so its removal can be confirmed.

When the exercise is complete, delete temporary files and confirm with a final scan that they are gone. A leftover test file is both a security artefact and a false finding for the next learner who uses the same lab.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [SecLists Web Content wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content) — Daniel Miessler and contributors, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
