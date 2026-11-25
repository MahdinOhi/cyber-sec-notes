---
title: Mandatory Access Control
aliases:
  - MAC
  - Mandatory Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Mandatory Access Control

> [!info]+ Key idea
>
> Mandatory access control applies a central policy that even resource owners cannot override. Subjects and objects carry security labels, and the kernel compares those labels on every access, which blocks the data flows that discretionary control cannot stop.

## Introduction and purpose

Discretionary access control trusts owners to make good decisions. Mandatory access control (MAC) does not. In MAC, a policy set by a security administrator governs every access, and the owner of a file cannot change it. Every subject and object carries a label, and the kernel decides whether a flow between labels is permitted.

MAC was developed for environments where information must not leak, such as military and government systems. It addresses a specific weakness of discretionary control: a program running as a user can read data the user may read and send it somewhere the user may write. A label based policy can stop that flow even though both individual operations would be allowed by DAC. Linux implements MAC through security modules such as SELinux and AppArmor; Windows implements a simpler form through mandatory integrity control.

> [!note]+ Owner cannot override
>
> The defining feature of MAC is that the owner cannot grant access beyond the policy. A user who owns a secret file still cannot give it to a process with a lower clearance. This is why MAC is called mandatory. See [[DAC]] for the contrasting model.

## Depth level 1: fundamentals

### Labels and clearances

A MAC system assigns a label to each subject and each object. A label may contain a level, such as confidential or secret, and a set of categories, such as a project name. A rule permits a flow when the subject's label dominates the object's label according to a defined relation. Two classic rules come from the Bell-LaPadula model: no read up, meaning a subject cannot read an object at a higher level, and no write down, meaning a subject cannot write to an object at a lower level. Those rules protect confidentiality; other models protect integrity.

### Dominance and lattice

Levels form an ordering called a lattice. A label with more categories and a higher level dominates another. The kernel uses the dominance relation to decide a flow. This is simpler than it sounds: the system asks whether one label contains everything another label contains. See the table in the comparison section.

### MAC in everyday systems

Most desktop users never see labels, but MAC is active. SELinux labels processes and files on many Linux distributions. AppArmor confines specific applications with path based profiles. Windows assigns integrity levels to processes and objects, which stops a low integrity browser from writing to a high integrity folder. See [[SELinux-Architecture]] and [[Windows-Integrity-Levels]].

## Depth level 2: technical internals

### Linux security modules

Linux routes security decisions through the Linux Security Modules framework. A module registers hooks at points such as file open, process creation, and socket operations. When a process performs an action, the kernel calls the module with the subject's security label and the object's label. The module returns allow or deny. The decision can also be audited. See [[SELinux-Architecture]] and [[AppArmor-Architecture]].

SELinux stores labels as extended attributes on files and as a context on processes. The policy is a large set of rules compiled into a binary form and loaded at boot. AppArmor instead uses profiles that name file paths and permitted operations, which is easier to adopt but tied to path names. Both enforce mandatory restrictions because a process cannot change its own label without an explicit policy rule.

### Windows mandatory integrity control

Windows adds an integrity level to the access token and to securable objects. Common levels are low, medium, high, and system. When a process requests write access to an object, the kernel compares integrity levels before evaluating the DACL. A lower integrity subject cannot write to a higher integrity object even when the DACL grants rights. Read access is generally allowed upward, which prevents secrecy leaks in the opposite direction. See [[Windows-Mandatory-Integrity-Control]].

### The decision flow

```mermaid
flowchart TD
    A["Subject requests operation on object"] --> B["Read subject label"]
    B --> C["Read object label"]
    C --> D{"Mandatory rule permits flow"}
    D -->|No| E["Deny regardless of owner rules"]
    D -->|Yes| F["Evaluate discretionary rules"]
    F --> G{"Discretionary rules allow"}
    G -->|No| E
    G -->|Yes| H["Allow operation"]
    E --> I["Emit audit event"]
    H --> I
```

Mandatory evaluation comes first because it cannot be overridden. A discretionary grant that conflicts with a mandatory denial has no effect. This ordering is the practical expression of the phrase mandatory access control.

## Depth level 3: security analysis

### Stopping the Trojan horse

