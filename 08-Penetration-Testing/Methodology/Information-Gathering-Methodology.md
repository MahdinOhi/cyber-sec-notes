---
title: Information Gathering Methodology
aliases:
  - Information Gathering
  - Recon Methodology
tags:
  - penetration-testing
  - methodology
  - lifecycle
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: intermediate
---

# Information Gathering Methodology

> [!info]+ Key idea
>
> Information gathering turns approved target identifiers into an intelligence map. The method moves from passive sources to active probes, correlates independent signals, and stops when new sources add no value. The result feeds attack surface identification.

> [!warning]+ Authorization boundary
>
> Passive collection still needs permission when it goes beyond casual public viewing. Active probing needs explicit written authorization. Collect only data relevant to the scope and avoid storing personal information.

---

## 1. Definition and purpose

Information gathering is the systematic collection of data about an authorized target. It is the first technical phase of the lifecycle, following authorization and scope. Its purpose is to reduce uncertainty: the tester starts with a name and ends with a map of assets, technologies, and relationships.

The phase is also called reconnaissance or footprinting. Module 03 (`Reconnaissance/`) covers the tools and sources in depth. This note explains the methodology: why the order matters, how sources are classified, and when the phase is complete.

> [!note]+ Relationship to other notes
>
> [[Attack-Surface-Identification]] turns the gathered information into a list of entry points. [[Threat-Modeling-for-Penetration-Testers]] uses the map to decide what matters. Detailed source techniques are in Module 03.

---

## 2. Passive and active collection

Information gathering has two modes.

Passive collection uses sources that do not directly touch the target. Examples include public DNS records, certificate transparency logs, search engine results, and public code repositories. The target usually cannot see this activity.

Active collection interacts with the target. Examples include resolving names against the target's DNS server, connecting to services, and probing responses. The target can log this activity.

The order matters. Passive first builds a picture without announcing the tester. Active second verifies and extends that picture. Starting active collection too early wastes time and creates noise.

```mermaid
flowchart TD
  A["Approved identifiers"] --> B["Passive sources"]
  B --> C["Candidate assets"]
  C --> D["Active verification within scope"]
  D --> E["Correlated intelligence"]
  E --> F["Attack surface input"]
```

The diagram shows a one-way flow from passive to active. A tester may loop back when active results contradict passive data.

---

## 3. Categories of information

A tester collects several categories:

- Identifiers: domains, subdomains, addresses, and AS numbers (autonomous system numbers, identifiers for network blocks).
- Infrastructure: name servers, mail servers, certificates, and hosting providers.
- Technology: web servers, frameworks, and services revealed by headers or banners.
- Identity: public employee names, email formats, and roles, collected only when relevant and lawful.
- Relationships: partners, subsidiaries, and third-party services that may be in or out of scope.
- History: old versions, leaked records, and archived pages that reveal past exposure.

Each category has a reliability level. A certificate is strong evidence that a name existed. A search engine snippet may be stale. The tester records confidence with each item.

---

## 4. Inputs, outputs, and decision points

Inputs: approved identifiers, written rules, and a collection plan.
Outputs: a structured intelligence map with confidence levels and sources.
Decision points:

- Which sources are relevant to the goal?
- Does a discovered asset fall inside scope?
- When is enough information gathered?
- Is a source lawful and respectful of privacy?

Dependencies: a clear scope, reliable tools, and a secure place to store data. Completion: the map is sufficient to enumerate services and the tester can explain where each item came from.

---

## 5. Depth level 1: fundamentals in practice

A beginner can gather information about a lab domain safely.

Scenario: the lab domain is `lab.example.test` and the tester owns it.

Step 1, resolve public-style records in the lab:

```bash
# Purpose: inspect DNS records for the authorized lab domain.
dig lab.example.test ANY
```

Expected output: a set of DNS records such as A, MX, and NS. Interpretation: A records map names to addresses; MX records identify mail servers; NS records identify name servers. Common errors: the domain does not exist. Limitation: many servers restrict ANY queries. Defensive relevance: DNS data is public by design.

Step 2, inspect a certificate in the lab:

```bash
# Purpose: read certificate names for the authorized lab service.
openssl s_client -connect lab.example.test:443 </dev/null 2>/dev/null | openssl x509 -noout -text
```

Expected output: certificate details including subject alternative names. Interpretation: names in the certificate may reveal other hosts. Common errors: connection failure. Limitation: names may be stale.

Step 3, record each finding with its source and confidence. This is the intelligence map.

> [!important]+ Lab boundary
>
> Use a domain you own or a lab domain that resolves only locally. Do not collect data about real organizations as practice.

