---
title: Troubleshooting Amass
aliases:
  - Amass Errors
  - Amass Debug Guide
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - troubleshooting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting Amass

> [!info]+ Key idea
>
> Most Amass problems reduce to a handful of causes: version mismatches, scope filters that are too strict, misconfigured or unreachable resolvers, failing data sources with missing credentials, and resource limits under heavy concurrency, each of which has a specific diagnostic path.

## A method, not a bag of fixes

Troubleshooting is faster when you follow a method. Establish the exact version, reproduce the problem with the smallest possible command, read verbose output, identify which subsystem is failing, change one variable, and test again. Randomly changing flags makes it impossible to know what helped.

Before diving in, record three facts: the Amass version from `amass -version`, the exact command you ran, and whether the behavior appeared in passive mode, active mode, or both. Those three facts separate most problems into the right category immediately. If passive mode fails, suspect data sources or configuration. If active mode fails but passive works, suspect resolvers or scope filtering during validation. If both fail, suspect installation or configuration.

## Problem: command not found or wrong version

If the shell reports that `amass` is not found, the binary is not on your PATH. Locate it with `which amass` or `find / -name amass -type f 2>/dev/null` and either add its directory to PATH or call it by absolute path. If a package-manager version is older than expected, check with `amass -version` and decide whether to upgrade to the current release from the official repository. Verify any downloaded binary against the published checksum before installing.

If flags in a tutorial are rejected, you are almost certainly reading documentation for a different major version. Amass 4.x and 5.x differ. Run `amass -h` and `amass enum -h`, and trust those lists over any external example, including examples in this vault. This single habit prevents a large share of reported "bugs."

## Problem: no results at all

An empty result set has several possible causes. Work through them in order.

First, check whether the domain genuinely has a public footprint. A domain registered yesterday with no certificates and no indexed pages may legitimately produce nothing in passive mode. Test your pipeline with a domain you know has results, such as your lab domain with a certificate you created.

Second, examine scope rules. An exclusion that is too broad, or an inclusion list that does not actually contain the domain, will drop every event. Print the effective configuration in verbose output and read it carefully.

Third, examine data sources. If none are enabled, or all are failing authentication, passive mode has nothing to read. Verbose output names the sources and shows errors.

Fourth, check the output path. A result may have been produced but written somewhere you are not looking, or the command may have written names to standard error because the output flag was missing.

Fifth, consider wildcard filtering. In an active run against a wildcard zone, valid-looking results may be discarded as artifacts. Test with a random-name DNS query as described in [[DNS-Resolution-Amass]].

## Problem: data source errors

Symptoms include authentication failures, repeated timeouts, and a source that used to work suddenly returning nothing. Causes include expired or incorrect API keys, changed provider endpoints, rate limiting, and terms-of-service blocks on automated queries.

Start with verbose output to identify the failing plugin. Confirm the credential is present in the correct configuration section for your version. If a key is absent, obtain one legitimately from the provider; never borrow credentials or use leaked values. If the key is correct but the provider still rejects it, check whether your quota is exhausted or whether the key was revoked.

Rate limiting often appears as intermittent success followed by failures. Slow the run, reduce concurrency, or disable that source for routine work. If a provider has permanently changed its interface, the plugin may need an update; check the project's issue tracker and upgrade when a fix is released. Do not attempt to bypass provider protections.

## Problem: DNS timeouts and resolver failures

If active enumeration produces timeouts, verify basic DNS connectivity from the shell first:

```bash
dig +short example.com @1.1.1.1
```

Purpose: test DNS resolution through a known public resolver. Syntax: `dig +short <name> @<resolver>`. Required privileges: none. Expected output: one or more IP addresses. Common errors: network firewalls blocking UDP port 53, an unresponsive resolver, or a typo in the name. Security implications: the query goes to the listed resolver. Verification: repeat with your lab resolver and compare.

If this works but Amass still times out, check the resolver list you supplied and confirm the addresses are reachable. A resolver that does not allow recursion will fail for names it is not authoritative for. Remove it from the pool. If you are using many concurrent queries, lower the limit; an overloaded resolver or an exhausted pool of file descriptors looks like random timeouts. On Linux, `ulimit -n` shows the open-file limit, and raising it can help, but reducing concurrency is the safer first move.

