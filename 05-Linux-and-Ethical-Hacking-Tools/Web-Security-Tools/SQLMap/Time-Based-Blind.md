---
title: Time-Based Blind SQL Injection
aliases:
  - Time-Based Blind SQLi
  - Time-Based-Blind
tags:
  - web-security
  - sql-injection
  - sqlmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Time-Based Blind SQL Injection

> [!info]+ Key idea
>
> Time-based blind injection encodes a true or false condition as a deliberate delay in the database response. When no content difference is visible, elapsed time becomes the data channel, at the cost of many slow requests and sensitivity to network noise.

## When time is the only channel

Some applications return the same page for every outcome. They do not display rows, do not reveal errors, and do not change status codes. Boolean-based blind injection then has no observable signal. Time-based injection solves this by making the database itself wait when a condition is true.

The payload has the form `AND IF(condition, SLEEP(5), 0)`. If the condition holds, the database pauses before returning; otherwise it responds normally. The attacker measures elapsed time and infers the condition. Repeating with different conditions recovers data one bit at a time, just as in [[Boolean-Based-Blind]], but each request costs at least the delay duration when true.

> [!warning]+ Authorized use only
>
> Time-based tests are slow and can saturate a small application. Use them only against a local intentionally vulnerable application. Snapshot the VM first, keep the number of requests small, and restore the snapshot afterwards.

## The signal-to-noise problem

Elapsed time is a noisy measurement. Network latency, server load, garbage collection, and connection setup all add variation. If the deliberate delay is five seconds and normal responses vary between 100 and 300 milliseconds, the signal is clear. If normal responses vary by several seconds, inference becomes unreliable.

The measurement can be framed statistically. Let `t` be the observed response time, `Î¼0` the expected time for a false condition, and `Î¼1` the expected time for a true condition. The attacker decides true when `t` exceeds a threshold `Î¸` between them. A good threshold maximises separation while tolerating variance. Repeated measurements reduce the probability of error: if `n` samples are taken and the majority exceed the threshold, confidence increases.

SQLMap uses a statistical model of response times rather than a single comparison, which is why it sends repeated requests. `--disable-stats` turns that model off, which is faster but less reliable. `--time-sec` sets the delay duration; a longer delay improves separation but slows the scan.

## DBMS-specific delay functions

The function used to create a delay depends on the database:

MySQL and MariaDB use `SLEEP(seconds)` or `BENCHMARK(count, expression)`.

PostgreSQL uses `PG_SLEEP(seconds)`.

Microsoft SQL Server uses `WAITFOR DELAY '0:0:5'`.

Oracle can use `DBMS_PIPE.RECEIVE_MESSAGE` with a timeout.

SQLMap selects the right construct after fingerprinting. Forcing a wrong `--dbms` produces payloads with an unavailable function, which silently fails and creates a false negative. See [[DBMS-Fingerprinting]].

## Vulnerable and corrected code

The application need not show any difference at all. This local lab example always returns the same text:

```python
# VULNERABLE educational example - local lab only
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/status')
def status():
    uid = request.args.get('id', '1')
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT 1 FROM users WHERE id = " + uid)
    cur.fetchone()
    return 'Request processed'
```

Every request returns `Request processed`, regardless of the query result. There is no boolean signal, but the injected query still executes.

Corrected version:

```python
# CORRECTED version with parameter binding
@app.route('/status')
def status():
    uid = request.args.get('id', '1')
    if not uid.isdigit():
        return 'Request processed'
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT 1 FROM users WHERE id = ?", (uid,))
    cur.fetchone()
    return 'Request processed'
```

The output is identical, but the injected delay is now bound as a value inside the predicate and cannot alter the query structure. A time-based probe no longer produces a delay.

## Running SQLMap with the time technique

```bash
# Time-based-only test against a local lab application
python3 sqlmap.py -u 'http://127.0.0.1/status?id=1' \
  --technique=T \
  --time-sec=3 \
  --current-db \
  --batch
```

Explanation:

- `--technique=T` restricts testing to time-based blind.
- `--time-sec=3` sets a shorter delay than the default five seconds, reducing total run time while keeping a clear signal in a quiet lab.
- `--current-db` asks for the database name after detection.
- `--batch` accepts defaults; for learning, omit it and read the questions SQLMap asks.

