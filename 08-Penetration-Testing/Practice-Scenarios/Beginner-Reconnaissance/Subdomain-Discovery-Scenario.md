---
title: Subdomain Discovery Scenario
aliases:
  - Subdomain Discovery Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - reconnaissance
  - subdomains
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Beginner
---

# Subdomain Discovery Scenario

This scenario teaches you to find subdomains from local, fictional data sources. A subdomain is a name nested under a parent domain. Finding these names expands the visible attack surface. You work only with supplied files and a lab resolver.

> [!info]+ Key idea
>
> Subdomains rarely appear in one place. Certificate logs, web pages, and DNS hints each reveal a different subset. Correlating sources gives a fuller picture than any single source.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Subdomain Enumeration of the Fictional `range.example` Domain From Local Sources.

A parent domain can hold many child names. Some are published on public pages. Some appear only in certificates. Some exist in DNS but no page links to them. Professional testers combine sources to find all three kinds.

In this lab, all sources are local. The folder `discovery-pack` contains a certificate transparency log export, a web page cache, a zone fragment, and a simulated search result page. The domain is `range.example`, reserved for documentation by RFC 2606. No query leaves the lab.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Beginner |
| Prior knowledge needed | DNS names, basic text searching |
| New concepts introduced | Subdomain, certificate transparency, virtual host, source correlation |
| Technical risk in lab | Low. Read-only collection from local files |

The commands are simple. The difficulty comes from judging which strings are real names. A page may mention a name in a script, a comment, or a link. Each context has a different reliability. You will practice separating them.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Read the source index and authorization | 15 minutes |
| Extract names from each source | 70 minutes |
| Deduplicate and classify names | 40 minutes |
| Verify names with the lab resolver | 25 minutes |
| Write the surface map | 30 minutes |
| Total | About 180 minutes |

Allow extra time for the certificate log if JSON formatting is new. Read the structure before you query it. A wrong `jq` path returns nothing and looks like missing data.

---

## Learning Objectives

After finishing this scenario you can:

1. Define a subdomain and explain why it matters to an assessment.
2. Extract names from a certificate log export with `jq`.
3. Find name references in cached web pages with `grep`.
4. Read a partial zone fragment without assuming it is complete.
5. Deduplicate names into a single sorted list.
6. Verify each name against the lab resolver without scanning services.
7. Rate each name by source reliability.
8. Explain why a discovered name is not proof of a running service.

---

## Background Story

Aster Range Academy is preparing for a practice assessment. The academy suspects that some of its older project names are still published. Those names may point to forgotten test servers. The leadership wants a list of all names an outsider could find.

Your team receives authorization AUTH-2026-11-023. It permits reading the local `discovery-pack` folder and resolving names through 10.10.20.53. It forbids web requests to the public internet and any service scanning. The instructor warns that the dataset contains deliberate false leads. A name in a page comment may not exist in DNS.

The deliverable is a surface map. For each name you record the sources that mention it, the resolution result, and a confidence rating.

---

## Lab Architecture

The lab uses a student VM, a static file server, and a lab DNS resolver. The file server hosts four source files. The resolver answers only for the lab zone.

```mermaid
flowchart TD
  A["Student VM 10.10.20.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Static file server 10.10.20.31"]
  B["Isolated lab switch"] --> D["Lab DNS resolver 10.10.20.53"]
  C["Static file server 10.10.20.31"] --> E["Certificate log JSON"]
  C["Static file server 10.10.20.31"] --> F["Web page cache HTML"]
  C["Static file server 10.10.20.31"] --> G["Zone fragment text"]
  D["Lab DNS resolver 10.10.20.53"] --> H["Authoritative range.example zone"]
```

The diagram separates collection from verification. The file server provides clues. The resolver confirms whether a name exists in the lab zone. You never connect to a target service. This separation keeps the exercise passive and safe.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| `curl` | Fetch files from the static server | Preinstalled on most Linux systems. Verify package version. |
| `jq` | Parse the JSON log export | Free open-source tool. Confirm availability in your package manager. |
| `grep`, `sort`, `uniq` | Search and deduplicate names | Standard Unix utilities. Available through WSL on Windows. |
| `dig` | Resolve names in the lab zone | Part of BIND utilities. Confirm package name in your distribution. |

