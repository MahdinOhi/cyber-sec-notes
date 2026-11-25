---
title: Authorization
aliases:
  - Authorization
  - Access Decision
tags:
  - operating-system-security
  - access-control
  - authorization
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Authorization

> [!info]+ Key idea
>
> Authorization is the decision that grants or denies a specific action to an authenticated subject. It is the moment where identity, policy, and requested operation meet, and it must happen in the trusted part of the system on every attempt.

## Introduction and purpose

Authentication establishes who you are. Authorization decides what you may do. These steps are often confused, but they answer different questions and can fail independently. A perfectly authenticated user can still be denied access to a file, and a badly authenticated intruder can be granted too much if the authorization rules are wrong.

Authorization happens constantly. Every time a program opens a file, connects to a socket, stops a process, or changes a setting, the operating system evaluates a rule. The quality of that decision determines whether a boundary holds. This note explains how the decision is made, what inputs it uses, and how to inspect it on Linux and Windows.

> [!note]+ The decision point
>
> Security engineers call the component that makes the decision the authorization engine or policy decision point. The component that carries out the check is the policy enforcement point. Keeping them distinct lets a system centralise policy while enforcing it in many places. See [[Reference-Monitor]].

## Depth level 1: fundamentals

### The authorization question

Every decision can be reduced to a question: is subject S allowed to perform operation O on object X under the current conditions? The answer depends on four inputs.

- The subject attributes: identity, group memberships, role, clearance, or attributes.
- The operation: read, write, execute, delete, or a system-specific action.
- The object attributes: owner, type, sensitivity label, or access control list.
- The context: time of day, network location, device state, or the current integrity level.

### Explicit and implicit grants

A grant can be explicit, where a rule names the subject directly, or implicit, where the subject inherits a right through a group, role, or parent object. Implicit grants are efficient but harder to audit. A user may have a right through three different groups, and removing one group may not remove the right. Trace the full path before concluding that access has been revoked.

### Negative and positive authorization

Positive authorization grants rights and denies everything else. This is default deny and is the safer default. Negative authorization lists what is forbidden and allows the rest. Negative rules are useful for narrow prohibitions, such as blocking a specific action for everyone, but a missing negative rule becomes an opening. See [[Default-Deny]].

## Depth level 2: technical internals

### The Linux decision path

When a process calls `open()` on a file, the kernel looks up the path to obtain an inode (the on-disk structure that holds metadata). It then compares the process credentials to the file's owner and group and selects the appropriate mode bits. A mandatory module, if loaded, performs an additional check using security labels. Only if all checks pass does the kernel create a file descriptor. See [[Linux-File-Permissions]] and [[Linux-Capabilities]].

Capabilities add a second kind of authorization. Some operations, such as changing the system clock or binding a low-numbered port, are not tied to any object. Linux checks whether the process credentials contain the needed capability. This is why root can do things that no file mode describes. See [[Linux-Capabilities]].

### The Windows decision path

When a thread requests access to an object, the object manager obtains a security descriptor. An access check routine compares the requested rights with the user SID and group SIDs in the token. It walks the DACL in order, accumulating granted rights until all requested rights are satisfied or a deny entry stops it. A mandatory integrity check happens as well: a lower integrity subject cannot write to a higher integrity object regardless of the DACL. The result is a granted access mask, which is attached to the handle returned to the caller. See [[DACL-and-ACE]] and [[Windows-Integrity-Levels]].

### The decision flow

```mermaid
flowchart TD
    A["Subject requests operation on object"] --> B["Gather subject attributes"]
    B --> C["Gather object policy data"]
    C --> D["Gather context values"]
    D --> E["Apply mandatory constraints"]
    E --> F{"Mandatory result"}
    F -->|Deny| Z["Return denied"]
    F -->|Pass| G["Evaluate discretionary rules"]
    G --> H{"All requested rights granted"}
    H -->|Yes| I["Grant and attach rights to handle"]
    H -->|No| Z
    I --> J["Log decision if configured"]
```

The crucial detail is that the granted rights travel with the handle or file descriptor. Later operations use that handle, so the kernel does not repeat the full decision. This is both a performance optimisation and a defence against changing state between check and use. See [[Complete-Mediation]].

