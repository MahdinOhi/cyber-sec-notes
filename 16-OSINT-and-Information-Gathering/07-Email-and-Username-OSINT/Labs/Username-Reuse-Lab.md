---
title: Username Reuse Lab
aliases:
  - Lab: Username Reuse
  - Username Reuse Exercise
tags:
  - osint
  - username
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Username Reuse Lab

> [!info]+ Key idea
>
> This lab uses a synthetic handle and a local set of mock profile pages to practise username reuse analysis. The goal is to separate a bare handle match from a corroborated public profile without targeting a real person.

> [!warning]+ Authorization boundary
>
> Use only a handle you created and local mock pages you control. Do not register on a public platform for this exercise. Do not check handles that belong to real people. Do not log in to any account that is not yours.

## Objective

The learner will create a synthetic handle, plant a small set of local mock profiles, run a local discovery workflow, and classify the results by confidence. The lab applies [[Username-Reuse]] and [[Public-Account-Discovery]].

By the end of the exercise the learner can:

1. Generate a small set of handle variants without bulk automation.
2. Build local mock profile pages that contain public-style details.
3. Run an exact-match search over the local pages.
4. Distinguish a bare handle match from a corroborated profile.
5. Count true hits, missed plants, and false positives.
6. Explain why a lab result cannot be carried into a real investigation at the same confidence.

The exercise focuses on judgement. A learner who records a careful limitation has met the objective even if the hit count is low.

## Difficulty

Beginner to intermediate. The lab needs basic Python and file handling. No web server is required. The mock pages are local text files, so there is no external dependency and no rate limit.

Time estimate is 60 to 90 minutes. A learner new to Python should allow extra time for the parsing step. The optional section on real platform terms adds reading time but no code.

## Prerequisites

- Python 3.11 or later.
- A working directory the learner owns.
- Read [[Username-Reuse]], [[Public-Account-Discovery]], [[Synthetic-Identity-Workflows]], and [[Public-Email-Exposure]].
- A dedicated browser profile if any external documentation is read.

Cross-domain social media guidance is in `06-Social-Media-OSINT/`. Use path text for that reference. Do not duplicate the explanations from that domain.

A learner should understand that a handle is local to a platform. The same string may belong to different people on different services. That concept is the foundation of the lab.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| Python 3.11 | Variants and local search | Standard library only |
| Text editor | Create mock profiles | Any editor |
| Local directory | Hold the lab files | Separate from personal files |
| Browser profile | Read platform documentation | Dedicated research profile |

No HTTP library is needed. The lab deliberately avoids network requests. That removes rate limits and terms-of-service concerns from the learning exercise.

Optional tools include a static file server for viewing mock pages in a browser. Use a local loopback address only if that option is chosen. Never expose the lab directory to a network interface.

## Environment Setup

Create a directory named `username-reuse-lab`. Inside it create `profiles`, `notes`, and `index`. The `profiles` directory holds mock profile pages. The `notes` directory holds the persona sheet, the manifest, and the findings. The `index` directory holds any generated search output.

Choose a distinctive synthetic handle. `osintlab2026` works well because it is long and unlikely to collide. Choose two variants. A variant with an underscore and a variant without the year are enough. Do not generate hundreds of variants.

Write the persona sheet before creating profiles.

```text
Handle: osintlab2026
Variants: osintlab2026_lab, osintlab
Purpose: local username reuse practice only
No real person, no real platform account, no credentials
Cleanup date: end of lab session
```

Write a scope statement into `notes/scope.txt`.

```text
Scope: local mock profile pages and a synthetic handle only.
No public platform queries, no logins, no private profiles, no real people.
```

The two files take a minute to write and prevent most scope errors.

## Scope and Authorization

The lab is entirely local. A mock profile is a text file that imitates the public fields of a profile page. It is not a real account. The learner controls every file. No content is collected from another person.

Do not adapt the exercise into a bulk checker for real handles. Do not submit a real handle to a public tool. Do not create an account on a platform that forbids synthetic accounts. If the learner wants to see how a real profile page looks, read public documentation or a page the learner already owns.

If the local search finds a string that was not planted, treat it as an artefact of the lab. Record it as a false positive. Do not try to identify anyone from it. The lab has no real subjects.

## Procedure

1. Create the lab directories and the two scope files.
2. Create three mock profile files for the primary handle. Put different public-style details in each.
3. Create one mock profile file for a variant handle with no corroborating detail.
4. Create one mock profile file that uses a similar handle belonging to a different synthetic persona. This is the false positive plant.
5. Write the manifest listing every file, the handle it contains, and the corroborating details it includes.
6. Generate variants of the primary handle with a short Python script.
7. Search the `profiles` directory for each variant.
8. Record the exact file names that match.
9. For each match, compare the public details with the persona sheet.
10. Assign a confidence term using the rules in [[Username-Reuse]].
11. Count true hits, missed plants, and false positives.
12. Write a findings note with one explicit limitation.
13. Delete the lab directory at cleanup.

