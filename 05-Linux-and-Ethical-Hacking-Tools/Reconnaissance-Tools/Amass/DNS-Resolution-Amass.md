---
title: DNS Resolution in Amass
aliases:
  - Amass DNS
  - Amass Resolvers
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - dns
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Resolution in Amass

> [!info]+ Key idea
>
> Amass's DNS resolution subsystem turns candidate names into confirmed facts by querying configurable resolvers, following alias chains, detecting wildcard zones, and grouping addresses into networks, all with retries and rate limits that keep a large enumeration both accurate and controlled.

## Why resolution is a subsystem, not a lookup

A beginner often imagines DNS resolution as a single question and answer: ask for `www.example.com`, get `192.0.2.10`. Real reconnaissance is messier. A name may be a CNAME alias pointing to another name, which must then be resolved. A zone may answer every query with an address because of a wildcard configuration, making brute-force results meaningless. A resolver may time out, return a stale answer, or refuse recursive queries. A run may generate thousands of candidate names, requiring concurrent queries and careful rate control.

Amass treats resolution as a full subsystem with its own configuration and logic. This note explains that logic: which resolver types exist, how queries are scheduled, how wildcards are detected, how results are interpreted, and how to tune and troubleshoot the process. Foundational DNS theory lives in `01-Networking-Fundamentals/`; this note covers only the Amass-specific behavior.

## Resolver types and trust

A resolver is a DNS server that answers queries on your behalf. Amass can use several kinds. The system resolver is whatever your operating system is configured to use, read from `/etc/resolv.conf` on Linux. Public resolvers such as Cloudflare's `1.1.1.1` or Google's `8.8.8.8` are convenient and fast. Your own lab resolver is ideal for learning because you see both the queries and the answers. Authoritative name servers for the target can be queried directly, which gives the most current answer for a zone but is the noisiest option from the target's perspective.

Trust matters. A resolver you do not control can log your queries, return manipulated answers, or rate-limit you. For sensitive work, run your own resolver or use one you trust. In a lab, a local resolver on `192.168.56.0/24` gives you full visibility. Amass accepts a list of resolver addresses, usually through a configuration option or a resolvers file, so you can mix several and let the engine distribute queries.

> [!note]+ Why not always query the target's name server directly
>
> Asking the authoritative name server gives authoritative answers, but every query is a packet the target can log. Recursive resolvers cache answers and absorb much of the query volume, so using trusted recursive resolvers is quieter and usually faster for bulk work.

## Supplying resolvers

Amass lets you provide resolvers through configuration. The exact flag or key changes between versions, so verify with `amass enum -h` and the version-specific documentation. A common pattern is a file containing one resolver IP address per line:

```text
192.168.56.10
1.1.1.1
8.8.8.8
```

This illustrative file lists a lab resolver first, followed by two public resolvers. The engine treats the entries as a pool. Avoid listing so many resolvers that you lose track of which ones are reliable; a short, trusted list is better than a long, random one.

```bash
amass enum -d lab.example -r /etc/amass-resolvers.txt -o /tmp/amass-resolved.txt
```

Purpose: run enumeration using a custom resolver list. Syntax: `amass enum -d <domain> -r <resolver-file> -o <file>`, assuming the `-r` flag in your build. Required privileges: none. Expected output: names in the output file; progress and resolver errors on standard error. Practical example: point `-r` at your lab resolver so you can inspect its query log. Common errors: a malformed file, unreachable resolver, or a resolver that refuses recursion. Security implications: queries go to the listed resolvers, so choose them deliberately. Verification: query the same name with `dig @192.168.56.10 name` and compare.

Always confirm the flag name in your installed version; some releases use a configuration key instead of a command-line flag for resolvers.

## What the engine queries

For each candidate name, resolution looks for several record types. A records return IPv4 addresses; AAAA records return IPv6 addresses. CNAME records alias a name to another name, so the engine follows the chain until it reaches a name with an address or a dead end. MX records identify mail exchangers, which can reveal mail infrastructure. NS records identify name servers and help map delegation. TXT records sometimes carry verification tokens and other text, though Amass's primary interest is names and addresses.

The process is iterative. Resolving one name may reveal another name through a CNAME or an MX record, which is then added to the work queue. This cascading behavior, introduced in [[Amass-Architecture]], is why a small seed can expand into a sizeable graph.

## Wildcard detection