Use `-v 3` to see the payloads and observe how range comparisons are encoded as delays.

## Performance

Time-based extraction is the slowest family. The expected cost to learn one character from a set of `k` values is roughly `log2(k) Ã— (delay + overhead)` requests, because each binary-search step that is true incurs the delay. For a 95-character set and a three-second delay, a single character can take tens of seconds. A short string can therefore take many minutes.

Practical controls:

Use the smallest delay that still gives clear separation from normal response times.

Restrict extraction with `--start`, `--stop`, `--first`, and `--last`.

Use `--charset` to shrink the search space where possible.

Avoid `--dump-all`; enumerate one value only.

Keep the session so an interrupted run resumes.

Recent releases also document `--timeless`, which uses HTTP/2 timing behaviour to reduce the need for an explicit delay. Check the installed help before relying on it, because it depends on protocol support.

## False positives

A delay unrelated to the injection is the main cause. A slow query on the application, a busy container, a garbage collection pause, a DNS timeout inside the request path, or rate limiting can all look like a true condition. Because the comparator sees a long response time, it may infer that a condition held.

Mitigation:

Run baseline requests without payloads and measure their timing distribution.

Repeat the same condition several times and check consistency.

Replay the exact payload through a proxy and confirm the delay correlates with the condition, not with the time of day or load.

Use explicit markers if any content difference is available, preferring boolean or error-based techniques instead.

## False negatives

A real injection can be missed when the delay function is unavailable, when a proxy or application buffer hides the timing, when the delay is shorter than normal variance, when `--technique` excludes T, or when the session returns cached answers from an earlier run. Use `--fresh-queries` or `--flush-session` when verifying after a change.

## Verification and remediation

Verification in the lab: capture one true-condition and one false-condition request through [[Proxy-ZAP|ZAP]], compare their timings, and confirm the difference tracks the condition. Inspect the local application code to see the concatenation that allows the delay expression into the query.

Remediation is parameterisation. Least privilege and generic errors do not remove timing channels by themselves, though they may reduce available functions. After the fix, rerun the identical command with `--flush-session` and confirm no delay pattern is detected.

## Detection in logs

Time-based traffic consists of many requests with delay functions and comparison expressions, with a distinctive bimodal response-time pattern. A defender can alert on repeated slow requests from one source, but the durable fix is still in the code.

## Summary

Time-based blind injection uses response delay as a one-bit channel when content gives no signal. Each bit costs at least the configured delay, making it the slowest family and the most sensitive to noise. Use the smallest reliable delay, repeat measurements, verify a payload manually, and remember that only parameterisation removes the vulnerability.

## Measuring and modelling the timing signal

A time-based test succeeds only when the delay caused by the payload is large compared with normal variation. A disciplined lab approach measures the baseline first: send the original request several times and record the elapsed times. If they range from 80 to 120 milliseconds, a five-second delay is unmistakable. If they range from two to six seconds, a five-second delay is ambiguous.

The decision can be framed as a threshold test. Let `t` be an observed time and `Î¸` a threshold chosen above the baseline maximum and below the expected delayed time. If `t > Î¸`, the condition is treated as true. Because both distributions overlap in a noisy environment, several samples and a majority rule are more reliable than one sample. SQLMap's statistical model implements a more refined version of this idea by comparing distributions rather than single values.

`--time-sec` sets the deliberate delay. A larger value improves separation but increases total runtime linearly. Choose the smallest value that clears the baseline noise by a wide margin. In a quiet local lab, two or three seconds is often enough; on a shared network, five or more may be needed.

## A concrete extraction sequence

Assume a condition asks whether the first character of the database name has an ASCII value above a midpoint. The true branch sleeps; the false branch returns immediately. The tester sends the same request with the midpoint varied and times each response. A long response means the value is above the midpoint; a short one means it is below. Repeating halves the range, exactly as in [[Boolean-Based-Blind]], but the observable signal is time rather than content.

For a character set of size `k`, the number of requests is about `n Ã— log2(k)`, and each true branch costs the delay. With a three-second delay, extracting a ten-character name from a printable set takes on the order of a few hundred requests and several minutes. This is why time-based extraction should be demonstrated on a short value.

## Why the application output does not matter

The defining feature of this family is that the page can be identical for every outcome. The vulnerable example used earlier returns a fixed string. What changes is when the response arrives. That makes time-based injection the last resort when content and error channels are closed, and also the most fragile channel because time is affected by factors outside the application.

