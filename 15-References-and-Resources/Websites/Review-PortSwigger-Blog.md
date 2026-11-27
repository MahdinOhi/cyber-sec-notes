---
title: Review of PortSwigger Blog
module: References and Resources
category: Websites
resource_type: review
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - review
  - websites
  - web-security
  - burp-suite
  - vulnerability-research
url: https://portswigger.net/blog
related_modules:
  - 07-Web-Security
  - 08-Penetration-Testing
  - 15-References-and-Resources
---

# Review of PortSwigger Blog

This review evaluates the PortSwigger Blog as a learning source. It extends the directory entry in [[PortSwigger-Blog]] with a deeper look at content areas, starting pages, the strongest technical material, practical value, source reliability, limits, and the tasks it fits best.

> [!info]+ Key idea
>
> This is the best free source in the directory for moving from a web vulnerability idea to a practice lab and then to a tool feature. The same vendor controls all three layers, which is both the strength and the bias.

## Record at a glance

| Field | Value |
|---|---|
| Name | PortSwigger Blog |
| Official URL | https://portswigger.net/blog |
| Owner or publisher | PortSwigger Ltd. |
| Main topics | Web vulnerabilities, Burp Suite, scanning, research talks, labs |
| Content type | Vendor technical blog, product announcements, research |
| Technical depth | Intermediate to advanced for research; beginner for academy labs |
| Publication frequency | Regular; 2026 talks and posts listed |
| Target audience | Penetration testers, application security engineers, developers, bug bounty hunters |
| Access | Free blog and labs; Burp Suite has free and paid editions |
| Reliability assessment | High for own tools and research; commercial interest elsewhere |
| Related vault modules | `07-Web-Security/`, `08-Penetration-Testing/`, `15-References-and-Resources/` |
| Last verified | 2026-11-27 by direct fetch |

## 1. Overview

PortSwigger makes Burp Suite, a toolkit for web application security testing. The blog is the company's technical publication. It covers vulnerability research, product changes, and links to the Web Security Academy, a free set of browser-based labs.

The value of this source comes from the connection between those parts. A researcher finds an edge case in HTTP handling. The company explains it on the blog. A lab lets a reader practice the same class of flaw. A Burp feature may support the test. Few other sources give you that chain in one place.

The ownership is a commercial company. That is not hidden. The site sells products. Research posts, release notes, training material, and sales pages live on the same domain. A skilled reader separates them.

The text fetch of the blog index on 2026-11-27 returned the page title and navigation but few article bodies. The alternate Daily Swig address returned the main homepage with more visible content. Both addresses work. This review does not invent a headline list that the fetch did not show.

## 2. Main content areas

The site navigation identifies four areas that matter for study.

Vulnerability topic pages are the most useful reference layer. The navigation lists Cross-site scripting (XSS, injection of script into a page seen by other users), SQL injection (injection of query text into a database request), Cross-site request forgery (CSRF, forcing a browser to send an unwanted request), XML external entity injection (XXE, abusing XML parsing to read files or reach internal systems), Directory traversal, and Server-side request forgery (SSRF, making a server fetch a resource chosen by the attacker). Each topic connects explanation, labs, and tooling.

Research posts cover original findings. Observed talks included "CSS: the bomb inside your inbox" by Gareth Heyes at Black Hat USA 2026 and "Can AI Do Novel Security Research? Meet the HTTP Terminator" by James Kettle at Black Hat USA 2026 and DEF CON 34. A Web LLM attacks lab was listed as the latest lab in May 2026. These show that the company works on parsing, browser behavior, and AI-related attack surfaces.

Product content includes Burp Suite editions, Burp Scanner, Burp Suite DAST (Dynamic Application Security Testing, automated testing of a running application), and Burp AT, described as agentic AI that extends human-led testing. Release notes belong here.

The Web Security Academy is the practice layer. The site reports more than 270 labs, more than 90,000 practitioners, and more than 400,000 labs attempted annually. Those are vendor-reported numbers. They indicate scale, not independent measurement.

## 3. Recommended starting pages

1. The blog index at `https://portswigger.net/blog`. Use the View older posts link to go back.
2. The Research area from the top navigation. This filters out product news.
3. The Web Security Academy entrance. Create no account unless the lab requires it. Read the lab rules.
4. One topic page, preferably SSRF or XSS. Read the explanation before the lab.
5. One research talk page from the observed 2026 talks. Read the abstract before any linked paper.
6. Burp Suite Community Edition documentation for the tool you will use. Keep that separate from the blog.

