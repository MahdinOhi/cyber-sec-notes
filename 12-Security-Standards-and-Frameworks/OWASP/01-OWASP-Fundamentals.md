---
title: OWASP Fundamentals
module: Security Standards and Frameworks
category: OWASP
difficulty: Beginner
tags:
  - owasp
  - application-security
  - foundation
  - standards
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/
  - https://owasp.org/www-project-top-ten/
  - https://owasp.org/Top10/2025/
---

# OWASP Fundamentals

> [!info]+ Key idea
>
> OWASP (Open Worldwide Application Security Project) is a nonprofit foundation that publishes free, open resources for improving software security. Its best-known output, the OWASP Top 10, is an awareness document that ranks the most critical web application security risks.

## Introduction

Application security (AppSec) is the practice of finding, fixing, and preventing security weaknesses in software. Many organizations struggle to know where to start. OWASP answers that question with free, practical, community-built guidance.

OWASP stands for Open Worldwide Application Security Project. Before 2024 the acronym expanded to Open Web Application Security Project. The organization kept the same abbreviation when it widened its scope beyond the web. OWASP is a nonprofit foundation. It does not sell certification or sell products. All of its material is free and open under permissive licenses.

This note explains what OWASP is, why it exists, what it produces, and how to use its work. It also introduces the web application architecture that the rest of this OWASP domain assumes. Later notes go deeper into the [[02-Secure-Development-Lifecycle|secure development lifecycle]], [[03-Threat-Modeling-with-OWASP|threat modeling]], the [[04-OWASP-Top-10-2025-Overview|OWASP Top 10 2025]], and the [[16-OWASP-API-Security-Top-10-2023-Overview|API Security Top 10 2023]].

## Why Open Application Security Guidance Matters

Software now mediates most daily activity. People bank, shop, learn, and communicate through web applications and APIs. A flaw in one of these systems can expose millions of records. The cost of a breach includes incident response, legal penalties, notification, and lost trust. Prevention is cheaper than recovery. Yet many developers receive little security training, and many organizations cannot afford large security teams.

Closed, vendor-specific guidance does not solve this problem. A single vendor cannot cover every language, framework, and deployment model. Guidance that requires a paid license also fails the teams that need it most. Open guidance works better for four reasons.

- It reaches everyone. A developer in any country can read the same page as a large enterprise team.
- It survives review. Many practitioners read and critique open material. Errors are found and corrected in public.
- It adapts. Contributors update open documents as technology changes. The move from the 2021 edition to the OWASP Top 10 2025 shows this adaptation in practice.
- It enables shared tooling. When everyone uses the same test language and identifiers, tools and reports become comparable.

Open guidance also has limits. It cannot force an organization to act. It cannot replace management support, secure design, or testing. OWASP states plainly that the Top 10 is a starting point. A team must still build a program that fits its own risk profile.

## History and Mission

OWASP began in 2001. A small group of developers wanted shared, open knowledge about web application security. At that time, application security information was scarce and often proprietary. The founders created a mailing list and a website. The project grew into a global foundation with chapters, conferences, and hundreds of projects.

The evolution of the Top 10 illustrates the organization's growth. The first edition appeared in 2003. The 2004 and 2007 editions followed. The 2010 and 2013 editions expanded the list and added more data. The 2017 edition added categories such as XML External Entities and Insecure Deserialization. The 2021 edition introduced Software and Data Integrity Failures and Insecure Design. The 2025 edition added Software Supply Chain Failures and Mishandling of Exceptional Conditions, and it folded server-side request forgery (SSRF) into A01. Each edition reflects how software changed. Cloud services, continuous integration pipelines, and software supply chains created new risks that earlier lists did not name.

The mission is straightforward. OWASP aims to improve software security through open-source projects, global communities, and education. Three ideas shape everything it does.

