---
title: "SpiderFoot Report Lab"
aliases:
  - SpiderFoot Practical
  - Automated OSINT Report Lab
tags:
  - osint
  - tools
  - lab
  - spiderfoot
  - reporting
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SpiderFoot Report Lab

> [!info]+ Key idea
>
> In this lab you run a small SpiderFoot scan against an authorised target and turn its export into a reviewed report. You learn that an automated tool produces leads, not conclusions, and that each lead needs a source record, a reliability rating, and a confidence level.

SpiderFoot automates many public sources and correlations. This lab keeps the scan narrow so you can inspect every result. It builds on [[SpiderFoot]] and connects to [[Source-Documentation-Reporting]], [[Corroboration-Reporting]], and [[Findings-Writing]].

> [!warning]+ Keep the scan small and authorised
>
> Use a domain you own or one with explicit written permission. Enable only a few free modules. Do not enable active scanning, port scanning, breached-data modules, or modules that collect personal data about private individuals. Follow provider rate limits and terms.

## Objective

By the end of this lab you will be able to do five things. First, start SpiderFoot in an isolated environment. Second, run a limited scan with a named module set. Third, export the results to CSV or JSON. Fourth, classify each retained result using the evidence classes. Fifth, write a short report with findings, limitations, and confidence levels.

The goal is not a large result count. The goal is a report you can defend line by line.

## Difficulty

Intermediate. You need basic Python and command-line experience. You should already understand the difference between passive and active collection from [[Passive-and-Active-Reconnaissance]].

Estimated time: 90 to 120 minutes, plus installation.

## Prerequisites

Confirm the following.

1. Python 3.7 or newer. The project recommends a packaged release from https://github.com/smicallef/spiderfoot.
2. A dedicated virtual machine or container that is separate from personal accounts.
3. An owned or explicitly authorised target domain.
4. A written module list chosen before the scan, so you do not enable more sources than the question needs.
5. A prepared evidence file with UTC time and tool version fields.

Do not add API keys during this lab. Free modules are enough to learn the workflow. Some modules require keys and those keys usually belong to a research account, not a personal one. See [[Account-Separation]].

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| SpiderFoot | Automated OSINT collection and correlation | https://github.com/smicallef/spiderfoot |
| Python 3 | Runtime | 3.7 or newer |
| `pip` | Install dependencies | Use a virtual environment |
| A terminal | Run the scan | Bash or PowerShell |
| A text editor | Evidence notes and report | Any editor works |
| Python standard library | Parse exports | `csv`, `json`, `hashlib` |

All procedures here assume an authorised lab target.

## Environment Setup

Install a packaged release and its dependencies.

```bash
python3 -m venv ~/osint-venv
source ~/osint-venv/bin/activate
python -m pip install --upgrade pip
wget https://github.com/smicallef/spiderfoot/archive/v4.0.tar.gz
tar zxvf v4.0.tar.gz
cd spiderfoot-4.0
python -m pip install -r requirements.txt
python ./sf.py -l 127.0.0.1:5001
```

The virtual environment keeps packages separate. The `-l 127.0.0.1:5001` option binds the web interface to the local machine only. Do not expose it to a public network. On Windows PowerShell, use the virtual environment activation command from the theHarvester lab and download the release with `Invoke-WebRequest` instead of `wget`.

Open `http://127.0.0.1:5001` in your research browser profile. Confirm the version shown in the interface and record it. Create a lab folder.

```bash
mkdir -p ~/osint-lab/evidence/spiderfoot
```

If you prefer the command-line interface, use `sfcli.py`. Read `python3 ./sfcli.py -h` for the exact flags in your version before running a scan.

## Scope and Authorization

Write a scope statement that names four things.

1. Target: your owned domain, for example `osint-lab.example`.
2. Activity: a passive, limited-module SpiderFoot scan.
3. Forbidden activity: active scanning, credential testing, breached-data lookups, impersonation, and any attempt to identify or contact a private person.
4. Stop condition: stop when a module requires a key you do not own, when a provider blocks requests, or when results include personal data outside the exercise.

Choose the module list from the question. For a question about public host names, a passive DNS or certificate module and a web content module are enough. Do not enable every module. See [[Collection-Planning]].

> [!important+] Ethics reminder
>
> A reputation flag or geolocation result is an indicator, not proof of malicious activity or identity. Never turn a tool correlation into an accusation about a person or organisation. See [[Reputation-vs-Proof]] and [[Analytical-Assessments]].

## Procedure

1. Write the research question: "What public host names and related pages does a limited SpiderFoot scan report for my authorised domain?"
2. Record UTC time, tool version, target string, and the exact module list.
3. Run the scan once with the chosen modules.
4. Wait for completion. Do not restart the scan to get different results.
5. Export results to CSV or JSON. Note the export format in the evidence file.
6. Hash the export file and record the digest.
7. Read the export row by row. For each retained row, write a source record with a source ID, module name, UTC time, and reliability rating.
8. Corroborate at least one row with an independent source such as a direct certificate log query.
9. Write a short report with a findings section, a limitations section, and one analytical assessment with confidence.
10. Remove or archive the export according to your retention rule.

The report is the deliverable. The scan is only the input.

## Commands and Code

### Start the local interface

Objective: launch the web interface bound to localhost.

```bash
python3 ./sf.py -l 127.0.0.1:5001
```

The `-l` value is the listen address and port. Binding to `127.0.0.1` prevents other machines from reaching the interface. Leave this running while you work, then stop it with Control-C.

### Run a limited CLI scan

