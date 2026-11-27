---
title: False Information and Disinformation
aliases:
  - Misinformation
  - Disinformation
tags:
  - osint
  - fundamentals
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# False Information and Disinformation

> [!info]+ Key idea
>
> False information is wrong or misleading material. Disinformation is false information spread with intent to deceive. A researcher treats both as leads, verifies them with original sources, and labels uncertainty openly.

This note explains common forms of false information and a verification response. It uses synthetic examples. It never targets or identifies private individuals.

## Fundamentals

### Three related terms

- Misinformation: false information shared without intent to harm. A person may repeat an outdated fact in good faith.
- Disinformation: false information created or shared with intent to deceive. The intent is hard to prove from public material alone.
- Malinformation: true information shared with intent to harm, such as exposing private details. This domain does not practise any form of exposure of private information.

Use these terms carefully. A researcher can often show that a claim is false. Proving intent usually needs evidence that public sources do not provide. Write "the claim appears false" rather than "this is disinformation" unless intent is supported.

### Why false information matters in OSINT

OSINT depends on public material, and false material is public too. Search results can surface old claims. Copies can outnumber originals. Automated accounts can make a claim look popular. A researcher who counts repetitions as support will be misled.

False information also wastes effort. A wrong name sends collection down the wrong path. A forged screenshot creates a false timeline. Verification is the defence.

### Common forms

- Outdated claims: once true, now wrong.
- Copied claims: one original repeated on many sites.
- Misleading context: a real image or quote used for a different event.
- Fabricated records: invented documents or screenshots.
- Automated amplification: many accounts repeating the same text.
- Synthetic media: generated images, audio, or video presented as real.

Each form needs a different check. The common first step is to find the earliest source.

### A synthetic example

A page says the lab service moved to a new address. The page has no date and cites no source. Three other pages repeat the same sentence. A check finds that all four copied one undated post. A dated official page still lists the original address. The finding is: "One undated claim repeated on four pages; no independent support; confidence low." The repetition adds nothing because the upstream source is one post.

## Technical Internals

### Propagation paths

```mermaid
flowchart TD
  O["Original claim"] --> C["Copy one"]
  O --> D["Copy two"]
  C --> E["Aggregator page"]
  D --> F["Social post"]
  E --> G["Search results"]
  F --> G
  G --> R["Researcher sees many matches"]
  R --> V["Trace upstream before counting sources"]
```

The diagram shows why volume misleads. Many visible pages can share one origin. The verification step walks back upstream before counting.

### Detecting copies

Compare text across pages. Identical wording, including unusual phrases or typos, suggests copying. Compare publication times. A later page that repeats an earlier page exactly is likely a copy. Check whether pages cite an original.

Automated comparison can help with scale. Use text normalisation such as lower case and whitespace collapse. Compute a similarity score. Treat a high score as a lead, not proof of copying, because syndication and official reposts also produce identical text.

### Checking images and video

- Search for earlier copies of the image.
- Check embedded metadata, while remembering it can be stripped or forged.
- Look for mismatched shadows, reflections, or edges in synthetic media.
- Compare the background with public maps or landmarks only when safe and in scope.
- Do not identify private people in images.

A reputation flag or a geolocation result is an indicator, not proof of malicious activity or identity.

### Checking accounts and amplification

Look for repeated timing, identical text, and similar profile patterns. These are indicators of coordinated behaviour, not proof of who is behind it. Attribution of accounts to real identities is outside the scope of these exercises. Report the pattern and its limits.

### Confidence language

Use "observed", "claimed", "corroborated", "assessed", and "unverified". Avoid certainty where only a pattern exists. A statement about a copy pattern can be high confidence. A statement about intent should usually be left as unknown.

## Verification and Analysis

### The verification response

1. Pause. Do not repeat the claim while investigating.
2. Identify the earliest reachable source.
3. Check date and publisher.
4. Check whether sources are independent.
5. Look for a disconfirming source.
6. Write the claim state and confidence.

Lateral reading is the habit of leaving the page to see what other sources say about it. It is more reliable than reading the page closely and judging its tone.

### False positives in false-info work

A claim can look false because the researcher used the wrong date or context. A quote can look invented because it was translated. An image can look manipulated because it was compressed. Check these explanations before labelling a claim false.

### Disconfirming evidence

Actively search for a source that contradicts the claim. If none exists, say what was checked. Absence of a disconfirming source in a limited search is not proof of truth.

### Documenting uncertainty

Write a short uncertainty note for each contested claim. What is known? What is claimed? What is unknown? Which sources were checked? This note is more useful than a single label.

## Practical Implementation

### Copy detection in Python

Objective: flag near-duplicate synthetic statements that may share one origin.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic text only.

