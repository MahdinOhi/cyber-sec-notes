---
title: Network Security Policies
aliases:
  - Firewall Policy Hierarchy
  - Network Rulesets and Change Control
tags:
  - network-security
  - fundamentals
  - policy
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Policies

> [!info]+ Key idea
>
> A policy states what is allowed and why; a ruleset is the device-level expression of that policy. Most network security failures are not missing technology but a gap between the written policy, the configured rules, and the change process that keeps them aligned.

## Policy hierarchy

The host-side treatment of documents and procedures is in [[Security-Policies-and-Procedures]]. A network policy stack typically has five levels:

1. Organisational policy: high-level rules such as "remote administration must be authenticated and encrypted". Owned by management, expressed in prose, and applicable to all systems.
2. Standards and architecture: the chosen mechanisms, such as "use TLS 1.2 or later", "management traffic uses VLAN 99", "default deny between zones". See [[Network-Security-Architecture]] and [[Network-Security-Standards]].
3. Zone policy: the zone-to-zone matrix from [[Security-Zones]], naming permitted services, identity requirements, and logging.
4. Ruleset: concrete entries on a firewall, router ACL, or host firewall, ordered and evaluated by the device.
5. Change records: the approval, implementation, verification, and expiry information for each rule.

Each level should be traceable downward. If an auditor asks why port 443 is permitted from guest to the internet, the answer should run from the organisational rule through the zone matrix to the exact ACL line and its change ticket. If that chain breaks, the rule is orphaned and should be removed.

```mermaid
flowchart TD
    P1["Organisational policy<br/>what the business requires"]
    P2["Standards and architecture<br/>which mechanisms are mandatory"]
    P3["Zone policy matrix<br/>which flows are allowed"]
    P4["Device rulesets<br/>ordered ACL and firewall entries"]
    P5["Change records<br/>owner, ticket, expiry, verification"]

    P1 --> P2 --> P3 --> P4
    P4 -.->|"traceability"| P5
    P5 -.->|"review and expiry"| P3
```

## Ruleset semantics

A firewall or ACL rule is usually evaluated against a set of packet attributes:

| Attribute | Meaning | Example |
|---|---|---|
| Source address / zone | Where the packet originates | `192.168.56.0/25` or "staff zone" |
| Destination address / zone | Where it is going | `10.0.0.30` or "application zone" |
| Protocol | IP protocol number or name | TCP, UDP, ICMP |
| Source port | Usually ephemeral for clients | 49152-65535 |
| Destination port | Identifies the service | 443 for HTTPS |
| Action | Permit, deny, log, reject | permit with log |
| State | New or established session | established sessions allowed by stateful device |

This is the familiar five-tuple (source address, source port, destination address, destination port, protocol) plus action and state. Stateless filters judge each packet independently; stateful devices track sessions and permit return traffic automatically. [[North-South-Traffic]] and Module 3's firewall notes develop the mechanics.

### Four rules that cause most mistakes

1. Implicit deny: if a packet matches no permit entry, it is denied. Most systems add this automatically; understanding it prevents accidental "everything is allowed" assumptions.
2. Order: the first matching rule wins. A broad permit placed before a narrow deny renders the deny unreachable. This is called a shadowed rule.
3. Direction: an ACL applied inbound on one interface may not affect traffic entering through another. Confirm the interface and direction during verification.
4. Symmetry: return traffic must be allowed. In a stateless design, permitting only the outbound direction breaks the connection.

> [!important]+ Logging is part of the rule
>
> A permit without logging may be impossible to audit later. Log sensitive crossings and all denies at a useful rate, then forward the logs to a collector. Too much logging can overwhelm the collector and harm availability; tune deliberately.

## A worked small-office ruleset

Zones: staff `192.168.56.0/25`, guest `192.168.56.128/25`, management `10.0.99.0/24`, NAS data interface `192.168.56.10`, NAS management interface `10.0.99.10`, router management `10.0.99.1`, admin workstation `192.168.56.5`.

| Order | Source | Destination | Service | Action | Log | Purpose |
|---|---|---|---|---|---|---|
| 1 | Guest | Internet | TCP 80, 443 | permit | no | Web access |
| 2 | Guest | Staff, Management, NAS | any | deny | yes | Guest isolation |
| 3 | Admin host | Management | TCP 22, 443 | permit | yes | Administration |
| 4 | Staff | Management | any | deny | yes | No general admin access |
| 5 | Staff | NAS data | TCP 445 | permit | no | File sharing |
| 6 | Staff | Internet | TCP 80, 443 | permit | no | Web access |
| 7 | any | any | any | deny | yes | Implicit deny, explicit |

