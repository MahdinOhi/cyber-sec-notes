---
title: Subdomain Discovery with Amass
aliases:
  - Amass Subdomain Enumeration
  - Subdomain Brute Force Amass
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

# Subdomain Discovery with Amass

> [!info]+ Key idea
>
> Amass discovers subdomains by combining evidence from public sources with direct DNS guessing, permutation of known names, and validation that filters out wildcard artifacts, producing a candidate list whose completeness depends on the sources, wordlists, and traversal rules you configure.

## What subdomain discovery is trying to solve

An organization registers a root domain such as `example.com`, then creates names beneath it for its website, mail, development environments, APIs, and countless other services. Some are documented; many are not. From the outside, there is no master list. Subdomain discovery is the process of reconstructing that list using whatever evidence is available.

This matters because forgotten subdomains are often the weakest assets. A development server left running on `dev.example.com` may lack the monitoring and patching that production receives. An old staging environment may expose credentials or source code. Finding these names is the first step toward securing them, and it is a core reason to learn Amass. Everything in this note is framed for domains you own or are authorized to test.

## The three discovery strategies

Amass combines three complementary approaches.

Evidence-based discovery reads names that others have published. Certificate transparency logs, search indexes, DNS archives, and registration data all contain subdomain names. This is passive and is covered in [[Passive-Enumeration]] and [[Data-Sources]]. It finds names that have left a public trace.

Brute-force discovery guesses names by testing a wordlist against DNS. If `admin.lab.example` resolves, the guess was correct. This is active and noisy because each guess is a DNS query, often a negative one. It finds names that appear nowhere public.

Permutation discovery takes names you already know and generates variations. From `api.example.com`, it may try `api-dev.example.com`, `dev-api.example.com`, or `api2.example.com`. This is also active and can dramatically expand coverage from a small seed, especially in organizations with systematic naming conventions.

```mermaid
flowchart TD
    E["Public evidence sources"] --> C["Candidate name set"]
    B["Wordlist brute force"] --> C
    P["Permutations of known names"] --> C
    C --> V["DNS validation"]
    V --> W["Wildcard and noise filtering"]
    W --> R["Confirmed subdomains"]
```

The diagram shows that all three strategies feed the same candidate set, which validation and filtering turn into confirmed results. The order matters conceptually: evidence and guessing generate hypotheses, DNS validation tests them, and filtering removes artifacts before they pollute the graph.

## Building a candidate set

### Evidence-based candidates

Every source that reports a name contributes a candidate. A certificate may contain several subject alternative names, each a potential subdomain. A search index may mention a hostname in documentation. A passive DNS archive may hold an old record. Amass normalizes these into names ending in your authorized root domain and applies scope rules before adding them. The richness of this set depends entirely on which sources you enable.

### Wordlists for brute force

A wordlist is a file of candidate labels, one per line. Common entries include `www`, `mail`, `dev`, `staging`, `api`, `admin`, `test`, `vpn`, and `ftp`, along with thousands of others. The quality of a wordlist strongly affects results. A short list of common names finds obvious hosts quickly. A large, curated list finds obscure ones but generates far more queries.

Customizing the wordlist to the target improves results. If an organization uses names like `portal-prod` and `portal-dev`, a wordlist containing `prod`, `dev`, `portal`, and their combinations is more effective than a generic list. Building a targeted list from industry terms, product names, and observed naming patterns is a legitimate and powerful technique within authorized scope.

> [!tip]+ Start small
>
> On a first pass, use a modest wordlist and low concurrency. Confirm that your scope filtering and wildcard detection work before scaling up. A huge brute-force run against a misconfigured scope is a fast way to probe systems you were not authorized to touch.

### Permutations

Permutation takes a discovered name and applies transformations: adding environment words, inserting digits, swapping word order, replacing separators, and appending common suffixes. If `app.example.com` is known, plausible permutations include `app1`, `app-dev`, `dev-app`, and `app-prod`. This exploits the fact that naming conventions are often systematic. The cost is query volume, so permutation is best used after you have a small set of real names and know the organization's style.

## Validation and filtering

A candidate is only as good as the validation behind it. Amass validates most candidates through DNS resolution, as described in [[DNS-Resolution-Amass]]. A positive answer with an address confirms the name exists in external DNS at that moment. But validation alone is not enough.

