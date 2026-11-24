---
title: Nikto Scan Options
aliases:
  - Nikto Command Line Options
  - Scan-Options
tags:
  - web-security
  - nikto
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nikto Scan Options

> [!info]+ Key idea
>
> Nikto's options fall into a few groups: target selection, transport and authentication, test selection, response classification, evasion, output, and automation hygiene. Knowing which group an option belongs to makes the long help text manageable and prevents the most common configuration mistakes.

## Reading the help output

The authoritative option list is the Annotated Option List on the project wiki, and the installed help is authoritative for the exact version:

```bash
nikto -Help
nikto -Version
```

Options marked with a plus sign in the wiki require an argument. This note groups the documented options by purpose and explains the ones a learner uses most. It does not assert any option not present in the official list. Check the installed help before using an option in a script.

> [!warning]+ Authorized use only
>
> These options are described for use against local intentionally vulnerable applications or lab servers you own on a private network. Never aim a Nikto scan at a public address or a third-party system.

## Target selection

`-h` and `-url` are aliases that set the target host or URL. `-p` sets the port, defaulting to 80. `-ssl` forces TLS, while `-nossl` disables it. `-ipv4` and `-ipv6` restrict address family. `-check6` tests whether IPv6 works.

```bash
nikto -h 127.0.0.1 -p 80 -nolookup -nocheck -nointeractive
nikto -url https://127.0.0.1/ -p 443 -nolookup -nocheck -nointeractive
```

Purpose: the first command scans plain HTTP on the local lab application; the second forces HTTPS. `-nolookup` skips reverse DNS, which avoids delays in an isolated network. `-nocheck` skips the startup update check. `-nointeractive` disables keyboard features so the command is safe in a script.

`-root` prepends a directory to every request, which is useful when the application lives under a subpath. `-vhost` sets the Host header for virtual hosting. `-Cgidirs` selects which CGI directories are scanned, accepting `none`, `all`, or a space-separated list of paths.

## Authentication and headers

`-id` supplies HTTP authentication credentials in `id:pass` or `id:pass:realm` form. `-Add-header` adds an arbitrary header and can be repeated. `-useragent` forces a specific user agent string. `-key` and `-RSAcert` supply a client certificate key and certificate for mutual TLS.

```bash
nikto -h 127.0.0.1 \
  -id 'labuser:lab-only-password' \
  -Add-header 'X-Lab-Token: local-test-value' \
  -nolookup -nocheck -nointeractive
```

Use only dummy credentials created in the lab application. Remember that headers may be recorded in logs and reports. `-useproxy` accepts a proxy address such as `http://127.0.0.1:8080`, which lets Nikto traffic pass through [[Proxy-ZAP|ZAP]] for inspection.

## Test selection: tuning

`-Tuning` selects categories by character. The documented categories are:

`1` interesting file or seen in logs.

`2` misconfiguration or default file.

`3` information disclosure.

`4` injection tests such as XSS and script content.

`5` remote file retrieval inside the web root.

`6` denial of service.

`7` remote file retrieval across the whole server.

`8` command execution or remote shell.

`9` SQL injection.

`0` file upload.

`a` authentication bypass.

`b` software identification.

`c` remote source inclusion.

`d` web service tests.

`e` administrative console.

`x` reverse tuning, meaning include everything except the listed categories.

```bash
# Only misconfiguration and identification
nikto -h 127.0.0.1 -Tuning 2b -nolookup -nocheck -nointeractive

# Everything except denial-of-service tests
nikto -h 127.0.0.1 -Tuning x6 -nolookup -nocheck -nointeractive
```

The first form is ideal for a first lab run because it covers the deployment-hygiene checks emphasised in this series. The second keeps broad coverage while excluding the noisiest category, which is sensible on a fragile local container. See [[Server-Misconfiguration]] and [[Default-Files]].

## Test selection: plugins and mutation

`-Plugins` selects plugin names, defaulting to `@@DEFAULT`. `-list-plugins` lists them without testing. `-Userdbs` selects user databases. `-mutate` guesses additional names, and `-mutate-options` supplies information to the mutation modes. See [[Plugin-System]] for details.

```bash
nikto -h 127.0.0.1 -mutate 1 -nolookup -nocheck -nointeractive
```

Mutation multiplies requests, so run it only after a plain run has established the target's behaviour and only with a snapshot ready.

## Response classification

`-404code` lists status codes treated as negative responses. `-404string` supplies a regular expression matching a negative response body. These are the two most important accuracy controls for applications with custom error pages.

`-Platform` restricts tests to a target platform, accepting `nix`, `win`, or `all`. `-noslash` strips a trailing slash. `-followredirects` follows 3xx responses. `-nocookies` stops Nikto from reusing cookies from responses.

```bash
nikto -h 127.0.0.1 \
  -404code '404,302' \
  -404string 'page not found' \
  -followredirects \
  -nolookup -nocheck -nointeractive
```

