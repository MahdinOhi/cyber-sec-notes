---
title: Subdomain Discovery
aliases:
  - Subdomain Enumeration
  - Subdomain Discovery OSINT
tags:
  - osint
  - domain
  - dns
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Subdomain Discovery

> [!info]+ Key idea
>
> Subdomain discovery collects names below a domain from public sources and verifies them with DNS. A discovered name is a lead until it is checked, and every check must stay inside owned or authorised scope.

This note explains passive and direct discovery methods, how to filter false positives, and how to record results. All active examples use a domain the reader owns.

## Fundamentals

### What a subdomain is

A subdomain is a name below a registered domain in the DNS tree. For `api.example.com`, the subdomain is `api` and the registered domain is `example.com`. A subdomain may have its own records, including addresses, aliases, and mail records. A subdomain may also be delegated to a different zone.

Discovery means finding names that exist for a domain. It does not mean testing those names for weaknesses. The distinction keeps the work inside the boundaries of this vault. Those names are valuable because they show services that may not be linked from the main site. A public name can reveal a test service, a regional site, or a hosted platform. The names themselves are public data. The way they are collected determines whether the work is passive or direct.

### Why discovery matters in OSINT

An investigator uses subdomain names to build a map of public services. The map supports later questions. Which providers does the organisation use? Which names appear in certificates? Which names existed in the past? Which names are described in public documents? Each question needs a different source.

Discovery also has a defensive use. An organisation can inventory its own public names and compare them with an internal list. Unknown names may be forgotten services. This is an authorised self-audit. The same data in the hands of an attacker could be used to find weak targets. Keep defensive work inside the organisation.

### Scope and boundaries

Use owned or explicitly authorised domains for any direct testing. Passive sources may be read more broadly, but the same ethics apply to reporting. Passive sources such as public logs and archives can be read for general research. Do not run intrusive scans. Do not try to access admin panels, test credentials, or look for vulnerable systems. Do not probe discovered hosts beyond ordinary DNS verification unless the scope allows it.

> [!warning]+ Boundaries
>
> Never use discovery to find exposed credentials, private documents, secrets, or vulnerable third-party systems. Do not target private individuals. Respect rate limits and service terms. Keep a written scope before starting.

## Technical Internals

### Source categories

Discovery sources fall into two groups.

Passive sources publish data that was collected for another purpose. They do not send traffic to the target.

- Certificate Transparency logs record certificates issued for names.
- Passive DNS services record answers observed by sensors.
- Search engines index public pages and documents.
- Web archives store old pages and links.
- Public datasets and research repositories collect name lists.
- Robots files and site maps on the target site are public but are fetched directly.

Direct sources interact with the target or its DNS.

- Authorised zone transfers reveal every record in a zone.
- Wordlist queries against an owned authoritative server test candidate names.
- DNS verification of a candidate name resolves it.
- Fetching a public page confirms content.

### Discovery workflow

The diagram shows a safe order. Collect from passive sources first. Verify each candidate with DNS. Then decide whether the research question needs direct interaction. Stop when the question is answered.

```mermaid
flowchart TD
  A["Define domain and scope"] --> B["Read certificate logs"]
  B --> C["Read passive DNS and archives"]
  C --> D["Collect candidate names"]
  D --> E["Verify each name with DNS"]
  E --> F{"Wildcard answer"}
  F -->|Yes| G["Mark as unverified"]
  F -->|No| H["Check A, AAAA, CNAME records"]
  H --> I["Record source and time"]
  I --> J["Decide if direct interaction is needed"]
```

The wildcard branch matters. A wildcard record answers for any name under a zone. Without this check, a tool can report hundreds of false subdomains. Mark those candidates as unverified rather than deleting them. A reviewer can then see why they were excluded.

### Wildcard detection

To detect a wildcard on an owned zone, choose a name that is very unlikely to exist. Query it. If it returns an address, compare that address with the answer for a known name. Identical answers suggest a wildcard. Compare the record type and TTL as well. Some wildcards apply only to certain record types. Keep the test to one or two queries.

### Zone transfers and wordlists

An authorised zone transfer provides a complete list of names in a zone. It is the most reliable source when available. On a third-party zone, do not attempt a transfer. Wordlist testing sends a query for each candidate name. On an owned zone with a modest list, this is a legitimate audit. Use delays and stop when the question is answered. A large aggressive wordlist against a third party is intrusive and out of scope.

## Verification and Analysis

### Sources and confidence

| Source | Strength | Main limitation |
|---|---|---|
| Authorised zone transfer | Complete for that zone | Only with permission |
| Certificate log | Strong evidence a name was certified | Does not prove the host is live |
| Passive DNS | Shows observed answers | Coverage varies |
| Search engine | Shows public references | Incomplete and delayed |
| Wordlist query | Confirms a guessed name on owned zone | Only finds guessed names |
| Web archive | Shows historical use | Snapshots are sparse |

