---
title: Shared and Break-Glass Accounts
module: Identity and Access Management
category: Privileged Access Management
difficulty: Beginner
tags:
  - privileged-access-management
  - break-glass
  - shared-account
  - emergency-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: Emergency access accounts
  - CIS Controls v8
---

# Shared and Break-Glass Accounts

> [!info]+ Key idea
>
> A shared account is used by several people and therefore weakens attribution, while a break-glass account is an emergency identity reserved for situations where normal access paths have failed. Break-glass access must be tightly controlled, heavily logged, and tested, because it exists precisely when the usual controls are unavailable.

> [!warning]+ Authorized practice
>
> Use synthetic identities such as `lab-breakglass-01@example.invalid` only. Never put a real emergency credential, recovery code, or private key into a note, script, chat message, or source repository.

## Introduction

A shared account is an account that more than one person can use. Examples include a generic administrator account on a network device, a local account on a server used by several engineers, and an application account whose password is known to a team. Shared accounts are convenient. When someone is on leave, a colleague can still sign in. When a system was configured years ago, nobody remembers who owns it.

That convenience has a cost. Accountability depends on linking an action to an actor. If three people know the same password, an audit record showing that the account changed a firewall rule cannot say which person did it. This is called an attribution gap. An attacker who obtains the shared credential blends into normal activity, and an insider can deny an action plausibly.

A break-glass account is a special kind of privileged account kept for emergencies. The name comes from the emergency fire alarm boxes that must be broken to reach the switch. A break-glass account is used when normal access fails: the identity provider is unavailable, the multi-factor authentication service is down, the PAM gateway cannot be reached, or the only administrator has left. It is an insurance policy, not a daily tool.

The two topics belong together because break-glass accounts are often shared. A team keeps two emergency accounts and lets any senior engineer use them. That design is understandable, but it creates the same attribution problem. Good design keeps emergency accounts named where possible, records every use, and treats retrieval as a high-severity event.

## Why shared accounts are dangerous

Shared accounts fail in four ways.

First, attribution is lost. Logs record the account name, not the person. Investigators cannot reconstruct who performed a change.

Second, access cannot be revoked precisely. When a person leaves a team, the organization cannot remove only that person's access to a shared account. It must rotate the credential, which disrupts everyone.

Third, credentials spread. A shared password tends to appear in notes, tickets, chat messages, and configuration files. Each copy is a new theft opportunity.

Fourth, permissions grow. Because a shared account serves many purposes, its rights accumulate. It may end up with administrator rights on several systems, far more than any single task needs.

> [!important]+ Default position
>
> Prefer named accounts for every interactive action. Where a shared account is unavoidable, place it behind a gateway that authenticates the individual before releasing the credential, and record the individual identity alongside the account.

## Legitimate uses of shared accounts

Not every shared account is a failure. Some systems, especially older network devices and appliances, do not support individual accounts or external authentication. In those cases a shared account may be the only workable option. The control is then to route all use through a broker that knows the individual, such as a privileged access gateway. The target sees the shared account, but the PAM system records which person requested the session.

Another legitimate case is a local emergency account on a domain-joined machine, used when the machine loses trust with the directory. This is a break-glass account in practice. Microsoft guidance for emergency access accounts in Entra ID recommends a small number of highly secured accounts that are excluded from conditional access policies that might lock out all administrators. The official reference is in the references section.

## Design goals for break-glass accounts

A break-glass account should meet the following goals.

- It exists when needed. If normal sign-in fails, the account still works.
- It is not usable casually. Retrieval requires a deliberate, approved step.
- It is highly privileged enough to perform recovery, but not more.
- It is named and assigned to a custodian where the platform allows.
- It is stored separately from normal vault secrets, so an outage of the identity provider does not block it.
- Every use produces a high-priority alert and a durable record.
- It is tested on a schedule, so the organization knows it works before a real crisis.

These goals pull in different directions. Availability wants the account reachable offline. Security wants it locked away. The resolution is to keep the credential in a physically or logically separate store with dual control, and to test retrieval regularly in a lab.

## Architecture: normal path versus emergency path

The diagram below shows how a well-designed emergency path bypasses failed components while still producing evidence. It is an illustrative design, not a specific product.

