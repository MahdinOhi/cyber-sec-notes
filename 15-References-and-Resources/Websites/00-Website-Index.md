---
title: Website Directory Index
module: References and Resources
category: Websites
resource_type: index
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - websites
  - index
  - reference-library
  - source-evaluation
url: https://www.usenix.org/
related_modules:
  - 15-References-and-Resources
---

# Website Directory Index

This folder holds a curated directory of security websites and four deeper technical reviews. The directory does not collect bookmarks. Each note records the owner, the official address, the content type, the technical depth, the access model, a reliability judgment, and the verification date. Use the notes to find a source and to judge how much to trust it.

> [!info]+ Key idea
>
> A popular website is not automatically an accurate source. Separate official documentation, original reporting, independent research, opinion, tutorials, and marketing before you use a claim in your notes.

This index covers twenty-five files. Twenty files are website directory notes. Four files are technical reviews. One file is this index. All files live in `15-References-and-Resources/Websites/`.

## Why this directory exists

Cybersecurity students face a flood of security content. Some of it comes from the people who built the system. Some comes from reporters who checked court records. Some comes from researchers who ran experiments. Some is an opinion dressed as news. Some is a sales pitch.

The notes in this folder make those differences visible. Each note answers the same core questions. Who owns the site? What does it publish? How deep does it go? Who pays for it? Can a normal reader access it? How much should you trust it? What part of the vault does it support?

That structure turns a list of sites into a study tool. You can pick the right source for the task. You can also explain why you picked it.

## Evaluation method

Every directory note uses the same set of judgment criteria. You can apply them to any new site you find.

| Criterion | Question it answers |
|---|---|
| Authority | Who owns the site, and what gives them standing on the topic? |
| Accuracy | Does the site show primary evidence, such as documents, data, or code? |
| Content type | Is it documentation, reporting, research, opinion, tutorial, or marketing? |
| Currency | How often does it publish, and is the material dated? |
| Depth | Does it explain mechanisms, or only restate headlines? |
| Transparency | Does it name authors, sources, corrections, and funding? |
| Reproducibility | Can a reader check the claim somewhere else? |

The verification workflow below is the same one used for the other folders in this module.

```mermaid
flowchart TD
  A["Find a candidate website"] --> B["Locate the official address"]
  B --> C["Fetch the page directly"]
  C --> D{"Fetch succeeded"}
  D -->|No| E["Mark UNVERIFIED and record the failure"]
  D -->|Yes| F["Record owner topics depth and access"]
  F --> G["Classify the source type"]
  G --> H["Map to vault modules"]
  H --> I["Write the note"]
```

The diagram shows why a failed fetch does not become a guess. When a site blocks an automated request, the note says so. The reader gets the known address and a clear warning, not a fabricated detail.

## Directory of website notes

The table lists the twenty website notes. Status values follow the vault quality framework. `ACTIVE` means the address was fetched successfully on the verification date. `MAINTAINED` means an organisation actively updates it. `UNVERIFIED` means the fetch failed and the metadata could not be confirmed by direct fetch. `REVIEW_REQUIRED` means the address works but the resource label needs human judgment.

| File | Resource | Owner or publisher | Primary content type | Status |
|---|---|---|---|---|
| `Krebs-on-Security.md` | Krebs on Security | Brian Krebs | Investigative reporting | ACTIVE |
| `Schneier-on-Security.md` | Schneier on Security | Bruce Schneier | Essays and commentary | ACTIVE |
| `Troy-Hunt-Blog.md` | Troy Hunt | Troy Hunt | Practitioner analysis and tutorials | ACTIVE |
| `PortSwigger-Blog.md` | PortSwigger Blog | PortSwigger Ltd. | Vendor research | ACTIVE |
| `Google-Security-Blog.md` | Google Security Blog | Google | Official vendor blog | ACTIVE |
| `Microsoft-Security-Blog.md` | Microsoft Security Blog | Microsoft | Official vendor blog | ACTIVE |
| `LWN-Network-Security.md` | LWN Security Resources | Eklektix Inc. | Community technical news | ACTIVE |
| `Naked-Security.md` | Naked Security / Sophos News | Sophos Ltd. | Vendor threat research | MAINTAINED |
| `Dark-Reading.md` | Dark Reading | Informa TechTarget | Industry news | ACTIVE |
| `The-Record.md` | The Record | Recorded Future News | Security news | ACTIVE |
| `Bleeping-Computer.md` | BleepingComputer | Bleeping Computer LLC | News, tutorials, tools | ACTIVE |
| `OWASP-Blog.md` | OWASP News | OWASP Foundation | Foundation announcements | MAINTAINED |
| `CISA-Blog.md` | CISA Cybersecurity Alerts and Advisories | US government (CISA) | Official advisories | REVIEW_REQUIRED |
| `NIST-Blog.md` | NIST Blogs | US government (NIST) | Official agency blogs | MAINTAINED |
| `USENIX-Website.md` | USENIX | USENIX Association | Conference and research portal | MAINTAINED |
| `ACM-Website.md` | ACM | Association for Computing Machinery | Professional body and library | UNVERIFIED |
| `IEEE-Website.md` | IEEE Xplore | IEEE | Scholarly library | ACTIVE |
| `arXiv-Website.md` | arXiv | arXiv archive | Preprint repository | MAINTAINED |
| `Security-Week.md` | SecurityWeek | SecurityWeek | Industry news and analysis | ACTIVE |
| `Infosecurity-Magazine.md` | Infosecurity Magazine | Reed Exhibitions Ltd. | Industry magazine | ACTIVE |

## Directory of reviews

