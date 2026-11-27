---
title: Resource Quality Framework
module: References and Resources
category: Master
resource_type: index
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - quality
  - sourcing
  - evaluation
url: https://arxiv.org/
related_modules:
  - "12-Security-Standards-and-Frameworks"
  - "15-References-and-Resources"
---

# Resource Quality Framework

This note defines how the References and Resources domain judges a source. It gives the words the domain uses, the status values it records, and the steps it follows. The goal is consistency. Two agents who evaluate the same resource should reach the same status and the same class.

> [!info]+ Key idea
>
> A resource earns trust through its source class, its status, its license, and a repeatable evaluation. This note defines those four ideas and gives one workflow that applies them in order.

---

## 1. Purpose and scope

A security learner meets conflicting claims every day. One blog says a protocol is deprecated. A vendor page says it is current. A preprint claims a new attack works. A peer-reviewed paper shows the opposite. Without a method, the learner guesses. With a method, the learner records why one source was trusted.

This framework is that method. It applies to books, courses, cheat sheets, documentation, papers, links, and websites in this domain. It does not judge the technical truth of every claim. It judges the reliability of the source and the freshness of the record. Technical accuracy is checked separately against primary sources.

The framework has four parts.

1. Source class. Is the source primary, secondary, or tertiary?
2. Publication class. Is the work peer reviewed or a preprint? Is it vendor documentation or a community tutorial?
3. Status. Is the resource verified and current, or stale, broken, or unchecked?
4. License. What may the reader do with the material?

The frontmatter of this note says `status: ACTIVE`. That value describes this note. It is not the same field as the resource status values in section 5. Resource notes in the domain also carry a status. The same seven values are used for both. This note is `ACTIVE` because its content and links were checked on the verification date.

---

## 2. Source hierarchy

A source class describes the distance between the reader and the original information. The three classes are primary, secondary, and tertiary. The class depends on the question. The same document can be primary for one question and secondary for another.

### 2.1 Primary sources

A primary source is the original record of a fact, decision, or result. In security work, primary sources include standards, specifications, official documentation, source code, and original research papers. A Request for Comments, abbreviated RFC, is a primary source for the protocol it defines. The RFC Editor publishes RFCs for the Internet Engineering Task Force and related bodies. A vendor advisory is a primary source for that vendor's product. An original paper is a primary source for the experiment the authors ran.

Primary sources are preferred whenever exact wording matters. Use them for protocol fields, command flags, control identifiers, and version status. [[RFC-793-TCP]] is a primary source for TCP. [[NIST-Publications]] points to primary standards. [[CISA]] publishes primary advisories.

A primary source can still be wrong or stale. An old RFC can be obsoleted. A vendor advisory can be superseded. The source class tells the reader where the information came from. It does not promise that the information is current.

### 2.2 Secondary sources

A secondary source explains or interprets a primary source. Books, tutorials, and analysis articles are usually secondary. A book that explains TCP is secondary even when the author helped design TCP. A blog post that summarizes an advisory is secondary. A paper survey that compares other papers is secondary.

Secondary sources are useful for learning. They add context, examples, and teaching order that a standard does not give. [[Computer-Networks-Tanenbaum]] is a strong secondary source for networking. [[PortSwigger-Blog]] often explains a primary advisory in plain language. The reader should use a secondary source to understand a topic and a primary source to confirm a detail.

The risk with a secondary source is drift. An author may repeat an old claim after the primary source changed. The domain checks the date of a secondary source and compares key claims with the primary source. If the two disagree, the primary source wins.

### 2.3 Tertiary sources

A tertiary source collects and indexes other sources. Examples include directories, catalogs, glossaries, and link lists. In this domain, the category indexes and [[00-Master-Resource-Index]] are tertiary. [[RFC-Index]] is tertiary. [[00-Useful-Links-Index]] is tertiary.

Tertiary sources help the reader find a path. They are not evidence for a technical claim. A reader should not cite a link list as proof that a protocol is secure. The reader should follow the link to the primary source and cite that.

### 2.4 Comparison table

