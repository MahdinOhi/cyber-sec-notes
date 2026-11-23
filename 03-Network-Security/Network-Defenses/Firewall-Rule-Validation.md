---
title: Firewall Rule Validation
aliases:
  - Firewall Rule Auditing Script
  - Rule Shadow Detection
tags:
  - network-security
  - automation
  - firewall
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Rule Validation

> [!info]+ Key idea
>
> Firewall rule validation checks a rule set for problems such as shadowed rules, overly broad permits, missing logging, and violations of policy. Automating these checks turns a manual review into a repeatable report. The script below parses iptables-save output read-only and never changes firewall state.

## 1. Why Validate Rules

Firewalls fail in two common ways: rules are too permissive, or rules are in the wrong order. A permit placed before a deny can silently defeat a security policy; a broad `ACCEPT` on any port can expose a service. Manual review is slow and error-prone, especially as rule sets grow. Automated validation applies the same checks every time and records the result.

Related concepts are covered in [[Firewall-Rules]], [[Firewall-Rule-Ordering]], [[Firewall-Auditing]], and [[Default-Deny-Policies]].

> [!warning]+ Read-only by design
>
> The script in this note only reads a saved rule file. It does not add, delete, or modify rules. Never run untested automation against a production firewall: a single wrong command can cut remote access. Always keep an out-of-band session and a tested rollback.

## 2. Common Rule Problems

- Shadowed rule: an earlier rule matches the same traffic, so the later rule never fires.
- Overly broad permit: a rule accepts any source or any port when a narrower rule is intended.
- Missing logging: deny rules without logging make incidents invisible.
- Missing default deny: a policy that ends in ACCEPT allows anything not explicitly blocked.
- Redundant duplicate: two identical rules; the second is dead.
- Uncommented rule: no owner or purpose, which blocks future maintenance.

## 3. iptables-save Format

`iptables-save` prints tables with sections such as `*filter`, chain declarations with policies (`:INPUT ACCEPT [0:0]`), and rules beginning with `-A`. A rule looks like:

```text
-A INPUT -s 192.168.56.10/32 -p tcp --dport 22 -j ACCEPT
```

Reading a saved copy with `iptables-save > /tmp/rules.txt` is safe and needs only root to read the full table. Ubuntu 24.04 may use nftables behind iptables; `iptables-save` still works in compatibility mode. The parser below handles the common `-s`, `-d`, `-p`, `--dport`, and `-j` tokens.

## 4. Complete Documented Script

