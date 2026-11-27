---
title: Firewall Rule Review Lab
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - lab
  - firewall
  - rule-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-41 Rev. 1
---

# Firewall Rule Review Lab

> [!info]+ Key idea
>
> In this lab you review a synthetic firewall rule set protecting a cardholder data environment. You classify each rule, find broad and obsolete entries, propose fixes, and document the review as assessment evidence.

> [!warning]+ Copyright and scope note
>
> This lab explains PCI DSS concepts in original words. It does not reproduce standard text. Consult official PCI SSC documents for exact requirements.

## Lab Title

Firewall Rule Review Lab: finding and fixing unsafe rules at a CDE boundary.

## Objective

By the end of this lab you will be able to read a rule set, compare it to a flow matrix, classify findings as justified, overly broad, obsolete, or undocumented, and produce a review record with owners and verification steps. The lab applies [[33-Firewall-Rule-Review]] in a safe offline setting.

## Difficulty

Advanced. The exercise requires careful attention to rule order, object definitions, and business context.

## Estimated Duration

Two to three hours. Rule analysis takes about ninety minutes. Documentation and review take the remainder.

## Required Knowledge

- Firewall rule structure: source, destination, service, action, and order.
- Default deny and least privilege.
- The cardholder data environment boundary concept.
- Basic CSV and text file editing.

## Prerequisites

- A text editor.
- No access to a live firewall.
- Permission to use only synthetic rules and addresses.

## Environment Setup

Create a folder named `firewall-review-lab`. Create `rules.txt`, `matrix.csv`, and `review.md`. Work entirely offline. Do not connect to a device or copy a real configuration export into the lab.

## Tools

- A Markdown editor.
- A spreadsheet or text editor for CSV.
- Optional: Python 3.9 or newer for a parsing helper.
- Optional: a Mermaid renderer for a before and after flow sketch.

## Dataset or Sample Configuration

The synthetic rule set for a fictional merchant follows. All addresses are invented.

```text
10 permit corp_net -> cde_app tcp/443 business=order_support
20 permit any -> cde_db tcp/5432 business=legacy_reporting
30 permit mgmt_jump -> cde_app tcp/3389 business=patching
40 permit guest_wifi -> cde_app tcp/443 business=none
50 permit vendor_gw -> cde_app tcp/443 business=support_window
60 permit corp_net -> cde_db tcp/5432 business=analytics
70 deny any -> cde_zone any business=default_log
```

Group definitions for the lab:

- `corp_net` contains 192.168.20.0/24 and, unexpectedly, 192.168.50.0/24.
- `guest_wifi` contains 192.168.50.0/24.
- `vendor_gw` is a single host in the management zone.
- `mgmt_jump` is a single host in the management zone.
- `cde_app` is 10.0.10.0/24.
- `cde_db` is 10.0.20.0/24.

The approved flow matrix contains: corporate to application on HTTPS for order support, management jump to application on remote desktop for patching, vendor gateway to application on HTTPS during a window, application to database on the database port for order lookup, and application to log collector on syslog over TLS.

### Reading the rules carefully

Before classifying rules, write down what each one actually permits. Rule 10 appears to allow corporate users to reach the application on HTTPS. Because the corporate group contains the guest subnet, it also allows guest clients to reach that service. Rule 20 allows any source to the database port. Rule 40 allows guest wireless to the application explicitly. Rule 60 allows corporate users to the database.

Notice that rules 20 and 60 both reach the database. Rule 20 is broader and appears earlier, so it makes rule 60 redundant. This is a shadowing relationship. A reviewer who removes rule 60 but leaves rule 20 has not improved security at all.

Write your classification before reading the expected results. If your answer differs, decide which reasoning is stronger rather than simply copying the expected answer.

## Step-by-Step Procedure

1. Read every rule and write a one-line description of what it actually permits.
2. Compare each rule to the approved matrix. Mark it justified, overly broad, obsolete, or undocumented.
3. Inspect the group definitions. Note that `corp_net` contains the guest subnet.
4. Check rule order. Determine which rule controls guest traffic to the application zone.
5. Identify the rule that allows any source to reach the database.
6. Decide what to do with the analytics rule that has no matrix entry.
7. Propose a corrected rule set with a default deny at the end.
8. Write `review.md` with the export date, devices reviewed, findings, owners, deadlines, and verification method.
9. Describe how you would verify the change from a lab source host.
10. Explain which findings an assessor would consider most serious and why.

