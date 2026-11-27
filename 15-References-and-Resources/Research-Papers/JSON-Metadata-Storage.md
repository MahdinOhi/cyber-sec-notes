---
title: JSON Metadata Storage Guide
module: References and Resources
category: Research Papers
resource_type: script-guide
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - script
  - python
  - json
  - metadata
  - storage
url: https://docs.python.org/3/library/json.html
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# JSON Metadata Storage Guide

> [!info]+ Key idea
>
> This guide provides a Python script that adds, updates, lists, and queries verified paper records in a JSON file. It uses an atomic write so that a failed run cannot leave a half-written database.

> [!warning]+ NOT_TESTED
>
> The code below was written but not executed in this session. It is marked `NOT_TESTED`. Run it against a temporary synthetic file before storing real records.

---

## 1. Purpose

A paper note holds prose. A metadata store holds structured facts. Keeping the two separate makes it easier to check consistency. For example, a report can query all preprints in the vault, or all records whose verification date is older than a year.

The script in this guide manages a JSON file with one record per paper. Records are keyed by DOI or arXiv identifier. The script supports four actions: add, update, list, and query. It writes the whole file atomically using a temporary file and `os.replace`.

The script does not fetch metadata from the internet. Use `[[DOI-Lookup-with-Python]]` to retrieve fields, then store them here. The script does not verify that the fields are correct. Verification remains a human step described in `[[Citation-Management-Guide]]`.

---

## 2. Prerequisites

- Python 3.8 or newer.
- A writable local folder for the JSON file.
- No third-party packages.
- No API key and no network access.
- An optional environment variable `VAULT_PAPER_DB` that gives the path to the JSON file. The script never hardcodes a personal path or a secret.

Check Python with the following command.

```bash
python3 --version
```

---

## 3. Dependencies and Installation

No package installation is required. Save the code below as `json_metadata_store.py`.

Set the database path through the environment variable.

For a POSIX shell:

```bash
export VAULT_PAPER_DB="./paper_metadata.json"
```

For PowerShell on Windows:

```powershell
$env:VAULT_PAPER_DB = ".\paper_metadata.json"
```

You can also pass the path with `--db` on every call. The environment variable is convenient when the script is used often. Keep the variable in the shell session, not inside a shared note.

---

## 4. Record Shape

Each record uses the following fields.

```json
{
  "id": "10.1145/2976749.2978318",
  "title": "Example title copied from a verified source",
  "authors": ["Example Author"],
  "year": "2016",
  "venue": "Example conference",
  "type": "peer-reviewed paper",
  "status": "ACTIVE",
  "url": "https://doi.org/10.1145/2976749.2978318",
  "last_verified": "2026-11-27",
  "notes": ""
}
```

> [!note]+ Illustrative only
>
> The JSON block above is a shape example with placeholder values. It is not a verified record and must not be cited as one. Fill every field from a verified source.

The `id` field is the key. Use a DOI when one exists. Use an arXiv identifier when no DOI exists. If neither exists, use a locally generated label and set `status` to `UNVERIFIED`.

---

## 5. Complete Code