Steps two to five plant the ground truth. Steps seven to ten simulate discovery and assessment. Step eleven calibrates the method. The sequence is short enough to repeat with a different handle if the learner wants a second trial.

### Designing the mock profiles

A mock profile should contain fields that a real public profile might show. A handle, a display name, a short biography, and a link are enough. Keep each field clearly synthetic. Do not copy a real person's biography or photograph.

Profile one can include the synthetic email address. Profile two can include a link to a local page controlled by the persona. Profile three can contain only the handle. That gives three different corroboration levels. The variant profile has no extra detail. The false positive profile uses a similar string and a different display name.

Write each profile as plain text. A fixed structure makes parsing easy. A sample structure is shown below.

```text
platform: synthetic platform A
handle: osintlab2026
display name: OSINT Lab Student
biography: lab persona for email exercises
link: none
```

The sample has no real data. It is a teaching artefact.

## Commands and Code

### Generating variants

```python
HANDLE = "osintlab2026"

def variants(handle):
    """Return a small set of synthetic handle variants."""
    return {
        handle,
        handle.replace("2026", ""),
        f"{handle}_lab",
    }

for value in sorted(variants(HANDLE)):
    print(value)
```

The code uses a set to remove duplicates. It prints three candidate strings. The output is illustrative because the input is fixed. The code is labelled NOT_TESTED. Do not expand this into a bulk generator for names that belong to other people.

### Searching local profiles

```python
from pathlib import Path

ROOT = Path("./profiles")

def search(handle):
    """Return file names containing an exact synthetic handle."""
    found = []
    for path in ROOT.glob("*.txt"):
        text = path.read_text(encoding="utf-8")
        if f"handle: {handle}" in text:
            found.append(path.name)
    return found

for candidate in sorted(variants(HANDLE)):
    hits = search(candidate)
    print(f"{candidate}: {hits}")
```

The code reads each profile file and looks for an exact field match. It returns the file names. The output is illustrative because the files are created by the learner. The code is labelled NOT_TESTED.

The exact field match avoids a common error. A substring search would match `osintlab2026_lab` when looking for `osintlab2026`. That would create a false positive. The lab uses a field match so that the learner can see the effect of precision.

### Counting results

```python
def classify(hits, planted):
    """Compare observed hits with the manifest."""
    true_hits = sorted(set(hits) & set(planted))
    false_positives = sorted(set(hits) - set(planted))
    missed = sorted(set(planted) - set(hits))
    return true_hits, false_positives, missed
```

The function uses set operations. Intersection gives true hits. Difference in one direction gives false positives. Difference in the other gives missed plants. The code is illustrative and is labelled NOT_TESTED. It is a small self-check for the lab logic.

### Confidence rules

Apply simple rules to each hit. A bare handle match is low confidence. A handle plus one independent public detail is medium confidence. A handle plus two independent public details is high confidence within the lab. Do not apply high confidence to a real person on the basis of a handle alone.

Write the confidence next to each row in the findings table. State the reason in one short phrase. A reader should be able to follow the rule without asking the learner.

### Optional: comparing with a documented platform search

A learner may want to see how a real platform describes its profile search. Read the official documentation for one platform and record what the search covers. Do not run a bulk query. Do not check a real person's handle. The purpose is to compare the documented behaviour with the local mock.

Write two columns in the notes. The first lists what the mock search did. The second lists what the documented platform search does. Differences are expected. The platform may require a session. It may rank results rather than return exact matches. It may hide profiles that are not public. These differences explain why a local lab cannot fully prepare a student for real work.

Record the documentation URL and the access date. Platform documentation changes often. A note without a date may be misleading later. Do not paste a long quote from the documentation. Summarise the relevant point in one sentence.

### Building the findings table

A findings table keeps the result readable. Use one row per matched file. The columns are file name, matched handle, corroborating detail, confidence, and reason. A short reason such as "handle only" or "published synthetic address" is enough.

Add a second table for the counts. The columns are true hits, false positives, and missed plants. Fill each with a number and a one-sentence explanation. A missed plant with no explanation is a lost learning opportunity. Write why the pattern missed it. Common reasons include a variant spelling and an obfuscated string.

Add a final paragraph that states the boundary. Say that the results describe local files created for the lab. Say that no real profile was examined. Say that the confidence ratings apply only inside the lab. That paragraph makes the report safe to share.

### Why the manifest must stay outside the profile directory

The manifest is ground truth. If it sits inside the directory being searched, the lab search will find it. That creates an unintended hit and distorts the counts. Keep it in `notes`, which the search function does not read. This is a small design detail with a large effect on the quality of the result.

