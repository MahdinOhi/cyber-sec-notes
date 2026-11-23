---
title: Generate System Inventory Report
aliases:
  - Inventory Report Generation Lab
  - Asset Report Automation Lab
tags:
  - system-security
  - automation
  - inventory
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Generate System Inventory Report

> [!info]+ Key idea
>
> Raw inventory data is only useful once it is organised into a report that a human can act on. This lab takes dummy inventory rows from local files, processes them with a small Python script, and produces a Markdown report with a summary, flagged risks, and a per-host table — then verifies the counts and cleans up.

## Lab Title

Generate System Inventory Report — turning local inventory CSV data into a structured, repeatable Markdown report with risk flags.

## Objective

By the end of this lab you will be able to:

1. Explain what a system inventory report contains and who uses it.
2. Create a small, clearly dummy inventory data set in CSV form.
3. Write a Python script that reads the data, computes summary counts, flags risky entries, and emits Markdown.
4. Explain every important line of the script and verify the report against the source data.
5. Clean up all artifacts and describe how the report would scale to real inputs.

This lab builds on the collection work in [[Endpoint-Inventory-with-PowerShell]] and [[Linux-Endpoint-Inspection-Script]], and supports the asset discipline in [[Asset-Inventory]] and [[Asset-Discovery]].

## Difficulty Level

Intermediate. You should be comfortable with Python dictionaries, CSV, and basic string formatting.

## Required Knowledge

You should understand:

- What an asset inventory is: a record of hosts, their operating systems, and key attributes.
- Why reports summarise data and highlight exceptions rather than dumping every field.
- What CSV (comma-separated values) is and how a header row names columns.
- The concept of unsupported software and why it is a risk; see [[Unsupported-Software]].

## Required Tools

- Ubuntu 24.04 LTS VM or local machine with Python 3.11+.
- A virtual environment (optional but recommended) and a text editor.
- A local folder for input and output files.
- No network access is required; no external system is queried.

## Lab Environment

> [!warning]+ Dummy data only
>
> This lab uses invented hosts, addresses, and users. Do not enter real hostnames, IP addresses, or credentials. Work in a local VM or folder you control. Take a snapshot or backup before starting if you want a clean rollback.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Working folder: `~/inventory-report-lab`.
- Input: `inventory.csv` with dummy rows in the `192.168.56.0/24` range.
- Output: `system-inventory-report.md`.

## Network and System Architecture

The report generator is a local transformation: CSV in, Markdown out. It reads files only and writes one report file.

```mermaid
flowchart LR
    A["inventory.csv<br/>dummy host rows"] --> B["generate_report.py"]
    C["Rule table<br/>OS support, admin count, password age"] --> B
    B --> D["Summary counts"]
    B --> E["Risk flags per host"]
    B --> F["Per-host Markdown table"]
    D --> G["system-inventory-report.md"]
    E --> G
    F --> G
```

The left side is the input and the rule table, the middle is the script, and the right side shows the three parts of the report. Keeping rules in one place makes the report's judgements explicit and reviewable.

## Safety Requirements

- Use only dummy data; never include real host details or credentials.
- The script reads local CSV files and writes one Markdown file; it must not modify the source data.
- Treat generated reports as internal documents even when the data is invented.
- Clean up the lab folder at the end.
- Do not run the script against production inventories while learning.

## Initial System State

Create the folder and a small dummy inventory:

```bash
# Purpose: create the lab folder and an invented inventory CSV.
mkdir -p ~/inventory-report-lab
cd ~/inventory-report-lab
cat > inventory.csv <<'EOF'
hostname,ip,os,os_version,admin_count,password_age_days,supported
ubuntu-lab,192.168.56.30,Ubuntu,24.04,2,90,yes
legacy-server,192.168.56.31,Ubuntu,18.04,5,720,no
win-lab,192.168.56.20,Windows 11,23H2,3,120,yes
test-box,192.168.56.32,Debian,10,4,365,no
EOF
```

Each row is an invented host. Columns record the OS, the number of local administrators, the maximum password age in days, and whether the OS is still supported. These fields are chosen because they lead to actionable findings.

## Step-by-Step Procedure

1. Create the dummy inventory CSV.
2. Write the report generator with a rule table and three output sections.
3. Run it and open the report.
4. Verify counts and flags against the source data.
5. Add a deliberately bad row and confirm the report flags it.
6. Clean up.

## Commands and Scripts

Save the generator as `generate_report.py`:

