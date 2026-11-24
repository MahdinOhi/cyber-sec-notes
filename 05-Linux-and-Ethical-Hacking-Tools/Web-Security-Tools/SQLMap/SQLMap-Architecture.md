---
title: SQLMap Architecture
aliases:
  - SQLMap Internal Architecture
  - SQLMap-Architecture
tags:
  - web-security
  - sqlmap
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Architecture

> [!info]+ Key idea
>
> SQLMap is a pipeline: a request is parsed into targets and parameters, heuristics decide where to look, a technique dispatcher applies DBMS-specific payloads, a comparator interprets responses, and an enumeration engine turns proven injection into database information. A session file preserves learnings between runs.

## Why study the architecture

SQLMap has a large option surface. Memorising flags without understanding the pipeline leads to random configuration and results the tester cannot defend. Knowing the components explains why a target must contain parameters, why fingerprinting matters, why `--level` changes which headers are tested, why a session file can resume a run, and why a false positive arises at the comparison stage.

The architecture also mirrors the concepts in [[SQL-Injection-Fundamentals]]. Each technique corresponds to a different way of making the database's behaviour observable. The engine's job is to generate the right question and interpret the answer.

> [!warning]+ Authorized use only
>
> This description is for using SQLMap against local intentionally vulnerable applications only. Do not apply any component of the pipeline to a public or third-party system.

## Component map

The major subsystems are:

The target parser, which turns a URL, request file, bulk list, log, or OpenAPI document into concrete requests with parameter objects.

The heuristic detector, which probes parameters for injectability with low-cost tests before committing to deeper techniques.

The DBMS fingerprinting module, which identifies the database type and version from errors and behaviour.

The technique dispatcher, which selects boolean, error, UNION, stacked, time, and inline tests according to `--technique`.

The payload generator, which holds DBMS-specific payload templates and substitutes values.

The comparator, which decides whether a response indicates a true condition, based on status, length, content, timing, or configured strings.

The enumeration engine, which maps databases, tables, columns, and rows once injection is confirmed.

The session store, which records what has been learned in a local SQLite file.

The output and reporting layer, which writes console messages, logs, dumped data, and result files.

```mermaid
flowchart TD
    INPUT["Target URL request file log or API spec"]
    PARSE["Target and parameter parser"]
    HEUR["Heuristic detection"]
    FP["DBMS fingerprinting"]
    DISP["Technique dispatcher"]
    GEN["DBMS specific payload generator"]
    SEND["HTTP requester"]
    CMP["Response comparator"]
    ENUM["Enumeration engine"]
    SES["Session store"]
    OUT["Console logs dumps results"]

    INPUT --> PARSE
    PARSE --> HEUR
    HEUR --> FP
    FP --> DISP
    DISP --> GEN
    GEN --> SEND
    SEND --> CMP
    CMP --> ENUM
    ENUM --> SES
    ENUM --> OUT
    CMP --> DISP
```

The loop from comparator back to dispatcher is important: inference is iterative. Each answer influences the next payload, especially in blind techniques where data is recovered one bit or one character at a time.

## Target and parameter parsing

A target is not just a URL. SQLMap builds a request object containing method, path, headers, cookies, and parameters. Each parameter has a name, a value, and a place: query string, POST body, cookie, header, path, or JSON field. The place determines which payload syntax is appropriate and which `--level` threshold applies.

`-u` creates a request from a URL. `-r` reads a raw HTTP request from a file, which preserves cookies and headers exactly as a proxy captured them. `--data` adds POST parameters. `--cookie` adds cookie parameters. `-l` extracts requests from a proxy log. `--openapi` derives operations from a specification. `-m` reads a bulk list.

The parser also handles parameter delimiters. `--param-del` sets the separator when an application uses something other than `&`, and `--cookie-del` does the same for cookies. `--param-filter` selects parameters by place, and `--skip` excludes named parameters.

