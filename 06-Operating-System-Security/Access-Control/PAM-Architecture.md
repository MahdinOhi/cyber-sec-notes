---
title: PAM Architecture
aliases:
  - PAM Architecture
  - Pluggable Authentication Modules
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PAM Architecture

> [!info]+ Key idea
>
> Pluggable Authentication Modules (PAM) is a Linux framework that lets applications authenticate users through configurable stacks of modules. Applications call a common PAM interface, so authentication policy can be changed without rewriting login programs.

## Introduction and purpose

Many programs need to authenticate users: console login, graphical login, SSH, screen lock, and privileged tools such as sudo. Each could implement its own password checking, but that would duplicate code and make policy inconsistent. PAM provides a shared library and a set of configuration files. A program calls PAM, and PAM runs the modules an administrator has chosen.

The design separates the application from the authentication mechanism. If an organisation wants smart cards instead of passwords, it changes the PAM stack, not every application. This is a clear example of separating policy from mechanism. See [[Identification-and-Authentication]] and [[Permissions-and-Policies]].

> [!note]+ PAM does not decide authorization
>
> PAM handles authentication, account status, session setup, and password changes. The operating system still makes access decisions using credentials. PAM helps create the identity that those decisions use. See [[Authorization]].

## Depth level 1: fundamentals

### The four module types

PAM organises modules into four management groups.

- auth verifies the user's identity, usually by checking a password.
- account checks whether the account is allowed to log in, for example whether it has expired.
- session sets up and tears down the session, such as mounting a home directory or recording login time.
- password handles password changes and enforces policy on new passwords.

A single login uses several groups in sequence. See [[etc-shadow]] for where password data is read.

### Control flags

Each line in a PAM stack has a control flag that decides how the module's result affects the overall outcome. Common flags are required, requisite, sufficient, and optional. A required failure still lets later modules run but makes the overall result fail. A requisite failure stops immediately. A sufficient success can satisfy the stack if no required module has failed. Optional results are usually ignored.

### Stack configuration

Configuration lives in `/etc/pam.d/` with one file per service, plus `system-auth` or `common-*` files included by many services. A line has a module type, a control flag, a module path, and optional arguments. See the PAM manual pages listed at the end.

## Depth level 2: technical internals

### How an application uses PAM

An application calls `pam_start` with a service name, which tells PAM which configuration file to read. It then calls functions such as `pam_authenticate`, `pam_acct_mgmt`, and `pam_open_session`. Each call runs the corresponding module stack. The application receives a success or failure result and acts on it. See [[Identification-and-Authentication]].

```mermaid
flowchart TD
    A["Application calls pam_start with service name"] --> B["PAM reads /etc/pam.d service file"]
    B --> C["Run auth modules"]
    C --> D{"Auth stack result"}
    D -->|Fail| E["Return failure to application"]
    D -->|Pass| F["Run account modules"]
    F --> G{"Account valid"}
    G -->|No| E
    G -->|Yes| H["Open session and run session modules"]
    H --> I["Return success with established context"]
```

The application never reads the password file directly. A module such as `pam_unix` does that work and uses the privileged helper where needed. See [[etc-shadow]].

### The pam_unix module

`pam_unix` is the standard module for local accounts. It reads `/etc/passwd` and `/etc/shadow` to verify passwords and account status. Because the shadow file is root only, the module uses a privileged helper or runs in a privileged context. It also handles password changes and updates the shadow file. See [[etc-passwd]].

### Stacking and order

Modules run in the order listed. Order matters because a requisite failure stops the stack and a sufficient success may end it. Administrators place fast checks first and expensive ones later. A common stack might use `pam_faillock` to limit attempts, then `pam_unix` to check the password, then other modules for additional factors.

## Depth level 3: security analysis

### Misconfiguration risks

A stack with the wrong control flag can allow access after a failed module. A sufficient module placed before a required one can mask a failure. Because PAM configuration is plain text, a small edit can have large effects. Test changes in a lab and keep a known good copy of the configuration.

### Account lockout and denial of service

Modules such as `pam_faillock` limit repeated failures. If configured too strictly, an attacker can lock legitimate users out. Balance the threshold and reset time. Document the policy and monitor lockout events. See [[Identification-and-Authentication]].

### Factor strength

PAM can add multi-factor modules, such as one-time codes or smart cards. The stack is only as strong as the combination of modules. A strong first factor followed by an optional second factor does not enforce the second factor. Use required or requisite flags for factors that must be present.

### Detection

PAM modules write to the system log or the audit subsystem. Failed authentications, lockouts, and account expiry are useful events. Monitor them centrally. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Do not edit PAM configuration on a host you need to access remotely without a recovery plan.