A wildcard DNS record uses an asterisk label so that any unmatched name in a zone resolves to a fixed address. For example, if `*.example.com` points to `192.0.2.10`, then `anything.example.com` and `randomstring.example.com` both resolve. This is a legitimate configuration used for catch-all hosting, but it is poison for subdomain enumeration because brute forcing would report every guessed name as a discovery.

Amass probes for wildcards by querying names that are extremely unlikely to exist and observing whether answers come back. If arbitrary names resolve, the engine records the pattern and discounts results that match it. The practical implication for an analyst is that a large number of "discovered" subdomains in a wildcard zone may be artifacts. Sanity-check with a random name:

```bash
dig +short this-name-should-not-exist-7f3a.lab.example
```

If this returns an address, the zone likely has a wildcard. In that case, treat resolution results with skepticism and rely on other evidence, such as certificates, to distinguish real names. Note that DNSSEC-signed zones and NXDOMAIN-based wildcards behave differently; wildcard handling is heuristic, not perfect.

## CNAME chains and canonical names

When a name is an alias, the CNAME record points to a canonical name. For instance, `docs.lab.example` might be a CNAME to `hosting.provider.example`. Resolving it correctly requires following the chain. Amass records both the original name and the canonical target, because the relationship is informative: it shows that an asset depends on external infrastructure. A chain that ends at a cloud provider's hostname tells you where the service is hosted, which helps scope further testing and understand shared risk.

Long or looping CNAME chains are handled with limits so the engine cannot spin forever. A loop is a configuration error in which names point to each other; Amass will eventually stop and record the anomaly rather than hang.

## From addresses to networks and ASNs

Resolution does not stop at an IP address. Amass groups addresses into networks and may consult registration data to identify the autonomous system and the organization responsible. This bridges DNS discovery and network intelligence. If two subdomains resolve to addresses in the same small network block, they likely share infrastructure. If that block is registered to a cloud provider, you learn that both services are hosted there rather than on premises.

This network enrichment is where WHOIS and RDAP become relevant to Amass. The Whois path explains how registration data is structured and retrieved: see [[IP-WHOIS]] and [[ASN-Information]]. The resulting relationships are stored in the graph and visualized as described in [[Asset-Relationships]].

## Concurrency, retries, and rate control

Resolution workers pull candidate names from a queue and query the resolver pool concurrently. Concurrency is what makes large enumerations feasible, but it must be bounded. Too many simultaneous queries can exhaust file descriptors, overwhelm a resolver, or trigger rate limits that cause false negatives. Amass exposes limits on DNS query volume and timing; the exact option names differ by version, so check help before relying on a specific flag.

Retries handle transient failures. A query that times out once may succeed on a second attempt. Amass typically retries a small number of times before marking a name as unresolved. This improves reliability but adds load, which is another reason to keep concurrency moderate.

A useful tuning loop is: start with default or low concurrency, run against a known lab zone, measure completion time and error rate from verbose output, then adjust one setting at a time. If error rates climb as you raise concurrency, you have found the practical ceiling for your system and resolver.

## Interpreting resolution results

A resolved name is a strong finding: at the time of the query, a resolver returned an address. Record the address, the record type, and the timestamp. A name that does not resolve may still be real but temporarily down, hidden behind split-horizon DNS (where internal and external users get different answers), or waiting for DNS propagation. Do not treat a negative as permanent.

Split-horizon DNS deserves special mention. An organization may expose only a subset of its names externally; internal names resolve only on the corporate network. Amass, running outside, cannot see those internal names. This is a fundamental limitation, not a bug, and it is one reason reconnaissance results never equal a full asset inventory.

## Security and detection considerations

Every active resolution query can be logged. Recursive resolvers see the queried name and the client address. Authoritative name servers see the query if it is not answered from cache. A spike in queries for nonexistent names is a recognizable pattern in DNS logs, which is why aggressive brute forcing is noisy. In authorized work, keep rates reasonable and coordinate with the target's team. In a lab, capture resolver logs to see exactly what your enumeration looks like from the defender's side; this is an excellent detection-engineering exercise.

On your own machine, resolver choice affects confidentiality. A resolver operated by an untrusted party learns which domains you investigate. For sensitive assessments, prefer a resolver you control or one operated by an organization you trust.

## Troubleshooting resolution

If every name appears unresolved, first verify basic DNS connectivity from the shell with `dig` or `resolvectl`. Confirm that the resolver list is reachable and allows recursion. If only some sources produce unresolved names, the issue may be that those sources reported stale or fictional names. If results include obviously fake names, suspect a wildcard zone and check with a random-name query. If the run slows dramatically, a resolver may be timing out; remove it from the pool. Verbose mode reveals which resolver and which query stage is failing. Broader diagnostics are collected in [[Troubleshooting-Amass]].

