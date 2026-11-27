---
title: Attribute Sources
module: Identity and Access Management
category: ABAC Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - abac
  - attributes
  - policy-information-point
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Attribute Sources

> [!info]+ Key idea
>
> ABAC decisions depend on attribute values from authoritative sources. Directories, identity providers, resource metadata, device management services, and risk engines are common sources. Their integrity, freshness, and availability determine the trustworthiness of every decision.

> [!warning]+ Never trust client-supplied attributes
> >
> A value in a request is a claim until an authoritative source verifies it. A request that says the subject is an administrator is not proof of administrator status.

## Introduction

A policy is only as reliable as the attributes it reads. A decision point can evaluate a perfectly written rule and still produce a wrong answer if an attribute is stale, manipulated, or missing. Attribute sourcing is therefore an architectural concern rather than a detail.

In the XACML model, policy information points retrieve attribute values and add them to the request context. A policy information point may wrap many underlying systems. A subject attribute may come from a directory. A resource attribute may come from the resource itself or a metadata database. An environment attribute may come from an application server or a device management platform. The decision point sees a consistent context regardless of how many systems were involved.

This note examines the common sources, the controls they need, and the failure modes that appear in practice. It also shows how to document a source so that policy authors know what they are relying on.

## Common Sources

Directory services are the classic source of subject attributes. A Lightweight Directory Access Protocol directory or an identity provider stores department, title, manager, group membership, and employment status. These values align well with HR processes and are already authoritative for identity.

Identity providers and token claims are another source. An OpenID Connect ID token or an access token may contain department, roles, or clearance. A resource server can treat validated claims as a short-lived cache of directory data. Validation is essential; a decoded token is not a validated token. The resource server must verify signature, issuer, audience, and time conditions before using claims.

Human resources systems hold employment status, job title, location, and manager. These values change when a person moves. An HR system is often the true source for organizational attributes, with a directory receiving a copy through provisioning.

Resource metadata stores hold object attributes. A document management system may store classification, owner, and department alongside the document. A database may store a sensitivity column on each row. A cloud platform may store tags on a resource.

Device management services hold device attributes such as encryption status, operating system version, and compliance state. These values change as devices update or fall out of compliance. They need short cache lifetimes.

Risk engines compute dynamic environment attributes. A risk score may combine location, behaviour, and threat intelligence. The engine must produce explainable results so that denials can be reviewed.

Application configuration supplies some environment values, such as the current time zone, the allowed network ranges, and the list of privileged operations. These values are policy-adjacent and should be versioned.

## Integrity Controls

Every source that supplies a security-relevant attribute needs integrity controls. Write access must be restricted to a defined administrative service. Changes must be logged with an actor, a timestamp, and a reason. Where possible, values should be signed or stored in a system with strong access control.

A subject attribute that grants access when set to a certain value is a privilege in disguise. Treat the ability to change it as a privileged operation. A user who can change their own department attribute can grant themselves departmental access.

Resource attributes need protection at creation. An object created without a classification should receive a restrictive default. If the creator can set the classification to a low value, they can bypass classification-based policies. Classification changes should require approval.

Device attributes need verification from the device management service rather than self-reporting. A device that claims to be compliant without verification is not trustworthy.

Risk scores need protection against manipulation. The inputs to the score must be trustworthy, and the algorithm should be versioned. An opaque score that changes without explanation produces unpredictable decisions.

## Freshness and Caching

Attribute values change. A cached value that is too old can grant access to a user who has moved departments or deny access to a user whose clearance was raised.

Set a time-to-live appropriate to each attribute. Employment status should be near real time because a terminated user must lose access immediately. Department can tolerate a short delay but should update in the same transaction as the job change. Device posture may change quickly and needs a short lifetime. Classification rarely changes and can be cached longer.

Invalidate caches on change events where the source supports them. A provisioning system that updates a department should emit an event that clears the cached value. Combine event-driven invalidation with a short time-to-live as a safety net.

Include the attribute version or retrieval timestamp in the decision log. When reconstructing a past decision, the responder can see how current the values were.

## Availability and Failure

A decision point that needs five remote attribute sources has five failure dependencies. Design for failure explicitly.

