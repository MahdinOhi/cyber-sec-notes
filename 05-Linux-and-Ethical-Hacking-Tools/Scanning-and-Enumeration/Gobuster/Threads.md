---
title: Threads in Gobuster
aliases:
  - Gobuster -t Option
  - Gobuster Concurrency
tags:
  - gobuster
  - concurrency
  - performance
  - command-reference
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Threads in Gobuster

> [!info]+ Key idea
>
> The `-t` flag sets the number of Gobuster workers running at the same time. More threads increase request rate but also increase load on the target, the chance of timeouts, and the chance of rate limiting. The best value is the highest one the target handles reliably.

## Introduction and purpose

Gobuster's speed comes from concurrency. Instead of sending one request and waiting for the reply, it has a pool of workers each sending its own request. Threads are those workers. The default is 10, and `-t` changes the size of the pool.

Understanding threads matters because they affect accuracy as well as speed. A worker that times out may discard a path that actually exists. If too many workers run at once, a small lab server or a rate limiter can start refusing requests, and the scan produces a distorted result that looks like a clean "no findings." Tuning threads is therefore a quality decision, not just a performance one.

[[Gobuster-Architecture]] describes the worker pool and channel design. This note explains how to choose the value and recognise the symptoms of a bad choice.

## How the worker pool behaves

Gobuster reads the wordlist into a channel and starts a fixed number of goroutines. Each goroutine takes a candidate, sends a request, filters the response, and returns for the next candidate. The pool size stays constant, so memory use does not grow with wordlist length.

Go's scheduler runs goroutines on operating system threads. Network requests spend most of their time waiting for remote replies, so many goroutines can be active with little CPU use. This is why increasing `-t` usually increases request rate on a fast local target.

The limit is the target and the network. A server with a small connection pool, a rate limiter, or a slow application cannot keep up with a large pool. When that happens, responses arrive late or not at all, and workers hit their timeout. [[Timeouts]] covers that behaviour.

```mermaid
flowchart TD
    A["Wordlist channel"] --> B["Worker 1"]
    A --> C["Worker 2"]
    A --> D["Worker N"]
    B --> E["HTTP requests"]
    C --> E
    D --> E
    E --> F["Target server capacity"]
    F --> G{"Can it keep up?"}
    G -->|"Yes"| H["Reliable results"]
    G -->|"No"| I["Timeouts and errors"]
```

The diagram shows that the worker pool is bounded by the slowest part of the chain, which is usually the target.

## Choosing a thread count

Start low and increase while watching for errors. A practical procedure:

1. Run a short scan with `-t 10` against the lab target.
2. If it completes without timeouts or 429 responses, try `-t 20`.
3. Continue increasing until errors appear or the rate stops improving.
4. Back off to the last reliable value.

A local intentionally vulnerable application on the same virtual network usually tolerates 20 to 50 workers. A remote or rate-limited service needs fewer, sometimes as low as 2 to 5. These numbers are starting points, not rules; measure on your own lab.

Remember that extensions multiply requests. A 20,000-word list with three extensions creates 80,000 requests, so a high thread count sustains that load for a long time. Estimate the total with `wc -l` before choosing `-t`. See [[Extensions]].

DNS mode also uses `-t`, but the limit is the resolver rather than a web server. A local lab name server handles many concurrent queries; a public resolver may rate limit. [[DNS-Enumeration-Gobuster]] covers that mode.

## Practical examples in the lab

All examples target an intentionally vulnerable local application at http://192.168.56.10. Output is illustrative and not a recording of a specific run.

Default concurrency:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt
```

Illustrative output includes `[+] Threads: 10`, confirming the default.

Raise concurrency:

```bash
gobuster dir -u http://192.168.56.10 -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 30
```

Purpose: speed up a large local scan. Watch for timeouts in the output.

Lower concurrency when the target struggles:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 5 --delay 100ms
```

`--delay` inserts a pause between requests, further reducing load. The duration syntax uses `ms` for milliseconds and `s` for seconds.

Combine with a timeout:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 20 --timeout 5s
```

Purpose: avoid workers waiting indefinitely on a slow response. See [[Timeouts]].

Observe requests with debug output:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 20 --debug
```

`--debug` was introduced in version 3.7 to replace the older verbose flag. It logs requests, which makes the effect of concurrency visible.