```python
import re

def normalise(text: str) -> set[str]:
    words = re.findall(r"[a-z0-9]+", text.lower())
    return set(words)

def overlap(a: set[str], b: set[str]) -> float:
    if not a or not b:
        return 0.0
    return len(a & b) / len(a | b)

original = "The lab service moved to a new address on Monday"
copy = "The lab service moved to a new address on Monday."
different = "The lab service published a new status note on Friday"

print("copy score:", overlap(normalise(original), normalise(copy)))
print("other score:", overlap(normalise(original), normalise(different)))
```

Key functions: `normalise` lowercases the text and extracts word tokens. `overlap` computes the size of the shared word set divided by the combined set. A score near one suggests the same wording. A lower score suggests different wording.

Expected output: the copy score will be high, close to one, and the other score will be lower. Exact numbers depend on the token sets, so record them from a real run. Code validation is NOT_TESTED here.

Common errors: treating a high score as proof of copying. Official statements and syndicated reports legitimately share wording. Limits: word sets ignore order, so two sentences with the same words in a different order receive a high score.

### Claim state record

```text
Claim: the lab service moved address
Earliest source found: undated synthetic post
Independent support: none
Disconfirming source: dated official page listing original address
State: disputed
Confidence: low for the move, high for the official page content
Unknown: whether the post was created by a person or an automated account
```

Explain the fields: State uses a fixed label. Confidence is separate for each side of the dispute. Unknown records what the investigation could not establish, which is a valid result.

## Advanced Practice

### Scale and automation

At scale, duplicate detection and timing analysis help triage claims. They do not decide truth. Use them to choose which claims deserve manual verification. Keep a request log and respect service terms when collecting material at scale.

### Multi-source workflows

Use at least three source layers for contested claims. An original source, an independent source, and a source that could disconfirm. For system-related claims, authoritative records such as registries and official pages are stronger than general search results.

### OPSEC and privacy

Do not engage with unknown accounts, do not login to view restricted material, and do not impersonate anyone. Avoid storing personal data about account holders. Keep a dedicated research profile and separate research accounts. If a claim concerns a private person, stop and record it as out of scope.

### Enterprise self-audit

An organisation can check whether false claims about its own systems are circulating. The goal is to record the claim, preserve a copy where terms allow, and correct the public record through official channels. No investigation of private individuals is needed.

### Research findings

Research on online information consistently finds that repetition increases perceived credibility and that corrections do not always remove the first impression. A practical response is to record the earliest source and the correction side by side, with dates, rather than relying on a short denial.

## Common Mistakes

- Counting repeated pages as independent sources.
- Calling a claim disinformation without evidence of intent.
- Investigating account holders as people.
- Treating synthetic-media indicators as proof.
- Ignoring an old but authoritative source.
- Omitting the uncertainty note.

## Key Takeaways

1. Repetition is not corroboration; trace upstream first.
2. Distinguish false content from intent to deceive.
3. Check dates, context, and independent sources.
4. Record unknown items instead of guessing.
5. Never investigate private individuals in these exercises.

## Four Synthetic Cases

Each case below is invented. The task is to move from a claim to a labelled state without overreaching.

### Case one: the outdated address

A dated official page from 2024 lists address A. A 2026 post says the lab uses address B. The post has no citation. A check finds a second official page from 2026 that still lists address A.

The earliest source for address B is the undated post. The post is original for its own statement but has no support. The official page is primary for its own listing. The finding is: "A 2026 post claims address B; two dated official records list address A." State "disputed" for the claim about B. Do not call the post disinformation. There is no evidence of intent.

### Case two: the copied announcement

Five pages say the lab published a new status note. All five use the same unusual phrase and the same typo. Tracing back finds one original announcement with a date. The other four are copies. The researcher counts one source, not five. The finding is about the announcement, with a note that four copies were found. This is a copy pattern, not corroboration.

### Case three: the image out of context

A picture shows a lab sign. It is reposted with a claim that it was taken this year. The image file contains no date field. An earlier copy of the same image appears on a dated page from three years earlier. The finding is: "The image appeared at least three years earlier; the current claim is unsupported." The observation about earlier appearance can be high confidence. The claim about when the photo was taken stays unverified.

### Case four: coordinated repetition

Twenty accounts post the same sentence within an hour. The pattern is measurable. The account holders are not investigated. The finding is: "Twenty accounts posted identical text within one hour." That is an observed pattern. Writing "these accounts are controlled by one person" goes beyond the evidence and targets individuals. Leave attribution as unknown.

### Labelling intent

