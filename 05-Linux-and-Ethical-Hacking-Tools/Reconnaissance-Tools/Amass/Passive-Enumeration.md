---
title: Passive Enumeration with Amass
aliases:
  - Amass Passive Mode
  - Passive Reconnaissance Amass
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - osint
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Passive Enumeration with Amass

> [!info]+ Key idea
>
> Passive enumeration collects information about a target from third-party sources without sending any traffic to the target itself, producing a low-visibility inventory of domains, subdomains, certificates, and relationships that an analyst can review before deciding whether active testing is authorized and worthwhile.

## What passive means, precisely

In reconnaissance, passive means that the queries you issue go to systems other than the target. If you ask a certificate transparency log which certificates were issued for `example.com`, the log answers; `example.com` never sees your request. If you search a public index for pages mentioning a domain, the search engine answers; the target is not contacted. If you read DNS records cached by a third-party archive, again the target is untouched.

This is different from simply being quiet. A DNS lookup you send to the target's authoritative name server is active, even though it produces no page view and may look harmless. The defining question is: who receives the packet? If it is the target or infrastructure controlled by the target, the action is active. If it is an independent third party, it is passive.

Amass implements this distinction directly. The `-passive` flag on the `enum` subcommand disables the resolution engine's direct interaction with target infrastructure and restricts collection to data-source plugins. The result is a mode that is safe to run early in an engagement, before active authorization is granted, and that leaves no trace in the target's own logs.

> [!note]+ Passive is not anonymous
>
> Passive traffic is invisible to the target, but it is visible to the third-party provider and potentially to your internet service provider. API keys identify you to providers, and terms of service apply. Passive does not mean untraceable; it means the target is not a party to the conversation.

## Why passive enumeration matters

Passive enumeration has three practical advantages. First, it establishes a baseline of publicly available information with minimal risk of escalating a sensitive engagement. Second, it is often sufficient for a first pass: many forgotten subdomains appear in certificate logs or search indexes even when they are no longer live. Third, it teaches the most important recon lesson, which is how much an organization exposes without ever being asked.

Its limits are equally important. Passive data can be stale. A certificate in a transparency log proves that a certificate was issued, not that the service still exists. A search index entry may describe a page removed years ago. A passive result is therefore a lead to verify, not a confirmed live asset. Never present a passive finding as a confirmed exposed service without follow-up.

## The data sources behind passive mode

Passive Amass draws on several families of public data. Understanding each family helps you interpret results and explain them in a report.

Certificate transparency logs are public, append-only ledgers of TLS certificates issued by participating certificate authorities. When a certificate authority issues a certificate for `dev.example.com`, that issuance is recorded. Because the log is public, anyone can query it and enumerate the names for which certificates exist. This is one of the richest sources for subdomain discovery, and it is entirely passive from the target's perspective.

Search engine indexes contain snippets and URLs gathered by crawlers. Querying an index for a domain can reveal hostnames that appeared in indexed pages, documentation, or error messages. Coverage depends on what the crawler has seen and how the search engine handles such queries; many engines restrict automated querying, so Amass uses only sources whose terms permit it.

DNS archives and passive DNS databases record DNS observations collected from many networks over time. They can reveal historic subdomains and the addresses they once pointed to. This is valuable for finding infrastructure that has since changed.

WHOIS and RDAP data, the subject of several notes in the Whois path, supply registration information for domains and IP blocks. This can connect a subdomain to a registrant or a network to an organization.

Public code repositories and paste sites sometimes contain configuration files, hostnames, and internal endpoints accidentally committed by developers. Where a source permits automated access, Amass can harvest names from them.

The mechanics of configuring and prioritizing these sources are in [[Data-Sources]].

## Running passive enumeration

The basic command against a domain you own is:

```bash
amass enum -passive -d example.com -o /tmp/amass-passive.txt
```

Purpose: collect all passively available data for `example.com` and write discovered names to a file. Syntax: `amass enum -passive -d <domain> -o <file>`. Required privileges: none; run as a normal user. Expected output: the tool prints progress information to standard error and writes one discovered name per line to the output file. Practical example: use a domain you registered for lab exercises, or one your instructor has provided in writing. Common errors: empty output if the domain has no public footprint, or provider errors if API keys are missing. Security implications: none directed at the target; traffic goes to third parties. Verification: open the file and inspect names, then decide which merit active confirmation.

