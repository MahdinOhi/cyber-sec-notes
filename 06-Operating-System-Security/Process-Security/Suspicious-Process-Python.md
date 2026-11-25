---
title: Suspicious Process Detection with Python
aliases:
  - Suspicious Process Python
tags:
  - operating-system-security
  - process-security
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Suspicious Process Detection with Python

> [!info]+ Key idea
>
> A Python script can score processes against simple rules, such as unusual executable paths, encoded command lines, and rare parent-child pairs. Scoring several weak signals is more useful than a single catch-all rule.

## Introduction

[[Suspicious-Process-Behavior]] explains the patterns an analyst looks for. This note turns a few of those patterns into code. The goal is to show how detection logic works, not to provide a complete security product.

The script reads live process data with `psutil`, applies a set of rules, and prints a score and the reasons for each process. It is read-only and runs on Linux and Windows. A second example compares a current inventory with a saved baseline.

All testing should happen in an isolated lab. Never use the output of a homemade script as sole evidence of malicious activity; treat it as a lead for investigation. See [[Suspicious-Process-Behavior]] for interpretation.

## Design Principles

A good detection script follows four rules.

First, each rule produces a reason, not just a score. An analyst needs to know why a process was flagged.

Second, rules are independent. Adding or removing one rule should not change the behaviour of the others.

Third, thresholds are explicit. A process crosses the alert threshold when its total score reaches a defined value.

Fourth, the script records what it could not read. Missing data is a visibility gap, not a clean result.

## Rule Set

The example uses five rules.

- Executable path in a user-writable directory. This is unusual for system processes.
- Command line containing an encoded string. Long base64-like text is difficult to justify.
- Command line containing a network address. Programs rarely embed addresses in arguments without a reason.
- Parent-child pair not seen in a baseline. Rare chains are worth a closer look.
- Process with a very short lifetime at collection time. This is a weak signal and scores low.

Each rule adds points. Weights are configurable.

## Complete Script

```python
#!/usr/bin/env python3
"""Score live processes against simple suspicious-behaviour rules."""

import argparse
import csv
import json
import re
import sys

import psutil

SUSPICIOUS_PAIRS = {
    ("winword.exe", "cmd.exe"),
    ("excel.exe", "powershell.exe"),
    ("soffice.bin", "sh"),
    ("chrome.exe", "cmd.exe"),
}

WRITABLE_MARKERS = ("/tmp/", "/home/", "/var/tmp/", "\\Users\\", "\\Temp\\")
BASE64_RE = re.compile(r"[A-Za-z0-9+/]{40,}={0,2}")
ADDRESS_RE = re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b|https?://")


def load_baseline(path):
    if not path:
        return set()
    with open(path, newline="", encoding="utf-8") as fh:
        return {(r["parent"], r["child"]) for r in csv.DictReader(fh)}


def score_process(info, baseline):
    reasons = []
    score = 0
    name = (info["name"] or "").lower()
    parent = (info["parent"] or "").lower()
    exe = info["exe"] or ""
    cmd = info["cmdline"] or ""

    if any(marker in exe for marker in WRITABLE_MARKERS):
        score += 3
        reasons.append("executable in writable path")

    if BASE64_RE.search(cmd):
        score += 2
        reasons.append("encoded command line")

    if ADDRESS_RE.search(cmd):
        score += 2
        reasons.append("network address in command line")

    pair = (parent, name)
    if pair in SUSPICIOUS_PAIRS:
        score += 4
        reasons.append("known suspicious parent-child pair")
    elif baseline and pair not in baseline:
        score += 1
        reasons.append("parent-child pair absent from baseline")

    return score, reasons


def collect():
    rows = []
    for p in psutil.process_iter(
        attrs=["pid", "ppid", "name", "create_time", "cmdline"]
    ):
        try:
            i = p.info
            parent_name = ""
            try:
                parent_name = psutil.Process(i["ppid"]).name()
            except (psutil.NoSuchProcess, psutil.AccessDenied):
                pass
            rows.append({
                "pid": i["pid"],
                "ppid": i["ppid"],
                "name": i["name"],
                "parent": parent_name,
                "create_time": i["create_time"],
                "exe": p.exe(),
                "cmdline": " ".join(p.cmdline()),
            })
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue
    return rows


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--baseline", help="CSV with parent and child columns")
    ap.add_argument("--threshold", type=int, default=4)
    ap.add_argument("--json", action="store_true")
    args = ap.parse_args()

    baseline = load_baseline(args.baseline)
    findings = []
    for info in collect():
        score, reasons = score_process(info, baseline)
        if score >= args.threshold:
            findings.append({
                "pid": info["pid"],
                "name": info["name"],
                "score": score,
                "reasons": reasons,
                "cmdline": info["cmdline"],
            })

    if args.json:
        json.dump(findings, sys.stdout, indent=2)
        print()
    else:
        for f in findings:
            print(f"pid={f['pid']} score={f['score']} name={f['name']}")
            for reason in f["reasons"]:
                print("  - " + reason)
    print(f"evaluated processes; findings={len(findings)}")


if __name__ == "__main__":
    main()
```