```python
#!/usr/bin/env python3
"""Add, update, list, and query verified paper metadata in a JSON file."""

import argparse
import json
import os
import sys
import tempfile

ALLOWED_STATUS = {
    "ACTIVE",
    "MAINTAINED",
    "OUTDATED",
    "ARCHIVED",
    "BROKEN",
    "UNVERIFIED",
    "REVIEW_REQUIRED",
}

FIELDS = [
    "id",
    "title",
    "authors",
    "year",
    "venue",
    "type",
    "status",
    "url",
    "last_verified",
    "notes",
]


def resolve_path(cli_path):
    """Choose the explicit CLI path, then the environment variable."""
    path = cli_path or os.environ.get("VAULT_PAPER_DB")
    if not path:
        raise ValueError(
            "no database path; pass --db or set VAULT_PAPER_DB"
        )
    return path


def read_db(path):
    """Load the database, returning an empty structure if absent."""
    if not os.path.exists(path):
        return {"records": {}}
    with open(path, "r", encoding="utf-8") as handle:
        data = json.load(handle)
    if not isinstance(data, dict) or "records" not in data:
        raise ValueError("database file has an unexpected shape")
    if not isinstance(data["records"], dict):
        raise ValueError("records field must be an object")
    return data


def write_db(path, data):
    """Write the database atomically using a temporary file."""
    directory = os.path.dirname(os.path.abspath(path))
    fd, temp_path = tempfile.mkstemp(
        prefix=".paper_metadata_",
        suffix=".tmp",
        dir=directory,
    )
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as handle:
            json.dump(data, handle, indent=2, ensure_ascii=False)
            handle.write("\n")
        os.replace(temp_path, path)
    except Exception:
        if os.path.exists(temp_path):
            os.unlink(temp_path)
        raise


def build_record(args):
    """Construct a record from command line arguments."""
    authors = [
        name.strip()
        for name in args.authors.split(";")
        if name.strip()
    ]
    return {
        "id": args.id,
        "title": args.title,
        "authors": authors,
        "year": args.year,
        "venue": args.venue,
        "type": args.type,
        "status": args.status,
        "url": args.url,
        "last_verified": args.last_verified,
        "notes": args.notes,
    }


def main(argv=None):
    parser = argparse.ArgumentParser(
        description="Manage a JSON store of verified paper metadata."
    )
    parser.add_argument("--db", help="path to the JSON database file")
    sub = parser.add_subparsers(dest="action", required=True)

    add = sub.add_parser("add", help="add a new record")
    update = sub.add_parser("update", help="replace selected fields")
    for command in (add, update):
        command.add_argument("--id", required=True)
        command.add_argument("--title")
        command.add_argument("--authors", help="semicolon-separated names")
        command.add_argument("--year")
        command.add_argument("--venue")
        command.add_argument("--type")
        command.add_argument("--status")
        command.add_argument("--url")
        command.add_argument("--last-verified")
        command.add_argument("--notes")

    listing = sub.add_parser("list", help="list all identifiers")
    listing.add_argument("--status", help="filter by status value")

    query = sub.add_parser("query", help="print one record")
    query.add_argument("--id", required=True)

    args = parser.parse_args(argv)

    try:
        path = resolve_path(args.db)
        db = read_db(path)
    except (ValueError, OSError, json.JSONDecodeError) as exc:
        print("database error: " + str(exc), file=sys.stderr)
        return 1

    if args.action == "add":
        required = ["title", "authors", "year", "venue", "type",
                    "status", "url", "last_verified"]
        missing = [name for name in required if not getattr(args, name)]
        if missing:
            print("missing fields: " + ", ".join(missing), file=sys.stderr)
            return 1
        if args.id in db["records"]:
            print("record already exists: " + args.id, file=sys.stderr)
            return 1
        if args.status not in ALLOWED_STATUS:
            print("unknown status: " + args.status, file=sys.stderr)
            return 1
        db["records"][args.id] = build_record(args)
        try:
            write_db(path, db)
        except OSError as exc:
            print("write failed: " + str(exc), file=sys.stderr)
            return 1
        print("added: " + args.id, file=sys.stderr)
        return 0

    if args.action == "update":
        if args.id not in db["records"]:
            print("record not found: " + args.id, file=sys.stderr)
            return 1
        if args.status and args.status not in ALLOWED_STATUS:
            print("unknown status: " + args.status, file=sys.stderr)
            return 1
        record = db["records"][args.id]
        for name in FIELDS:
            value = getattr(args, name, None)
            if value is None:
                continue
            if name == "authors":
                record[name] = [
                    item.strip()
                    for item in value.split(";")
                    if item.strip()
                ]
            else:
                record[name] = value
        try:
            write_db(path, db)
        except OSError as exc:
            print("write failed: " + str(exc), file=sys.stderr)
            return 1
        print("updated: " + args.id, file=sys.stderr)
        return 0

    if args.action == "list":
        for identifier, record in sorted(db["records"].items()):
            if args.status and record.get("status") != args.status:
                continue
            print(identifier)
        return 0

    if args.action == "query":
        record = db["records"].get(args.id)
        if record is None:
            print("record not found: " + args.id, file=sys.stderr)
            return 1
        json.dump(record, sys.stdout, indent=2, ensure_ascii=False)
        sys.stdout.write("\n")
        return 0

    return 1


if __name__ == "__main__":
    sys.exit(main())
```

