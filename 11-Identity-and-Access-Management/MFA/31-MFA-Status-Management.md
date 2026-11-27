---
title: MFA Status Management
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - mfa
  - lifecycle
  - credential-state
  - django
  - sql
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MFA Status Management

> [!info]+ Key idea
>
> Every MFA credential has a lifecycle state. Only active credentials may authenticate, and every transition is privileged, logged, and visible to the subscriber.

## Introduction

An MFA system needs more than a Boolean flag saying that a user has MFA. A credential may be pending enrollment, active, suspended after a suspicious event, revoked after loss, or expired after a policy change. Users may hold several credentials at once.

Status management makes those states explicit. It also prevents a dangerous class of bugs: a credential that is still usable after it was revoked, or a pending credential that authenticates before proof of possession.

This note defines a state model, a SQL schema, and Django and Flask implementations. [[25-TOTP-Enrollment-Flow]] covers enrollment, [[19-Secret-Provisioning-and-Storage]] covers secret storage, and [[04-Authentication-Assurance-Levels]] explains the assurance context.

## State Model

Define the following states.

Pending: the credential was created but the user has not proven possession. It cannot authenticate.

Active: the credential has been verified and may authenticate.

Suspended: the credential is temporarily disabled after a suspicious event. It can be reactivated after valid proof.

Revoked: the credential is permanently disabled. It cannot be reactivated and must be re-enrolled.

Expired: the credential exceeded its policy lifetime. It cannot authenticate until renewed.

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Active: proof of possession
  Pending --> Revoked: abandoned or failed limit
  Active --> Suspended: suspicious event
  Suspended --> Active: verified reactivation
  Suspended --> Revoked: timeout or confirmed loss
  Active --> Expired: lifetime reached
  Expired --> Active: renewal proof
  Active --> Revoked: user revokes or device lost
  Revoked --> [*]
```

The diagram shows that suspension is reversible and revocation is not. That distinction matters for support procedures. An agent may suspend a credential while investigating; only a controlled process should revoke and re-enroll it.

## Transition Rules

Every transition has a rule.

Pending to Active requires a valid code or assertion from the new credential. This is proof of possession.

Active to Suspended may follow a suspicious event such as replay detection or a reported lost device. Notify the subscriber.

Suspended to Active requires verified reactivation. Do not reactivate automatically on the next successful password login.

Suspended or Active to Revoked requires an explicit request or a confirmed compromise. Record the reason.

Expired to Active requires renewal proof, which is effectively re-enrollment of the key material.

Pending to Revoked occurs when enrollment attempts are exhausted or abandoned.

## Data Model

A minimal SQL schema follows.

```sql
CREATE TABLE mfa_credential (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    credential_type VARCHAR(32) NOT NULL,
    status VARCHAR(16) NOT NULL DEFAULT 'pending',
    key_ciphertext BYTEA NOT NULL,
    key_version INTEGER NOT NULL,
    algorithm VARCHAR(16) NOT NULL,
    digits SMALLINT NOT NULL,
    period_seconds INTEGER,
    label VARCHAR(64),
    created_at TIMESTAMP NOT NULL,
    activated_at TIMESTAMP,
    suspended_at TIMESTAMP,
    revoked_at TIMESTAMP,
    expires_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES auth_user(id)
);

CREATE INDEX idx_mfa_credential_user_status
    ON mfa_credential (user_id, status);
```

Explanation: `key_ciphertext` holds the encrypted shared key under `key_version`. Parameters are stored per credential so migration is possible. Status timestamps support audit and retention. Expected result is a table that supports efficient lookup of active credentials for a user.

Never place a plaintext key in this table. [[19-Secret-Provisioning-and-Storage]] explains the key hierarchy.

## Django Model and Transition Methods

```python
from django.db import models
from django.utils import timezone

class MFACredential(models.Model):
    STATUS_CHOICES = [
        ("pending", "Pending"),
        ("active", "Active"),
        ("suspended", "Suspended"),
        ("revoked", "Revoked"),
        ("expired", "Expired"),
    ]
    user = models.ForeignKey("auth.User", on_delete=models.CASCADE)
    credential_type = models.CharField(max_length=32)
    status = models.CharField(max_length=16, choices=STATUS_CHOICES, default="pending")
    key_ciphertext = models.BinaryField()
    key_version = models.IntegerField()
    label = models.CharField(max_length=64, blank=True)
    created_at = models.DateTimeField(default=timezone.now)
    activated_at = models.DateTimeField(null=True, blank=True)

    def activate(self) -> None:
        if self.status != "pending":
            raise ValueError("only pending credentials can activate")
        self.status = "active"
        self.activated_at = timezone.now()
        self.save(update_fields=["status", "activated_at"])

    def revoke(self, reason: str) -> None:
        if self.status == "revoked":
            return
        self.status = "revoked"
        self.save(update_fields=["status"])
        audit_transition(self, "revoked", reason)