Wildcard filtering is essential. If the zone answers for arbitrary names, brute-force results are meaningless. Amass probes for wildcards and discounts matching answers. As an analyst, verify by querying a random name yourself; if it resolves, treat the run's results cautiously and lean on certificate and search evidence to identify genuinely real names.

Scope filtering removes names that are not authorized. This must happen before validation, not after, so you never probe an out-of-scope host. Blacklists and inclusion rules in configuration provide this control; see [[Configuration-Files]].

Evidence weighting helps too. A name reported by a certificate log issued recently and confirmed by DNS is a stronger finding than a name that only appeared once in a brute-force guess. A JSON export that preserves evidence lets you apply this judgment later.

## Running subdomain discovery

A basic full enumeration against an authorized lab domain is:

```bash
amass enum -d lab.example -o /tmp/amass-subs.txt
```

Purpose: discover subdomains of `lab.example` using all enabled sources and active techniques. Syntax: `amass enum -d <domain> -o <file>`. Required privileges: none, but outbound DNS and HTTPS must be allowed. Expected output: names written to the file, progress on standard error. Practical example: a lab zone you control where you can verify every result against your own records. Common errors: sparse output if sources are limited, or an avalanche of fake names if the zone uses wildcards. Security implications: active queries reach DNS infrastructure; keep rates modest. Verification: spot-check with `dig` and compare to your zone file.

To add a custom wordlist where your version supports it, consult `amass enum -h` for the exact flag, since naming varies across releases. The principle is to supply a path to a newline-delimited file of labels. If your build lacks a direct flag, the same behavior is achieved through configuration or a companion brute-force tool, but keep the validation and scope filtering in Amass so results stay consistent.

```text
www
mail
dev
staging
api
admin
test
vpn
```

This illustrative wordlist contains eight common labels. In a real exercise, use a maintained list from a reputable source and tailor it to the target. Never load a list of names belonging to systems outside your authorization and then probe them.

## Interpreting the results

Subdomain discovery produces candidates of varying quality. Group them by evidence. Names with multiple independent sources and confirmed DNS resolution are high confidence. Names with a single source and no resolution are leads worth noting but not asserting. Names that only matched a wildcard pattern should be discarded.

Look for patterns. A cluster of `dev-`, `qa-`, and `stage-` names suggests a systematic environment convention and justifies a targeted permutation pass. A name pointing to an external cloud hostname reveals hosting relationships. A subdomain whose address falls in an unexpected network may indicate a third-party service or a forgotten asset. These observations turn a list into intelligence.

Record negative results as well. If a name from a certificate no longer resolves, note that the certificate may be stale. If a guessed name does not exist, that is less interesting but confirms the zone is not wildcarded in that region.

## Security, legal, and ethical considerations

Brute-force subdomain discovery is the noisiest passive-to-active step and must be authorized. It sends many DNS queries, often for nonexistent names, which can be logged and can burden a resolver. In a production environment, coordinate with the owner and keep rates low. In a lab, you are free to observe the effect on your own infrastructure.

Scope creep is a real risk. A permutation of an in-scope name might produce a name that belongs to a different organization if the domains are shared or if you accidentally include multiple roots. Revalidate scope after every expansion stage. Discovering an out-of-scope asset does not grant permission to test it.

Do not use subdomain discovery to find and then target individuals. A name like `jdoe.lab.example` may hint at a person, but the purpose of this exercise is asset inventory, not profiling. Keep the focus on systems and infrastructure.

## Detection and defensive value

Defenders can monitor their authoritative DNS logs for the signature of brute-force enumeration: a burst of queries for many nonexistent subdomains from a small set of sources, often with sequential or dictionary-like labels. Rate limiting and anomaly detection at the resolver can reduce the effectiveness of casual enumeration, though determined attackers can slow down. Certificate transparency monitoring is a complementary defense: when a certificate is issued for a hostname you did not expect, you learn about a possible shadow service immediately.

Running your own enumeration regularly is the best defense. You cannot protect assets you do not know exist, and the techniques here are exactly what an outsider will use.

## Performance considerations

Subdomain discovery cost scales with candidate count, wordlist size, permutation depth, and concurrency. Each candidate is at least one DNS query; permutations multiply that. On a small VM, start with low query limits and a small wordlist. Watch resolver error rates in verbose output. If failures rise with concurrency, reduce it. If a run takes too long, reduce permutation depth before increasing concurrency, because broad permutations produce many low-value queries.

