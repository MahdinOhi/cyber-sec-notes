---
title: Segmentation Plan Lab
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - lab
  - segmentation
  - flow-matrix
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-41 Rev. 1
---

# Segmentation Plan Lab

> [!info]+ Key idea
>
> In this lab you build a segmentation plan for a fictional cardholder data environment. You write a flow matrix, design zones, define firewall rules, and create a segmentation test plan that could be used to verify the boundary.

> [!warning]+ Copyright and scope note
>
> This lab explains PCI DSS concepts in original words. It does not reproduce standard text. Consult official PCI SSC documents for exact requirements.

## Lab Title

Segmentation Plan Lab: designing and documenting isolation controls for a payment environment.

## Objective

By the end of this lab you will be able to write a flow matrix, translate it into a layered zone design, produce a rule set with default deny, identify bypass paths, and define a segmentation test. The lab reinforces [[22-Network-Segmentation]] and prepares you for [[31-Penetration-Testing-and-Segmentation-Testing]].

## Difficulty

Advanced. The exercise requires careful reasoning about traffic paths and the ability to spot unintended routes.

## Estimated Duration

Two to four hours. Design work takes about two hours. The test plan and review take the rest.

## Required Knowledge

- Network zones, firewalls, and access control lists.
- The idea of default deny and least privilege.
- Familiarity with the cardholder data environment concept.
- Ability to read a Mermaid flowchart.

## Prerequisites

- A text editor and a spreadsheet or CSV editor.
- No access to live network devices.
- Permission to model only synthetic addresses and host names.

## Environment Setup

Create a folder named `segmentation-plan-lab`. Create three files: `flow-matrix.csv`, `rules.txt`, and `test-plan.md`. Work offline. Do not connect to any real network device. Use private documentation addresses from the 192.168.0.0 and 10.0.0.0 ranges that you invent for the exercise.

## Tools

- A Markdown editor.
- A spreadsheet or text editor for CSV.
- Optional: a Mermaid renderer for the zone diagram.
- Optional: Python 3.9 or newer for a consistency check.

No firewall, scanner, or packet tool is required.

## Dataset or Sample Configuration

The fictional company has several zones.

- Internet. Untrusted.
- DMZ. Public web servers, 192.168.10.0/24.
- Corporate. Employee workstations, 192.168.20.0/24.
- CDE application. Payment services, 10.0.10.0/24.
- CDE data. Database and token service, 10.0.20.0/24.
- Management. Jump host and monitoring, 10.0.30.0/24.
- Guest wireless. 192.168.50.0/24, routed to the internet only.
- Vendor. A support tunnel that terminates at a gateway in the management zone.

Known requirements: the DMZ sends token requests to the CDE application zone on HTTPS. Corporate users reach an order support interface in the CDE application zone on HTTPS. Administrators use the jump host to reach management ports on CDE devices. The CDE application zone reaches the database zone on the database port. Guest wireless has no CDE access. The vendor reaches only the application zone on HTTPS during approved windows.

### Things to notice in the dataset

The vendor tunnel terminates at a gateway in the management zone. That choice is deliberate. If the tunnel terminated inside the CDE application zone, the vendor would have reachability that bypasses the CDE firewall. Record this as one of your bypass paths.

The matrix does not include a flow from the CDE application zone to the internet. Deny that direction unless a business need is documented. Outbound restrictions are part of a segmentation plan even though they receive less attention than inbound rules.

The guest wireless range is separate from the corporate range. In a real environment a temporary bridge can connect them. When you write the test plan, include a check that looks for a bridge or route between these ranges. A connection test from a guest client to the CDE is not enough if the guest network can first reach corporate and then the CDE through a rule.

## Step-by-Step Procedure

1. Draw a zone diagram with Mermaid. Use quoted node labels and no semicolons.
2. Fill `flow-matrix.csv` with columns `source,destination,service,reason,approver`. Add every approved flow and nothing else.
3. Identify at least three bypass paths that the design must prevent. Examples: guest wireless bridging, vendor tunnel terminating in the CDE data zone, and a cloud peering route.
4. Write rules in `rules.txt` using the simplified format from the course. End each policy with an explicit deny and logging.
5. Apply specificity: replace any `any` source with a named zone or host where possible.
6. Write `test-plan.md` with sources, targets, methods, schedule, contacts, stop conditions, and evidence handling.
7. Describe how a failed test would be remediated and retested.
8. Explain which out-of-scope systems become in scope if the vendor tunnel is moved into the CDE data zone.

