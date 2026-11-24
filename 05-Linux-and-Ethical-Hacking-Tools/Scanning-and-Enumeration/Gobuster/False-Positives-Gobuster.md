---
title: False Positives in Gobuster
aliases:
  - Gobuster False Positives
  - Filtering Gobuster Noise
tags:
  - gobuster
  - false-positives
  - filtering
  - validation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# False Positives in Gobuster

> [!info]+ Key idea
>
> A false positive is a reported candidate that is not a real resource. Wildcard DNS, catch-all web servers, soft 404 pages, dynamic content, and redirects are the main causes. Recognising them and filtering by response size or baseline comparison is essential before results reach a report.

## Introduction and purpose

Gobuster reports what the server or resolver returns, not what actually exists. A web server that answers 200 for every path will make every word look found. A DNS zone with a wildcard record will resolve every candidate name. A page containing a timestamp will change size on every request and defeat a size filter. These are false positives, and an unfiltered result set can contain thousands of them.

The purpose of this note is to catalogue the common causes, show how to detect each one, and give the filtering response. The general method of turning observations into reliable findings is in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/Scan-Result-Analysis.md`.

## Categories of false positive

### Catch-all web servers

An application with a front controller may return 200 for any path, showing a generic page. Gobuster's precheck requests a random path and warns when this happens. Without filtering, the scan reports the entire wordlist.

Detection: request a random path with curl and check the status and size. If it returns 200 with a consistent size, the server is catch-all.

Response: use `--exclude-length` with the measured size, as described in [[Response-Size-Filtering]]. Version 3.8's `--force` allows the run to continue after the precheck warning.

### Soft 404 pages

A soft 404 returns status 200 with an error body. Status filtering alone cannot remove it. Detection is the same as for a catch-all: measure a random path. Response: size filtering, sometimes combined with a header or content check.

### Wildcard DNS

A wildcard record such as `*.lab.local` resolves arbitrary names to the same address. Gobuster's DNS mode checks for wildcards, but a tester must still interpret results. Detection: query several random names. If they all resolve to the same address, the zone uses a wildcard. Response: treat candidates resolving to the wildcard address as artefacts unless another signal distinguishes them. See [[DNS-Enumeration-Gobuster]].

### Default virtual hosts

A name-based server answers unknown Host headers with the default site. Every candidate vhost then looks valid. Detection: request an intentionally invalid host and record the response. Response: compare candidates with this baseline and exclude the default size. See [[Virtual-Host-Enumeration]].

### Dynamic content

Pages containing timestamps, session identifiers, CSRF tokens, or counters change body length between requests. A candidate may appear different purely because of the dynamic element. Detection: request the same path twice and compare sizes. Response: avoid size filtering on unstable pages, or find a stable distinguishing signal.

### Redirects to a common target

A server may redirect every unknown path to the home page with 302. Since 302 is in the default accepted set, all candidates are reported. Detection: inspect the `Location` header of a random path. Response: add a header-based check or exclude the common redirect signature.

### Rate limiting and error pages

A rate limiter returning 429, or a proxy returning a fixed error page, produces uniform responses that may be mistaken for findings. Detection: use `--debug` to observe the responses and lower `-t`. Response: reduce concurrency and add delay. See [[Threads]] and [[Timeouts]].

```mermaid
flowchart TD
    A["Gobuster reports a candidate"] --> B["Request same candidate with curl"]
    B --> C{"Real distinct content?"}
    C -->|"Yes"| D["Keep as verified"]
    C -->|"No"| E["Classify false positive type"]
    E --> F["Adjust filter and re-run"]
```

The diagram shows that verification is the universal step. Filtering is the response to a classified cause, not a substitute for checking.

## Practical verification in the lab

All examples use an intentionally vulnerable local application at http://192.168.56.10. Output shown is illustrative and not a recording of a specific run.

Check a random path for catch-all behaviour:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/random-path-a8f7c2
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  http://192.168.56.10/random-path-b4e1d9
```

Identical status and size across random paths confirm a stable baseline. If the status is 200, size filtering is required.

Check stability with repeated requests to one path:

```bash
for i in 1 2 3; do
  curl -s -o /dev/null -w '%{size_download}\n' http://192.168.56.10/random-path-a8f7c2
done
```

Different sizes indicate dynamic content. Note this in the limitations section of the report.

Inspect a redirect target:

```bash
curl -s -I http://192.168.56.10/random-path-a8f7c2 | grep -i '^location'
```

If every random path redirects to the same location, redirects are not useful findings on this target.

