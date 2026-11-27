---
title: Basic Search Queries Lab
aliases:
  - Basic Operators Practice Lab
tags:
  - osint
  - google-dorking
  - lab
  - basic-operators
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Basic Search Queries Lab

> [!info]+ Key idea
>
> Practice seven basic operators on a controlled local page and a domain you own. Build each query, run it manually, and record what changed before you combine operators.

## Objective

This lab trains the seven basic operators introduced in [[Basic-Search-Operators-Overview]]. By the end you can:

1. Build an exact phrase query with double quotation marks.
2. Remove noise with the minus sign.
3. Join alternatives with uppercase `OR`.
4. Explain why the asterisk wildcard is unreliable.
5. Use parentheses to fix query scope.
6. Apply a date window with `after:` and `before:`.
7. Apply a Results Language Filter and record the setting.

You will work first with a synthetic local page, then with a public page on a domain you own. You will keep a query ledger with one row per test.

## Difficulty

Beginner. You need no command-line experience beyond running a short Python script. The main challenge is careful observation, not technical complexity.

## Prerequisites

- Read [[Exact-Phrase-Searches]], [[Excluding-Terms]], [[OR-Searches]], [[Wildcards-in-Search]], [[Grouping-Queries]], [[Date-Filters]], and [[Language-Filters]].
- A browser with a dedicated research profile. Do not use your personal profile.
- A domain you own or a project where you have written permission to review public pages. If you have none, use the synthetic local page only and skip all live searches.
- Python 3.8 or later for the logging script.

## Required Tools

- A modern browser with access to Google Search.
- A text editor.
- Python 3.8 or later, standard library only.
- A folder for your lab files.
- Optional: a local static file server if you want to view the synthetic page in a browser.

## Environment Setup

Create a working folder and a synthetic test page. The page contains controlled sentences so you know exactly what should match.

```bash
mkdir -p osint-dorking-lab
cd osint-dorking-lab
cat > test_page.txt <<'EOF'
Title: Example Campus Guide

The library opens at eight every weekday.
The annual report 2025 is now public.
The old draft copy is not current.
EOF
ls -l
```

Explanation:

- `mkdir` creates the lab folder and `cd` enters it.
- The `cat` block writes a small text file with known phrases. It is not a live web page, but it gives you fixed strings for comparison.
- `ls -l` confirms the file exists. You should see `test_page.txt` with a non-zero size.

Next, create a query log template with Python.

```python
from pathlib import Path

header = "iteration\toperator\tquery\tchange\tobservation\tdecision\n"
Path("query_log.tsv").write_text(header, encoding="utf-8")
print("Created query_log.tsv")
```

Explanation: the script writes a tab-separated header with six columns. Expected output: `Created query_log.tsv`. No network access occurs.

## Scope and Authorization

Authorized targets for this lab:

- The synthetic file you just created.
- Public pages on a domain you own.
- A controlled test site provided by your course or organisation.

Out of scope:

- Any third-party system you do not own or have written permission to review.
- Queries designed to find credentials, private documents, secrets, or vulnerable systems.
- Any interaction with a page beyond reading it.

> [!warning]+ Stop condition
>
> If a query produces a result that looks like a credential, a private document, or a sign of a vulnerable system, stop. Do not open it, do not copy it, and record only that you stopped. Report the situation to the lab owner.

## Procedure

Follow the loop shown in the diagram. Each iteration changes one thing.

```mermaid
flowchart TD
  A["Choose one operator"] --> B["Build a query on owned material"]
  B --> C["Run it manually in the browser"]
  C --> D["Record observation in the log"]
  D --> E{"More operators to test"}
  E -->|Yes| A
  E -->|No| F["Write the interpretation"]
```

The diagram shows a single loop. Do not combine operators until every individual one has been tested.

1. Exact phrase. Search the sentence from your synthetic file inside quotes: `"the library opens at eight"`. If you are using a live owned page, add `site:yourdomain` after testing locally. Record whether the result text matches the sentence exactly.
2. Exclusion. Add a minus term for a word you know appears in a different page: `"annual report" -draft`. Compare with the query without the minus. Record what disappeared.
3. `OR`. Join two known phrasings: `"annual report" OR "yearly report"`. Run each phrase alone first, then together. Confirm that results from both appear.
4. Wildcard. Try `"the library opens at * every weekday"`. Record whether the engine filled the gap or ignored the asterisk. Then switch to explicit `OR` alternatives and compare.
5. Grouping. Build `site:yourdomain ("campus guide" OR "student handbook")`. Draw the intended scope in words before you run it. Confirm both phrases are limited to your domain.
6. Date window. Search a public page you published in a known month with `after:YYYY/MM/01 before:YYYY/MM/31`. Read the publisher's date and compare it with the window.
7. Language filter. Run one query with no filter, then apply Tools to Any language and choose one language. Record the setting and the difference you observed.

For each step, append one row to `query_log.tsv` using the helper below.

## Commands and Code

The helper script appends a row to the log with a UTC timestamp.

