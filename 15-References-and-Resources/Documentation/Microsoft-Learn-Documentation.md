---
title: Microsoft Learn Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - microsoft
  - windows
  - azure
  - identity
url: https://learn.microsoft.com/
related_modules:
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "15-References-and-Resources"
---

# Microsoft Learn Documentation

> [!info]+ Key idea
>
> Microsoft Learn is the official documentation and training portal for Microsoft products. This note explains how to find product reference material, security guidance, and learning paths without getting lost in a very large site.

> [!note]+ One portal, many products
>
> Microsoft Learn covers Windows, Azure, Microsoft 365, Microsoft Entra ID, SQL Server, .NET, and developer tools. The site combines reference documentation, tutorials, learning paths, certifications, and community questions in one place.

## Introduction

Microsoft Learn replaced earlier Microsoft documentation portals. It is organized around products and roles. A learner can browse by product, follow a guided learning path, or search for a specific command, API, or error message. The search results are usually precise enough that a beginner can reach the right page quickly.

For cybersecurity study, Microsoft Learn is most useful in three areas. Windows security documentation explains local security policy, auditing, BitLocker, Defender, and account management. Identity documentation explains Microsoft Entra ID, formerly Azure Active Directory, and conditional access. Azure documentation explains cloud networking, logging, and security services.

The portal also hosts certifications and learning paths. These are separate from the reference documentation. A learning path teaches a topic in sequence. A reference page states exact behaviour. Both are useful, but they serve different needs.

## Reference record

| Field | Value |
|---|---|
| Official organization | Microsoft |
| Documentation name | Microsoft Learn |
| Official URL | https://learn.microsoft.com/ |
| Purpose | Publish official product documentation, reference material, tutorials, training, and certifications |
| Main sections | Product documentation, reference, learning paths, certifications, Q and A, code samples, downloads |
| Important technical topics | Windows security, Microsoft Entra ID, conditional access, auditing, PowerShell, Azure security, .NET |
| Version information | Each product page carries its own version and applicability information; the site uses filters and lifecycle notices |
| Target audience | System administrators, identity engineers, cloud engineers, developers, security analysts |
| Recommended starting point | Choose a product from the landing page, then use the in-page filter for version and role |
| Related vault modules | `03-Network-Security`, `06-Operating-System-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `15-References-and-Resources` |
| Known limitations | Very large site; frequent changes; some pages assume subscription access; language and region variants exist |
| Last verified | 2026-11-27 |

## Main sections

### Product documentation

The landing page at `https://learn.microsoft.com/` was fetched successfully on 2026-11-27 and redirected to the United States English edition. From there, a reader can select a product. Product hubs organize concepts, how-to guides, tutorials, and reference pages.

A typical product page begins with a short description and a table of contents in the left pane. The right pane may show a "What's new" link and a feedback option. The breadcrumb trail shows where the page sits in the hierarchy. A learner who understands the hierarchy can navigate without relying on search.

### Reference material

Reference pages are the most precise part of the site. They include command syntax, PowerShell cmdlet parameters, REST API endpoints, registry values, policy settings, and error codes. For a security learner, the reference pages for audit policies, access control entries, and identity APIs are especially useful.

### Learning paths and certifications

Learning paths group modules into a course-like sequence. Certifications define an exam objective domain. A learner can use the objectives as a study checklist. The training content is free, while the exams are paid. This note does not state prices, because they change and must be checked on the official page.

### Q and A and community content

Microsoft Learn hosts a question and answer area and links to community content. Answers from community members are not official documentation. Use them as hints, then confirm the behaviour on a product reference page.

### Code samples and scripts

Official code samples live in Microsoft repositories and are linked from the documentation. A learner should read the licence and the prerequisites before using a sample. Never paste an authentication token or a tenant identifier into a public repository.

## Important technical topics

### Windows security

Documentation for Windows covers local security policy, security identifiers, access control lists, auditing, encrypted file systems, and endpoint protection. A learner in `06-Operating-System-Security` should start here before using third-party hardening guides. The official pages explain which settings exist and what they change.

A common study task is to enable an audit category and then find the resulting event in the Windows event log. The documentation gives the exact setting name and the event source. Pair this with the Windows event log material in the cheat sheet folder for command examples.

### Identity and access

