---
title: Subdomain Discovery
aliases:
  - Subdomain Enumeration
  - Subdomain Discovery Recon
tags:
  - penetration-testing
  - reconnaissance
  - dns
  - osint
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Subdomain Discovery

> [!info]+ Key idea
>
> Subdomain discovery finds names below an in-scope domain through passive sources, DNS analysis, and careful active verification. The goal is a verified inventory, not the longest possible list of guesses.

> [!warning]+ Authorization boundary
>
> Enumerate only domains in the written scope. Passive sources are preferred first. Wordlist queries against a target name server are active and must be authorized. Do not probe discovered hosts that fall outside the scope.

---

## 1. Fundamentals

A subdomain is a name that sits below another name in the DNS tree. If `example.test` is the parent, then `www.example.test` and `dev.example.test` are subdomains. The term is often used loosely to mean any name under a registered domain. A tester uses the loose meaning in practice and records the exact name.

Subdomain discovery answers one question. Which names under the in-scope domain exist? The answer matters because organisations often forget names they created years ago. A staging site, a legacy mail host, or a development API may still resolve. Each one expands the attack surface.

Three broad approaches exist. Passive discovery reads sources that already know the name. Certificate logs, search indexes, public DNS datasets, and code repositories are common sources. DNS analysis uses zone structure, delegations, and wildcards. Active discovery asks the name server about candidate names, often from a wordlist. A good tester uses the first two before the third.

The distinction between a candidate name and a verified name is central. A candidate comes from inference or a guessed word. A verified name has a DNS answer or a certificate entry from an authoritative source. A report should list verified names as assets and candidates as leads. Mixing the two produces false findings.

Why do subdomains matter to security? Because different teams often manage them. A main website may be hardened while a forgotten subdomain runs an old application. A tester who finds the forgotten name can include it in enumeration. A defender who finds it can retire or patch it.

Naming patterns help discovery. Many organisations use environment names such as `dev`, `test`, `qa`, and `staging`. Others use service names such as `mail`, `vpn`, `api`, and `cdn`. Large organisations may use city codes, team names, or project names. A tester can build a wordlist from these patterns. The result is still a candidate until DNS confirms it.

The outcome of discovery is an inventory table. It holds the name, the record types, the values, the source, the discovery date, and the scope status. [[Reconnaissance-Documentation]] explains how to maintain it. [[Attack-Surface-Mapping]] turns it into a map.

---

## 2. Core theory

Passive discovery has a major advantage. It does not send traffic to the target's name servers. A certificate log entry is published by a certificate authority. A search result is published by an index. A public code file is published by a developer. None of those actions touch the in-scope infrastructure. The tester works from copies.

Certificate Transparency is one of the richest sources. When a certificate is issued for a name, the name appears in a public append-only log. Even a name that never served a public page may appear. A tester queries the log for the in-scope suffix and collects names. [[Certificate-Transparency]] explains the log design. [[theHarvester-and-crt.sh]] shows a query tool.

Search engines reveal names through indexed pages and links. A tester uses a `site:` operator to restrict results to the in-scope domain. Indexed subdomains may appear in results even when the name no longer resolves. [[Search-Engine-Operators]] covers the syntax.

Public code repositories reveal names in configuration files, documentation, and example commands. A tester searches for the in-scope domain string. Any name found is a candidate. [[Public-Code-Repository-Reconnaissance]] covers this source.

DNS analysis uses the zone itself. A tester reads `NS` records for delegations. Each delegated child zone may hold names that the parent does not. A tester also checks for wildcard records. A wildcard answers for any unknown name, so a brute force result must be filtered.

Active discovery sends queries to a name server. A tester uses a wordlist of likely labels and asks for an address record for each one. A positive answer is verified. A negative answer means the label has no record at that moment. The activity is visible in DNS logs and must stay inside the authorization.

```mermaid
flowchart TD
  A["In-scope parent domain"] --> B["Certificate logs"]
  A --> C["Search indexes"]
  A --> D["Public code"]
  A --> E["DNS delegations"]
  B --> F["Candidate list"]
  C --> F
  D --> F
  E --> F
  F --> G["DNS verification"]
  G --> H["Verified inventory"]
  G --> I["Historical leads"]
```

The diagram shows the funnel. Several passive sources feed a candidate list. DNS verification splits the list into verified names and historical leads. A name in a certificate log that returns no DNS answer is a lead, not a live asset.

Brute force is the last step, not the first. A tester builds a wordlist from observed patterns and common service names. The tester sends queries at a modest rate. Many name servers rate limit or log bulk queries. A respectful pace protects the test relationship and the data quality.

Permutations extend a wordlist. A tester may combine a service word with an environment word, such as `api-staging`. Tools can generate these combinations. Each generated name is a candidate. A tester must avoid generating so many names that the run becomes a load test.

Zone walking through DNSSEC is a special passive-ish technique. When a zone uses `NSEC` records, a tester can follow the chain of signed names to enumerate them. `NSEC3` hashes names and blocks this. A tester records the mechanism used.

Confidence is assigned per name. A name with a current authoritative DNS answer has high confidence. A name with only a certificate entry has medium confidence. A name from a guess with no answer has low confidence. The report states the level.

