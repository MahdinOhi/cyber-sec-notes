---
title: SELinux
aliases:
  - Security-Enhanced Linux
  - SELinux policy
tags:
  - linux
  - security
  - mac
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux

> [!info]+ Key idea
> SELinux is a mandatory access control system built into the Linux kernel that attaches a security label to every process and object and applies an administrator-controlled policy after ordinary file permissions have been checked. A root process running in the `httpd_t` domain still cannot read a file labelled `shadow_t`, because the policy denies the operation regardless of UID 0.

## Fundamentals: the problem SELinux solves

Ordinary Linux permissions are discretionary, meaning the owner of a file decides who can access it. That model has two weaknesses. First, root bypasses almost all of it. Second, a compromised service inherits every permission its account has, including permissions the service never needed.

Mandatory access control, shortened to MAC, replaces owner discretion with a system-wide policy that ordinary users cannot change. SELinux is the best-known MAC implementation in the mainline Linux kernel. It originated in research by the US National Security Agency and was merged into the kernel in 2003.

The central idea is simple: every process and every object carries a label, and the policy describes which process labels may perform which operations on which object labels. The kernel consults this policy on every security-relevant operation. Because the decision is mandatory, even root cannot override it while enforcement is active.

SELinux is relevant in cybersecurity for three reasons. It limits the damage from remote code execution in network services. It creates high-quality audit evidence when a policy violation occurs. And it is a common source of confusing failures, because an operation can be denied even when every Unix permission looks correct.

> [!important]+ DAC is checked first
> SELinux does not replace file modes. The kernel checks discretionary access control first, then consults the LSM hook. If DAC denies the operation, there is no SELinux decision to make and usually no SELinux audit record.

## Technical internals: labels, type enforcement, and transitions

### Security contexts

A security context, often called an SELinux label, has four colon-separated fields:

```text
user:role:type:level
```

For example, `system_u:object_r:httpd_sys_content_t:s0`.

- The user field records an SELinux user identity, which is distinct from a Unix username. SELinux users are mapped to Unix users through `semanage login`.
- The role field supports role-based access control. Roles determine which types a process may transition into. Most everyday policies use a small number of roles such as `system_r` and `unconfined_r`.
- The type field is the most important part for typical policy. Type enforcement rules decide access based on the source process type (its domain) and the target object type.
- The level field is used only by multi-level security, abbreviated MLS, policies. On a standard targeted policy it is always `s0`.

On a targeted policy, which is the default on RHEL-family systems, most processes run unconfined and only selected daemons are confined. A minimum policy confines a larger set of processes. An MLS policy adds sensitivity levels and is used in high-assurance environments.

### Type enforcement rules

The core policy language expresses rules such as: allow the source type `httpd_t` the `read` permission on files of type `httpd_sys_content_t`. The kernel's access vector cache, abbreviated AVC, stores recent decisions so repeated operations do not re-evaluate the whole policy. When a decision is denied, an AVC denial message is generated.

The decision path for a file read looks like this:

```mermaid
flowchart TD
    A["Process requests file read"] --> B["Discretionary access control check"]
    B -->|"Denied"| Z["Operation fails with permission denied"]
    B -->|"Allowed"| C["Locate source context and target context"]
    C --> D["Check access vector cache"]
    D -->|"Cached allow"| G["Operation succeeds"]
    D -->|"Cached deny"| E["Log AVC denial"]
    D -->|"No entry"| F["Evaluate policy rules"]
    F -->|"Allowed"| G
    F -->|"Denied"| E
    E --> Z
```

The diagram shows why SELinux denials sometimes appear without an obvious cause. The cache stores both allow and deny decisions. Changing a policy without reloading it or clearing the cache can leave stale behaviour. Reloading the policy with `semodule` and restoring labels with `restorecon` resolves most such cases.

### Domain transitions

A process starts in a domain determined by how it was launched. When a confined process executes another program, the policy may specify a transition to a new domain. For example, the `init_t` domain starting the SSH daemon transitions into `sshd_t`. This is what makes service confinement automatic on a correctly labelled system.

Transitions require three conditions: a rule permitting the transition, a role that includes both domains, and an executable file with the correct entry-point type. Missing any one produces a denial or leaves the process in the parent domain.

### Modes and state

SELinux has three states:

- Enforcing: policy is applied and denials are blocked.
- Permissive: violations are logged but allowed. This is a debugging state, not a secure state.
- Disabled: the module is not active. Changing this requires a reboot and a policy relabel on re-enable.

The runtime state can be changed between enforcing and permissive without rebooting. Enabling from disabled requires editing the kernel command line or configuration and rebooting.

### Extended attributes and labelling

Labels are stored as extended attributes on filesystems that support them, commonly `security.selinux`. Directories get default labels through the `file_contexts` configuration. If a file is created outside those rules, it may inherit a wrong label and cause denials. `restorecon` reapplies the default label.

## Security analysis: what SELinux stops and what it does not

SELinux is effective against several concrete attack paths:

