---
title: Action and Environment Attributes
module: Identity and Access Management
category: ABAC Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - attribute-based-access-control
  - environment-attributes
  - context
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Action and Environment Attributes

> [!info]+ Key idea
>
> Action attributes describe what the subject wants to do. Environment attributes describe the context of the request, such as time, location, device posture, and authentication strength. They let a policy change its answer without changing roles or permissions.

> [!note]+ Trust boundary
> >
> Environment values often come from the client. Treat them as claims until the system verifies them. A request that declares a trusted network is not proof of a trusted network.

## Introduction

Subject and object attributes describe the actors and resources in a decision. Action and environment attributes describe the request itself. They are what make ABAC dynamic. A role may say that a user is allowed to read records. An environment attribute can further require that the read happens during working hours from a managed device. No new role is needed when the condition changes.

Action attributes are usually simple. The action name, such as read or export, is the most common. More detailed actions may carry attributes of their own. An export action may include the destination, the number of records, or the format. A payment action may include the amount and currency. Treating these as attributes allows a policy to require approval above a threshold.

Environment attributes are more varied. Time is the classic example. A policy may allow access only between certain hours or only on working days. Network location is another. A policy may require a corporate network or a virtual private network. Device posture is increasingly important. A policy may require that the device is encrypted, patched, and managed. Authentication strength may be represented by an attribute that records whether multi-factor authentication was used recently.

These attributes are also the bridge to Zero Trust. A Zero Trust system evaluates each request with current context rather than trusting a network boundary. The context is expressed as environment attributes. `IAM-Fundamentals/35-Zero-Trust-Identity-Principles.md` covers the broader architecture.

## Action Attributes

The primary action attribute is the operation name. Use a controlled list of operations, and avoid synonyms. If one part of a system uses `view` and another uses `read`, policies must handle both, which creates confusion and gaps.

Action attributes may include parameters. A payment action may carry an amount. A query action may carry a record count. A file action may carry a destination. These parameters support thresholds and destination checks. A policy can permit a refund below a limit and require approval above it.

Action attributes may describe the manner of access. A read may be interactive or part of a bulk export. A write may be a single update or a batch import. Different risks apply, and the policy should be able to distinguish them.

Action attributes should be derived at the enforcement point from the actual operation, not supplied by the caller. If a client can declare an action as read while the server performs a delete, the policy evaluates the wrong request. The enforcement point constructs the action attributes from the real operation it is about to perform.

When several actions are possible in one request, the system should evaluate each separately or construct a request that includes all of them. Ambiguity here can allow a permissive rule to apply to a hidden part of the operation.

## Environment Attributes

Time attributes include the current hour, day of week, and date. Use a trusted clock and a defined time zone. Ambiguous time zones cause policies to behave differently for remote users. Store time in a standard format and convert at the policy boundary.

Network attributes include source address, network zone, and whether the connection arrives through a corporate tunnel. Source addresses can be spoofed in some protocols, so derive this value from the established connection rather than a header that the client supplies.

Device attributes include device identifier, type, operating system version, encryption status, and management status. These values come from a device management service or an endpoint agent. They can become stale if the device is compromised, so combine them with other signals.

Authentication attributes record how the subject proved identity. A value may indicate single-factor, multi-factor, or phishing-resistant authentication. It may also record how recently authentication occurred. This supports step-up policies where a sensitive action requires recent strong authentication.

Risk attributes represent a computed assessment. A risk score may combine location anomalies, unusual access patterns, and threat intelligence. Policies can deny or step up when the score is high. Risk scores are useful but must be explainable, because a user may need to know why access was denied.

Session attributes include the session identifier, creation time, and active role set. They connect ABAC decisions to RBAC state in a hybrid model.

## Trusting Environment Values

Environment attributes are vulnerable because they often originate outside the system. A client can claim to be on a corporate network or to use a managed device. The enforcement point must verify claims against authoritative data.

Source address should be taken from the transport connection, not from a forwarded header unless the system controls the proxy that sets it. A naive header check is a known bypass.

Device posture should come from a management service that verifies the device. A self-reported flag is not sufficient. If a device can set its own managed status, an attacker can do the same.

