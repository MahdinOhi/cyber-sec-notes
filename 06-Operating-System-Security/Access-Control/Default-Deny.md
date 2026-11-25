---
title: Default Deny
aliases:
  - Default Deny
  - Fail Closed
tags:
  - operating-system-security
  - access-control
  - principles
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Default Deny

> [!info]+ Key idea
>
> Default deny means that access is refused unless a rule explicitly allows it. A missing or mistaken rule then fails closed, so mistakes reduce access instead of opening it. The opposite, default allow, fails open and turns omissions into security holes.

## Introduction and purpose

Every access-control system must decide what happens when no rule matches. There are only two choices. The system can allow the action, which is called default allow or fail open. Or it can deny the action, which is called default deny or fail closed. The choice determines the outcome of every mistake.

Default deny is the safer choice. If an administrator forgets to add a rule, the resource stays protected. If a new object is created with no rules, nobody can reach it until someone grants access. With default allow, the same mistakes give access to everyone. This is why security guidance consistently recommends default deny for firewalls, file systems, and application policies.

> [!note]+ Usability cost
>
> Default deny creates work: every legitimate access must be granted explicitly. Systems often soften this with broad initial rules and then tighten them. The risk is that the broad rules become permanent. Document the final state and review it.

## Depth level 1: fundamentals

### Failing closed

Failing closed means that when something goes wrong, the system ends in a secure state. A missing rule, a failed lookup, or an unavailable policy service results in denial. The user experiences an interruption, but data stays protected. This is the right tradeoff when confidentiality or integrity matters more than availability.

### Failing open

Failing open means that an error results in access. This favours availability. It is sometimes chosen for safety systems where denial could be dangerous, but in security contexts it usually creates a breach. Know which behaviour each component uses, especially when attribute sources or policy services can be unreachable.

### Implicit and explicit rules

A default deny system may still contain explicit allow rules that are very broad. The principle is only useful if the allow list is narrow. A firewall that denies by default but allows all traffic from a large network has not gained much. Review the explicit grants, not only the default.

## Depth level 2: technical internals

### Linux file permissions

Unix file modes are effectively default deny for users who are not the owner, not in the owning group, and not covered by an access control list. The others triple often grants some rights, so the default is not deny unless the mode is set that way. A mode of 700 gives only the owner access, which is a true default deny posture for other subjects. See [[Linux-File-Permissions]].

Mandatory modules add an explicit default deny. SELinux denies an operation unless a rule in the loaded policy permits it. There is no implicit allow for unlabelled or unmatched subjects. This is why a new daemon often fails until its policy is written. See [[SELinux-Policy]].

### Windows DACL behaviour

A Windows security descriptor with an empty DACL denies all access. A descriptor with no DACL at all is different: it grants full access to everyone. This distinction is a classic trap. Administrators must ensure that objects have a DACL rather than a null DACL. See [[Security-Descriptors]].

Windows also applies a default deny at the integrity layer. A lower integrity subject cannot write to a higher integrity object even when the DACL allows it. See [[Windows-Mandatory-Integrity-Control]].

### The decision flow

```mermaid
flowchart TD
    A["Request arrives"] --> B["Search for explicit rule"]
    B --> C{"Rule found"}
    C -->|No| D["Deny by default"]
    C -->|Yes| E{"Rule is allow or deny"}
    E -->|Deny| D
    E -->|Allow| F["Check other layers"]
    F --> G{"All layers allow"}
    G -->|No| D
    G -->|Yes| H["Allow"]
    D --> I["Log denial"]
    H --> J["Log if required"]
```

The crucial branch is the one taken when no rule is found. Default deny sends it to the denial path; default allow sends it toward access. Every other part of the system is unchanged.

## Depth level 3: security analysis

### Failure modes

Default deny protects against omission errors. It does not protect against a rule that is too broad, a wrong identity in a rule, or a mandatory check that was never enabled. Attackers look for explicit grants, not for the default. Audit the allow list as carefully as the default setting.

### Availability tradeoff

