---
title: Attack Surface Identification
aliases:
  - Attack Surface Mapping
  - Attack Surface Analysis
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

# Attack Surface Identification

> [!info]+ Key idea
>
> The attack surface is the total set of points where an attacker can enter, interact with, or extract data from a system. Identification turns gathered intelligence into a prioritized list of entry points. A larger surface means more places to defend.

> [!warning]+ Authorization boundary
>
> Map only assets inside the written scope. A discovered asset outside scope must be recorded as a question for the client, not probed. Keep every map in an authorized lab or engagement.

---

## 1. Definition and purpose

An attack surface is the sum of all reachable entry points and data flows of a system. In a web application, it includes URLs, parameters, headers, files, and APIs. In a network, it includes hosts, ports, protocols, and trust relationships. In an organization, it includes people, processes, and physical locations.

Attack surface identification is the phase that converts raw information into a structured map. Its purpose is focus. A tester cannot test everything, so the map decides where effort goes.

> [!note+] Related term
>
> Attack surface management is the continuous practice of discovering and monitoring exposure. It is an enterprise extension of the same idea. See [[Threat-Modeling-for-Penetration-Testers]] for how the map connects to threats.

---

## 2. Why this phase exists

Testing without an attack surface map is random. A tester might focus on a service that no attacker can reach and miss an exposed administrative interface. The map prevents this.

The phase also reveals forgotten assets. Old subdomains, unused ports, and development environments are common entry points because they lack the attention production systems get. Mapping finds them.

A third reason is measurement. The size of the surface can be compared over time. If a deployment adds twenty new endpoints, testing effort should increase. If a hardening project closes ports, the surface shrinks.

---

## 3. Dimensions of the attack surface

A tester maps several dimensions.

Network surface: live hosts, open ports, and reachable protocols.
Application surface: pages, endpoints, parameters, and HTTP methods.
Identity surface: accounts, roles, tokens, and trust relationships.
Data surface: databases, file shares, storage buckets, and data flows.
Physical surface: entry points and locations, covered in [[Physical-Security-Assessment]].
Supply chain surface: third-party services, libraries, and providers.

Each dimension contains entry points. An entry point is any place where untrusted input reaches the system. Examples include a form field, an API parameter, an uploaded file, a network port, and a badge reader.

```mermaid
flowchart TD
  A["Gathered intelligence"] --> B["Network surface"]
  A --> C["Application surface"]
  A --> D["Identity surface"]
  A --> E["Data surface"]
  A --> F["Physical and supply chain surface"]
  B --> G["Consolidated attack surface map"]
  C --> G
  D --> G
  E --> G
  F --> G
  G --> H["Prioritized test targets"]
```

The diagram shows six dimensions feeding one map, which produces prioritized targets. Prioritization depends on reachability, asset value, and known threats.

---

## 4. Inputs, outputs, and decision points

Inputs: the intelligence map from [[Information-Gathering-Methodology]], the scope document, and initial enumeration results.
Outputs: a consolidated attack surface map and a prioritized target list.
Decision points:

- Which entry points are reachable from the test position?
- Which assets are most valuable to the business?
- Which entry points accept untrusted input?
- Which discovered assets are out of scope?
- Is the surface stable, or does it change during the test?

Dependencies: accurate scope, reliable enumeration, and an understanding of the test position. Completion: every entry point is mapped and assigned a priority and an owner.

---

## 5. Depth level 1: fundamentals in practice

A beginner can map a lab web application on paper.

Scenario: a local application with a login form, a search field, and an admin page.

Entry points:

- Login form with username and password fields.
- Search field that sends a query parameter.
- Admin page reached by a direct URL.
- File upload control in the profile section.
- API endpoint used by the browser to load data.

For each entry point, record: the input, the trust assumption, and the test idea. For example, the search field accepts text and assumes the server handles it safely. The test idea is to send a harmless special character and observe the response.

A simple structured record:

```yaml
entry_points:
  - name: search
    input: query parameter q
    trust: server validates input
    priority: high
  - name: admin_page
    input: direct URL
    trust: server checks role
    priority: high
```

Objective: make the map reusable. Expected output: a YAML list. Interpretation: high-priority points are tested first. Limitation: the example is illustrative. Defensive relevance: knowing the surface helps defenders monitor the right places.

