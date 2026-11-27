---
title: RFC Index
module: References and Resources
category: Indexes
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - rfc
  - ietf
  - index
  - official-documentation
url: https://www.rfc-editor.org/rfc-index/
related_modules:
  - "01-Networking-Fundamentals"
  - "03-Network-Security"
  - "04-Cryptography"
  - "07-Web-Security"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "15-References-and-Resources"
---

# RFC Index

> [!info]+ Key idea
>
> This note explains how to use the RFC Editor index and how the individual RFC notes in this vault are organized. The index is the authoritative catalogue of Request for Comments documents, and it is the first place to check a protocol's status, authors, and replacement documents.

> [!important]+ Check status before you study
>
> An RFC can be superseded. Reading an obsolete specification as if it were current leads to wrong conclusions. Always open the RFC Editor information page and read the status line before using a document in a note or a lab.

## Purpose and scope

The Request for Comments (RFC) series is the publication series of the Internet Engineering Task Force (IETF) and its partner organizations. An RFC is a formal document that describes a protocol, a procedure, an experiment, or a position. Some RFCs become Internet Standards. Others record a best practice, an informational observation, or a historical experiment. The RFC Editor maintains the series and publishes the authoritative index at `rfc-editor.org/rfc-index/`.

This note is a local index for the RFC material in this vault. It does not replace the RFC Editor index. It performs three jobs. It lists the RFC notes written in the Documentation folder. It explains the status vocabulary used by the RFC series. It gives a repeatable method for deciding whether an RFC is the right source for a question.

The individual RFC notes live in the same folder and carry names such as `RFC-791-IP` and `RFC-9114-HTTP-3`. Each note records the RFC number, title, publication date, status, obsoletes and updates relationships, technical purpose, and related vault modules. This index note links to them with Obsidian wiki links because they are in the same domain inventory.

## Reference record

| Field | Value |
|---|---|
| Official organization | RFC Editor, acting for the IETF trust and the Internet standards community |
| Documentation name | RFC Index and RFC Editor information pages |
| Official URL | https://www.rfc-editor.org/rfc-index/ |
| Purpose | Provide the authoritative catalogue and status record for every RFC, and organize this vault's RFC notes |
| Main sections | RFC index, individual RFC information pages, document status series, obsoletes and updates tables, RFC author and stream information |
| Important technical topics | Internet standards process, status classes, BCP and STD series, document obsoletion, protocol specification Structure |
| Version information | The RFC series has no single version number; each RFC is immutable after publication, and newer RFCs may replace older ones |
| Target audience | Networking students, protocol implementers, security engineers, and anyone verifying a protocol claim |
| Recommended starting point | Open `https://www.rfc-editor.org/rfc-index/`, search by number or keyword, then open the information page for status |
| Related vault modules | `01-Networking-Fundamentals`, `03-Network-Security`, `04-Cryptography`, `07-Web-Security`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `15-References-and-Resources` |
| Known limitations | The index is large and changes frequently; a direct fetch of the full page returns a very large document; status can change after a note is written |
| Last verified | 2026-11-27 |

## What the RFC Editor publishes

The RFC Editor website contains several distinct resources. Understanding the difference prevents common mistakes.

The RFC Index is the full catalogue. It lists every published RFC with its number, title, authors, publication date, and status. It also shows which documents a given RFC obsoletes or updates, and which documents obsolete or update it. A reader can search by number, title, author, or keyword.

An information page exists for each RFC. The address pattern is `https://www.rfc-editor.org/info/rfcNNNN`, where NNNN is the number. The information page is usually the best starting point, because it gathers the title, status, abstract, authors, publication date, errata links, and document relationships on one screen. The full text is available in text, HTML, and PDF forms.

The full text page uses the pattern `https://www.rfc-editor.org/rfc/rfcNNNN`. Reading the full text is necessary when you need exact field definitions, packet layouts, or algorithm steps. For a first pass, the information page is faster.

The editor also publishes the STD, BCP, and FYI series. These are subsets of the RFC series with a specific meaning. STD marks documents that form part of the Internet Standard. BCP marks a Best Current Practice, which is guidance on how to operate or implement something rather than a protocol definition. FYI marks informational material intended for a broad audience.

> [!note]+ Streams
>
> RFCs come from different streams. The IETF stream carries most protocol standards. The IRTF stream carries research-oriented documents. The IAB stream carries architectural guidance. Independent submissions are reviewed separately. The information page names the stream, and the stream affects how much authority a document carries.

## Status vocabulary

The status label is the most important field on an information page. The following table explains the labels you will encounter.

