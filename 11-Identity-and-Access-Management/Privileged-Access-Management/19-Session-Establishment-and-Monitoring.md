---
title: Session Establishment and Monitoring
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - session-lifecycle
  - monitoring
  - workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - OpenSSH manual pages
---

# Session Establishment and Monitoring

> [!info]+ Key idea
>
> The privileged session workflow takes an approved request through authentication, credential retrieval, connection, real-time monitoring, and termination. Monitoring during the session is what turns a grant from a static permission into observable, controllable activity.

> [!warning]+ Authorized practice
>
> All identities, hosts, and commands in this note are synthetic. Never include real commands, credentials, or captured output from production sessions in notes or scripts.

## Introduction

A privileged session is the period during which an administrator actually uses elevated rights. The request and approval happen before it. The recording and rotation happen after it. The session itself is where the work occurs and where the greatest immediate risk lies.

Session establishment is the sequence of steps that turns an approved grant into a live connection. The system authenticates the user again, requests a credential from the vault, opens a connection through the gateway, and starts monitoring. Establishment must fail closed: if any required control is unavailable, the session should not start.

Monitoring is the continuous observation of the session while it runs. It includes command inspection, anomaly detection, time enforcement, and the ability to terminate the session. Monitoring is different from recording. Recording preserves evidence for later; monitoring can change what happens now. A blocked command or an early termination is a monitoring outcome.

> [!note]+ Session lifecycle
>
> The full lifecycle runs from request through approval, establishment, monitoring, termination, and retention. This note covers the middle of that lifecycle. See `[[07-Privileged-Session-and-Credential-Vault]]` for the vault and session manager relationship.

## Background: why establishment needs its own workflow

Early remote administration had no establishment workflow. A user opened a client, typed a password, and connected. There was no check that the request was approved, no time limit, and no observation. If the password was stolen, an attacker could connect at any time.

PAM introduced establishment as a controlled sequence. The gateway checks that a grant exists, that the user is authenticated, and that the target is allowed. The vault releases a credential only to the gateway. The session manager opens the connection and begins recording. Each step produces an event. This means an investigator can reconstruct not only what happened in the session but how the session came to exist.

Monitoring developed as a separate capability. Recording alone produced evidence after the fact. Organizations wanted to prevent a destructive command, not merely record it. Command filters and behavioural rules were added to the session path, creating a real-time control point.

## Privileged session workflow diagram

The diagram below shows the complete privileged session workflow from approval to retention. It is an illustrative reference flow, not a product diagram.

```mermaid
flowchart TD
  A["Approved grant exists"] --> B["User requests session start"]
  B --> C["Fresh authentication and MFA"]
  C --> D["Gateway checks grant and target"]
  D --> E{"All checks pass"}
  E -->|No| F["Deny and record reason"]
  E -->|Yes| G["Vault issues scoped credential"]
  G --> H["Session manager opens target connection"]
  H --> I["Start recording and command capture"]
  I --> J["User performs work"]
  J --> K["Monitor commands and behavior"]
  K --> L{"Policy violation or timeout"}
  L -->|Yes| M["Terminate session and revoke lease"]
  L -->|No| N["User ends session normally"]
  M --> O["Finalize recording with session id"]
  N --> O
  O --> P["Write correlated events to audit store"]
```

The diagram shows several important properties. Authentication happens again at session start, not just at approval. The vault issues a scoped credential only after all checks pass. Recording starts before user work begins. Monitoring is a loop that can terminate the session early. Both normal and forced endings converge on the same finalization step, so evidence is complete in either case.

## Establishment steps in detail

1. The user requests a session against a target named in an approved grant.
2. The gateway verifies that the grant is active and has not expired.
3. The user authenticates again, preferably with phishing-resistant multi-factor authentication.
4. The gateway checks the target against the allow-list.
5. The vault releases a credential scoped to that target and session.
6. The session manager opens the back-end connection and injects the credential.
7. Recording begins, and a session identifier is assigned.
8. The user is notified that the session is active and monitored.
9. The grant and session are linked in the audit store.

Each step has a failure mode. An expired grant must deny. A failed authentication must deny. A target outside the allow-list must deny. A vault failure must deny rather than fall back to a cached credential. A recording failure must prevent the session from starting in strict environments, or at minimum raise a critical alert.

## Monitoring dimensions

Monitoring examines several dimensions at once.

Command content. A filter compares commands to an allow-list or a deny-list. Exact command rules are safer than pattern matching, which can be evaded. Parameter values should be constrained where the protocol permits.

Behaviour. A system compares current activity with the user's normal pattern. A command never used before, a target never visited, or a burst of administrative actions may be suspicious. Behavioural detection produces alerts rather than automatic blocks, because false positives would disrupt work.

