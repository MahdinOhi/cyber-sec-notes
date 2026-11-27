---
title: Requirement 1 — Network Security Controls
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-1
  - firewalls
  - segmentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 1 — Network Security Controls

Requirement 1 is the first line of defense for the cardholder data environment. It asks the organization to define a network boundary and to control traffic across that boundary. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Requirement language and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Network security controls turn a diagram into an enforced boundary. Every path into the payment environment must be intentional, documented, justified, and tested.

## Objective

The objective is to install and maintain network security controls that protect the cardholder data environment. The controls must cover traffic entering and leaving the environment, must reflect a documented architecture, and must be reviewed over time. A device that is installed once and never maintained does not meet the objective.

The requirement also expects the organization to know its own network. A current diagram and a data flow diagram are part of the evidence. They show where account data lives and how it moves. Without them, a firewall rule cannot be judged as appropriate or excessive.

Maintenance is as important as installation. Business needs change, applications are replaced, and new services are added. A boundary that was correct last year may have gaps today. The organization should treat the network controls as a managed service with an owner, a change process, and a review schedule.

## Risk addressed

An uncontrolled network path lets an attacker reach payment systems from anywhere. Common attack paths include an exposed remote desktop service, a shared corporate network with no segmentation, a misconfigured cloud security group, a forgotten virtual private network account, and a rule added for a project that was never removed. Once inside, an attacker can move toward stored account data, install malicious software, or copy logs that contain sensitive values.

The risk is amplified by trust. Many environments assume that anything inside the boundary is safe. If a workstation in the corporate network can reach a payment database because both are internal, a phishing email on that workstation becomes a payment breach. Network controls reduce that blast radius.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Document the network architecture. Keep a diagram that shows the payment environment, the systems inside it, and the paths to other networks. Keep a data flow diagram that shows how account data moves.

Control traffic at every boundary. Install firewalls, routers, or equivalent controls where traffic crosses into or out of the environment. Default to denying traffic that is not needed. Allow only services with a documented purpose.

Justify each rule. A rule should state why it exists, who requested it, and when it was last reviewed. A rule that allows all traffic from a broad range is hard to justify.

Protect wireless access. Separate wireless networks used for payment from guest and corporate wireless. Apply strong authentication and encryption to the payment wireless network.

Review controls periodically. Examine rules and architecture on a defined cycle and after significant changes. Remove rules that no longer serve a purpose. Record the review.

Test the boundary. Confirm from outside that unintended paths are blocked and that intended paths work as expected. Include segmentation testing where the design relies on separation.

## Technical components and interactions

```mermaid
flowchart TD
  A["Internet"] --> B["Perimeter firewall"]
  B --> C["DMZ"]
  C --> D["Internal firewall"]
  D --> E["Payment application zone"]
  D --> F["Database zone"]
  E --> F
  G["Corporate users"] --> H["Corporate firewall"]
  H --> D
  I["Guest wireless"] --> J["Wireless controller"]
  J --> B
```

The diagram shows layered controls. The perimeter firewall filters traffic from the internet. A demilitarized zone, shortened to DMZ, hosts services that must be externally reachable. An internal firewall controls access to the payment application and database zones. Corporate users reach the environment through a separate firewall. Guest wireless is kept on a separate path. Each layer reduces the paths an attacker can take.

The important detail is the set of rules on each device. A layered design with an allow-all rule at any layer is not layered. Rules should be specific about source, destination, protocol, and port. Broad any-to-any rules should be rare and justified.

Cloud environments use security groups, network access control lists, route tables, and web application firewalls. These are equivalent control points. The same principles apply. The organization must show the rules, justify them, and test them. A cloud provider's default setting is not a substitute for an intentional rule.

## Implementation guidance

1. Draw the current network before changing it. Include every path that reaches the payment environment.
2. List the services that legitimately need to cross the boundary. For each, record the source, destination, port, and business owner.
3. Implement deny-by-default rules. Add only the documented services.
4. Remove direct internet access to payment systems. Place public-facing services in a DMZ and mediate access.
5. Separate payment wireless from guest and corporate wireless. Use strong authentication.
6. Create a rule register with fields for rule ID, purpose, owner, creation date, and last review.
7. Schedule periodic reviews and link them to tickets. Remove rules whose purpose can no longer be stated.
8. Test the boundary from an untrusted network after changes and on a defined cycle.
9. Keep results as evidence with dates and the tester's name.

