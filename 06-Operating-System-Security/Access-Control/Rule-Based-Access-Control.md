---
title: Rule Based Access Control
aliases:
  - Rule-Based Access Control
  - Rule Based Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Rule Based Access Control

> [!info]+ Key idea
>
> Rule based access control applies a fixed set of conditions to every request, independent of the individual identity. Rules such as allow read during business hours or deny from an untrusted network are evaluated in order, which makes the model predictable and easy to audit.

## Introduction and purpose

Some access decisions do not depend on who the user is. They depend on a condition that applies to everyone: the time of day, the network address, the type of device, or the sensitivity of the object. Rule based access control expresses these conditions as explicit rules that the system evaluates for each request. It is close in spirit to attribute based control, but it emphasises a fixed, ordered list of conditions rather than a general rule language.

Firewalls are the most familiar example. A rule list says allow traffic from a range of addresses to a port, then deny everything else. The list is read from top to bottom, and the first match decides. Operating systems use similar lists for object access on Windows, where the DACL is an ordered set of access control entries. See [[DACL-and-ACE]].

> [!note]+ Rule based versus attribute based
>
> The two models overlap. Attribute based control evaluates a rule over attributes of the subject, object, action, and environment. Rule based control emphasises the order and simplicity of the rule list. In practice, a Windows DACL can be described in both ways. See [[ABAC]].

## Depth level 1: fundamentals

### Conditions instead of identities

A rule is a condition and an outcome. The condition might be "the request comes from the management network" or "the object is marked public". The outcome is allow or deny. Because the condition is evaluated for every subject, a rule can express organisation-wide policy without repeating it for each user.

### Order matters

Rule lists are usually evaluated in order. The first matching rule decides the outcome. This makes placement critical. A broad allow rule placed before a narrow deny rule will let the denied action through. Microsoft documents a preferred order for DACL entries for this reason. See [[Permissions-and-Policies]].

### Default action

Every rule list needs a final default. If no rule matches, the system either allows or denies. Security conscious designs deny by default, so an incomplete rule list fails closed. See [[Default-Deny]].

## Depth level 2: technical internals

### Windows DACL as a rule list

A Windows DACL is an ordered list of entries. Each entry names a trustee, a set of rights, and an allow or deny type. The access check walks the list in order. It stops when all requested rights are granted or when a deny entry matches a requested right. The result is an access mask attached to the handle. This is a rule based evaluation even though the conditions are identity based. See [[DACL-and-ACE]].

### Firewall rules as a rule list

A network firewall also uses an ordered list. Each rule matches on source, destination, protocol, and port, then allows or denies. Linux nftables and iptables implement this with chains of rules. Windows Defender Firewall uses a similar structure. The same first match principle applies. See `03-Network-Security/` in this vault.

### The evaluation flow

```mermaid
flowchart TD
    A["Request arrives"] --> B["Take first rule in list"]
    B --> C{"Condition matches request"}
    C -->|No| D["Move to next rule"]
    D --> B
    C -->|Yes| E{"Rule outcome"}
    E -->|Allow| F["Grant requested access"]
    E -->|Deny| G["Deny access"]
    B --> H{"No more rules"}
    H -->|Yes| I["Apply default action"]
```

The diagram shows why order and the default action are both part of the policy. A change to either can change every decision.

## Depth level 3: security analysis

### Shadowed rules

A rule is shadowed when an earlier rule always matches before it. The shadowed rule never takes effect. This is a common error in large lists and is difficult to spot by eye. Tools that simulate a rule list against test requests are the defence. In Windows, a deny entry placed after a broad allow is effectively shadowed.

### Rule growth and maintenance

Rule lists tend to grow. Each incident adds an exception and few rules are removed. Over time the list becomes hard to understand and may contain contradictory entries. Schedule periodic review, measure how often each rule matches using counters where available, and delete rules that never fire.

### Detection

Log which rule matched a decision where the system supports it. Firewalls can log rule hits. Windows does not always record which ACE decided an access check, but auditing object access still shows the outcome. Knowing the matching rule turns a denial into an actionable fact. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab for the firewall examples and a Windows evaluation virtual machine for the ACL example.

### Linux rule list inspection

```bash
# Show the current nftables rule set
sudo nft list ruleset

# Show iptables rules with line numbers
sudo iptables -L -n --line-numbers
```

- `nft list ruleset` prints all nftables tables, chains, and rules. `nft` is the modern replacement for iptables. It requires root rights.
- `iptables -L -n --line-numbers` lists rules in the filter table. `-L` means list, `-n` shows numeric addresses without DNS lookups, and `--line-numbers` adds an index to each rule so you can refer to it when deleting.

