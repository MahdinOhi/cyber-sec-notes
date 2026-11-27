---
title: Operator Combination Lab
aliases:
  - Multi-Operator Query Practice
tags:
  - osint
  - google-dorking
  - lab
  - advanced-operators
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Operator Combination Lab

> [!info]+ Key idea
>
> Build one combined query step by step on a domain you own. At each step, record what changed. The final query is useful only if you can explain the effect of every operator in it.

## Objective

This lab applies [[Operator-Combinations]] in a controlled way. By the end you can:

1. Start from a plain phrase and add operators one at a time.
2. Use parentheses to fix the scope of an `OR` group.
3. Combine a domain limit with a field operator and a date bound.
4. Diagnose an over-constrained query by removing the last operator.
5. Explain why a combination cannot return pages that are not indexed.

The target is a public page or section on a domain you own. All queries are benign.

## Difficulty

Intermediate. You need familiarity with the basic operators from [[Basic-Search-Operators-Overview]] and the advanced operators from [[site-Operator]], [[intitle-and-allintitle]], and [[before-and-after-Operators]].

## Prerequisites

- Complete [[Basic-Search-Queries-Lab]] or show equivalent experience.
- A domain you own with at least a few public pages.
- A research browser profile.
- Python 3.8 or later for the local builder and validator.
- A plain-language research question, for example: "Does our public site still index the 2025 safety guide PDF?"

## Required Tools

- Browser with Google Search access.
- Text editor.
- Python 3.8 or later, standard library only.
- Optional: Search Console access for the owned domain.

## Environment Setup

Create a folder and a specification file for your question.

```bash
mkdir -p osint-combination-lab
cd osint-combination-lab
python3 -c "from pathlib import Path; Path('spec.txt').write_text('domain: example-training.edu\nphrase: field guide\ntitle_word: safety\nfile_type: pdf\nafter: 2025/01/01\n')"
cat spec.txt
```

Explanation:

- `mkdir` and `cd` create and enter the working folder.
- The `python3 -c` command writes a small specification file with six lines.
- `cat` prints it. You should see the six key-value lines. Replace the example values with your own owned domain and real public content.

Create a results log with a header.

```python
from pathlib import Path

header = "step\tquery\toperator_added\tobserved_count_or_note\tdecision\n"
Path("combination_log.tsv").write_text(header, encoding="utf-8")
print("Created combination_log.tsv")
```

Explanation: the script writes a tab-separated header. Expected output: `Created combination_log.tsv`. No network call is made.

## Scope and Authorization

Authorized:

- Public pages and documents on the domain you own.
- Controlled test material provided by your course.
- Manual searches in a research browser profile.

Prohibited:

- Any query intended to find credentials, private documents, secrets, or vulnerable systems on a third-party site.
- Automated submission of queries to Google.
- Accessing anything behind a login you are not authorized to use.

> [!warning]+ Over-constraint is not a finding
>
> If your combined query returns nothing, the correct response is to remove the last operator and test again. An empty result set does not prove that a page is missing or removed.

## Procedure

Follow the layered build shown here.

```mermaid
flowchart TD
  A["Plain phrase"] --> B["Add site limit"]
  B --> C["Add one field operator"]
  C --> D["Add document type or date"]
  D --> E["Add exclusion if needed"]
  E --> F["Verify with Search Console"]
  F --> G["Record final query"]
```

1. Run the plain phrase from your specification. Record what you see.
2. Add `site:` with your domain. Record the change.
3. Add `intitle:` or `inurl:` with one word. Confirm the field behaves as expected by opening a result and reading the title or URL.
4. Add `filetype:` only if your question concerns a document. Confirm by opening the file.
5. Add a date bound with `after:` and, if needed, `before:`. Read the publisher's date on each result.
6. If noise remains, add one exclusion. Check that the excluded word is not part of the site template.
7. If you need two alternatives, wrap them in parentheses with `OR`. Test the group alone first.
8. If the result set is empty, remove the operator added in the last step and try again.
9. For a page you own, confirm indexing with Search Console URL Inspection. Record that separately from the search result.

Append one row to `combination_log.tsv` after every step. Write "not recorded" if you did not count results.

## Commands and Code

The local builder creates a query from a specification dictionary and writes it to a file for manual use.

```python
from pathlib import Path
from urllib.parse import quote_plus

spec = {
    "domain": "example-training.edu",
    "phrase": "field guide",
    "title_word": "safety",
    "file_type": "pdf",
    "after": "2025/01/01",
    "negative": None,
}

parts = [f'site:{spec["domain"]}']
if spec["title_word"]:
    parts.append(f'intitle:{spec["title_word"]}')
if spec["phrase"]:
    parts.append(f'"{spec["phrase"]}"')
if spec["file_type"]:
    parts.append(f'filetype:{spec["file_type"]}')
if spec["after"]:
    parts.append(f'after:{spec["after"]}')
if spec["negative"]:
    parts.append(f'-{spec["negative"]}')

query = " ".join(parts)
url = "https://www.google.com/search?q=" + quote_plus(query)

Path("final_query.txt").write_text(query + "\n" + url + "\n", encoding="utf-8")
print(query)
print(url)
```

Explanation:

- `spec` is the input. Set a value to `None` to skip that operator.
- Each conditional adds one operator in a fixed order.
- `quote_plus` encodes the query for a URL, but nothing is submitted.
- `final_query.txt` holds the plain query and a ready URL.

Expected output: two printed lines. For the illustrative specification the query is `site:example-training.edu intitle:safety "field guide" filetype:pdf after:2025/01/01`. This is illustrative, not a captured result.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a missing key raises a key error. Limits: the builder does not validate operator support. Verify in the browser.

## Expected Output

Your folder should contain:

- `spec.txt` with your research question parameters.
- `combination_log.tsv` with one row per step.
- `final_query.txt` with the query you chose.

Your log should show a clear sequence. For example, the first row might record a broad phrase, the second a domain-limited version, and later rows the effect of each added operator. Actual observations must come from your own searches. Do not copy counts from this note.

## Interpretation

Answer these questions:

1. Which operator removed the most results? Which removed the least?
2. Did `intitle:` match the page's actual HTML title when you opened it?
3. Did the file type match the real content type?
4. Did the date bound agree with the publisher's date?
5. Was any operator ignored? What is your evidence?
6. Could a page be absent because it is not indexed rather than because of your query?

Write a short conclusion that names the final query and states what it does. Use careful language: "this query returns pages on our domain whose title contains the given word and whose text contains the phrase". Avoid claiming it returns every such page.

### Extended verification of the final query

Once you have a final query, test its parts. Remove the date bound and confirm what returns. Remove the field operator and confirm what returns. Remove the file type and confirm what returns. Each removal tells you what that operator contributed. Record the results in the log as a final block of iterations.

Build a second query that should return the same key pages using different operators. For example, replace a title word with a body phrase. If the two queries agree on the important URLs, note that agreement. If they disagree, investigate the difference before writing a conclusion. Agreement across two shapes is a reasonable way to raise confidence in a candidate page.

Write a short paragraph describing the intended scope of the final query in plain language. A colleague should be able to read that sentence and predict roughly what the query will return. If they cannot, simplify the query. State the date and the settings beside the string, because results change over time.

### Recording the weakest link

In every combined query, one operator is usually the weakest. It may be an undocumented operator, a field that is often rewritten, or a date bound built on an estimate. Identify that operator in your log and state why it is weak. When you report the result, lower your confidence accordingly. A combined query is only as strong as its weakest condition.

Write a short paragraph about the alternative query you could have used. If you combined a title word with a file type, what would a body phrase plus a domain limit have shown? You do not need to run it, but naming it shows that you considered more than one path. A researcher who can describe two methods is less likely to overtrust one.

### A second construction exercise

Repeat the build with a different question on the same domain. Choose a public HTML page instead of a PDF. Build a query with a domain limit, a title word, a body phrase, and a date bound. Do not add a file type. Observe how the final set differs from your first exercise. Record each iteration with the same log format.

Now compare the two logs. Which operators were useful in both questions? Which were useful in only one? You will likely find that the domain limit is always useful, while field and type operators depend on how the site is organised. That observation is the point of the exercise: there is no universal best query, only a query that fits a question and a site.

Write a closing paragraph that names the final query for each question and states its plain-language scope. Keep both strings in your log with the date. A colleague who reads them should understand why they differ.

### Final review of the method

Read the log from beginning to end as if you had not written it. Check that every iteration has a query, a change, and an observation. Check that no count was invented. Check that the final query contains only operators you can explain. Check that the date and settings appear beside the final string.

Write one sentence stating the scope of the final query in plain language. Write one sentence stating what the query does not establish. A careful researcher can describe both. Keep the log and the final query together so a colleague can repeat the search on the same date.

### One final check

Open one candidate page again after you finish the log. Confirm that it still contains the words and the type you claimed. A result set is a snapshot, and a final read protects the finding from a quiet page change.

### A closing reminder

Keep the log even when a query works on the first attempt. A query you can explain is more useful than a query that merely succeeded, because you can defend it to a reviewer and repeat it on another date.

## Limitations

- `site:` is not a complete inventory of indexed URLs.
- Title and snippet displays may be rewritten.
- Operators are bound by indexing and retrieval limits.
- An unsupported or undocumented operator may be ignored.
- Search results change with region, language, and time.
- A PDF may be indexed without its full text being searchable.

## Cleanup

1. Remove the generated URL from any shared file if it contains internal naming you do not want to share.
2. Keep the logs as evidence of method, or delete the folder when the exercise is complete.
3. Close research tabs and clear the research profile if required by policy.
4. Do not modify the live site during this lab.

## Review Questions

1. Why add operators one at a time?
2. How do parentheses change the meaning of a query with `OR`?
3. What is the fastest way to diagnose an empty result set?
4. Why can a correct query still miss an indexed page?
5. What does a `filetype:` result tell you about content type?
6. Which tool gives an authoritative indexing answer for a page you own?

## References

- [Refine Google searches](https://support.google.com/websearch/answer/2466433) — Google Search Help, 2025. Accessed 2026-11-27.
- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
- [File types Google can index](https://developers.google.com/search/docs/crawling-indexing/indexable-file-types) — Google Search Central. Accessed 2026-11-27.
- [Byline dates](https://developers.google.com/search/docs/appearance/publication-dates) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
