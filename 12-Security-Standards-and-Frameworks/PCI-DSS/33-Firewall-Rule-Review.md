---
title: Firewall Rule Review
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - firewall
  - rule-review
  - segmentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-41 Rev. 1
---

# Firewall Rule Review

> [!info]+ Key idea
>
> A firewall rule review checks that every permit rule is necessary, justified, and correctly ordered. It is one of the most direct ways to verify that the cardholder data environment boundary matches the documented flow matrix.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

Firewalls enforce the boundary of the cardholder data environment (CDE). Their rule sets decide which systems can reach card data. Over time, rules accumulate. Temporary exceptions become permanent. A rule added for a project survives the project. Broad permits hide inside long lists. A periodic review is the only practical way to keep the rule set aligned with intent.

A review is not a glance at a configuration export. It is a structured comparison between the approved flow matrix and the live rules. It asks whether each rule is needed, whether it is scoped tightly enough, and whether it creates a bypass. This note explains how to perform that comparison, what findings look like, and how to record the result.

The topic connects directly to [[22-Network-Segmentation]], which designs the boundary, and to the hands-on exercise in `PCI-DSS/Labs/Firewall-Rule-Review-Lab.md`.

## Historical background

Firewall reviews began as informal configuration checks. Network engineers looked for obviously dangerous rules such as a permit from any source to a sensitive port. As rule sets grew into thousands of lines, manual review became impractical. Tools emerged to parse configurations and simulate traffic.

Payment assessments elevated the practice. Assessors began asking for rule exports and comparing them to documented boundaries. A rule that contradicts the flow matrix became a finding. Today a documented, repeatable review is expected in a mature program.

## Core concepts

- Rule. An entry in a firewall policy that matches traffic and specifies an action.
- Match criteria. The fields a rule examines: source, destination, protocol, port, interface, and sometimes user identity.
- Action. Usually permit or deny, sometimes with logging.
- Order. Rules are evaluated top to bottom. The first match wins.
- Default deny. A final rule that blocks everything not explicitly permitted.
- Shadowing. A situation where an earlier rule makes a later rule unreachable.
- Overly broad rule. A rule that permits more traffic than the business needs.
- Orphan rule. A rule referencing an object or address that no longer exists.
- Flow matrix. The approved list of source, destination, service, reason, and approver.

> [!important]+ Specificity matters
>
> A rule that names a single source host and a single service is stronger than one that names a whole subnet and any port. Review quality is largely the practice of converting broad rules into specific ones.

## Anatomy of a rule

A rule has five parts that a reviewer examines in order.

1. Source. Where the traffic originates. Check whether it is a specific host, a defined group, or `any`.
2. Destination. Where the traffic goes. Check whether the target is inside the CDE.
3. Service. The protocol and port. Check whether it matches the application requirement.
4. Action. Permit, deny, or reject. Check whether logging is enabled.
5. Position. Where the rule sits relative to other rules. Check for shadowing.

A reviewer should also look at the rule's comment or description. A rule without a business justification is a candidate for removal. A rule whose comment does not match its behaviour is a red flag.

## Why the review matters for PCI DSS

The review supports two goals. First, it verifies segmentation. If out-of-scope networks can reach the CDE through a broad rule, the scope reduction claim fails. Second, it provides evidence. A dated review with findings and remediation records shows that the boundary is managed.

Review frequency should be defined in policy. Quarterly is a common baseline for CDE firewalls, with additional reviews after significant changes. A review performed only before an assessment is weaker evidence than a recurring program.

## Review methodology

A repeatable review follows eight steps.

1. Export the live configuration from every firewall at the CDE boundary. Record the export date and device version.
2. Obtain the approved flow matrix and the current network diagram.
3. Normalize rules into a common format if devices differ.
4. List every rule whose destination is a CDE asset or whose source is an out-of-scope zone.
5. Compare each rule to the flow matrix and mark it justified, overly broad, obsolete, or undocumented.
6. Check rule order for shadowing and check the default deny.
7. Check that deny rules log and that logs reach the collector.
8. Record findings, assign owners, and track remediation to closure.

```mermaid
flowchart TD
    A["Export live rules"] --> B["Obtain flow matrix"]
    B --> C["Normalize rule format"]
    C --> D["Filter CDE relevant rules"]
    D --> E["Compare to matrix"]
    E --> F{"Justified"}
    F -->|"Yes"| G["Keep and document"]
    F -->|"No"| H["Broad or obsolete"]
    H --> I["Open finding with owner"]
    I --> J["Change or remove rule"]
    J --> K["Verify and close"]
```