```python
#!/usr/bin/env python3
"""Illustrative: read iptables-save output and flag suspicious rules.

Read-only: does not modify firewall state.
Privileges: none for parsing a saved file.
"""
import argparse
import ipaddress
from pathlib import Path

def parse_args():
    parser = argparse.ArgumentParser(description="Validate saved iptables rules")
    parser.add_argument("--file", required=True, help="iptables-save output file")
    return parser.parse_args()

def parse_rules(path):
    """Return a list of dicts describing each -A rule in the filter table."""
    rules = []
    in_filter = False
    for raw in Path(path).read_text(encoding="utf-8").splitlines():
        line = raw.strip()
        if line.startswith("*filter"):
            in_filter = True
            continue
        if line.startswith("*"):
            in_filter = False
            continue
        if not in_filter or not line.startswith("-A "):
            continue
        tokens = line.split()
        rule = {"chain": tokens[1], "src": "0.0.0.0/0", "dst": "0.0.0.0/0",
                "proto": "any", "dport": "any", "target": "UNKNOWN"}
        for i, tok in enumerate(tokens):
            if tok == "-s" and i + 1 < len(tokens):
                rule["src"] = tokens[i + 1]
            elif tok == "-d" and i + 1 < len(tokens):
                rule["dst"] = tokens[i + 1]
            elif tok == "-p" and i + 1 < len(tokens):
                rule["proto"] = tokens[i + 1]
            elif tok == "--dport" and i + 1 < len(tokens):
                rule["dport"] = tokens[i + 1]
            elif tok == "-j" and i + 1 < len(tokens):
                rule["target"] = tokens[i + 1]
        rule["text"] = line
        rules.append(rule)
    return rules

def key(rule):
    """A tuple that identifies equivalent matching conditions."""
    return (rule["chain"], rule["src"], rule["dst"], rule["proto"], rule["dport"])

def audit(rules):
    """Yield human-readable findings."""
    seen = {}
    for index, rule in enumerate(rules, start=1):
        k = key(rule)
        if k in seen:
            yield f"Rule {index}: duplicate of rule {seen[k]} (dead rule)"
        else:
            seen[k] = index
        if rule["target"] == "ACCEPT" and rule["src"] == "0.0.0.0/0" \
                and rule["dport"] == "any":
            yield f"Rule {index}: broad ACCEPT from any source to any port"
        if rule["target"] in ("DROP", "REJECT") and "-j LOG" not in rule["text"] \
                and "LOG" not in rule["text"]:
            yield f"Rule {index}: deny rule has no adjacent LOG target"
        # Shadow check: an earlier broad ACCEPT covers this narrower rule.
        for earlier in rules[:index - 1]:
            if earlier["target"] in ("ACCEPT", "DROP", "REJECT") and \
                    earlier["chain"] == rule["chain"] and \
                    earlier["src"] == "0.0.0.0/0" and \
                    earlier["dport"] == "any" and k != key(earlier):
                yield f"Rule {index}: possibly shadowed by rule {rules.index(earlier)+1}"
                break

def main():
    args = parse_args()
    rules = parse_rules(args.file)
    print(f"Parsed {len(rules)} rules from {args.file}")
    findings = list(audit(rules))
    if findings:
        for finding in findings:
            print(" -", finding)
    else:
        print("No issues detected by these checks")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `in_filter` tracks whether the current section is `*filter`; rules in `nat` or `mangle` are ignored to keep the parser simple.
- The `rule` dictionary defaults each field to a broad value, so a rule that omits `-s` is treated as `any source` rather than silently disappearing.
- The token loop looks for flag/value pairs; this is a simple parser, not a full iptables grammar, which is why the note states its limits.
- `key(rule)` builds a tuple of matching conditions, used to detect duplicates.
- The broad ACCEPT check flags rules that permit any source to any port, which usually indicate a mistake.
- The shadow check is intentionally conservative: it flags a possible issue when an earlier catch-all rule in the same chain exists. It reports "possibly" because a real analysis must also compare ports, interfaces, and protocol.
- `rules.index(earlier) + 1` finds the position of the earlier rule for the message.

Execution:

```bash
# Purpose: capture the current lab firewall rules read-only.
sudo iptables-save > /tmp/rules.txt
# Privileges: root to read all tables.

# Purpose: run the validator.
python firewall-audit.py --file /tmp/rules.txt
```

Expected output (illustrative):

```text
Parsed 4 rules from /tmp/rules.txt
 - Rule 2: broad ACCEPT from any source to any port
 - Rule 4: possibly shadowed by rule 2
```

Errors: an empty parse means the file has no `filter` section; unexpected tokens are ignored, so verify findings manually; a permission error on `iptables-save` means elevation is needed. Verification: compare reported rules with `sudo iptables -S`. Security implications: the report reveals policy; store it securely. Cleanup: no firewall changes, so no rollback is needed.

## 5. Detection, Mitigation, and Safe Change Process

If the script finds issues, the safe process is:

1. Review each finding manually against the intended policy.
2. Write the proposed rule change in a text file and have it peer-reviewed.
3. Test in a lab VM with the same rule set.
4. Apply with a rollback script ready: for every `iptables -A`, prepare the matching `iptables -D`.
5. Verify with a permitted and a blocked connection test.
6. Preserve the before-and-after `iptables-save` output.

> [!warning]+ Lockout risk
>
> Adding a deny rule before your SSH permit can disconnect you. Use the `INPUT` chain with a permit for your management IP first, keep an existing session open, and schedule a console or out-of-band session before making changes.

## 6. Limitations

- The parser understands only common iptables tokens; complex matches with modules are ignored.
- nftables-native rule sets need a different parser; use `nft list ruleset` output.
- Shadow detection is approximate and can produce false positives.
- The script cannot know business intent, so a broad rule may be deliberate.
- It validates saved text, not the live kernel state, which could differ if rules changed after the snapshot.

## References

- [iptables Documentation](https://www.netfilter.org/documentation/) — Netfilter project, current. Accessed 2026-11-23.
- [nftables Wiki](https://wiki.nftables.org/) — Netfilter project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Python Documentation: pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Cisco IOS Access Control Lists Configuration Guide](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, current. Accessed 2026-11-23.
