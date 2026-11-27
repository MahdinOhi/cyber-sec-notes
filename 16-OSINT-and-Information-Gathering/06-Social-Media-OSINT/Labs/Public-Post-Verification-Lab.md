---
title: Public Post Verification Lab
aliases:
  - Post Verification Lab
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

# Public Post Verification Lab

> [!info]+ Key idea
>
> This lab verifies one public organizational post. The learner separates the publication fact from the claim, checks the image and the link, and corroborates the claim with an independent source. The result is a finding with a clear status and confidence level.

## Objective

Select one public post from an organization's official account. Record the publication facts. Break the post into individual claims. Verify the most important claim with at least one independent source. Check any attached image for earlier use. Assign a status and a confidence level. Write a finding that states what was checked and what remains uncertain.

The lab applies [[Public-Post-Analysis]] and [[Content-Verification-Social]]. It also uses the limits in [[Ethical-Boundaries-Social]].

## Difficulty

Intermediate. The learner needs basic browser skills and a methodical approach. No advanced tools are required. A short Python section is optional.

## Prerequisites

- Reading of [[Content-Verification-Social]] and [[Public-Organizational-Info]].
- Understanding of source independence from `01-OSINT-Fundamentals/Source-Reliability.md`.
- A dedicated research browser profile.
- Awareness of platform terms from [[Platform-Terms-and-Privacy]].

## Required Tools

- A modern browser with a dedicated research profile.
- A text editor or spreadsheet for the claim matrix.
- Optional: Python 3.11 or later with the standard `csv` library.
- Optional: a public reverse image search service for checking an attached image.
- A public organizational post that contains a verifiable claim and a link or image.

Choose an organizational account that the organization's website lists as official. The post should be public and non-sensitive. Do not choose a personal account or a private person's post.

## Environment Setup

1. Create a working folder named `post-lab` with a `screenshots` subfolder.
2. Create a claim matrix with columns for claim, source, URL, status, independence, and retrieval time.
3. Open the dedicated research browser profile.
4. Confirm that the profile has no personal data or active sessions.
5. Choose an organization and find its official social account from its website.
6. Select one recent public post with a claim that can be checked.
7. Record the current UTC time for the evidence file.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Verify a public organizational claim only. Do not contact the account or any person. Do not comment, reply, or share. Do not download files beyond what the check needs. Do not collect personal details that appear in replies.

If the post contains sensitive or personal material, choose a different post. The lab should not require handling private information.

## Procedure

1. Open the post permalink from the official account.
2. Record the platform, the handle, the exact displayed timestamp, and the URL.
3. Record the exact text and describe any media attachment.
4. Read the surrounding thread. Note whether the post is standalone, a reply, or a quote.
5. Break the text into individual factual claims.
6. Choose the claim most relevant to the research question.
7. Open the link in the post. Record the destination and its publication date.
8. If the post contains an image, search for earlier copies. Record what was found and what was not found.
9. Find an independent source for the claim. An official website is useful for the organization's own statements. A public record or a report from another source is better for external facts.
10. Mark the source as independent or not independent. Explain the reason.
11. Assign a status: verified, unverified, false, disputed, or unknown.
12. Assign a confidence level.
13. Write a finding in three or four sentences with sources and limits.

The verification path is shown below.

```mermaid
flowchart TD
  A["Public organizational post"] --> B["Record publication facts"]
  B --> C["List individual claims"]
  C --> D["Check link and image"]
  D --> E["Find independent source"]
  E --> F{"Independent agreement"}
  F -->|Yes| G["Verified finding"]
  F -->|No| H["Record unverified or conflict"]
  G --> I["State confidence and limits"]
  H --> I
```

## Commands and Code

### Manual record

Write the exact text of the post in the matrix. Do not paraphrase the claim you are testing. If the timestamp is relative, open the post page for the exact time. Record the time zone shown. Take a screenshot that includes the URL bar and the timestamp.

### Build the claim matrix with Python

```python
import csv
from datetime import datetime, timezone

fields = ["claim", "source", "url", "status", "independent",
          "retrieved", "note"]

rows = [
    ["<exact claim>", "<organization website>", "<URL>", "<status>",
     "<yes or no>", datetime.now(timezone.utc).isoformat(), "<reason>"],
    ["<exact claim>", "<independent source>", "<URL>", "<status>",
     "<yes or no>", datetime.now(timezone.utc).isoformat(), "<reason>"],
]

with open("claim-matrix.csv", "a", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    if handle.tell() == 0:
        writer.writerow(fields)
    writer.writerows(rows)
print("Claim matrix updated")
```

The `independent` column is the key field. Replace placeholders with observed values. Do not paste invented results.

### Summarize the matrix

```python
import csv
from collections import Counter

with open("claim-matrix.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

statuses = Counter(row["status"] for row in rows)
independent = sum(1 for row in rows if row["independent"] == "yes")

print("status counts:", dict(statuses))
print("independent sources:", independent)
```

This script reads your local file only. It makes no network request. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## Expected Output

A successful lab produces a claim matrix with at least two rows, a record of the link and image checks, and a short finding.