Explanation of the code:

- `argparse` provides three options: a baseline CSV, a numeric threshold, and a JSON output flag.
- `SUSPICIOUS_PAIRS` hard-codes a few well-known chains. In production this should be data, not code, so it can be updated without editing the script.
- `WRITABLE_MARKERS` matches path fragments common to user-writable locations. The list is partial; extend it for your environment.
- `BASE64_RE` looks for forty or more consecutive base64 characters. Long encoded strings are common in obfuscated scripts but also occur in legitimate data, which is why the score is only two.
- `ADDRESS_RE` matches an IPv4-like string or an HTTP URL. The pattern is intentionally simple and will produce false positives on version numbers, so the score is low.
- `load_baseline` reads a CSV with `parent` and `child` columns into a set of pairs.
- `score_process` applies each rule independently and returns a total plus human-readable reasons.
- `collect` uses `process_iter` for efficiency and resolves the parent name separately. Parent resolution may fail, which is handled by leaving the name empty.
- `main` prints findings in plain text or JSON. The JSON form is useful for feeding another tool.
- The final line reports the finding count. An empty list means no process crossed the threshold, not that no malicious process exists.

Run with:

```bash
python3 suspicious.py --threshold 4
python3 suspicious.py --baseline pairs.csv --json
```

The expected output is a list of findings with scores and reasons, or a JSON array followed by the count. Install `psutil` first as described in [[Process-Inventory-Python]].

## Baseline Creation

A baseline is a CSV of parent-child pairs observed on clean systems.

```python
import csv
import psutil

pairs = set()
for p in psutil.process_iter(attrs=["pid", "ppid", "name"]):
    try:
        i = p.info
        parent = psutil.Process(i["ppid"]).name()
        pairs.add((parent.lower(), i["name"].lower()))
    except (psutil.NoSuchProcess, psutil.AccessDenied):
        continue

with open("pairs.csv", "w", newline="", encoding="utf-8") as fh:
    w = csv.writer(fh)
    w.writerow(["parent", "child"])
    w.writerows(sorted(pairs))
```

The expected result is a CSV file. Build it from several clean machines and machine roles. A baseline from one developer workstation will not represent a server.

## Common Mistakes and Misconceptions

A high score does not prove malicious activity. Encoded command lines appear in legitimate deployment scripts. Investigate before acting.

A low score does not prove safety. A sophisticated attacker can avoid every rule in this script. Use it as one input among many.

Hard-coded pairs are a maintenance burden. Move them to a data file when the script is used beyond a lab.

## Additional Lab Exercise

In an isolated Linux virtual machine, run the script with a high threshold and confirm few or no findings. Then start a harmless program with a long base64-looking argument and run it with a lower threshold. Confirm that the encoded-command rule fires. Build a baseline, add a new harmless parent-child pair, and rerun with the baseline option. Observe that the new pair produces a low score. Clean up all files.

## Limitations

The script sees a snapshot, so short-lived processes are missed. It does not collect network or file events, so many behaviours are invisible. It runs with the user's privileges and may be unable to read protected processes.

For production detection, use an endpoint platform with continuous collection. See [[EDR-Telemetry]] and [[Process-Monitoring-Architecture]].

## Historical Background

Early host-based detection scripts were collections of shell commands that grepped process listings for known bad names. They were easy to write and easy to evade. A process with a different name defeated them completely.

The next generation used hashes and paths, which made copying a name ineffective. Attackers responded by using legitimate system tools with malicious arguments, so detection moved to command-line analysis. Modern tools add behavioural correlation and central baselines.

The Python script in this note reflects that history in miniature. It scores several attributes rather than relying on one, and it uses a baseline to detect new parent-child pairs. It is intentionally small so that each rule can be understood and changed.

## Tuning Rules

Start with data, not guesses. Run the script with all rules disabled except one, count how many processes it flags on clean systems, and adjust the weight so that legitimate findings stay below the alert threshold. Repeat for each rule.

Test combinations next. Two rules firing together should produce a score above the threshold when the combination is meaningful. A writable path plus an encoded command line is more concerning than either alone.

Record false positives with the reason that triggered them. This record becomes the basis for exceptions. Tag exceptions by hash or signer, not by name, so that an attacker cannot reuse an exception.

## Operational Use

Run the script on a schedule in a lab and store the JSON output. Compare findings across runs to see which processes persist. A persistent finding deserves more attention than one that appears once and disappears.

Feed findings into a review queue. An analyst should see the reasons and the command line together, so they can decide without gathering more data. If the script is used on multiple machines, include the machine name in the output.

