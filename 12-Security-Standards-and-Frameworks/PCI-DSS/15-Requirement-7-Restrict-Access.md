---
title: Requirement 7 — Restrict Access
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-7
  - access-control
  - least-privilege
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 7 — Restrict Access

Requirement 7 limits who can reach system components and cardholder data. It is the authorization half of access control. Requirement 8 establishes who a user is. Requirement 7 decides what that user may do. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Access is granted by business need, not by convenience. Every user, service, and third party receives the minimum access needed for the current role, and that access is reviewed and removed when it is no longer justified.

## Objective

The objective is to restrict access to system components and cardholder data by business need to know. The organization must define who may access what, approve that access, enforce it in systems, and review it over time.

The requirement covers all access paths. Interactive logins to a server, queries against a database, connections from an application, remote support sessions, and administrative commands are all access. A control that addresses only user accounts in a directory misses service accounts and third-party access.

## Risk addressed

Excessive access turns a small compromise into a large one. A phishing email that captures a general user's password should not give access to the payment database. A developer who needs read access to an application log should not have administrative rights on the database server. A contractor who finishes a project should not keep a virtual private network account.

Insider risk is the other side. A person with broad access can copy data deliberately or accidentally. A support agent with full numbers visible can misuse them. A database administrator with unrestricted query rights can export an entire table. Least privilege reduces both the chance and the impact of misuse.

Access also accumulates. People change roles, projects end, and systems are replaced. Without review, old permissions remain. A user who moved from payments to marketing may still belong to the payment administrators group years later. That stale access is a common finding.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Define an access control policy. State how access is requested, approved, granted, reviewed, and removed. Define roles and the permissions attached to each role.

Grant access by need. Give each user the minimum permissions required for the current job. Avoid broad groups that include people who do not need the access.

Use unique identities. Every person should have an individual account. Shared accounts make accountability impossible.

Control privileged access. Limit administrative rights to named people. Use a separate account for administrative work where practical.

Manage service accounts. Give each service a unique identity, limit where it can be used, and document its owner.

Review access on a defined cycle. Compare actual permissions with the current roles of the people who hold them. Remove access that is no longer needed. Record the review.

Remove access promptly when a role changes or a person leaves. Link the human resources process to the identity process.

Control third-party access. Contractors and service providers receive only the access needed for their work and are removed at the end.

## Technical components and interactions

```mermaid
flowchart TD
  A["Access request"] --> B["Manager approval"]
  B --> C["Security approval for privileged access"]
  C --> D["Provision unique identity"]
  D --> E["Role assignment"]
  E --> F["Access to system or data"]
  F --> G["Periodic review"]
  G --> H{"Still justified"}
  H --> I["Keep with record"]
  H --> J["Revoke and record"]
  K["Role change or departure"] --> J
```

The diagram shows the access lifecycle. A request is approved before an identity is provisioned. Privileged access receives additional review. Periodic review either keeps or removes access. A role change or departure triggers removal directly. Every branch should produce a record.

Role-based access control is a common implementation. A role such as payment support analyst carries a defined set of permissions. Users are assigned to roles. Changing the role changes permissions for everyone in it. This is easier to review than individual permissions, but it can grant too much when roles are too broad. Design roles around actual job tasks.

## Implementation guidance

1. Write the access control policy and get it approved. Include request, approval, provisioning, review, and removal.
2. Define roles from job tasks rather than from department names. Document the permissions in each role.
3. Provision unique accounts. Disable shared accounts and generic logins.
4. Create separate administrative accounts for users who also perform daily work.
5. Inventory service accounts with an owner, purpose, and permitted location.
6. Require approval for privileged access and record it.
7. Schedule access reviews. Give reviewers a report of each user's permissions and ask them to confirm or remove.
8. Link leaver and role-change processes to immediate revocation.
9. Control third-party access with a start date, an end date, and a named sponsor.

