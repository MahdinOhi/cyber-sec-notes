# Change Log

Reverse chronological record of meaningful actions performed by agents in this vault. Newest entries appear at the top.

---

## 2026-11-23 — Dedicated TLS and DTLS notes added

- **Action:** Wrote two dedicated security-protocol notes and integrated them into the Networking Fundamentals series. This followed updates to root `AGENTS.md` requiring super-detailed, longer but to-the-point, beginner-friendly explanations with intermediate-to-advanced technical deep dives.
- **Files created:**
  - `01-Networking-Fundamentals/Protocols/TLS.md` (~6900 words). Covers the problem TLS solves, the three security goals, version history from SSL 2.0 to TLS 1.3, architecture, record layer fields and key usage limits, TLS 1.2 and TLS 1.3 handshakes with sequence diagrams, HelloRetryRequest, PSK resumption and 0-RTT risks, X.509 chains and validation, key exchange and HKDF key schedule, cipher suites, extensions, alerts, a defensive catalogue of notable attacks, a hardening checklist with annotated nginx configuration, OpenSSL/curl/Wireshark inspection, common misconceptions, and references.
  - `01-Networking-Fundamentals/Protocols/DTLS.md` (~3900 words). Covers why TLS fails over datagrams, version history, real use cases, the QUIC distinction, record layer differences including epoch, explicit sequence numbers, unified header and record number encryption, cookie exchange in 1.2 and 1.3, handshake fragmentation and flights, retransmission and ACKs, anti-replay windows, AEAD limits, security considerations, Wireshark and command-line inspection, a troubleshooting table, a TLS versus DTLS comparison, and references.
- **Files updated:**
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — Module 03 expanded from 25 to 27 notes with the two new security protocols and a note explaining why they are included; module count table updated.
  - `01-Networking-Fundamentals/README.md` — security protocol section added to the Module 03 navigation list.
  - `01-Networking-Fundamentals/PROGRESS.md` — two new rows added; Module 03 count 25 to 27; series total 134 to 136, all completed.
  - Eight existing protocol notes (`TCP.md`, `TCP-vs-UDP.md`, `TCP-Three-Way-Handshake.md`, `TCP-Connection-Termination.md`, `TCP-Flow-Control.md`, `TCP-Retransmission.md`, `HTTPS.md`, `HTTP.md`) — `[[TLS]]` links restored now that the note exists; `[[DTLS]]` links added where relevant. `UDP.md` also links to both.
  - Root `MEMORY.md` — note counts, expansion rationale, and current caveats updated.
- **Research performed:** RFC 8446 (TLS 1.3), RFC 9147 (DTLS 1.3), RFC 9325 (BCP 195 secure-use recommendations), and RFC 6347 (DTLS 1.2) fetched directly from RFC Editor and used as primary sources. Version numbers, record fields, alert codes, key usage limits, cookie exchange mechanisms, and the DTLS 1.3 unified header bits were checked against those texts. TLS downgrade sentinel and CCM_8 restrictions were stated only where supported by the cited standards.
- **Validation results:** Full structural revalidation across the domain: 136/136 notes pass frontmatter, summary callout, references, no highlighting, minimal bold, balanced language-tagged code fences, word counts, and resolving Obsidian links. One stray `[[FTPS]]` link in the new TLS note was found and converted to plain text. Both new notes include multiple Mermaid diagrams with balanced blocks.
- **Known issues:** TLS and DTLS standards evolve; post-quantum hybrid key exchange and Encrypted Client Hello were described as developing areas rather than fixed recommendations. Mermaid diagrams and CLI examples were not executed or rendered in a live environment beyond syntax checking.

---

## 2026-11-23 — Networking Fundamentals series: all 134 notes written and validated

- **Action:** Completed the full Networking Fundamentals learning series across all six modules.
- **Modules completed:**
  - Module 01: Network Basics — 20 notes.
  - Module 02: Network Models — 14 notes.
  - Module 03: Protocols — 25 notes (8 transport, 12 application, 5 network/supporting).
  - Module 04: Addressing and Routing — 27 notes.
  - Module 05: Network Services — 13 notes.
  - Module 06: Practical Labs — 35 notes (14 Wireshark, 11 Packet Tracer, 10 Network Exercises).