### Authorization at different scopes

Operating systems apply authorization at several scopes. Object-level rules protect files and devices. System-wide rights control actions such as shutting down or loading drivers. Network-level rules control incoming connections. Application-level rules inside a browser or database add another layer. A secure design ensures that bypassing one layer does not bypass all of them.

## Depth level 3: security analysis

### Authorization bypass

An authorization bypass occurs when an action reaches its target without passing the decision point. Causes include a missing check on a rarely used code path, a check performed in a client that an attacker can replace, or a race that changes the object after the check. Attackers probe for these gaps by trying alternate paths and unusual inputs.

### The confused deputy revisited

A privileged program that acts on an untrusted caller's request must check the caller's rights, not merely its own. If it fails to do so, the caller borrows the program's authority. Linux set-user-ID programs and Windows services with impersonation are the classic settings. See [[SUID]] and [[Privilege-Escalation-AC]].

### Over-privileged subjects

A subject holding rights it does not need is dangerous because any bug in that subject becomes a high-impact bug. Least privilege is the control: grant only what is required, for only as long as needed. On Linux this may mean dropping capabilities after startup. On Windows it may mean running a service under a dedicated account with minimal rights. See [[Least-Privilege]].

### Detection and testing

Test authorization with two accounts: one that should be allowed and one that should be denied. Attempt each operation from both and confirm the outcomes. Log both successes and failures. Automated tests that assert denial are valuable because a change that accidentally grants access will fail the suite. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable lab. The commands below are read-only unless noted.

### Inspecting Linux authorization

```bash
# List the effective rights for the current user
id

# Show which commands a user may run through sudo
sudo -l -U alice

# Show the capabilities of a running process by PID
getpcaps 1234
```

- `id` shows the effective user and group identity that the kernel uses in a file check.
- `sudo -l -U alice` lists the sudo rules that apply to user alice. The `-l` flag means list, and `-U` names another user. Running it as root reveals the full rule set; a normal user sees only their own.
- `getpcaps 1234` prints the capabilities of the process with PID 1234. Replace 1234 with a real process ID from `ps`. If the command is missing, install the `libcap2-bin` package in the lab.

Expected output for `sudo -l` is a set of lines describing allowed commands and any run-as users. Common errors include a message that the user is not in the sudoers file, which is a denial and therefore a correct result. See [[Sudo-Architecture]].

### Inspecting Windows authorization

```powershell
# Show the effective access a user has on a file
Get-Acl -Path C:\Lab\test.txt | Select-Object -ExpandProperty Access

# Show the privileges currently enabled in the token
whoami /priv
```

- `Get-Acl` retrieves the security descriptor. `Select-Object -ExpandProperty Access` prints each access control entry with its identity, right, and allow or deny type.
- `whoami /priv` lists token privileges and whether each is enabled or disabled. The output is informative: a disabled privilege cannot be used until explicitly enabled, which limits accidental damage.

Expected output is a table of entries or privileges. Reading a DACL requires read permission on the object; reading your own privileges needs no elevation. If a privilege you expect is absent, it may have been removed by policy. See [[Windows-Privileges]] and [[DACL-and-ACE]].

## Depth level 5: advanced topics

### Policy decision points at scale

Large systems separate the decision from enforcement across a network. A policy engine evaluates attributes from a directory and returns a decision to a local agent. This is common in zero-trust architectures, where each request is checked against current device posture. The design adds flexibility but also depends on availability; systems must decide what to do when the engine cannot be reached. Fail-closed protects security but may interrupt work.

### Attribute and role based decisions

Role based access control assigns rights to roles and users to roles. Attribute based access control evaluates rules over many attributes, such as department, location, and sensitivity. Both can express the same decisions in many cases, but they differ in manageability. Roles are easier to audit; attributes are more flexible. See [[RBAC]] and [[ABAC]].

### Just-in-time authorization

Instead of granting standing rights, a system can grant them temporarily after approval. This is just-in-time access. It reduces the window in which a compromised account holds power. Windows privileged identity management and Linux privilege escalation tools with time limits implement this pattern. Logs must record who requested, who approved, and what was done.

