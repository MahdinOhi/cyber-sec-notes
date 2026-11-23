---
title: Generate Patch Status Report
aliases:
  - Patch Compliance Report Lab
  - Patch Status Automation Lab
tags:
  - system-security
  - automation
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Generate Patch Status Report

> [!info]+ Key idea
>
> A patch status report answers two questions: which systems are behind, and how urgently each gap matters. This lab turns dummy package-version data into a Markdown report with a compliance percentage, overdue items ranked by severity, and end-of-life flags — then verifies the calculations with a deliberately stale row.

## Lab Title

Generate Patch Status Report — computing patch compliance from local dummy data and producing a prioritised Markdown report.

## Objective

By the end of this lab you will be able to:

1. Describe what a patch status report contains and how it differs from an inventory report.
2. Create a dummy patch data set with installed and available versions, dates, and severities.
3. Write a Python script that computes compliance, ranks overdue items, and flags unsupported software.
4. Explain each important line and verify the calculations against the source data.
5. Clean up and explain how the report would feed a real patch cycle.

This lab applies the patch lifecycle ideas in [[Patch-Lifecycle]] and the prioritisation concepts in [[Patch-Prioritization]], and complements [[Generate-System-Inventory-Report]].

## Difficulty Level

Intermediate. You should be comfortable with Python dictionaries, sorting, and date handling.

## Required Knowledge

You should understand:

- The difference between installed version and latest available version.
- What patch compliance means: the share of systems or packages at an approved version.
- Why severity matters for prioritisation; see [[CVSS]] and [[Vulnerability-Prioritization]].
- What end-of-life software is and why it cannot be patched; see [[End-of-Life-Systems]].

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+.
- A text editor and a local working folder.
- No network access or external scanner is required; all data is invented.

## Lab Environment

> [!warning]+ Dummy data only
>
> Use invented hosts, package names, versions, and dates. Do not enter real system data or credentials. Work in a local VM or folder you control, and take a snapshot or backup first if you want a clean rollback.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/patch-report-lab`.
- Input: `patch-data.csv` with invented rows.
- Output: `patch-status-report.md`.

## Network and System Architecture

The generator transforms a CSV of patch facts into a Markdown report. It reads one file and writes one file, with no other system interaction.

```mermaid
flowchart LR
    A["patch-data.csv<br/>dummy host/package rows"] --> B["generate_patch_report.py"]
    C["Rules:<br/>approved version, severity order, EOL"] --> B
    B --> D["Compliance percentage"]
    B --> E["Ranked overdue items"]
    B --> F["End-of-life flags"]
    D --> G["patch-status-report.md"]
    E --> G
    F --> G
```

The left side is input data and rules, the middle is the script, and the right side is the three report sections. The rules are stated explicitly so the report's judgements can be reviewed.

## Safety Requirements

- Use dummy data only; never include real host or credential information.
- The script must not modify its input, only write the report.
- Treat reports as internal documents because they reveal weaknesses.
- Do not use this report to trigger automatic changes to real systems without review.
- Clean up the lab folder at the end.

## Initial System State

Create the folder and dummy patch data:

```bash
# Purpose: create the lab folder and an invented patch data set.
mkdir -p ~/patch-report-lab
cd ~/patch-report-lab
cat > patch-data.csv <<'EOF'
host,package,installed_version,available_version,severity,last_patched_days,supported
ubuntu-lab,openssh-server,9.6p1,9.6p1,none,30,yes
ubuntu-lab,nginx,1.24.0,1.26.2,high,180,yes
win-lab,edge,120.0,126.0,critical,45,yes
legacy-server,python3,3.6.9,3.12.0,medium,720,no
test-box,openssl,3.0.2,3.0.15,high,200,yes
EOF
```

Each row is an invented host and package. `severity` describes the impact of the gap; `last_patched_days` records how long ago the package was last updated; `supported` marks whether the software is still maintained.

## Step-by-Step Procedure

1. Create the dummy patch data CSV.
2. Write the report generator with rules for compliance, ranking, and EOL.
3. Run it and inspect the report.
4. Verify the compliance calculation and ordering against the source data.
5. Add a stale critical row and confirm it is ranked first.
6. Clean up.

## Commands and Scripts

Save the generator as `generate_patch_report.py`:

```python
# generate_patch_report.py — build a patch status report from dummy CSV data.
# Read-only on input; writes only the Markdown report.
import csv
from datetime import datetime, timezone
from pathlib import Path

INPUT = Path("patch-data.csv")
OUTPUT = Path("patch-status-report.md")

# Rule table: severity order (highest first) and an age threshold in days.
SEVERITY_ORDER = {"critical": 0, "high": 1, "medium": 2, "low": 3, "none": 4}
STALE_AFTER_DAYS = 90