Start with a topic you already understand from `07-Web-Security/`. The first lab should confirm knowledge, not introduce a brand new idea.

> [!note+] Browser requirement
>
> Some content renders through scripts. Use a normal browser for the lab and the full posts. A text fetch confirms the address but may show only navigation.

## 4. Best technical resources

The topic pages are the best general resource. They are short, but they connect to labs. That makes them better than a static glossary.

The research talks are the best advanced resource. "CSS: the bomb inside your inbox" points to browser parsing behavior. "The HTTP Terminator" points to HTTP request smuggling or desync research by a named author. Follow the talk to the full paper or white paper before you write a technical note. A talk title is not a result.

The Web LLM attacks lab is the best current example of an emerging topic. It treats large language model applications as an attack surface. That fits a future section of `07-Web-Security/`.

Release notes are the best resource for tool accuracy. If a lab walkthrough uses an older Burp interface, check the current release notes before you copy the steps.

The vulnerability topic list also functions as a checklist. XSS, SQL injection, CSRF, XXE, directory traversal, and SSRF cover a large share of common web application findings. Use that list to audit your own notes for gaps.

## 5. Practical value

The source gives a repeatable learning loop.

1. Read a topic explanation on the blog or academy.
2. Open the matching lab. Run it only inside the academy or an isolated environment you control.
3. Capture the request and response in Burp Suite Community Edition.
4. Write your own note in `07-Web-Security/` with the mechanism, the request pattern, and the defense.
5. Read a research post when you want the edge case.

That loop turns reading into practice. It is the main reason to prefer this blog over a general news site.

For tool practice, pair the blog with `08-Penetration-Testing/` and the Burp Suite cheat sheet in `15-References-and-Resources/Cheat-Sheets/`. Keep the authorization boundary explicit. The labs are built for testing. Real applications are not.

Practical value is lower for defenders who need policy, procurement, or compliance material. The site is focused on testing craft.

## 6. Source reliability

Classify this as vendor research plus technical communication with a commercial purpose.

Reliability is highest when the company describes its own product. It owns the release notes. Reliability is high for vulnerabilities demonstrated in its labs, because a reader can reproduce them. Reliability is medium for general statements about web security trends, and low for product superiority claims.

The review process differs from academic peer review. Research posts are reviewed internally and presented at conferences such as Black Hat and DEF CON. Conference selection is a filter, but it is not the same as journal review.

Transparency is reasonable. Authors are named on talks. Topic pages are public. Labs are open. Product pages are clearly promotional when you look at them.

Three rules keep the source safe. Check the label: research, lab, or product. Check the date, because Burp changes quickly. Check an independent source before you state a general web security fact in your own writing.

> [!warning+] Vendor framing
>
> A vulnerability explanation from a tool vendor tends to end with a tool feature. That is useful for practice. It is not a neutral comparison of defenses.

## 7. Limitations

- Commercial interest shapes topic selection.
- Product announcements can resemble research posts.
- Vendor-reported usage numbers are not independent.
- Some page content requires a browser. A text fetch may look empty.
- The material assumes HTTP knowledge. Beginners need networking basics first.
- Labs require disciplined scope. Never aim a tool at a system without permission.
- A post describes the product at its publication date. Current behavior may differ.

## 8. Recommended use cases

| Study task | How the site helps |
|---|---|
| Learn a web vulnerability class | Topic page plus matching lab. |
| Practice with Burp Suite | Community edition and academy labs. |
| Study advanced HTTP edge cases | Research talks by named authors. |
| Explore AI application attacks | Web LLM attacks lab and related posts. |
| Keep a tool skill current | Release notes and product documentation. |
| Build a lab note collection | Repeatable loop from explanation to captured request. |

The site is a poor fit for standards interpretation, official regulatory text, or independent product comparisons. Use official documentation and research portals for those.

## Comparison with alternative sources

| Source | Strength | Weakness | Use with this site |
|---|---|---|---|
| [[OWASP-Blog]] | Community project status | Few hands-on labs | Supply project and guidance context |
| [[Naked-Security]] | Vulnerability advisories | Mixed product content | Supply independent advisory view |
| [[USENIX-Website]] | Peer-reviewed web security research | Dense reading | Supply reviewed evidence |
| [[Bleeping-Computer]] | Fast news on live flaws | Mixed with commerce | Supply current incident context |

