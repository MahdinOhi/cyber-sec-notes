---
title: Automating Amass
aliases:
  - Amass Scripting
  - Amass Continuous Monitoring
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Automating Amass

> [!info]+ Key idea
>
> Automating Amass means wrapping its commands in scripts that enforce scope, choose profiles, export structured results, and compare runs over time, so that reconnaissance becomes a repeatable, documented process rather than a one-off collection of commands.

## Why automate reconnaissance

Manual enumeration is fine for learning, but it does not scale. Assets change constantly: new subdomains appear, old ones disappear, and addresses move. A single snapshot becomes stale quickly. Automation turns reconnaissance into a repeatable measurement, which is valuable both for penetration-testing workflows and for defensive attack-surface monitoring.

Automation also improves safety and consistency. A script can refuse to run unless the target is on an approved list, can force passive mode during early phases, and can record the exact configuration and timestamp with every result. Those guardrails are hard to maintain when commands are typed by hand.

This note covers practical patterns: Bash scheduling, Python parsing, scope enforcement, diffing results over time, and integration with the rest of the recon pipeline. It assumes you have read [[Amass-Overview]] for basic commands and [[Output-Formats-Amass]] for export choices.

## Ground rules for safe automation

Before writing any script, establish three rules. First, the script must operate only on authorized domains, and that authorization must be explicit and checkable. Second, the script must implement rate control, especially for active runs, so it cannot flood a resolver or a target. Third, the script must store its configuration and raw output so any result can be reproduced.

A fourth rule is a good practice rather than a safety requirement: make failures loud. A scheduled job that silently produces empty output is worse than one that stops with an error, because the empty result may be mistaken for "no new assets." Test the exit status and validate output before treating a run as successful.

## A Bash wrapper with scope checks

A Bash wrapper is the simplest automation. The following illustrative script runs passive enumeration against an approved domain, stores timestamped output, and refuses to run against anything not on a short allowlist. Adapt paths and flags to your version.

```bash
#!/usr/bin/env bash
set -euo pipefail

DOMAIN="${1:-}"
ALLOWED_FILE="/etc/amass/authorized-domains.txt"

if [[ -z "$DOMAIN" ]]; then
  echo "Usage: $0 <domain>" >&2
  exit 2
fi

if ! grep -Fxq "$DOMAIN" "$ALLOWED_FILE"; then
  echo "Refusing to run: domain not in authorized list" >&2
  exit 3
fi

STAMP="$(date +%Y%m%d-%H%M%S)"
OUTDIR="/var/lib/amass-runs/${DOMAIN}/${STAMP}"
mkdir -p "$OUTDIR"

amass enum -passive -d "$DOMAIN" -o "${OUTDIR}/names.txt"
amass enum -passive -d "$DOMAIN" -o "${OUTDIR}/data.json" -oJ
```

Explanation of the script: `set -euo pipefail` makes the script stop on errors and undefined variables. The first argument is the domain. The allowlist is a file of one authorized domain per line, and `grep -Fxq` checks for an exact whole-line match. If the domain is not listed, the script exits with a distinct status. A timestamp creates a unique output directory so runs never overwrite one another. Two exports are produced: a name list and JSON. The second export re-runs collection, which is wasteful; in a production pipeline you would export both formats in a single run if your version supports multiple output flags. That simplification is noted here deliberately so the example stays readable.

Prerequisites: Bash, Amass on the path, an allowlist file you control, and write access to the output directory. Expected output: a new directory containing `names.txt` and `data.json`. Common errors: an unreadable allowlist, a domain that is not listed, or a format flag that your version does not support. Verify with `bash -n script.sh` before running, and test against a lab domain first. Security note: the allowlist is the safety control; protect it from unauthorized edits.

> [!tip]+ One run, many exports
>
> If your Amass version supports multiple output flags in one command, use that instead of re-running collection. Re-running active enumeration to get a second format doubles the traffic and the chance of rate limiting.

## Scheduling with cron

A weekly passive job is a common defensive pattern. Cron is the standard Linux scheduler. An entry in a user crontab might look like this:

```cron
0 3 * * 1 /usr/local/bin/amass-weekly.sh lab.example >> /var/log/amass-weekly.log 2>&1
```

This illustrative entry runs the wrapper every Monday at 03:00, passing `lab.example` as the authorized domain, and appends both normal and error output to a log. Purpose: schedule quiet, regular monitoring. Required privileges: the user's own crontab; no root needed. Expected output: new timestamped directories each week. Common errors: a script path that is not absolute, missing environment variables such as PATH, or a domain that is not on the allowlist. Verification: check the log and output directory after the scheduled time. Security note: passive mode is appropriate for unattended schedules because it does not touch the target.

Cron runs with a minimal environment, so use absolute paths and set PATH explicitly in the script if needed. Avoid scheduling active enumeration unattended unless you have durable authorization and rate controls that are safe to leave running.