---

## 6. Depth level 2: core theory

Several ideas support this phase.

Reachability. An entry point matters only if the tester can reach it from the test position. An internal API is outside an external black-box surface.

Asset value. Not all entry points are equal. One that leads to sensitive data matters more than one that returns public content. The tester needs business context to judge value.

Untrusted input. The core of attack surface analysis is finding where untrusted input crosses into trusted processing. Each crossing is a candidate for validation testing.

Minimization. A smaller surface is easier to defend. Remediation often reduces the surface: close ports, remove endpoints, simplify APIs. The map supports this recommendation.

Change. Surfaces change with deployments. A test captures a snapshot. The report should state when the snapshot was taken.

---

## 7. Depth level 3: technical internals

Several internals matter.

Ports and services. Each open port maps to a service with its own input formats. Port 80 and 443 accept HTTP requests. Port 22 accepts SSH sessions. Port 445 accepts file sharing requests. The protocol defines what untrusted input looks like.

HTTP methods and parameters. GET, POST, PUT, PATCH, and DELETE may be accepted. Each method can have different authorization requirements. Parameters may appear in the query string, the body, headers, or cookies.

Authentication surfaces. Login endpoints, password reset flows, token refresh endpoints, and session cookies all accept input. Each is a separate entry point.

API schemas. An OpenAPI document lists endpoints and parameters. It is a direct map of the application surface. A tester verifies that documented endpoints match reality.

DNS and certificates. Names revealed by DNS or certificates become candidate hosts. Each host adds potential ports and services.

Cloud policies. An identity policy that allows an action is part of the identity surface. A wildcard broadens it.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: map the surface of a lab web server.

Step 1, enumerate ports:

```bash
# Purpose: list open ports that form the network surface.
nmap -sV --open 192.168.150.10
```

Expected output: a port table. Interpretation: each port is a network entry point. Limitation: the fast scan may miss uncommon ports.

Step 2, discover web paths from a local wordlist in the lab:

```bash
# Purpose: discover common web paths on the authorized lab server.
# Use a small local wordlist and gentle settings in the lab.
gobuster dir -u http://192.168.150.10 -w ./lab-wordlist.txt -t 5
```

Expected output: discovered paths with status codes. Interpretation: a 200 response means the path exists; a 403 means access is denied; a 404 means not found. Common errors: too many threads cause instability. Limitation: wordlists miss unique names. Defensive relevance: web logs record the requests. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Step 3, add discovered paths to the map with priority based on function.

Step 4, verify that each asset is in scope before any further test.

> [!important]+ Illustrative output
>
> The tool output shapes are illustrative. Use your own lab and record real findings. Respect rate limits.

---

## 9. Depth level 5: advanced practice

At an advanced level, attack surface mapping is continuous and automated.

Attack surface management tools ingest DNS, certificates, cloud inventories, and code repositories. They produce a live map of assets and changes. A tester uses them during large engagements.

Prioritization uses threat intelligence. An entry point running a technology in CISA KEV or with a high EPSS score gets higher priority. See the Vulnerability Analysis domain for these sources.

Shadow IT is a major source of surface growth. Departments deploy systems without central approval. Mapping finds them, which may reveal governance gaps as findings.

Reporting presents the surface map as an appendix. It shows what was considered and why priorities were chosen. This transparency helps the client trust the test.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing an out-of-scope asset discovered during mapping.
- Ignoring internal surfaces in an internal test.
- Mapping only the main website and missing APIs.
- Treating every discovered path as high priority.
- Failing to update the map when the environment changes.

Decision points:

- Is an entry point reachable from the test position?
- Does it accept untrusted input?
- What is its business value?
- Is it inside the scope?

Completion criteria for this note:

1. Define attack surface in your own words.
2. Name six surface dimensions.
3. Build a simple map for a lab application.
4. Explain how priority is assigned.

---

## 11. Connection to Module 01

This note follows [[Information-Gathering-Methodology]] in [[Penetration-Testing-Lifecycle]]. It feeds [[Threat-Modeling-for-Penetration-Testers]], [[Vulnerability-Discovery]], and [[Exploitation-Phase]]. Detailed discovery tools are in Module 03, and detailed enumeration is in Module 04.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-26.
