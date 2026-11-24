---
title: Dangerous Files Detected by Nikto
aliases:
  - Nikto Dangerous Files
  - Dangerous-Files
tags:
  - web-security
  - nikto
  - files
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Dangerous Files Detected by Nikto

> [!info]+ Key idea
>
> Dangerous files are files that exist in a web root but should not be reachable: backups, source archives, configuration files, credentials, and development leftovers. Nikto checks for them by name, and finding one is often more valuable than finding a subtle application bug because it can expose the entire system at once.

## What makes a file dangerous

A file in a web root is dangerous when it is both sensitive and reachable. Sensitivity comes from content: a database dump, a configuration file with passwords, a source archive, an editor backup, a private key, or an old version of an application with known flaws. Reachability comes from web server configuration: the file sits under a served path and the server will return it to anyone who requests the right URL.

The combination is a deployment failure. The file may have been placed there by a developer, left by an editor, produced by a deployment script, or forgotten after a migration. Nikto's database encodes the names such files commonly have, and its checks ask the server whether those names resolve.

Typical categories include:

Backups with extensions such as `.bak`, `.old`, `.zip`, `.tar.gz`, and `.sql`.

Editor temporary files, including swap files and copies with a tilde suffix.

Version control metadata directories and files.

Configuration files and environment files that may contain secrets.

Log files that record requests and possibly credentials.

Administrative scripts and installation scripts left after setup.

> [!warning]+ Authorized use only
>
> Requesting known-bad filenames is safe only against a local intentionally vulnerable application or a lab server you own. Never scan public systems. If a sensitive file is found in the lab, do not exfiltrate it: open it locally, note what class of information it contains, remediate, and record the finding.

## How the checks work

Nikto builds candidate paths from its database and applies them to the target. A response that is not classified as negative suggests the file exists. Because classification depends on the application's error behaviour, the same preparation described in [[Server-Misconfiguration]] applies: request a path that certainly does not exist, then configure `-404code` and `-404string` to match that response.

```bash
# Baseline first, then check dangerous-file categories on the local lab target
nikto -h 127.0.0.1 -p 80 \
  -404code '404' \
  -404string 'no such file' \
  -Tuning 1 \
  -nolookup -nocheck -nointeractive
```

Category 1 is described as "interesting file or seen in logs", which is the category most dangerous-file checks belong to. The strings shown are illustrative of the values required; derive the real ones from the lab application.

## Mutate mode for filename discovery

Nikto includes a mutate feature that guesses additional file names beyond the static database. The documented mutate values are:

`1` tests all files with all root directories.

`2` guesses password file names.

`3` enumerates usernames through Apache-style user directories.

`4` enumerates usernames through a CGI wrapper pattern.

```bash
# Enable mutation of file names and roots in the lab
nikto -h 127.0.0.1 -p 80 -mutate 1 -nolookup -nocheck -nointeractive
```

Purpose and caution:

- `-mutate 1` combines known roots and filenames, multiplying the number of requests substantially.
- It is slower and noisier than a plain run, so use it after a normal run has established the baseline.
- It increases the chance of collateral effects on a fragile application. Snapshot the lab VM first.
- `-mutate-options` supplies information needed by some mutation modes; check the official documentation for the exact format.

## Verification of a candidate file

A positive response is not proof. Work through these checks:

Request the path manually through the lab browser or a proxy and read the content. A real backup file has recognisable structure; a custom error page does not.

Compare the response with the negative baseline in status, length, and body. If they are identical under different names, the server is returning a catch-all page.

Check the `Content-Type` header. A SQL dump served as `application/octet-stream` behaves differently from one served as HTML, though both may still expose data.

Check whether authentication is required. A protected file is less exposed than an open one, though still a problem if credentials are weak.

Determine what the file contains without copying it outside the lab. Note the class of information: credentials, source code, internal hostnames, or personal data.

Record the exact URL, the status code, the approximate size, and the content class. Avoid writing the secret values themselves into a report.

## Root causes

Understanding why dangerous files appear helps prevent them:

Editors create backup and swap files when a developer saves a change directly on a server.

Deployment scripts copy archives into the web root as an intermediate step and fail to remove them.

Developers place a copy of a configuration file in a public directory while debugging.

Version control directories are deployed because a build copies the whole working tree rather than a release artefact.

