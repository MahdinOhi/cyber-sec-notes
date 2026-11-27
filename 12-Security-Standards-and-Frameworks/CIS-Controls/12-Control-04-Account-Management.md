---
title: CIS Control 4 — Secure Configuration of Enterprise Assets and Software
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-04
  - secure-configuration
  - hardening
  - baselines
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 4: Secure Configuration of Enterprise Assets and Software

> [!info]+ Key idea
>
> CIS Control 4 asks an organization to establish and maintain secure settings for devices and software. A baseline defines the safe state, and continuous management keeps systems in that state.

> [!note]+ Naming note
>
> The file name uses the earlier label "Account Management." In CIS Controls v8.1, Control 4 is Secure Configuration of Enterprise Assets and Software. Account Management is official Control 5 and is covered in [[13-Control-05-Access-Control-Management]].

## Purpose and scope

The official description of Control 4 asks the organization to establish and maintain secure configuration of enterprise assets and software. The assets include end-user devices, mobile devices, network devices, Internet of Things devices, and servers. The software includes operating systems and applications.

Configuration means the settings that determine how a system behaves. Examples include which services run, which ports are open, how authentication works, and what logging is enabled. A default installation is rarely secure. Vendors optimize for ease of setup and compatibility, not for defense.

The Control has two parts. Establish means defining a secure baseline. Maintain means keeping systems aligned with that baseline over time. The second part is harder because systems drift.

## Threat scenarios

1. A server ships with default credentials. An attacker logs in before anyone changes them.
2. A workstation runs an unnecessary service with a known flaw. The service is exposed to the network.
3. A developer disables a security setting for a test and never restores it.
4. A cloud bucket is created with public access because the default template allows it.
5. A firewall rule added for a temporary project stays open for years.

Each scenario begins with a setting, not a missing patch. Control 4 addresses the configuration layer.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Define secure configuration baselines | Approved baseline document |
| Implement | Apply baselines to in-scope assets | Configuration export |
| Automate | Use managed configuration where possible | Deployment logs |
| Protect | Protect configuration stores | Access control on templates |
| Detect | Find drift from the baseline | Drift report |
| Correct | Restore the baseline | Change ticket |
| Review | Update baselines as threats change | Review record |

The official document has numeric safeguard identifiers. This note does not reproduce them. Download the official v8.1 document for exact text.

### What a baseline contains

A secure configuration baseline is a documented set of settings. It usually names the platform, the version, and each required value.

Common baseline categories include the following.

- Account and authentication settings.
- Service and port inventory.
- Firewall and network settings.
- Logging and auditing settings.
- File system permissions.
- Encryption settings.
- Patch and update settings.
- Application-specific security options.

CIS Benchmarks are a major source of baseline guidance. A CIS Benchmark provides consensus settings for a specific product. See [[27-CIS-Benchmarks-Architecture]] and [[28-Level-1-and-Level-2-Recommendations]].

> [!important]+ No standard text here
>
> This note explains configuration concepts in original words. It does not copy CIS Benchmark recommendations. Use the official Benchmark documents for exact settings.

## Architecture and workflow

```mermaid
flowchart TD
  A["Define baseline"] --> B["Apply to systems"]
  B --> C["Collect current state"]
  C --> D["Compare with baseline"]
  D --> E{"Drift found?"}
  E -->|"yes"| F["Open correction ticket"]
  E -->|"no"| G["Record compliant state"]
  F --> B
  G --> H["Review baseline"]
  H --> A
```

The diagram shows a control loop. The baseline is applied, measured, and corrected. The review step prevents a stale baseline from becoming the standard.

## Implementation steps

1. Choose a baseline source. Use vendor guidance, CIS Benchmarks, or internal standards.
2. Define scope by platform and version.
3. Build a machine-readable baseline.
4. Test the baseline in a lab.
5. Deploy with a configuration management tool.
6. Collect the current state from endpoints.
7. Compare and report drift.
8. Correct exceptions through a ticket process.
9. Record approved exceptions with an expiry date.
10. Review the baseline quarterly.

