---
title: System Hardening Automation
aliases:
  - Automating Hardening
  - Ansible and DSC for Hardening
  - Idempotent Hardening
tags:
  - system-security
  - hardening
  - automation
  - ansible
  - powershell
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# System Hardening Automation

> [!info]+ Key idea
>
> Automation turns a hardening decision into a repeatable, reviewable, testable change. A good automation artefact is idempotent, stored in version control, checked in a safe mode before deployment, and tested like any other code. Ansible, Bash, and PowerShell Desired State Configuration are common ways to express the desired state on Linux and Windows.

## Why automate hardening

Doing hardening by hand on one lab VM is a useful learning exercise, but it does not scale and it does not stay correct. An automated approach gives four benefits:

- Consistency: every host in a role receives the same settings.
- Speed: a new host can be brought to the baseline without repeating a checklist.
- Evidence: the tool reports what was changed, which becomes the verification record.
- Drift management: the same definition can be checked repeatedly to detect [[Configuration-Drift]].

Automation also has a risk: a mistaken definition is applied everywhere at once. That is why the workflow in [[Hardening-Methodology]] requires testing and staged rollout before wide deployment.

> [!warning]+ Automation amplifies mistakes
>
> A playbook or script that disables the wrong service or blocks management traffic will do so on every target. Always run in check or what-if mode first, test on a lab host on `192.168.56.0/24`, keep a rollback, and use dummy credentials such as `labuser` / `P@ssw0rd-Lab-Only`.

## Idempotence

Idempotence is the property that running an operation once or many times produces the same final state. A non-idempotent script appends a line every time it runs; an idempotent script ensures the line is present and leaves it alone if it already is.

Why it matters:

- Retries after a network failure are safe.
- Scheduled runs do not accumulate changes.
- The tool can report whether it actually changed something, which is the drift signal.

Examples:

```bash
# NOT idempotent: adds a duplicate line every run.
echo 'PermitRootLogin no' >> /etc/ssh/sshd_config

# Idempotent: use a configuration tool or check before writing.
grep -q '^PermitRootLogin no' /etc/ssh/sshd_config || \
    echo 'PermitRootLogin no' >> /etc/ssh/sshd_config
```

In practice, prefer a proper configuration module over hand-written greps, because it handles comments, duplicates, and ordering. On Windows, DSC resources are designed to be idempotent by comparing current and desired state.

> [!note+] Idempotence versus convergence
>
> An idempotent operation produces the same result on repeated runs. A convergent system reaches the desired state even from different starting states. Good configuration-management tools provide both.

## Ansible concepts

Ansible is an agentless automation tool. It connects over SSH to Linux hosts or WinRM to Windows hosts and runs tasks described in YAML playbooks.

Key concepts:

- An inventory lists target hosts and groups.
- A playbook contains plays, each mapping a group of hosts to a set of tasks.
- A module is a unit of work, such as `ansible.builtin.service` or `ansible.posix.firewalld`.
- Facts are facts discovered about the host, used to make tasks conditional.
- Handlers run only when notified by a change, for example restarting SSH after its configuration changes.
- Check mode runs tasks without making changes, producing a preview.

An illustrative playbook for lab SSH hardening:

```yaml
---
# harden-ssh.yml (illustrative lab example)
- name: Harden SSH on lab Linux hosts
  hosts: lab_linux
  become: true

  tasks:
    - name: Ensure SSH package is installed
      ansible.builtin.package:
        name: openssh-server
        state: present

    - name: Disable root login
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PermitRootLogin\s'
        line: 'PermitRootLogin no'
        validate: '/usr/sbin/sshd -t -f %s'
      notify: Restart SSH

    - name: Disable password authentication
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PasswordAuthentication\s'
        line: 'PasswordAuthentication no'
        validate: '/usr/sbin/sshd -t -f %s'
      notify: Restart SSH

    - name: Ensure SSH service is running and enabled
      ansible.builtin.service:
        name: ssh
        state: started
        enabled: true

  handlers:
    - name: Restart SSH
      ansible.builtin.service:
        name: ssh
        state: restarted
```