Choose a fail-closed behaviour for missing or unavailable attributes. A deny-biased enforcement point treats Indeterminate as deny. This protects security at the cost of availability.

Reduce dependencies by retrieving only attributes that the applicable policy needs. A well-designed target filters policies first, so the decision point does not fetch every attribute for every request.

Cache non-volatile attributes to reduce load on sources. Use a short lifetime for volatile ones. Monitor source availability and alert on degradation.

Document degraded modes. If a source is unavailable, some systems use a locally cached copy. Define how old that copy may be and when access must be denied outright.

## Attribute Registry

A registry is a catalogue of every attribute used in policy. Each entry should record the name, data type, allowed values, cardinality, authoritative source, owner, update frequency, cache lifetime, and privacy classification.

The registry helps policy authors avoid inventing new names for existing concepts. It helps reviewers understand where a value comes from. It helps incident responders know which system to inspect after a suspicious decision.

The registry should be versioned alongside policies. When a source changes, the registry entry changes. A policy that relies on the old definition can then be identified.

## Example Registry Entry

The JSON below shows a synthetic registry entry. It is illustrative data.

```json
{
  "name": "subject.department",
  "type": "string",
  "allowed_values": ["cardiology", "radiology", "finance", "operations"],
  "cardinality": "single",
  "source": "hr-system/department",
  "owner": "hr-operations",
  "update_frequency": "on-change",
  "cache_ttl_seconds": 60,
  "privacy": "internal",
  "failure_behaviour": "deny"
}
```

The entry makes the attribute auditable. A policy author knows the allowed values, and an operator knows what happens if the source fails.

## Security Analysis

The main threat is attribute poisoning. An attacker who can change a value can alter decisions without touching policy. Protect source write paths and log changes.

A second threat is stale data after role or job changes. Provisioning must update attributes transactionally, and reconciliation must detect drift.

A third threat is token replay. A token may contain attributes that were valid at issuance but not later. Keep token lifetimes short and recheck critical attributes at sensitive operations.

A fourth threat is privacy leakage. A decision log that records every attribute may expose sensitive subject data. Log only what is needed for reconstruction, and protect the log.

## Common Mistakes

A common mistake is treating a client claim as an attribute. Verify first.

Another is caching volatile attributes for too long.

A third is allowing users to set their own classification values on resources.

A fourth is fetching all attributes before selecting policies, which is slow and fragile.

A fifth is operating without a registry, so policy authors invent inconsistent names.

## Summary

> [!important]+ Key points to remember
> >
> Attribute sources must be authoritative, integrity-protected, and fresh. Verify client claims before use. Set cache lifetimes by attribute volatility and fail closed when a source is unavailable. Maintain a registry that documents name, type, source, owner, and failure behaviour.

## Related Notes

- [[13-Subject-and-Object-Attributes]] — the attributes supplied by these sources.
- [[17-ABAC-PDP-PEP-PAP-PIP]] — the information point in the architecture.
- [[16-XACML-Concepts]] — the standard model.
- [[31-Authorization-Unit-Tests]] — testing decisions with synthetic attributes.

## Reconciliation

Reconciliation compares attribute values across systems and reports differences. It is the control that detects drift before it becomes a security problem. A nightly job can compare the department value in the identity provider with the value in the human resources system and flag mismatches. A similar job can check that every resource has a classification value.

Reconciliation reports need an owner and a deadline. A report that nobody reads is not a control. Route mismatches to the authoritative source for correction, and track resolution time. Persistent mismatches indicate a provisioning defect rather than isolated errors.

## Attribute Retirement

Attributes should be retired when no policy uses them. An unused attribute still incurs cost because it must be collected and protected. Worse, a future policy author may assume it is authoritative when it is not. Remove the attribute from the registry, stop collecting it, and confirm that no decision depends on it. Keep historical values in archives if audit rules require them.

## Source Trust Models

Different sources have different trust properties. A directory is authoritative for identity attributes when provisioning controls are strong. A human resources system is authoritative for employment facts. A device management service is authoritative for device posture. A risk engine is authoritative for its own computed score but depends on other inputs.

