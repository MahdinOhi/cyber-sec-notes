---
title: Gobuster Architecture
aliases:
  - Gobuster Internals
  - Gobuster Request Handling
tags:
  - gobuster
  - architecture
  - http
  - concurrency
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Gobuster Architecture

> [!info]+ Key idea
>
> Gobuster is a producer-consumer pipeline: a wordlist producer feeds candidate names to a fixed pool of concurrent worker goroutines, each of which performs one request or resolution, applies filters to the response, and sends matches to a single output writer. Understanding this pipeline explains its speed, its failure modes, and the meaning of its filters.

## Introduction and purpose

Knowing how Gobuster works internally turns option flags into understandable controls. Threads are not a vague speed setting; they are the size of a worker pool. Status filters are not arbitrary; they are predicates applied to a parsed HTTP response. Response-size filtering is a comparison against a byte count. Once the pipeline is clear, choosing `--exclude-length` or `--timeout` becomes a reasoned decision.

This note describes the architecture at a level useful to a tester, not a line-by-line code tour. It explains the flow of data from wordlist to output, the role of the HTTP client, the precheck, filtering, concurrency, and mode-specific variations. [[Gobuster-Overview]] covers the commands; this note explains why they behave as they do.

## High-level pipeline

The tool has five logical stages.

1. A configuration stage parses the command line and builds a mode-specific job description.
2. A precheck stage sends one or more probe requests to learn the target's baseline behaviour.
3. A producer reads the wordlist and emits candidate strings onto a channel.
4. A fixed number of workers consume candidates, perform the mode's operation, and apply filters.
5. A single output writer receives matches and prints or writes them.

```mermaid
flowchart TD
    A["Command line configuration"] --> B["Precheck probe"]
    B --> C["Wordlist reader"]
    C --> D["Candidate channel"]
    D --> E["Worker pool"]
    E --> F["Request or resolution"]
    F --> G["Apply status and size filters"]
    G --> H["Match channel"]
    H --> I["Single output writer"]
```

The diagram shows why output lines never interleave: a single writer owns the terminal or file. It also shows that filtering happens inside each worker, before a match reaches the writer.

## Configuration and mode selection

At startup Gobuster parses flags into a configuration object that depends on the selected mode. Directory mode needs a base URL, a wordlist, accepted status codes, extensions, headers, and a method. DNS mode needs a domain and a resolver. Virtual host mode needs a URL and a domain suffix. Fuzz mode needs a template containing `FUZZ`.

Mode separation is strict in version 3. Each mode has its own option set, and a flag valid in one mode may be absent in another. This is a deliberate change from version 2, where a single `-m` flag selected the mode. The architecture explains the change: each mode implements a different worker operation, so sharing one flat option set caused ambiguity.

The configuration also establishes the HTTP client for HTTP-based modes. It sets the transport, TLS verification behaviour according to `-k`, timeouts, proxy settings if provided, and default headers including the user agent. Using a shared client is important because Go's `http.Client` pools connections; reusing one client lets workers reuse TCP connections instead of opening a new handshake for every word. Connection reuse is a major part of Gobuster's speed.

## The precheck stage

Before the main run, directory mode requests a randomly generated path. The purpose is to learn what the server returns for a path that does not exist. If the response is 404, the baseline is clear and filtering can proceed normally. If the response is 200 or a redirect, the server likely uses a catch-all or front-controller pattern, and every guess will look successful.

Version 3.8 added a `--force` flag that continues execution when the precheck reports an error. This is useful when you understand the catch-all behaviour and intend to filter by response size instead. Without it, Gobuster warns and may stop, which protects the user from a meaningless result.

Virtual host mode performs an analogous baseline check with an invalid host name. The worker compares later responses against this baseline rather than against a fixed rule. DNS mode checks for wildcard answers by querying random names under the domain. All three prechecks exist for the same reason: a target that answers every guess makes naive enumeration produce false positives.

The precheck also warms the connection pool and reveals connectivity problems early. A target that cannot be reached fails during this stage, before thousands of requests are scheduled.

## Wordlist reading and the candidate channel

The wordlist reader is a producer. It opens the file, reads line by line, and emits each non-empty line as a candidate string onto a buffered channel. Buffered channels let the producer run ahead of workers slightly, keeping them fed without storing the entire list in memory. This design supports very large wordlists with modest memory use.

Comments starting with `#` were ignored in older versions but are no longer skipped as of version 3.7, so a list with comment lines will generate requests for those lines. Check wordlists before use. Wordlist offset support, added in version 3.6, allows skipping a number of lines, which is useful when resuming a long scan.

Patterns, introduced in version 3.1, are applied to each word before it is emitted. A pattern file contains lines where every occurrence of `{GOBUSTER}` is replaced by the current wordlist item. This multiplies the number of requests and must be used carefully. Patterns are how a tester can combine prefixes, suffixes, and custom transformations without writing a script.

Extensions are applied in directory mode. For each word, the worker builds one URL for the bare word and one for each configured extension. The number of requests is therefore approximately the number of words times one plus the number of extensions. [[Extensions]] explains the trade-off.