## Parsing JSON with Python

Python turns Amass JSON into structured inventory data. The following illustrative script extracts unique names and writes a simple CSV. Adapt field names to your version's schema after inspecting an export.

```python
import csv
import json
from pathlib import Path

def load_names(path):
    with Path(path).open(encoding="utf-8") as handle:
        data = json.load(handle)
    names = set()
    for record in data:
        name = record.get("name")
        if name:
            names.add(name.rstrip("."))
    return sorted(names)

names = load_names("data.json")
with open("names.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["discovered_name"])
    for name in names:
        writer.writerow([name])

print(f"Wrote {len(names)} unique names")
```

Purpose: convert a JSON export into a deduplicated CSV. Prerequisites: Python 3.11 or newer and a valid JSON export. The function reads the file, collects names into a set for deduplication, strips trailing DNS dots, and returns a sorted list. The main block writes a CSV with a header. Expected output: a CSV file and a count. Common errors: a schema where records are nested under a key, or names stored under a different field. Verification: compare the count with a text export from the same run. Security note: handle the data as sensitive and avoid printing personal information.

Because schemas change between Amass versions, add a small check that the expected field exists and fail clearly if it does not. This prevents a tool upgrade from silently producing an empty inventory.

## Diffing runs to find change

The real value of scheduled monitoring appears when you compare runs. The following illustrative Bash snippet compares two name lists and shows what is new and what disappeared:

```bash
comm -13 <(sort old-names.txt) <(sort new-names.txt) > added.txt
comm -23 <(sort old-names.txt) <(sort new-names.txt) > removed.txt
```

Purpose: list names added and removed between two runs. Syntax: `comm` compares sorted files; `-13` shows lines only in the second file, and `-23` shows lines only in the first. Prerequisites: two sorted name lists, which the `sort` process substitutions provide. Expected output: `added.txt` and `removed.txt`. Common errors: unsorted input, which produces incorrect results, or trailing dots that make identical names look different. Verification: inspect both files and confirm with a manual query. Security note: a new name is a lead to investigate within authorized scope, not a target to attack.

New names are often the most interesting finding. A subdomain appearing in a certificate log that was not there last week may indicate a newly deployed service, possibly one that skipped normal change management. Disappearing names may indicate decommissioning, which is useful for keeping inventories accurate.

## Integrating with the recon pipeline

Amass output commonly feeds later stages. A typical pipeline runs passive enumeration to build a candidate list, validates with active enumeration under authorization, exports the confirmed names, and passes them to Nmap for port and service scanning in a lab. The reporting template from Module 9 then records the commands, scope, and findings.

```mermaid
flowchart TD
    P["Passive enumeration"] --> S["Scope and evidence review"]
    S --> A["Active validation if authorized"]
    A --> J["JSON export"]
    J --> PY["Python parse and diff"]
    PY --> R["Report and alert"]
```

The diagram shows the flow from collection to reporting. Notice that review sits between passive and active collection; automation should preserve that gate rather than chaining the two blindly. A script can enforce it by requiring a separate authorization flag or configuration before any active step runs.

## Guardrails and error handling

Good automation fails safely. Include these checks: verify the domain is on the allowlist before any command; verify the configuration file exists and is readable; verify output is non-empty and parses as expected; check the exit status of Amass rather than assuming success; and log every run with a timestamp and configuration identifier. If any check fails, stop and alert rather than continuing with partial data.

Avoid storing API keys in scripts. Reference the protected configuration file instead, and make sure the script's own permissions do not expose it.

## Advanced use as a library

For large-scale or deeply integrated use, Amass can be embedded as a Go library. This lets an organization build a monitoring service that adds internal data sources, custom filtering, and its own storage. This path requires Go programming and careful reading of the project source. It is worth knowing about because it explains why Amass exposes plugin interfaces and graph exports rather than only a command-line name list. For most learning and assessment tasks, scripting around the CLI is sufficient.

## Performance in automation

Scheduled jobs should be sized so they finish comfortably within their window. Passive runs are usually bounded by provider response time; active runs by resolver settings and candidate volume. Keep concurrency moderate, cache provider data where the tool supports it, and avoid scheduling runs so frequently that you consume API quotas. If a job regularly takes longer than expected, inspect verbose logs to find the slow source rather than simply increasing limits.

## Troubleshooting automated runs

A scheduled job that produces nothing usually fails at one of a few points: the allowlist check rejects the domain, the PATH does not include Amass in cron's minimal environment, the configuration file is unreadable, or a provider rejected a key. Because cron output is easy to miss, always redirect to a log and monitor it. Test the exact command interactively as the same user before scheduling it. More diagnostics are in [[Troubleshooting-Amass]].

## Limitations

