---
title: CIS Control 7 — Continuous Vulnerability Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-07
  - vulnerability-management
  - patching
  - threat-intelligence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 7: Continuous Vulnerability Management

> [!info]+ Key idea
>
> CIS Control 7 asks an organization to assess and track vulnerabilities continuously, remediate them, and monitor public and private sources for new threat information. The goal is a shorter window of opportunity for attackers.

> [!note]+ Naming note
>
> The file name uses the earlier label "Continuous Monitoring." The official v8.1 name is Continuous Vulnerability Management. This note covers Control 7 under its official name.

## Purpose and scope

The official description of Control 7 asks the organization to develop a plan to continuously assess and track vulnerabilities on all enterprise assets, to remediate and minimize the window of opportunity for attackers, and to monitor public and private industry sources for new threat and vulnerability information.

The Control is about known weaknesses. A vulnerability is a flaw or misconfiguration that an attacker can exploit. The work includes discovering which assets are affected, deciding priority, applying a fix, and confirming the fix worked.

The word continuous matters. A quarterly scan leaves a long gap. New vulnerabilities appear weekly. A mature program runs discovery constantly and triages results on a schedule.

## Threat scenarios

1. A critical flaw in a public web framework is announced. The organization lacks an asset list and takes three weeks to find affected servers.
2. A scanner reports thousands of findings. The team fixes the easiest ones while an exposed remote access flaw remains.
3. A patch breaks an application, so the team stops patching that system entirely.
4. A vulnerability feed is ignored over a holiday. An attacker exploits the flaw during the gap.
5. A cloud image has an old package. New instances inherit the flaw every time they launch.

Control 7 reduces these risks through inventory, prioritized remediation, and feedback.

## The vulnerability lifecycle

1. Discovery. A source reports a new weakness.
2. Detection. Scanners or agents find affected assets.
3. Triage. The team validates and prioritizes.
4. Remediation. The team patches, configures, or compensates.
5. Verification. A rescan confirms the fix.
6. Learning. The root cause informs the baseline.

```mermaid
flowchart TD
  A["External and internal sources"] --> B["Asset-centric scanning"]
  B --> C["Finding register"]
  C --> D["Triage by exposure and impact"]
  D --> E["Remediation work"]
  E --> F["Verification scan"]
  F --> G{"Fixed?"}
  G -->|"no"| D
  G -->|"yes"| H["Root cause review"]
  H --> I["Update baseline"]
```

The loop with a root cause review prevents repeated findings. Without it, the same weakness returns after each rebuild.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Create and maintain a vulnerability management plan | Approved plan |
| Monitor | Watch public and private sources | Feed subscription record |
| Scan | Perform automated discovery on a schedule | Scan report |
| Prioritize | Rank findings by risk | Scoring worksheet |
| Remediate | Apply fixes within defined timeframes | Ticket history |
| Verify | Rescan to confirm remediation | Before and after reports |
| Exception | Document accepted risk | Risk acceptance record |
| Improve | Address recurring causes | Baseline change |

The official document contains numeric identifiers. This note does not reproduce them.

### Prioritization factors

A raw severity score is not enough. Useful prioritization considers the following.

- Is the asset exposed to the internet?
- Is the vulnerability actively exploited?
- Is there a known public exploit?
- Does the asset hold sensitive data?
- Is a fix available?
- How difficult is the fix?
- What compensating controls exist?

A medium-severity flaw on an internet-facing server may deserve faster action than a critical flaw on an isolated lab host.

## Implementation steps

1. Confirm the asset inventory from Control 1 and software inventory from Control 2.
2. Subscribe to vendor and national vulnerability sources.
3. Choose authenticated scanning where possible.
4. Define scan frequency by asset class.
5. Define remediation timeframes by risk tier.
6. Create a triage process that removes false positives.
7. Route fixes through the change process.
8. Verify with a rescan.
9. Record exceptions with an owner and expiry.
10. Report metrics monthly.

Step 1 is a prerequisite. Scanning without an inventory leaves blind spots.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Vulnerability scanner | OpenVAS, commercial scanners | Discover known flaws |
| Package audit | apt, yum, pip-audit | Check software versions |
| Configuration audit | CIS-CAT | Find misconfiguration |
| Patch management | Ansible, WSUS, Intune | Deploy fixes |
| Threat feed | Vendor advisories, national database | Supply new information |
| Ticketing | Issue tracker | Track remediation |

## Linux implementation

The following Bash script checks whether a Debian-style lab host has available package upgrades. It produces a simple input for triage.

```bash
#!/usr/bin/env bash
# List upgradable packages on a Debian-style lab host.
set -euo pipefail

OUTPUT="${1:-/tmp/upgradable.txt}"
apt-get update -qq
apt list --upgradable 2>/dev/null | tail -n +2 > "$OUTPUT"

count="$(wc -l < "$OUTPUT")"
printf 'candidate_upgrades=%s output=%s\n' "$count" "$OUTPUT"
```