Implementation often reveals political problems. A rule may exist because a senior manager needed access years ago. Removing it requires a conversation, not only a command. Approach this by collecting facts. Show who uses the rule, when it was last used, and what risk it creates. Most unnecessary rules are removed once the evidence is visible.

## Building and maintaining the rule register

A rule register is the bridge between a technical configuration and a business justification. It should contain one row per rule or per group of rules that share a purpose. Useful columns include a unique identifier, source, destination, service, protocol, purpose, requester, approver, creation date, last review date, and next review date. A column for the change ticket that introduced the rule makes the record traceable.

The register is useful only if it matches the devices. Generate it from the devices where possible. A manual register that is updated only before an assessment will drift. Export rules on a schedule and compare them with the register. Investigate any rule in the export that is not in the register, because it was added outside the process. Investigate any register entry that is not in the export, because the rule may have been removed without cleanup.

Review should answer three questions. Is the rule still needed? Is it as narrow as it can be? Does it still match the diagram? A rule whose purpose cannot be explained by the owner should be scheduled for removal. A rule that was narrow when created but now allows a whole subnet should be narrowed again. A rule that contradicts the diagram means one of the two is wrong.

Record review results with dates and names. A column stating approved with no date and no reviewer is weak evidence. A dated entry with a short note such as confirmed used for nightly report transfer on a specific date is strong.

## Wireless and remote access

Wireless networks create paths that are easy to overlook. A guest wireless network may be intended only for internet access, but a misconfigured router can route it into the payment zone. A corporate wireless network may allow a personal device to reach internal systems. A payment terminal using wireless needs its own controlled network with strong authentication and encryption.

Design wireless with separate service set identifiers and separate network segments. Apply enterprise authentication rather than a shared pre-shared key where the devices support it. Keep guest traffic on an internet-only path. Test from a guest device that unauthorized destinations are unreachable. Keep the wireless controller configuration as evidence.

Remote access deserves the same attention. A virtual private network account that grants broad access turns a stolen credential into a network foothold. Limit remote access to the minimum required, require strong authentication, and log sessions. Remove accounts when contractors finish. A jump host that is the only path into the payment zone gives a single place to control and monitor access.

## Cloud-specific implementation

Cloud networks are configured in software, which makes them easier to audit and easier to change incorrectly. Security groups act as virtual firewalls on network interfaces. Network access control lists act at the subnet level. Route tables decide where traffic can go. A public subnet with a route to the internet and a broad security group can expose a payment application in minutes.

A cloud implementation should keep diagrams in sync with code. Infrastructure as code gives a single source of truth, but only if changes go through it. Manual changes in the console create drift. A periodic check that compares console state with the code repository finds those changes. Many cloud platforms provide configuration history that can support an assessment.

Cloud controls also have a shared responsibility boundary. The provider protects the physical infrastructure and offers security features. The customer configures them. A provider attestation does not prove that a specific security group is correct. The customer still provides the rule justification and the test result.

## Relevant systems

The systems involved include perimeter firewalls, internal firewalls, routers, layer three switches, wireless controllers, virtual private network gateways, cloud security groups, network access control lists, bastion hosts, and the management platforms that administer them. Host-based firewalls on payment servers are also part of the control set.

Supporting systems include the network diagram repository, the change ticket system, the rule register, and the log platform that records rule changes. If a network device is managed by a service provider, the contract and the provider's evidence become part of the picture. The organization still owns the rule justification.

## Evidence to collect

Useful evidence includes a current network diagram, a data flow diagram, firewall configuration exports, a rule register with justifications and review dates, change tickets that authorized rule changes, wireless configuration exports, segmentation test results, and a record of periodic reviews.

Evidence should cover every boundary, not only the internet edge. A common gap is a well-documented perimeter and an undocumented path between the corporate network and the payment zone. Include internal firewalls and cloud controls in the sample.

## How testing works conceptually