Expected output is a set of chains with rules and counters. On a fresh lab machine the list may be short. Some distributions use nftables behind the iptables command, so both may show similar rules. Changing firewall rules can cut network access; do not experiment on a host you need remotely. See `03-Network-Security/` for a full treatment.

### Windows rule list inspection

```powershell
# Show an ordered list of access entries on a lab folder
$acl = Get-Acl -Path C:\Lab
$index = 0
$acl.Access | ForEach-Object {
    "$index : $($_.AccessControlType) $($_.IdentityReference) $($_.FileSystemRights)"
    $index++
}
```

- `Get-Acl` reads the security descriptor.
- `$acl.Access` is the ordered list of entries.
- `ForEach-Object` walks each entry, and the string interpolation prints the position, type, identity, and rights.
- `$index++` increments the counter after each entry.

Expected output is a numbered list in evaluation order. Reading the ACL needs no elevation. This makes the importance of order visible. See [[DACL-and-ACE]].

## Depth level 5: advanced topics

### Rule engines and decision tables

Complex systems use dedicated rule engines. A decision table lists conditions as columns and rules as rows, which makes conflicts visible. The engine evaluates all rules that match and resolves conflicts by priority or by a combining algorithm. This approach is easier to review than a long procedural list. It is used in insurance, healthcare, and government policy systems.

### Formal analysis of rule lists

Researchers have built tools that prove properties of rule lists, such as that no packet can be both allowed and denied, or that a particular host can never be reached. The analysis is simpler for ordered lists than for arbitrary programs, which is one reason rule based systems are attractive for high assurance. Practical limitations include rules that reference external state, such as dynamic addresses.

### Combining rule based and identity based control

Most systems combine both. A firewall applies network rules first, then the operating system applies identity based rules to the object. A web application may apply a rule about country of origin before checking the user's role. Layering means an attacker must satisfy several independent lists. It also means troubleshooting requires knowing which layer denied the request.

### Performance

Ordered rule lists are fast when the common case matches early. Systems place frequently matching rules near the top for this reason. Hardware accelerators can evaluate firewall rules at high speed. Software lists on long chains cost more CPU per request, which matters on busy servers.

## Worked example: a shadowed deny

Imagine a folder whose DACL has an allow entry for the group Users with full control, followed by a deny entry for a specific user with write access. Since the allow appears first and covers all rights, the access check grants write before it reaches the deny. The deny is shadowed and has no effect. The fix is to place the deny before the broad allow. Microsoft's preferred order exists precisely to prevent this. After editing, test with the specific user and confirm a write attempt is denied. This example shows why you must read a rule list in order, not as a bag of independent rules.

## Comparison of rule systems

| System | Match fields | Evaluation | Default |
|---|---|---|---|
| Windows DACL | Trustee and right | Ordered first match | Deny if rights remain |
| Firewall rule chain | Address, port, protocol | Ordered first match | Configurable, often deny |
| Application rule engine | Arbitrary conditions | Priority or combining algorithm | Platform specific |
| Linux security module hook | Label and operation | Module defined | Deny by default |

## Common mistakes and misconceptions

- Placing a broad allow before a narrow deny and expecting the deny to win.
- Assuming rules are independent rather than ordered.
- Leaving the default action undefined or set to allow.
- Never removing rules that no longer match anything.

## Summary

Rule based access control evaluates an ordered list of conditions for each request. Windows DACLs and firewalls are familiar examples. Order and the default action determine the outcome, so a misplaced rule can shadow a later denial. Keep lists short, test them with representative requests, log which rule matched, and deny by default.




## Applied practice

The best way to make the ideas in Rule Based Access Control stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

A long rule list is hard to prove correct without simulation.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[Default-Deny]] covers a related part of the same decision and is worth reading next.
- [[ABAC]] covers a related part of the same decision and is worth reading next.
- [[Permissions-and-Policies]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A rule list looks simple until order and the default action are considered.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A broad allow shadows a later deny; explain the fix.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A rule list has no final rule; describe the default behaviour.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A firewall rule never matches; describe how counters reveal it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Order of ACEs in a DACL](https://learn.microsoft.com/en-us/windows/win32/secauthz/order-of-aces-in-a-dacl) — Microsoft. Accessed 2026-11-25.
- [nft(8) — Linux manual page](https://manpages.debian.org/testing/nftables/nft.8.en.html) — Debian man pages. Accessed 2026-11-25.
- [OASIS: XACML 3.0](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[DACL-and-ACE]] and [[Default-Deny]].
