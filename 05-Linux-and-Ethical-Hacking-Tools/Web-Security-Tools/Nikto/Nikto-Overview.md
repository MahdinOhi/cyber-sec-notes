---
title: Nikto Overview
aliases:
  - Nikto
  - Nikto Web Server Scanner
tags:
  - web-security
  - nikto
  - tool
  - overview
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nikto Overview

> [!info]+ Key idea
>
> Nikto is an open-source Perl-based web server scanner that checks a target for dangerous files, default content, outdated components, and server misconfigurations. It is a configuration and hygiene checker, not an application vulnerability scanner, and it belongs in the lab alongside proxy-based tools such as ZAP.

## What Nikto is

Nikto tests a web server against a large database of known-bad paths, default files, server configuration weaknesses, and version-dependent issues. It sends HTTP requests and classifies responses: a file that returns successfully when it should not, a header that reveals a version, a directory that is listable, an administrative interface left exposed. The result is a numbered list of findings with the path, the HTTP status, and a short explanation.

The tool is deliberately narrow. It does not maintain a browser session, does not execute JavaScript, does not understand business logic, and does not attempt to exploit injection flaws in application parameters. Those jobs belong to [[ZAP-Overview|ZAP]] and [[SQLMap-Overview|SQLMap]]. Nikto answers a different question: "is this web server configured and deployed safely?" That question is still important, because a perfectly written application can be undermined by a backup archive in the web root or an outdated server version with a published vulnerability.

> [!warning]+ Authorized use only
>
> Nikto sends hundreds or thousands of requests quickly. Run it only against local intentionally vulnerable applications or a lab server you own, on a private network such as `192.168.56.0/24`. Never scan public IP addresses or third-party websites. Take a snapshot of the target before scanning and restore it afterwards.

## History, maintainers, and project status

Nikto was written by Chris Sullo and has been maintained for many years as an open-source project. The canonical source is the `sullo/nikto` repository on GitHub, with documentation on the project wiki. The wiki states that the current documentation covers Nikto version 2.6.1. The tool is written in Perl, which explains both its portability across Unix-like systems and its dependency on a set of Perl modules.

The project remains active. Updates to the scan database and plugins are distributed through the project's update mechanism, and the wiki documents a cached check interval. This textbook assumes Nikto 2.6.x. Older tutorials often show different option names and output layouts, so check `nikto -Version` and the installed help before following an old guide.

## Official resources

- Project repository: `https://github.com/sullo/nikto`
- Project wiki and documentation: `https://github.com/sullo/nikto/wiki`
- Annotated option list: `https://github.com/sullo/nikto/wiki/Annotated-Option-List`
- Export formats: `https://github.com/sullo/nikto/wiki/Export-Formats`
- Scan tuning: `https://github.com/sullo/nikto/wiki/Scan-Tuning`
- OWASP Web Security Testing Guide: `https://owasp.org/www-project-web-security-testing-guide/`

Use these as the authoritative source for option names and database contents. Any specific command in this note should be validated with `nikto -Help` on the installed version.

## Installation and dependencies

On Kali Linux and Ubuntu 24.04 the packaged version is available from the distribution repository:

```bash
sudo apt update
sudo apt install -y nikto
nikto -Version
```

For the most current version, install from the official repository:

```bash
sudo apt install -y perl git
git clone https://github.com/sullo/nikto.git
cd nikto/program
perl nikto.pl -Version
```

A Docker image is published by the project and is the cleanest option when you do not want to install Perl modules locally:

```bash
docker pull ghcr.io/sullo/nikto:latest
docker run --rm ghcr.io/sullo/nikto:latest -h 127.0.0.1
```

Points to note:

- `apt install nikto` pulls in Perl dependencies automatically, but the packaged version may lag behind the repository.
- Running `perl nikto.pl` from the `program` directory ensures the local scan databases are found.
- The upstream repository should be cloned only from `github.com/sullo/nikto`; arbitrary forks may contain modified databases.
- Running from Docker means `127.0.0.1` refers to the container, not the host. Use a shared network or the host gateway when scanning a local application on the host.
- Nikto normally performs an update check at startup. Use `-nocheck` in an isolated lab with no internet access to avoid delays.

## The basic command

The simplest useful invocation targets one host and port:

```bash
nikto -h http://127.0.0.1 -p 80
```

Explanation:

- `-h` takes a target host or URL. It is an alias of `-url`.
- `-p` selects the port; the default is 80.
- For HTTPS use `-ssl` or give an `https://` URL, and `-p 443`.
- `-nocheck` skips the startup update check.
- `-nolookup` skips reverse DNS lookups, which avoids delays in an isolated lab.
- `-nointeractive` disables interactive keyboard features, which is essential in scripts.

A practical local-lab form is:

```bash
nikto -h 127.0.0.1 -p 80 -nolookup -nocheck -nointeractive
```

This is safe to run against a local intentionally vulnerable application. It produces a findings list in the terminal. The exact content depends entirely on the target; no specific output is asserted here.

## Architecture in one paragraph

Nikto is a Perl script surrounded by data files. A configuration file (`nikto.conf`) holds defaults such as the user agent, proxy settings, and paths to the scan databases. A set of plugin files implements scan phases: initialisation, reconnaissance, scanning hooks, and reporting. A set of database files (`db_tests`, `db_messages`, and user databases) contain the actual checks and the text shown for each finding. At runtime Nikto loads plugins, collects basic information about the target, then issues requests drawn from the databases and evaluates responses. Output is produced by a reporting plugin and can be formatted as text, HTML, CSV, JSON, XML, or SQL. See [[Nikto-Architecture]] and [[Plugin-System]].

