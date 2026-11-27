---
title: Python URL Checker
module: References and Resources
category: Useful Links
resource_type: script-guide
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - automation
  - url-checker
  - robots-txt
  - rate-limits
url: https://docs.python.org/3/library/urllib.request.html
related_modules:
  - 15-References-and-Resources/
---

# Python URL Checker

> [!info]+ Key idea
>
> This script checks a CSV list of resource URLs, respects robots.txt, waits between requests, and writes a status report. It is a maintenance tool for the reference library.

## 1. Purpose

A reference library decays. Links move, domains redirect, and pages disappear. A manual check of 31 notes is slow and easy to skip. The URL checker automates the mechanical part while keeping the human in control of the verdict.

The script reads a CSV file with three columns: `name`, `url`, and `category`. For each row it downloads the robots.txt file, checks whether the address is allowed, sends one request with a clear user agent, and records the result. It writes a second CSV with status, HTTP code, final address, error text, and a timestamp.

The script does not decide that a resource is good. It reports what happened. A status of `ACTIVE` means the URL returned HTTP 200 on that date. A status of `SKIPPED` means the script did not request the page. That distinction matters.

> [!warning]+ Scope
>
> Use this script only on URLs you have a legitimate reason to check. It is designed for a personal reference library, not for scanning the internet. It does not bypass access controls.

## 2. Prerequisites and Dependencies

- Python 3.8 or newer. The code uses standard library features only.
- A CSV input file encoded as UTF-8. A byte order mark is accepted.
- Network access to the target sites.
- Optional: an environment variable `VAULT_UA` to set a custom user agent.

No third party package is required. The modules used are `argparse`, `csv`, `os`, `sys`, `time`, `urllib.error`, `urllib.parse`, `urllib.request`, `urllib.robotparser`, and `datetime`.

### 2.1 Installation

There is nothing to install beyond Python. Verify the interpreter:

```bash
python3 --version
```

To create a virtual environment for a clean workspace:

```bash
python3 -m venv .venv
```

On Windows PowerShell:

```powershell
py -3 -m venv .venv
```

No pip install step is needed. This is deliberate. The smallest reliable solution uses the standard library.

## 3. Complete Code

Save the following as `url_checker.py` inside the script workspace.

