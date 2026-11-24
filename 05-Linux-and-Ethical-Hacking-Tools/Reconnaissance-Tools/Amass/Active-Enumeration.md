---
title: Active Enumeration with Amass
aliases:
  - Amass Active Mode
  - Active Reconnaissance Amass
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

# Active Enumeration with Amass

> [!info]+ Key idea
>
> Active enumeration in Amass sends queries that reach the target or its authoritative DNS infrastructure to confirm which discovered names actually resolve, to test zones for misconfiguration such as zone transfers, and to expand the asset graph through direct observation, with the noise and authorization requirements that implies.

> [!warning]+ Authorized use only
>
> Active enumeration generates traffic that the target can log. Run it only against domains you own or for which you hold explicit written authorization, such as a lab domain like `lab.example` or a prepared assessment scope. Never run active enumeration against third-party domains discovered during a passive pass.

## What makes enumeration active

The boundary between passive and active collection is who receives the packet. In active enumeration, Amass sends queries to infrastructure controlled by the target. The most common active operation is a DNS lookup sent to the authoritative name server for the domain. When Amass asks "does `dev.example.com` exist?", that question lands on the name server that the organization operates or pays to operate. The query and its result appear in resolver logs.

Active enumeration also includes attempts at DNS zone transfer (AXFR, a DNS operation that, if misconfigured, can hand over a complete copy of a zone file listing every host), queries to reverse DNS zones, and in some configurations direct connections to discovered hosts to check for live services. Each of these touches the target and therefore requires permission.

The purpose of going active is confirmation and expansion. Passive sources tell you what has been recorded; active queries tell you what is true right now. A subdomain in a certificate log may be long gone. A DNS query settles the question. Conversely, active techniques such as brute-force guessing can reveal names that never appeared in any public record, because you are asking the name server directly.

## Where active sits in the workflow

A responsible engagement moves in stages. Passively collect a candidate list first ([[Passive-Enumeration]]). Review and filter it against scope. Only then, with active authorization in hand, confirm and expand. Starting with active techniques wastes time on stale leads and creates noise before you know what matters.

The active stage itself has a logical order. Begin with validation of names you already have. Then expand with controlled guessing if the scope allows. Then investigate network-level relationships such as reverse DNS and shared infrastructure. At every stage, record what you did so the assessment is reproducible.

```mermaid
flowchart TD
    P["Passive candidate list"] --> F["Filter to authorized scope"]
    F --> V["Validate names by DNS"]
    V --> E["Expand with controlled guessing"]
    E --> R["Reverse DNS and network checks"]
    R --> G["Updated asset graph"]
```

The diagram shows that active work consumes a filtered passive list rather than starting from nothing. Filtering before validating is what keeps you from accidentally probing an out-of-scope domain that a shared certificate pulled into your results.

## DNS validation of discovered names

The core active operation is resolution. For each candidate name, Amass issues DNS queries to configured resolvers and records the answers. The relevant record types include A records (mapping a name to an IPv4 address), AAAA records (mapping a name to an IPv6 address), CNAME records (aliasing one name to another), and MX records (identifying mail servers). A positive answer with an address means the name currently resolves. A negative answer means it does not, at least at that moment.

Amass does not treat a single negative answer as proof of absence. DNS is distributed and sometimes inconsistent, so a name may resolve through one resolver and not another. The resolution engine, described in [[DNS-Resolution-Amass]], handles retries, follows CNAME chains, and detects wildcard behavior. Wildcard detection is especially important: if a zone is configured so that any queried name returns an address, naive brute forcing would generate thousands of false positives. Amass probes for this pattern and discounts results that match it.

A simple validation run against an authorized domain looks like this, assuming your version supports the active emphasis flags shown:

```bash
amass enum -d lab.example -o /tmp/amass-active.txt
```

Purpose: run full enumeration including active DNS work against `lab.example`. Syntax: `amass enum -d <domain> -o <file>`. Required privileges: none, but outbound DNS must be allowed through any local firewall. Expected output: progress lines on standard error and resolved names in the output file. Practical example: a lab domain you control whose authoritative zone you can inspect to verify results. Common errors: timeouts if resolvers are unreachable, or unexpectedly large result sets in a wildcard zone. Security implications: queries reach the target's name servers and may be logged. Verification: compare a few names with `dig` and check your own zone file. When unsure whether a flag exists in your build, run `amass enum -h` and follow that output over any tutorial.

## Zone transfer attempts

A DNS zone transfer is a replication mechanism: secondary name servers use it to pull a complete copy of a zone from a primary server. If a name server is misconfigured to allow transfers to any requester, an outsider can obtain a full listing of the zone, including hosts that were never guessed or published. This is a classic information-disclosure finding.

