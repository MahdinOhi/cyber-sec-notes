---
title: Session Manager
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - session-manager
  - bastion
  - session-isolation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: Privileged access workstations
  - OpenSSH manual pages
---

# Session Manager

> [!info]+ Key idea
>
> A privileged session manager is a broker that sits between an administrator and a target system. It authenticates the user, obtains a credential from a vault, opens the connection itself, filters and records the activity, and ends the session when policy requires. The user never receives the privileged secret.

> [!warning]+ Authorized practice
>
> All hosts, accounts, and addresses in this note are synthetic, such as `lab-session-mgr-01` and `lab-web-01.example.invalid`. Never use real credentials or connect to production systems from examples in this note.

## Introduction

A session manager solves a problem that a vault alone cannot solve. A vault protects a secret at rest and controls who may retrieve it, but once a password is handed to a workstation, the vault loses control of it. The password can be copied, stored in a script, or forwarded to another machine. A session manager changes the model by becoming the party that receives the secret. The user interacts with a proxied session, and the manager supplies the credential on the user's behalf.

This mediation creates several security benefits. The privileged secret is never exposed to the user's workstation. Connections can be limited to approved targets and time windows. Commands can be inspected before they reach the target. Activity can be recorded in a central place. Sessions can be terminated instantly when a policy is violated. Together these benefits turn an administrative connection from an unobserved event into a controlled process.

Session managers are also called bastion hosts, jump servers, or privileged access gateways, depending on the product and the feature set. This module treats the gateway as the network entry point and the session manager as the component that mediates and records the session; the two are often deployed together. See `[[12-Privileged-Access-Gateway]]` for the gateway perspective.

## Background: from direct connections to brokered sessions

Administrators once connected directly to servers using a terminal client or a remote desktop client. The client held the credential, and the server saw a connection from the administrator's machine. This was simple and fast, but it had no central control point. Each administrator managed credentials independently, and nobody observed the session unless the target system happened to log it.

Bastion hosts were the first improvement. Organizations placed a single hardened server at the network boundary and required all administrative connections to pass through it. Access to the bastion was tightly controlled, which gave defenders one place to enforce authentication and logging. The weakness was that the bastion often stored credentials locally and allowed a full shell, so a compromise of the bastion was serious.

Modern session managers evolved from bastions by adding credential injection from a vault, command filtering, and session recording. The manager no longer needs to hold long-lived secrets, and it no longer gives the user a general-purpose shell on an intermediate host. This evolution mirrors the broader PAM trend described in `[[01-Privileged-Account-Fundamentals]]`: fewer static secrets, narrower grants, and richer evidence.

Cloud platforms added managed bastion services that provide brokered access without a persistent virtual machine. These services integrate with platform identity and just-in-time port access. The underlying principle is unchanged: the user connects to a broker, and the broker connects to the target.

## Core concepts and terminology

A front-end connection is the link between the user's client and the session manager. A back-end connection is the link between the session manager and the target. Credential injection is the act of supplying the credential to the back-end connection without exposing it to the user. A transcript is a textual record of commands and output. A session record is the complete set of metadata, events, and recordings associated with one session.

A jump host is a server used to reach other systems on a private network. A bastion is a hardened jump host that is the only supported path into a network segment. A proxy is a component that relays a protocol between two parties. A session manager is all of these plus policy enforcement and recording.

Isolation means that the privileged session runs in an environment separated from the user's everyday applications. A privileged access workstation provides local isolation; a session manager provides remote isolation because the target connection originates from the manager rather than from the user's machine. Both are useful and are described further in `[[24-Session-Isolation]]`.

## Architecture components

| Component | Responsibility | Key risk |
|---|---|---|
| Client adapter | Accepts the user's protocol | Unsupported protocol or client |
| Authentication module | Verifies the user's identity | Weak authentication |
| Policy engine | Decides whether the session is allowed | Over-broad rules |
| Vault client | Requests credentials for the target | Exposed or over-scoped credential |
| Connection broker | Establishes the back-end session | Bypass paths around the broker |
| Command filter | Blocks or flags commands | Evasion or false positives |
| Recorder | Captures commands and output | Sensitive data in recordings |
| Session controller | Enforces timeouts and termination | Failure to end a session |
| Audit writer | Sends events to central storage | Loss of evidence |