## Symptoms of poor tuning

Timeouts are the clearest symptom. Workers report request timeouts, and the tool may retry. A few are normal on a busy server; many mean the pool is too large or the timeout too short.

A wall of 429 responses means rate limiting. Reduce `-t`, add `--delay`, and consider a custom user agent. A sudden drop in reported results compared with a slower run is a warning sign: the fast scan missed paths that the slow scan found.

Connection errors and resets suggest the server's connection limit was reached. Go reuses connections through its HTTP transport, but a server can still close them under load. Lower concurrency and re-run.

## Security analysis and authorized use

High thread counts make a scan louder. A request-rate threshold in a web application firewall or an alert rule is more likely to fire. In an authorized lab this is useful for testing detection, but on any engagement the scope must permit the load. A scan that overwhelms a service is a denial of service, even if unintended.

> [!warning]+ Authorized use only
>
> Tune threads only against local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never run high-concurrency scans against public websites or third-party services. Use dummy credentials and synthetic data.

> [!tip+] Record the thread count
>
> Because threads affect results, save the `-t` value with every scan output. A result produced at `-t 50` may differ from one produced at `-t 5`, and reproducibility requires knowing which one you ran.

## Advanced: automation and detection engineering

Automation can sweep thread counts. A script runs the same small scan at several values, records runtime, timeout count, and number of results, then selects the lowest value with the best result quality. This is a lab experiment that produces evidence for the chosen setting.

Detection engineering benefits from controlled concurrency. Run a lab scan at `-t 5` and again at `-t 50`, and measure how quickly a request-rate alert fires. The comparison shows why defenders tune thresholds and why attackers slow down. Capture both runs in the web server log and note the difference in request rate.

Integration with other tools matters. If Gobuster runs alongside Nmap or another scanner, their combined load can exceed the target's capacity even when each is individually reasonable. Schedule stages sequentially in a lab unless you have verified the target can handle simultaneous tools.

## Common mistakes and misconceptions

Believing that more threads are always better is the central error. Believing that a fast scan with no results is conclusive is wrong; it may have missed everything. Confusing threads with processes is a technical error; Gobuster uses goroutines in one process. Forgetting that extensions multiply requests leads to unintended load. Using the same thread count for DNS and HTTP modes ignores that their limits differ.

## Summary

Threads are Gobuster's concurrent workers, set with `-t` and defaulting to 10. More threads increase request rate but can cause timeouts, rate limiting, and missed results, so the best value is the highest reliable one. Tune by increasing gradually, watch for errors, and record the value with each result. Extensions and mode both change the appropriate count. Keep all scans in authorized labs and pair high-rate tests with detection observations. Continue with [[Timeouts]].

## Measuring the right value

Thread tuning is an experiment, not a rule. The goal is the highest request rate that still produces reliable results on the specific target. A simple experiment uses a small wordlist and records runtime, error count, and number of results at several thread values. Start at 10, then 20, then 40, stopping when errors appear or the result count stops growing.

A result count that falls as thread count rises is a warning. It means the faster scan is losing responses to timeouts or rate limiting. The slower setting is more accurate even though it takes longer. This is why the working definition of the best value is the highest reliable one, not the highest possible one.

Extensions and wordlist size change the experiment. A large list with four extensions sustains high load for a long time, so a value that works for a short list may fail over thousands of requests. Re-check the setting when the scan shape changes. [[Extensions]] explains the multiplication.

## How workers consume candidates

The wordlist reader emits candidates onto a buffered channel. Each worker takes one, performs the request, applies filters, and returns for the next. The pool size stays constant, so memory use is stable regardless of list length. Workers that finish quickly take more candidates, which naturally balances load across differing response times.

Go's scheduler maps goroutines onto operating system threads. Network requests spend most of their time waiting, so many goroutines are active with little CPU. This is why a modest thread count produces a high request rate. The limit is usually the target, not the scanning machine.

A proxy or a TLS connection changes the calculation. A proxy adds a hop, and TLS adds a handshake where connections are not reused. Both increase the cost per request, so the same thread count produces lower throughput and more errors. [[Gobuster-Architecture]] covers connection reuse.

## Symptoms in detail