Review meetings need good input. A list of user names alone is not enough. Give the reviewer the roles, the last login date, and the data each role can reach. A user who has never logged in to a payment system in six months is a candidate for removal. A reviewer who cannot explain why a role exists should escalate rather than approve automatically.

Automated provisioning reduces error. When a new employee is hired, the human resources system creates a request that flows through approval. When the employee leaves, the same system triggers revocation. Manual processes are slower and miss people. The goal is to make the secure path the easy path.

## Role design and authorization models

Access control is easier when the organization thinks in roles. A role is a collection of permissions that supports a job function. A support analyst may read masked account details. A database administrator may manage the payment database but may not need to view application logs. A network engineer may configure firewalls but may not need database access. Defining these roles in writing makes review possible.

A role that is too broad defeats least privilege. A role named payment team that grants every permission to everyone on the team is common and weak. Split it into smaller roles. Give each role a clear purpose and list the systems it covers. Where a user needs two roles, grant both explicitly and record the reason.

Authorization should be enforced at the point of use. A database should enforce its own permissions rather than relying only on the application. A file share should enforce permissions even if the application hides the folder. A management console should restrict actions independently of network access. Layered enforcement means one misconfigured component does not expose everything.

Default deny is a useful principle. Start with no permissions and add only what is needed. This is the opposite of copying an existing user's permissions, which propagates old grants. A new user should be provisioned from a role definition, not from a template account that has accumulated years of exceptions.

## Third-party and remote access

Third parties often need access to payment systems. A managed service provider may administer servers. A vendor may support a terminal. An auditor may need read-only access to evidence. Each of these cases should have a named sponsor, a defined scope, a start date, and an end date.

Third-party access should be time-limited. A contractor account that remains active after the contract ends is a common finding. Link account expiry to the contract date where possible. Review active vendors regularly. Remove access immediately when a relationship ends.

Remote access deserves extra care. A virtual private network account that grants broad network reach turns a stolen vendor credential into a network foothold. Limit remote access to the specific systems needed. Require strong authentication. Log sessions. Use a jump host where it gives a single control point. Where the vendor supports it, use a supervised session that the organization can terminate.

Service accounts used by vendors should not become permanent hidden identities. Record the owner inside the organization and the purpose. Rotate credentials when staff change. Monitor their use like any privileged account.

## Approval workflow and records

An access request should carry enough information to make a decision. It should name the requester, the requested role, the business reason, the systems involved, and the duration. A manager confirms the job need. Security confirms that the role is appropriate. For privileged access, a second approver may be required. The exact approval rules belong to the organization's policy.

Records matter because an assessor samples them. A ticket with an approval comment and a date is useful. An email thread with no decision is not. A spreadsheet of permissions with no link to a request is weak. Keep the request, approval, provisioning record, and review record together.

Revocation should be as disciplined as granting. When a person leaves or changes role, the identity team receives a trigger. All accounts are disabled, including service accounts owned by that person's team where appropriate. Access tokens and certificates are revoked. The record shows who performed the action and when. A periodic check for accounts with no recent login finds revocations that were missed.

## Relevant systems

Systems include directories, identity providers, databases, operating systems, applications, point-of-sale administration tools, remote access gateways, jump hosts, privilege management tools, and cloud identity services. The human resources system is relevant because it is the source of role changes.

Logging and monitoring systems matter because they record access decisions. Requirement 10 covers that side. Physical access systems are related but addressed by Requirement 9. Service provider portals and support tools are often in scope because vendors use them to reach payment systems.

## Evidence to collect

Useful evidence includes the access control policy, role definitions, user and group lists, privileged access approvals, service account inventory, access review records with dates and reviewer names, leaver records, and third-party access records.

Evidence should show decisions, not only data. A user list is raw data. A review record that says a specific account was removed because the role changed is evidence of control. Include both the before and after state where possible.

## How testing works conceptually

An assessor examines the policy, samples user accounts and permissions, reviews approval records, and checks that departed users no longer have access. The assessor may ask how a privileged account was approved or when a service account was last reviewed. Exact testing procedure identifiers are not reproduced here.

