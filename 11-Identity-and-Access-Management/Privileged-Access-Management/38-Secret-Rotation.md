---
title: Secret Rotation
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - rotation
  - secrets
  - reliability
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault documentation
  - AWS documentation
  - NIST
---

# Secret Rotation

> [!info]+ Key idea
>
> Secret rotation replaces a credential on a schedule or after a suspected compromise. The goal is to limit how long a stolen secret remains useful while keeping services running. Safe rotation requires overlap, ordering, and verification at every step.

> [!warning]+ Authorized practice only
>
> All examples use synthetic credentials and local lab services. Never hardcode a real secret in a script or note. Read secrets from environment variables or a vault at runtime.

## Introduction

A secret that never changes is a permanent key. If it leaks today, it still works next year. Rotation limits that window. It also reduces the value of credentials captured through memory theft, logs, or repository leaks, because the captured value expires.

Rotation sounds simple but is operationally delicate. A secret usually has more than one consumer. Change it before the consumers know about it and the application breaks. Change it after only one consumer and the others keep using the old value. Good rotation design handles both problems with overlap and a clear order.

This note describes rotation models, the safe procedure, dynamic secrets, automation, and verification. It complements [[09-Password-Rotation|Password Rotation]] with a focus on general secrets and reliability, and connects to [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]] and [[38-Secret-Rotation|Secret Rotation]] workflows. The hands-on exercise is [[Credential-Rotation-Lab|Credential Rotation Lab]].

## What Should Be Rotated

- Service account passwords and API keys.
- Database credentials.
- TLS private keys and certificates, as part of certificate lifecycle management.
- SSH keys, covered in [[37-SSH-Key-Management|SSH Key Management]].
- Vault tokens and app roles.
- OAuth client secrets.
- Encryption keys, with extra care for data at rest.

Not every secret rotates at the same rate. Short-lived tokens may rotate automatically with every session. Long-lived service credentials may rotate monthly or quarterly. The right rate balances risk against operational cost.

## Rotation Models

### Static Rotation with Overlap

The most common model for static secrets:

1. Create a new secret while the old one remains valid.
2. Deploy the new secret to all consumers.
3. Verify that all consumers use the new secret.
4. Revoke the old secret.

The overlap period is what prevents outages. The risk is that both secrets are valid for a time, so a stolen old secret still works until step four.

### Dual-Credential Rotation

Some systems support two active credentials at once. Consumers can present either. This makes an overlap period unnecessary because the old credential is accepted during the transition. After all consumers switch, the old one is removed.

### Dynamic Secrets

A vault can issue credentials on demand. A dynamic database credential might be valid for minutes or hours and is revoked automatically at the end of its lease. This removes the long-lived secret entirely. The application requests a credential when it needs one. The interesting audit event becomes the request to the vault.

### Automatic Rotation by the Provider

Some cloud services rotate managed credentials automatically. The provider owns the schedule. The consumer still needs to retrieve the current value from a secure store, and the vault or secret manager must stay synchronized.

```mermaid
flowchart TD
  A["Create new secret"] --> B["Old and new both valid"]
  B --> C["Deploy new secret to consumers"]
  C --> D["Verify all consumers use new secret"]
  D --> E["Revoke old secret"]
  E --> F["Confirm old secret fails"]
  B --> G["Risk window: both valid"]
```

The diagram shows the unavoidable trade-off. During the overlap, two credentials work. The goal is to make the overlap as short as practical while still allowing every consumer to switch safely.

## Planning a Rotation

Before rotating, answer these questions:

- Which systems consume this secret? An incomplete list is the main cause of outages.
- Can the system accept two credentials during transition?
- What is the correct order? Usually create new, update consumers, then revoke old.
- How will you verify that a consumer uses the new secret?
- How will you roll back if a consumer fails?
- Who owns each consumer and must approve the change?
- Is the secret stored in more than one place, such as a vault and a configuration file?

Document the answers in a runbook. Test the runbook in a lab before using it in production.

## Implementation Examples

### Example: Rotating a Lab API Key with Overlap in Python

This script models the rotation steps against a local lab service. It uses environment variables for both keys and never prints secret values. It is illustrative and `NOT_TESTED`.

```python
# Purpose: demonstrate ordered secret rotation with overlap.
# Prerequisites: Python 3.11+; a lab service with a rotate endpoint.
# Dependencies: standard library only in this model.
# Security: secrets are read from environment variables and never printed.
import os


def current_secret() -> str:
    value = os.environ.get("LAB_CURRENT_SECRET")
    if not value:
        raise SystemExit("LAB_CURRENT_SECRET is not set")
    return value


def new_secret() -> str:
    value = os.environ.get("LAB_NEW_SECRET")
    if not value:
        raise SystemExit("LAB_NEW_SECRET is not set")
    return value


def step(message: str) -> None:
    print(message)


def rotate() -> None:
    old = current_secret()
    fresh = new_secret()
    if old == fresh:
        raise SystemExit("New secret must differ from current secret")
    step("1. new secret generated and stored (value redacted)")
    step("2. both old and new accepted during overlap")
    step("3. deploy new secret to all consumers")
    step("4. verify each consumer authenticates with new secret")
    step("5. revoke old secret")
    step("6. confirm old secret no longer authenticates")


if __name__ == "__main__":
    rotate()
```

