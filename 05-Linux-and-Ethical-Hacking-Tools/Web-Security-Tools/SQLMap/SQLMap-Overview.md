---
title: SQLMap Overview
aliases:
  - SQLMap
  - sqlmap overview
tags:
  - web-security
  - sqlmap
  - tool
  - overview
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Overview

> [!info]+ Key idea
>
> SQLMap is an open-source tool that automates the detection and exploitation of SQL injection. It tests parameters with many payloads, chooses a technique that works, and can enumerate database structure and data. It is a specialist tool for a local deliberately vulnerable application, not a general web scanner.

## What SQLMap does

SQLMap takes a target request, identifies injectable parameters, and applies a family of techniques to extract information from the back-end database. It can determine the database type and version, list databases, tables, and columns, retrieve rows, and in some configurations read files or execute operating system commands. Its value is breadth and repeatability: it encodes hundreds of DBMS-specific payloads that would be tedious to write by hand.

The tool does not replace understanding. It produces evidence whose meaning depends on the concepts in [[SQL-Injection-Fundamentals]]: parse trees, tautologies, column counts, blind inference, and timing. A tester who understands those concepts can judge whether an SQLMap result is real; one who does not will copy a report they cannot defend.

> [!warning]+ Authorized use only
>
> Every SQLMap example in this textbook targets a local intentionally vulnerable application on `127.0.0.1` or a private lab network such as `192.168.56.0/24`. Never point SQLMap at a public website or a third-party system. Use only dummy credentials and test data. Take a snapshot before any run that can change data, and restore it afterwards.

## History, maintainers, and project status

SQLMap was created by Miroslav Stampar and is developed by an international team of contributors. The official site is `https://sqlmap.org/`, the source is hosted at `https://github.com/sqlmapproject/sqlmap`, and the usage documentation lives in the project wiki. The wiki's usage page was revised in 2026 and documents a large option set, including recent additions such as OpenAPI target derivation and a guarded `--eval` option.

This textbook assumes a current SQLMap release in the 1.x line. Option names are stable, but new options appear and defaults occasionally change. Always check `python sqlmap.py --version` and `--help` before following a procedure that depends on a specific option.

## Installation and dependencies

SQLMap is written in Python and is commonly preinstalled on Kali Linux.

```bash
# Check for an existing installation
which sqlmap
sqlmap --version

# Install on Debian or Ubuntu
sudo apt update
sudo apt install -y sqlmap

# Or use the official repository for the newest release
git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git
cd sqlmap
python3 sqlmap.py --version
```

Points to note:

- The packaged version may lag behind the repository; record which one is used.
- Python 3 is required. The tool has few mandatory dependencies, though optional features may need extra packages.
- Cloning from the official repository avoids modified copies that could contain unexpected code.
- In Docker, the container's loopback is not the host's; use a shared network when targeting a local application.

## The basic command

The simplest useful target is a URL with a parameter on a local vulnerable application:

```bash
# Basic detection against a deliberately vulnerable local app
python3 sqlmap.py -u 'http://127.0.0.1/vulnerabilities/sqli/?id=1' --batch
```

Explanation:

- `-u` supplies the target URL. The URL must contain at least one parameter for SQLMap to test.
- `--batch` accepts default answers to interactive questions, which is useful in scripted lab runs but should be used with care because SQLMap may then choose to continue with deeper actions.
- The output reports which parameters were tested, which techniques were tried, and whether a parameter was found injectable.

No specific output is reproduced here because results depend entirely on the target. In a lab, run the command and read the actual output.

A second common form uses a saved HTTP request, which preserves cookies and headers:

```bash
python3 sqlmap.py -r /tmp/lab-request.txt --batch
```

See [[Request-Files]] for how to obtain such a file from a proxy.

## Target options

SQLMap accepts targets from several sources:

`-u` for a single URL.

`-d` for a direct database connection string, used in a lab when you have credentials to the local DBMS.

`-l` to parse targets from a Burp or WebScarab proxy log.

`-m` to read a bulk list of targets from a file.

`-r` to load a raw HTTP request from a file.

`-g` to process Google dork results, which must never be used to target systems without authorisation.

`-c` to load options from a configuration INI file.

`--openapi` to derive targets from an OpenAPI or Swagger definition, with `--openapi-base` for host-less specifications and `--openapi-tags` to restrict by tag.

For this textbook only `-u`, `-r`, `-m`, `-d` in a local lab, and definition imports of local specifications are appropriate.

## Request options

SQLMap can send cookies, headers, POST data, and authentication:

`--data` sends POST parameters and tests them.

`--cookie` supplies a cookie header; cookies are tested when `--level` is 2 or higher.

`--user-agent` and `--random-agent` set the client identity; the user agent is tested at level 3 or higher.

`--referer` and `--host` set those headers; Host is tested at level 5.

`--headers` adds arbitrary headers.

`--auth-type` and `--auth-cred` handle HTTP Basic, Digest, Bearer, and NTLM authentication.

