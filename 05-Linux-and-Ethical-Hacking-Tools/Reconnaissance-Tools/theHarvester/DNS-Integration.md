---
title: DNS Integration in theHarvester
aliases:
  - theHarvester DNS Resolution
  - theHarvester DNS Options
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - theharvester
  - dns
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Integration in theHarvester

> [!info]+ Key idea
>
> DNS integration in theHarvester lets you resolve discovered hostnames, choose a resolver, and in some versions perform DNS-based expansion, turning published name candidates into current, address-backed observations while adding active traffic that requires authorization.

## Two kinds of DNS involvement

DNS appears in theHarvester in two distinct ways. In passive collection, DNS-oriented source modules read records from third-party databases; the query goes to a provider, not to the target's infrastructure, so the target never sees it. In active enrichment, the tool sends queries to DNS resolvers to check which discovered names currently resolve. This note focuses on the second kind: live DNS integration with discovered hostnames. The boundary between passive and active is the same one used throughout this module and is defined precisely in [[Passive-Enumeration]] and [[Active-Enumeration]] in the Amass path.

Why add live DNS at all? Because public sources can be stale. A certificate may reference a host that was decommissioned. A search snippet may mention a name from years ago. A DNS query answered now tells you whether the name exists in external DNS today. That confirmation turns a weak lead into a stronger finding, provided you understand what it does and does not prove.

## What a DNS query proves

When a resolver returns an A or AAAA record for a hostname, it proves that, at that moment, the name mapped to an address in the view of that resolver. It does not prove that a service is listening at that address. A host may be offline, firewalled, or serving nothing on the port you care about. It does not prove the name is permanent; DNS changes. It does not reveal names that exist only in private, split-horizon DNS, where internal and external users get different answers.

A negative answer is equally limited. A name that does not resolve now may have resolved last week, may be temporarily unavailable, or may exist only internally. Treat negative results as "not observed in external DNS at this time," not "does not exist."

```mermaid
flowchart TD
    H["Discovered hostname"] --> R{"Resolve enabled?"}
    R -->|"no"| P["Published evidence only"]
    R -->|"yes"| Q["Query chosen resolver"]
    Q --> A{"Address returned?"}
    A -->|"yes"| C["Current external DNS observation"]
    A -->|"no"| N["No external observation now"]
```

The flowchart shows how a hostname becomes either a published-only finding or a DNS-confirmed observation, with a negative branch that must be interpreted carefully. The decision to enable resolution is an authorization decision as much as a technical one.

## Resolver selection

If your version exposes a resolver option, you can choose which DNS server answers the queries. The default is usually the system resolver configured in the operating system. Alternatives include public resolvers and a resolver you operate in your lab.

For learning, a local resolver on a private network such as `192.168.56.0/24` is ideal because you can inspect its query log and see exactly what the tool asks. For sensitive work, a resolver you control or trust avoids leaking the list of domains you investigate to an unrelated party. Public resolvers are convenient but log queries, and aggressive use can trigger rate limits.

The exact flag for resolver selection changes across versions. Check `theHarvester -h` for the current option; older guides reference a DNS-server flag that may have been renamed. The principle is stable: name a resolver you trust, and keep its address handy for cross-checking with `dig`.

## DNS-based expansion

Some older versions of the tool documented a DNS brute-force feature that tested a wordlist of labels against the target zone, and a related option for trying common top-level domains. In current 4.x releases, the exact availability and naming of these features has changed; do not assume an older flag exists. Always confirm against installed help.

Where such a feature exists, it is the noisiest DNS operation because it sends many queries, mostly for names that do not exist. It generates NXDOMAIN responses that can be conspicuous in logs. Use it only with explicit authorization, with a small targeted wordlist, and at a modest rate. For serious brute-force and permutation work, Amass is the better tool because it offers wildcard detection, resolver pooling, and graph-based result handling; see [[Subdomain-Discovery]] in the Amass path.

## Wildcards and false confirmations

A wildcard DNS record makes any unmatched name resolve to a fixed address. If the authorized zone uses a wildcard, a resolution pass can confirm dozens of names that were never real. Before trusting a large set of resolved hosts, query a deliberately random name:

```bash
dig +short unlikely-name-4f9c.lab.example
```

