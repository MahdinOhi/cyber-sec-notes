---
title: Automate Security Checks
aliases:
  - Automated Security Checks Lab
  - Scheduled Security Checks Lab
tags:
  - system-security
  - automation
  - monitoring
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Automate Security Checks

> [!info]+ Key idea
>
> A check that runs once teaches you something; a check that runs on a schedule protects you. This lab builds a small orchestrator that runs a folder of read-only checks, aggregates PASS/WARN/FAIL into one report, and can be scheduled with cron or Task Scheduler — with a cleanup step that removes the schedule.

## Lab Title

Automate Security Checks — building a check runner that aggregates local read-only checks into a single report and exploring safe scheduling with full cleanup.

## Objective

By the end of this lab you will be able to:

1. Explain what makes a check suitable for automation.
2. Write an orchestrator that runs multiple check scripts, captures their output and exit codes, and produces one report.
3. Write three simple read-only check scripts using dummy or local facts.
4. Verify that a new failing check changes the overall result.
5. Schedule the runner in a lab with cron (Linux) or Task Scheduler (Windows), then remove the schedule during cleanup.

This capstone lab ties together [[Create-Linux-Security-Audit-Script]], [[Create-Windows-Security-Audit-Script]], and the reporting labs, and applies [[Security-Testing-Automation]] and [[Continuous-Vulnerability-Monitoring]].

## Difficulty Level

Intermediate. You should be comfortable with Bash scripting, exit codes, and basic scheduling concepts.

## Required Knowledge

You should understand:

- That automation needs deterministic inputs and clear pass/fail signals.
- What cron is (a Linux time-based job scheduler) and what Task Scheduler is (the Windows equivalent).
- Why a scheduled job must be removable, and why a noisy failing job is worse than no job.
- The difference between running a check and acting on its result.

## Required Tools

- Ubuntu 24.04 LTS VM for the Bash path, or a Windows 11 / Server 2022 VM for the PowerShell path. The Bash path is described in full; the Windows equivalent is summarised with commands.
- Bash, standard coreutils, and a text editor.
- A local folder for the runner, checks, and reports.
- A VM snapshot taken before the lab.

## Lab Environment

> [!warning]+ Isolate and make cleanup easy
>
> Use a local VM you own on a host-only network, and take a snapshot first. Scheduling changes system state, so this lab includes explicit steps to remove the schedule. Use dummy data and harmless local checks only. Do not schedule jobs on a production system, and never let a scheduled job modify systems or send data off the VM.

Assumed environment:

- OS: Ubuntu 24.04 LTS (Bash path). Windows notes are provided at the end.
- User: `labuser` with `sudo` rights for optional cron setup.
- Working folder: `~/auto-checks-lab` with `checks/` and `reports/` subfolders.

## Network and System Architecture

The orchestrator is a local loop: discover check scripts, run each, capture status, write a report. Scheduling is an optional outer loop that starts the orchestrator periodically.

```mermaid
flowchart TD
    A["cron / Task Scheduler<br/>optional trigger"] --> B["run-checks.sh"]
    B --> C["Discover scripts in checks/"]
    C --> D["Run each check read-only"]
    D --> E["Capture stdout + exit code"]
    E --> F["Aggregate PASS/WARN/FAIL"]
    F --> G["reports/report-TIMESTAMP.md"]
    F --> H{"Any FAIL?"}
    H -->|yes| I["overall FAIL -> non-zero exit"]
    H -->|no| J["overall PASS -> zero exit"]
```

The optional trigger at the top is the only component that changes system state, and the cleanup section removes it. Everything below it reads local facts and writes reports.

## Safety Requirements

- Check scripts must be read-only: no `rm`, `chmod`, service changes, or network calls to other hosts.
- Use dummy or local facts only; never include real credentials.
- Schedule only inside the lab VM, and record exactly what you added so cleanup can reverse it.
- Avoid jobs that run too frequently or produce unbounded reports; keep retention simple.
- Take a snapshot before scheduling anything.
- Clean up both the schedule and the lab files at the end.

## Initial System State

Create the folder structure:

```bash
# Purpose: create the automation lab folders.
mkdir -p ~/auto-checks-lab/checks ~/auto-checks-lab/reports
cd ~/auto-checks-lab
```

Confirm cron availability, but do not start or change it yet:

```bash
# Purpose: check whether cron is installed without modifying it.
command -v cron && systemctl is-active cron 2>/dev/null || echo "cron not active"
```