## The worker pool and concurrency

Threads are goroutines reading from the candidate channel. The `-t` flag sets how many workers run concurrently; the default is 10. Each worker is independent: it takes a candidate, constructs a request, sends it, reads the response, applies filters, and if the candidate passes, sends a result to the match channel.

Concurrency is bounded, so memory use stays roughly constant regardless of wordlist size. Increasing threads increases the rate of requests but does not change the number of candidates. The practical limit is the target: too many workers can exhaust server connection limits, trigger rate limiting, or cause timeouts that distort results. [[Threads]] covers tuning in detail.

Go's scheduler maps goroutines onto operating system threads. Because network requests spend most of their time waiting for I/O, many goroutines can be active with little CPU use. This is why a tool written in Go can issue thousands of requests with modest resources. The underlying `net/http` transport manages a connection pool per host, reusing connections across requests where the server allows it.

Timeout handling lives in the HTTP client. `--timeout` sets how long a worker waits for a response. A timeout is an error, and by default workers retry on timeout in recent versions. Retries increase reliability but also increase traffic and can hide a rate limit. [[Timeouts]] explains the symptoms.

## Request construction and response handling

In directory mode the worker joins the base URL with the candidate path and optional extension, normalising slashes to avoid double separators, a fix added in version 3.6. It then sends a GET request by default; `-m` changes the method in version 3. Headers supplied with `-H` and cookies supplied with `-c` are attached. TLS verification is skipped when `-k` is used.

The response is parsed by Go's HTTP client. Gobuster reads the status code and the body. In newer versions it can read the body length without buffering the whole response, which matters for large pages. The body size is the byte count used by `--exclude-length` and shown in output as `[Size: N]`.

Redirects are not followed by default in directory mode; a 301 or 302 is reported as a result because it proves that a path exists. Following redirects would collapse distinct paths onto the same final page and hide structure. This is why redirects appear in the default accepted status set.

HTTP status codes are configured with `-s` and excluded with `-b`. Version 3.5 added ranges such as `200,300-305,404`. A candidate passes the status filter if its code appears in the accepted set. Then the size filter is applied: if the body length matches an excluded length, the candidate is discarded. Both filters must pass for a match.

```mermaid
flowchart TD
    A["Candidate word"] --> B["Build URL with extensions"]
    B --> C["Send configured HTTP method"]
    C --> D["Read status code"]
    D --> E{"Code accepted?"}
    E -->|"No"| F["Discard"]
    E -->|"Yes"| G["Read body size"]
    G --> H{"Size excluded?"}
    H -->|"Yes"| F
    H -->|"No"| I["Send result to writer"]
```

The diagram shows that status filtering happens before size filtering, which avoids reading unnecessary body data for rejected responses.

## Mode-specific variations

DNS mode workers call the resolver instead of an HTTP client. Each candidate name is appended to the domain and resolved. A positive answer produces a result. Resolver choice with `-r` matters because a local lab server gives different answers from a public resolver. Wildcard detection compares answers for random names against candidate answers. CNAME reporting was renamed to `check-cname` in version 3.7.

Virtual host mode workers send HTTP requests with a modified `Host` header. When `--append-domain` is set, each word is joined to the target domain first. On HTTPS, the name also affects TLS SNI. Results are compared with the baseline response. Version 3.7 warned when `--append-domain` might have been forgotten and when a proxy is used with HTTP URLs, because both break the intended behaviour.

Fuzz mode workers replace `FUZZ` in a URL, header, or body. Version 3.7 added fuzzing of the Host header, and version 3.8 fixed query-parameter handling. POST body fuzzing requires `-d` with data and an appropriate method. The worker still applies status and size filters, so response filtering is shared across modes.

S3, GCS, and TFTP modes replace the HTTP or DNS operation with a cloud bucket check or a TFTP request. The producer-consumer structure and output writer remain the same.

## Output and progress

Matches are sent to a single writer that formats them as text and optionally writes to a file specified with `-o`. Quiet mode `-q` suppresses banners and progress, producing clean lines suitable for scripts. `--no-progress` removes only the progress display. Version 3.7 automatically disables progress when output is redirected, which keeps piped output clean.

Output fields vary by mode. Directory mode prints the path, status code, and size. DNS mode prints found names and optionally addresses. Virtual host mode prints the host name and status. [[Output-Formats-Gobuster]] documents the formats in detail.

## Security analysis and failure modes

The architecture makes certain failures predictable. A slow target produces worker timeouts; more threads make this worse. A server that returns identical bodies for every path defeats size filtering. A rate limiter produces 429 responses, which are not in the default accepted set, so all results disappear. A catch-all server produces 200 responses for every word, detected by the precheck.

Detection of Gobuster is possible because of the request pattern and default user agent. The user agent can be changed with `-a`, and headers with `-H`, but the high request rate and path diversity remain visible. Web application firewalls can detect the pattern. All use must stay in authorized labs and private ranges.