The blog is strongest at the middle layer: between a definition and a research paper. Nothing else in the directory joins a lab to a tool feature as tightly.

## Guided reading plan

1. Week one: read the six vulnerability topic pages. Write a one-sentence definition of each without looking.
2. Week two: run one lab for XSS and one for SQL injection in the academy. Record each request and response.
3. Week three: pick an SSRF or CSRF lab. Write a note with the mechanism and one defense.
4. Week four: read one research talk page from 2026 and follow its link to the full paper or white paper.
5. Week five: read the current release notes for the Burp edition you use. Update your tool note in `15-References-and-Resources/`.

End each week with a written record. The loop without the record is entertainment.

## Worked example: a lab-to-note pipeline

Choose one academy lab. Before opening it, write a prediction about which parameter matters. Run the lab and capture the original request. Change one value and record the response. Repeat until you solve it or you have three failed attempts. Read the solution only then.

Build a note with five headings: Objective, Prediction, Observations, Solution, and Defense. Under Defense, write how a developer would prevent the issue. Store it in `07-Web-Security/` and link the tool steps to `08-Penetration-Testing/`.

The prediction section is the most important. It makes the exercise a test of understanding rather than a copy of a walkthrough.

## Evaluation against the vault quality framework

| Criterion | Assessment |
|---|---|
| Authority | Strong for its own tool and research. Commercial owner. |
| Accuracy | High for demonstrated labs and tool behavior. |
| Relevance | Very high for web application security practice. |
| Technical depth | High for research, moderate for topic pages. |
| Currency | Strong. Research talks and release notes are dated. |
| Transparency | Good. Authors named on talks; product pages clearly commercial. |
| Reproducibility | High inside the labs. Low for claims that need external data. |

The commercial ownership does not break the accuracy column. It lowers neutrality. Label it and move on.

## Common misconceptions

- That the academy labs are real targets. They are designed for practice.
- That a vendor definition is a formal standard. It is not.
- That a talk title states a result. Read the paper.
- That a release note applies to every Burp version. Check your installed version.
- That successful lab work grants permission to test other sites. It does not.

## Frequently asked questions

Is the blog free? Yes. The blog and academy labs were free during verification. Burp Suite has a free Community Edition and paid editions.

Are the labs safe? They are designed for practice inside the academy. Keep your work there. Do not point a tool at a system you do not own or have written permission to test.

Does completing a lab make me a penetration tester? No. A lab teaches one pattern in a controlled setting. Real engagements involve scope, rules, reporting, and legal constraints. Study those in `08-Penetration-Testing/`.

Is a vendor explanation neutral? No. It is accurate about the vendor's tooling and often accurate about the vulnerability. It ends with the vendor's solution. Add an independent definition when you write a general note.

Can I use a research slide as a citation? Prefer the full paper or white paper. A slide is a presentation aid. It may omit conditions that matter.

Why did the Daily Swig address show the homepage? The site appears to have folded that section into the main site. The address still works. Record what you actually saw rather than assuming a separate blog exists.

Which Burp edition should a beginner use? The Community Edition is free. Check the current product page for differences. Do not rely on an old comparison in a blog post.

Where do my lab notes belong? Put the vulnerability explanation in `07-Web-Security/` and the tool workflow in `08-Penetration-Testing/`. Link them with internal notes in this domain.

## Notes on scope

This review covers the blog and the linked academy as a learning system. It does not evaluate the paid editions, the price of any product, or the quality of support. No product was installed during verification. No lab was executed.

The research talks are treated as pointers. A talk page is evidence that a talk was given. It is not evidence that the result is correct. Read the linked paper before you write a technical claim.

The lab counts are vendor statements. They tell you the scale the vendor claims. They are not independent measurements and do not indicate lab quality.

## Verification and validation

The blog address and the Daily Swig address were both fetched on 2026-11-27. The blog returned the PortSwigger Web Security Blog. The Daily Swig address returned the main PortSwigger homepage. Ownership, topic list, talk authors, and lab counts come from those pages. Lab counts are labeled as vendor claims. No lab was executed and no exploit was tested.

## References

- [PortSwigger Blog](https://portswigger.net/blog) — PortSwigger Ltd. Accessed 2026-11-27.
- [PortSwigger homepage via Daily Swig address](https://portswigger.net/daily-swig) — PortSwigger Ltd. Accessed 2026-11-27.