The diagram shows the review as a loop with a decision. Rules that are justified stay. Others become findings that lead to a change and a verification step.

## Worked rule review

Consider a simplified rule set for a fictional merchant. The export uses a vendor-neutral notation.

```text
10 permit corp_net -> cde_app tcp/443 business=order_support
20 permit any -> cde_db tcp/5432 business=legacy_reporting
30 permit mgmt_jump -> cde_app tcp/3389 business=patching
40 permit guest_wifi -> cde_app tcp/443 business=none
50 deny any -> cde_zone any business=default
```

Rule 10 is justified if the flow matrix lists corporate access to the application on HTTPS. Rule 20 is a serious problem because `any` source can reach the database. Rule 30 is acceptable if the management jump host is the only approved source and the port is limited. Rule 40 contradicts the design because guest wireless should never reach the CDE. Rule 50 is the default deny and is correct, but it comes after rule 40, so the guest permit takes effect.

The reviewer opens findings for rules 20 and 40. Rule 20 is replaced with a specific reporting host and a restricted port, or removed if the report is obsolete. Rule 40 is deleted. A post-change verification confirms that guest wireless can no longer connect.

## Command examples

Different platforms expose rules differently. The following commands illustrate collection on Linux and a network device. They are NOT_TESTED and use synthetic hosts.

```bash
# Illustrative only, NOT_TESTED.
# Linux host firewall rules with counters and line numbers.
sudo iptables -L -n -v --line-numbers

# Show NAT rules if the firewall also translates addresses.
sudo iptables -t nat -L -n -v
```

Purpose: display active rules with packet counters so unused rules can be identified. Prerequisites: Linux with iptables and appropriate privileges. Dependencies: none. Installation: use the operating system package manager. Execution: run with sudo in a lab. Expected output: chains with rule numbers, packet counters, sources, destinations, and targets. Error handling: a permission error means sudo is required; older systems may use nftables instead. Security considerations: review only systems you own. Limitations: counters reset on reboot, so a low count is not proof of long-term disuse. Testing method: add a synthetic rule in a lab and confirm it appears.

## Practical export parser

The following Python script reads a simplified rule export and flags rules with `any` as the source to a CDE destination. It is illustrative and NOT_TESTED.

```python
from pathlib import Path

# Synthetic firewall rule checker.
EXPORT = Path("synthetic_rules.txt")

for line in EXPORT.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) < 4:
        continue
    source, destination = parts[1], parts[3]
    if source.lower() == "any" and "cde" in destination.lower():
        print(f"BROAD {line}")
```

Purpose: find broad source rules that reach CDE destinations. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: whitespace-separated lines in the simplified form shown above. Execution: `python rule_check.py` with the export file present. Expected output: a `BROAD` line for each matching rule. Error handling: short lines are skipped. Security considerations: rule exports are sensitive architecture data. Limitations: the parser is format-specific and does not detect all bypass paths. Testing method: create a synthetic export with one broad rule and confirm it appears.

## Advanced rule analysis

Once the basic checks are done, deeper analysis finds subtler problems.

- Shadowing. A broad permit near the top of the list may make a specific deny below it unreachable. Simulate traffic for a few critical pairs to confirm the effective rule.
- Object drift. A group object named `corp_net` may have grown to include a branch network that should not reach the CDE. Review the group membership, not just the rule name.
- Implicit permits. Some platforms permit traffic between interfaces in the same security zone by default. Verify the intra-zone policy as well as inter-zone rules.
- Asymmetric paths. Return traffic may leave through a different firewall that lacks the corresponding state. Confirm that both directions traverse a controlled device.
- Management plane. Rules may not apply to traffic destined for the firewall itself. Check the device's own access control list.
- IPv6. A rule set that filters only IPv4 leaves an entire address family unmanaged.
- Time-based rules. A rule active only on certain days may be overlooked. Confirm the schedule matches the documented window.

Each of these checks should appear in the review procedure so it is performed consistently.

## A second worked example

A fictional service provider has a rule that permits its reporting subnet to reach the CDE database on the database port. The flow matrix lists reporting access to a read-only view, not to the database directly. The reviewer marks the rule overly broad.

