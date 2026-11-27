---
title: "Account Separation"
aliases:
  - Account Separation
  - Separate Research Identities
tags:
  - osint
  - opsec
  - privacy
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Account Separation

> [!info]+ Key idea
>
> Account separation means using identities that exist only for research. Keep research accounts away from personal accounts, do not reuse passwords, and never impersonate a real person. Separation protects privacy and makes collection conditions clear.

This note explains how to manage identities in open-source work. It builds on [[Investigator-OPSEC]] and connects to [[Browser-Isolation]], [[Metadata-Leakage-OSINT]], and [[Privacy-Protection-OSINT]]. All guidance stays inside lawful, authorised activity.

> [!warning]+ No impersonation
>
> A research identity must not pretend to be a real person. Do not use someone else's name, photos, or credentials. Do not contact people under a false pretext. If a service requires identity verification that you cannot lawfully provide, do not use that service for the exercise.

## Fundamentals

### What account separation means

Account separation is the practice of keeping research identities distinct from personal ones. A research identity may be an email address, a username, and a set of accounts created only for the investigation work. It is a role, not a fake person.

Separation also means not reusing passwords between research and personal accounts. If one service is compromised, the other stays protected. Use a password manager that you control and store research credentials in the isolated environment.

### Why it matters

Personal accounts carry history, contacts, and saved data. If you search or browse while signed in, results may be shaped by that history and the activity may be visible to your contacts. Separation reduces both problems. See [[Search-Engine-Privacy]].

Separation also protects the report. A research account keeps personal notifications and account names out of screenshots. See [[Screenshots-OSINT]].

Finally, separation supports reproducibility. When the evidence note says which role-based identity was used, a reviewer understands the collection conditions. See [[Evidence-Records]].

### Research identity versus impersonation

A research identity is transparent. It is clearly a role, such as "lab-osint-student". Impersonation is pretending to be a specific real person or an organisation you do not represent. The first is acceptable in a lab. The second is not.

Some services require an account to view public material. If you create one, use a role-based identity and accept the service terms. Do not create accounts to bypass a block or a rate limit.

### A small example

A student creates a research email address for the lab and uses it only for research services. They keep it in the research browser profile. They do not sign into any personal account during collection. In the report, the author field says "OSINT lab student", not the research email. That is separation without impersonation.

## Technical Internals

### What an account reveals

An account can reveal a name, an email address, a creation date, a list of contacts, and a history of activity. Some services show a profile even when the account is not signed in. Anything posted or liked under that account can become public material.

A research account should therefore contain the minimum information needed. Do not add a real photo, a real name, or personal details. Do not connect it to a personal phone number unless the service requires verification and that use is lawful for the exercise.

### Credential storage

Store research credentials in a password manager or an encrypted vault inside the isolated environment. Do not keep them in a plain text file in a shared folder. Do not reuse a personal password. If an account is no longer needed, close it according to its terms. See [[Data-Retention-OSINT]].

### Mapping identities to sources

Keep a small table that maps each research identity to the sources where it was used. Use role labels, not personal names. The table helps a reviewer understand which results might be personalised. It also helps you close accounts at the end of a project.

| Role label | Purpose | Sources used | Status |
|---|---|---|---|
| Lab research role A | Passive searches | Search engines, archives | Active |
| Tool account role B | Tool free tier | One OSINT tool | Closed after lab |

### The separation flow

```mermaid
flowchart TD
  A["Define role"] --> B["Create minimal research account"]
  B --> C["Store credentials securely"]
  C --> D["Use inside research profile"]
  D --> E["Record role in evidence note"]
  E --> F["Do not mix with personal accounts"]
  F --> G["Close or archive at project end"]
```

The flow ends with closure. An account left active after a project is an unnecessary trace. See [[Investigator-OPSEC]].

## Verification and Analysis

### Auditing separation

Ask five questions before a real investigation.

1. Is any personal account signed in inside the research profile?
2. Are research passwords reused from personal accounts?
3. Does the research profile contain personal contacts or files?
4. Does the report reveal a research account name?
5. Is there a plan to close accounts at the end?

A no answer calls for a fix. Test the setup on owned material first.

### Separation and evidence quality

Record the role used for each source in the collection context. A reviewer can then judge whether personalisation was likely. If a source requires sign-in, say so in the report and note that this may change results. See [[Search-Engine-Biases]] and [[Search-Engine-Privacy]].

### Common misconceptions