```python
#!/usr/bin/env python3
"""Check a CSV of resource URLs with robots.txt support and polite delays."""

import argparse
import csv
import os
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
import urllib.robotparser
from datetime import datetime, timezone

FIELDS = ["name", "url", "category"]
OUT_FIELDS = ["name", "url", "category", "status", "http_status",
              "final_url", "error", "checked_at"]
UA = os.environ.get("VAULT_UA", "VaultLinkChecker/1.0 (educational link audit)")


def now():
    return datetime.now(timezone.utc).isoformat(timespec="seconds")


def robots_ok(url):
    parts = urllib.parse.urlsplit(url)
    if parts.scheme not in ("http", "https") or not parts.netloc:
        return False, "invalid_url"
    robots = urllib.parse.urlunsplit(
        (parts.scheme, parts.netloc, "/robots.txt", "", "")
    )
    parser = urllib.robotparser.RobotFileParser()
    parser.set_url(robots)
    try:
        req = urllib.request.Request(robots, headers={"User-Agent": UA})
        with urllib.request.urlopen(req, timeout=10) as resp:
            text = resp.read().decode("utf-8", "replace")
            parser.parse(text.splitlines())
    except Exception as exc:
        return False, "robots_unavailable: " + str(exc)
    if not parser.can_fetch(UA, url):
        return False, "robots_disallow"
    return True, ""


def fetch_once(url):
    req = urllib.request.Request(
        url,
        headers={
            "User-Agent": UA,
            "Accept": "text/html,application/json;q=0.9,*/*;q=0.8",
        },
    )
    with urllib.request.urlopen(req, timeout=10) as resp:
        return resp.status, resp.geturl()


def check(url):
    ok, reason = robots_ok(url)
    if not ok:
        return "SKIPPED", "", "", reason
    last = ""
    for attempt in range(2):
        if attempt:
            time.sleep(2.0 * attempt)
        try:
            code, final = fetch_once(url)
            if code == 200:
                return "ACTIVE", code, final, ""
            return "HTTP_ERROR", code, final, "unexpected status"
        except urllib.error.HTTPError as exc:
            return "HTTP_ERROR", exc.code, "", "HTTPError " + str(exc.code)
        except urllib.error.URLError as exc:
            last = "URLError " + str(exc.reason)
        except Exception as exc:
            last = type(exc).__name__ + ": " + str(exc)
    return "ERROR", "", "", last


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("input", help="CSV with columns: name,url,category")
    ap.add_argument("-o", "--output", help="Write results CSV here")
    ap.add_argument("--delay", type=float, default=2.0,
                    help="Seconds to wait between rows")
    args = ap.parse_args()

    with open(args.input, newline="", encoding="utf-8-sig") as fh:
        reader = csv.DictReader(fh)
        missing = [f for f in FIELDS if f not in (reader.fieldnames or [])]
        if missing:
            print("Missing columns: " + ", ".join(missing), file=sys.stderr)
            return 2
        rows = list(reader)

    out = open(args.output, "w", newline="", encoding="utf-8") if args.output else sys.stdout
    writer = csv.DictWriter(out, fieldnames=OUT_FIELDS)
    writer.writeheader()
    try:
        for index, row in enumerate(rows):
            status, code, final, error = check(row["url"].strip())
            writer.writerow({
                "name": row["name"],
                "url": row["url"],
                "category": row["category"],
                "status": status,
                "http_status": code,
                "final_url": final,
                "error": error,
                "checked_at": now(),
            })
            out.flush()
            if index < len(rows) - 1:
                time.sleep(args.delay)
    finally:
        if args.output:
            out.close()
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## 4. Explanation

The script has five parts.

The `robots_ok` function reads `/robots.txt` from the same host as the target. It builds the robots address with `urlsplit` and `urlunsplit`, so a path on the original URL does not leak into the robots path. It parses the text with `RobotFileParser`. If the robots file cannot be read, the function returns `SKIPPED`. That is the conservative choice. A missing robots file is treated as a reason not to crawl, not as permission.

The `fetch_once` function sends a GET request with a descriptive user agent. The `Accept` header asks for HTML or JSON. The timeout is 10 seconds. A timeout prevents the script from hanging on a slow host.

The `check` function combines the two. It returns a five part tuple: status, HTTP code, final address, and error text. A 200 response produces `ACTIVE`. Any other HTTP status produces `HTTP_ERROR`. Network failures produce `ERROR` after one retry. A two second pause occurs before the retry.

The `main` function reads the CSV, validates the three required columns, and writes results as it goes. Writing each row and flushing means a long run still produces partial output if it is interrupted.

The outer delay of two seconds applies between rows. Together with the robots request and the page request, each row takes at least a few seconds. That is intentional. A reference library of 31 URLs takes a couple of minutes. That is acceptable.

```mermaid
flowchart TD
  A["Read CSV row"] --> B["Fetch robots.txt"]
  B --> C{"Allowed"}
  C -->|No| D["Record SKIPPED"]
  C -->|Yes| E["Request the page"]
  E --> F["Record status and final URL"]
  F --> G["Wait before the next row"]
  D --> G