```mermaid
flowchart TD
  A["Administrator needs access"] --> B{"Normal path available"}
  B -->|Yes| C["Identity provider and MFA"]
  C --> D["JIT approval"]
  D --> E["Gateway session"]
  B -->|No| F["Declare emergency"]
  F --> G["Incident ticket or call bridge"]
  G --> H["Two custodians authorize"]
  H --> I["Retrieve break-glass credential from separate store"]
  I --> J["Use account on isolated workstation"]
  J --> K["Write manual or automatic log"]
  E --> L["Session recording"]
  K --> L
```

The decision point is explicit. An administrator must declare an emergency rather than silently switching to a stronger account. Two custodians authorize release, which provides separation of duties. The credential comes from a store separate from the normal vault, so an outage of the identity provider does not block recovery. Work happens on an isolated workstation to limit exposure. Finally, both the normal and emergency paths feed the same recording and log store, so evidence is preserved.

## The break-glass workflow step by step

1. Detect the failure. An administrator notices that normal sign-in fails, or monitoring reports that the identity provider is unreachable.
2. Declare an emergency. The responder opens an incident record or calls the designated bridge. This creates a timestamp and a reason.
3. Verify the need. A second person confirms that ordinary access is genuinely unavailable. This prevents casual use.
4. Authorize release. Two custodians approve retrieval. In some designs, the approval itself is recorded in the incident system.
5. Retrieve the credential. The custodian obtains the account from an offline safe, a hardware security module, or a separate vault. The retrieval is logged.
6. Perform recovery. The responder signs in from a clean, isolated workstation and fixes the failure. Actions are recorded by whatever logging remains available.
7. Capture evidence. If automatic logging is unavailable, the responder keeps a handwritten or text record of commands and times, then transcribes it when systems recover.
8. Rotate the credential. After the incident, the break-glass credential is changed because it may have been exposed in memory or on screen.
9. Review. The incident team reviews why normal access failed, whether the emergency path worked, and what must change.

> [!note]+ Testing matters
>
> An untested break-glass account is an assumption, not a control. Schedule a quarterly lab exercise that simulates identity provider failure and confirms each step works, including logging and rotation.

## Practical example: a break-glass policy in JSON

The following policy file expresses the rules for a synthetic break-glass account. It is data, not executable code, and it contains no secret.

Purpose: give a reviewer a machine-readable definition of authorization, storage, and review requirements.

Prerequisites: a lab directory and a JSON-aware editor. No installation is needed.

Dependencies and installation: none. The file is plain text in JSON format.

```json
{
  "policy_id": "PAM-BG-LAB-001",
  "account": "lab-breakglass-01@example.invalid",
  "purpose": "Recovery when the normal identity provider is unavailable",
  "custodians": [
    "lab-custodian-a@example.invalid",
    "lab-custodian-b@example.invalid"
  ],
  "approval_rule": "two_custodians",
  "storage": "separate_offline_safe",
  "allowed_workstation": "lab-recovery-ws-01",
  "max_session_minutes": 120,
  "rotation_after_use": true,
  "alert_on_retrieval": "critical",
  "review_cadence_days": 90,
  "last_test": "2026-11-27",
  "next_test_due": "2027-02-25"
}
```

Explanation of the fields. `approval_rule` requires two custodians, which implements separation of duties. `storage` puts the credential outside the normal vault so an identity outage does not block retrieval. `allowed_workstation` restricts use to a known clean machine. `max_session_minutes` bounds the exposure window. `rotation_after_use` forces a new credential after every emergency. `alert_on_retrieval` ensures the security team learns about use immediately. The review cadence and test dates make the control measurable.

Execution. A validation script can load this file and check that `custodians` contains two distinct names and that `next_test_due` is not in the past. Do not store the actual credential in this file.

Expected output format. A validator should print a list of rule violations such as `next_test_due: overdue`. No captured validator output is presented here. This example is NOT_TESTED; treat behaviour as illustrative until you implement and run your own validator.

Error handling. If the file is malformed, a JSON parser will reject it. Treat that as a policy failure rather than ignoring the file. Missing custodian names should block use, not default to single approval.

Security considerations. The policy file itself is not secret, but it reveals where emergency credentials are stored. Limit read access to administrators and auditors. Do not copy it into a public repository.

Limitations. A JSON file cannot enforce behaviour by itself. It describes intent. Enforcement comes from the vault, the gateway, the workstation controls, and the people who follow the incident process.

Testing. Create two synthetic custodians and confirm a validator rejects a policy with only one. Set `next_test_due` to a past date and confirm the validator reports it. Revert to a future date and confirm the finding clears.

## Security analysis

Assets. The break-glass credential, the custodian list, the incident record, and the evidence of use are the assets.