Internal testing can sample accounts every month. Pick a few users from different roles and confirm that their permissions match their job. Pick recent leavers and confirm that accounts are disabled. Pick service accounts and confirm that each has an owner. Record the results.

## Common findings

Common findings include shared accounts, a user with administrative rights who does not need them, a departed employee with active access, a service account with no owner, a group that grants payment database access to a broad population, an access review with no removals recorded, and third-party accounts that remain after a contract ends.

Another pattern is a role that was created for a one-time project and never removed. A third is a privileged account used for daily email and browsing, which exposes it to phishing. A fourth is a local administrator account on every terminal with the same password.

## Remediation

Remediate by removing excessive permissions first. Then fix the process that granted them. Tighten role definitions. Require approval for privileged membership. Add owners to service accounts. Link leaver processes to revocation. Remove stale third-party accounts. Record the review with dates and names.

Where a user genuinely needs broad access, document the reason and add compensating controls such as session recording and alerting. A reasoned exception is better than an undocumented permission. Track the exception with an expiry date so that it is revisited.

## Practical example: analyzing a synthetic access list

Purpose: flag shared accounts, privileged users without approval, and stale accounts in a synthetic CSV. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All values are invented.

```python
import csv
import io

ACCESS = """user,shared,privileged,approved,last_login_days
alice,no,yes,yes,2
shared-pos,yes,no,no,1
bob,no,no,no,210
carol,no,yes,no,5
"""

def review(rows):
    for row in csv.DictReader(io.StringIO(rows)):
        issues = []
        if row["shared"] == "yes":
            issues.append("shared account")
        if row["privileged"] == "yes" and row["approved"] != "yes":
            issues.append("privileged without approval")
        if int(row["last_login_days"]) > 180:
            issues.append("stale account")
        if issues:
            print(f"{row['user']}: {', '.join(issues)}")

if __name__ == "__main__":
    review(ACCESS)
```

Explanation: the script applies three simple checks to a synthetic access list. A shared account is flagged, a privileged account without approval is flagged, and an account unused for more than a synthetic threshold is flagged. In a real program the data would come from the directory and the approval register.

Execution: save as `access_review.py` and run `python access_review.py`. Expected output format: one line per account with problems and a list of flags. Error handling: a non-numeric login age would raise an error. Security considerations: the data is invented and no live identity system is contacted. Limitations: login age is not proof that access is unnecessary, and the script does not evaluate what permissions a role grants. Testing method: add a synthetic account with no issues and confirm that it produces no line. Code validation status: NOT_TESTED.

## Operational considerations

Access reviews work best when they are frequent and small. A yearly review of five hundred accounts is a burdensome event that reviewers rush. A monthly review of a single team's accounts is manageable and catches changes sooner. Spread the work across the year and keep a consolidated register for the assessor.

Privileged access deserves a shorter cycle. Administrative rights are powerful and should be checked more often. A privilege management tool that grants time-limited elevation is useful. The user logs in with a normal account and requests elevation for a specific task. The elevation expires automatically. This reduces standing privilege and produces a record of use.

Service accounts are easy to forget because they do not belong to a person. Assign each one to a team and a named owner. Review them whenever the application changes. Rotate credentials when an owner leaves. Remove them when the application is retired.

## Access control in cloud and applications

Cloud platforms add identity layers. A cloud account or subscription has roles that grant broad permissions. A resource policy can grant access to a storage object. An identity role can be assumed by a service. Each layer needs review. A common error is to focus on operating system accounts while leaving a cloud role that can read every backup. Include cloud identities in the same register as other accounts.

Application permissions matter as much as infrastructure permissions. A user who can query an order screen may be able to change a parameter and see another customer's order. A role that allows export may produce a file with full account numbers. Test authorization from the perspective of a low-privilege user. Automated tests that attempt forbidden actions are useful regression checks.

