---
title: Network Threats
aliases:
  - Threat Actors and Vectors
  - Network Threat Landscape
tags:
  - network-security
  - fundamentals
  - threats
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Threats

> [!info]+ Key idea
>
> A threat is a potential cause of harm; a threat actor is who or what causes it, and an attack vector is the route they use. Mapping actors and vectors to ATT&CK techniques turns a vague worry into a list of behaviours a defender can detect.

## Threat, vulnerability, risk, and attack

The system security series defines these terms in [[Threat-Vulnerability-Risk-and-Exploit]] and [[Vulnerability-vs-Threat-vs-Risk]]. Applied to networks:

- A threat is a possible event that would harm a network objective, such as an on-path attacker reading traffic.
- A vulnerability is a weakness that makes the event possible, such as a switch port without Dynamic ARP Inspection or a firewall with an overly broad rule. [[Network-Vulnerabilities]] catalogues these.
- A risk is the likelihood and impact of the event occurring, given the vulnerability and the actor.
- An attack is the actor actually exercising the threat.
- An exploit is the specific technique or software used to take advantage of the vulnerability.

The distinction matters because a threat can exist without a known vulnerability (a future protocol flaw) and a vulnerability can exist without an active threat (an unused service on an isolated lab network). Risk management decides which combination deserves effort.

## Threat actors relevant to networks

| Actor | Motivation | Typical network behaviour | Example target |
|---|---|---|---|
| Opportunistic scanner / script user | Curiosity, easy wins | Mass scanning, default credentials, known exploits | Any exposed service |
| Cybercriminal | Financial gain | Ransomware, credential theft, payment data interception | Small business, retail, healthcare |
| Hacktivist | Cause or publicity | Defacement, denial of service, data leaks | Visible organisations |
| Insider (malicious or careless) | Revenge, convenience, mistake | Misconfigurations, unauthorised sharing, misuse of legitimate access | Internal LAN, server VLAN |
| Advanced persistent threat (APT) | Espionage, long-term presence | Patient reconnaissance, lateral movement, low-and-slow C2 | Government, critical infrastructure, large enterprise |
| Nation-state operator | Strategic advantage | Supply chain compromise, routing manipulation, targeted intrusion | Critical infrastructure, defence, telecommunications |
| Supply-chain actor | Reach many victims at once | Compromise a trusted vendor or update mechanism | Management software, libraries, firmware |

These are ideals, not rigid categories. A criminal group can use APT-like techniques, and an APT can use criminal tooling for cover. The value of the taxonomy is in predicting behaviour: a mass scanner does not care about stealth, while an APT cares about avoiding detection and preserving access. [[Network-Monitoring]] must therefore support both high-volume detection and subtle anomaly detection.

> [!note+] The insider deserves special attention
>
> An insider already has legitimate access, so perimeter controls see nothing unusual. The relevant controls are internal segmentation, least privilege, and behavioural monitoring. See [[Internal-Network-Security]], [[Principle-of-Least-Privilege]], and [[Network-Access-Control]].

## Attack vectors

An attack vector is the path by which a threat reaches a vulnerability. For networks the main families are:

- External network: inbound connections to published services, VPN gateways, or misconfigured management interfaces.
- Internal network: a compromised host moving sideways, an unauthorised device plugging into a port, or a rogue wireless access point.
- Wireless: weak authentication, evil twin access points, or deauthentication attacks; covered in Module 4.
- Supply chain: tainted software updates or firmware, as in the SolarWinds case described below.
- Physical: direct access to a switch, a cable, or a console port.
- Cloud and hybrid: identity federation abuse, exposed storage, or misconfigured virtual networks that extend the corporate boundary.
- Human: phishing or social engineering that yields credentials used over the network.

The same objective can be reached through several vectors. Credential theft might begin with phishing (human), be exercised over a VPN (external network), and result in lateral movement using remote services (internal network). Defenders must place controls at several points rather than rely on one perfect barrier; see [[Defense-in-Depth-Networks]].

## MITRE ATT&CK mapping

MITRE ATT&CK is a curated knowledge base of adversary tactics and techniques based on real-world observations. It is a reference catalogue, not a risk score. The table maps common network-related behaviours to ATT&CK techniques; identifiers should be rechecked against the live catalogue when used in a report because the framework evolves.

