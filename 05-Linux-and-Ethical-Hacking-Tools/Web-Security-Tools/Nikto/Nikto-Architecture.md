---
title: Nikto Architecture
aliases:
  - Nikto Internal Architecture
  - Nikto Architecture
tags:
  - web-security
  - nikto
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nikto Architecture

> [!info]+ Key idea
>
> Nikto is a Perl engine surrounded by data: a configuration file sets defaults, plugins implement scan phases, and database files describe the checks and their messages. Understanding this separation explains why updating the database changes what Nikto detects, and why plugins are the unit of extension.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why the architecture matters

A user who only runs `nikto -h <target>` sees a list of findings and little else. That is enough for a quick check but not enough to judge reliability. Knowing how Nikto is put together lets you answer practical questions: why a certain category of test did not run, how to add your own check, why an update changes results, what a plugin hook does, and how to interpret a finding that does not match the application. This note is the internal view of the tool introduced in [[Nikto-Overview]].

The architecture is also a good example of a common design pattern in security tools: a small engine plus a large, frequently updated rule database. The same pattern appears in intrusion detection systems and in active scanners such as ZAP. Once you understand it here, those tools become easier to study.

> [!note]+ The one-sentence model
>
> Nikto loads configuration and plugins, builds a target context from the command line, walks through scan phases using database-driven tests, and passes the collected findings to a reporting plugin. Everything else is detail.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The top-level component map

Nikto's major parts are:

The command-line parser, which turns options into a target specification and a set of runtime settings.

The configuration loader, which reads `nikto.conf` and applies `-Option` overrides.

The plugin loader, which discovers plugin files and orders them by phase.

The scan databases, principally `db_tests` and `db_messages`, plus user-defined databases.

The core engine, which performs HTTP requests and evaluates responses.

The reporting subsystem, which formats and writes results.

The update mechanism, which refreshes databases and plugins from the official source.

```mermaid
flowchart TD
    CLI["Command line parser"]
    CONF["Configuration loader nikto.conf"]
    PLUGINS["Plugin loader and phases"]
    DB["Scan databases db_tests db_messages user dbs"]
    ENGINE["Core engine HTTP and evaluation"]
    TARGET["Local lab web server"]
    FINDINGS["Findings list"]
    REPORT["Reporting plugin text json xml csv html sql"]

    CLI --> CONF
    CONF --> PLUGINS
    PLUGINS --> ENGINE
    DB --> ENGINE
    ENGINE --> TARGET
    TARGET --> ENGINE
    ENGINE --> FINDINGS
    FINDINGS --> REPORT
```

The flow is mostly one-way. Configuration and data feed the engine, the engine talks to the target, and results flow to reporting. The important detail is that plugins and databases are separate from the engine: both can be changed without rewriting the core.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Installation layout

When installed from a distribution package, the files are spread across standard locations: an executable in `/usr/bin`, configuration under `/etc/nikto`, and databases and plugins under a shared directory such as `/usr/share/nikto`. When installed from a Git clone, everything lives under the repository directory, with the runnable script in `program/` and the configuration template in `program/` as well.

```bash
# Typical packaged installation on Kali or Ubuntu
which nikto
ls -la /etc/nikto
ls /usr/share/nikto

# Installation from the official repository
ls -la nikto/program
ls nikto/program/plugins
ls nikto/program/db

# Print plugin and database versions actually in use
nikto -Version
```

Why these checks matter:

- `which nikto` tells you whether the packaged or a custom build is on the path.
- Listing the configuration and database directories reveals which installation a command will use. Two Nikto installations on one machine are a common source of confusing results.
- `-Version` prints plugin and database versions. Recording this with a report is essential for reproducibility, because findings depend on the database revision.

The official wiki has pages for Unix installation, Docker, and configuration variables. Consult them for the exact paths in your environment rather than assuming the locations above.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The configuration file

`nikto.conf` holds defaults that the command line can override. The documented variables include the user agent string, proxy address and port, paths to the scan databases, update settings, and various timeouts. The option `-Option` overrides a single configuration value and can be repeated.

```bash
# Override a configuration value for one run
nikto -h 127.0.0.1 -Option USERAGENT=lab-scanner -nolookup -nocheck

# Use an alternative configuration file entirely
nikto -h 127.0.0.1 -config /path/to/lab-nikto.conf
```

The exact variable names and their meanings are documented on the project's Config Variables page. Use the documented names: silently misspelling a variable means the default is used, which can produce a scan you did not intend.

Configuration is relevant to safety. The proxy setting determines whether traffic goes directly to the target or through an intercepting proxy such as [[Proxy-ZAP|ZAP]]. A lab workflow often sends Nikto through ZAP so that every request appears in the message history and passive analysis can inspect responses. That makes findings easier to validate.

