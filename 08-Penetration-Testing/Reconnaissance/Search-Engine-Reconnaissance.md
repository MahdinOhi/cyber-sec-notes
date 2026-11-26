---
title: Search Engine Reconnaissance
aliases:
  - Google Dorking Concepts
  - Search Index Reconnaissance
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - search
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Search Engine Reconnaissance

> [!info]+ Key idea
>
> Search engine reconnaissance uses a public index to find pages, files, and hostnames that a crawler has seen. It reveals a snapshot of what the target published, not a guarantee of what is live now.

> [!warning]+ Authorization boundary
>
> Search only in-scope domains and owned assets. Do not open or download private documents, bypass login walls, or test a system because it appeared in a result. A cached page is historical evidence.

---

## 1. Fundamentals

A search engine crawler visits public web pages and stores what it finds in an index. A query returns matching items from that index. Search engine reconnaissance is the practice of crafting queries that reveal useful facts about an in-scope target. People sometimes call this "dorking", but the professional term is search engine reconnaissance.

The source is the index, not the target. A query does not contact the target web server. That makes the technique passive with respect to the client. The search provider sees the query, so a tester follows its terms and uses an assessment account where needed.

What can a search index reveal? It can reveal subdomains that appear in links. It can reveal files that were accidentally published, such as configuration files or spreadsheets. It can reveal directory paths, error messages, and documentation. It can reveal job adverts that name internal technologies. It can reveal public profiles that describe staff roles. Each item is a lead until the tester verifies it.

Why does this matter? Because an adversary starts with the same queries. A tester who reproduces that view can advise the client on what is exposed. Removing an indexed file reduces real risk. Finding a forgotten file may also reveal an asset that belongs in the test scope.

A search result has a date or a crawl time in many cases. A cached copy may preserve a page that has since changed. A tester records the observation time and treats cached content as historical. A dead link in a result is not evidence of a live host.

The index is incomplete. Some pages require authentication. Some sites block crawlers. Some content exists only for a short time. A tester states these limits. An empty result set does not prove that a file or name does not exist.

The technique connects to others. [[Search-Engine-Operators]] gives the syntax of the query operators. [[Public-Code-Repository-Reconnaissance]] covers code hosts. [[Email-and-Organization-Information]] covers people and role data. This note explains the method and interpretation.

---

## 2. Core theory

Search engine reconnaissance follows a question-driven loop. The tester writes a question, selects operators, runs the query, records the results, and refines the question. The loop ends when new queries produce no new in-scope items.

Common questions include the following. Which subdomains of the in-scope domain are indexed? Which files with sensitive extensions are indexed? Which login or admin pages appear? Which public documents mention internal systems? Which third-party services appear in pages on the domain? Each question maps to a query shape.

Result types differ in value. A page title may reveal an application name. A URL path may reveal a directory structure. A snippet may reveal a version string. A cached copy may reveal old content. A tester records the type of result beside the item.

Index freshness varies. A heavily visited page may be crawled daily. A quiet page may be crawled rarely. A tester may find a name in a search result that no longer resolves. DNS verification is required before the name becomes an asset.

Operators narrow queries. A site operator restricts results to one domain. A file type operator restricts results to one extension. An exact phrase operator matches a literal string. A tester combines a small number of operators. Too many operators produce an empty result and hide useful data.

```mermaid
flowchart TD
  A["Question"] --> B["Select operators"]
  B --> C["Run query"]
  C --> D["Record result type and URL"]
  D --> E["Verify with DNS or direct request"]
  E --> F["Verified item"]
  E --> G["Historical lead"]
  F --> H["Refined question"]
  G --> H
  H --> B
```

The diagram shows the refinement loop. Verification splits results into verified items and historical leads. Both feed the next question.

Bulk querying needs care. Search providers limit automated access. A tester uses a modest number of manual queries for a small scope. For larger scopes, the tester uses an official application programming interface where available. A tester never scrapes a search provider against its terms.

Crawler behaviour creates blind spots. A site may use a `robots.txt` file that blocks a path. The search engine may honour it, so the path does not appear. That absence does not mean the path is safe. It means the index does not show it. A tester records the blind spot.

Search results may include content hosted by third parties. A PDF on a file sharing site may mention the client. That is a lead, not an in-scope asset. The tester reports it through the agreed channel and does not probe the third-party host.

---

## 3. Technical internals

An index entry has a URL, a title, a snippet, a crawl time, and sometimes a cached copy. The title comes from the page's title element. The snippet comes from text near the matching terms. The URL may include query parameters that reveal application structure. A tester reads all parts.

URL structure is informative. A path such as `/admin/` suggests an administrative interface. A parameter named `file` or `path` suggests a file inclusion feature. A parameter named `id` suggests a record lookup. A tester records these as leads for later validation. The presence of a parameter is not proof of a vulnerability.

