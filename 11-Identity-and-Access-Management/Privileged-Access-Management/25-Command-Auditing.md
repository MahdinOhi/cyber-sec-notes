---
title: Command Auditing
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - command-auditing
  - detection
  - security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - NIST SP 800-92
---

# Command Auditing

> [!info]+ Key idea
>
> Command auditing turns privileged activity into structured, searchable events. It records which command ran, who ran it, on which target, with what result, and under which session. Structured events support detection, investigation, and compliance in a way that raw recordings alone cannot.

> [!warning]+ Authorized practice
>
> All commands, accounts, and paths in this note are synthetic. Never include real commands that reveal internal structure, real credentials, or captured output containing sensitive data in notes.

## Introduction

A session recording preserves context, but it is hard to search at scale. An investigator who wants to know whether anyone restarted a service last month would have to review many recordings. Command auditing solves this by extracting structured events from privileged sessions. Each event records a command with its metadata, so queries become fast and detection rules become possible.

Command auditing also supports prevention. When a command is parsed before execution, a policy can allow, block, or flag it. This is command filtering, described in `[[10-Session-Manager]]`. Auditing records the outcome of that decision, so the control is observable.

The value of command auditing depends on completeness and integrity. A record that omits failed commands hides probing. A record that can be edited by the administrator loses evidentiary value. A record that contains a secret becomes a new liability. These concerns shape the architecture.

> [!note]+ Related notes
>
> `[[11-Session-Recording]]` covers full session capture. `[[06-Just-Enough-Administration]]` covers command restriction. This note focuses on structured command events and how they are used.

## Background: from shell history to structured audit

Early systems recorded commands in a per-user history file. This was useful to the user but worthless for security, because a privileged user could delete or edit it. Centralized logging improved this by sending audit events to a remote collector. A remote collector survives tampering on the local host.

The next step was structured formats. Instead of storing a raw line of text, systems recorded fields such as time, user, target, command, parameters, result, and session identifier. Structured events can be indexed, searched, and correlated. They also feed detection rules that look for sequences of commands rather than single events.

PAM platforms extended this by capturing commands at the gateway. Because the gateway mediates the connection, it sees commands even when the target itself does not audit them well. This is especially useful for network devices and older appliances with limited logging.

## What to record

A useful command audit event includes the following fields.

- Time of the command in a standard format.
- The personal identity of the actor, not only the shared account.
- The session identifier that links the event to the recording.
- The target system or resource.
- The command and its important parameters.
- The decision made by any command filter.
- The result or exit status where available.
- The source workstation or gateway.
- A correlation identifier linking to the request and grant.

Some fields need careful handling. Passwords typed into a command must never be stored. Tokens printed by a debugging command must be redacted. Parameters that contain personal data should be minimized where policy allows. Redaction is described in `[[11-Session-Recording]]`.

## Architecture of command auditing

The diagram below shows how a command becomes a stored, searchable event.

```mermaid
flowchart TD
  U["Administrator enters command"] --> B["Gateway captures command stream"]
  B --> P["Parser extracts command and parameters"]
  P --> F["Policy filter allows, blocks, or flags"]
  F --> D["Decision applied to target session"]
  D --> R["Event builder adds identity and session id"]
  R --> N["Redaction removes sensitive values"]
  N --> S["Central event store"]
  S --> I["Index for search"]
  I --> A["Detection rules and dashboards"]
  F --> A
```

The parser must understand the protocol to extract commands accurately. The filter makes a decision before the command reaches the target. The event builder adds identity and correlation data from the session context. Redaction runs before storage. The event store is central and append-only. Detection rules consume both the decisions and the stored events.

## Comparison of auditing approaches

| Approach | Strength | Limitation |
|---|---|---|
| Local shell history | Simple and detailed | Easily edited by the user |
| Host audit subsystem | Kernel-level detail | Local unless forwarded; varies by platform |
| Central syslog | Remote and durable | Unstructured and noisy |
| Gateway command capture | Protocol-aware and tied to identity | Limited for graphical protocols |
| Structured event pipeline | Searchable and detection-ready | Requires parsing and redaction |

A mature environment uses several approaches together. Gateway capture provides identity correlation, host audit provides depth, and a structured pipeline makes the data usable.

## Practical example: a synthetic command policy

This JSON policy defines command rules for a lab web host. It contains no secret.