A name from one source is a lead. A name from two independent sources is corroborated. A name that also resolves in DNS is verified as a currently published name. A name that no longer resolves may still be real. Record it as historical.

### Label each finding

Use four labels in a discovery log.

- Observed: a source returned the name.
- Verified: DNS currently answers for it.
- Corroborated: two or more independent sources agree.
- Excluded: the answer came from a wildcard or an error.

This vocabulary keeps guesses out of findings. A report should say how many names were observed and how many were verified. It should not present the first number as the second.

### Common false positives

Wildcards are the largest source. The second is stale certificate data. A certificate may exist for a name that was never used, or that was retired. The third is shared infrastructure. A certificate for a platform host may mention a customer name in a subject alternative name. The fourth is case and encoding differences. Internationalised names may appear in several forms. Normalise before comparing.

> [!warning]+ Boundary
>
> Keep discovery read-only on third-party domains. Do not test discovered hosts for vulnerabilities. Do not try default logins or fetch private paths. Only owned or authorised targets may receive direct tests.

## Practical Implementation

### Query a certificate log with curl

`curl` sends requests using URLs. The crt.sh service exposes a public query interface for Certificate Transparency logs. The command below asks for names recorded for a reserved example domain.

```bash
curl -sS 'https://crt.sh/?q=example.com&output=json' | python -m json.tool | head -n 60
```

The query string `q` holds the domain. `output=json` requests structured data rather than a web page. Expected output is a JSON array of certificate records. Fields include the common name and the name value list. Extract names from those fields. An empty array means no matching certificate was found in that service's view. A slow response is common. Wait rather than retrying rapidly.

### Extract names with jq

`jq` is a JSON processor. Install it from a package manager if needed.

```bash
curl -sS 'https://crt.sh/?q=example.com&output=json' | jq -r '.[].name_value' | sort -u
```

The filter takes the `name_value` field from each entry. `sort -u` removes duplicates. Expected output is one name per line. A name may contain a wildcard prefix or newline separated values. Clean those before treating them as hosts. Code in this note is `NOT_TESTED`; treat the output description as illustrative.

### Verify with dig

```bash
dig +short A api.example.com
dig +short CNAME api.example.com
```

Each candidate is checked with one or more record queries. An empty result means no answer at that moment. It does not prove the name never existed. Store the query and the time for every candidate, including failures.

### Controlled wordlist check on an owned zone

The script below tests a small list against a domain you own. Install `dnspython` in a virtual environment with `python -m pip install dnspython`.

```python
import dns.resolver
import time

names = ["www", "api", "mail", "test", " staging"]
for label in names:
    name = label.strip() + ".example.com"
    try:
        answer = dns.resolver.resolve(name, "A")
        print("found", name, answer[0].to_text())
    except (dns.resolver.NXDOMAIN, dns.resolver.NoAnswer):
        pass
    time.sleep(1)
```

The loop sends one query per candidate and waits one second. `NXDOMAIN` means the name does not exist. `NoAnswer` means no A record was returned. Expected output lists only candidate names that returned an address. Replace the example domain with one you own. Do not point this script at third-party domains.

## Advanced Topics

### Automation limits

Public log services apply rate limits. A script should send a modest number of requests and cache results. A request that returns an error should be retried only after a delay. Store the raw response for each source. If a task needs thousands of names, use an official bulk interface instead of repeated web queries.

### Combining sources

The strongest workflow combines certificate logs, passive DNS, archives, and authoritative data. Each source contributes names that the others miss. Put all candidates in one table with columns for source, first observed time, verification status, and record type. Deduplicate only after recording each source. A name seen in three sources is more credible than one seen once.

### Enterprise self-audit

An organisation can run this workflow against its own domains on a schedule. Compare discovered names with an internal asset inventory. Look for names that were retired but still resolve. Look for certificates issued for names the organisation does not recognise. Review unexpected names as an internal incident, not as a public investigation.

### Investigator OPSEC

Certificate log queries go to a public service that can log requests. Wordlist queries go through a resolver. Use a dedicated research environment. Do not mix research with personal accounts. More guidance is in `10-Reporting-and-Operational-Security/`.

## Source Mechanics in Detail

Certificate logs record every certificate that a participating certificate authority issues. A certificate contains one or more names in its subject alternative name extension. A log query for a registered domain can return names that were never published on a web page. Some entries contain wildcard names, which should be recorded as patterns rather than hosts. Some entries are for internal names that a certificate authority should not have signed. Do not treat such an entry as proof of a vulnerability. It is a lead for an authorised owner to review.

Passive DNS services collect answers from sensors placed in networks. A sensor sees the queries and answers of its own users, not the whole internet. Coverage is therefore uneven. A name that appears in one service and not another is common. A passive record includes a first seen time and a last seen time. Those times describe when a sensor observed the answer, not when the record was created.

