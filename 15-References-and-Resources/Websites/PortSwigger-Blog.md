---
title: PortSwigger Blog
module: References and Resources
category: Websites
resource_type: website
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - websites
  - web-security
  - burp-suite
  - vulnerability-research
  - vendor-research
url: https://portswigger.net/blog
related_modules:
  - 07-Web-Security
  - 08-Penetration-Testing
  - 15-References-and-Resources
---

# PortSwigger Blog

PortSwigger Blog is the technical blog of the company that makes Burp Suite, a web application security testing toolkit. It publishes vulnerability research, tool release notes, and links to the Web Security Academy (a free set of online labs). It is one of the few sources where a research post, a product feature, and a practice lab often refer to the same topic. See also [[Review-PortSwigger-Blog]].

> [!info]+ Key idea
>
> Use this blog for web vulnerability mechanics and for the reasoning behind Burp Suite features. Treat it as vendor research, and check any general claim against a standard or an independent source.

## Record at a glance

| Field | Value |
|---|---|
| Name | PortSwigger Blog |
| Official URL | https://portswigger.net/blog |
| Owner or publisher | PortSwigger Ltd. |
| Main topics | Web vulnerabilities, Burp Suite releases, scanning, research talks, hands-on labs |
| Content type | Vendor technical blog and product announcements |
| Technical depth | Intermediate to advanced for research; beginner for academy material |
| Publication frequency | Regular; observed site navigation lists research talks from 2026 |
| Target audience | Penetration testers, application security engineers, developers, bug bounty hunters |
| Access | Free blog; Burp Suite has free and paid editions; academy labs are free |
| Reliability assessment | High for PortSwigger tools and its own research; commercial interest must be kept in view |
| Related vault modules | `07-Web-Security/`, `08-Penetration-Testing/`, `15-References-and-Resources/` |
| Last verified | 2026-11-27 by direct fetch |

## Owner and why it matters

PortSwigger Ltd. is a commercial company. Its core product line is Burp Suite, used for manual and automated web application testing. The footer of the site lists product editions such as Burp Suite Community Edition, Burp Suite Professional, and Burp Suite DAST (Dynamic Application Security Testing, meaning automated scanning of a running application). It also lists the Web Security Academy and the blog under Insights.

That ownership shape determines how to read the site. When the company explains a new scanner check, it is the primary source for that check. When it explains a vulnerability class, it is a secondary source with strong practical experience. When it says its product is the best, that is marketing.

## Main content areas

The blog covers four related areas.

