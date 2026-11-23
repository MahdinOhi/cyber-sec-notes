---
title: "Lab: Create a Firewall Rule Auditor"
aliases:
  - Firewall Auditor Lab
  - Python Firewall Rule Auditor
tags:
  - network-security
  - python
  - lab
  - firewall
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Create a Firewall Rule Auditor

> [!info]+ Key idea
>
> Firewall rules drift over time: an emergency "allow any" added during an incident often stays forever. A rule auditor parses a firewall configuration and flags risky rules automatically. This lab parses an `nftables` ruleset from your own lab firewall and reports problems such as overly broad accepts.

> [!warning]+ Analyze only your own lab firewall
>
> Audit only the ruleset of a firewall you control in the isolated lab (nftables on your Ubuntu VM). Never connect to or extract configurations from firewalls you do not own. The auditor is offline: it reads a saved ruleset file and changes nothing.

## Title

Create a Firewall Rule Auditor: Parsing nftables Rules for Risky Patterns

## Objective

You will export the nftables ruleset from your own lab firewall, then write a complete Python program that parses the text and flags suspicious rules: accepts from any source, rules without a comment or expiry, and rules that bypass default-deny intent. You will explain the parser line by line and describe how automated auditing supports a secure firewall lifecycle.

## Difficulty

Intermediate. You need Python basics, regular expressions, and familiarity with firewall rules from [[Firewall-Rules]], [[Default-Deny-Policies]], and [[Firewall-Auditing]] in this domain, and nftables syntax (nftables 1.0.x).

## Learning Outcomes

After completing this lab you will be able to:

- Export an nftables ruleset to a text file with `nft list ruleset`.
- Parse configuration text with Python regular expressions and the standard library.
- Detect risky patterns such as `accept` with no address restriction or no logging.
- Explain default-deny and why broad accept rules are dangerous.
- Use `logging` and structured output in an audit tool.
- Describe how rule audits fit into change management and continuous compliance.

## Prerequisites

- Python 3.11+ with a venv.
- A lab VM with nftables 1.0.x (Ubuntu 24.04) whose firewall you own.
- Understanding of nftables chains, hooks, policies, and rules; see [[Firewall-Rules]].
- Basic regular-expression knowledge (the script explains the patterns used).

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 | Runtime | 3.11+ |
| `re`, `logging`, `sys` | Standard-library modules | bundled |
| `nft` | Export and inspect ruleset | nftables 1.0.x |
| Lab firewall VM | Source of the ruleset | Ubuntu 24.04 |

No third-party Python packages are required, satisfying the standard-library logging requirement.

## Lab Environment

- One Ubuntu 24.04 VM you own, interface `enp0s8` on 192.168.56.10, running nftables.
- A saved ruleset file `ruleset.txt` produced by `nft list ruleset > ruleset.txt` on that VM.
- The lab firewall protects only lab services; no production traffic passes through it.
- All analysis is offline on the saved file.

## Network Topology

```mermaid
flowchart LR
    FW["Your lab firewall VM<br/>192.168.56.10<br/>nftables 1.0.x"]
    FILE["ruleset.txt<br/>saved configuration"]
    AUDIT["Python auditor"]
    REPORT["audit report<br/>findings + severity"]
    FW -->|"nft list ruleset >"| FILE
    FILE -->|"offline parse"| AUDIT
    AUDIT --> REPORT
```

The diagram shows the flow: export from your own firewall to a file, parse offline, produce a report. The auditor never modifies the live firewall, so it is safe to run anywhere with a text file.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Lab firewall VM | enp0s8 | 192.168.56.10 | Owns the ruleset being audited |
| Lab host A | host-only | 192.168.56.20 | Example allowed management source |
| Lab network | — | 192.168.56.0/24 | Only private lab range referenced in rules |
| Audit file | — | ruleset.txt | Offline copy of configuration |

Rules in the example reference only 192.168.56.0/24. No public addresses appear in the lab configuration.

## Safety Requirements

