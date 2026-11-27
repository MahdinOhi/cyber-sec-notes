---
title: Org Profile Analysis Lab
aliases:
  - Organizational Profile Lab
tags:
  - osint
  - social-media
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Org Profile Analysis Lab

> [!info]+ Key idea
>
> This lab analyzes the public profile of an organization. The learner classifies each field by source type, checks the profile link against the organization's website, and writes a finding with a confidence level. No private person is profiled.

## Objective

Analyze one public organizational social profile. Classify every visible field as platform-generated, owner-written, or computed. Check the profile link against the organization's official website. Record each observation with a URL and a retrieval time. Write a finding about which account the organization presents as official, with a confidence level and a stated limitation.

The lab applies [[Public-Profile-Analysis]] and [[Account-Authenticity]]. It also uses the boundary rules in [[Ethical-Boundaries-Social]]. The target is the organization, never a private individual.

## Difficulty

Beginner. The learner needs basic browser skills and the ability to fill a table. No programming is required for the core exercise. A short Python section is optional for recording results.

## Prerequisites

- Reading of [[Public-Social-Media-Information]] and [[Public-Profile-Analysis]].
- Understanding of primary sources from `01-OSINT-Fundamentals/Source-Reliability.md`.
- A dedicated research browser profile that is separate from personal accounts.
- Basic awareness of platform terms from [[Platform-Terms-and-Privacy]].

## Required Tools

- A modern browser with a dedicated research profile.
- A text editor or spreadsheet for the field table.
- Optional: Python 3.11 or later with the standard `csv` library.
- Public web pages: the organization's official website and one public social profile.
- Public documentation of the platform's verification marker, if one exists.

Choose a target that is an organization publishing information for public use. A university department, a public library, or a museum is suitable. Do not choose a private person or a personal account.

## Environment Setup

1. Create a working folder named `profile-lab` with a `screenshots` subfolder.
2. Create a field table with columns for platform, handle, field, value, source type, URL, and retrieval time.
3. Open the dedicated research browser profile.
4. Confirm that the research profile has no personal friends, messages, or saved data.
5. Choose one organization and write a one-sentence reason it is a public organizational target.
6. Note the current date and time in UTC (Coordinated Universal Time) for the evidence record.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Analyze a public organizational profile only. Do not profile staff members. Do not collect private contact details. Do not contact the account. Do not attempt to log in or change anything. All work is read-only observation of public pages.

If any field appears to identify a private person, do not record its value. Note only that out-of-scope material was present. This keeps the evidence record focused on the organization.

## Procedure

1. Write the research question: "Which account does this organization present as its public channel?"
2. Open the organization's official website.
3. Find the page that lists social channels. Record the URL and the retrieval time.
4. Note the official handle listed for the platform you are studying.
5. Open that public profile from the website link. This ensures that the account was reached from an authoritative source.
6. Record every visible field. For each field, write the literal value and classify the source type.
7. Record the platform-generated fields, such as the creation date and any verification marker.
8. Record the owner-written fields, such as the display name, biography, and location label.
9. Record the computed fields, such as follower and post counts, with the retrieval time.
10. Open the profile link. Record the exact destination.
11. Check whether the organization's website links back to the profile. Record yes, no, or unclear.
12. Sample five recent public posts and note their content type.
13. Write a finding in three sentences. Include the confidence level and the main limitation.

The workflow is shown below.

```mermaid
flowchart TD
  A["Organization official website"] --> B["Find listed social account"]
  B --> C["Open public profile"]
  C --> D["Record fields by source type"]
  D --> E["Open profile link"]
  E --> F["Check for link back from website"]
  F --> G["Sample recent posts"]
  G --> H["Write finding with confidence"]
```

Starting from the website avoids a common error. If the investigator starts from a search result, they may analyze the wrong account.

## Commands and Code

### Manual capture

No code is needed to collect the fields. For each field, write the value exactly as displayed. If the platform shows a relative time, open the post page for the exact time. If a time zone is shown, record it. Take a full-page screenshot that includes the URL bar.

### Record fields with Python

The objective is a consistent table. The standard `csv` library needs no installation.

```python
import csv
from datetime import datetime, timezone

fields = ["platform", "handle", "field", "value", "source_type",
          "url", "retrieved"]

rows = [
    ["<platform>", "<handle>", "display name", "<value>", "Owner written",
     "<profile URL>", datetime.now(timezone.utc).isoformat()],
    ["<platform>", "<handle>", "creation date", "<value>", "Platform generated",
     "<profile URL>", datetime.now(timezone.utc).isoformat()],
    ["<platform>", "<handle>", "profile link", "<value>", "Owner written",
     "<profile URL>", datetime.now(timezone.utc).isoformat()],
]

with open("profile-fields.csv", "a", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    if handle.tell() == 0:
        writer.writerow(fields)
    writer.writerows(rows)
print("Profile fields recorded")
```

The `source_type` column is the most important part of the table. It forces the learner to classify every field. Replace the placeholders with values observed in your own session. Do not paste invented data.

### Record the corroboration

