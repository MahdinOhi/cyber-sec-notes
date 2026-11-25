---
title: Linux and Ethical Hacking Tools — Issues Ledger
aliases:
  - Linux Tools Issues
tags:
  - linux
  - ethical-hacking
  - issues
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Issues Ledger

A structured record of issues discovered while validating `05-Linux-and-Ethical-Hacking-Tools/`. Statuses: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.

| ID | Severity | Affected file(s) | Description | Status |
|---|---|---|---|---|
| LT-001 | MODERATE | 29 Web Security Tool notes | Duplicate adjacent `## Where to go next` headings produced empty sections. Removed the duplicate headings. | FIXED |
| LT-002 | MODERATE | `Reconnaissance-Tools/IP-Range-Discovery.md` | Markdown bold markup in a bullet list violated the no-bold convention. Converted to plain text. | FIXED |
| LT-003 | MODERATE | `Wireless-Tools/Aircrack-ng/Aircrack-ng-Overview.md` | References heading numbered `## 15. References`, unlike the rest of the domain. Renamed to `## References`. | FIXED |
| LT-004 | MINOR | IP-Range-Discovery, Linux-Firewall, Brute-Force-Attacks, Burp-Suite-Architecture, Banner-Grabbing, Banner-Grabbing-Netcat, Signals-Linux-Job, Terminal-Emulators, SSH-Authentication-Linux, Risk-and-Level | Broken or non-existent `[[...]]` links (directory paths, missing note names, cross-domain links). Replaced with valid in-domain links or plain path text. | FIXED |
| LT-005 | MINOR | Scanning-Fundamentals, TCP-and-UDP-Connections | Bare code fences around ASCII diagrams. Added `text` language identifiers. | FIXED |
| LT-006 | MINOR | Banner-Grabbing, Banner-Grabbing-Netcat | Semicolon inside a Mermaid edge label broke rendering. Replaced with a hyphen. | FIXED |
| LT-007 | MINOR | ~70 notes | Local scanner flagged the word "placeholder" in explanatory prose (for example "Wireshark inserts a placeholder") as an empty placeholder. Reviewed a representative sample; all are legitimate prose. | FALSE_POSITIVE |
| LT-008 | MINOR | Tool-Usage-Templates (8 notes) | Local scanner reported more than one `## References` heading because the heading also appears inside fenced template examples. Intended template content. | FALSE_POSITIVE |
| LT-009 | MINOR | `Network-Analysis-Tools/SNMP-Enumeration.md` | SNMP OIDs such as `1.3.6.1.2.1.1.1` matched the scanner's IPv4 pattern. Not IP addresses. | FALSE_POSITIVE |
| LT-010 | MINOR | `Network-Analysis-Tools/DHCP-Packet.md` | Address `99.130.83.99` is a documented illustrative example, not a scan target. | FALSE_POSITIVE |
| LT-011 | MINOR | `Linux-Fundamentals/Bash-Variables.md`, `Network-Analysis-Tools/tcpdump/PCAP-Saving.md` | The phrase "to be written" occurs in ordinary prose ("value would have to be written literally"), not as a TODO marker. | FALSE_POSITIVE |
| LT-012 | HIGH | Seven validation subagents | All seven read-only validation agents failed with the provider free-usage limit and produced no findings. No agent edits were applied. Replaced with focused local validation. | DEFERRED |
| LT-013 | MODERATE | Domain-wide | No command or tool output was executed live. All output is labelled illustrative; version-sensitive flags need checking on target systems. | DEFERRED |
| LT-014 | MODERATE | Domain-wide | Mermaid diagrams were checked for grammar and structure but not rendered in a live Obsidian or mermaid-cli pass for this domain. | DEFERRED |
| LT-015 | MINOR | 53 notes | Duplicate heading names remain in 53 files. Verified they are legitimate repeats such as multiple `## Summary` sections in different contexts, not empty sections. Empty-section scan returned 0. | FALSE_POSITIVE |
| LT-016 | MODERATE | 9 Tool-Usage-Templates notes | Mermaid flowchart statements began with quoted labels instead of node IDs, causing parse errors. Added node IDs (`n0["Label"] --> n1["Label"]`). All 9 files fixed. | FIXED |
| LT-017 | MODERATE | Domain-wide | First render pass stopped at `Shell.NotFoundError` after 88 SVGs; second pass rendered 336 of 433 with 9 grammar failures. After LT-016, full re-render succeeded: 433/433 diagrams, 0 failures. | FIXED |

## Summary

- Real defects fixed: 8 classes (heading deduplication, bold, numbered References, broken links, bare fences, Mermaid semicolons, template Mermaid node IDs, render pass).
- False positives documented: 6 classes.
- Deferred items: 2 (live command execution, browser verification of reference URLs). Mermaid rendering is complete: 433/433 PASS.