---

## 3. Technical internals

DNS name structure matters. A name has labels separated by dots. The rightmost label is the top-level domain. The registered domain sits below it. Everything to the left is a subdomain in the loose sense. A trailing dot denotes the absolute root and changes how a relative name is interpreted.

Delegation uses `NS` records at the parent. When a child zone is delegated, the parent may include glue records with addresses for the child name servers. A tester who queries the parent for the child name receives a referral, not the child records. A direct query to the child name server returns the child records. This is a common gap in discovery.

Wildcard behaviour is subtle. A wildcard record at `*.example.test` matches any single label under that point. It does not match two labels. A query for `a.example.test` may resolve while `a.b.example.test` does not. A tester detects a wildcard by querying a random label. If the random label resolves, the tester compares answer values across names. Names that all resolve to the same address are likely wildcard artefacts.

CNAME chains matter. A subdomain may be an alias to a name in another zone. Verification must follow the chain to the final address. A tester records each hop. A chain that ends at a cloud provider hostname indicates hosting rather than direct control.

Time to live affects verification. A recently changed zone may still return cached answers from a public resolver. A tester who needs a fresh verification queries the authoritative server. The evidence store records which resolver was used.

Passive DNS datasets store historical answers. They are built from observations at many resolvers. A tester can find names that once resolved. The data is derived, so it has lower authority than a live query. It is still valuable for historical context.

Rate limiting at the name server changes results. A server may answer the first hundred queries and then drop or refuse the rest. A tester who sees a sudden run of failures must not conclude that the remaining names do not exist. Record the limit and split the run into authorized windows.

```mermaid
flowchart TD
  A["Candidate name"] --> B["Query configured resolver"]
  B --> C{"Answer status"}
  C -->|NOERROR with address| D["Verified live name"]
  C -->|NOERROR CNAME only| E["Follow chain"]
  C -->|NXDOMAIN| F["Historical lead"]
  C -->|Wildcard value| G["Filter as artefact"]
  E --> D
```

The diagram shows a verification decision. A name can be live, historical, or an artefact. A tester records the branch. This prevents a wildcard from inflating the inventory.

Tooling is covered in [[amass-and-subfinder]]. Those tools automate several sources. A tester must still understand the underlying sources so that output can be interpreted. A tool list is not an inventory until a human verifies it.

---

## 4. Practical implementation

Use a domain you own. The workflow builds a verified inventory without touching third-party systems.

1. Write the in-scope suffix in the requirement list.
2. Query a certificate log for names under the suffix.
3. Run two search operators for the suffix.
4. Search a public code repository you control for the suffix string.
5. Query `NS` records for delegations and inspect each child zone.
6. Probe a random label to detect a wildcard.
7. Verify every candidate with a DNS query.
8. Optionally run a small, authorized wordlist query against the owned name server.

```bash
# Check for a wildcard before trusting any wordlist result.
dig q7x9-random-probe.lab.example.test A +noall +answer

# Verify a candidate name from a passive source.
dig staging.lab.example.test A +noall +answer

# Read delegations from the parent zone.
dig lab.example.test NS +noall +answer
```

The first command probes a random label. The second verifies a candidate. The third lists name servers. All queries target a domain the tester owns. On a third-party domain, these would be active steps requiring permission.

Expected output for the wildcard probe is either `NXDOMAIN` or an address. If an address appears, compare it with candidate answers. The verification query returns an address, a CNAME, or a negative answer. The `NS` query returns one line per name server.

Interpretation follows the decision diagram. A name with an address is verified. A name with only a certificate entry is historical. A name whose answer matches the wildcard is an artefact. A name with a CNAME is verified once the chain ends at a value.

Common errors include a typo in the suffix, a rate limit response during a wordlist run, and confusion between a cached and an authoritative answer. Record the exact status. Repeat a single query through the authoritative server before discarding a name.

Limitations include private split-horizon zones and names that never appeared in any public source. A tester states that the inventory covers public data only. An internal assessment with network access may find more names, but that requires a different authorization.

Defensive relevance is strong. An organisation can run the same discovery on its own domain and retire names it does not recognise. It can monitor certificate logs for unexpected names. It can remove internal hostnames from public code and documentation. It can restrict zone transfers and watch for enumeration patterns in DNS logs.

---

## 5. Advanced practice

Enterprise subdomain discovery is a continuous process. The team keeps a canonical list and compares new discoveries against it. A name that resolves but is not in the list triggers an ownership check. A name in the list that no longer resolves is marked for review. This is the same loop used in attack surface management.

Wordlist quality determines active discovery results. A generic list finds common names. A custom list built from the organisation's language, products, and past names finds more. A tester derives candidates from public job adverts, documentation, and naming conventions. Every derived name is a lead until verified.

Permutation generation multiplies coverage. A tester combines prefixes and suffixes such as environment words and service words. The generated set must stay within a reasonable size. A huge set creates noise and may breach rate limits. A tester records the generator and the wordlist version as evidence.

