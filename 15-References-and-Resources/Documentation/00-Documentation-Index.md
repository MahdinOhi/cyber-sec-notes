---
title: Documentation Index
module: References and Resources
category: Indexes
resource_type: official-documentation
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - documentation
  - index
  - official-documentation
url: https://www.rfc-editor.org/
related_modules:
  - "01-Networking-Fundamentals"
  - "02-System-Security"
  - "03-Network-Security"
  - "04-Cryptography"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "06-Operating-System-Security"
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "09-Digital-Forensics"
  - "10-Malware-Analysis"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "13-Security-Research-and-Case-Studies"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Documentation Index

> [!info]+ Key idea
>
> This note is the starting point for the official documentation library in this vault. It groups primary-source documentation into standards, platforms, cloud providers, tools, and RFC material so a learner can move from a question to an authoritative page quickly.

> [!note]+ About this index
>
> An index is a local navigation aid, not a single external publication. The `url` field in the frontmatter points to a representative primary portal, the RFC Editor, because no single website publishes every resource listed here. Each individual note carries its own official URL.

## Purpose and scope

The Documentation folder exists to answer one practical question: when you need a technical fact, where is the authoritative page that states it? Cybersecurity learners often rely on blog posts, forum answers, or copied command snippets. Those sources can be useful, but they age badly and may repeat errors. Official documentation is the primary source. It is written or approved by the people who build the standard, protocol, platform, or tool.

This index covers documentation sources only. Books, courses, cheat sheets, research papers, websites, and useful links live in their own folders under `15-References-and-Resources/`. A cheat sheet tells you how to run a command in your lab. The matching documentation note tells you where the command is defined, which version introduced a flag, and what the official limits are. Both are useful, but they serve different purposes.

The index follows the resource workflow defined in `15-References-and-Resources/LEARNING-PLAN.md`. Every entry records an official organization, a documentation name, an official URL, a purpose, main sections, important topics, version details, an audience, a starting point, related vault modules, known limitations, and a verification date. Nothing in these notes is copied from a third-party summary. Where a fetch could not be completed, the note says so plainly instead of guessing.

## Reference record

| Field | Value |
|---|---|
| Official organization | Multiple: IETF, NIST, ISO, OWASP, MITRE, CIS, Microsoft, Linux kernel community, Python Software Foundation, Django Software Foundation, OpenJS Foundation, React maintainers, PostgreSQL Global Development Group, Oracle, Docker, Kubernetes project, AWS, Microsoft Azure, Google Cloud, OpenSSL project, OpenBSD project, Wireshark Foundation, Nmap Project, Rapid7, PortSwigger, OWASP ZAP project, Volatility Foundation, Basis Technology, NSA, VirusTotal |
| Documentation name | Documentation Index (vault-local navigation note) |
| Official URL | https://www.rfc-editor.org/ (representative primary portal; the index itself is local) |
| Purpose | Route a learner from a topic or question to the correct primary-source documentation note |
| Main sections | Indexes, Standards Documentation, Platform Documentation, Cloud Documentation, Tool Documentation, RFC Notes, Automation |
| Important technical topics | Source authority, primary versus secondary documentation, version selection, URL verification, status labels, cross-module mapping |
| Version information | Reflects the resource inventory as verified on 2026-11-27; refer to each note for the version of its own source |
| Target audience | Beginners locating their first primary source; advanced learners checking a version-specific detail |
| Recommended starting point | Read `RFC-Index` for protocol questions, `IETF-RFC-Documentation` for standards process questions, then the platform or tool note that matches your lab |
| Related vault modules | All modules from `01-Networking-Fundamentals` through `16-OSINT-and-Information-Gathering`, plus `15-References-and-Resources` |
| Known limitations | No single upstream site; URLs and version paths change; some vendor sites block automated fetches; an index cannot replace reading the source |
| Last verified | 2026-11-27 |

## What belongs in each section

The sections are arranged by the kind of authority behind the documentation. This order helps a reader decide which source wins when two pages disagree.

Indexes are navigation notes. They do not describe one external publication. This note and `RFC-Index` belong here. They point into the rest of the folder and record the selection rules used to build the library.

Standards Documentation covers bodies that publish specifications used across vendors and products. The Internet Engineering Task Force (IETF) publishes Request for Comments (RFC) documents through the RFC Editor. The National Institute of Standards and Technology (NIST) publishes Federal Information Processing Standards (FIPS) and Special Publications (SP). The International Organization for Standardization (ISO) publishes the ISO and ISO/IEC catalog. OWASP, MITRE, and the Center for Internet Security (CIS) publish security frameworks, attack knowledge bases, and configuration guidance that function as de facto standards in practice even when they are not formal standards bodies.

Platform Documentation covers software you install and configure: operating systems, language runtimes, web frameworks, databases, and container systems. Microsoft Learn, Linux kernel documentation, Python, Django, Node.js, React, PostgreSQL, MySQL, Docker, and Kubernetes belong here.