Microsoft Entra ID documentation covers users, groups, roles, applications, and conditional access. Conditional access is a policy engine that evaluates sign-in requests and applies controls such as requiring multifactor authentication. The documentation explains the signals, decisions, and controls in precise terms.

This material supports `11-Identity-and-Access-Management`. A learner should read the concepts before the how-to guides, because the vocabulary is specific. Terms such as principal, tenant, and service principal have exact meanings.

### Azure security

Azure documentation covers network security groups, role-based access control, key management, logging, and threat protection. The Azure documentation note in this folder, `Azure-Documentation`, focuses on the cloud provider view. This note focuses on the Microsoft Learn portal structure. Use both together.

### PowerShell and automation

Microsoft Learn documents the PowerShell cmdlets used for administration. Each cmdlet page gives syntax, parameters, examples, and notes. A learner should read the examples carefully because some require elevated privileges or specific modules.

```powershell
Get-Help Get-LocalUser -Full
```

This command opens the local help for a common Windows cmdlet. It is a safe way to confirm the parameters available in your own environment. The online documentation is the authoritative version; local help may reflect an older installed version.

### Kusto query language

Security analysts who use Microsoft Sentinel encounter the Kusto query language (KQL). Microsoft Learn documents its operators and functions. A learner can start with simple filters and aggregations before moving to complex detection queries.

## Navigating Microsoft Learn

The following diagram shows a route from a security question to a verified answer.

```mermaid
flowchart TD
  A["Security question"] --> B["Choose the product hub"]
  B --> C["Search or browse the table of contents"]
  C --> D["Check the applicability filter"]
  D --> E{"Reference or training"}
  E -->|Reference| F["Read exact syntax and notes"]
  E -->|Training| G["Follow the learning path"]
  F --> H["Test in a lab"]
  G --> H
  H --> I["Record product and version"]
```

The applicability filter deserves attention. Microsoft products have multiple editions and versions. A setting described for one edition may not exist in another. The diagram places this check before reading, which avoids a common source of confusion.

A practical sequence for identity study looks like this. Open Microsoft Learn. Select the Microsoft Entra documentation. Read the overview of conditional access. Open the reference page for a policy setting. Note which licences or roles are required. Then, if you have a lab tenant, check where the setting appears. No claim is made here about a specific tenant configuration, because that depends on your environment.

```text
https://learn.microsoft.com/
https://learn.microsoft.com/en-us/azure/
https://learn.microsoft.com/en-us/azure/active-directory/
```

The third address may redirect as Microsoft renames product areas. When a redirect occurs, record the final address rather than the old one.

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| Microsoft Learn home | Product directory | Starting a search |
| Windows security documentation | Settings, policies, and audit guidance | Operating system hardening study |
| Microsoft Entra documentation | Identity concepts and policy reference | Identity and access work |
| PowerShell cmdlet reference | Syntax, parameters, examples | Admin automation |
| REST API reference | Endpoint and payload definitions | Integration work |
| Learning paths and certifications | Structured study and exam objectives | Guided learning |
| What's new pages | Recent changes by product | Checking currency |

## Practical example

A learner wants to know how to confirm that a Windows audit setting is enabled. Open Microsoft Learn and search for the exact audit category. Read the reference page for the setting. Identify the group policy path. In an isolated lab, open the local policy editor and locate the setting. Then generate an event and find it in the event viewer.

```text
1. Search Microsoft Learn for the audit category
2. Read the policy reference page
3. Locate the setting in a lab policy editor
4. Generate a test event
5. Confirm the event appears in the log
```

The expected result is a verified path from setting to event. No output is fabricated, because the event details depend on the lab. The documentation supplies the exact names; the lab supplies the evidence.

## Target audience and prerequisites

Beginners can use the tutorials and learning paths. Reference pages are better after basic familiarity with Windows or Azure. A learner should know what a domain, a user account, and a virtual machine are before starting identity or cloud pages. The system security modules in the vault provide that foundation.

## Reliability and limitations

Microsoft Learn is the primary source for Microsoft products. Its scale is also its weakness. A search may return pages for several products with similar names. Always check the product name in the breadcrumb and the applicability statement.

Content changes often. Microsoft adds features and renames services. The verification date records that the portal was reached, not that every product page is unchanged. For a study note, record the product, the page title, and the date.

Some pages assume a paid subscription or specific licence. A learner in a home lab may not be able to reproduce every step. Read the prerequisites before planning an exercise. Where a step requires a licence, this vault states that limitation rather than implying the lab is free.