### Inspecting PAM configuration

```bash
# List PAM configuration files
ls /etc/pam.d

# Show the console login stack
cat /etc/pam.d/login

# Show the stack used by sudo
cat /etc/pam.d/sudo

# List installed PAM modules
ls /usr/lib/x86_64-linux-gnu/security/ 2>/dev/null || ls /lib64/security/
```

- `ls /etc/pam.d` lists one file per service.
- `cat /etc/pam.d/login` shows module lines with type, control, path, and arguments.
- `cat /etc/pam.d/sudo` shows the stack used by sudo.
- `ls` on the module directory shows available modules. Paths differ between 32 bit and 64 bit systems, so both common locations are tried.

Expected output is a set of configuration lines such as `auth required pam_unix.so`. No special rights are needed to read these files.

### Testing with faillock

```bash
# Show the current failed login counters
sudo faillock

# Show configuration for the faillock module
grep -R 'faillock' /etc/pam.d/ /etc/security/faillock.conf 2>/dev/null
```

- `faillock` displays and manages failed authentication records. `sudo` is often needed to see all users.
- `grep -R` searches PAM configuration files for faillock settings.

Expected output is a list of users and failure counts, or nothing if no failures occurred. Rechecking after a deliberate failure is a useful lab test. Keep changes in the lab and document how to reset a lockout. See [[Identification-and-Authentication]].

## Depth level 5: advanced topics

### PAM and system services

Network services often use PAM through a service name. SSH uses a stack named `sshd`, while a graphical display manager has its own. Each service can have different requirements. A policy that is right for console login may be too weak or too strict for remote access. Review each service stack separately.

### Privileged helpers and privilege separation

Modules that touch the shadow file need privilege. Modern PAM designs keep the privileged code small and run the main application as a normal user. This reduces the trusted computing base. See [[Reference-Monitor]].

### Central authentication

PAM can use modules that talk to LDAP, Kerberos, or SSSD. This lets many machines share one identity store. The stack must decide what happens if the directory is unreachable. Cached credentials help availability but must be protected and expired. See `11-Identity-and-Access-Management/` in this vault.

### Comparing with Windows

Windows does not use PAM. It uses the Local Security Authority and authentication packages. The design goal is similar: separate the application from the authentication mechanism. See [[Identification-and-Authentication]] and `06-Windows-Security/` in this vault.

## Worked example: adding a second factor

An administrator wants to require a one-time code for SSH logins. They install a PAM module that verifies codes, then add a line to `/etc/pam.d/sshd` with a required control flag. They also configure the SSH daemon to use PAM and to allow the challenge response method. In the lab, they test that a password alone no longer succeeds and that a valid code completes login. They verify that a failure is logged. This shows how PAM changes policy without changing the SSH application. Keep the change in a disposable lab and retain a recovery session. See [[Identification-and-Authentication]].

## Comparison of PAM groups

| Group | Purpose | Typical module |
|---|---|---|
| auth | Verify identity | pam_unix, pam_oath |
| account | Check account validity | pam_unix, pam_faillock |
| session | Set up and tear down session | pam_mkhomedir, pam_limits |
| password | Change credentials | pam_unix, pam_pwquality |

## Common mistakes and misconceptions

- Treating a sufficient module as if it were required.
- Changing PAM configuration without a recovery path.
- Assuming PAM makes authorization decisions. It creates the identity used by other checks.
- Ignoring the account group, which can deny a valid password.

## Summary

PAM provides configurable authentication stacks shared by many Linux applications. Four module groups handle identity, account validity, sessions, and password changes, and control flags decide how results combine. Test changes in a lab, keep recovery access, and review each service stack separately.




## Applied practice

The best way to make the ideas in PAM Architecture stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A stack can be rearranged into an unsafe order by a small edit.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Identification-and-Authentication]] covers a related part of the same decision and is worth reading next.
- [[etc-shadow]] covers a related part of the same decision and is worth reading next.
- [[Sudo-Architecture]] covers a related part of the same decision and is worth reading next.
- [[Accounting-and-Auditing]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A configurable stack lets one authentication framework serve many different applications.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A sufficient module succeeds but a required module fails; predict the stack result.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

An administrator changes PAM without a recovery session; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A second factor module is added to SSH; list the test steps.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [PAM(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pam.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [pam.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/pam.conf.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [pam_unix(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_unix.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://doi.org/10.6028/NIST.SP.800-63b-4) — NIST. Accessed 2026-11-25.
- [[Identification-and-Authentication]] and [[etc-shadow]].
