---
title: Master Resource Index
module: References and Resources
category: Master
resource_type: index
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - index
  - master-index
  - navigation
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
  - "16-OSINT-and-Information-Gathering"
---

# Master Resource Index

This note is the top entrance to the References and Resources domain. The domain holds a curated library of 280 notes. Those notes help a learner find trustworthy material for every other module in the vault. This index does not repeat the content of the notes. Instead it arranges the library by folder and points the reader to the category index of each folder.

> [!info]+ Key idea
>
> The References and Resources domain holds 280 notes in seven folders plus three master notes at the root. This index shows where each folder sits and links to the index note inside each folder.

---

## 1. Purpose and scope

A reference library has two jobs. First it gives the reader a reliable place to start. Second it records enough detail that the reader can judge whether a source is current and trustworthy. A bookmark list does neither job well. A bookmark list stores an address without context. This library stores the context next to the address.

The scope of this index is the whole domain. The domain contains seven content folders. It also contains three master notes at the folder root. The content folders are Books, Cheat Sheets, Courses, Documentation, Research Papers, Useful Links, and Websites. Each content folder has its own index note. The three master notes at the root are this index, the module mapping note, and the quality framework note.

Four tracker files also live at the root. They are `README.md`, `LEARNING-PLAN.md`, `PROGRESS.md`, and `ISSUES.md`. Those files support the build process. They are not part of the 280-note count. This note refers to them by path text rather than by wiki link because they are outside the note inventory. The learning plan describes the build workflow in more detail.

The design goal is simple navigation. A reader who wants one cheat sheet should reach it in two clicks. A reader who wants to understand source quality should reach the framework in one click. The tables in this note make both paths possible.

---

## 2. Library at a glance

The table below lists every folder with its note count and its category index. The counts come from the domain inventory. They are exact as of the verification date.

| Folder | Notes | Purpose | Category index |
|---|---:|---|---|
| `Books/` | 37 | Curated books and study guides | [[00-Book-Index]] |
| `Cheat-Sheets/` | 82 | Command references, concept sheets, and safe scripts | [[00-Cheat-Sheet-Index]] |
| `Courses/` | 25 | Free and paid courses with learning guides | [[00-Course-Index]] |
| `Documentation/` | 52 | Official documentation, RFC notes, and automation | [[00-Documentation-Index]] |
| `Research-Papers/` | 25 | Paper summaries, research support, and scripts | [[00-Research-Paper-Index]] |
| `Useful-Links/` | 31 | Organizations, advisories, threat intel, and datasets | [[00-Useful-Links-Index]] |
| `Websites/` | 25 | Technical website directory and reviews | [[00-Website-Index]] |
| Root | 3 | Master indexes and framework | [[00-Master-Resource-Index]], [[Resource-to-Module-Mapping]], [[Resource-Quality-Framework]] |
| Total | 280 | Complete domain | — |

The second index in Documentation is the RFC library. It is [[RFC-Index]]. That index is useful when the reader knows an RFC number but not a title. The category index [[00-Documentation-Index]] covers the rest of the folder.

The diagram below shows the same structure as a tree. It helps a new reader see how the master notes relate to the content folders.

```mermaid
flowchart TD
  R["References and Resources"] --> B["Books 37"]
  R --> C["Cheat Sheets 82"]
  R --> P["Courses 25"]
  R --> D["Documentation 52"]
  R --> RP["Research Papers 25"]
  R --> U["Useful Links 31"]
  R --> W["Websites 25"]
  R --> M["Root master notes 3"]
  B --> BI["Book index"]
  C --> CI["Cheat sheet index"]
  P --> PI["Course index"]
  D --> DI["Documentation index"]
  RP --> RPI["Research paper index"]
  U --> UI["Useful links index"]
  W --> WI["Website index"]
  M --> MI["Master index"]
  M --> MP["Module mapping"]
  M --> MQ["Quality framework"]
```

The tree has three layers. The top layer is the domain itself. The middle layer is the seven content folders and the root master group. The bottom layer is the index note inside each folder. A reader can follow any branch from the top to a specific entry point. The master group branches into the three root notes. Those root notes serve different jobs. This note organizes the library. The mapping note connects resources to vault modules. The framework note defines how quality is judged.

