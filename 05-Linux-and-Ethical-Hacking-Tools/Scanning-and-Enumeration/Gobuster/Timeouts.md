---
title: Timeouts in Gobuster
aliases:
  - Gobuster --timeout
  - Request Timeouts
tags:
  - gobuster
  - timing
  - troubleshooting
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Timeouts in Gobuster

> [!info]+ Key idea
>
> A timeout is the maximum time Gobuster waits for a response before treating the request as failed. The `--timeout` flag controls it, and the right value balances reliability against the time wasted on silent targets. Timeouts interact directly with thread count and with a target's rate limiting.

## Introduction and purpose

Network requests do not always receive a reply. A server may be overloaded, a firewall may drop the packet, or a DNS resolver may be slow. Without a limit, a worker would wait forever and the scan would stall. A timeout bounds that wait so the worker can move on.

The purpose of tuning is to avoid two errors. A timeout that is too short marks slow but valid paths as failures, producing false negatives. A timeout that is too long makes a scan over silent paths extremely slow, because each worker waits the full duration before proceeding. [[Threads]] explains how concurrent workers affect the same trade-off.

## How timeouts appear in Gobuster

The `--timeout` option accepts a duration such as `2s`, `500ms`, or `1m`. The exact default depends on the version and mode, so check `gobuster [mode] --help`. It applies to the request or resolution performed by each worker.

When a worker times out, the request is treated as an error. Recent versions retry on timeout, which improves reliability but increases traffic. A line reporting a timeout in verbose or debug output is a signal to investigate, not a result to report as a finding. In a filtered scan, timeouts can silently remove candidates that would otherwise have been reported.

A DNS mode timeout means the resolver did not answer in time. Because UDP has no connection state, this is indistinguishable from a dropped query. Lowering thread count or choosing a nearer resolver often helps. [[DNS-Enumeration-Gobuster]] covers resolver selection.

## Interaction with threads and delay

Threads and timeouts together determine how long a scan takes and how much load it creates. A pool of T workers, each waiting up to a timeout of S seconds, can have up to T requests outstanding. If the target only answers after S seconds, every batch times out and the scan reports nothing useful.

`--delay` adds a pause between requests, which reduces load but does not change how long each individual request may wait. Use delay for rate-limited targets and timeout for slow ones. Confusing the two is common.

```mermaid
flowchart TD
    A["Worker sends request"] --> B{"Reply before timeout?"}
    B -->|"Yes"| C["Apply filters"]
    B -->|"No"| D["Record timeout"]
    D --> E{"Retry enabled?"}
    E -->|"Yes"| A
    E -->|"No"| F["Worker takes next candidate"]
    C --> F
```

The diagram shows that a timeout consumes worker time. With retries, it can consume several cycles for one candidate.

## Practical examples in the lab

All examples target an intentionally vulnerable local application at http://192.168.56.10. Output is illustrative and not a recording of a specific run.

Set an explicit timeout:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --timeout 5s -t 15
```

Purpose: allow five seconds for each response. On a local lab server most replies arrive far faster, so this rarely triggers.

Use a short timeout for a fast local target:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --timeout 2s -t 25
```

Purpose: avoid wasting time on paths that never answer. Verify that results match a run with a longer timeout before trusting them.

Set a longer timeout for a slow application:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --timeout 15s -t 5
```

Purpose: tolerate slow responses by waiting longer and running fewer workers.

Use delay for a rate-limited target:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 5 --delay 200ms --timeout 10s
```

Purpose: send requests slowly enough to avoid 429 responses. The delay is between requests, not a response deadline.

Apply a timeout in DNS mode:

```bash
gobuster dns -do lab.local -w subdomains.txt -r 192.168.56.53:53 -t 15 --timeout 3s
```

Purpose: bound the wait for each resolver query.