Cloud Documentation covers hyperscale provider documentation. AWS, Azure, and Google Cloud publish enormous documentation sets that combine service reference, architecture guidance, pricing, security, and compliance material. These notes explain how to find the security-relevant pages without getting lost.

Tool Documentation covers security and engineering tools: OpenSSL, OpenSSH, Wireshark, Nmap, Metasploit Framework, Burp Suite, OWASP ZAP, Volatility, Autopsy, Ghidra, and YARA. These notes point to the official command references, manuals, and developer pages. They do not replace the dedicated cheat sheets in `15-References-and-Resources/Cheat-Sheets/`.

RFC Notes hold individual RFC summaries with verified status and obsoletes or updates relationships. Automation notes hold scripts that parse metadata, check links, and detect duplicates. Both groups are tracked in the resource inventory, but they are outside the scope of this index note and its sibling documentation-source notes.

## How the library was built

The selection process is deliberate because a reference library is only as good as its weakest link. The following diagram shows the path from a documentation need to a note in this folder.

```mermaid
flowchart TD
  A["Identify a documentation need"] --> B["Find the official publisher site"]
  B --> C["Fetch the URL directly"]
  C --> D{"Fetch succeeded"}
  D -->|Yes| E["Record sections and version details"]
  D -->|No| F["Mark UNVERIFIED or REVIEW_REQUIRED"]
  E --> G["Map to vault modules"]
  F --> G
  G --> H["Write the resource note"]
  H --> I["Add the note to this index"]
```

The diagram has two branches on purpose. A failed fetch does not remove a source from the library, because a 403 response from a vendor site often means bot protection rather than a dead page. It does change the status label. An `UNVERIFIED` note tells the reader that the URL was not confirmed by a direct fetch on the verification date, so they should check it manually before relying on it.

Three rules govern every note in this folder. First, only official project or publisher URLs are used. A mirror, a tutorial site, or an aggregated cheat sheet is never presented as the primary source. Second, metadata is never invented. If a publication date, version number, or section name cannot be confirmed, the note says so. Third, a note distinguishes what the documentation says from what the vault author recommends. Official facts and practical advice are kept separate.

## Choosing an entry point by learning goal

Different learners arrive with different questions. The fastest way to use this library is to start from your goal rather than from the alphabet.

If you are studying how a network protocol works, start with `RFC-Index` and `IETF-RFC-Documentation`. The RFC Editor page gives you the authoritative text and the status of the document. A protocol may have an older RFC that is obsolete and a newer one that replaces it. Checking the status first prevents you from learning from a superseded specification.

If you are studying security governance or control frameworks, start with `NIST-Publications`, `ISO-Standards-Information`, `MITRE-Documentation`, and `CIS-Documentation`. NIST publications are freely available and detailed. ISO standards are usually paid documents, so the ISO note explains what can be learned from free catalog pages and what requires a license. MITRE and CIS material is free and widely used in security operations.

If you are building or securing an application, start with the platform note that matches your stack. Python, Django, Node.js, React, PostgreSQL, and MySQL notes point to language and framework reference material. The Web Security module in `07-Web-Security` benefits most from these sources because secure coding guidance is usually embedded in the framework documentation itself.

If you are practising in a lab, start with the tool notes. Wireshark and Nmap dominate early networking labs. OpenSSL and OpenSSH appear in almost every cryptography and system security exercise. Burp Suite and OWASP ZAP support web testing. Volatility, Autopsy, Ghidra, and YARA support forensics and malware analysis. Each tool note names the official manual and explains which pages matter for a beginner and which are only for advanced users.

If you are working with cloud infrastructure, start with the cloud provider note for the platform you use. AWS, Azure, and Google Cloud documentation is large. The notes here identify the security and identity sections first, because those sections support identity and access management work.

## Reading a note efficiently

Each documentation note follows a predictable shape so you can find what you need without reading every word. The opening callout gives the one-sentence summary. The reference record table gives the organization, URL, purpose, audience, and verification status. The main sections part describes how the documentation is organised. The important technical topics part explains which subjects are covered and at what depth. A navigation diagram shows the route from the portal to a specific page. A table of important pages lists direct links and their practical use. The closing parts cover limitations, a recommended starting path, related vault modules, and references.

This structure is a reading aid, not a rigid template. A short documentation set such as YARA needs fewer sections than a large one such as Microsoft Learn. The depth follows the subject.

> [!warning]+ Currency warning
>
> Documentation changes. A page that is accurate today may be reorganized tomorrow. Always check the version selector, the publication date, and the status label on the official site. If a note and the live site disagree, the live site wins.

## Verifying a source yourself

You do not need special software to check a documentation source. A browser and a careful reading of the page are enough. The following text shows the status labels used in this vault and what each one means in practice.

```text
ACTIVE            reached by direct fetch and currently published
MAINTAINED        reached by direct fetch and actively updated
OUTDATED          reached, but superseded by a newer version
ARCHIVED          preserved for history, no longer updated
BROKEN            direct fetch failed with a not-found response
UNVERIFIED        direct fetch was blocked or not completed
REVIEW_REQUIRED   a human must judge which label applies
```