If results look fabricated, suspect a wildcard zone rather than a resolver bug. Query a random name and inspect the answer.

## Problem: too many false positives

A flood of implausible subdomains almost always means one of three things: a wildcard DNS configuration, a shared certificate covering many unrelated names, or scope filtering that is too permissive.

For wildcards, confirm with a random-name query and then rely on Amass's wildcard detection plus manual review. For shared certificates, add exclusions for the unrelated domains and record why. For permissive scope, tighten inclusion rules so only your authorized roots are accepted. Filtering after the fact is less safe than filtering before validation, so fix the configuration rather than merely editing the final report.

## Problem: too few results from a rich target

If you expect more findings, increase coverage deliberately. Enable additional data sources for which you have legitimate access, confirm their credentials, and consider a tailored wordlist or a permutation pass as described in [[Subdomain-Discovery]]. Check that timeouts are not cutting off slow sources. Review verbose output for sources that return nothing unexpectedly.

Also consider that modern privacy practices reduce available data. Registration records are heavily redacted, many organizations use wildcard DNS, and public certificates are only one signal. A smaller result set may accurately reflect what is observable from outside.

## Problem: configuration changes have no effect

This usually means a version mismatch, a misspelled key, or incorrect YAML indentation. Amass commonly ignores unknown keys rather than rejecting them, so a typo produces silence. Verify the version, compare your keys with that version's documentation, and check that indentation uses spaces rather than tabs. Run a short test with verbose output and confirm the setting appears. If a setting is controlled by a command-line flag that overrides the file, remove the flag and retest.

## Problem: output file is wrong or unreadable

If a JSON file looks like plain text, the format flag was missing or unsupported; check help for your version. If a parser fails, inspect the actual keys with `python -m json.tool` and adapt the script; schemas differ between majors. If a graph image is unreadable, the graph is too large; filter to a smaller slice before rendering. If the output directory is shared between engagements, results may be mixed; use a dedicated directory per run as described in [[Configuration-Files]].

## Problem: poor performance or crashes

Large runs consume CPU, memory, sockets, and disk. Symptoms include slowing progress, connection failures after an initially healthy start, and the process being killed by the operating system. Reduce concurrency and query limits first. Check available memory and disk with `free -h` and `df -h`. If file descriptor exhaustion is suspected, inspect `ulimit -n` and lower concurrency rather than raising the limit on a small VM. Split very large scopes into separate runs so each graph stays manageable.

Verbose output is again useful: it shows which stage is slow. If one source dominates run time without adding findings, disable it for routine runs.

## Problem: scheduled jobs fail silently

A cron job that appears to do nothing is often failing at the allowlist check, missing Amass from its minimal PATH, or writing errors to a log nobody reads. Use absolute paths, redirect both output streams to a log, and check that log after a scheduled run. Test the exact command interactively as the same user before trusting the schedule. See [[Automation-Amass]] for wrapper patterns.

## A diagnostic checklist

The following order works for most cases:

1. Record version, exact command, and mode.
2. Run `amass -h` and `amass enum -h` to verify flag names.
3. Reproduce with verbose output and a single small authorized domain.
4. Confirm scope rules include the domain and no broad exclusions.
5. Confirm data sources are enabled and credentials are valid.
6. Test DNS connectivity with `dig` if active mode is involved.
7. Check for wildcard DNS with a random-name query.
8. Reduce concurrency and query limits and retest.
9. Inspect output path, format flag, and file contents.
10. Check system resources if the run is slow or crashes.

## Security notes during troubleshooting

Troubleshooting often involves pasting commands and logs into chat channels or issue trackers. Scrub API keys, internal hostnames, and personal information before sharing anything. Do not publish full result sets from real engagements. If you suspect a tool binary has been tampered with, stop using it, verify its checksum against the official release, and reinstall from a trusted source. Remember that a debug run with active settings still generates traffic; keep the test domain authorized even when you are only trying to fix an error.

## When to escalate

If a problem persists after the checklist, gather the version, configuration with secrets removed, verbose log, and a minimal reproduction, then consult the official documentation or issue tracker. Well-reported problems are often fixed quickly in an active open-source project. Avoid opening an issue that includes real target data or credentials.

