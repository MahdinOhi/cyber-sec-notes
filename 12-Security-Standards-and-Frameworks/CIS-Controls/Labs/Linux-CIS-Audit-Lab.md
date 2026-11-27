---
title: Linux CIS Audit Lab
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - lab
  - linux
  - cis-benchmarks
  - audit
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/v8-1
---

# Linux CIS Audit Lab

> [!info]+ Key idea
>
> This lab builds a small, repeatable audit of Linux hardening settings in an isolated virtual machine. It teaches the pattern behind Benchmark assessment without reproducing official Benchmark text.

## Lab Title

Linux CIS Audit Lab: baseline, collect, compare, and report.

## Objective

By the end of this lab the learner can:

1. Record the distribution and version of a lab host.
2. Define a small synthetic baseline file.
3. Collect current settings with read-only commands.
4. Compare observed state with the baseline.
5. Produce a dated gap report.
6. Explain why a Benchmark score is not proof of security.

## Difficulty

Intermediate. The learner needs basic Linux command-line skills and familiarity with text files.

## Estimated Duration

90 minutes.

## Required Knowledge

- Linux file paths and permissions.
- Basic shell commands such as `grep`, `awk`, and `stat`.
- The idea of a configuration baseline from [[27-CIS-Benchmarks-Architecture]].
- The link between Control 4 and hardening from [[12-Control-04-Account-Management]].

## Prerequisites

- An isolated Linux virtual machine with a snapshot taken before the lab.
- A normal user account with `sudo` where needed.
- No production data on the machine.
- Written authorization to run checks on this machine.

> [!warning]+ Authorized lab only
>
> Run every command in the isolated lab VM. Do not point scripts at production hosts or systems you do not own.

## Environment Setup

1. Start the lab VM and confirm it has network access only to the lab segment.
2. Log in with the lab user.
3. Create a working directory.

```bash
mkdir -p "$HOME/cis-lab"
cd "$HOME/cis-lab"
```

4. Record the system identity.

```bash
. /etc/os-release
printf '%s %s\n' "$ID" "$VERSION_ID" | tee system-info.txt
```

5. Take a note of the kernel release with `uname -r`. Keep it in the same file.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| `grep` | Match configuration lines | Usually preinstalled |
| `awk` | Extract fields | Usually preinstalled |
| `stat` | Read file metadata | Usually preinstalled |
| `sha256sum` | Hash report files | Usually preinstalled |
| `sshd_config` | SSH settings to inspect | OpenSSH server package |
| `chage` | Password aging settings | passwd package |

No assessment tool is required. If CIS-CAT Lite is available in the lab, the learner may compare its report with the manual results.

## Dataset or Sample Configuration

The baseline uses synthetic values. It is not official Benchmark text.

```text
# synthetic-baseline.txt
ssh_root_login|no
password_max_days_le|90
auditd_installed|yes
guest_account|absent
```

The current state will be collected from the lab host. A small deliberate deviation will be introduced in a controlled way so the lab produces a gap.

## Step-by-Step Procedure

1. Review the baseline file and explain each line in your own words.
2. Inspect the SSH configuration. Check whether root login is disabled.
3. Inspect password aging for a synthetic lab user.
4. Check whether the audit daemon package is present.
5. Check for a guest account.
6. Write the observed values into a file named `observed.txt`.
7. Run the comparison script.
8. Read the gap report and classify each gap as a true gap or a collection error.
9. For one gap, write a remediation plan with an owner and a due date.
10. Store the report with a timestamp and hash.

Do not change system settings in this lab. The goal is assessment, not remediation. A second lab handles changes.

## Commands and Code

Create the baseline file.

```bash
cat > synthetic-baseline.txt <<'EOF'
# synthetic-baseline.txt
ssh_root_login|no
password_max_days_le|90
auditd_installed|yes
guest_account|absent
EOF
```

Collect observed state with read-only commands.

```bash
#!/usr/bin/env bash
# Collect synthetic observed values in the lab.
set -uo pipefail

out="observed.txt"
: > "$out"

if grep -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config 2>/dev/null; then
  echo "ssh_root_login|no" >> "$out"
else
  echo "ssh_root_login|yes" >> "$out"
fi

maxdays="$(chage -l labuser 2>/dev/null | awk -F: '/Maximum number of days/ {gsub(/ /,"",$2); print $2}')"
echo "password_max_days_le|${maxdays:-unknown}" >> "$out"

if command -v auditctl >/dev/null 2>&1; then
  echo "auditd_installed|yes" >> "$out"
else
  echo "auditd_installed|no" >> "$out"
fi

if getent passwd guest >/dev/null 2>&1; then
  echo "guest_account|present" >> "$out"
else
  echo "guest_account|absent" >> "$out"
fi

echo "collected $(wc -l < "$out") values"
```

Compare baseline and observed state.

```python
#!/usr/bin/env python3
"""Compare a synthetic Linux baseline with observed values."""
from pathlib import Path
from datetime import datetime, timezone

def load(path):
    result = {}
    for line in Path(path).read_text(encoding="utf-8").splitlines():
        if not line or line.startswith("#"):
            continue
        key, value = line.split("|", 1)
        result[key.strip()] = value.strip()
    return result

def compare(expected, actual):
    rows = []
    for key, want in expected.items():
        got = actual.get(key, "<missing>")
        if key == "password_max_days_le":
            ok = got.isdigit() and int(got) <= int(want)
        else:
            ok = got == want
        rows.append((key, want, got, ok))
    return rows

if __name__ == "__main__":
    expected = load("synthetic-baseline.txt")
    actual = load("observed.txt")
    rows = compare(expected, actual)
    stamp = datetime.now(timezone.utc).isoformat()
    with open("gap-report.txt", "w", encoding="utf-8") as handle:
        handle.write(f"generated {stamp}\n")
        for key, want, got, ok in rows:
            state = "PASS" if ok else "GAP"
            handle.write(f"{state} {key} expected={want} observed={got}\n")
    for key, want, got, ok in rows:
        print(f"{'PASS' if ok else 'GAP '} {key}: {got}")
```