Purpose: test for a wildcard DNS configuration. Syntax: `dig +short <random-name>.<domain>`. Required privileges: none. Expected output: an address if a wildcard exists, or no answer if it does not. Common errors: a resolver that returns a search-domain-expanded answer instead of a real wildcard; add a trailing dot to the name to avoid that. Security implications: the query goes to DNS infrastructure for the domain, so use an authorized domain. Verification: repeat with a second random name.

If a wildcard is present, prefer certificate and search evidence to distinguish genuine names, and note the limitation in your report. Amass has dedicated wildcard detection that may handle this more gracefully.

## Running a resolution-enabled collection

Assuming your version exposes a resolve option, a representative command is:

```bash
theHarvester -d lab.example -l 100 -b all -f /tmp/harvest-resolved
```

Add the resolution flag shown in `theHarvester -h` only after confirming active authorization. Purpose: collect public-source findings and resolve them through DNS. Required privileges: none. Expected output: findings plus resolution results in the report. Common errors: an unrecognized flag, resolver timeouts, and apparent floods of names in wildcard zones. Security implications: queries reach DNS infrastructure associated with the target or its provider. Verification: compare a resolved name with `dig` using the same resolver. Because flag names differ by release, the exact command must come from your installed help output rather than this illustrative example.

## Interpreting combined results

A report that mixes published and resolved evidence needs careful reading. Create categories in your notes: names published and resolved, names published but not resolving, and names inferred or guessed. The first category is the strongest for asset inventory. The second may be historic or internal. The third is weakest and should be labelled as a guess.

Record the resolver and time for any resolution results. Because DNS is dynamic, a result is a snapshot. If you repeat the run later, differences may reflect DNS changes rather than changes in the tool or sources.

## Security, detection, and authorization

Live DNS resolution is active. The authoritative name servers for the zone may see the queries, and recursive resolvers see them too. A defender can detect aggressive enumeration as a spike in DNS queries, especially negative ones, from a small number of sources. Keep volume modest and coordinate with the target team in a real assessment.

In a lab, capture your resolver's logs while running a resolution-enabled collection. Seeing the query pattern from the defender's perspective is one of the best ways to understand why active enumeration is treated differently from passive collection. This also supports detection engineering: you learn what a noisy recon signature looks like so you can recognize it in your own environment.

## Troubleshooting DNS integration

If resolution produces no answers, verify DNS connectivity from the shell with `dig` first. Confirm the chosen resolver allows recursion and is reachable. If only some names resolve, that may simply reflect reality. If everything resolves, suspect a wildcard. If the run slows sharply, the resolver may be overloaded or the concurrency too high; reduce limits or choose a different resolver. If a flag is rejected, check your version's help because DNS options have changed across releases. Additional diagnostics are in [[Troubleshooting-Harvester]].

## Performance considerations

Resolution adds one or more DNS queries per discovered hostname, so run time grows with the candidate set. A resolver you control and that is near your lab will be faster than a distant public one. Watch for rate limiting on public resolvers and for local resource limits under large candidate sets. Start with a modest result limit and expand gradually. If you only need published evidence, skip resolution entirely; that keeps the run fully passive and much faster.

## Summary

DNS integration in theHarvester validates discovered hostnames by querying resolvers, converting published candidates into current external-DNS observations. It helps separate stale references from live names but does not prove service availability, cannot see private DNS, and is active, so it requires authorization. Choose a trusted resolver, check for wildcards before trusting large result sets, distinguish published from resolved evidence in your notes, and confirm exact flags against your installed version. For deeper DNS analysis and brute force, use Amass.

## Worked example: validating with a lab resolver

This exercise shows how to use a resolver you control to understand both the results and the traffic they generate. Suppose you operate a recursive resolver at `192.168.56.10` and own `lab.example`. You enable resolution in a theHarvester run after confirming active authorization.

Before the run, note the resolver's current log size. Then perform the collection with the resolver option your version supports, confirming the flag with help:

```bash
theHarvester -d lab.example -l 100 -b all -f /tmp/harvest-resolved.json
```

After the run, inspect the resolver log. You should see queries for the discovered hostnames. If the tool issued many more queries than the number of hostnames, that may reflect CNAME following, retries, or additional DNS-based modules. Understanding this count helps you explain the activity in a report and to the owner of the network.

Now cross-check a few results directly:

```bash
dig +short dev.lab.example @192.168.56.10
dig +short random-check-7b2c.lab.example. @192.168.56.10
```