| ATT&CK tactic | Technique (example ID) | Network manifestation | Relevant local note |
|---|---|---|---|
| Reconnaissance | Active Scanning (T1595) | Port sweeps, host discovery, service fingerprinting | [[Network-Security-Assessment]] (defensive view) |
| Initial Access | Exploit Public-Facing Application (T1190) | Reaching a DMZ service over the internet | [[Perimeter-Based-Security]], [[North-South-Traffic]] |
| Initial Access | External Remote Services (T1133) | VPN or remote desktop exposed to the internet | [[Network-Access-Control]] |
| Credential Access | Brute Force (T1110) | Login attempts against network services | Module 2 credential attacks |
| Defense Evasion | Adversary-in-the-Middle (T1557) | ARP poisoning, malicious proxy, interception | [[Man-in-the-Middle-Attacks]] |
| Lateral Movement | Remote Services (T1021) | Using legitimate protocols to reach other hosts | [[East-West-Traffic]], [[Internal-Network-Security]] |
| Command and Control | Application Layer Protocol (T1071) | C2 hidden in DNS, HTTP, or TLS traffic | [[Network-Monitoring]] |
| Exfiltration | Exfiltration Over C2 Channel (T1041) | Data sent through the established channel | Module 2 data exfiltration notes |
| Impact | Network Denial of Service (T1498) | Floods consuming bandwidth or state | [[SYN-Flood]], [[UDP-Flood]] |
| Valid Accounts | Valid Accounts (T1078) | Using stolen but legitimate credentials | [[Network-Vulnerabilities]] |

ATT&CK also provides tactics for discovery, collection, and privilege escalation that are not inherently network-specific but appear in most network incidents. A threat model that lists only exploits and ignores valid-account misuse will miss the techniques used in high-profile intrusions.

## Real-world examples

### SolarWinds (2020)

CISA advisory AA20-352A describes a supply-chain compromise in which a backdoor was inserted into a legitimate, signed network management product. The actor used the platform's privileged position, hidden command and control (DNS-like traffic to a specific domain), and stolen or forged identity tokens to move laterally, including into cloud services. CISA's guidance included denying unnecessary traffic between management systems and the internet, resetting credentials on managed network devices, auditing device configurations, and collecting network logs centrally. The incident shows how a trusted network management host becomes an attack vector against everything it can reach. It also shows why egress filtering and internal visibility matter as much as inbound defence.

### Equifax (2017)

The Federal Trade Commission's settlement documents describe a breach in which sensitive data of approximately 147 million consumers was exposed after an internet-facing application was not patched against a known vulnerability. From a network perspective the important point is that a single unpatched service on a reachable host was the entry point; the scale of the harm was then determined by what that host could reach internally. The case supports two controls: aggressive external attack-surface management and segmentation that limits what any one internet-facing server can access. The FTC settlement is a primary source for the facts and the required corrective actions.

> [!important+] Design lesson from both cases
>
> In SolarWinds, trust was placed in a management platform with broad reach. In Equifax, trust was placed in an internet-facing application with insufficient patching and internal reach. In both cases the initial weakness was amplified by network position. [[Network-Attack-Surfaces]] explains how to measure and shrink that position.

## Small office versus enterprise threat profiles

A small office with flat internal networking primarily faces opportunistic scanning, credential attacks against remote access, ransomware that spreads over file sharing, and rogue Wi-Fi. Its most valuable controls are patching, strong unique credentials, guest isolation, backups, and a firewall with no unnecessary inbound rules. A dedicated APT with a supply-chain implant is unlikely to target it directly, but the same malware can arrive through a vendor tool.

An enterprise must plan for targeted reconnaissance, lateral movement across many zones, C2 hidden in ordinary protocols, insider misuse, and supply-chain compromise. It needs internal segmentation, egress policy, 802.1X, dense telemetry, a detection engineering function, and an incident response process. The wealth of assets creates more attack surface even when each host is well managed. [[Security-Zones]] and [[Network-Segmentation]] describe the structural controls; [[Network-Security-Lifecycle]] describes the process that keeps them current.

## From threats to detection and mitigation

For every threat entry, a useful record contains: the actor, the prerequisite (what must be true for the threat to work), the vector, the assets affected, the observable signals, the preventive control, and the detective control. For example:

- Threat: on-path interception of internal HTTP traffic.
- Prerequisite: attacker can influence ARP resolution on the victim's link.
- Vector: internal network, unauthenticated ARP replies.
- Assets: credentials and business data in transit.
- Signals: frequent ARP mapping changes, duplicate IP conflicts, unexpected MAC addresses in logs.
- Prevent: Dynamic ARP Inspection, static mappings for critical hosts, encryption with authenticated TLS.
- Detect: ARP anomaly alerts and IDS rules for gratuitous ARP bursts.

That structure is the one used by every attack note in Module 2, so learning it here pays off throughout the series. The related design discipline is [[Threat-Modeling-for-Networks]], which links to the system-side [[Threat-Modeling-Fundamentals]].

## References

- "MITRE ATT&CK" — MITRE, current; technique IDs checked against the live catalogue. https://attack.mitre.org/. Accessed 2026-11-23.
- "Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations" (AA20-352A) — CISA, December 2020, revised April 2021. https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a. Accessed 2026-11-23.
- "Equifax Data Breach Settlement" — Federal Trade Commission, 2019. https://www.ftc.gov/enforcement/refunds/equifax-data-breach-settlement. Accessed 2026-11-23.
- "Threat and Vulnerability Management" concepts in "Security and Privacy Controls" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Guide to Conducting Risk Assessments" (SP 800-30 Rev. 1) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-30r1. Accessed 2026-11-23.
- "Common Vulnerabilities and Exposures" — MITRE, current. https://cve.mitre.org/. Accessed 2026-11-23.