- A web server compromise cannot read `/etc/shadow`, because the `httpd_t` domain has no rule allowing access to `shadow_t`.
- A compromised service cannot write to arbitrary home directories, because the policy restricts writable types.
- A bug in a setuid program cannot escalate into an unconfined domain unless a transition rule exists.
- A process confined to a domain cannot load a kernel module unless explicitly allowed.

SELinux does not protect against vulnerabilities inside an allowed operation. If a web application has a SQL injection flaw and the policy allows access to its database socket, SELinux does not inspect the query. It does not replace patching, input validation, or network segmentation. It also offers little benefit when the policy declares most processes unconfined.

### Common misconfiguration and bypass scenarios

Scenario one: enforcement silently switched to permissive. An administrator debugging a denial runs `setenforce 0` and forgets to restore it. Detection uses `getenforce` and `sestatus`. Remediation is `sudo setenforce 1` followed by a review of the logged denials and a policy fix. Add a monitoring rule that alerts when `getenforce` changes.

Scenario two: wrong file labels after a manual copy or a move across filesystems. A web server returns 403 errors despite correct Unix permissions. Detection uses `ls -Z` on the file and `ausearch -m avc -ts recent`. Remediation is `sudo restorecon -v /path/to/file` or a full `sudo fixfiles onboot` relabel.

Scenario three: a boolean disables a needed restriction. SELinux booleans are runtime switches that alter policy without recompilation. Detection uses `getsebool -a` and `semanage boolean -l`. Remediation uses `sudo setsebool -P httpd_read_user_content off` or the relevant boolean. The `-P` flag makes the change persistent across reboot.

Scenario four: a custom application runs unconfined because no profile exists. Detection uses `ps -eZ` and looking for `unconfined_t` on internet-facing processes. Remediation uses `sepolicy generate` to draft a policy module from observed behaviour, then `semodule -i` to install it.

Scenario five: denial floods hide a real attack. An attacker intentionally triggers many AVC denials to bury evidence. Detection uses `ausearch -m avc -ts recent | wc -l` and rate-based alerting. Remediation is to fix the underlying misconfiguration generating noise and tune audit rules with `dontaudit` only after confirming the events are benign.

> [!warning]+ Authorized practice only
> Perform SELinux experiments in a RHEL or Fedora virtual machine that you own, using a snapshot taken before changes. Do not disable enforcement on production hosts to "fix" an application. Never use real user data when testing label changes.

## Practical: inspection, diagnosis, and policy adjustment

Commands below assume Fedora 40 or RHEL 9 with the targeted policy. On Debian-family systems the equivalent tool is [[AppArmor]], which is described separately.

### Checking status

```bash
sestatus
getenforce
```

`sestatus` prints the SELinux status, policy name, policy version, and the current mode for both the running system and the configuration file. `getenforce` prints only `Enforcing`, `Permissive`, or `Disabled`. Neither requires root.

A common mismatch is `Current mode: permissive` with `Mode from config file: enforcing`, which means someone used `setenforce 0` at runtime. Verify both lines.

### Switching modes temporarily

```bash
sudo setenforce 0
sudo setenforce 1
```

The first command sets permissive mode for debugging; the second restores enforcement. This change does not survive reboot. Never leave a host in permissive mode after diagnosis.

### Inspecting labels

```bash
ls -Z /etc/shadow
ls -Z /var/www/html/index.html
ps -eZ | head -n 20
id -Z
```

`ls -Z` shows the security context of files, `ps -eZ` shows the domain of processes, and `id -Z` shows the current shell's context. Expected output for `/etc/shadow` is typically `system_u:object_r:shadow_t:s0`.

### Finding and interpreting denials

```bash
sudo ausearch -m avc -ts recent
sudo ausearch -m avc -ts recent -i
```

`ausearch` reads the audit log. The `-m avc` filter selects AVC denial records and `-ts recent` limits output to recent events. `-i` decodes numeric fields into names. A denial record contains the source context (`scontext`), target context (`tcontext`), target class (`tclass`), and requested permissions.

For a friendlier explanation on systems with `setroubleshoot-server` installed:

```bash
sudo sealert -a /var/log/audit/audit.log
```

This correlates denials with suggested fixes. Verify every suggestion before applying it.

### Generating a policy module from denials

The classic workflow uses `audit2allow`:

```bash
sudo ausearch -m avc -ts recent | sudo audit2allow -M labpolicy
sudo semodule -i labpolicy.pp
```

`audit2allow` translates denial records into a policy module. `-M` writes both a human-readable `.te` source file and a compiled `.pp` package. Inspect `labpolicy.te` before installing it, because `audit2allow` generously grants what was observed and may authorise more than intended.

> [!tip]+ Restrict audit2allow to a narrow time window
> Clear or timestamp the audit log, reproduce the single operation, then run `audit2allow` immediately. Building a module from a busy host's entire log can grant broad access based on unrelated denials.

