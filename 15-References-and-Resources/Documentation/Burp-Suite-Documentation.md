---
title: Burp Suite Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - burp-suite
  - web-security
  - proxy
url: https://portswigger.net/burp/documentation
related_modules:
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Burp Suite Documentation

> [!info]+ Key idea
>
> The official Burp Suite documentation explains proxy interception, scanning, repeater, intruder, and extensions. This note shows how to navigate it and how to use each tool in an authorized web lab.

> [!warning]+ Authorized targets only
>
> Burp Suite is used against web applications you own or have explicit permission to test. PortSwigger provides deliberately vulnerable labs for practice. Do not intercept traffic from systems you do not control.

## Introduction

Burp Suite is a platform for web application security testing. It includes an intercepting proxy, a scanner, a request repeater, an automation tool, and an extension marketplace. PortSwigger publishes the documentation at `portswigger.net/burp/documentation`, which was fetched successfully on 2026-11-27.

The documentation is organized by edition and tool. A learner can start with the community edition docs and the Web Security Academy. The professional and enterprise editions add scanning and collaboration features. This note does not state prices, because they change and must be checked on the official site.

This note explains the documentation set. It does not replace the Burp Suite cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | PortSwigger |
| Documentation name | Burp Suite documentation and Web Security Academy |
| Official URL | https://portswigger.net/burp/documentation |
| Purpose | Document proxy, scanner, repeater, intruder, extensions, and configuration |
| Main sections | Getting started, proxy, scanner, repeater, intruder, sequencer, decoder, comparer, logger, extensions |
| Important technical topics | Interception, scopes, HTTP history, active and passive scanning, authentication, macros, BApp store |
| Version information | Editions and releases are described on the site; check the product page for current details |
| Target audience | Web security learners, application testers, developers, bug bounty researchers |
| Recommended starting point | Getting started and the proxy documentation |
| Related vault modules | `07-Web-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Some features require paid editions; scanning can affect a target; documentation assumes HTTP knowledge |
| Last verified | 2026-11-27 |

## Main sections

### Getting started

The getting started material explains how to configure a browser to send traffic through Burp. It covers the proxy listener and the browser certificate. A learner must complete this correctly or no traffic will appear.

### Proxy

The proxy documentation explains interception, HTTP history, and target scope. Scope controls which requests are captured and shown. A learner should set a narrow scope for a lab to avoid capturing unrelated traffic.

### Scanner

The scanner documentation covers passive and active scanning. Passive scanning observes traffic without sending new requests. Active scanning sends crafted requests and can affect the target. Use active scanning only in authorized labs.

### Repeater

Repeater lets a tester modify and resend a single request. It is the best tool for understanding how a parameter changes a response. A learner can use it to confirm a behaviour suggested by OWASP material.

### Intruder

Intruder automates requests with payloads. It is used for controlled tests such as checking parameter handling. The documentation explains payload positions and attack types. Use synthetic payload lists in labs.

### Supporting tools

Sequencer tests randomness in tokens. Decoder encodes and decodes data. Comparer highlights differences between responses. Logger records traffic. Each has a documentation page.

### Extensions

The BApp store and extension documentation explain how to add functionality. A learner should review an extension before installing it, because it can see all intercepted traffic.

## Important technical topics

### Interception and scope

Interception pauses a request so the tester can inspect or change it. Scope defines which hosts are in focus. The documentation explains how to avoid intercepting browser background traffic. A narrow scope makes lab work much clearer.

### HTTP history

HTTP history records requests and responses. A learner can filter it by method, status code, or MIME type. The documentation explains the columns and filters. This is where most initial exploration happens.

### Authentication and session handling

Burp can handle authenticated testing through logged-in sessions, cookies, and macros. The documentation explains the configuration. A learner should use a dedicated test account in a lab application.

### Scanner findings

The scanner produces findings with evidence. The documentation explains how to review them. A learner should confirm a finding manually in Repeater rather than trusting an automated label. Pair the review with OWASP cheat sheets in `[[OWASP-Documentation]]`.

### Certificates and TLS interception

Burp uses a certificate to inspect HTTPS traffic. The documentation explains how to install the certificate in the browser. Only install it for a lab browser profile, not for a browser used for personal accounts.

## Navigating the documentation

The following diagram shows a route from an application to a verified behaviour.

```mermaid
flowchart TD
  A["Lab web application"] --> B["Configure the browser proxy"]
  B --> C["Set a narrow target scope"]
  C --> D["Browse and review HTTP history"]
  D --> E["Send a request to Repeater"]
  E --> F["Change one parameter"]
  F --> G["Compare the response"]
  G --> H["Record the finding"]
