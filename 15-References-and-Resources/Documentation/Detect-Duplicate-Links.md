---
title: "Detect Duplicate Links"
module: References and Resources
category: Documentation
resource_type: script
difficulty: intermediate
status: REVIEW_REQUIRED
last_verified: 2026-11-27
tags:
  - automation
  - obsidian
  - python
  - links
  - quality-control
url: https://obsidian.md/
related_modules:
  - 15-References-and-Resources
---

# Detect Duplicate Links

> [!info]+ Key idea
>
> This Python script scans Markdown notes for Obsidian wikilinks and Markdown links, normalizes the targets, and reports targets that repeat within a note or across the vault. It helps keep a large reference library navigable.

## Purpose

A vault with hundreds of notes accumulates link noise. The same target may appear five times in one note, or a group of notes may all link to an index using different aliases. Repeated links make prose harder to read and can hide a wrong target. A detector turns that problem into a short report.

The tool reads local Markdown files only. It does not open Obsidian, does not contact a network service, and does not change any note. It reports patterns; a person decides whether a repeated link is justified.

Two scopes are supported. In `note` scope, the script reports a target that appears more than once in the same file. In `vault` scope, it reports a target that appears in more than one file. The two answers support different decisions: repetition inside a note usually means the prose can be tightened, while repetition across notes is often normal and should be reviewed with a higher threshold.

## Dependencies

- Python 3.9 or newer.
- Standard library only: `argparse`, `collections`, `json`, `re`, `sys`, `pathlib`.
- A folder of Markdown files using Obsidian wikilinks or standard Markdown links.
- A writable report path.

No Obsidian plugin and no API key are required.

## Installation

Save the code as `detect_duplicate_links.py` in a lab directory. Start with a copy of a few notes rather than the whole vault.

```bash
python3 --version
mkdir -p links-lab
# Save the script in links-lab/detect_duplicate_links.py
python3 links-lab/detect_duplicate_links.py --help
```

## Complete code