```

Explanation: transition methods enforce the rules in code. Expected output is updated state and an audit event. Error handling rejects illegal transitions. Security considerations: wrap transitions in transactions and check authorization before calling them. Limitations: the example omits suspension, expiry, and notification.

## Flask Status Checks

An application must consider only active credentials during authentication.

```python
def usable_credentials(user_credentials):
    now = utcnow()
    return [c for c in user_credentials
            if c.status == "active"
            and (c.expires_at is None or c.expires_at > now)]
```

Explanation: the helper filters out pending, suspended, revoked, and expired credentials. Expected output is a list. Security considerations: perform the filter at the verifier, not in a client. Limitations: the example does not check policy for minimum active factors.

## Multiple Credentials and Policy

Users may hold several credentials. The policy defines the minimum number of active factors and the required types.

A common policy requires at least one active credential for MFA users and at least two for privileged roles. A user with one revoked key and no active credential must complete recovery before accessing protected resources.

Check policy at login and during status changes. Revoking the last credential should trigger a notification and a recovery flow rather than silently downgrading the account.

At AAL3, the policy must require a non-exportable key with user verification. A user with only a synced passkey cannot satisfy that policy. [[10-Hardware-Security-Keys]] explains the distinction.

## Device Replacement

Device replacement follows a defined sequence. Bind the new credential in an authenticated session at the required level, prove possession with it, then revoke the old credential. If the old device is lost, revoke it first and use recovery codes to regain access.

Notify the subscriber after each change. Log the credential identifiers involved.

## Audit and Notification

Log every transition with the credential identifier, user, previous state, new state, reason, actor, time, and source address. Do not log the key.

Notify the subscriber after activation, suspension, revocation, and recovery. Notifications are both a user service and a detection mechanism. [[23-Recovery-Code-Theft]] explains why.

Review transitions periodically. A high rate of revocations may indicate device problems or an attack.

## STRIDE Threat Analysis

Spoofing threats include activating a pending credential from a stolen session. Require high assurance for activation.

Tampering threats include direct database edits to set status. Protect the table with access controls and audit changes.

Repudiation threats arise if transitions are not logged. Record the actor and reason.

Information disclosure threats include keys in the status table. Encrypt them.

Denial of service threats include an attacker revoking many credentials. Rate limit user-initiated changes and alert.

Elevation of privilege threats include a suspended credential authenticating. Filter by status at verification.

## Testing

A lab validation plan should assert the following. A pending credential cannot authenticate. Activation requires proof. A suspended credential cannot authenticate. Reactivation requires a defined process. A revoked credential cannot be reactivated. An expired credential cannot authenticate. A user with no active credential cannot reach protected resources. Every transition produces an audit event and a notification. No plaintext key appears in the database.

## Common Mistakes

Using a single Boolean instead of a state model hides important distinctions.

Allowing a pending credential to authenticate defeats proof of possession.

Reactivating a suspended credential automatically ignores the suspicious event.

Revoking the last credential without triggering recovery locks out the user.

Storing parameters globally prevents migration to new algorithms.

## Lifecycle Engineering Deep Dive

Credential status is the control plane of an MFA system. If status is wrong, a revoked factor still authenticates or a pending factor locks out a user. The verification path must consult status on every attempt, not cache it indefinitely.

A model with five states is enough for most systems. Pending, active, suspended, revoked, and expired. Pending means proof of possession has not happened. Active means the credential may authenticate. Suspended means temporarily disabled pending review. Revoked means permanently disabled. Expired means the policy lifetime has passed.

The distinction between suspended and revoked matters operationally. An agent may suspend a credential on a reported loss while investigating. Reactivation requires a verified process. Revocation is final; the user must enroll a new credential. [[24-Weak-Enrollment-and-Recovery]] covers the surrounding workflow.

### Transition Guards

Every transition needs a guard. Pending to active requires proof from the credential itself. Active to suspended requires a suspicious event or a user report. Suspended to active requires verified reactivation, not merely a successful password login. Active or suspended to revoked requires an explicit request or confirmed compromise. Expired to active requires renewal of the key material, which is effectively re-enrollment.

Implement guards as methods on a model, not as direct field updates. A direct database edit bypasses the guard. Protect the table with access controls and audit every change.

Use transactions for compound transitions. Revoking one credential and activating another should be atomic where policy requires a replacement. A partial transition can leave the user with no usable factor.

### Multi-Credential Policy

A user may hold several credentials. Define a minimum active set. A consumer account may need one active credential. A privileged account may need two, at least one device-bound with user verification.

Check the policy at login and after every transition. Revoking the last credential should trigger a recovery flow and a notification, not a silent downgrade. A user with only a synced passkey cannot satisfy AAL3.

Credential labels help users. A label such as "laptop key" or "backup phone" supports self-service management. Do not put secrets in labels.

### Storage Details

Store the encrypted key or public key with the credential. Store the algorithm, digits, period, and key version per credential. Global parameters make migration impossible because all credentials would change at once.

Include timestamps for creation, activation, suspension, revocation, and expiry. They support audit, retention, and user support. A record without timestamps cannot answer when a credential became usable.

Index the table by user and status. The verification path looks up active credentials for a user on every login. A small index keeps that fast.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` begins enrollment. The credential is pending. Verification rejects it. After she submits a valid code, the credential becomes active and can authenticate.

