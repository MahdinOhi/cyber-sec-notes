---
title: Sudo Architecture
aliases:
  - Sudo Architecture
  - sudo
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sudo Architecture

> [!info]+ Key idea
>
> `sudo` lets an authorised user run a command as another user, usually root, according to rules in the sudoers policy. It is a set-user-ID root program that acts as a controlled reference monitor for administrative commands.

## Introduction and purpose

Administrators need to run privileged commands, but staying logged in as root for the whole day is risky. `sudo` provides a middle path: a user runs one command with elevated rights after passing a check. The check consults a policy that says who may run which command as which target user. The command is then executed, logged, and the elevation ends.

`sudo` is more than a convenience. It is a security mechanism with a policy engine, an authentication step, a logging path, and a controlled execution environment. Misconfigured sudo rules are a common source of privilege escalation. See [[Least-Privilege]] and [[SUID]].

> [!note]+ Sudo versus su
>
> `su` switches to another user and starts a shell with that identity. `sudo` runs a specific command under a policy and logs it. `sudo -i` can start a root shell, which gives a broader session. Prefer specific commands where possible.

## Depth level 1: fundamentals

### The basic flow

A user types `sudo command`. The sudo binary, which is installed with the set-user-ID bit and owned by root, reads the sudoers policy. It checks whether the invoking user is allowed to run that command. It may ask for the user's password. On success it runs the command as the target user and records the event.

### The policy file

Rules are defined in `/etc/sudoers` and files under `/etc/sudoers.d`. A rule has a form such as `alice ALL=(root) /usr/bin/systemctl restart nginx`. This allows alice to run one specific command as root on all hosts. Group rules begin with a percent sign, such as `%admins`. See [[Linux-Users-and-Groups]].

### Authentication and timestamps

By default sudo asks for the invoking user's password, not root's password. After success it records a timestamp so that repeated sudo commands within a short window do not require the password again. The timestamp is per terminal session by default. This balances convenience with accountability.

## Depth level 2: technical internals

### The set-user-ID engine

The sudo executable is owned by root and has the SUID bit. When a user runs it, the effective UID becomes 0. In that privileged state, sudo reads the policy, performs authentication, and starts the target command with the appropriate credentials. The user cannot read the policy file directly unless allowed, and cannot bypass the check because the binary controls execution. See [[SUID]] and [[Process-Credentials-Linux]].

```mermaid
flowchart TD
    A["User runs sudo command"] --> B["SUID starts sudo as root"]
    B --> C["Parse sudoers policy"]
    C --> D{"Rule permits command"}
    D -->|No| E["Log denial and exit"]
    D -->|Yes| F["Authenticate user if required"]
    F --> G{"Authentication valid"}
    G -->|No| E
    G -->|Yes| H["Drop or set credentials for target user"]
    H --> I["Execute command and log event"]
```

The diagram shows that the decision happens inside a privileged helper, which is the reference monitor pattern. See [[Reference-Monitor]].

### Rule parsing and matching

Sudo parses rules into users, hosts, runas users, and commands. It matches the invoking user and the current host, then checks the command against the allowed list. Command matching uses the path as typed, which is why absolute paths are recommended. Wildcards are allowed but can be dangerous.

### Environment handling

Sudo sanitises the environment by default, removing variables that could influence the target command. This prevents attacks through variables such as library paths. Rules can preserve selected variables with explicit settings. A careless rule that preserves too much can reintroduce risk.

## Depth level 3: security analysis

### Wildcards and argument injection

A rule allowing `/usr/bin/find *` can be abused because find has options that execute commands. A rule allowing a shell or an editor can often be used to start another shell. Administrators must understand what a permitted command can do, including its options. Prefer exact commands with fixed arguments. See [[Privilege-Escalation-AC]].

### NOPASSWD rules

A rule that allows a command without a password is convenient but risky. Anyone with access to the user account can use the right. It is sometimes justified for service accounts running specific commands. Document and audit every NOPASSWD rule.

### Sudoers file permissions

The sudoers file must be edited with `visudo`, which locks the file and checks syntax. A broken rule can lock administrators out of elevated access. File permissions should restrict writes to root. Audit changes to sudoers files.

### Logging

