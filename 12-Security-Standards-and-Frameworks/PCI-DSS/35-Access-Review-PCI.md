---
title: Access Review PCI
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - access-review
  - least-privilege
  - identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-53 Rev. 5 (AC-2)
---

# Access Review PCI

> [!info]+ Key idea
>
> An access review confirms that every account and privilege in the cardholder data environment is still needed. It enforces least privilege by removing access that is obsolete, excessive, or assigned to the wrong person.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording, frequencies, and applicability.

## Introduction

Accounts accumulate. A developer needs temporary access to a production database for a migration and keeps it. An administrator leaves the company but their account remains. A service account is created for a batch job that was retired last year. Each leftover account is a path to card data that nobody is watching.

An access review is the process of examining accounts and privileges and confirming that each is appropriate. PCI DSS expects access to be restricted by business need to know and reviewed periodically. This note explains how to run a review that produces real results rather than a signed spreadsheet.

It connects to [[21-Cardholder-Data-Environment]] for scope, [[25-Logging-and-Monitoring-PCI]] for monitoring account use, and [[36-Compliance-Evidence-Inventory]] for evidence. Identity concepts from the identity and access management domain are not repeated here.

## Historical background

Early access control focused on authentication: making sure users had passwords. Breaches showed that the bigger problem was authorization: users and accounts had far more access than their roles required. Standards shifted from "who can log in" to "what should this identity be able to do."

Payment programs followed. Requirements were added to review user accounts and associated access, and later to review them on a defined recurring cadence. The exact cadence in current versions should be confirmed in the official standard. The direction is clear: access is a property that decays and must be checked.

## Core concepts

- Identification. An account that represents a person or process.
- Authentication. Proof that the claimed identity is genuine.
- Authorization. The permissions granted to an authenticated identity.
- Least privilege. Granting only the access required for a legitimate task.
- Need to know. Access to data only when the task requires it.
- Privileged account. An account with administrative or powerful rights.
- Service account. An identity used by an application or process rather than a person.
- Orphaned account. An account with no valid owner.
- Recertification. A formal confirmation by an owner that access remains appropriate.

> [!important]+ Review means verification
>
> A review is not a manager nodding at a list. It verifies each account against a current business need, a named owner, and an authorization record. Anything that cannot be justified is removed or reduced.

## What to review

A review covers every identity that can affect the CDE.

- User accounts on CDE servers and databases.
- Administrative accounts with rights over CDE systems, including directory and identity platform accounts.
- Accounts with access to stored account data, including reporting and analytics roles.
- Service accounts and application credentials used by payment systems.
- Vendor and third-party support accounts.
- Default and built-in accounts, which should be disabled or renamed where possible.
- Accounts on network devices that enforce the CDE boundary.
- Cloud identities with roles affecting CDE resources.

For each identity, review the account status, the owner, the role or group memberships, the privileges, the last login, and the business reason. Pay particular attention to accounts that have not been used recently. An unused privileged account is both unnecessary and a tempting target.

## Review methodology

1. Define scope. List the systems and identity stores whose accounts can affect the CDE.
2. Extract accounts. Pull the current account list from each source with a consistent format.
3. Enrich the list. Add owner, department, role, last login, and creation date from authoritative sources.
4. Compare to the authorized state. Use role definitions or an access matrix that states what each role should have.
5. Review with owners. Ask each owner to confirm or revoke each account and privilege.
6. Classify results. Mark each item as confirmed, reduced, removed, or exempted with a reason.
7. Implement changes. Remove or reduce access through the normal change process.
8. Verify and record. Confirm the changes and retain the review record.

```mermaid
flowchart TD
    A["Define scope"] --> B["Extract accounts"]
    B --> C["Enrich with owner and usage"]
    C --> D["Compare to authorized roles"]
    D --> E["Owner confirms or revokes"]
    E --> F{"Still needed"}
    F -->|"Yes"| G["Record confirmation"]
    F -->|"No"| H["Remove or reduce access"]
    H --> I["Verify change"]
    I --> J["Archive review record"]
    G --> J
```

