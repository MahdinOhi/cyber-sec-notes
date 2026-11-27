---
title: Subject and Object Attributes
module: Identity and Access Management
category: ABAC Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - attribute-based-access-control
  - subject-attributes
  - object-attributes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Subject and Object Attributes

> [!info]+ Key idea
>
> Subject attributes describe who or what requests access. Object attributes describe the resource being accessed. ABAC policies compare the two. Trustworthy attribute values and clear naming are more important than the policy syntax itself.

> [!important]+ Source rule
> >
> An attribute is a claim only when it comes from a trusted source. Values supplied by the requester are not attributes for authorization purposes. They are unverified input.

## Introduction

An attribute is a named property with one or more values. In ABAC, attributes are the facts on which decisions rest. If the facts are wrong, the policy is irrelevant. A policy that says a clinician may read a record in their department produces safe results only if the clinician's department attribute is correct and the record's department attribute is correct.

This note examines the two most important categories: subject attributes and object attributes. The subject is the actor making the request. The object is the resource being acted upon. Together they cover most of the data used in practical policies. Action and environment attributes are covered in [[14-Action-and-Environment-Attributes]].

The design of attributes is a governance activity. An organization must decide which attributes exist, who may set their values, how they are named, and how they are kept current. A policy written against an attribute that nobody maintains will eventually produce wrong decisions. A well-designed attribute scheme is small, consistent, and documented.

## Subject Attributes

A subject may be a person, a service account, a device, or a process acting for a user. Subject attributes describe stable properties of that entity.

Identity attributes include a unique identifier, an account name, and an account type. The identifier must be immutable so that policies and logs remain valid across renames. Account type distinguishes people from services, which is useful when a policy should apply only to human users.

Organizational attributes include department, business unit, cost centre, location, and manager. These are the most commonly used attributes in ABAC because business rules often depend on organizational boundaries. They must be updated when a person moves. A stale department value can grant access to the previous team after the person has left it.

Role attributes represent the roles a subject holds. In a hybrid model, a role may be expressed as a subject attribute so that an ABAC policy can require a role in addition to other conditions. The role values should come from the authoritative assignment store, not from a token that the user can influence.

Clearance and training attributes represent formal status. A clearance level may be compared with an object's classification. A training completion flag may gate access to a sensitive system. These attributes often come from a governance system rather than a directory.

Employment status is a critical attribute. An inactive or terminated user must not receive access even if other attributes match. Add an explicit status check to policies rather than relying on the account being disabled everywhere.

Device attributes may be treated as subject attributes when the subject is a device. Examples include device type, operating system version, encryption status, and management status. Many zero trust policies evaluate these values.

## Object Attributes

Object attributes describe the resource. They may be stored with the resource itself or in a separate metadata service.

Identity attributes include a unique identifier, a resource type, and a name. Use immutable identifiers so that policies survive renames and moves.

Ownership attributes identify the person or team responsible for the object. Ownership supports policies such as "a user may read a document they own" or "a manager may approve requests for their team". Ownership must have a clear source and must be updated when responsibility changes.

Classification attributes describe sensitivity. A label such as public, internal, confidential, or restricted can be compared with a subject's clearance. Classification is most useful when it is assigned consistently at creation and reviewed when content changes.

Organizational attributes on objects include department, project, cost centre, and region. A policy that restricts a clinician to records in their department compares the subject department with the object department. Both sides must use the same vocabulary. A value of `cardiology` on one side and `Cardiology` on the other will not match if comparison is case-sensitive.

Lifecycle attributes include creation date, modification date, retention period, and archive status. These support rules such as "only records created in the last ninety days may be updated". Time-based object attributes are useful for enforcing retention policies.

Derived attributes are computed from other data. A record's effective classification may be the maximum of its own label and the labels of documents it contains. Derivation must be deterministic and documented.

## Attribute Vocabulary and Naming

Consistent naming prevents subtle failures. Use a scheme such as `category.name` with lowercase names and no spaces. Examples include `subject.department`, `object.classification`, and `subject.employment_status`.

Define a data type for every attribute. A clearance level may be an integer or an ordered enumeration. A department is a string from a controlled list. A boolean flag such as `object.restricted` has only two values. Type consistency matters because comparison functions differ. Comparing an integer clearance with a string label produces indeterminate results.