Across all four cases, intent remains unknown. False content is observable. Intent to deceive usually is not. Use the terms misinformation and disinformation carefully. In reports, prefer a description: "the claim is unsupported", "the sources share one origin", "the image appeared earlier". Those sentences are checkable.

### A response template

```text
Claim:
Earliest reachable source:
Source date and observation time:
Copies identified and their upstream:
Disconfirming source:
State: unverified | disputed | corroborated
Confidence and reason:
Attribution of intent: unknown
Limit:
```

Fill this for each contested claim. The template keeps intent in its own field so it cannot slip into a finding by accident.

## Questions Beginners Ask

How many copies make a claim true? None. Copies do not change the origin. Count upstreams instead.

Can I prove who created a false claim? Rarely from public material. Report the pattern and leave attribution unknown unless strong evidence exists.

Is a deleted post gone? Not necessarily. It may be archived or quoted. Record where you found it and note that the original is gone.

Should I correct a false claim myself? For an organisation, use its official channel. Do not engage with unknown accounts and do not impersonate anyone.

Are deepfakes always detectable? No. Indicators can fail. Treat a media check as a lead and seek independent corroboration.

What if the false claim concerns a private person? Stop. These exercises do not investigate private individuals.

Is a satirical page false information? It may be deliberate humour. Read context and source description before labelling it. State what the page says rather than judging its intent.

## Practice Exercises

1. For four invented claims, fill the response template with a different state for each.
2. Take a sentence that says "this is disinformation" and rewrite it as an observation about sourcing and dates.
3. Describe a copy pattern in one sentence without naming or attributing any account holder.

Invent all values. Do not collect or verify live claims for these exercises.

## More Synthetic Cases and Their Labels

Six short cases follow. Each ends with a label and a reason. None names a private person.

A dated official page was replaced by a newer version. A blog still quotes the old text. The blog is not lying; it is outdated. Label: outdated secondary claim. Reason: the original changed after the blog was written. The finding should quote the current official page and note the older text.

Two sites publish the same unusual typo in a domain name. One credits the other. Label: one upstream. Reason: the credit makes the copy relationship visible. Do not count both.

An image shows a public building. A post says it was taken during a recent event. An older dated copy exists. Label: unsupported date claim. Reason: the image predates the event. The observation about the older copy is high confidence; the date claim is low.

A weather map from an unrelated country is used to illustrate a local event. The image is real but the context is wrong. Label: misleading context. Reason: the source of the image can be found and it describes a different place. Do not geolocate any person.

A set of accounts posts the same sentence with the same spelling mistake within one hour. Label: observed coordination pattern, attribution unknown. Reason: timing and text are measurable; who controls the accounts is not.

A satirical page publishes an absurd claim about the lab. A reader takes it literally. Label: misread context. Reason: the page describes itself as satire and the claim is inconsistent with dated official records. Report the page's description, not a judgement about its author.

### Questions to Ask Before Repeating a Claim

1. When did this claim first appear in a source I can reach?
2. Is the source original, or is it repeating another source?
3. What date does the source give, and does that date match the claim?
4. Is there a dated source that says something different?
5. Could the image or quote be from another event?
6. Am I about to attribute intent or identity without evidence?
7. Would reporting this claim reveal personal data about someone?

If question seven is yes, stop. If question six is yes, rewrite the sentence as an observation. If questions one to five cannot be answered, the claim is a lead, not a finding.

### Writing About False Information Without Amplifying It

A report should give enough detail to explain why a claim is unsupported, but not so much that it spreads the claim further. Quote the minimum. Name the source type and date. Do not link to an unknown page if a description is enough. Do not repeat a false claim in a headline or a key-idea callout.

For an organisation, the corrective step is usually an official page with a date. That gives future researchers an authoritative source to find. It also reduces the chance that copies of the old claim are read as current.

## Keeping Your Own Work Honest

It is easy to become part of the spread. A researcher who repeats a claim while checking it adds another copy. Avoid that. Write claims in a private worksheet with a state label. Do not post them on public channels while investigating. Do not use a personal account to ask about a claim.

When you publish a correction, give the dated source first. The correction should be easy to find and short to read. A long argument repeats the false claim many times. One sentence with a source is enough.

Finally, accept that some claims stay unresolved. A state of unknown is better than a confident label chosen to finish a report. Write what was checked and stop.

## Closing Note

A false claim becomes less powerful when it is described precisely. Write where it appeared, when, and what other sources say. Leave intent as unknown unless you have evidence for it. That habit protects both the report and the people who might read it.

Keep a short list of the claims you set aside as unverified. A reader can then see the boundaries of the work without reading every worksheet. The list is also useful for a later pass, because a claim that was unsupported once may gain a source later. Write the date of each review.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Python 3 documentation — re](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