---

## 6. Explanation

### `resolve_path`

The path comes from `--db` if supplied. Otherwise the script reads `VAULT_PAPER_DB`. If neither exists, it raises an error. This avoids a hardcoded location that would break on another machine.

### `read_db`

If the file does not exist, an empty structure is returned. This allows the first `add` to create the store. If the file exists, it must contain a `records` object. An unexpected shape is an error, because silently replacing a damaged file would lose data.

### `write_db`

A temporary file is created in the same directory as the target. The data is written and flushed, then `os.replace` moves it into place. On most file systems, `os.replace` is atomic within the same directory. If any exception occurs, the temporary file is removed. This protects an existing database from a partial write.

### `build_record`

Command line strings become a structured record. Authors are split on semicolons. All fields are explicit. There is no default value for a missing field, because a default could be mistaken for verified data.

### `main`

Subcommands keep the interface clear. The `add` command requires a full record and rejects duplicates. The `update` command changes only the fields that were passed. The `list` command prints identifiers, optionally filtered by status. The `query` command prints one full record as JSON.

Status values are checked against the list from the module style guide. This prevents a typo such as `ACTVE` from entering the store.

---

## 7. Execution

Set the path once in the shell.

```bash
export VAULT_PAPER_DB="./paper_metadata.json"
```

Add a record using values copied from a verified source.

```bash
python3 json_metadata_store.py add --id "10.1145/2976749.2978318" --title "Verified title" --authors "Author One; Author Two" --year 2016 --venue "Verified venue" --type "peer-reviewed paper" --status ACTIVE --url "https://doi.org/10.1145/2976749.2978318" --last-verified 2026-11-27
```

List all identifiers.

```bash
python3 json_metadata_store.py list
```

List only unverified records.

```bash
python3 json_metadata_store.py list --status UNVERIFIED
```

Query one record.

```bash
python3 json_metadata_store.py query --id "10.1145/2976749.2978318"
```

Update a single field.

```bash
python3 json_metadata_store.py update --id "10.1145/2976749.2978318" --last-verified 2026-11-28
```

On Windows, replace `python3` with `python` and set the environment variable with PowerShell syntax. Use synthetic identifiers when testing.

> [!warning]+ No sample output is shown
>
> The script was not executed. This guide does not display a fabricated JSON response or a fabricated command result. Run the commands yourself and inspect the real output.

---

## 8. Output Format

The database file contains one top-level object with a `records` object. Each key is an identifier. Each value is a record with the fields listed in section 4.

Command output is minimal. `add` and `update` print a short confirmation to stderr. `list` prints one identifier per line to stdout. `query` prints a JSON object to stdout. Errors go to stderr. Exit code 1 signals failure.

---

## 9. Error Handling

The script handles the following conditions.

- No database path: reports the missing configuration and exits with code 1.
- Corrupt JSON: reports the decode error and exits with code 1.
- Unexpected file shape: reports the problem and exits with code 1.
- Missing required fields on add: lists them and exits with code 1.
- Duplicate identifier on add: refuses to overwrite and exits with code 1.
- Unknown status value: reports it and exits with code 1.
- Identifier not found on update or query: reports it and exits with code 1.
- Write failure: reports the error and removes the temporary file.

The script does not catch `KeyboardInterrupt`. Stopping a run leaves the existing file intact because writes happen through a temporary file.

---

## 10. Limitations

1. The store is a single JSON file. It is not suitable for concurrent writers.
2. The script performs no locking. Two simultaneous runs could lose an update.
3. It does not validate DOIs against Crossref.
4. It does not check that a URL is reachable.
5. It does not store full paper text or PDFs.
6. It does not migrate schema versions.
7. It requires all fields on add, which may be strict for UNVERIFIED records.
8. It was not executed during writing and is marked `NOT_TESTED`.

> [!note]+ Shortcut note
>
> shortcut: the script uses a single JSON file and no locking. Upgrade to a small embedded database when multiple agents write at the same time.

---