Define the allowed values where possible. A controlled list of departments allows validation at write time. A free-text field allows typos that create access gaps. When new values are needed, add them through a change process.

Define cardinality. Some attributes have one value, such as employment status. Others have several, such as group membership. ABAC implementations model multiple values as a bag, which is an unordered collection that may contain duplicates. Policies must state whether a condition requires any value to match or all values to match.

Document the source of each attribute. A registry that lists the name, type, allowed values, source system, owner, and update frequency is a valuable governance artifact. Without it, policy authors guess where values come from.

## Data Quality

Attribute quality determines policy quality. Several failure modes appear repeatedly.

Stale values are the most common. A user changes department but the attribute remains old for days. During that window the user has access to both departments. Provisioning must update attributes as part of the same transaction as the job change, and a scheduled reconciliation should detect differences.

Conflicting sources occur when two systems claim to hold the same attribute. A directory may say one department and a human resources system another. Choose one authoritative source and ignore the rest. If values must be merged, document the precedence rule.

Missing values produce indeterminate decisions. Define what happens when a required attribute is absent. A deny-biased enforcement point is the safe default.

Inconsistent vocabularies cause silent denial. One system uses `EMEA` and another uses `Europe, Middle East and Africa`. Normalize values at ingestion rather than in policies.

Unverified values are a security risk. A request parameter that supplies a department is not a trustworthy attribute. Never build a decision on values from the requester unless they have been validated against an authoritative source.

## Example Attribute Set

The JSON below shows a synthetic request context. It is illustrative data and not an executable policy.

```json
{
  "subject": {
    "id": "u-6001",
    "department": "cardiology",
    "employment_status": "active",
    "clearance": 3,
    "roles": ["clinician", "researcher"]
  },
  "object": {
    "id": "rec-8821",
    "type": "patient_record",
    "department": "cardiology",
    "classification": 3,
    "restricted": false,
    "owner_id": "u-6001"
  },
  "action": {
    "name": "read"
  },
  "environment": {
    "hour": 11,
    "network": "corporate",
    "authentication_strength": "mfa"
  }
}
```

A policy can require that the subject and object departments match, that the subject is active, that the clearance is at least the classification, and that the object is not restricted. Every value in this example comes from a trusted store in a real deployment.

## Implementation Example

The Python example below evaluates a simple comparison over attribute dictionaries. It is a lab model.

```python
def evaluate(context):
    subject = context["subject"]
    obj = context["object"]
    env = context["environment"]
    if subject.get("employment_status") != "active":
        return False, "subject inactive"
    if subject.get("department") != obj.get("department"):
        return False, "department mismatch"
    if subject.get("clearance", 0) < obj.get("classification", 99):
        return False, "insufficient clearance"
    if obj.get("restricted", True):
        return False, "restricted object"
    if not 8 <= env.get("hour", -1) < 18:
        return False, "outside allowed hours"
    return True, "all conditions satisfied"
```

Defaults are chosen to deny. A missing classification defaults to a high value, and a missing hour defaults to an invalid value. A missing restricted flag defaults to true. These defaults are deliberate and illustrate fail-closed design.

Illustrative use:

```python
print(evaluate({
    "subject": {"employment_status": "active", "department": "cardiology", "clearance": 3},
    "object": {"department": "cardiology", "classification": 2, "restricted": False},
    "environment": {"hour": 11},
}))
```

The expected output format is a tuple with a boolean and a reason string, such as `True all conditions satisfied`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Security Analysis

Subject attributes are a high-value target. Changing a department or clearance value can grant access across a whole class of resources. Protect attribute stores with restricted write privileges and log every change. Treat attribute changes with the same care as role assignments.

Object attributes are equally important. An attacker who can set the classification of a document to a low value can read it with a low clearance. New objects must receive attributes at creation, and the default must be restrictive. An object created without a classification should be treated as restricted.

A third risk is attribute injection through tokens. A token that contains department and clearance values must be signed and validated. A decoded token is not a validated token. Values in a token should be treated as a cache of authoritative data with a short lifetime.

A fourth risk is correlation errors. A policy that matches subject and object departments may accidentally match when both values are empty. Validate that required attributes are present before comparison.

## Common Mistakes