Time. A maximum session length and an idle timeout bound the session. Time enforcement is a reliable control because it does not depend on detecting malicious intent.

State. The system watches for session anomalies such as a second client taking over, a disconnected session that remains active, or a change in the target's security posture.

## Architecture of monitoring

| Component | Input | Output |
|---|---|---|
| Command filter | Command stream | Allow, block, or flag |
| Behaviour analyzer | Structured events | Risk score or alert |
| Timer | Session start time | Termination trigger |
| State tracker | Connection metadata | Anomaly alert |
| Terminator | Decision from any component | Session end and lease revocation |
| Event writer | All decisions | Correlated audit events |

The terminator is the enforcement point. A decision from any component can cause termination. It must also revoke the vault lease associated with the session, because ending the connection alone leaves a valid credential that might be reused.

## Practical example: a synthetic session policy

This policy describes the monitoring requirements for a lab session. It contains no secret.

Purpose: express time limits, filtering, and termination rules in a reviewable form.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "policy_id": "PAM-SESS-LAB-088",
  "target": "lab-db-01.example.invalid",
  "require_fresh_mfa": true,
  "max_session_minutes": 60,
  "idle_timeout_minutes": 10,
  "command_filter": "lab-db-maintenance",
  "behavior_alerts": true,
  "recording_required": true,
  "revoke_lease_on_end": true,
  "termination_reasons": [
    "timeout",
    "policy_violation",
    "user_end",
    "monitor_alert"
  ]
}
```

Explanation of the fields. `require_fresh_mfa` enforces authentication at session start. The two timeout values bound activity. `command_filter` names a filter profile. `behavior_alerts` enables behavioural detection. `recording_required` makes recording mandatory. `revoke_lease_on_end` ensures the credential loses validity when the session ends. `termination_reasons` defines which outcomes are expected and should appear in records.

Execution. A lab validator can confirm that recording and lease revocation are enabled and that timeouts are positive.

Expected output format. A validator should print violations such as `revoke_lease_on_end: false`. No captured output is shown. This example is NOT_TESTED.

Error handling. A session policy without recording must block the session in a strict environment. Malformed JSON must be rejected.

Security considerations. The policy file is not secret but reveals controls in use. Limit read access.

Limitations. The policy describes intent. Enforcement depends on the gateway, session manager, and vault working together.

Testing. Disable recording and confirm a violation. Set the idle timeout to zero and confirm a second violation.

## Practical example: monitoring synthetic session events in Python

This script processes synthetic session events and flags those with no end marker. It reads no secrets.

Purpose: detect sessions whose lifecycle is incomplete, which may indicate a crash or a monitoring gap.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Find synthetic sessions that never recorded an end event."""
import csv
import os
import sys


def check(path):
    """Return session identifiers that lack an end event."""
    started = {}
    ended = set()
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            session_id = row.get("session_id", "")
            event = row.get("event", "")
            if event == "start":
                started[session_id] = row.get("user", "unknown")
            elif event == "end":
                ended.add(session_id)
    return [(sid, started[sid]) for sid in started if sid not in ended]


def main():
    path = os.environ.get("PAM_SESSION_EVENTS")
    if not path:
        print("Set PAM_SESSION_EVENTS to a synthetic CSV path")
        return 2
    incomplete = check(path)
    print(f"Incomplete sessions: {len(incomplete)}")
    for session_id, user in incomplete:
        print(f"{session_id}: {user}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script builds a map of started sessions and a set of ended sessions, then reports started sessions with no matching end. Such gaps matter because a session that never ended may still hold a valid lease.

Execution. Create a synthetic CSV with columns `session_id`, `event`, and `user`, set `PAM_SESSION_EVENTS`, and run `python3 session_monitor.py`.

Expected output format. A count of incomplete sessions followed by session identifiers and users. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Unknown event types are ignored, which should become a data quality finding in production.

Security considerations. The event file contains session metadata. Store it access controlled and do not include recorded commands.

Limitations. The script checks only start and end events. It does not validate intermediate events or detect a session that ended twice.

Testing. Create one complete session and one with only a start event. Confirm one finding. Add the end event and confirm zero findings.

## Security analysis

Assets. Session credentials, grants, command streams, monitoring rules, termination capability, and session identifiers are the assets.

Threats. An attacker may take over a session, hide a command through encoding, keep a session alive by generating activity, or disable monitoring. A user may perform an approved but harmful action. A lease may remain valid after termination.

Trust boundaries. Boundaries exist between user and gateway, between gateway and vault, between session manager and target, and between monitoring components and the terminator. Each boundary must preserve integrity.

STRIDE summary. Spoofing is addressed by fresh authentication. Tampering with command streams is addressed by protocol-aware filtering and recording. Repudiation is addressed by correlated events. Information disclosure is addressed by redaction. Denial of service is addressed by redundant gateways. Elevation of privilege is addressed by exact scope and command filtering.

Residual risks. Behavioural detection produces false positives and misses novel attacks. Graphical sessions limit command filtering. These risks justify human review of alerts and recording of all protocols.

## Common mistakes

Mistake one: treating approval as sufficient authentication. An attacker who controls an approved user's workstation can activate the grant.

Mistake two: ending a session without revoking the credential lease. The credential may remain valid.

Mistake three: starting recording after the first command. Early activity is then invisible.

Mistake four: no idle timeout. Unattended privileged sessions are a serious exposure.

Mistake five: monitoring without a response. Alerts that nobody handles provide little protection; see `[[25-Command-Auditing]]`.

## Advanced considerations

Certificates improve establishment. A vault issues a short-lived certificate that encodes the allowed identity and validity period. The target validates the certificate, and no reusable password is sent through the session. Certificate revocation must be reliable for early termination to work.

Just-in-time network access complements session establishment by limiting when the target port is open. The gateway authenticates the user, and the platform opens the port for that session. Both identity and network controls then apply.

At scale, monitoring produces many events. Structured formats allow a security information and event management system to correlate a session with sign-ins, grants, and alerts. A shared correlation identifier across systems is essential.

## A synthetic operational scenario

A lab operator activates an approved maintenance grant. The gateway verifies the grant, and the operator authenticates with a hardware security key. The vault issues a credential scoped to the target and a fifteen-minute lease. The session manager opens a connection, assigns a session identifier, and starts recording.

Monitoring sees a command that is outside the maintenance role. The filter blocks it before the target executes it and writes a flag event. The operator continues with the approved task. After twenty minutes of total time, the session reaches its maximum and the terminator ends the connection. The lease is revoked at the same moment. The recording is finalized with the session identifier, and the audit store receives the authentication, decision, blocked command, approved commands, and termination events.

An investigator later opens the session record and sees the whole sequence. The blocked command is a useful signal that the operator attempted something outside the role, whether by mistake or intent.

## Audit and compliance view

Auditors ask whether sessions are authenticated at start, whether activity is monitored, and whether sessions end reliably. Correlated events and complete recordings provide the evidence. NIST SP 800-53 audit and access control families and the CIS Controls monitoring guidance support this workflow.

A common finding is that sessions end by user action only, with no timeout. The policy fields in this note exist to make time enforcement explicit and testable.


## Evolution of the control

The development of session establishment and monitoring mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on a client connecting directly with a stored password. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, no check that the session was still authorized. Second, activity was unobserved until an incident occurred. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by gateway checks before the connection was opened. The second generation added recording and command filtering at the broker, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with fresh activation authentication, behavioural alerts, and lease revocation at termination. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, approval is not the same as authentication at use time. Second, termination must revoke the credential as well as close the connection. Third, monitoring needs a response path to be useful. Together they explain why current guidance emphasizes controlled establishment with live monitoring instead of unobserved connections. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside session establishment and monitoring.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Gateway policy check | Strong entry control | No visibility during work | Entry enforcement |
| Recording only | Complete evidence | Cannot prevent an action | Investigation |
| Command filtering and alerts | Can block or flag live | Needs protocol awareness | Active monitoring |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For session establishment and monitoring, the most common combination is a gateway check, command filtering, and a recorder fed by the same session.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how session establishment and monitoring behaves across a complete task.

1. an approved grant exists and the operator requests a session
2. the operator authenticates again with a hardware key
3. the gateway verifies the grant and the vault issues a scoped credential
4. an out-of-role command is blocked and a flag event is written
5. the timeout ends the session and revokes the lease before records are finalized

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for session establishment and monitoring rests on three questions. First, how do we know the user was authenticated at session start Second, how do we know commands were inspected before execution Third, how do we know the session actually ended and the lease was revoked A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include authentication events, grant checks, vault releases, command events, alerts, and finalized session records. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that sessions end only when the user disconnects, with no timeout enforcement. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in session establishment and monitoring deployments.

- recording starts after the first command
- a session reaches maximum duration but is not terminated
- alerts are generated with no assigned responder
- the lease remains valid after the connection closes
- start and end events use different identifiers

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Key takeaways

1. Establish a session only after fresh authentication and validation of the grant and target.
2. The vault issues a scoped credential only to the gateway, never to the user.
3. Start recording before user activity begins.
4. Monitor commands, behaviour, time, and state during the session.
5. Termination must revoke the credential lease as well as close the connection.
6. Correlate all events with one session identifier.

## References

- [NIST SP 800-53 Rev. 5: AC-2, AC-6, AU-12](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/sshd_config) — OpenBSD project. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [CIS Controls v8: Control 8 Audit Log Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
