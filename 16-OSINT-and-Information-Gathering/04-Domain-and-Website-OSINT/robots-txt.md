---
title: robots.txt
aliases:
  - Robots Exclusion Protocol
  - Robots File
tags:
  - osint
  - website
  - standards
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# robots.txt

> [!info]+ Key idea
>
> robots.txt is a public text file that asks crawlers which paths they may visit. analysts read it to learn a site's intended public structure and to respect the publisher's wishes. It is a request, not an access control, and a listed path is not automatically a secret.

The robots.txt file sits at the root of a web host, for example `https://example.test/robots.txt`. It is one of the oldest conventions on the web. For an OSINT analyst it serves two purposes. First, it tells the analyst where the publisher prefers crawlers not to go, which the analyst should respect. Second, the `Disallow` lines often name real directories, which reveals site structure without any probing. This note explains the format, the matching rules, the limits and the safe way to use the file. Related material appears in [[sitemap-xml]], [[Public-Website-Structure]] and [[Passive-vs-Direct-Collection]].

## 1. Fundamentals: definition, purpose and importance

robots.txt is a plain text file with a simple line-oriented format. It was created in the mid-1990s so that early web crawlers would not overwhelm servers or index unwanted pages. The convention was documented informally for many years and was finally standardized as RFC 9309 in 2022. The formal name is the Robots Exclusion Protocol, often shortened to REP.

The file contains groups of rules. Each group begins with one or more `User-agent` lines. Those lines name the crawlers the group applies to. The `Disallow` line names a path that the crawler should not fetch. The `Allow` line permits a path inside a broader disallowed area. The `Sitemap` line gives the location of the site's sitemap. Some crawlers also recognize `Crawl-delay`, which asks for a minimum pause between requests, but that directive is not part of the core standard.

Why is this important? For a crawler operator, robots.txt is a matter of politeness and compliance. A crawler that ignores it can overload a small server or index pages the owner considers private. For an OSINT analyst, the file is a free map. A `Disallow: /internal/` line tells the analyst that an `/internal/` path exists. An analyst may record that observation. The analyst must not then try to fetch unauthorized content behind it.

Terminology to learn. A user agent is the string a client sends to identify itself. `*` is the wildcard that means all crawlers. A path is the part of a URL after the host name, such as `/admin/`. A rule group is a set of directives that share a user agent. A match occurs when a requested path satisfies an `Allow` or `Disallow` rule.

A simple example shows the format. The first group applies to all crawlers and blocks three paths. The second group gives a specific instruction to one crawler.

```text
User-agent: *
Disallow: /private/
Disallow: /tmp/
Allow: /public/
Sitemap: https://example.test/sitemap.xml

User-agent: BadBot
Disallow: /
```

The file says that all crawlers should avoid `/private/` and `/tmp/`, that `/public/` is allowed even if a broader rule would block it, and that a sitemap exists. A crawler named BadBot is asked to avoid everything.

## 2. Technical internals: how crawlers interpret the file

A crawler finds robots.txt by convention. For a URL such as `https://example.test/a/b`, the crawler fetches `https://example.test/robots.txt`. The file is tied to a scheme, host and port. A site on port 8443 needs its own file at that port. A redirect of robots.txt is followed only in limited cases; RFC 9309 describes strict rules for redirects.

The crawler then parses the file into groups. Parsing is line based. Comments start with `#` and run to the end of the line. Blank lines are ignored. Directive names are case insensitive in practice, but path values are case sensitive because URLs are case sensitive. A group continues until the next `User-agent` line that starts a different group.

Matching follows a precise algorithm. When a crawler wants a path, it finds the group whose user agent matches its own name most specifically. A crawler whose name is `Googlebot` prefers a `User-agent: Googlebot` group over a `User-agent: *` group. If several groups match, the crawler uses the most specific one. Inside the group, the crawler collects every `Allow` and `Disallow` rule whose path is a prefix of the requested path. The rule with the longest matching path wins. If an `Allow` and a `Disallow` have equal length, `Allow` wins. If no rule matches, access is allowed.

Wildcards extend matching. An asterisk `*` matches any sequence of characters. A dollar sign `$` marks the end of the path. For example, `Disallow: /*.pdf$` blocks every path ending in `.pdf`. Without the dollar sign, the same rule would also match `file.pdf?download=1`. Google documents this behaviour in its crawler documentation. Not every crawler supports wildcards, so results can differ between tools.