A common mistake is comparing attributes of different types. A numeric clearance against a string label produces indeterminate results. Standardize types.

Another mistake is using free-text values for controlled concepts. Typos produce silent denial, which users work around by asking for broader access.

A third mistake is treating group membership as a stable subject attribute without checking its source. Groups change often and may include unintended members.

A fourth mistake is omitting an explicit status check. A terminated user whose other attributes match may still pass a policy. Always check status.

A fifth mistake is normalizing values inside policies. Do it once at ingestion so that every policy sees the same vocabulary.

## Summary

> [!important]+ Key points to remember
> >
> Subject attributes describe the requester; object attributes describe the resource. Use stable identifiers, controlled vocabularies, documented types, and authoritative sources. Update attributes in the same transaction as the underlying change. Default to deny when values are missing.

## Related Notes

- [[12-ABAC-Fundamentals]] — the overall model.
- [[14-Action-and-Environment-Attributes]] — the remaining attribute categories.
- [[15-Policy-Rule-and-Condition]] — how attributes appear in rules.
- [[18-Attribute-Sources]] — where values come from.

## Attribute Lifecycle

Attributes have a lifecycle similar to roles. They are defined with a name, type, and source. They are populated for new subjects and objects. They are updated when the underlying fact changes. They are reviewed for accuracy. They are retired when no policy uses them. Each stage needs an owner, because an attribute without an owner will eventually become stale.

The most important control is the update path. A department change in the human resources system must propagate to every system that supplies the department attribute. A reconciliation job should compare values across sources and report differences. Without reconciliation, drift accumulates silently and decisions become wrong. Provisioning systems should update attributes in the same transaction as the underlying job change, so that a user never has two departments at once.

Object attributes have a parallel lifecycle. Classification is assigned at creation, may change after review, and must be preserved when an object is copied, exported, or migrated. A copy that loses its classification becomes an unprotected object. Test copy and export operations explicitly to confirm that attributes travel with the data. Retention attributes must be applied at creation so that deletion jobs can find old records.

## Multi-Valued Attributes

Some attributes naturally hold several values. A subject may belong to several groups or hold several roles. A document may carry several labels. XACML models these as bags, which are unordered collections that may contain duplicates. A policy must state how multiple values are handled. A common requirement is that any value matches. Another is that all values match. Choosing the wrong one changes the meaning of the rule.

For example, a policy may permit access when the subject holds any of a list of roles, but deny when any object label is restricted. The first uses existential matching, while the second uses universal checking. Write the intent explicitly in policy documentation and test it with cases where one value matches and another does not. A test with a single value will not reveal an error in multi-valued handling.

## Numeric and Ordered Attributes

Clearance levels and classifications are often represented as numbers or ordered enumerations. A numeric representation makes comparison simple, but it invites errors if the scale is not documented. A value of three means nothing unless everyone agrees on what the scale represents and which direction indicates higher sensitivity. An ordered enumeration with named values is clearer to reviewers, provided the engine can compare them correctly.

Thresholds are another form of numeric attribute. An amount on a payment or a record count on an export can be compared with a limit in a policy. Test thresholds at the boundary. A condition that uses less than instead of less than or equal to changes behaviour at exactly the limit, and the difference matters in financial controls.

## Attribute Privacy

Attributes used for authorization may reveal sensitive information about subjects. A clearance level, a health specialty, or a citizenship value is personal data. Collect only what a policy needs. Limit who can read the attribute store. Avoid placing sensitive values in decision logs unless they are required for audit, and protect the logs accordingly.

A related concern is inference. A user who can query whether someone has a particular attribute may learn something about that person even when the decision is denied. Keep review functions restricted to administrators, and avoid detailed denial messages to ordinary clients.

## Worked Scenario

A synthetic records service uses four subject attributes and three object attributes. The subject attributes are identifier, department, status, and clearance. The object attributes are identifier, department, and classification. A policy permits read access when the departments match, the subject is active, and clearance is at least classification.

A user in cardiology with clearance three reading a cardiology record classified two is permitted. The same user reading a record classified four is denied. A user whose status is inactive is denied regardless of other values. A user in radiology is denied on the cardiology record. Now suppose the user moves from cardiology to radiology, but the attribute update fails. For a period the user can still read cardiology records. Reconciliation detects the mismatch between the directory and the HR system, and provisioning corrects it. This scenario shows why attribute freshness is a security control rather than an operational nicety.