## Recommended starting point

Start with the landing page and choose one product you already use. Read two pages: an overview and one reference page. Compare their purpose. The overview teaches the concept; the reference gives the exact setting. That comparison is the key skill for using the portal.

For security study, choose either Windows security or Microsoft Entra identity. Follow one learning path for a week, then apply one setting in a lab. Record the product and version in your notes.

## Related vault notes

- [[Azure-Documentation]] — the cloud provider documentation set that lives on the same portal.
- [[Linux-Documentation]] — the equivalent platform source for Linux.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `06-Operating-System-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is Microsoft Learn the same as Microsoft Docs? It is the current portal that replaced the older Microsoft Docs site. Older links usually redirect. Record the final address when you follow a redirect.

Are the learning paths free? The written content is free on the portal. Exams are separate and paid. Check the certification page for current details.

Can I trust community answers? Treat them as leads. Confirm any technical claim on a product reference page before writing it in your notes.

## Common mistakes

The first mistake is reading a training page when you need a reference. A learning path explains a subject in sequence. A reference page states exact syntax and defaults. A learner who needs a parameter value will waste time in a tutorial. Decide which kind of page you need before searching.

The second mistake is ignoring the applicability filter. Microsoft products have several editions and deployment models. A setting described for one edition may not exist in another. Check the filter near the page title before applying anything in a lab.

The third mistake is copying a PowerShell example without reading the prerequisites. Many cmdlets require a module, elevated privileges, or a specific role. The documentation states these conditions. A learner who skips them sees errors that look like tool failures.

The fourth mistake is treating community answers as official. The question and answer area is useful for leads. Confirm the behaviour on a product page before writing it in a vault note.

## Practice plan

A short weekly routine makes this portal usable. On the first day, choose one product and read its overview. On the second day, open one reference page related to your current module. On the third day, apply one setting in an isolated lab. On the fourth day, confirm the result with a command or a log entry. On the fifth day, write a short note with the product, the setting, and the date.

For operating system security, start with audit policy. Find the setting in the documentation, change it in a lab, and locate the resulting event. For identity work, read the conditional access concepts and then describe one policy in your own words. For cloud work, read one network service page and map its constructs to a traditional network diagram.

This routine is deliberately small. The portal is too large to read systematically. One verified setting per week builds more skill than an unread list of bookmarks.

## Deep dive: reading the documentation effectively

### Anatomy of a reference page

A Microsoft Learn reference page follows a predictable pattern. The title states the subject. A breadcrumb shows the product hierarchy. A short introduction states what the page covers. The body may include syntax blocks, parameter tables, notes, and examples. A feedback area appears near the end. A learner should read the introduction and the notes before the examples, because the notes often state which roles or licences are required.

The table of contents in the left pane is more useful than site search for a familiar product. It shows related pages in context. A learner who opens a settings page and then browses its siblings often finds the companion setting they needed. Search is better when you know an exact error message or cmdlet name.

### The role of learning paths

Learning paths group modules into a sequence with a stated audience and a rough time commitment. They are useful when you need a structured introduction to a product. They are not a substitute for reference material. A path may simplify a topic to keep the lesson short. When a detail matters, open the reference page and confirm it.

Certification pages list exam objectives. Those objectives make a good study checklist even if you do not plan to take the exam. A learner can map each objective to a vault module and to a lab exercise. This turns a long list into a practical plan.

### Tracking change

Microsoft products change often. The site provides "What's new" links, release notes, and lifecycle pages. A learner should check these before relying on a setting from an older note. Record the product name, the page title, and the date in your vault. If a behaviour changes later, the record tells you what you read.

Redirects are common during product renames. When a link redirects, record the final address. This makes the note more durable than one that stores the old address.

### Connecting to the vault

The documentation is most useful when it supports a specific module. Windows audit pages support `06-Operating-System-Security`. Entra identity pages support `11-Identity-and-Access-Management`. Azure network pages support `03-Network-Security`. Write the connection as path text in those modules, because they belong to a different domain.

## References

- [Microsoft Learn](https://learn.microsoft.com/) — Microsoft. Accessed 2026-11-27.
- [Azure documentation on Microsoft Learn](https://learn.microsoft.com/en-us/azure/) — Microsoft. Accessed 2026-11-27.