No subdomain discovery framework is required. Tools such as automated enumerators exist, but they are unnecessary here. Using them against public infrastructure would be out of scope. The lab is small enough for manual work, and manual work teaches the reasoning.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.20.10 | Collection workstation |
| Static file server | 10.10.20.31 | Serves `discovery-pack` on TCP port 8080 |
| Lab DNS resolver | 10.10.20.53 | Authoritative for `range.example` |
| Isolated network | 10.10.20.0/24 | No internet route |

Check your resolver before you start. A public resolver will not answer for `range.example`. Worse, it will send the fictional name to a third party. Set the resolver to 10.10.20.53 and keep it there for the session.

The static server is not a target to exploit. It is a bookshelf. You read from it. Do not test it for vulnerabilities in this scenario.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Use only `http://10.10.20.31:8080/discovery-pack/` and the resolver at 10.10.20.53. Do not query public certificate services, public search engines, or public DNS. Do not scan the file server.

Authorization AUTH-2026-11-023 states:

- Authorized action: reading the four supplied files and resolving discovered names.
- Authorized window: the practical session.
- Prohibited action: public OSINT queries, service scans, login attempts, and zone transfers.
- Data handling: keep all names inside the course folder. Do not publish the list.
- Escalation: instructor contact is listed in the lab handbook.
- Emergency stop: instructor can pause the exercise.

Write the authorization reference at the top of your surface map. Note that zone transfers are not permitted in this scenario even though they were permitted in the DNS scenario. Scope changes between exercises. Read each brief independently.

---

## Initial Conditions

Confirm these before starting:

1. The student VM can fetch `index.html` from the static server.
2. The resolver is 10.10.20.53.
3. The `discovery-pack` folder has four files.
4. Your surface map template is open with columns for name, source, resolution, and confidence.
5. No previous student output remains in your evidence folder.

If a file is missing, ask the instructor. Do not substitute a public source. Substituting a public source turns a safe exercise into an out-of-scope activity.

---

## Starting Information

```text
Engagement: ATR-2026-023
Client: Aster Range Academy (fictional)
Parent domain: range.example
Sources permitted: local discovery-pack folder and lab resolver
Authorization: AUTH-2026-11-023
Deliverable: subdomain surface map
```

The brief names only the parent domain. You must discover child names. Do not ask for a list. The exercise measures discovery, not recall.

---

## Reconnaissance Tasks

Start with the index to learn the file names.

```bash
curl -s http://10.10.20.31:8080/discovery-pack/index.html | grep -oE 'href="[^"]+"'
```

Purpose: list the supplied sources. Expected output includes links to `cert-log.json`, `web-cache.html`, `zone-fragment.txt`, and `search-sim.html`. This output is illustrative, not captured from a real run.

Read the certificate log export next. Certificate transparency (CT) records certificates issued for names. A name that appears in a certificate usually existed at issuance time. It may no longer exist today. Treat CT names as strong leads, not current truth.

```bash
curl -s http://10.10.20.31:8080/discovery-pack/cert-log.json | jq -r '.[].leaf_cert.all_domains[]' | sort -u
```

Purpose: list unique names from the fictional CT log. The `sort -u` step removes duplicates. Expected output is one name per line. Some names end with the parent domain. Others may be unrelated. Keep only names inside the authorized scope.

Now read the cached web page. Pages often mention internal names in navigation bars, scripts, and comments. Search broadly first, then narrow.

```bash
curl -s http://10.10.20.31:8080/discovery-pack/web-cache.html | grep -oiE '[a-z0-9-]+\.range\.example' | sort -u
```

Purpose: extract strings that look like names in the lab zone. The `-o` flag prints only matches. The `-i` flag ignores case. Expected output is a sorted list of candidate names. A candidate from a script comment is weaker evidence than a candidate from a visible link. Record where each hit came from.