Check a DNS wildcard:

```bash
dig A random12345.lab.local @192.168.56.53 +short
dig A other98765.lab.local @192.168.56.53 +short
```

Identical addresses indicate a wildcard. Compare real candidates against this address.

Verify a reported path manually:

```bash
curl -i -s http://192.168.56.10/admin | head -n 20
```

Open the page and decide whether it is a real resource. Record the decision and the evidence.

## Filtering responses

The main tools are:

- `--exclude-length VALUE` to remove a known body size; multiple values and ranges are supported from version 3.6.
- `-s` and `-b` to control which status codes are accepted.
- `--append-domain` in vhost mode to ensure full host names are tested.
- A baseline comparison in vhost mode, performed automatically.
- Lower `-t` and added `--delay` when errors or rate limiting appear.
- Technology-specific wordlists from [[Wordlists]] to reduce irrelevant guesses.

Version 3.8 added `--exclude-hostname-length` to adjust exclusion dynamically by host name length. Check the installed help text before relying on it.

## Security analysis and authorized use

False positives are not only a tool problem. An administrator can deliberately configure uniform error pages or wildcard DNS to obscure structure, and a tester must recognise that as a control rather than a challenge to defeat. Reporting a false positive as a finding damages trust and can lead to wasted remediation.

> [!warning]+ Authorized use only
>
> Probe and filter only local VMs, intentionally vulnerable applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never enumerate public websites or third-party DNS zones. Use dummy credentials and synthetic data.

> [!important+] Filtering removes evidence
>
> Every excluded size or status is a decision to ignore part of the response set. Record what you excluded and why, so a reader can judge whether a real finding was hidden.

## Advanced: building a validation pipeline

A robust pipeline runs a small precheck, measures baseline status and size, chooses filters, runs the main scan, and verifies every result with an independent request. A Python script can automate the measurements with `requests`, but the final judgement about whether a page is real should remain with the tester.

For DNS, compare candidate answers with the wildcard baseline programmatically and flag only names whose address differs. For vhost, compare candidate responses with the default response, including headers and a short body hash, which is more robust than size alone.

Detection engineering uses the classified false positives to improve alerts. If a catch-all server produces a high 200 ratio, an alert based on the 404 ratio will miss the scan; use request rate and path diversity instead. Testing this in the lab shows why defenders need multiple signals.

## Common errors and misconceptions

Believing that 200 means real is wrong. Believing that a wildcard zone has no useful subdomains is wrong; real names may still exist among the wildcard answers. Trusting a single measurement of a dynamic page is wrong. Excluding a size without recording it hides the decision. Assuming that a filter solved the problem without verifying results is a frequent error.

## Summary

False positives in Gobuster arise from catch-all servers, soft 404 pages, wildcard DNS, default virtual hosts, dynamic content, and redirects. Detect each cause with a random-path or random-name baseline, then respond with size filtering, status filtering, baseline comparison, or reduced concurrency. Verify every reported candidate with an independent request and record all exclusions. Keep the work in authorized labs. Continue with [[Troubleshooting-Gobuster]].

## Building a baseline checklist

Baseline measurement is the antidote to most false positives. Before a large scan, run a short checklist against the lab target and record the results. The checklist takes a few seconds and prevents hours of interpreting garbage.

Request two random paths and record status and body size. If both return 200 with the same size, the server is catch-all and `--exclude-length` is required. If they return 404, status filtering alone is sufficient. If they return 302 to the same location, redirects are not useful signals on this target.

Request the same random path twice. If sizes differ, the body is dynamic and size filtering will be unreliable. Look for a stable alternative such as a header or a redirect target.

For DNS, query two random names. If they resolve to the same address, a wildcard is active and candidate answers must be compared against it. For vhost, request an invalid host and record the response as the default baseline.

Write these values into the evidence directory before the main run. A later reader can then see why the filters were chosen. [[Response-Size-Filtering]] covers the size measurement in more detail.

## False negatives and why they matter

A false positive reports something that is not real. A false negative misses something that is real, and it is more dangerous because it creates false confidence. Common causes include a wordlist that lacks the name, a status filter that excludes the response code, a size filter that removes a real page sharing the error size, a timeout that discarded a slow response, and a rate limiter that returned 429 instead of the normal code.

Detect false negatives by comparing scans with different settings. A slower scan at a lower thread count may find paths the fast scan missed. An expanded status set may reveal endpoints that answered 405. A different wordlist may reveal names that were never guessed. If two scans disagree, investigate the difference rather than trusting the one with more results.