---

## 6. Depth level 2: core theory

Information gathering rests on several ideas.

Public exposure. Organizations publish information intentionally: websites, certificates, DNS records, and job postings. Attackers use the same sources. The tester replicates that view.

Correlation. A single source is weak. Multiple independent sources that agree produce strong evidence. A tester records agreement and disagreement.

Attackers' economy. An attacker prefers easy wins. Information gathering identifies the easiest paths: forgotten subdomains, exposed services, and weak configurations. The tester prioritizes these.

Privacy and minimization. Collect only what the engagement needs. Personal data requires care and may be regulated. The tester follows the rules of engagement and local law.

Signal-to-noise. Automated tools produce many leads. Most are irrelevant. The tester filters by scope and relevance.

---

## 7. Depth level 3: technical internals

Several internals matter.

DNS resolution. A query to a recursive resolver returns records such as A (address), AAAA (IPv6 address), CNAME (alias), MX (mail), TXT (text), and NS (name server). Each record reveals a different aspect of infrastructure. Zone transfers, if misconfigured, can reveal all records at once.

Certificate transparency. Certificate authorities log issued certificates publicly. Searching these logs reveals subdomains that may not be linked publicly. The mechanism is a public, append-only log.

WHOIS and registration. Registration records reveal registrars, dates, and sometimes organization details. Privacy services often hide personal data.

HTTP headers. Response headers reveal server names, frameworks, and sometimes internal hostnames. Headers can be altered, so they are hints, not proof.

Public code repositories. Configuration files in public repositories may contain hostnames, addresses, or accidentally committed secrets. A tester reports exposure without copying secret values into notes.

Search engines. Indexed pages reveal old directories, files, and endpoints. Results may be stale.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: build an intelligence map for a lab domain.

Step 1, create a structured record file:

```yaml
target: lab.example.test
sources:
  - type: dns
    record: A
    value: 192.168.140.10
    confidence: high
  - type: certificate
    field: subjectAltName
    value: www.lab.example.test
    confidence: high
  - type: http_header
    field: Server
    value: lab-web
    confidence: medium
notes: "All assets are part of the local lab."
```

Objective: create a reusable map. Structure: each item names its source, value, and confidence. Expected output: a YAML file that can be reviewed. Interpretation: high-confidence items become enumeration targets. Limitation: the example values are illustrative. Defensive relevance: organizations can monitor which of their assets are discoverable.

Step 2, verify one item actively with a connection in the lab.

```bash
# Purpose: confirm the lab web host responds on port 443.
curl -s -I https://192.168.140.10
```

Expected output: response headers. Interpretation: the host is live. Common errors: TLS certificate warnings in a lab. Defensive relevance: logs record the connection.

Step 3, note any conflicts between sources and resolve them before moving on.

---

## 9. Depth level 5: advanced practice

At an advanced level, information gathering is automated and continuous.

Attack surface management platforms collect data continuously and alert on changes. A tester uses them to spot new assets during an engagement.

Automation scripts combine DNS, certificate, and HTTP sources into one dataset. Deduplication is essential because sources overlap. A tester reviews the dataset manually.

Threat intelligence adds context. If a discovered technology is known to be exploited, it rises in priority. CISA KEV and EPSS provide this signal; they are covered in the Vulnerability Analysis domain.

Privacy law matters. Information that includes personal data may be regulated. The tester limits collection and follows data handling rules in the rules of engagement.

Reporting states which sources were used and when. A reader needs to know whether the map reflects current data or a snapshot. See [[Evidence-Collection]].

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Starting active probing before passive collection.
- Following a discovered asset outside scope.
- Treating stale search results as current.
- Collecting personal data without a need.
- Failing to record the source of each item.
- Never deciding that gathering is complete.

Decision points:

- Which sources are relevant?
- Is a discovered asset in scope?
- How much confidence is enough to enumerate?
- When should gathering stop?

Completion criteria for this note:

1. Explain passive versus active collection.
2. Name five information categories.
3. Build a small intelligence map in a lab.
4. State how to decide when gathering is complete.

---

## 11. Connection to Module 01

This note is phase 3 of [[Penetration-Testing-Lifecycle]]. It feeds [[Attack-Surface-Identification]] and [[Threat-Modeling-for-Penetration-Testers]]. Detailed sources and tools are in Module 03 (`Reconnaissance/`). It relates to [[Black-Box-Testing]] and [[Phase-Completion-Criteria]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [RFC 1034, Domain Names Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. Accessed 2026-11-26.
- [RFC 9162, Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — IETF, 2021. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