The team investigates and finds that the reporting tool was migrated to an application programming interface two years ago. The rule is obsolete. They remove it and verify that reports still run through the approved interface. They also review other rules added by the same project and find two more that are no longer needed.

The review record notes the finding, the evidence that the interface replaced the direct path, the change record for removal, and the verification result. The assessor can follow the entire chain. This example shows why an outdated rule is more than clutter: it represents a path that no business process needs but an attacker could use.

## Tool comparison

| Approach | Strength | Limitation |
|---|---|---|
| Manual export review | Finds intent mismatches and undocumented rules | Slow on large rule sets |
| Vendor policy simulator | Tests effective paths precisely | Requires configuration import and licensing |
| Scripted parser | Repeatable checks for broad rules and formats | Needs maintenance as formats change |
| Continuous configuration monitoring | Detects drift immediately | Requires integration and alert review |

Use a combination. Automation handles repetitive checks; people handle judgement. The human reviewer asks whether a rule is needed, which no tool can decide without business context.

## Classifying findings

Findings fall into four classes.

- Justified. The rule matches the matrix and is tightly scoped. Keep it.
- Overly broad. The rule works but permits more than needed. Narrow it.
- Obsolete. The system or project is gone. Remove it.
- Undocumented. No matrix entry or business reason exists. Either document it or remove it.

Each finding needs an owner and a deadline. Overly broad and undocumented rules that reach the CDE deserve priority. Obsolete rules are low risk but should still be removed because they clutter the set.

## Evidence and remediation

The evidence pack contains the raw export, the normalized rule list, the flow matrix, the review record with classifications, the change records for fixes, and the post-change verification. Keep the original export even when it contains problems. It shows what the review found.

Remediation follows change control. A rule change affecting the CDE needs an approver and a test. Where possible, test the change in a lab that mirrors the firewall policy. After deployment, verify from the affected source zone that the intended traffic behaves correctly.

## Failure modes and limitations

- Reviewing only one firewall and missing a device that also enforces the boundary.
- Ignoring IPv6 rules.
- Trusting rule comments without checking behaviour.
- Failing to compare against the current matrix.
- Removing a rule without checking whether a business process depends on it.
- Treating a low packet counter as proof of disuse across reboots.
- Missing a bypass through a router, VPN, or cloud route.

A rule review covers firewall policy. It does not prove that the physical and logical topology matches the policy. Combine it with segmentation testing from [[31-Penetration-Testing-and-Segmentation-Testing]].

## Common mistakes

- Reviewing rules without the flow matrix.
- Leaving default permit at the end of a rule set.
- Allowing `any` source to a CDE destination.
- Forgetting to enable logging on deny rules.
- Ignoring shadowed rules.
- Keeping temporary rules after the incident ends.
- Failing to record who approved the review.

## Review checklist

Use a fixed checklist for every review.

1. Confirm the export came from the live device and record the date.
2. Confirm the flow matrix is the current approved version.
3. List rules whose source or destination touches a CDE zone.
4. Mark each rule justified, overly broad, obsolete, or undocumented.
5. Check group and object membership for drift.
6. Check rule order for shadowing.
7. Confirm an explicit default deny at the end of each policy.
8. Confirm deny rules log and logs reach the collector.
9. Check IPv6 policies and management plane rules.
10. Record findings with owners and deadlines.
11. Verify changes after deployment.
12. Archive the export, checklist, and verification.

A checklist turns review into a repeatable procedure. It also makes it possible for a different person to perform the next review consistently.

## Reporting the review

The review report should be short. State the devices reviewed, the export date, the number of rules examined, the number of findings by class, and the status of previous findings. List the critical findings first with their owners and deadlines. Include the verification results for changes already made.

Management reads the summary; assessors read the detail. Keep both in the same document with clear headings. Link each finding to the change record that resolved it.

## Governance and ownership

Assign a named owner for the firewall policy and a separate reviewer. The owner implements changes; the reviewer checks them. Where the same person must fill both roles, add a compensating review by a manager.

Maintain a calendar of reviews with dates and responsible people. Record the completion of each review even when no findings appear. A review history that shows regular activity is stronger evidence than a single thorough review before an assessment.

Link the review to the change management system. Every rule change should produce a change record that references the flow matrix entry. This link prevents undocumented additions.