## Commands and Code

Use the following Python helper to check that every rule destination matches a matrix entry. It is illustrative and NOT_TESTED.

```python
import csv
from pathlib import Path

MATRIX = Path("flow-matrix.csv")
RULES = Path("rules.txt")

with MATRIX.open(newline="", encoding="utf-8") as handle:
    approved = {(r["source"], r["destination"], r["service"])
                for r in csv.DictReader(handle)}

for line in RULES.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) < 4 or parts[0].startswith("#"):
        continue
    key = (parts[1], parts[3], parts[4] if len(parts) > 4 else "any")
    if key not in approved:
        print(f"UNMATCHED {line}")
```

Purpose: find rules with no matching flow matrix entry. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Execution: run `python check_matrix.py` in the lab folder. Expected output: one `UNMATCHED` line per rule not in the matrix. Error handling: short lines are skipped. Security considerations: keep the files local. Limitations: the helper compares text keys and does not understand network address containment. Testing method: add one synthetic rule with no matrix entry and confirm it prints.

## Expected Results

A good flow matrix contains about seven approved flows. The rule set permits exactly those flows and denies everything else. No rule uses `any` as a source for a CDE destination. The default deny is present and logs.

The zone diagram shows a single control point between each source zone and the CDE. The management zone has a jump host and no direct user access. Guest wireless has a route only to the internet. The vendor gateway sits in the management zone and enforces a time window.

The test plan names at least four source zones and four target types. It includes a method for reviewing firewall configuration, not only connection attempts. It defines a stop condition and a named contact.

### Sample expected test outcomes

From the corporate zone, the order support interface on HTTPS is reachable. The database port is not reachable. From the DMZ, only the token request interface on the application zone is reachable. From guest wireless, no CDE address is reachable. From the vendor gateway, only the application zone on HTTPS is reachable, and only during the documented window. From the management jump host, administrative ports on the CDE devices are reachable.

If any of these outcomes differ in your plan, explain why. An expected outcome that contradicts the zone design usually means a rule is missing or a bypass path was overlooked. Writing expected outcomes before the test is the habit that makes unexpected successes visible.

## Technical Explanation

### Why the plan is written in this order

Segmentation reduces scope only when the boundary is real. A flow matrix states the intended policy before any device is configured. Translating that matrix into rules with default deny makes the policy enforceable. Each rule should be traceable to a row in the matrix. A rule with no row is either an error or an undocumented change.

Specificity is a security property. A rule that permits a whole subnet when one host is needed creates an unnecessary path. Over time, group objects grow and broad rules become broader. A review that checks group membership as well as rule text catches this drift.

Bypass paths are the main failure mode. A guest network bridged to corporate, a vendor tunnel terminated in the wrong zone, or a cloud peering route can all avoid the intended firewall. Segmentation testing must start from each of these sources, not only from the corporate network.

### Test plan reasoning

A connection test alone cannot prove segmentation. A host may be blocked by the firewall but reachable through a different route that the test did not exercise. Include a configuration review in the test plan. Ask the tester to trace the route from each source to the target using routing tables and firewall exports. Compare the observed path to the designed path.

Document the expected result for every test before running it. An unexpected success is easier to recognize when the expected result is written down. Record the source address, target address, protocol, date, and result. Keep failed results with the passing ones so the remediation history is visible.

### Validation connection

Segmentation supports a scope claim, and scope helps determine which requirements apply. A merchant that isolates all card handling into a small CDE may qualify for a simpler validation path. Validation method depends on entity role, applicable requirements, and the level confirmed by the acquiring bank. The segmentation plan you wrote is evidence for the scope claim, not a substitute for validation.

## Verification

Verify your design with four checks.

