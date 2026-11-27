---
title: DOI Lookup with Python
module: References and Resources
category: Research Papers
resource_type: script-guide
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - script
  - python
  - crossref
  - doi
  - metadata
url: https://www.crossref.org/documentation/retrieve-metadata/rest-api/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# DOI Lookup with Python

> [!info]+ Key idea
>
> This guide provides a small Python script that queries the Crossref REST API for bibliographic metadata. It accepts one or more DOIs and writes normalized records as JSON or CSV so that paper notes can cite verified fields.

> [!warning]+ NOT_TESTED
>
> The code below was written but not executed in this session. It is marked `NOT_TESTED`. Run it with a verified DOI and compare the output with the publisher page before relying on it.

---

## 1. Purpose

A paper note must not invent a title, author, year, venue, or DOI. The script in this guide retrieves those fields from Crossref, a DOI registration agency. It reduces copying errors and gives a consistent record for every paper.

The script does three things. It normalizes a DOI string, requests the Crossref record, and flattens the response into a small set of fields. It accepts several DOIs in one run. It continues when one lookup fails so that a single bad identifier does not stop a batch.

The script does not verify that a paper is peer-reviewed. It returns the publication type recorded by Crossref. The reader must still decide how to describe the source. See `[[Citation-Management-Guide]]`.

---

## 2. Prerequisites

- Python 3.8 or newer.
- Network access to `api.crossref.org`.
- No API key. Crossref's REST API is public.
- A `mailto` value is recommended. Store it in the environment variable `CROSSREF_MAILTO`. This places the request in the Crossref polite pool. The script never hardcodes an email address or secret.
- Basic familiarity with a terminal.

Verify Python with the following command.

```bash
python3 --version
```

On Windows, the command may be `python --version`. Use the command that works in your environment.

---

## 3. Dependencies and Installation

The script uses only the Python standard library. No package installation is required.

1. Create a working folder for the script.
2. Save the code below as `doi_lookup.py`.
3. Verify the file starts with the shebang line on systems that support it.
4. Set the environment variable if you want the polite pool.

For a POSIX shell, set the variable as follows.

```bash
export CROSSREF_MAILTO="your-address@example.org"
```

For PowerShell on Windows, use the following form.

```powershell
$env:CROSSREF_MAILTO = "your-address@example.org"
```

Use an address you control. Do not place a real personal address in a shared note or a committed file. The value is only a contact string sent to Crossref as a query parameter.

---

## 4. Complete Code