> [!warning]+ Authorized use only
>
> Use this tool only against local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never enumerate public websites or third-party DNS zones. Use dummy credentials and synthetic data.

## Advanced: integration and research

Understanding the pipeline helps integrate Gobuster with other tools. Results can feed Nmap or a browser session, and wordlists can be generated from discovered names. [[Automation-Gobuster]] shows how to parse output and chain stages while enforcing scope. Because output is plain text, shell pipelines and Python scripts work without special libraries.

For deeper study, the source repository is readable Go and the changelog documents architectural changes such as the version 3.0 mode separation, version 3.7 CLI rewrite, and version 3.8 exclusions. Reading the mode implementation confirms the details described here and is a useful exercise in understanding concurrent network tooling.

## Summary

Gobuster is a producer-consumer pipeline: configuration, precheck, wordlist producer, bounded worker pool, filters, and a single output writer. Workers reuse a shared HTTP client and connection pool, which explains the speed. Filters apply status codes first and body size second. Modes vary the worker operation but share the pipeline. The precheck catches catch-all behaviour, and threads, timeouts, and extensions directly affect load and reliability. This model makes tuning and troubleshooting rational. Continue with [[Directory-Enumeration]] for the tool-specific mode reference.

## Error handling and retry behaviour

Each worker must handle connection failures, timeouts, and malformed responses without stopping the scan. An error is recorded and the worker returns to the candidate channel. Recent versions retry on timeout, which improves reliability against transient problems but increases traffic. A run that reports many retries should be investigated: the target may be rate limiting, or the thread count may be too high.

The precheck is the one place where an error can stop the run before it starts. Version 3.8 added `--force` to continue when the precheck reports a problem, which is useful when the tester understands the catch-all behaviour and intends to filter by size. Without it, the warning protects the user from a meaningless result.

Partial output is a design consideration. Because results are written as they arrive, a scan interrupted with Ctrl-C leaves a valid file containing the paths found so far. Metadata should record that the run was interrupted, because absence of later results is not evidence.

## Connection reuse and the HTTP transport

Go's `http.Client` maintains a connection pool per host. Workers share this client, so TCP connections are reused across many requests. This avoids a new three-way handshake for every wordlist entry, which is a major source of speed. A server that closes connections after each response removes the benefit and increases load.

TLS sessions add another layer. With HTTPS, connection reuse also avoids repeated handshakes. The `-k` flag changes certificate verification behaviour in the transport; when it is used, the client accepts a self-signed certificate. In a lab that is appropriate, but a reader should understand that the flag disables a real security check.

Proxy configuration in version 3.7 routes requests through a proxy, which changes connection reuse and can alter the Host header seen by the backend. The version warns about vhost mode with a proxy and HTTP URLs for this reason.

## Filtering as a two-stage predicate

The status filter is cheap and runs first. A response whose code is not accepted is discarded without further work. The size filter runs only on responses that pass the status stage, which avoids reading unnecessary body data. Together they form a predicate applied inside each worker before a result reaches the match channel.

This design explains why filter order matters conceptually but not in output: the two tests are combined logically, so a candidate must satisfy both. It also explains why an incorrect status filter can hide everything. If the accepted set excludes the code your target uses, the size filter never runs.

In vhost mode, the filter also includes a comparison with the baseline response. Multiple fields are considered, which makes the comparison more robust than size alone. Version 3.7 allowed status and length exclusions in vhost mode, and version 3.8 added dynamic hostname length exclusion.

## Output flow and ordering

Results are sent through a match channel to a single writer. A single writer prevents interleaved lines when many workers finish at once. The formatter adds mode-specific fields: path, status, and size for directory mode; name and optional address for DNS; host name, status, and size for vhost. The writer also handles the output file with `-o`.

Progress output is separate from results. Version 3.7 disabled progress automatically when output is redirected, which keeps pipelines clean. Quiet mode suppresses banners and progress entirely. Debug output logs requests and is intended for diagnosis, not for result files.

## Design consequences for testing

The pipeline explains several practical behaviours. Increasing the wordlist increases producer work but not worker count. Increasing threads adds consumers, not candidates. Extensions multiply candidates before they reach the channel. A slow target causes workers to block on responses, so the producer fills the buffered channel and then waits.

These relationships are useful when diagnosing performance. If the tool is slow and the target answers quickly, the bottleneck is likely request volume or thread count. If the tool reports many timeouts, the target or network is the bottleneck. If output stops but the process runs, a worker may be waiting on a response near its timeout.

## Summary of internals

Gobuster is a single-process Go program with a bounded worker pool, shared HTTP client, per-worker filtering, and a single output writer. The precheck establishes a baseline, the producer reads a wordlist, and workers perform the mode operation. Errors are handled locally, retries add traffic, and filtering is a two-stage predicate. This model turns option flags into understandable controls and makes troubleshooting systematic. Continue with [[Wordlists]].

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Go net/http package documentation](https://pkg.go.dev/net/http) — Google, current. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
