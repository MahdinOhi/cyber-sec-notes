---
title: Resource Metadata Validator
module: References and Resources
category: Useful Links
resource_type: script-guide
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - automation
  - yaml
  - frontmatter
  - validation
url: https://pyyaml.org/wiki/PyYAMLDocumentation
related_modules:
  - 15-References-and-Resources/
---

# Resource Metadata Validator

> [!info]+ Key idea
>
> This script checks frontmatter fields and required sections in resource notes. It catches missing metadata before a note is published in the vault.

## 1. Purpose

Every resource note in this module carries the same frontmatter fields. The fields make notes searchable and comparable. A missing field is easy to overlook when a note is written by hand.

The validator reads every Markdown file in a folder. It parses the YAML frontmatter, checks required fields, checks the status value against the allowed set, checks the verification date format, and confirms that the exact Key idea callout and References heading exist. It writes a CSV of problems and returns a non-zero exit code when any problem is found.

The script does not fix anything. It reports. That keeps the human responsible for accuracy.

> [!warning]+ Limits of validation
>
> A passing check does not mean the content is correct. It means the required structure exists. Technical claims still need human review and source verification.

## 2. Prerequisites and Dependencies

- Python 3.8 or newer.
- The `PyYAML` package. The code uses `yaml.safe_load`, never the unsafe loader.
- A folder of Markdown notes with YAML frontmatter.

### 2.1 Installation

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it on Linux or macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the single dependency:

```bash
python3 -m pip install PyYAML
```

On Windows PowerShell:

```powershell
py -m pip install PyYAML
```

To make the dependency reproducible, create `requirements.txt` with one line:

```text
PyYAML
```

Then install with:

```bash
python3 -m pip install -r requirements.txt
```

No API key or environment variable is needed.

## 3. Complete Code

Save as `validate_metadata.py`.

```python
#!/usr/bin/env python3
"""Validate frontmatter and required sections in resource notes."""

import argparse
import csv
import datetime as dt
import sys
from pathlib import Path

import yaml

REQUIRED = [
    "title", "module", "category", "resource_type", "difficulty",
    "status", "last_verified", "tags", "url", "related_modules",
]
STATUSES = {
    "ACTIVE", "MAINTAINED", "OUTDATED", "ARCHIVED",
    "BROKEN", "UNVERIFIED", "REVIEW_REQUIRED",
}
KEY_IDEA = "> [!info]+ Key idea"


def frontmatter(text):
    lines = text.splitlines()
    if not lines or lines[0].strip() != "---":
        return None, "missing frontmatter"
    for index in range(1, len(lines)):
        if lines[index].strip() == "---":
            try:
                data = yaml.safe_load("\n".join(lines[1:index]))
            except yaml.YAMLError as exc:
                detail = str(exc).splitlines()[0]
                return None, "invalid YAML: " + detail
            if not isinstance(data, dict):
                return None, "frontmatter is not a mapping"
            return data, lines[index + 1:]
    return None, "unclosed frontmatter"


def validate(data, body, name):
    problems = []
    for field in REQUIRED:
        if field not in data or data[field] in (None, "", []):
            problems.append((name, field, "missing or empty", ""))

    status = data.get("status")
    if status and status not in STATUSES:
        problems.append((name, "status", "not in allowed set", str(status)))

    value = data.get("last_verified")
    if value:
        try:
            date = dt.date.fromisoformat(str(value))
            if date > dt.date.today():
                problems.append((name, "last_verified", "future date", str(value)))
        except ValueError:
            problems.append((name, "last_verified", "not YYYY-MM-DD", str(value)))

    url = str(data.get("url", ""))
    if url and not url.startswith(("http://", "https://")):
        problems.append((name, "url", "not an http(s) URL", url))

    if not any(line.strip() == KEY_IDEA for line in body):
        problems.append((name, "body", "missing exact Key idea callout", KEY_IDEA))

    if not any(line.strip() == "## References" for line in body):
        problems.append((name, "body", "missing References section", "REFERENCES"))

    return problems


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("folder", help="Folder containing Markdown notes")
    ap.add_argument("-o", "--output", help="CSV output path for problems")
    args = ap.parse_args()

    root = Path(args.folder)
    if not root.is_dir():
        print("Not a directory: " + str(root), file=sys.stderr)
        return 2

    files = sorted(root.glob("*.md"))
    found = []
    for path in files:
        data, body = frontmatter(path.read_text(encoding="utf-8"))
        if data is None:
            found.append((path.name, "frontmatter", body, ""))
            continue
        found.extend(validate(data, body, path.name))

    out = open(args.output, "w", newline="", encoding="utf-8") if args.output else sys.stdout
    writer = csv.writer(out)
    writer.writerow(["file", "field", "problem", "value"])
    writer.writerows(found)
    if args.output:
        out.close()

    print("Checked " + str(len(files)) + " files, found " + str(len(found)) + " problems")
    return 0 if not found else 1


if __name__ == "__main__":
    sys.exit(main())
```