- Openness. Anyone can read, use, and contribute to OWASP material. There is no paywall and no membership requirement to use the documentation.
- Community. Practitioners from many backgrounds write and review the content. Broad review reduces the chance that one vendor's view dominates.
- Practicality. OWASP resources are meant to be used, not just read. They include checklists, tools, test guides, and vulnerable applications for practice.

> [!note]+ What OWASP is not
>
> OWASP is not a regulator. It does not certify products and it does not issue compliance badges. A claim that a product is OWASP certified is false. OWASP publishes guidance and tools; teams decide how to use them.

## What OWASP Produces

OWASP hosts many projects. They fall into several groups.

- Awareness documents. The OWASP Top 10 lists the most critical web application risks. The OWASP API Security Top 10 does the same for application programming interfaces (APIs). These documents raise awareness; they are not laws.
- Reference standards. The Application Security Verification Standard (ASVS) defines verification requirements at three levels. Teams use it to specify how much security testing an application needs.
- Testing guidance. The Web Security Testing Guide (WSTG) describes how to test for specific weaknesses. It gives testers a shared method and vocabulary.
- Cheat sheets. The Cheat Sheet Series gives short, focused guidance on topics such as password storage, cross-site scripting (XSS) prevention, and error handling.
- Process models. The Software Assurance Maturity Model (SAMM) helps organizations measure and improve their secure development practices over time.
- Tools. Zed Attack Proxy (ZAP) is a web application security scanner. Dependency-Check finds known vulnerabilities in project dependencies. Threat Dragon supports threat modeling.
- Learning targets. Juice Shop and WebGoat are intentionally vulnerable applications. They provide a safe place to practice attacks.

Each of these appears in a later note in this domain. The [[27-ASVS|ASVS]], [[28-WSTG|WSTG]], [[29-Cheat-Sheet-Series|Cheat Sheet Series]], [[30-SAMM|SAMM]], [[31-Dependency-Check|Dependency-Check]], [[32-ZAP|ZAP]], [[33-Juice-Shop-and-WebGoat|Juice Shop and WebGoat]], and [[34-Threat-Dragon-and-MASVS|Threat Dragon and MASVS]] notes cover them in detail.

These resources work together. ASVS states what to verify. WSTG states how to test. The cheat sheets show how to implement common controls. SAMM measures the maturity of the process that produces the software. ZAP and Dependency-Check automate parts of testing. Juice Shop and WebGoat give testers a legal target. Threat Dragon helps find design problems before code is written. MASVS extends the same ideas to mobile applications. A team that uses only one of these gets a partial view.

## Web Application Architecture

To understand OWASP guidance, a reader needs a mental model of a web application. The diagram below shows a common architecture used by many OWASP documents.

```mermaid
flowchart TD
  U["User browser"] -->|"HTTPS request"| WAF["Reverse proxy or WAF"]
  WAF --> LB["Load balancer"]
  LB --> FE["Front-end web server"]
  FE --> API["Application API layer"]
  API --> AUTH["Authentication and authorization service"]
  API --> DB["Database"]
  API --> CACHE["Cache and object store"]
  API --> EXT["External third-party APIs"]
  API --> QUEUE["Message queue and workers"]
  LOG["Central logging and alerting"] <--- API
  LOG <--- AUTH
  LOG <--- WAF
```

Read the diagram from the user to the data. The user's browser sends an HTTPS request. A reverse proxy or web application firewall (WAF) receives it first. A load balancer spreads traffic across web servers. The front-end web server serves pages or a single-page application. The API layer holds business logic. It calls an authentication and authorization service, a database, a cache, a message queue, and external APIs. Logging and alerting collect events from the edge, the API, and the identity service.

Each boundary in this picture is a trust boundary. A trust boundary is a point where data passes from one security domain to another. OWASP risks often appear at these boundaries. Data from the browser crosses into the server. The API crosses into the database. The application crosses into a third-party service. Attacks such as injection, broken access control, and server-side request forgery exploit weak checks at these points.

> [!important]+ Architecture drives risk
>
> Security controls belong where trust changes. A check placed only in the browser is not a control, because an attacker controls the browser. Server-side code must repeat every security decision.

