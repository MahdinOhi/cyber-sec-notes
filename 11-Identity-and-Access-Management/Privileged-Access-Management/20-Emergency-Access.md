---
title: Emergency Access
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - emergency-access
  - break-glass
  - incident-response
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: Emergency access accounts
  - CIS Controls v8
---

# Emergency Access

> [!info]+ Key idea
>
> Emergency access is a planned exception path used when normal privileged access is unavailable. It must work when the identity provider, approval workflow, or gateway has failed, while still producing evidence. Emergency access is designed and tested, not improvised.

> [!warning]+ Authorized practice
>
> All accounts and systems in this note are synthetic, such as `lab-breakglass-02@example.invalid`. Never store a real emergency credential in a note, script, ticket, or chat message.

## Introduction

Every PAM design assumes that its dependencies work. The identity provider issues tokens, the approval workflow reaches an approver, the gateway is reachable, and the vault releases credentials. When one of these dependencies fails, an organization may be unable to administer the very system that is broken. Emergency access exists to break this circular dependency.

Emergency access is not the absence of control. It is a different control path with its own rules. A responder declares an emergency, custodians authorize release, the credential comes from a separate store, the work happens on an isolated workstation, and the entire event is recorded. Afterward the credential is rotated and the incident is reviewed. These steps compensate for the controls that could not run.

The most important property is availability. A break-glass procedure that depends on the failed identity provider is useless. The design must be deliberately independent of the components it is meant to replace. This is why emergency credentials are often held offline or in a separate vault instance. See `[[03-Shared-and-Break-Glass-Accounts]]` for the account design.

## Background: why exceptions must be designed

Organizations discover the need for emergency access in painful ways. An identity provider outage locks out every administrator. A misconfigured conditional access policy denies all privileged sign-ins. A vault upgrade blocks credential retrieval. In each case, responders either wait for the vendor or find an undocumented shortcut. The shortcut then becomes a permanent backdoor because nobody removes it.

Designing the exception in advance avoids this. A documented path with named custodians, tested steps, and mandatory evidence is far safer than an improvised workaround. It also gives the security team a clear signal: any use of emergency access is important and deserves immediate attention.

Microsoft publishes guidance for emergency access accounts in its cloud identity service, including the recommendation to keep a small number of such accounts and to exclude them from policies that might lock out all administrators. The official reference is listed at the end of this note.

## Triggers and scope

Emergency access should be used only for specific triggers. Common triggers include an identity provider outage, a failed multi-factor service, an unavailable approval workflow, a gateway outage, or the loss of the only administrator. A vague trigger such as "it was faster" is not acceptable.

Scope should be narrow. An emergency credential should permit recovery of the failed control, not general administration of everything. For example, an account that can restore identity administration is appropriate. An account with unlimited rights across all systems is not. Limiting scope reduces the damage if the credential is misused.

> [!important]+ Emergency access is an alert, not a routine
>
> Every use should create a critical alert and an incident record. If emergency access is used regularly without incident, the normal path is broken and needs fixing.

## Emergency access architecture

The diagram below shows the emergency path alongside the normal path.

```mermaid
flowchart TD
  N["Normal privileged request"] --> G["Gateway and approval workflow"]
  G --> T["Target system"]
  F["Dependency failure detected"] --> E["Declare emergency in incident system"]
  E --> I{"Two custodians confirm"}
  I -->|No| D["Deny and escalate"]
  I -->|Yes| V["Retrieve credential from separate store"]
  V --> W["Use isolated recovery workstation"]
  W --> T
  W --> L["Record commands and times"]
  E --> L
  V --> L
  L --> R["Rotate credential after use"]
```

The emergency path bypasses the failed dependency but not accountability. Two custodians confirm, the credential comes from a separate store, work happens on an isolated workstation, and evidence is written. Rotation after use completes the control.

## Workflow steps

1. Detect and declare. A responder identifies the failure and opens an incident record.
2. Verify. A second person confirms that normal access is genuinely unavailable.
3. Authorize. Two custodians approve release of the emergency credential.
4. Retrieve. The credential is obtained from the separate store, with the retrieval logged.
5. Isolate. The responder uses a clean workstation with no browsing or email.
6. Recover. The responder fixes the failed dependency with the minimum necessary actions.
7. Record. Commands and times are captured, manually if automatic logging is degraded.
8. Rotate. The emergency credential is changed before the incident closes.
9. Verify recovery. Normal privileged access is tested and confirmed working.
10. Review. The incident team reviews the cause, the path, and the evidence.

## Practical example: a synthetic emergency record

This JSON record contains no secret.