---

## 3. How to use this index

Use this index in one of three ways.

1. Start with a folder. If the reader already knows the resource type, choose the folder. A reader who wants a book opens the Books section below. A reader who wants a command opens the Cheat Sheets section.
2. Start with a module. If the reader knows the vault module, open [[Resource-to-Module-Mapping]]. That note maps each module to the resource types that support it.
3. Start with a quality question. If the reader is unsure whether a source is trustworthy, open [[Resource-Quality-Framework]]. That note defines source classes, status values, and the evaluation steps.

The sections below give a short description of each folder. Each section also has a table of the folder's internal sections. The table shows the note count for each section and a few good entry points. Those entry points are wiki links to notes in the inventory. Use the category index for the full list.

> [!note]+ Linking rule
>
> Wiki links in this note point only to notes inside the 280-note inventory. Other vault folders are written as path text. This keeps every link in this note valid.

---

## 4. Books

The Books folder holds 37 notes. The notes describe curated books and study guides. Each note records the title, author, publisher, edition, and official publisher page. It also records difficulty, prerequisites, main topics, strengths, and limits. The folder is split into eight sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Book-Index]] |
| Networking and Security Books | 4 | Network and general security titles | [[Computer-Networks-Tanenbaum]], [[Network-Security-Essentials-Stallings]] |
| Systems Books | 4 | Linux and Windows system titles | [[The-Linux-Programming-Interface-Kerrisk]], [[Windows-Internals-Russinovich]] |
| Cryptography Books | 3 | Cryptography theory and practice | [[Applied-Cryptography-Schneier]], [[Serious-Cryptography-Aumasson]] |
| Web and Application Security Books | 4 | Web and secure coding titles | [[The-Web-Application-Hackers-Handbook]], [[Secure-Coding-in-C-and-Cpp-Seacord]] |
| Offensive Security Books | 4 | Penetration testing and exploitation | [[Metasploit-Penetration-Testing-Cookbook]], [[Gray-Hat-Hacking]] |
| Forensics Malware Reverse Books | 5 | Forensics, malware, and reversing | [[Practical-Malware-Analysis]], [[Practical-Reverse-Engineering]] |
| Identity Cloud and Emerging Books | 6 | Identity, cloud, response, and OSINT | [[Identity-and-Access-Management-Book]], [[OSINT-Book]] |
| Study Guides | 6 | Reading guides for key titles | [[Study-Guide-Computer-Networks]], [[Study-Guide-Applied-Cryptography]] |

The book notes support slow learning. A book gives depth that a cheat sheet cannot give. The study guides reduce that depth to a reading order. A reader who wants to prepare for a topic should read the study guide first. Then the reader can decide whether to buy or borrow the full book. No note in this folder contains pirated content. Each note points to an official publisher page.

The study guides are the fastest entry point. [[Study-Guide-Computer-Networks]] pairs with [[Computer-Networks-Tanenbaum]]. [[Study-Guide-Practical-Malware-Analysis]] pairs with [[Practical-Malware-Analysis]]. The pairing is deliberate. Each guide explains what to read and why the order matters.

---

## 5. Cheat Sheets