A common failure is targeting a URL with no parameters. SQLMap reports that it could not find any testable parameter. In that case the tester must find a parameter-bearing endpoint through browsing or crawling first.

## Heuristic detection

Before sending heavy payloads, SQLMap tries to determine whether a parameter is likely to be dynamic and worth testing. It may compare responses to slightly modified values, observe error behaviour, or check whether escaping is applied. `--skip-heuristics` disables this and tests everything; `--smart` performs thorough tests only when heuristics are positive.

Heuristics reduce time and noise but can create false negatives. A parameter that behaves identically for harmless variations can still be injectable with a carefully crafted payload. In a lab exercise, try both the default and `--skip-heuristics` on the same local page and compare results.

## DBMS fingerprinting

Payloads differ between database systems: comment syntax, string functions, delay functions, and system tables are not portable. SQLMap therefore identifies the DBMS before generating most payloads. `-f` or `--fingerprint` performs an extensive version fingerprint; `--dbms` forces a value, skipping the process.

Fingerprinting uses observable behaviour: error text, function availability, and version-specific constructs. If the application suppresses errors and behaves identically across tests, fingerprinting may fail. Forcing `--dbms` can then help, but a wrong guess causes payloads to fail silently, producing a false negative. Verify the database type from the local lab machine rather than guessing. See [[DBMS-Fingerprinting]].

## The technique dispatcher

The `--technique` option selects which families run. The documented letters are B for boolean-based blind, E for error-based, U for UNION query, S for stacked queries, T for time-based blind, and Q for inline queries. The default string combines several.

Each family has a different cost and evidence profile. UNION and error-based techniques can extract data quickly when they work, but they require specific response behaviour. Boolean and time-based techniques work more broadly but need many requests. Stacked queries require driver support. The dispatcher applies the selected families in an order that favours cheap, strong evidence first.

Specialised options tune individual families: `--union-cols`, `--union-char`, `--union-from`, and `--union-values` for UNION; `--time-sec`, `--disable-stats`, and `--timeless` for time-based; `--dns-domain` for out-of-band DNS; `--second-url` and `--second-req` for second-order responses. The usage wiki is authoritative for exact behaviour in the installed release.

## Payload generation

The payload library contains DBMS-specific templates. A template is assembled from a prefix, a core expression, and a suffix, which is why `--prefix` and `--suffix` exist: an application may require a particular closing syntax before the injected expression is valid. `--no-cast` and `--no-escape` change how values are converted. `--tamper` applies scripts that transform the final payload, for example to encode characters or evade a filter. See [[Tamper-Scripts]].

Invalid values can be generated in different ways: `--invalid-bignum` uses large numbers, `--invalid-logical` uses logical operations, and `--invalid-string` uses random strings. These help baseline comparisons by producing a value that is clearly different from the original.

`--hex` converts retrieved strings to hexadecimal during extraction, which reduces problems with encodings and special characters. `--encoding` sets the character encoding for data retrieval.

## The comparator and inference

The comparator is where false positives are born. It decides whether a response represents a true condition. Inputs include:

Status code, controlled by `--code`.

Response length, controlled by `--lengths`.

Presence of a configured string, controlled by `--string` and `--not-string`.

A regular expression, controlled by `--regexp`.

Page title only, controlled by `--titles`.

Text content only, controlled by `--text-only`.

Elapsed time, used by time-based techniques.

Out-of-band callbacks, used by DNS and interactsh based techniques.

The comparator compares against a baseline response captured earlier. If a dynamic page changes for unrelated reasons, the comparator may infer a true condition that is not real. If the application masks differences, it may infer false when the condition was true. This is why manual confirmation and explicit true/false markers matter. See [[Detection-Limitations]].

## Enumeration engine

Once injection is proven, the enumeration engine uses the selected technique as a data channel. It asks a sequence of questions: how many databases exist, what are their names, how many tables, and so on. Blind techniques make this slow because each character costs several requests. `--hex`, `--charset`, `--start`, `--stop`, `--first`, and `--last` tune the extraction range.