### Managing booleans and file contexts

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/lab/www(/.*)?"
sudo restorecon -R -v /srv/lab/www
```

The first command lists web-server booleans. The second enables outbound network connections for the web server persistently. The third adds a file-context rule for a new document root, using a regular expression that matches the directory and everything beneath it. The fourth applies the label. Without `restorecon`, the new rule affects only future files.

### Common errors

If `audit2allow` reports `allow` rules with `unconfined_t` as the source, the process was not confined and a policy module is not the right fix. If `restorecon` does not change a label, check for a conflicting local rule with `semanage fcontext -l | grep /srv/lab/www/index.html`. If `setenforce 1` is immediately undone, check for a configuration management tool reverting the state.

## Advanced: enterprise policy management and detection engineering

Large SELinux deployments use policy modules distributed through configuration management. `semodule -l` lists installed modules and `semodule -d labpolicy` disables one without deleting it. Custom modules should be version-controlled and reviewed like code.

Detection engineering with SELinux uses audit events as high-fidelity signals. Useful searches include:

```bash
sudo ausearch -m avc -ts today -i | grep -i shadow_t
sudo ausearch -m USER_ROLE_CHANGE -ts today
sudo ausearch -m MAC_STATUS -ts today
```

`MAC_STATUS` records changes between enforcing and permissive mode, which is exactly the event an attacker would trigger to weaken the host. Alerting on it is valuable. `USER_ROLE_CHANGE` records role transitions.

> [!note]+ Distribution differences
> RHEL, CentOS Stream, AlmaLinux, Rocky Linux, and Fedora install and enforce SELinux with the targeted policy by default. Fedora uses SELinux as its primary MAC system. Debian and Ubuntu ship SELinux packages but do not enable them by default; they use AppArmor instead. Kali Linux also uses AppArmor and normally has no SELinux policy installed. Running SELinux commands on a default Ubuntu host therefore fails with "command not found" or reports disabled state, which is expected, not an error.

### Trade-offs and limitations

SELinux policy maintenance costs time. Applications that install to non-standard paths need new file-context rules. Software that opens unusual sockets needs additional allow rules or booleans. A strict MLS policy adds significant administrative complexity and is rarely needed outside government and regulated environments.

Performance impact is modest on modern systems thanks to the access vector cache, though policy reloads and full relabels are expensive on large filesystems. The dominant operational cost is understanding denials, which is why tool support such as `sealert` and disciplined audit workflows matter.

## Summary

SELinux applies mandatory policy after ordinary permissions, using labels of the form user, role, type, and level. Type enforcement is the main mechanism in the targeted policy, with domains for processes and types for objects. Check state with `sestatus` and `getenforce`, inspect labels with `ls -Z` and `ps -eZ`, diagnose denials with `ausearch -m avc` and `sealert`, fix labels with `restorecon`, and build narrow policy modules with `audit2allow` only after reviewing the generated source. Keep enforcement on, treat permissive mode as temporary debugging, and remember that RHEL-family systems use SELinux by default while Debian-family systems normally use [[AppArmor]].

## Worked example: diagnose a denied web service on Fedora

A realistic lab scenario: a web application moved to `/srv/lab/www` returns 403 errors while file modes look correct.

Confirm enforcement and collect the denial:

```bash
getenforce
sudo ausearch -m avc -ts recent -i | tail -n 20
ls -Z /srv/lab/www/index.html
```

Expected denial fields include `scontext=system_u:system_r:httpd_t:s0`, `tcontext=unconfined_u:object_r:default_t:s0`, and `tclass=file`. The target type `default_t` shows the file was never labelled for web use.

Apply a persistent file-context rule and relabel:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/lab/www(/.*)?'
sudo restorecon -R -v /srv/lab/www
ls -Z /srv/lab/www/index.html
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/
```

The final command should return 200. If a denial still appears, inspect the boolean state with `getsebool -a | grep httpd` before considering a policy module.

### Verify a policy module is minimal

```bash
sudo ausearch -m avc -ts recent | sudo audit2allow -M labweb
sed -n '1,80p' labweb.te
grep -c '^allow' labweb.te
```

Review the generated source. A small number of allow rules tied to the observed types is acceptable. Rules mentioning `unconfined_t` or broad types such as `file` indicate that the denial was caused by mislabelling or an unconfined process, and a policy module is the wrong fix.

> [!note]+ Distribution differences
> Fedora and RHEL-family systems enforce SELinux with the targeted policy out of the box, so this scenario is realistic there. On Ubuntu, Kali, or Debian the same symptom would be investigated with `aa-status`, `journalctl -k`, and an AppArmor profile, because SELinux is not active by default.

## References

- [SELinux project documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project, current. Accessed 2026-11-25.
- [Red Hat using SELinux guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Fedora SELinux documentation](https://docs.fedoraproject.org/en-US/fedora/latest/system-administrators-guide/servers/SELinux/) — Fedora Project, current. Accessed 2026-11-25.
- [SELinux man page](https://man7.org/linux/man-pages/man8/selinux.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [audit2allow man page](https://man7.org/linux/man-pages/man1/audit2allow.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel Security-Enhanced Linux documentation](https://docs.kernel.org/security/SELinux.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [NIST SP 800-53 AC-3 Access Enforcement](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST, 2020. Accessed 2026-11-25.
- [MITRE ATT&CK T1611 Escape to Host](https://attack.mitre.org/techniques/T1611/) — MITRE, current. Accessed 2026-11-25.
