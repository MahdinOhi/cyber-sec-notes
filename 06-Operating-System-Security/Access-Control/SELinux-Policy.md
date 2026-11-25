---
title: SELinux Policy
aliases:
  - SELinux Policy
  - SELinux Rules
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Policy

> [!info]+ Key idea
>
> An SELinux policy is the compiled set of rules that decides which subject types may perform which operations on which object types. It is the policy side of the reference monitor, and it default denies everything it does not explicitly allow.

## Introduction and purpose

The SELinux architecture supplies the enforcement point; the policy supplies the rules. A policy declares types for processes and objects, classes for operations, and allow rules that connect them. It also defines roles, users, transitions, booleans, and constraints. A correct policy is what turns a labelled system into a useful mandatory control. See [[SELinux-Architecture]].

Policy work is the hardest part of deploying SELinux. A policy that is too narrow breaks applications; one that is too broad gives little protection. The practical method is to run in permissive mode, collect denials, write targeted rules, and then switch to enforcing. See [[MAC]].

> [!note+] Type enforcement is the core
>
> Most rules answer: may a process of type A perform operation B on an object of type C? This is type enforcement. Roles and levels add more detail but are optional for many deployments.

## Depth level 1: fundamentals

### Types and attributes

A type is a label assigned to a process or object. Attributes group types so that a rule can apply to many at once. For example, a group of web content types can share one rule. Types are declared in policy source modules. See [[SELinux-Architecture]].

### Classes and permissions

A class describes a kind of object, such as file, dir, socket, or process. Each class has a set of permissions, such as read, write, execute, or bind. A rule names a class and one or more permissions. The kernel maps an operation to its class and permission.

### Allow rules

An allow rule has the form: allow source_type target_type:class permission. For example, a rule may allow httpd_t to read files of type httpd_sys_content_t. There is no explicit deny in the basic language: anything not allowed is denied. This is default deny. See [[Default-Deny]].

## Depth level 2: technical internals

### Policy compilation and loading

Policy source modules are written in a declarative language and compiled into a binary policy file. The kernel loads the binary at boot. Tools such as `semodule` manage modules, and `checkmodule` validates source. The compiled form is optimised for fast lookup in the access vector cache. See [[SELinux-Architecture]].

```mermaid
flowchart TD
    A["Policy source modules"] --> B["Compile with checkmodule"]
    B --> C["Package with semodule_package"]
    C --> D["Load with semodule"]
    D --> E["Kernel stores binary policy"]
    E --> F["Access vector cache uses policy for decisions"]
```

The diagram shows that policy is built and loaded before enforcement. A running kernel does not read source text.

### Type transitions

When a process executes a file, SELinux can change the process type. A rule may say that a process of type init_t executing a binary of type httpd_exec_t transitions to httpd_t. This is a type transition, and it is how services receive their types at startup. Without a transition rule, a child keeps the parent's type.

### Booleans

A boolean is a named condition that can be toggled at runtime. Rules can be conditional on a boolean value. For example, a boolean may allow a web server to send email. Changing a boolean updates the effective policy without a rebuild. See [[SELinux-Architecture]].

### Constraints and roles

Roles limit which types a user may enter. Constraints can add conditions beyond type rules, such as requiring a user to be in a particular MLS range. These features matter in multi level security policies. See the advanced section.

## Depth level 3: security analysis

### Writing narrow rules

A common mistake is to take a denial and write the broadest rule that silences it. A better approach is to identify the exact type, class, and permission needed and allow only that. Tools that analyse audit logs can suggest rules, but the suggestions should be reviewed. See [[Least-Privilege]].

### Permissive deployment

Running permissive records would-be denials without blocking. Collect denials across a representative workload, write rules, then switch to enforcing. Keep a rollback plan. A system left permissive provides no enforcement. See [[Access-Control-Auditing]].

### Custom applications

Applications installed outside package paths often lack a policy and run with a broad type. Writing a small policy module for such an application gives strong confinement. Test with the application's real workload because a rule that works in a lab may miss production paths.

### Detection

Review AVC denials and boolean changes. A new denial after an application update may indicate a behaviour change. Alert when a boolean is changed or a policy module is loaded outside a change window. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab with SELinux support. Editing policy should stay in the lab.

### Inspecting policy state