The Cheat Sheets folder holds 82 notes. It is the largest folder in the domain. The notes give short command references and concept summaries. They also include safe scripts for local labs. The folder is split into nine sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Cheat-Sheet-Index]] |
| Networking Cheat Sheets | 13 | TCP/IP, DNS, HTTP, TLS, and packet tools | [[TCP-IP-Cheat-Sheet]], [[Wireshark-Filters-Cheat-Sheet]] |
| Linux Cheat Sheets | 7 | Commands, permissions, users, and logs | [[Linux-Commands-Cheat-Sheet]], [[File-Permissions-Cheat-Sheet]] |
| Windows Cheat Sheets | 6 | PowerShell, administration, and directory | [[PowerShell-Cheat-Sheet]], [[Active-Directory-Cheat-Sheet]] |
| Security Tools Cheat Sheets | 13 | Scanners, proxies, forensics, and reversing tools | [[Nmap-Cheat-Sheet]], [[Burp-Suite-Cheat-Sheet]] |
| Web and Crypto Cheat Sheets | 15 | Headers, injections, hashes, and keys | [[Hashing-Cheat-Sheet]], [[XSS-Prevention-Cheat-Sheet]] |
| Identity and Programming Cheat Sheets | 14 | LDAP, OAuth, languages, and containers | [[OAuth2-Cheat-Sheet]], [[Python-Cheat-Sheet]] |
| Forensics Cheat Sheets | 5 | Acquisition, timeline, disk, and memory | [[Evidence-Acquisition-Cheat-Sheet]], [[Memory-Analysis-Cheat-Sheet]] |
| Scripts | 8 | Safe local-lab utilities | [[Python-Log-Parser]], [[Python-File-Hashing-Tool]] |

Cheat sheets support work, not first learning. A reader should understand the concept before using the sheet. For example, [[Subnetting-Cheat-Sheet]] is useful only after the reader knows why subnetting exists. The sheet then saves time during practice.

Every sheet explains commands, flags, output, and common errors. That detail matters. A command without its flags is hard to reuse. A command without its error text is hard to debug. The scripts section follows stricter rules. Each script states its purpose, prerequisites, and limits. Each script uses synthetic data. Each script runs only in an authorized local lab. The security notes in these scripts are not optional. A reader who ignores them risks scanning systems without permission.

---

## 6. Courses

The Courses folder holds 25 notes. The notes describe providers and learning paths. Each note records the provider, official URL, difficulty, prerequisites, topics, and access model. The access model is stated clearly. Free, paid, subscription, and audit-only options are never mixed.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Course-Index]] |
| Foundational Courses | 8 | Vendor and open foundational training | [[Cisco-Networking-Academy]], [[MIT-OpenCourseWare-Security]] |
| Security Courses | 10 | Security-focused platforms and providers | [[PortSwigger-Web-Security-Academy]], [[TryHackMe]] |
| Learning Guides | 6 | Step-by-step study plans for courses | [[Learning-Guide-PortSwigger-Academy]], [[Learning-Guide-TryHackMe]] |

Courses give structure that books do not give. A course orders the material and often adds labs. The learning guides add a second layer. A guide tells the reader which modules to do first and what to skip. [[Learning-Guide-Open-Security-Training]] is a good example. It turns a large free catalog into a short plan.

The vault never invents a course duration or price. If a provider does not publish a number, the note says the value is not verified. This rule protects the reader. A wrong price or duration breaks trust in the whole library.

---

## 7. Documentation

The Documentation folder holds 52 notes. It is the most technical folder. It covers standards bodies, platform manuals, tool manuals, RFC notes, and automation scripts. The folder is split into seven sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 2 | The folder index and RFC index | [[00-Documentation-Index]], [[RFC-Index]] |
| Standards Documentation | 6 | IETF, NIST, ISO, OWASP, MITRE, and CIS | [[IETF-RFC-Documentation]], [[NIST-Publications]] |
| Platform Documentation | 10 | Operating systems, languages, and frameworks | [[Linux-Documentation]], [[Python-Documentation]] |
| Cloud Documentation | 3 | Major cloud providers | [[AWS-Documentation]], [[Azure-Documentation]] |
| Tool Documentation | 11 | Security and network tool manuals | [[OpenSSL-Documentation]], [[Wireshark-Documentation]] |
| RFC Notes | 16 | Individual Request for Comments summaries | [[RFC-793-TCP]], [[RFC-9700-OAuth-Security]] |
| Automation | 4 | Metadata and link-check scripts | [[Parse-RFC-Metadata]], [[Check-URL-Availability]] |

A Request for Comments, abbreviated RFC, is the official publication format of the Internet Engineering Task Force and related bodies. An RFC can define a standard, record an experiment, or give background. The RFC notes in this folder record the number, title, date, status, and update relationships. Status matters. A reader must not assume that an old RFC is still current. The vault verifies current status before it makes that claim.