```python
import csv
from datetime import datetime, timezone

row = ["<organization>", "<handle>", "<yes, no, or unclear>",
       "<website URL>", datetime.now(timezone.utc).isoformat()]

with open("corroboration.csv", "a", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(row)
print("Corroboration recorded")
```

The value in the third column states whether the website links back to the account. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## Expected Output

A successful lab produces three outputs. First, a field table with at least eight rows. Second, a corroboration record showing whether the website links back. Third, a finding of three sentences with a confidence level.

Use this template rather than copied values:

```text
The profile [handle] presents itself as a public channel of [organization].
Fields classified as platform generated are [list], and owner-written fields
are [list]. The organization's website [links or does not link] to this account.
Confidence is [level] because [reason]. The main limitation is [limitation].
```

## Interpretation

Begin with the source type. A platform-generated field is comparatively strong because the platform created it. An owner-written field is a claim made by the account. A computed field is a snapshot that can change. This classification drives the confidence level.

Next read the corroboration. A link from the profile to the website is a claim. A link back from the website to the profile is confirmation from a second publication controlled by the organization. Together they establish that the organization presents the account as its own. That is enough for a channel finding. It is not enough to prove that every post is accurate.

A verification marker is a platform decision. Record it without interpreting its policy unless you have checked the current platform documentation. An absent marker is not proof of a false account. A present marker is not proof of accuracy.

Counts of followers and posts are weak signals. They change constantly and may include automated accounts. Record them with a timestamp and avoid interpreting them. A large count does not validate identity.

Finally, state the limitation. Common limitations include an incomplete website list, a regional account that is not listed centrally, and a policy that changed since the marker was issued. A finding with a stated limitation is stronger than one without.

### Working with program and regional accounts

An organization may run several public accounts. A department, a library, or a regional office may have its own profile. Such an account can be official without speaking for the whole organization. If the target is one of these accounts, record the exact relationship in the finding. Say that the account presents itself as the channel of a named program inside the organization. Check whether the parent website lists the program account. If it does, the relationship is corroborated. If it does not, describe the account's own claim and lower confidence.

A display name that contains the parent organization's name is not enough. Any account can use that name. The website list is the decisive public source. A FAQ page or a newsroom page may include the list. Search the site for the handle if it is not in the footer. Record which page provided the confirmation.

### Reading the pinned post

A pinned post is a deliberate presentation choice. Record it with its own timestamp and URL. It may be an announcement, a service notice, or a campaign. Treat it as a claim made by the account. If it contains a date or a factual statement, note that verification would require a separate check. This lab focuses on the profile, so do not expand into full post verification. State that the pinned post was recorded but not verified.

### Sample of recent posts

The short sample of five posts serves one purpose. It shows the content type and the general subject of the account. Record whether the posts are announcements, replies, images, or links. Do not analyze the claims in depth. Do not collect personal details from replies. If a reply comes from a private person, skip it and note that the sample focused on the organization's own posts.

### Writing the confidence level

Use a simple rule. If the website lists the account and the profile links back to the website, confidence is medium or high. If only one of those is true, confidence is medium at best. If neither is true, confidence is low. Add the platform marker as supporting detail rather than a deciding factor. State the rule in the finding so a reader can see how the level was chosen.

## Limitations

Profiles change. A biography or link can be edited after capture. The record describes the state at the retrieval time.

Website lists can be incomplete. Absence from a list is weaker than an explicit statement.

Platform markers are governed by policies that change. Interpret only with current documentation.

Counts are snapshots and can include automated accounts. Do not treat them as measures of influence.

The lab does not verify any claim made in the profile. It establishes presentation, not truth.

The lab does not examine private individuals or private content. Any such material is out of scope.

## Cleanup

1. Close the research browser tabs and clear the session if the profile was used only for this lab.
2. Delete screenshots that contain personal details or unintended private information.
3. Archive the field table and finding if needed for study. Otherwise delete the folder.
4. Check that no personal account was used during the exercise.
5. Restore the browser profile to its normal state.

Before closing the folder, check that the finding names the organization and never a private person. Confirm that every field row has a retrieval time. A complete record is more useful than a longer one with missing metadata.

## Review Questions

1. Why start from the organization's website instead of a search result?
2. What is the difference between a platform-generated field and an owner-written field?
3. Why is a link back from the website stronger than a link on the profile?
4. What does a verification marker establish, and what does it not establish?
5. Why should counts be recorded with a timestamp but not interpreted?
6. What should be done if a field identifies a private person?
7. How does the main limitation affect the confidence level?

## References

- [OSINT Foundation — Publicly available information](https://osint.foundation/) — OSINT Foundation. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [GDPR overview — European Commission](https://commission.europa.eu/law/law-topic/data-protection/data-protection-eu_en) — European Commission. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Public profile analysis concept note](06-Social-Media-OSINT/Public-Profile-Analysis.md) — This vault. Accessed 2026-11-27.
- [Ethical boundaries concept note](06-Social-Media-OSINT/Ethical-Boundaries-Social.md) — This vault. Accessed 2026-11-27.
