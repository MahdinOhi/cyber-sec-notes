---
title: Project Memory
tags:
  - memory
  - project
updated: 2026-11-23
---

# Project Memory

Persistent, decision-oriented knowledge for the cybersecurity learning vault. Detailed technical content belongs in the domain notes; chronological activity belongs in [[LOG]].

---

## Current State

- The vault was initialized with an empty directory skeleton. All Markdown files were 0 bytes at the start of the networking series work on 2026-11-23.
- Domain directories `00-Dashboard` through `15-References-and-Resources`, `17-Templates`, and `99-Archive` already exist. Do not create unnecessary new directories.
- Root `README.md` is still empty. Only `01-Networking-Fundamentals/README.md` has been written so far.

---

## Architecture Decisions

### Networking series structure

- The `01-Networking-Fundamentals/` domain is built as a six-module, beginner-to-advanced textbook series.
- Module directories: `Network-Basics/`, `Network-Models/`, `Protocols/`, `Addressing-and-Routing/`, `Network-Services/`, and `Practical-Labs/` (with `Wireshark/`, `Packet-Tracer/`, and `Network-Exercises/` subdirectories). All were pre-existing; none were created for this work.
- Planned note count: 136 (Module 01: 20, Module 02: 14, Module 03: 27, Module 04: 27, Module 05: 13, Wireshark: 14, Packet Tracer: 11, Exercises: 10). The two extra Module 03 notes are [[TLS]] and [[DTLS]], added after the original plan because many notes depend on them.
- The series roadmap is `01-Networking-Fundamentals/LEARNING-PLAN.md`. Live status is `01-Networking-Fundamentals/PROGRESS.md`. The navigation index is `01-Networking-Fundamentals/README.md`.
- Learning order is fixed: Network Basics → Network Models → Protocols + Addressing and Routing → Network Services → Practical Labs. The labs come last because they assume theory from all earlier modules.

### Documentation conventions adopted for this series

- Every note starts with YAML frontmatter (`title`, `aliases`, `tags`, `status`, `created`, `updated`).
- Every note opens with a `> [!info]+` / `>` summary callout. Other callout types use the same `> [!title]+` then `>` blank-line form.
- Never use `==highlighting==`. Minimize bold text.
- Every substantive note ends with a `## References` section containing real, direct primary-source links (RFC Editor, IETF, ISO, IANA, Cisco, Wireshark, man-pages).
- Every code block has a language identifier, and every command is explained.
- Obsidian internal links use `[[Note Name]]`. Only link to notes that exist or are intentionally planned in LEARNING-PLAN.md.
- Every lab has eight required sections: Objective, Prerequisites, Lab Environment, Step-by-Step Procedure, Commands and Filters, Expected Observations, Explanation of Results, Learning Outcomes.
- Every exercise set lists Questions first and a separate Solutions section last.

---

## Important Technical Decisions

- ARP has one primary deep note at `Protocols/ARP.md` (header fields, RFC 826, attacks). `Addressing-and-Routing/ARP-and-MAC-Resolution.md` covers only the addressing workflow and links to it. This avoids duplication.
- Module 05 (Network Services) explains deployment, configuration, and misconfigurations, and links to `Protocols/` for deep protocol mechanics. Do not duplicate full protocol explanations there.
- Network supporting protocols (ARP, ICMP, IGMP, IPv6 Neighbor Discovery) are documented as NOT using TCP/UDP ports. IP protocol numbers are given instead. Do not add port numbers to those notes.
- IPv4 address classes are documented as historical and superseded by CIDR.
- SNMP differences (v1/v2c/v3), ICMPv4 vs ICMPv6, and TLS 1.2 vs TLS 1.3 must be called out where relevant.

---

## Progress Status

- 2026-11-23: LEARNING-PLAN.md, PROGRESS.md, and README.md for the networking domain completed. All 134 note files assigned to parallel writers. Root MEMORY.md and LOG.md initialized.
- 2026-11-23: All 134 original notes written and validated. Structural validation: 134/134 pass frontmatter, callout, references, code-fence, word-count, and internal-link checks. All lab files have their eight required sections; all exercise files have separate Questions and Solutions. Cross-domain-directory and malformed `[[RFC 2132]]` links were converted to plain text or accurate domain references. Two dead reference URLs (an unrelated ISO page and a 404 Cisco article) were replaced with the verified ITU-T X.200 page and Cisco's documentation index.
- 2026-11-23: Dedicated [[TLS]] (~6900 words) and [[DTLS]] (~3900 words) notes added to `Protocols/` after the root AGENTS.md was updated to require super-detailed, longer, to-the-point explanations with intermediate-to-advanced deep dives. Standards verified directly from RFC 8446, 9147, 9325, and 6347. `[[TLS]]` links restored in eight existing notes; `[[DTLS]]` links added where datagram security is discussed. LEARNING-PLAN.md, README.md, and PROGRESS.md updated to 136 notes. Full revalidation: 136/136 clean.

---

## Known Issues

- Mermaid diagrams were checked by inspection and, for the routing module, rendered with mermaid-cli. They were not opened in a live Obsidian instance.
- Vendor CLI examples (Cisco IOS, nginx, Squid, OpenSSL, gnutls-cli, Windows) are illustrative and were not executed on live hardware or in Packet Tracer. "Show" output formatting can vary by version.
- TLS and DTLS notes cite current standards as of November 2026. Post-quantum hybrid key exchange and Encrypted Client Hello were deliberately described as evolving areas rather than fixed recommendations. Recheck the IANA TLS registry and IETF TLS working group before updating those sections.
