---
title: Unsupported Software
aliases:
  - Patching Unsupported Software
  - Compensating Controls for Legacy Systems
  - Virtual Patching
tags:
  - system-security
  - patch-management
  - legacy
  - risk
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Unsupported Software

> [!info]+ Key idea
>
> Unsupported software no longer receives security fixes. Because patching is impossible, the organisation must reduce risk with compensating controls such as isolation and virtual patching, while planning a real upgrade or replacement.

## What unsupported means

Software is unsupported when the vendor no longer provides security updates, technical assistance, or both. This can happen because the product reached end of life (see [[End-of-Life-Systems]]), because the vendor went out of business, or because the organisation is running a version that is no longer maintained.

The critical consequence is simple: when a new vulnerability is discovered in unsupported software, no fix will be supplied. Every new flaw becomes permanent unless someone else provides a patch. This turns a manageable patching problem into a persistent exposure.

Unsupported software is common because replacement is expensive. A line-of-business application may depend on an old operating system, a special piece of hardware may have drivers only for an old version, or a system may be so embedded in processes that change is daunting. The role of security is not to pretend the problem does not exist but to manage the risk honestly.

> [!warning]+ Unsupported does not mean safe because it is old
>
> Attackers actively target legacy systems precisely because they know no fixes are coming. Age does not reduce risk; it usually increases it.

## The risk profile

Unsupported software creates several specific risks:

- Unfixable vulnerabilities: new CVEs affecting the product will never be patched by the vendor.
- Known exploitation: attackers often have a clear view of which legacy versions are deployed and what flaws they contain.
- Compliance failure: many standards require supported software or a documented, time-bound exception.
- Tooling gaps: modern security agents may not run on old operating systems, reducing detection and response.
- Supply-chain weakness: old libraries and runtimes may contain flaws that cascade into other software.
- Skills erosion: fewer staff understand the legacy platform, so mistakes are more likely.

```mermaid
flowchart TD
    A["Unsupported asset identified"] --> B{"Can it be upgraded or replaced?"}
    B -->|"Yes"| C["Plan migration with timeline and owner"]
    B -->|"No, not yet"| D["Apply compensating controls now"]
    D --> E["Isolate on a restricted network segment"]
    D --> F["Disable unnecessary services and features"]
    D --> G["Deploy virtual patching or IPS rules"]
    D --> H["Increase monitoring and logging"]
    D --> I["Record a time-bound risk exception"]
    E --> J["Review periodically and progress migration"]
    F --> J
    G --> J
    H --> J
    I --> J
```

Reading the diagram: the preferred path is always migration. When migration is not immediately possible, several compensating controls are applied together, and the situation is reviewed periodically rather than forgotten.

## Compensating controls

A compensating control is a measure that reduces risk when the ideal control (in this case, a patch) cannot be applied. No single control is sufficient; defense in depth means layering several.

### Isolation and segmentation

Place the unsupported system on a dedicated network segment with strict firewall rules. Only the systems that genuinely need to communicate with it should be allowed to reach it, and only on the required ports. This reduces the attack surface and contains an incident if the system is compromised. Network segmentation is covered in Module 1 and `03-Network-Security/`.

### Least functionality

Disable every service, port, account, and feature that is not needed. A legacy server that only serves one application should not also run a web server, file sharing, or remote desktop open to the world. This follows the hardening principles in Module 2.

### Virtual patching

Virtual patching means blocking exploitation at a different layer rather than fixing the vulnerable code. Common implementations include:

- Intrusion prevention system (IPS) rules that detect and block exploit traffic.
- Web application firewall (WAF) rules that block request patterns associated with a known vulnerability.
- Firewall rules that restrict access to the vulnerable service.
- Proxy rules that normalise or reject malicious inputs.

The benefit is speed: a rule can be deployed in hours, long before an upgrade could be completed. The limitation is that a virtual patch must be maintained, may produce false positives, and does not fix the underlying flaw. It is a shield, not a cure.

### Increased monitoring

Because the system cannot be fixed, detection becomes more important. Send its logs to a central system, alert on unusual activity, and monitor network traffic to and from it. Endpoint detection may be unavailable on old platforms, so network-based monitoring (covered in `03-Network-Security/`) can fill part of the gap. For Windows legacy systems, Windows Event Logs and Sysmon (Module 6) may still be usable.

### Restricted accounts and privileges

Limit who can log in and what they can do. Remove or disable default accounts, require strong authentication, and avoid sharing credentials. If the system must be administered, do so from a dedicated, monitored workstation.

### Backups and recovery

Maintain known-good backups and rehearse restoration. If the system is compromised, the ability to recover quickly limits the damage. Module 2 covers backup security.

## Risk acceptance and exceptions

When an unsupported system must remain, the organisation should record a formal risk acceptance. This is a decision by an accountable owner that the risk is understood and tolerated for a defined period.

The record should include:

- The asset and why it is unsupported.
- The vulnerabilities and potential impact.
- The compensating controls in place.
- The owner accepting the risk.
- The expiry date and review schedule.
- The migration or replacement plan.

This mirrors the exception handling in [[Patch-Compliance]]. The difference is that an unsupported-system exception is usually longer-term and needs a credible exit plan, not just a review date.

> [!important]+ Compensating controls are a bridge, not a destination
>
> Every unsupported system should have a planned end state: upgrade, replacement, or decommissioning. Without that plan, temporary controls become permanent and risk accumulates.

## Upgrade and replacement paths

- Upgrade the operating system or application to a supported version, following [[Operating-System-Updates]]. This is the cleanest solution when a supported path exists.
- Replace the product with a maintained alternative, which may require migrating data and reworking integrations.
- Move the function to a modern platform, for example replacing a legacy physical server with a containerised service or a managed cloud service.
- Use vendor extended support programmes where available ([[End-of-Life-Systems]]), which provide security fixes for a fee and a limited time.
- Retire the system if it is no longer needed, which is the cheapest and safest option.

Each path should be estimated in cost, time, and risk, then presented to decision makers. Security teams often need to make the case by translating technical risk into business terms: what would happen if this system were compromised.

## Practical checks

Identifying unsupported software starts with the inventory and version checks described in [[Patch-Identification]] and [[Patch-Verification]].

```bash
# Check the Linux distribution and whether it is still supported (illustrative)
cat /etc/os-release
# PRETTY_NAME="Ubuntu 20.04.6 LTS"
```

An Ubuntu 20.04 host in 2026 is past its standard support window, which triggers the unsupported process unless an extended support programme is in place.

```powershell
# Illustrative: identify an old Windows build
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
# Windows 10 Pro 21H2 19044.1288
```

A Windows 10 21H2 device is outside mainstream support and should be treated as unsupported unless covered by an appropriate programme. Confirm current status with the vendor's lifecycle documentation, because support dates change.

After applying a compensating control, verify it:

```bash
# Illustrative: confirm a restrictive firewall rule exists on Linux
sudo nft list ruleset | grep -i legacy
# add rule inet filter input ip saddr 192.168.56.0/24 tcp dport 443 accept
```

`nft list ruleset` prints the active nftables rules; the grep filters to the relevant rule. This proves the isolation control is actually configured, not just documented.

## Worked example: isolating a legacy kiosk

A fictional `legacy-kiosk-01` runs an unsupported operating system and cannot be patched. The organisation accepts the risk for six months while a replacement is purchased. The compensating controls are implemented as follows.

First, place the kiosk on its own virtual LAN with a firewall rule that allows only the application server it needs. On a Linux firewall protecting the segment, the rule might be:

```bash
# Illustrative nftables rule: kiosk may reach only the app server on one port
sudo nft add rule inet filter forward \
    ip saddr 192.168.56.50 ip daddr 192.168.56.20 tcp dport 443 accept
sudo nft add rule inet filter forward \
    ip saddr 192.168.56.50 drop
```

Purpose: the first rule permits the one required connection; the second drops all other traffic from the kiosk. Privileges: root is required to change firewall rules. Verification: `sudo nft list ruleset` should show both rules in order, and a connection test from the kiosk to any other address should fail. Take a firewall backup before making changes, because a mistaken rule can cut off legitimate access.

Second, apply virtual patching at the network layer. If the unsupported software has a known exploit pattern, an IPS or WAF rule can block traffic that matches it. This must be tested to avoid false positives that break the kiosk's legitimate traffic.

Third, increase monitoring: send logs from the kiosk and the firewall to a central collector, and alert on any traffic from the kiosk to destinations other than the application server. The alert detects both exploitation and misconfiguration.

Finally, record the exception with an owner, a six-month expiry, and a purchase request for the replacement. Review the rule set and the logs monthly. Without the monthly review, the isolation slowly stops reflecting reality as applications change.

## Security analysis

- Isolation reduces exposure but does not help if an attacker is already inside the trusted segment.
- Virtual patching depends on accurate signatures; a novel exploit may bypass it.
- Legacy systems often lack modern security agents, so detection coverage is weaker.
- Long-lived exceptions tend to be forgotten; schedule reviews.
- Migrating a legacy system is itself risky and needs the same testing and rollback discipline as any major change.

## Summary

Unsupported software cannot be patched because the vendor no longer supplies fixes, so the risk must be managed another way. The preferred answer is migration or retirement. Until then, layer compensating controls: network isolation, least functionality, virtual patching, increased monitoring, restricted accounts, and tested backups. Record a time-bound risk acceptance with an owner and an exit plan, and verify that each control is really in place.

## References

- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
- [CISA: Secure by Design and legacy system guidance](https://www.cisa.gov/securebydesign) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Microsoft Learn: Microsoft Lifecycle Policy](https://learn.microsoft.com/en-us/lifecycle/) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu: Release cycle and maintenance](https://ubuntu.com/about/release-cycle) — Canonical, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