When two sources can supply the same attribute, choose one as authoritative and treat the other as a cache. Document the precedence. Do not merge values at decision time, because the result depends on which source responds first.

## Integrity of Resource Metadata

Resource attributes are often stored with the resource. A database row may carry a classification column. A document may carry a label in its metadata. An attacker who can edit that metadata can change the classification and gain access. Protect metadata writes with the same care as the resource content.

Automatic processes can weaken this control. An import job that creates resources from a file may set classification from a field in that file. If the file is untrusted, the attacker controls the classification. Validate supplied values against a controlled list and apply a restrictive default when the value is missing.

## Privacy of Retrieved Values

A decision may require attributes that reveal sensitive information. Retrieve only the attributes that the applicable policy needs. A policy that matches on department should not trigger retrieval of medical details. Log which attributes were requested and by which policy so that unnecessary collection is visible.

## Worked Scenario

A synthetic policy requires subject department, object classification, and environment network. The decision point first evaluates policy targets using action and object type, which are part of the request. Only policies that match require the three attributes. The context handler retrieves department from a directory, classification from the document store, and network from the connection. One attribute source is slow, so the decision point uses a cached department value with a lifetime of sixty seconds. The document store is unavailable, so classification is marked unavailable and the decision becomes Indeterminate. The enforcement point denies.

This scenario shows three principles at once. Targets reduce attribute retrieval. Caches are used only for stable values. Missing values deny. A well-designed system behaves exactly this way under failure.


## Designing an Attribute Registry Entry

A registry entry should answer six questions. What is the attribute called? What type is it? What values are allowed? Where does it come from? Who owns it? What happens when it is missing? A valid policy author should be able to answer all six by reading the registry.

The name should follow a consistent pattern such as category.name with lowercase values. The type should be one of a small set: string, integer, boolean, date, or a controlled enumeration. Allowed values should be listed for enumerations. The source should name a system and a specific field, not a vague description.

The owner is accountable for accuracy. If a value is wrong, the owner decides how it is corrected. The failure behaviour should be deny unless there is a documented reason otherwise. These fields turn the registry into an operational control rather than documentation.

## Mapping Sources to Categories

Subject attributes usually come from directories, identity providers, and human resources systems. Object attributes come from resource metadata or catalogues. Action attributes are derived at the enforcement point. Environment attributes come from application hosts, device services, and risk engines.

Mapping helps identify single points of failure. If three subject attributes come from the same directory, an outage there affects all policies that use them. If object attributes come from several stores, failures affect only some resources. Design for graceful behaviour by identifying which attributes are critical to which decisions.

## Attribute Freshness

Freshness is a measure of how old a value may be before it is unsafe. Employment status needs near real time because a terminated user must lose access immediately. Department can tolerate a short delay but should update with the job change. Device posture may change in minutes. Classification rarely changes and can be cached longer.

Set a time-to-live for each attribute based on its freshness requirement. Document the value in the registry. Combine time-based expiry with event-driven invalidation where the source supports it. Measure actual age in decision logs so that a stale cache is visible.

## Monitoring Attribute Quality

A quality monitor checks that required attributes exist, that values fall within allowed sets, and that sources agree where duplicates exist. It should report missing values by subject or object and flag values that are rare or unexpected. A sudden appearance of a new department value may indicate a data error.

Quality reports need an owner and a resolution process. A missing attribute is not a policy problem; it is a data problem. Route it to the source owner and track the fix. Security teams often try to fix data problems in policy, which makes policies complex and hides the real defect.

## Protecting Attribute Transport

Attributes may travel between services. Protect those channels with authentication and encryption. A decision request that carries subject attributes must not be modifiable in transit. A response from an information point must be attributable to that point.

Where messages are logged, avoid recording full sensitive attribute values. A hash or a reference to the source record is often enough for audit. Balance reconstructability against privacy.

## Worked Example of a Failure

A synthetic policy requires subject department, object classification, and environment authentication strength. The department comes from a directory, the classification from a document store, and the authentication strength from the identity provider. The document store is slow, so the team caches classifications for twenty-four hours. A document is reclassified as restricted, but the cached value remains internal for a day. During that day, users who should be denied receive permits.