A strict default can stop legitimate work during an outage. If a policy engine is unreachable, a fail closed system denies all requests. Designers sometimes choose fail open for low value resources to keep services running. Make this decision per resource, based on impact, and document it. Never leave it implicit.

### Misconfiguration examples

A cloud storage bucket made public by mistake is a default allow failure. A Windows object created with a null DACL is another. A firewall whose final rule is allow all is a third. In each case the system behaved exactly as configured; the problem was the configuration. Default deny reduces the chance that a forgotten rule becomes a hole.

### Detection

Denied events are useful signals but can be numerous. Tune logging to highlight denials involving sensitive objects or privileged operations. A sudden rise in denials may indicate a misconfiguration or an attacker probing for an opening. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine.

### Linux default deny examples

```bash
# Create a file and give access only to the owner
echo secret > /tmp/default-deny.txt
chmod 700 /tmp/default-deny.txt

# Show the resulting mode
ls -l /tmp/default-deny.txt

# Attempt to read as another user in the lab
sudo -u nobody cat /tmp/default-deny.txt 2>&1 | head -n 2
```

- `echo secret > file` creates a test file.
- `chmod 700` grants read, write, and execute to the owner and nothing to group or others. This is a default deny posture for other subjects.
- `ls -l` verifies the mode string, which should show `-rwx------`.
- `sudo -u nobody cat ...` attempts a read as another user. The redirection shows the error, and `head -n 2` limits output.

Expected output is a permission denied message. That is the desired result. A common error is a trailing plus sign in the mode string, which indicates an access control list granting additional access. Check with `getfacl`. See [[POSIX-ACLs]].

### Windows default deny example

```powershell
# Create a lab file and remove inherited entries
Set-Content -Path C:\Lab\deny-demo.txt -Value "lab data"
$acl = Get-Acl -Path C:\Lab\deny-demo.txt
$acl.SetAccessRuleProtection($true, $false)
Set-Acl -Path C:\Lab\deny-demo.txt -AclObject $acl

# Show the resulting entries
(Get-Acl -Path C:\Lab\deny-demo.txt).Access
```

- `Set-Content` creates the file.
- `SetAccessRuleProtection($true, $false)` blocks inheritance and does not copy inherited rules. The resulting DACL may be empty, which denies all access.
- `Set-Acl` writes the change.
- The final `Get-Acl` shows the entries. An empty list means no access is granted.

Expected output is an empty Access list or only entries you added explicitly. Be careful: you may lock yourself out of the test file. Keep the file in the lab and restore it by taking ownership if needed. See [[DACL-and-ACE]].

## Depth level 5: advanced topics

### Zero trust and default deny

Zero trust architectures apply default deny at the network and application layers. No subject is trusted because of its network location. Every request must present identity and satisfy policy. This is default deny extended from a single object to an entire environment. It increases the importance of reliable policy services and good auditing.

### Secure defaults in software

Application frameworks increasingly ship with deny by default settings. A web route is inaccessible until granted, a cloud role has no rights until assigned, and a container has no capabilities until added. This shifts the burden from remembering to secure a system to remembering to enable access. It is a direct application of the principle.

### When fail open is acceptable

Some systems prioritise availability. A public read only cache may fail open if its policy service is down, because denying access costs little security. The decision should be explicit, limited to low impact resources, and recorded. Never allow a fail open path to reach sensitive data or privileged operations.

### Interaction with complete mediation

Default deny only helps if every request reaches the decision point. A path that bypasses the check effectively fails open regardless of the configured default. Complete mediation and default deny must be applied together. See [[Complete-Mediation]].

## Worked example: a new service account

An administrator creates a new service account for a reporting tool. Under default allow, any forgotten rule might give the tool access to more data than intended. Under default deny, the tool can read nothing until the administrator grants specific rights. The administrator adds read access to one directory and write access to one output folder. A mistake in the rule leaves the tool unable to work, which is noticed and corrected. The mistake does not expose data. This is the practical benefit of the principle.

## Comparison of failure behaviours