Authentication strength should come from the authentication service that performed the check. Do not accept a value from the application request. A client can simply claim that multi-factor authentication was used.

Time should come from a synchronized server clock. A client-supplied timestamp can be chosen to satisfy a time window.

The general rule is simple: any attribute that affects a security decision must be produced or verified by a component that the subject cannot control. Where verification is impossible, treat the attribute as advisory and do not use it as the sole basis for a decision.

## Example Policy

The JSON below shows a synthetic policy that uses action and environment attributes. It is illustrative and not executable.

```json
{
  "policy_id": "sensitive-export",
  "target": {
    "action": "export",
    "object_type": "financial_report"
  },
  "rules": [
    {
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.roles contains analyst",
          "environment.authentication_strength == mfa",
          "environment.network == corporate",
          "environment.device_managed == true",
          "action.record_count <= 1000"
        ]
      }
    },
    {
      "effect": "deny",
      "condition": {
        "any_of": [
          "action.destination == external_email",
          "environment.risk_score > 70"
        ]
      }
    }
  ],
  "combining_algorithm": "deny-overrides"
}
```

A synthetic request from an analyst on a managed corporate device with multi-factor authentication and five hundred records permits. The same request to an external email destination denies. A request with a high risk score denies even when every other condition holds.

## Implementation Example

The example below evaluates a subset of the policy in Python. It is a lab model.

```python
def export_allowed(context):
    env = context["environment"]
    action = context["action"]
    subject = context["subject"]
    if "analyst" not in subject.get("roles", []):
        return False, "role missing"
    if env.get("authentication_strength") != "mfa":
        return False, "strong authentication required"
    if env.get("network") != "corporate":
        return False, "network not trusted"
    if not env.get("device_managed", False):
        return False, "device not managed"
    if action.get("record_count", 10**9) > 1000:
        return False, "export too large"
    if action.get("destination") == "external_email":
        return False, "external destination denied"
    if env.get("risk_score", 100) > 70:
        return False, "risk too high"
    return True, "conditions satisfied"
```

Defaults deny. A missing risk score defaults to a high value, and a missing record count defaults to a large value. This pattern prevents a missing attribute from opening access.

Illustrative use:

```python
print(export_allowed({
    "subject": {"roles": ["analyst"]},
    "environment": {"authentication_strength": "mfa",
                    "network": "corporate", "device_managed": True,
                    "risk_score": 20},
    "action": {"record_count": 500, "destination": "internal_store"},
}))
```

The expected output format is a tuple with a boolean and a reason string. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Security Analysis

The main risk is unverified context. A single environment attribute that a client can control can undermine the whole policy. Verify each value at the trust boundary.

A second risk is staleness. Device posture and risk scores change. A cached value may permit access after a device becomes non-compliant. Set short lifetimes and re-evaluate at sensitive operations.

A third risk is time handling. A policy that uses local time without a defined zone may permit access at the wrong moment for remote users. Standardize the representation.

A fourth risk is complexity. Many environment attributes create a large input space that is hard to test. Use decision tables and automated tests.

A fifth risk is over-reliance on risk scores. An opaque score that users cannot challenge leads to incorrect denials and poor trust. Record the factors that contributed.

## Common Mistakes

A common mistake is reading a network location from a client-supplied header. Take it from the connection or a trusted proxy.

Another is accepting a self-reported device status. Use a management service.

A third is omitting a time zone. A value of 11 is meaningless without one.

A fourth is using a permissive default for missing attributes. Default to deny.

A fifth is treating an environment attribute as permanent. Re-evaluate it at each sensitive action.

## Summary

> [!important]+ Key points to remember
> >
> Action attributes describe the operation and its parameters. Environment attributes describe time, network, device, authentication, and risk. Derive them from trusted components, default to deny, and keep them current. They are the main tool for contextual and Zero Trust policies.

## Related Notes

- [[13-Subject-and-Object-Attributes]] — the other two attribute categories.
- [[12-ABAC-Fundamentals]] — the evaluation model.
- [[15-Policy-Rule-and-Condition]] — how conditions use attributes.
- [[18-Attribute-Sources]] — trustworthy sources for attribute values.

## Time and Time Zones