The diagram shows the review as a decision loop. Each account is confirmed or changed, and the result is archived. The archive is what an assessor examines.

## Frequency and triggers

Review on a defined cadence, commonly at least every six months for accounts in scope, and confirm the current requirement in the official standard. Privileged accounts deserve more frequent checks because their impact is greater.

Trigger an additional review after a role change, a department reorganization, a termination, a contractor departure, or a major application change. Waiting for the next scheduled review after a termination leaves a window of unnecessary access.

## Special cases

- Terminations. Revoke access immediately through the human resources process. Do not wait for the next review.
- Role changes. Remove old privileges when a person moves to a different role. Add new privileges through approval.
- Service accounts. Assign a named owner to each. Review the commands and systems where the credential is used. Rotate the secret periodically.
- Vendor accounts. Limit to a defined support window, require multi-factor authentication, and record sessions.
- Emergency accounts. Keep break-glass accounts disabled until needed, store their credentials under dual control, and review every use.
- Shared accounts. Avoid them because they destroy attribution. Where they cannot be avoided, document the users and log each session.

## Practical account extract helper

The following Python script reads a synthetic account list and reports accounts with no recent login. It is illustrative and NOT_TESTED.

```python
import csv
from datetime import date
from pathlib import Path

# Synthetic access review helper.
ACCOUNTS = Path("synthetic_accounts.csv")
TODAY = date(2026, 11, 27)
STALE_DAYS = 90

with ACCOUNTS.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        last = date.fromisoformat(row["last_login"])
        if (TODAY - last).days > STALE_DAYS:
            print(f"STALE {row['account']} owner={row['owner']}")
```

Purpose: list accounts whose last login is older than a threshold. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: CSV with `account`, `owner`, and `last_login` columns using ISO dates. Execution: `python access_review.py` with the CSV present. Expected output: a `STALE` line per old account. Error handling: malformed dates raise `ValueError`; add validation in production. Security considerations: account lists are sensitive; restrict access. Limitations: a service account may be legitimately unused for a period; verify before removal. Testing method: create synthetic rows with recent and old dates and confirm only old rows print.

## Role-based access design

Reviews are easier when access is granted through roles rather than individual permissions. A role describes a job function such as payment application administrator, database reader, or support analyst. Each role has a defined permission set approved by a role owner. Users are assigned to roles, and the review confirms that each assignment is still appropriate.

Role design reduces review effort. Instead of evaluating hundreds of individual permissions, the reviewer confirms role membership and periodically reviews the role definition itself. It also makes exceptions visible: a user with a permission outside their role is a clear finding.

Define role owners. The owner approves the permission set and reviews it when the application changes. Keep a role register with the name, owner, purpose, and approved permissions. New roles require approval before use.

> [!important]+ Nested groups create hidden access
>
> A user may belong to a group that is nested in another group with powerful rights. Review the effective permissions, not only the direct group membership. Many access review failures come from overlooked nesting.

## Worked example: a quarterly review

A fictional merchant runs its access review for the CDE. The security team extracts accounts from the domain, the payment database, and the network devices. The list contains 118 identities. Enrichment adds owner, department, role, and last login.

The team finds five issues. A developer who moved to another team still has database administrator rights. A service account for a retired nightly job has not been used in fourteen months. A vendor account has no named internal owner. A shared help desk account is used by six people with no session attribution. A network device account uses a default name.

Each issue becomes a tracked item. The developer's rights are removed through change control. The service account is disabled after the owner confirms the job is gone. The vendor account is assigned an owner and a support window. The shared account is replaced with individual accounts. The device account is renamed under the maintenance window.

The team verifies each change and archives the review record with the original extract, the enriched list, owner confirmations, change records, and verification output. An assessor can sample any of the five issues and see the full chain.

## Automation and metrics

Automate extraction and enrichment where possible. A scheduled job can pull accounts from each source into a standard format and join them with human resources data. The join reveals terminated employees and role changes automatically. Keep a human decision in the loop; automation surfaces candidates, but owners confirm.

