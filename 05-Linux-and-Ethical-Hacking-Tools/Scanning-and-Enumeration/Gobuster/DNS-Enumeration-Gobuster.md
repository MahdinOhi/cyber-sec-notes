---
title: DNS Enumeration with Gobuster
aliases:
  - Gobuster DNS Mode
  - Gobuster dns
tags:
  - gobuster
  - dns
  - subdomains
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Enumeration with Gobuster

> [!info]+ Key idea
>
> Gobuster's `dns` mode resolves each wordlist entry appended to a domain and reports names that produce an answer. It is a fast subdomain brute-forcer whose results depend on the resolver, wildcard detection, thread count, and the quality of the wordlist.

## Purpose and scope

DNS mode answers "which names exist under this domain?" It does not query web servers and does not perform zone transfers; it sends DNS resolution requests. General DNS enumeration background, including AXFR and record types, is in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/DNS-Enumeration-Scanning.md`. This note is the tool reference.

All examples use a lab domain `lab.local` served by a name server at 192.168.56.53 on a private network. Output shown is illustrative and not a recording of a specific run. Gobuster 3.x is assumed.

## Syntax and version differences

The current syntax in version 3.8 is:

```text
gobuster dns -do DOMAIN -w WORDLIST [options]
```

Earlier 3.x releases used `-d` for the domain, and version 2 used `-m dns`. Check the installed binary:

```bash
gobuster dns --help
gobuster version
```

If `-do` is unrecognised, try `-d` and record the version difference in your notes. This note uses the 3.8 form and flags the alternative.

## Options

- `-do` or `--domain`: the base domain to enumerate. In older versions, `-d`.
- `-w` or `--wordlist`: candidate subdomain names, one per line.
- `-r` or `--resolver`: the DNS server in `host:port` form, for example `192.168.56.53:53`. The default uses the system resolver.
- `-t` or `--threads`: concurrent resolver queries, default 10.
- `-i` or `--show-ips`: print the resolved address alongside each name.
- `-c` or `--check-cname`: report CNAME records. Renamed from `show-cname` in version 3.7.
- `--wildcard`: force wildcard detection behaviour; Gobuster also checks automatically.
- `--no-fqdn`: disable the system search domains, added in 3.6, which speeds up runs when search domains are configured.
- `-o` or `--output`: write results to a file.
- `-q` or `--quiet`: suppress banners and progress.
- `--no-progress`: hide progress only.
- `--timeout`: query timeout as a duration.
- `--delay`: delay between queries.
- `--debug`: log queries, replacing the older verbose flag in 3.7.
- `--offset`: skip wordlist lines, added in 3.6.
- `--no-error`: suppress error output.

DNS mode has no HTTP status or size filters because it does not make HTTP requests. Its filtering is about whether a resolution succeeds and whether the answer is part of a wildcard pattern.

## Practical examples

### Basic subdomain enumeration

```bash
gobuster dns -do lab.local -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

Purpose: resolve common candidate names under the lab domain. Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Resolving: lab.local
---------------------------------------------------------------
Found: www.lab.local
Found: dev.lab.local
Found: vpn.lab.local
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific run.

### Use a lab resolver and show addresses

```bash
gobuster dns -do lab.local -w subdomains.txt -r 192.168.56.53:53 -i -t 20
```

Purpose: query your own name server and see which address each name resolves to. The `-i` flag adds the address, which is essential for scope checking. A name that resolves outside the authorized range must not be scanned further.

### Report CNAME relationships

```bash
gobuster dns -do lab.local -w subdomains.txt -c -r 192.168.56.53:53
```

Purpose: reveal aliases. A CNAME may point to a host outside the lab, so resolve the target and check scope.

### Avoid search-domain interference

```bash
gobuster dns -do lab.local -w subdomains.txt --no-fqdn -t 20
```

Purpose: prevent the system's configured search domains from being appended, which otherwise changes what is queried and slows the run.

### Quiet output for automation

```bash
gobuster dns -do lab.local -w subdomains.txt -r 192.168.56.53:53 -q -o lab_dns.txt
```

Purpose: produce clean output for parsing. See [[Automation-Gobuster]].

## Wildcard detection

A wildcard DNS record such as `*.lab.local` resolves every candidate name to the same address. Without detection, a brute-force run reports every word as found and the result is useless.

Gobuster performs a wildcard check automatically by querying random names. If random names resolve, it warns the user. The tester must then compare candidate answers against the wildcard baseline: a candidate that resolves to the same address as the random names is likely a wildcard artefact, while a different address is meaningful. Some cases require manual review because a real host can legitimately share an address with a wildcard.

Verify with a direct query:

```bash
dig A randomname12345.lab.local @192.168.56.53 +short
dig A dev.lab.local @192.168.56.53 +short
```

If both return the same address, the wildcard is active and the second result needs interpretation. Record the baseline address in your notes.

## Verification of results

Confirm each discovered name with an authoritative or local resolver:

```bash
dig A www.lab.local @192.168.56.53 +short
getent hosts www.lab.local
```

`dig` queries the chosen server directly; `getent` uses the system resolver. Agreement gives confidence. Then check the address against the authorized range before any further action. A name that resolves to a public address is out of scope unless explicitly included.

If a name is also a virtual host, confirm with an HTTP request:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: dev.lab.local' http://192.168.56.10/
```

See [[Virtual-Host-Enumeration]].

## Security analysis and authorized use

DNS mode generates a burst of queries from one source, visible in resolver logs and to authoritative servers. Wildcard-heavy zones produce many NXDOMAIN or identical responses. Query rate can be limited by the resolver, which produces timeouts that look like network failures.

> [!warning]+ Authorized use only
>
> Enumerate only domains you own or have explicit written permission to test, using a lab name server on a private range such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16. Never brute-force public domains you do not control and never target third-party resolvers with high query volumes. Use synthetic names and dummy records.

> [!important+] Verify scope before scanning
>
> A discovered name is not automatically in scope. Resolve it, compare the address with the written scope statement, and stop if it falls outside. This prevents accidental scanning of shared or public infrastructure.

## Common errors and troubleshooting

If every word appears found, suspect a wildcard and check a random name. If no names are found, the domain may be wrong, the resolver may be unreachable, or the wordlist may be unsuitable. If queries time out, lower `-t` and raise `--timeout`. An error about an unknown flag usually means a version difference between `-do` and `-d`. A missing CNAME in output means `-c` was not supplied. See [[Troubleshooting-Gobuster]] for the full decision tree.

## Advanced: performance and integration

DNS brute force is dominated by round-trip time, so resolver choice and concurrency matter more than CPU. A resolver on the local lab network tolerates higher thread counts than a remote one. Too many workers produce timeouts and may trigger rate limiting; too few make a large list slow. Start around 10 to 20 workers and adjust based on observed errors.

Integration with scanning is natural. A Python script can read Gobuster's output, resolve each name, filter addresses to the lab range with the `ipaddress` module, and write a target list for Nmap. This enforces scope automatically. Combine DNS results with virtual host results for a fuller application inventory, because a name may exist in one view and not the other. See [[Automation-Gobuster]].

Detection engineering uses the lab resolver's query log. Run the scan, confirm the burst of names, and build an alert on distinct candidate names from one source in a short interval. Test the alert against normal lab queries to measure false positives.

## Summary

Gobuster DNS mode resolves wordlist entries appended to a domain and reports names that answer. Version 3.8 uses `-do`; older versions use `-d`. Key options control the resolver, thread count, IP display, CNAME reporting, search domains, and output. Wildcard detection prevents a catch-all zone from producing a meaningless result, and every discovered name must be resolved and checked against scope before further testing. All enumeration must stay in authorized lab domains. Continue with [[Virtual-Host-Enumeration]].

## DNS message details that affect results

A resolver reply contains a question section and answer, authority, and additional sections. The response code in the header is easy to overlook and important to interpret. NOERROR with an empty answer is the normal negative result. NXDOMAIN means the name does not exist. SERVFAIL indicates that the server failed while resolving, which can produce a burst of apparent negatives during a transient problem. REFUSED means the resolver declined the query.

A brute-force tool that treats every non-answer as absence will misreport names during a SERVFAIL period. When a scan produces an unusual cluster of misses, query one candidate manually with `dig` and read the status line. If it says SERVFAIL, wait and repeat rather than recording a clean negative result.

CNAME chains are another source of confusion. A candidate may return an alias rather than an address, and the final address may be outside the authorized range. Resolve the chain to its end and check scope there. A name that aliases into shared cloud infrastructure is out of scope even though the queried name is in the lab domain.

## Resolver selection and its consequences

The `-r` option chooses the resolver. A local lab name server gives authoritative answers for the lab zone and is visible in its query log, which is useful for detection exercises. A public resolver gives cached answers and hides which authoritative server supplied them. In a lab, always use the lab resolver so results and logs can be correlated.

Some resolvers apply rate limiting or return synthetic answers for unknown names, which produces wildcard-like results. Test the resolver with random names before a large scan. Note that UDP is the default transport; version 3.7 added support for TCP on DNS servers, which matters when responses are large or a network filters UDP.

The `--no-fqdn` option prevents the system search domains from being appended to queries. Without it, a short candidate may be queried with several suffixes, generating extra traffic and ambiguous results. Use it when the attacking machine has configured search domains, and record the choice.

## Wordlists for DNS mode

DNS mode uses lists of name components, not full host names. SecLists `Discovery/DNS/` contains several sizes. A short list is a good first pass because it lets you check wildcard behaviour and resolver performance quickly. A larger list increases coverage but also query volume and the chance of rate limiting.

Custom lists are often better in a lab where you control the naming convention. Generate combinations with a shell loop:

```bash
for prefix in dev staging admin git; do
  for suffix in api web db; do
    printf '%s-%s\n' "$prefix" "$suffix"
  done