Crawl-delay is a convention rather than a standard directive. Some crawlers honour it, others ignore it. Googlebot, for instance, uses its own adaptive rate controls and does not rely on Crawl-delay. An analyst who writes automation should impose a conservative delay regardless of what the file says.

The `Sitemap` directive is an exception to the path-matching rules. It may appear anywhere in the file, does not belong to a group and takes an absolute URL. A crawler uses it to discover the sitemap, which is covered in [[sitemap-xml]].

The following flowchart shows the decision process a crawler applies to one request.

```mermaid
flowchart TD
  A["Crawler wants a path"] --> B["Fetch robots.txt once"]
  B --> C["Parse groups and rules"]
  C --> D["Choose most specific user-agent group"]
  D --> E["Collect matching Allow and Disallow rules"]
  E --> F{"Any rule matches"}
  F -->|No| G["Fetch allowed"]
  F -->|Yes| H["Longest match wins"]
  H --> I{"Winning rule is Allow"}
  I -->|Yes| G
  I -->|No| J["Skip fetch"]
```

The diagram matters because it shows that robots.txt is evaluated before a request. It is a crawler instruction, not a server-side gate. The server itself does not consult the file when it answers a request.

## 3. Verification and analysis: reliability, false positives and limits

robots.txt is public material and easy to read, but its meaning is often overstated. The most important limit is that the file expresses a request. It does not block access. A client can ignore it, and a server may serve a disallowed path to a normal browser. Analysts must never describe a disallowed path as protected by robots.txt.

A second limit is inconsistency between implementations. Different crawlers interpret wildcards, case and group selection differently. A path that one crawler treats as allowed may be skipped by another. RFC 9309 reduced the ambiguity but did not force every tool to comply. When an analyst uses a tool's "robots check" result, the tool version matters.

False positives appear in several ways. A stale file may disallow a directory that was deleted years ago. A marketing site may copy a robots.txt template from another project, so the listed paths do not describe the current site. A disallowed path may be a decoy placed to attract attention. A wildcard rule may be broader than intended because the publisher misunderstood the syntax.

Corroboration improves interpretation. Compare the disallowed paths with the entries in [[sitemap-xml]]. If a path appears in both, it is likely a real public page that the publisher prefers crawlers to skip. Compare with [[Public-Web-Archives]] to see whether a path was ever captured. Compare with public search results; a disallowed page can still be indexed if other sites link to it. These comparisons produce an assessment about site structure, not a claim about security.

Confidence should be labelled. An observed fact is the literal content of the file at a stated time. A source claim is the publisher's instruction. A corroborated finding is a path confirmed by a second public source. An analytical assessment is the guess that a directory exists and serves a particular purpose. An unverified assumption is that a disallowed path contains something valuable. Avoid the last one entirely.

Ethical boundaries are firm. Reading robots.txt is passive and acceptable. Using the file as a to-do list of interesting paths to probe is not acceptable without explicit authorization. Do not fetch disallowed paths to see what happens. Do not treat the file as a vulnerability disclosure. If an analyst owns the site, a self-audit can check whether the file accidentally blocks useful public pages.

A reputation flag or geolocation result has the same discipline. A disallowed path says nothing about who operates a site or whether the site is malicious. Keep infrastructure findings separate from claims about people.

## 4. Practical implementation: commands and code

The following examples are safe, read-only operations against an owned or authorized domain. All output is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Retrieve the file with `curl`. The `-sS` flags keep progress quiet but show errors. The `-i` flag includes response headers so the analyst can see the status code and content type.

```bash
curl -sS -i https://example.test/robots.txt
```

Expected output begins with an HTTP status line such as `200 OK`, followed by headers and the file body. A `404 Not Found` means the site has no robots file; crawlers then assume no restrictions. A `403 Forbidden` means the file could not be read, which some crawlers treat as a full disallow. Common errors include a redirect to a login page and a file served with the wrong content type.

Follow redirects when checking whether the canonical host is used:

```bash
curl -sS -L -D - -o /dev/null https://example.test/robots.txt
```

The `-D -` flag prints headers and `-o /dev/null` discards the body. This shows whether the file lives on `www` or a bare domain, which matters because robots.txt is host specific.

Python can parse groups and report the longest matching rule. This script reads a local file that the analyst saved, so it performs no network access.