Step 4 matters. A baseline applied without testing can break applications. A lab pilot reveals conflicts before production rollout.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Benchmark assessment | CIS-CAT Lite or Pro | Measure conformance |
| Configuration management | Ansible, Puppet, Chef | Apply settings |
| Policy enforcement | Group Policy, Intune, MDM | Manage Windows and mobile settings |
| Drift detection | File integrity and config monitoring | Find changes |
| Secrets management | Vault or provider secret store | Protect credentials in templates |
| Infrastructure as code | Terraform, cloud formation | Define cloud configuration |

## Linux implementation

The following Bash script checks a small set of synthetic hardening settings on a Linux lab host. It reports pass or fail for each.

```bash
#!/usr/bin/env bash
# Check selected hardening settings on a Linux lab host.
set -uo pipefail

fail=0

check() {
  local label="$1"
  local ok="$2"
  if [ "$ok" -eq 0 ]; then
    printf 'PASS %s\n' "$label"
  else
    printf 'FAIL %s\n' "$label"
    fail=$((fail + 1))
  fi
}

# Check that password aging is bounded for a synthetic lab user.
MAX_DAYS="$(chage -l labuser 2>/dev/null | awk -F: '/Maximum number of days/ {gsub(/ /,"",$2); print $2}')"
if [ -n "${MAX_DAYS:-}" ] && [ "$MAX_DAYS" -le 90 ]; then check "password_max_days<=90" 0; else check "password_max_days<=90" 1; fi

# Check that SSH root login is disabled in the synthetic config.
if grep -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config 2>/dev/null; then
  check "ssh_root_login_disabled" 0
else
  check "ssh_root_login_disabled" 1
fi

printf 'failures=%s\n' "$fail"
exit "$fail"
```

Purpose. The script demonstrates a baseline check with two rules. Prerequisites. A Linux lab host with `chage`, `awk`, and `grep`. Dependencies. Standard utilities. Installation. Save and mark executable. Explanation. `check` records pass or fail. The first rule reads password aging for a synthetic user named `labuser`. The second rule checks the SSH daemon config. Execution. Create `labuser` in the lab, set aging, then run `./check_baseline.sh`. Expected output. Two `PASS` or `FAIL` lines and a `failures=` count. Error handling. `set -uo pipefail` avoids an unset-variable crash. Missing commands produce a fail result. Security considerations. Run only on a lab host. Do not weaken real settings to make the script pass. Limitations. The script checks two settings only. It does not parse include files in SSH configuration. Validation. Change `PermitRootLogin` to `yes` in the lab config and confirm the check fails. Code status: NOT_TESTED.

## Windows implementation

PowerShell can check a common Windows hardening setting.

```powershell
# Check selected hardening settings on a Windows lab host.
$results = @()

$autoUpdate = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
$noAutoUpdate = if ($autoUpdate -and $autoUpdate.NoAutoUpdate -eq 1) { 'FAIL' } else { 'PASS' }
$results += [pscustomobject]@{ rule = 'automatic_update_enabled'; result = $noAutoUpdate }

$guest = Get-LocalUser -Name 'Guest' -ErrorAction SilentlyContinue
$guestState = if ($guest -and $guest.Enabled) { 'FAIL' } else { 'PASS' }
$results += [pscustomobject]@{ rule = 'guest_account_disabled'; result = $guestState }

$results | Format-Table -AutoSize
```

The script checks update policy and the Guest account. Run it with rights to read local users. It reads state only and changes nothing.

## Cloud implementation

Cloud configuration baselines use infrastructure as code. A synthetic Terraform fragment follows.

```hcl
# Synthetic cloud storage baseline for a lab.
resource "example_bucket" "lab" {
  name               = "synthetic-lab-bucket"
  public_access_block = true
  encryption_at_rest  = true
  versioning          = true
}
```