## Review Checklist

A review of subject and object attributes should answer several questions. Is every attribute used by a policy documented in a registry? Does it have a single authoritative source? Is its type consistent everywhere? Are allowed values controlled? Is it updated when the underlying fact changes? Is it protected from unauthorized writes? Is its absence handled by deny? Are sensitive values kept out of logs where possible?

A checklist turns these questions into a repeatable activity. Run it when a new attribute is introduced and again during policy review. A missing answer is a finding to resolve before deployment.


## Sources for Subject Attributes

The directory is the traditional source for subject attributes. It holds identifiers, names, departments, and group memberships. Its strength is that provisioning processes already update it. Its weakness is that it may lag behind the human resources system when people move. Choose the human resources system as authoritative for employment facts and treat the directory as a distribution cache.

An identity provider can supply attributes in tokens. This is convenient because the enforcement point receives them with the authenticated identity. However, a token is a snapshot. An attribute in a token may be hours old. Keep token lifetimes short and recheck attributes at sensitive operations. Validate the token signature, issuer, audience, and time conditions before treating any claim as fact.

Service accounts and workload identities need attributes too. A workload may carry a project identifier, a service name, and an environment label. These attributes allow a policy to distinguish a production workload from a test workload. They must come from the platform that issued the workload identity, not from a configuration file the workload can edit.

## Sources for Object Attributes

Object attributes may live with the object or in a separate catalogue. Storing them with the object keeps them available when the object is moved. Storing them in a catalogue makes them easier to search and review. Many systems use both: a label embedded in the resource and a catalogue entry for reporting. The two must be reconciled.

A document classification label is a typical object attribute. It should be applied at creation and preserved through copies. A database row may have a classification column that the application sets. If the application allows a user to choose the value, the policy can be bypassed. Classification decisions should be made by a governed process or by a classification service, not by the person requesting access.

Ownership attributes deserve special care. An owner may change when a person leaves or a team reorganises. Stale ownership keeps access with the wrong person. Link ownership to a role or team identifier rather than an individual where possible, so that a leaver event does not leave an orphaned owner.

## Attribute Matching and Comparison

Policies compare attributes using functions. Equality is the most common. Numeric comparison supports thresholds. String functions support prefix and suffix rules, though these should be used carefully because they can match unintended values. Set functions support group membership checks.

Case sensitivity is a frequent source of silent denial. A value of `Cardiology` in one system and `cardiology` in another will not match under a case-sensitive comparison. Normalise values at ingestion and define the canonical form in the registry. Do not attempt to fix inconsistent values inside every policy; fix them once at the source.

Missing values should be handled explicitly. A policy that reads an attribute that does not exist produces Indeterminate. The enforcement point should deny. If a value is genuinely optional, the policy should say what happens when it is absent rather than relying on engine defaults.

## Governance of Attribute Changes

Every attribute change should be treated as a change to authorization state. Require an actor, a reason, and a timestamp. The human resources system that changes a department is as security-relevant as the administrative tool that assigns a role. Protect its write path and review changes.

A change that affects many subjects should be flagged. Moving a department value for an entire team changes access for everyone in that team. A policy owner should be notified and given a chance to confirm. This is the same impact analysis that role definition changes receive.

## Common Design Failures

One failure is inventing an attribute for each new requirement without checking whether an existing attribute already covers it. The result is a registry full of near-duplicates. Search the registry before adding a name.

Another is using a free-text attribute for a controlled concept. Allow values from a controlled list and validate at write time. A typo in a department value denies access to a legitimate user, which then leads to an exception that weakens the control.

A third is deriving an attribute in the policy from another attribute with an undocumented rule. Derivation belongs in a documented service, not in each policy. A derived value must be stable and testable.

A fourth is failing to test multi-valued attributes. A policy that checks whether any group matches behaves differently from one that checks whether all groups match. Test both cases explicitly.

## Review Questions Expanded

When reviewing a subject or object attribute, ask where the value came from and how old it is. Ask who can change it and whether that change is logged. Ask what happens when it is missing. Ask whether its type and allowed values are documented. Ask whether it appears in decision logs and whether that is appropriate. These five questions cover the majority of attribute-related incidents.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