Purpose: show the evidence an emergency use should produce.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "incident_id": "INC-LAB-2277",
  "account": "lab-breakglass-02@example.invalid",
  "trigger": "identity_provider_unavailable",
  "declared_by": "lab-responder-01@example.invalid",
  "custodians": [
    "lab-custodian-a@example.invalid",
    "lab-custodian-b@example.invalid"
  ],
  "workstation": "lab-recovery-ws-01",
  "retrieved_at": "2026-11-27T18:10:00Z",
  "manual_log_kept": true,
  "rotated_after_use": true,
  "normal_access_restored": true,
  "review_due": "2026-11-28"
}
```

Explanation of the fields. `trigger` records why the exception was used. `declared_by` and the two custodians preserve accountability. `workstation` shows that an isolated machine was used. `manual_log_kept` records the evidence gap and its mitigation. `rotated_after_use` and `normal_access_restored` close the control. `review_due` forces post-incident review.

Execution. A lab validator can confirm that two distinct custodians are named and that rotation and restoration are recorded.

Expected output format. A validator should print violations such as `custodians: fewer than two`. No captured output is shown. This example is NOT_TESTED.

Error handling. A missing incident identifier must block the record. A single custodian must be treated as a control failure.

Security considerations. The record contains identities and incident references but no secret. Limit access to the incident team and auditors.

Limitations. The record cannot prove that the custodians actually verified the failure. The review step addresses this.

Testing. Duplicate one custodian name and confirm a finding. Set rotation to false and confirm a second finding.

## Practical example: validating emergency records in Python

This script checks synthetic emergency records for required evidence. It reads no secrets.

Purpose: make sure emergency use produces a complete record.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Validate synthetic emergency access records."""
import csv
import os
import sys


def review(path):
    """Return findings for incomplete emergency records."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            incident = row.get("incident_id", "unknown")
            custodians = [c.strip() for c in row.get("custodians", "").split("|") if c.strip()]
            if len(set(custodians)) < 2:
                findings.append((incident, "fewer than two custodians"))
            if not row.get("trigger", "").strip():
                findings.append((incident, "no trigger"))
            if row.get("rotated_after_use", "").lower() != "yes":
                findings.append((incident, "no rotation marker"))
            if row.get("normal_access_restored", "").lower() != "yes":
                findings.append((incident, "normal access not confirmed"))
    return findings


def main():
    path = os.environ.get("PAM_EMERGENCY_RECORDS")
    if not path:
        print("Set PAM_EMERGENCY_RECORDS to a synthetic CSV path")
        return 2
    findings = review(path)
    print(f"Findings: {len(findings)}")
    for incident, reason in findings:
        print(f"{incident}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script checks four conditions: two distinct custodians, a recorded trigger, rotation after use, and confirmation that normal access was restored. Distinct custodians matter because repeating one name must not satisfy the rule.

Execution. Create a synthetic CSV with matching columns, set `PAM_EMERGENCY_RECORDS`, and run `python3 emergency_check.py`.

Expected output format. A count of findings followed by one line per finding. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing fields yield findings rather than crashes.

Security considerations. The input file contains incident metadata. Store it access controlled.

Limitations. The script validates structure, not the truth of the custodian decision or the quality of the manual log.

Testing. Create a complete row and confirm zero findings. Duplicate a custodian and confirm one finding.

## Security analysis

Assets. Emergency credentials, custodian identities, incident records, manual logs, and the separate store are the assets.

Threats. An attacker may steal the offline credential, coerce a custodian, use emergency access without a real failure, or avoid logging. A neglected account may be forgotten and left with a weak value.

Trust boundaries. Boundaries exist between custodians and the store, between the store and the recovery workstation, and between the workstation and the evidence store. These boundaries are crossed under stress, when mistakes are more likely.

STRIDE summary. Spoofing is addressed by physical custody and dual authorization. Tampering with incident records is addressed by append-only storage. Repudiation is addressed by declared incidents and named custodians. Information disclosure is addressed by offline storage. Denial of service is the condition the path exists to survive. Elevation of privilege is bounded by narrow scope and session limits.

Residual risks. Offline storage can be physically compromised. Manual logs can be incomplete. A malicious insider who controls two custodians can misuse the path. Rotation and review are the compensating controls.

## Common mistakes

Mistake one: making emergency access depend on the failed component. This defeats the purpose.

Mistake two: no declared incident. Without it, there is no timestamp, reason, or review trigger.

Mistake three: a single custodian. This removes separation of duties.

Mistake four: no rotation after use. A credential exposed on a recovery workstation should be considered compromised.

Mistake five: never testing. Custodians leave, credentials expire, and procedures become stale.

## Advanced considerations

Multiple emergency accounts with different scopes are useful in large environments. One may restore identity administration, another may recover network devices, and a third may handle cloud tenant recovery. Each has its own custodians and test schedule. This prevents a single account from becoming a universal key.

Offline credential custody can use hardware security modules, split knowledge, or physical safes with two locks. Each has a different balance of speed and security. Time-based codes avoid a static password but introduce synchronisation concerns; the MFA folder of this vault covers code drift.

Emergency access must be part of access reviews. An account that exists for emergencies still needs an owner, a purpose, and a review date. Regular lab tests confirm that the path works; a quarterly exercise is a reasonable starting point.

## A synthetic operational scenario

A lab identity provider stops issuing tokens. All administrators are locked out, and the approval workflow cannot run. An engineer declares incident `INC-LAB-2277` with trigger `identity_provider_unavailable`. Two custodians confirm the failure and authorize release of `lab-breakglass-02@example.invalid` from a separate offline store.

The engineer signs in from `lab-recovery-ws-01`, restores the provider configuration, and keeps a manual record because central logging is degraded. When the provider recovers, the team transcribes the record, confirms normal privileged access works, rotates the emergency credential, and closes the incident. A reviewer confirms that two custodians were involved and that rotation happened before closure.

The scenario shows that emergency access is not a free-for-all. It is a controlled deviation with its own evidence chain.

## Audit and compliance view

Auditors ask whether emergency accounts exist, whether they are protected, whether use is detected, and whether use is reviewed. A program with named custodians, dual authorization, separate storage, incident records, rotation, and scheduled tests provides a strong answer. Microsoft emergency access guidance, CIS Controls account management, and NIST SP 800-53 support this design.

A common finding is that emergency accounts are excluded from all monitoring. Availability is necessary, but invisible use is not acceptable. The record in this note exists to preserve evidence even when automatic logging is unavailable.


## Evolution of the control

The development of emergency access mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on an undocumented password kept for difficult days. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, nobody knew when it had been used. Second, it often depended on the very service that had failed. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by a written procedure with a physical safe. The second generation added dual custody with a declared incident and a named custodian, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with separate storage, isolated workstations, and mandatory rotation with review. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, the exception must not depend on the failed dependency. Second, dual custody is the core control. Third, an untested emergency path is an assumption. Together they explain why current guidance emphasizes designed, tested exceptions instead of improvised workarounds. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside emergency access.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Physical safe with two locks | Strong separation and offline | Slow and local | On-site recovery |
| Separate vault instance | Fast and remotely reachable | Must be maintained independently | Distributed teams |
| Split knowledge | No single holder | Depends on disciplined behaviour | Small teams |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For emergency access, the most common combination is a separate store with two custodians and an isolated recovery workstation.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how emergency access behaves across a complete task.

1. a lab identity provider fails and normal access stops
2. a responder declares an incident and a second person verifies
3. two custodians authorize release from a separate store
4. the responder recovers the service from a clean workstation and keeps a manual log
5. the credential is rotated and normal access is confirmed before closure

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for emergency access rests on three questions. First, how do we know two custodians were involved Second, how do we know the credential did not depend on the failed service Third, how do we know rotation happened before the incident closed A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include incident records, custodian lists, retrieval logs, manual transcripts, rotation results, and test dates. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that emergency accounts exist but are excluded from all monitoring and review. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in emergency access deployments.

- the emergency credential is stored in the normal vault
- one custodian can release it alone
- the recovery workstation is a general laptop
- no test has been performed for over a year
- the incident record omits the trigger

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.


## Review questions

1. Why must emergency access avoid depending on the failed component?
2. How does dual custody reduce the risk of misuse during an incident?
3. What evidence should be kept when automatic logging is degraded?
4. Why is the credential rotated before the incident is closed?
5. How often should an emergency path be tested and why?
6. What is the difference between an emergency path and a routine shortcut?
7. How should multiple emergency accounts be scoped in a large environment?


7. What should happen to an emergency credential immediately after use?
8. Which artifacts prove that normal access was restored after an incident?
9. Why is a narrow emergency role safer than a universal key?
10. How does an incident identifier support later review?
11. What is the danger of excluding emergency accounts from all monitoring?
12. Why should custodians be distinct from the person declaring the emergency?
13. How does a quarterly lab test reduce real incident risk?

When you finish reviewing these questions, check one practical detail in your own environment: the physical or logical location of every emergency credential. Write down which people can reach it, how a release would be authorized, and what would happen if the identity provider were unavailable at that moment. If any part of that answer is uncertain, the emergency path needs work before it is needed. A short lab exercise that walks through the steps will reveal gaps that a written procedure cannot.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Emergency access is a designed exception path, not an improvised shortcut.
2. It must not depend on the components whose failure caused the emergency.
3. Require a declared incident, dual authorization, and an isolated workstation.
4. Keep manual records if automatic logging is degraded, then transcribe them.
5. Rotate the credential after every use and confirm normal access is restored.
6. Test the path on a schedule with synthetic credentials.

## References

- [Microsoft Learn: Create emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 and AC-6](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [CISA Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