## Commands and Code

Use this Python helper to flag broad source rules. It is illustrative and NOT_TESTED.

```python
from pathlib import Path

RULES = Path("rules.txt")

for line in RULES.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) < 4:
        continue
    source, destination = parts[1], parts[3]
    if source.lower() == "any" and "cde" in destination.lower():
        print(f"BROAD {line}")
    if source.lower() == "corp_net" and "50." in line:
        print("CHECK_GROUP corporate object includes guest range")
```

Purpose: surface broad rules and suspicious group membership. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Execution: run `python rule_check.py` in the lab folder. Expected output: a `BROAD` line for rule 20 and a group warning when the guest range appears. Error handling: short lines are skipped. Security considerations: keep the export local. Limitations: the script is format-specific and cannot prove traffic flow. Testing method: remove the guest subnet from the group definition and confirm the group warning disappears.

## Expected Results

Rule 10 is justified in intent but overly broad because `corp_net` includes the guest subnet. The finding should require narrowing the group. Rule 20 is critically broad because any source can reach the database. Rule 30 is justified if the jump host is the only approved source. Rule 40 contradicts the design and should be removed. Rule 50 is justified with a time window. Rule 60 is undocumented and should be removed or added to the matrix after approval. Rule 70 is correct but should explicitly log.

A corrected rule set removes rules 20, 40, and 60, narrows `corp_net`, and keeps the justified rules with logging on deny. Every remaining rule has a matrix row.

### A sample corrected rule set

```text
10 permit corp_net -> cde_app tcp/443 business=order_support
20 permit mgmt_jump -> cde_app tcp/3389 business=patching
30 permit vendor_gw -> cde_app tcp/443 business=support_window
40 permit cde_app -> cde_db tcp/5432 business=order_lookup
50 permit cde_app -> log_collector tcp/514 business=audit
60 deny any -> cde_zone any business=default_log
```

Notice that the corrected set includes flows that were missing from the original export, such as application to database and application to log collector. A review should confirm that required flows are present as well as that unwanted flows are absent. Removing too much can break payment processing.

The order of rules in the corrected set matters less than the absence of overlap, but keeping specific rules before the deny is a good habit. The final rule logs denied traffic so the log platform can record attempted access.

## Technical Explanation

Rule order determines effective behaviour. Because the guest rule appears before the default deny, guest traffic to the application zone is permitted. A reviewer who reads only the deny rule would miss this. Group definitions determine scope as much as rule text. A group that contains an unexpected subnet silently widens a permit.

Broad rules that reach a database are the most serious finding. They allow any source with network reachability to attempt a connection. Even if authentication protects the database, the rule expands the attack surface and contradicts the boundary claim.

Undocumented rules are not automatically dangerous, but they indicate a gap between the matrix and reality. Either the matrix is wrong or the rule is wrong. Resolve it with the business owner rather than guessing.

### Why the review is evidence

A review record is useful to an assessor only if it connects observation to action. The raw export shows what existed. The classification shows what the reviewer thought. The change record shows what was fixed. The verification shows that the fix worked. Missing any one of these weakens the evidence.

Keep the failed export. Some teams delete it after remediation because it contains unsafe rules. That removes the proof that a problem was found and fixed. Store it with restricted access instead.

### Validation connection

Firewall rules support segmentation, and segmentation supports a scope claim. Scope helps determine which requirements apply and therefore influences validation. Validation method depends on entity role, applicable requirements, and the program level confirmed by the acquiring bank. A review that finds broad rules reaching the CDE undermines the scope claim, so it can affect the validation conversation.

## Verification

Verify the review with five checks.

1. Every finding has a class and a reason.
2. Every proposed change has an owner and a deadline.
3. The corrected rule set has an explicit logged default deny.
4. Every remaining rule maps to a matrix row.
5. The verification section states how you would test from each affected source zone.