`--proxy` routes traffic through a local proxy such as ZAP.

`--delay`, `--timeout`, and `--retries` control pacing and reliability.

See [[Cookies-and-Headers]] and [[Authentication-Handling]].

## Detection and technique options

`--level` (1–5) increases the number and type of tests, including more headers and cookies.

`--risk` (1–3) increases potentially disruptive payloads; level and risk are explained in [[Risk-and-Level]].

`--technique` selects techniques with letters B (boolean), E (error), U (UNION), S (stacked), T (time), and Q (query extension, often described as inline). The default combines several.

`--time-sec` sets the delay used by time-based tests, defaulting to five seconds.

`--union-cols` and `--union-char` tune UNION column discovery.

`--dbms` forces a database type, which skips fingerprinting but is wrong if guessed incorrectly.

`--tamper` applies scripts that transform payloads, covered in [[Tamper-Scripts]].

`--string`, `--not-string`, `--regexp`, `--code`, and `--titles` let the tester define how a true response is recognised, which is essential for custom applications. See [[Detection-Techniques]].

## Enumeration options

Once injection is found, SQLMap can enumerate:

`-b` retrieves the DBMS banner.

`--current-user`, `--current-db`, `--hostname`, and `--is-dba` identify the context.

`--dbs`, `--tables`, `--columns`, and `--schema` map structure.

`--dump` retrieves rows, with `-D`, `-T`, and `-C` selecting a target.

`--dump-all` retrieves everything and is rarely appropriate even in a lab because of volume.

`--sql-query` executes a SQL statement and `--sql-shell` opens an interactive prompt.

`--passwords` retrieves password hashes, which in a lab should be dummy values only.

Advanced file and operating system options exist but require specific privileges and configurations; use them only on a lab VM you own.

## Architecture in one paragraph

SQLMap flows from a request object through a target parser, a heuristic detection stage, a technique dispatcher, a DBMS-specific payload generator, a response comparator, and an enumeration engine. A session file stores what has been learned so a run can resume. The same components are visible in the command-line options. See [[SQLMap-Architecture]].

```mermaid
flowchart TD
    REQUEST["URL or saved request"]
    TARGET["Target and parameter parser"]
    HEURISTIC["Heuristic detection"]
    DISPATCH["Technique dispatcher B E U S T Q"]
    PAYLOAD["DBMS specific payload generator"]
    RESPONSE["Response comparison and inference"]
    ENUM["Enumeration engine"]
    SESSION["Session file"]
    OUTPUT["Console and output directory"]

    REQUEST --> TARGET
    TARGET --> HEURISTIC
    HEURISTIC --> DISPATCH
    DISPATCH --> PAYLOAD
    PAYLOAD --> RESPONSE
    RESPONSE --> ENUM
    ENUM --> SESSION
    ENUM --> OUTPUT
```

## Typical lab workflow

1. Start the local vulnerable application and snapshot the VM.
2. Browse the target page through [[Proxy-ZAP|ZAP]] with a dummy login.
3. Export the exact request to a file, including cookies.
4. Run SQLMap with `-r` and a bounded level and risk to detect injection.
5. Confirm the technique SQLMap reports by replaying one payload through the proxy.
6. Enumerate only what the exercise requires, for example the current database and one table.
7. Record the corresponding vulnerable code and the corrected code.
8. Apply the fix, rerun the identical command, and verify that injection is no longer detected.
9. Restore the snapshot and delete test data and output.

This workflow makes SQLMap a verification tool for remediation, not just an attack demonstration.

## Output and files

SQLMap writes results to the console and to a per-target output directory containing session data, logs, and any dumped data. `-v` controls verbosity from 0 to 6: level 3 shows payloads, level 4 shows requests, and level 5 and 6 show response headers and bodies. `-t` logs all HTTP traffic to a file, which is useful for a lab report. `--output-dir` selects the location, and `--results-file` records results in multiple-target mode. See [[Output-Analysis-SQLMap]].

## Limitations and false results

SQLMap detects by observing differences. Dynamic pages, changing tokens, custom error pages, rate limiting, and caching can produce false positives. Conversely, unusual encodings, custom WAFs, misconfigured authentication, and techniques not enabled can produce false negatives. A finding must be confirmed by replaying the exact payload and understanding why the response differs. See [[Detection-Limitations]] and [[False-Positives-Nikto]] for the general principle.

## Defensive considerations

SQLMap traffic is recognisable: repeated requests with SQL keywords, comment markers, delay functions, and characteristic user agents. Logs and intrusion detection can flag it, but blocking the tool is not a fix. The fix is parameterised queries, least-privilege database accounts, and suppression of detailed database errors. See [[Remediation-SQLMap]].

## Summary

SQLMap automates SQL injection detection and enumeration against a chosen target. Install it from a trusted source, target only local vulnerable applications, understand the technique options, verify findings by replaying real requests, and use the same command after remediation to prove the fix. The tool is fast; judgement is still human.

## Installing and checking the installation in practice

