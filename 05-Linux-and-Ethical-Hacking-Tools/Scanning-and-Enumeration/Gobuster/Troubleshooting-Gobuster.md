---
title: Troubleshooting Gobuster
aliases:
  - Gobuster Errors
  - Gobuster Problem Solving
tags:
  - gobuster
  - troubleshooting
  - errors
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting Gobuster

> [!info]+ Key idea
>
> Most Gobuster problems fall into a few groups: version syntax, connectivity, filtering, load, and wordlist quality. A reliable method is to confirm the target with curl, run a minimal scan, add options one at a time, and use `--debug` to see the actual requests.

## Introduction and purpose

When a scan produces no results, too many results, or errors, the cause is usually a single misconfigured option or a target behaviour the tool cannot handle. Guessing flags wastes time. This note gives a structured approach to diagnosis, starting with the simplest checks and adding complexity gradually.

The internal pipeline described in [[Gobuster-Architecture]] explains why each class of problem appears where it does. The supporting notes on [[HTTP-Status-Codes]], [[Response-Size-Filtering]], [[Threads]], [[Timeouts]], [[Wordlists]], and [[False-Positives-Gobuster]] give the detail behind each fix.

## A universal diagnostic sequence

1. Confirm the target answers. Use curl or dig depending on the mode.
2. Confirm the tool version and option names with `gobuster version` and `gobuster [mode] --help`.
3. Run the simplest possible scan with a tiny wordlist.
4. Add one option at a time and observe the change.
5. Use `--debug` to see the requests Gobuster actually sends.
6. Verify any surprising result with an independent tool.

```mermaid
flowchart TD
    A["Problem observed"] --> B["Check target with curl or dig"]
    B --> C["Check version and help"]
    C --> D["Run minimal scan"]
    D --> E{"Problem gone?"}
    E -->|"Yes"| F["Last added option caused it"]
    E -->|"No"| G["Use --debug and classify"]
    G --> H["Apply category specific fix"]
```

The diagram shows the value of adding options one at a time: the last change before the problem appeared is the likely cause.

## Problem: command rejected or unknown flag

An error such as "flag provided but not defined: -m" usually means version 2 syntax. Version 3 uses mode subcommands such as `gobuster dir`, and `-m` means HTTP method inside directory mode. Check:

```bash
gobuster version
gobuster help
gobuster dir --help
```

In DNS mode, `-do` is the domain option in version 3.8; older 3.x releases used `-d`. If `-do` is rejected, try `-d` and record the version difference in your notes. The CLI library changed in version 3.7, adding short options, so a flag present in a newer build may be absent in an older one.

## Problem: target unreachable or precheck fails

Confirm with curl:

```bash
curl -i -s http://192.168.56.10/ | head -n 10
```

Check the scheme: an HTTPS service needs `https://` in `-u`. A self-signed lab certificate needs `-k`. A precheck warning about catch-all behaviour is not a connectivity failure; it means the server answers for unknown paths. See [[False-Positives-Gobuster]].

Version 3.8 added `--force` to continue when the precheck reports an error. Use it only after you understand why the precheck failed, because it removes a safety warning.

## Problem: no results found

Work through possible causes in order:

- The wordlist may not contain relevant names. Try a known-good word such as `index.html` in a tiny list.
- The status filter may exclude the code the target returns. Check with curl and add the code with `-s`.
- The size filter may exclude real pages because they share the error size. Re-measure the baseline.
- The target may need authentication headers or cookies supplied with `-H` or `-c`.
- The base URL may be wrong, for example a missing path prefix.
- The scan may have timed out most requests at a high thread count.

Run a minimal diagnostic:

```bash
printf 'index.html\nadmin\nrobots.txt\n' > tiny.txt
gobuster dir -u http://192.168.56.10 -w tiny.txt --debug
```

A tiny list with debug output shows exactly what was requested and returned. See [[Wordlists]] and [[HTTP-Status-Codes]].

## Problem: every word is reported

A wall of results means the target answers for all candidates. Measure a random path:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/random-4f7a2c
```

If the status is 200 with a fixed size, use `--exclude-length`. If random paths redirect to the same location, redirects are not useful signals here. In vhost mode, compare with an invalid Host header. In DNS mode, check for a wildcard. See [[False-Positives-Gobuster]].

## Problem: timeouts and connection errors

Reduce concurrency and raise the timeout:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -t 5 --timeout 10s
```

Add `--delay 200ms` if the target appears rate limited. Check the target directly:

```bash
time curl -s -o /dev/null http://192.168.56.10/admin
```

DNS mode timeouts usually indicate a resolver problem; test with `dig @192.168.56.53 name +time=2 +tries=1`. See [[Threads]] and [[Timeouts]].

## Problem: 429 responses or a sudden drop in results

A rate limiter is active. Lower `-t`, add `--delay`, and consider changing the user agent with `-a` or `--random-agent`. Re-run at the slower setting and compare result counts with the earlier scan. A higher count at the slower setting confirms that the fast scan missed results.

## Problem: output file is empty or noisy

If `-o` produces an empty file, check whether the scan found anything by running without `-q`. If banners appear in the file, the installed version may not support quiet mode in that mode; check help. If a parser matches no lines, inspect the exact format, because modes differ. See [[Output-Formats-Gobuster]].

Note that version 3.7 automatically disables progress output when output is redirected, so a missing progress bar in a pipeline is expected behaviour, not an error.

## Problem: vhost results look wrong

Missing `--append-domain` is the most common cause. Version 3.7 added a warning when the flag appears forgotten; treat it as an error. If every host is found, the default site is answering for all names; use size filtering. HTTPS problems may come from SNI behaviour; use `--debug` to inspect requests. A warning about a proxy with HTTP URLs means the proxy may override the Host header. See [[Virtual-Host-Enumeration]].

## Security analysis and authorized use

Troubleshooting often involves increasing request volume while experimenting. Repeated scans, retries, and debug runs add load. On a system you do not own, that is both disruptive and potentially unlawful.

> [!warning]+ Authorized use only
>
> Troubleshoot only against local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never debug a scan against a public website or third-party service. Use dummy credentials and synthetic data.

> [!tip+] Keep a troubleshooting log
>
> Record each command, the change from the previous attempt, and the observed result. This turns trial and error into evidence and prevents repeating the same failed setting.

## Advanced: systematic bisection

When a complex scan fails, bisect the configuration. Start from a known-good minimal command and add options in halves until the failing option is isolated. This is faster than random changes when many flags are involved. Use a tiny wordlist throughout so each run is quick.

For wordlist problems, bisect the list: run the first half and the second half separately. A failure in one half narrows the offending line, which is often a very long string, a binary character, or a comment line that version 3.7 no longer ignores. See [[Wordlists]].

## Summary

Troubleshoot Gobuster by confirming the target, checking the version, running a minimal scan, and adding options one at a time. Unknown flags usually mean version 2 syntax; no results usually mean a wordlist, status, or size filter problem; every word reported means catch-all behaviour; timeouts and 429 responses mean too much load. Use `--debug` to see real requests and verify findings with curl or dig. Keep all diagnostic scans in authorized labs. Continue with [[Automation-Gobuster]].

## A symptom-to-cause reference

Unknown flag usually means version 2 syntax or a flag from a different mode. Confirm with `gobuster version`, `gobuster help`, and mode-specific help.

Connection failure or precheck warning means the URL is wrong, the scheme is wrong, TLS verification is failing on a self-signed certificate, or the server uses a catch-all. Confirm with curl using the same scheme and path.

No results means an unsuitable wordlist, an excluding status filter, an excluding size filter, missing headers or cookies, or a scan that timed out most requests. Run a tiny list with `--debug`.

Every word reported means catch-all behaviour, a soft 404 page, or a redirect to a common target. Measure a random path and apply size filtering.

Many timeouts mean too many threads, a slow target, or a dropped connection. Lower `-t`, raise `--timeout`, and test connectivity directly.

429 responses mean rate limiting. Lower threads, add `--delay`, and consider a different user agent.

An empty output file means nothing was found or all results were filtered. Re-run without `-q` to see status messages. Banners in the file mean quiet mode was not applied.

Vhost results that are all the same mean a missing `--append-domain` or a default site answering for all names. HTTPS vhost problems often come from SNI handling; use `--debug`.

## Reading debug output

`--debug` replaced the older verbose flag in version 3.7 and logs HTTP requests. It is the fastest way to see what the tool actually sends. A debug line shows the method, URL, and sometimes headers; the response side shows the status and size. Compare a debug run with the expected request format from your notes.

Common discoveries in debug output include double slashes in paths, a Host header that does not match the intended virtual host, a query parameter that was not substituted, and a user agent that identifies the scanner. Each explains a category of wrong results.

Debug output is verbose and should not be written to the result file. Use it interactively or redirect it to a separate diagnostic file. Record that a debug run was performed in the troubleshooting log.