To see which data sources are configured and whether they respond, use the `intel` subcommand as documented in the version-specific help:

```bash
amass intel -h
```

The `intel` command is oriented toward gathering information about an organization from data sources and can help you learn which sources are available before running a full enumeration. Its exact flags differ between major versions, so confirm with `-h`.

When a run produces too much noise, tighten scope. The blacklist option excludes specified names, and scope rules in the configuration file restrict what is accepted. This is important with shared certificates: a single certificate may cover many domains belonging to unrelated parties, and a broad source could pull those into your results. Filtering them out is both a correctness issue and an authorization issue.

## Interpreting passive results

Every passive result should be read with a timestamp and a source in mind. Amass records evidence, so a JSON export can tell you which source reported a name and when. A subdomain reported by a certificate log issued last week is a stronger lead than one reported only by an archive entry from five years ago. If two independent sources report the same name, confidence increases.

Classify results into three buckets. Confirmed-in-scope names are those clearly under the domain you are authorized to test. Out-of-scope names belong to other organizations and must be discarded immediately; discovering them does not grant permission. Uncertain names might be typos, related brands, or third-party services; investigate only as far as your authorization allows, and otherwise omit them.

A subtle case involves delegation. A subdomain such as `portal.example.com` may point to a service hosted by a third party. The name is in scope, but the underlying infrastructure belongs to someone else. Active testing must respect both the domain scope and the hosting provider's acceptable-use policies. When in doubt, stay passive.

## Limitations of passive enumeration

Passive enumeration cannot confirm that a host is alive, that a subdomain currently resolves, or that any service is reachable. It cannot see assets that generate no public record. A brand-new internal service, a subdomain used only on a private network, or a host with no certificate and no indexed page will not appear. Coverage is biased toward organizations that have used public certificates and public DNS.

Provider policies introduce further gaps. Free API tiers impose rate limits; some sources require paid keys; others change or disappear. A source that worked last year may be gone today. This is why Amass's plugin model emphasizes many independent sources: the failure of one should not blind the whole run.

Passive results can also mislead. Search engines sometimes index stale content, and certificate logs contain certificates that were issued but never deployed. Always treat passive output as a candidate list for verification.

> [!warning]+ Evidence is not identity
>
> A passive source may surface an email address or contact name associated with a domain. That is a record of public data, not proof that the address is active, that the person works for the organization, or that the address is a verified account. Do not use such findings to make claims about individuals.

## Security, legal, and ethical considerations

Passive reconnaissance is generally the lowest-risk phase, but it is not free of constraints. Data-protection law in many jurisdictions, including the European Union's General Data Protection Regulation, affects how personal data in registration records may be collected and used. This is one reason WHOIS data is heavily redacted today and why RDAP responses include notices about redaction. Collection of personal data even from public sources must have a lawful purpose and be proportionate.

Terms of service of data providers are binding. Automated querying of a search engine that forbids it is not made acceptable by the fact that the target is not contacted. Use the sources Amass supports through its documented interfaces and respect their limits.

Scope remains the governing rule. Passive enumeration of an out-of-scope domain may be low-risk, but it wastes effort and can create legal exposure if personal data is involved. Define scope first, then collect.

## Detection and defensive value

A defender can practice passive enumeration against their own domains to see what an outsider would learn. This is the most constructive use of the technique. If the exercise reveals dozens of unknown subdomains, that is a signal that change management and asset inventory need improvement. If it reveals that old development hosts still have certificates, that is a prompt to decommission them.

Detection of passive reconnaissance directed at you is difficult because the traffic never reaches you. You can reduce what is exposed by minimizing unnecessary public certificates, avoiding hostnames in public documentation, and using registration privacy where appropriate. You cannot eliminate the technique, because public records are public by design. The realistic defensive goal is to know your own exposure before someone else maps it.

## Performance considerations