The zone fragment is a partial copy of DNS data. It may be old. Read it as a hint, not as the current zone.

```bash
curl -s http://10.10.20.31:8080/discovery-pack/zone-fragment.txt
```

Purpose: display the fragment. Expected output includes a few records with owner names. Do not assume the fragment lists every name. It is deliberately incomplete.

Finally, read the simulated search results page. It is a static HTML file that mimics what a search engine might show. It contains snippets, not live results.

```bash
curl -s http://10.10.20.31:8080/discovery-pack/search-sim.html | grep -oiE '[a-z0-9-]+\.range\.example' | sort -u
```

Purpose: extract names from simulated snippets. Expected output may include names that duplicate earlier findings. Duplicates across sources raise confidence.

Combine all lists into one file:

```bash
cat cert-names.txt web-names.txt zone-names.txt search-names.txt | sort -u > all-names.txt
```

Purpose: deduplicate names from four sources. Dependency: the four intermediate files must exist. Expected output is a single sorted file. Count the lines to get your candidate total.

Before you trust the combined list, consider wildcard behavior. A wildcard DNS record answers for any name under a zone, even names that were never configured. If the lab zone used a wildcard, every guessed name would resolve. That would create false positives. The instructor has configured the lab zone without a wildcard for this exercise. You can verify this by resolving a deliberately unused name that you invent for the test. Record the test result in your notes. A blank answer supports the conclusion that resolution means a real record exists.

The same caution applies to certificate data. A certificate may list names that were requested but never deployed. A name can also be retired after issuance. Certificate transparency is a historical record. It answers what was issued, not what runs today.

---

## Enumeration Tasks

Enumeration here means resolution checks, not service scans. For each candidate name, ask the lab resolver for an address.

```bash
while read -r name; do
  printf '%s ' "$name"
  dig @10.10.20.53 "$name" A +short
done < all-names.txt
```

Purpose: resolve each candidate name and print the answer on the same line. The `+short` flag prints only the answer. Expected output is a list of names with addresses or blank answers. A blank answer means the name has no A record in the lab zone. It does not prove the name is unusable.

Do not increase query speed. The lab resolver is small. A slow, careful loop is professional. A fast loop is noisy and may be mistaken for abuse.

Classify each name into one of three groups:

1. Resolves inside 10.10.20.0/24.
2. Appears in sources but does not resolve.
3. Outside the authorized domain.

Group three must be excluded from your surface map. An interesting name outside scope is still out of scope.

---

## Vulnerability Analysis Tasks

At this point you have names. You do not have services, versions, or vulnerabilities. Write questions for a later phase.

Valid questions include:

- Do the resolving names host web services?
- Do any non-resolving names appear in older certificates only?
- Are there naming patterns that suggest additional names?

Invalid conclusions include:

- The forgotten test server is vulnerable.
- The certificate log proves a server is online.
- A non-resolving name is safe to ignore.

A certificate is evidence of issuance at a point in time. It is not evidence of current operation. A non-resolving name may still be reachable through another record type. Record uncertainty instead of resolving it by guesswork.

---

## Exploitation Validation Tasks

No exploitation is performed. Reading files and resolving names changes no target state. There is no payload, no login, and no service interaction beyond a DNS query.

State this explicitly in your notes. Beginner exercises often lose marks because students describe discovery as compromise. The words matter. Use "identified" and "resolved", not "breached" or "owned".

---

## Privilege Analysis Tasks

Not applicable. You used no account. You gained no access. There is no token, group, or permission boundary to analyze.

Write one sentence noting that no credentials were used and no access was gained. Keep it in the evidence folder with the raw output. It closes the loop on the phase and prevents a misleading report.

---

## Evidence Collection Tasks

Keep four intermediate name lists and the combined list. Keep the raw `dig` loop output in a separate file. Add a short interpretation file.

```text
evidence/
  cert-names.txt
  web-names.txt
  zone-names.txt
  search-names.txt
  all-names.txt
  resolution-results.txt
  surface-map.md
```

Purpose of the split: a reviewer can trace any final name back to a source. If you merge everything into one file, that trace is lost.