| Class | Definition | Typical examples | Use it for | Do not use it for |
|---|---|---|---|---|
| Primary | Original record or specification | RFCs, standards, vendor advisories, original papers, source code | Exact facts, versions, status | General learning without context |
| Secondary | Explanation or interpretation of primary work | Books, tutorials, analysis articles, surveys | Understanding and teaching order | Final proof of a contested detail |
| Tertiary | Collection or index of other sources | Catalogs, directories, glossaries, link lists | Finding a source | Technical claims |

The class of a source is recorded in each resource note. The note also states why the class was chosen. That short justification prevents later disagreement.

---

## 3. Peer-reviewed work and preprints

Publication class is a separate idea from source class. A peer-reviewed paper and a preprint can both be primary. They differ in review status.

### 3.1 Peer review

Peer review is a check by independent experts before publication. A journal or conference sends a submitted paper to reviewers. The reviewers check the method, the result, and the claim. They recommend acceptance, revision, or rejection. The process is not perfect, but it adds a recorded check.

Security research often appears at conferences. Examples include the Institute of Electrical and Electronics Engineers Symposium on Security and Privacy, the Association for Computing Machinery Conference on Computer and Communications Security, the Network and Distributed System Security Symposium, and USENIX Security. A paper accepted at one of these venues has passed a review process. [[Paper-ATT-CK-Framework]] and [[Paper-StackGuard]] summarize work of this kind.

### 3.2 Preprints

A preprint is a paper posted before peer review. arXiv is a well-known preprint repository. A preprint can be excellent. It can also contain an error that review would have caught. The reader must treat a preprint as unreviewed until a published version appears.

The domain records the review state of every paper note. If a note summarizes a preprint, it says so. If a later version was peer reviewed, the note is updated. The reader must not present a preprint as a peer-reviewed result. [[arXiv-Website]] describes the repository and its role.

### 3.3 Comparison table

| Property | Peer-reviewed paper | Preprint |
|---|---|---|
| Review before publication | Yes, by independent experts | No |
| Typical venue | Journal or conference proceedings | Repository such as arXiv |
| Trust in method | Recorded external check | Author claim only |
| Speed of publication | Slower | Fast |
| Change after posting | Version of record is stable | May be revised |
| How the vault labels it | Peer-reviewed, with venue and year | Preprint, with repository and date |
| How to use it | Cite with confidence after reading | Cite with a stated limitation |

A paper summary in this domain separates the author's claim from the vault's analysis. That separation matters most for preprints. The summary states what the author reported. It then states what the vault thinks about the limit. The two never mix in one sentence.

---

## 4. Vendor documentation and community tutorials

Documentation and tutorials are both common in security work. They differ in authority and in audience.

### 4.1 Vendor documentation

Vendor documentation is written by the organization that makes the product or standard. Microsoft Learn, the Python documentation, the OpenSSL documentation, and the Nmap documentation are examples. Vendor documentation is a primary source for syntax, defaults, and supported behavior. [[Microsoft-Learn-Documentation]], [[Python-Documentation]], and [[Nmap-Documentation]] are entries of this kind.

Vendor documentation can be hard to read. It often assumes knowledge that a beginner lacks. It can also lag behind a new release. Use it for exact facts. Pair it with a secondary explanation when the topic is new.

### 4.2 Community tutorials

A community tutorial is written by a user, not by the vendor. It can be clear and practical. It can also be outdated or wrong. A tutorial may show a flag that changed in a later version. It may assume a different operating system. [[Krebs-on-Security]] is closer to analysis than tutorial. [[PortSwigger-Blog]] is vendor content. The domain labels each website note with the correct class.

Use a community tutorial to learn a workflow. Confirm every command and flag in vendor documentation before you use it in real work. In an authorized lab, a wrong flag only breaks the lab. On a production system, a wrong flag can destroy data.

### 4.3 Comparison table

| Property | Vendor documentation | Community tutorial |
|---|---|---|
| Author | Product owner or standards body | User or third party |
| Source class | Primary | Secondary |
| Strength | Exact, authoritative | Clear, practical, fast |
| Weakness | Dense, may lag a release | May be stale or version specific |
| Best use | Confirm syntax and behavior | Learn a first workflow |
| Vault rule | Prefer for technical detail | Verify each claim against vendor docs |