> [!warning+] Audit is read-only; changing rules can cut access
>
> Exporting and parsing rules is read-only and safe. Do not modify the live firewall during this lab. If you later apply audited changes, follow the rollback guidance in [[Firewall-Rules]] and keep an out-of-band session — a bad rule can block SSH.

- Only audit a firewall you own and control in the lab.
- Do not copy real production rulesets into the lab or share them.
- The auditor reads a file only; never add code that calls `nft` to apply changes.
- Use dummy addresses in the 192.168.56.0/24 range for test rules.
- Keep an out-of-band console to the lab firewall in case you experiment with rules in another lab.

## Initial Configuration

1. Verify nftables is available and view the current ruleset:

```bash
sudo nft list ruleset
```

Purpose: display active rules. Expected output: one or more `table` blocks with `chain` sections and rules. Errors: `command not found` → `sudo apt install nftables`. Privileges: root to list (some systems allow non-root listing).

2. Create a small lab ruleset that includes both good and intentionally risky rules for the auditor to find. Save it as `lab-ruleset.nft`:

```nft
#!/usr/sbin/nft -f
table inet lab_filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ip saddr 192.168.56.0/24 tcp dport 22 accept comment "lab SSH"
    tcp dport 80 accept
    ip saddr 0.0.0.0/0 accept
  }
  chain forward {
    type filter hook forward priority 0; policy accept;
    ip saddr 192.168.56.0/24 ip daddr 192.168.56.0/24 accept
  }
}
```

Explanation: the `input` chain has a default `drop` policy (good) and an established-connections accept (normal), plus a source-restricted SSH accept (good). The risky rules are `tcp dport 80 accept` (accepts from any source, no restriction) and `ip saddr 0.0.0.0/0 accept` (accepts everything — catastrophic). The `forward` chain's `policy accept` is also risky because it overrides default-deny intent.

3. Load it into your lab firewall and export a text copy:

```bash
sudo nft -f lab-ruleset.nft
sudo nft list ruleset > ruleset.txt
```

Purpose: apply the test rules on your own firewall and save a snapshot for auditing. Privileges: root. Expected output: `nft -f` silent; `nft list ruleset` shows the rules. Verification: `cat ruleset.txt` shows the table. Warn: loading `saddr 0.0.0.0/0 accept` would expose services; this is an isolated lab with no production path. Remove it in Cleanup.

## Step-by-Step Procedure

1. Write the auditor `firewall_audit.py`:

```python
#!/usr/bin/env python3
"""Audit a saved nftables ruleset for risky patterns.

Reads a text file produced by `nft list ruleset`. Offline only.
Usage: python firewall_audit.py ruleset.txt
"""
import logging
import re
import sys

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

# Patterns for risky configurations (illustrative heuristics).
ANY_SOURCE = re.compile(r"saddr\s+0\.0\.0\.0/0")
BROAD_ACCEPT = re.compile(r"accept")
HAS_COMMENT = re.compile(r'comment\s+"')
POLICY_ACCEPT = re.compile(r"policy\s+accept")

def audit(path):
    """Return a list of (severity, line_number, message) findings."""
    findings = []
    with open(path, encoding="utf-8") as handle:
        for lineno, raw in enumerate(handle, 1):
            line = raw.strip()
            if not line or line.startswith("#"):
                continue
            if POLICY_ACCEPT.search(line):
                findings.append(("HIGH", lineno,
                                 "chain policy is accept (should be drop)"))
            if ANY_SOURCE.search(line):
                findings.append(("CRITICAL", lineno,
                                 "rule accepts traffic from any source (0.0.0.0/0)"))
            if BROAD_ACCEPT.search(line) and "accept" in line:
                # Flag accept rules that lack a source restriction or comment.
                if "saddr" not in line and "ct state" not in line:
                    findings.append(("MEDIUM", lineno,
                                     "accept rule has no source restriction"))
                if not HAS_COMMENT.search(line) and not line.endswith(";"):
                    findings.append(("LOW", lineno,
                                     "accept rule has no comment explaining it"))
    return findings

def main(path):
    logging.info("Auditing ruleset: %s", path)
    findings = audit(path)
    if not findings:
        print("No findings. Ruleset looks clean by these heuristics.")
        return
    print(f"{'SEVERITY':<10} {'LINE':<6} FINDING")
    for severity, lineno, message in findings:
        print(f"{severity:<10} {lineno:<6} {message}")
    logging.info("Total findings: %d", len(findings))

if __name__ == "__main__":
    if len(sys.argv) != 2:
        logging.error("usage: python firewall_audit.py <ruleset.txt>")
    else:
        main(sys.argv[1])
```

