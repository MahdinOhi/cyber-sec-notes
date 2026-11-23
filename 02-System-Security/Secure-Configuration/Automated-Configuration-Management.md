---
title: Automated Configuration Management
aliases:
  - Configuration Automation Tools
  - Ansible Puppet Chef DSC
tags:
  - system-security
  - secure-configuration
  - automation
  - idempotence
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Automated Configuration Management

> [!info]+ Key idea
>
> Automated configuration management tools declare the desired state of a host and enforce it repeatedly. Their value is idempotence: applying the same configuration many times produces the same result, so drift can be corrected automatically. Ansible, Puppet, Chef, and PowerShell DSC express this idea with different architectures.

## Version assumptions

Assume Ansible 2.16 or later on a control host, Puppet 8, Chef 18, and PowerShell 7.4 with the `PSDesiredStateConfiguration` module for Windows Server 2022. Tool versions change CLI flags and module names, so confirm with `ansible --version`, `puppet --version`, `chef-client --version`, and `Get-Module PSDesiredStateConfiguration`.

> [!warning]+ Options differ by version
>
> PowerShell DSC changed significantly between the Windows PowerShell 5.1 resource kit and the cross-platform `PSDscResources` module used with PowerShell 7. Do not mix the two without checking the documentation. Run automation against lab hosts first; a bad playbook can change many machines quickly.

## Why automate configuration

Manual configuration does not scale and does not stay correct. Automation provides four benefits.

- Consistency: every host receives the same settings, reducing configuration differences.
- Speed: a new host can be brought to baseline in minutes.
- Repeatability: the desired state is stored as code and reviewed like code.
- Drift correction: running the tool again restores the intended state without human memory.

Automation also changes security governance. Because the desired state is explicit and version-controlled, an auditor can inspect what the tool will do before it runs. [[Configuration-Compliance]] builds reports on this.

## Idempotence

Idempotence is the property that running an operation multiple times has the same effect as running it once. A non-idempotent command appends a line each time; an idempotent one ensures the line exists exactly once.

INSECURE example, a non-idempotent shell command:

```bash
# Insecure: appends a duplicate line every run
echo "PermitRootLogin no" >> /etc/ssh/sshd_config
```

SECURE replacement, an idempotent Ansible task:

```yaml
# Secure: ensures the directive has the required value, no duplicates
- name: Disable direct root login in SSH
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin\s'
    line: 'PermitRootLogin no'
    validate: '/usr/sbin/sshd -t -f %s'
  notify: Reload ssh
```

What changed and why:

- `lineinfile` replaces a matching line rather than appending, so repeated runs do not create duplicates.
- `regexp` targets the existing directive even if it is commented or has a different value.
- `validate` runs `sshd -t` on a temporary file before the change is installed, so invalid syntax is never applied.
- `notify` triggers a handler that reloads SSH only when the file actually changed.

Expected result: the first run reports `changed`, subsequent runs report `ok`, and SSH syntax stays valid. Common error: an incorrect `validate` path on a different distribution, which makes every run fail.

The diagram shows how idempotence supports drift correction.

```mermaid
flowchart TD
    D["Desired state stored in code"] --> A["Automation tool connects to host"]
    A --> C["Compare actual state with desired state"]
    C --> S{"Already compliant?"}
    S -->|Yes| O["Report ok, no change"]
    S -->|No| F["Apply minimal change"]
    F --> V["Validate and verify"]
    V --> N["Report changed and record evidence"]
    O --> M["Next scheduled run"]
    N --> M
    M --> C
```

The important detail is the comparison step. Idempotent tools compute a diff and act only when needed, which is why repeated runs are safe. This is the same loop shown in [[Configuration-Management]] and [[Security-Configuration-Baselines]], now implemented in software.

## Ansible

Ansible is agentless: it connects over SSH or WinRM and runs tasks on the target. Desired state is described in YAML playbooks.

```yaml
# lab-hardening.yml - Ansible playbook for a lab host
- name: Apply baseline to lab hosts
  hosts: labservers
  become: true
  tasks:
    - name: Ensure SSH root login is disabled
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin\s'
        line: 'PermitRootLogin no'
        validate: '/usr/sbin/sshd -t -f %s'
      notify: Reload ssh

    - name: Ensure password authentication is disabled
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PasswordAuthentication\s'
        line: 'PasswordAuthentication no'
        validate: '/usr/sbin/sshd -t -f %s'
      notify: Reload ssh

    - name: Ensure ufw default inbound is deny
      ansible.builtin.command: ufw default deny incoming
      changed_when: true
      when: ansible_facts['os_family'] == 'Debian'

  handlers:
    - name: Reload ssh
      ansible.builtin.systemd:
        name: ssh
        state: reloaded
```

Key elements: `become: true` requests elevated rights; `lineinfile` is idempotent; `validate` checks syntax; `notify` and `handlers` reload only when needed; `when` limits a task to a platform.

Apply and verify:

```bash
ansible-playbook --syntax-check lab-hardening.yml
ansible-playbook --check lab-hardening.yml        # dry run
ansible-playbook lab-hardening.yml
ansible labservers -m command -a 'sshd -T' | grep permitrootlogin
```

Expected result: the syntax check passes, the dry run lists changes without applying them, and the final command shows the effective value. Common error: `become` failing because the remote user lacks sudo rights. [[SSH-Configuration]] explains the settings this playbook enforces.

## Puppet

Puppet uses a declarative domain-specific language and normally runs an agent on each host that pulls a catalogue from a server.

```puppet
# puppet manifest snippet
class labapp::ssh_hardening {
  file_line { 'disable_root_login':
    path  => '/etc/ssh/sshd_config',
    line  => 'PermitRootLogin no',
    match => '^PermitRootLogin\s',
  }
  ~> service { 'ssh':
    ensure => running,
    enable => true,
  }
}
```

The `~>` relationship notifies the service when the file changes. Puppet reports each resource as changed or unchanged and can run in `noop` mode for dry runs. Its model suits larger estates where a central server and continuous agent enforcement are acceptable.

## Chef

Chef uses recipes written in Ruby and a client that pulls cookbooks from a Chef Infra Server. A resource declares desired state.

```ruby
# Chef recipe snippet
file '/etc/ssh/sshd_config' do
  action :edit
  block do |content|
    content.gsub!(/^PermitRootLogin\s.*$/, 'PermitRootLogin no')
  end
  notifies :reload, 'service[ssh]', :delayed
end

service 'ssh' do
  action [:enable, :start]
end
```

Chef is powerful and flexible but has a steeper learning curve. It suits organisations with Ruby expertise and complex configuration logic.

## PowerShell DSC

PowerShell Desired State Configuration declares desired state for Windows nodes. A configuration compiles to a MOF file that the Local Configuration Manager applies.

```powershell
# PowerShell DSC configuration for a lab Windows host
Configuration LabBaseline {
    Node 'LAB-WIN-01' {
        WindowsFeature IIS {
            Ensure = 'Absent'
            Name   = 'Web-Server'
        }

        Registry LmCompatibility {
            Ensure    = 'Present'
            Key       = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
            ValueName = 'LmCompatibilityLevel'
            ValueType = 'Dword'
            ValueData = '5'
        }

        Service DefenderFirewall {
            Name   = 'MpsSvc'
            Ensure = 'Running'
            StartupType = 'Automatic'
        }
    }
}
LabBaseline -OutputPath C:\lab\DSC
Start-DscConfiguration -Path C:\lab\DSC -Wait -Verbose
Get-DscConfigurationStatus
```

What changed and why:

- `WindowsFeature ... Absent` removes an unnecessary role, reducing attack surface.
- `Registry` enforces the LAN Manager compatibility level from [[Windows-Security-Configuration]].
- `Service` ensures the firewall service runs.
- `Start-DscConfiguration` applies the MOF files, and `Get-DscConfigurationStatus` reports the result.

Required privileges: administrator on the target. Expected result: the status report shows compliance. Common error: using Windows PowerShell 5.1 resource names with PowerShell 7, which requires the newer `PSDscResources` module.

## Choosing a tool

| Tool | Model | Strength | Consideration |
|---|---|---|---|
| Ansible | Agentless, push | Easy start, no agent on hosts | SSH or WinRM reachability required |
| Puppet | Agent, pull | Continuous enforcement at scale | Requires server and agent management |
| Chef | Agent, pull | Powerful Ruby-based logic | Steeper learning curve |
| PowerShell DSC | Declarative, Windows-centric | Deep Windows integration | Resource module versions differ |

The right choice depends on the estate, team skills, and existing tooling. Using one tool consistently is better than several overlapping ones.

## Risks and safeguards

Automation amplifies mistakes. A wrong playbook can change hundreds of hosts.

- Always use a syntax check and a dry run before applying.
- Start with a small lab group, then expand.
- Keep desired state in version control with review.
- Use idempotent modules rather than raw shell commands where possible.
- Ensure a rollback path, such as a previous version of the configuration or a saved policy export.
- Monitor drift reports so silent failures are noticed.

## Summary

Automated configuration management declares desired state and enforces it repeatedly. Idempotence means repeated runs converge to the same result, which enables drift correction. Ansible is agentless and YAML-based; Puppet and Chef use agents with declarative manifests and recipes; PowerShell DSC is Windows-focused. Use syntax checks, dry runs, version control, and staged rollouts because automation scales mistakes as well as successes.

## References

- [Ansible Documentation](https://docs.ansible.com/ansible/latest/) — Red Hat, current. Accessed 2026-11-23.
- [Puppet Documentation](https://www.puppet.com/docs) — Puppet, Inc., current. Accessed 2026-11-23.
- [Chef Documentation](https://docs.chef.io/) — Progress Software, current. Accessed 2026-11-23.
- [Microsoft Learn — PowerShell Desired State Configuration](https://learn.microsoft.com/en-us/powershell/dsc/overview) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — Configuration Management family](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