Use this template:

```text
The post by [handle] published at [time] states that [claim]. The linked
source [confirms or does not confirm] the claim. An independent source
[name and URL] [confirms, contradicts, or is unavailable]. The image
[was or was not] found in an earlier public version. Status: [status].
Confidence: [level] because [reason].
```

### Reading independence correctly

A second post that repeats the same announcement is not independent. A news article that cites the original post is not independent. An organization's own website is independent of its social post as a publication, but it is still the organization speaking. For a claim about the organization's own action, that is acceptable. For a claim about an external fact, seek a source outside the organization. Write the reason in the matrix.

### Handling images

An attached image has its own history. The post timestamp does not date the image. A reverse image search may find an earlier copy. If it does, record the earlier URL and the date. If it does not, record that no earlier copy was found. Neither result proves originality. State that the image check was limited to the sources searched.

### Handling missing links

A link may be broken. Record the exact URL and the retrieval time. Try an archived copy if one exists. An archive capture has its own date. State that the current page was unavailable and that the archive shows a past state. Do not treat a broken link as proof that the claim was false.

### Confidence rule

Use a simple rule. Verified with two independent sources and no conflict gives high confidence. Verified with one independent source gives medium confidence. No independent source gives low confidence. A conflict gives disputed status and low confidence. State the rule in the finding.

## Interpretation

The finding describes the verification result, not the truth of the whole post. A claim can be verified while other claims in the same post remain unchecked. State which claim was checked.

### Reading the time relationship

Compare the post time with the publication date of the linked source. If the post came first, it may be an announcement. If the source came first, the post may be a report. If the post claims to describe an event that happened later, the wording may be a prediction. Each relationship changes how the claim should be read. Convert both times to UTC before comparing. A difference of a few hours may be a time zone effect rather than a real gap.

### Checking quoted material

If the post quotes a statement, find the full original. A short excerpt can change meaning when surrounding sentences are removed. Read the full version and compare the key terms. If the original is in another language, note that a translation may differ. Do not present a translated sentence as an exact quote. Record both versions if the wording matters.

### Reporting the result

A good finding contains five parts. It names the account and the post time. It quotes the claim that was checked. It lists the sources and marks which are independent. It gives the status and confidence. It states the limitation. A finding missing one of these parts is harder for a reader to evaluate. Use the template in Expected Output and fill every field with an observed value.

### Avoiding amplification

Keep the exact wording of a false or unverified claim in the evidence file, not in a public summary. A public report can describe the claim in general terms and point to the correction. Label any repeated claim clearly as unverified. This reduces the chance that the exercise spreads the claim further. It also keeps the report focused on the verification result.

## Limitations

The sample of sources is limited. A public search may miss relevant sources. An archive may be incomplete. A reverse image search may not find every earlier copy. State these limits.

A verified claim about an organization's own statement means the organization published it. It does not prove the underlying event. Say "the organization published this figure" rather than "the figure is correct." This distinction protects the report.

The platform may have removed related content. A missing thread is not evidence of a hidden event. It is a gap in the available record.

The lab does not assess intent. A false claim may be an error. State the status without accusing anyone.

The target is organizational. Personal details in replies are out of scope and must not be recorded.

### Reviewing the evidence package

Before cleanup, check that every record has a URL and a retrieval time. A finding without a source cannot be reviewed. A source without a time cannot be interpreted if the page changes. Check that the claim matrix marks independence for each source. Check that the confidence rule was applied consistently. If a row lacks a reason, add one while the material is still open. This final review takes minutes and prevents most errors in a report.

## Cleanup

1. Close research tabs and clear the session if needed.
2. Delete screenshots that contain personal details from replies.
3. Archive the claim matrix and finding for study, or delete the folder.
4. Confirm that no personal account was used.
5. Restore the browser profile to its normal state.

Before deleting the working folder, confirm that the claim matrix contains a reason for every independence label. An unexplained label is a weak point in an otherwise complete record. Add the missing reason while the page is still available.

## Review Questions

1. Why separate the publication fact from the claim?
2. Why must the exact time be recorded for both the post and the source?
3. How does a quoted excerpt differ from the full original statement?
4. Why is a repost not an independent source?
5. Why does the image need its own check?
6. What does a broken link establish, and what does it not establish?
7. How is confidence assigned in this lab?
8. Why avoid claims about intent?
9. What should be done with personal details found in replies?

## References

- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [OSINT Foundation — Verification methodology](https://osint.foundation/) — OSINT Foundation. Accessed 2026-11-27.
- [Internet Archive — Wayback Machine](https://archive.org/wayback/) — Internet Archive. Accessed 2026-11-27.
- [GDPR overview — European Commission](https://commission.europa.eu/law/law-topic/data-protection/data-protection-eu_en) — European Commission. Accessed 2026-11-27.
- [Content verification concept note](06-Social-Media-OSINT/Content-Verification-Social.md) — This vault. Accessed 2026-11-27.
- [Public post analysis concept note](06-Social-Media-OSINT/Public-Post-Analysis.md) — This vault. Accessed 2026-11-27.