An assessor examines diagrams and rules, interviews the network owner, and tests paths. The assessor may connect from an untrusted network and attempt to reach payment systems. The assessor may review a sample of rules and ask for the justification behind each. Exact testing procedure identifiers are not reproduced here.

A useful internal test mirrors those actions. Pick a host outside the environment and try to reach a payment database port. Pick a rule from the register and verify that the device still contains it. Pick a wireless network and confirm that it cannot reach the payment zone. Record each result with a date.

## Common findings

Common findings include an outdated network diagram, rules with no business justification, allow-all rules at the bottom of a rule set, direct internet access to payment systems, guest wireless that can reach the payment zone, a rule review that exists only as a signature on a spreadsheet, and segmentation that was tested once several years ago.

Another frequent finding is a shadow rule added during an incident and never removed. A third is a cloud security group that allows a broad range because a deployment template copied it from a development environment.

## Remediation

Remediation follows the finding. Update diagrams first so that everyone works from the same picture. Rewrite or remove unjustified rules. Close direct paths from the internet. Split wireless networks and apply authentication. Add a justification and owner to every rule. Schedule the review and record the result. Re-test the boundary after changes and keep the output.

Where a rule is genuinely needed but broad, narrow it. Replace a whole subnet with a single host. Replace an any-port rule with the specific protocol. Add logging on the rule so that usage can be reviewed. Broad rules become acceptable only when the business need and the compensating monitoring are documented.

## Practical example: reviewing a synthetic rule set

Purpose: flag broad or undocumented firewall rules in a synthetic CSV. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. The data is invented.

```python
import csv
import io

RULES = """id,source,destination,port,justification,reviewed
1,any,any,any,none,no
2,10.0.0.0/24,10.1.0.10,443,gateway reporting,yes
3,192.168.0.0/16,10.1.0.20,3389,none,no
"""

def review(rows):
    for rule in csv.DictReader(io.StringIO(rows)):
        problems = []
        if rule["source"] == "any" or rule["destination"] == "any":
            problems.append("broad scope")
        if rule["port"] == "any":
            problems.append("all ports")
        if rule["justification"] in ("none", ""):
            problems.append("no justification")
        if rule["reviewed"] != "yes":
            problems.append("review missing")
        if problems:
            print(f"rule {rule['id']}: {', '.join(problems)}")

if __name__ == "__main__":
    review(RULES)
```

Explanation: the script reads each rule and checks for broad scope, all ports, a missing justification, and a missing review. It prints only rules with problems. A clean rule produces no line. In a real program the CSV would be generated from a firewall export and the review field would come from the rule register.

Execution: save as `rule_review.py` and run `python rule_review.py`. Expected output format: one line per problem rule with a list of flags. Error handling: a malformed CSV would raise an error, so a production version should validate columns. Security considerations: the script uses invented addresses and does not contact any device. Limitations: the checks are simple and do not understand application protocols or stateful rules. Testing method: add a synthetic rule with a specific source, port, justification, and review and confirm that it produces no line. Code validation status: NOT_TESTED.

## Operational considerations

Network controls fail through drift more often than through a single bad decision. Drift happens when a temporary rule becomes permanent, when a device is replaced and its rules are copied forward, or when a cloud template is changed by one team and deployed by another. A monthly automated rule export with a diff against the previous month turns drift into a visible event. A small amount of automation gives more assurance than a large annual review.

Documentation should live close to the work. A rule register stored in a separate system from the change tickets will fall out of sync. Link the two. When a change ticket is closed, require the register entry to be updated as part of the workflow. The same applies to network diagrams. A diagram stored as an image in an old email is useless. Store it in a version-controlled repository and require an update for architecture changes.

## Architecture patterns and failure modes

Three patterns appear in most payment environments. The first is a single protected zone. All payment systems sit behind one firewall with strict inbound and outbound rules. This is simple to understand and easy to test. Its weakness is that a compromise inside the zone can reach every payment system.

The second pattern is a DMZ plus an internal zone. Public-facing services sit in the DMZ and connect to application systems through a second firewall. Databases sit in a third zone. A compromise of a web server does not directly reach the database. This pattern is common for e-commerce and gives better containment. Its weakness is complexity. More boundaries mean more rules to maintain.

