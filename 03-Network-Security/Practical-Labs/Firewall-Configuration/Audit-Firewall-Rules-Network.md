---
title: Audit Firewall Rules Network Lab
aliases:
  - Firewall Rule Audit Lab
  - Firewall Ruleset Review Exercise
tags:
  - network-security
  - firewalls
  - audit
  - nftables
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit Firewall Rules Network Lab

> [!info]+ Key idea
>
> Firewall rulesets drift over time: rules are added for temporary needs, broad allows creep in, and old rules become unreachable. In this lab you audit a deliberately untidy lab ruleset, find shadowed and overly broad rules, produce a findings report, and apply a hardened ruleset with a safe rollback.

## Title

Auditing a lab firewall ruleset: detecting shadowed rules, broad allows, unused rules, and logging gaps, then applying a hardened version.

## Objective

By the end of this lab you will be able to:

1. Explain rule shadowing, redundancy, and excessive breadth with concrete examples.
2. Read an nftables ruleset and identify rules that can never match because an earlier rule captures the same traffic.
3. Use a script to flag broad allow rules and rules with zero packet counters.
4. Produce a structured audit report with severity, evidence, and remediation.
5. Replace the audited ruleset with a hardened one while preserving required traffic and keeping a console rollback.

The theory behind this lab is in [[Firewall-Auditing]], [[Firewall-Rule-Ordering]], and [[Firewall-Rules]].

## Difficulty

Intermediate to advanced. Auditing requires careful reading rather than advanced syntax; the challenge is spotting interactions between rules.

## Learning Outcomes

After this lab you can explain why first-match evaluation can make a rule dead code, identify an allow rule that is broader than its purpose, interpret packet counters as evidence of use, prioritise findings by risk, and document a before-and-after ruleset that removes the issues without breaking the lab.

## Prerequisites

- [[Configure-Nftables-Lab]] and [[Allow-Selected-Services-Network]] for nftables rulesets.
- [[Firewall-Rule-Ordering]] and [[Default-Deny-Policies]] from Module 3 if available.
- Comfort reading nftables output and using the Linux console.
- Snapshot capability and console access to the lab gateway.

## Required Tools

- `gw-vm` (Ubuntu 24.04 LTS, `192.168.56.1` and `10.0.0.1`) with nftables 1.0.x, `mgmt-vm` (`192.168.56.10`), and `server-vm` (`10.0.0.80`).
- A deliberately untidy ruleset loaded from `~/untidy.nft` (provided below).
- Python 3.11+ for the analysis helper script; `nft list ruleset` and `nft -a list chain` for evidence.
- Dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Snapshot the gateway (`fw-audit-clean`) and keep console access before loading or replacing any ruleset. Use only `192.168.56.0/24` and `10.0.0.0/24`, and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never audit or modify a production firewall as part of this lab, and never target public IPs or third-party systems. Ensure the SSH allow for `192.168.56.10` survives in the hardened ruleset; otherwise you may lock yourself out.

The starting ruleset is intentionally flawed: a broad allow placed before a narrow deny makes the deny dead code, several rules have no counters, and a stale allow references a retired service. Your task is to find and fix these issues.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10"] -->|"SSH, HTTP"| G["gw-vm<br/>untidy ruleset"]
    T["test-vm 192.168.56.30"] -->|"should be denied"| G
    G --> S["server-vm 10.0.0.80"]
    G --> R["Audit report<br/>findings + hardened ruleset"]
    Note["An early broad allow can make<br/>later narrow rules unreachable"]