Each component in the diagram has a security role.

- The browser is untrusted. It runs attacker-controlled script. It can send any request, header, or body the attacker chooses.
- The reverse proxy or WAF filters obvious attacks, terminates transport layer security (TLS), and hides server details. It is a defense layer, not the only control.
- The load balancer spreads requests. It can also enforce connection limits that reduce resource exhaustion.
- The front-end server serves static content and renders pages. It must not make authorization decisions that the API will trust.
- The API layer holds business logic. It is the main place for access control, input validation, and output encoding.
- The identity service proves who the caller is and issues tokens. It manages sessions and revocation.
- The database stores persistent data. It enforces constraints and isolates tenants.
- The cache and object store speed up reads. They must not become a path around access control.
- The queue and workers perform asynchronous tasks. They need the same checks as synchronous paths.
- External APIs introduce third-party data. That data deserves the same suspicion as user input.
- Central logging and alerting record security events and trigger a response.

A second view helps explain how data moves. The sequence diagram below follows one request that reads an account record.

```mermaid
sequenceDiagram
  participant U as User browser
  participant P as Proxy and WAF
  participant A as API layer
  participant I as Identity service
  participant D as Database
  participant L as Logging service
  U->>P: HTTPS GET /accounts/42
  P->>A: Forward request with headers
  A->>I: Validate token and scope
  I-->>A: Subject and permissions
  A->>D: Query with owner filter
  D-->>A: Authorized row
  A->>L: Write access event
  A-->>P: 200 response
  P-->>U: Rendered account data
```

The sequence shows why authorization belongs in the API layer. The browser asks for account 42. The API asks the identity service who the caller is. The API then queries the database with an owner filter. Only after those checks does it return data. It also writes an audit event. If any of those steps are missing, the request becomes an access control failure, a logging failure, or both.

## How the OWASP Top 10 Fits In

The OWASP Top 10 is the most widely known OWASP document. It is a standard awareness document for developers and web application security teams. It represents a broad consensus about the most critical security risks to web applications.

The current edition is the OWASP Top 10 2025. It lists ten categories.

| Rank | Category | Short meaning |
|---:|---|---|
| A01 | Broken Access Control | Users act outside their permissions |
| A02 | Security Misconfiguration | Wrong or weak settings across the stack |
| A03 | Software Supply Chain Failures | Compromise in dependencies, builds, or distribution |
| A04 | Cryptographic Failures | Missing or weak protection of data |
| A05 | Injection | Untrusted input reaches an interpreter |
| A06 | Insecure Design | Missing or ineffective security controls by design |
| A07 | Authentication Failures | Weak proof of identity or session handling |
| A08 | Software or Data Integrity Failures | Untrusted code or data treated as trusted |
| A09 | Security Logging and Alerting Failures | Events not recorded or not acted upon |
| A10 | Mishandling of Exceptional Conditions | Errors and unusual states handled badly |

> [!warning]+ Use current names
>
> The 2025 edition renamed several categories. A07 is now Authentication Failures, not Identification and Authentication Failures. A09 is now Security Logging and Alerting Failures. A10 is new. Do not present 2021 category names as current. See [[15-Top-10-2021-to-2025-Comparison]] for the full mapping.

The Top 10 is deliberately a short list. Ten categories are easy to remember and discuss. The list is not a complete control framework. It does not replace ASVS, threat modeling, or a full secure development program. Think of it as the first step in changing a development culture toward secure code.

## The OWASP Top 10 Methodology

The 2025 edition is data-informed but not blindly data-driven. The team ranked several categories from contributed data. Contributors supplied data for more than 2.8 million applications. The team also ran a community survey. The survey promotes risks that practitioners see but that automated testing may not capture well.

This mixed method matters. Automated tools find common, testable weaknesses well. They find design flaws and emerging risks poorly. A category can be important even when it has few findings in a dataset. A03 Software Supply Chain Failures is a clear example. It had a small number of mapped common vulnerabilities and exposures (CVEs) in the data, yet the community ranked it as the top concern.