## 4. Explanation

The `frontmatter` function splits the file into lines. It requires the first line to be three dashes. It walks forward to the closing delimiter. The text between is loaded with `yaml.safe_load`. Safe loading avoids arbitrary object construction from untrusted YAML. The function returns the parsed dictionary and the remaining lines, which become the body.

The `validate` function performs seven checks. It checks each required field. It checks that `status` belongs to the seven allowed values from the learning plan. It checks that `last_verified` parses as an ISO date and is not in the future. It checks that `url` begins with `http://` or `https://`. It checks the exact callout string and the exact References heading.

The `main` function scans only the immediate folder, not subfolders. That matches the layout of `Useful-Links/`. It writes a CSV header and one row per problem. It returns exit code 1 when problems exist, which makes the script usable in a simple automation step.

The allowed status list is taken from the learning plan. It includes `ACTIVE`, `MAINTAINED`, `OUTDATED`, `ARCHIVED`, `BROKEN`, `UNVERIFIED`, and `REVIEW_REQUIRED`.

```mermaid
flowchart TD
  A["Read Markdown file"] --> B["Parse YAML frontmatter"]
  B --> C{"Parsed"}
  C -->|No| D["Record frontmatter problem"]
  C -->|Yes| E["Check fields, status, date, URL"]
  E --> F["Check callout and References"]
  F --> G["Write CSV problem rows"]
  D --> G
```

The diagram shows the validation path. A parse failure stops further checks for that file, which avoids confusing errors.

## 5. Execution

Run against the Useful-Links folder:

```bash
python3 validate_metadata.py "D:/obs-cybersec/15-References-and-Resources/Useful-Links" -o problems.csv
```

On Windows PowerShell:

```powershell
py .\validate_metadata.py "D:\obs-cybersec\15-References-and-Resources\Useful-Links" -o .\problems.csv
```

To see problems on the screen instead of a file, omit the output flag:

```bash
python3 validate_metadata.py ./Useful-Links
```

A successful run prints the number of files checked and the number of problems. Exit code 0 means no problems. Exit code 1 means at least one problem. Exit code 2 means the folder does not exist.

## 6. Output Format

The CSV has four columns:

| Column | Meaning |
|---|---|
| `file` | File name that failed. |
| `field` | Field or section that failed. |
| `problem` | Short description of the failure. |
| `value` | Observed value, when useful. |

Illustrative rows, not captured from a real run:

```csv
file,field,problem,value
Example-Note.md,last_verified,not YYYY-MM-DD,27 November 2026
Example-Note.md,body,missing References section,REFERENCES HEADING
```

These rows are labelled illustrative. No execution is claimed.

## 7. Error Handling

- A missing folder produces exit code 2.
- A file without frontmatter produces one problem row.
- Invalid YAML produces a problem row with the first parser message.
- Frontmatter that is not a mapping produces a problem row.
- Missing fields produce one row each.
- A future date produces a problem row. The check uses the local system date, so a machine with a wrong clock may misreport.
- An unreadable file raises an exception. The script does not suppress it. Run it with a readable workspace.

## 8. Security Considerations

- Use `yaml.safe_load`. Never change it to an unsafe loader. Frontmatter is trusted in this vault, but safe loading is the correct habit.
- The script reads local files only. It makes no network requests.
- The output CSV may contain values from notes. Treat it as internal data.
- Do not run the script against a folder of untrusted Markdown from the internet without review.
- No secrets are used. No environment variable is required.

## 9. Rate Limits and Service Terms

No remote service is contacted, so API rate limits do not apply. The script is limited by local disk and CPU. On a vault with hundreds of notes, it still finishes quickly.

If a future version adds URL verification, keep that work in `[[Python-URL-Checker]]` rather than duplicating it here.

## 10. Limitations

- Only the immediate folder is scanned. Subfolders are ignored.
- The callout check is exact. A different but valid callout spelling is reported as missing.
- The References check is exact. A heading with trailing text is reported as missing.
- The script does not check internal links or Mermaid syntax.
- The script does not verify that a URL is reachable.
- The future date check depends on the local clock.
- Code validation is `NOT_TESTED`. The script was written for this note but was not executed here.

> [!note]+ Testing status
>
> `NOT_TESTED`. No execution evidence exists for this script. Output examples are illustrative.

## 11. Testing Method

1. Create a temporary folder with two synthetic Markdown files.
2. Give the first file complete frontmatter, the exact callout, and a References heading.
3. Give the second file a missing `url` field and a bad date string.
4. Run the validator. Confirm it reports two problems for the second file and none for the first.
5. Remove the closing delimiter from the first file and re-run. Confirm the frontmatter problem appears.
6. Add `status: VERIFIED` to a test file. Confirm it is reported as not in the allowed set.
7. Confirm exit code 1 when problems exist and 0 when none exist.
8. Delete the temporary folder after testing.

