---
title: Privileged Session and Credential Vault
module: Identity and Access Management
category: Privileged Access Management
difficulty: Beginner
tags:
  - privileged-access-management
  - credential-vault
  - privileged-session
  - secrets-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault Documentation
  - NIST SP 800-57
---

# Privileged Session and Credential Vault

> [!info]+ Key idea
>
> A credential vault stores powerful secrets under strict control, while a privileged session manager opens and records administrative connections without giving the secret to the user. Used together, they let people perform privileged work while keeping credentials hidden, time-limited, and auditable.

> [!warning]+ Authorized practice
>
> Every value in this note is synthetic, such as `lab-vault-01` and `svc-lab-app@example.invalid`. Never enter real passwords, tokens, private keys, or recovery codes into a note or a script, and never print a secret to a terminal in a shared environment.

## Introduction

Two tools sit at the centre of most PAM deployments. A credential vault, often shortened to vault, is a system that stores secrets and controls who or what may retrieve them. A privileged session manager is a system that establishes administrative connections, injects credentials without exposing them, and records what happens. They solve different halves of the same problem.

A vault answers the question "where is the secret and who may read it". It encrypts stored values, enforces access policy, logs every retrieval, and often rotates credentials automatically. A session manager answers the question "how is the secret used and what happened during the session". It relays the connection, supplies the credential at the protocol level, and captures commands or screen activity.

Neither tool is complete alone. A vault that releases a password to a workstation cannot control where that password is copied. A session manager that stores credentials in its own configuration has created a second, less protected vault. Mature designs combine them: the vault holds the secret, and the session manager requests it at connect time.

> [!note]+ Terminology
>
> A secret is any credential value that grants access, such as a password, token, private key, or application programming interface key. A dynamic secret is a credential created on demand for a short lifetime. A static secret is a value that persists until it is changed.

## What a vault stores

Vaults hold several kinds of privileged material.

- Passwords for local administrator and root accounts.
- Private keys for secure shell (SSH) and certificate-based access.
- Application programming interface keys and tokens for services.
- Database credentials used by applications and administrators.
- Certificates and the private keys that accompany them.
- One-time recovery values used in emergency procedures.

The vault does not store these values as plain text. It encrypts them with keys that are protected separately from the stored data. Access to a secret requires authentication of the requester and an authorization decision. Every read is logged with the requester, the secret name, the time, and the purpose.

Many vaults support dynamic secrets. Instead of storing a permanent database password, the vault can create a temporary database account when a workload asks for one. The account expires after a defined period. This is powerful because there is no long-lived secret to steal from configuration files, and revocation is automatic.

## What a session manager does

A session manager mediates connections to privileged targets. The user connects to the session manager, which authenticates the user and checks policy. If allowed, the manager opens a second connection to the target and supplies the credential from the vault. The user sees the target session through the manager, but never receives the raw credential.

Because the manager sits in the middle, it can do things a direct connection cannot. It can record keystrokes and screen output. It can filter commands, blocking a dangerous command before it reaches the target. It can terminate a session when a time limit expires. It can isolate the target from the user's workstation, so the user's browser and email cannot interact with the privileged system.

Session managers support several protocols. Secure shell is common for Unix-like systems. Remote Desktop Protocol is common for Windows. Database clients and web application consoles can also be proxied. The exact feature set depends on the product, but the mediation pattern is the same.

## Architecture: vault and session manager together

The diagram below shows how the two components interact during a privileged connection.

```mermaid
flowchart TD
  U["Administrator starts session request"] --> S["Session manager authenticates user"]
  S --> P["Policy engine checks approval and JIT grant"]
  P --> V["Vault receives scoped credential request"]
  V --> C["Credential returned to session manager only"]
  C --> T["Session manager opens connection to target"]
  U --> M["User interacts through proxied session"]
  M --> F["Command filter and session recorder"]
  F --> T
  F --> L["Audit log storage"]
  S --> L
```

The critical detail is that the credential flows from the vault to the session manager, never to the user. The user interacts with the proxied session. The command filter and recorder observe that interaction. Both the manager and the filter write to the audit log, so the decision to open the session and the actions inside it are linked.

Because the vault responds to a scoped request, it can apply rules such as "this credential may be released only to this session manager, for this target, during this window". That binding prevents an attacker who compromises a different system from asking the vault for the same secret.

## The privileged session lifecycle

A session passes through a predictable set of states. Understanding the lifecycle helps when reading product documentation and writing policies.