```python
#!/usr/bin/env python3
"""Look up bibliographic metadata for one or more DOIs using Crossref."""

import argparse
import csv
import json
import os
import sys
import urllib.error
import urllib.parse
import urllib.request

BASE_URL = "https://api.crossref.org/works/"
OUTPUT_FIELDS = [
    "doi",
    "title",
    "authors",
    "year",
    "venue",
    "type",
    "url",
    "page",
]


def normalize_doi(raw):
    """Remove common resolver prefixes and URL-encode the DOI."""
    value = raw.strip()
    lowered = value.lower()
    for prefix in ("https://doi.org/", "http://doi.org/", "http://dx.doi.org/"):
        if lowered.startswith(prefix):
            value = value[len(prefix):]
            break
    if not value:
        raise ValueError("empty DOI")
    return urllib.parse.quote(value, safe="/")


def build_url(raw):
    """Build the Crossref request URL, adding mailto when configured."""
    encoded = normalize_doi(raw)
    url = BASE_URL + encoded
    mailto = os.environ.get("CROSSREF_MAILTO")
    if mailto:
        url += "?" + urllib.parse.urlencode({"mailto": mailto})
    return url


def fetch_record(url, timeout):
    """Fetch one Crossref record and return its message object."""
    request = urllib.request.Request(
        url,
        headers={"User-Agent": "vault-doi-lookup/1.0"},
    )
    with urllib.request.urlopen(request, timeout=timeout) as response:
        body = response.read().decode("utf-8")
    payload = json.loads(body)
    return payload["message"]


def flatten(record):
    """Convert a Crossref message into the vault's flat field set."""
    authors = []
    for person in record.get("author") or []:
        given = person.get("given") or ""
        family = person.get("family") or ""
        name = (given + " " + family).strip()
        if name:
            authors.append(name)

    date_parts = (record.get("published") or {}).get("date-parts") or []
    year = ""
    if date_parts and date_parts[0]:
        year = str(date_parts[0][0])

    titles = record.get("title") or []
    venues = record.get("container-title") or []

    return {
        "doi": record.get("DOI") or "",
        "title": titles[0] if titles else "",
        "authors": "; ".join(authors),
        "year": year,
        "venue": venues[0] if venues else "",
        "type": record.get("type") or "",
        "url": record.get("URL") or "",
        "page": record.get("page") or "",
    }


def main(argv=None):
    parser = argparse.ArgumentParser(
        description="Retrieve metadata for DOI values from Crossref."
    )
    parser.add_argument(
        "doi",
        nargs="+",
        help="one or more DOI values or https://doi.org/ URLs",
    )
    parser.add_argument(
        "--format",
        choices=("json", "csv"),
        default="json",
        help="output format, default is json",
    )
    parser.add_argument(
        "--timeout",
        type=float,
        default=20.0,
        help="per-request timeout in seconds, default is 20",
    )
    args = parser.parse_args(argv)

    rows = []
    for raw in args.doi:
        try:
            record = fetch_record(build_url(raw), args.timeout)
            rows.append(flatten(record))
        except urllib.error.HTTPError as exc:
            print("lookup failed for " + raw + ": HTTP " + str(exc.code),
                  file=sys.stderr)
        except (urllib.error.URLError, TimeoutError, ValueError,
                json.JSONDecodeError, KeyError) as exc:
            print("lookup failed for " + raw + ": " + str(exc),
                  file=sys.stderr)

    if not rows:
        print("no records retrieved", file=sys.stderr)
        return 1

    if args.format == "json":
        json.dump(rows, sys.stdout, indent=2, ensure_ascii=False)
        sys.stdout.write("\n")
    else:
        writer = csv.DictWriter(sys.stdout, fieldnames=OUTPUT_FIELDS)
        writer.writeheader()
        writer.writerows(rows)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## 5. Explanation

### Imports

`urllib.request` sends the HTTP request. `urllib.parse` encodes the DOI and the `mailto` parameter. `urllib.error` provides specific exception classes. `json` parses the response and writes JSON output. `csv` writes CSV output. `os` reads the environment variable. `sys` handles exit codes and stderr. `argparse` builds the command line.

### `normalize_doi`

A DOI may be pasted as a bare value or as a resolver URL. This function strips the common resolver prefixes and URL-encodes the result. Encoding matters because some DOIs contain characters that must be escaped in a URL. The `safe="/"` argument preserves the slash that separates the Crossref prefix from the suffix.

An empty string raises `ValueError`. That is caught by the caller and reported as a failed lookup.

### `build_url`

The function combines the base URL with the encoded DOI. If `CROSSREF_MAILTO` is present, it adds a `mailto` query parameter. No key is stored in the file. A reader can change the contact address without editing code.

### `fetch_record`

A `Request` object carries a custom `User-Agent`. Crossref asks API clients to identify themselves. `urlopen` performs the request with a timeout so the script cannot hang forever. The response body is decoded as UTF-8 and parsed as JSON. The `message` object holds the bibliographic record.

### `flatten`

Crossref returns nested structures. Author names are split into `given` and `family`, so the script joins them. The year is read from `published.date-parts`, which is a nested list. Title and venue are arrays, so the first element is used. The function returns a flat dictionary that matches the vault fields.

### `main`

Arguments are parsed. Each DOI is processed independently. Failures print to stderr and do not stop the batch. If all lookups fail, the script returns exit code 1. Successful records are written to stdout as JSON or CSV. Keeping results on stdout makes it easy to redirect them to a file.

---

## 6. Execution

Run the script with one DOI.

```bash
python3 doi_lookup.py 10.1145/2976749.2978318
```

Run it with several DOIs and CSV output.

```bash
python3 doi_lookup.py --format csv 10.1145/2976749.2978318 10.1145/1030083.1030124 > inventory.csv
```

Run it with a resolver URL.

```bash
python3 doi_lookup.py https://doi.org/10.1145/1315245.1315313
```

On Windows, replace `python3` with `python`. Use a DOI that you have already verified from a publisher page. Do not use invented DOIs to test success. Use a clearly invalid value only to test the error path.

> [!warning]+ No sample output is shown
>
> This guide does not display a response body. The code was not executed, so any sample output would be fabricated. Run the script and inspect the real output in your environment.

---

## 7. Output Format

JSON output is an array of objects. Each object contains these keys.

| Key | Meaning |
|---|---|
| `doi` | The DOI as recorded by Crossref |
| `title` | First title string in the record |
| `authors` | Semicolon-separated author names |
| `year` | First year in the published date parts |
| `venue` | First container title, such as a conference or journal |
| `type` | Crossref work type, such as `proceedings-article` |
| `url` | DOI resolver URL supplied by Crossref |
| `page` | Page range when present |

CSV output uses the same names as columns in the same order. Redirect output to a file when processing a batch. The script does not write files directly, so it never overwrites an existing note.

---

## 8. Error Handling

The script handles the following conditions.

- HTTP 404 or other HTTP errors are caught as `urllib.error.HTTPError`. The status code is printed to stderr.
- Network failures are caught as `urllib.error.URLError`. The message is printed to stderr.
- Slow responses are caught by the timeout. The default is 20 seconds and can be changed with `--timeout`.
- Invalid JSON is caught as `json.JSONDecodeError`.
- A response without a `message` key raises `KeyError` and is caught.
- An empty DOI is caught as `ValueError`.

A failed item produces no row. If every item fails, the script exits with code 1. This makes the script usable in a larger workflow where a nonzero exit code signals a problem.

The script does not retry automatically. Retries can increase load on a public API and hide configuration mistakes. Run the script again later if a transient failure occurs.

---

## 9. API Limits and Etiquette

Crossref's REST API is public and does not require a key for basic metadata retrieval. Crossref documents a polite pool that uses the `mailto` parameter. The script supports that parameter through an environment variable. A reader should not send requests in a tight loop or run many parallel copies. Batch several DOIs into one invocation instead.

Crossref may apply rate limits or temporary blocks to abusive clients. If requests start failing with HTTP 429, stop and wait. Do not work around a rate limit. Check the official documentation linked at the end for current guidance.

Some abstracts in Crossref metadata may be subject to copyright. The script does not request or store abstracts. It retrieves only bibliographic fields.

---

## 10. Limitations

The script has several limits.

1. It reads one Crossref record per DOI. It does not search by title. A wrong DOI returns a real but unrelated record.
2. It does not detect retractions or corrections.
3. It does not distinguish a preprint from a peer-reviewed paper beyond returning the work type.
4. It uses the first title and first venue value. Records with multiple language variants may need manual selection.
5. It does not append to an existing inventory. Use `[[CSV-Paper-Inventory]]` for that.
6. It has no caching. Repeated runs send repeated requests.
7. It assumes the response shape used by the current REST API. A future API change may require edits.
8. It was not executed during writing and is marked `NOT_TESTED`.

> [!note]+ Shortcut note
>
> shortcut: the script uses only the standard library, so it avoids dependency setup. Upgrade to a maintained HTTP client library if you need retries, proxies, or connection pooling.

---

## 11. Testing Method

Use the following tests in your own environment.

1. Success path. Run the script with a DOI that you have verified from the publisher. Compare every returned field with the publisher page.
2. Resolver path. Run the script with the `https://doi.org/` URL form of the same DOI. The output should match the bare DOI run.
3. Batch path. Run the script with two verified DOIs. Confirm that two records are returned.
4. CSV path. Run with `--format csv` and open the file in a spreadsheet or text editor. Check that columns are aligned.
5. Failure path. Run with an obviously invalid DOI such as `10.0000/not-a-real-doi`. Confirm that an error is printed to stderr and the exit code is 1 when no record succeeds.
6. Environment path. Set `CROSSREF_MAILTO` and confirm the request still succeeds. Unset it and confirm the script still works.