```

The diagram shows that the audit is about the rules themselves, not the packet capture: the same traffic passes through the gateway before and after the fix, but the verdict distribution changes.

## IP Addressing Plan

| Role | Address | Intended access | Finding related to it |
|---|---|---|---|
| Management | `192.168.56.10` | SSH to gateway, HTTP to server | should remain allowed |
| Test source | `192.168.56.30` | denied | may be wrongly allowed by a broad rule |
| Server | `10.0.0.80` | HTTP from mgmt only | stale rule references old port 8080 |
| Retired service | any | none | rule should be removed |

All addresses are private lab addresses; the retired service is fictional.

## Safety Requirements

- Snapshot before loading the untidy ruleset and again before applying the hardened one.
- Keep console access and verify SSH from `mgmt-vm` after every ruleset change.
- Do not run the audit script against a production firewall or a ruleset you do not own.
- Save both `nft -c -f` checks and `nft list ruleset` output as evidence; never edit a live ruleset without a check and a backup.
- Use only private addresses and dummy credentials; do not test public IPs or third-party systems.
- Treat zero-counter rules as suspects, not proof — a rule may be unused because the traffic has not occurred yet.

## Initial Configuration

Save the clean baseline and load the untidy ruleset:

```bash
# Purpose: preserve the known-good state before introducing audit findings.
sudo nft list ruleset > ~/audit-clean-baseline.txt
nft -c -f ~/untidy.nft
sudo nft -f ~/untidy.nft
sudo nft -a list ruleset > ~/audit-untidy.txt
```

`nft -c -f` checks syntax without applying; `nft -a` prints handle numbers needed for targeted deletion. Expected output is no errors from the check and a full ruleset listing with handles. If the file is invalid, fix the syntax before loading.

## Step-by-Step Procedure

1. Read `~/audit-untidy.txt` line by line and mark each rule: match, verdict, and whether an earlier rule already covers it.
2. Generate sample traffic: SSH and HTTP from `mgmt-vm`, HTTP from `test-vm`, and a connection to the retired port 8080. Run these only inside the lab.
3. Capture the ruleset again with counters and compare: `sudo nft -a list ruleset > ~/audit-after-traffic.txt`.
4. Run the Python audit helper (see Scripts) against the saved ruleset files and record its findings.
5. Classify each finding by severity: a broad allow that permits an untrusted source is high; a redundant rule is low; a missing log rule is informational.
6. Write the audit report: finding, evidence (rule number and counter), impact, and recommendation.
7. Build the hardened ruleset (see Scripts) that removes the broad allow, deletes the stale rule, and adds counters and logging for denied traffic.
8. Validate with `nft -c -f`, apply with `nft -f`, and re-run the same traffic tests. Confirm SSH and HTTP from `mgmt-vm` still work and `test-vm` is denied.
9. Compare `~/audit-clean-baseline.txt` with the hardened ruleset and save as `~/audit-hardened.txt`.
10. Roll back from the console if any required flow breaks.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `nft list ruleset` | Print all rules | No flags | `sudo` | Full ruleset |
| `nft -a list ruleset` | Print rules with handles | `-a` adds `handle N` | `sudo` | Rules with handle identifiers |
| `nft -c -f FILE` | Validate a ruleset file | `-c` check only | `sudo` | No output on success |
| `nft -f FILE` | Load a ruleset | `-f` file | `sudo` | No output on success |
| `nft delete rule inet T C handle N` | Delete a specific rule | handle from `-a list` | `sudo` | No output; wrong handle deletes wrong rule |
| `nft reset counters` | Zero all counters | No arguments | `sudo` | No output — useful before a controlled test |
| `python3 audit_nft.py FILE` | Run the audit helper | file path | User | Findings list |
| `diff -u FILE1 FILE2` | Compare rulesets | `-u` unified diff | User | Added/removed lines |

Verification: after each change, run `nft -a list ruleset` and re-test SSH and HTTP from `mgmt-vm` and denial from `test-vm`. A rule that disappears from the listing was removed correctly.

## Scripts

The deliberately untidy ruleset `~/untidy.nft`:

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: intentionally flawed ruleset for audit practice.
table inet auditfw {
    chain input {
        type filter hook input priority 0; policy drop;
        iif "lo" accept
        ct state established,related accept
        ip saddr 192.168.56.0/24 tcp dport 22 accept
        ip saddr 192.168.56.30 tcp dport 22 drop
        tcp dport 8080 accept
        counter drop
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ip saddr 192.168.56.0/24 tcp dport 80 accept
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 tcp dport 80 accept
        counter drop
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Flaws to find: the INPUT rule allowing SSH from the whole `192.168.56.0/24` makes the later deny for `192.168.56.30` unreachable; the port 8080 allow is stale; the second FORWARD HTTP rule is redundant because the first already allows it; and there is no logging on the catch-all drops.

Python audit helper `~/audit_nft.py`:

```python
#!/usr/bin/env python3
# Authorized lab use only: heuristic checks on a saved nftables listing.
import re
import sys

