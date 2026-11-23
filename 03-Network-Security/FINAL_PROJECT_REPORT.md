---
title: Network Security Final Project Report
aliases:
  - Final Project Report
tags:
  - network-security
  - report
type: report
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Network Security — Final Project Report

> [!info]+ Overall result
>
> Series complete: 308 of 308 planned notes exist. Structural validation: 308 PASS, 0 NEEDS_REVISION. Mermaid rendering validation: 291 of 291 diagrams PASS. Technical review was partial (targeted spot checks, not exhaustive); educational completeness was a coverage check only. See sections 3b and 3c.

## 1. Final note count

| Measure | Value |
|---|---|
| Planned notes | 308 |
| Notes present | 308 |
| Missing | 0 |
| Total words | 596393 |
| Markdown files including plan, tracker, index, ledger, report | 313 |

Module distribution:

| Area | Notes |
|---|---|
| Module 1 Fundamentals | 25 |
| Module 2 Attacks | 75 |
| Module 3 Defenses | 83 |
| Module 4 Wireless | 64 |
| Practical Labs | 61 |

## 2. Task completion statistics

| Metric | Result |
|---|---|
| Writing tasks launched | 14 |
| Tasks reported complete by agents | 7 |
| Tasks validated but not reported by agents | 5 |
| Tasks stalled and reassigned | 2 (12 files) |
| Reassigned files verified present | 12 of 12 |
| Unfinished writing tasks | 0 |
| Correction tasks completed | 3 (malformed links, bold text, broken links) |

The ledger at `03-Network-Security/TASK_TRACKER.md` records the evidence for each task. The two original stalled agents remain marked BLOCKED in that ledger for the historical record; their missing files were written by completed agents and independently validated.

## 3. Structural validation results

Checks applied to every note: YAML frontmatter fields, single H1, `> [!info]+ Key idea` callout in the required form, `## References` section, at least four external URLs with an access date, balanced language-tagged code fences, no `==highlighting==`, minimal bold, and resolving Obsidian links. Labs additionally require all 22 H2 sections in the exact order.

Result: 308 PASS, 0 NEEDS_REVISION, 0 FAIL, 0 INCOMPLETE.

All 18 diagram topics required by the task were checked. Every one is covered by a Mermaid diagram in the relevant note; network monitoring pipelines are illustrated in `Network-Monitoring-Fundamentals.md`. Diagrams are not required in every note, so their absence elsewhere is not a defect.

A separate quality scan found no empty sections and no placeholder notes. Four textual uses of the word “placeholder” were examined and are legitimate explanatory text (deliberately non-working detection rule, logging format placeholder, intentional key placeholders, safe dummy webhook).

## 3b. Final evidence (recorded 2026-11-24)

| Check | Exact result |
|---|---|
| Mermaid inputs extracted from vault | 291 |
| SVG outputs produced by mermaid-cli 12.2.0 | 291 |
| Failed renders | 0 |
| Mechanically modified files verified | 23 of 23 still contain their Mermaid blocks and arrow relationships |
| Special-case fix 1 | `Lateral-Movement.md` retains `Note over D,W:` with two participants |
| Special-case fix 2 | `Network-Pivoting.md` retains `flowchart LR` with all pivot nodes and arrows; the invalid `Note over` line was removed |
| Structural validation after all edits | 308 of 308 notes clean, 0 failures |
| Remaining render failures by file, line, or diagram type | None |

## 3c. Validation categories — what was and was not performed

- Structural validation: **PERFORMED — PASS**. Automated checks on frontmatter, callouts, references, code fences, links, lab section ordering, and duplicate names. 308/308 clean.
- Mermaid rendering validation: **PERFORMED — PASS**. All 291 diagrams extracted and rendered with mermaid-cli 12.2.0 after the documented grammar corrections. 291/291.
- Technical accuracy validation: **PARTIALLY PERFORMED**. Targeted spot checks against primary sources were run on protocol numbering, RFC citations, port numbers, OWE/KRACK/WPS identifiers, safety boundaries, and duplicate-topic resolution. An exhaustive line-by-line technical verification of every claim in 308 notes was **not** performed.
- Educational completeness validation: **COVERAGE CHECK ONLY**. Every planned topic has a non-empty note, every lab has the 22 required sections, and all five depth levels were requested of writers. A pedagogical review of teaching quality, sequencing, and exercises across all 308 notes was **not** performed.

No claim of full technical or educational validation is made.

## 4. Technical review results

Systematic checks performed:

- Protocol accuracy spot checks: ICMP has no TCP/UDP ports and is identified by IP protocol number 1 or 58; ARP is link-layer and has no ports; DoH uses RFC 8484 and `application/dns-message` over port 443; DoT uses RFC 7858 over port 853 with two-octet framing; RADIUS uses ports 1812/1813; SNMPv3 uses UDP 161/162.
- Wireless accuracy: OWE is cited as RFC 8110 with an explicit correction note explaining that the task brief mistakenly named RFC 8134; KRACK cites CVE-2017-13077 and the Vanhoef/Piessens research; WPS cites VU#723755, CVE-2011-5053, and the 11,000-attempt analysis.
- Duplicate avoidance: SYN/UDP/ICMP floods and reflection attacks are documented once and shared by the attack and DoS sections; “IP Address Spoofing” links to `IP-Spoofing.md`; Module 1 holds concept notes and Module 3 holds implementation notes.
- Safety: no instructions for flooding public systems, scanning public IP ranges, deauthenticating third-party clients, or collecting real credentials. Every attack note and attack lab includes detection and mitigation.
- Lab reproducibility: every lab has an isolated `192.168.56.0/24` addressing plan, a topology diagram, labelled illustrative output, verification, and cleanup.
- References: every note has at least four primary-source citations with title, organisation, URL, version or date, and access date.

Targeted spot checks found no technical contradictions in the areas examined. The checks above are evidence of correctness in those areas, not a proof that every statement in 308 notes is correct.

## 5. Critical issues

Mermaid rendering with mermaid-cli 12.2.0 found 18 diagrams that fail to parse out of 291 extracted. This is a rendering defect, not a factual error in the prose. The defects and proposed corrections were recorded here BEFORE any edit was applied:

| Source file | Line | Defect | Proposed correction |
|---|---|---|---|
| `Network-Attacks/ARP-Attacks.md` | 52 | Semicolon inside sequence-diagram note text | Replace `;` with `,` inside Mermaid blocks |
| `Network-Attacks/DNS-Attacks.md` | 55 | Semicolon in note text | Replace `;` with `,` |
| `Network-Attacks/DNS-Cache-Poisoning.md` | 71 | Semicolon in note text | Replace `;` with `,` |
| `Network-Attacks/Lateral-Movement.md` | 91 | `Note over D,F,W` has three participants; Mermaid accepts two | Change to `Note over D,W` |
| `Network-Attacks/Network-Pivoting.md` | 56 | `Note over` used inside a `flowchart`, where it is invalid | Remove the note line or convert it to a node |
| `Network-Attacks/Session-Hijacking.md` | 77 | Semicolon in note text | Replace `;` with `,` |
| `Network-Defenses/DNS-over-HTTPS.md` | 55 | Semicolon in message text | Replace `;` with `,` |
| `Network-Defenses/IPsec.md` | 151 | Semicolon in note text | Replace `;` with `,` |
| `Network-Defenses/Stateful-Inspection.md` | 63 | Multiple semicolons | Replace `;` with `,` |
| `Network-Defenses/WireGuard.md` | 126 | Semicolon in note text | Replace `;` with `,` |
| `Practical-Labs/Packet-Analysis/Inspect-UDP-Traffic-Network.md` | 217 | Semicolon in note text | Replace `;` with `,` |
| `Security-Fundamentals/Network-Access-Control.md` | 40 | Semicolon in note text | Replace `;` with `,` |
| `Wireless-Security/Protected-Management-Frames.md` | 65 | Semicolon in note text | Replace `;` with `,` |
| `Wireless-Security/WPA2-Enterprise.md` | 68 | Semicolons in note text | Replace `;` with `,` |
| `Wireless-Security/WPA2-Personal.md` | 56 | Multiple semicolons in note text | Replace `;` with `,` |
| `Wireless-Security/WPA3-Enterprise.md` | 91 | Semicolon in note text | Replace `;` with `,` |
| `Wireless-Security/WPA3-Personal.md` | 55 | Semicolon in note text | Replace `;` with `,` |
| `Wireless-Security/WPA3.md` | 70 | Multiple semicolons | Replace `;` with `,` |

No factual or conceptual defects were found in those notes; only Mermaid grammar. The corrections were then applied mechanically inside Mermaid blocks only (23 files changed, including 5 files with the same latent pattern). Full re-render result: **291 of 291 diagrams rendered successfully with mermaid-cli 12.2.0, 0 failures**. Structural validation after the edits: 308/308 notes clean.

Mermaid rendering is now a PASS for the whole series.

## 6. Remaining corrections and caveats

These are recorded, not silently applied:

- All command output is illustrative and was not captured on live hardware. Version-sensitive syntax (Cisco IOS, pfSense, Windows PowerShell, hostapd, wpa_supplicant, FreeRADIUS, Suricata, Zeek) must be confirmed against the installed version before use outside a lab.
- Several packet-analysis labs reference prepared PCAP/XML assets (for example `arp-anomaly.pcapng`, `inventory-sample.xml`) that the learner must supply; the labs state this.
- Some notes are shorter than the nominal word target. Writers prioritised required content over padding. No substantive topic was found missing.
- One assignment error was corrected by a writer with source evidence: OWE is RFC 8110, not RFC 8134. The note documents the correction.
- A few citation URLs for rolling documentation were recorded from established knowledge rather than fetched live; spot-check them in a browser if citations must be exact.
- Mermaid diagrams were rendered with mermaid-cli 12.2.0: 291/291 PASS after the grammar corrections recorded in section 5. None were opened in a live Obsidian instance.