Explanation of important parts:

- `become: true` requests elevated privileges on the target.
- `lineinfile` with `regexp` replaces an existing directive rather than appending a duplicate, which gives idempotence.
- `validate` runs `sshd -t` against a temporary copy before replacing the real file, so a syntax error cannot break the configuration. This is the automation equivalent of the manual check in [[SSH-Hardening]].
- `notify` triggers the handler only when a task actually changes something; the handler runs once at the end.

Running it safely:

```bash
# Purpose: check syntax of the playbook itself.
ansible-playbook --syntax-check -i lab-inventory.ini harden-ssh.yml

# Purpose: preview changes without applying them.
ansible-playbook --check --diff -i lab-inventory.ini harden-ssh.yml

# Purpose: apply the changes to the lab group.
ansible-playbook -i lab-inventory.ini harden-ssh.yml
```

Possible errors: "UNREACHABLE" means SSH credentials or inventory are wrong; "Missing required sudo password" means privilege escalation needs `--ask-become-pass`; a failed `validate` stops a file edit, which is the desired behaviour. Verification: re-run with `--check`; a clean result with no `changed` tasks means the host matches the desired state.

> [!warning]+ Automating SSH settings can cut automation access
>
> If Ansible reaches hosts over SSH and the playbook changes SSH authentication or restricts source addresses, a mistake can break the automation channel itself. Keep a console path and verify key-based access from the control node before applying authentication changes.

## Bash for small, single-host tasks

Bash scripts are useful for small labs and one-off checks, but they require care to make them safe and idempotent.

```bash
#!/usr/bin/env bash
# Purpose: report whether two common Linux hardening controls are in place.
# Lab use only; read-only checks do not require root, audit checks do.
set -euo pipefail

root_login=$(sudo sshd -T | awk '/^permitrootlogin/ {print $2}')
if [[ "$root_login" == "no" ]]; then
    echo "PASS: root SSH login disabled"
else
    echo "FAIL: root SSH login is '$root_login'"
fi

if systemctl is-enabled --quiet auditd; then
    echo "PASS: auditd enabled"
else
    echo "FAIL: auditd not enabled"
fi
```

`set -euo pipefail` makes the script exit on errors, treat unset variables as errors, and detect failures in pipelines. Without it, a failed command may go unnoticed and produce a false PASS. Verification: run the script against a known-good and a known-bad lab host and confirm the expected output.

For scripts that make changes, back up the original file first, write the new file to a temporary path, validate it, then move it into place. Record the original mode and owner so rollback restores them. This mirrors the change and rollback discipline in [[Hardening-Methodology]].

## PowerShell Desired State Configuration concepts

PowerShell Desired State Configuration (DSC) is Microsoft's declarative configuration platform. The administrator describes the desired state in a Configuration script; the Local Configuration Manager on each node applies it and can correct drift on a schedule.

```powershell
# Illustrative DSC configuration for a lab Windows node.
Configuration LabHardening {
    Node 'LAB-VM01' {
        Import-DscResource -ModuleName PSDesiredStateConfiguration

        Service PrintSpooler {
            Name      = 'Spooler'
            State     = 'Stopped'
            StartupType = 'Disabled'
        }

        File SSHConfigDirectory {
            DestinationPath = 'C:\ProgramData\ssh'
            Type            = 'Directory'
            Ensure          = 'Present'
        }
    }
}

# Generate the MOF file that nodes consume:
LabHardening -OutputPath 'C:\Lab\DSC'
```

Concepts:

- A Configuration is a PowerShell function that produces a MOF (Managed Object Format) document describing the desired state.
- Resources such as `Service`, `File`, `Registry`, and `User` know how to get and set a particular kind of state.
- The Local Configuration Manager (LCM) applies the MOF in push mode, where an administrator sends it, or pull mode, where the node fetches it from a server.
- `Get-DscConfigurationStatus` reports compliance; it was introduced in [[Configuration-Drift]].