BROAD = re.compile(r"192\.168\.56\.0/24")
COUNTER = re.compile(r"counter packages|counter packets")

def main(path):
    text = open(path, encoding="utf-8").read()
    lines = text.splitlines()
    findings = []
    for i, line in enumerate(lines, 1):
        if BROAD.search(line) and "accept" in line:
            findings.append((i, "HIGH", "broad allow from whole lab subnet", line.strip()))
        if "dport 8080" in line:
            findings.append((i, "MEDIUM", "retired service port still allowed", line.strip()))
        if "accept" in line and not COUNTER.search(line):
            findings.append((i, "LOW", "allow rule has no counter evidence", line.strip()))
        if line.strip().startswith("counter drop"):
            findings.append((i, "INFO", "deny rule has no logging prefix", line.strip()))
    for i, sev, msg, line in findings:
        print(f"line {i} [{sev}] {msg}: {line}")
    print(f"Total findings: {len(findings)}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit("usage: python3 audit_nft.py SAVED_RULESET.txt")
    main(sys.argv[1])
```

Explanation: the script reads a saved text listing, not a live firewall, so it is safe. It flags broad source subnets on accept rules, a known retired port, allow rules without counters, and deny rules without log prefixes. Expected output is a list of findings with severities and a total. It is a heuristic: a broad allow may be intentional, so every finding needs human review.

The hardened ruleset `~/hardened.nft` removes the flaws:

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: hardened version after audit.
table inet auditfw {
    chain input {
        type filter hook input priority 0; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 tcp dport 22 ct state new counter accept
        log prefix "LAB-INPUT-DROP " counter drop
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 ip daddr 10.0.0.80 tcp dport 80 ct state new counter accept
        log prefix "LAB-FWD-DROP " counter drop
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Explanation: SSH is now allowed only from `192.168.56.10`; the stale 8080 rule and the redundant duplicate are removed; counters prove use; and log prefixes record denied traffic. Validate with `nft -c -f ~/hardened.nft` before loading.

## Expected Output

Illustrative audit helper output (Python 3.11, saved untidy ruleset):

```text
line 6 [HIGH] broad allow from whole lab subnet: ip saddr 192.168.56.0/24 tcp dport 22 accept
line 8 [MEDIUM] retired service port still allowed: tcp dport 8080 accept
line 6 [LOW] allow rule has no counter evidence: ip saddr 192.168.56.0/24 tcp dport 22 accept
line 10 [INFO] deny rule has no logging prefix: counter drop
Total findings: 7
```

Illustrative counter comparison after test traffic:

```text
Before: ip saddr 192.168.56.0/24 tcp dport 22 accept  counter packets 6
        ip saddr 192.168.56.30 tcp dport 22 drop       counter packets 0
```

Zero packets on the deny rule is the evidence that the broad allow shadowed it. If your counters differ, reset them with `nft reset counters` before a fresh, controlled test.

## Packet-Level Explanation

Rule evaluation is first-match per hook. The table shows why the deny rule in the untidy ruleset never fires.

| Order | Rule | Packet from `192.168.56.30` to port 22 | Verdict |
|---|---|---|---|
| 1 | loopback accept | no match | — |
| 2 | established,related accept | no match (SYN is NEW) | — |
| 3 | saddr `192.168.56.0/24` dport 22 accept | matches | accepted here |
| 4 | saddr `192.168.56.30` dport 22 drop | never reached | dead rule |
| 5 | counter drop | never reached | dead for this packet |

The subnet `192.168.56.0/24` includes `192.168.56.30`, so rule 3 captures the traffic that rule 4 intended to block. Because evaluation stops at the first match, rule 4 is unreachable for SSH from that host. The hardened ruleset narrows rule 3 to the single management address, so traffic from `192.168.56.30` falls through to the log-and-drop rule and the counter increments. This is rule shadowing, and it is why audit must consider order and specificity together, not just the presence of a rule.

## Security Analysis

The root cause of rule drift is change over time without review: temporary allows stay after the project ends, and broad rules are added to "make it work" without narrowing later. Impact includes unintended exposure (the untrusted test VM could SSH to the gateway), loss of auditability, and difficulty troubleshooting because dead rules mislead the reader.

Strengths of a structured audit include reproducibility and evidence-based prioritisation. Limitations of this lab's helper are that it only checks text patterns: it cannot prove reachability for complex chain graphs, sets, or jumps to other chains, and a zero counter may simply mean the traffic has not occurred. Human review remains essential. The hardened ruleset follows least privilege and adds logging so future audits have data. Regular audits should be scheduled, and every temporary rule should carry an expiry note in a change record.

## Verification

- The audit helper reports at least the four expected finding types on the untidy ruleset.
- The deny rule for `192.168.56.30` has zero packets while the broad allow has packets, proving shadowing.
- After loading `~/hardened.nft`, SSH from `192.168.56.10` still works and SSH from `192.168.56.30` fails.
- The catch-all drop rules have log prefixes, and `dmesg -w` shows `LAB-INPUT-DROP` when a disallowed packet arrives.
- `nft -a list ruleset` shows no rule allowing port 8080 and no duplicate HTTP rule.
- `diff -u` between the pre-lab baseline and the hardened ruleset shows only the intended changes.
- Rolling back restores the baseline ruleset and original connectivity.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `nft -f` fails after editing | Syntax error or missing semicolon | Run `nft -c -f` and fix the reported line |
| SSH blocked after hardened ruleset | Management IP mistyped | From console run `nft -f ~/audit-clean-baseline.txt` and correct the source |
| Audit helper reports no findings | Wrong file or ruleset already hardened | Re-load `~/untidy.nft` and save a fresh listing |
| Deny counter stays zero after test | Broad allow still present | Check rule order with `nft -a list ruleset` and remove the broad rule |
| No log messages appear | Log rule placed after an accept | Ensure `log prefix ... drop` is the final rule in the chain |

## Cleanup

1. From the console, restore the baseline: `sudo nft -f ~/audit-clean-baseline.txt` (or `nft delete table inet auditfw` then reload), and verify SSH works.
2. Delete `~/untidy.nft`, `~/hardened.nft`, `~/audit_nft.py`, and the saved listing files if not needed for a report.
3. Confirm `nft list ruleset` matches `~/audit-clean-baseline.txt` before shutting down.
4. Shut down the VMs and restore the `fw-audit-clean` snapshot on the gateway.

## Questions

1. What is rule shadowing and how do counters help prove it?
2. Why is a rule allowing `192.168.56.0/24` broader than needed for SSH management?
3. Why should a deny rule include a log prefix?
4. What are two limitations of a text-based audit script?
5. Why must you re-test traffic after applying a hardened ruleset?

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — netfilter project, current. Accessed 2026-11-23.
- [`nft` man page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Cisco: Firewall Rule Best Practices](https://www.cisco.com/c/en/us/support/security/asa-5500-series-next-generation-firewalls/products-tech-notes-list.html) — Cisco Systems, current. Accessed 2026-11-23.