File extensions help focus queries. Common interests include configuration files, logs, backups, documents, and source archives. A tester searches for extensions that are likely to hold configuration or personal data. Any such file found on an in-scope domain is handled under the data handling rules. The tester does not download more data than needed and reports the exposure.

Crawl metadata may include a timestamp. A tester records it. A page crawled years ago may no longer exist. A tester can request a cached copy where the provider offers one. The cache is historical evidence. A tester does not treat cached content as a live response.

Search engines may normalise results. Duplicate pages with different query strings can collapse into one result. A tester may see a canonical URL that differs from the original. Record the canonical form and note that it may hide variants.

Language and region affect results. A query may return different items in different regions. A tester records the region or language setting where relevant. A global organisation may have region-specific subdomains that appear only in local results.

Redirects complicate interpretation. A result URL may redirect to a different host. The tester checks whether the destination is in scope. A redirect to a third party is a scope boundary. The tester records the redirect and does not follow it into out-of-scope territory.

```mermaid
flowchart TD
  A["Search result URL"] --> B["Read title and snippet"]
  B --> C["Read path and parameters"]
  C --> D["Check crawl time"]
  D --> E{"Destination in scope?"}
  E -->|Yes| F["Verify and record"]
  E -->|No| G["Refer to client"]
```

The diagram shows a scope check before verification. A result that points outside the scope is referred, not tested. This protects the tester and the client.

Rate limiting and captchas appear during heavy use. A tester stops and records the event. Aggressive retries do not improve coverage and may breach terms. A tester can reduce the query count by combining operators carefully.

---

## 4. Practical implementation

Use a domain you own. The workflow finds indexed information about that domain.

1. Write five questions about the owned domain.
2. Run a site-restricted query for the domain.
3. Run a file type query for one extension of interest.
4. Run an exact phrase query for a known internal-looking string.
5. Record each result with its URL, title, snippet, and crawl time.
6. Verify any discovered hostname with a DNS query.
7. Mark cached-only results as historical.

```bash
# Example query strings for an owned domain, shown as data.
# site:lab.example.test
# site:lab.example.test filetype:pdf
# site:lab.example.test "internal"

# Verify a hostname discovered in a result.
dig dev.lab.example.test A +noall +answer
```

The first block lists query strings as text examples. A tester enters them in a search interface and follows its terms. The `dig` command verifies one discovered name. All verification targets the owned domain.

Expected output from a search query is a list of results with a title, a URL, and a snippet. Some providers show a crawl date or a cached link. Expected output from the DNS query is an answer or a negative status.

Interpretation is conservative. A result proves that a crawler saw content. A DNS answer proves current resolution. A cached copy proves historical content. A tester states which of the three supports each item.

Common errors include an overly narrow query that returns nothing, a result that points to a third-party host, a redirect to an out-of-scope domain, and a cached page mistaken for a live page. Record each event and adjust the question.

Limitations include crawler blind spots, regional differences, and deleted content. A tester states that the index is a partial snapshot. A negative result is not proof of absence.

Defensive relevance is clear. An organisation can run the same queries on its own domain. It can remove indexed files, add authentication where needed, and review what public documentation reveals. It can request removal of cached copies where the provider supports it. These steps reduce the public snapshot.

---

## 5. Advanced practice

Enterprise search reconnaissance is part of a wider OSINT program. The team keeps a query catalogue with the question, the operator set, the provider, and the date. A new tester can repeat the queries and compare results. A diff between runs highlights new exposure.

Discovery of exposed files needs a careful response. A tester records the file name, the indexed path, and the crawl time. The tester does not download the full content unless the scope allows it. The report describes the exposure and recommends removal. If the file contains personal data, the tester follows the data handling rules and reports the category without copying values.

Correlation links results to other sources. A subdomain found in a search result may also appear in a certificate log. A file path found in an index may match a parameter seen in a public code repository. Agreement raises confidence. [[Reconnaissance-Data-Correlation]] explains the scoring.

Search engines are not the only index. Specialised search services index internet-connected devices and public buckets. A tester uses them only within the scope. A result from such a service is a lead that requires authorization before any interaction.

Automation must respect providers. An official API is preferred. A tester stores raw result metadata, not just URLs. The pipeline records the query string and the run time. [[Reconnaissance-Automation]] describes the design.

Trade-offs involve query volume and yield. Broad queries find many results but much noise. Narrow queries are clean but may miss exposure. A tester starts broad to find patterns, then narrows to confirm. The loop ends when new queries repeat known items.

> [!important]+ Snapshot rule
>
> A search result is a snapshot. State the crawl or observation date beside every item. Do not describe a cached page as live.