1. Request. The user names the target and the reason.
2. Authenticate. The user proves identity, preferably with phishing-resistant multi-factor authentication.
3. Authorize. Policy checks approval, just-in-time grant, device health, and time window.
4. Retrieve. The session manager requests the credential from the vault.
5. Establish. The manager opens the connection to the target and injects the credential.
6. Monitor. Commands and output are filtered and recorded in real time.
7. Interact. The user performs the work through the proxied session.
8. Terminate. The session ends by user action, timeout, or policy violation.
9. Retain. The recording and metadata are stored with integrity protection.
10. Rotate. If policy requires, the credential changes after use.

## Practical example: a vault policy in JSON

The following synthetic policy expresses the rules for releasing one lab credential. It contains no secret.

Purpose: show how a vault binds a credential to a specific requester, target, and time window.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none. The file is plain JSON text.

```json
{
  "policy_id": "PAM-VPOL-LAB-007",
  "secret_path": "lab/pam/targets/web01/admin",
  "allowed_requesters": ["lab-session-manager-01"],
  "allowed_targets": ["lab-web-01.example.invalid"],
  "max_lease_seconds": 1800,
  "require_reason": true,
  "require_jit_grant": true,
  "rotation_after_release": false,
  "audit_event": "credential_release_synthetic"
}
```

Explanation of the fields. `allowed_requesters` names the session manager, not the human user, so a person cannot call the vault directly. `allowed_targets` binds the credential to one lab host. `max_lease_seconds` bounds how long a released credential is valid. `require_reason` and `require_jit_grant` force the request to carry context. `rotation_after_release` is false here because the synthetic target uses a static local account; a dynamic secret design would set it to true.

Execution. A session manager would present this policy to the vault when requesting the credential. A lab validator can load the file and confirm that the requester and target lists are not empty.

Expected output format. A validator should print rule violations such as `allowed_targets: empty`. No captured output is shown. This example is NOT_TESTED; treat behaviour as illustrative until you implement and run validation.

Error handling. Malformed JSON must be rejected. An empty requester list must deny all requests rather than allow any. A missing lease value must be treated as a policy error, not as unlimited access.

Security considerations. The policy file is not secret, but it reveals the path of a privileged credential. Limit read access. Never put the actual secret value in this file or in a neighbouring note.

Limitations. A policy describes intent; enforcement depends on the vault implementation. This example does not cover encryption keys, high availability, or backup, which are architecture topics covered in `[[08-Credential-Vault-Architecture]]`.

Testing. Create a synthetic policy with one requester and one target, and confirm a validator accepts it. Remove the target and confirm it reports a violation. Set a lease longer than the organization allows and confirm the violation.

## Security analysis

Assets. Stored secrets, encryption keys, release policies, session recordings, and audit logs are the assets.

Threats. An attacker may steal a credential from a workstation, query the vault with a stolen identity, record a session externally, tamper with a recording, or exploit a session manager that fails to filter commands. An insider may retrieve a secret without a valid purpose.

Trust boundaries. Boundaries exist between the user and the session manager, between the manager and the vault, between the manager and the target, and between the recorder and the log store. The boundary between the manager and the user is the most distinctive: the secret must cross into the manager but never out to the user.

STRIDE summary. Spoofing is addressed by strong authentication of users and workloads. Tampering with recordings is addressed by append-only storage and signatures. Repudiation is addressed by binding session records to personal identities. Information disclosure is addressed by never exposing secrets to the user or logs. Denial of service is addressed by redundant vault and gateway deployment. Elevation of privilege is addressed by policy checks before release.

Residual risks. A compromised session manager is a serious event because it sees both credentials and sessions. Recording captures sensitive data and must itself be protected. Vault availability is critical; an outage can block urgent administrative work and create pressure to bypass controls.

## Common mistakes

Mistake one: letting users retrieve secrets directly from the vault for interactive work. This re-creates the problem the session manager solves, because the user can copy the secret.

Mistake two: storing the session manager's own credentials in a plain configuration file. The manager needs a strong workload identity of its own; see `[[26-Secrets-Protection]]`.

Mistake three: recording everything without a retention policy. Recordings contain sensitive data and should be kept only as long as policy and regulation require.

Mistake four: assuming encryption at rest solves access control. Encryption protects stored data, but an authorized-looking request still needs policy evaluation.

Mistake five: ignoring secret sprawl. A secret copied into a script or a ticket remains valid even after the vault is secured; see `[[15-Secrets-Management-and-PIG]]`.

## Advanced considerations

Dynamic secrets change the relationship between vault and session. Instead of releasing a stored password, the vault creates a temporary credential for the target and revokes it when the lease ends. This means there is no static secret to rotate, and each session has a unique credential that maps cleanly to an individual. Database and cloud providers commonly support this pattern.

Certificate-based access is another strong approach. The vault issues a short-lived certificate signed by a trusted authority, and the target validates the certificate rather than a password. This avoids sending a reusable secret through the session manager at all.

