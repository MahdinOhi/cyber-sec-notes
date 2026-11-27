---
title: OWASP Documentation
module: References and Resources
category: Standards Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - owasp
  - web-security
  - application-security
url: https://owasp.org/
related_modules:
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# OWASP Documentation

> [!info]+ Key idea
>
> The Open Web Application Security Project publishes free, practical knowledge for web and application security. This note explains the major OWASP projects, how to navigate the site, and which documents support each stage of web security study.

> [!important]+ De facto standards
>
> OWASP is not a formal standards body, but its Top 10 lists, cheat sheets, and testing guide are used as reference material across industry. Treat them as authoritative community guidance, not as law or certification requirements.

## Introduction

The Open Web Application Security Project (OWASP) is a nonprofit foundation that produces free security resources. Its work is created by volunteers and published under open licenses. The material spans web applications, APIs, mobile applications, source code review, and software supply chain security.

The value of OWASP for a beginner is its combination of breadth and usability. A formal standard such as ISO/IEC 27001 describes management requirements. A NIST Special Publication may run to a hundred pages of dense guidance. OWASP projects are usually written so a developer or tester can use them directly. The Cheat Sheet Series, for example, gives short, focused rules for a single topic such as password storage or cross-site scripting prevention.

This note describes the documentation itself. It does not repeat the content of the cheat sheets, because those notes belong in `15-References-and-Resources/Cheat-Sheets/`. The purpose here is to tell you where each OWASP resource lives, what it contains, and when to use it.

## Reference record

| Field | Value |
|---|---|
| Official organization | OWASP Foundation |
| Documentation name | OWASP project documentation, including the Top 10, API Security Top 10, Cheat Sheet Series, ASVS, MASVS, and Web Security Testing Guide |
| Official URL | https://owasp.org/ |
| Purpose | Provide free, practical application security knowledge for developers, testers, and organizations |
| Main sections | Projects, Top 10, API Security Top 10, Cheat Sheet Series, ASVS, MASVS, WSTG, Juice Shop, ZAP |
| Important technical topics | Injection, broken access control, authentication, cryptography, configuration, SSRF, software supply chain, API authorization |
| Version information | Each project has its own release cycle; the Top 10 and API Top 10 are identified by year, and other projects use version numbers |
| Target audience | Web developers, application security testers, students, and security managers |
| Recommended starting point | Read the OWASP Top 10 overview, then the matching cheat sheet for the vulnerability you are studying |
| Related vault modules | `07-Web-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Volunteer-driven projects vary in depth; list years matter; a cheat sheet is guidance, not a complete design specification |
| Last verified | 2026-11-27 |

## Main sections of the OWASP site

The main site at `https://owasp.org/` is a hub. The pages verified on 2026-11-27 include the home page, the Top 10 project page, the API Security project page, and the Cheat Sheet Series page. Note that the older address `owasp.org/www-project-top-ten/` redirects to `owasp.org/projects/top-ten`, and the older cheat sheet address redirects to `owasp.org/projects/cheat-sheet-series`. Recording redirect targets is useful because it avoids a broken link later.

### Top 10

The OWASP Top 10 is a ranked list of the most critical web application security risks. The current edition is the 2025 list, as recorded in this vault's verified facts. Each category includes a description, typical weaknesses, example attack scenarios, and guidance on prevention. The document is designed to start a conversation, not to replace a full testing standard.

A learner should not memorize the list in isolation. Each category connects to a technical mechanism. Broken access control concerns whether a user can act outside their permissions. Injection concerns untrusted data being interpreted as code or commands. Understanding the mechanism makes the list useful in a real code review.

### API Security Top 10

The OWASP API Security Top 10 2023 focuses on risks specific to application programming interfaces. APIs have different failure modes from traditional web pages. Object-level authorization failures, authentication failures, and unrestricted resource consumption are common examples. This list is current in the vault's verified facts.

### Cheat Sheet Series

The Cheat Sheet Series is a collection of short, focused guides. Topics include cross-site scripting prevention, SQL injection prevention, password storage, session management, cross-site request forgery prevention, content security policy, and transport layer protection. The series is the fastest way to move from "I know the risk name" to "I know what to change in code".

### Application Security Verification Standard