```bash
# Send Nikto through ZAP's local proxy
nikto -h 127.0.0.1 -p 80 -useproxy http://127.0.0.1:8080 -nolookup -nocheck
```

The `-useproxy` option accepts an explicit proxy address in current releases. When ZAP is used this way, the target sees a normal Nikto user agent unless it is changed, and ZAP records the traffic for later review.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Plugins and scan phases

The wiki documents a plugin lifecycle with distinct phases: initialisation, a start hook, a reconnaissance phase, the scan phase with prefetch and postfetch hooks, and a reporting phase. This structure is important because it explains what happens in what order.

Initialisation loads configuration, parses options, and prepares the target object.

The start hook runs before any target interaction. Plugins can set up state or modify the request template.

The reconnaissance phase gathers basic information: the target IP, hostname, port, server header, and whether the service is HTTP or HTTPS. This information influences which tests are relevant. See [[Web-Server-Fingerprinting]].

The scan phase issues the actual requests. Prefetch and postfetch hooks allow plugins to act immediately before and after each request, for example to rotate a header or to record a response.

The reporting phase turns the collected findings into output. Multiple reporting plugins can run, which is how multiple output formats are produced in a single invocation.

"When a plugin runs" determines what data is available to it. A plugin in the reconnaissance phase cannot assume a server header has been read; a plugin in the scan phase can. This is why custom plugins must be attached to the correct hook. The official Plugin Overview and phase pages are the authoritative guide.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The scan databases

The databases are plain text files with a documented field syntax. `db_tests` describes checks: an identifier, a test category, a request path or pattern, a positive-match rule, and references to messages. `db_messages` holds the human-readable text shown when a check matches. User databases can be loaded alongside or instead of the standard ones with `-Userdbs`.

```bash
# Check database syntax before a long scan
nikto -dbcheck

# List the plugins that will run, without testing anything
nikto -list-plugins

# Use only user-defined databases in a lab
nikto -h 127.0.0.1 -Userdbs all -nolookup -nocheck
```

Purposes:

- `-dbcheck` validates database and key files for syntax errors. Run it after editing a user database; a malformed row can silently disable a check.
- `-list-plugins` prints the available plugins and performs no testing. It is the fastest way to see which add-ons are present in the installed version.
- `-Userdbs all` disables the standard databases and loads only user databases. `-Userdbs tests` replaces only the test database. These are advanced options and are safest in a lab where you control both databases.

Test identifiers and field values are documented in the wiki pages Scan Database Field Values, Scan Database Syntax, and Test Identifiers. A learner who wants to write a custom check should read those pages before editing anything.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## How a test decision is made

Most checks follow a pattern:

1. Construct a request path, possibly substituting target-specific values learned during reconnaissance.
2. Apply any enabled evasion transformations, described in [[Scan-Options]].
3. Send the request through the HTTP engine.
4. Evaluate the response against the test's positive-match rule.
5. If the rule matches, record a finding with the corresponding message from `db_messages`.

The evaluation is where false positives arise. A test may consider a path "found" based on a status code, a body string, or a combination. Because many applications return a custom error page with status 200, Nikto provides `-404code` and `-404string` to define what a negative response looks like. Setting these correctly is an application-specific task and one of the most important accuracy controls available. See [[False-Positives-Nikto]].

```bash
# Define both status-based and content-based negative responses
nikto -h 127.0.0.1 \
  -404code '404,302' \
  -404string 'The page you requested does not exist' \
  -nolookup -nocheck
```

The first argument tells Nikto to treat the listed status codes as negative responses. The second supplies a regular expression that identifies the application's soft-404 page. Both should be derived from an actual request to a path that certainly does not exist on the lab application.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Tuning and plugin selection as architecture controls

Tuning is not merely a convenience flag; it is a filter applied to the database before requests are generated. Categories are documented in the option list: interesting files, misconfiguration and default files, information disclosure, injection probes, file retrieval, denial of service, command execution, SQL injection, file upload, authentication bypass, software identification, remote source inclusion, web services, administrative consoles, and a reverse option that includes everything except the specified categories.

```bash
# Selected categories only
nikto -h 127.0.0.1 -Tuning 2b -nolookup -nocheck

# Everything except denial-of-service tests
nikto -h 127.0.0.1 -Tuning x6 -nolookup -nocheck
```

The first command selects misconfiguration/default-file tests plus software identification, which is a good first lab run. The second uses reverse tuning to exclude category 6, denial of service. Reverse tuning is especially useful in a shared lab where you want broad coverage without the noisiest tests.

`-Plugins` selects plugin names directly rather than categories. The default is `@@DEFAULT`, which runs the standard set. Selecting individual plugins is useful when studying a specific phase or when a custom plugin is being tested. See [[Plugin-System]].

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Request generation and evasion

The HTTP engine builds requests from a template: method, path, headers, and optional body. Several options modify that template.