## Case: an undocumented rule

A fictional merchant reviews its CDE firewall and finds a rule permitting a subnet named `legacy_reports` to reach the order database on the database port. No entry exists in the flow matrix. The reviewer opens an undocumented finding.

The network owner explains that a reporting tool was moved to a new subnet during a migration. The new tool uses an approved interface, so the direct rule is obsolete. The team removes the rule and verifies that reports still work. They also examine the group object and find that it contains addresses from a branch office, which would have widened the path further.

The review record captures the original export, the finding, the evidence that the interface replaced the direct path, the change record, and the verification result. The assessor can confirm that the rule no longer exists. The case shows why undocumented rules deserve removal rather than harmless classification.

## Common mistakes in detail

- Reviewing rules without the current flow matrix and network diagram.
- Trusting comments that no longer match behaviour.
- Ignoring group membership and object definitions.
- Forgetting to review rules on devices other than the main firewall.
- Leaving IPv6 policies unmanaged.
- Removing a rule without checking its business dependency.
- Failing to verify a change after deployment.
- Not recording who approved the review.

## Glossary and review principles

A policy is the complete rule set on a device. A rule is one entry. A match criterion is a field the rule examines. An action is permit or deny. Order decides which rule applies first. A group is a named collection of addresses. Shadowing occurs when an earlier rule prevents a later one from matching. An orphan references an object that no longer exists. A flow matrix states intended traffic. An export is a snapshot of the live policy.

Three principles guide every review. First, start from intent, not from the rule list. The flow matrix is the intent. Second, check the effective behaviour, not the comment. A rule named for one purpose may permit more. Third, close the loop. A finding without a change and a verification is only an observation.

Reviewers should also record what they did not check. If a device was unavailable or an export failed, note it. A silent omission can be mistaken for a clean result.

## Review questions with model answers

Why compare rules to the flow matrix instead of reading them alone? A rule may look harmless in isolation but contradict the approved design. The matrix supplies intent. Without it the reviewer can only guess.

Why are group definitions important? A rule that names a group permits everything in that group. A group that grows to include an untrusted subnet silently widens a permit. Review the group membership as carefully as the rule.

What is shadowing? An earlier rule that makes a later rule unreachable. If a broad permit precedes a deny, the deny never applies to the traffic the permit matches. Simulate critical traffic pairs to find it.

Why is a rule permitting any source to a database serious? It expands the attack surface to every host with network reachability. Even with application authentication, the path contradicts segmentation.

What should happen to an undocumented rule? Investigate it with the business owner. Either document it in the matrix or remove it. Do not keep it because it appears harmless.

Why keep the original export? It shows what existed before remediation. Deleting it removes proof that a problem was found and fixed.

Why verify after a change? The rule may not have deployed as intended, or a different device may still permit the flow. Verification turns a proposed fix into a closed finding.

## Study checklist

Confirm that you can describe the five parts of a rule, explain why order matters, define shadowing, and list the four finding classes. Name three checks beyond reading rule text: group membership, IPv6, and management plane. Explain why the original export is retained. State how a rule review supports a segmentation claim.

A final habit is worth forming. Whenever you add a rule, ask which matrix row it implements and who approved that row. If you cannot answer, pause the change. This single question prevents most undocumented rules.

## Final notes

A review is a snapshot, so record the exact export time and the device version. Two exports taken an hour apart can differ after an emergency change. Precision here prevents confusion later.

Rule reviews improve with history. Keep each cycle's export, classification table, and verification result in a dated folder. Compare cycles to see whether the same broad rules keep returning. Recurrence usually means the change process allows exceptions that the review later removes. Fix the process, not only the rule.

A mature team also reviews rules after an incident. An attacker who used an unexpected path may have exploited a rule nobody questioned. Add that path to the next review checklist. The incident then improves the control rather than only the response.

## Summary

A firewall rule review compares live rules to the approved flow matrix. Look for broad permits, obsolete rules, undocumented entries, and shadowing. Record findings, remediate through change control, verify, and keep all exports as evidence.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-125B, Secure Virtual Network Configuration](https://csrc.nist.gov/pubs/sp/800/125/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC information supplements](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Netfilter iptables documentation](https://www.netfilter.org/documentation/) — Netfilter Project. Accessed 2026-11-27.
- [CISA Network Segmentation guidance](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