## Automation considerations

Scripts that drive Amass should treat resolution as a point-in-time operation and store timestamps with results. When monitoring over time, compare resolved addresses as well as names; an address change for an existing subdomain can be as important as a new subdomain. Because resolution is active, scheduled jobs need explicit scope checks and rate control. Patterns for this are in [[Automation-Amass]].

## Limitations

Resolution cannot discover names that are never queried or reported by a source. It cannot see names that exist only in private DNS. It cannot confirm that a service is listening on the resolved address. It is affected by caching, which can delay the appearance of new records and the disappearance of old ones. Wildcard zones, split-horizon DNS, and DNSSEC behaviors all introduce edge cases that heuristics handle imperfectly. The analyst's job is to combine resolution evidence with other sources and to state confidence honestly.

## Summary

DNS resolution is the part of Amass that converts candidate names into confirmed, timestamped observations. It uses configurable resolvers, follows alias chains, detects wildcard zones, enriches addresses with network and registration context, and balances concurrency against reliability. It is active, so it requires authorization and restraint, and it is incomplete by nature because private and unqueried names remain invisible. Understanding this subsystem lets you tune runs, interpret surprising results, and explain exactly what a resolution finding does and does not prove.

## Worked example: diagnosing a wildcard zone

Wildcard DNS is the most common reason a resolution run produces implausible results. This exercise shows how to diagnose it systematically against a domain you control.

First establish a baseline by resolving a name you know exists:

```bash
dig +short www.lab.example @192.168.56.10
```

Suppose this returns `192.0.2.10`. Next query a name you are confident does not exist:

```bash
dig +short definitely-not-real-93kd.lab.example. @192.168.56.10
```

The trailing dot prevents the resolver from appending a search domain. If this also returns an address, the zone has a wildcard record. If it returns no answer, the zone does not, and a large set of resolved names may be genuine.

Now run the Amass enumeration with verbose output and compare the result list with your own zone file. If Amass reports dozens of names that are absent from your zone file, its wildcard detection may not have caught the pattern, or the names may be coming from a source rather than resolution. Check the evidence in the JSON export to tell the two apart. A name sourced from a certificate is not a wildcard artifact even if the zone also uses a wildcard.

The remediation in your own zone, if the wildcard is unintended, is to remove the asterisk record. From the reconnaissance side, the mitigation is procedural: note the wildcard in your report, discard resolution-only findings that match it, and rely on independent evidence for the names you keep.

## Resolver behaviour and cache effects

DNS answers are influenced by caching. A newly created record may not appear immediately because a resolver holds an older negative answer, and a deleted record may persist in caches after removal. This affects both validation and troubleshooting. When a result surprises you, query a second resolver and compare. If they disagree, caching or split-horizon configuration is the likely cause.

Time to live, usually shortened to TTL, is the value that tells resolvers how long to cache a record. A low TTL makes changes propagate quickly but increases query load; a high TTL reduces load but slows convergence. When you control a lab zone, setting a low TTL before an exercise makes results easier to interpret. This is a small operational detail that saves a lot of confusion.

## Common mistakes and misconceptions

One mistake is treating the system resolver as neutral. It may be operated by an internet service provider or a cloud platform, and it sees every name you ask about. For sensitive work, choose a resolver you trust or operate yourself.

Another misconception is that following a CNAME to an external hostname expands your authorization. It does not. The alias reveals a dependency, but the external host remains out of scope unless separately authorized. Record the relationship and stop there.

A third mistake is raising concurrency to make a slow run finish. If the resolver is the bottleneck, more concurrent queries make timeouts worse. Measure error rates in verbose output and adjust conservatively.

## Knowledge check

1. What are the main record types used during resolution? Answer: A, AAAA, CNAME, MX, and NS, among others.
2. How do you test for a wildcard record? Answer: query an unlikely random name and see whether it still resolves.
3. What does a CNAME chain reveal? Answer: that a name is an alias and which canonical host it depends on.
4. Why can two resolvers give different answers? Answer: caching differences and split-horizon DNS configurations.
5. What does a negative answer mean? Answer: no external observation at that time, not proof of absence.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, November 1987. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [RFC 1912: Common DNS Operational and Configuration Errors](https://www.rfc-editor.org/rfc/rfc1912) — IETF, February 1996. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