A learner should be able to answer three questions before a scan: which executable runs, which version it is, and which data files it uses. The following commands answer them on a Kali or Ubuntu lab machine.

```bash
# Which sqlmap will the shell run
command -v sqlmap

# Version from the packaged executable
sqlmap --version

# Version from an official repository clone
python3 sqlmap.py --version

# Show the bundled data directories
ls -la /usr/share/sqlmap/data 2>/dev/null || true
```

The packaged executable and a cloned repository are different installations with different payload files. If both exist, a tutorial command using `sqlmap` and another using `python3 sqlmap.py` may produce different results. Record which one was used. The `--dependencies` option reports missing optional packages, which is useful when an advanced feature silently fails.

In a container, the usual pattern is to clone the official repository in a Dockerfile and run `python3 sqlmap.py` from its directory. Never pull an untrusted image, because SQLMap executes payload templates and tamper scripts from its data directory.

## Reconstructing a typical lab session in full

The following sequence shows how the options introduced above fit together. It uses a local deliberately vulnerable application and a request captured through a proxy. It is a model to adapt, not a set of commands to run against anything else.

```bash
# 1. Capture a request to the vulnerable page with the lab browser and save it.

# 2. Confirm the request file is well formed before scanning
head -n 12 /tmp/lab-request.txt

# 3. First detection pass with visible payloads and a traffic record
python3 sqlmap.py -r /tmp/lab-request.txt \
  -v 3 \
  -t /tmp/sqlmap-traffic.log \
  --level=1 --risk=1 \
  --technique=BEU \
  --batch

# 4. Enumerate only the current database and one table
python3 sqlmap.py -r /tmp/lab-request.txt \
  --current-db \
  --flush-session \
  --batch

# 5. Re-verify after the application is fixed
python3 sqlmap.py -r /tmp/lab-request.txt \
  --flush-session \
  --level=1 --risk=1 \
  --technique=BEU \
  --batch
```

Step two is often skipped and is the cause of many confusing results: a request file with a missing blank line or a stale `Content-Length` header is parsed incorrectly. Step three deliberately limits techniques to those that work on a page showing results, which makes the exercise fast and the evidence clear. Step four asks for one value rather than dumping everything. Step five uses the same options as step three with a fresh session so the comparison is valid.

## Choosing a deliberately vulnerable local application

Several well-known local applications provide safe targets. DVWA offers adjustable difficulty levels and classic SQL injection pages. OWASP Juice Shop is a modern JavaScript application with API-based challenges. The SQLMap project itself has historically distributed test environments for different DBMS families, documented in its repository. A simple custom Flask or PHP page with the vulnerable code shown in [[SQL-Injection-Fundamentals]] is also excellent because you control both the code and the data.

The choice affects which techniques work. A page that renders query rows supports UNION. A page that hides rows but changes text supports boolean. A page that always returns the same content requires time-based. Using several targets in one lab teaches this directly.

## What a lab report should contain

A SQLMap exercise is not complete with a tool transcript. A useful report has:

The target address and a statement that it was a local intentionally vulnerable application.

The version of SQLMap and the database engine, verified locally.

The exact request used, with cookies redacted.

The command line, including level, risk, technique, tamper scripts, and session options.

The payload that succeeded and the response difference it produced.

A manual replay of that payload through a proxy.

The corresponding vulnerable code and the corrected code.

The before-and-after verification command and its outcome.

Limitations: endpoints not tested, techniques not used, and privileges held by the database account.

This structure is more valuable than a list of enumerated rows, which is only test data.

## Performance expectations

A UNION or error-based test on a local application usually completes quickly because each request returns data directly. Boolean-based extraction takes tens to hundreds of requests per value depending on the character set. Time-based extraction is slower again because each true step costs the configured delay. A learner should set a small extraction target, such as the database name, before attempting to dump a table. `--start`, `--stop`, `--first`, and `--last` narrow the work.

If a run appears to hang, check whether it is performing a blind extraction of a long value. Verbosity 3 shows progress one character at a time. There is no shame in stopping it and choosing a smaller target for the exercise.

## Ethical framing to keep visible

SQLMap is a powerful tool and the same commands that work locally would be harmful against a public system. Keep the lab discipline explicit: a dedicated virtual machine, a private network address, dummy credentials, a snapshot before each run, and cleanup afterwards. Never satisfy curiosity by pointing a working command at a real host. The skill being developed is authorised testing, not access.

## Summary of the tool's role

SQLMap is a specialist automation layer over the injection concepts in this series. It covers detection across several families, DBMS fingerprinting, enumeration, and verification. It does not replace parameterised queries, manual validation, or an understanding of why a payload worked. Use it on a local vulnerable application, read the payloads, verify the evidence, and fix the code.

## References

- [SQLMap Official Website](https://sqlmap.org/) — SQLMap developers, current. Accessed 2026-11-25.
- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) — SQLMap developers, revised 2026. Accessed 2026-11-25.
- [SQLMap Source Repository](https://github.com/sqlmapproject/sqlmap) — SQLMap developers, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