1. Every rule has a matching matrix row.
2. Every matrix row has at least one rule.
3. The last rule in every policy is a logged deny.
4. Every bypass path you listed is covered by a test in `test-plan.md`.

Ask a partner to read the matrix and the rules and identify any permitted traffic that seems unnecessary. If they find one, decide whether to document it or remove it.

### Evidence to keep

Store the flow matrix, the zone diagram, the rule set, the helper output, the test plan, and your written justifications together. Record the date you created each file. In a real program these artifacts support the segmentation claim during assessment. A plan without a date or an owner is difficult to defend.

Note which parts of the plan would need updating after a change. A new payment channel adds a flow. A new vendor adds a source zone. A cloud migration changes the enforcement point. Listing these triggers in the plan makes maintenance predictable.

## Troubleshooting

- If the Python helper reports many unmatched rules, confirm the column order matches the simplified rule format.
- If the zone diagram is hard to read, split it into an access diagram and a management diagram.
- If a bypass path seems too abstract, describe it as a concrete source and target pair.
- If you cannot decide whether a flow is needed, leave it out. Default deny is safer.

## Security Considerations

This lab uses synthetic addresses only. Do not apply the plan to a real firewall. Do not scan real networks. Do not use production host names or addresses in the artifacts. Treat the plan as a design exercise, not an approved configuration.

## Cleanup

Archive or delete the lab folder when finished. If you published a diagram to an online editor, remove it. Do not copy the draft rules into a production change record.

## Review Questions

Answer each question in your own words. The questions test design reasoning rather than recall of specific addresses.

1. Why is the flow matrix written before the rules?
2. What is the risk of a rule with `any` as the source?
3. Name three bypass paths and how the test plan detects them.
4. Why does the vendor gateway sit in the management zone?
5. What happens to scope if the vendor tunnel terminates inside the CDE data zone?
6. Why should outbound traffic from the CDE be restricted?
7. What evidence would you keep to show that segmentation is enforced over time?

### Model answers

The matrix is written first because it states intent. Rules implement intent, and a rule without an approved intent is either an error or an undocumented change.

A rule with any as the source permits every host that can reach the destination. It widens the path far beyond the business need and makes a scope claim hard to defend.

Three bypass paths are a guest bridge into the corporate network, a vendor tunnel terminating inside the CDE, and a cloud peering route that avoids the firewall. The test plan covers them by starting from each source and by reviewing configuration.

The vendor gateway sits in the management zone so the tunnel terminates at a controlled point. The CDE firewall still decides what the vendor may reach.

Moving the tunnel into the CDE data zone makes the vendor connection a direct path to protected data. It changes scope and increases the risk substantially.

Outbound restrictions limit where a compromised CDE system can send data. They also reduce the chance of command and control traffic leaving the environment.

Keep the flow matrix, diagrams, rule exports, test plans, test results, change records, and review dates together. A history of tests shows that enforcement is continuous rather than a one-time event.

### Closing reflection

Segmentation is a claim about reachability, and reachability changes. A new rule, a new route, or a new tunnel can invalidate a plan that was correct last quarter. The habit that keeps the plan valid is a change trigger: every network change asks whether the flow matrix needs an update. If the answer is yes, the diagram, the rules, and the test plan all follow.

The lab also shows why documentation is a security control. A tester who knows the intended paths can spot an unexpected one quickly. A tester without the matrix can only report what they happened to find. Writing intent down is therefore not bureaucracy; it is the foundation of verification.

### Optional diagram extension

Add a state diagram to `test-plan.md` showing the three states of a flow request: proposed, approved, and implemented. Add a transition for rejected. Explain who is authorized to make each transition. This reinforces the idea that rules should follow an approval path rather than appearing directly on a device. Use quoted node labels and avoid semicolons in the diagram text. Label each transition with the role that may perform it. This small diagram becomes a useful reminder that a rule on a device is the end of a process, not the start. Keep the diagram with the flow matrix and the test plan so the approval path is visible alongside the technical design.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-125B, Secure Virtual Network Configuration](https://csrc.nist.gov/pubs/sp/800/125/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC information supplements](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Mermaid documentation](https://mermaid.js.org/) — Mermaid Project. Accessed 2026-11-27.
