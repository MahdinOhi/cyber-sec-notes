---
title: Nikto Plugin System
aliases:
  - Nikto Plugins
  - Plugin-System
tags:
  - web-security
  - nikto
  - plugins
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nikto Plugin System

> [!info]+ Key idea
>
> Nikto's engine is deliberately small; its capabilities come from plugins attached to lifecycle phases and from database files that describe checks. Understanding the plugin system explains how to select or disable behaviour, how to extend the scanner with a local check, and why plugins and databases must be versioned together.

## Why a plugin system exists

A web server scanner must perform many unrelated jobs: parse command-line options, discover the target, send requests, evaluate responses, and format output. Some of these change frequently as web technologies evolve, while others are stable. Nikto separates them so that new checks can be added without rewriting the engine. The plugin system is the mechanism for that separation.

For a learner, this is more than an implementation detail. It explains why Nikto can be extended, why `-Plugins` and `-Tuning` behave differently, why some checks run before others, and why an update can change results without changing the installed executable. The same engine-plus-rules pattern appears in many other security tools.

> [!warning]+ Authorized use only
>
> Custom plugins and databases run with the privileges of the Nikto process and can send arbitrary requests. Write them yourself or obtain them from the official project repository, and only run them against local intentionally vulnerable applications on a private lab network.

## The plugin lifecycle

The official wiki documents the phases. Each plugin registers for one or more of them:

Initialisation loads configuration, parses options, validates the target, and prepares the runtime state.

The start hook runs before target interaction. A plugin can modify the request template or set values that later phases use.

The reconnaissance phase gathers information about the target: address, port, service type, headers, and error behaviour. See [[Web-Server-Fingerprinting]].

The scan phase issues the database-driven requests. Prefetch and postfetch hooks let plugins act immediately before and after each request, for example to rotate a header or capture a response.

The reporting phase turns findings into output in the chosen format. See [[Output-Formats-Nikto]].

```mermaid
flowchart TD
    INIT["Initialisation options and config"]
    START["Start hook"]
    RECON["Reconnaissance phase"]
    SCAN["Scan phase"]
    PREFETCH["Prefetch hook"]
    POSTFETCH["Postfetch hook"]
    REPORT["Reporting phase"]
    OUTPUT["Text json xml csv html or sql"]

    INIT --> START
    START --> RECON
    RECON --> SCAN
    SCAN --> PREFETCH
    PREFETCH --> POSTFETCH
    POSTFETCH --> SCAN
    SCAN --> REPORT
    REPORT --> OUTPUT
```

The loop between scan, prefetch, and postfetch is the heart of the system. Each candidate request passes through these hooks before and after it is sent. A plugin attached to the wrong hook will not see the data it expects.

## Discovering installed plugins

The safest way to see what a particular installation provides is the list option, which performs no testing:

```bash
# List available plugins without scanning anything
nikto -list-plugins

# Print plugin and database versions
nikto -Version

# Check that plugin and database files are syntactically valid
nikto -dbcheck
```

Purpose of each:

- `-list-plugins` prints the plugin names available in this installation. Use it before naming a plugin in `-Plugins`.
- `-Version` records the plugin and database revisions, which belong in a report for reproducibility.
- `-dbcheck` validates databases and key files after an edit; a malformed row can silently disable a check.

The official Plugin List page documents the standard plugin set. Names can change between releases, so do not copy an old plugin name without checking.

## Selecting plugins

By default Nikto runs the plugin set named `@@DEFAULT`. The `-Plugins` option selects a different set:

```bash
# Run the default plugin set
nikto -h 127.0.0.1 -Plugins '@@DEFAULT' -nolookup -nocheck -nointeractive

# Select specific plugins by name
nikto -h 127.0.0.1 -Plugins 'core,headers' -nolookup -nocheck -nointeractive
```

The example plugin names are illustrative; verify real names with `-list-plugins` on the installed version. Selecting plugins directly is useful when studying a single phase, when testing a newly written plugin, or when reducing load on a fragile lab application.

Tuning and plugin selection are different controls. Tuning filters test categories in the database before requests are generated. Plugin selection chooses which code modules run at all. A tuning category cannot run if its plugin is not loaded, and a plugin that is loaded can have all of its tests excluded by tuning.

```bash
# Restrict by category rather than by plugin
nikto -h 127.0.0.1 -Tuning 2b -nolookup -nocheck -nointeractive
```

Category 2 covers misconfiguration and default files, and category b covers software identification. See [[Scan-Options]] for the full list.

## Databases as data-driven plugins

Most checks are not written in Perl; they are rows in database files. The principal files are `db_tests`, which describes checks, and `db_messages`, which holds the text shown when a check matches. User databases can be loaded as well. `-Userdbs all` disables standard databases and loads only user ones, while `-Userdbs tests` replaces only the test database.

```bash
# Use only local user-defined tests
nikto -h 127.0.0.1 -Userdbs tests -nolookup -nocheck -nointeractive
```

This is powerful and dangerous in equal measure. It lets you test a single custom check in isolation, which is excellent for learning, but it also means a mistake in the user database produces a scan with almost no coverage. Verify with `-dbcheck` and record the database mode in the report.