The third pattern is microsegmentation. Workloads are separated at the host or hypervisor level, and communication is allowed only between specific services. This works well in cloud and container environments. Its weakness is operational overhead and the difficulty of drawing a diagram that engineers can understand.

Failure modes cut across all three. A default allow rule defeats the design. A management interface exposed to a user network gives an attacker a path around the data rules. A monitoring system with broad read credentials can reach everything. A backup network that bypasses the firewall moves data outside the boundary. A temporary rule added during an outage becomes permanent. Each failure mode is found by comparing the intended design with the actual configuration and traffic.

## Limitations and trade-offs

Strict boundaries can slow legitimate work. A developer who needs a new connection may wait for approval. The right response is a documented expedited path with security review, not a broad permanent rule. Measure how often exceptions occur. Frequent exceptions suggest that the architecture does not match the way the business works.

Segmentation also has limits. It reduces paths but does not protect against a compromised administrator who legitimately has access. That is why access control, authentication, and logging are separate requirements. A segmented network with shared passwords is not secure.

A final point about evidence: a technology-neutral standard cannot depend on a specific vendor interface. An organization that uses an unusual control should describe the outcome it achieves and show the same three things as any other design: an intended state, an enforced state, and a test that compares them. That pattern is recognizable to an assessor regardless of the product names.

This note does not quote the normative requirement or testing procedures. It describes common technologies such as firewalls, DMZs, and wireless controllers as examples. The standard is technology neutral, so an equivalent control that achieves the same outcome can be valid. An assessor judges the result against the outcome, not against the product names used here. The review frequency mentioned in the implementation steps is a practice suggestion, not a quoted interval. Confirm expected frequency in the current standard and with the managing program. A device that enforces a boundary in a way the team cannot explain is unlikely to survive a careful review, even when the configuration looks correct.

## Questions readers often ask

Does a firewall alone satisfy the requirement? No. The device must be configured with appropriate rules, documented, reviewed, and tested. An unconfigured firewall provides no control.

Must every internal path be blocked? No. Legitimate paths must exist. The requirement is that each path is intentional, justified, and controlled. A path used by the payment gateway is expected. A path from every corporate workstation is not.

How often should rules be reviewed? The current standard and program rules define the expectation. Many organizations review on a defined cycle and after any significant change. Record the schedule and follow it.

Does cloud security count as network security control? Yes, when it enforces the boundary and is documented and tested. The organization must show the configuration, not only state that the provider is secure.

What is the difference between this requirement and segmentation testing? This requirement covers the controls and their maintenance. Testing confirms that the intended boundary actually holds. Both are needed.

## A short case study

A fictional merchant processes online orders from a pair of web servers in a cloud environment. The servers sit in a public subnet. A database sits in a private subnet. A security group allows the web servers to reach the database on one port. Administrators reach the environment through a jump host in a separate account. Corporate users have no direct route to the private subnet. Guest wireless is on a separate internet-only network.

The team reviews the rules before an assessment. It finds one rule that allows any host in a broad address range to reach the database on several ports. The rule was added during a migration two years earlier. Nobody can name the system that uses it. The team checks flow logs and sees only a handful of connections from one host. It narrows the rule to that host and the single required port, records the justification, and re-tests from an outside address. The segmentation test now shows that the corporate network cannot reach the database.

The case shows the value of evidence over assumption. The diagram looked correct. The rule told a different story. Flow logs resolved the ambiguity. The fix was small because the team had a register and an owner. Without those, the rule would still be there.

## Related requirements and notes

Requirement 2 addresses secure configuration of the devices themselves. Requirement 7 restricts who can reach systems. Requirement 10 records access and changes. Requirement 11 tests the environment. See also [[05-Scope-and-Applicability]], [[22-Network-Segmentation]], [[33-Firewall-Rule-Review]], and [[10-Requirement-2-Secure-Configurations]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-41 Revision 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CISA Network Segmentation Guidance](https://www.cisa.gov/resources-tools/resources/network-segmentation-and-isolation) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC FAQs](https://www.pcisecuritystandards.org/faqs/) — PCI Security Standards Council. Accessed 2026-11-27.