The same rule applies to the persona sheet and the scope statement. Any file that describes the lab should be outside the artefact directory. A learner who places the manifest inside `profiles` will see a match that looks like a planted profile. The correct response is to move the file and rerun the search, not to adjust the counts by hand.

### Common lab errors and fixes

A frequent error is a pattern that treats underscores as word boundaries. That can split a handle into pieces and produce partial matches. Use an exact field comparison instead. A second error is reading files with the wrong encoding. Use UTF-8 explicitly and catch decode errors. A third error is forgetting to include the variant files in the manifest. If a variant file is not listed, a correct hit will be counted as a false positive.

A fourth error is assigning high confidence because a handle looks distinctive. Distinctiveness helps in the lab but does not replace corroboration. A fifth error is keeping the lab directory after the exercise. Cleanup removes the risk that a mock profile is mistaken for a real one. Fix each error in the notebook rather than silently changing the result.

### Explaining the result to a peer

A peer review is useful. Hand the findings table to another learner without the manifest. Ask them to state which profiles belong to the persona. They will rely on the corroborating details. Compare their answer with the manifest. Any disagreement is a discussion point.

This exercise shows why evidence must be visible. If the table does not include the corroborating detail, the peer cannot reproduce the confidence rating. Add the detail. If the peer still disagrees, the confidence rule may be unclear. Rewrite the rule in one sentence. The goal is a report that another person can follow without asking questions. A final check is to read the findings note without looking at the code. If every claim names a file or a field, the note is ready. If a claim appears without a source, remove it or add the source. This habit transfers directly to real reports, where an unsourced claim is the most common weakness. A clean findings note is more valuable than a long one, because a reviewer can verify every line. A reviewer who can reproduce the result without opening the manifest has a report that can be shared as a teaching example. That is the standard to aim for in this lab and in later work. A second run with a different handle is useful if time allows. Compare the false positive counts between runs. The difference usually comes from handle length rather than tool quality. Keep the second run separate in the notebook. Do not merge the two sets of counts, because the planted handles were different. A learner who compares them side by side will see that the method is stable while the data changes. That observation is a better outcome than a perfect score on one run.

## Expected Output

The primary handle should match three profile files. The variant without the year should match one file. The underscore variant should match one file. The false positive profile should match only if the learner used a loose substring pattern. These outcomes are illustrative because the learner writes the files.

The confidence column should show low confidence for the handle-only profile. It should show medium confidence for the profile with an address or a link. No row should show high confidence unless two independent details were planted. If a row does show high confidence, check that the details are truly independent.

The count table should contain at least one missed plant if the learner used a narrow pattern. That is a valid result. It shows the cost of precision. A learner who finds everything with a loose pattern should examine the false positive count instead.

## Interpretation

The lab shows that discovery and corroboration are different steps. Discovery found file names. Corroboration compared public details. A result that stops after discovery stays low confidence. A result that includes corroboration can be raised.

The lab also shows that the same string can appear under different personas. The false positive plant used a similar handle and a different display name. A careful reader saw the display name and rejected the match. A careless reader trusted the string. That is the main lesson of [[Username-Reuse]].

The lab is easier than reality. The handle is distinctive. The files are local. The manifest gives ground truth. A real investigation has none of those advantages. Write that limitation in the findings note.

## Limitations

No public platform is queried. The lab cannot show how a real platform search ranks results. It cannot show a login wall, a rate limit, or an API change. It cannot show how a platform handles a renamed account. Those topics are described in [[Public-Account-Discovery]] and in `06-Social-Media-OSINT/`.

All code and output are illustrative. No command was executed in this environment. The code is labelled NOT_TESTED. The learner's own files will produce different results.

Confidence in the lab is calibrated by a manifest. Real work has no manifest. Do not carry a high confidence rating from this lab into a real case without independent corroboration.

## Cleanup

1. Delete the `profiles` directory and all mock files.
2. Delete the `index` directory and any search output.
3. Delete the persona sheet and the manifest, or archive them without personal data.
4. Close the dedicated browser profile if one was created.
5. Confirm that no mock profile was copied to a public location.
6. Record the cleanup date.

Cleanup matters because a mock profile left in a shared folder can be mistaken for a real artefact. It can also be indexed if the folder is synced. Confirm deletion rather than assuming it.

## Review Questions

1. Why is a field match better than a substring match in this lab?
2. What is the difference between a true hit and a corroborated hit?
3. Why does a handle-only match stay at low confidence?
4. What did the false positive plant teach?
5. Why can a high lab confidence not be carried into a real investigation?
6. Which step in the procedure created ground truth?
7. How would a renamed account affect a real handle search?
8. State two rules from the scope statement and explain why they matter.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP Foundation. 2026. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. 2026. Accessed 2026-11-27.
- [GitHub Docs — Account and profile](https://docs.github.com/en/account-and-profile) — GitHub. 2026. Accessed 2026-11-27.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. 2026. Accessed 2026-11-27.