```python
import csv
from datetime import datetime, timezone
from pathlib import Path

row = {
    "iteration": 1,
    "operator": "exact-phrase",
    "query": '"the library opens at eight"',
    "change": "first query, no operators combined",
    "observation": "describe what you saw, do not invent a count",
    "decision": "keep",
}

with Path("query_log.tsv").open("a", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=list(row), delimiter="\t")
    writer.writerow(row)

print(f"Logged iteration {row['iteration']}")
```

Explanation:

- `row` holds one observation. Edit it for each test.
- `open` with mode `a` appends rather than overwriting.
- `DictWriter` writes fields in the same order as the header.
- Expected output: `Logged iteration 1`. This is illustrative; it depends on the row you supply.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a missing column in the file produces a mismatch; recreate the file with the header script if needed. Limits: the script records your words only. It does not check whether the query behaved as intended.

## Expected Output

You should produce:

- A folder with `test_page.txt`, `query_log.tsv`, and any notes you create.
- Seven or more log rows, one per operator.
- A short written answer for each step describing what you observed.

Illustrative log entries might state that the exact phrase matched a known sentence, that the minus term removed a page containing `draft`, or that the wildcard was ignored. These are examples of the kind of statement to write. They are not captured search results. Never copy them into a report as if you observed them.

## Interpretation

Answer these questions in your notes:

1. Which operator narrowed the result set most on your domain? Which narrowed it least?
2. Did the wildcard work? What evidence supports your answer?
3. Did grouping change which pages appeared? How do you know?
4. Did the date window match the publisher's date? If not, which date did the engine appear to use?
5. Did the language filter remove pages you expected to see?

Separate three kinds of statements:

- Observed: "the page opened and contained the sentence".
- Source claim: "the page states that the library opens at eight".
- Assessment: "this page is a reliable source for opening hours because it is the official domain".

A result list is a candidate set. A page you opened is a source. Only the second can support a citation.

### Extended practice with the seven operators

Repeat the seven tests in a different order on a second date. You will notice that the result sets are not identical. Record the date and settings again. This comparison demonstrates that a query is a snapshot, not a permanent fact about a site.

Add one extra test for each operator that failed in your first run. If the wildcard was ignored, try a different phrase shape and record the outcome. If grouping produced an unexpected set, test the group alone. If a date window removed a known page, widen it by a day. These follow-up tests turn a failed exercise into a learning record.

Finally, write a short method paragraph. State that you used a dedicated browser profile, a domain you own, manual searches at a human pace, and a local log. State which operators you verified on known content. State that you did not automate query submission and did not target third-party systems. That paragraph is what makes the lab reproducible and safe to repeat.

### Reflecting on the operator set

Write one paragraph for each operator describing the moment you understood what it did. For the exact phrase, that moment may have been when a loose query narrowed. For exclusion, it may have been when a page you needed vanished. For `OR`, it may have been when results from two different phrasings appeared together. These reflections are not decoration. They help you choose the right operator in a future investigation instead of trying all of them at random.

Also write one paragraph about a failure. Choose the test that behaved least as you expected and describe what you did next. Did you simplify the query, test it alone, or abandon it? Recording the recovery is as valuable as recording the success, because real research contains more failures than clean runs.

### Building a personal operator map

Create a small table in your notes with four columns: operator, question it answers, failure mode, and verification method. Fill it from your own experience in this lab, not from memory. For exact phrases, the question is about wording and the failure mode is over-long phrases. For exclusion, the question is about noise and the failure mode is a template word. For `OR`, the question is about vocabulary and the failure mode is an over-broad alternative. Add rows for grouping, dates, and language.

This map becomes a reference for later modules. When you face a new research question in Module 3 or Module 4, look at the map first. Choose the operator whose question matches yours, then apply the verification method you recorded. This is faster and more reliable than trying operators at random.

End the lab by writing one sentence about what you would do differently next time. Perhaps you would record counts consistently. Perhaps you would test each operator on a known page before using it on an unknown one. That sentence is the learning outcome.

## Limitations

- The synthetic file is not indexed, so live search steps must use a real owned domain.
- Google rewrites titles and assembles snippets, so a displayed result is not the page itself.
- Operator support changes. The wildcard and any undocumented form must be tested each time.
- Date windows rely on an estimated last-updated date.
- Results vary by region, language, and personalisation. A colleague may see a different set.
- This lab does not measure how many pages exist on a domain.

## Cleanup

1. Close any extra browser tabs and remove search history from the research profile if your policy requires it.
2. Keep `query_log.tsv` as a record, or delete the folder if the exercise is complete and no record is needed.
3. Do not publish screenshots that contain private bookmarks or account information.
4. If you created any public test page, confirm with its owner before removing it.

## Review Questions

1. Why must the minus sign touch the word with no space?
2. Why is uppercase `OR` preferred over lowercase `or`?
3. What evidence tells you that a wildcard worked?
4. How does grouping change the scope of a mixed query?
5. Why is a date window not proof of when an event happened?
6. What is the difference between a candidate set and a source?
7. Why is the wildcard considered unreliable in Google Search?

## References

- [Refine Google searches](https://support.google.com/websearch/answer/2466433) — Google Search Help, 2025. Accessed 2026-11-27.
- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
- [Use Results Language Filter for Google Search](https://support.google.com/websearch/answer/13485060) — Google Search Help. Accessed 2026-11-27.
- [How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
