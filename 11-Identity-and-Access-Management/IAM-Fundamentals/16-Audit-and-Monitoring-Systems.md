---
title: Audit and Monitoring Systems
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - audit
  - monitoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-137/final
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
---

# Audit and Monitoring Systems

> [!info]+ Key idea
>
> Audit systems record identity events so organizations can reconstruct what happened. Monitoring systems analyze those events to detect suspicious behavior. Together they provide accountability and detection across the identity architecture.

## Introduction

An identity architecture makes many decisions. It creates accounts, authenticates users, issues tokens, evaluates policy, and grants access. Without records, none of this is visible after the fact. Audit systems capture the events. Monitoring systems look for patterns that indicate misuse.

This note explains what identity events should be recorded, how audit trails are protected, and how monitoring supports detection and response. Related notes include [[29-Identity-Audit-Trails]], [[09-Enterprise-IAM-Architecture]], and [[25-Access-Review-and-Certification]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, tokens, or personal data in notes or scripts.

## What Is an Identity Audit Event

An identity audit event is a record of an action that affects identity or access. Useful events include:

- Account creation, modification, suspension, and deletion.
- Credential enrollment, reset, and revocation.
- Authentication success and failure.
- Multi-factor authentication challenges and results.
- Token issuance, refresh, and revocation.
- Policy changes and access decisions.
- Group membership and entitlement changes.
- Privileged session activity.

Each event should include a timestamp, the actor, the action, the target, the source address, and the result. Time should be synchronized across systems so events can be correlated.

## Audit Trail Requirements

A trustworthy audit trail has several properties.

- Completeness. All relevant events are recorded.
- Integrity. Records cannot be altered without detection.
- Immutability. Records are append-only and retained for the required period.
- Attribution. Each event identifies the actor.
- Timeliness. Events are recorded close to when they happen.
- Protection. Access to logs is restricted and logged.

Audit logs are themselves sensitive because they describe people and access. They must be protected with encryption and least privilege.

## Monitoring and Detection

Monitoring systems analyze audit data. Common techniques include:

- Rule-based alerts, such as a failed login count threshold.
- Behavioral analytics, such as a user signing in from an unusual location.
- Correlation across systems, such as a privilege change followed by unusual access.
- Risk scoring that combines multiple signals.

NIST Special Publication 800-207 describes Zero Trust and emphasizes continuous monitoring and evaluation. Identity is a central signal in that model, as described in [[35-Zero-Trust-Identity-Principles]].

## A Mermaid Diagram of Audit and Monitoring

The diagram shows how events flow from identity components to detection.

```mermaid
flowchart TD
    IDP["Identity provider events"] --> LOG["Central audit log"]
    PV["Provisioning events"] --> LOG
    PEP["Enforcement point events"] --> LOG
    VAULT["Vault and secret events"] --> LOG
    LOG --> MON["Monitoring and correlation"]
    MON --> ALERT["Alerts"]
    ALERT --> IR["Incident response"]
    LOG --> REVIEW["Periodic access review"]
```

All components feed a central log. Monitoring produces alerts that trigger incident response. The same log supports periodic access review and certification, described in [[25-Access-Review-and-Certification]].

## Security Analysis

### Assets

Assets include log data, monitoring rules, and alert configurations.

### Threats

- Log tampering to hide attacker activity.
- Gaps in log coverage that leave blind spots.
- Alert fatigue that causes real alerts to be ignored.
- Leakage of sensitive data into logs, such as tokens or personal data.
- Log volume that overwhelms storage.

### Trust Boundaries

The connection between an identity component and the log is a trust boundary. Logs should be shipped over authenticated, encrypted channels to a system that the component cannot modify.

### Mitigations

- Use append-only or write-once storage for logs.
- Synchronize clocks with a trusted time source.
- Never log credentials, tokens, or secrets.
- Define alert thresholds carefully and tune them.
- Retain logs according to policy and legal requirements.
- Review access to log data. See [[29-Identity-Audit-Trails]].

### Residual Risk

Sophisticated attackers may avoid triggering known rules. Behavioral analytics and threat intelligence help but are not perfect.

## Practical Example: Parsing a Synthetic Audit Event in Python

This example validates and summarizes a synthetic identity audit event.

### Purpose

To show the fields that should be present for a useful audit record.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
import json

# Synthetic event only. No real identity data appears here.
raw = json.dumps({
    "actor": "user-6001",
    "action": "credential.reset",
    "target": "user-6001",
    "result": "success",
})

required = {"actor", "action", "target", "result"}

def valid_event(event: dict) -> bool:
    return required.issubset(event)

event = json.loads(raw)
print(valid_event(event))
print(event["action"])
```

### Explanation

The function checks that the required fields are present. A real pipeline also validates timestamp and source address. The synthetic event contains no secret values.

### Execution and Expected Output Format

Run with `python audit.py`. Illustrative output:

```text
True
credential.reset
```

### Error Handling

Quarantine events that fail validation instead of dropping them silently.

### Security Considerations

Ensure that no token, password, or recovery code is ever written to a log field.

### Limitations

This example checks only field presence. Real validation checks types, ranges, and source trust.

### Testing

Assert that an event missing the result field returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Logging tokens or credentials during debugging.
- Allowing administrators to delete their own audit records.
- Failing to synchronize time across systems.
- Ignoring failed authentication events.
- Building alerts without tuning them.

## Summary

Audit systems record identity events and monitoring systems detect suspicious patterns. Useful events capture actor, action, target, and result with reliable timestamps. Audit trails must be complete, immutable, and protected. Monitoring turns those records into alerts that support incident response and access review.

## References

- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