Every component must fail closed where possible. If the policy engine is unavailable, the broker should deny the session rather than allow it without a decision. If the recorder fails, the session should be blocked or the failure should be treated as a high-severity event. An unrecorded privileged session undermines the whole design.

## Reference architecture diagram

The diagram below shows a complete brokered session flow. It is illustrative rather than product specific.

```mermaid
flowchart TD
  U["Administrator at client"] --> F["Front-end connection to session manager"]
  F --> A["Authenticate user with strong method"]
  A --> P["Policy engine checks target, time, and approval"]
  P --> D{"Allowed"}
  D -->|No| X["Deny and record decision"]
  D -->|Yes| V["Request credential from vault"]
  V --> B["Broker opens back-end connection"]
  B --> T["Target system"]
  U --> C["Command stream"]
  C --> Q["Command filter"]
  Q --> T
  Q --> R["Recorder captures commands and output"]
  B --> S["Session controller enforces timeout"]
  S --> L["Audit writer stores events"]
  R --> L
```

The flow shows two independent controls at work. The policy engine decides whether the session may start. The command filter and session controller govern what happens during the session. Both produce events for the audit writer. This layering matters because an error in one control does not automatically remove the other.

The vault request is scoped to the manager. A user cannot call the vault directly for the same credential, which closes the most common bypass. The broker is the only component that receives the secret, and it uses it only for the approved connection.

## Internal mechanisms

Credential injection varies by protocol. For secure shell, the manager may use a certificate or a key held in memory to authenticate to the target. For remote desktop, it may supply a password through a protocol feature that does not display it to the user. For database clients, it may rewrite the connection parameters at the broker. In every case, the goal is the same: the back-end connection authenticates without revealing the credential to the front-end client.

Command filtering works differently across protocols. Terminal sessions expose a byte stream that can be parsed into commands and output. Graphical sessions expose screen updates, which are harder to filter semantically. Some managers therefore record graphical sessions but filter only terminal ones. This limitation should be documented rather than ignored, because it affects the assurance the control provides.

Session recording starts before the first command and ends after the connection closes. Records are written incrementally so that a crash does not lose the whole session. A session identifier ties the recording to the authentication event, the policy decision, and the vault retrieval. Without this common identifier, investigators cannot reconstruct the chain.

Time enforcement is handled by the session controller. A maximum session length is defined by policy, and the controller terminates the connection when it is reached. A shorter idle timeout ends sessions with no activity. Termination also revokes any lease associated with the credential, reducing the window in which a copied value could be used.

## Practical example: a synthetic session policy

This policy documents the rules for an administrator connecting to a lab web host. It contains no secret.

Purpose: express the conditions under which a session may be established.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none. The file is plain JSON text.

```json
{
  "policy_id": "PAM-SESS-LAB-014",
  "user_group": "lab-web-operators",
  "allowed_targets": ["lab-web-01.example.invalid"],
  "protocol": "ssh",
  "require_mfa": true,
  "require_approval": true,
  "require_jit_grant": true,
  "max_session_minutes": 60,
  "idle_timeout_minutes": 10,
  "recording": "command_and_output",
  "command_filter_profile": "lab-web-readonly-plus-restart",
  "credential_source": "lab-vault-01"
}
```

Explanation of the fields. `user_group` identifies who may use the policy. `allowed_targets` limits the destination. `require_mfa`, `require_approval`, and `require_jit_grant` add independent conditions. The two timeout values bound the session. `recording` declares what evidence is captured. `command_filter_profile` names a filter configuration rather than embedding command rules in the session policy. `credential_source` names the vault that supplies the credential.

Execution. A lab validator can load this file and confirm that recording is enabled and that both timeouts are positive. Do not place credential values in this file.