```

The diagram avoids scanning at the first step. A learner who understands the request and response manually gains more than one who starts with an automated scan. Scanning comes later, after scope and permission are confirmed.

A practical sequence for a learner studying a request looks like this. Open the getting started documentation. Configure the lab browser. Set a narrow scope. Browse one page. Open a request in Repeater. Change one synthetic value. Compare the response. Record what changed.

```text
https://portswigger.net/burp/documentation
```

The documentation site is the entry point. Each tool has its own section from there.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Documentation home | Product and edition navigation | Starting a search |
| Getting started | Proxy and browser setup | First lab session |
| Proxy documentation | Intercept and scope | Capturing requests |
| HTTP history documentation | Filtering recorded traffic | Exploration |
| Repeater documentation | Manual request testing | Understanding behaviour |
| Scanner documentation | Passive and active scanning | Later stage checks |
| Authentication documentation | Session handling | Logged-in testing |
| Extensions documentation | BApp store usage | Extending the toolkit |

> [!warning]+ Keep lab separation
>
> Use a dedicated browser profile for Burp. Remove the Burp certificate when the lab is finished. Do not use the same profile for personal accounts.

## Practical example

A learner wants to understand how an application responds to a changed parameter. Configure the lab browser and proxy. Set a narrow scope. Browse the page. Send the request to Repeater. Change one synthetic value. Record the response difference. No response body is fabricated because it depends on your lab application.

```text
1. Configure a lab browser profile
2. Set a narrow scope
3. Browse one page
4. Send a request to Repeater
5. Change one value
6. Record the difference
```

The documentation explains the tool. OWASP material explains the risk. The lab supplies the evidence.

## Target audience and prerequisites

Burp documentation suits learners who understand HTTP requests, responses, headers, and status codes. The Web Security Academy provides free labs for beginners. A learner should complete basic web security material before using advanced scanner features.

## Reliability and limitations

PortSwigger documentation is a primary source for Burp Suite. It is detailed and updated with the product. Features differ between editions. Check the edition comparison before assuming a feature is available.

Automated scanning produces findings that need review. The documentation states this. A learner should confirm each finding manually and understand the underlying mechanism. Burp does not replace knowledge of OWASP risks.

## Recommended starting point

Read the getting started material and set up a lab browser profile. Browse one page and inspect the HTTP history. Then use Repeater to change one value. Record the observation and connect it to an OWASP category. Only after that should you explore scanning.

For an alternative open-source tool, read `[[OWASP-ZAP-Documentation]]`. For the risk vocabulary, read `[[OWASP-Documentation]]`.

## Related vault notes

- [[OWASP-ZAP-Documentation]] — an open-source alternative proxy and scanner.
- [[OWASP-Documentation]] — risk categories and prevention guidance.
- [[Django-Documentation]] — a framework whose behaviour can be observed in a lab.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Which edition should I study first? Start with the community documentation and free labs. Check the official comparison page for current feature differences.

Why is no traffic appearing? Check proxy configuration and scope. The getting started and proxy pages cover the common causes.

Can I scan a site I do not own? No. Use PortSwigger labs or your own application. Authorization is required.

## Common mistakes

The first mistake is leaving the target scope broad. A wide scope captures unrelated traffic and makes analysis slow. The proxy documentation explains how to set a narrow scope. Set it before browsing the lab application.

The second mistake is running active scanning without permission. Active scanning sends crafted requests and can change application state. Use it only in a lab you control. Passive scanning is the safe first pass.

The third mistake is trusting an automated finding without review. A scanner produces leads. Repeater lets you confirm behaviour manually. The documentation explains both tools. A learner should state whether a finding was confirmed.

The fourth mistake is installing an extension without review. Extensions can read all intercepted traffic. Read the extension description and source before installing it in a lab profile.

## Practice plan

A learner can use a steady cycle. Configure a dedicated browser profile. Set a narrow scope. Browse one page. Review the HTTP history. Send one request to Repeater. Change one synthetic value. Record the response.

For web security study, use this order. Start with proxy and HTTP history. Move to Repeater. Then explore decoder and comparer. Add intruder with a small synthetic payload list. Finish with passive scanning and, if authorized, active scanning.

Pair each step with `[[OWASP-Documentation]]`. A changed parameter connects to access control. A response header connects to configuration. A token connects to session handling. This pairing turns a tool exercise into a security lesson.

Use a dedicated browser profile and remove the Burp certificate when the lab ends. Do not intercept personal traffic. Keep all data synthetic.

## Deep dive: four areas of the tool

### Proxy and scope

The proxy documentation covers the listener, interception, and HTTP history. Scope defines which hosts are in focus. A narrow scope reduces noise and prevents accidental capture of unrelated traffic. A learner should set it before browsing the lab application.

HTTP history is the record of requests and responses. Filters let a learner focus on a method, a status code, or a file type. Reading history is the first analytical step in most lab exercises.

### Repeater

Repeater sends one request repeatedly with changes. It is the best tool for understanding a parameter. A learner should change one value at a time and compare the response. This method isolates cause and effect.

The Repeater documentation explains how to send a request from history and how to view the result. Pair each observation with an OWASP category in `[[OWASP-Documentation]]`.

### Intruder

Intruder automates requests with payload lists. The documentation explains positions and attack types. A learner should use a small synthetic list. A large list slows the lab and produces noise that is hard to interpret.

Record the payload list and the positions. A result without those details cannot be reproduced.

### Scanner review

Passive scanning observes traffic. Active scanning sends tests. The documentation states the difference. A learner should review each finding in Repeater and decide whether it is confirmed. An automated label is a lead, not a conclusion.

If your edition does not include a feature, check the official comparison page. This note does not assume access to a paid edition.

## Verification record and scope

The official documentation address was reached on 2026-11-27. It is recorded in the references. Verification here means the address was reached. It does not mean every tool page was rechecked.

No product edition or version is asserted in this note. PortSwigger publishes several editions with different features. A learner should check the official comparison page before assuming a feature is available in their installation.

The documentation describes tool behaviour. It does not grant permission to test. Use a dedicated lab application or a provider lab. Keep a written scope and a dedicated browser profile.

The documentation also does not define web vulnerabilities. Those are described in `[[OWASP-Documentation]]` and in the RFC notes reachable through `[[RFC-Index]]`. Pairing the tool documentation with those sources is the recommended study method.

Automated findings require review. A learner should confirm each finding manually and state confidence in the report. This habit prevents overclaiming.

## Scope and limitations

The documentation describes the tool. It does not grant permission. Use a dedicated lab application and keep a written scope. Intercept only traffic you are authorized to see.

An intercepted request is evidence. A learner should read it carefully instead of changing several values at once. One change at a time makes cause and effect clear.

Automated findings need review. The scanner can produce false positives and can miss logic flaws. Confirm each finding manually and state confidence. `[[OWASP-Documentation]]` supplies the risk vocabulary.

The documentation changes with releases. Check the installed version before relying on an interface description. Feature availability depends on the edition. Use the official comparison page rather than an old guide.

Certificates and browser profiles matter. Install the Burp certificate only in a lab profile. Remove it when the exercise ends. Do not use the same profile for personal accounts.

## Final note on study order

Learn the proxy and HTTP history first. They teach you what a request looks like. Repeater comes next, because it lets you ask a question of one request at a time. Intruder and scanning come later, after you can interpret a response without help.

Keep the lab narrow. One application, one browser profile, one scope. A wide scope produces noise that hides the lesson. When the exercise ends, remove the certificate and close the profile.

Write a short note for each confirmed behaviour. Include the request, the changed value, the response, and the OWASP category. That note is more valuable than a screenshot because it records your reasoning.

## Closing note

The documentation is updated alongside the product. A learner should check the page date and the installed version before relying on a workflow. Old screenshots may show interfaces that no longer exist.

Keep the lab record with the project files. A finding without the request, the response, and the version is hard to review later.

## References

- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-27.