Possible errors: the `PSDesiredStateConfiguration` module version matters, because DSC changed significantly between Windows PowerShell 5.1 and PowerShell 7 with DSC v3. Check the installed version before using examples from older documentation. Verification: `Test-DscConfiguration` returns whether the node is in the desired state.

DSC integrates with Group Policy and complements it: Group Policy is strong for domain-wide policy, while DSC is strong for repeatable, code-reviewed configuration. Both can appear in a Windows baseline; see [[Secure-System-Baselines]].

## Version control and review

Automation artefacts are code and should be treated as such:

- Store playbooks, DSC configurations, scripts, and inventory definitions in Git.
- Require review before merging changes to hardening definitions.
- Tag releases so a host can be compared with the baseline version it was built from.
- Never commit secrets, passwords, or private keys. Use a vault or secret manager; see Module 3's [[Secrets-Management]].
- Keep a change log that links commits to change records.

Version control is what makes automation auditable: a reviewer can see who changed a control, when, and why. It also supports rollback by reverting to a previous commit.

## Testing automation

Test at three levels:

1. Syntax and lint: `ansible-playbook --syntax-check`, `yamllint`, `powershell -Command` parser checks, or `ShellCheck` for Bash.
2. Check mode or Test-DscConfiguration on a lab host, comparing the preview with expectations.
3. A full apply on an isolated VM, followed by validation with [[Security-Baseline-Validation]] and a functional test to confirm the system still works.

> [!tip]+ Test rollback once
>
> After applying an automated change in the lab, deliberately restore the previous state and verify it works. A rollback that exists only in documentation is not a rollback.

## Idempotence and drift together

An idempotent automation definition is also a drift detector. Running it in check mode answers "would this tool change anything?" If the answer is yes, something has drifted. This is the detection mechanism described in [[Configuration-Drift]], and it is why the same definition should be used for deployment and for validation rather than maintaining two separate sources of truth.

## Security analysis and common mistakes

Automation improves consistency but introduces new trust paths: the control node, the repository, and the credentials it uses become high-value targets. If an attacker can modify a playbook, they can change every host at the next run. Protect the repository, require review, and use dedicated automation credentials with limited scope.

Common mistakes:

- Writing scripts that are not idempotent, so repeated runs cause cumulative damage.
- Skipping check mode and applying directly to production.
- Committing secrets to the repository.
- Not validating configuration files before installing them.
- Allowing two tools to manage the same setting.
- Versioning the script but not the baseline it implements.
- Ignoring automation output instead of saving it as evidence.

## Advanced considerations

At scale, automation is integrated with continuous integration pipelines that lint and test configuration changes before allowing them into the main branch. Canary deployment applies a change to a small group first. Compliance dashboards consume drift reports and correlate them with patch and vulnerability data. These practices come from software engineering and are applicable to infrastructure configuration; Module 7 covers the broader secure development ideas.

## Summary

Hardening automation encodes desired state so it can be applied and checked repeatedly. Ansible playbooks, Bash scripts, and PowerShell DSC are the common forms; the essential properties are idempotence, validation before file replacement, version control, check-mode testing, and saving output as evidence. Use the same definition for deployment and drift detection, and always test and roll back in a lab before wide use.

## References

- [Ansible documentation: Getting Started](https://docs.ansible.com/ansible/latest/getting_started/index.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
- [Ansible: Check Mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
- [PowerShell Desired State Configuration overview](https://learn.microsoft.com/en-us/powershell/scripting/dsc/overview) — Microsoft Learn, current. Accessed 2026-11-23.
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-128: Guide for Security-Focused Configuration Management of Information Systems](https://doi.org/10.6028/NIST.SP.800-128) — NIST, 2011. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