A scan that returns no results is not automatically a clean result. State the wordlist, filters, threads, and timeouts in the limitations so the reader understands what was covered. [[Scan-Result-Analysis]] treats absence as evidence under specific conditions, not as proof of safety.

## Redirect and proxy artefacts

A fronting proxy or load balancer can answer for paths the backend never serves. A proxy may normalise the Host header, which breaks vhost discovery, or add a header that changes the response. Version 3.7 warns about using vhost mode with a proxy and HTTP URLs for this reason. In a lab where you control both systems, compare results with and without the proxy to see the effect.

Redirect artefacts appear when every unknown path redirects to a common destination. The default accepted set includes 302 and 307, so a scan reports the entire wordlist. Measure a random path and inspect its Location header. If every random path redirects to the same place, either exclude those statuses or treat the destination as the only useful signal.

## Dynamic content in detail

A page with a timestamp, a request identifier, a CSRF token, or a session reference changes between requests. The body length may vary by a few bytes, which is enough to defeat an exact size filter. Repeated requests to the same random path reveal the instability. When content is dynamic, use a filter that targets a stable field such as a status code or a header, and verify every candidate manually.

Dynamic content can also hide a real resource. A page that returns a different token on every request may look like a distinct finding for each candidate, producing false positives. Compare a structural aspect of the response, such as the page title or a fixed header, rather than raw size.

## Extended detection and remediation context

From a defender's perspective, false positives in scanning are mirrors of uniform error pages and wildcard configurations. An application that returns identical responses for unknown paths makes enumeration harder, which is a legitimate hardening choice. A wildcard DNS record serves a real purpose and should not be reported as a vulnerability simply because it complicates enumeration.

Record filters as decisions. Every excluded size or status is a choice to ignore part of the response set. If the report states that a size of 1245 bytes was excluded because it matched the error baseline, a reader can judge whether that decision was sound. Hiding the decision makes the result unauditable.

## Advanced validation pipeline

A robust pipeline performs the baseline checks, chooses filters, runs the scan, and verifies every candidate with an independent request. A Python script can automate the measurements using `requests`, but the final decision about whether a page is real should be made by a person. Automate the mechanical comparisons, not the judgement.

For DNS, compare candidate answers with the wildcard baseline programmatically and flag only names whose address differs. For vhost, compare status, size, a stable body hash, and a distinctive header with the default response. A multi-field comparison is more robust than size alone when templates are uniform.

Detection engineering can reuse the classified false positives. If a catch-all server produces a high 200 ratio, an alert based on the 404 ratio will miss the scan; use request rate and path diversity instead. Test this in the lab to show why defenders need multiple signals.

## Common mistakes extended

Believing 200 means real is wrong. Treating a wildcard zone as having no real names is wrong. Trusting one measurement of a dynamic page is unreliable. Excluding a size without recording it hides a decision. Assuming a filter solved the problem without verifying results is a frequent error. Reporting a wildcard or uniform error page as a vulnerability confuses a detection obstacle with a security flaw.

## Evidence and reproducibility

A false-positive decision is a judgement that must be auditable. Keep the raw baseline measurements, the filter values, and a short note explaining why each class of result was kept or discarded. A row that says "discarded: all 200 responses of size 1245 matching random path baseline" is far more useful than a silent deletion.

A manifest for the run should include the random paths used, their status and size, the excluded values, and the tool version. [[Response-Size-Filtering]] describes how to collect the measurements. [[Enumeration-Reporting]] explains how to carry the decision into the limitations section.

## Over-filtering as a risk

Filtering removes evidence as well as noise. An excluded size that was measured during a maintenance window may hide real pages at other times. A status code excluded because it represented a rate limit may also represent a genuine protected endpoint. The response to uncertainty is to record the filter and, where scope permits, run a second scan with a different filter set.

A practical check is to compare a filtered scan with an unfiltered scan on a small wordlist. Any real path removed by the filter is a mistake in the filter. This check is quick in the lab and prevents a large scan from silently discarding important results.

## Defensive perspective

From the defender's side, false positives are often the result of deliberate uniform responses. A catch-all page and a wildcard record are not vulnerabilities; they are design choices that make enumeration harder. Do not report them as findings. Report the effect they had on coverage instead.

Uniform errors do not hide content from someone who already knows the path. The real control is removing sensitive files and restricting access. Verify with manual requests to known paths rather than relying on a scanner's result count. This keeps the assessment honest and actionable.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