Add a header comment to each list with the command and the date. Mark output as illustrative if it came from the provided dataset rather than a captured live run. Never edit raw output to make it look cleaner. Cleanup belongs in the interpretation file.

---

## Reporting Tasks

Build a surface map with these columns: name, source or sources, resolution result, confidence, scope decision. Use three confidence levels.

| Level | Rule |
|---|---|
| High | Named in two or more independent sources and resolves in the lab zone |
| Medium | Named in one source and resolves in the lab zone |
| Low | Named in one source and does not resolve |

Write a short methods paragraph. List the four sources by name. State that no public query and no service scan was performed. Include the authorization reference.

Add a short limitations paragraph. Say that passive data may be stale. Say that resolution does not prove a service is running. These limitations are normal. Stating them improves credibility.

Peer-review the map. Ask a classmate to challenge one high-confidence name. If they cannot find two sources, lower the rating.

---

## Expected Observations

A correct submission shows several candidate names. Some appear in more than one source. At least one name should be a false lead that does not resolve. That is intentional in the dataset.

You should see a handful of names that resolve to lab addresses. You should not see a complete service inventory. Service discovery happens in a later scenario.

You may see a name in the certificate log that no other source mentions. That is a useful finding. It shows why CT data is worth reading. Record it with medium or low confidence.

---

## Hints

Read the JSON structure before writing the `jq` filter. A wrong field name returns nothing.

Sort and deduplicate early. Comparing four unsorted lists by eye wastes time and causes mistakes.

A name in a visible navigation link is stronger evidence than a name in a code comment. Record the context with the hit.

Use the explicit `@10.10.20.53` form in `dig`. It removes ambiguity about the answering server.

Do not try to guess additional names by changing words. Guessing produces unverifiable output. The exercise rewards sourced names.

---

## Common Mistakes

Querying public CT services out of habit. The task says local sources only. Stay on the static server.

Treating a certificate name as proof of a live host. Certificates outlive servers.

Skipping deduplication. The same name counted four times inflates the surface map.

Including out-of-scope names because they look interesting. Scope is a boundary, not a suggestion.

Running a service scan during a discovery exercise. That changes the phase and may break the rules of engagement.

Forgetting to save raw output. A conclusion without raw evidence cannot be reviewed.

---

## Cleanup Instructions

1. Save all six evidence files and the surface map.
2. Close browser tabs that point to the static server.
3. Restore your resolver setting if you changed it.
4. Delete temporary files created outside the evidence folder.
5. Restore the student VM snapshot when the instructor asks.
6. Do not share the name list outside the course.

```powershell
Get-ChildItem C:\labs\atr-2026-023\evidence | Select-Object Name,Length
```

Purpose: confirm the evidence files exist on a Windows workstation. Privileges: none. Expected output lists seven files with sizes. This output is illustrative.

---

## Discussion Questions

1. Why can two sources disagree about a name?
2. What does a certificate log prove, and what does it not prove?
3. Which source in this lab produced the most unique names?
4. How did deduplication change your confidence ratings?
5. Why is a non-resolving name still worth recording?
6. How would this exercise change if public sources were authorized?
7. What is the risk of guessing additional names?

---

## Further Learning Resources

- [[Subdomain-Discovery]] — theory and source types.
- [[Certificate-Transparency]] — how CT logs work and what they prove.
- [[Attack-Surface-Mapping]] — turning names into a structured map.
- [[Reconnaissance-Data-Correlation]] — methods for combining sources.
- [[theHarvester-and-crt.sh]] — tool reference for later authorized use.
- `01-Networking-Fundamentals/` — DNS background for name resolution.

This beginner scenario withholds the final name list. The instructor solution set contains the complete reasoning.

---

## References

- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-26.
- [RFC 1034 — Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. 1987. Accessed 2026-11-26.
- [Certificate Transparency](https://www.certificate-transparency.org/) — The Certificate Transparency Project. Accessed 2026-11-26.
- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF. 2013. Accessed 2026-11-26.
- [jq Manual](https://jqlang.github.io/jq/manual/) — jq Project. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