The team groups weaknesses by Common Weakness Enumeration (CWE). A CWE is a catalog entry that describes a software weakness type. The 2025 edition analyzed 589 CWEs and mapped 248 of them into the ten categories. Using many CWEs per category helps teams select the weaknesses relevant to their language and framework.

Each category page in the 2025 edition includes a score table. The table reports mapped CWE count, maximum incidence rate, average incidence rate, maximum coverage, average coverage, weighted exploit score, weighted impact score, total occurrences, and related CVE count. Incidence rate is the share of tested applications with at least one instance of a weakness. Coverage is the share of testing harnesses that can find the weakness. Exploit and impact scores come from Common Vulnerability Scoring System (CVSS) data mapped to each CWE. A high incidence rate means the risk is common. A high exploit score means it is easy to trigger. A high impact score means the consequence is severe. A reader should not reduce a category to a single number; the combination matters.

The methodology has limits that a careful reader should note. Contributed data reflects what tools could test. Design flaws and emerging threats may be absent. The community survey corrects some of this bias but introduces its own, because survey participants are self-selected. Categories also overlap by design. SSRF, for example, appears inside A01 in the 2025 edition and also appears as API7 in the API Security Top 10 2023. Overlap is expected, not an error.

## Using OWASP Resources in Practice

A newcomer can follow a simple sequence.

1. Learn the Top 10. Use it to build shared vocabulary across developers, testers, and managers.
2. Pick a verification level in ASVS. Write security requirements into the definition of done.
3. Use the WSTG to design test cases. Train testers on a local vulnerable application such as Juice Shop.
4. Add cheat sheets to code review checklists. Reviewers can link to a single authoritative page instead of repeating advice.
5. Add ZAP and Dependency-Check to the continuous integration (CI) pipeline. Treat tool findings as leads, not final judgments.
6. Use threat modeling early. Find design flaws before code exists.
7. Measure progress with SAMM. Improvement is a multi-year program, not a one-time project.

> [!note]+ Start with process, not tools
>
> A scanner finds symptoms. It rarely fixes the root cause. Teams that start with tools often drown in findings. Teams that start with requirements, design, and reusable controls get better long-term results.

## A Small Local Inventory Script

The following script reads a local JSON catalog of OWASP projects and prints a short summary. It shows how to turn OWASP's public project metadata into a small internal reference. It uses only the Python standard library.

Purpose: list local OWASP resource records and the domain note that documents each one. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless the reader runs it locally.

```python
import json
from pathlib import Path

CATALOG = Path("owasp_resources.json")

SAMPLE = [
    {"name": "OWASP Top 10 2025", "kind": "awareness", "note": "04-OWASP-Top-10-2025-Overview"},
    {"name": "ASVS", "kind": "verification", "note": "27-ASVS"},
    {"name": "WSTG", "kind": "testing", "note": "28-WSTG"},
    {"name": "ZAP", "kind": "tool", "note": "32-ZAP"}
]

def load(path):
    if not path.exists():
        path.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    return json.loads(path.read_text(encoding="utf-8"))

def main():
    for item in load(CATALOG):
        print(f"{item['kind']:12} {item['name']:24} -> {item['note']}")

if __name__ == "__main__":
    main()
```

The `load` function creates a synthetic catalog file on first run so the example works without setup. The `main` function prints each record with fixed-width columns. Expected output format is one line per resource with three fields: kind, name, and note. Error handling is minimal on purpose; a malformed JSON file raises an exception. In production code, validate each record before use.

Security considerations: the script writes a local file and reads it back. Do not point it at an untrusted path. Limitations: it is a catalog printer, not a vulnerability scanner. Testing method: run `python owasp_resources.py` twice. The first run creates the file; the second run reads it. Confirm the four lines match the sample records.

A second short example checks security headers on a local test server. Security headers are HTTP response headers that instruct the browser to behave safely. A missing header is an A02 Security Misconfiguration finding. This example uses only the standard library and targets a local address.