| Situation | Default deny | Default allow |
|---|---|---|
| Missing rule | Access refused | Access granted |
| Policy service down | Access refused | Access granted or cached |
| New object with no rules | Inaccessible | Often accessible |
| Administrator mistake | Service interruption | Possible breach |
| Best use | Sensitive resources | Low value, high availability needs |

## Secure defaults in practice

Applying default deny consistently requires changes in several places, not one switch.

- New objects should start with no rights for others. A umask of 077 on Linux gives private files; a restrictive template on Windows gives a small DACL. Check what happens when a user creates a file in a shared location.
- New accounts should start with no privileges. Add rights explicitly and record why. A new service account that begins with administrative rights is a standing risk.
- New network paths should be blocked until a rule opens them. This includes inbound firewall rules and application level routes.
- New policy entries should be reviewed before activation. A staged rollout in permissive or audit mode reveals what would be allowed.

A practical measure is the default exposure rate: the fraction of newly created objects that are readable by everyone. Track it before and after a hardening project. A falling number shows that the defaults are working.

## Fail open traps

Several common configurations quietly fail open even when an administrator believes otherwise.

A firewall with a final allow rule accepts anything that did not match earlier. A web application that treats an absent permission as full access does the same. An object created with a null Windows DACL grants everything. A policy engine that cannot be reached and falls back to allow grants access on stale information. A cache that is not invalidated keeps an old permit after policy is tightened.

Each trap has the same shape: the error path leads to access. Fix them by choosing deny on every error path. If availability requires an exception, limit it to named low impact resources and document it. Test the error path deliberately, because a fail open design usually looks correct when everything is working.

> [!important]+ Test the failure case
>
> A default deny policy is only proven when the decision source fails. Disconnect the policy service in a lab and confirm that access is refused. A policy that works only when every component is healthy is not fail closed.

## Default deny across the stack

The principle scales from one object to a whole environment. At the file level it means a new file is private until shared. At the process level it means a service has no capabilities until granted. At the network level it means a host cannot be reached until a rule opens a port. At the identity level it means a new account has no rights until assigned. At the application level it means a route or API call is unavailable until permitted.

These layers are independent. Opening one does not open the others. A host with a firewall rule allowing a port still needs the service to accept the connection and the service to authorize the request. This independence is valuable: a mistake at one layer is caught by the next. It also means troubleshooting must identify which layer denied the request before changing anything. A common error is to widen a firewall rule when the actual denial came from an object DACL.

Zero trust architectures take this to its logical conclusion by removing implicit trust from network location entirely. Every request is evaluated against current identity and device state. This increases the number of decisions, so reliable policy services and good logging become essential. See [[ABAC]].

## Common mistakes and misconceptions

- Setting a default deny rule but leaving a broad allow rule at the top of the list.
- Creating a Windows object with no DACL instead of an empty DACL.
- Assuming fail closed is always correct for every resource.
- Forgetting that a path bypassing the check is an implicit fail open.

## Summary

Default deny refuses access unless a rule explicitly allows it. Mistakes then fail closed instead of open. Linux mandatory modules and carefully set file modes apply it; Windows requires an empty DACL rather than a null DACL. Pair default deny with complete mediation, narrow allow rules, and clear decisions about availability. Apply the principle at every layer, from new files and accounts to network paths and application routes, because the layers deny independently and a mistake in one is caught by another. Test the failure case deliberately: a policy that works only when every component is healthy is not truly fail closed.


## Scenario review

The behaviour of the error path defines whether a system fails open or closed.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A firewall ends with allow all; explain why the default rule is undermined.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

The policy service is unreachable; describe the fail closed behaviour.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A new object is created with no rules; state the expected outcome.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Saltzer, J. H. and Schroeder, M. D. — The Protection of Information in Computer Systems (1975)](https://doi.org/10.1109/PROC.1975.9939) — IEEE. Accessed 2026-11-25.
- [Microsoft Learn: Null DACLs and empty DACLs](https://learn.microsoft.com/en-us/windows/win32/secauthz/null-dacls-and-empty-dacls) — Microsoft. Accessed 2026-11-25.
- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Permissions-and-Policies]] and [[Complete-Mediation]].