Observe timing behaviour with debug output:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt --timeout 3s --debug
```

`--debug` logs requests and helps identify whether the target or the network is slow.

## Diagnosing timeout symptoms

Many timeouts with a fast local server usually mean too many threads. Reduce `-t` and repeat.

Timeouts only on certain paths may mean those paths trigger slow application logic. Open one directly with curl and time it:

```bash
time curl -s -o /dev/null http://192.168.56.10/slow-path
```

The `time` builtin reports elapsed time. If the request genuinely takes longer than the configured timeout, raise `--timeout`.

Timeouts in DNS mode often mean the resolver is overloaded or unreachable. Check with `dig` directly:

```bash
dig @192.168.56.53 www.lab.local +time=2 +tries=1
```

The `+time` option sets a query timeout and `+tries` limits attempts. A failure here confirms a resolver problem rather than a Gobuster problem.

A scan that finishes suspiciously fast with few results may have timed out most requests at a high thread count. Re-run at lower concurrency and compare the result counts. A meaningful difference means the first scan was unreliable.

## Security analysis and authorized use

Tuning timeouts is a load decision. A short timeout with many retries can generate more traffic than a single patient request. On a system you do not own, that can be disruptive. Rate limits implement a similar boundary: a target that answers slowly may be signalling that it is overloaded.

> [!warning]+ Authorized use only
>
> Tune timeouts only against local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never run aggressive retry patterns against public websites or third-party services. Use dummy credentials and synthetic data.

> [!important+] Timeouts are not findings
>
> A timeout means no response was received within the configured window. It does not mean the path is absent or present. Record it as a limitation and verify important candidates with a separate request.

## Common errors and troubleshooting

If a duration such as `5` is rejected, include the unit, for example `5s`. If all requests time out, check connectivity with curl before changing the tool. If only a few time out, verify those paths individually. If the tool reports retries, account for the extra traffic. See [[Troubleshooting-Gobuster]] for the full decision tree.

## Advanced: automation and detection engineering

An automated precheck can time a few representative requests and suggest a timeout value. A Python script using `requests` can send three requests to random paths, record elapsed times, and print a value above the slowest observation. Use it only against the lab target and record the measurement in the report.

Detection engineering uses slow requests as a signal. A scan with a long timeout holds connections open longer, which a server can observe as a high number of concurrent slow clients. Test both a short-timeout and a long-timeout scan against the lab server and compare the connection metrics. This illustrates why defenders monitor concurrency as well as request rate.

## Summary

Timeouts bound how long Gobuster waits for each response, using `--timeout` with a duration such as `5s`. Too short a value creates false negatives; too long a value wastes time on silent targets. Timeouts interact with threads and delay, and retries add traffic. Diagnose by checking connectivity, timing paths with curl, and comparing results at different settings. Never report a timeout as a finding, and keep all tuning inside authorized labs. Continue with [[Output-Formats-Gobuster]].

## Choosing a value from measurements

A timeout should be longer than the slowest normal response but short enough that a silent path does not consume excessive time. Measure normal responses in the lab with curl:

```bash
for path in / /login /admin; do
  curl -s -o /dev/null -w "$path %{http_code} %{time_total}s %{size_download}\n" \
    "http://192.168.56.10$path"