```bash
# List loaded SELinux modules
semodule -l

# Show all booleans and their values
getsebool -a | head -n 20

# Show a specific boolean value
getsebool httpd_can_network_connect
```

- `semodule -l` lists loaded modules. `-l` means list.
- `getsebool -a` prints all booleans. `head -n 20` limits output.
- `getsebool name` prints one boolean's value.

Expected output is a module list and boolean lines such as `httpd_can_network_connect --> off`. No special rights are needed to read.

### A minimal policy change in the lab

```bash
# Search denials for a specific service
sudo ausearch -m avc -c httpd | head -n 10

# Generate a suggested rule from audit records
sudo audit2allow -a -M labpolicy

# Review the generated source before loading
cat labpolicy.te

# Load the compiled module in the lab
sudo semodule -i labpolicy.pp
```

- `ausearch -c httpd` filters records by command name.
- `audit2allow -a -M labpolicy` reads all audit records and creates a module named labpolicy. It produces a `.te` source file and a `.pp` package.
- `cat labpolicy.te` lets you review the suggested rules. Never load generated rules without review.
- `semodule -i labpolicy.pp` installs the module.

Expected output is a short policy source file with allow rules. Keep this in the lab and revert with `semodule -r labpolicy` when finished. See [[SELinux-Architecture]].

## Depth level 5: advanced topics

### Multi level security

MLS policies add sensitivity levels and categories. The dominance relation decides whether a subject may read or write an object at another level. This implements Bell-LaPadula style confidentiality. MLS is used in high assurance environments and requires careful label management. See [[MAC]].

### Policy analysis tools

Tools can check a policy for unexpected allows, find types with excessive permissions, and simulate decisions. This is the practical answer to the size of a real policy. Regular analysis catches rules that were added during troubleshooting and never removed.

### Distribution policies

The targeted policy in enterprise distributions confines selected high risk services and leaves other processes unconfined. The strict policy confines more subjects but needs more maintenance. Choosing a policy is a tradeoff between protection and effort. See [[SELinux-Architecture]].

### Comparison with AppArmor policy

| Aspect | SELinux policy | AppArmor profile |
|---|---|---|
| Basis | Types and labels | Path names |
| Scope | System wide | Per program |
| Default deny | Yes | For confined programs |
| Learning mode | Permissive system mode | Complain mode |
| Complexity | High | Lower |

## Worked example: a targeted rule

A custom service labelled with a generic type needs to bind a local port. In permissive mode an AVC denial names the class and permission. The administrator declares a new type for the service, adds a transition from the init type, and writes a rule allowing only the required socket permission. They reload the module, return to enforcing, and verify that the service starts and that unrelated operations are still denied. This is a safe policy development cycle. See [[SELinux-Architecture]].

## Common mistakes and misconceptions

- Loading generated rules without reading them.
- Leaving a system in permissive mode indefinitely.
- Assuming a type transition happens automatically for a new binary.
- Ignoring booleans that widen access at runtime.

## Summary

SELinux policy is the compiled rule set that drives type enforcement. It declares types, classes, permissions, transitions, and booleans, and it default denies unlisted operations. Develop policy in permissive mode, write narrow rules, review generated suggestions, and verify decisions with audit tools.




## Applied practice

The best way to make the ideas in SELinux Policy stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Generated rules can be broader than the behaviour that triggered them.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SELinux-Architecture]] covers a related part of the same decision and is worth reading next.
- [[Default-Deny]] covers a related part of the same decision and is worth reading next.
- [[Access-Control-Auditing]] covers a related part of the same decision and is worth reading next.
- [[MAC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A policy is only as good as the narrowness and accuracy of its rules.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A generated allow rule is suggested by a denial; describe the review.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A boolean widens access at runtime; explain how to find it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A new binary has no transition rule; predict its type.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [SELinux policy documentation](https://selinuxproject.org/page/PolicyLanguage) — SELinux Project. Accessed 2026-11-25.
- [Red Hat SELinux troubleshooting](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/latest/html/using_selinux/troubleshooting-problems-related-to-selinux) — Red Hat. Accessed 2026-11-25.
- [audit2allow(1) — Linux manual page](https://man7.org/linux/man-pages/man1/audit2allow.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, CM-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[SELinux-Architecture]] and [[Default-Deny]].