### Authorization in microservice systems

Each service must authorize requests independently because the network is untrusted. Signed tokens carry identity and attributes; services validate signatures and check local policy. A central mistake here is trusting client supplied attributes. Only signed attributes from a trusted issuer should influence a decision. See `07-Web-Security/` and `11-Identity-and-Access-Management/` in this vault.

## Authorization models compared

Different models change how the decision is expressed. Understanding the tradeoffs helps you choose the right model for a system.

| Model | Decision basis | Strengths | Limitations |
|---|---|---|---|
| Discretionary | Owner's rules on the object | Simple, familiar | Owner can grant too widely |
| Mandatory | Fixed security labels | Strong isolation | Rigid and hard to configure |
| Role based | Role assigned to the user | Easy to manage at scale | Roles can accumulate rights |
| Attribute based | Attributes of subject, object, and context | Fine grained and flexible | Complex to reason about |
| Capability based | Possession of an unforgeable token | Least authority by construction | Token loss and revocation issues |

A practical system usually combines several. Windows applies a discretionary DACL and a mandatory integrity check in the same decision. Linux applies mode bits and a mandatory module label. Neither model alone answers every need, so layering is normal. See [[DAC]], [[MAC]], [[RBAC]], and [[ABAC]].

## Authorization across the stack

Authorization is not confined to the file system. It appears at several layers, and a weakness in one can defeat strength in another.

- At the hardware layer, privilege rings and memory protection stop user code from reaching kernel data. See `04-Memory-Protection/` in this vault.
- At the kernel layer, system calls check credentials, labels, and capabilities before acting.
- At the service layer, a daemon decides whether a client request is permitted, often using a socket credential or a token.
- At the application layer, a program may enforce its own rules, such as which user may see a record in a database.
- At the network layer, firewalls and VPNs restrict which endpoints can reach a service.

A secure design assumes that any single layer can fail and places independent checks at more than one layer. This is called defence in depth. It is not redundancy for its own sake; it recognises that different layers fail for different reasons.

## The principle of least authority

Least privilege is often stated as a rule about users, but it applies to programs too. The principle of least authority says that a component should receive only the power it needs to do its job, and no more. Capability systems implement this naturally by handing out only the specific tokens a component needs. Linux capabilities let a network service bind a privileged port without granting full root rights. Windows services can be configured with a minimal set of privileges. See [[Least-Privilege]] and [[Linux-Capabilities]].

## Worked example: two decisions on one file

To make the abstract flow concrete, compare two requests on the same file. The file is owned by alice, belongs to the group developers, and has mode 640. That means the owner may read and write, the group may read, and others have no rights.

Request one: bob, a member of developers, opens the file for reading. The kernel reads bob's effective user ID and group list. Bob is not the owner but is in the group, so the kernel selects the group triple. The read bit is set, so the check passes. A mandatory module, if present, also compares labels. If that passes, a file descriptor is created with read rights.

Request two: bob opens the same file for writing. The group triple has no write bit, so the discretionary check fails. The kernel returns a permission denied error. No descriptor is created. Notice that the same subject and object produced different outcomes because the operation differed. This is why you must always name the operation when describing an access-control problem.

> [!note]+ What changes with elevated rights
>
> If bob runs a set-user-ID program owned by alice, the effective user ID changes to alice during that program's execution. The same open for write would then select the owner triple and succeed, because the owner has write rights. This is the mechanism behind both legitimate privilege elevation and many privilege escalation attacks. See [[SUID]].

## Common mistakes and misconceptions

- Checking authorization only in the user interface. The check must be in the trusted component.
- Assuming that removing a user from one group removes all derived rights.
- Granting a broad role for convenience and planning to tighten it later.
- Forgetting to test the denial case, not just the allowed case.

## Summary

Authorization is the per-action decision. Linux compares process credentials with file metadata and capabilities; Windows compares a token with a security descriptor and integrity level. Grants travel with handles or descriptors to keep decisions consistent. Strong authorization is explicit, default deny, least privilege, and tested for both allow and deny paths.

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: How access control works](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-objects) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [OWASP: Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-25.
- [[Identification-and-Authentication]]
