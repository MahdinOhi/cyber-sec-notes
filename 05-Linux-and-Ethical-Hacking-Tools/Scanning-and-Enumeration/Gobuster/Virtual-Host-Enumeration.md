---
title: Virtual Host Enumeration with Gobuster
aliases:
  - Gobuster vhost Mode
  - Gobuster Virtual Host Mode Reference
tags:
  - gobuster
  - vhost
  - http
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Virtual Host Enumeration with Gobuster

> [!info]+ Key idea
>
> Gobuster's `vhost` mode sends HTTP requests with candidate `Host` header values and reports those whose responses differ from a baseline. The `--append-domain` flag and careful baseline comparison are what make the results meaningful.

## Purpose and scope

Virtual host mode finds additional websites on one IP address. General background and the baseline concept are in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/Virtual-Host-Discovery.md`. This note is the tool reference for the mode.

Examples use a lab web server at http://192.168.56.10 hosting `www.lab.local` and an unlinked `dev.lab.local`. Output shown is illustrative and not a recording of a specific run. Gobuster 3.x is assumed.

## Syntax

```text
gobuster vhost -u URL -w WORDLIST [options]
```

A working baseline command:

```bash
gobuster vhost -u http://192.168.56.10 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -t 20
```

`--append-domain` joins each wordlist entry to the domain derived from the target URL. Without it, bare words are sent as Host values and almost nothing matches. Version 3.7 added a warning when the flag appears to have been forgotten; treat that warning as an error in the command.

## Options

- `-u` or `--url`: the base URL, with scheme.
- `-w` or `--wordlist`: candidate host-name parts.
- `--append-domain`: append the target domain to each word. Essential for correct results.
- `-t` or `--threads`: concurrent workers, default 10.
- `-o` or `--output`: result file.
- `-q` or `--quiet`: suppress banners and progress.
- `--no-progress`: hide progress only.
- `-k` or `--insecure`: skip TLS certificate verification for self-signed lab certificates.
- `--timeout`: request timeout as a duration.
- `--delay`: delay between requests.
- `-a` or `--useragent`: custom user agent.
- `-H` or `--headers`: additional headers.
- `-c` or `--cookies`: cookie value.
- `-s` and `-b`: accepted and excluded status codes, added for vhost mode in version 3.7.
- `--exclude-length` and `--exclude-hostname-length`: response-size filters, allowed in vhost mode from version 3.7 and extended in 3.8.
- `--debug`: log requests, replacing the older verbose flag.
- `--proxy`: send through a proxy; version 3.7 warns that HTTP URLs with a proxy may not behave as expected.

Version 3.7 also added interface and local IP parameters for choosing the outgoing interface, useful in multi-homed lab machines.

## Practical examples

### Basic vhost scan

```bash
gobuster vhost -u http://192.168.56.10 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain
```

Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 10
[+] Wordlist: subdomains-top1million-5000.txt
---------------------------------------------------------------
Found: dev.lab.local (Status: 200) [Size: 2130]
Found: www.lab.local (Status: 200) [Size: 1450]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific scan. Different body sizes suggest different applications.

### Add status and size filtering

```bash
gobuster vhost -u http://192.168.56.10 -w hosts.txt --append-domain -s 200,301,403 --exclude-length 1245 -t 20 -o lab_vhosts.txt
```

Purpose: exclude the default site's response size and focus on distinct applications. Measure the default size first with an invalid host.

### HTTPS virtual hosts

```bash
gobuster vhost -u https://192.168.56.10 -w hosts.txt --append-domain -k -t 15
```

Purpose: scan a TLS service with a self-signed lab certificate. On HTTPS, the candidate name also affects SNI. Confirm that your Gobuster version handles both Host and SNI as expected by checking `--debug` output.

### Verify a candidate manually

```bash
curl -i -s -H 'Host: dev.lab.local' http://192.168.56.10/ | head -n 20
```

Compare with the default response:

```bash
curl -i -s -H 'Host: not-a-real-host.lab.local' http://192.168.56.10/ | head -n 20
```

A genuine virtual host returns a different page. If both responses are identical, the candidate is a false positive.

### Inspect certificate names

```bash
openssl s_client -connect 192.168.56.10:443 -servername dev.lab.local </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName
```

The subject alternative name field may list additional host names. Use these as extra wordlist entries in the lab.

## How the baseline works

Gobuster sends a request with an obviously invalid host name to learn the default response. It records the status code and body size, then compares each candidate against that baseline. A difference indicates a virtual host.

This behaviour matters because name-based servers answer for unknown names with the default site. Without a baseline, every candidate would be reported. When a server varies content between requests, the baseline becomes unreliable; run the scan twice and compare results.

The `--exclude-length` option is an additional filter. If the default site has a fixed size, excluding that size removes default-site responses even when the status code is 200. [[Response-Size-Filtering]] explains the general technique.

## Security analysis and authorized use

Virtual host scans are observable in web server logs as requests with varied Host headers from one source. A TLS-terminating proxy also logs SNI values. Alerts can combine host-name diversity with request rate to detect this pattern.

> [!warning]+ Authorized use only
>
> Discover virtual hosts only on web servers you own in a private lab range such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16, on intentionally vulnerable local applications, or on systems with written permission. Never probe host names on third-party servers. Use synthetic names and dummy data.

> [!important+] A name is not automatically in scope
>
> A virtual host found on a shared server may belong to another organisation. Confirm ownership and scope before any further testing. In the lab, all hosts are yours by construction.

## Common errors and troubleshooting

If no hosts are found, the likely cause is a missing `--append-domain` or a domain that does not match the server's configuration. If every host is found, the server returns the default site for all names; use size filtering and a baseline check. HTTPS results that look wrong may come from SNI handling; use `--debug` to inspect requests. A warning about a proxy with HTTP URLs indicates that the proxy may override the Host header. See [[Troubleshooting-Gobuster]].

## Advanced: integration and accuracy

Combine vhost results with DNS enumeration. A name that resolves in DNS is a strong candidate, and a vhost name that does not resolve may still exist on the server. Cross-referencing the lists produces a fuller application inventory. Feed confirmed names into curl or a browser for manual inspection before any web-testing phase.

Accuracy improves with technology-specific wordlists and repeated scans. Development host names often follow predictable patterns such as `dev`, `staging`, or `admin`, which common subdomain lists contain. A second run with a shifted `--offset` or a different list can reveal names missed on the first pass. Store raw output and commands for reproducibility.

Automation parses Gobuster's output into a list of candidate host names and verifies each with an explicit Host header using a script. A Python program using `requests` can set the header, though TLS SNI requires a lower-level library. Record the baseline response alongside each check. See [[Automation-Gobuster]].

## Summary

Gobuster vhost mode guesses Host header values and reports responses that differ from a baseline. `--append-domain` is required in modern versions, and status and size filters added in versions 3.7 and 3.8 allow finer control. HTTPS adds SNI behaviour that must be verified with debug output. Every candidate needs manual confirmation against the default response, and all activity must stay in authorized labs. Continue with [[Fuzzing-Fundamentals]].

## The role of --append-domain

Each wordlist entry in vhost mode is a candidate name component. `--append-domain` joins it to the domain derived from the target URL, so `dev` becomes `dev.lab.local`. Without the flag, the request carries `Host: dev`, which almost never matches a configured virtual host. Version 3.7 added a warning when the flag appears to have been forgotten; treat that warning as a command error rather than a suggestion.

The flag matters because virtual hosts are identified by full names. A server configured for `dev.lab.local` will not answer to `dev`. If your wordlist already contains fully qualified names, do not use `--append-domain`, or the result will be `dev.lab.local.lab.local`. Check the first lines of the wordlist before running.

Record whether the flag was used in metadata. A vhost result without that context is ambiguous and not reproducible.

## Baseline comparison in detail

Gobuster sends a request with an invalid host name to learn the default response. Later candidates are compared with that baseline. The fields that matter are the status code, body size, and where supported, additional response characteristics. A difference indicates a virtual host.

A size-only comparison can be defeated when two pages share a template length. In the lab, verify a candidate by requesting it explicitly and comparing the page content, not just the bytes. If two hosts return the same size but different titles or cookies, both are real. The tool's automatic comparison handles common cases, but manual verification is what turns a candidate into a finding.

Dynamic content is the other limitation. A default page containing a timestamp changes between requests, so the baseline may not match itself. Measure the baseline twice before trusting the scan. If it varies, use status codes and headers as the primary signal.

## Status and size filters in vhost mode

Version 3.7 allowed status code and length exclusions in vhost mode, and version 3.8 added dynamic hostname length exclusion. These filters work like their directory-mode counterparts but apply to the Host header instead of the path. Excluding the default site's response size removes the most common false positive.

A 403 response still proves that a host name is known to the server, so include it in the accepted set where appropriate. A redirect may reveal a canonical host name. Record the Location header when interpreting a redirect result.

## TLS and SNI details

On HTTPS, the candidate name affects both the HTTP Host header and the TLS Server Name Indication extension. These are separate mechanisms at different protocol layers. A server may choose a certificate based on SNI and then choose an application based on Host. Using a name in the URL with `--resolve` sets both consistently.

If only one is set, results can be inconsistent. For example, a certificate may be returned for one name while the application served corresponds to another. Use `--debug` to inspect the request and an OpenSSL client to inspect the certificate separately. In the lab, `-k` skips certificate verification for self-signed certificates; outside the lab that would hide a real trust error.

A certificate's subject alternative name field is a useful additional wordlist source. It may list host names that are not in your wordlist. Copy them into a custom list and re-run.

## Worked verification sequence

Suppose a scan reports `dev.lab.local` with status 200 and size 2130 against a default response of status 200 and size 1245. Verify in three steps:

```bash
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  -H 'Host: not-a-real-host.lab.local' http://192.168.56.10/
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  -H 'Host: dev.lab.local' http://192.168.56.10/
curl -i -s -H 'Host: dev.lab.local' http://192.168.56.10/ | head -n 20
```

The first command measures the default, the second confirms the candidate's distinct size, and the third shows the actual content. If all three agree, record the host as confirmed. Illustrative values in this paragraph are examples, not a recording of a specific server.

## Extended detection and remediation

Web logs record the Host header, so a burst of varied Host values from one source is the signature. A TLS-terminating proxy also logs SNI. A defender can alert on the number of distinct Host values from one source within a short interval, combined with request rate. Test the rule in the lab and measure false positives from monitoring systems.

Remediation removes hosts that are no longer needed and restricts those that remain. The default virtual host should return a neutral response rather than a real application, which reduces the information available from unknown names. Certificates may reveal names through transparency logs, so sensitive internal names should not be assumed secret. After changes, repeat the vhost scan and confirm that removed hosts no longer answer.

## Advanced integration and limitations

Combine vhost results with DNS enumeration. A name that resolves in DNS is a strong candidate, and a vhost found by header probing may be absent from DNS. Cross-reference the lists for a fuller inventory. Feed confirmed hosts into directory enumeration with the Host header preserved, and record the host with every path result.

A proxy can rewrite the Host header before it reaches the backend, which breaks the technique. Version 3.7 warns about vhost mode with a proxy and HTTP URLs. A load balancer that selects applications by path or source address rather than name also defeats the method. Record these as limitations rather than interpreting an empty result as a clean one.

## Common mistakes extended

Forgetting `--append-domain` is the most common error. Using it with fully qualified names produces doubled domains. Trusting a size difference without a baseline is unreliable. Using `-k` outside a self-signed lab hides real errors. Assuming a virtual host implies DNS resolution is wrong. Probing a shared host found on a public server risks touching another organisation's application.

## Evidence and reproducibility

A vhost run depends on the domain suffix, the `--append-domain` setting, the baseline response, and the TLS options. Keep all of these with the result. A host name reported without the domain context cannot be reproduced, because the same wordlist entry against a different domain produces a different Host header.

A manifest entry:

```text
tool: gobuster 3.x
mode: vhost
url: http://192.168.56.10
append-domain: yes
baseline invalid host: not-real.lab.local -> 200 size 1245
wordlist: subdomains.txt sha256:<hash>
```

Purpose: make the scan reproducible and the baseline decision visible. Values are illustrative.

## Verification checklist

For each reported host, confirm four things before recording it as a finding. The status and size must differ from the baseline. An explicit request with that Host header must reproduce the response. The page content must be distinct from the default site. The host must be within authorized scope, especially when the server is shared.

A host that fails any check is a lead, not a finding. Record why it was discarded. This discipline prevents the most common error in vhost enumeration: reporting the default site under many names.

## Defensive application

A server operator can run the same scan against their own host and confirm that only intended virtual hosts answer. Any unrecognised host is either a forgotten configuration or a baseline artefact to investigate. Removing obsolete virtual hosts and making the default host return a neutral response are the corresponding controls.

Detection uses Host-header diversity and SNI values. In the lab, confirm that the log records both, write an alert on the diversity metric, and test it with a small scan. Measure false positives from legitimate monitoring that checks several host names.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics — Host header](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [RFC 6066: TLS Extensions — Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066) — IETF, 2011. Accessed 2026-11-25.
- [Apache HTTP Server virtual host documentation](https://httpd.apache.org/docs/2.4/vhosts/) — Apache Software Foundation, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