## Environment and target checks

Before blaming the tool, confirm the environment. Check your interface address with `ip -brief address show` and confirm you are on the lab network. Confirm the target with `ping` or curl. Confirm DNS resolution with `getent hosts` if a name is involved. A surprising number of failures come from being on the wrong virtual network.

Check the wordlist file with `wc -l` and `head`. A file that is empty, has Windows line endings, or contains comment lines that version 3.7 no longer skips can produce odd results. [[Wordlists]] covers normalisation.

Check whether a proxy is configured in the environment, because Gobuster may route requests through it. A proxy can rewrite headers and change the response, which is especially disruptive in vhost mode.

## Bisection as a general method

When a complex command fails, bisect. Start from a minimal command that works, add half the options, and test. If the failure appears, bisect that half; if not, test the other half. This finds the offending option in a few runs instead of many guesses. Use a tiny wordlist so each run is quick.

For wordlist problems, bisect the list by running the first and second halves separately. A failure in one half narrows the offending line. Long lines, binary characters, and unskipped comments are common culprits.

## Recording troubleshooting evidence

Keep a log with each attempt: the command, what changed from the previous attempt, and the observed result. This turns trial and error into evidence and prevents repeating a failed setting. Include the tool version and implementation in the header so the log is reproducible.

A short log template:

```text
tool: gobuster 3.x
target: http://192.168.56.10
attempt 1: default, no results, tiny list also empty
attempt 2: added --debug, saw 403 to every path
attempt 3: added -s 200,403, results appeared
```

Purpose: capture the sequence so a later reader can understand the diagnosis. The values are illustrative.

## Extended detection context

Troubleshooting retries and debug runs add load and produce extra log entries. On a lab target this is acceptable, but it means the detection signature changes during debugging. Record when debugging occurred so a defender analysing logs can distinguish it from an attack. Test alerts both with a clean run and with a debug-heavy run.

## Common mistakes extended

Guessing flags instead of reading help is the central error. Omitting the implementation version makes a log irreproducible. Treating a timeout as a negative result is wrong. Ignoring an environment proxy can invalidate vhost results. Using a huge wordlist while debugging slows every attempt. Assuming the first explanation is correct prevents systematic bisection.

## Evidence to keep while troubleshooting

A troubleshooting session is itself evidence. Keep the commands attempted, the version, the implementation, and the observed results in a log. A reader who sees a final successful command should also see why the earlier ones failed, because that explanation prevents repeating the same mistake.

A short log template:

```text
tool: gobuster 3.x
target: http://192.168.56.10
attempt 1: syntax from version 2, flag -m rejected
attempt 2: mode subcommand used, precheck warned of catch-all
attempt 3: measured 1245 byte error page, added --exclude-length
attempt 4: clean result set
```

Purpose: show the path from failure to a reliable result. Values are illustrative.

## Common diagnostic commands in one place

```bash
gobuster version
gobuster help
gobuster dir --help
curl -i -s http://192.168.56.10/ | head -n 10
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' http://192.168.56.10/random-7c2a91
ss -ltnp
dig @192.168.56.53 lab.local +short
```

Purpose: a quick checklist of independent checks. Run each against the lab target only. These commands separate tool problems from target problems and from environment problems.

## When to stop and restore the snapshot

Some failures indicate that the lab application is unhealthy rather than that the command is wrong. A service that becomes unresponsive, returns malformed data, or logs application errors during a scan should be restored from a snapshot before continuing. Reducing threads and rate is appropriate, but repeatedly scanning a broken service produces misleading results.

Record the restore in the log and resume with a small wordlist. This keeps the exercise within the lab safety rules and preserves the quality of the evidence. [[False-Positives-Gobuster]] covers result-quality problems that are not caused by application failure.

## Closing the troubleshooting loop

Once a scan works, write down the root cause in one sentence. Examples include "the installed version used `-do` rather than `-d`," "the server returned a catch-all 404 page of 1245 bytes," and "the resolver rate limited at 20 threads." A one-sentence cause is easy to remember and prevents the same problem from consuming time again.

Add the sentence to the evidence directory as part of the metadata. A future reader who sees the final command can then understand why it looks the way it does. This is a small habit that turns troubleshooting from a cost into a documented lesson.

Share the lesson with the lab programme. If several learners hit the same issue, the environment or the instructions should be corrected. A recurring error about a version flag suggests that documentation is outdated; a recurring timeout suggests that the lab server needs more resources. Feedback improves the vault as much as the individual note.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
