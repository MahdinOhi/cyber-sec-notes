---
title: Continuous and Context-Aware Access
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Advanced
tags:
  - identity-and-access-management
  - zero-trust
  - adaptive-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
  - https://pages.nist.gov/800-63-4/sp800-63b.html
---

# Continuous and Context-Aware Access

> [!info]+ Key idea
>
> Context-aware access uses signals such as device state, location, time, and behavior to decide whether to allow access. Continuous access evaluation repeats that decision during a session, so access can be revoked when risk changes.

## Introduction

A login is a snapshot. It captures risk at one moment. If a device becomes non-compliant or a session is hijacked later, a decision made at login is stale. Context-aware access gathers signals at decision time, and continuous evaluation keeps checking during the session.

This note explains the signals, the decision process, and the practical mechanisms. Related notes include [[35-Zero-Trust-Identity-Principles]], [[15-Token-and-Session-Services]], and [[16-Audit-and-Monitoring-Systems]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or tokens in notes or scripts.

## Context Signals

Common signals include:

- User and credential strength, such as whether phishing-resistant multi-factor authentication was used.
- Device compliance, such as encryption, patch level, and management enrollment.
- Location and network, such as expected country or corporate network.
- Time, such as working hours.
- Behavior, such as typical resources accessed and data volume.
- Resource sensitivity, such as whether the target holds regulated data.
- Session age and token age.
- Threat intelligence, such as a known compromised address.

Signals have different reliability. A device compliance report from a trusted management system is stronger than a self-reported claim. See [[04-Device-and-Application-Identity]].

## Risk-Based Decisions

The policy engine combines signals into a decision. Typical outcomes are:

- Allow with normal access.
- Allow with step-up authentication.
- Allow with restricted scope, such as read-only.
- Deny.

NIST SP 800-63-4 defines authenticator assurance levels that can inform step-up decisions. Higher-risk actions require stronger authentication.

## Continuous Access Evaluation

Continuous evaluation revisits the decision during a session. Triggers include:

- A change in device compliance.
- A user marked as high risk.
- A token or session revoked.
- A critical policy change.
- Unusual activity detected in monitoring.

When a trigger fires, the system can require re-authentication, reduce scope, or terminate the session. Continuous Access Evaluation Profile is an emerging standards effort for sharing revocation and risk events between services. Verify current status before relying on a specific draft.

## A Mermaid Diagram of Context-Aware Evaluation

The diagram shows signals feeding a decision and continuous feedback.

```mermaid
flowchart TD
    R["Access request"] --> PEP["Policy enforcement point"]
    PEP --> PDP["Policy decision point"]
    PDP --> S1["Identity and authentication strength"]
    PDP --> S2["Device compliance"]
    PDP --> S3["Location and time"]
    PDP --> S4["Behavior and risk signals"]
    S1 --> DEC["Decision allow step-up or deny"]
    S2 --> DEC
    S3 --> DEC
    S4 --> DEC
    DEC --> PEP
    PEP --> MON["Continuous monitoring"]
    MON --> PDP
```

The decision point gathers multiple signals. Monitoring feeds new signals back into future decisions, which is what makes evaluation continuous.

## Security Analysis

### Assets

Assets include signal sources, policy rules, decision logs, and session state.

### Threats

- Spoofed context signals, such as a fake location.
- Over-reliance on a single signal.
- Alert storms that cause decisions to be ignored.
- Decisions that are not enforced consistently across applications.
- Privacy concerns from collecting behavioral signals.

### Trust Boundaries

Signal sources are trust boundaries. The decision point must trust only authenticated sources. The enforcement point must apply decisions faithfully and immediately.

### Mitigations

- Combine multiple independent signals.
- Validate signal sources.
- Apply decisions consistently at every resource.
- Log decisions with their signals, as described in [[29-Identity-Audit-Trails]].
- Re-evaluate on risk change.
- Minimize collected data to reduce privacy impact.

### Residual Risk

An attacker with a valid credential and compliant device still passes. Behavioral analytics helps detect anomalies but is not perfect.

## Practical Example: Scoring a Context in Python

This example computes a simple risk score from synthetic signals.

### Purpose

To show how signals combine into a decision.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Signals:
    mfa_strong: bool
    device_compliant: bool
    unusual_location: bool

def decision(s: Signals) -> str:
    score = 0
    if not s.mfa_strong:
        score += 40
    if not s.device_compliant:
        score += 40
    if s.unusual_location:
        score += 30
    if score >= 70:
        return "Deny"
    if score >= 30:
        return "StepUp"
    return "Allow"

print(decision(Signals(True, True, False)))
print(decision(Signals(True, True, True)))
```

### Explanation

The function adds risk points for weak signals and maps the total to a decision. An unusual location alone triggers step-up. This is a simplified teaching model.

### Execution and Expected Output Format

Run with `python context.py`. Illustrative output:

```text
Allow
StepUp
```

### Error Handling

Treat missing signals as risk, not as safety.

### Security Considerations

Signals must come from trusted sources. Do not accept self-reported values for high-impact decisions.

### Limitations

Real scoring uses richer models and policy. This example is illustrative.

### Testing

Assert that no strong signals present returns Deny.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Trusting a single signal.
- Accepting self-reported device state.
- Deciding only at login.
- Ignoring privacy when collecting signals.
- Failing to log decisions.

## Summary

Context-aware access uses multiple signals to make per-request decisions. Continuous evaluation repeats those decisions during a session and revokes access when risk changes. Strong signals, trusted sources, consistent enforcement, and thorough logging make the model effective within a Zero Trust architecture.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/topics/cybersecurity-best-practices/zero-trust-maturity-model) — CISA. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