Rule 2 must come before rule 6, otherwise guests would match the general internet permit if it were written as "any". Rule 4 must come before any broader staff permit. Each rule has an owner and a change ticket; the last rule is the safety net.

A Cisco IOS 15.x illustration of rules 3 and 5 (lab only):

```cisco
ip access-list extended STAFF-POLICY
 permit tcp host 192.168.56.5 10.0.99.0 0.0.0.255 eq 22
 permit tcp host 192.168.56.5 10.0.99.0 0.0.0.255 eq 443
 deny ip 192.168.56.0 0.0.0.127 10.0.99.0 0.0.0.255 log
 permit tcp 192.168.56.0 0.0.0.127 host 192.168.56.10 eq 445
 deny ip any any log
!
interface GigabitEthernet0/0
 ip access-group STAFF-POLICY in
```

Purpose: create a named extended ACL, add specific permits, deny staff-to-management traffic, permit SMB file sharing to the NAS, and deny everything else with logging; then apply it inbound on the lab interface. Privileges: privileged EXEC mode. Expected result: allowed flows work, denied flows fail and generate log entries. Common errors: a wildcard mask written as a subnet mask, a rule applied to the wrong interface, and the ACL blocking your own management session.

> [!warning+] Access-affecting command
>
> Applying an ACL can instantly remove your own access. In the lab, use a console connection or out-of-band path, save the running configuration, and prepare the rollback (`no ip access-group STAFF-POLICY in`) before applying. Test from a second host. Never apply an untested ACL to a production interface.

## Change control

A rule change follows a fixed path:

1. Request: state the business need, source, destination, service, and requested expiry.
2. Threat review: ask what new path the rule creates and which objective it affects. [[Threat-Modeling-for-Networks]] provides the method.
3. Approval: an owner who understands the zone policy signs off.
4. Implementation: the rule is added during an approved window with rollback prepared.
5. Verification: test permitted and denied traffic, and confirm log entries.
6. Documentation: update the matrix, rule inventory, and change record.
7. Expiry review: temporary rules are removed or formally made permanent.

This discipline is what prevents the common pattern "one emergency rule, three years later, still open". [[Network-Security-Lifecycle]] places change control in the broader operating cycle.

## Policy as code

At enterprise scale, rules are generated from a source of truth rather than typed by hand. A simple Python check can detect a rule that permits all traffic, which is a common audit finding:

```python
# Example: flag overly broad rules in a simple ruleset file
import re

with open("lab_acl.txt", encoding="utf-8") as fh:
    for line_no, line in enumerate(fh, 1):
        text = line.strip()
        if text.startswith("#") or not text:
            continue
        if re.search(r"permit\s+ip\s+any\s+any", text, re.IGNORECASE):
            print(f"line {line_no}: broad permit: {text}")
```

Purpose: scan a text representation of an ACL for a `permit ip any any` entry. Prerequisites: Python 3.11+ and a file in the lab directory. Expected output: one line per broad permit, or no output if none exist. A common error is assuming the parser understands vendor-specific syntax; this example is deliberately simple and should be extended carefully. Security implication: automation can enforce policy consistently, but a bug in the generator can propagate an error everywhere, so generated rules still need verification. No network state is changed.

## Design versus implementation

The zone matrix is the design: it says which flows are acceptable and why. The ACL is the implementation: it says what the device actually does. A policy can be well designed and badly implemented (wrong mask, wrong order, wrong interface), or well implemented and badly designed (the matrix itself allows too much). [[Network-Security-Assessment]] checks the first gap by testing traffic; [[Threat-Modeling-for-Networks]] checks the second by questioning the matrix.

## Small office and enterprise practice

In the small office, the policy may be one ACL on the router plus host firewalls. The change process can be a short email approval and a test from two devices. In the enterprise, policy spans hundreds of firewalls, cloud security groups, and host agents. A source-of-truth system generates rules, a pipeline validates them, and continuous auditing compares intended and actual state. [[Network-Security-Standards]] lists the frameworks that drive this governance.

## References

- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Security Policies and Procedures" — vault companion series, `02-System-Security/System-Security-Fundamentals/`, 2026. Local note. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "CIS Critical Security Controls Version 8.1" — Center for Internet Security, current. https://www.cisecurity.org/controls/v8. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