Explanation of the code: the script reads two secrets from environment variables and refuses to proceed if they are identical or missing. It prints the ordered steps without revealing values. Expected output is six numbered lines. Common errors include a missing environment variable, which exits with a message. Limitations: this is a model, not a real client; a production version calls the service's rotation and verification endpoints and checks responses. Code validation: `NOT_TESTED`.

### Example: Verifying a Rotated Credential in PowerShell

This lab snippet checks that a service account's password works after rotation. It never prints the password.

```powershell
# Purpose: verify a rotated lab service account can authenticate.
# Prerequisites: lab domain; RSAT; password supplied at runtime.
# Dependencies: ActiveDirectory PowerShell module.
# Security: reads password from the console as a secure string; no hardcoding.
Import-Module ActiveDirectory
$account = "svc_backup"
$secret = Read-Host "Enter the new lab secret" -AsSecureString
try {
    Get-ADUser -Identity $account -Credential `
        ([pscredential]::new($account, $secret)) -ErrorAction Stop |
        Select-Object SamAccountName, Enabled
} catch {
    Write-Output "Verification failed for $account"
}
```

Explanation: `Read-Host -AsSecureString` collects the secret without echoing it. A `pscredential` object is built in memory. `Get-ADUser` uses it to authenticate. Expected output is the account name and enabled status on success, or a failure message. Common errors include a wrong password or a disabled account. Limitations: this verifies directory authentication, not the application that consumes the secret. Code validation: `NOT_TESTED`.

### Example: Retrieving a Secret at Runtime

The correct pattern is to read a secret when needed, not store it in a file.

```bash
# Purpose: read a lab secret into an environment variable at runtime.
# Prerequisites: a vault CLI configured for a lab identity.
# Dependencies: vault CLI (illustrative).
# Security: the secret is never written to disk or shown in notes.
export LAB_DB_PASSWORD="$(vault kv get -field=password lab/db/backup)"
```

Explanation: the command retrieves one field from a vault path and places it in an environment variable. Expected result: the variable is set for the shell session. Common errors include an unauthorized token or a missing path. Limitations: environment variables are visible to the process and its children, so prefer in-memory retrieval in applications where possible. Code validation: `NOT_TESTED`.

## Rotation Schedules

| Secret type | Suggested cadence | Trigger for immediate rotation |
|---|---|---|
| Service account password | Monthly to quarterly | Suspected compromise, staff change |
| API key | Quarterly | Exposure in code or logs |
| Database credential | Monthly or dynamic | Unusual access |
| SSH key | Annually or on role change | Loss of private key |
| Vault token | Short-lived by design | Any suspicious use |
| TLS private key | Per certificate lifecycle | Key compromise |

These are starting points, not universal rules. Risk, compliance requirements, and operational cost all matter. Dynamic secrets are preferred where supported because they remove the schedule entirely.

## Incident-Driven Rotation

After a leak or suspected theft, the schedule no longer matters. Rotate immediately.

1. Revoke the exposed secret first if immediate revocation is safe.
2. Issue a replacement.
3. Deploy it to all consumers, starting with the most critical.
4. Verify that the old secret fails everywhere.
5. Search logs for use of the old secret.
6. Reduce permissions of the identity, as described in [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]].

> [!warning]+ Revocation can cause outages
>
> If the secret is used by a critical service, immediate revocation can stop it. Balance containment against availability. In a confirmed compromise, containment usually wins; plan the follow-up restoration carefully.

## Automation and Reliability

Automate rotation where possible, but automation must be observable.

- Log every rotation event with actor, secret identifier, and outcome.
- Alert on failed rotations and on skipped schedules.
- Store the rotation state so you know which secret version is current.
- Make rotation idempotent so a retry does not create duplicate secrets.
- Test rollback. A rotation that cannot be rolled back is a reliability risk.

Continuous integration pipelines can rotate secrets for staging environments automatically. Production rotation should require approval and a change window unless the system is designed for automatic rotation.

## Common Mistakes and Misconceptions

- Changing a secret in one place when several systems consume it.
- Revoking the old secret before confirming the new one works.
- Forgetting that a copied key remains valid until explicitly revoked.
- Printing secrets in logs during a rotation script.
- Treating Base64 encoding as protection.
- Rotating on a schedule but never rotating after an incident.
- Assuming a password reset invalidates Kerberos tickets immediately. It may require purging tickets or resetting the relevant account.

## Relationship to Other Controls

Rotation is one part of secret lifecycle management. Retrieval is covered in [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]] and [[08-Credential-Vault-Architecture|Credential Vault Architecture]]. Protection is in [[26-Secrets-Protection|Secrets Protection]]. Password-specific rotation is in [[09-Password-Rotation|Password Rotation]]. SSH key rotation is in [[37-SSH-Key-Management|SSH Key Management]]. Incident response for leaked secrets is in [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]]. The lab is [[Credential-Rotation-Lab|Credential Rotation Lab]].

## Rotation Runbook Template

A runbook turns rotation from a risky ad hoc action into a repeatable procedure. A useful template contains the secret identifier, the owning team, the consumer list, the rotation steps, verification steps, rollback steps, and the approver. Record the time of each step so you can measure how long a rotation takes.

The consumer list is the most important part. An incomplete list causes outages. Build it from discovery: search configuration, code, vault audit logs, and application logs for use of the secret. Ask team owners to confirm. Keep the list updated after every application change.

Verification steps should prove that each consumer uses the new secret, not merely that the application starts. Use a health check that exercises the authenticated path. Record the result for each consumer. Rollback steps should describe how to restore the previous secret temporarily if a consumer fails.

## Consumer Discovery

Discovery combines several sources. Vault audit logs show which identities retrieved a path. Application logs may show which service connected with a credential. Source code and configuration repositories may contain references. Cloud provider logs show which roles assumed a credential. Ask owners as a final check, because undocumented consumers are common.

Classify consumers by criticality. A batch job that runs nightly can tolerate a short pause. A customer-facing API cannot. Schedule rotation for low-impact windows and sequence the update so critical consumers switch first or last according to the risk you can accept.

## Handling Rotation Failures

A rotation can fail in several ways. A consumer may reject the new secret because of a format mismatch. A cached credential may remain in memory after configuration changes. A dependent service may need a restart. A token may have been issued before the change and remain valid.

Handle failures with a pre-agreed rollback. Keep the old secret valid until verification completes. If a consumer fails, restore its connection to the old secret while you diagnose. Do not extend the overlap indefinitely; set a deadline and escalate. After the deadline, revoke the old secret and accept a controlled outage if necessary. Containment sometimes takes priority over availability.

Document each failure and add it to the runbook. Over time, the runbook becomes a reliable record of the system's quirks.

## Dynamic Secrets in Depth

A dynamic secret is created when requested. The vault connects to the target system, creates a temporary account or credential, and returns it with a lease. The lease defines how long the credential is valid. The vault revokes it automatically at the end of the lease or when the consumer releases it.

This model removes several rotation problems. There is no static value to store in configuration. There is no old secret to revoke after a leak. Each consumer receives a distinct credential, which improves attribution. A compromised credential expires quickly.

The cost is application complexity. The consumer must request credentials, handle lease renewal, and re-request when a lease ends. It must also handle a vault outage without falling back to an embedded secret. Test these paths in the lab. Dynamic secrets work best for databases, message brokers, and cloud credentials where the target system supports creation of temporary accounts.

## Rotation for Certificates and Keys

Certificates and keys need rotation too. A TLS certificate has an expiry date. Track expiry dates centrally and start renewal well before the deadline. Private keys should be regenerated when renewed, not reused with a new certificate, unless policy allows otherwise.

SSH keys follow the process in [[37-SSH-Key-Management|SSH Key Management]]: generate, install, verify, remove, delete. Kerberos keys are a special case. Rotating a service account key requires updating the service. Rotating KRBTGT requires the documented double reset with replication in between, as described in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

## Metrics and Compliance

Measure rotation with a few simple indicators. The percentage of secrets with a defined rotation schedule. The percentage rotated on time in the last quarter. The median time from a leak report to rotation. The number of secrets found outside the vault. The number of rotations that required a rollback.

These metrics support compliance. Many frameworks require periodic rotation of authenticators. Keep evidence: rotation logs, approvals, and verification results. Do not claim a control is working without evidence that the rotation completed and consumers continued to function.

## Worked Example: Database Credential Rotation

Imagine a lab reporting service that connects to a database with a static credential stored in a vault. The consumer inventory lists one application host and one scheduled job. The runbook says to create a new database credential, update the vault entry, restart the application, verify a report query, verify the scheduled job, then revoke the old database account.

During the lab, create both credentials in the database. Switch the vault entry to the new one. Restart the application and run the query. Trigger the scheduled job and check its log. Only after both succeed, drop the old database account. Confirm that an attempt to connect with the old credential fails. Record the times and results. This exercise makes the abstract overlap idea concrete.

## Extended Scenarios and Judgements

Consider a rotation where a consumer caches the secret in memory and does not reread configuration until it restarts. If you update the configuration and immediately revoke the old secret, the consumer fails. The fix is to include a restart in the runbook and to verify the authenticated path after the restart. This common pattern is why consumer discovery must record not just where a secret is stored but how a consumer learns about changes.

Consider a secret used by a batch job that runs once a month. A rotation that appears successful for a week may still fail when the job runs. Monitor the job's next execution after rotation, or keep the old secret valid until at least one full cycle completes. Extending the overlap is acceptable when the consumer cannot be tested on demand. Document the reason and the date it will end.

Consider a leak in a public repository. The schedule is irrelevant. Revoke the exposed credential immediately, rotate it, and assume copies exist. Deleting the repository entry is useful for hygiene but is not containment. Search logs for use of the old credential from unexpected sources. Reduce the permissions of the identity so a copy causes less damage.

Consider rotation of a certificate used by many clients. The old certificate must remain trusted until all clients have the new one, which may take weeks. Plan a trust overlap and a removal date. Track which clients still present the old certificate. This is the same overlap principle applied to a different credential type.

When should you accept an outage during rotation? When the secret is confirmed compromised and the chance of continued abuse outweighs the availability cost. Make this decision explicitly and record it. Do not let an indefinite overlap turn a contained incident into a persistent exposure.

Who should approve a rotation? The owner of the consuming service, because they understand the availability impact. The security team should define the deadline. Shared ownership prevents both reckless speed and indefinite delay.

## Measuring a Rotation Program

Track a small set of numbers. The percentage of secrets with a documented owner and schedule. The percentage rotated within the last period. The number of rotations that required a rollback. The median time from exposure detection to revocation. The number of secrets found outside the vault. Review these monthly and investigate any regression.

Keep evidence for compliance. An auditor may ask whether authenticators are rotated as policy requires. A rotation log with timestamps, approvals, and verification results is stronger than a policy document alone.


## Final Review Points

Rotation is a reliability problem as much as a security problem. A rotation that breaks a service will be resisted, and a resisted control will be bypassed. Plan the consumer inventory, the overlap, the verification, and the rollback before you touch a credential. The goal is a repeatable operation, not a heroic fix.

The sequence is short but order matters. Create the new secret, deploy it, verify every consumer, revoke the old secret, and confirm it fails. Each step has a failure mode. Skipping verification causes outages. Skipping revocation leaves a stolen credential working. Extending the overlap indefinitely normalizes exposure.

Dynamic secrets remove most of the sequence. They also introduce a new requirement: the consumer must handle leases and re-request credentials. Test that behavior in the lab, including a vault outage. A consumer that falls back to a hardcoded secret defeats the design.

Measure the program with simple numbers. Coverage of scheduled secrets, on-time rotations, rollbacks, exposure-to-revocation time, and secrets found outside the vault. Review them with service owners so that security and availability are discussed together.


A last practical note about evidence: keep the rotation log even for lab exercises. Record the secret identifier, the time, the approver, and the verification result, but never the secret value. A log that omits the value is both safe and sufficient to prove what happened. When you review a real incident later, this record tells you which credential version was active at each point in time and whether a consumer was switched before the old value was revoked. That timeline is often the difference between a quick conclusion and a long investigation, so treat the log as part of the control rather than as paperwork.

Consider how rotation interacts with incident response one more time. When a credential is known to be exposed, the first decision is whether immediate revocation is safe. In a lab the answer is always yes, because nothing important depends on the service. In production the answer depends on criticality. Document the decision rule in advance so that an operator does not have to invent it during a stressful event. If containment wins, plan the restoration of service as a separate tracked task with an owner. If availability wins, set an explicit deadline for revocation and monitor for misuse of the exposed credential in the meantime. An exposure that is acknowledged but never closed is the worst outcome, because it combines continuing risk with the illusion that the incident is being handled. Keep the timeline in the incident record so that a later review can judge whether the trade-off was reasonable given what was known at the time.

## Summary

Rotation limits how long a stolen secret works. Static rotation requires overlap, ordered deployment, verification, and revocation of the old value. Dynamic secrets from a vault remove the long-lived secret entirely. Plan rotations with a consumer inventory and a runbook, automate with logging and alerting, and rotate immediately after any suspected exposure.

## References

- [HashiCorp Vault documentation: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/secrets) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault documentation: KV secrets engine](https://developer.hashicorp.com/vault/docs/secrets/kv) — HashiCorp. Accessed 2026-11-27.
- [AWS: Rotating AWS access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) — AWS. Accessed 2026-11-27.
- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: IA-5 Authenticator Management](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [Microsoft: Best practices for securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) — Microsoft. Accessed 2026-11-27.