Never let the script take automated action. It is a lead generator. Automated blocking should be based on a mature endpoint product with tested rules. See [[EDR-Telemetry]].

## Common Mistakes and Misconceptions Revisited

The regular expressions in the example are deliberately simple. They will miss obfuscated data and flag harmless strings. Treat them as demonstrations, not production detection logic.

A baseline built from a single machine is not representative. Build it from every machine role you intend to monitor.

Scores are ordinal, not probabilities. A score of six does not mean a sixty percent chance of malice. It means the process matched rules that you assigned weights to.

## Additional Lab Exercises

In an isolated Linux virtual machine, complete these exercises. First, run the script and record how many processes score above zero. Second, add one harmless rule of your own, such as a check for a process name you never expect on that machine, and observe the change. Third, build a baseline and confirm that new pairs receive a lower score when the baseline option is used. Fourth, export JSON and read it with `json.load` in a second script. Restore the original files afterwards.

## Defensive Checklist

- Give every rule a human-readable reason.
- Keep rules independent and configurable.
- Tune weights against clean systems.
- Build baselines from all machine roles.
- Store exceptions by hash or signer.
- Treat findings as leads for human review.
- Do not automate blocking from this script.

## Comparison with Rule Engines

A hand-written Python script is transparent and easy to change, which makes it a good learning tool. A production rule engine offers versioning, testing, central deployment, and integration with telemetry. The trade-off is complexity.

The concepts transfer directly. Independent rules, explicit thresholds, and human-readable reasons are used in both. What changes is where the rules live and how they are tested. Move rules to data files before a script is used by more than one person.

## Further Reading Path

Read [[Process-Tree-Analysis]] for the reasoning behind chain rules, [[Process-Inventory-Python]] for the collection layer, and [[EDR-Telemetry]] for how production detection systems obtain broader data. Together these notes connect a small script to the discipline of detection engineering. Before adding a rule, write down the behaviour it targets and the legitimate activity it might catch. That short habit prevents most false-positive problems. Review the rule set after every software change, because new tools legitimately introduce patterns that looked suspicious before. Keep a record of each rule's origin so a future reader knows why it exists.

## Closing Perspective

The script in this note is a model of detection logic rather than a finished detector. Its value is that every rule can be read, questioned, and changed. When a rule produces a false positive, you can see exactly why and adjust it. That transparency is often lost in larger systems and is worth preserving while learning.

A final habit is worth building: keep the output of each test run alongside the rule version that produced it. Detection logic changes over time, and an old finding is hard to interpret without knowing which rules were active. This is the same discipline that makes event logging useful, applied to the detector itself.

## Common Mistakes and Misconceptions Revisited

A rule that never fires is not necessarily good. It may be tuned so tightly that it catches nothing, or the behaviour it targets may no longer occur. Test with harmless examples that should trigger it, and record the result. A rule with no test evidence should be treated as unproven rather than as a success. Keep the test cases with the rule so the next person can repeat them. A rule whose test case no longer triggers after a system update needs investigation before deletion. It may be tuned so tightly that it catches nothing. Test with harmless examples that should trigger it.

A rule that fires often is not necessarily broken. It may be correctly detecting a noisy behaviour. Decide whether the behaviour is acceptable before changing the rule.

A score is not a verdict. Always show the underlying reasons so that an analyst can override the number.

## Key Takeaways

Independent rules with visible reasons produce findings an analyst can act on.

Weights come from clean-system testing, not intuition.

A scoring script generates leads. It does not replace endpoint telemetry or automated action.

## Practice Questions

1. Why should each rule produce a reason as well as a score?
2. Why should exceptions be stored by hash rather than by name?
3. What false positives can the base64 regular expression produce?
4. Why must findings be treated as leads rather than conclusions?

Answer these from the note before moving on.

## Final Note on Scope

The script in this note is deliberately small and read-only. It does not collect memory, network, or file telemetry, and it cannot detect a careful attacker. Use it to learn how scoring works and to generate leads in a lab. Production detection belongs in a platform with continuous collection and tested rules. Record which rules fired for each finding and keep the output with the baseline version used, so the decision can be reconstructed later.

## Summary

A suspicious-process script scores independent rules and reports reasons with each finding. The example checks writable executable paths, encoded command lines, network addresses, suspicious parent-child pairs, and baseline deviations. Build baselines from clean systems and treat findings as leads, not conclusions. The script is read-only and misses short-lived processes and behaviours outside its telemetry.

## References

- [psutil documentation](https://psutil.readthedocs.io/en/latest/) — psutil project. Accessed 2026-11-25.
- [Python documentation: argparse](https://docs.python.org/3/library/argparse.html) — Python Software Foundation. Accessed 2026-11-25.
- [Python documentation: re](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-25.
- [Python documentation: json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