Time-based rules are a frequent source of subtle errors. A policy that checks the hour of the day must define which clock and which time zone. A remote user's local time differs from the server's time. An ambiguous definition can permit access outside the intended window or deny it inside.

Use a single standard representation for environment time, such as a timestamp with an explicit offset. Convert to the policy's chosen zone at the boundary, and record that zone in policy documentation. Store the original timestamp in decision logs so that an investigator can recompute the condition. Avoid local time values without an offset.

Working-day rules add another layer. A policy that allows access only on weekdays needs a definition of holidays and regional variations. Encode that definition in a controlled list rather than in each policy. A policy that duplicates a holiday calendar will drift from the others.

## Network and Location

Network attributes describe where a request originates. A policy may require a corporate network, a virtual private network, or a specific address range. Derive these values from the established connection or a trusted proxy. A client-supplied header is not proof of network location. Where a proxy sets a forwarded header, ensure that only the trusted proxy can set it and that external clients cannot inject their own.

Physical location is sometimes used as an attribute. It may come from a device or from an IP geolocation service. Geolocation is approximate and can be wrong, so treat it as a supporting signal rather than the sole basis for a decision. A policy that denies access from an unexpected country should offer a recovery path for legitimate travellers.

## Device Posture

Device attributes describe the state of the device making the request. Common values include encryption status, operating system version, patch level, management status, and the presence of security software. These values come from a device management service or an endpoint agent.

Posture changes quickly. A device may fall out of compliance after a missed patch. A cached posture value may permit access for too long. Set a short lifetime and re-evaluate at sensitive operations. Where possible, use a signal that the management service can revoke immediately.

Self-reported posture is not acceptable for security decisions. A client that can set its own managed flag can claim compliance. Verify the value with the management service and treat a failed verification as a denial.

## Authentication Strength

Authentication strength records how the subject proved identity. Values may include single-factor, multi-factor, and phishing-resistant authentication. It may also record how recently authentication occurred. This supports step-up policies where a sensitive action requires recent strong authentication.

The value must come from the authentication service that performed the check. A client cannot be trusted to report its own authentication method. The enforcement point should receive the value through a protected channel and include it in the decision context. When a step-up is required, the policy should deny until the extra authentication completes, not permit and ask the user to authenticate afterwards.

## Risk Attributes and Explainability

Risk scores are increasingly used as environment attributes. They support rules such as step-up authentication when the score exceeds a threshold. A risk engine must be explainable. If a user is denied and nobody can say why, trust in the system falls and support staff cannot resolve the case.

Record the inputs that contributed to the score, the version of the scoring logic, and the threshold applied. Keep personally sensitive inputs to a minimum. Review the score distribution periodically to detect bias or drift. A risk attribute is not a fact like a department; it is a computed assessment and needs the same governance as any other model output.

## Action Attributes in Depth

The action name is the simplest action attribute, but it is rarely enough for a nuanced policy. Parameters matter. A payment action may carry an amount and currency. An export action may carry a record count and destination. A query action may carry a filter that determines how much data is returned.

Derive action attributes at the enforcement point from the operation actually being performed. If a client can declare the action, it can declare a harmless action while performing a sensitive one. The enforcement point knows which handler is running and which parameters were supplied, so it is the correct place to construct the action context.

Actions should be atomic. A single request that both updates and exports data should be represented as two actions or as a compound action with a policy that covers both. Ambiguity here allows a permissive rule for one part to cover the whole operation.

## Verification Checklist

Before deploying a policy that uses these attributes, confirm the following. Every value comes from a trusted source. Time has an explicit zone. Network values come from the connection. Device posture comes from a management service. Authentication strength comes from the authentication service. Risk scores are explainable. Action parameters are derived at the enforcement point. Missing values deny. Boundary values are tested.


## Context Construction

The enforcement point builds the request context. It knows which handler is running, which parameters were supplied, and which connection carried the request. This makes it the correct place to derive action and environment attributes. A context built from request headers alone is untrustworthy.

A good context includes only the attributes needed by applicable policies. Extra attributes increase privacy exposure and create dependencies on sources that may fail. Use policy targets to filter first, then retrieve the attributes that the remaining policies require.

Context construction should be uniform. If one handler builds a context with an authentication strength attribute and another omits it, the same policy produces different results. Centralise the construction in middleware or a shared helper and test it.