```python
# generate_report.py — read a dummy inventory CSV and emit a Markdown report.
# Read-only with respect to the input; writes only the report file.
import csv
from datetime import datetime, timezone
from pathlib import Path

INPUT = Path("inventory.csv")
OUTPUT = Path("system-inventory-report.md")

# Rule table: a single place that defines what we consider risky.
MAX_ADMINS = 2          # more than two local administrators is flagged
MAX_PASSWORD_AGE = 180  # password older than this (days) is flagged

def load_rows(path: Path) -> list[dict]:
    """Read the CSV into a list of dictionaries, one per host."""
    if not path.is_file():
        raise SystemExit(f"Input file not found: {path}")
    with path.open(newline="", encoding="utf-8") as handle:
        # DictReader uses the header row as dictionary keys.
        return list(csv.DictReader(handle))

def flag_host(row: dict) -> list[str]:
    """Return a list of human-readable risk flags for one host."""
    flags = []
    # int() converts CSV text to a number; CSV has no numeric type.
    if row.get("supported", "").strip().lower() != "yes":
        flags.append("OS not supported")
    if int(row.get("admin_count", 0)) > MAX_ADMINS:
        flags.append("too many local administrators")
    if int(row.get("password_age_days", 0)) > MAX_PASSWORD_AGE:
        flags.append("password age exceeds policy")
    return flags

def build_report(rows: list[dict]) -> str:
    """Assemble the Markdown report text from the inventory rows."""
    total = len(rows)
    unsupported = sum(1 for r in rows if r.get("supported", "").strip().lower() != "yes")
    generated = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")

    lines = [
        "# System Inventory Report",
        "",
        f"Generated: {generated}",
        "",
        "## Executive summary",
        "",
        f"The inventory contains {total} hosts. {unsupported} run an unsupported operating system.",
        "Hosts with flags below should be reviewed by their owner.",
        "",
        "## Risk flags",
        "",
    ]

    # Emit one bullet per flagged host; record a clean statement if none.
    any_flag = False
    for row in rows:
        flags = flag_host(row)
        if flags:
            any_flag = True
            lines.append(f"- {row['hostname']} ({row['ip']}): {'; '.join(flags)}")
    if not any_flag:
        lines.append("- No hosts were flagged by the current rules.")

    # Build the per-host table. The header and separator are fixed Markdown.
    lines += ["", "## Host details", "", "| Host | IP | OS | Version | Admins | Password age |",
              "|---|---|---|---|---:|---:|"]
    for row in rows:
        lines.append(
            f"| {row['hostname']} | {row['ip']} | {row['os']} | {row['os_version']} "
            f"| {row['admin_count']} | {row['password_age_days']} |"
        )
    lines += ["", "## Notes", "",
              "Rules are illustrative and should be aligned with your own baseline.",
              ""]
    # join() produces one string with a newline between each element.
    return "\n".join(lines)

if __name__ == "__main__":
    data = load_rows(INPUT)
    report = build_report(data)
    OUTPUT.write_text(report, encoding="utf-8")
    print(f"Wrote {OUTPUT} from {len(data)} hosts")
```

Explanation of the important lines:

- `csv.DictReader` uses the header row as keys, so each row becomes a dictionary such as `{"hostname": "ubuntu-lab", ...}`.
- `load_rows` checks that the file exists and raises a clear error with `SystemExit` rather than failing with a traceback deep in the code.
- `flag_host` converts text fields with `int()` and compares them to the rule constants. Keeping the rules in constants makes them easy to review and change.
- `build_report` uses a list of strings and a final `"\n".join(lines)`. This is more efficient and readable than repeated string concatenation.
- `sum(1 for r in rows if ...)` counts hosts matching a condition without building an intermediate list.
- The f-strings insert values into Markdown; the table separator uses `---:` to right-align numeric columns.

Run it:

```bash
# Purpose: generate the report from the dummy inventory and display it.
python3 generate_report.py
cat system-inventory-report.md
```

## Expected Output

Illustrative console output:

```text
# Example output (illustrative)
Wrote system-inventory-report.md from 4 hosts
```

Illustrative report content:

```markdown
# Example content (illustrative)
# System Inventory Report

Generated: 2026-11-23 09:55 UTC

Executive summary

The inventory contains 4 hosts. 2 run an unsupported operating system.
Hosts with flags below should be reviewed by their owner.

Risk flags

- legacy-server (192.168.56.31): OS not supported; too many local administrators; password age exceeds policy
- win-lab (192.168.56.20): too many local administrators
- test-box (192.168.56.32): OS not supported; too many local administrators; password age exceeds policy

Host details

| Host | IP | OS | Version | Admins | Password age |
|---|---|---|---|---:|---:|
| ubuntu-lab | 192.168.56.30 | Ubuntu | 24.04 | 2 | 90 |
...
```

## Technical Explanation