Purpose. The shell script collects four settings. The Python script compares them and writes a dated report. Prerequisites. Python 3.8 and a Linux lab host. Dependencies. Standard utilities only. Installation. Save both scripts in the lab folder. Explanation. The `load` function ignores comments. The `compare` function special-cases the numeric password rule. Execution. Run the shell script, then `python3 compare.py`. Expected output. Four lines marked PASS or GAP and a file `gap-report.txt`. Error handling. Missing values become `<missing>` and count as gaps. Security considerations. Reports may reveal account names. Store them in the lab only. Limitations. The check covers four settings. It does not validate the full Benchmark. Validation. Change one baseline value and confirm the report changes. Code status: NOT_TESTED.

Hash the report for evidence.

```bash
sha256sum gap-report.txt | tee report-hash.txt
```

## Expected Results

The learner sees a small report with four rows. At least one row should be a GAP if the VM uses default settings. The report includes a UTC timestamp. The hash file lets a reviewer detect later changes.

A typical result shape follows.

```text
generated 2026-11-27T09:00:00+00:00
GAP ssh_root_login expected=no observed=yes
PASS password_max_days_le expected=90 observed=90
PASS auditd_installed expected=yes observed=yes
PASS guest_account expected=absent observed=absent
```

The values are illustrative. Actual results depend on the lab image.

## Technical Explanation

The lab demonstrates the core assessment pattern: define, collect, compare, report. A real Benchmark assessment uses the same pattern with more settings and a product-specific profile.

The special case for password aging shows why direct comparison is not always enough. Some settings express a maximum, minimum, or range. The comparison logic must reflect the meaning of the rule.

The date and hash matter for evidence. A report without a date cannot show when a setting was observed. A hash proves that the file has not changed since collection.

This lab supports Control 4 and Control 8. It does not prove the system resists attacks. A scanner can report a setting as correct while an attacker uses a different path.

## Verification

1. Confirm `system-info.txt` names the distribution and version.
2. Confirm `observed.txt` has four lines.
3. Confirm `gap-report.txt` has a timestamp and four result rows.
4. Confirm the hash in `report-hash.txt` matches the current report file.
5. Re-run the comparison without changing anything. The result should be identical except for the timestamp.

## Troubleshooting

- If `chage -l labuser` fails, create the synthetic lab user or choose an existing lab account.
- If `sshd_config` has no `PermitRootLogin` line, the check reports a gap. Confirm with `sshd -T` on the lab host.
- If `auditctl` is missing, install the audit package in the lab or accept the gap.
- If Python reports a split error, check for blank lines or missing `|` characters in the files.
- If the hash changes between runs, the report timestamp changed. Compare only the result lines.

## Security Considerations

- Use an isolated VM with no real data.
- Do not copy the report into a shared folder without review.
- Do not weaken real settings to make the lab pass.
- Keep the VM snapshot so the lab can be reset.
- If CIS-CAT Lite is used, follow its license terms and do not redistribute reports.

## Cleanup

1. Delete the lab folder if it contains account names.

```bash
rm -rf "$HOME/cis-lab"
```

2. Revert the VM to the pre-lab snapshot.
3. Remove any temporary user created for the exercise.
4. Confirm no scripts remain in a shared location.

## Review Questions

1. Why is the distribution version recorded before assessment?
2. What is the difference between a gap and a collection error?
3. Why does the password rule need special comparison logic?
4. What does the hash prove, and what does it not prove?
5. How does this lab support Control 4 and Control 8?
6. Why is a Benchmark score not the same as security?

### Extended practice

### Adding a fifth check

After completing the core lab, add a check for world-writable files in a lab directory.

```bash
#!/usr/bin/env bash
# Find world-writable files in a lab directory.
set -uo pipefail
ROOT="${1:-/tmp/lab-data}"
find "$ROOT" -type f -perm -0002 -print 2>/dev/null | head -20
```

Explain why world-writable files matter. Explain why the result is a review list rather than a finding by itself.

### Adding a report hash check

```bash
#!/usr/bin/env bash
# Verify that a report still matches its recorded hash.
set -euo pipefail
report="gap-report.txt"
expected="$(awk '{print $1}' report-hash.txt)"
actual="$(sha256sum "$report" | awk '{print $1}')"
if [ "$expected" = "$actual" ]; then
  echo "integrity ok"
else
  echo "integrity failed"
  exit 1
fi
```

Explain what a hash proves and what it does not prove. A matching hash shows the file did not change since the hash was recorded. It does not show the original collection was correct.

### Discussion prompts

1. Which of the four checks is most important for a public server?
2. How would the lab change for a workstation profile?
3. What evidence would convince an assessor that a gap was fixed?
4. Why keep the before state of a system?
5. How does automation change the reliability of evidence?

### Connection to the module

The manual checks in this lab mirror what an assessment tool does at scale. The next step in a real program is to use CIS-CAT Lite or Pro Assessor and compare the tool report with the manual pattern. The tool covers many more settings. The pattern of baseline, collect, compare, report stays the same.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD. Accessed 2026-11-27.
- [Linux chage manual](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-27.
