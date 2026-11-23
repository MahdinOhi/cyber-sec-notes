---
title: Network Configuration Auditing
aliases:
  - Device Configuration Audit
  - Network Config Compliance Script
tags:
  - network-security
  - automation
  - configuration
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Configuration Auditing

> [!info]+ Key idea
>
> Network configuration auditing compares a device's running configuration with a written policy and reports deviations, a practice also called configuration drift detection. A script makes the comparison repeatable and produces evidence for compliance. This note audits a saved Cisco IOS-style configuration and a Linux sysctl file, both read-only.

## 1. Purpose and Scope

Configuration audits answer "does this device still match the approved standard?". They detect:

- Unauthorised changes, including attacker persistence such as a new local user.
- Drift after ad-hoc troubleshooting ([[Configuration-Auditing]] in the system security domain covers the general concept).
- Missing security settings such as logging, NTP, or password encryption.
- Services that should be disabled but were re-enabled.

> [!warning]+ Read-only checks only
>
> The scripts here read saved configuration files. They do not push changes to devices. Applying configuration automatically is a higher-risk activity that needs change control and rollback, as discussed in [[Network-Security-Automation]].

## 2. What to Check

A baseline security configuration for a lab router might require:

- `service password-encryption` present.
- `no service password-encryption` absent.
- Logging to a collector configured.
- NTP server configured ([[NTP]]).
- SSH enabled and Telnet disabled ([[SSH]]).
- No unexpected local users.
- Management ACL applied to VTY lines ([[Firewall-Rules]]).

Each requirement becomes a rule with a check function. Rules should be data, not buried in code, so they can be updated without changing the parser.

## 3. Complete Documented Script: Cisco IOS Config Auditor

```python
#!/usr/bin/env python3
"""Illustrative: audit a saved Cisco IOS-style config against simple rules.

Read-only. Dependencies: Python 3.11+ standard library.
Input: plain text output of 'show running-config'.
"""
import argparse
from pathlib import Path

def load_config(path):
    """Return non-comment config lines with leading whitespace stripped."""
    lines = []
    for raw in Path(path).read_text(encoding="utf-8", errors="replace").splitlines():
        line = raw.strip()
        if not line or line.startswith("!"):
            continue
        lines.append(line)
    return lines

RULES = [
    ("password encryption enabled", lambda lines: "service password-encryption" in lines),
    ("logging configured", lambda lines: any(l.startswith("logging ") for l in lines)),
    ("NTP configured", lambda lines: any(l.startswith("ntp server ") for l in lines)),
    ("SSH transport on VTY", lambda lines: any("transport input ssh" in l for l in lines)),
    ("Telnet not permitted", lambda lines: not any("transport input telnet" in l or
                                                   "transport input all" in l for l in lines)),
    ("no unexpected local users", lambda lines: sorted(
        l.split()[2] for l in lines if l.startswith("username ")) == ["labuser"]),
]

def audit(lines):
    """Return a list of (rule_name, passed) tuples."""
    return [(name, check(lines)) for name, check in RULES]

def main():
    parser = argparse.ArgumentParser(description="Audit a saved network config")
    parser.add_argument("--config", required=True, help="saved running-config")
    args = parser.parse_args()
    lines = load_config(args.config)
    print(f"Auditing {len(lines)} config lines from {args.config}")
    results = audit(lines)
    for name, passed in results:
        print(f"[{'PASS' if passed else 'FAIL'}] {name}")
    failed = sum(1 for _, passed in results if not passed)
    print(f"{len(results) - failed}/{len(results)} checks passed")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `load_config` strips whitespace and skips `!` comment lines, which Cisco uses as separators.
- `RULES` is a list of `(name, function)` pairs; each function receives the full line list and returns True or False. Keeping rules as data makes the script easy to extend.
- `any(l.startswith("logging ") ...)` checks for at least one logging line without assuming a specific collector address.
- The Telnet rule uses negation (`not any(...)`) because the desired state is the absence of a dangerous setting.
- The username rule extracts the third token of each `username` line and compares the sorted list with the expected `labuser`, which catches unexpected accounts.
- `audit` runs every rule and returns results; it does not stop at the first failure, so the report is complete.
- The final count gives a simple pass score, useful for tracking over time.

Execution with a sample config in the lab:

```bash
# Purpose: save a lab config (does not change the device).
# On a lab router in enable mode: show running-config
# Copy the output to /tmp/lab-router.cfg on the analysis VM.

python config-audit.py --config /tmp/lab-router.cfg
```

Expected output (illustrative):

```text
Auditing 38 config lines from /tmp/lab-router.cfg
[PASS] password encryption enabled
[PASS] logging configured
[FAIL] NTP configured
[PASS] SSH transport on VTY
[PASS] Telnet not permitted
[PASS] no unexpected local users
5/6 checks passed
```

Errors: an empty file produces zero lines and likely failures; a config from a different vendor produces misleading results because syntax differs. Verification: compare findings with a manual read of the config. Security implications: configs contain addresses, usernames, and sometimes hashed passwords; store them securely and never commit them to a public repository. Cleanup: delete saved configs from the lab VM when done.

## 4. Extending to Linux sysctl and nftables

The same pattern works for other configuration sources. For Linux network settings:

```bash
# Purpose: capture kernel network settings read-only.
sysctl -a > /tmp/lab-sysctl.txt 2>/dev/null
# Example lines of interest:
# net.ipv4.ip_forward = 0
# net.ipv4.conf.all.rp_filter = 2
# net.ipv4.tcp_syncookies = 1
```

Python can parse `key = value` lines into a dictionary and check expected values. For nftables, parse `nft list ruleset` output; for Windows, use `Get-NetFirewallProfile | Format-List` from PowerShell and parse the text. The rule-data pattern remains the same regardless of platform.

## 5. Detection and Mitigation

- A FAIL result is a detection of drift; investigate the change record before correcting it.
- Unexpected local users are a high-priority finding and may indicate compromise.
- Missing logging or NTP impairs every other control; fix these first.
- Mitigation is a controlled change process with peer review and rollback, not silent scripted fixes.

> [!tip]+ Hash the baseline
>
> Store a SHA-256 hash of the approved configuration so you can prove whether the baseline itself changed. Compare the live config against both the policy rules and the stored baseline.

## 6. Limitations

- Text parsing is version-dependent; Cisco IOS and IOS-XE output can differ.
- Encrypted passwords cannot be evaluated for strength from the config alone.
- The script cannot validate running state, only saved text.
- Rules are intentionally simple; complex policy needs a dedicated compliance tool.
- False positives occur when a setting is implemented in a different but equivalent way.

## References

- [Cisco IOS Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/command_reference.html) — Cisco, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
- [Python Documentation: pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Linux sysctl Documentation](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/index.html) — Linux kernel project, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, current. Accessed 2026-11-23.