> [!important]+ Version rule
>
> Always record the version that a document describes. A command that worked in one release may fail in another. The domain notes version differences when they matter.

---

## 5. Resource status values

Status records the current state of a resource record. The domain uses exactly seven values. The same values appear in frontmatter and in index tables.

### 5.1 Definitions

| Status | Meaning | When to use it |
|---|---|---|
| `ACTIVE` | Verified reachable and currently used | The address responds and the content is current |
| `MAINTAINED` | Verified and actively updated | The owner publishes updates on a visible schedule |
| `OUTDATED` | Reachable but superseded | A newer version or replacement exists |
| `ARCHIVED` | Preserved but no longer updated | The owner stopped updates but kept the content |
| `BROKEN` | Address failed verification | The fetch failed or the resource was removed |
| `UNVERIFIED` | Not checked | No successful check has been recorded |
| `REVIEW_REQUIRED` | Needs human judgment | The result is ambiguous or conflicts with another source |

`ACTIVE` and `MAINTAINED` are easy to confuse. `ACTIVE` says the record works now. `MAINTAINED` adds a claim about the owner's behavior. Use `MAINTAINED` only when updates are visible. Use `ACTIVE` when the resource works but no update schedule is known.

`OUTDATED` and `ARCHIVED` are also distinct. `OUTDATED` means a better replacement exists. `ARCHIVED` means the content is frozen but still useful as history. An old standard can be archived and still worth reading. It should not be presented as current.

`UNVERIFIED` is not a failure. It is an honest gap. A new note may be written before the address is checked. The note must say `UNVERIFIED` until the check happens. `BROKEN` is stronger. It means a check was attempted and failed. `REVIEW_REQUIRED` is used when a check gives a mixed result. A page may load but show a login wall. A version may be unclear. A human must decide.

### 5.2 Status lifecycle

The diagram below shows the normal moves between status values. A resource can move forward as it ages. It can also return to `UNVERIFIED` after a failed recheck.

```mermaid
stateDiagram-v2
  [*] --> UNVERIFIED
  UNVERIFIED --> REVIEW_REQUIRED
  UNVERIFIED --> ACTIVE
  REVIEW_REQUIRED --> ACTIVE
  REVIEW_REQUIRED --> BROKEN
  ACTIVE --> MAINTAINED
  MAINTAINED --> OUTDATED
  OUTDATED --> ARCHIVED
  ACTIVE --> BROKEN
  BROKEN --> UNVERIFIED
  ARCHIVED --> [*]
```

The lifecycle starts at `UNVERIFIED`. A check moves the record to `ACTIVE` or `REVIEW_REQUIRED`. An ambiguous check may end at `BROKEN`. A maintained resource can later become `OUTDATED` and then `ARCHIVED`. A `BROKEN` record returns to `UNVERIFIED` when someone finds a new address. The final archived state ends the active life of the record.

Do not skip states in the notes. A resource that was never checked must not be written as `ACTIVE`. The history of a status change belongs in the note body, not in the frontmatter.

---

## 6. Licensing categories

Licensing decides what a reader may do with material. This domain never copies copyrighted books or papers. It records license facts so the reader can follow them.

### 6.1 Categories

| Category | Examples | What it allows | Vault rule |
|---|---|---|---|
| Public domain | Government works with no copyright claim, CC0 | Use without attribution in most cases | Confirm the claim from the source |
| Permissive open license | CC BY, many open source software licenses | Use and reuse with attribution | Keep the required credit |
| Share-alike license | CC BY-SA | Reuse with attribution and the same license on derivatives | Note the share-alike duty |
| Non-commercial license | CC BY-NC | Use for non-commercial purposes only | Do not use in paid work |
| No-derivatives license | CC BY-ND | Share unchanged copies only | Do not adapt the material |
| Open access paper | Publisher open access, repository copy | Read and often reuse under a stated license | Record the exact license |
| All rights reserved | Most commercial books and courses | Read under fair use or purchase | Link to the official page, do not copy |