`-a` retrieves everything, `--dump` retrieves a chosen table, and `--dump-all` retrieves all tables. `--where`, `--start`, and `--stop` limit dumps. `--count` retrieves row counts. `--search` looks for names across the database. `--statements` retrieves statements being run on the DBMS, which is an advanced diagnostic feature.

## Session store

SQLMap stores learned information in a local session directory, by default under the user's home directory. `-s` selects a session file, `--flush-session` discards stored results, and `--fresh-queries` re-runs queries that would normally be answered from the session. `--offline` works only from stored data without contacting the target.

The session is what allows a long blind extraction to resume after interruption. It is also a source of stale results: a scan after remediation may report old findings from the session unless `--flush-session` is used. This is a frequent cause of confusing verification results.

## Request layer and optimisation

`-o` enables a bundle of optimisations, `--threads` sets concurrency, `--delay` paces requests, `--timeout` and `--retries` handle failures, and `--keep-alive` behaviour is on by default in current releases with `--no-keep-alive` to opt out. `--randomize` changes selected parameter values per request. `--safe-url` and `--safe-freq` visit a harmless URL periodically to keep a session alive.

`--proxy`, `--tor`, and related options route traffic, but only `--proxy` to a local lab proxy is appropriate in this textbook. `--ignore-proxy` is useful when a system-wide proxy would interfere with a local lab target.

## Failure scenarios by component

No parameters found means the parser received a target without testable inputs.

Fingerprinting fails means the application hides errors; forcing a verified `--dbms` may help.

All techniques fail on a known vulnerable page means the wrong technique letters were selected, the comparator markers are wrong, or authentication was lost.

Enumeration is extremely slow means a blind technique is in use; consider a stronger technique on the local lab or narrow the extraction range.

Old findings reappear after remediation means the session was reused; use `--flush-session`.

Requests never reach the target means a system proxy is intercepting them; use `--ignore-proxy` for the local lab.

## Security and defensive notes

Every stage produces detectable traffic: unusual parameter values, SQL syntax, delay calls, and a characteristic user agent. A defender can detect SQLMap, but should not rely on that. Parameterised queries remove the vulnerability regardless of whether the scanner is recognised. Least-privilege database accounts limit impact if a flaw exists.

## Summary

SQLMap's pipeline explains its options. Parsing defines parameters, heuristics choose where to test, fingerprinting selects payload dialects, the dispatcher applies techniques, the comparator interprets responses, and enumeration extracts data, all recorded in a session file. False positives originate at the comparator, and false negatives usually originate at parsing, heuristics, fingerprinting, or authentication.

## A worked trace through the pipeline

To make the component map concrete, follow one local lab request through the whole system. Assume a saved request contains `GET /item?id=1` with a lab cookie.

The target parser reads the request and creates a parameter object for `id` in the GET place, plus a parameter object for the cookie. Because the level is 1, only the GET parameter is active in the first pass.

The heuristic detector sends slightly modified values and observes that the page changes when the ID changes, marking the parameter as dynamic. It then submits probe values containing quote characters and logical operators. If the page returns an error or a changed body, the parameter is a candidate.

Fingerprinting examines any error text and function behaviour to infer the DBMS. Suppose it concludes SQLite. The technique dispatcher then selects payload templates for SQLite from the families allowed by `--technique`.

The payload generator builds an expression that closes the original numeric context and appends a UNION SELECT, using the prefix and suffix settings if needed. The requester sends it with the cookie attached.

The comparator sees that the response contains values from the injected row and marks the injection as confirmed with the UNION technique.

The enumeration engine now uses the same channel to ask for the database name, table names, and column names, recording each answer.

The session store saves these facts so a later run can resume without repeating them. The output layer prints the result and writes logs and dumps.

Every stage has a matching option and a matching failure mode. This is why the architecture is a practical troubleshooting tool rather than an academic diagram.

