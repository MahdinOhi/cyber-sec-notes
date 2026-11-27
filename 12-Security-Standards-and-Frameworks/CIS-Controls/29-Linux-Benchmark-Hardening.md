---
title: Linux Benchmark Hardening
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - linux
  - hardening
  - cis-benchmarks
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/cis-controls-list
---

# Linux Benchmark Hardening

This note explains how to apply Benchmark-style hardening to Linux systems in an authorized lab. It covers scope, common setting categories, automation, verification, and drift. It does not reproduce official CIS Benchmark text.

> [!info]+ Key idea
>
> Linux hardening means applying a documented baseline to a specific distribution and version, then verifying that the settings persist. Automation makes the baseline repeatable; testing prevents outages.

## Scope and preparation

Before changing settings, identify the exact distribution and release. A Benchmark is written for a specific product version. A setting that works on one release may not apply to another.

Preparation steps follow.

1. Record the distribution and version.
2. Choose the matching official Benchmark.
3. Select the profile that matches the role, such as server or workstation.
4. Build a lab that mirrors production.
5. Take a restore point.
6. Document the business functions to test.

> [!warning]+ Lab first
>
> Apply hardening in a lab before production. A strict setting can break a service. A restore point lets the team recover quickly.

## Common setting categories

Linux Benchmarks usually cover the following areas.

- Initial setup and patching.
- Services and open ports.
- Network settings.
- Authentication and password policy.
- SSH configuration.
- File permissions and ownership.
- Logging and auditing.
- Kernel and module settings.
- User and group management.

The examples in this note are illustrative. Use official Benchmark documents for exact settings and rationale.

### SSH configuration example

SSH is a common hardening target. A synthetic configuration fragment follows.

```text
# Synthetic lab SSH hardening fragment, not official Benchmark text.
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Each line changes behavior. `PermitRootLogin no` blocks direct root login. `PasswordAuthentication no` requires key-based authentication. `MaxAuthTries` limits guessing. Before applying this fragment, confirm that keys work and that a break-glass path exists.

### Password aging example

The `chage` command manages password aging. A lab example follows.

```bash
# Set synthetic password aging for a lab user.
sudo chage -M 90 -m 7 -W 14 labuser
sudo chage -l labuser
```

`-M` sets the maximum age in days. `-m` sets the minimum age. `-W` sets the warning period. Some modern guidance de-emphasizes forced rotation, so align this with current policy rather than applying it blindly.

```mermaid
flowchart TD
  A["Record distribution and version"] --> B["Select matching Benchmark profile"]
  B --> C["Build a lab baseline file"]
  C --> D["Apply in lab"]
  D --> E["Run function tests"]
  E --> F{"Tests pass?"}
  F -->|"no"| G["Adjust or document exception"]
  F -->|"yes"| H["Deploy to production"]
  H --> I["Verify with assessment tool"]
  G --> C
  I --> J["Monitor drift"]
```

The diagram shows the path from selection to monitoring. The test gate prevents untested changes from reaching production.

## Automation with Ansible

A small Ansible playbook applying synthetic settings follows.

```yaml
---
- name: Apply synthetic Linux hardening in a lab
  hosts: labhosts
  become: true
  tasks:
    - name: Ensure SSH root login is disabled
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'
        backup: true
      notify: restart ssh

    - name: Ensure audit package is present
      package:
        name: auditd
        state: present

  handlers:
    - name: restart ssh
      service:
        name: ssh
        state: restarted
```

Purpose. The playbook applies two synthetic settings and restarts SSH when needed. Prerequisites. Ansible control node and a lab host with SSH access. Dependencies. `ansible` package. Installation. Install Ansible on the control node with your package manager or pip. Explanation. `lineinfile` edits a single line and keeps a backup. `package` installs the audit daemon. The handler restarts SSH only when a task reports change. Execution. Define `labhosts` in an inventory and run `ansible-playbook -i inventory lab_hardening.yml`. Expected output. A task summary with `changed` or `ok` for each task. Error handling. Connection failures appear as unreachable hosts. Security considerations. Use SSH keys, not passwords, for the control connection. Limitations. The playbook covers two settings and does not validate the full Benchmark. Validation. Run it twice; the second run should report no changes. Code status: NOT_TESTED.

## Verification

Verification uses a tool that matches the Benchmark. CIS-CAT Lite or Pro Assessor can produce a conformance report for supported Benchmarks. A custom script can check specific settings.

The following Bash script verifies the two synthetic settings applied above.

```bash
#!/usr/bin/env bash
# Verify two synthetic hardening settings on a lab host.
set -uo pipefail

if grep -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config; then
  echo "PASS ssh_root_login_disabled"
else
  echo "FAIL ssh_root_login_disabled"
fi

if command -v auditctl >/dev/null 2>&1; then
  echo "PASS auditd_present"
else
  echo "FAIL auditd_present"
fi
```

Run it on the lab host. It reads state only. Store the output as evidence with a timestamp.

## Common mistakes

- Using a Benchmark for the wrong distribution version.
- Applying Level 2 settings without testing.
- Locking out SSH access by disabling passwords before keys work.
- Ignoring settings that a configuration tool later overwrites.
- Treating one successful scan as permanent compliance.

## Limitations

A Benchmark cannot cover every custom application. Local policy may require settings that differ. Document the deviation and the reason. Hardening also does not replace patching or monitoring.

## Related notes

Read [[27-CIS-Benchmarks-Architecture]], [[28-Level-1-and-Level-2-Recommendations]], [[33-Configuration-Drift-and-Exceptions]], and [[12-Control-04-Account-Management]]. For practice see `CIS-Controls/Labs/Linux-CIS-Audit-Lab.md` and `CIS-Controls/Labs/SSH-and-Password-Policy-Lab.md`.

## Hardening operations in detail

### Building a repeatable baseline

A repeatable baseline has three parts. A version-controlled file defines the desired settings. A script applies them. A separate script verifies them. Keeping apply and verify separate prevents a script from reporting success without checking.

A synthetic directory layout follows.

```text
linux-baseline/
  baseline.json
  apply.yml
  verify.sh
  exceptions.json
  reports/
```

The layout is illustrative. Use a repository with review and history in real work.

### Distribution differences

Linux distributions place configuration in different locations. Some use `/etc/ssh/sshd_config.d` include files. Some use different service names. A rule written for one distribution may not apply to another.

A program should maintain a baseline per distribution and version. Shared rules can live in a common file. Platform-specific rules stay in separate files.

### Testing order

A useful test order follows.

1. Apply to one lab host.
2. Reboot and confirm the host returns.
3. Log in with a key and with a password before disabling passwords.
4. Start business applications.
5. Confirm management agents report.
6. Confirm logs arrive centrally.
7. Run the verification script.

Skipping any step risks a production outage.

### Auditing with effective state

Reading a configuration file may not reflect effective behavior. Use tools that show the parsed state. For SSH, `sshd -T` is better than reading the file. For system services, query the running state.

A report should state which method was used. A reader can then judge its reliability.

### Recovery planning

A hardening change can break access. Keep a console path. Keep a backup of the original configuration. Know how to restore it quickly. A rollback plan is part of the change, not an afterthought.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [Ansible documentation](https://docs.ansible.com/) — Red Hat. Accessed 2026-11-27.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD. Accessed 2026-11-27.
- [Linux audit documentation](https://github.com/linux-audit/audit-documentation) — Linux audit project. Accessed 2026-11-27.