Purpose: verify one finding and test for wildcards. The trailing dot on the random name prevents search-domain expansion. Expected output: an address for the real name, and either no answer or an address for the random name. If the random name resolves, your zone uses a wildcard and you must discount resolution-only findings.

Record the resolver address and time with each result. A finding from this run is a statement about external DNS as seen from that resolver at that moment, which is precise and defensible. If you repeat the run next week, differences may reflect DNS changes rather than tool problems.

The defensive lesson is equally valuable. The resolver log shows the signature of enumeration: a burst of queries for many names, most of them from a single client. A detection engineer can use that pattern as a starting point for alerting, while remembering that legitimate tools and misconfigured clients produce similar traffic.

## Resolution versus registration data

It is easy to conflate live DNS answers with registration records. They are separate sources. Registration data says what was submitted to the registry; live DNS says what the authoritative servers currently return. A name server listed in registration data may not be serving, and a live name server may not be the one registered. When the two disagree, record both and investigate rather than picking one. For the registration side of name servers, see [[Nameservers]].

## Common mistakes and misconceptions

A frequent mistake is treating a negative DNS answer as proof that a host was deleted. Internal views, caching, and temporary outages produce negatives without absence. Say "not observed in external DNS at this time."

Another misconception is that enabling resolution is a neutral technical choice. It is an authorization decision, because queries reach infrastructure associated with the target. Keep the option disabled until scope is confirmed.

A third mistake is assuming the default resolver is trustworthy. It may log your queries and may return answers influenced by its location. Choose deliberately and record the choice.

## Knowledge check

1. What does live resolution add to a published finding? Answer: a current observation that the name mapped to an address.
2. Why check for wildcards? Answer: to avoid treating wildcard artifacts as real discoveries.
3. What is split-horizon DNS? Answer: a configuration where internal and external users receive different answers.
4. Why record the resolver used? Answer: answers and logging depend on it, and results are point-in-time.
5. Is resolution passive? Answer: no; it is active and requires authorization.

## Key terms

Resolver: a DNS server that answers queries on behalf of clients.
Recursion: resolver behaviour where the server performs the full lookup chain for a client.
A record: a DNS record mapping a name to an IPv4 address.
AAAA record: a DNS record mapping a name to an IPv6 address.
CNAME: an alias record pointing one name to another.
PTR record: a pointer used in reverse DNS to map an address to a name.
Wildcard: a DNS record that answers for any unmatched name in a zone.
Split-horizon DNS: a configuration giving different answers to internal and external clients.
TTL: the time a resolver may cache a record before refreshing it.
Authoritative server: the server that holds the actual records for a zone.

## Study notes

DNS integration changes the kind of statement you can make. Published evidence says a source mentioned a name; a resolution answer says a resolver returned an address at a moment in time. Both are useful, but they are not interchangeable. Choose a resolver deliberately, check for wildcards before trusting bulk results, and record the resolver and timestamp with every answer. The active nature of resolution is also a authorization boundary, not merely a technical setting.

## Quick reference: DNS decisions

The following questions help you decide how to handle DNS in a given run. Each answer has consequences for both evidence quality and authorization.

Should resolution be enabled? Only when you have active authorization and a specific question that a published observation cannot answer. Otherwise keep the run passive.

Which resolver should you use? One you trust or operate, chosen deliberately and recorded with the results. A local lab resolver gives you logs for verification and detection practice.

Was a wildcard checked? Do this before trusting any bulk set of resolved names. A single random-name query is enough to reveal the pattern.

Are you distinguishing evidence types? A published name and a resolved name are different findings. Write them separately with their sources and timestamps.

What does a negative mean? No external observation at that time, not proof of absence. Internal views and caching produce negatives without deletion.

Is the follow-up authorized? A DNS answer reveals an address but not a service. Port and service discovery require their own scope and tools.

Keeping these six questions in front of you prevents the most common interpretation errors. They also make your notes consistent between runs, which matters when you compare results over time or hand them to another analyst.

## References

- [theHarvester Documentation](https://theharvester.readthedocs.io/en/latest/) — theHarvester contributors, current. Accessed 2026-11-25.
- [theHarvester Source Repository](https://github.com/laramies/theHarvester) — theHarvester contributors, version 4.11.1, 2026-06-03. Accessed 2026-11-25.
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, November 1987. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [dig(1) manual page](https://linux.die.net/man/1/dig) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning (T1595)](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