Record the results in a local test note. Do not publish the output of a test run as if it were a verification of a paper. The script retrieves metadata; it does not validate the truth of the publication.

---

## 12. Relation to Vault Notes

- `[[Citation-Management-Guide]]` explains where the retrieved fields belong.
- `[[Literature-Review-Template]]` uses verified identifiers during screening.
- `[[JSON-Metadata-Storage]]` can store the records produced here.
- `[[Paper-Comparison-Matrix]]` uses the first column for verified identifiers.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module. Notes inside this domain are linked with `[[Note Name]]`.

---

## 13. Security Considerations

The script sends a DOI and an optional contact address to Crossref. Do not put secrets in `CROSSREF_MAILTO`. Do not paste private document identifiers into a public API request. Run the script from a trusted network. The script does not execute remote content and does not write files, so its local impact is small.

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| `lookup failed` with HTTP 404 | DOI does not exist in Crossref or is mistyped | Recheck the DOI against the publisher page |
| HTTP 429 | Too many requests in a short time | Stop and wait. Do not retry in a loop |
| Network error or timeout | No connectivity or a slow response | Check the network and raise `--timeout` modestly |
| `no records retrieved` | Every lookup failed | Read the stderr lines before rerunning |
| Empty title or venue in output | Crossref record lacks that field | Write `not stated` in the note; do not guess |
| Wrong year | Work has multiple publication dates | Compare with the publisher page and record which date you cite |
| `ModuleNotFoundError` | Not using a compatible Python environment | Use Python 3.8 or newer from the standard library install |

> [!note]+ Own guidance
>
> This table is written by the vault author. It is based on the code above. It is not a Crossref support document.

---

## Safe Extension Ideas

A reader can extend the script without changing its core behavior.

1. Add a `--cache` option that stores responses in a local JSON file. This reduces repeated requests. Respect the cache age.
2. Add a `--select` option that prints only chosen fields. Keep the flat field names stable.
3. Add a retry with a fixed, small number of attempts and a visible delay. Do not retry after an HTTP 429 without a longer wait.
4. Add a check that warns when the returned type is `posted-content`, which may indicate a preprint.
5. Feed the CSV output into `[[CSV-Paper-Inventory]]` for validation.
6. Store the final records with `[[JSON-Metadata-Storage]]`.

Every extension needs a test with a verified DOI and an invalid DOI. Keep the failure path working. A script that reports errors clearly is more useful than one that hides them.

---

## References

- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [Crossref REST API endpoint documentation](https://api.crossref.org/) — Crossref. Accessed 2026-11-27.
- [Python urllib.request documentation](https://docs.python.org/3/library/urllib.request.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python argparse documentation](https://docs.python.org/3/library/argparse.html) — Python Software Foundation. Accessed 2026-11-27.