Objective: run a scan with a named module set and export to JSON.

Dependencies: SpiderFoot installed and a research virtual environment active.

```bash
python3 ./sfcli.py -s osint-lab.example -m sfp_dns,sfp_crt -o json > ~/osint-lab/evidence/spiderfoot/scan.json
```

Flag meanings: `-s` names the target, `-m` lists module names separated by commas, and `-o` chooses the output format. Module names and flags differ between releases, so confirm them with `python3 ./sfcli.py -h` and with the module list in your interface. If a named module does not exist in your version, stop and choose a real one from the local list. Do not guess module names.

The expected result is one JSON file. An empty or small file is valid. Do not broaden the module list just to produce more rows.

### Hash the export

```bash
sha256sum ~/osint-lab/evidence/spiderfoot/scan.json
```

Record the digest with the file name and UTC time. PowerShell users can use `Get-FileHash -Algorithm SHA256`. See [[Hashing-Collected-Files]].

### Parse the export with Python

Objective: load the JSON export and produce a compact evidence table.

Dependencies: Python 3.7 or newer, standard library only.

```python
import json
from pathlib import Path

path = Path.home() / "osint-lab" / "evidence" / "spiderfoot" / "scan.json"
raw = path.read_text(encoding="utf-8").strip()

if raw.startswith("["):
    records = json.loads(raw)
else:
    records = [json.loads(line) for line in raw.splitlines() if line.strip()]

for i, rec in enumerate(records[:20], start=1):
    module = rec.get("module") or rec.get("source") or "unknown"
    dtype = rec.get("type") or "unknown"
    value = rec.get("data") or rec.get("value") or ""
    print(f"SF-{i:03d}\t{module}\t{dtype}\t{value}")
```

Key functions: `json.loads` parses either a JSON array or JSON lines. The loop prints the first twenty rows only, which keeps review manageable. The key names are illustrative; read the real export first and adjust them. If the file is CSV, use the `csv` module instead. Do not present this printout as a finding until you have classified each row.

Input: your authorised export. Output: a numbered evidence list. Common errors: wrong key names, a truncated file from a stopped scan, and a JSON array treated as lines. Limit: the script does not verify any value.

## Expected Output

Produce five artefacts.

1. A scope statement with target, modules, forbidden actions, and stop condition.
2. One export file and its digest.
3. A source record table with one row per retained result.
4. An evidence table that separates observed facts from source claims.
5. A short report with findings, limitations, confidence, and at least one alternative explanation.

The source record table should use this shape. Values are illustrative structure only.

| Field | Meaning |
|---|---|
| Record ID | Stable identifier such as SF-001 |
| Module | Module that produced the row |
| Observed UTC | When the result was seen |
| Data type | Host, email, URL, or other |
| Value | Exact string from the export |
| Evidence class | observed fact or source claim |
| Reliability | high, moderate, low, unknown |
| Corroboration | second source ID or none |

A report finding might read: "Two host names were reported by independent public sources. Confidence moderate because one source shows issuance only." All output shown here is illustrative and NOT_TESTED in this environment. Never copy an illustrative digest or value into a real report.

## Interpretation

SpiderFoot produces correlations, not truth. A row in the export is an observed fact about what the tool produced. The underlying value is a source claim. A module that queries a provider is a relay, so the provider is the real source. Record the provider when the export shows it.

A corroborated finding needs independent support. Two modules that both query the same provider are not independent. Read the module names and think about the underlying operator. See [[Source-Reliability-Reporting]].

An analytical assessment interprets the pattern and carries confidence. Say what would change your mind. An alternative explanation for a host name is that it is historical. An alternative explanation for a reputation flag is a shared hosting address.

An unverified assumption would be: "This domain is malicious because a module flagged it." That is an accusation without evidence. Keep it out. The boundary rule is that an indicator is not proof. See [[Findings-Writing]] and [[Limitations-Reporting]].

## Limitations

Automation inherits source limits. Public sources are incomplete, stale, and sometimes wrong. Correlation rules can link unrelated items that share a string. A shared name or address does not prove shared identity or ownership.

The scan is narrow on purpose. It does not cover every public source. It does not prove that a host is live. It does not verify breached data, and you must not enable modules that collect it in this lab.

Tool output changes between releases. Module names, export formats, and correlation rules differ. Always record the version and the module list. See [[Tool-Maintenance-Status]] and [[Tool-Limits-and-API-Costs]].

Privacy matters. Exports can contain personal data such as email addresses. Restrict access and delete on schedule. See [[Privacy-Protection-OSINT]] and [[Data-Retention-OSINT]].

## Cleanup

1. Stop the SpiderFoot process with Control-C.
2. Move the export into an access-controlled archive or delete it per your retention rule.
3. Remove any API keys from configuration and environment variables.
4. Close the research browser profile.
5. Record module names and errors in your notebook for the next run.
6. Confirm no export was copied into a shared folder or sync service.

## Review Questions

1. Why did you limit the module list instead of enabling all modules?
2. What is the difference between a module and the underlying source it queries?
3. Give one example of two modules that are not independent corroboration.
4. How did you classify a row that came from a reputation module?
5. What alternative explanation did you write for your main finding?
6. Which limitation would most change your confidence if it were resolved?
7. What would you do differently if the target were not your own domain?

## References

- [SpiderFoot project repository](https://github.com/smicallef/spiderfoot) — Steve Micallef. Accessed 2026-11-27.
- [SpiderFoot project website](https://www.spiderfoot.net/) — SpiderFoot. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Python 3 documentation — csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