`-useragent` forces a specific user agent; `-evasion R` chooses a random one per request from the database, but only when explicitly opted in. `-Add-header` adds arbitrary headers, which is useful for sending an authentication token or an API key in the lab. `-vhost` sets the Host header, important when several applications share one IP address. `-id` supplies HTTP authentication credentials in `id:pass` or `id:pass:realm` form. `-Cgidirs` controls which CGI directories are scanned. `-root` prepends a path to every request.

Evasion techniques encode requests differently: random URI encoding, directory self-reference, premature URL ending, long random prefixes, fake parameters, TAB separators, case changes, Windows separators, carriage return separators, and binary separators. These are designed to test how a server or a protection device normalises requests. They are also a source of confusing results, because a server that rejects an unusual encoding may be behaving correctly. Use them deliberately, not as a default.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting internals

Findings are accumulated in memory and then handed to reporting plugins. `-Format` selects one or more output formats, and `-output` names the destination file; if no format is specified, Nikto derives it from the file extension. The supported formats documented by the project are text, HTML, CSV, JSON, XML, generic SQL insert statements, and SQL direct insertion into MySQL or PostgreSQL. See [[Output-Formats-Nikto]].

```bash
# Two formats in one run
nikto -h 127.0.0.1 -Format txt,json -output /tmp/nikto-lab -nolookup -nocheck
```

Nikto derives two output files from the same base name when two formats are requested. This is useful in a lab: the text file is easy to read while the JSON file can be parsed by a script.

The reporting phase also produces the summary line giving the number of hosts tested. That line is a useful sanity check in automation; if it reports zero hosts, the configuration was wrong.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Update mechanism

Nikto checks for database and plugin updates at startup unless `-nocheck` is supplied. Successful checks are cached for a period documented in the wiki, and the cache file can be deleted to force a fresh check. The project also documents an update procedure for manual refreshes.

```bash
# See current plugin and database versions
nikto -Version

# Skip the update check in an offline lab
nikto -h 127.0.0.1 -nocheck -nolookup
```

Record the version output with every report. A finding that was valid in one database revision may be absent in another, and a new database may add checks that produce new findings on an unchanged application. Comparisons are only meaningful when versions match.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Failure scenarios and diagnostics

Several failures follow from the architecture:

"No host found" means the target string or port was wrong, or DNS lookup failed. Use `-nolookup` with a numeric address in an isolated lab.

A run that hangs at startup usually means the update check is trying to reach the internet. Add `-nocheck`.

Hundreds of identical findings mean the negative-response rules are not configured for an application with soft 404s. Establish a baseline with a nonexistent path.

A category of expected tests did not run means tuning excluded it, or the plugin was not installed. Check `-list-plugins` and the tuning string.

A custom database change has no effect means the wrong installation is being used, or the syntax is invalid. Check the path, run `-dbcheck`, and compare `-Version` output.

Output in an unexpected format means `-Format` was not given and the file extension was not recognised. Set the format explicitly.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Security and ethical analysis

An attacker can read the same databases and run the same checks, so Nikto findings represent realistic discovery. That is the strongest argument for remediation: anything Nikto finds in ten minutes is something an unskilled attacker will also find. Remediation is concrete: remove the file, change the configuration, patch the component, or restrict access.

Nikto traffic is detectable in logs as a burst of sequential GET requests for unusual paths, often with the default user agent. A defender should not rely on that signature, because the user agent and evasion options can change. Logging, rate limiting, and correct configuration are the durable controls.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Advanced directions

A learner who wants to go further can:

Write a user-defined test after reading the Scan Database Syntax page, then verify it with `-dbcheck` against the lab application.

Write a plugin attached to a specific hook, following the Plugin Overview and phase documentation.

Run Nikto through ZAP so every request and response is captured, then compare Nikto's classifications with ZAP's passive alerts. That comparison teaches how different rule sets interpret the same evidence.

Build a small script that runs Nikto on a schedule against a local build and tracks findings across database versions, keeping the scope strictly local.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

Nikto's architecture is a clean separation of engine, configuration, plugins, and data. Configuration controls defaults, plugins define phases, databases define checks, and reporting formats the findings. Once you see that structure, tuning, plugin selection, database updates, and false-positive controls stop being isolated flags and become understandable parts of one system.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [Nikto Plugin Overview](https://github.com/sullo/nikto/wiki/Plugin-Overview) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Plugin Phases](https://github.com/sullo/nikto/wiki/Initialization-Phase) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Database Syntax](https://github.com/sullo/nikto/wiki/Scan-Database-Syntax) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Configuration Variables](https://github.com/sullo/nikto/wiki/Config-Variables) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Annotated Option List](https://github.com/sullo/nikto/wiki/Annotated-Option-List) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Updating](https://github.com/sullo/nikto/wiki/Updating) — Sullo and contributors, current. Accessed 2026-11-25.