Have a partner read the corrected set without seeing the original and ask whether any rule seems unnecessary. If they identify one, revisit the matrix.

### Review record template

Your `review.md` should contain the following sections: scope and devices reviewed, export date and tool version, the classification table, a list of findings with owners and deadlines, the proposed rule changes, the verification method, and the result of verification. Add a signature line with the reviewer name and date.

A classification table with four columns works well: rule number, classification, reason, and action. Fill every cell. A blank reason usually means the reviewer did not think carefully enough.

## Troubleshooting

- If a rule seems justified but has no matrix row, add a temporary note rather than deleting it immediately.
- If the group definition is confusing, draw the zones on paper and map each address range.
- If the Python helper produces no output, confirm the rule lines use the simplified whitespace format.
- If two findings conflict, choose the more conservative change and document the reason.

## Security Considerations

Do not run these rules on a real device. Do not use real addresses or production group names. Do not copy a real configuration export into the lab. Keep the review record local. The purpose is to practise judgement, not to test a network.

## Cleanup

Delete or archive the lab folder. Remove any diagrams from online editors. Do not merge draft rules into a change ticket.

## Review Questions

1. Which rule is the most serious, and why?
2. How does group membership change the effect of rule 10?
3. Why does rule order matter for the guest rule?
4. What should happen to an undocumented rule?
5. What evidence would you give an assessor to show the issue was fixed?

### Model answers

Rule 20 is the most serious because it permits any source to reach the database port. It creates a direct path to protected data from anywhere with network reachability.

Rule 10 appears correct but the corporate group contains the guest subnet. The rule therefore permits guest clients to reach the application. Group membership changes the effective rule.

Rule order matters because the first matching rule wins. The guest permit appears before the default deny, so the deny does not stop guest traffic.

An undocumented rule should be investigated with the business owner. Either add it to the matrix with a justification or remove it. Keeping it without a decision leaves an unmanaged path.

Give the assessor the original export, the finding, the change record, and a verification result from the affected source zone. Keep the failed export so the discovery is visible.

### Why the lab matters

This exercise models a real assessment task. Assessors routinely find that a documented boundary and a live rule set disagree. The reviewer who can trace a rule to an approved flow, spot a group that grew too large, and document a fix with verification is doing exactly the work that supports a segmentation claim.

### Closing reflection

Three habits make reviews effective over time. First, keep the matrix authoritative. When a rule is added, the matrix changes in the same change record. Second, review groups as carefully as rules. Most broad access in mature environments comes from object drift rather than an obviously dangerous rule. Third, verify from the source zone. A configuration that looks correct in an export may behave differently because of an overlapping rule or a route elsewhere.

A review that finds nothing is still valuable if it was done carefully and recorded. A review that finds problems and closes them with evidence is stronger. Both are better than a review that never happened.

### Optional extension with an object review

Add a fourth file named `groups.txt` listing each group and its members. Extend the Python helper to report any group that contains an address range belonging to a different zone. This models the object drift that makes a justified rule unsafe.

Run the extension on the synthetic dataset. It should report that the corporate group contains the guest range. Then remove the guest range from the group definition and confirm that the report is clean. Record both outputs in `review.md` as evidence that the review examined group membership, not only rule text.

The extension is deliberately small. A tool that tries to prove traffic behaviour from a text file will be misleading. The purpose is to surface a suspicious definition for a human to examine.

### Final reflection

Notice how much of this lab depends on reading carefully rather than running commands. The Python helper finds patterns, but the judgement about whether a rule is necessary belongs to a person. Keep that distinction in mind when you automate any review task.

Before you finish, reread the original rule set and check whether your classification changed after you saw the expected results. If it did, ask why. A reviewer who changes a conclusion only after reading the answer has not yet practised the judgement the exercise is meant to build. Repeat the lab with a different rule set to test the skill properly. Change one group definition and one rule order, then classify again. Compare the two reviews and note which change had the larger effect on reachability. Explain the difference in one short sentence using the approved matrix as the single reference point.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-125B, Secure Virtual Network Configuration](https://csrc.nist.gov/pubs/sp/800/125/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC information supplements](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Mermaid documentation](https://mermaid.js.org/) — Mermaid Project. Accessed 2026-11-27.