The negative-response values must be derived from a real request to a nonexistent path on the lab application. Copying them from a tutorial is a common cause of false results. See [[False-Positives-Nikto]].

## Evasion

`-evasion` applies request-encoding transformations. The documented values are numbered one through eight plus `A`, `B`, and `R`: random non-UTF8 URI encoding, directory self-reference, premature URL ending, a long random prefix, a fake parameter, TAB as a request spacer, URL case changes, Windows separators, carriage-return spacer, binary spacer, and a random user agent from the database. Multiple values can be combined.

```bash
nikto -h 127.0.0.1 -evasion 235 -nolookup -nocheck -nointeractive
```

Evasion tests how a server or protection device normalises requests. A server that rejects an unusual encoding may be behaving correctly, so a difference is not automatically a vulnerability. Use evasion deliberately in the lab and compare results with a plain run.

## Timing and limits

`-timeout` sets the request timeout in seconds, defaulting to 10. `-Pause` sets a delay between tests in seconds, accepting integers or floats. `-maxtime` caps testing time per host with values such as `5m` or `300s`. `-nointeractive` disables interactive features.

```bash
nikto -h 127.0.0.1 -Pause 0.5 -maxtime 5m -nolookup -nocheck -nointeractive
```

This is a gentle scan suitable for a small lab container. The pause reduces load and the maximum time prevents a stuck run.

## Output

`-Format` selects output formats: `txt`, `json`, `xml`, `csv`, `htm`, `sql`, or `sqld`. Multiple formats are comma-separated. `-output` names the destination file; a dot requests automatic naming. `-Save` stores positive responses in a directory. `-Display` controls what is shown, with documented values for redirects, cookies, successful responses, authentication-required URLs, errors, progress, and debug output.

```bash
nikto -h 127.0.0.1 \
  -Format txt,json \
  -output /tmp/nikto-lab \
  -Display P \
  -nolookup -nocheck -nointeractive
```

This writes two files from one base name and prints progress to standard output. See [[Output-Formats-Nikto]].

## Maintenance and diagnostics

`-nocheck` skips the startup update check. `-nolookup` disables DNS lookups. `-dbcheck` validates databases. `-Version` prints plugin and database versions. `-config` selects an alternate configuration file. `-Option` overrides a configuration variable and can be repeated. `-Help` prints the option list.

```bash
nikto -dbcheck
nikto -Version
nikto -h 127.0.0.1 -Option USERAGENT=lab-scanner -nolookup -nocheck
```

Record `-Version` output with every report so findings can be reproduced.

## Common mistakes

Confusing `-host` and `-h` is not a problem because they are aliases, but confusing the target port with the API port of another tool is. Forgetting `-nolookup` in an offline lab causes long delays. Forgetting `-nocheck` causes the same. Using a tuning string copied from an old tutorial may select different categories in the installed version. Supplying negative-response strings copied from someone else's application produces meaningless results. Running mutation without a snapshot risks leaving the lab application in a changed state.

## Verification before a real run

A short checklist prevents most errors:

Run `nikto -Version` and record the result.

Run `nikto -Help` and confirm every option you intend to use exists.

Request a nonexistent path with `curl` and derive the negative-response values.

Confirm the target address and port from the lab network, not from memory.

Confirm the tuning string against the official documentation.

Take a snapshot of the lab VM.

Run a short bounded scan with `-maxtime` before a full run.

## Summary

Group Nikto options by purpose: target, authentication, test selection, response classification, evasion, timing, output, and diagnostics. The two most important accuracy controls are the tuning string and the negative-response rules. Check the installed help, record the version, and keep every run inside a local lab.

## Verification and evidence for Nikto work

A Nikto result is a list of candidates derived from a general database. Turning that list into trustworthy findings requires a short, repeatable verification process. The first step is to establish what a negative response looks like on the target. Request a path that certainly does not exist and record its status code, body text, and length. Applications that return a custom error page with status 200 will otherwise make almost every guess look like a successful find. The documented options that define negative responses should be set from this observation rather than copied from a tutorial.

The second step is to record the scanner's own versions. Plugin and database revisions change what Nikto detects, so a result without a version record cannot be reproduced. The third step is to open each candidate manually through a browser or a proxy such as ZAP and read the actual response. A finding is supported when the content matches what the path name claims and differs meaningfully from the negative baseline. A custom error page, a single-page application shell, or a catch-all redirect is not evidence of an exposed file.

The fourth step is classification. Configuration findings such as a missing header or a directory listing are directly observable. Dangerous-file findings require content inspection. Version findings require confirmation against authoritative sources and, in a lab, against the local machine. Injection-style hints require a dedicated tool. Each class gets a different level of trust and a different verification method.