Creative Commons, abbreviated CC, publishes standard licenses. The Creative Commons site lists CC BY, CC BY-SA, CC BY-NC, CC BY-ND, and CC0. CC0 is a public domain dedication. The reader must check the version, such as 4.0, and any local rules. A license label alone is not enough if the work sits in a jurisdiction with different rules.

Open access is not the same as public domain. An open access paper can still require attribution. A repository copy can have a different license from the published version. The domain records the license that applies to the copy it links to.

Software licenses need a separate note. The System Package Data Exchange, abbreviated SPDX, is an open standard for software bills of materials and license identifiers. An SPDX identifier gives a short, agreed name to a license. Use it when a note lists software dependencies. Do not guess an identifier.

### 6.2 Copyright rule

> [!warning]+ No pirated material
>
> Do not store, link to, or copy pirated books or papers. Do not paste copyrighted text into a note. Write an original summary and link to the official page. If the material is behind a paywall, say so.

Fair use is a legal defense, not a right. It depends on purpose, amount, and market effect. This domain does not give legal advice. When in doubt, link and summarize instead of copying.

---

## 7. Evaluation criteria

Seven criteria decide quality. Each criterion is scored from one to three. One means weak. Two means acceptable. Three means strong. The score is recorded in the note body. The total is not used as a magic number. The written reason matters more than the sum.

| Criterion | Question | Score 1 | Score 3 |
|---|---|---|---|
| Authority | Who produced it? | Unknown author or site | Named expert or official body |
| Accuracy | Are claims correct? | Claims conflict with primary sources | Claims match primary sources |
| Relevance | Does it serve the learning goal? | Off topic | Directly on topic |
| Technical depth | Is detail enough? | Vague overview | Complete steps, flags, and limits |
| Currency | Is it current? | Old and superseded | Current version with a date |
| Transparency | Are sources shown? | No citations | Clear citations and update log |
| Reproducibility | Can a reader repeat the result? | No method given | Method, data, and steps given |

Authority does not guarantee accuracy. An official page can contain a typo. Accuracy does not guarantee relevance. A perfect paper on a different topic does not help the learner. The criteria are judged separately and then read together.

Technical depth deserves special care in this vault. A cheat sheet with commands but no flags is weak. A guide with code but no error handling is weak. The depth contract in the learning plan sets the minimum for each note type.

Reproducibility matters most for scripts and research. A script note must state its purpose, prerequisites, dependencies, installation, full code, explanation, execution, output format, error handling, security considerations, API limits, limits, and test method. Code that was not run is marked `NOT_TESTED`. Output that was invented is never shown as real.

---

## 8. Evaluation workflow

Use this workflow before a resource note is written and again before a status is changed. The steps are ordered. Do not skip the verification step.

1. State the need. Write one sentence that says what the learner wants from the resource.
2. Find candidates. Prefer official standards, official documentation, official project pages, and peer-reviewed papers.
3. Classify the source. Record primary, secondary, or tertiary. Record peer-reviewed or preprint. Record vendor or community.
4. Check the license. Record what reuse is allowed. Reject anything that would require copying protected content.
5. Verify the address. Fetch the official page. Record the date. If the fetch fails, mark `BROKEN` or `UNVERIFIED`.
6. Check the version. Record the edition, release, or standard version. Note any obsoleting document.
7. Compare claims. Check key claims against a primary source. Record any conflict.
8. Score the seven criteria. Write a short reason for each low score.
9. Assign status. Choose one of the seven values from section 5.
10. Map the resource. Use [[Resource-to-Module-Mapping]] to find real module folders. Write folders as path text.
11. Write or update the note. Follow the depth contract for the note type.
12. Update the category index. Add the note to its section and update the count in [[00-Master-Resource-Index]].
13. Set a recheck date. Current standards and tool docs need frequent checks. Archived material needs fewer.

The diagram below shows the same workflow as a flow. The first decision is verification. A failed verification sends the resource to an honest status instead of a polished note.