Expected output format. A validator should print violations such as `recording: disabled`. No captured output is shown. This example is NOT_TESTED; treat behaviour as illustrative until you implement validation.

Error handling. Malformed JSON must be rejected. A missing recording field must deny the session rather than defaulting to no recording.

Security considerations. The policy file is not secret but reveals the targets and controls in use. Limit read access to administrators and auditors.

Limitations. The policy describes intent. Enforcement depends on the manager implementation and on the absence of bypass paths.

Testing. Set recording to disabled and confirm the validator reports a violation. Set the idle timeout to zero and confirm a second violation.

## Practical example: parsing a synthetic session event

This Python example reads a synthetic event and checks that the required identifiers are present. It reads no secrets and contacts no systems.

Purpose: show how session events can be validated for completeness.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Check that a synthetic session event carries complete correlation data."""
import json
import os
import sys

REQUIRED = ("session_id", "user", "target", "decision", "timestamp")


def check(event):
    """Return missing fields for a session event dictionary."""
    return [field for field in REQUIRED if not str(event.get(field, "")).strip()]


def main():
    path = os.environ.get("PAM_SESSION_EVENT")
    if not path:
        print("Set PAM_SESSION_EVENT to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        event = json.load(handle)
    missing = check(event)
    print(f"Missing fields: {len(missing)}")
    for field in missing:
        print(field)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script checks five fields that must be present for an event to be useful in an investigation. A session identifier links all events from one session. The user and target identify the parties. The decision records whether access was allowed. The timestamp orders events. Missing any of these makes correlation unreliable.

Execution. Create a synthetic JSON event, set `PAM_SESSION_EVENT`, and run `python3 session_event_check.py`.

Expected output format. A count of missing fields followed by one line per missing field. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error.

Security considerations. Event files may contain target names and user identities. Store them access controlled. Never include recorded commands containing secrets in a shared test file.

Limitations. The checker validates presence, not truth. It cannot confirm that the recorded decision matched policy.

Testing. Create a complete event and confirm zero missing fields. Remove the session identifier and confirm one finding.

## Security analysis

Assets. Session credentials, policy decisions, command streams, recordings, and session identifiers are the assets.

Threats. An attacker may bypass the manager by connecting directly to the target, compromise the manager host, inject commands through an allowed protocol feature, stop recording, or steal recordings. A user may share a proxied session with another person.

Trust boundaries. Boundaries exist between the client and the front-end connection, between the policy engine and the broker, between the broker and the vault, between the broker and the target, and between the recorder and the log store. The manager itself is a high-value asset because it occupies all of these boundaries.

STRIDE summary. Spoofing is addressed by strong user authentication and workload identity for the manager. Tampering with recordings is addressed by append-only storage and integrity checks. Repudiation is addressed by correlating events to a personal identity. Information disclosure is addressed by keeping secrets out of recordings and logs. Denial of service is addressed by redundant managers and capacity planning. Elevation of privilege is addressed by policy checks and command filtering.

Residual risks. A compromised manager sees many credentials and sessions. Graphical protocols limit filtering. A user who is authorized to perform a destructive action can still do so within the session. These risks justify hardening the manager, restricting bypass paths, and recording even when filtering is limited.

## Common mistakes

Mistake one: leaving a direct network path to the target. Any bypass makes the manager optional in practice.

Mistake two: allowing the manager to store long-lived local credentials. It should fetch short-lived credentials from a vault; see `[[08-Credential-Vault-Architecture]]`.

Mistake three: starting recording after authentication. The early part of the session may contain valuable evidence.

Mistake four: ignoring graphical protocols. If they are allowed, they must be recorded even if they cannot be filtered semantically.

Mistake five: no idle timeout. An unattended privileged session is a serious exposure.

## Advanced considerations

Just-in-time network access limits when a management port is reachable, while the session manager limits who can use it. Combining the two gives both network-level and identity-level control. Microsoft documents just-in-time virtual machine access, listed in the references.

Certificate-based secure shell access is a strong pattern. The vault issues a short-lived certificate, the target trusts the issuing authority, and the manager presents the certificate to the target. No reusable password is involved, and the certificate can encode the allowed user and validity period.

Session managers also support approval workflows. A request may be held until an approver accepts, with the manager automatically opening the session after approval. This connects to `[[13-Approval-Workflow]]` and `[[18-Access-Request-and-Approval]]`.

At scale, managers are deployed in multiple regions to reduce latency and improve availability. Policy must be replicated consistently, or the same user may receive different decisions in different regions. Centralized logging avoids divergent evidence.

## A synthetic operational scenario

A lab engineer needs to restart a service on a web host. The engineer connects to the session manager and authenticates with a hardware security key. The policy engine checks that the engineer belongs to the operator group, has an active grant, and is connecting within the approved window. The manager requests a short-lived credential from the vault and opens a secure shell connection to the target.

The engineer types a status command, which the filter allows and the recorder captures. The engineer then types a command outside the role, which the filter rejects before it reaches the target. The rejection is recorded. The engineer restarts the approved service and disconnects. The idle timeout never triggers because the session is short. The audit writer stores the authentication, decision, vault retrieval, allowed command, rejected command, and session end as one correlated record.

If an investigator later asks what happened, the record answers the question without relying on memory. This is the practical value of a session manager.

## Audit and compliance view

Auditors ask whether administrative access is brokered, whether credentials are exposed to users, whether sessions are recorded, and whether recordings are protected. A session manager that answers yes to all four provides strong evidence for privileged access controls in NIST SP 800-53 and the CIS Controls.

A common finding is that recording is enabled but the recordings are stored on the manager itself. That creates a risk that an attacker who compromises the manager can erase evidence. Centralized, append-only storage is the expected design.


## Evolution of the control

The development of session management mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on direct terminal and remote desktop connections from any workstation. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, credentials were held by the client and could be copied. Second, there was no central point to observe or stop a session. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by hardened bastion hosts with strict firewall rules. The second generation added credential injection from a vault plus command recording, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with protocol-aware filtering, time enforcement, and correlated session identifiers. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, the broker must be the only reachable path. Second, a secret that reaches the user is a secret that is lost. Third, recording and filtering cover different gaps. Together they explain why current guidance emphasizes brokered sessions with layered controls instead of unmediated direct access. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside session management.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Bastion host | Simple network choke point | Holds local secrets and offers a shell | Small stable environments |
| Managed cloud bastion | No persistent host | Limited protocol customization | Cloud-native workloads |
| Full session manager | Filtering and recording | Requires careful hardening | Enterprise privileged access |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For session management, the most common combination is a gateway that restricts the path and a session manager that records the activity.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how session management behaves across a complete task.

1. an operator authenticates to the manager with a hardware key
2. policy checks target, group, and an active grant
3. the vault issues a short-lived credential to the manager alone
4. a command outside the role is blocked before the target sees it
5. the session ends at the timeout and the lease is revoked

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for session management rests on three questions. First, how do we know the session was authorized Second, how do we know the credential never reached the user Third, how do we know activity was captured from the first command A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include authentication events, policy decisions, vault retrievals, command events, and finalized recordings. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that recording starts after the session is already underway. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in session management deployments.

- a legacy management port remains reachable from the user network
- graphical sessions are assumed to be filtered like terminal sessions
- the idle timeout is set longer than a working day
- the manager's own identity is a shared account
- recording failures are logged but do not block the session

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Key takeaways

1. A session manager brokers connections and never gives the privileged secret to the user.
2. Front-end and back-end connections are separate, with the manager in the middle.
3. Policy checks, command filtering, recording, and time enforcement are independent layers.
4. A common session identifier ties all events together for investigation.
5. The manager is a high-value asset and must be hardened and monitored.
6. Bypass paths must be closed or the control becomes optional.

## References

- [Microsoft Learn: Privileged access workstations](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/ssh) — OpenBSD project. Accessed 2026-11-27.
- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2, AC-6, AU-12](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK: Remote Services T1021](https://attack.mitre.org/techniques/T1021/) — MITRE. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) — Microsoft. Accessed 2026-11-27.