Scenario two: `grace.hopper@example.test` reports a lost key. The agent suspends it. The key cannot authenticate during investigation. Later the user confirms loss, so the agent revokes it and the user enrolls a replacement.

Scenario three: `alan.turing@example.test` has a credential whose policy lifetime has passed. Its status is expired. Verification rejects it until renewal proof is provided.

### Audit and Notification

Log every transition with credential identifier, user, previous state, new state, reason, actor, time, and source address. Do not log keys. Notify the subscriber after activation, suspension, revocation, and expiry where practical.

Review transitions periodically. A high revocation rate may indicate hardware problems or an attack. A high suspension rate may indicate false alarms in the detection rules.

### Testing Checklist

A lab plan should assert the following. A pending credential cannot authenticate. Activation requires proof. A suspended credential cannot authenticate. Reactivation requires a defined process. A revoked credential cannot be reactivated. An expired credential cannot authenticate. A user with no active credential cannot reach protected resources. Every transition produces an audit event and a notification. No plaintext key appears in the database.

## Verifier Integration

The verification path must consult credential status on every attempt. Load only active credentials whose expiry has not passed. A cached list of active credentials is acceptable only if the cache is invalidated on every transition. A stale cache is a security bug because a revoked credential would keep working.

A user may hold multiple credentials. The verifier tries each active credential that matches the submitted authenticator type. For TOTP, a code could come from any active TOTP device, so the verifier checks each device's key and window. The replay marker must be keyed by the specific credential identifier, not only by the user, so a code from one device does not block the same digits from another.

When a credential is suspended, the user should still be able to authenticate with another active credential if policy allows. A single suspicious device should not lock out the user entirely. Offer a clear path to report the device and to recover if no other credential exists.

After a transition, invalidate cached policy decisions. An access token or session created before revocation may still be valid. High-assurance systems track credential identifiers in sessions so they can revoke sessions tied to a compromised credential. [[22-Real-Time-Phishing-Proxies]] explains why session revocation matters after an incident.

## Database Design Details

Use a unique credential identifier that is stable across labels. A user may rename a device, so the label must not be a key. Generate a random identifier or use a database primary key.

Store the key ciphertext as a binary field with a key version. Store the algorithm, digits, period, and digest per credential. A global configuration cannot support phased migration. A credential created under SHA-1 must continue to verify after the service defaults to SHA-256.

Add a `valid_after` timestamp if a newly bound credential should not be usable immediately for sensitive actions. This blocks an attacker who binds a factor from a stolen session and immediately performs a privileged action. Policy can define a waiting period with notification.

Index by user and status. Add an index on expiry for cleanup jobs. Keep the table small by archiving revoked credentials according to retention policy. An archive must remain readable for audit but must not be used by the verification path.

## Transition Authorization

Define who may perform each transition. The user may revoke their own credential from an authenticated high-assurance session. A support agent may suspend on a report but should not reactivate without a verified process. An administrator may revoke after confirmed compromise. A scheduled job may move active credentials to expired when their lifetime ends.

Require the current session AAL to match the sensitivity of the transition. Revoking a credential is less sensitive than adding one, but an attacker who can revoke all factors can cause a denial of service. Treat bulk revocation as a privileged operation with alerting.

Log the actor for every transition. A transition triggered by a job should record the job identity. A transition triggered by a user should record the session identifier.

## Worked Lifecycle with Synthetic Identities

`ada.lovelace@example.test` begins enrollment. A pending credential is created with ciphertext and parameters. She submits a valid code; the credential becomes active and the activation timestamp is set. Six months later a replay alert suspends the credential. She authenticates with a second key and confirms the report, so the suspended credential is revoked. She enrolls a replacement, which becomes active. The old record remains revoked for audit. At no point can a revoked credential authenticate.

`grace.hopper@example.test` has a credential whose policy lifetime passes. A job moves it to expired. She can still authenticate with another key and receives a prompt to renew. If no other key exists, recovery is required.

## Monitoring and Review

Track counts by status and transitions per day. A sudden rise in suspensions may indicate an attack or a buggy client. A rise in revocations may indicate hardware failures. A user with zero active credentials needs immediate outreach.