```mermaid
flowchart TD
  A["State the learning need"] --> B["Find official or reputable candidates"]
  B --> C["Classify source and publication type"]
  C --> D["Check the license"]
  D --> E["Fetch the official address"]
  E --> F{"Verified"}
  F -->|No| G["Mark BROKEN or UNVERIFIED"]
  F -->|Yes| H["Record version and date"]
  H --> I["Compare claims with a primary source"]
  I --> J["Score seven criteria"]
  J --> K["Assign one of seven statuses"]
  K --> L["Map to real module folders"]
  L --> M["Write note and update category index"]
```

The branch at `Verified` is the most important part of the flow. A resource that fails verification still gets a note if it is worth tracking. The note records the failure. It does not hide the failure behind a description.

### 8.1 Thresholds

Use these thresholds when you decide how much detail to write.

- A primary source with a strong score needs a short note and a direct link.
- A secondary source with a weak currency score needs a warning about its age.
- A preprint needs the word preprint in the first paragraph.
- A community tutorial needs a line that says which claims were confirmed in vendor documentation.
- A resource with a non-commercial license needs a line that forbids paid reuse.
- A script that was not run needs `NOT_TESTED` in its validation section.

---

## 9. Applying the framework in this vault

The three master notes work together. [[00-Master-Resource-Index]] organizes the library. [[Resource-to-Module-Mapping]] connects resources to real folders. This note defines the quality rules used by both.

Each resource note records the official source, the source class, the publication class, the license where relevant, the status, and the verification date. The frontmatter uses `last_verified: 2026-11-27` only when a check happened on that date. If no check happened, the note says so in the body. An unchecked source is not marked as checked.

The domain also records established facts that were verified earlier. Examples include RFC 9700 as the OAuth 2.0 Security Best Current Practice, WebAuthn Level 3 as a World Wide Web Consortium Recommendation dated 25 August 2026, CIS Controls version 8.1, MITRE ATT&CK version 20.1, NIST Cybersecurity Framework version 2.0, and PCI Data Security Standard version 4.0.1. A note may state these facts with a verification date. A note must recheck them before using them in a new claim. Version facts age faster than theory.

> [!note]+ Status on this note
>
> This note is `ACTIVE` as of 2026-11-27. The official addresses in its References were fetched on that date. A later reader should recheck them and change the status if any address fails.

---

## 10. Common mistakes

Avoid these errors when you evaluate a source.

1. Treating a tertiary index as evidence. An index helps you find a source. It is not proof of a claim.
2. Calling a preprint peer reviewed. Check the venue before you use that word.
3. Treating open access as public domain. Read the license.
4. Confusing `ACTIVE` with `MAINTAINED`. One says the record works. The other says the owner updates it.
5. Inventing metadata. Never guess an edition, price, duration, DOI, or address.
6. Hiding a failed check. A `BROKEN` record is more useful than a false `ACTIVE` record.
7. Skipping the module mapping. A resource without a target folder is hard to find again.
8. Copying instead of summarizing. Original writing is the rule of this vault.
9. Presenting untested code as tested. Mark it `NOT_TESTED`.
10. Ignoring the lab boundary. Offensive material belongs in an authorized environment.

Each mistake has the same root. The agent wanted a tidy record more than an honest one. The vault values accuracy first. A note with a clear gap helps the reader. A note with a false certainty harms the reader.

---

## References

- [RFC Editor](https://www.rfc-editor.org/) — Internet Engineering Task Force. Accessed 2026-11-27. Verified reachable.
- [National Institute of Standards and Technology](https://www.nist.gov/) — NIST. Accessed 2026-11-27. Verified reachable.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27. Verified reachable.
- [arXiv](https://arxiv.org/) — arXiv. Accessed 2026-11-27.
- [Creative Commons](https://creativecommons.org/) — Creative Commons. Accessed 2026-11-27. Verified reachable.
- [SPDX](https://spdx.org/) — SPDX workgroup. Accessed 2026-11-27. Verified reachable.
- [Crossref](https://www.crossref.org/) — Crossref. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