Consider a user who may read a confidential file and write to a public folder. Under DAC, a malicious program can do both and leak the data. Under MAC, the confidential file carries a label that the process cannot write down from. The write to the public folder is denied because the flow lowers the level. The user's own permissions are irrelevant. This is the core security gain of MAC.

### Policy complexity and denial of service

The cost is complexity. A policy must describe allowed flows for every subject and object type. If it is too strict, legitimate work is blocked. Administrators sometimes respond by granting broad exceptions, which recreates the weaknesses of DAC. Careful policy design, testing in permissive mode, and staged deployment are the standard approach. See [[SELinux-Policy]].

### Label management

Labels must be correct. A file created without a label may receive a default that is too broad or too narrow. A process that inherits the wrong label may be blocked or over-privileged. On Linux, tools such as `restorecon` and `semanage` manage labels. On Windows, integrity levels are assigned by the system based on token properties. Incorrect labels are a common cause of MAC related failures.

### Detection

MAC denials are valuable audit events because they show an attempt to cross a boundary. SELinux logs denials through the audit subsystem and tools such as `ausearch`. Windows logs integrity related failures in the Security log. A spike in denials may indicate a misconfiguration or an attack. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. Inspecting policy state is read-only.

### Linux MAC inspection

```bash
# Show the SELinux mode if the tool is present
getenforce 2>/dev/null || echo "no getenforce"

# Show security contexts for files in a directory
ls -Z /etc/passwd

# Show the context of the current shell process
ps -Z -p $$

# Search recent SELinux denial records
sudo ausearch -m avc -ts recent 2>/dev/null | head -n 20
```

- `getenforce` prints Enforcing, Permissive, or Disabled. The fallback message appears when SELinux tools are absent.
- `ls -Z` adds a security context column. For SELinux the context has four parts separated by colons, such as `system_u:object_r:passwd_file_t:s0`.
- `ps -Z -p $$` shows the context of the current shell. `$$` expands to the shell's process ID.
- `ausearch -m avc` selects SELinux access vector cache records. `-ts recent` limits the search to recent entries. `head -n 20` keeps output short.

Expected output varies by distribution. On a system without SELinux, `ls -Z` may show a question mark. Reading these values needs no special rights; searching audit records requires root.

### Windows MAC inspection

```powershell
# Show the mandatory integrity level of the current process
whoami /groups | Select-String -Pattern 'Mandatory Level'

# Show the integrity level stored on a file's security descriptor
Get-Acl -Path C:\Lab\demo.txt | Select-Object -ExpandProperty Sddl
```

- `whoami /groups` prints group entries including the mandatory level. `Select-String` filters the relevant line.
- `Get-Acl` reads the descriptor. `Select-Object -ExpandProperty Sddl` prints the security descriptor definition language string, which encodes the owner, DACL, SACL, and integrity label.

Expected output includes a SID such as `S-1-16-8192` for medium integrity. Reading your own token needs no elevation. See [[Security-Descriptors]].

## Depth level 5: advanced topics

### Bell-LaPadula and Biba

The Bell-LaPadula model protects confidentiality with no read up and no write down. The Biba model protects integrity with the opposite rules: no read down and no write up. Real systems often need both, which leads to more complex models such as Brewer-Nash, also called the Chinese Wall, which prevents a consultant from accessing competing clients' data. These models are the intellectual roots of label based controls.

### Type enforcement

SELinux uses type enforcement rather than simple levels. Every process has a type and every object has a type. Rules state which types may perform which operations on which other types. This is more expressive than a single level and can describe applications precisely. The tradeoff is a large policy that requires expertise. See [[SELinux-Policy]].

### MAC in virtualisation and containers

Hypervisors apply mandatory separation between virtual machines because the guest cannot be trusted. Containers rely on the host kernel's mandatory features to prevent escape. SELinux and AppArmor are commonly used to confine container runtimes. This is a modern and important use of MAC: the boundary between workloads is enforced by the host, not by the workload itself.

### Limitations

MAC cannot protect against a flaw in the enforcement mechanism itself. It also cannot stop a subject from leaking information through covert channels such as timing. It demands accurate labels and a maintained policy. For these reasons MAC is layered with DAC, least privilege, and auditing rather than used alone.

## Comparison of access-control models