Automation cannot make incomplete data complete. It cannot verify that a passive finding is live. It cannot make an unauthorized target authorized, which is why the allowlist matters. Schema changes can break parsers after upgrades, so include schema checks. And a diff between runs reflects changes in sources as well as changes in the target; a new name may appear because a provider added data, not because the organization deployed something. Interpret changes with that uncertainty in mind.

## Summary

Automating Amass turns ad-hoc commands into a controlled, repeatable process. A Bash wrapper with an allowlist enforces scope, cron schedules quiet passive runs, Python parses JSON into inventories, and diffs reveal change over time. Guardrails, logging, and schema validation are essential because silent failures look like clean results. Keep active steps behind an explicit authorization gate, preserve raw data and configuration with every run, and remember that a new finding is a lead for investigation, not permission to act.

## A complete weekly monitoring script

The earlier snippets show individual pieces. This example combines them into a single script that a defender could schedule against owned domains. It enforces scope, stores raw output and version information, parses names, and compares with the previous run. Adapt flags to your installed version.

```bash
#!/usr/bin/env bash
set -euo pipefail

DOMAIN="${1:-}"
ALLOWED="/etc/amass/authorized-domains.txt"
BASE="/var/lib/amass-monitor/${DOMAIN}"

[[ -n "$DOMAIN" ]] || { echo "usage: $0 <domain>" >&2; exit 2; }
grep -Fxq "$DOMAIN" "$ALLOWED" || { echo "unauthorized domain" >&2; exit 3; }

mkdir -p "$BASE"
STAMP="$(date +%Y%m%d-%H%M%S)"
RUN="$BASE/$STAMP"
mkdir -p "$RUN"

amass -version > "$RUN/version.txt"
amass enum -passive -d "$DOMAIN" -o "$RUN/data.json" -oJ
sort -u "$RUN/data.json" > "$RUN/raw-names.txt" 2>/dev/null || true

LATEST="$(ls -1d "$BASE"/*/ 2>/dev/null | sort | tail -n 2 | head -n 1)"
if [[ -n "$LATEST" && "$LATEST" != "$RUN/" ]]; then
  comm -13 <(sort "$LATEST/raw-names.txt") <(sort "$RUN/raw-names.txt") > "$RUN/added.txt"
  comm -23 <(sort "$LATEST/raw-names.txt") <(sort "$RUN/raw-names.txt") > "$RUN/removed.txt"
fi
```

Explanation: the script checks the allowlist before doing anything. It creates a timestamped run directory, records the version, exports JSON, and prepares a name list. It then finds the previous run directory and computes added and removed names with `comm`. Expected output: a run directory containing a report, a version file, and possibly added and removed lists. Common errors: a misnamed flag, a directory with no prior run, or a JSON file that is not a name list. The `sort -u` step assumes a text export; if your JSON flag differs, parse with Python instead, as described in [[Output-Formats-Amass]]. Verification: run once, then run again against a lab domain and confirm the diff logic behaves. Security note: the allowlist and output directory are the safety controls; protect both.

The script deliberately uses passive mode. An unattended active job would send queries on a schedule without human review, which is inappropriate unless you have durable authorization and tested rate controls. If active validation is needed, make it a separate, manually invoked step.

## Alerting on change without crying wolf

A diff is not an alert until someone interprets it. New names can appear for mundane reasons: a provider added coverage, a certificate was renewed with a new subject, or the tool was upgraded and its source set changed. To reduce false alarms, require corroboration before escalating. A name that is new and also has a recent certificate event is more interesting than a name that appears once from a single source.

Record the tool version with every run so a schema or source change after an upgrade can be recognized as the cause of a sudden diff. If the version file changes between two runs and hundreds of names appear, suspect the upgrade rather than an attack. Keep at least several weeks of history so you can see whether a name is genuinely new or merely fluctuating.

## Common mistakes and misconceptions

A frequent mistake is re-running collection to produce a second output format. All formats are derived from the same graph, so export everything you need in one run. Re-running an active enumeration doubles traffic for no benefit.

Another mistake is assuming an empty diff means nothing happened. It may mean the job failed and wrote an empty file. Validate output before diffing, and treat an empty or unparsable report as an error condition.

A third misconception is that automation removes the need for judgment. It does the opposite: it produces more data, which makes review discipline more important. Diffs are prompts for investigation, not findings.

## Knowledge check

1. What are the three guardrails every automated Amass job should have? Answer: an allowlist, rate control, and validation that output exists and parses.
2. Why store the tool version with each run? Answer: version changes can alter sources and schemas, which can masquerade as target changes.
3. What does `comm -13` show? Answer: lines present only in the second of two sorted files.
4. Why is passive mode preferred for unattended jobs? Answer: it does not touch the target and needs no ongoing active authorization.
5. What should a new name in a diff be treated as? Answer: a lead requiring investigation, not a confirmed new asset.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [cron(8) manual page](https://man7.org/linux/man-pages/man8/cron.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Python Documentation](https://docs.python.org/3/) — Python Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