Amass and related tools can attempt a zone transfer as part of active enumeration. The attempt is a direct connection to the target's name server and is unambiguously active. It should only be performed with authorization. A successful transfer is highly valuable because it replaces guessing with a complete answer; a failed transfer is the expected, secure outcome and tells you the server is configured properly.

From a defensive perspective, the remediation is straightforward: restrict zone transfers to authorized secondary servers only. Testing this in your own lab is a good exercise because you control both sides. Document the attempt, the response, and the configuration change that fixes it.

## Brute-force expansion

When public sources and zone transfers do not reveal enough, active enumeration can guess subdomain names by testing a wordlist against the zone. If `admin.lab.example` resolves, it exists. This is described in detail in [[Subdomain-Discovery]], including wordlist selection, permutation strategies, and wildcard handling. The key point here is that brute forcing is the noisiest form of active enumeration: it generates a large volume of negative DNS queries in a short period, which can be conspicuous in logs and can burden the target's resolver. Keep rates conservative, especially in shared or production environments.

## Reverse DNS and network expansion

Once addresses are known, Amass can query reverse DNS to find names associated with those addresses. Reverse DNS uses special zones such as `in-addr.arpa` for IPv4 and `ip6.arpa` for IPv6. A pointer record (PTR) in those zones maps an address back to a name. Finding a name this way can reveal assets that share infrastructure with the target. It also connects the domain side of the graph to the network side, which is the essence of [[Asset-Relationships]].

Network expansion may also involve querying registration data for the IP block containing an address, which is WHOIS or RDAP work covered in the Whois path. That step is typically passive with respect to the target because the query goes to a regional internet registry, but it enriches the active findings.

## Direct service checks

Some Amass configurations and companion tools perform light direct checks against discovered hosts, such as attempting a TCP connection to see whether a port is open. This is the most invasive active operation because the target's application logs will record it. It also overlaps with the scanning phase covered in Module 3. In a learning context, keep Amass focused on name and address discovery and leave port and service scanning to Nmap, where the output is easier to interpret and the lab controls are explicit.

## Interpreting active results

An active result confirms a specific fact at a specific time: this name resolved to that address when queried. Record the time. DNS changes, so a result that is true today may not be true next month. When Amass reports a name that passive sources never mentioned, that is a genuinely new discovery and often a high-value one. When it fails to confirm a passive name, do not simply delete the passive finding; note that it no longer resolves, because a stale but named asset can still matter if it comes back.

Be careful with wildcard zones. If the zone returns an address for arbitrary names, a flood of apparent discoveries is an artifact of configuration, not real hosts. Amass's wildcard detection reduces this, but manual sanity checks matter. Query a clearly random name with `dig`; if it resolves, suspect a wildcard.

## Security and detection considerations

Active enumeration is detectable. Defenders can look for a burst of DNS queries against their zones, especially a high ratio of NXDOMAIN responses to valid ones, queries from a single source over a short window, or unusual query types such as zone transfer requests from unexpected addresses. These signals are not proof of malice, since legitimate tools and misconfigured clients also generate them, but they are useful leads for a detection engineer.

For the analyst, the corresponding good practice is to minimize the signal. Use a small number of trusted resolvers, respect rate limits, and avoid unnecessary brute forcing. In an authorized assessment, coordination with the target's security team can prevent your activity from being mistaken for an attack. In a lab, the point is to observe the effect in your own logs rather than to hide it.

## Performance considerations

Active speed is governed by resolver responsiveness, concurrency settings, and the size of the candidate list. More concurrent queries finish faster but increase the risk of timeouts and rate limiting. A good approach is to start with modest concurrency, measure how long a run takes and how many queries fail, then adjust. Local or trusted recursive resolvers usually outperform a distant public resolver. If you run your own lab resolver, you control both the logs and the performance, which makes it ideal for learning.

Watch for file descriptor exhaustion on large runs. Every concurrent query uses a socket, and an operating system limits how many a process may hold. Symptoms include sudden connection failures after an initially healthy run. Lowering concurrency or raising the process limit with system configuration resolves it; the former is safer on a small VM.

## Troubleshooting active runs

No results from active enumeration usually means one of three things: the resolvers are unreachable, the domain genuinely has no resolvable names, or a wildcard filter is discarding everything. Check connectivity to your resolver first, then test a name you know resolves with `dig`. If that works, inspect the candidate list; an empty or heavily filtered list explains empty output. Verbose mode shows which stage is failing. More detailed diagnostics are in [[Troubleshooting-Amass]].

## Automation and integration