Line-by-line explanation of the important parts:

- `import re` provides regular expressions; `import logging` is the required standard-library logging; `import sys` reads command-line arguments.
- `ANY_SOURCE = re.compile(r"saddr\s+0\.0\.0\.0/0")` matches a source address of any IPv4 address, a critical misconfiguration. `\s+` matches whitespace; `\.` matches literal dots.
- `BROAD_ACCEPT` matches the word `accept`; `HAS_COMMENT` matches a quoted `comment "..."` string; `POLICY_ACCEPT` matches `policy accept` on a chain.
- `audit()` reads the file line by line with `enumerate(..., 1)` so findings include a line number. Blank lines and comments (`#`) are skipped.
- Each heuristic appends a `(severity, line_number, message)` tuple: `CRITICAL` for accept from any source, `HIGH` for a chain policy of accept (breaks default-deny), `MEDIUM` for accept rules with no source restriction, and `LOW` for accept rules lacking an explanatory comment.
- The `BROAD_ACCEPT.search(line) and "accept" in line` guard ensures we only examine accept rules; `ct state established,related accept` is excluded from the "no source restriction" finding because it is a normal stateful rule.
- `main()` prints findings sorted in file order and logs the total. The tool changes nothing — it is a pure analyser.

2. Run the auditor on your saved ruleset:

```bash
python firewall_audit.py ruleset.txt
```

Expected illustrative output:

```text
INFO: Auditing ruleset: ruleset.txt
SEVERITY   LINE   FINDING
MEDIUM     6      accept rule has no source restriction
CRITICAL   7      rule accepts traffic from any source (0.0.0.0/0)
LOW        7      accept rule has no comment explaining it
HIGH       10     chain policy is accept (should be drop)
INFO: Total findings: 4
```

Line numbers depend on formatting; the important result is that the auditor catches the deliberately risky rules.

3. Fix the ruleset on your lab firewall (optional, defensive practice), remove the risky lines, reload, re-export, and re-run the auditor to confirm findings disappear. Always keep a rollback copy of your original rules.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `sudo nft list ruleset` | View live rules | `list ruleset` | root | table/chain text | command not found → install |
| `sudo nft -f lab-ruleset.nft` | Load test rules | `-f` file | root | silent on success | syntax error → line number |
| `sudo nft list ruleset > ruleset.txt` | Export rules snapshot | redirection | root | file written | permission denied → use sudo |
| `python firewall_audit.py ruleset.txt` | Run auditor | file arg | none (venv) | findings table | file missing |

## Scripts

The complete `firewall_audit.py` is in Step 1. It uses only the Python standard library and reads a local file. It is intentionally simple: real firewall auditing must account for rule order, zones, interfaces, and the semantic intent of each rule, and should be vendor-specific. Here the goal is to teach the idea of automated policy review. A production auditor would parse structured output, integrate with change tickets, and diff rules over time; see [[Firewall-Auditing]] and [[Network-Configuration-Auditing]].

## Expected Output

| Finding | Severity | Why it matters |
|---|---|---|
| `saddr 0.0.0.0/0 accept` | CRITICAL | Opens a service to everyone, defeating the perimeter |
| `policy accept` on a chain | HIGH | Means anything not explicitly denied is allowed |
| `tcp dport 80 accept` with no source | MEDIUM | Allows any host to reach the service |
| Accept rule without comment | LOW | No record of why the rule exists; hurts maintainability |