## Device Trust in Practice

Device trust is often expressed as a boolean such as managed or compliant. A single boolean hides important detail. A device may be managed but out of date. A more useful model includes several attributes: management status, patch level, encryption status, and the time of last compliance check. A policy can then require a combination.

The management service must be able to revoke trust quickly. A device reported stolen should lose its compliant status immediately. A cached value with a long lifetime would continue to permit access. Choose a short lifetime and support explicit revocation events.

## Network Boundaries

Network attributes are useful but not sufficient. A corporate network may contain compromised devices. A policy that permits all requests from that network is weaker than one that also checks device posture and authentication strength. Treat network location as one signal among several.

In a zero trust design, network location no longer grants trust by itself. Every request is evaluated with current context. This is exactly an ABAC decision. The environment attributes carry the context, and the policy decides whether the combination is acceptable.

## Auditing Contextual Decisions

A contextual denial can be confusing to a user. The audit record should say which condition failed, but the client should receive a generic message. For example, a log may record that device posture was non-compliant, while the response says only that access was denied.

Record a hash of the context alongside the decision if full values are too sensitive. This allows an investigator to verify that two decisions used the same inputs without exposing personal data in the log. Record the source of each attribute, because the same name may have different authorities in different systems.

## Testing Contextual Policies

A decision table for a contextual policy should vary one attribute at a time. Start with a case that permits. Then change the hour, the network, the device state, the authentication strength, and the risk score independently. Each change should produce the expected denial. Then combine two failures to confirm that deny still wins.

Add boundary cases. If the time window is eight to eighteen, test at eight, at seventeen, and at eighteen. If the record count limit is one thousand, test at 999, 1000, and 1001. Off-by-one errors in conditions are common and have direct security effects.

## Environment Attributes and Delegation

Delegation can be modelled as an environment attribute that records who granted access and when it expires. A policy may permit a delegate when the delegation issuer is authorised and the expiry has not passed. This avoids creating a permanent role for a temporary need.

The delegation record must be authoritative. A client cannot supply its own delegation. Store it in a service that enforces expiry and logs use. Combine the delegation condition with a role check so that a delegate still has the base authority.

## Monitoring for Context Drift

Context sources change. A device management service may be upgraded and rename an attribute. A risk engine version may change its score range. A policy that assumed the old values may silently deny everything or permit too much.

Monitor decision distributions. A sudden shift in the proportion of permits or denials is a signal to investigate. Compare the attribute values seen in decisions with the expected ranges. Treat context drift as a deployment issue, not a user problem.


## Summary of Good Practice

Action and environment attributes turn a static permission into a contextual decision. To use them well, keep the operation derived from the real handler, keep parameters explicit, and keep context values from trusted sources. Define time zones, validate network values, verify device posture, and record how authentication was performed. Test boundary values and missing values. Treat risk scores as explainable computed values rather than facts.

A policy that uses these attributes should be reviewed with its decision table. The reviewer should see a case for each condition and a case where the condition is absent. This is the practical difference between an attribute-based policy and a hard-coded check: the rules are visible and testable, but only if the team maintains the tests.

## Cross-Domain Note

The broader architecture that uses contextual decisions for every request is covered in `IAM-Fundamentals/35-Zero-Trust-Identity-Principles.md`. Continuous and context-aware access builds directly on the environment attributes described here.


## Summary of Good Practice

Action and environment attributes turn a static permission into a contextual decision. To use them well, keep the operation derived from the real handler, keep parameters explicit, and keep context values from trusted sources. Define time zones, validate network values, verify device posture, and record how authentication was performed. Test boundary values and missing values. Treat risk scores as explainable computed values rather than facts.

A policy that uses these attributes should be reviewed with its decision table. The reviewer should see a case for each condition and a case where the condition is absent. This is the practical difference between an attribute-based policy and a hard-coded check: the rules are visible and testable, but only if the team maintains the tests.

## Cross-Domain Note

The broader architecture that uses contextual decisions for every request is covered in `IAM-Fundamentals/35-Zero-Trust-Identity-Principles.md`. Continuous and context-aware access builds directly on the environment attributes described here.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
