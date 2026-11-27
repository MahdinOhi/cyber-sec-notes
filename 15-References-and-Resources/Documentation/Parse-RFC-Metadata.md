---
title: "Parse RFC Metadata"
module: References and Resources
category: Documentation
resource_type: script
difficulty: intermediate
status: REVIEW_REQUIRED
last_verified: 2026-11-27
tags:
  - automation
  - rfc
  - python
  - metadata
  - rfc-editor
url: https://www.rfc-editor.org/
related_modules:
  - 15-References-and-Resources
---

# Parse RFC Metadata

> [!info]+ Key idea
>
> This Python script fetches the RFC Editor info page for a list of RFC numbers and writes a JSON catalog with title, publication date, status, and obsoletes and updates relationships. It uses only the standard library and is intended for learning labs.

## Purpose

Every RFC note in this domain records the same core facts: number, exact title, publication date, status, obsoletes and updates relationships, and the official URL. Looking those facts up by hand is slow and easy to get wrong. This script automates the lookup and produces a file that can be reviewed before writing.

The script does not write notes and does not decide which status is correct. It produces candidate metadata that a human verifies against the RFC Editor. That distinction matters because a parser can misread a page after a markup change. The workflow in `15-References-and-Resources/LEARNING-PLAN.md` requires verified facts, so the output is an aid, not an authority.

## Dependencies

- Python 3.9 or newer.
- Standard library only: `argparse`, `html`, `json`, `re`, `sys`, `time`, `urllib.error`, `urllib.request`, and `pathlib`.
- Network access to `www.rfc-editor.org`.
- A writable local directory for the cache and output file.

No API key is required. The RFC Editor serves public documents. No third-party package is installed.

## Installation

Copy the code below into a file named `parse_rfc_metadata.py` inside a lab directory. Make sure Python is on the path.

```bash
python3 --version
mkdir -p rfc-lab/cache
# Save the script in rfc-lab/parse_rfc_metadata.py
python3 rfc-lab/parse_rfc_metadata.py --help
```

The script does not modify any vault file. Keep its output outside the vault until a human has reviewed it.

## Complete code