def load_rows(path: Path) -> list[dict]:
    """Read patch facts from the CSV into a list of dictionaries."""
    if not path.is_file():
        raise SystemExit(f"Input file not found: {path}")
    with path.open(newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))

def is_current(row: dict) -> bool:
    """True when installed and available versions match exactly."""
    return row["installed_version"].strip() == row["available_version"].strip()

def sort_key(row: dict) -> tuple[int, int]:
    """Sort overdue rows by severity, then by age (oldest first)."""
    sev = SEVERITY_ORDER.get(row["severity"].strip().lower(), 99)
    age = int(row["last_patched_days"])
    return (sev, -age)  # negative age makes larger ages sort first

def build_report(rows: list[dict]) -> str:
    """Assemble the Markdown report from the patch data."""
    total = len(rows)
    current = sum(1 for r in rows if is_current(r))
    percent = (100.0 * current / total) if total else 0.0

    # Only rows needing attention go into the ranked list.
    overdue = [r for r in rows if not is_current(r)]
    overdue.sort(key=sort_key)
    eol = [r for r in rows if r["supported"].strip().lower() != "yes"]
    generated = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")

    lines = [
        "# Patch Status Report",
        "",
        f"Generated: {generated}",
        "",
        "## Summary",
        "",
        f"Packages tracked: {total}",
        f"At approved version: {current}",
        f"Compliance: {percent:.0f}%",
        f"Packages needing attention: {len(overdue)}",
        "",
        "## Overdue patches (highest priority first)",
        "",
    ]

    if overdue:
        lines += ["| Host | Package | Installed | Available | Severity | Days since patch |",
                  "|---|---|---|---|---|---:|"]
        for r in overdue:
            lines.append(
                f"| {r['host']} | {r['package']} | {r['installed_version']} "
                f"| {r['available_version']} | {r['severity']} | {r['last_patched_days']} |"
            )
    else:
        lines.append("All packages are at an approved version.")

    lines += ["", "## End-of-life software", ""]
    if eol:
        for r in eol:
            lines.append(f"- {r['host']} / {r['package']} {r['installed_version']}: no longer supported")
    else:
        lines.append("- No unsupported software recorded.")

    lines += ["", "## Notes", "",
              "Priority combines severity and age; validate each item before deployment.",
              "Compliance measures version match, not exploitability.", ""]
    return "\n".join(lines)

if __name__ == "__main__":
    data = load_rows(INPUT)
    OUTPUT.write_text(build_report(data), encoding="utf-8")
    print(f"Wrote {OUTPUT} from {len(data)} package rows")
```

Explanation of the important lines:

- `is_current` compares strings exactly. In real life version comparison is more subtle (for example `1.10` versus `1.9`), which is a limitation noted below.
- `sort_key` returns a tuple. Python sorts tuples element by element, so rows are ordered by severity first and then by age; negating the age makes the oldest appear first within the same severity.
- `overdue = [r for r in rows if not is_current(r)]` is a list comprehension that keeps only rows needing attention.
- `percent = (100.0 * current / total) if total else 0.0` avoids division by zero on an empty input.
- `f"{percent:.0f}%"` formats the percentage with no decimal places, which is appropriate for a summary.
- The report separates overdue patches from end-of-life items because they need different responses: patch versus replace or compensate; see [[Unsupported-Software]].

Run it:

```bash
# Purpose: generate and display the patch status report.
python3 generate_patch_report.py
cat patch-status-report.md
```

## Expected Output

Illustrative console output:

```text
# Example output (illustrative)
Wrote patch-status-report.md from 5 package rows
```

Illustrative report content:

```markdown
# Example content (illustrative)
# Patch Status Report

Generated: 2026-11-23 10:20 UTC

Summary

Packages tracked: 5
At approved version: 1
Compliance: 20%
Packages needing attention: 4

Overdue patches (highest priority first)

| Host | Package | Installed | Available | Severity | Days since patch |
|---|---|---|---|---|---:|
| win-lab | edge | 120.0 | 126.0 | critical | 45 |
| test-box | openssl | 3.0.2 | 3.0.15 | high | 200 |
| ubuntu-lab | nginx | 1.24.0 | 1.26.2 | high | 180 |
| legacy-server | python3 | 3.6.9 | 3.12.0 | medium | 720 |

End-of-life software