The provider and arguments are synthetic. Use real provider documentation before writing production code. Never place access keys in the file. Pass credentials through environment variables or a secrets manager.

## Verification and monitoring

Verification compares collected state with the baseline. A compliant result requires every rule to match. A partial result should name the exact rules that differ.

Monitoring should detect change events. A configuration management tool can run on a schedule. A file integrity tool can alert on template changes. Cloud providers offer configuration rules that evaluate resources continuously.

> [!warning]+ Exceptions need expiry
>
> An approved exception without an expiry date becomes permanent. Record the reason, the approver, and a review date for every exception.

## Common mistakes

- Building a baseline that no one can maintain.
- Applying a server baseline to a laptop.
- Skipping the lab test.
- Correcting drift manually without finding its cause.
- Letting exceptions outlive their reason.
- Treating a Benchmark as a law rather than guidance.

## Limitations

A baseline cannot cover every application. Custom software may need its own settings. Strict settings can break legacy systems. A team should document the trade-off rather than silently disabling a rule.

## Related controls

Control 1 and Control 2 define scope. Control 5 and Control 6 manage the accounts that configuration protects. Control 7 patches software. Control 8 logs changes. Control 16 covers application configuration in the development lifecycle.

Read [[09-Control-01-Asset-Inventory]], [[10-Control-02-Software-Inventory]], [[13-Control-05-Access-Control-Management]], and [[15-Control-07-Continuous-Monitoring]] in this domain. For practice see `CIS-Controls/Labs/Linux-CIS-Audit-Lab.md` and `CIS-Controls/Labs/Configuration-Drift-Lab.md`.

## Advanced configuration management

### Choosing a baseline source

Most teams start with a vendor guide and a CIS Benchmark. The vendor guide describes supported settings. The Benchmark describes consensus security settings. An internal standard resolves conflicts and adds application-specific rules.

A useful internal standard names three things for each setting: the required value, the reason, and the exception path. A setting without a reason cannot be evaluated when it causes a problem. A setting without an exception path drives workarounds.

### Testing strategy

A baseline test should cover four areas.

1. Boot and login still work.
2. Business applications start and connect.
3. Management agents still report.
4. Logs still arrive centrally.

Tests that skip the third area often produce hosts that disappear from management. Tests that skip the fourth produce blind spots.

A staged rollout reduces risk. Pilot with a small group. Expand to one department. Then expand broadly. Keep a rollback path at each stage.

### Configuration as code

A baseline stored as code can be reviewed, versioned, and tested. A baseline stored in a document cannot. A simple synthetic example follows.

```json
{
  "profile": "synthetic-server",
  "settings": {
    "ssh_root_login": "no",
    "password_auth": "no",
    "audit_service": "running",
    "unused_services": "disabled"
  },
  "exceptions": [],
  "owner": "lab-team",
  "version": "1.0"
}
```

Values are illustrative. Use official Benchmark documents for real settings. Version the file so a change can be traced.

### Handling inherited and conflicting policy

In managed Windows environments, a setting may come from several group policies. The effective value is the one that wins after inheritance. A report that reads only one policy object will be wrong. Use tools that show the effective state.

Linux systems have include files in the SSH daemon configuration. A setting in an included file can override the main file. The `sshd -T` command shows the effective result. Always verify effective state, not intended state.

### Measuring configuration quality

Useful metrics include the following.

- Percentage of in-scope hosts with current baseline evidence.
- Count of drift findings by setting.
- Median time to correct drift.
- Count and age of exceptions.
- Percentage of baseline settings tested after product upgrades.

A rising exception count may mean the baseline is unrealistic. Review the rule rather than blaming the team.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Ansible documentation](https://docs.ansible.com/) — Red Hat. Accessed 2026-11-27.
- [Microsoft Group Policy documentation](https://learn.microsoft.com/en-us/windows/client-management/group-policy-overview) — Microsoft. Accessed 2026-11-27.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD. Accessed 2026-11-27.