Track a few metrics: the percentage of accounts confirmed by owners on time, the number of privileged accounts removed, the count of orphaned accounts, and the time from termination to access revocation. Report these to management. A falling count of accounts is not automatically good; it may reflect a business change. Interpret with context.

## Evidence and assessment

Keep the account extract, the enriched list, owner confirmations, the change records, and the verification output. Record the review date, the reviewer, and the scope. An assessor may sample an account and ask why it has access. The evidence pack should answer immediately.

Demonstrate the termination process as well. Show a recent departure and the timestamps for access revocation across systems. Slow revocation is a common finding.

## Failure modes and limitations

- Reviewing only operating system accounts and ignoring database and application roles.
- Accepting owner confirmations without checking usage.
- Leaving service accounts without a named owner.
- Forgetting network device accounts.
- Keeping vendor access active after a support engagement.
- Treating a shared account as acceptable without compensating logs.
- Failing to remove access after a role change.

An access review checks the state of permissions. It does not reveal whether credentials are shared, whether access was misused, or whether a privileged session was recorded. Pair it with logging and multi-factor authentication.

## Common mistakes

- Circulating a spreadsheet and collecting signatures without verification.
- Reviewing too infrequently.
- Ignoring accounts that have not logged in.
- Allowing administrators to approve their own access.
- Leaving default accounts enabled.
- Not assigning owners to service accounts.

## Role matrix example

A small role matrix makes reviews concrete. The following synthetic example shows how roles map to systems and permissions.

| Role | Owner | Systems | Key permissions |
|---|---|---|---|
| Payment administrator | Application lead | Payment application, token service | Deploy, configure, view tokens |
| Database reader | Reporting lead | Order database | Read-only view of order data |
| Network operator | Network lead | CDE firewall | Read config, apply approved rules |
| Support analyst | Service desk lead | Order support interface | View order status only |
| Auditor | Compliance lead | Log platform | Read audit records |

Each role has an approver and a review date. A user outside these roles should not have CDE access. A permission outside a role's stated set is a finding. The reviewer checks role membership and the role definition itself.

## Common mistakes in detail

- Reviewing only direct group membership and missing nested groups.
- Asking managers to confirm access without showing recent usage.
- Allowing privileged users to approve their own access.
- Leaving service accounts with no named owner.
- Treating a termination notice as sufficient without verifying revocation.
- Keeping vendor accounts active after the support engagement ends.
- Ignoring application-level roles in favor of operating system accounts only.
- Recording the review but not implementing the removals.

## Relationship to other controls

Access review does not stand alone. Multi-factor authentication reduces the value of a stolen password. Logging records how access is used. Privileged access workstations reduce exposure of administrative credentials. File integrity monitoring detects changes made through legitimate accounts. Together these controls address the case where an authorized account is misused, which access review alone cannot detect.

Termination procedures deserve a direct link to the review. When a person leaves, the human resources system should trigger revocation across all in-scope systems. Test the trigger periodically with a synthetic departure in a lab. A gap in this process creates orphaned accounts between reviews.

## Case: a nested group discovery

A fictional merchant reviews CDE access and finds that a user in the `helpdesk` group can read a card data table. Direct group membership shows only view access to an order interface. Further inspection reveals that `helpdesk` is nested inside a group named `operations`, which has database reader rights inherited from an old project.

The reviewer opens a finding for the excessive permission. The role owner confirms that help desk staff need only order status, not table access. The team removes the nested membership, adds an explicit role for order status, and verifies the effective permissions with a test account.

They then review all nested groups in the identity store and find two more inherited permissions that nobody documented. Each becomes a tracked item. The review record includes the original extract, the nested group analysis, the owner confirmations, the change records, and the verification output. This case shows why effective permissions matter more than direct assignments.

## Access review and the assessment

An assessor may sample a privileged account and ask why it has access. The answer should reference a role definition, an owner confirmation, and a recent review record. If the account belongs to a service, the answer should name the human owner and the systems where the credential is used.

Assessors also ask about termination. Show a recent departure and the timestamps for revocation in each system. A gap of several days between the departure and revocation is a finding. Automate the trigger where possible.

## Glossary and review principles