## 11. Testing Method

Use a temporary path for all tests.

1. Set `VAULT_PAPER_DB` to a new file name in a temporary folder.
2. Add one synthetic record with all required fields.
3. Confirm the file was created and contains valid JSON.
4. Add the same identifier again and confirm the duplicate error.
5. Update the `last_verified` field and confirm only that field changed.
6. List records and confirm the identifier appears.
7. Query the record and confirm the fields match step two.
8. List with a status filter that does not match and confirm no output.
9. Set an invalid status and confirm the error.
10. Point the script at a file containing invalid JSON and confirm the decode error.

Record the results locally. Do not publish fabricated JSON output as a verified record.

---

## 12. Relation to Vault Notes

- `[[DOI-Lookup-with-Python]]` supplies fields for new records.
- `[[BibTeX-Parser]]` converts an existing bibliography into a comparable table.
- `[[CSV-Paper-Inventory]]` cleans a tabular inventory before conversion.
- `[[Citation-Management-Guide]]` defines the verification rule.
- `[[Research-Reproducibility-Checklist]]` uses `last_verified` dates.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## 13. Security Considerations

The script stores metadata only. It does not embed credentials. Keep the database file out of a public repository if it contains private reading lists. The environment variable holds a path, not a secret. Treat identifiers from untrusted sources as data. The atomic write reduces the risk of file corruption but does not protect against deliberate tampering.

---

## Design Rationale and Alternatives

A JSON file is not a database. It has no indexes, no transactions, and no concurrent write support. For a small personal vault, that is acceptable. The script performs one operation at a time and writes atomically. The result is a file that a human can read with a text editor and a program can parse without installation.

Three alternatives were considered.

1. A spreadsheet. It is easy to open but hard to version and easy to edit accidentally. It also flattens the author list into a string.
2. An embedded database. It solves concurrency and querying but adds a dependency and a binary file format that is hard to inspect.
3. A single JSON file with atomic writes. It is readable, portable, and sufficient for one writer. This is the chosen option.

The atomic write deserves emphasis. A naive script opens the target file and writes directly. If the process stops halfway, the file is corrupt. The chosen script writes a temporary file in the same directory and then replaces the target. That protects existing records. It does not protect against two simultaneous runs, which is stated in the limitations.

### Why status values are checked

The module style guide defines a small set of status values. A typo would create a value that no other tool recognizes. The script rejects unknown values. This is a small validation at a trust boundary, and it prevents a quiet inconsistency across the vault.

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| `no database path` | Variable not set and `--db` not passed | Set `VAULT_PAPER_DB` or pass `--db` |
| `unexpected shape` | File is JSON but not the expected structure | Inspect the file; do not overwrite it blindly |
| `cannot read file` decode error | File is not UTF-8 | Convert a copy to UTF-8 |
| `record already exists` | Identifier was already added | Use `update` instead |
| `record not found` | Wrong identifier or case difference | List identifiers and copy the exact key |
| `unknown status` | Typo in the status value | Use one of the values from the style guide |
| `write failed` | Directory is not writable or disk is full | Check permissions and free space |
| Temporary file left behind | Process stopped before cleanup | Remove files beginning with `.paper_metadata_` after inspection |

> [!note]+ Own guidance
>
> This table is written by the vault author. It is based on the code above.

---

## Safe Extension Ideas

1. Add a `remove` command that asks for confirmation before deleting a record.
2. Add a `search` command that matches a word in the title. Keep it case-insensitive and read-only.
3. Add a schema version field to the top-level object. Update it only with a migration plan.
4. Add file locking if more than one agent writes to the store. A simple lock file is enough for a local vault.
5. Add an export command that produces CSV for `[[CSV-Paper-Inventory]]`.
6. Add an import command that reads the output of `[[DOI-Lookup-with-Python]]`, but require manual approval before storing.

Do not add network calls to this script. Retrieval and storage are separate tasks. Keeping them separate makes it easier to see which fields were verified by a person.

---

## References

- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python os documentation](https://docs.python.org/3/library/os.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python tempfile documentation](https://docs.python.org/3/library/tempfile.html) — Python Software Foundation. Accessed 2026-11-27.