---

## Guided lab exercise

The objective is to find indexed information about a domain you own. Prerequisites are a domain, a search interface, and a DNS query tool. Record all result metadata in a table.

Follow these steps. First, write five questions. Second, run a site-restricted query for each question. Third, add a file type or phrase operator to one query and repeat. Fourth, record the URL, title, snippet, and crawl time for each result. Fifth, note any result that points outside the owned domain. Sixth, verify discovered hostnames with DNS. Seventh, classify each item as live, historical, or out of scope.

Expected observations include indexed pages, a few file results, and possibly a hostname that no longer resolves. A cached link may be present. A result may redirect. All of these outcomes are normal.

Interpretation requires care. State that the index is a snapshot. State which items were verified. State which items are historical. Refer out-of-scope results to the client without probing them. Do not claim the domain has no other exposure.

Cleanup is read-only. Delete any downloaded content after the exposure is recorded. Keep the metadata table as evidence. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to explain why a search result is a snapshot and why a query does not contact the target. At the core theory level, the reader should be able to describe the collection loop and the role of operators in narrowing a question. At the internals level, the reader should be able to name the parts of an index entry and explain why a redirect creates a scope boundary. At the practical level, the reader should be able to run a small set of queries on an owned domain, record the metadata, and verify a discovered hostname with DNS. At the advanced level, the reader should be able to design a query catalogue, classify results by confidence, and turn an exposed file into a clear remediation recommendation.

These checkpoints also reveal common gaps. A reader who can run queries but cannot explain crawl lag will misread cached content. A reader who can list operators but cannot explain scope boundaries may probe a third-party host. A reader who can find a file but cannot describe the data handling rule may copy private values into a report. The five levels exist to close those gaps in order.

A practical self-test is to take one result and write four sentences about it. The first sentence states what the index returned. The second states when it was observed. The third states what a second source confirmed. The fourth states what remains unknown. A student who can write those four sentences is ready to move to the next note in the module.

## Result classification table

| Result type | What it proves | Verification needed |
|---|---|---|
| Indexed page | A crawler saw the page | Live request if in scope |
| Cached copy | Content existed at crawl time | None for historical claim |
| File result | A file was reachable when crawled | Authorization before download |
| Hostname in link | A name was referenced | DNS query |
| Third-party result | Content elsewhere mentions the target | Refer, do not probe |

## Case note: an indexed configuration lead

Consider a lab domain that is owned by the tester. A search query restricted to that domain returns a result for a file with a configuration extension. The snippet shows a line that contains an internal hostname. The result has a crawl time from several months ago. A request to the current URL returns a not found status. This case shows how to handle an indexed lead without drawing the wrong conclusion.

The tester records four facts. First, the index saw the file at the crawl time. Second, the snippet contained a hostname string. Third, the file is not reachable now. Fourth, the hostname may or may not still exist. Each fact has a different source and a different strength. The index is strong evidence of past publication. The current request is strong evidence of present unavailability. The hostname is a lead.

The tester then verifies the hostname through DNS. If the name resolves, it becomes an in-scope asset for enumeration. If it does not resolve, it stays a historical lead. If it resolves to a shared address, the tester checks the certificate before accepting it. A shared address may belong to a hosting provider rather than to the client.

Next, the tester checks public code for the same hostname. A match in a public repository may explain why the hostname became public. The tester records the repository path as a source. If no match exists, the tester records that the origin of the exposure is unknown. An unknown origin is a valid finding.

The report describes the exposure without copying sensitive values. It states the file name, the crawl time, the category of data exposed, and the recommended action. The action is usually to remove the file and review how it was published. If the file was cached, the owner may request removal of the cached copy. The tester does not attempt to access other files listed in the snippet.

The defensive lesson is simple. An index is a long-lived memory of a public mistake. Removing a file today does not remove the historical record immediately. Organisations should review indexed results regularly and act on exposures they find. A tester can recommend that review as a remediation item.

## Common mistakes

- Treating a search result as a live response.
- Downloading exposed files without a data handling rule.
- Probing a third-party host found in a result.
- Using too many operators and missing results.
- Forgetting to record the crawl date.

## Defensive perspective

Run the same queries against your own domains. Remove files that should not be public. Review public documents for internal details. Use authentication for administrative interfaces. Ask providers to remove cached copies of sensitive pages where possible. Monitor for new indexed results over time.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [ATT&CK Technique: Search Victim-Owned Websites](https://attack.mitre.org/techniques/T1594/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — RFC Editor. September 2022. Accessed 2026-11-26.
- [Google Search Help: Search operators](https://support.google.com/websearch/answer/2466433) — Google. Current help documentation. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