When you open an official page, check four things in order. First, confirm the domain belongs to the publisher. An official Python page lives under `python.org` or `docs.python.org`, not under a search result that republishes the text. Second, look for a version selector or a date. A language reference without a version is ambiguous. Third, look for a status marker such as "Best Current Practice", "superseded", or "deprecated". Fourth, note the exact address you used. Copying a redirect target is usually safer than copying a short link, because redirects can change.

A blocked fetch deserves special care. Some publishers use automated traffic controls that return HTTP 403 to a script while serving the same page to a normal browser. That result is not evidence that the page is wrong or missing. It is evidence that the automated check could not confirm it. The correct response is to open the page in a browser, then update the note with a human-verified status.

## Relationship to other vault modules

The Documentation folder is a supporting layer. It does not teach networking, cryptography, or forensics by itself. It tells you where the canonical answer lives. The module list in the frontmatter shows every domain that can draw on this folder.

The most heavily used connections are these. `01-Networking-Fundamentals` depends on IETF RFC documentation, Wireshark, and Nmap. `04-Cryptography` depends on NIST publications, OpenSSL documentation, and RFC material for TLS. `05-Linux-and-Ethical-Hacking-Tools` depends on Linux documentation, OpenSSH, and the tool notes. `07-Web-Security` depends on OWASP documentation, browser and framework docs, Burp Suite, and OWASP ZAP. `09-Digital-Forensics` depends on Autopsy and Volatility. `10-Malware-Analysis` depends on Ghidra and YARA. `11-Identity-and-Access-Management` depends on Microsoft Learn, cloud identity docs, and NIST digital identity guidance. `12-Security-Standards-and-Frameworks` depends on the standards notes in this folder.

Use path text when writing those connections in other modules. For example, write `15-References-and-Resources/Documentation/RFC-Index.md` rather than an Obsidian wiki link, because those modules belong to a different domain. Inside this folder, wiki links to inventory notes such as `RFC-Index` and `IETF-RFC-Documentation` are appropriate.

## Validation and maintenance

A documentation note is not finished when it is written. It must be checked. The local validation for this folder includes frontmatter fields, a single level-one heading, the exact `> [!info]+ Key idea` callout, blank lines after callout headers, balanced code fences, valid Mermaid syntax with quoted node identifiers and no semicolons, working internal links, and a references section with official URLs.

Version drift is the main maintenance risk. Framework documentation such as Django moves quickly. The Django note records the version path observed on the verification date and explains how to use the version selector. Standards documents may be replaced by newer editions. The NIST and ISO notes explain how to check status. Tool manuals move between version branches. The OpenSSL note explains the version selector in detail.

Link rot is the second risk. Vendor sites reorganize pages. The Autopsy note records that a commonly cited vendor documentation path returned a 404 on the verification date and points instead to the official project repository. The CIS note records that a version-specific controls link failed while the general controls landing page worked. These observations are recorded rather than hidden, because a learner who hits the same dead link should know it is a known issue.

## Recommended learning path

A beginner should not read all documentation notes in sequence. That would be inefficient and discouraging. A better path is to follow one practical thread.

Start with this index and `RFC-Index` to learn how primary sources are organized. Move to `IETF-RFC-Documentation` and read one short RFC summary in the RFC Notes group, such as the one for IP or TCP. Then open `Wireshark-Documentation` and follow its user guide to inspect a small packet capture in a local lab. Add `Nmap-Documentation` when you need to understand what a scan reports. Move to `OpenSSL-Documentation` and `OpenSSH-Documentation` when you reach cryptography and remote access. At that point, choose a specialization: web testing with `OWASP-Documentation`, `Burp-Suite-Documentation`, and `OWASP-ZAP-Documentation`; forensics with `Autopsy-Documentation` and `Volatility-Documentation`; or reverse engineering with `Ghidra-Documentation` and `YARA-Documentation`.

At every step, keep a short record of the official URL you used, the version you read, and the date. That habit turns a collection of notes into a trustworthy reference library.

## Known limitations

This index cannot guarantee that every linked page will still exist. It cannot include paid standards text, and it does not reproduce copyrighted material. It does not verify the accuracy of every statement made by every vendor; it records where the vendor states its own behaviour. It also cannot replace hands-on practice. Reading the Nmap manual teaches you what a flag means. Running Nmap against a lab virtual machine teaches you how the flag behaves on a real network.

Some sources in this library returned a blocking response to a direct fetch on the verification date. Those sources are marked `UNVERIFIED` in their own notes. The index intentionally does not treat a block as proof that a URL is broken.

## References

- [RFC Editor](https://www.rfc-editor.org/) — RFC Editor. Accessed 2026-11-27.
- [NIST Computer Security Resource Center publications](https://csrc.nist.gov/publications) — NIST. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [CIS](https://www.cisecurity.org/) — Center for Internet Security. Accessed 2026-11-27.