Timeouts are the clearest symptom of excess load. A few are normal; many indicate the pool is too large or the timeout too short. Retries, added in recent versions, increase traffic and can turn a small problem into a larger one.

A wall of 429 responses means rate limiting. Lower threads, add `--delay`, and consider a different user agent. A sudden drop in reported paths compared with a slower run means the fast scan missed results. Connection resets and "address already in use" style errors on the target indicate exhausted connection capacity.

A scan that finishes unusually fast with almost no results is suspicious. Check the error output and compare with a low-thread run. Silence is not success.

## Threads across modes

Directory, vhost, fuzz, and DNS modes all accept `-t`, but the limiting resource differs. HTTP modes are limited by the web server and the connection pool. DNS mode is limited by the resolver, which may rate limit queries or run out of capacity. A local lab resolver usually handles more concurrency than a public one.

S3, GCS, and TFTP modes have their own limits. Use conservative settings when exploring them in a lab because their infrastructure behaviour differs from a local web server.

## Detection implications

High thread counts produce a higher request rate and are more likely to trigger rate-based alerts. In a lab this is useful: run a scan at 5 and another at 50, and measure how quickly an alert fires. The comparison shows why defenders tune thresholds and why patient attackers slow down.

A defender can detect concurrency directly from connection counts. A web server that sees many simultaneous connections from one source has a stronger signal than one that sees a single slow request. Monitor both request rate and concurrent connections.

## Advanced automation of tuning

A script can sweep thread values with a small wordlist and record runtime, errors, and result counts. Use the output to choose a setting for the full scan. Keep the sweep small so it does not itself become a load problem. Record the chosen value and the measurement in metadata.

Integration with scheduling matters. A scheduled scan should use a conservative thread count so it does not compete with normal lab activity. [[Automation-Gobuster]] covers scheduling and rate control.

## Common mistakes extended

Assuming more threads always help is central. Believing a fast empty scan is conclusive is wrong. Confusing goroutines with processes is a technical error. Forgetting extension multiplication leads to unintended load. Using one value for every mode ignores different limits. Ignoring retries misses the extra traffic they generate.

## Evidence and reproducibility

Thread count affects results, so it belongs in the metadata with the command, version, wordlist, and filters. A reader comparing two scans must know that one ran at 10 and the other at 50 before interpreting a difference in result counts. Record the tuning measurement if one was made.

A manifest entry:

```text
tool: gobuster 3.x
mode: dir
threads: 20
timeout: 5s
wordlist: common.txt sha256:<hash>
observed errors: 3 timeouts
```

Purpose: make the reliability of the run visible. Values are illustrative.

## Worked tuning exercise

Run a 100-word list against the lab application at thread counts of 5, 20, and 50, recording runtime, error count, and result count for each. A typical pattern is that 5 is slow but clean, 20 is fast and clean, and 50 is slightly faster but reports timeouts and fewer results. The right setting is 20, not 50, because it is the highest reliable value.

Repeat the experiment with three extensions. The request count quadruples, and the setting that was reliable at 20 may now produce errors. This shows why tuning is tied to the shape of the scan, not only to the target.

## Defensive measurement

A defender can observe the same experiment from the server side. Count concurrent connections and requests per second at each thread setting and compare with the alert threshold. If the alert fires only at 50 but the tester gets the best results at 20, the detection rule has a gap. Lower the threshold and retest.

This exercise is a concrete way to connect offensive tuning with detection engineering. Record both perspectives in the lab report. [[Automation-Gobuster]] shows how to replay saved output for repeated detection tests.

## Final tuning checklist

Before a large run, confirm five points. The wordlist size and extension count are known. A small scan at the chosen thread count completed without a high error rate. A slower comparison scan produced the same classes of result. The timeout is longer than normal response times. The target is a local or private lab host with permission for the resulting load.

If any point fails, reduce the thread count and repeat the small scan. A slightly slower scan that produces reliable results is always better than a fast one that misses paths. Record the final value and the reason for it.

After the run, check the error output as carefully as the result file. A run with many timeouts should be labelled partial even if it produced useful paths. [[Scan-Result-Analysis]] explains how to treat partial evidence in the report.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Go concurrency documentation](https://go.dev/doc/effective_go#concurrency) — Google, current. Accessed 2026-11-25.
- [Go net/http package documentation](https://pkg.go.dev/net/http) — Google, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