Passive enumeration is usually limited by provider response time rather than local CPU. Running with more enabled sources increases coverage but also increases the chance of hitting rate limits. Verbose output is useful diagnostically: it shows which sources respond quickly, which time out, and which reject credentials. If one source consistently slows the run, disable it in configuration and note the gap in your report. Cache behavior matters too: repeatedly hammering the same provider in a short period can get a key throttled, so schedule recurring runs with sensible spacing.

## Automation patterns

Passive mode is well suited to scheduled monitoring. A weekly job can run passive enumeration against owned domains, store timestamped output, and compare against the previous run. New names are flagged for review. Because passive collection does not touch the target, this kind of monitoring can run continuously without operational risk to services. The implementation patterns, including a Bash scheduler and a Python differ, are in [[Automation-Amass]].

## Summary

Passive enumeration is the quiet, source-driven half of Amass. It reads certificate logs, search indexes, DNS archives, and registration data to produce a candidate list of assets without contacting the target. It is the right starting point for any engagement, the safest mode for learners, and a valuable continuous-monitoring tool for defenders. Its findings are leads rather than confirmed facts, its coverage depends on third parties, and it must still respect scope and data-protection rules. When you are ready to confirm what is actually live, the next step is [[Active-Enumeration]].

## Worked example: a first passive assessment

Imagine you have been asked to map the external footprint of a domain you own, `example.com`, and you have not yet been authorized for active testing. A disciplined passive-first exercise looks like this.

Begin by recording scope in a file with a timestamp. Then run a quiet collection with verbose output so you can see which sources respond:

```bash
amass enum -passive -d example.com -v -o /tmp/example-passive.txt
```

While it runs, note which sources return data and which fail. If a source needs a key you do not have, record that as a coverage gap. When it finishes, count and sample the results:

```bash
wc -l /tmp/example-passive.txt
head -n 20 /tmp/example-passive.txt
```

Purpose: quantify and inspect the passive result set. Expected output: a line count and the first twenty names. Common errors: an empty file if the domain has little footprint, or names from unrelated domains if scope filtering is too loose. Verification: check that every name ends in the authorized domain.

Now classify the findings. For each name, ask three questions: which source reported it, how recent is the evidence, and is it clearly in scope? A name reported by a certificate issued this month and ending in `example.com` is a strong lead. A name reported once by a search snippet and belonging to a look-alike domain is noise. Write the classification into your notes rather than keeping it in your head.

Finally, produce a short summary that states what you did and what you did not do. Say that collection was passive, name the sources that responded, note the gaps, and list the leads you would validate if active authorization is granted. This is a complete and honest deliverable even though you never sent a packet to the target.

## Reading the signals in an empty result

A common early frustration is running passive enumeration against a small or new domain and getting nothing. That outcome is data, not failure. It may mean the organization has not used public certificates for subdomains, has no indexed pages, and has no presence in DNS databases. It may also mean your source set is too small or misconfigured. Distinguish the two by testing your pipeline against a domain you know produces results. If that test works, the empty result reflects the target's low public profile, which is itself a useful finding.

## Common mistakes and misconceptions

One misconception is that passive means effortless. It often takes longer than active work because it waits on many independent providers. Patience and verbose monitoring are part of the skill.

Another mistake is treating a published name as a live asset. Passive mode never contacts the target, so it cannot confirm that anything is running. Say "observed in a public source," not "exposed service."

A third mistake is ignoring provider terms. The queries are invisible to the target but visible to the provider, and API keys identify you. Respect limits and use only documented interfaces.

## Knowledge check

1. What defines a passive query? Answer: the query goes to a third party, not to the target or its infrastructure.
2. What does a certificate transparency entry prove? Answer: that a certificate was issued, not that the host is live.
3. Why classify findings by source and recency? Answer: because evidence strength varies and reports should be precise.
4. What does an empty passive result suggest? Answer: low public footprint, a small source set, or a configuration problem; test the pipeline to distinguish.
5. Is passive collection anonymous? Answer: no; providers and your network operator can see the traffic.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Websites/Domains (T1593)](https://attack.mitre.org/techniques/T1593/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
- [General Data Protection Regulation (Regulation 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union, 2016. Accessed 2026-11-25.