Sudo logs successful and failed attempts through the system log or its own log file. Each record includes the invoking user, the target user, the command, and the terminal. Centralise these logs because a compromised host may alter local records. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Always edit sudoers with `visudo`.

### Inspecting sudo rights

```bash
# List current user's sudo rights
sudo -l

# List rights for another user, as root
sudo -l -U alice

# Run a single command as another user
sudo -u backup /usr/bin/id
```

- `sudo -l` lists rules for the current user. It may ask for a password.
- `sudo -l -U alice` lists rules for alice. The `-U` flag names another user and requires root or an appropriate rule.
- `sudo -u backup /usr/bin/id` runs `id` as backup. `-u` selects the target user.

Expected output is a set of rule lines or a message that the user is not allowed. That message is a correct denial, not an error in the command. See [[Linux-Users-and-Groups]].

### Editing a rule safely

```bash
# Edit the main sudoers file with syntax checking
sudo visudo

# Or create a drop-in file with checks
sudo visudo -f /etc/sudoers.d/lab-rules
```

A safe rule to add in the lab:

```text
%labops ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/tail /var/log/nginx/error.log
```

Explanation:

- `%labops` applies the rule to members of the labops group.
- `ALL` in the host position means any host.
- `(root)` names the target user.
- The comma separated list limits commands. `systemctl restart nginx` allows one service action, and `tail` allows reading one log.
- Do not add wildcards or shells in a lab rule, because this teaches unsafe habits.

Expected result: a member of labops can run exactly those commands. Verify with `sudo -l -U alice`. Keep changes in the lab. See [[Separation-of-Duties]].

## Depth level 5: advanced topics

### Centralised sudo policy

Large environments can store sudo rules in LDAP or SSSD. This gives one policy across many hosts and simplifies audits. The local sudo binary still performs the check and execution. Availability of the directory matters: decide what happens when it is unreachable. See `11-Identity-and-Access-Management/` in this vault.

### Session recording and I/O logging

Sudo can record terminal input and output for audited commands. This is valuable for high privilege sessions but produces sensitive logs that need protection. Enable it selectively for critical commands and secure the storage. See [[Accounting-and-Auditing]].

### Alternatives and comparisons

Tools such as `doas` and policy engines in configuration management offer similar functions with smaller code bases. The core idea is the same: a privileged helper checks policy before elevating. Windows uses UAC rather than sudo for interactive elevation. See [[UAC]].

### Sudo and capability based designs

Because sudo is SUID root, a flaw in sudo itself would be severe. It is widely reviewed, but the attack surface is real. Capability based alternatives can grant a narrow privilege instead of full root, avoiding a single high value binary. See [[Linux-Capabilities]].

## Worked example: splitting administration

An administrator wants a team member to restart a web service without full root access. Create a group labops, add the user, and write a sudo rule allowing only `systemctl restart nginx`. Test with `sudo -l` and then run the command. Try a different command such as `cat /etc/shadow` through sudo and confirm it is denied. Review the log entry to confirm the command and user are recorded. This is least privilege in daily administration. See [[Least-Privilege]].

## Common mistakes and misconceptions

- Editing sudoers with a text editor instead of `visudo`.
- Allowing broad commands with wildcards and assuming users will not abuse options.
- Using NOPASSWD without a clear justification.
- Forgetting that `sudo -i` starts a full root shell, not a single command.

## Summary

Sudo is a set-user-ID root helper that checks a policy before running a command as another user. Rules define users, hosts, target users, and allowed commands. Use `visudo`, prefer exact commands, avoid wildcards and NOPASSWD where possible, and centralise the logs.




## Applied practice

The best way to make the ideas in Sudo Architecture stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

A permitted command with powerful options can be more dangerous than full root access.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[Separation-of-Duties]] covers a related part of the same decision and is worth reading next.
- [[Privilege-Escalation-AC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A privileged helper checks policy before it grants elevation, which is the reference monitor pattern in practice.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A sudo rule allows a command with a wildcard; describe the abuse.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A NOPASSWD rule is found; describe the justification required.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A user is added to a sudo group; explain when the right takes effect.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [sudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sudo.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[SUID]] and [[Least-Privilege]].