The Application Security Verification Standard (ASVS) is a list of verification requirements. It gives a development team a way to check how thoroughly an application has been reviewed. It is more detailed than the Top 10 and is often used in security requirements and procurement.

### Mobile Application Security Verification Standard

The Mobile Application Security Verification Standard (MASVS) applies the same idea to mobile applications. It covers platform interaction, cryptography, authentication, and resilience.

### Web Security Testing Guide

The Web Security Testing Guide (WSTG) describes how to test for vulnerabilities. It is the practical companion to ASVS. Where ASVS states what must be verified, WSTG explains a testing method.

### Tools and labs

OWASP also maintains OWASP ZAP, a web application security scanner, and OWASP Juice Shop, an intentionally vulnerable training application. ZAP is documented in `[[OWASP-ZAP-Documentation]]`. Juice Shop supports labs in `14-Practical-Labs-and-CTFs`.

> [!warning]+ Use authorized targets only
>
> OWASP testing resources are for systems you own or have explicit permission to test. Use Juice Shop or a local lab. Do not point a scanner at a production system or a third-party website.

## Important technical topics

### Injection and input handling

Injection risks arise when untrusted input is interpreted as instructions. SQL injection, command injection, and cross-site scripting are different examples of the same pattern. The OWASP cheat sheets explain the correct approach for each context. Parameterized queries address SQL injection. Output encoding addresses cross-site scripting. Context matters, because the same input may be safe in one part of a page and dangerous in another.

### Access control

Broken access control appears repeatedly in OWASP material. It includes missing checks on object identifiers, forced browsing, and privilege escalation. A learner should connect this topic to the identity work in `11-Identity-and-Access-Management`. Authentication answers who a user is. Authorization answers what that user may do. Many real failures are authorization failures, not authentication failures.

### Cryptographic failures

OWASP material describes common cryptographic mistakes such as weak algorithms, poor key management, and missing transport protection. The details belong in `04-Cryptography` and the OpenSSL note. OWASP explains the application-level consequence. NIST and RFC documents explain the underlying algorithms and protocols.

### Security misconfiguration

Misconfiguration includes default accounts, unnecessary services, verbose error messages, and missing headers. This topic is easy to practise in a local lab because it does not require a complex exploit. A learner can inspect response headers with a browser or a proxy and compare them with OWASP guidance.

### Server-side request forgery

Server-side request forgery (SSRF) occurs when a server fetches a resource chosen by an attacker. The risk is that the server can reach internal services that the attacker cannot. Modern OWASP lists treat this as a distinct category because cloud metadata services make the impact severe.

### Software supply chain

Software supply chain risks concern the components and build process used to produce an application. OWASP material in this area connects to dependency scanning and software bills of materials. It supports advanced work in application security programs.

## Navigating the documentation

The following diagram shows how to turn a vulnerability name into a practical change.

```mermaid
flowchart TD
  A["See a vulnerability name"] --> B["Open the OWASP Top 10 or API Top 10"]
  B --> C["Read the category description"]
  C --> D["Open the matching cheat sheet"]
  D --> E["Find the prevention rule"]
  E --> F["Apply the rule in a local lab"]
  F --> G["Test with ZAP or a proxy"]
  G --> H["Record the result in the vault"]
```

The diagram starts with a name because that is how learners usually encounter the material. It ends with a recorded result because documentation without practice is easy to forget. A learner who reads the cross-site scripting cheat sheet and then observes the header behaviour in a local application will remember the rule.

A practical navigation sequence looks like this. Open the OWASP home page. Choose the Top 10 or the API Security Top 10 based on the target. Read the category that matches your lab. Open the corresponding cheat sheet. Copy the principle into your notes, not the example code, because examples depend on the framework.

```text
https://owasp.org/
https://owasp.org/projects/top-ten
https://api-security.owasp.org/
https://owasp.org/projects/cheat-sheet-series
```

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| `https://owasp.org/` | Project directory and news | Finding the right OWASP project |
| `https://owasp.org/projects/top-ten` | Current web application risk list | Structuring a web security study plan |
| `https://api-security.owasp.org/` | Current API security risk list | API testing and design reviews |
| `https://owasp.org/projects/cheat-sheet-series` | Short prevention guides | Implementation work and code review |
| ASVS project page | Verification requirements | Defining a review checklist |
| WSTG project page | Testing methodology | Planning an authorized test |
| Juice Shop project page | Vulnerable practice application | Safe hands-on labs |