```mermaid
flowchart TD
    CONF["nikto.conf defaults"]
    PLUGINS["Plugin files by phase"]
    DB["Scan databases db_tests and db_messages"]
    CLI["Command line options"]
    CORE["Nikto core engine"]
    REQUESTS["HTTP requests to local target"]
    RESPONSES["Responses compared with db_tests rules"]
    REPORT["Reporting plugin and output formats"]

    CONF --> CORE
    PLUGINS --> CORE
    DB --> CORE
    CLI --> CORE
    CORE --> REQUESTS
    REQUESTS --> RESPONSES
    RESPONSES --> CORE
    CORE --> REPORT
```

The diagram shows that the databases are data, not code. Updating them changes what Nikto detects without changing the engine.

## Where Nikto fits in a web test

A sensible lab sequence is:

1. Discover the host and open ports with network scanning tools in the earlier modules.
2. Fingerprint the web server with passive means and with Nikto's reconnaissance phase, covered in [[Web-Server-Fingerprinting]].
3. Run Nikto for configuration and dangerous-file checks.
4. Browse the local application through [[Proxy-ZAP|ZAP's proxy]] and run passive and active scans.
5. Investigate any injection lead with [[SQLMap-Overview|SQLMap]] on a deliberately vulnerable page.
6. Validate every finding manually and remediate, then rerun the same commands.

Nikto is first because it is cheap and covers deployment mistakes that proxy tools do not look for. It is not last because its version-based findings need context and are often misleading.

## Interpreting the results

Findings normally identify a path, a status code, and a short description. Learn to classify them:

Configuration findings such as a missing security header or a directory listing are directly observable and usually reliable.

Dangerous-file findings mean a path responded in a way that suggests it exists. Verify by requesting it manually through the lab browser or `curl`.

Version findings mean a banner or page advertises a version. They are leads to be checked against the component's own documentation, not proof of a vulnerability.

Injection-style findings from Nikto are hints only; confirm them with a dedicated tool in the lab.

This classification is the basis of [[False-Positives-Nikto]] and [[Limitations-Nikto]].

## Common options at a glance

| Option | Purpose |
| --- | --- |
| `-h`, `-url` | Target host or URL |
| `-p` | Target port |
| `-ssl` | Force HTTPS |
| `-Tuning` | Select test categories |
| `-Plugins` | Select plugins to run |
| `-Format` | Output format such as txt, json, xml, csv, htm |
| `-output` | Write output to a file |
| `-id` | HTTP authentication credentials |
| `-vhost` | Virtual host name for the Host header |
| `-useproxy` | Send traffic through a proxy |
| `-maxtime` | Limit scanning time per host |
| `-Pause` | Delay between tests |
| `-evasion` | Apply request encoding techniques |
| `-404code`, `-404string` | Define negative responses |
| `-nocheck`, `-nolookup`, `-nointeractive` | Quiet automation-friendly run |

Each is explained in [[Scan-Options]] with syntax and practical examples.

## Performance and automation

A full Nikto run can produce thousands of requests. For a small local lab it usually completes quickly, but a large virtual host or a slow container can take minutes. Useful controls:

Use `-Tuning` to restrict categories to what you are studying.

Use `-maxtime` to cap the run.

Use `-Pause` to slow requests when the target is fragile.

Use output redirection and a format suitable for parsing in automation.

Take a snapshot first, because some tests can trigger state changes or error conditions.

An example of a bounded, machine-readable run:

```bash
nikto -h 127.0.0.1 -p 80 \
  -Tuning 2b \
  -Format json \
  -output /tmp/nikto-lab.json \
  -nolookup -nocheck -nointeractive
```

Here `-Tuning 2b` selects misconfiguration/default-file tests and software identification, which are exactly the categories this note emphasises. The output file is written in JSON for later parsing.

## Security limitations

Nikto cannot see anything behind authentication unless credentials are supplied with `-id`, and even then it does not maintain a complex session. It does not execute JavaScript, so client-side routes are invisible. It does not parse application logic. Its database ages: a check written for an older server version may no longer be relevant, and a new deployment style may not be covered. It is also noisy enough to be noticed in logs.

These limitations are not defects; they define the tool's scope. Using Nikto as if it were a full application scanner produces both false positives and false negatives. A report should say explicitly that only server configuration and known-file checks were performed.

## Defensive considerations

Everything Nikto looks for is also visible to an attacker. The remediation path is straightforward: remove default content and backups, disable directory listings, hide version banners where practical, patch components, enforce security headers, and keep administrative interfaces off public interfaces. A defensive exercise is to run Nikto against a lab server, apply the fixes, and rerun the identical command to see which findings disappear.

## Alternatives

Nikto overlaps with general web scanners only at the edges. ZAP provides proxy-based passive and active scanning with authentication and crawling. Burp Suite offers a similar interactive workflow. Specialised server scanners focus on TLS configuration or HTTP behaviour in more depth. Nikto remains useful because it is scriptable, database-driven, and very fast at answering the deployment-hygiene question.

## Summary

Nikto is a fast, data-driven web server hygiene checker. It answers questions about dangerous files, defaults, banners, and configuration that proxy-based scanners do not ask. Install it from a trusted source, keep the scope to a local lab, understand that its findings are leads, and validate them before reporting.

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

- [Nikto Project Repository](https://github.com/sullo/nikto) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Wiki Home](https://github.com/sullo/nikto/wiki) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Annotated Option List](https://github.com/sullo/nikto/wiki/Annotated-Option-List) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Tuning](https://github.com/sullo/nikto/wiki/Scan-Tuning) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Export Formats](https://github.com/sullo/nikto/wiki/Export-Formats) — Sullo and contributors, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