## Step-by-Step Procedure

1. Create three simple, read-only check scripts in `checks/`.
2. Write the orchestrator `run-checks.sh`.
3. Run it and inspect the combined report.
4. Add a failing check and confirm the overall result changes.
5. Optionally schedule the runner and then remove the schedule.
6. Clean up.

## Commands and Scripts

First, three check scripts. Each prints `STATUS message` and exits 0 for PASS/WARN or 1 for FAIL. They use only local, harmless facts.

Check 1, `checks/01-hostname.sh`:

```bash
#!/usr/bin/env bash
# Read-only check: confirm the hostname is non-empty.
name=$(hostname)
if [[ -n "$name" ]]; then
    echo "PASS hostname is set: $name"
else
    echo "FAIL hostname is empty"
    exit 1
fi
```

Check 2, `checks/02-home-permissions.sh`:

```bash
#!/usr/bin/env bash
# Read-only check: warn if the home directory is group/world writable.
mode=$(stat -c '%a' "$HOME")
case "$mode" in
    *[2367]) echo "WARN home directory mode is $mode" ;;
    *)       echo "PASS home directory mode is $mode" ;;
esac
exit 0
```

Check 3, `checks/03-disk-space.sh`:

```bash
#!/usr/bin/env bash
# Read-only check: warn if the root filesystem is over 80 percent used.
usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')
if [[ "$usage" -gt 80 ]]; then
    echo "WARN root filesystem usage is ${usage}%"
else
    echo "PASS root filesystem usage is ${usage}%"
fi
exit 0
```

Explanation: `hostname`, `stat -c %a`, and `df -P` are read-only. `df -P` uses POSIX output format so column positions are stable; `awk 'NR==2'` selects the data row and `gsub` removes the percent sign. Each script follows the same output contract, which is what lets one orchestrator handle all of them.

Now the orchestrator, `run-checks.sh`:

```bash
#!/usr/bin/env bash
# run-checks.sh — run all read-only checks in checks/ and write one report.
# Exits non-zero when any check reports FAIL, so schedulers can alert.
set -uo pipefail

# Line 1: resolve the folder this script lives in, so it works from any cwd.
BASE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CHECK_DIR="$BASE/checks"
REPORT_DIR="$BASE/reports"
STAMP="$(date +%Y%m%d-%H%M%S)"
REPORT="$REPORT_DIR/report-$STAMP.md"

# Line 2: guard against a missing check folder.
[[ -d "$CHECK_DIR" ]] || { echo "No checks directory" >&2; exit 2; }
mkdir -p "$REPORT_DIR"

# Line 3: counters and a temporary results file.
PASS=0; WARN=0; FAIL=0
RESULTS="$(mktemp)"
trap 'rm -f "$RESULTS"' EXIT   # remove the temp file on any exit

# Line 4: start the report with a title and timestamp.
{
    echo "# Automated Security Check Report"
    echo
    echo "Generated: $(date -u +'%Y-%m-%d %H:%M UTC')"
    echo
    echo "## Results"
    echo
} > "$REPORT"

# Line 5: loop over executable scripts in the checks folder.
for check in "$CHECK_DIR"/*.sh; do
    [[ -x "$check" ]] || continue          # skip non-executable files
    name="$(basename "$check")"

    # Capture output and exit status. '|| true' prevents set-free abort.
    output="$("$check" 2>&1)"
    status=$?

    # Line 6: derive the result from the first word, but trust exit code for FAIL.
    first="$(echo "$output" | head -n 1 | awk '{print $1}')"
    if [[ $status -ne 0 || "$first" == "FAIL" ]]; then
        label="FAIL"; FAIL=$((FAIL + 1))
    elif [[ "$first" == "WARN" ]]; then
        label="WARN"; WARN=$((WARN + 1))
    else
        label="PASS"; PASS=$((PASS + 1))
    fi

    # Line 7: append one Markdown bullet and remember it for the summary.
    echo "- $label $name: ${output//$'\n'/ }" >> "$REPORT"
    echo "$label $name" >> "$RESULTS"
done

# Line 8: write the summary section to the report.
{
    echo
    echo "## Summary"
    echo
    echo "PASS=$PASS WARN=$WARN FAIL=$FAIL"
} >> "$REPORT"

echo "Report written to $REPORT"
echo "PASS=$PASS WARN=$WARN FAIL=$FAIL"

# Line 9: FAIL or a missing result means a non-zero exit for automation.
if [[ $FAIL -gt 0 || $(wc -l < "$RESULTS") -eq 0 ]]; then
    exit 1
fi
exit 0
```