Use synthetic notes only. Do not test by damaging real vault files.

## Worked Example

A learner has written a new resource note. They set the status to `ACTIVE` but forget the `related_modules` field. They also write the date as `27 November 2026`. The note reads well. A human might miss both problems.

They run the validator. It reports two problems for that file. The first says the `related_modules` field is missing or empty. The second says `last_verified` is not in the expected format. The learner adds the field and changes the date to `2026-11-27`. They run the validator again. The file no longer appears in the CSV.

A second example involves a status value. The learner writes `VERIFIED` because that word feels correct. The allowed set does not contain it. The problem row is clear. The learner changes the value to `ACTIVE` because the URL was checked. If it had not been checked, `UNVERIFIED` would be correct.

A third example uses a file with malformed YAML. The parser fails and the validator records one problem. No field checks are attempted. That is correct because a broken frontmatter block cannot be trusted.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| `[[Python-URL-Checker]]` | Script guide | Checking URL responses | Does not read notes |
| `[[Broken-Link-Report]]` | Script guide | Presenting check results | Does not read notes |
| This validator | Script guide | Checking note structure | Does not check truth |
| Learning plan | Project document | Defining allowed statuses | Not executable |

The three scripts form a small maintenance toolkit. One gathers evidence. One presents evidence. One checks document structure. Keeping them separate makes each one easy to understand.

## Common Mistakes and Misconceptions

1. Believing a clean report proves accuracy. It proves structure only.
2. Adding more fields to every note. The style guide warns against unnecessary metadata.
3. Changing the status to `ACTIVE` without a fresh check. The status should reflect evidence.
4. Running the script on subfolders and expecting coverage. Only the immediate folder is scanned.
5. Using an unsafe YAML loader for speed. That is a security mistake.

## Glossary and Source Notes

Frontmatter is YAML metadata at the top of a Markdown file. Obsidian reads it for properties and search.

An allowed set is a list of valid values for a field. The status field uses the seven values from the learning plan.

An ISO date has the form `YYYY-MM-DD`. The validator uses the standard library date parser to check it.

Safe loading means parsing data without constructing arbitrary objects. `yaml.safe_load` provides that behaviour.

A problem row is one line in the output CSV. Several rows can refer to the same file.

## Practice Exercises

1. Create two synthetic notes, one clean and one broken.
2. Run the validator and confirm the problem count.
3. Fix the broken note and confirm a clean run.
4. Add a future date and confirm that it is reported.
5. Add a status value that is not in the allowed set and confirm the message.

## Frequently Asked Questions

Does it scan subfolders? No. It scans the immediate folder. That matches this module's layout.

Does it check Mermaid syntax? No. Validate diagrams separately.

Why does an exact callout string matter? The vault uses a consistent Key idea block. An exact check catches spelling drift.

What does exit code 1 mean? At least one structural problem was found. That is useful in a simple automation step.

Can the script use a hidden folder? Only if the folder is passed explicitly and contains Markdown files.

## Additional Reference Material

A learner who wants to extend the script might consider checks for duplicate titles, broken internal links, or unused fields. Each of those is a separate feature. Do not add them without a clear need. The smallest tool that solves the stated problem is the right tool.

Internal link checking is a different problem because it requires resolving note names across the vault. It would need a note index and careful handling of aliases. That work belongs in a separate script.

A passing check is not a quality guarantee. Structure is not truth. Technical claims still need sources and human review.

## Final Review Notes

The code uses only the standard library plus PyYAML. No network access occurs. No credentials are needed. The output CSV is internal data. Run the script from a trusted workspace, fix the reported problems in the notes, and re-run until the count is zero.

## Final Reminder

The validator is a structure check, not a quality check. It reports what is missing. It does not judge whether the technical content is right. A note can pass every check and still contain a wrong URL, an unverified claim, or a false statement. That is why the vault workflow ends with a human review.

Keep the output CSV outside the vault until it has been read. Fix the reported problems in the notes, run the script again, and stop when the count is zero. Do not add fields to every note just to satisfy a script. The style guide warns against unnecessary metadata.

The script was written for this note and was not executed here. Code validation is NOT_TESTED. Output examples are illustrative. Use synthetic notes for the first run.

## Closing Note

A clean validation run is a small but real improvement. It means the next reader can filter, sort, and trust the basic shape of every note in the folder. That is the purpose of a convention. The script keeps the convention visible without changing any technical content.

## References

- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) — PyYAML project. Accessed 2026-11-27.
- [csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [pathlib module documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Listed in official documentation. Accessed 2026-11-27.