## Summary

Effective Amass troubleshooting is systematic: pin the version, reproduce minimally, read verbose output, and isolate the failing subsystem. Empty results usually come from scope, sources, or wildcards; source errors come from credentials and rate limits; DNS problems come from resolvers and concurrency; odd output comes from version-specific flags and schemas. Keep active debug runs authorized, scrub sensitive data before sharing, and escalate with a clean reproduction when needed.

## Worked example: diagnosing an empty passive run

A learner runs the following against a lab domain and gets an empty file:

```bash
amass enum -passive -d lab.example -o /tmp/empty.txt
wc -l /tmp/empty.txt
```

The tempting conclusion is that the tool is broken. Work through the checklist instead.

Step one: check the version with `amass -version` and confirm the flags exist with `amass -h`. If the flag was misspelled, the tool may have ignored it.

Step two: rerun with verbose output and read which sources start. If no sources appear, the configuration may have them disabled. If sources start but return authentication errors, the keys are missing or wrong.

Step three: examine scope. A configuration with an inclusion list that does not contain `lab.example`, or an exclusion that matches it, will drop every event before it reaches the graph. Print the effective configuration and read it.

Step four: test the pipeline with a domain that has a known public footprint. If that produces results, the problem is the original domain's low visibility rather than the tool. If it also produces nothing, the problem is configuration or connectivity.

Step five: check connectivity to providers. Outbound HTTPS may be blocked by a firewall in the lab. A simple `curl` to a known site distinguishes a network problem from a tool problem.

The disciplined path turns a vague "it doesn't work" into a specific cause, and the cause determines the fix. This is why the checklist is ordered the way it is: cheap, local checks come before assumptions about remote providers.

## Reading verbose output

Verbose output is the primary diagnostic surface. It usually shows the tool version, the configuration being applied, the sources that load, authentication results, query progress, and final counts. When a run fails, capture the verbose log to a file so you can study it after the fact:

```bash
amass enum -d lab.example -v -o /tmp/out.txt 2> /tmp/amass-debug.log
```

Purpose: save standard error to a log while writing results normally. Expected output: a log file with source and query detail. Verification: search the log for keywords such as error, timeout, and denied. Security note: scrub keys and sensitive hostnames before sharing a log.

Read the log from the bottom up. The last source error before the run ended is often the relevant one. If several sources fail at the same moment, suspect a network or credential issue rather than independent provider problems.

## Common mistakes and misconceptions

One mistake is changing several settings at once while troubleshooting. You then cannot tell which change helped, and the problem may return later. Change one variable and retest.

Another misconception is that a rate-limit error is a bug to work around. It is a boundary to respect. Reduce query rate or wait, and note the coverage gap.

A third mistake is sharing debug logs without scrubbing them. Logs can contain API keys and the full list of domains you investigated. Remove secrets and sensitive scope before posting to an issue tracker.

## Knowledge check

1. What three facts should you record before troubleshooting? Answer: the version, the exact command, and whether the failure occurs in passive or active mode.
2. Why run one source at a time? Answer: to isolate which provider is failing.
3. What does a random-name DNS query diagnose? Answer: whether a wildcard zone is inflating results.
4. Why capture verbose output to a file? Answer: so you can inspect it after the run and share a scrubbed version.
5. What should you do when a provider rate-limits you? Answer: slow down or disable it and document the gap.

## When the problem is the environment, not Amass

Several failure patterns are really host problems. If every network tool fails, check the basics before blaming Amass: DNS connectivity, outbound HTTPS, available disk space, and the process open-file limit. A full disk can cause output files to be truncated without an obvious error. A restrictive firewall can block port 43 or 443. A small open-file limit can produce connection failures after a few hundred concurrent queries. Each of these has a simple diagnostic command, and each is faster to check than to work around inside the tool.

```bash
df -h /tmp
ulimit -n
```

Purpose: check free disk space and the open-file limit. Expected output: a filesystem table and a number. If the number is low, reduce concurrency rather than raising the limit on a small VM. Recording these checks in your notes is useful because it documents that the environment was ruled out.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [OWASP Amass GitHub Issues](https://github.com/owasp-amass/amass/issues) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [dig(1) manual page](https://linux.die.net/man/1/dig) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
