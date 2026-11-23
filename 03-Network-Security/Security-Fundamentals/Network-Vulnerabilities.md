---
title: Network Vulnerabilities
aliases:
  - Weaknesses in Network Devices and Protocols
  - Network Weakness Classes
tags:
  - network-security
  - fundamentals
  - vulnerabilities
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Vulnerabilities

> [!info]+ Key idea
>
> Network weaknesses come from three sources: bugs in devices, flaws in protocols, and mistakes in configuration. The same Open Port can be harmless in a lab and critical at an internet edge, so a vulnerability only has meaning relative to exposure and an adversary.

## What counts as a network vulnerability

The companion notes [[Threat-Vulnerability-Risk-and-Exploit]], [[CVE]], [[CWE]], and [[CVSS]] define the general vocabulary. A network vulnerability is a weakness in a device, protocol, service, or configuration that can be used to violate a network security objective. Three broad classes cover nearly all cases:

1. Implementation flaws: bugs in the software or firmware of routers, switches, firewalls, access points, and network services.
2. Protocol design weaknesses: behaviour specified by the protocol itself that lacks authentication, encryption, or validation.
3. Configuration and operational weaknesses: correct software used incorrectly, such as an overly broad rule, a default password, or a missing update.

The third class is the most common in practice and the cheapest to fix. A perfectly implemented protocol still fails if the access list permits the wrong traffic.

> [!note+] Vulnerability is not the same as risk
>
> A deprecated protocol running on an isolated lab network is a vulnerability with almost no risk. The same protocol facing the internet has high risk. [[Network-Attack-Surfaces]] explains how to measure the exposure that turns a weakness into a risk.

## Class 1: device and software flaws

Network devices are computers. They run operating systems, protocol daemons, web management interfaces, and cryptographic libraries, all of which can contain defects. Well-known examples include:

- Vulnerabilities in remote management services, such as CVE-2019-0708 (BlueKeep) in Microsoft's Remote Desktop Protocol implementation. A flaw of this kind can allow code execution on a reachable host without authentication.
- Vulnerabilities in internet-facing applications, such as CVE-2017-5638 in Apache Struts 2, which was widely reported in connection with the 2017 Equifax breach. The lesson for network defenders is not the Struts detail but the exposure lesson: a reachable, unpatched service becomes an entry point.
- Vulnerabilities in widely used libraries, such as CVE-2021-44228 (Log4Shell), which affected many network-facing services and demonstrated that a single library flaw can reach across a large estate.

These identifiers are documented in the National Vulnerability Database; the canonical detail URLs follow the form `https://nvd.nist.gov/vuln/detail/CVE-2019-0708`. Only identifiers with public records should be cited. Never invent a CVE number, score, or affected-version list. Where a version detail matters, verify it against the vendor advisory and the NVD record before writing it into a report.

Device flaws are especially serious when they affect the control plane: a vulnerability in a routing daemon, firewall, or management interface can change the behaviour of the whole network. Module 2's routing protocol attacks and Module 3's secure routing notes build on this point.

### Detection and mitigation

Patch and firmware management is the primary control; see [[Introduction-to-Patch-Management]] in the system security domain. Compensating controls include restricting management access to a dedicated VLAN, disabling unused services, and applying rate limits to control-plane traffic. Detection uses vulnerability scanning (authorised only), configuration audit, and vendor advisories. [[Network-Security-Assessment]] covers the evidence and [[Network-Security-Lifecycle]] the ongoing process.

## Class 2: protocol design weaknesses

Several foundational protocols were designed for cooperative environments and lack built-in security. This is not a bug in an implementation; it is a property of the specification.

| Protocol | Inherent weakness | Consequence | Mitigation |
|---|---|---|---|
| [[ARP]] | No authentication of replies | Any host can claim an IP-to-MAC mapping | Dynamic ARP Inspection, static entries, encryption |
| [[DHCP]] | No authentication of servers initially | Rogue server can supply a malicious gateway or DNS | DHCP snooping, trusted ports |
| [[DNS]] | Traditional queries unsigned and unencrypted | Spoofing, eavesdropping, redirection | DNSSEC, DoT/DoH, validation |
| [[ICMP]] | No authentication, used for diagnostics | Redirection abuse, tunnel abuse, flood amplification | Filtering, rate limits, tunnelling controls |
| [[SNMP]] v1/v2c | Community string sent in clear text | Information disclosure and configuration access | SNMPv3 with authentication and privacy |
| [[NTP]] (older modes) | Weak or absent authentication | Time manipulation affects logs and certificates | Authenticated NTP, redundant sources |
| [[BGP]] | Trust between peers by default | Route hijack or leak | Prefix filtering, RPKI, TTL/security checks, authentication |
| [[TLS]] (old versions) | Deprecated ciphers and fallback behaviour | Downgrade and interception | TLS 1.2/1.3 with modern cipher suites |