Search engines index text. A subdomain name may appear in a public document, a source code repository, or a forum post. A site operator may never link to the name from the main site. Search results are useful but delayed. An index entry can remain after a service is removed. Record the result URL and the date of the search.

Web archives store snapshots of pages. A link on an old page can reveal a name that no longer resolves. A snapshot is evidence of past content at a stated time. It is not evidence that the host was live on every day between snapshots.

## Normalisation and Deduplication

Names from different sources rarely arrive in the same form. A certificate may show an uppercase name. A log may show a Unicode form. A search result may include a trailing dot. A wildcard may appear as an asterisk and a dot. Normalise all names to lowercase absolute form without a trailing dot before deduplicating. Keep the original value in a separate column.

Never merge two names just because they resolve to the same address. Shared hosting and content delivery networks make address collisions common. Merge only when the names are textually identical after normalisation. Keep every source for each name, because source independence contributes to confidence.

A deduplicated table should include one row per unique name. Columns can hold the name, sources, first observation, last observation, record types, verification status, and notes. This structure supports sorting and review. It also prevents a reader from assuming that a single source represents the whole picture.

## Passing the Test of Verification

A name is verified when DNS returns an answer for it at the time of the check. Record the record type and the answering server. A name that returns only a negative answer is not verified, but it is not necessarily false. Certificate records can be correct for names that no longer resolve. Keep those names in a historical section.

Check for wildcards before reporting large numbers of names. If an impossible name resolves, mark the whole set as uncertain until you can distinguish explicit records from wildcard answers. On an owned zone, an authorised transfer gives the definitive list. On a third-party zone, state the limitation openly.

## Historical Background and Detailed Workflow

Subdomain discovery began as a manual task. Analysts read zone files, searched public pages, and guessed common names. Certificate Transparency changed the field because every issued certificate is recorded in a public log. Passive DNS added historical answers from many sensors. Search engines and archives added names mentioned in documents and old pages. Modern discovery combines all of these before any direct query is sent.

The order matters for OPSEC. Passive collection leaves no trace on the target. A direct query to an authoritative server may appear in logs. Starting with passive sources means the investigator can often answer the question without direct contact. When direct verification is needed, one DNS query per candidate is enough. There is no reason to fetch pages or probe ports for a name-mapping task.

A typical session has five stages. Define the domain and the question. Collect candidates from passive sources. Normalise and deduplicate the list. Verify candidates with DNS while checking for wildcards. Write the results with sources and timestamps. Each stage has a clear output. A name list with no sources is not usable evidence.

Certificates deserve special care. A certificate for a name proves that a certificate authority issued it at some time. It does not prove that a host is currently live. It does not prove the domain owner requested it in a business sense. Report the issuance as an observed fact from a log. Treat any claim about a live service as a separate finding that needs DNS verification.

## Worked Scenario

### Question and scope

A student owns a domain and asks which subdomains appear in public sources. The scope allows public log queries and DNS verification of that domain only.

### Collection and verification

The student queries a certificate log and receives a set of candidate names. A passive DNS source provides two additional names. The student queries a search engine for public references to the domain and records any new names. All candidates are placed in one table with the source named.

The student then queries a random impossible name under the domain. It returns no answer, so a wildcard is unlikely. Each candidate is checked with `dig`. Three return addresses, two return aliases, and the rest return no answer. All outcomes are recorded.

### Reporting

The report states the number of candidates from each source and the number verified. It lists the verified names with record types and times. It lists unverified names separately as historical leads. Limitations note that certificate logs do not show live hosts and that passive sources have incomplete coverage. No third-party system was contacted beyond public log services.

## Limitations and Common Mistakes

- A certificate does not prove a live host.
- A wildcard can create many false names.
- Passive sources have gaps and delays.
- A name that no longer resolves may still be genuine.
- Internationalised names need normalisation.
- A wordlist finds only guessed names.
- Direct queries reveal the researcher to DNS logs.
- Aggressive collection can break service terms.

Subdomain discovery is a collection task, not a conclusion. The output is a list of candidate names with sources. Verification turns a candidate into a current observation. Analysis turns several observations into a supported assessment. Keep those three stages separate in the report. A list that mixes them invites a reader to treat every guess as a confirmed host, which is the most common error in this kind of work. Keep the three stages in separate columns of the evidence table.

## Related Notes

- [[Certificate-Transparency]] explains the log system behind one major source.
- [[CNAME-Records]] helps interpret alias answers.
- [[Historical-DNS]] covers earlier observations of names.
- [[DNS-Records-Overview]] explains verification queries.
- [[DNS-Record-Analysis-Lab]] applies verification in a lab.

## References

- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Accessed 2026-11-27.
- [Certificate Transparency project](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [OWASP Amass documentation](https://github.com/owasp-amass/amass) — OWASP. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