| Status label | Meaning | How to treat it |
|---|---|---|
| Proposed Standard | A stable, reviewed specification intended for implementation | Safe to study and implement, but not yet an Internet Standard |
| Internet Standard | A mature specification with wide deployment and operational experience | Highest normative status in the series |
| Best Current Practice | Guidance on current practice, not a protocol definition | Treat as authoritative operational advice |
| Informational | Context or explanation, not a normative requirement | Useful background, do not quote as a requirement |
| Experimental | A result of an experiment, not a deployment recommendation | Read with care, expect limited applicability |
| Historic | Formerly useful, now superseded or abandoned | Study for context, not for current design |
| Obsolete | Replaced by a newer document | Do not use as the current specification |
| Unknown | Status not assigned or not clear | Check the document and the editor's note |

A document can carry more than one relationship. An RFC may update another RFC without replacing it. It may be obsoleted by several later documents. The information page lists these links explicitly. The difference matters: updating changes part of the earlier document's meaning, while obsoleting replaces it entirely.

## RFC notes in this vault

The Documentation folder contains sixteen individual RFC notes. They are grouped here by subject so you can find the one that matches your current module.

Network foundation notes cover `[[RFC-791-IP]]` for Internet Protocol, `[[RFC-793-TCP]]` for Transmission Control Protocol, `[[RFC-768-UDP]]` for User Datagram Protocol, and `[[RFC-1035-DNS]]` for the Domain Name System. These four support `01-Networking-Fundamentals` and most packet analysis work in Wireshark.

Web protocol notes cover `[[RFC-9110-HTTP-Semantics]]`, `[[RFC-9113-HTTP-2]]`, and `[[RFC-9114-HTTP-3]]`. Together they describe current HTTP semantics and the two major versioned transports. They support `07-Web-Security` and any work involving proxies or web intermediaries.

Transport security notes cover `[[RFC-9846-TLS-1-3]]` and `[[RFC-5246-TLS-1-2]]`. The vault records RFC 9846 as the TLS 1.3 specification. The information page was fetched on the verification date and confirms the title "The Transport Layer Security (TLS) Protocol Version 1.3". RFC 5246 describes TLS 1.2 and remains important because many systems still negotiate it. These notes support `04-Cryptography` and `03-Network-Security`.

Remote access and identity notes cover `[[RFC-4251-SSH]]`, `[[RFC-4120-Kerberos]]`, and `[[RFC-4511-LDAP]]`. They support `11-Identity-and-Access-Management` and `05-Linux-and-Ethical-Hacking-Tools`.

Authorization and web identity notes cover `[[RFC-6749-OAuth-2]]`, `[[RFC-7519-JWT]]`, `[[RFC-7636-PKCE]]`, and `[[RFC-9700-OAuth-Security]]`. RFC 9700 is confirmed on the RFC Editor page as "Best Current Practice for OAuth 2.0 Security" and is the current OAuth security best current practice. These notes support `11-Identity-and-Access-Management` and `07-Web-Security`.

Each of these notes points back to the RFC Editor information page. If a note and the live page disagree, the live page is correct.

## How to navigate the RFC Editor site

The fastest route from a question to a verified fact is a short, repeatable sequence. The diagram below shows it.

```mermaid
flowchart TD
  A["Start with a protocol question"] --> B["Search the RFC index"]
  B --> C["Open the information page"]
  C --> D["Read the status and dates"]
  D --> E{"Is the document current"}
  E -->|Yes| F["Read the full text"]
  E -->|No| G["Follow the obsoleting document"]
  G --> F
  F --> H["Check errata"]
  H --> I["Record the RFC number and date"]
```

The diagram begins with a question, not with a number. This is deliberate. Learners often know that they need "the HTTP spec" but not which number carries it. Searching the index by keyword finds the right document. Reading the status prevents the most common error, which is studying a replaced document. Following the obsoleting link keeps the chain intact. Checking errata matters because errors are sometimes found after publication and corrected without changing the issued text.

A practical sequence looks like this in a browser. Open the index in one tab. Search for `9110`. Open the information page. Note that the title is "HTTP Semantics" and that the document is part of the current HTTP specification set. Open the full text only when you need an exact rule, for example the definition of a request method or a header field. Record the number and the date in your notes.

```text
https://www.rfc-editor.org/rfc-index/
https://www.rfc-editor.org/info/rfc9110
https://www.rfc-editor.org/rfc/rfc9110
```

These three address patterns are enough for most study tasks. The first finds a document. The second verifies it. The third gives the complete text.

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| `https://www.rfc-editor.org/rfc-index/` | Full catalogue with numbers, titles, dates, and status | Finding an RFC by keyword or author |
| `https://www.rfc-editor.org/info/rfcNNNN` | Status, abstract, authors, relationships, errata links | Checking whether a document is current |
| `https://www.rfc-editor.org/rfc/rfcNNNN` | Complete normative text | Reading exact definitions and packet formats |
| `https://www.rfc-editor.org/info/bcp` | Best Current Practice series index | Finding operational guidance |
| `https://www.rfc-editor.org/info/std` | Internet Standard series index | Finding normative standards |
| `https://www.rfc-editor.org/errata_search.php` | Reported errors and their status | Checking a rule that seems contradictory |
| `https://datatracker.ietf.org/` | Working group drafts and document history | Following a specification before it becomes an RFC |