done > lab_subdomains.txt
```

The file contains names such as `dev-api` and `staging-web`, which can be appended to the domain by the scan. Normalise line endings and remove duplicates as described in [[Wordlists]].

## Verification workflow in detail

Every discovered name should pass three checks. First, resolve it with `dig` against the lab server and confirm a positive answer. Second, compare the answer with the wildcard baseline; a name resolving to the wildcard address is likely an artefact. Third, check the final address against the authorized range before any further probing.

A name that passes all three can be used in virtual host discovery or host scanning. Record the name, the address, the resolver, and the timestamp. A CSV with these fields is a convenient intermediate format for a report.

Negative results deserve a note. A scan that found no names means no names were found with that wordlist and resolver at that time. It does not prove the domain has no subdomains. State this in the limitations section so the reader understands the coverage.

## Extended detection and remediation

Resolver logs show a burst of names generated from a common base, often with many NXDOMAIN responses. A defender can alert on the number of distinct queried names from one source in a short interval, and on any AXFR request from a non-secondary address. Response rate limiting on the authoritative server slows brute force, and split-horizon DNS removes internal names from public view.

Verification after remediation is direct. Restrict transfers, repeat the AXFR attempt, and confirm refusal. Add response rate limiting, repeat the brute force, and observe slower or truncated responses. Remove a wildcard record deliberately in the lab and confirm that random names now return NXDOMAIN, which makes subsequent brute-force results meaningful.

## Advanced integration and automation

DNS results feed a name-driven workflow. Resolve each name, filter addresses to the lab range with the `ipaddress` module, and feed the survivors into host discovery or vhost enumeration. This ordering prevents accidental probing of shared or public addresses discovered through CNAME chains. [[Automation-Gobuster]] describes the same pattern in more detail.

Detection engineering can replay a saved list of candidate names against the lab resolver and measure whether an alert fires. Planting a canary name that should never be queried is a reliable test: if the canary appears in logs, a scan occurred. Comparing queries with and without rate limiting shows how a control changes the observable pattern.

## Common mistakes extended

Using version 2 syntax for the domain flag is common. Ignoring wildcards produces meaningless results. Trusting a CNAME target without scope checking risks probing shared infrastructure. Treating SERVFAIL as absence misreads a server error. Omitting IPv6 queries misses names with only AAAA records. Using a public resolver in a lab prevents log correlation.

## Evidence to keep

A DNS scan is reproducible only when the resolver, domain, wordlist, and wildcard baseline are recorded. Keep the raw output, the resolver address, the tool version, the domain flag used (`-do` or `-d`), the wordlist hash, the thread count, and the timestamp. Record the random names queried for the wildcard check and the address they returned.

A small manifest:

```text
tool: gobuster 3.x
mode: dns
domain: lab.local
resolver: 192.168.56.53:53
wordlist: subdomains-top1million-5000.txt sha256:<hash>
wildcard baseline: random12345.lab.local -> 192.168.56.10
threads: 20
```

Purpose: preserve the conditions that produced each name. Values are illustrative.

## When DNS enumeration stops being useful

Brute force finds only names in the wordlist. If the first pass yields nothing, a larger list may help, but a zone transfer or a certificate transparency source may be more effective where authorized. In a lab where you control the server, a transfer attempt is the fastest way to see the full zone, and it also verifies that transfer restrictions work.

A wildcard zone limits what brute force can prove. If random names all resolve, the results must be compared against the baseline. When no candidate differs from the wildcard address, report that enumeration was inconclusive rather than claiming no subdomains exist.

## Defensive use in the lab

The lab name server is both a target and a sensor. Enable query logging, run the scan, and confirm that the burst of names appears. Build an alert on the number of distinct candidate names from one source in a short interval. Plant a canary name that should never be queried and confirm that the alert fires if it is. Test the rule against ordinary DNS traffic to measure false positives.

After restricting transfers and enabling rate limiting, repeat the scan and compare the logs. The observable pattern should change. This before-and-after comparison is the evidence that a control works, and it belongs beside the enumeration results in the report.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [SecLists DNS wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS) — Daniel Miessler and contributors, current. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1590: Gather Victim Network Information](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