The wiki documents the Scan Database Field Values, Scan Database Syntax, and Test Identifiers pages. Read those before editing a database. A test identifier is the stable reference used in reports and filters; changing one breaks traceability.

## Writing a custom test in the lab

A sensible learning exercise is to add a check for a file that your own lab application exposes:

1. Create a file under the web root of the local application with a distinctive name.
2. Read the Scan Database Syntax documentation and copy the structure of a similar existing test.
3. Add a row with a unique test identifier, a path matching your file, and a positive-match rule.
4. Run `-dbcheck` to validate the syntax.
5. Run Nikto with `-Userdbs tests` against the local target and confirm the check fires.
6. Remove the file and confirm the check no longer fires.
7. Record the test identifier and the database revision in a short note.

This exercise teaches the relationship between a database row, an HTTP request, and a reported finding more effectively than reading documentation alone.

## Writing a plugin

A plugin is a Perl module that registers hooks and implements one or more phases. The wiki's Plugin Overview, Initialisation Phase, Start Hook, Reconnaissance Phase, Scan Phase, Prefetch Hook, Postfetch Hook, Reporting Phase, Data Structures, Standard Methods, and Global Variables pages together form the guide. A beginner should read the overview and data structures pages before writing code.

Key principles:

Attach to the correct hook. A check that needs the server header must run after reconnaissance.

Use the provided data structures rather than parsing raw text, so the plugin benefits from the engine's normalisation.

Respect scope and tuning conventions so the plugin behaves like the built-in checks.

Keep the plugin's output structured so reporting plugins can format it.

Test against a local application only, with a snapshot ready.

## Standard methods and data structures

The engine exposes helper functions for sending requests, reading configuration, and adding findings. Using them is important: a plugin that opens its own sockets bypasses proxy settings, timeouts, and other controls. The wiki's Standard Methods and Data Structures pages document these interfaces.

A finding added by a plugin should include a test identifier, a message identifier, the URL, and any evidence. This is what allows the reporting phase to produce a consistent result and what allows a reader to trace a finding back to its rule.

## Hooks for request manipulation

The prefetch hook is the right place to modify a request just before it is sent: adding an authentication header, changing a user agent for one check, or inserting a nonce. The postfetch hook is the right place to examine a response before the engine evaluates it: recording a value for a later request or normalising a response body.

These hooks are also where the `-Add-header`, `-useragent`, and `-vhost` options ultimately take effect. Understanding that helps when a header is not being sent as expected: check whether the plugin that applies it was loaded and whether the phase ran.

## Reporting plugins

The reporting phase converts findings into output. Multiple formats can be produced in one run by supplying a comma-separated list to `-Format`. The reporting plugin does not decide whether a finding is valid; it only formats what earlier phases recorded. This separation explains why changing output format cannot change findings, and why a report generated from a session with no findings is empty.

## Failure scenarios

A custom plugin is listed but does not run means it may not be included in the selected plugin set. Check `-Plugins`.

A custom test produces no finding means the syntax is wrong, the positive-match rule does not fit the response, tuning excluded the category, or the wrong database mode is active. Check `-dbcheck`, the tuning string, and `-Userdbs`.

A plugin sees no server header means it is attached before the reconnaissance phase. Move it to a later hook.

Findings change after an update means plugin or database versions changed. Compare `-Version` output.

A custom check floods the report means its test identifier or message is reused. Give each check a unique identifier.

## Security considerations

A plugin can perform arbitrary network requests and read local files, so it is code that must be trusted. A malicious plugin could exfiltrate captured session tokens or send requests outside the intended scope. In a lab, write plugins yourself; in professional work, review third-party plugins and pin their versions.

Scope discipline applies to plugins just as to built-in checks. A plugin that ignores context or proxy settings can send traffic to unintended destinations. Test new plugins only against the local target and verify their requests in [[Proxy-ZAP|ZAP's proxy]] before trusting them.

## Comparison with other extension systems

ZAP uses add-ons and scripts with a similar separation of core and extensions. Burp Suite uses extensions written against its API. Nikto's plugin system is simpler and more data-driven: much of its behaviour is configuration rather than code. That makes it easy to extend a check by editing a database row, which is a good introduction to rule-based scanning.

## Summary

Nikto's plugin system separates lifecycle phases from the engine and pushes most checks into databases. Use `-list-plugins` to see what is installed, `-Plugins` to select code modules, `-Tuning` to filter database categories, and `-Version` to record revisions. Custom tests are data; custom plugins are code. Both must be scoped to the lab and verified carefully.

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

- [Nikto Plugin Overview](https://github.com/sullo/nikto/wiki/Plugin-Overview) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Phase](https://github.com/sullo/nikto/wiki/Scan-Phase) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Prefetch Hook](https://github.com/sullo/nikto/wiki/Prefetch-Hook) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Data Structures](https://github.com/sullo/nikto/wiki/Data-Structures) — Sullo and contributors, current. Accessed 2026-11-25.
- [Nikto Scan Database Syntax](https://github.com/sullo/nikto/wiki/Scan-Database-Syntax) — Sullo and contributors, current. Accessed 2026-11-25.