Packet-level mechanics for these weaknesses are taught in Module 2; the table is a map, not a substitute. The style rule for this series is strict: never invent packet fields or protocol behaviour. Every field-level claim is verified against the relevant RFC or IEEE document.

## Class 3: configuration and operational weaknesses

This class deserves the most attention because it is under the defender's direct control. Common examples:

- Default or weak credentials on routers, switches, access points, and management interfaces.
- Management services bound to all interfaces instead of a dedicated management VLAN; see [[Network-Configuration]] for the host-side counterpart.
- Overly broad rules such as `permit ip any any`, missing deny statements, or rules evaluated in the wrong order. [[Network-Security-Policies]] explains rule hierarchy.
- Native VLAN mismatches, unused ports left in VLAN 1, or trunk ports carrying VLANs they do not need. See [[Network-Segmentation]] and [[VLAN-Fundamentals]].
- Missing logging or monitoring on a path that carries sensitive traffic.
- Stale firewall rules added during an incident and never removed.
- Clock skew that makes log correlation unreliable; see [[NTP]].
- Encryption configured but certificate validation disabled, which removes the authenticity benefit.

Configuration weaknesses are found by review, not by scanning alone. A scanner can tell you that port 22 is open; only a configuration review can tell you that the rule allowing it came from a temporary change that was supposed to expire.

## Security bug families in network software

Although a full treatment belongs to the application security domain, network defenders should recognise the common families because network services are software too:

- Buffer errors and memory corruption in protocol parsers, which can allow remote code execution.
- Injection flaws in web management interfaces, especially command injection in diagnostic pages.
- Authentication and session flaws, including predictable tokens in device web UIs.
- Deserialisation of untrusted data in management protocols.
- Race conditions in stateful devices under high load.

The system security note [[Input-Validation]] and [[Command-Injection-Fundamentals]] describe the mechanisms. For a network device, the practical implication is that a management interface is an attack surface that must be restricted by network controls, not merely protected by a password.

## A worked vulnerability record

A useful vulnerability entry follows a fixed structure. Applied to a lab example:

- Overview: a switch has HTTP management enabled on the data VLAN with a default password.
- Root cause: default configuration was never changed during deployment.
- Affected component: switch management interface.
- Prerequisites: attacker can route to the switch management IP from the data VLAN.
- Technical mechanism: unauthenticated HTTP login page accepts the published default credentials.
- Safe reproduction: in an isolated lab, confirm reachability with a browser from a lab host; do not attempt against any device you do not own.
- Impact: attacker can change VLAN assignments and ACLs, effectively rewriting network policy.
- Detection: periodic configuration audit; alert on management service listening outside the management VLAN.
- Mitigation: disable HTTP, enable HTTPS with a strong password and certificate, move management to a dedicated VLAN, restrict source IPs, and log all management access.

This structure mirrors the vulnerability documentation rules in the vault instructions and is reused by every attack note in Module 2.

## Verification commands in the lab

Read-only checks can reveal configuration weaknesses. On a Cisco IOS 15.x switch:

```cisco
show ip interface brief
show running-config | include ip http|username|enable secret
```

The first command lists interfaces and their addresses; the second filters the running configuration for management-related lines. Expected output depends on the device; treat examples as illustrative. An `ip http server` line without an access restriction is a finding. These commands do not change configuration.

On Linux, check which services are listening:

```bash
ss -tulpen
```

`ss` lists listening TCP and UDP sockets with the owning process; `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-e` extended information, and `-n` numeric output. Privileges: process names for other users may require elevation. A socket on `0.0.0.0` is reachable from every network that can route to the host. No state is changed. Verify by comparing the list with the documented service inventory.

> [!warning+] Access-affecting changes
>
> Disabling a management service or changing an ACL can remove your own access. Before any change in the lab, save the current configuration, keep a console connection or snapshot, and prepare the exact rollback command. Never apply these changes to a device shared with other users.

## Design versus implementation

A design can require "all management traffic on a dedicated VLAN, authenticated, with no plaintext protocols". The implementation can still leave the HTTP server enabled on the data VLAN because the hardening checklist was applied to routers but not switches. That is an implementation vulnerability against a sound design. Conversely, a design that permits administrators to manage devices from any internal subnet creates a structural vulnerability: every compromised workstation becomes a management station. [[Network-Security-Architecture]] and [[Network-Trust-Boundaries]] address that design error; the commands above address the implementation error.

## References

- "Common Vulnerabilities and Exposures" — MITRE, current. https://cve.mitre.org/. Accessed 2026-11-23.
- "National Vulnerability Database" — NIST, current; CVE detail records. https://nvd.nist.gov/. Accessed 2026-11-23.
- "Common Weakness Enumeration" — MITRE, current. https://cwe.mitre.org/. Accessed 2026-11-23.
- "Equifax Data Breach Settlement" — Federal Trade Commission, 2019. https://www.ftc.gov/enforcement/refunds/equifax-data-breach-settlement. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Guide to Conducting Risk Assessments" (SP 800-30 Rev. 1) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-30r1. Accessed 2026-11-23.