Threats. An attacker may steal the offline credential, coerce a custodian into releasing it, use it silently during a normal incident, or disable logging before using it. A neglected account may be forgotten and left with a weak password. A shared account may be used by someone who never declared an emergency.

Trust boundaries. Boundaries exist between the custodians and the store, between the store and the recovery workstation, and between the workstation and what remains of the logging system. The emergency path crosses these boundaries under stress, which is exactly when mistakes happen.

STRIDE summary. Spoofing is reduced by physical custody and dual authorization. Tampering with the incident record is reduced by append-only storage. Repudiation is reduced by requiring a declared incident and named custodians. Information disclosure is reduced by offline storage and no secrets in notes. Denial of service is the scenario the account exists to survive. Elevation of privilege is bounded by limiting the account's scope and session length.

Residual risks. Offline storage trades convenience for availability and can be physically compromised. Manual logs can be incomplete. The account may still be used by a malicious insider who controls two custodian identities. These risks justify rotation after use and post-incident review.

## Detection and alerting

Every break-glass retrieval should create a critical alert. The alert should include the account name, the custodians who approved, the incident identifier, and the workstation used. If automatic logging is partially unavailable, the gap itself should be recorded. Detection should also look for use of a shared account outside the expected maintenance window, sign-in from an unexpected workstation, and a burst of administrative actions in a short period.

Alerts only help if someone is responsible for them. Assign a named on-call owner for break-glass alerts and define the expected response time. Note `[[25-Command-Auditing]]` covers the command-level side of this detection.

## Common mistakes

Mistake one: leaving break-glass accounts enabled with permanent passwords and no monitoring. This creates a permanent backdoor that nobody watches.

Mistake two: excluding emergency accounts from every control so completely that no record of use exists. Availability is necessary, but invisible use is not acceptable.

Mistake three: using break-glass for routine work because it is faster. This normalizes the exception and destroys the signal value of alerts.

Mistake four: never testing. Systems change, credentials expire, and custodians leave. An untested account often fails during the real incident.

Mistake five: failing to rotate after use. A credential exposed on a recovery workstation should be considered compromised.

## Advanced considerations

Large organizations use several emergency accounts with different scopes, for example one for directory recovery, one for cloud tenant recovery, and one for network device recovery. Each has its own custodians and its own test schedule. This prevents a single account from becoming a universal key.

Some platforms support time-based one-time credentials for emergency access, where the current code depends on the time and a seed held by custodians. This avoids a static password, but it introduces synchronisation and drift concerns; the MFA module of this vault covers code drift in detail. Hardware security modules and offline certificate authorities provide stronger custody for the highest-value accounts.

Emergency access must also be considered in identity governance reviews. An account that exists for emergencies still needs an owner, a purpose, and a periodic review. Note `[[20-Emergency-Access]]` describes the workflow from the requester's point of view, and `[[18-Access-Request-and-Approval]]` places it in the wider request process.

## Background: why emergency accounts became standard

Emergency accounts appeared long before modern PAM products. Early system administrators kept a written password in a safe so that a colleague could recover a machine when the usual operator was unavailable. The practice worked because systems were few and the safe was physically controlled. As environments grew, the written password became a list, then a spreadsheet, then a shared secret in a ticket. Each step made the credential easier to reach and harder to track.

Modern guidance treats emergency access as a designed control rather than an informal habit. The CIS Controls include account management practices that call for identifying and controlling all accounts, including those used for recovery. Microsoft publishes specific guidance for emergency access accounts in its cloud identity service, including the recommendation to keep a small number of such accounts and to exclude them from policies that could lock out every administrator. These sources are listed in the references.

The shift in thinking is important. An emergency account is not an exception to the access model; it is a part of the model with its own rules. It needs an owner, a purpose, a store, an approval process, a test schedule, and a retirement condition. Treating it as a hobby project is what turns a safety mechanism into a persistent backdoor.

## Custody models for emergency credentials

Organizations choose between several custody models. Each has a different balance of speed, security, and evidence.

Physical safe with two locks. Two custodians hold different keys or combinations. Both must be present. This gives strong separation of duties and works when systems are down, but it is slow and requires people to be on site.

Offline hardware token. A hardware security module or specially protected token holds the credential. It is disconnected from the network and connected only during an incident. This reduces remote theft risk while keeping the credential portable.

Separate vault instance. A second vault, independent of the primary identity provider, holds the emergency credential. This is faster than physical custody and still survives an outage of the main vault. It must be maintained and patched like any other system.