Two established facts in this vault show why verification matters. RFC 9700 from January 2025 is the OAuth 2.0 Security Best Current Practice. RFC 9846 from July 2026 obsoletes RFC 8446 as the TLS 1.3 specification. The notes [[RFC-9700-OAuth-Security]] and [[RFC-9846-TLS-1-3]] record those facts. The reader should confirm them at the RFC Editor before relying on them in new work.

The automation scripts support maintenance. [[Parse-RFC-Metadata]] reads RFC metadata. [[Detect-Duplicate-Links]] finds repeated links. [[Check-URL-Availability]] tests whether an address still responds. These scripts help keep status values honest over time.

---

## 8. Research Papers

The Research Papers folder holds 25 notes. The notes summarize papers and give research support material. A summary in this folder is original writing. It separates the author's claims from the vault's own analysis. The folder is split into four sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Research-Paper-Index]] |
| Paper Summaries | 12 | Summaries of security research | [[Paper-ATT-CK-Framework]], [[Paper-StackGuard]] |
| Research Support | 8 | Templates, matrices, and checklists | [[Literature-Review-Template]], [[Research-Reproducibility-Checklist]] |
| Scripts | 4 | Metadata and citation utilities | [[DOI-Lookup-with-Python]], [[BibTeX-Parser]] |

Paper summaries help a reader decide whether to read the full paper. A good summary states the research question, method, result, and limit. It never invents a digital object identifier, abbreviated DOI. A DOI is a persistent identifier for a scholarly work. If the vault cannot verify a DOI, the note says so.

The research support notes turn reading into practice. [[Paper-Comparison-Matrix]] helps compare several papers. [[Research-Gap-Analysis-Template]] helps find an unanswered question. [[Research-Reproducibility-Checklist]] lists what a reader needs to repeat an experiment. Those notes serve a learner who wants to move from reading to research.

The scripts use public metadata services. [[DOI-Lookup-with-Python]] resolves a DOI to metadata. The note explains rate limits and error handling. The reader must respect those limits.

---

## 9. Useful Links

The Useful Links folder holds 31 notes. The notes cover organizations, advisories, threat intelligence, datasets, and labs. The folder is split into five sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Useful-Links-Index]] |
| Organizations and Advisories | 11 | Standards bodies and vendor advisories | [[CISA]], [[MITRE-ATT-CK]], [[MSRC]] |
| Threat and Malware Intel | 10 | Feeds and search services | [[VirusTotal]], [[Shodan]], [[MalwareBazaar]] |
| Labs Datasets and Learning | 6 | Practice corpora and labs | [[NIST-CFReDS]], [[CTF-Platforms]] |
| Scripts | 3 | Link checking and metadata validation | [[Python-URL-Checker]], [[Broken-Link-Report]] |

This folder holds the live side of the library. Organizations publish advisories here. Threat intelligence services list indicators. A reader uses these links to check real events. The vault records what each service offers and what it costs. Some services need an account. Some limit free queries. The notes state those limits.

The advisories deserve care. The Cybersecurity and Infrastructure Security Agency, abbreviated CISA, publishes current guidance. The Microsoft Security Response Center, abbreviated MSRC, publishes vendor advisories. Both are primary sources for their own products. A blog post that repeats an advisory is a secondary source. The quality framework explains the difference.

---

## 10. Websites

The Websites folder holds 25 notes. The notes describe technical websites and include short reviews. The folder is split into three sections.

| Section | Notes | What it holds | Start here |
|---|---:|---|---|
| Indexes | 1 | The folder index | [[00-Website-Index]] |
| Website Notes | 20 | Descriptions of technical sites | [[Krebs-on-Security]], [[PortSwigger-Blog]], [[arXiv-Website]] |
| Reviews | 4 | Critical reviews of selected sites | [[Review-Krebs-on-Security]], [[Review-OWASP-Blog]] |

Websites vary more than books or standards. A site can be a primary source, a community tutorial, or an opinion blog. The notes make that class clear. For example, [[arXiv-Website]] is a preprint repository. A preprint is a paper posted before peer review. The note says so. [[PortSwigger-Blog]] is a vendor blog. The note says so. The reader can then judge the content correctly.