Verification at scale needs structure. A script writes one row per candidate with the query time, the resolver, the status, and the answer. A post-processing step filters wildcard artefacts and merges duplicates. [[Reconnaissance-Automation]] describes the design. The script stores raw responses so a reviewer can re-check a decision.

Correlation improves confidence. A name found in a certificate log and confirmed in DNS is strong. A name found only in a search result is weak. A name found in public code with an internal-looking label may indicate a development host. [[Reconnaissance-Data-Correlation]] explains the scoring method.

False positives deserve attention. A wildcard creates the most. A CDN may return the same address for unrelated names. A parked domain may resolve every name to a landing page. A tester compares answer values and checks the certificate before accepting a name.

Trade-offs shape the plan. Passive sources are quiet but incomplete. Active wordlists are thorough but noisy. A tester starts passive and uses active queries only for gaps that matter to the engagement. The decision is recorded in the activity log.

> [!important]+ Verification rule
>
> A name is verified only when DNS or an authoritative source returns a value for it. A guess, a search snippet, or a wildcard answer is not verification.

---

## Guided lab exercise

The objective is to discover and verify subdomains of a domain you own. Prerequisites are the domain, a certificate log query tool or web interface, a DNS query tool, and a small custom wordlist. Take a zone snapshot before starting.

Follow these steps. First, query a certificate log for the in-scope suffix and save every name. Second, search an index for the suffix and add any new names. Third, query the parent zone for delegations and inspect each child. Fourth, probe a random label for wildcard behaviour. Fifth, verify each candidate with a DNS query and record the status. Sixth, filter answers that match the wildcard value. Seventh, run a short authorized wordlist query against the owned name server. Eighth, classify every name as verified, historical, or artefact.

Expected observations include names in the certificate log that no longer resolve, a handful of live names, and a possible wildcard. A delegated child zone may contain names absent from the parent. A wordlist may produce only a few matches. Each of these outcomes is normal.

Interpretation requires discipline. State how many names came from each source. State how many were verified. State how many were historical leads. Explain any wildcard filtering. Do not present the wordlist run as proof that no other names exist.

Cleanup is read-only unless you changed the zone. Restore any wildcard or TTL setting you modified. Delete temporary wordlist files that contain no client data. Keep the final inventory table as evidence.

## Source comparison

| Source | Mode | Strength | Main weakness |
|---|---|---|---|
| Certificate log | Passive | Reveals names never published on a page | Historical, not reachability |
| Search index | Passive | Finds linked and indexed names | Crawl lag |
| Public code | Passive | Finds internal-looking names | May be stale |
| DNS delegation | Active if queried directly | Reveals child zones | Only published zones |
| Wordlist query | Active | Finds simple names | Noise from wildcards |

## Case note: wildcard filtering in a lab zone

A lab zone is configured with a wildcard record that points every unknown name to a single landing address. A tester performs discovery and collects names from a certificate log, a search index, and a wordlist. Nearly every candidate name resolves. Without a wildcard check, the tester would record dozens of false assets. This case shows the correct response.

The first step is the random probe. The tester queries a label that was not used anywhere in the source lists. The answer contains the same landing address. That result confirms a wildcard. The tester records the wildcard literal and the answer value in the evidence table.

The second step is comparison. The tester groups candidate names by their answer value. Names that share the landing address are flagged as possible wildcard artefacts. Names with a different address or a CNAME to another zone are kept as distinct candidates. A flagged name is not automatically discarded. Some organisations deliberately point real services at the same address as the wildcard. The tester verifies flagged names with a certificate check or a web request on the owned host.

The third step is source agreement. A flagged name that also appears in a certificate log is more interesting than a flagged name that came only from a wordlist. A certificate was issued for a reason, even if the name now resolves through a wildcard. The tester records it as a historical lead with a note about the wildcard.

The fourth step is reporting. The inventory separates three groups. The first group holds names with unique answers. The second group holds names covered by the wildcard. The third group holds historical leads with no current answer. The report states the counts and explains the filtering rule. A reader can then judge whether the inventory is useful.

The defensive reading is equally clear. A wildcard simplifies DNS management but hides the difference between a real name and a guess. An organisation that uses a wildcard should still keep an inventory of intended names. It should monitor certificate logs for names it did not request. It should avoid using the wildcard address for real services where possible, so that discovery results stay meaningful.

## Common mistakes

- Reporting candidates as verified assets.
- Skipping the wildcard probe.
- Ignoring delegated child zones.
- Generating an oversized wordlist that triggers rate limits.
- Probing an out-of-scope host discovered during the search.

## Defensive perspective

Audit your own subdomains regularly. Retire names that no longer serve a purpose. Monitor certificate logs for names you did not request. Remove internal hostnames from public code. Use `NSEC3` with DNSSEC if zone walking is a concern. Watch authoritative DNS logs for bursts of random label queries.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034) — RFC Editor. March 2005. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [OWASP Amass documentation](https://github.com/owasp/amass) — OWASP. Current documentation. Accessed 2026-11-26.
- [Subfinder documentation](https://github.com/projectdiscovery/subfinder) — ProjectDiscovery. Current documentation. Accessed 2026-11-26.
- [ATT&CK Technique: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