```

The diagram shows the decision path. A skipped row is still recorded. That way the report explains why a URL has no verdict.

## 5. Execution

Create a small input file with synthetic data. Never start with real sensitive URLs.

```csv
name,url,category
Example Documentation,https://docs.python.org/3/library/urllib.request.html,Documentation
Example Standards,https://www.rfc-editor.org/,Standards
Example Local,OPTIONS_NOT_A_URL,Lab
```

Run the checker:

```bash
python3 url_checker.py links.csv -o results.csv
```

On Windows PowerShell:

```powershell
py .\url_checker.py .\links.csv -o .\results.csv
```

To set a custom user agent:

```powershell
$env:VAULT_UA = "MyVaultAudit/1.0 (contact: lab@example.invalid)"
py .\url_checker.py .\links.csv -o .\results.csv
```

Use a real contact only if you own the address. A made up contact is better than a real address you do not monitor.

## 6. Output Format

The output is a CSV with these columns:

| Column | Meaning |
|---|---|
| `name` | Copied from the input. |
| `url` | The exact address checked. |
| `category` | Copied from the input. |
| `status` | `ACTIVE`, `HTTP_ERROR`, `ERROR`, or `SKIPPED`. |
| `http_status` | Numeric HTTP status when a response was received. |
| `final_url` | The address after redirects. Empty when no response was received. |
| `error` | Short reason for a failure or skip. |
| `checked_at` | UTC timestamp in ISO 8601 form. |

Illustrative output, not captured from a real run:

```csv
name,url,category,status,http_status,final_url,error,checked_at
Example Documentation,https://docs.python.org/3/library/urllib.request.html,Documentation,ACTIVE,200,https://docs.python.org/3/library/urllib.request.html,,2026-11-27T18:00:00+00:00
Example Local,OPTIONS_NOT_A_URL,Lab,SKIPPED,,,invalid_url,2026-11-27T18:00:02+00:00
```

The second line is labelled illustrative. No API response or command output is presented as executed.

## 7. Error Handling

- Missing CSV columns cause exit code 2 and a message on standard error.
- A robots.txt fetch failure produces `SKIPPED` with `robots_unavailable`.
- A robots disallow produces `SKIPPED` with `robots_disallow`.
- An HTTP error such as 403 or 404 produces `HTTP_ERROR` with the code.
- A DNS failure or connection timeout produces `ERROR` after one retry.
- An unparseable URL produces `SKIPPED` with `invalid_url`.

The script does not convert a 403 into a broken link. A 403 may mean bot protection. The note must say `REVIEW_REQUIRED` and explain the response.

## 8. Security Considerations

- Never place API keys in the CSV. This script sends no credentials.
- Do not use it to probe systems you do not own or have a reason to audit.
- Respect robots.txt. The conservative fallback protects the learner as much as the site.
- Keep the user agent honest. A deceptive user agent breaks trust and may break terms of service.
- Do not follow a redirect into an unexpected host without reviewing `final_url`. The script records it but does not block it. For sensitive work, add a host allowlist.
- Treat output as untrusted data. Escape CSV cells before opening them in a spreadsheet.

## 9. Rate Limits and Service Terms

The script does not read published API rate limits because it does not use APIs. It applies a two second delay between rows and one retry per failure. That is polite for a small library.

It is not a general crawler. Do not point it at a search engine, a large dataset, or a site that forbids automated access. Read each site's terms before including it in the input file.

## 10. Limitations

- One request per URL. It does not check links inside a page.
- No JavaScript rendering. A page that needs a browser may return an empty shell.
- Robots.txt parsing depends on the site publishing a readable file.
- Redirects are followed but not deeply analysed.
- Output is a snapshot. A later run may differ.
- The CSV parser expects simple values. A comma inside a cell must be quoted.
- Code validation is `NOT_TESTED`. The script was written for this note but was not executed here.

> [!note]+ Testing status
>
> `NOT_TESTED`. No execution evidence exists for this script. Treat all output shown above as illustrative.

## 11. Testing Method

1. Create a temporary folder outside the vault.
2. Write a CSV with three synthetic rows: a documentation URL, a standards URL, and an invalid value.
3. Run the script with a two second delay.
4. Confirm the CSV has four columns in the header and one data row per input row.
5. Confirm the invalid row is `SKIPPED`.
6. Confirm `checked_at` uses UTC.
7. Re-run with `--delay 0` only against a local test server you control.
8. Do not test against a production site.

A local test server can be started with Python's standard library, but that is outside the scope of this note. The key check is that the script never sends a request when robots parsing says no.

## Extended Explanation

### Why robots.txt Is Checked First

The script reads robots.txt before the page itself. That ordering is deliberate. A site uses robots.txt to state which paths automated clients may fetch. The check protects the learner from violating a site's published preference. It also produces a useful audit trail. A row marked `SKIPPED` tells the reader that no request was sent. That is different from a row marked `ERROR`, where a request was attempted and failed.

The parser falls back to `SKIPPED` when robots.txt cannot be read. Some developers treat a missing robots file as permission. This script does not. The conservative choice is appropriate for an educational tool. A learner can still open the site manually and update the note.

### Walkthrough of a Failure Case

Consider a URL whose hostname no longer resolves. The script builds the robots address from the same hostname. The DNS lookup fails. The exception is caught in `robots_ok`, and the row is recorded as `SKIPPED` with an `invalid` reason. No page request is attempted. The reader sees that the address could not be resolved and can decide whether to mark the resource broken.

Consider a second case where robots.txt is readable but the page returns HTTP 403. The script records `HTTP_ERROR` with code 403. It does not call the resource broken. Many services block automated clients. The correct vault status is `REVIEW_REQUIRED`. That nuance is the main reason the output has separate status and error columns.

Consider a third case where the page returns HTTP 200 after a redirect. The `final_url` column shows the new address. The reader should update frontmatter to the canonical address. The old address can still be mentioned in the verification section.

### Field Reference

| Field | What it tells you | What it does not tell you |
|---|---|---|
| `status` | The script's outcome category | Whether the resource is useful |
| `http_status` | Numeric response when one arrived | The meaning of a 403 in human terms |
| `final_url` | Address after redirects | Whether a further redirect exists later |
| `error` | Short failure reason | A full stack trace |
| `checked_at` | UTC timestamp | That the site is unchanged now |

### Security Checklist

1. Keep the user agent honest and identify the purpose.
2. Store the output outside the vault until reviewed.
3. Never place credentials in the input CSV.
4. Review `final_url` before trusting a redirect.
5. Do not lower the delay for a large list.
6. Use synthetic fixtures when learning the tool.
7. Do not use the script to probe systems you do not own.

### Frequently Asked Questions

Does the script retry a 403? No. An HTTP response is information. Retrying it adds load without changing the result.

Does the script follow redirects? Yes. urllib follows them by default. The final address is recorded.

Can the delay be removed? The flag accepts a smaller value, but a small delay is impolite. Keep two seconds for normal work.

Does it render JavaScript? No. A single page application may return a shell. That is a limitation, not a bug.

### Practice Exercises

1. Build a CSV with five synthetic rows. Include one invalid address.
2. Run the script and explain each status.
3. Change the delay and observe the timing difference.
4. Add a local test server and confirm a 200 result.
## Final Verification Note

The script is useful only when its output is read carefully. A `SKIPPED` row is not a failure of the site. A `403` is not proof of closure. A redirect is not an error. Keep those distinctions in the vault note when you transfer a result. Record the address, the status, the final URL, and the date. That is the complete handoff from tool to documentation.
## 12. References

- [urllib.request documentation](https://docs.python.org/3/library/urllib.request.html) — Python Software Foundation. Accessed 2026-11-27.
- [urllib.robotparser documentation](https://docs.python.org/3/library/urllib.robotparser.html) — Python Software Foundation. Accessed 2026-11-27.
- [urllib.parse documentation](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation. Listed in official documentation. Accessed 2026-11-27.

## References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST](https://www.nist.gov/) — NIST. Accessed 2026-11-27.