The review notes add a critical layer. A review states what a site does well and where it is weak. [[Review-PortSwigger-Blog]] is a useful example. Reviews help the reader choose among similar sites. They do not replace the source itself.

---

## 11. Root master notes

Three master notes live at the root of the domain. They are listed below with their job.

| Note | Job |
|---|---|
| [[00-Master-Resource-Index]] | Organize the 280 notes by folder and link to each category index |
| [[Resource-to-Module-Mapping]] | Map resource types to real vault module folders |
| [[Resource-Quality-Framework]] | Define source classes, status values, licensing, and evaluation steps |

These notes are linked to each other. A reader who starts in one can reach the others in one click. The mapping note uses only folder names that exist in the vault. The framework note defines the status values used across the domain. This index uses the same values in its tables and links.

---

## 12. Suggested reading paths

A new reader often asks where to start. The library supports several paths. Each path uses notes from more than one folder.

1. Networking path. Read [[Study-Guide-Computer-Networks]]. Then use [[TCP-IP-Cheat-Sheet]] and [[OSI-Model-Cheat-Sheet]] during practice. Confirm protocol facts with [[RFC-793-TCP]].
2. Web security path. Use [[Learning-Guide-PortSwigger-Academy]] for order. Practice with [[Burp-Suite-Cheat-Sheet]]. Check current risks in [[OWASP-Documentation]].
3. Forensics path. Read [[Study-Guide-The-Art-of-Memory-Forensics]]. Then use [[Memory-Analysis-Cheat-Sheet]] and [[Volatility-Cheat-Sheet]]. Find datasets in [[NIST-CFReDS]].
4. Research path. Read [[Literature-Review-Template]]. Then compare work with [[Paper-Comparison-Matrix]]. Track papers with [[CSV-Paper-Inventory]].
5. Source quality path. Read [[Resource-Quality-Framework]]. Then apply it to any note before you cite it.

These paths are examples. They do not replace the learning plan. The plan at `15-References-and-Resources/LEARNING-PLAN.md` gives the full build workflow. The paths only show how the notes fit together.

---

## 13. Verification and status

Every note in the domain records a status value. The seven values are defined in [[Resource-Quality-Framework]]. This note uses `ACTIVE` because it was checked on the verification date. The check confirmed the folder layout, the note counts, and a sample of official addresses. The addresses checked were the RFC Editor, the National Institute of Standards and Technology, Creative Commons, SPDX, and MITRE ATT&CK. All five responded.

A note is not marked checked unless it was checked. If a future agent cannot verify an address, the note must say `UNVERIFIED` or `REVIEW_REQUIRED`. That rule is more important than keeping a tidy index. A wrong trust signal is worse than an honest gap.

The counts in this index can drift as notes are added. When a note is added, update the category index first. Then update the count in this index. This order keeps the two layers consistent.

> [!warning]+ Check before you cite
>
> This index was verified on 2026-11-27. Standards, versions, and addresses change. Recheck the specific note and its official source before you rely on it in new work.

---

## 14. Maintenance

Keep this note short and stable. It is a map, not a textbook. Add detail to the category index or the resource note instead. When a new folder appears, add one row to the overview table and one section below it. When a folder is removed, remove its row and its section. Do not leave dead links.

The internal links in this note were chosen from the inventory only. A reader who finds a broken link should report it in `15-References-and-Resources/ISSUES.md`. The root records such as `MEMORY.md` and `LOG.md` are maintained by the project owner. This note does not edit them.

---

## References

- [RFC Editor](https://www.rfc-editor.org/) — Internet Engineering Task Force. Accessed 2026-11-27. Verified reachable.
- [National Institute of Standards and Technology](https://www.nist.gov/) — NIST. Accessed 2026-11-27. Verified reachable.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27. Verified reachable.
- [Creative Commons](https://creativecommons.org/) — Creative Commons. Accessed 2026-11-27. Verified reachable.
- [SPDX](https://spdx.org/) — SPDX workgroup. Accessed 2026-11-27. Verified reachable.
- [Crossref](https://www.crossref.org/) — Crossref. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