- legacy-server / python3 3.6.9: no longer supported
```

The ordering is deliberate: the critical item is first even though it is not the oldest, which reflects [[Patch-Prioritization]].

## Technical Explanation

A patch status report is a decision instrument for the patch lifecycle. It does not install anything; it tells an operator what is behind and what to tackle first. That separation matters because patching without testing causes outages, while delaying without justification causes breaches — the central tension described in [[Patch-Lifecycle]]. The report's priority column gives a starting order for testing and deployment.

Compliance is calculated as the share of tracked packages at an approved version. It is a useful trend metric but a weak measure of risk: one critical unpatched internet-facing service can matter more than fifty outdated low-severity libraries. That is why the report includes a ranked exception list rather than relying on the percentage alone, and why real programmes combine compliance with risk-based scoring; see [[CVSS]] and [[Risk-Based-Vulnerability-Management]].

The ranking function encodes a simple policy: severity first, then age. Keeping that policy in a small function makes it reviewable and changeable. For example, an organisation might weight an internet-facing asset more heavily, which would require adding an exposure field to the data and extending `sort_key`. This is how a teaching script grows into a policy engine without changing its structure.

Limitations deserve emphasis. String comparison of versions is unreliable — `1.10` sorts before `1.9` as text. A production tool must parse versions semantically or compare against package-manager metadata. The report also assumes the input data is accurate and current; stale input produces a confidently wrong report. Finally, version mismatch does not prove exploitability, which is why validation remains a separate step in [[Vulnerability-Validation]].

## Verification Procedure

Verify the summary arithmetic against the CSV:

```bash
# Purpose: confirm report counts match the source data.
echo "rows: $(tail -n +2 patch-data.csv | wc -l)"
grep 'Compliance:' patch-status-report.md
grep 'Packages needing attention:' patch-status-report.md
```

The source has five rows; one is current, so compliance should show 20% and four packages need attention. Confirm the priority order:

```bash
# Purpose: confirm the critical item is ranked first.
grep -n '^| win-lab\|^| test-box\|^| ubuntu-lab\|^| legacy-server' patch-status-report.md
```

Now test the reaction to changed input by adding an older critical gap:

```bash
# Purpose: prove the ranking reacts to a new, high-priority row.
printf '%s\n' 'win-lab,curl,7.81.0,8.5.0,critical,300,yes' >> patch-data.csv
python3 generate_patch_report.py
grep -n '^| win-lab, curl' patch-status-report.md
```

Because both `edge` and `curl` are critical, the older `curl` row (300 days) should now appear before `edge`. That confirms the age tie-break works.

## Common Errors

- `Input file not found`: run from the lab folder or use an absolute path.
- `ValueError: invalid literal for int()`: a `last_patched_days` value is blank or non-numeric. Check the CSV.
- Compliance shows 0% unexpectedly: the installed and available version strings differ in whitespace or format. The script strips whitespace but does not normalise versions.
- End-of-life section is empty: the `supported` column must be exactly `yes` to avoid a flag; check for stray characters.

## Troubleshooting

Print the parsed rows with `python3 -c "import csv; print(list(csv.DictReader(open('patch-data.csv'))))"` to confirm the input. To debug ordering, call `sort_key` directly on two rows and compare the returned tuples; the smaller tuple sorts first. If you extend the rule table, add a matching dummy row and confirm the report changes before trusting it with more data.

## Security Observations

Patch reporting converts raw version data into a prioritised work queue. It supports [[Patch-Compliance]] by showing the gap and [[Patch-Prioritization]] by ordering it, but it is not a substitute for the testing and rollback discipline in [[Patch-Testing]] and [[Patch-Rollback]]. A report that says "critical item first" is only useful if someone validates the fix before deployment.

Be careful with metric-driven behaviour. When compliance becomes a target, teams may be tempted to update the data rather than the systems. Protect the input pipeline, record how data was collected, and treat unexpected changes to the data as suspicious. This is the same evidence-integrity concern raised in [[Generate-System-Inventory-Report]].

## Cleanup Procedure

```bash
# Purpose: remove the patch report lab files.
cd ~
rm -rf ~/patch-report-lab
```

Confirm cleanup:

```bash
# Purpose: verify removal.
test ! -d ~/patch-report-lab && echo "cleanup complete"
```

No system configuration was changed and all data was invented, so no rollback or sensitive-data handling is required.

## Questions

1. How does a patch status report differ from a system inventory report?
2. Why is compliance percentage a weak measure of risk on its own?
3. Explain how `sort_key` orders rows and how you would add an exposure factor.
4. Why is string comparison of version numbers unreliable?
5. Why must validation remain separate from patch reporting?

## References

- [NIST SP 800-40 Rev. 4: Guide to Enterprise Patch Management Technologies](https://doi.org/10.6028/NIST.SP.800-40r4) — NIST, 2024. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [Python csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [NIST: Common Vulnerability Scoring System v4.0](https://www.first.org/cvss/) — FIRST, 2023. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Python documentation: sorting HOW TO](https://docs.python.org/3/howto/sorting.html) — Python Software Foundation, current. Accessed 2026-11-23.