Old application versions remain after an upgrade and are still reachable through their original paths.

Log rotation writes logs into a served directory with permissive settings.

Each cause has a specific preventive control: deploy only release artefacts, exclude hidden files and metadata from builds, keep backups outside the web root, and add a deployment check that scans for unexpected file extensions.

## Impact analysis

The impact of a dangerous file depends on its content:

A source archive can reveal application logic, hardcoded credentials, and internal paths.

A configuration file can expose database passwords and API keys.

A database dump can expose all application data in one request.

A private key can enable impersonation of the server.

An old application version can provide a known entry point with published exploits.

A log file can reveal session identifiers and personal data.

In a lab, you can safely determine the content class. On a real engagement, do not retrieve or store sensitive data beyond what the rules of engagement allow. The finding is the existence of the file, not a copy of its contents.

## False positives

Dangerous-file checks are a classic source of false positives. Causes include:

A catch-all route returning status 200 with the site's home page for every unknown path.

A single-page application serving the same HTML shell for all paths.

A wildcard DNS configuration pointing every name at the same server.

A file with a dangerous-sounding name that is intentionally public and harmless, such as a sample download.

A path handled by the application framework rather than by the filesystem, producing a meaningful response for a nonexistent file.

The only remedy is manual verification. Configure the negative response correctly, then open each candidate. Never report a file as exposed because a scanner saw a 200 status.

## False negatives

A wordlist cannot find names it does not contain. A file stored under a random name, in a directory not in the database, or behind authentication will be missed. Version control metadata behind a denied route is invisible. Tuning that excludes category 1 removes these checks entirely. State these limits in a report so readers do not assume exhaustive coverage.

## Remediation and verification

Remediation is usually simple: delete the file from the web root, move it to a protected location, or deny access at the server level. The best fix is to remove it, because renaming a sensitive file to a less obvious name is security by obscurity.

After remediation, rerun the exact command used to find the file. The finding should disappear. Also request the URL manually to confirm the server no longer returns the content. A finding that disappears from Nikto but remains reachable through a direct request means the negative-response rule changed, not that the file was removed.

## Detection and defence from the blue side

Requests for backup extensions and version control paths are a strong signal in logs. A defender can alert on repeated requests for `.git`, `.env`, `.sql`, and `.bak` paths. But detection is secondary: the primary control is ensuring such files are never served. Continuous automated checks against your own local builds turn this into a regression test.

A useful lab exercise compares two deployments: one built by copying a working directory and one built from a clean release artefact. Running the same Nikto command against both shows exactly which dangerous files the deployment process introduced.

## Advanced topics

Nikto's user databases can be extended with organisation-specific filenames. The wiki documents the Scan Database Syntax and User Defined Tests pages. In a lab you can add a filename used by your own application, verify the database with `-dbcheck`, and confirm the check fires. This is a practical way to learn how rule databases work.

Running Nikto through [[Proxy-ZAP|ZAP]] lets you inspect the exact request and response for each candidate, which is the best way to understand why a false positive occurred. Comparing Nikto's finding with ZAP's passive classification teaches how two rule sets interpret the same evidence.

## Common errors

All candidates reported as found means the negative response was not configured for a soft-404 application.

The mutation run takes too long means `-mutate 1` multiplied the request count; revert to a plain run and use a narrower tuning.

A file is reported but cannot be opened manually means the server returns different content for the scanner's user agent or headers; compare the exact request in ZAP.

No files found on a known vulnerable lab server means tuning excluded category 1 or authentication blocked the requests.

The run stalls means DNS or update checks were not disabled in an offline lab.

## Summary

Dangerous files are sensitive files that should never be reachable. Nikto checks for them by name, with mutate mode expanding the guess space. Establish a negative-response baseline, verify every candidate against real content, classify the information class, remediate by removing the file, and rerun the same command to prove the fix. Report the existence of the file, not its secrets.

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
## References

- [Nikto Scan Tuning](https://github.com/sullo/nikto/wiki/Scan-Tuning) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto User Defined Tests](https://github.com/sullo/nikto/wiki/User-Defined-Tests) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Database Syntax](https://github.com/sullo/nikto/wiki/Scan-Database-Syntax) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Annotated Option List](https://github.com/sullo/nikto/wiki/Annotated-Option-List) — Sullo and contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