An identity is an account representing a person or process. Authentication proves the identity. Authorization grants permissions. A role is a named set of permissions tied to a job function. Least privilege means granting only what a task needs. Need to know limits access to data. A service account is used by a process. A privileged account has powerful rights. An orphan has no owner. Effective permissions are the rights that remain after all group nesting. Recertification is an owner's confirmation that access is still needed.

Four principles guide a review. First, review effective permissions, not direct assignments. Second, require a named owner for every identity, including service accounts. Third, use recent usage as evidence. An account that has not been used in months deserves scrutiny. Fourth, verify that changes were implemented. A spreadsheet that says removed is not proof.

Record the source of each account list and the time it was extracted. An extract from before a reorganization may mislead the reviewer. Reconcile the list with current human resources data where available.

## Review questions with model answers

Why review effective permissions rather than direct group membership? Nested groups can grant rights that are invisible at the first level. A user may appear to have only order access while inheriting database rights through a parent group.

Why assign an owner to service accounts? A service account without a human owner has nobody to confirm whether it is still needed. It becomes a permanent, unowned path.

Why use last-login data? An account that has not been used for months is a candidate for removal. It may still hold powerful privileges.

Why revoke access at termination rather than at the next review? The gap between departure and revocation is a real exposure window. Automated triggers reduce it.

Why avoid shared accounts? They destroy attribution. A log entry cannot identify which person acted. Individual accounts with logged sessions are stronger.

Why include network device accounts? They can change the controls that protect the CDE. A compromised device account can open a path around the firewall.

Why verify removals? A spreadsheet entry is not proof. Check the systems directly after the change and record the result.

Why pair access review with logging? A review examines whether access is appropriate. Logging shows how access was used. Together they address misuse by an authorized account.

## Study checklist

Confirm that you can define identification, authentication, and authorization. Explain least privilege and need to know. Describe why nested groups matter. Name four identity classes that a review must cover beyond user accounts. State what evidence an assessor expects for a privileged account.

Work through a decision. A user moves from the payment team to the reporting team. Their old role gave database administrator rights. Their new role needs read-only access to order data. The review should remove the old rights, add the new role, and record both changes with dates. If the old rights are left in place, the user has more access than the job requires. If the new rights are not added, the user cannot work. Both outcomes are found by comparing role membership to the current job.

A second decision concerns a service account whose job was retired. Last login is fourteen months ago. There is no named owner. The correct action is to assign an owner for the decision, confirm the job is gone, disable the account, and record the evidence. Removing an account without an owner confirmation risks breaking an unknown process.

## Final notes

Record the source system for every account in the review. An account extracted from one directory may not appear in another. Missing sources are a common cause of incomplete reviews. List every source in the review scope and confirm that each produced an extract. A source that returned no accounts is either empty or misconfigured; decide which before closing the review.

Keep the owner confirmation simple. Ask for three answers: is the account still needed, is the role correct, and should any permission be reduced. Record the answers with a date. A short structured confirmation is easier to audit than a long narrative. Store the confirmations with the review record and link each one to the account it concerns. This lets an assessor sample any account and find the decision without searching through unrelated files, which also shortens fieldwork and reduces the number of follow-up questions from assessors.

Access review is a governance control with a technical output. Its success depends on the quality of the question asked. "Does this person still need this role?" is a better question than "Is this account okay?" The first forces a decision against a job function. The second invites a quick yes.

Keep the review evidence for the full assessment cycle. An assessor may ask for the original extract, not just the summary. If the extract was generated by a script, keep the script version and the extraction time. This makes the result reproducible.

Review the review process itself each year. Ask which findings recur, which owners respond late, and which systems are missing from the scope. Recurring findings often mean a permission was granted through a path the review does not examine. Add that path to the next cycle.

## Summary

Define scope, extract all in-scope identities, enrich with owners and usage, compare to authorized roles, and have owners confirm or revoke. Implement changes through change control and archive the record. Review privileged and service accounts with extra care.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, AC-2 Account Management](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Microsoft privileged access guidance](https://learn.microsoft.com/en-us/security/privileged-access-workstations/) — Microsoft. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