Resolver choice matters as before. A trusted, nearby resolver handles bulk queries better than a distant public one. In a lab, your own resolver gives you complete logs for both learning and verification.

## Automation

Subdomain discovery is frequently automated. A common pattern reads a passive result set, applies permutation generation in a script, feeds the expanded list back through Amass for validation, and stores timestamped JSON output. The script must enforce scope checks and rate control at every stage. Python parsing of Amass JSON is covered in [[Automation-Amass]], and the same techniques apply here.

## Limitations

No discovery method is complete. Evidence-based methods miss names with no public trace. Brute force finds only labels in your wordlist and permutations of names you already know. A host with no DNS name is invisible regardless of method. Wildcard zones can make brute force useless without careful filtering, and split-horizon DNS hides internal names. Results are point-in-time and should be refreshed. Most importantly, discovery tells you that a name exists, not that a service is reachable or vulnerable; that belongs to the scanning phase in Module 3.

## Summary

Subdomain discovery in Amass is a three-part strategy: harvest names from public evidence, guess additional names with wordlists and permutations, then validate and filter through DNS with wildcard and scope controls. Its strength comes from combining independent strategies so that the failure of one is compensated by another. Its weaknesses are incompleteness, noise in wildcard zones, and the need for authorization because of active queries. Treat every result as a lead with evidence attached, verify it independently, and keep the entire process inside authorized scope.

## Worked example: building a targeted wordlist

The quality of a brute-force pass depends heavily on the wordlist. This exercise builds a small targeted list for a lab domain you own, starting from names you already know.

Suppose passive collection found `www.lab.example`, `api.lab.example`, and `portal.lab.example`. The naming convention uses function words, so a generic list of thousands of labels is less useful than a short list of plausible variants. Create one:

```text
www
api
portal
dev
dev-api
api-dev
portal-dev
prod
api-prod
staging
test
admin
```

Use this as a custom wordlist if your version supports a wordlist flag, or feed the names through a permutation feature. Run the pass against your authorized domain with modest limits and verbose output, then inspect which names resolve. Purpose: test a focused hypothesis about naming conventions rather than guessing blindly. Expected output: a short list of confirmed names. Common errors: an unsupported flag, a zone with wildcards that makes every guess resolve, or a rate limit from too many queries. Verification: confirm each result with `dig` and your own zone file. Security note: this is active enumeration; use only your lab domain.

Now compare with a generic wordlist run. If the generic list finds names the targeted list missed, add those labels to your list and note the pattern. The goal is a list that reflects this organization's conventions, which you refine from evidence rather than copying from the internet.

Finally, check for wildcards before trusting the results. A single random-name query tells you whether the zone answers for everything. If it does, discard resolution-only discoveries and rely on certificates and other sources.

## Permutation strategy and its cost

Permutation multiplies the candidate set, so it should follow a naming hypothesis rather than precede one. If you have observed environment suffixes such as `-dev` and `-prod`, permute those. If you have observed numbered hosts such as `srv1` and `srv2`, generate a small numeric range. Each rule should be justified by something you saw.

The cost is query volume. A list of twenty names with ten permutations each produces two hundred candidates, and each candidate is at least one DNS query. On a small resolver that is noticeable. Keep the candidate set small enough that you can explain every query in a log review, which is also a good way to stay within authorized rates.

## Common mistakes and misconceptions

A frequent mistake is equating a large wordlist with thoroughness. A huge list run against a wildcard zone produces thousands of meaningless results and obscures the real findings. Focused lists plus evidence produce better outcomes.

Another misconception is that a failed guess proves a host is absent. It proves no answer from that resolver at that time. Split-horizon DNS and temporary outages produce false negatives.

A third mistake is running brute force before narrowing scope. A permutation of an in-scope name can produce a name belonging to another organization if domains are shared. Revalidate scope after each expansion stage.

## Knowledge check

1. What are the three discovery strategies in this note? Answer: public evidence, wordlist brute force, and permutation of known names.
2. Why tailor a wordlist? Answer: it reflects observed naming conventions and reduces noise.
3. What is the noisiest strategy? Answer: brute-force guessing, because it sends many negative DNS queries.
4. How do wildcards affect results? Answer: they make arbitrary names resolve, creating false positives.
5. Why revalidate scope after expansion? Answer: generated names may fall outside the authorized domain.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning (T1595)](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