High availability matters because these components are on the critical path for administration. Vault clusters, replicated logs, and tested recovery procedures are part of a mature design. At the same time, availability must not be achieved by weakening policy; an emergency path should be designed and tested instead; see `[[20-Emergency-Access]]`.

## Background: from shared passwords to mediated sessions

Administrative access has gone through three broad phases. In the first phase, privileged passwords were shared. Engineers wrote them in notebooks, pasted them into tickets, and changed them rarely. The person who held the password held the power, and nobody could tell who used it.

The second phase introduced password safes. A vault encrypted the passwords and released them to authorized users. This removed the practice of writing secrets in notebooks and allowed rotation on a schedule. It did not solve the problem of what happened after release. A password handed to a workstation could be copied into a script, a chat message, or a browser autofill store. The vault knew who retrieved the secret, but not where it went.

The third phase added mediation. Instead of releasing the secret, the system opened the connection itself and injected the credential at the protocol level. The user saw a screen but never held the secret. This gave organizations a place to observe commands, enforce time limits, and isolate the target from the user's workstation. Modern PAM products combine all three phases: a vault for storage, a gateway for mediation, and a recorder for evidence.

This history explains an important design rule. If a tool lets a user copy a privileged secret to their own machine, mediation has been lost, no matter what the product documentation claims. The test is simple: after a session, does the user possess the credential? If yes, the design belongs to the second phase.

## Vault internals

A vault protects secrets through several layers. Data is encrypted before it is written to storage, and the encryption keys are protected separately from the encrypted data. Access to a secret requires authentication of the requester, which may be a person or a workload. Authorization is then evaluated against a policy that names the secret, the allowed requester, and often the allowed target.

Many vaults use a concept called a lease. When a secret is read, the vault records how long the value remains valid. After the lease ends, the credential should be invalid at the target. Dynamic secrets take this further by creating a fresh credential for each request and revoking it at the end of the lease.

Audit logging is not optional. Every read, write, rotation, and failed attempt should produce an event. Failed attempts are especially valuable because they reveal probing. Logs should be sent to a separate system so that an attacker who compromises the vault cannot erase the evidence.

High availability is a design requirement because the vault sits on the critical path. Vault clusters replicate data and state, but replication must not weaken access control. A replica that accepts weaker policies is a bypass in disguise.

## Session manager internals

A session manager maintains two connections for each session. The front connection is to the user's client, and the back connection is to the target system. The manager translates between the two protocols and injects the credential into the back connection. Because it controls both sides, it can enforce policy at any point.

Command filtering examines the stream before it reaches the target. A filter may block a command outright, require a second confirmation, or simply record it. Filtering is most effective when it understands the protocol rather than matching raw text, because raw text matching can be evaded by encoding or aliasing.

Recording captures either keystrokes and output or a video-like stream of screen updates. Both have value. Keystroke records are compact and searchable, which helps investigators. Screen records capture graphical tools that do not produce useful text. A mature deployment stores both where the protocol allows.

Session termination is another control. A session may end because the user disconnects, because a time limit expires, or because a policy violation is detected. When termination happens, the manager should close the back connection and mark the recording as complete so that evidence is not left in an inconsistent state.

## Practical example: a release decision in Python

This example implements the decision logic a session manager might apply before asking a vault for a credential. It contains no secrets and performs no connection.