Split knowledge. Two or more people each hold part of a credential, and no single person knows the whole value. Reconstruction requires cooperation. This is useful where no hardware is available, but it depends on disciplined behaviour.

Time-locked code. A code generator produces a valid value only at specific times. Custodians hold the seed. This avoids a static password but introduces synchronisation and drift issues, and it fails if clocks differ significantly.

Whichever model is chosen, the same rules apply. Release is approved by two people. The workstation used is known and clean. Use produces a record. The credential is rotated afterward. The path is tested on a schedule.

## Practical example: auditing break-glass usage records

The following Python script reads synthetic usage records and reports emergencies that are missing required evidence. It reads no credentials.

Purpose: verify that every recorded emergency use has an incident identifier, two approvers, and a rotation marker.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the Python standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Check synthetic break-glass usage records for missing evidence."""
import csv
import os
import sys


def check_records(path):
    """Return a list of finding strings for incomplete emergency records."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            account = row.get("account", "unknown")
            if not row.get("incident_id", "").strip():
                findings.append(f"{account}: no incident id")
            approvers = [a.strip() for a in row.get("approvers", "").split("|") if a.strip()]
            if len(set(approvers)) < 2:
                findings.append(f"{account}: fewer than two distinct approvers")
            if row.get("rotated_after_use", "").strip().lower() != "yes":
                findings.append(f"{account}: no rotation marker")
    return findings


def main():
    path = os.environ.get("PAM_BG_RECORDS")
    if not path:
        print("Set PAM_BG_RECORDS to a synthetic CSV path")
        return 2
    findings = check_records(path)
    print(f"Findings: {len(findings)}")
    for finding in findings:
        print(finding)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script reads rows from a comma-separated values file named by the `PAM_BG_RECORDS` environment variable. It checks three pieces of evidence: an incident identifier, at least two distinct approver names separated by the pipe character, and a `yes` value for rotation after use. Distinct approvers matter because repeating one name twice must not satisfy the rule.

Execution. Set the environment variable to a synthetic file and run `python3 bg_audit.py`.

Expected output format. A count of findings followed by one line per finding in the form `account: reason`. Exact counts depend on the input file, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. A malformed file raises a parser error, which should be treated as a control failure in a real program rather than silently skipped.

Security considerations. Store the input file in an access-controlled directory. It contains account names and incident references, which are sensitive even though they contain no secrets. Do not print approver identities in a shared report unless the audience is authorized.

Limitations. The script trusts the records it reads. It cannot verify that the incident actually occurred or that rotation truly happened. A mature system pulls these facts directly from the incident platform, the vault, and the directory.

Testing. Create three synthetic rows: a complete record, one with a single approver repeated twice, and one without rotation. Confirm the script reports two findings. Fix the rows and confirm the count falls to zero.

## A synthetic incident scenario

Consider a lab incident in which the identity provider stops issuing tokens. Normal administrative access depends on that provider, so the gateway cannot authenticate anyone. An engineer declares an emergency in the incident system. Two custodians approve release of `lab-breakglass-01@example.invalid` from a separate offline store. The engineer signs in from `lab-recovery-ws-01`, fixes the provider configuration, and writes a short record of the commands used because automatic logging is degraded. When the provider recovers, the team transcribes the record into the central log, rotates the break-glass credential, and closes the incident.

This scenario shows why the design goals matter. Without a declared incident, there is no timestamp. Without two custodians, one person could release the credential alone. Without an isolated workstation, malware on a normal machine could observe the session. Without rotation, a credential exposed during recovery remains valid. Without a test, the team might discover during the incident that the offline store requires an access permission that was removed months earlier.

The scenario also shows a limitation. Manual records are weaker than automatic ones. A mature program restores automatic logging quickly and treats the gap as a finding in the post-incident review. The goal is not perfect evidence during a total outage; the goal is the best available evidence plus a durable record of the gap.

## Key takeaways

1. Shared accounts break attribution, complicate revocation, spread credentials, and accumulate rights.
2. Route unavoidable shared accounts through a gateway that authenticates the individual.
3. Break-glass accounts are emergency insurance, not daily tools.
4. Require declared incidents, dual authorization, isolated workstations, and loud alerts.
5. Rotate the credential after every use and test the path on a schedule.
6. Record both normal and emergency paths to the same evidence store.

## References

- [Microsoft Learn: Create emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 and AC-6 controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [CISA Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