Active enumeration is often the middle stage of an automated pipeline: passive collection produces candidates, active validation filters them, and the confirmed list feeds Nmap or a reporting system. Because active runs are noisy, automation must include rate control and clear scope checks. A script should refuse to run if the domain is not on an approved list. This kind of guardrail is developed in [[Automation-Amass]].

## Limitations

Active enumeration still does not prove service availability. A name may resolve to an address whose host is offline or whose firewall drops all connections. It does not discover assets that have no DNS name at all, such as an IP-only service with no reverse record. It cannot see inside private networks. It is also bounded by authorization: a tool cannot make an out-of-scope asset safe to test. Finally, active results are point-in-time observations, so they need periodic refresh in a changing environment.

## Summary

Active enumeration confirms and expands what passive collection suggests. It works by querying the target's DNS infrastructure, testing for zone-transfer misconfiguration, guessing names from wordlists, and walking reverse DNS and network data. It produces stronger evidence than passive findings but generates detectable traffic and therefore demands explicit authorization, disciplined rate control, and careful interpretation. Use it after a passive pass, validate with independent DNS tools, and feed the confirmed assets into the scanning phase only when scope allows.

## Worked example: validating a lab domain end to end

To see how the active ideas fit together, consider a complete exercise against a domain you control. Suppose you own `lab.example` and have published a zone containing `www`, `dev`, `api`, and a wildcard record that you intentionally created for the test. You also operate a recursive resolver on `192.168.56.10` inside your lab network. You have written authorization from yourself as the owner, and you are capturing resolver logs for later review.

The first step is to run passive collection so you start from evidence rather than guesses:

```bash
amass enum -passive -d lab.example -o /tmp/passive.txt
wc -l /tmp/passive.txt
```

The file may contain a handful of names from your certificate and any public references. Suppose it contains `www.lab.example` and `dev.lab.example`. You review the list and confirm both are in scope. Now you run active validation with your lab resolver:

```bash
amass enum -d lab.example -r /etc/amass-resolvers.txt -o /tmp/active.txt -v
```

Purpose: confirm which candidate names currently resolve using the lab resolver. The resolver file contains `192.168.56.10`. Verbose output shows which stage is working. Expected output: names in the file, with progress on standard error. You then inspect the resolver log and see queries for the seed names plus guessed names, which is the expected signature of active enumeration.

Next you deliberately test the wildcard with a random name:

```bash
dig +short random-8f2a.lab.example @192.168.56.10
```

If this returns an address, your zone has a wildcard, and you should expect Amass's filtering to discard many apparent discoveries. You record that fact and decide to trust only names that also appeared in the passive list or in your own zone file. This cross-check is the practical lesson: active validation is powerful, but a wildcard zone can make it lie.

Finally you compare the two lists:

```bash
comm -13 <(sort /tmp/passive.txt) <(sort /tmp/active.txt)
```

Any name in the active list but not the passive list is a new discovery from guessing or cascading. You verify each with `dig` and add it to your inventory, noting the time and the resolver used. The whole exercise produces a defensible result because every finding has a source and a validation step.

## Common mistakes and misconceptions

One recurring mistake is assuming that active enumeration is simply "better" than passive. It is noisier, slower per name, and requires authorization. It answers a different question: not what has been published, but what currently resolves. A good assessment uses both and keeps them distinct in the report.

A second mistake is treating a DNS answer as proof that a service exists. The answer maps a name to an address; it says nothing about ports or applications. Confusing resolution with service discovery leads to claims you cannot support. Leave that question to Nmap in Module 3.

A third mistake is running active validation before scope is settled. If passive sources surfaced a partner domain through a shared certificate, an unfiltered active run could probe a system you were never authorized to test. Always filter first, as the workflow diagram at the start of this note shows.

A fourth misconception is that negative DNS answers mean a host is gone. Internal DNS views, temporary outages, and cached records all produce negatives without absence. Say "did not resolve in external DNS at the time of the query," not "does not exist."

## Knowledge check

1. What single question distinguishes active from passive reconnaissance? Answer: which system receives the query; if it is the target or its infrastructure, the action is active.
2. Why is a zone transfer attempt considered active? Answer: it is a direct connection to the target's name server.
3. What does a wildcard DNS record do to brute-force results? Answer: it makes arbitrary names resolve, producing false positives unless filtered.
4. What does a successful A-record lookup prove? Answer: that a resolver returned an address for the name at that time, not that a service is listening.
5. Why must scope filtering happen before validation? Answer: so an out-of-scope name is never probed.
6. What should you record with each active result? Answer: the name, the answer, the resolver, and the timestamp.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, November 1987. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning (T1595)](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