```python
from pathlib import Path

def parse_groups(text):
    groups = {}
    current = []
    for raw in text.splitlines():
        line = raw.split("#", 1)[0].strip()
        if not line or ":" not in line:
            continue
        key, value = (part.strip() for part in line.split(":", 1))
        key = key.lower()
        if key == "user-agent":
            if not current:
                current = groups.setdefault(value.lower(), [])
            elif value.lower() not in groups:
                groups[value.lower()] = current
                current = groups[value.lower()]
        elif key in ("allow", "disallow") and current is not None:
            current.append((key, value))
    return groups

def longest_match(rules, path):
    matches = [(kind, p) for kind, p in rules if p and path.startswith(p)]
    if not matches:
        return None
    return max(matches, key=lambda item: len(item[1]))

text = Path("robots.txt").read_text(encoding="utf-8")
groups = parse_groups(text)
rules = groups.get("*", [])
print("Longest match for /private/doc.pdf:", longest_match(rules, "/private/doc.pdf"))
```

The objective is to turn a text file into a structured rule set. `split("#", 1)` removes comments. `setdefault` groups rules under a user agent. `longest_match` applies the longest-prefix rule. Expected output is a tuple such as `('disallow', '/private/')`. Common errors include an empty path value, which means "allow all" in `Disallow`, and mixed line endings. The limit is that this simplified parser does not implement full wildcard handling or group specificity; it is a teaching example, not a production crawler.

For a quick list of disallowed paths from the command line, `grep` is enough:

```bash
grep -i '^disallow:' robots.txt
```

The `-i` flag ignores case. Expected output is one directive per line.

## 5. Advanced: automation, multi-source and enterprise self-audit

Automation should record the exact URL, retrieval time and raw file hash. robots.txt can change without notice. A change in the file is a useful signal about a site's policy, but it is still an observation. Store previous versions so a report can state what the file said on a given date.

Multi-source workflows use robots.txt as one input among several. Combine it with [[sitemap-xml]] for a public page inventory, with [[Certificate-Transparency]] for hostnames and with [[Public-Website-Structure]] for the link graph. If a hostname appears in a certificate but not in the sitemap or robots file, it may be a staging or legacy host. That is an assessment to verify, not a finding to assert.

Operational security is straightforward because reading robots.txt is passive. The request still reaches the target's server and may appear in logs. Use a research profile and a modest request rate. Do not check robots.txt repeatedly in a tight loop.

Enterprise self-audit is a valuable defensive use. An organization can check that robots.txt does not block important public documentation, that the `Sitemap` URL is correct, and that stale paths are removed. A common mistake is copying a disallow list from a development environment into production, which hides legitimate pages from search engines. Another is relying on robots.txt to keep a directory out of search results; the reliable control is authentication or removal, not a text file.

Common mistakes and misconceptions deserve a final summary. robots.txt is not encryption. It does not prevent access. It does not guarantee de-indexing; a page already in an index may remain until the crawler revisits and sees the new rule. It does not apply to subdomains, which need their own files. It does not reliably hide a path from determined visitors. Analysts who state any of these as facts reduce the trustworthiness of their reports.

> [!warning]+ Boundaries
>
> Read robots.txt to understand and respect a publisher's stated preferences. Do not probe disallowed paths without explicit authorization. Use public, owned or authorized material only. A listed path is an indicator of structure, not proof of content or wrongdoing.

## 6. Historical background and evolution

The robots.txt convention was proposed by Martijn Koster in 1994 during a discussion among early crawler developers. The goal was simple: give site owners a way to ask crawlers to avoid certain paths. Different search engines implemented slightly different rules, and the `Crawl-delay` and `Host` directives grew out of those implementations. For almost three decades the protocol was a de facto standard without a formal specification.

RFC 9309 was published in 2022. It documented the existing behaviour, clarified group selection and longest-match rules, and described how redirects should be handled. The standard did not add enforcement. It recorded what cooperative crawlers already did. Understanding this history explains why older tools behave differently from new ones.

## 7. Components and responsibilities

| Directive | Meaning | Scope |
|---|---|---|
| `User-agent` | Names the crawler the group applies to | Starts a group |
| `Disallow` | Asks the crawler to skip a path | Path prefix within the group |
| `Allow` | Permits a path inside a disallowed area | Path prefix within the group |
| `Sitemap` | Gives the sitemap URL | Applies to the whole file |
| `Crawl-delay` | Requests a pause between requests | Convention, not core standard |
| `#` comment | Explains a rule to humans | Ignored by parsers |