```python
#!/usr/bin/env python3
"""Fetch RFC metadata from the RFC Editor and write a JSON catalog.

Use only in an authorized learning lab. The tool reads public pages and
writes local files. It never modifies the vault.
"""
from __future__ import annotations

import argparse
import html
import json
import re
import sys
import time
import urllib.error
import urllib.request
from pathlib import Path

INFO_URL = "https://www.rfc-editor.org/info/rfc{number}"
ALLOWED_HOST = "www.rfc-editor.org"
USER_AGENT = "vault-rfc-metadata/1.0 (lab use)"

MONTHS = (
    "January|February|March|April|May|June|July|August|"
    "September|October|November|December"
)
DATE_RE = re.compile(r"(?:" + MONTHS + r")\s+\d{4}")
UPDATED_RE = re.compile(
    r"This RFC was updated, see\s+((?:RFC\s*\d+[,\s]*)+)", re.I
)
OBSOLETE_RE = re.compile(
    r"This RFC is now obsolete, see\s+((?:RFC\s*\d+[,\s]*)+)", re.I
)
RFC_NUM_RE = re.compile(r"RFC\s*(\d+)", re.I)
TAG_RE = re.compile(r"<[^>]+>")


def plain_text(markup: str) -> str:
    """Remove tags and unescape entities before pattern matching."""
    without_tags = TAG_RE.sub(" ", markup)
    return re.sub(r"\s+", " ", html.unescape(without_tags)).strip()


def fetch_page(number: int, timeout: float, retries: int, delay: float,
               cache_dir: Path) -> str:
    """Fetch one info page with caching, a delay, and simple retries."""
    cached = cache_dir / f"rfc{number}.html"
    if cached.exists():
        return cached.read_text(encoding="utf-8", errors="replace")

    url = INFO_URL.format(number=number)
    request = urllib.request.Request(url, headers={"User-Agent": USER_AGENT})
    last_error = None
    for attempt in range(retries + 1):
        try:
            with urllib.request.urlopen(request, timeout=timeout) as response:
                if response.status != 200:
                    raise urllib.error.HTTPError(
                        url, response.status, "non-200 response",
                        response.headers, None
                    )
                body = response.read().decode("utf-8", errors="replace")
            cached.write_text(body, encoding="utf-8")
            time.sleep(delay)
            return body
        except (urllib.error.URLError, urllib.error.HTTPError, OSError) as exc:
            last_error = exc
            if attempt < retries:
                time.sleep(delay * (2 ** attempt))
    raise RuntimeError(f"RFC {number}: fetch failed: {last_error}")


def extract_numbers(fragment: str | None) -> list[int]:
    """Turn a phrase such as 'RFC 1122, RFC 3168' into integers."""
    if not fragment:
        return []
    return sorted({int(value) for value in RFC_NUM_RE.findall(fragment)})


def parse_metadata(number: int, markup: str) -> dict:
    """Derive candidate metadata from the info page text."""
    text = plain_text(markup)
    date_match = DATE_RE.search(text)
    updated = extract_numbers(
        UPDATED_RE.search(text).group(1) if UPDATED_RE.search(text) else None
    )
    obsolete = extract_numbers(
        OBSOLETE_RE.search(text).group(1) if OBSOLETE_RE.search(text) else None
    )
    return {
        "number": number,
        "title": "REVIEW_REQUIRED",
        "date": date_match.group(0) if date_match else "REVIEW_REQUIRED",
        "status": "REVIEW_REQUIRED",
        "obsoleted_by": obsolete,
        "updated_by": updated,
        "url": f"https://www.rfc-editor.org/rfc/rfc{number}",
        "info_url": f"https://www.rfc-editor.org/info/rfc{number}",
        "verification": "REVIEW_REQUIRED",
    }


def load_numbers(raw: str) -> list[int]:
    """Read RFC numbers from a comma separated argument."""
    numbers = []
    for item in raw.split(","):
        item = item.strip()
        if item.isdigit() and int(item) > 0:
            numbers.append(int(item))
    return sorted(set(numbers))


def main() -> int:
    parser = argparse.ArgumentParser(description="Fetch RFC metadata")
    parser.add_argument("--numbers", required=True,
                        help="comma separated RFC numbers, for example 791,793")
    parser.add_argument("--output", default="rfc-metadata.json",
                        help="output JSON file")
    parser.add_argument("--cache-dir", default="cache",
                        help="directory for downloaded pages")
    parser.add_argument("--delay", type=float, default=1.0,
                        help="seconds between requests")
    parser.add_argument("--timeout", type=float, default=15.0,
                        help="per request timeout in seconds")
    parser.add_argument("--retries", type=int, default=2,
                        help="retry count for transient failures")
    args = parser.parse_args()

    numbers = load_numbers(args.numbers)
    if not numbers:
        print("No valid RFC numbers supplied", file=sys.stderr)
        return 2

    cache_dir = Path(args.cache_dir)
    cache_dir.mkdir(parents=True, exist_ok=True)
    records = []
    for number in numbers:
        try:
            markup = fetch_page(number, args.timeout, args.retries,
                                args.delay, cache_dir)
            records.append(parse_metadata(number, markup))
        except RuntimeError as exc:
            print(f"warning: {exc}", file=sys.stderr)

    output = Path(args.output)
    output.write_text(json.dumps(records, indent=2) + "\n", encoding="utf-8")
    print(f"Wrote {len(records)} records to {output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Explanation of the code

`INFO_URL` builds the official info page address from a number. `ALLOWED_HOST` documents the only host the tool is designed to contact. `USER_AGENT` identifies the client politely. `MONTHS` and `DATE_RE` locate a publication month and year in the page text.

`plain_text` strips HTML tags and unescapes entities before matching. This is more tolerant than matching raw markup, but it still depends on the page containing recognizable phrases. `UPDATED_RE` and `OBSOLETE_RE` match the two sentences seen on RFC Editor info pages, and `extract_numbers` converts the matched phrase into a sorted list of unique integers.

`fetch_page` first looks for a cached download. If none exists, it sends a request with a timeout, checks for a 200 response, writes the body to cache, and waits for the configured delay. A failure triggers a small number of retries with exponential backoff. The cache means a second run does not contact the server again, which is both faster and more polite.

`parse_metadata` returns candidate values. Notice that title, status, and verification are deliberately set to `REVIEW_REQUIRED`. The script refuses to guess those fields. Date and relationship lists are extracted where possible and must still be checked by a person. This behavior follows the style guide rule that unverified metadata must be marked, not invented.

`load_numbers` accepts a comma separated list and ignores invalid entries. `main` defines command line arguments, prepares the cache directory, loops over numbers, records warnings on failure, and writes a JSON file. A failed RFC is skipped rather than fabricated.

## Design decisions and why they matter

Three choices in this script are deliberate. First, the tool stores downloaded pages in a cache before parsing. That makes runs repeatable and lets a learner inspect the exact source text that produced a value. When a question arises about why a date was extracted, open the cached page and search for the phrase.

Second, the parser refuses to guess title and status. A naive tool might take the HTML title element and treat it as authoritative. The info page title mixes the RFC number, a standard designation such as STD 5, and the document title in one string. Splitting that string automatically is error prone. Leaving `REVIEW_REQUIRED` forces a person to read the page. This is the same principle used in the vault style guide: mark uncertainty rather than hide it.

Third, the script skips failed RFCs instead of stopping. A batch of sixteen numbers should still produce fifteen useful records if one page is temporarily unavailable. The warning on standard error gives the operator a clear list of what to retry.

The output intentionally uses a JSON array rather than YAML frontmatter. That keeps the tool independent of the vault format and makes the file easy to inspect with other tools. Converting reviewed records into frontmatter is a separate, manual step.

## Workflow for verifying a batch

A careful review session follows a fixed order:

1. Run the script against a small list of numbers and keep the cache directory.
2. Open the JSON output and find every `REVIEW_REQUIRED` value.
3. For each record, open the info URL in a browser and read the title and status line.
4. Check the obsoletes and updates sentences against the extracted number lists.
5. Record a real verification date only after those checks.
6. Copy the reviewed facts into the RFC note, and keep the raw JSON outside the vault.

This order matters because it separates collection from judgment. A learner who reads the page first and then fills the JSON tends to trust the parser too much. A learner who reviews the parser output against the page catches extraction mistakes early.

For the RFC notes in this domain, the relationship fields deserve special attention. Some pages say "This RFC is now obsolete, see RFC 9293." Others say "This RFC was updated, see RFC 1122, RFC 3168." The two sentences mean different things and must go into different fields. A note that confuses them gives wrong guidance to readers.

## Troubleshooting

If every fetch fails, check network access and DNS resolution first. If only one number fails, verify that the RFC number exists; the RFC Editor returns an error for unknown numbers. If relationship lists are empty where you expect entries, open the cached page and search for the exact phrase. The regex matches the wording observed on info pages and will not match a differently worded notice.

If the output file is empty, confirm that the numbers argument contains digits separated by commas and no spaces inside a number. If cached pages look stale, delete the specific file and rerun. Cache files are named `rfcNNNN.html`, which makes them easy to identify.

## Ethical and legal boundaries

This tool contacts a public standards website and stores public documents. It does not bypass access controls, does not authenticate, and does not collect personal data. Keep request rates low and stop if the service asks you to. Do not use the same pattern against sites that prohibit automated access.

The cached pages are copies of public standards text. Use them for study, attribute the source, and do not redistribute them as your own work. The vault style guide requires official URLs in references, which this tool records directly.

## Execution

Use synthetic or well-known numbers in a lab. Start with one RFC and inspect the output.

```bash
cd rfc-lab
python3 parse_rfc_metadata.py \
  --numbers 791,793,768 \
  --output synthetic-rfc-catalog.json \
  --cache-dir cache \
  --delay 1.0 \
  --timeout 15 \
  --retries 2