> [!warning]+ Drafts are not standards
>
> An Internet Draft on the IETF Datatracker is a work in progress. It may change or expire. Use it when you need to follow current work, but never present it as an approved standard.

## Applying the index in lab work

A learner studying TCP with Wireshark benefits from a tight loop between documentation and observation. Open `[[RFC-793-TCP]]` for the segment structure. Open `[[RFC-9846-TLS-1-3]]` when the capture includes a TLS handshake. Compare the fields you see in the packet details pane with the field names in the RFC. When a field does not match, check errata and check whether a newer RFC updates the older one.

The same loop works for web security. Read `[[RFC-9110-HTTP-Semantics]]` for the meaning of a status code or header. Then use Burp Suite or OWASP ZAP to observe the header in a local application. The documentation explains what the field means. The tool shows what a real implementation sends. Neither is complete without the other.

For identity work, pair the RFC notes with `11-Identity-and-Access-Management`. OAuth 2.0 is defined in RFC 6749, while the current security guidance is RFC 9700. A beginner who reads only the older document misses important restrictions on token handling and redirect validation. This is a clear example of why status and best current practice matter.

## Reliability and limitations

The RFC Editor is a primary source. Its text is stable after publication, and its status records are maintained. This makes it more reliable than any secondary summary. That reliability has limits. The full index is large, and a direct automated fetch returns a very large document. A targeted information-page fetch is more practical for verification.

An RFC describes a specification, not a product. Implementations may differ, and some vendors omit optional features. For product-specific behaviour, use the vendor's official documentation in the platform or cloud sections of this folder. For specification behaviour, use the RFC.

The vault's RFC notes are summaries written for learning. They are not substitutes for the normative text. A note may simplify a rule to make it understandable. When exact wording matters, quote the RFC and cite its number and section.

## Recommended starting point

Begin with the three address patterns above. Open the information page for RFC 791 and read the status line. Then open RFC 9700 and compare the wording of its status with RFC 791. This single exercise teaches the two most important habits: check the number, and check the status.

After that, follow your module. Networking learners should read the four foundation notes in order. Web security learners should read the three HTTP notes and then the OAuth notes. Cryptography learners should read the two TLS notes. Each note in this vault ends with official references, so you can continue directly to the primary source.

## Related vault notes

- [[00-Documentation-Index]] — the top-level entry point for this folder.
- [[IETF-RFC-Documentation]] — explains the standards process and the RFC Editor site in more depth.
- [[Wireshark-Documentation]] — the practical companion for inspecting the protocols described here.

Use path text for other vault modules. For example, write `01-Networking-Fundamentals/` when connecting these notes to networking lessons, because that module is outside this domain.

## Keeping a personal RFC log

A short log makes RFC study durable. The following text shows the fields used in this vault. Copy the structure into your own module notes when you study a protocol.

```text
Number:        9110
Title:         HTTP Semantics
Status:        check on the RFC Editor information page
Date:          record from the information page
Obsoletes:     record the listed relationships
Section used:  record the exact section you read
Observation:   one sentence about what the rule means
Module:        07-Web-Security
Verified:      YYYY-MM-DD
```

The log is intentionally small. It records the identity of the document and the exact rule you used. Six months later, you will know which section supported a claim and when you checked it. That is far more useful than a general note saying "see the HTTP RFC".

A second habit is to record the chain of replacement when you discover an obsolete document. If an older RFC leads to a newer one, write both numbers. This prevents the same mistake the next time you study the subject.

> [!note]+ Cite the section
>
> RFC text is divided into numbered sections. A citation with a section number, such as RFC 9110 Section 5, can be checked quickly. A citation without a section number forces the reader to search the whole document.

## References

- [RFC Editor RFC Index](https://www.rfc-editor.org/rfc-index/) — RFC Editor. Accessed 2026-11-27.
- [RFC 9846 information page](https://www.rfc-editor.org/info/rfc9846) — RFC Editor. Accessed 2026-11-27.
- [RFC 9700 information page](https://www.rfc-editor.org/info/rfc9700) — RFC Editor. Accessed 2026-11-27.
- [RFC 9110 information page](https://www.rfc-editor.org/info/rfc9110) — RFC Editor. Accessed 2026-11-27.
- [RFC 791 information page](https://www.rfc-editor.org/info/rfc791) — RFC Editor. Accessed 2026-11-27.
- [IETF standards process](https://www.ietf.org/process/) — IETF. Accessed 2026-11-27.