A separate email address is not separation if you forward its mail to a personal account. A separate browser profile is not separation if you paste results into a personal document. A role-based username is not anonymity if you include a personal recovery address. Check the whole chain.

### Ethics boundary

Do not create accounts to contact people under a false identity. Do not use a research account to send messages to a subject. Do not use account separation to collect private data or to evade a block. If a service requires verification you cannot lawfully provide, stop. See [[Legal-and-Ethical-Boundaries]] and [[Impersonation]].

## Practical Implementation

### Record role-based identities

Objective: keep an identity map without exposing personal data.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
identities = [
    {"role": "Lab research role A", "purpose": "passive search", "sources": ["search engine", "archive"], "status": "active"},
    {"role": "Tool account role B", "purpose": "tool free tier", "sources": ["OSINT tool"], "status": "active"},
]
for item in identities:
    print(item["role"], "|", item["purpose"], "|", item["status"])
```

The map contains role labels only. Do not put real email addresses in this file. Store credentials in a password manager, not in the map. The values are illustrative structure for a lab.

### Generate a safe author field

```python
ROLE = "OSINT lab student"
print(f"Author role: {ROLE}")
```

Use a role in the report header. Do not print the research email in a shared report. See [[Report-Writing]].

### Check for credential reuse risk

```python
personal = ["personal-password-example"]
research = ["research-only-value"]
print("reuse detected" if set(personal) & set(research) else "no reuse")
```

This is a structural check only. In practice, let a password manager generate and store distinct credentials. Never store real passwords in a script or note.

### Close an account at project end

Follow the service's account closure process. Record the closure date in the identity map and change the status to closed. Do not delete the record of closure, because it shows that cleanup happened. See [[Data-Retention-OSINT]].

## Advanced Practice

### Multiple roles for different scopes

Advanced work may use different research roles for different projects. Keep the roles separate and do not reuse one across unrelated subjects. This limits the amount of activity that can be linked together. Record the reason for each role in the map. See [[Investigation-Planning-Reporting]].

### Service terms and rate limits

Free tiers often have strict terms. Read them before creating an account. Do not create multiple accounts to multiply a free tier. That is evasion and it usually violates terms. If a limit blocks the work, record the limit as a limitation. See [[Tool-Limits-and-API-Costs]].

### Separation in teams

A team should define who owns each research identity and who may use it. Shared credentials weaken separation and make attribution impossible. Use role labels in reports and keep access controlled. See [[Investigator-OPSEC]].

### Automation limits

Scripts can store identity maps and check for reuse patterns. They cannot decide whether an account is lawful for a purpose. Automated sign-in can violate terms even when manual use is allowed. Read the terms. See [[Search-Automation-Limits]].

### Enterprise practice

Organisations should issue approved research identities and record their purpose. Personal accounts must not be used for work. A written policy prevents ad hoc sign-ups that later leak personal data. See [[Data-Retention-OSINT]] and [[Privacy-Protection-OSINT]].

### Professional habits

Use roles, not personas. Keep credentials in a manager. Record collection context. Close accounts at the end. These habits are simple and they prevent most identity failures. See [[Browser-Isolation]].

### A worked identity plan for a lab project

A concrete plan shows how the ideas fit together. Imagine a student who wants to audit a domain they own. The project will last two weeks. It needs a few passive searches, one tool with a free tier, and a report. The student writes a short identity plan before creating anything.

The plan has four entries. The first entry is a role for passive search. It exists inside the research browser profile. It has no personal name, no personal photo, and no recovery address that belongs to the student. The second entry is a role for the tool free tier. It uses a different credential, generated by a password manager. The third entry is the author role used in the report. The fourth entry is the cleanup rule for both accounts.

The plan states what each identity is for. A role used for search is not reused for the tool. That separation limits the amount of activity that can be linked if one service leaks its logs. It also makes the evidence notes clearer, because each record can name the role that produced it without exposing a personal account. See [[Evidence-Records]].

The plan states what the identities are not for. They are not for contacting people. They are not for signing into personal services. They are not for multiplying a free tier. Writing the negatives down is useful because a student under time pressure may otherwise improvise. See [[Investigator-OPSEC]].

Now consider how the plan is applied. On the first day, the student opens the research profile and checks that no personal account is signed in. The check takes a minute. On the second day, the student needs the tool. They create the second identity and store its credential in the manager. They record the role label in the evidence note. On the last day, they close both accounts and record the closure date. The identity map keeps the closure record because a reviewer may ask whether cleanup happened.

If the student skipped the plan, several things could go wrong. They might search from a personal profile and see personalised results. They might reuse a personal password and expose it if the tool service is breached. They might write the research email into the report and publish it. They might leave the accounts active for years. Each failure is small on its own, but together they erase the boundary the work depends on.

A second worked case shows the ethical limit. Suppose a service requires a verified phone number before showing public records. The student does not have a research phone number. The correct action is to stop and record the limitation. Creating an account with a personal number would mix identities. Asking a friend would involve another person. Impersonating someone would cross the boundary. A documented gap is better than a bad identity. See [[Limitations-Reporting]].

A third case shows the team version. Two students share a project. They need two roles, one per student, with distinct credentials and a record of who used which. Shared credentials would make attribution impossible. If a reviewer asks who collected a record, the answer must come from the evidence note, not from memory. The team writes the rule into the plan before collection. See [[Investigation-Planning-Reporting]].

These cases lead to a simple checklist. Define the purpose of each role. Keep credentials in a manager. Sign in only inside the research profile. Record the role label, not the account name. Close accounts at the end. Review the identity map before sharing anything. The checklist is short enough to follow and strong enough to prevent the common failures.

The last point is about language. A research identity should be a role, not a persona. A persona has a backstory, a photo, and relationships. A role has a purpose and a lifespan. The difference matters ethically. Building a persona to gain trust is impersonation. Naming a browser profile after a task is ordinary hygiene. Keep the language of your plan on the hygiene side. See [[Impersonation]] and [[Legal-and-Ethical-Boundaries]].

### Three short cases and their lessons

A personal account on a research page. A student searches for a lab domain while signed into a personal search account. The results look normal. A week later the student sees related suggestions in the personal account. The research interest has leaked into personal life. The fix is not to delete the suggestions. It is to use the research profile next time and to accept that this search is now a limitation in the evidence note. See [[Evidence-Records]].

A reused password. A student signs up for a tool with the same password as a personal service. The tool service suffers a breach. The personal account is now at risk. The fix is a password manager that generates a different value for each service. The research identity map records the role, not the password. See [[Investigator-OPSEC]].

A false identity. A student creates a profile with a real person's name and photo to view a public page. That is impersonation, even if no message is sent. The fix is to use a transparent role label or to stop if the service requires an identity the student cannot lawfully provide. See [[Impersonation]] and [[Legal-and-Ethical-Boundaries]].

These cases show that account separation is mostly about ordinary discipline. It does not need advanced tools. It needs a role label, a distinct credential, a dedicated profile, and a closure step. The value appears when something goes wrong. A clean separation turns a mistake into a small incident. A mixed identity turns the same mistake into a privacy problem and a compromised report.

A related habit is to review the identity map before each new project. Old research accounts accumulate. Some remain active and still carry activity history. Close the ones that are no longer needed. Keep the closure record because it shows that cleanup happened. If a reviewer asks which identity produced a record from an old project, the map gives the answer without exposing a personal account. See [[Data-Retention-OSINT]].

### Final review of research identities

Before a project starts, review the identity map. Each role should have a purpose and a status. No role should carry a personal name or photo. No credential should be reused from a personal account. Credentials should live in a manager, not in a note. See [[Investigator-OPSEC]].

During the project, sign in only inside the research profile. Record the role label, not the account name, in evidence notes. Use a role in the report author field. Do not create accounts to bypass a block or multiply a free tier. If a service needs verification you cannot lawfully provide, record the gap. See [[Limitations-Reporting]].

At closure, close accounts that are no longer needed and record the date. Keep the closure record in the map. A reviewer can then see that cleanup happened. See [[Data-Retention-OSINT]] and [[Browser-Isolation]].

## Common Mistakes

- Signing into a personal account during research.
- Reusing a personal password for a research account.
- Adding a real photo or name to a research profile.
- Forwarding research mail to a personal account.
- Printing a research email in the report.
- Creating accounts to bypass a block or free-tier limit.
- Impersonating a real person or organisation.
- Leaving research accounts active after the project.

## Key Takeaways

1. A research identity is a transparent role, not a fake person.
2. Keep research and personal accounts fully separate, including passwords.
3. Record role labels in evidence notes and role names in reports.
4. Never use separation to bypass terms, blocks, or law.
5. Close research accounts at project end and record the closure.

## References

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Mozilla Firefox profile documentation](https://support.mozilla.org/en-US/kb/profile-manager-create-remove-switch-firefox-profiles) — Mozilla. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [SpiderFoot project repository](https://github.com/smicallef/spiderfoot) — Steve Micallef. Accessed 2026-11-27.