- **Files created:** 134 substantive Markdown notes in `01-Networking-Fundamentals/`, distributed across the six module directories and three lab subdirectories. No placeholder or empty notes.
- **Files updated:**
  - `01-Networking-Fundamentals/PROGRESS.md` — all 134 topics marked `COMPLETED` with research and validation complete; summary shows 134/134.
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — cross-domain table converted from broken wiki links to accurate domain identifiers; two dead reference URLs replaced.
  - `01-Networking-Fundamentals/README.md` — dead ISO reference URL replaced with the verified ITU-T X.200 link.
  - Several notes across modules — unresolved `[[TLS]]`, cross-domain-directory, and malformed `[[RFC 2132]]` links converted to plain text or accurate references; a redundant TLS parenthetical in `TCP.md` cleaned up.
  - `MEMORY.md` (root) — progress status and known issues updated.
- **Research performed:** Primary-source citations used throughout, including RFC Editor documents (RFC 791, 793, 768, 826, 792, 1122, 1918, 2328, 4271, 4861, 5905, 9110, 9051 and others), ITU-T X.200, IANA registries, IEEE 802 standards, Cisco IOS documentation, Wireshark documentation, and man-pages. Writers verified version-sensitive RFCs and port assignments directly; several incorrect citations were caught and replaced before completion (wrong ISO standard page, a 404 Cisco OSI article, a wrong NTP RFC citation, and numeric-ID IEEE links pointing to unrelated standards).
- **Validation results:**
  - Automated structural check on all 134 notes: 134/134 pass frontmatter fields, summary callout, `## References` section, no `==highlighting==`, minimal bold, balanced language-tagged code fences, word-count threshold, and resolving Obsidian links.
  - All 35 lab files contain the eight required sections in order; all 10 exercise files contain Questions and a separate Solutions section.
  - Mermaid blocks checked for balanced `subgraph`/`end`; the routing module's 12 diagrams were additionally rendered successfully with mermaid-cli 12.2.0.
  - All `[[...]]` targets resolve to notes that exist or are intentionally planned in `LEARNING-PLAN.md`.
  - Subnetting, CIDR, VLSM, and host-count arithmetic was recomputed programmatically by the writers; several faulty worked examples were corrected before delivery.
- **Known issues:** Mermaid diagrams were not opened in a live Obsidian instance outside the routing module. Vendor CLI examples were not executed on live hardware or in Packet Tracer; output formatting can vary by version. No dedicated TLS note exists, so TLS is covered within HTTPS, SSH, and related notes rather than as a standalone topic.

---

## 2026-11-23 — Networking Fundamentals series: planning and setup

- **Action:** Initial inspection of the vault and creation of the learning-series plan and tracking records for `01-Networking-Fundamentals/`.
- **Inspection performed:**
  - Read root `AGENTS.md`, `MEMORY.md`, `LOG.md`, and `01-Networking-Fundamentals/README.md`.
  - Listed the complete vault tree. Confirmed all required directories already existed, including `Network-Basics/`, `Network-Models/`, `Protocols/`, `Addressing-and-Routing/`, `Network-Services/`, and `Practical-Labs/` with its `Wireshark/`, `Packet-Tracer/`, and `Network-Exercises/` subdirectories.
  - Confirmed every Markdown file in the vault was 0 bytes. No existing useful content was found, and no duplicate notes existed.
- **Files created:**
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — learning objectives, prerequisites, module sequence, Mermaid dependency maps, note creation checklist, lab sequence, cross-domain connections, and completion criteria.
  - `01-Networking-Fundamentals/PROGRESS.md` — status tracker for all 134 planned notes plus project records and a summary table.
  - `01-Networking-Fundamentals/README.md` — full navigation index for all six modules and project records.
  - `MEMORY.md` (root) — initialized with vault state, architecture decisions, documentation conventions, and known issues.
  - `LOG.md` (root) — initialized with this entry.
- **Research performed:** Technical topic inventory and dependency analysis for the six-module sequence. Verified the module structure against the task requirements before writing. Confirmed that ARP, ICMP, IGMP, and IPv6 Neighbor Discovery do not use TCP/UDP ports and adjusted the plan accordingly.
- **Validation results:** Plan reviewed for missing prerequisites (binary arithmetic added) and duplicate content (ARP primary note assigned to `Protocols/`, link planned from `Addressing-and-Routing/`). Dependency map checked against the module order.
- **Known issues:** Note authoring was delegated to parallel writers and was still in progress at the time of this entry. Individual notes have not yet been validated. This entry does not claim that any note has been completed.