```python
#!/usr/bin/env python3
"""Report repeated internal links in a Markdown vault.

Read-only. Does not modify notes and does not use the network.
"""
from __future__ import annotations

import argparse
import json
import re
import sys
from collections import defaultdict
from pathlib import Path

WIKI_RE = re.compile(r"\[\[([^\[\]]+?)\]\]")
MARKDOWN_RE = re.compile(r"\[([^\]]+)\]\(([^)]+)\)")
CODE_FENCE_RE = re.compile(r"```.*?```", re.S)
INLINE_CODE_RE = re.compile(r"`[^`]*`")


def strip_code(text: str) -> str:
    """Remove fenced and inline code so examples are not counted."""
    text = CODE_FENCE_RE.sub(" ", text)
    return INLINE_CODE_RE.sub(" ", text)


def normalize_wiki(raw: str) -> str:
    """Remove aliases, headings, block refs, and embeds from a wikilink."""
    target = raw.lstrip("!")
    target = target.split("|", 1)[0]
    target = target.split("#", 1)[0]
    target = target.split("^", 1)[0]
    return target.strip()


def is_internal(target: str) -> bool:
    """Exclude external URLs and anchors from Markdown link counting."""
    lowered = target.lower().strip()
    return not lowered.startswith(("http://", "https://", "mailto:", "#"))


def extract_links(text: str) -> list[str]:
    """Return normalized internal link targets from one note."""
    clean = strip_code(text)
    found = []
    for raw in WIKI_RE.findall(clean):
        target = normalize_wiki(raw)
        if target:
            found.append(("wiki", target))
    for label, target in MARKDOWN_RE.findall(clean):
        target = target.strip().split(" ", 1)[0]
        if is_internal(target):
            found.append(("markdown", target))
    return found


def scan(root: Path, extensions: set[str]) -> dict:
    """Collect per-note counts and per-target file sets."""
    per_note = defaultdict(list)
    targets = defaultdict(set)
    warnings = []
    for path in sorted(root.rglob("*")):
        if not path.is_file() or path.suffix.lower() not in extensions:
            continue
        try:
            text = path.read_text(encoding="utf-8", errors="replace")
        except OSError as exc:
            warnings.append(f"{path}: {exc}")
            continue
        links = extract_links(text)
        name = path.relative_to(root).as_posix()
        for kind, target in links:
            key = f"{kind}:{target.lower()}"
            per_note[name].append({"kind": kind, "target": target, "key": key})
            targets[key].add(name)
    return {"per_note": dict(per_note), "targets": dict(targets),
            "warnings": warnings}


def build_report(data: dict, scope: str, minimum: int) -> list[dict]:
    """Build duplicate rows for the requested scope."""
    rows = []
    if scope in {"note", "both"}:
        for note, links in data["per_note"].items():
            counts = defaultdict(list)
            for link in links:
                counts[link["key"]].append(link["target"])
            for key, values in counts.items():
                if len(values) >= minimum:
                    rows.append({"scope": "note", "location": note,
                                 "target": values[0], "count": len(values)})
    if scope in {"vault", "both"}:
        for key, notes in data["targets"].items():
            if len(notes) >= minimum:
                rows.append({"scope": "vault", "location": ", ".join(
                    sorted(notes)), "target": key.split(":", 1)[1],
                    "count": len(notes)})
    return sorted(rows, key=lambda row: (-row["count"], row["target"]))


def main() -> int:
    parser = argparse.ArgumentParser(description="Detect duplicate links")
    parser.add_argument("--root", required=True, help="vault folder to scan")
    parser.add_argument("--output", required=True, help="JSON report path")
    parser.add_argument("--scope", choices=["note", "vault", "both"],
                        default="note", help="scope of duplicate detection")
    parser.add_argument("--min-count", type=int, default=2,
                        help="minimum occurrences to report")
    parser.add_argument("--extensions", default=".md",
                        help="comma separated file extensions")
    args = parser.parse_args()
    if args.min_count < 2:
        print("error: --min-count must be at least 2", file=sys.stderr)
        return 2

    root = Path(args.root).resolve()
    if not root.is_dir():
        print(f"error: not a directory: {root}", file=sys.stderr)
        return 3

    output = Path(args.output).resolve()
    if output.exists():
        print("error: output exists, choose a new path", file=sys.stderr)
        return 4

    extensions = {ext.strip().lower() for ext in args.extensions.split(",")
                  if ext.strip()}
    data = scan(root, extensions)
    rows = build_report(data, args.scope, args.min_count)
    report = {
        "scope": args.scope,
        "min_count": args.min_count,
        "files_scanned": len(data["per_note"]),
        "warnings": data["warnings"],
        "duplicates": rows,
    }
    output.write_text(json.dumps(report, indent=2) + "\n", encoding="utf-8")
    print(f"Wrote {len(rows)} findings to {output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Explanation of the code

`WIKI_RE` matches `[[target]]` pairs. `MARKDOWN_RE` matches `[label](target)` pairs. `CODE_FENCE_RE` and `INLINE_CODE_RE` remove code before scanning, so a documentation example that shows a wikilink is not counted as a real link. This is essential in a vault that contains syntax guides.

`normalize_wiki` strips the embed marker, alias after a pipe, heading after a hash, and block reference after a caret. Two links to the same note with different aliases therefore produce the same key. `is_internal` excludes external URLs, mail links, and pure anchors from Markdown link counting, so the tool reports internal structure only.

`extract_links` returns pairs of kind and target. Keeping the kind in the key means a wikilink to `RFC-791-IP` and a Markdown link to `RFC-791-IP.md` are reported separately. This is a conservative choice; merging them would require path resolution rules that vary between vaults.

`scan` walks the folder, reads each file with replacement decoding, and builds two structures: links per file and files per target. Unreadable files are recorded in warnings rather than aborting the run. `build_report` produces rows for note scope, vault scope, or both. `main` validates arguments, refuses to overwrite a report, and writes JSON.

## Execution

Create a lab folder with three notes containing repeated links and run the detector.

```bash
cd links-lab
python3 detect_duplicate_links.py \
  --root notes \
  --output note-report.json \
  --scope note \
  --min-count 2
```

For vault-wide patterns, use a higher threshold so common index links do not dominate.

```bash
python3 detect_duplicate_links.py \
  --root notes \
  --output vault-report.json \
  --scope vault \
  --min-count 4
```

No secret or environment variable is used. Do not point `--root` at a directory you do not own.

## Output format

The report is a JSON object with scope, minimum count, file count, warnings, and a duplicates array. Each finding has scope, location, target, and count.

An illustrative finding, not captured from a run, is:

```json
{
  "scope": "note",
  "location": "RFC-791-IP.md",
  "target": "RFC-793-TCP",
  "count": 3
}
```

This fragment is illustrative. It is not an API response and was not produced by executing the script. Real reports depend entirely on the notes scanned.

## Error handling

- `--min-count` below 2 exits with code 2.
- A missing root exits with code 3.
- An existing report exits with code 4, preserving earlier results.
- Unreadable files appear in the warnings array.
- Files whose suffix is not in `--extensions` are ignored.

The script never edits a note. The only write is one JSON report.

## Security considerations

- The tool makes no network requests and evaluates no frontmatter or link content as code.
- Link targets are treated as strings. No file is opened based on a link target, so a malicious link cannot cause the tool to read an arbitrary path.
- Reports contain file names and link targets. Keep them in the lab if the vault contains private material.
- Do not run the tool over untrusted directories, because the report reflects whatever strings those files contain.
- No credentials are involved, so there is no secret exposure path.

## API limits

There are no API calls, no quotas, and no rate limits. Cost is proportional to the number and size of local files. In a very large vault, scanning every file is still fast because the tool reads text once per file.

## Design decisions

The first decision is to strip code before counting. A vault about Markdown syntax will contain many example links inside fenced blocks. Counting those would flood the report with false findings and make the tool useless. Removing fenced and inline code is a small step with a large effect on signal quality.

The second decision is to keep the link kind in the comparison key. A wikilink and a Markdown link may point to the same note, but they are written differently and may serve different purposes. Separating them avoids a rule that silently rewrites one form into the other. A learner can still merge them later by changing one line in `extract_links`.

The third decision is to report rather than repair. Automatic deletion of duplicate links would change prose meaning and could remove a deliberate cross reference. The tool writes JSON only. Every change remains a human decision, which is consistent with the vault rule about not deleting knowledge without authorization.

The fourth decision is to use two scopes. Note scope and vault scope answer different questions. Combining them into one list would mix a readability issue with a structural observation and make the report harder to act on.

## Adapting the detector

To count only wikilinks, remove the Markdown loop from `extract_links`. To add support for embeds of images, extend `normalize_wiki` and keep the embed marker in the key rather than stripping it. To resolve aliases, build a mapping from alias to target from frontmatter and apply it before counting. That mapping would turn the tool into a mini link resolver, so keep it in a separate function.

A useful extension is to reuse the resolver from Generate-Documentation-Index once that tool grows one. Two tools with different resolution rules would produce conflicting reports, which is worse than having no report.

For a very large vault, add a `--include` argument that filters file names by prefix. Scanning one folder at a time keeps reports small and makes review sessions manageable.

## Ethical and legal boundaries

The tool reads notes that the operator owns. Link targets may contain private note names, so reports should stay in the lab. Do not publish a report from a vault that contains unpublished research or personal information.

No external site is contacted, so there is no third-party terms of service concern. The script does not authenticate, does not evaluate content, and does not modify files. Those properties make it safe to run on a copy of the vault before any cleanup work begins.

## Maintenance

Keep a fixture folder with three notes and a saved expected report. After any change to the regexes, rerun the fixture and compare the finding list. This is especially important when adding new link syntax, because a broad regex can start matching text inside ordinary prose.

Record the validation date in the vault note when a fixture test is performed. Do not change the `NOT_TESTED` status unless the tool was actually executed against a real or fixture vault and the result was inspected.

## Limitations

- Regex parsing cannot handle every Obsidian syntax. Nested brackets, multiline links, and unusual aliases may be missed.
- A wikilink without an extension and a Markdown link with `.md` are reported separately.
- The tool does not check whether a target note exists. [[Generate-Documentation-Index]] does not do that either; a separate resolver would be needed.
- Vault scope reports common index links as duplicates. Use a higher minimum count.
- Links inside frontmatter are counted. Remove them manually when reviewing findings.

## Testing

Static checks and a fixture test:

```bash
python3 -m py_compile links-lab/detect_duplicate_links.py
python3 links-lab/detect_duplicate_links.py --help
python3 links-lab/detect_duplicate_links.py \
  --root links-lab/notes --output links-lab/report.json --scope note
```

A good fixture set contains one note with a link repeated three times, one note with a wikilink shown inside a fenced code block, and one note with an external URL. The expected report contains one finding, ignores the code example, and ignores the external URL. A regression test can call `normalize_wiki` with an alias and a heading to confirm both are removed.

Code validation status: `NOT_TESTED`. The code has not been executed end to end in this session. The sample finding above is illustrative, not captured output.

## Interpreting findings

Not every duplicate is a defect. A note that teaches a protocol may legitimately link to that protocol note several times in different sections. The report is a prompt to read the surrounding prose, not an instruction to delete links. A useful rule is to keep the first link in a section and rely on plain text afterward.

In vault scope, a target shared by many notes is usually an index or a foundational concept. Those links are the fabric of the vault. Report them only when a high threshold is met and inspect a sample before making changes.

## Troubleshooting

If no findings appear, confirm that links use the expected syntax and that the notes are not entirely inside code fences. If findings include example links, extend the code stripping patterns. If the report is large, raise `--min-count` or narrow the root to one folder.

## Related automation

[[Generate-Documentation-Index]] creates tables of internal links that this tool can review. [[Parse-RFC-Metadata]] and [[Check-URL-Availability]] work with external references rather than internal ones.

## Final review habit

After using the detector, open each reported note and read the paragraph around the repeated link. Decide whether the second link adds navigation value or whether plain text is enough. Record the decision in the note's review history if the vault uses one. This habit keeps automation in service of readability rather than letting a report dictate edits.

## Validation summary

Python syntax and command line help were checked statically. No vault was scanned in this session and the sample finding is illustrative. The tool stays at `REVIEW_REQUIRED` until the three-note fixture described above produces the expected single finding.

Keep a record of the command used for each report. Note scope and vault scope produce very different lists, and a finding without its scope is ambiguous. Store the JSON report with a name that includes the scope and the minimum count so two reports cannot be confused.

When reviewing a finding, check whether the repeated link points to a note that is intentionally a hub. Foundational notes attract many links, and that is a sign of a healthy knowledge base rather than a defect. Focus cleanup on repeated links inside a single note, where the reader sees the repetition directly.

A clean report is not a goal by itself. A readable vault is. Use the findings to guide a small number of careful edits.

## References

- [Obsidian official site](https://obsidian.md/) — Obsidian. Accessed 2026-11-27.
- [Obsidian Help: internal links](https://help.obsidian.md/Linking+notes+and+files/Internal+links) — Obsidian. Accessed 2026-11-27.
- [Python re documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python collections documentation](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Accessed 2026-11-27.