## Understanding the comparator as a state machine

The comparator can be thought of as a three-state machine: baseline, probe, and decision. In the baseline state it records the original response. In the probe state it collects a response to a modified request. In the decision state it applies the configured rule: did the status match, did the length change, did the configured string appear, did the title change, or did the elapsed time cross a threshold?

When `--string` and `--not-string` are supplied, the decision is deterministic for pages containing those strings. Without them, the comparator relies on a similarity heuristic across status, length, and content. That heuristic is where dynamic pages cause trouble.

A useful lab exercise is to run the same injection twice: once with explicit markers and once without, against a page containing a rotating token. The unmarked run often produces unstable results. The marked run is stable. This demonstrates why the comparator's inputs matter more than its internal algorithm.

## Where the session file sits in the data flow

The session store is not merely a save file; it participates in decisions. Before running a query, SQLMap checks whether the answer is already known. If it is, the engine reuses it. This makes long blind extractions resumable and makes repeated scans fast.

It also creates a verification hazard. After remediation, a run with the old session can report the old database name without sending a single relevant request. `--flush-session` discards everything; `--fresh-queries` keeps general state but re-runs data queries. For a before-and-after comparison, use `--flush-session` so the two runs are independent.

`--offline` is the extreme case: it performs no network requests and answers only from the session. It is useful for examining what was learned without touching the target, which is a good lab habit when preparing a report.

## The requester layer and transport behaviour

The requester applies connection settings: timeout, retries, delay, keep-alive, concurrency, and proxying. It also handles authentication headers, cookies, and the safe URL mechanism that keeps a session alive.

Transport settings affect inference. A long delay between requests changes nothing about correctness but extends runtime. A high thread count can overload a small lab application, changing response times and corrupting time-based inference. A system proxy can redirect local requests away from the target entirely, which is why `--ignore-proxy` matters in a lab.

`--randomize` changes selected parameter values on each request, which can defeat a cache that would otherwise serve identical responses. `--safe-url` and `--safe-freq` interleave harmless visits, which prevents session invalidation.

## Payload assembly in more detail

A payload is built from a prefix, a core, and a suffix. The prefix closes the existing syntactic context: a quote, a parenthesis, or a comment. The core is the DBMS-specific expression that creates the signal. The suffix restores valid syntax so the database can parse the statement.

If the prefix is wrong, the database sees a syntax error and the comparator may find no difference. This is one of the most common false negatives on applications that wrap parameters in functions or parentheses. Reading the generated payload at verbosity 3 and reconstructing the final query by hand is the reliable fix.

The tamper layer sits between assembly and sending. It applies transformations that survive application-side processing. Chaining tamper scripts means transformations compose, which can produce unexpected syntax. Apply one script at a time and verify the final payload.

## Enumeration as repeated use of one channel

Once a technique works, enumeration does not require new exploits. It asks a sequence of questions using the same channel. For a blind technique, each question is a binary search step; for UNION, each question is a new appended SELECT. This explains the cost difference between families and why narrowing the question with `--start`, `--last`, or `--charset` has such a large effect on runtime.

`--count` is a cheap question that returns a number instead of rows. `--search` narrows by name. `--dump` retrieves rows for a chosen table. `--dump-all` asks many questions and is rarely appropriate even in a lab because it produces large volumes of test data to manage and redact.

## Design lessons for a tester

Three lessons follow from the architecture.

First, configuration errors tend to be silent. A wrong DBMS, a missing cookie, or a bad marker produces no dramatic error; it produces a clean negative result. Verification is therefore not optional.

Second, the same observation can be produced by a vulnerability or by application dynamics. Manual replay resolves the ambiguity.

Third, a tool is a pipeline of transforms, and a result can be traced backward through it. When something is wrong, find the earliest stage that produced an unexpected value and fix there rather than compensating later with a different option.

## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [SQLMap Source Repository](https://github.com/sqlmapproject/sqlmap) â€” SQLMap developers, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