The fifth step is to record rejected candidates with reasons. A finding that is false for a soft-404 application may be true for a different application, so the reason must name the evidence. Keeping a short register of rejected findings prevents repeated investigation and makes an audit trail. The sixth step is to state coverage limits: the tuning categories used, the plugin set, whether authentication was supplied, and the fact that the database is not exhaustive. A clean Nikto run says that the selected checks produced no findings; it does not say the server is secure.

The seventh step is remediation and re-verification. Remove the file, correct the configuration, or patch the component, then rerun the identical command and confirm the specific finding disappeared. Also request the URL manually after the change, because a finding can vanish from a report when the negative-response rule changes rather than when the issue is fixed.

These steps apply to every topic in this series, whether the scan targets dangerous files, default content, headers, or banners. They are quick in a small lab and they are the difference between a transcript and an assessment. Keep the evidence local, redact any sensitive values, and delete saved responses and output files during cleanup. All scans remain inside a local intentionally vulnerable application or a lab server you own on a private network.
## How this topic fits the wider web test

Nikto answers a narrower question than a proxy-based scanner. It asks whether a web server has predictable files, default content, misleading banners, and configuration weaknesses. It does not ask whether a parameter is injectable, whether a session can be bypassed, or whether a business workflow can be abused. Those questions belong to the proxy-based tools and to manual testing. Keeping the questions separate is what makes a test report readable.

A sensible lab sequence starts with Nikto because it is quick and finds deployment mistakes that would otherwise be overlooked. It continues with browsing through a proxy, passive analysis of the traffic, crawling to discover more of the application, and active scanning of the local target. Any injection lead is then investigated with a dedicated tool on a deliberately vulnerable page. Every finding is manually validated, remediated, and re-tested with the command that found it.

The comparison between tools is educational. When Nikto and ZAP both flag a missing security header, the evidence is corroborated. When Nikto reports a default file that ZAP never visited, that is a reminder that scanners discover different surfaces. When a version banner attracts a Nikto finding but the local package list shows a different version, that is a lesson about trusting banners. Recording these agreements and disagreements teaches more than the finding list itself.

Defensively, everything Nikto checks is available to an attacker who knows the same database. The remediation is concrete: remove default content, delete backups, hide version information, patch components, configure security headers, and keep administrative interfaces off public networks. Running the same bounded Nikto command against a lab server before and after those changes gives a clean before-and-after demonstration.

Keep the lab boundary visible. Use only a local intentionally vulnerable application or a lab server you own, on a private address range. Take a snapshot before any run that may change state. Use dummy credentials if authentication is required. Redact output before sharing, and delete request logs, saved responses, and reports during cleanup.
## Final lab checklist

Record the target address and port, confirm the service is reachable with a simple request, note the Nikto plugin and database versions from the version option, derive negative-response values from a known-nonexistent path, choose tuning categories deliberately, take a snapshot, and run a bounded scan first. For each candidate, compare the response with the negative baseline, open it in a browser or proxy, and record a verdict with a reason. Apply remediation to one confirmed issue, rerun the identical command, and confirm that specific finding disappeared. State the coverage limits in the report. Redact output, delete saved responses, and restore the snapshot during cleanup. This checklist is short enough to use on every exercise and prevents most of the confusion that arises from soft error pages, misleading banners, and stale database versions.
## Closing reminder

A scanner report is a starting point for investigation, not a final judgement. The value of a finding comes from the evidence behind it and from the clarity of the scope statement beside it. Keep the lab local, keep the records short, and verify each claim by replaying the request that produced it.
## Why accuracy is a process

Accuracy in a Nikto exercise does not come from a single clever option. It comes from a sequence of small decisions: a target that is confirmed reachable, a negative response that is measured rather than assumed, a plugin and database version that is recorded, tuning categories that are chosen for a reason, and findings that are opened and read. Each decision removes one source of error. Skipping any of them leaves a gap that a soft error page or a misleading banner can fill with a false result.

The same process creates useful documentation. When a reader can see how the negative response was established and how each candidate was verified, they can judge the conclusion instead of taking it on trust. When a candidate is rejected, a written reason prevents the next tester from repeating the same investigation. When a fix is applied, rerunning the original command shows exactly what changed. This is the practical meaning of a verifiable assessment.

None of this requires a large amount of time in a small lab. A focused exercise with a short wordlist, a bounded tuning set, and five manually verified findings teaches more than an enormous unread report. Keep the scope narrow, keep the evidence close at hand, and let the target's actual responses decide what is real.
## References

- [Nikto Annotated Option List](https://github.com/sullo/nikto/wiki/Annotated-Option-List) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Tuning](https://github.com/sullo/nikto/wiki/Scan-Tuning) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Config Variables](https://github.com/sullo/nikto/wiki/Config-Variables) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Verbose Debug Output](https://github.com/sullo/nikto/wiki/Verbosity-Debug-Output) — Sullo and contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