## DBMS delay functions in practice

A local lab may use SQLite, which does not provide a simple built-in sleep function. SQLMap handles this by using computational delays or by selecting a different technique. MySQL provides `SLEEP()`, PostgreSQL provides `PG_SLEEP()`, and SQL Server provides `WAITFOR DELAY`. Attempting a delay function that does not exist produces a database error or a constant response, so the technique fails. Confirm the database locally before selecting T-only tests.

## Interference from proxies and caching

A caching proxy may serve a response without contacting the application, hiding the delay entirely. A load balancer may route requests to different backends with different performance. A web application firewall may add its own delay when it sees suspicious input. All of these can corrupt the timing signal. Run the lab application directly through a local proxy that does not cache, and avoid shared infrastructure during this exercise.

## False positives and negatives in timing

A false positive occurs when an unrelated slowdown is interpreted as a true condition. Causes include a busy host, garbage collection, a slow query, a DNS lookup inside the request path, and rate limiting. Confirm by repeating the same condition and checking that long responses correlate with the condition rather than with a moment in time.

A false negative occurs when the true branch does not actually delay: wrong DBMS, wrong payload context, a tamper script that breaks the function name, or a technique exclusion. Verbosity 3 shows the payload; replay it through a proxy and inspect the query behaviour.

## Reducing runtime safely

Use the smallest reliable delay. Restrict extraction with `--start`, `--stop`, `--first`, and `--last`. Use `--charset` when the value is numeric or hexadecimal. Consider whether a UNION or error-based channel is available on the same parameter before committing to a long blind run. Keep the session so an interruption does not lose progress.

`--timeless` in recent releases uses HTTP/2 timing behaviour to reduce the need for an explicit delay. Check the installed help and the target's protocol support before relying on it; it is not universally applicable.

## Verification and remediation

Capture one true-branch and one false-branch request through a proxy and compare their timings. Confirm that the difference tracks the condition over several repetitions. Inspect the local source to find the concatenation. After applying a parameter placeholder, replay both payloads: neither should produce a delay. Rerun SQLMap with `--flush-session` and `--technique=T` to confirm the channel is gone.

## Measuring baseline noise before choosing a delay

The first practical step in a time-based lab exercise is to measure normal response times. Send the original request five times and record the elapsed time shown by SQLMap or by a proxy. If the spread is small relative to a few seconds, a short delay will give a clean signal. If the spread is large, increase `--time-sec` or reduce competing load on the lab host.

A good rule is to choose a delay at least five times larger than the observed baseline spread. This keeps misclassification rare without making the run unnecessarily slow. Re-measure if the lab environment changes, for example after starting a second virtual machine.

## Why repeated requests improve reliability

A single timing measurement has a probability of error. If the distributions for true and false responses overlap, a threshold decision can be wrong. Taking several samples and using a majority reduces that probability. SQLMap's statistical approach does something similar by modelling response times rather than comparing one pair. `--disable-stats` removes that model, which is faster but less robust on noisy networks.

## Distinguishing application delay from network delay

A delay introduced by the database appears as server-side processing time; a delay introduced by the network appears in transit. From a single client measurement they are hard to separate. In the lab, a proxy can show when the response arrived relative to when the request was sent, and the local machine can show database activity. If the response time changes only when the condition changes, the delay is application-side, which is what matters.

## Practical bounds for a lab demonstration

Extract one short value such as the database name. Use `--start` and `--last` if the tool supports narrowing for the chosen DBMS. Avoid `--dump-all`. Use a single thread so competing requests do not distort timings. Keep the session so an interruption does not restart the extraction.

## Confirming a finding with a local source check

The strongest confirmation is to inspect the local application code and point to the concatenation that allows the delay expression into the query. After applying a parameter placeholder, replay the same payload and confirm the response time returns to baseline. Then rerun SQLMap with `--flush-session` and the time technique to confirm no detection.

## Closing note

Time-based extraction is the slowest and noisiest family, but it is often the only one left when an application hides all content differences. Measure the baseline, choose the smallest reliable delay, and verify the channel with a manual replay.

## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Blind SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Time-Based Blind SQL Injection](https://portswigger.net/web-security/sql-injection/blind) â€” PortSwigger, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