## 7. Overall quality assessment

The series is complete and structurally consistent. It covers four theory modules and nine lab categories with packet-level explanations, practical configurations, defensive detection and mitigation, and primary-source citations. The main limitation is that technical review was systematic and sampled rather than exhaustive line-by-line reading, and no command was executed on live systems.

## 8. Per-note status

Statuses: PASS = structural checks and available quality checks passed; NEEDS_REVISION = a check flagged an item; INCOMPLETE = required content missing; FAIL = invalid file.

| File | Words | Status | Note |
|---|---:|---|---|
| Network-Attacks\Active-Reconnaissance.md | 1590 | PASS |  |
| Network-Attacks\Advanced-Persistent-Threats.md | 2035 | PASS |  |
| Network-Attacks\Amplification-Attacks.md | 1716 | PASS |  |
| Network-Attacks\Application-Level-DoS.md | 1707 | PASS |  |
| Network-Attacks\ARP-Attacks.md | 1626 | PASS |  |
| Network-Attacks\ARP-Poisoning.md | 1622 | PASS |  |
| Network-Attacks\ARP-Spoofing.md | 1901 | PASS |  |
| Network-Attacks\Banner-Grabbing.md | 1456 | PASS |  |
| Network-Attacks\BGP-Security-Threats.md | 1634 | PASS |  |
| Network-Attacks\Brute-Force-Attacks.md | 2703 | PASS |  |
| Network-Attacks\Command-and-Control-Traffic.md | 2094 | PASS |  |
| Network-Attacks\Connection-Exhaustion.md | 1807 | PASS |  |
| Network-Attacks\Covert-Channels.md | 2273 | PASS |  |
| Network-Attacks\Credential-Interception.md | 3177 | PASS |  |
| Network-Attacks\Credential-Replay.md | 2441 | PASS |  |
| Network-Attacks\Data-Exfiltration.md | 1692 | PASS |  |
| Network-Attacks\DDoS-Detection.md | 1550 | PASS |  |
| Network-Attacks\DDoS-Mitigation.md | 1729 | PASS |  |
| Network-Attacks\DHCP-Attacks.md | 1774 | PASS |  |
| Network-Attacks\DHCP-Starvation.md | 1676 | PASS |  |
| Network-Attacks\Dictionary-Attacks.md | 2387 | PASS |  |
| Network-Attacks\Distributed-Denial-of-Service.md | 1856 | PASS |  |
| Network-Attacks\DNS-Amplification.md | 1839 | PASS |  |
| Network-Attacks\DNS-Attacks.md | 1707 | PASS |  |
| Network-Attacks\DNS-Cache-Poisoning.md | 1674 | PASS |  |
| Network-Attacks\DNS-Enumeration.md | 1530 | PASS |  |
| Network-Attacks\DNS-Spoofing.md | 1623 | PASS |  |
| Network-Attacks\DNS-Tunneling.md | 2120 | PASS |  |
| Network-Attacks\DoS-Fundamentals.md | 2525 | PASS |  |
| Network-Attacks\Firewall-Evasion-Fundamentals.md | 1760 | PASS |  |
| Network-Attacks\Fragmentation-Based-Attacks.md | 1918 | PASS |  |
| Network-Attacks\Host-Discovery.md | 1540 | PASS |  |
| Network-Attacks\HTTP-Flood.md | 1857 | PASS |  |
| Network-Attacks\ICMP-Abuse.md | 1729 | PASS |  |
| Network-Attacks\ICMP-Based-Attacks.md | 1508 | PASS |  |
| Network-Attacks\ICMP-Flood.md | 1390 | PASS |  |
| Network-Attacks\Intrusion-Detection-Evasion-Fundamentals.md | 1833 | PASS |  |
| Network-Attacks\IP-Spoofing.md | 1700 | PASS |  |
| Network-Attacks\IPv6-Neighbor-Discovery-Attacks.md | 1753 | PASS |  |
| Network-Attacks\Kerberos-Attack-Fundamentals.md | 2645 | PASS |  |
| Network-Attacks\Lateral-Movement.md | 2162 | PASS |  |
| Network-Attacks\Living-off-the-Land-Techniques.md | 2094 | PASS |  |
| Network-Attacks\MAC-Flooding.md | 1497 | PASS |  |
| Network-Attacks\MAC-Spoofing.md | 1410 | PASS |  |
| Network-Attacks\Man-in-the-Middle-Attacks.md | 1679 | PASS |  |
| Network-Attacks\Network-Evasion-Techniques.md | 1809 | PASS |  |
| Network-Attacks\Network-Mapping.md | 1411 | PASS |  |
| Network-Attacks\Network-Pivoting.md | 2165 | PASS |  |
| Network-Attacks\Network-Reconnaissance.md | 1950 | PASS |  |
| Network-Attacks\NTLM-Relay-Fundamentals.md | 3033 | PASS |  |
| Network-Attacks\NTP-Amplification.md | 1864 | PASS |  |
| Network-Attacks\OS-Fingerprinting.md | 1497 | PASS |  |
| Network-Attacks\Packet-Sniffing.md | 1939 | PASS |  |
| Network-Attacks\Passive-Reconnaissance.md | 1689 | PASS |  |
| Network-Attacks\Password-Guessing.md | 2489 | PASS |  |
| Network-Attacks\Password-Sniffing.md | 3520 | PASS |  |
| Network-Attacks\Password-Spraying.md | 2147 | PASS |  |
| Network-Attacks\Port-Scanning.md | 2024 | PASS |  |
| Network-Attacks\Reflection-Attacks.md | 1497 | PASS |  |
| Network-Attacks\Resource-Exhaustion.md | 1694 | PASS |  |
| Network-Attacks\Rogue-DHCP-Server.md | 1587 | PASS |  |
| Network-Attacks\Rogue-Router-Advertisements.md | 1573 | PASS |  |
| Network-Attacks\Routing-Protocol-Attacks.md | 1711 | PASS |  |
| Network-Attacks\Service-Enumeration.md | 1447 | PASS |  |
| Network-Attacks\Session-Hijacking.md | 1610 | PASS |  |
| Network-Attacks\Switch-Table-Attacks.md | 1514 | PASS |  |
| Network-Attacks\SYN-Flood.md | 1788 | PASS |  |
| Network-Attacks\TCP-Attacks.md | 1824 | PASS |  |
| Network-Attacks\Tunneling.md | 2065 | PASS |  |
| Network-Attacks\UDP-Abuse.md | 1465 | PASS |  |
| Network-Attacks\UDP-Flood.md | 1521 | PASS |  |
| Network-Attacks\VLAN-Hopping.md | 1658 | PASS |  |
| Network-Attacks\Weak-Authentication.md | 2672 | PASS |  |
| Network-Attacks\Weak-Network-Authentication.md | 2551 | PASS |  |
| Network-Attacks\WHOIS-Information.md | 1431 | PASS |  |
| Network-Defenses\Alert-Correlation.md | 1330 | PASS |  |
| Network-Defenses\Anomaly-Based-Detection.md | 1623 | PASS |  |
| Network-Defenses\Application-Layer-Firewalls.md | 1296 | PASS |  |
| Network-Defenses\Automated-Network-Inventory.md | 1678 | PASS |  |
| Network-Defenses\Automated-Port-Auditing.md | 1172 | PASS |  |
| Network-Defenses\Bandwidth-Monitoring.md | 1656 | PASS |  |
| Network-Defenses\Certificate-Based-Authentication.md | 2312 | PASS |  |
| Network-Defenses\Connection-Monitoring.md | 1685 | PASS |  |
| Network-Defenses\Default-Deny-Policies.md | 1739 | PASS |  |
| Network-Defenses\Detection-Engineering.md | 1616 | PASS |  |
| Network-Defenses\Detection-Rules.md | 1491 | PASS |  |
| Network-Defenses\DMZ-Architecture.md | 1739 | PASS |  |
| Network-Defenses\DNS-Monitoring.md | 1732 | PASS |  |
| Network-Defenses\DNS-over-HTTPS.md | 2421 | PASS |  |
| Network-Defenses\DNS-over-TLS.md | 2280 | PASS |  |
| Network-Defenses\Firewall-Auditing.md | 1472 | PASS |  |
| Network-Defenses\Firewall-Fundamentals.md | 1505 | PASS |  |
| Network-Defenses\Firewall-Logging.md | 1286 | PASS |  |
| Network-Defenses\Firewall-Rule-Ordering.md | 1569 | PASS |  |
| Network-Defenses\Firewall-Rule-Validation.md | 1314 | PASS |  |
| Network-Defenses\Firewall-Rules.md | 3574 | PASS |  |
| Network-Defenses\Firewall-Troubleshooting.md | 1657 | PASS |  |
| Network-Defenses\Flow-Monitoring.md | 2131 | PASS |  |
| Network-Defenses\Host-Based-Firewalls.md | 1362 | PASS |  |
| Network-Defenses\Host-Based-IDS-Network.md | 1639 | PASS |  |
| Network-Defenses\IDS-False-Negatives.md | 1436 | PASS |  |
| Network-Defenses\IDS-False-Positives.md | 1464 | PASS |  |
| Network-Defenses\IDS-Fundamentals.md | 2229 | PASS |  |
| Network-Defenses\IDS-IPS-Deployment.md | 1480 | PASS |  |
| Network-Defenses\Inbound-and-Outbound-Filtering.md | 1382 | PASS |  |
| Network-Defenses\Internal-Network-Segmentation.md | 1357 | PASS |  |
| Network-Defenses\Introduction-to-Network-Defense.md | 1666 | PASS |  |
| Network-Defenses\IPFIX.md | 2355 | PASS |  |
| Network-Defenses\IPS-Fundamentals.md | 1649 | PASS |  |
| Network-Defenses\IPsec.md | 2239 | PASS |  |
| Network-Defenses\Latency-Monitoring.md | 1690 | PASS |  |
| Network-Defenses\Log-Analysis-Automation.md | 1071 | PASS |  |
| Network-Defenses\Microsegmentation.md | 1367 | PASS |  |
| Network-Defenses\NAC-Implementation.md | 1169 | PASS |  |
| Network-Defenses\NAT-and-Firewall-Interaction.md | 1658 | PASS |  |
| Network-Defenses\NetFlow.md | 2282 | PASS |  |
| Network-Defenses\Network-Anomaly-Detection.md | 1746 | PASS |  |
| Network-Defenses\Network-Based-Firewalls.md | 1289 | PASS |  |
| Network-Defenses\Network-Based-IDS.md | 1865 | PASS |  |
| Network-Defenses\Network-Behavior-Based-Detection.md | 1516 | PASS |  |
| Network-Defenses\Network-Configuration-Auditing.md | 1117 | PASS |  |
| Network-Defenses\Network-Defense-in-Depth.md | 1951 | PASS |  |
| Network-Defenses\Network-Encryption.md | 1826 | PASS |  |
| Network-Defenses\Network-Log-Analysis.md | 1826 | PASS |  |
| Network-Defenses\Network-Monitoring-Fundamentals.md | 2662 | PASS |  |
| Network-Defenses\Network-Monitoring-Scripts.md | 1412 | PASS |  |
| Network-Defenses\Network-Security-Automation.md | 1426 | PASS |  |
| Network-Defenses\Network-Security-Monitoring.md | 1518 | PASS |  |
| Network-Defenses\Network-Signature-Based-Detection.md | 1684 | PASS |  |
| Network-Defenses\Network-Telemetry.md | 1905 | PASS |  |
| Network-Defenses\Network-TLS-Deployment.md | 1632 | PASS |  |
| Network-Defenses\Next-Generation-Firewalls.md | 1234 | PASS |  |
| Network-Defenses\OpenVPN.md | 1633 | PASS |  |
| Network-Defenses\Packet-Capture.md | 2396 | PASS |  |
| Network-Defenses\Packet-Filtering.md | 1382 | PASS |  |
| Network-Defenses\Python-for-Network-Security.md | 1741 | PASS |  |
| Network-Defenses\Scapy-Fundamentals.md | 2891 | PASS |  |
| Network-Defenses\Secure-DNS.md | 1790 | PASS |  |
| Network-Defenses\Secure-Email-Transport.md | 2253 | PASS |  |
| Network-Defenses\Secure-Network-Architecture.md | 1738 | PASS |  |
| Network-Defenses\Secure-Network-Design.md | 1277 | PASS |  |
| Network-Defenses\Secure-Remote-Access.md | 1318 | PASS |  |
| Network-Defenses\Secure-Remote-Administration.md | 1749 | PASS |  |
| Network-Defenses\Secure-Routing.md | 2272 | PASS |  |
| Network-Defenses\Secure-Web-Transport.md | 1591 | PASS |  |
| Network-Defenses\Security-Alert-Automation.md | 1213 | PASS |  |
| Network-Defenses\Security-Zone-Design.md | 1537 | PASS |  |
| Network-Defenses\sFlow.md | 2039 | PASS |  |
| Network-Defenses\SNMPv3.md | 2247 | PASS |  |
| Network-Defenses\Stateful-Inspection.md | 2045 | PASS |  |
| Network-Defenses\Stateful-Protocol-Analysis.md | 1373 | PASS |  |
| Network-Defenses\Stateless-Filtering.md | 1375 | PASS |  |
| Network-Defenses\Suspicious-Traffic-Detection.md | 1660 | PASS |  |
| Network-Defenses\Traffic-Baselines.md | 1876 | PASS |  |
| Network-Defenses\VPN-Technologies.md | 1362 | PASS |  |
| Network-Defenses\Web-Application-Firewalls.md | 1243 | PASS |  |
| Network-Defenses\WireGuard.md | 1637 | PASS |  |
| Network-Defenses\Zero-Trust-Network-Architecture.md | 2902 | PASS |  |
| Practical-Labs\Firewall-Configuration\Allow-Selected-Services-Network.md | 2727 | PASS |  |
| Practical-Labs\Firewall-Configuration\Audit-Firewall-Rules-Network.md | 2669 | PASS |  |
| Practical-Labs\Firewall-Configuration\Configure-Nftables-Lab.md | 2471 | PASS |  |
| Practical-Labs\Firewall-Configuration\Configure-UFW-Lab.md | 2473 | PASS |  |
| Practical-Labs\Firewall-Configuration\Configure-Windows-Firewall-Network.md | 2453 | PASS |  |
| Practical-Labs\Firewall-Configuration\Create-Default-Deny-Policy-Network.md | 2692 | PASS |  |
| Practical-Labs\Firewall-Configuration\Create-Linux-Firewall-Rules.md | 2708 | PASS |  |
| Practical-Labs\Firewall-Configuration\Test-Firewall-Rules.md | 2669 | PASS |  |
| Practical-Labs\IDS-IPS\Analyze-Suricata-Alerts.md | 2053 | PASS |  |
| Practical-Labs\IDS-IPS\Capture-Traffic-with-Suricata.md | 2079 | PASS |  |
| Practical-Labs\IDS-IPS\Compare-IDS-IPS-Behavior.md | 2267 | PASS |  |
| Practical-Labs\IDS-IPS\Detect-Suspicious-DNS-Suricata.md | 2188 | PASS |  |
| Practical-Labs\IDS-IPS\Install-Suricata.md | 2209 | PASS |  |
| Practical-Labs\IDS-IPS\Use-Zeek-for-Connections.md | 2329 | PASS |  |
| Practical-Labs\IDS-IPS\Write-Basic-Detection-Rule.md | 2363 | PASS |  |
| Practical-Labs\Network-Attacks\ARP-Spoofing-Lab.md | 3064 | PASS |  |
| Practical-Labs\Network-Attacks\DNS-Spoofing-Lab.md | 2866 | PASS |  |
| Practical-Labs\Network-Attacks\Packet-Spoofing-PCAP-Analysis.md | 2695 | PASS |  |
| Practical-Labs\Network-Attacks\Rogue-DHCP-Lab.md | 2922 | PASS |  |
| Practical-Labs\Network-Attacks\Simulated-MITM-Lab.md | 2865 | PASS |  |
| Practical-Labs\Network-Attacks\Suspicious-DNS-Detection-Lab.md | 2876 | PASS |  |
| Practical-Labs\Network-Attacks\SYN-Flood-Trace-Analysis.md | 2713 | PASS |  |
| Practical-Labs\Network-Defense-Architecture\Design-Enterprise-Segmented-Network.md | 3468 | PASS |  |
| Practical-Labs\Network-Defense-Architecture\Design-Small-Office-Network.md | 3240 | PASS |  |
| Practical-Labs\Network-Monitoring\Analyze-Connection-Logs.md | 2044 | PASS |  |
| Practical-Labs\Network-Monitoring\Capture-Network-Traffic-Lab.md | 1961 | PASS |  |
| Practical-Labs\Network-Monitoring\Create-Python-Traffic-Report.md | 2083 | PASS |  |
| Practical-Labs\Network-Monitoring\Generate-Traffic-Baseline.md | 1992 | PASS |  |
| Practical-Labs\Network-Monitoring\Identify-Abnormal-Traffic.md | 1944 | PASS |  |
| Practical-Labs\Network-Monitoring\Inspect-DNS-Logs-Network.md | 2082 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Analyze-Nmap-Output.md | 2412 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Compare-TCP-UDP-Scanning.md | 2578 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Create-Network-Inventory.md | 2384 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Discover-Hosts-Private-Lab.md | 2396 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Identify-Service-Versions-Network.md | 2470 | PASS |  |
| Practical-Labs\Network-Reconnaissance\Scan-Selected-Ports.md | 2510 | PASS |  |
| Practical-Labs\Packet-Analysis\Analyze-ARP-Traffic.md | 2327 | PASS |  |
| Practical-Labs\Packet-Analysis\Analyze-DHCP-Traffic.md | 2477 | PASS |  |
| Practical-Labs\Packet-Analysis\Analyze-DNS-Traffic.md | 2381 | PASS |  |
| Practical-Labs\Packet-Analysis\Analyze-ICMP-Traffic.md | 2246 | PASS |  |
| Practical-Labs\Packet-Analysis\Analyze-TCP-Retransmissions-Network.md | 2585 | PASS |  |
| Practical-Labs\Packet-Analysis\Capture-Ethernet-Traffic.md | 2695 | PASS |  |
| Practical-Labs\Packet-Analysis\Detect-Unusual-Traffic-Patterns.md | 2431 | PASS |  |
| Practical-Labs\Packet-Analysis\Inspect-TCP-Three-Way-Handshake-Network.md | 2466 | PASS |  |
| Practical-Labs\Packet-Analysis\Inspect-TLS-Handshake-Network.md | 2558 | PASS |  |
| Practical-Labs\Packet-Analysis\Inspect-UDP-Traffic-Network.md | 2244 | PASS |  |
| Practical-Labs\Packet-Analysis\Write-Wireshark-Display-Filters.md | 2462 | PASS |  |
| Practical-Labs\Python-Network-Security\Analyze-DNS-Logs-Python.md | 2553 | PASS |  |
| Practical-Labs\Python-Network-Security\Build-Network-Inventory-Script.md | 2583 | PASS |  |
| Practical-Labs\Python-Network-Security\Build-Network-Monitoring-Script.md | 2618 | PASS |  |
| Practical-Labs\Python-Network-Security\Build-TCP-Connection-Checker.md | 2593 | PASS |  |
| Practical-Labs\Python-Network-Security\Create-Firewall-Rule-Auditor.md | 2618 | PASS |  |
| Practical-Labs\Python-Network-Security\Parse-Nmap-XML.md | 2648 | PASS |  |
| Practical-Labs\Python-Network-Security\Parse-PCAP-Files.md | 2247 | PASS |  |
| Practical-Labs\Wireless-Security\Analyze-Wireless-PCAP.md | 2892 | PASS |  |
| Practical-Labs\Wireless-Security\Configure-Secure-Access-Point.md | 2824 | PASS |  |
| Practical-Labs\Wireless-Security\Configure-WPA2-WPA3-Lab.md | 2521 | PASS |  |
| Practical-Labs\Wireless-Security\Detect-Simulated-Rogue-AP.md | 2980 | PASS |  |
| Practical-Labs\Wireless-Security\Identify-Wireless-Channels-Lab.md | 2879 | PASS |  |
| Practical-Labs\Wireless-Security\Inspect-Own-Access-Point.md | 3609 | PASS |  |
| Practical-Labs\Wireless-Security\Setup-Guest-Network-Lab.md | 3049 | PASS |  |
| Security-Fundamentals\Confidentiality-Integrity-and-Availability.md | 1881 | PASS |  |
| Security-Fundamentals\Defense-in-Depth-Networks.md | 1294 | PASS |  |
| Security-Fundamentals\East-West-Traffic.md | 1284 | PASS |  |
| Security-Fundamentals\Internal-Network-Security.md | 1331 | PASS |  |
| Security-Fundamentals\Introduction-to-Network-Security.md | 2603 | PASS |  |
| Security-Fundamentals\Network-Access-Control.md | 1491 | PASS |  |
| Security-Fundamentals\Network-Attack-Surfaces.md | 1548 | PASS |  |
| Security-Fundamentals\Network-Monitoring.md | 1436 | PASS |  |
| Security-Fundamentals\Network-Security-Architecture.md | 1974 | PASS |  |
| Security-Fundamentals\Network-Security-Assessment.md | 1319 | PASS |  |
| Security-Fundamentals\Network-Security-Controls.md | 1426 | PASS |  |
| Security-Fundamentals\Network-Security-Lifecycle.md | 1145 | PASS |  |
| Security-Fundamentals\Network-Security-Objectives.md | 1721 | PASS |  |
| Security-Fundamentals\Network-Security-Policies.md | 1537 | PASS |  |
| Security-Fundamentals\Network-Security-Standards.md | 1673 | PASS |  |
| Security-Fundamentals\Network-Security-vs-System-Security.md | 1563 | PASS |  |
| Security-Fundamentals\Network-Segmentation.md | 1638 | PASS |  |
| Security-Fundamentals\Network-Threats.md | 1659 | PASS |  |
| Security-Fundamentals\Network-Trust-Boundaries.md | 1715 | PASS |  |
| Security-Fundamentals\Network-Vulnerabilities.md | 1695 | PASS |  |
| Security-Fundamentals\North-South-Traffic.md | 1347 | PASS |  |
| Security-Fundamentals\Perimeter-Based-Security.md | 1301 | PASS |  |
| Security-Fundamentals\Security-Zones.md | 1520 | PASS |  |
| Security-Fundamentals\Threat-Modeling-for-Networks.md | 1737 | PASS |  |
| Security-Fundamentals\Zero-Trust-Architecture.md | 1512 | PASS |  |
| Wireless-Security\2.4-GHz-Band.md | 1332 | PASS |  |
| Wireless-Security\5-GHz-Band.md | 1329 | PASS |  |
| Wireless-Security\6-GHz-Band.md | 1213 | PASS |  |
| Wireless-Security\802.1X-Deployment.md | 1539 | PASS |  |
| Wireless-Security\Aircrack-ng.md | 1565 | PASS |  |
| Wireless-Security\Bettercap.md | 1544 | PASS |  |
| Wireless-Security\Captive-Portal-Abuse.md | 1887 | PASS |  |
| Wireless-Security\Client-Misconfiguration.md | 1873 | PASS |  |
| Wireless-Security\Deauthentication-Attacks.md | 2216 | PASS |  |
| Wireless-Security\Disassociation-Attacks.md | 1786 | PASS |  |
| Wireless-Security\EAP.md | 2339 | PASS |  |
| Wireless-Security\Enterprise-Wi-Fi-Authentication.md | 2359 | PASS |  |
| Wireless-Security\Enterprise-Wi-Fi-Security.md | 1695 | PASS |  |
| Wireless-Security\Evil-Twin-Attacks.md | 2061 | PASS |  |
| Wireless-Security\Frequency-Bands.md | 1533 | PASS |  |
| Wireless-Security\Guest-Network-Isolation.md | 1796 | PASS |  |
| Wireless-Security\hcxtools.md | 1460 | PASS |  |
| Wireless-Security\hostapd.md | 1408 | PASS |  |
| Wireless-Security\IEEE-802.11-Architecture.md | 2005 | PASS |  |
| Wireless-Security\IEEE-802.1X.md | 2307 | PASS |  |
| Wireless-Security\Introduction-to-Wireless-Security.md | 2116 | PASS |  |
| Wireless-Security\Kismet.md | 1599 | PASS |  |
| Wireless-Security\KRACK-Fundamentals.md | 2481 | PASS |  |
| Wireless-Security\Management-Frame-Attacks.md | 1957 | PASS |  |
| Wireless-Security\OWE.md | 2319 | PASS |  |
| Wireless-Security\Protected-Management-Frames.md | 2142 | PASS |  |
| Wireless-Security\RADIUS-Configuration.md | 1970 | PASS |  |
| Wireless-Security\RADIUS.md | 2181 | PASS |  |
| Wireless-Security\Rogue-Access-Points.md | 2228 | PASS |  |
| Wireless-Security\Rogue-AP-Detection.md | 1562 | PASS |  |
| Wireless-Security\Secure-Access-Point-Configuration.md | 2942 | PASS |  |
| Wireless-Security\Secure-Roaming.md | 1789 | PASS |  |
| Wireless-Security\SSID-and-BSSID.md | 1491 | PASS |  |
| Wireless-Security\Strong-Wireless-Authentication.md | 1876 | PASS |  |
| Wireless-Security\Unauthorized-Access-Points.md | 1797 | PASS |  |
| Wireless-Security\WEP.md | 1894 | PASS |  |
| Wireless-Security\Wireless-Access-Points.md | 1776 | PASS |  |
| Wireless-Security\Wireless-Association.md | 1439 | PASS |  |
| Wireless-Security\Wireless-Authentication.md | 1558 | PASS |  |
| Wireless-Security\Wireless-Channels.md | 1624 | PASS |  |
| Wireless-Security\Wireless-Client-Isolation.md | 1481 | PASS |  |
| Wireless-Security\Wireless-Clients.md | 1492 | PASS |  |
| Wireless-Security\Wireless-Denial-of-Service.md | 1862 | PASS |  |
| Wireless-Security\Wireless-Eavesdropping.md | 2125 | PASS |  |
| Wireless-Security\Wireless-Intrusion-Detection.md | 1479 | PASS |  |
| Wireless-Security\Wireless-Management-Frames.md | 2542 | PASS |  |
| Wireless-Security\Wireless-MITM.md | 1979 | PASS |  |
| Wireless-Security\Wireless-Monitoring.md | 1524 | PASS |  |
| Wireless-Security\Wireless-Network-Components.md | 1711 | PASS |  |
| Wireless-Security\Wireless-Network-Segmentation.md | 1567 | PASS |  |
| Wireless-Security\Wireless-Password-Attacks.md | 1902 | PASS |  |
| Wireless-Security\Wireless-Reconnaissance.md | 2771 | PASS |  |
| Wireless-Security\Wireless-Security-Auditing.md | 1642 | PASS |  |
| Wireless-Security\Wireshark-for-Wireless.md | 1918 | PASS |  |
| Wireless-Security\wpa_supplicant.md | 1319 | PASS |  |
| Wireless-Security\WPA.md | 1541 | PASS |  |
| Wireless-Security\WPA2-Enterprise.md | 1556 | PASS |  |
| Wireless-Security\WPA2-Personal.md | 1793 | PASS |  |
| Wireless-Security\WPA2.md | 2746 | PASS |  |
| Wireless-Security\WPA3-Deployment.md | 2210 | PASS |  |
| Wireless-Security\WPA3-Enterprise.md | 1301 | PASS |  |
| Wireless-Security\WPA3-Personal.md | 1600 | PASS |  |
| Wireless-Security\WPA3.md | 1688 | PASS |  |
| Wireless-Security\WPS-Weaknesses.md | 1899 | PASS |  |

## References for this report

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-24.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-24.
- [RFC Editor](https://www.rfc-editor.org/) — IETF, current. Accessed 2026-11-24.