Database access should be limited by role. An application should connect with an account that has only the permissions the application needs. Analysts should use a separate account with read access to masked views. Administrative access should be separate again. Direct queries against production data should be controlled and logged.

Physical and logical access intersect. A person who can enter a server room may reach a console regardless of directory permissions. A person with administrative credentials may not need physical access. Requirement 9 covers the physical side. The organization should consider both when designing roles.

## Questions readers often ask

Does this requirement cover database access by applications? Yes. An application identity is a user of the database. It should have the minimum permissions needed and be reviewed like other accounts.

Is a shared account acceptable in an emergency? Emergency accounts should be controlled, named, and logged. A generic shared account with a known password is a poor design. Define an emergency process with approval and later review.

How often should access be reviewed? The standard and program rules define expectations. Many organizations review general access on a defined cycle and privileged access more often. Record the schedule and follow it.

Does Requirement 7 cover authentication? No. Requirement 8 covers identity and authentication. Requirement 7 covers the permissions granted after identity is established.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The thresholds in the example are synthetic. The current standard decides the expected review frequency and scope.

Least privilege can slow work. A user who needs a new permission must wait for approval. The answer is a clear request process with sensible defaults, not broad standing access. Measure how often requests occur. Frequent requests for the same permission suggest that a role definition is wrong.

A final point about accountability: an access decision should name a person. The requester, the approver, and the reviewer are people, not departments. A record that says IT approved leaves no one to ask. A named record improves both the review and the investigation when access is misused.

The CSV example is synthetic and its thresholds are illustrative. Access reviews require judgement that a script cannot supply. The script is a triage aid that highlights accounts for a human reviewer. A real review should consider role definitions, approval records, and business context before removing access. Keep the review record with the decision, not only with the final list. A list of approved accounts shows the outcome. A record that explains why an account was removed shows the control working.

Access data changes quickly, so a report produced at assessment time is a snapshot. Pair it with the regular review records. A series of short monthly reviews shows that the organization manages access between assessments. A single large spreadsheet produced under deadline usually does not. Keep a short note of each review with the reviewer's name. Over time, the notes show who is accountable for the control and whether reviews happen on schedule. That history is difficult to fabricate and easy for an assessor to sample.

## A short case study

A fictional support organisation reviews access before an assessment. The identity team exports all members of the payment administrators group. The list contains twelve people. Four are current administrators. Three are developers who needed temporary access for a migration eighteen months ago. Two belong to a manager who changed departments. One is a contractor whose contract ended. One is a service account.

The reviewer asks each current administrator to confirm the need. The developers' access is removed and replaced with read-only access to a masked view. The manager's access is removed. The contractor account is disabled and the vendor is notified. The service account is assigned to a named team with an owner and a restricted logon location. The review record lists each decision with a date.

A second finding appears in the database. An application connects with an account that has administrative rights because that was easiest during setup. The team creates a limited account with only the permissions the application needs and deploys it. The old account is disabled after testing.

At the assessment, the evidence includes the export, the decisions, the tickets, and the new role definitions. The story is clear. The organisation did not simply confirm everything. It made changes and recorded them.

## Automating the review

Access review can be partly automated. A script can join the identity list with the human resources record and flag accounts for people who have left. It can flag accounts with no login in a long period. It can list members of privileged groups. A reviewer then works from a short list of exceptions rather than from thousands of rows.

Automation should not make the decision. A dormant account may belong to a service that runs once a quarter. A privileged account may be needed for a rare recovery procedure. The record should show that a person considered the context. A script that removes accounts automatically without review can cause an outage.

Keep the output of the automation as evidence. A dated exception list with reviewer notes is stronger than a final spreadsheet with only approved entries. It shows that the process looked for problems.

## Related requirements and notes

Requirement 8 identifies and authenticates users. Requirement 9 restricts physical access. Requirement 10 logs access decisions. See also [[16-Requirement-8-Identify-and-Authenticate]] and [[35-Access-Review-PCI]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CISA Least Privilege](https://www.cisa.gov/resources-tools/resources/least-privilege) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