## Practical example

A learner studying cross-site scripting can follow a short loop. Read the relevant category in the Top 10. Open the cheat sheet and identify the output encoding rule for the context you are using. Build a small local page that reflects input. Use a browser or OWASP ZAP to test how the page behaves. Record what changed after applying the rule.

```text
1. Read the OWASP Top 10 category
2. Open the matching cheat sheet
3. Identify the context-specific rule
4. Change a local application
5. Test in an authorized lab
```

The expected result is a clear before-and-after difference in the lab. No command output is fabricated here because the result depends on the application you build. The documentation gives the rule; the lab gives the evidence.

## Target audience and prerequisites

The Top 10 and cheat sheets suit beginners who know basic web concepts such as request, response, cookie, and session. A learner should review `07-Web-Security` material before attempting the ASVS or WSTG. Developers benefit most from cheat sheets. Testers benefit most from WSTG. Managers benefit from the Top 10 and ASVS because both provide a common vocabulary.

## Reliability and limitations

OWASP is a respected primary source for its own projects. Its limitations come from its structure. Projects are maintained by volunteers, so depth and update frequency vary. A cheat sheet may reflect one recommended approach while another valid approach exists. Always check the project page for the current version and last update.

The year in a list title matters. The 2025 Top 10 and the 2023 API Security Top 10 are the current editions in this vault. Older lists are still useful for historical context but should not be cited as current. Redirects also change. The older `www-project` addresses observed in 2026-11-27 now redirect, so this note records the new targets.

## Recommended starting point

Read the OWASP Top 10 overview once, from beginning to end, without trying to memorize it. Then pick one category that matches the lab you are currently doing. Open the matching cheat sheet and apply one rule. Repeat with a different category next week. This approach turns a broad list into a set of usable habits.

For API work, use the API Security Top 10 instead of the web Top 10. For verification work, move to ASVS. For testing work, move to WSTG.

## Related vault notes

- [[OWASP-ZAP-Documentation]] — the official documentation for the OWASP web scanner.
- [[00-Documentation-Index]] — the entry point for this folder.
- [[Burp-Suite-Documentation]] — a commercial proxy and scanner used for the same practical work.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Choosing the right OWASP project

Learners often ask which OWASP document to read first. The answer depends on the task. The following list is a practical decision guide.

If you need a broad overview of web risk, read the Top 10. It gives a shared vocabulary and takes little time. If you are writing code and need a rule, open the Cheat Sheet Series. If you are defining what a review must check, use ASVS. If you are planning an authorized test, use the Web Security Testing Guide. If you are building an API, start with the API Security Top 10. If you need a tool, use ZAP. If you need a safe target, use Juice Shop.

These projects overlap, but they are not duplicates. The Top 10 explains why a risk matters. A cheat sheet explains one prevention rule. ASVS lists verification requirements. WSTG describes testing steps. A learner who understands that division will stop trying to find one document that does everything.

## Common mistakes with OWASP material

The first mistake is memorizing the list without understanding the mechanism. Knowing that a vulnerability is on a list does not help you recognize it in code. Study the underlying behaviour instead. For example, understand how untrusted input becomes executable in a particular context. The list then becomes a memory aid rather than a substitute for knowledge.

The second mistake is using an old edition. The vault records the 2025 Top 10 and the 2023 API Security Top 10 as current. Older lists remain online and are often quoted in tutorials. Check the year on the project page before citing a category name or rank.

The third mistake is treating a cheat sheet as a complete design specification. A cheat sheet gives focused guidance for one topic. It does not cover the full architecture of an application. Use it as a rule for a specific decision, then verify that the rest of the design is consistent.

The fourth mistake is scanning without permission. OWASP ZAP and the testing guide are meant for authorized work. Use a local lab or an application you own. A scan against a third-party system can be disruptive and may be illegal.

The fifth mistake is copying example code without adapting it. Examples show a principle in one language or framework. The same principle may need a different implementation in your stack. Understand the rule, then apply it to your code.

## References

- [OWASP home page](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/projects/top-ten) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://api-security.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) — OWASP Foundation. Accessed 2026-11-27.