Purpose: express allow, deny, and flag decisions for common commands.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "policy_id": "PAM-CMD-LAB-018",
  "target": "lab-web-01.example.invalid",
  "default_decision": "deny",
  "rules": [
    {
      "command": "systemctl",
      "allowed_parameters": ["status lab-web", "restart lab-web"],
      "decision": "allow"
    },
    {
      "command": "tail",
      "allowed_parameters": ["/var/log/lab-web/service.log"],
      "decision": "allow"
    },
    {
      "command": "passwd",
      "decision": "flag"
    }
  ],
  "redact_patterns": ["password", "token", "key"],
  "record_failed_commands": true
}
```

Explanation of the fields. `default_decision` of deny implements default deny for anything not listed. Two rules allow exact commands with exact parameters. A `passwd` command is allowed but flagged for review because it changes a credential. `redact_patterns` lists words that trigger redaction. `record_failed_commands` ensures probing is not hidden.

Execution. A lab validator can confirm that the default decision is deny and that failed commands are recorded.

Expected output format. A validator should print violations such as `default_decision: allow`. No captured output is shown. This example is NOT_TESTED.

Error handling. A rule without a command must be rejected. A missing redaction list must be reported as a gap.

Security considerations. The policy file contains no secrets but reveals which commands are permitted. Limit read access.

Limitations. Exact parameter matching is brittle but safe. A mature system supports constrained parameter patterns carefully reviewed.

Testing. Change the default decision to allow and confirm a violation. Set failed command recording to false and confirm a second violation.

## Practical example: parsing synthetic command events in Python

This script summarizes synthetic command audit events. It reads no secrets.

Purpose: show how structured events support detection and review.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Summarize synthetic command audit events by user and decision."""
import csv
import os
import sys
from collections import Counter


def summarize(path):
    """Return counters for users, decisions, and commands."""
    users = Counter()
    decisions = Counter()
    commands = Counter()
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            users[row.get("user", "unknown")] += 1
            decisions[row.get("decision", "unknown")] += 1
            commands[row.get("command", "unknown")] += 1
    return users, decisions, commands


def main():
    path = os.environ.get("PAM_COMMAND_EVENTS")
    if not path:
        print("Set PAM_COMMAND_EVENTS to a synthetic CSV path")
        return 2
    users, decisions, commands = summarize(path)
    print("Users:")
    for key, count in sorted(users.items()):
        print(f"{key}: {count}")
    print("Decisions:")
    for key, count in sorted(decisions.items()):
        print(f"{key}: {count}")
    print("Commands:")
    for key, count in sorted(commands.most_common(5)):
        print(f"{key}: {count}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script counts events by user, decision, and command. A high number of blocked commands for one user may indicate a mistake or probing. A rare command appearing suddenly may be worth investigating. Showing only the top five commands keeps the output readable.

Execution. Create a synthetic CSV with columns `user`, `decision`, and `command`, set `PAM_COMMAND_EVENTS`, and run `python3 command_summary.py`.

Expected output format. Three sections with counts. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing fields are counted as unknown.

Security considerations. The input file contains command metadata. Store it access controlled and ensure it contains no secret values.

Limitations. Counts alone do not establish misuse. Correlation with requests and recordings is needed.

Testing. Create five synthetic events with repeated commands and confirm the counts match.

## Security analysis

Assets. Command events, parsing rules, redaction rules, the event store, and detection rules are the assets.

Threats. An attacker may hide a command through encoding, inject a secret into a command so it appears in logs, tamper with events, or flood the pipeline with noise. A user may rely on an allow-listed command with dangerous parameters.

Trust boundaries. Boundaries exist between the gateway and the parser, between the filter and the target, between redaction and storage, and between storage and detection. Integrity must be preserved across all.

STRIDE summary. Spoofing is addressed by binding events to authenticated identities. Tampering with events is addressed by append-only storage and integrity checks. Repudiation is directly supported by command records. Information disclosure is addressed by redaction. Denial of service is addressed by rate limits and capacity planning. Elevation of privilege is addressed by filtering before execution.

Residual risks. Graphical protocols limit parsing. A cleverly constructed command may evade a filter. Redaction can miss values. These risks justify recording full sessions alongside structured events.

## Common mistakes

Mistake one: recording only successful commands. Failed attempts reveal probing and misconfiguration.

Mistake two: storing raw commands containing secrets. Redaction must be tested.

Mistake three: using pattern matching that can be evaded. Exact rules are safer.

Mistake four: collecting events without detection or review. This produces storage cost without security value.

Mistake five: ignoring the personal identity. An event tied only to a shared account is weakly attributed; see `[[03-Shared-and-Break-Glass-Accounts]]`.

## Advanced considerations

Sequence detection looks for patterns across events, such as enumerating accounts followed by a privilege change. A single command may look harmless; the sequence is suspicious. Structured events make this possible.

Integration with security information and event management systems allows correlation with sign-ins, grants, and alerts. A shared correlation identifier across PAM and identity systems is essential. Microsoft and other vendors publish guidance on audit architecture; NIST SP 800-92 is the authoritative general reference.

Kernel-level auditing on Linux and advanced audit policies on Windows provide deeper detail than gateway capture. They should forward events to a central collector immediately, because a privileged process may modify local logs. Combining host and gateway events gives both depth and identity correlation.

At scale, storage volume becomes significant. A tiered approach keeps recent events searchable and moves older events to cheaper storage, while preserving integrity and the ability to search when needed.

## A synthetic operational scenario

A lab operator performs routine maintenance. The gateway captures each command, parses it, and applies the policy. Status and restart commands for the synthetic web service are allowed. An attempt to run a command with an unlisted parameter is blocked and recorded as a denial. A `passwd` command is permitted but flagged for review.

The structured events are written to the central store with the operator's personal identity, the session identifier, and the grant identifier. A detection rule notices the blocked command and raises a low-priority alert. An investigator opens the correlated recording and sees that the operator made a typo while attempting an approved command. The alert is closed with a note.

Later, a different session shows several blocked commands in quick succession. The pattern suggests probing rather than a typo, and the investigator escalates. Structured events made both investigations fast.

## Audit and compliance view

Auditors ask whether privileged commands are recorded, whether records are protected, and whether anomalies are reviewed. Command events with identity, session, target, decision, and result provide strong evidence. NIST SP 800-53 AU-12 and NIST SP 800-92 support this design, along with CIS Controls audit guidance.

A common finding is that command events exist but are not correlated to requests and grants. The correlation identifier in the event fields exists to close that gap.


## Evolution of the control

The development of command auditing mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on a per-user shell history file on the target host. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, the user could edit or delete it. Second, it could not be searched across many systems. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by central collection of raw log lines. The second generation added structured events with identity, target, and session identifiers, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with parsing at the gateway, redaction before storage, and detection rules over sequences. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, failed commands are as valuable as successful ones. Second, a filter decision must be recorded with the command. Third, structured events complement rather than replace recordings. Together they explain why current guidance emphasizes searchable, correlated events instead of unstructured local logs. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside command auditing.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Shell history | Detailed locally | Easily edited | Personal troubleshooting |
| Central syslog | Durable and remote | Unstructured and noisy | General logging |
| Gateway events | Identity-aware and filter-aware | Graphical protocols limit parsing | Privileged sessions |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For command auditing, the most common combination is gateway command events plus a full recording for context.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how command auditing behaves across a complete task.

1. an operator enters a status command that the policy allows
2. an unlisted parameter is blocked and a denial event is written
3. a credential-changing command is flagged for later review
4. events are redacted and stored with a session identifier
5. a detection rule correlates the denial with the grant and raises an alert

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for command auditing rests on three questions. First, how do we know every command produced an event Second, how do we know secrets were removed before storage Third, how do we know events link to one session and one person A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include command policies, redaction tests, structured event streams, alert records, and session recordings. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that events are collected but no rule or reviewer ever examines them. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in command auditing deployments.

- failed commands are dropped to reduce volume
- a pattern filter is evaded by a harmless alias
- redaction misses an unfamiliar label
- the session identifier is absent from command events
- the event store can be edited by the same team it monitors

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.


## Review questions

1. Why are failed commands as valuable as successful ones in an audit?
2. How does binding an event to a personal identity improve an investigation?
3. Why must redaction be tested with realistic synthetic values?
4. What can a sequence of harmless commands reveal that one command cannot?
5. Why should structured events be kept alongside full session recordings?
6. How should an organization respond when an event stream has no reviewer?
7. Which trust boundary protects command events from tampering?


7. Why should default deny be the starting point for a command policy?
8. How does exact parameter matching reduce the chance of unintended access?
9. What limitation remains when a graphical protocol is only relayed?
10. Why should command events carry the same correlation id as the recording?
11. How does tiered storage affect long-term searchability?
12. What signal does a burst of blocked commands provide to an analyst?
13. Why must the event store be protected from the team it monitors?

As a final check, take one privileged session record from a lab and follow it from the original request to the stored command events. Confirm that the same session identifier appears in the gateway decision, the vault release, the command events, and the final recording. If any component uses a different identifier, correlation during a real investigation will be manual and slow. Fixing that small detail is usually more valuable than adding another detection rule, because every rule depends on reliable correlation.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Command auditing extracts structured events from privileged sessions.
2. Record identity, session, target, command, parameters, decision, and result.
3. Record failed commands as well as successful ones.
4. Apply default deny and exact parameter rules where possible.
5. Redact secrets before storage and verify the redaction rules.
6. Use structured events for detection, not just for storage.

## References

- [NIST SP 800-53 Rev. 5: AU-12 Audit Generation](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 8 Audit Log Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-audit-policy-configuration) — Microsoft. Accessed 2026-11-27.
- [sudoers manual](https://www.sudo.ws/man/1.9.14/sudoers.man.html) — sudo project. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/sshd_config) — OpenBSD project. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Privilege Escalation Tactic](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