Purpose: show how requester, target, time, and approval combine into a release decision.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Decide whether a lab session manager may request a vault credential."""
from datetime import datetime, timedelta

NOW = datetime(2026, 11, 27, 10, 0)
ALLOWED_MANAGER = "lab-session-manager-01"
ALLOWED_TARGETS = {"lab-web-01.example.invalid", "lab-db-01.example.invalid"}


def decide(request):
    """Return an allow or deny decision for a synthetic session request."""
    if request.get("manager") != ALLOWED_MANAGER:
        return False, "unrecognized session manager"
    if request.get("target") not in ALLOWED_TARGETS:
        return False, "target not permitted"
    if not request.get("approved", False):
        return False, "approval missing"
    try:
        start = datetime.fromisoformat(request["start"])
    except (KeyError, ValueError):
        return False, "invalid start time"
    if start > NOW + timedelta(minutes=5):
        return False, "start too far in future"
    return True, "release permitted"


if __name__ == "__main__":
    sample = {
        "manager": ALLOWED_MANAGER,
        "target": "lab-web-01.example.invalid",
        "approved": True,
        "start": NOW.isoformat(),
    }
    allowed, reason = decide(sample)
    print(f"decision: {'allow' if allowed else 'deny'}")
    print(f"reason: {reason}")
```

Explanation of the code. `decide` checks the identity of the session manager, the target, the approval flag, and the start time. Requiring a known manager prevents a random workload from asking the vault for credentials. Target scoping prevents one credential from being used everywhere. The time check prevents a request from being queued for later use.

Execution. Run `python3 release_decide.py` in the lab.

Expected output format. Two lines: a decision and a reason. With the sample request, the decision should be allow. No captured terminal output is presented. This code is NOT_TESTED; treat displayed result as illustrative until you run it.

Error handling. Missing or invalid fields produce a deny with a reason rather than an exception. This fail-closed behaviour is important for access decisions.

Security considerations. In production, the manager identity must be cryptographically verified, not taken from a request field. Approval must come from an authoritative service. This example shows the shape of the decision, not a secure implementation of identity verification.

Limitations. The script does not check just-in-time grants, device health, or lease length. Those checks belong in the policy engine described in the architecture section.

Testing. Change the target to an unlisted host and confirm deny. Set approval to false and confirm deny. Set the start time far in the future and confirm deny.

## A synthetic operational scenario

A lab engineer needs to change a configuration on a web server. They open a session request that names the target and the change record. The gateway authenticates the engineer and checks policy. The policy engine requires an approval and an active short grant. Once both exist, the gateway asks the vault for the local administrator credential for that one host. The vault releases it to the gateway only, with a lease of thirty minutes.

The gateway opens a remote desktop connection to the host, injects the credential, and begins recording. The engineer makes the change. A command filter blocks an attempt to open a general command prompt on the host because the role does not permit it. The session ends after fifteen minutes. The recording and the decision log are written to a separate store. The lease expires at thirty minutes, and the local password is rotated because policy requires rotation after privileged use.

In this scenario, the engineer never learns the local administrator password. A phishing attack against the engineer's normal account would not reveal it. Even if the engineer's session were hijacked, the attacker would be limited to the recorded, filtered session and the remaining lease time.

## Audit and compliance view

Three records matter. The vault log shows who requested the secret and when. The gateway log shows the decision to open a session and the identity of the user. The recorder shows what happened inside the session. Correlating these by a common session identifier produces a complete evidence chain.

NIST SP 800-53 controls for access control, audit, and protection of information at rest support this design. The CIS Controls data protection guidance supports encryption and retention limits. Auditors often test whether any user can retrieve a privileged secret directly; the design described here should make that impossible for interactive users.


## Evolution of the control

The development of the vault and session manager pair mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on passwords written in notes and shared in messages. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, nobody knew where a privileged password had been copied. Second, a released credential could be used from any workstation. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by encrypted password safes with retrieval logs. The second generation added brokered sessions that inject the credential without showing it, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with short-lived leases, dynamic secrets, and correlated session records. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, a secret handed to a user is no longer controlled by the vault. Second, the broker is a high-value target and needs its own identity. Third, evidence must survive failure of either component. Together they explain why current guidance emphasizes mediated use with scoped credentials instead of direct password release. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside the vault and session manager pair.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Vault only | Strong at-rest protection | No control after release | Storage of static secrets |
| Session manager only | Good session visibility | Needs a credential source | Protocol mediation |
| Combined design | Controlled release and recording | More components to operate | Privileged administration |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For the vault and session manager pair, the most common combination is a vault that releases only to the session manager, plus a recorder fed by the manager.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how the vault and session manager pair behaves across a complete task.

1. an engineer requests a session against a synthetic web host
2. the manager authenticates the engineer and checks an active grant
3. the vault releases a credential scoped to the manager and the target
4. the manager opens the connection and records commands
5. the lease expires when the session ends and the events are correlated

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for the vault and session manager pair rests on three questions. First, how do we know the user never held the secret Second, how do we know the credential was scoped to one target Third, how do we know the session record was not altered A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include vault release logs, gateway decisions, session recordings, and lease expiry events. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that recording is enabled but stored on the same host as the manager. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in the vault and session manager pair deployments.

- a break-glass script reads secrets directly from storage
- the manager caches a long-lived credential locally
- recordings are retained forever without a policy
- redaction is assumed rather than tested
- policy changes are made directly in production

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Key takeaways

1. A vault controls where secrets live and who may retrieve them.
2. A session manager controls how privileged connections are made and recorded.
3. The credential should flow from the vault to the manager, never to the user.
4. Release policies bind secrets to requesters, targets, and time windows.
5. Dynamic secrets and short-lived certificates reduce long-lived credential risk.
6. Both components need strong identities, protected logs, and tested availability.

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/concepts/dynamic-secrets) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: SC-28 Protection of Information at Rest](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/ssh) — OpenBSD project. Accessed 2026-11-27.
- [MITRE ATT&CK: Credential Access Tactic](https://attack.mitre.org/tactics/TA0006/) — MITRE. Accessed 2026-11-27.
- [CIS Controls v8: Control 3 Data Protection](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