The fix is not to add a deny rule in policy. The fix is to reduce the cache lifetime or add an invalidation event when classification changes. This example shows why attribute sourcing is a security discipline. Policy correctness cannot compensate for stale data.


## Building an Attribute Source Inventory

An inventory lists every source, the attributes it supplies, its owner, its update mechanism, its freshness requirement, and the policies that depend on it. The last column is especially useful. When a source will be unavailable for maintenance, the team can see exactly which decisions will be affected and can plan accordingly.

Build the inventory from the registry rather than from memory. For each registered attribute, name the system that supplies it and the mechanism that updates it. Note whether updates are event-driven or scheduled. Record the maximum acceptable age. Mark attributes that are critical to a denial decision, because a stale value there is more dangerous than a stale value in a permit-only condition.

## Failure Planning

For each source, decide what happens when it fails. An authoritative directory that is unavailable should produce Indeterminate and deny. A device service that is slow should use a very short cached value and recheck at sensitive actions. A risk engine that fails should deny or require step-up, depending on policy. These behaviours should be written in the inventory and verified by tests.

A common mistake is to treat an empty response as no restriction. An empty attribute bag is not the same as an unrestricted value. The decision point must distinguish between an attribute that is known to have no values and one that could not be retrieved. Both usually lead to deny, but the audit reason differs and helps diagnose the problem.

## Change Management for Sources

A source change is an authorization change. A field rename, a schema change, or a change in allowed values can alter decisions. Route source changes through the same review as policy changes. Run the policy decision table against the new source in staging before publication.

Where a source is shared with other systems, coordinate changes globally. A department value used for email distribution may also be used for authorization. Changing its meaning affects both. Document downstream consumers so that a change is assessed across all of them.

## Summary of Controls

Use authoritative sources. Document every attribute in a registry. Set freshness requirements and enforce them with caches and expiry. Reconcile values across systems. Protect write paths and transport. Keep sensitive values out of logs where possible. Retire unused attributes. Test failure paths. These controls are simple to state and require continuous attention. They are the price of flexible attribute-based decisions.


## Summary of Controls

Use authoritative sources. Document every attribute in a registry. Set freshness requirements and enforce them with caches and expiry. Reconcile values across systems. Protect write paths and transport. Keep sensitive values out of logs where possible. Retire unused attributes. Test failure paths. These controls are simple to state and require continuous attention. They are the price of flexible attribute-based decisions.

An inventory that lists sources, attributes, owners, update mechanisms, freshness requirements, and dependent policies is the central governance artifact. When a source will be unavailable for maintenance, the team can see exactly which decisions will be affected. A source change is an authorization change and should follow the same review path as a policy change.


## Final Checklist for a Source Owner

A source owner should be able to answer the following questions at any time. Which attributes does this system supply? Which policies depend on them? How fresh must each value be? How are updates delivered, and what happens when delivery fails? Who can change a value, and is that change logged? How are values reconciled with other systems? What is the maximum acceptable age, and is it enforced? When does an unused attribute get retired?

These questions turn the registry into an operational tool. A source that cannot answer them is not ready to support security decisions. The remedy is usually not more policy logic. It is a better defined data feed with an owner and a service level.


## Closing Perspective

Attribute sources are part of the authorization system whether or not they are documented as such. A directory field that drives a policy is a security control, and the person who can change it holds power. Treat source governance with the same seriousness as role assignment governance: one authoritative owner, protected writes, logged changes, freshness limits, reconciliation, and regular review.

The most common incident in an attribute-based system is not a policy error. It is a value that was wrong for a period. Build the registry, monitoring, and reconciliation needed to detect that quickly. A policy that is perfect but reads stale data will still produce wrong decisions.


## Final Reminder

Every attribute that influences a decision is a control surface. If an attacker can change it, they can change the decision. Document the source, protect the write path, limit the age of the value, and log changes. The policy engine is only as trustworthy as the facts it receives.


## One Last Practical Point

When a decision is wrong, compare the attributes used with the authoritative values. A policy error is possible, but a data error is more common. Fix the source, not the policy, unless the rule itself is proved wrong. This habit keeps policies small and data trustworthy.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