Vulnerability research is the most valuable. The site navigation lists topic pages for Cross-site scripting (XSS, injection of script into a page viewed by others), SQL injection (injection of query text into a database request), Cross-site request forgery (CSRF, forcing a user's browser to send an unwanted request), XML external entity injection (XXE, abusing XML parsing to read files or reach internal systems), Directory traversal, and Server-side request forgery (SSRF, making a server fetch a resource chosen by the attacker). These pages are better than a glossary because they connect to labs and tool behavior.

Tool news covers Burp releases, release notes, and features. Observed navigation included Burp Scanner, Burp Suite DAST, Burp Suite Community Edition, and Burp Suite Professional. The site also promotes Burp AT, described as agentic AI that extends human-led penetration testing.

Research talks and posts cover novel work. Observed examples include "CSS: the bomb inside your inbox" by Gareth Heyes at Black Hat USA 2026 and "Can AI Do Novel Security Research? Meet the HTTP Terminator" by James Kettle at Black Hat USA 2026 and DEF CON 34. The site also lists a "Web LLM attacks" lab from May 2026.

The Web Security Academy is a separate but linked resource. The site claims more than 270 labs, over 90,000 practitioners, and over 400,000 labs attempted annually. Those numbers come from the vendor page and should be treated as vendor-reported.

## How the site is organized

The blog index lists posts in reverse chronological order with an option to view older posts. Topic pages group material by vulnerability class. A navigation row links Products, Solutions, Research, Academy, Support, Company, and Blog. The Daily Swig section formerly used its own address but now redirects into the main PortSwigger site. This was observed during verification and is worth noting if you have old bookmarks.

A direct fetch of `https://portswigger.net/blog` returned the blog page with limited post text. A fetch of `https://portswigger.net/daily-swig` returned the main PortSwigger homepage. Both addresses work. The homepage carries more visible content than the blog index in an automated fetch.

> [!note]+ Access note
>
> Some parts of the site are rendered by scripts. An automated fetch may show navigation but few article bodies. A normal browser shows more. Do not conclude that the site is empty from a text-only fetch.

## How to use it in cybersecurity study

Use the site as a bridge between a vulnerability idea and a safe place to practice.

1. Pick a topic page, such as SSRF. Read the explanation.
2. Open the matching Web Security Academy lab. Run it only in the provided online lab or your own isolated environment.
3. Record the request and response in your own notes under `07-Web-Security/`.
4. Use Burp Suite Community Edition to repeat the test against the lab, not against a real site.
5. Return to the blog for a research post when you want the deeper edge case.

This loop works because the vendor controls all three layers. It also creates a blind spot. The vendor's explanation of a vulnerability is framed around the vendor's tooling. Add an independent definition from a standard or a paper when you write a general note.

For tool specifics, pair the blog with `15-References-and-Resources/` tool documentation and `08-Penetration-Testing/` practice notes. Keep authorization explicit. The labs are designed for practice. Real systems are not.

## Reliability assessment

Classify this as vendor research and technical documentation with a commercial purpose.

Accuracy is high for facts about Burp Suite. The company owns the product and publishes the release notes. Accuracy is also high for the details of vulnerabilities demonstrated in its own labs, because readers can reproduce them. Accuracy on industry trends is a matter of interpretation and should be compared with independent reporting.

Transparency is mixed. Research posts name authors and conferences. Product pages are clearly promotional. The site separates Research, Academy, and Blog in its navigation, which helps.

One caution concerns dates. A post about a scanner feature describes the product at that time. Burp changes often. Always check the release notes for the version you actually run.

## Strengths

- Direct link between explanation, lab, and tool.
- Deep research on HTTP and browser edge cases that general news sites miss.
- Free labs and a free tool edition lower the cost of practice.
- Topic indexes make it easy to find material by vulnerability class.
- Authors are named and present at public conferences.

## Limitations and cautions

- Vendor interest shapes which problems get attention.
- Product announcements can look like research. Read the label.
- Vendor-reported usage numbers are not independent measurements.
- Some page content needs a browser rather than a text fetch.
- The material assumes familiarity with HTTP requests and responses. A complete beginner should start with networking basics first.
- Labs must stay inside authorized environments. Do not point Burp at systems you do not own or have permission to test.

## Related vault modules

Paths below point to other modules and are written as text.

- `07-Web-Security/` for vulnerability classes and defenses.
- `08-Penetration-Testing/` for authorized testing workflows.
- `15-References-and-Resources/` for Burp Suite cheat sheets and tool documentation.

Related notes in this domain include [[Review-PortSwigger-Blog]] and [[00-Website-Index]].

## Prerequisites and vocabulary

A reader needs basic HTTP terms before using this site. A request is a message a browser sends to a server. A response is the server's reply. A header is a metadata line in a message. A parameter is a value in a request. A payload is the data used in a test. SSRF means Server-side request forgery, where an attacker makes a server fetch a chosen resource. XSS means Cross-site scripting, where script is injected into a page seen by others. CSRF means Cross-site request forgery, where a browser sends an unwanted request.

The academy teaches these, but a little background prevents frustration.

## The practice loop in detail

1. Choose one topic page and read it once.
2. Open the matching lab. Read the lab objective before touching a request.
3. Use Burp Suite Community Edition to view the request and response.
4. Change one value at a time. Record what changed in the response.
5. Solve the lab or reach a dead end. Write the dead end down.
6. Read the solution only after you have tried.
7. Write your own note with the mechanism and a defense.

Dead ends are valuable. They tell you which assumptions were wrong. A note that records only the solution hides the learning.

## Classifying a page

| Item | Type | Evidence weight |
|---|---|---|
| Vulnerability topic page | Explanation | Good for definitions; check a standard for normative detail |
| Research talk | Conference presentation | Follow the paper for results |
| Academy lab | Practice exercise | Not a real-world target |
| Product page | Sales material | Marketing |
| Release note | Tool fact | Primary for the tool |

The distinction matters most for product pages. They look technical because they contain feature names. They are still sales material.

## Common mistakes

- Assuming a lab target is a real site you may test.
- Reading a talk abstract and claiming the result.
- Copying a lab payload without understanding the parameter.
- Using an old Burp walkthrough against a new version.
- Treating a vendor definition as a formal standard.
- Skipping the defensive side of a vulnerability note.

## Study exercises

1. Pick a topic from the list of six. Write a definition in your own words without looking.
2. Run one lab in an authorized environment and write a five-line record.
3. Read one 2026 talk title and list three questions you would ask the author.
4. Compare a PortSwigger topic page with a formal specification. Note what each provides.

## Note maintenance guidance

Labs, talk titles, and release notes change. Keep the practice loop and the classification table. Record the six vulnerability topics as a stable checklist. Add vendor-reported numbers only with the date and the word claimed.

## Verification status

The address `https://portswigger.net/blog` was fetched directly on 2026-11-27 and returned the PortSwigger Web Security Blog page. The alternate address `https://portswigger.net/daily-swig` returned the main PortSwigger homepage. Status is `ACTIVE`. Ownership is taken from the site footer. Lab and practitioner counts are reported as vendor claims, not verified measurements.

## References

- [PortSwigger Blog](https://portswigger.net/blog) — PortSwigger Ltd. Accessed 2026-11-27.
- [PortSwigger homepage](https://portswigger.net/daily-swig) — PortSwigger Ltd. Accessed 2026-11-27.