```

Do not supply thousands of numbers in one run. The delay exists to keep traffic polite. If a fetch fails, inspect the cached directory and the warning on standard error.

No secret is required. Do not add an API key, token, or credential to the command line. Anything typed on a command line may be recorded in shell history.

## Output format

The output is a JSON array of objects. An illustrative record, based on the pattern the parser emits but not a captured run, looks like this:

```json
{
  "number": 791,
  "title": "REVIEW_REQUIRED",
  "date": "September 1981",
  "status": "REVIEW_REQUIRED",
  "obsoleted_by": [],
  "updated_by": [1349, 2474, 6864],
  "url": "https://www.rfc-editor.org/rfc/rfc791",
  "info_url": "https://www.rfc-editor.org/info/rfc791",
  "verification": "REVIEW_REQUIRED"
}
```

This example is illustrative. It is not an API response and was not produced by executing the script. A human must fill in title and status from the page and set verification to a real date only after checking.

## Error handling

- Invalid numbers are ignored with an empty result error code of 2.
- HTTP errors, URL errors, timeouts, and file errors are caught and reported on standard error.
- A failed RFC is skipped, so one bad number does not destroy the whole catalog.
- Exponential backoff avoids hammering a server during a transient outage.
- Cached pages can be stale. Delete a cached file when re-verifying an RFC after a long gap.

## Security considerations

- The tool reads only the public RFC Editor site. It does not send credentials or cookies.
- Restrict inputs to numeric RFC numbers. Never pass a full URL, because that would turn the tool into a general purpose fetcher and could reach internal services.
- Cached pages are stored as plain text in a local directory. Treat them as untrusted input when parsing.
- Do not run the script from a directory that contains secrets, because the cache output is easy to share accidentally.
- Use a dedicated lab directory and review output before copying it into the vault.

## API limits and rate limiting

The RFC Editor does not require an API key for public pages, and this script does not use an official metadata API. There is no published quota to rely on. The default one-second delay and on-disk cache are the rate limiting mechanism. Increase the delay for large batches and avoid parallel requests. Respect any service notice or block response by stopping rather than retrying aggressively.

## Adapting the script to other fields

A learner can extend `parse_metadata` with additional regexes for author names or standard designations. Add one field at a time and keep the default value as `REVIEW_REQUIRED`. For example, an author pattern should only populate the field when the page text matches exactly, and a second check should confirm that the captured value looks like a name rather than a date.

Never remove the verification field to make the output look cleaner. Its presence is what prevents unverified data from being copied into a note. If a field becomes reliable after testing against many pages, change its default only after documenting the test set and the date of the check.

Keep the cache and output paths relative to the working directory. Absolute paths inside a shared script can point to another user's files and create accidental data exposure.

## Limitations

- The parser depends on the current wording and layout of info pages. A markup change can break relationship extraction.
- Title and status are not parsed automatically. This is intentional, because a wrong status is worse than a missing one.
- Some RFCs have long update lists. The regex handles the observed sentence pattern but may miss unusual cases.
- BCP and STD designations need human interpretation. The tool will not classify them.
- No concurrent fetching is implemented, by design.

## Testing

Static check the script before running it:

```bash
python3 -m py_compile rfc-lab/parse_rfc_metadata.py
python3 rfc-lab/parse_rfc_metadata.py --help
```

For a functional test, run against two known RFCs in a lab, compare the date and relationship fields with the RFC Editor info pages, and confirm that title and status remain `REVIEW_REQUIRED`. A parser regression test can keep a saved HTML fixture and assert that `parse_metadata` returns the expected date and relationship list for that fixture.

Code validation status: `NOT_TESTED`. The code above has not been executed end to end in this session. All example output is illustrative, not captured from a run.

## Validation summary

Static validation checked the Python syntax and the command line help text. No end-to-end fetch was performed, so the metadata pattern remains a hypothesis to verify against each page. Keep the `REVIEW_REQUIRED` defaults until a human has checked a specific record.

## References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [RFC Editor info page for RFC 791](https://www.rfc-editor.org/info/rfc791) — source of the metadata pattern. Accessed 2026-11-27.
- [RFC Editor home page index](https://www.rfc-editor.org/rfc/) — public RFC text repository. Accessed 2026-11-27.
- [Python urllib documentation](https://docs.python.org/3/library/urllib.request.html) — Python Software Foundation. Accessed 2026-11-27.