Purpose. The script produces a list of packages with newer versions available. Prerequisites. A Debian-based lab host with `apt`. Dependencies. `apt-get` and `apt`. Installation. Save and mark executable. Explanation. `apt-get update -qq` refreshes package metadata quietly. `apt list --upgradable` prints available upgrades. `tail -n +2` removes the header. Execution. Run `./list_upgrades.sh /tmp/upgradable.txt` as a user with the needed rights. Expected output. A line such as `candidate_upgrades=3 output=/tmp/upgradable.txt` plus a file of package lines. Error handling. `set -e` stops on update failure. Security considerations. Run only on authorized lab systems. Package repositories must be trusted. Limitations. An available upgrade is not always a security fix. The script does not map packages to vulnerability identifiers. Validation. Compare one line with `apt-cache policy <package>`. Code status: NOT_TESTED.

## Windows implementation

PowerShell can list installed hotfixes.

```powershell
# List installed hotfixes on a Windows lab host.
Get-HotFix |
  Sort-Object InstalledOn -Descending |
  Select-Object HotFixID, Description, InstalledOn, InstalledBy |
  Format-Table -AutoSize
```

Run with rights to query the system. Compare the list with vendor advisories. For central reporting, collect results from many hosts into a controlled store.

## Cloud implementation

Cloud vulnerability management includes image scanning and configuration rules. A synthetic finding record follows.

```json
{
  "finding_id": "synthetic-finding-001",
  "asset": "synthetic-vm-01",
  "severity": "high",
  "exploited_in_wild": false,
  "internet_exposed": true,
  "remediation_days": 14,
  "owner": "lab-team",
  "status": "open"
}
```

Use provider APIs for real data. Never embed credentials in the record.

## Verification and monitoring

Verification means rescanning after remediation. A ticket closure without a rescan is not proof. Store before and after reports together.

Monitoring should track four metrics.

- Mean time to remediate by severity tier.
- Number of findings past the target date.
- Percentage of assets scanned in the last period.
- Recurrence rate for the same weakness.

A rising recurrence rate suggests a baseline problem rather than a patching problem.

> [!important]+ Scanning can disrupt systems
>
> Some legacy devices react badly to active scans. Use credentialed scans where possible, schedule them, and test in a lab first.

## Common mistakes

- Scanning only internet-facing systems.
- Treating severity as the only priority.
- Closing tickets without verification.
- Allowing exceptions without expiry.
- Ignoring software that cannot be patched.
- Skipping the source monitoring step.

## Limitations

Scanners produce false positives and miss logic flaws. A clean scan does not mean the system is secure. Vulnerability management covers known weaknesses. It does not replace secure design, penetration testing, or behavior monitoring.

## Related controls

Control 1 and Control 2 provide scope. Control 4 provides configuration baselines. Control 8 records remediation activity. Control 10 handles malware. Control 18 tests whether remediation holds against an attacker.

Read [[09-Control-01-Asset-Inventory]], [[10-Control-02-Software-Inventory]], [[12-Control-04-Account-Management]], and [[26-Control-18-Security-Awareness-Training]] in this domain.

## Advanced vulnerability operations

### Building a risk-based queue

A raw list of findings is not a work plan. A useful queue combines severity with context. The synthetic table shows how context changes priority.

| Finding | Severity | Exposure | Exploited in wild | Priority |
|---|---|---|---|---|
| Web framework flaw | High | Internet | Yes | Immediate |
| Local utility flaw | Critical | Internal only | No | Scheduled |
| Library flaw in dev tool | Medium | Isolated lab | No | Low |

The critical finding ranks lower because the asset is isolated. This is a judgment, not a rule. Document the reasoning so a reviewer can follow it.

### Exception handling

Some systems cannot be patched quickly. A valid exception names the asset, the finding, the reason, the compensating control, and the review date. A compensating control might be a network restriction, a configuration change, or increased monitoring.

An exception that says "vendor does not support patching" is incomplete. It needs the alternative safeguard. Without one, the risk is accepted, not treated.

### Verification discipline

A rescan is the standard verification method. A ticket closure is not. The rescan should use the same credentials and scope as the original. A scan with different settings may miss the finding and produce a false pass.

Store before and after reports side by side. The pair is strong evidence.

### Feeding improvements back

Recurring findings point to design problems. If the same missing setting appears after every rebuild, the image needs fixing. If the same library flaw appears in every release, the build pipeline needs a check. Control 16 covers that feedback path.

A useful metric is recurrence rate. A high rate means the team is fixing symptoms rather than causes.

### Scanning safely

Active scanning can disrupt fragile systems. Use credentialed scans where possible. Schedule scans outside peak hours. Test new scan profiles in a lab. Keep a list of systems that require gentle treatment.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-40 Revision 3](https://csrc.nist.gov/pubs/sp/800/40/r3/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Vulnerability Database](https://nvd.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Debian apt documentation](https://www.debian.org/doc/manuals/apt-guide/) — Debian. Accessed 2026-11-27.
- [Microsoft Get-HotFix documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-hotfix) — Microsoft. Accessed 2026-11-27.