A report is a communication tool, not a data store. Its job is to let a reader see the state of the estate and decide what to do next. That is why the generated report has three layers: an executive summary with headline counts, a risk-flag section that lists only exceptions, and a full table for reference. This structure mirrors professional inventory and vulnerability reports described in [[Vulnerability-Reporting]].

Separating rules from data is a key design choice. The constants `MAX_ADMINS` and `MAX_PASSWORD_AGE`, together with the `supported` field, define what "risky" means. If policy changes, you edit one place rather than hunting through the script. Keeping the rule table explicit also makes the report auditable: a reader can see exactly why a host was flagged. That transparency is important in compliance work; see [[Configuration-Compliance]].

The script is read-only with respect to its input. It opens the CSV for reading and writes only the Markdown output. This matters because a reporting tool that silently modifies source data destroys the evidence it is meant to summarise. The same principle applies to the audit scripts in [[Create-Linux-Security-Audit-Script]] and [[Create-Windows-Security-Audit-Script]].

Limitations are clear. The script assumes the CSV has a fixed shape; a missing column produces an empty value or an error. It do not verify that the inventory is complete or current — a report is only as good as its input. At scale, you would replace the CSV with a database query, add authentication and access control to the report, and schedule generation, as discussed in [[Asset-Inventory]] and [[Automate-Security-Checks]].

## Verification Procedure

Confirm the report matches the source data:

```bash
# Purpose: verify host count and unsupported count against the CSV.
echo "CSV rows: $(tail -n +2 inventory.csv | wc -l)"
grep -c '^| .*192\.168\.56' system-inventory-report.md
grep 'contains 4 hosts. 2 run an unsupported' system-inventory-report.md
```

The row count from the CSV should equal the number of table rows in the report, and the summary line should match the expected counts. Then test the failure path with a deliberately bad host:

```bash
# Purpose: confirm a newly risky host is flagged by the rules.
printf '%s\n' 'broken-host,192.168.56.99,Ubuntu,16.04,9,900,no' >> inventory.csv
python3 generate_report.py
grep 'broken-host' system-inventory-report.md
```

The new host should appear in both the risk flags and the host table, with all three flags. This proves the report reacts to changed input rather than containing hard-coded text.

## Common Errors

- `Input file not found`: run the script from the folder containing `inventory.csv`, or pass an absolute path by editing `INPUT`.
- `ValueError: invalid literal for int()`: one of the numeric columns contains text or is empty. Check the CSV rows.
- The report shows zero flags: the `supported` column must be exactly `yes` to avoid a flag; check capitalisation and stray spaces. The script strips and lowercases the value, so `Yes` is fine but `true` is not.
- Table columns misalign: a hostname containing `|` would break Markdown; real tools should escape such characters.

## Troubleshooting

Inspect the parsed data directly with a short Python one-liner:

```bash
# Purpose: print the parsed rows to diagnose report issues.
python3 -c "import csv; print(list(csv.DictReader(open('inventory.csv'))))"
```

If the output looks wrong, the problem is the input, not the report logic. Test `flag_host` in isolation by importing the module and passing a hand-made dictionary; this separates rule problems from formatting problems. When the report grows large, write each section to a separate function so you can test them independently.

## Security Observations

Inventory reporting turns observations into decisions. A host flagged as unsupported should enter the patch or replacement cycle described in [[Patch-Lifecycle]]; a host with too many administrators should be reviewed under [[Principle-of-Least-Privilege]]. The report does not fix anything — it makes the fix actionable and trackable, which is the point of [[Continuous-Vulnerability-Monitoring]].

The report itself contains internal hostnames and addresses, so treat it as internal documentation. In a real environment you would also control who can run the generator and read its output, and you would log when reports are produced. That governance layer is part of [[Security-Policies-and-Procedures]].

## Cleanup Procedure

```bash
# Purpose: remove the inventory report lab files.
cd ~
rm -rf ~/inventory-report-lab
```

Confirm cleanup:

```bash
# Purpose: verify removal.
test ! -d ~/inventory-report-lab && echo "cleanup complete"
```

No system settings were changed, so no rollback is needed. All data was invented, so there is no sensitive information to handle.

## Questions

1. Why does a report include a summary, an exceptions section, and a full table instead of only the table?
2. What is the benefit of keeping threshold rules in constants at the top of the script?
3. Why must a reporting script avoid modifying its input data?
4. Name two ways this script would need to change for a real, large inventory.
5. Why should generated reports be treated as internal documents?

## References

- [Python csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 4: Guide to Enterprise Patch Management Technologies](https://doi.org/10.6028/NIST.SP.800-40r4) — NIST, 2024. Accessed 2026-11-23.
- [OWASP Vulnerability Reporting guidance](https://owasp.org/www-community/vulnerability/) — OWASP, current. Accessed 2026-11-23.