The table helps an analyst read a file quickly. Each directive has a different scope, and confusing them leads to wrong conclusions.

## 8. Common mistakes and misconceptions

The most serious mistake is describing robots.txt as protection. It is a request that cooperative crawlers follow. It does not stop a browser, a script or a person. A report that calls a disallowed path "protected" is technically wrong.

A second mistake is assuming the file applies to subdomains. Each host needs its own file. A disallow rule on `example.test` says nothing about `blog.example.test`.

A third mistake is misreading wildcards. Not every crawler supports them, and a rule written for Google may be ignored elsewhere. State which crawler behaviour is being discussed.

## 9. Worked scenario

An analyst reviews robots.txt for a domain the analyst owns. The file disallows `/drafts/` and names a sitemap. The analyst records the disallowed path as an observation about intended structure, checks that the sitemap URL works, and notices that `/drafts/` still appears in an old archived capture. The report states that the publisher asked crawlers to skip the path and that an older capture exists. It does not claim that the path is secret or protected.

## Supplementary discussion

### Reading a complex file

Real robots files often contain several groups. Read them one group at a time. For each group, note the user agents, then list the disallow and allow paths in order. Mark the sitemap directive separately because it belongs to the whole file. Note any crawl-delay as a convention rather than a rule.

After reading, test a few representative paths mentally. Choose a path that is disallowed, a path allowed by exception and an unlisted path. Apply longest-match reasoning. This practice reveals mistakes in the file and reduces misreading.

### Directive behaviour summary

| Situation | Result for a cooperative crawler |
|---|---|
| No robots file present | All paths allowed |
| Empty disallow value | All paths allowed |
| Disallow slash only | Whole site avoided |
| Allow inside disallowed path | Allowed path wins on equal length |
| Longer disallow and shorter allow | Longer rule wins |
| Crawl-delay present | Honoured only by some crawlers |

### A longer worked case

An analyst reviews the robots file of an owned site. The first group applies to all crawlers and disallows `/staging/` and `/private/`. A later group applies to one named crawler and disallows nothing. The sitemap line points to a host that redirects to the www domain.

The analyst records the two disallowed paths as evidence of sections the publisher prefers crawlers to skip. Because the domain is owned, the analyst checks whether the sitemap URL resolves and finds it does after a redirect. The report names both the original and final URL. The analyst does not fetch the disallowed paths.

An archived capture from two years earlier shows that `/staging/` was once linked from the home page. The analyst records that as a historical observation. The current status of the section remains unknown. This careful wording separates past evidence from current fact.

### Defensive perspective

An organization should treat robots.txt as a public policy document. Keep it short, remove paths that no longer exist, and make sure the sitemap URL is correct. Do not place secrets in disallowed paths and expect them to stay hidden. If a path must not be public, protect it with authentication or remove it.

Review the file after a migration. A common mistake is carrying over a disallow list from a staging environment, which blocks search engines from legitimate public pages. Another is using a wildcard rule that unintentionally blocks assets needed for page rendering.

## Glossary
- User agent: The string a client sends to identify itself.
- Wildcard: An asterisk that matches any sequence of characters.
- Rule group: Directives that share a user agent.
- Longest match: The rule with the longest matching path wins.
- Crawl-delay: A convention asking for a pause between requests.
- Directive: A single instruction line in the file.
- Sitemap directive: A line giving the absolute sitemap URL.

## Review questions
1. Is robots.txt an access control?

   Answer: No. It is a request that cooperative crawlers follow.
2. Which rule wins when lengths match?

   Answer: Allow wins over Disallow.
3. Does the file apply to subdomains?

   Answer: No. Each host needs its own file.

## References

- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. September 2022. Accessed 2026-11-27.
- [Google Search Central — Introduction to robots.txt](https://developers.google.com/search/docs/advanced/robots/intro) — Google. Accessed 2026-11-27.
- [Google Search Central — robots.txt specification and supported directives](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt) — Google. Accessed 2026-11-27.
- [robots.txt.org — The Web Robots Pages](https://www.robotstxt.org/) — Martijn Koster. Accessed 2026-11-27.
- [Sitemaps.org — Protocol](https://www.sitemaps.org/protocol.html) — Sitemaps.org. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
- [MDN Web Docs — URL](https://developer.mozilla.org/en-US/docs/Web/API/URL) — Mozilla. Accessed 2026-11-27.