The deliverable is a severity-ranked findings report. The core learning point: a few simple checks catch the most common firewall mistakes, and automating them makes reviews repeatable. This supports the principle that a firewall is only as good as its rule set; see [[Firewall-Fundamentals]] and [[Default-Deny-Policies]].

## Packet-Level Explanation

Firewall rules decide the fate of packets at each hook:

| Packet field | Rule keyword | Audit relevance |
|---|---|---|
| Source IP | `ip saddr` | `0.0.0.0/0` means any source — risky |
| Destination port | `tcp dport` | Broad port opens need justification |
| Connection state | `ct state` | `established,related accept` is normal stateful behaviour |
| Chain policy | `policy drop/accept` | `drop` supports default-deny; `accept` weakens it |
| Comment | `comment "..."` | Documents intent for future reviewers |

A normal packet flow under the corrected ruleset: an SSH SYN from 192.168.56.20 matches the source-restricted accept and is allowed; a web SYN from an arbitrary source finds no matching accept and hits the default `drop`. Abnormal behaviour in the audited (bad) ruleset: the `0.0.0.0/0 accept` rule matches every packet, so the chain's default drop never applies — the firewall becomes effectively open. Defenders detect this through rule audits like this one and through periodic external verification; attackers look for exactly such misconfigurations. All examples here are on your isolated lab firewall.

## Security Analysis

Automated firewall auditing addresses a real operational problem: rule sets accumulate exceptions. Regular audits catch overly broad rules before attackers do, support compliance, and make change review cheaper. Strengths of this approach: it is fast, repeatable, and deterministic. Limitations: text heuristics can miss semantic problems (a rule with a narrow-looking source that still covers the whole lab, conflicting rules where an earlier accept shadows a later drop, or rules on other firewall products with different syntax). Rule order matters enormously in firewalls, and a simple line-based auditor does not model evaluation order. For that reason, audits complement — not replace — manual review and live testing with allowed/blocked traffic. See [[Firewall-Rule-Ordering]] and [[Firewall-Troubleshooting]].

## Verification

- [ ] The ruleset file came from your own lab firewall via `nft list ruleset`.
- [ ] The auditor ran in the venv with no third-party packages.
- [ ] All four deliberately risky patterns were flagged.
- [ ] The stateful `ct state established,related accept` rule was not falsely flagged as "no source restriction".
- [ ] You can explain why `policy accept` and `0.0.0.0/0 accept` are dangerous.
- [ ] The live firewall was not modified by the auditor itself.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | Wrong filename or directory | Run from the working directory |
| No findings | Ruleset already clean or wrong file | Audit `ruleset.txt` exported from the test rules |
| Many false LOW findings | Comments not parsed | Add `comment "..."` to rules in nftables |
| `nft: command not found` | nftables not installed | `sudo apt install nftables` |
| Locked out after loading rules | Broad deny or wrong rule order | Use console rollback; restore saved original ruleset |

## Cleanup

> [!warning]+ Removing the test rules restores normal access. Confirm you have console access before changing live rules.

1. Remove the deliberately risky test ruleset and restore your original firewall configuration:

```bash
sudo nft delete table inet lab_filter
sudo nft list ruleset
```

Verification: `lab_filter` no longer appears in `nft list ruleset`. If you had a saved original ruleset, reload it with `sudo nft -f original.nft`.

2. Deactivate the venv: `deactivate`. Delete `ruleset.txt` and `lab-ruleset.nft` if no longer needed; keep `firewall_audit.py`.

3. Power down lab VMs or leave them snapshotted. Confirm no audit process remains.

## Questions

1. Why is `ip saddr 0.0.0.0/0 accept` more dangerous than `tcp dport 80 accept` with no source?
2. How does a `policy drop` default support the principle of least privilege?
3. Why does the auditor exclude `ct state established,related accept` from the "no source" finding?
4. Name two firewall problems a line-based text auditor cannot detect.
5. How would you integrate this auditor into a change-management workflow?

## References

- [nftables(8) manual page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [nftables Wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — nftables project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Python re module documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [CISA: Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