done
```

The `time_total` variable reports elapsed time. If the slowest normal response is 0.2 seconds, a timeout of 2 to 5 seconds is generous for a local target. If a path genuinely takes 10 seconds, set the timeout above that and reduce threads so the waiting does not multiply.

A timeout far longer than needed wastes time on every silent candidate. With a 20,000-word list and a 30-second timeout, a rate-limited target can keep the scan running for hours. Choose based on evidence, not on a large default.

## Timeout semantics by implementation

The `--timeout` option accepts a duration with a unit: `ms`, `s`, `m`, or `h`. A bare number is rejected in current versions; use `5s`. The CLI library changed in version 3.7, so check help on older builds. DNS mode applies the timeout to a resolver query, while HTTP modes apply it to the request and response.

Some variants of Netcat and other tools use `-w` with slightly different semantics, which is why the duration should be stated explicitly in notes. [[Common-Implementations]] covers Netcat variants; Gobuster uses the explicit `--timeout` flag.

## Retries and their cost

Recent versions retry on timeout. A retry improves the chance of getting a response from a transiently slow service but increases traffic and can make a rate limit worse. When a run reports many retries, reduce threads first, then increase the timeout if the target is genuinely slow. Do not treat a retried response as less valid; record it if it arrives.

A path that succeeds only after several retries may be slow rather than absent. Verify it individually with curl and record the timing. In a lab this is a useful observation about application performance, not a scanning error.

## Timeout interaction with delay and threads

`--delay` adds a pause between requests and reduces load but does not change the deadline for an individual request. Use delay for a rate-limited target and timeout for a slow one. Using both is appropriate when a service is both slow and sensitive to load.

Threads determine how many requests may be outstanding at once. With T workers and a timeout of S seconds, up to T requests can be waiting for a full S seconds. Reducing T lowers the simultaneous wait and often resolves timeout clusters without changing the timeout value. [[Threads]] covers this trade-off.

## Failure scenarios in detail

A scan that ends with no results and many timeouts may have been blocked by a firewall that drops packets silently. Confirm connectivity with curl before suspecting the tool. A scan where only a few paths time out may indicate those paths trigger slow application logic. A DNS scan with many timeouts usually means the resolver is overloaded or unreachable; test with `dig` directly.

A target that answers only after a long delay may be protecting against automation. In a lab you can measure and accommodate it. On an authorized engagement the scope statement should permit the resulting request pattern.

## Detection and reporting implications

Timeout errors are visible in the scanner's output but not necessarily in the target's logs. A firewall that drops packets may log the drop; an overloaded application may simply be slow. A defender should monitor both dropped packets and response latency, because a timeout from the tester's perspective can be a load symptom from the server's perspective.

Record timeouts as limitations, not findings. A path that timed out is unknown, not absent. In the report, list the timeout setting and the number of timeouts so a reader understands the coverage. [[Enumeration-Reporting]] describes the limitations section.

## Advanced measurement automation

A small Python script can time several random paths with `requests` and suggest a timeout above the slowest observed response. Use it only against the lab target and record the measurements. A defensive exercise can run the same timing from the server side to see how a scan affects latency, which links the tester's timeout problem to the defender's load observation.

## Common mistakes extended

Using a bare number without a unit is a syntax error. Setting a timeout far above normal response times wastes hours on silent candidates. Interpreting a timeout as a negative result is wrong. Ignoring retries misses their traffic cost. Confusing delay with timeout leads to wrong tuning. Forgetting to record the setting makes a run less reproducible.

## Evidence and reproducibility

The timeout setting is part of the method. Record it with the command, version, wordlist, and thread count. A scan that reported many timeouts must be labelled partial even if it produced results, because silent candidates were discarded. A reader who knows the setting can judge whether a negative result is trustworthy.

A manifest entry:

```text
tool: gobuster 3.x
mode: dir
timeout: 5s
threads: 20
timeouts observed: 12
observed normal response: 0.2s
```

Purpose: make the reliability of the run visible. Values are illustrative.

## Worked timeout experiment

Measure a normal response with curl, then run the same small wordlist at timeouts of 1s, 5s, and 20s with threads fixed at 10. At 1s, a few slow paths may be lost. At 5s, results should be complete and runtime reasonable. At 20s, results should be the same but runtime much longer on a target with silent paths. The middle setting is the efficient choice.

Now reduce the timeout to 1s and raise threads to 50. The combination produces many errors because workers wait on a larger number of outstanding requests with a short deadline. This demonstrates why threads and timeouts must be tuned together rather than independently.

## Defensive perspective

From the server side, a shorter tester timeout does not reduce the number of requests. It changes how long the tester waits, not what the server receives. A defender's telemetry therefore looks similar across timeout settings. An alert based on request rate and path diversity remains effective, which is why it is preferable to one based on scanner output.

A slow application creates a different defensive signal: elevated response latency. Monitoring latency during a lab scan shows how an aggressive timeout setting can coincide with server stress even though the tester sees only errors. Record both perspectives.

## Final timeout checklist

Before a large run, confirm four points. A normal response has been measured with curl. The chosen timeout is comfortably above that measurement. A small scan at the chosen timeout completed with few or no timeout errors. A slower comparison scan produced the same result classes.

If any point fails, raise the timeout or reduce threads and repeat the small scan. A longer timeout costs time on silent candidates, but a short timeout costs correctness. Choose correctness first.

After the run, record the number of timeouts beside the result count. A result set with zero timeouts is stronger evidence than one with dozens, even if both list the same paths. [[Enumeration-Reporting]] describes how to state this in the limitations section.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Go time package documentation](https://pkg.go.dev/time) — Google, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