The four reviews go deeper. Each review covers overview, main content areas, recommended starting pages, best technical resources, practical value, source reliability, limitations, and recommended use cases.

| File | Subject | Why it earns a review |
|---|---|---|
| `Review-Krebs-on-Security.md` | Krebs on Security | High-value investigative reporting with primary documents |
| `Review-Schneier-on-Security.md` | Schneier on Security | Long-running expert essays on security and policy |
| `Review-PortSwigger-Blog.md` | PortSwigger Blog | Direct link between research, tooling, and hands-on labs |
| `Review-OWASP-Blog.md` | OWASP News | Primary source for open-source application security projects |

## How to choose a source

Use the site type to decide what you can safely take away from it.

1. Use official documentation when you need exact behavior. Vendor blogs and advisories tell you what a product or agency officially says. They do not prove independent correctness.
2. Use investigative reporting when you need a timeline, names, and documents. Check the linked court filing or advisory before you repeat the claim.
3. Use peer-reviewed proceedings when you need a method that survived review. Use preprint archives only after you check the version and the publication status.
4. Use opinion essays to shape judgment and questions. Do not use them as the only evidence for a technical fact.
5. Use tutorials for practice in an authorized lab. Check the tool version, because commands change.

> [!warning]+ Commercial content
>
> Several sites in this directory sell products, courses, or event tickets. A vendor can publish excellent technical research and still write marketing. Label each page you use. A Gartner Leader announcement is not a technical finding. A webinar registration page is not a neutral article.

## Coverage gaps

This directory favours English-language sites and well-established sources. It does not include national computer security incident response teams outside the United States, non-English research communities, or paid-only newsletters. It also excludes sites whose addresses could not be fetched at all. Those gaps are intentional. A gap is safer than an invented entry.

One label needs special care. The inventory name `CISA-Blog` does not match a verified blog address. The `/news-events/blogs` path returned HTTP 404 and `blog.cisa.gov` produced a transport error. The verified official stream is the Cybersecurity Alerts and Advisories page. The note records that mismatch as `REVIEW_REQUIRED`.

## Related vault modules

This index supports the whole vault, especially these areas. Paths are written as text because they point outside this domain.

- `07-Web-Security/` for application security research and vendor advisories.
- `08-Penetration-Testing/` for tools, labs, and practitioner write-ups.
- `12-Security-Standards-and-Frameworks/` for official guidance and standards bodies.
- `13-Security-Research-and-Case-Studies/` for papers, conferences, and incident timelines.
- `15-References-and-Resources/` for the other reference folders and indexes.

## Using this index in a study session

A study session should start with a question, not with a site. Ask what you need. If you need an exact protocol field, go to official documentation. If you need a timeline of an incident, go to investigative reporting. If you need a practice target, go to a lab provider. If you need a reviewed method, go to a conference proceedings portal.

The table of website notes tells you which file to open. Open the note and read the "Record at a glance" table first. It gives you the owner, the content type, the depth, and the access model in one place. Then read the reliability section before you read any quoted claim. That order prevents a source from acquiring authority just because you read it first.

Keep a small evidence ledger when you study. For each claim you record, write three things: the site, the page, and the primary source behind the claim. A claim with no primary source stays labeled as reported. A claim with a primary source can be checked again later. This ledger is the practical version of the evaluation method at the top of this index.

## Source type quick reference

| Source type | Example in this folder | What it is good for | What it cannot prove |
|---|---|---|---|
| Official documentation | CISA advisories, NIST blogs | What an organization officially says | Independent correctness |
| Investigative reporting | Krebs on Security | Timelines, names, documents | Exhaustive coverage |
| Peer-reviewed research | USENIX, IEEE Xplore | Methods that survived review | Current product behavior |
| Preprint repository | arXiv | Early work and open versions | Review status |
| Practitioner analysis | Troy Hunt Blog | Process and first-hand experience | Formal specification |
| Vendor research | PortSwigger, Sophos, Microsoft, Google | Tool detail and own telemetry | Neutral comparison |
| Trade news | Dark Reading, The Record, SecurityWeek, Infosecurity | Awareness and context | Technical precision |
| Opinion essays | Schneier on Security | Judgment and framing | Factual verification |
| Community news | LWN | Open-source process and patch flow | Vendor guidance |

No type is better in every situation. Each answers a different question. A good note cites the type along with the source.

## Maintenance workflow

Update this index when a note changes status. The steps are small but important.

1. Open the note and check its verification line.
2. If the status changed, update this index row to match.
3. If a file was added or removed, update both tables.
4. Keep the coverage gaps section current. Add a gap when you discover one.
5. Do not add a row for a site you have not fetched.

A directory rots when entries are added without verification. The `UNVERIFIED` and `REVIEW_REQUIRED` rows exist to stop that rot. They are features, not defects.

## Verification summary

All addresses were checked by direct fetch on 2026-11-27. Nineteen of the twenty site addresses returned readable content. `www.acm.org` and `dl.acm.org` both returned HTTP 403, so the ACM note is marked `UNVERIFIED` and has no verified date. The root BleepingComputer address returned HTTP 403, but its `/news/` section fetched successfully. `www.ieee.org` produced no output, while `ieeexplore.ieee.org` fetched successfully. The CISA blog paths failed, so the advisory address is used instead.

## References

- [USENIX](https://www.usenix.org/) — USENIX. Accessed 2026-11-27.
- [CISA Cybersecurity Alerts and Advisories](https://www.cisa.gov/news-events/cybersecurity-advisories) — US Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [arXiv](https://arxiv.org/) — arXiv. Accessed 2026-11-27.
- [OWASP News](https://owasp.org/news/) — OWASP Foundation. Accessed 2026-11-27.