| Model | Override by owner | Main protection | Typical implementation |
|---|---|---|---|
| DAC | Yes | Owner intent | Linux modes, Windows DACL |
| MAC | No | Controlled information flow | SELinux, AppArmor, integrity levels |
| RBAC | Through role assignment | Manageable roles | Directory roles |
| ABAC | Through rule change | Context aware decisions | Cloud and enterprise policy |

## Worked example: confining a network service

Consider a web service on a Linux server. Under DAC alone, the service runs as a dedicated user and can read any file that user can read. If an attacker exploits a flaw in the service, they gain those same rights. A mandatory policy reduces the damage.

1. Give the service process a distinct type, such as `httpd_t`, through the policy. The type is assigned when the process starts, based on the executable's label.
2. Label the web content with a type such as `httpd_sys_content_t` that the service type may read.
3. Label private keys with a type that the service may read but that other processes may not.
4. Add a rule denying the service type write access to content types. Even if the file mode allows writing, the mandatory rule blocks it.
5. Set the policy to enforcing only after testing in permissive mode and reviewing the denials.

The outcome is that a compromise of the web service cannot easily modify site content or read unrelated user files, because the policy denies those flows. The owner of a content file cannot undo this by changing mode bits. See [[SELinux-Policy]] for the rule syntax and structure.

> [!important]+ Testing before enforcement
>
> Deploying a mandatory policy in enforcing mode without testing can stop critical services. Permissive mode records what would be denied without blocking it. Review the records, fix the policy or labels, and then switch to enforcing. This staged approach is standard practice.

## Historical models in detail

The Bell-LaPadula model was designed for confidentiality. Its simple security rule says no subject may read an object at a higher level. Its star property says no subject may write to an object at a lower level. Together they prevent information from moving downward. The model uses a lattice of levels and categories, and a subject's clearance dominates an object's classification only when it includes every category.

Biba addresses integrity instead. It states that a subject may not read an object of lower integrity and may not write to an object of higher integrity. This prevents dirty data from flowing upward into trusted stores. Biba and Bell-LaPadula make opposite choices because they protect different properties.

The Chinese Wall model, also called Brewer-Nash, handles conflicts of interest. If a consultant reads data belonging to one client, the model prevents access to a competing client's data. It shows that mandatory rules can express business constraints beyond military levels. These models are the theoretical foundation for the simple label checks implemented in real kernels.

## Operational lifecycle of a mandatory policy

Deploying mandatory control is a project, not a setting. The sequence below is used in most mature environments.

1. Discover. Choose a representative set of hosts and applications. Run the mandatory layer in permissive mode and collect every would-be denial. Include normal workloads, backup jobs, and maintenance tasks, because these often use paths that daily use does not.
2. Classify. For each denial, decide whether it represents legitimate behaviour or an attempted violation. Legitimate behaviour needs a rule or a corrected label. A violation needs no change and may be an incident.
3. Build. Write narrow rules and correct labels. Prefer reusing existing types and attributes over adding new ones, because a smaller policy is easier to review.
4. Test. Replay the collected requests against the new policy in permissive mode. Confirm that legitimate workloads produce no denials and that known violations still do.
5. Enforce. Switch to enforcing mode on a small group first. Keep a documented rollback path. Monitor denials closely for the first days.
6. Maintain. Review new denials after each application update, and revisit exceptions during periodic review.

Shortcutting this sequence is the main cause of failed deployments. An administrator who enables enforcing mode on a production host without discovery will break services and then weaken the policy to restore them. The result is worse than having no mandatory layer.

## Common mistakes and misconceptions

- Believing MAC replaces the need for file permissions. It adds a layer on top of them.
- Assuming a denial always means an attack. Mislabelled objects are a common cause.
- Thinking the owner can fix a MAC denial by changing mode bits. They cannot.
- Forgetting that permissive mode logs denials without enforcing them, which is useful for testing but unsafe in production.

## Summary

Mandatory access control enforces a central policy through labels that owners cannot override. Linux uses security modules such as SELinux and AppArmor; Windows uses integrity levels. MAC stops flows that discretionary rules allow, especially Trojan horse leaks. It costs administrative effort and needs correct labels, so it is layered with other controls.

## References

- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-25.
- [Linux Security Modules documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[DAC]] and [[SELinux-Architecture]].