Important lines explained:

- `BASE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"` finds the script's own folder so relative paths work regardless of where cron starts it.
- `trap 'rm -f "$RESULTS"' EXIT` guarantees the temporary file is removed even if the script exits early.
- `output="$("$check" 2>&1)"` captures both output streams; `status=$?` captures the check's exit code.
- The `if` block prefers the exit code or an explicit `FAIL` keyword, so a check cannot hide a failure merely by printing PASS.
- `${output//$'\n'/ }` replaces newlines with spaces so a multi-line check output stays on one Markdown bullet.
- The final block returns non-zero when any check failed or none ran, which is the signal a scheduler or CI system needs.

Make everything executable and run:

```bash
# Purpose: grant execute permission to checks and orchestrator, then run once.
chmod u+x ~/auto-checks-lab/run-checks.sh ~/auto-checks-lab/checks/*.sh
~/auto-checks-lab/run-checks.sh
echo "overall exit=$?"
ls -l ~/auto-checks-lab/reports
cat ~/auto-checks-lab/reports/report-*.md
```

## Expected Output

Illustrative console output:

```text
# Example output (illustrative)
Report written to /home/labuser/auto-checks-lab/reports/report-20261123-103500.md
PASS=2 WARN=1 FAIL=0
overall exit=0
```

Illustrative report:

```markdown
# Example content (illustrative)
# Automated Security Check Report

Generated: 2026-11-23 10:35 UTC

Results

- PASS 01-hostname.sh: PASS hostname is set: ubuntu-lab
- WARN 02-home-permissions.sh: WARN home directory mode is 775
- PASS 03-disk-space.sh: PASS root filesystem usage is 34%

Summary

PASS=2 WARN=1 FAIL=0
```

## Technical Explanation

Automation works only when checks have a stable contract. Each check here prints a keyword first and returns a predictable exit code, which lets the orchestrator treat all checks uniformly. That is the same idea behind the individual audit scripts in [[Create-Linux-Security-Audit-Script]] and [[Create-Windows-Security-Audit-Script]], but with aggregation added. The orchestrator is deliberately generic: adding a check means dropping a new executable script into `checks/`, not editing the runner.

Failing loudly is a feature. A scheduled job that hides errors creates false confidence, which is worse than no monitoring. By exiting non-zero on any FAIL or on an empty run, the orchestrator gives the scheduler a clear signal; alerting can then be attached in a real environment. This is the operational form of [[Continuous-Vulnerability-Monitoring]] and [[Security-Testing-Automation]].

Scheduling converts a one-off exercise into a control, but it also introduces risk. A schedule that runs too often wastes resources; one that retains reports forever fills the disk; one with an error can spam logs. Keep the frequency modest, keep reports inside the lab, and always know how to remove the job. That last point is why this lab includes an explicit cleanup of the schedule rather than only deleting files.

Limitations: the runner trusts that check scripts are well-behaved and read-only, so script location and permissions matter. It also does not detect a check that silently stops reporting — a missing script simply disappears from the results. In production you would keep an expected-check list and alert if a check is absent, and you would version-control the check scripts with review, as discussed in [[Supply-Chain-Security]].

## Verification Procedure

Prove the runner detects a failure:

```bash
# Purpose: add a deliberately failing check and confirm the overall result changes.
cat > ~/auto-checks-lab/checks/04-always-fail.sh <<'EOF'
#!/usr/bin/env bash
echo "FAIL this is a controlled test failure"
exit 1
EOF
chmod u+x ~/auto-checks-lab/checks/04-always-fail.sh
~/auto-checks-lab/run-checks.sh
echo "overall exit=$?"
```

Expected: `FAIL=1` and `overall exit=1`. Then remove the test check and confirm a clean run returns to zero:

```bash
# Purpose: remove the test check and verify recovery.
rm ~/auto-checks-lab/checks/04-always-fail.sh
~/auto-checks-lab/run-checks.sh
echo "overall exit=$?"
```

Verify reports are being created in a timestamped series:

```bash
# Purpose: confirm multiple reports exist for comparison over time.
ls -1 ~/auto-checks-lab/reports | tail -n 5
```

Optional scheduling on Linux. Add a job that runs daily at 03:00, then verify and remove it:

```bash
# Purpose: add a lab-only cron job, verify it, then remove it.
(crontab -l 2>/dev/null; echo "0 3 * * * $HOME/auto-checks-lab/run-checks.sh >/dev/null 2>&1") | crontab -
crontab -l | grep 'auto-checks-lab'
crontab -l | grep -v 'auto-checks-lab' | crontab -
crontab -l 2>/dev/null | grep 'auto-checks-lab' || echo "cron job removed"
```

The parentheses create a subshell whose output is piped into `crontab -`, which replaces the user's crontab. The second command adds the new line to the existing list; the third removes it by filtering it out. This is why the cleanup is exact rather than deleting all jobs.

Windows equivalent: use Task Scheduler to create a task that runs `powershell.exe -File C:\Users\labadmin\AutoChecks\run-checks.ps1` daily, then delete the task during cleanup with `Unregister-ScheduledTask -TaskName "LabSecurityChecks" -Confirm:$false`. The same principles apply: read-only checks, a single report, and verified removal.

## Common Errors

- A check is skipped: it is not executable. Use `chmod u+x` on each script.
- The report is empty: the `checks/` path is wrong because cron starts in a different directory. The `BASE` resolution using `BASH_SOURCE` prevents this; keep it.
- `crontab: command not found`: install cron in the VM from your local repository, or skip the optional scheduling section.
- Overall exit is 0 even though a check failed: the check printed FAIL but returned 0 and the first word was not FAIL. Make checks print the keyword and exit consistently.
- Reports accumulate: add a retention step such as `find "$REPORT_DIR" -name 'report-*.md' -mtime +30 -delete` only after you are confident the policy is appropriate.

## Troubleshooting

Run a single check directly to see its exact output and exit code: `~/auto-checks-lab/checks/01-hostname.sh; echo $?`. Use `bash -x run-checks.sh` to trace the orchestrator. If cron appears not to run, check that the cron service is active and that the job's output is redirected somewhere you can inspect; silently discarding output makes debugging impossible. Keep a short manual run in the lab log as the baseline comparison.

## Security Observations

Automation makes security checking repeatable and cheap, which is its strength and its risk. A well-designed runner turns a checklist into a control that runs while you sleep; a careless one produces noise that everyone learns to ignore. Keep the checks few, meaningful, and quiet, and make failures actionable. [[Vulnerability-Management-Automation]] discusses the same tension at programme scale.

The runner also illustrates separation of concerns: checks observe, the orchestrator aggregates, and a human or separate system decides what to do. Acting automatically on a WARN is risky because warnings are uncertain; acting on a confirmed FAIL may be appropriate only after validation. That judgement is part of [[Risk-Based-Vulnerability-Management]].

## Cleanup Procedure

```bash
# Purpose: remove the lab cron job, check scripts, reports, and folder.
crontab -l 2>/dev/null | grep -v 'auto-checks-lab' | crontab - 2>/dev/null || true
rm -rf ~/auto-checks-lab
```

On Windows, unregister the scheduled task first:

```powershell
# Purpose: remove the lab scheduled task if one was created.
Unregister-ScheduledTask -TaskName "LabSecurityChecks" -Confirm:$false -ErrorAction SilentlyContinue
Remove-Item "$env:USERPROFILE\Documents\AutoChecks" -Recurse -Force -ErrorAction SilentlyContinue
```

Confirm cleanup on Linux:

```bash
# Purpose: verify the folder and cron entry are gone.
test ! -d ~/auto-checks-lab && echo "folder removed"
crontab -l 2>/dev/null | grep 'auto-checks-lab' || echo "cron entry removed"
```

No system settings other than the removable schedule were changed, so reverting to your snapshot is an optional final step.

## Questions

1. What makes a check suitable for automation, and why must check scripts be read-only?
2. Why does the orchestrator use both the exit code and the first output word to decide PASS/WARN/FAIL?
3. Explain what `trap 'rm -f "$RESULTS"' EXIT` protects against.
4. Why is a failing scheduled job better than a job that silently hides errors?
5. Give two risks introduced by scheduling checks and how the lab controls them.

## References

- [cron(8) — Linux manual page](https://man7.org/linux/man-pages/man8/cron.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current (Bash 5.x). Accessed 2026-11-23.
- [Microsoft Learn: Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-137: Information Security Continuous Monitoring (ISCM)](https://doi.org/10.6028/NIST.SP.800-137) — NIST, 2011. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