Review a sample of transitions each month. Confirm that the reason is recorded and that notification was sent. Adjust detection rules if suspensions are routinely false positives.

## Validation Checklist

A lab plan should assert the following. A pending credential cannot authenticate. Activation requires proof. A suspended credential cannot authenticate. Reactivation requires a defined process. A revoked credential cannot be reactivated. An expired credential cannot authenticate. A user with no active credential cannot reach protected resources. Every transition produces an audit event and a notification. A replay marker is keyed by credential, not only by user. No plaintext key appears in the database or logs.

## Final Review Notes

Credential status is the control plane of MFA. Pending, active, suspended, revoked, and expired are the minimum useful states. Only active credentials authenticate. Guarded transitions prevent a pending credential from working and a revoked one from returning.

Store keys and parameters per credential. A global parameter prevents migration. Include a key version and timestamps for each lifecycle event. Index by user and status so the verification path stays fast.

Check policy for the minimum active set at login and after every transition. Revoking the last credential should trigger recovery and notification, not a silent downgrade. A user with only an exportable key cannot satisfy AAL3.

Authorise transitions by role. Users may revoke their own credentials from a strong session. Agents may suspend but not reactivate without verification. Jobs expire credentials by policy. Log the actor for every change.

Test that each state behaves correctly, that no plaintext key is stored, that notifications are sent, and that replay markers are keyed by credential. Review transitions monthly for signs of attack or usability problems.

## Review and Validation Summary

Credential status is the control plane. Pending, active, suspended, revoked, and expired are the minimum states. Only active credentials authenticate. Guarded transitions and audit records prevent a pending or revoked factor from being used.

A release gate should confirm each state's behaviour, the minimum active set policy, keyed replay markers, notification on transitions, and the absence of plaintext keys. Store algorithm, digits, period, digest, and key version per credential so migration is possible.

## Additional Implementation Notes

Consider a credential that is suspended while a user is mid-login. The verification path loads active credentials at the start of the request. If suspension happens during verification, the transaction should re-read status before accepting. A conditional update that requires active status closes the race.

Consider a bulk revocation after a device theft report. Revoke all credentials associated with the device identifier, not only the one named. Log each credential separately so the user can see the scope.

Consider retention of revoked credentials. Keep the record for audit but exclude it from verification queries permanently. An archive table is safer than a status flag alone, because a flag can be changed accidentally.

## Last Review Point

Status is the control plane. Only active credentials authenticate. Guard every transition, store parameters and key versions per credential, check the minimum active set, and audit with notification. A revoked factor must stay revoked and a pending factor must stay unusable until proof arrives.

## Additional Review Material

Consider the case where a credential is revoked while an authentication request is in flight. A conditional update that requires active status prevents a late success. Without it, the user receives a session from a credential that was just revoked. This is a small race with a serious consequence.

Consider the case where a user has a suspended credential and no other factor. Policy should offer a clear recovery path rather than a dead end. Suspension is reversible, so a verified reactivation may be appropriate after review.

Consider the case where a credential expires but the user is mid-session. The session can continue until its own timeout. Expiry affects new authentication, not existing sessions. If the policy requires immediate termination, track credential identifiers in sessions and revoke on transition.

Consider the case where an attacker changes status directly in the database. Access controls and audit records are the defence. Application guards cannot protect against a privileged database write, so monitoring must cover the table itself.

## Closing Summary Extension

A final architectural point: status changes and verification should share one credential store. If they use different tables or caches, a revocation may not reach the verification path immediately. A single source of truth with indexed lookups is the simplest correct design. [[18-OTP-Replay-Prevention]] makes the same argument for consumed markers.

## Final Validation Note

Before closing the review, confirm that a transition can be traced from an audit event back to an actor and a reason. A status change with no recorded reason is difficult to review during an incident. Include the session identifier for user-initiated changes and the job identifier for scheduled changes. This supports the notification requirement and the monthly review process.

## Closing Review Check

Confirm that the credential record identifies the authenticator model where available. Attestation and model information help a later investigation determine whether a device class is compromised. Store the identifier without exposing it to the user interface. [[10-Hardware-Security-Keys]] explains how attestation supports this decision.

## Summary

MFA credentials need an explicit lifecycle: pending, active, suspended, revoked, and expired. Only active credentials authenticate. Define guarded transitions, store encrypted keys and parameters per credential, check policy for the minimum active set, and audit and notify every change. Use Django or Flask with a shared status model. Continue with [[TOTP-Enrollment-Lab]], [[Recovery-Codes-Lab]], and [[29-MFA-Middleware]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [Django documentation: Models](https://docs.djangoproject.com/en/stable/topics/db/models/) — Django Software Foundation. Accessed 2026-11-27.
- [Django documentation: Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/) — Django Software Foundation. Accessed 2026-11-27.
- [Flask documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