Purpose: verify that a local application returns three common security headers. Prerequisites: a local web server on port 8080. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run against a local server.

```python
from urllib.request import urlopen

URL = "http://127.0.0.1:8080/"
REQUIRED = ["Content-Security-Policy", "X-Content-Type-Options", "Strict-Transport-Security"]

with urlopen(URL, timeout=3) as response:
    headers = {k.lower(): v for k, v in response.headers.items()}

for name in REQUIRED:
    state = "present" if name.lower() in headers else "missing"
    print(f"{name}: {state}")
```

The `urlopen` call opens a local HTTP connection with a three-second timeout. The dictionary comprehension lowercases header names so the check is case-insensitive. The loop prints whether each required header is present. Expected output format is three lines, each with a header name and the word present or missing. Error handling is intentionally minimal; a connection refusal raises an exception. Treat output as illustrative until run locally.

Security considerations: point this only at a system you own. Do not scan third-party hosts. Limitations: the presence of a header does not prove its value is correct, and HTTP local traffic cannot carry HSTS meaningfully. Testing method: start a local server that sets two of the three headers and confirm the script reports one missing header.

## Common Mistakes and Misconceptions

- Treating the Top 10 as a complete security program. It is an awareness list.
- Memorizing category names without understanding root causes. Root causes drive mitigation.
- Trusting client-side checks. All security decisions must run on the server.
- Copying cheat sheet code without understanding the context. Controls depend on the interpreter and data flow.
- Running a scanner once and declaring the application secure. Testing is continuous.
- Using outdated category names in reports. Reports should state the edition and use its exact names.

Three misconceptions deserve a direct answer. First, some readers assume that a low-ranked category is unimportant. Ranking reflects data and survey results, not the risk to one specific application. A small internal tool with a critical access control flaw is more dangerous than a public site with a cosmetic header issue. Second, some readers assume that OWASP replaces regulation. It does not. A regulator may require specific controls that the Top 10 does not mention. Third, some readers assume that open guidance is less rigorous than paid material. OWASP documents go through public review and cite primary sources.

## Frequently Asked Questions

How often does the Top 10 change? The project has released roughly every three to four years, but there is no fixed schedule. Teams should check the official page before each reporting cycle.

Is the Top 10 a standard? OWASP calls it a standard awareness document. It is not a formal consensus standard such as an ISO publication and it carries no legal force.

Do I need to memorize all ten categories? No. Understanding root causes and controls matters more than recalling names. Reports can use the official list as a reference.

Can OWASP help with mobile or API security? Yes. MASVS covers mobile applications and the API Security Top 10 2023 covers APIs. See [[34-Threat-Dragon-and-MASVS|Threat Dragon and MASVS]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API Security Top 10 overview]].

## Relationship to Other Frameworks

OWASP focuses on application software. Other frameworks cover different layers. The Center for Internet Security (CIS) Controls v8.1 covers enterprise cyber hygiene. NIST Cybersecurity Framework 2.0 organizes security outcomes into six functions. ISO/IEC 27001 defines an information security management system. Payment Card Industry Data Security Standard (PCI DSS) v4.0.1 focuses on payment card data. SOC 2 reports on service organization controls.

These frameworks complement OWASP. A secure coding requirement from ASVS can support a PCI DSS requirement or a CIS Control. Cross-framework mapping is useful, but equivalence is rarely exact. The vault covers that work in `12-Security-Standards-and-Frameworks/Security-Compliance/`.

## Summary

OWASP gives the security community a shared, open foundation. Its Top 10 frames the risk conversation. Its ASVS, WSTG, cheat sheets, SAMM, and tools turn that conversation into action. The architecture diagram shows where trust boundaries sit and why server-side controls matter. The next notes build on this base.

## References

- [OWASP Foundation](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 project page](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Software Assurance Maturity Model](https://owaspsamm.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. Accessed 2026-11-27.
