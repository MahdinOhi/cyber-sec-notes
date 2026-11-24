---
title: Default Files Detected by Nikto
aliases:
  - Nikto Default Files
  - Default-Files
tags:
  - web-security
  - nikto
  - files
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Default Files Detected by Nikto

> [!info]+ Key idea
>
> Default files are files installed by web server software, frameworks, or sample applications that remain after deployment. They reveal what is running, sometimes expose administrative functions, and are among the first things Nikto looks for because they are predictable and frequently forgotten.

## What default files are and why they persist

When a web server or application framework is installed, it often includes a set of files that are useful during setup: documentation, example scripts, sample pages, maintenance tools, administrator interfaces, and README files. These files serve a legitimate purpose on a development machine. Problems arise when the same installation is deployed to a live or lab server without removing them.

They persist for several reasons. Package installers place them in standard locations and do not remove them on upgrade. Deployment scripts copy an entire installation directory instead of a curated release artefact. Administrators are unaware of their existence. A sample application is left in place "just in case" and eventually forgotten. Whatever the cause, the result is a predictable set of URLs that anyone can request.

From a security point of view, default files matter for three reasons. They identify the software and version, which supports targeted attacks. They may provide a functional administrative interface with weak or default authentication. They may expose configuration details, example credentials, or code paths that the real application hides. Nikto's database contains thousands of such paths, and its checks ask the target whether each one resolves.

> [!warning]+ Authorized use only
>
> Requesting default paths is only appropriate against local intentionally vulnerable applications or lab servers you own. Never enumerate default files on public systems. In the lab, do not use any default credentials you discover outside the isolated application.

## The relationship to dangerous files

This note overlaps with [[Dangerous-Files]], which covers backups, archives, and editor leftovers. The distinction is about origin rather than risk. A dangerous file was usually placed there accidentally by a developer or a build process. A default file was placed there deliberately by a software installer. Both are reachable files that should not be, and both are detected by the same basic mechanism: request the path and classify the response.

The overlap is why Nikto groups these checks under tuning category 2, described as misconfiguration and default file, and category 1, described as interesting file or seen in logs. A practical lab run usually includes both categories together:

```bash
nikto -h 127.0.0.1 -p 80 \
  -404code '404' \
  -404string 'not found' \
  -Tuning 12b \
  -nolookup -nocheck -nointeractive
```

The tuning string `12b` combines interesting-file checks, misconfiguration and default-file checks, and software identification. This is a good general-purpose first pass for a local web server. The negative-response values are illustrative; derive them from the actual lab target before relying on the result.

## Classes of default file

Documentation and README files are the least harmful class but still useful to an attacker because they name the product and sometimes the version. They are easy to remove and should be.

Sample applications and example scripts are more concerning. They may contain known vulnerabilities, demonstration credentials, or code that writes to the filesystem. A sample application left on a production server has historically been a common entry point for automated attacks.

Administrative interfaces are the most significant class. A default admin panel with default credentials gives immediate control. Even when credentials are changed, the panel's presence expands the attack surface and may have its own vulnerabilities.

Installation and setup scripts may be callable again, resetting configuration or exposing internal paths.

Default credentials files and example configuration files may contain usernames and passwords intended only for demonstration.

Version-controlled metadata and package manifests identify exact component versions, which supports vulnerability lookup. See [[Outdated-Components]] for the reasoning chain from version to risk.

## How Nikto decides a default file exists

The engine generates candidate paths from the database and sends requests. A response is positive when it does not match the configured negative-response rules. Additional signals may be used: a characteristic string in the body, a particular content type, or a known header. The database encodes both the path and the matching rule.

The accuracy of this process depends on the target's error behaviour. Three common patterns cause trouble:

A real 404 status with a standard error page works well with the default classification.

A soft 404 returning status 200 with a custom page requires `-404string`.

A catch-all route that serves the application shell for every path requires both a body string and careful manual verification.

```bash
# Establish the negative baseline directly before tuning Nikto
curl -sS -o /dev/null -w 'status=%{http_code} size=%{size_download}\n' \
  http://127.0.0.1/this-path-is-guaranteed-not-to-exist-lab
curl -sS http://127.0.0.1/this-path-is-guaranteed-not-to-exist-lab | head -c 300
```

The first command reports the status and body size of a known-nonexistent path. The second shows the first part of its body so you can choose a stable negative-response string. Use these observations to set `-404code` and `-404string`. Without this step, a soft-404 application will produce a long list of meaningless findings.

## Verification workflow

For each reported default file:

Open it in a lab browser through [[Proxy-ZAP|ZAP's proxy]] so the exact exchange is recorded.

Read the body. A real documentation page or sample application looks like what its name implies. A generic error page does not.

Compare the response with the negative baseline. Status, length, and body should differ in a meaningful way.

Check whether the path requires authentication. A protected administrative interface is still a finding, but a different one from an open interface.

Decide whether the file is sensitive. Documentation alone is informational; an admin interface with default credentials is high impact.

Record the URL, status, body size, and classification. Do not copy secrets into a report.

This workflow is deliberately manual. Automation can find candidates; it cannot decide context.

## Fingerprinting value of default files

A default file is often the strongest available fingerprint. Error page formatting, image assets, and documentation text are harder to disguise than a `Server` header. When a banner is generic, a sample application's distinctive page can still identify the product and version. This is why [[Web-Server-Fingerprinting]] and this topic are closely connected.

The reverse is also true: a default file can be deliberately forged. A defender can leave a misleading sample page to confuse scanners, though this is of limited value against a determined attacker and can itself cause confusion. The reliable confirmation remains the local machine's installed packages and configuration.

## Root causes and prevention

Default files persist because of deployment practices. Preventing them is straightforward in principle:

Build release artefacts from a curated file list rather than copying an installation directory.

Add a deployment step that removes documentation, samples, and installation scripts from the web root.

Exclude hidden directories and metadata from release packages.

Run a post-deployment check that requests a small list of known default paths and fails if any resolve.

Keep administrative interfaces on a separate management network or behind strong authentication.

The last control is the most important: even a perfectly curated web root is not enough if an admin console is exposed on a public interface.

## False positives in default-file checks

A scanner report is full of surprises when an application uses catch-all routing. Specific causes:

A single-page application serves one HTML file for all routes, so every guessed default path returns 200.

A framework maps unknown paths to a custom error page with status 200.

A reverse proxy returns its own branded error page for every unknown path.

A path exists but is intentionally public, such as a documented sample in a training lab.

A URL rewriting rule sends all requests for a directory to an index page.

The remedy is always a manual check against the real response and comparison with a negative baseline. A finding without a verified body is not a finding.

## False negatives

A default file whose name is not in the database will not be found. A file behind authentication will be missed unless credentials are supplied with `-id`. A file on a virtual host reached through the wrong Host header will be missed unless `-vhost` is set. A file excluded by tuning will not be tested. State these limits in the report: list the tuning categories used and the fact that the wordlist is not exhaustive.

## Detection and defence

From the defender's side, requests for default paths are easy to spot in logs: a sequence of predictable URLs, often for files that do not belong to the application, arriving from one client in quick succession. An alert on paths such as installation scripts, sample applications, and metadata directories is useful, though an attacker can change the user agent and pace.

The durable defence is removal. A lab exercise that demonstrates this well:

Start a lab web server with its default installation intact.

Run Nikto with categories 1, 2, and b, recording the default-file findings.

Remove the sample applications, documentation, installation scripts, and metadata from the web root.

Restart the server and rerun the identical command.

Compare the two result sets and write a short before-and-after note.

This exercise closes the loop between detection and remediation.

## Advanced use of tuning and plugins

`-Tuning x` reverses a category selection, meaning "include everything except". If denial-of-service tests are not appropriate for a fragile lab container, use reverse tuning to exclude that category while keeping the rest. The documented category for denial of service is 6:

```bash
nikto -h 127.0.0.1 -Tuning x6 -nolookup -nocheck -nointeractive
```

`-Plugins` selects specific plugin names instead of categories, with the default `@@DEFAULT`. This is useful when you want to observe only the reconnaissance phase or only the reporting behaviour. Use `-list-plugins` to see what is available in the installed version.

User-defined databases can add organisation-specific default paths. The wiki pages Scan Database Syntax and User Defined Tests document the format. Adding a local path and verifying it with `-dbcheck` is a good way to learn how the database drives the scan.

## Common errors

Every path reported means the negative response is wrong for a soft-404 application.

No default files found on a server known to have samples means tuning excluded category 2 or authentication blocked the request.

Findings change between runs with no target change means the database or plugin version changed; compare `-Version` output.

A reported admin interface cannot be opened manually means the server behaves differently for the scanner's user agent; compare the exact request through ZAP.

The run is slow means update checks and DNS lookups were not disabled, or tuning included a large category set.

## Summary

Default files are installer-provided pages, samples, documentation, and admin interfaces left in a web root. They identify software, expand attack surface, and sometimes expose direct control. Nikto finds them by requesting predictable paths. Establish the negative baseline, verify every candidate against real content, remove what should not be served, and rerun the same command to prove the fix.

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
- [Nikto Plugin List](https://github.com/sullo/nikto/wiki/Plugin-list) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto User Defined Tests](https://github.com/sullo/nikto/wiki/User-Defined-Tests) — Sullo and contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [CISA Secure by Design Guidance](https://www.cisa.gov/) — CISA, current. Accessed 2026-11-25.
