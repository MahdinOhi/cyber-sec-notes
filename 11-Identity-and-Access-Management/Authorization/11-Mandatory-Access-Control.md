---
title: Mandatory Access Control
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - access-control-model
  - mac
  - labels
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Mandatory Access Control

> [!info]+ Key idea
>
> Mandatory access control lets a central policy decide access using security labels. Users cannot change those labels or pass rights to others. MAC is the model for high-assurance confidentiality and integrity.

## Introduction

Discretionary access control has a fundamental limitation: owners can give access away. Mandatory access control, shortened to MAC, removes that power. A central authority assigns labels to subjects and objects. The system compares labels on every access. No user can override the rule.

MAC is used in military systems, government enclaves, and security-focused operating systems. It also appears in container and virtualization platforms that isolate workloads.

> [!note]+ The defining property
>
> In MAC, the policy is mandatory. Even the owner of an object cannot grant access that the policy forbids. Labels and rules come from an administrator, not from users.

## Labels and clearances

A MAC system assigns a security label to each subject and object. A label typically contains:

- A classification level, such as public, internal, secret, and top secret.
- A set of categories, such as finance, personnel, or project names.

Levels are ordered from least to most sensitive. Categories are unordered sets that implement need to know. A subject can access an object only when its clearance dominates the object's classification and includes the object's categories.

The dominance rule is:

1. The subject level must be greater than or equal to the object level.
2. Every object category must appear in the subject category set.

> [!important]+ Need to know
>
> A high clearance alone is not enough. A subject must also hold the categories attached to the object. This prevents a cleared user from reading every secret in the system.

## Bell-LaPadula model

The Bell-LaPadula model addresses confidentiality. It defines two rules.

- Simple security rule: no read up. A subject may read an object only at or below its clearance.
- Star property: no write down. A subject may write to an object only at or above its clearance.

The second rule prevents a high-clearance subject from copying secret data into a low-classification file. It stops the downward flow of information.

A third property, the strong star property, limits write access to objects at exactly the same level in some formulations.

Bell-LaPadula focuses on confidentiality. It does not directly protect integrity. For that, the model has a companion.

## Biba model

The Biba model addresses integrity. It reverses the direction of the rules.

- Simple integrity rule: no read down. A subject should not read an object of lower integrity.
- Integrity star property: no write up. A subject should not write to an object of higher integrity.

The Biba model prevents low-integrity data from flowing into high-integrity objects. This matters in systems where data trustworthiness is more important than secrecy.

| Model | Goal | Read rule | Write rule |
|---|---|---|---|
| Bell-LaPadula | Confidentiality | No read up | No write down |
| Biba | Integrity | No read down | No write up |

## Decision flow

The diagram shows a simplified label comparison. Real systems add categories and exceptions.

```mermaid
flowchart TD
  A["Subject requests access"] --> B["Load subject label and clearance"]
  B --> C["Load object label"]
  C --> D{"Action is read"}
  D -- Yes --> E{"Subject level at or above object level"}
  E -- No --> F["Deny"]
  E -- Yes --> G{"Subject categories include object categories"}
  G -- No --> F
  G -- Yes --> H["Allow read"]
  D -- No --> I{"Action is write"}
  I -- Yes --> J{"Subject level at or below object level"}
  J -- No --> F
  J -- Yes --> H
```

Explanation: reads require the subject level to dominate the object level. Writes require the reverse for confidentiality. Category checks apply to both. Deny is the default.

## Implementation examples

### SELinux

Security-Enhanced Linux, shortened to SELinux, implements MAC in the Linux kernel. It assigns security contexts to processes and objects. A policy defines which process contexts may access which object contexts.

Purpose: inspect SELinux labels in a lab.

Prerequisites: a Linux system with SELinux enabled, or a lab virtual machine.

Dependencies: SELinux userland tools such as `ls -Z`.

```bash
# Inspect the security context of a synthetic lab file
ls -Z /srv/lab-secret/report.txt
```

Explanation: `ls -Z` prints the SELinux context, including user, role, type, and level. A typical context contains a type such as `samba_share_t` and a level such as `s0:c10`.

Expected output format: one line with the context followed by the file name. The exact output depends on the policy and distribution. Do not treat shown output as captured evidence.

Common errors: assuming DAC mode bits alone determine access. SELinux can deny an access even when DAC allows it.

Security considerations: never disable SELinux to "fix" an application in production. Investigate the denial with audit logs and adjust the policy.

Limitations: SELinux policy authoring is specialized work. Use established policy modules where possible.

### AppArmor

AppArmor is another Linux MAC system. It binds programs to profiles that list allowed file paths and capabilities. It is path-based rather than label-based, which makes it simpler to manage for many applications.

### Mandatory labeling in databases

Some databases support row-level security with labels. A policy function compares the user's clearance with the row label. This brings MAC ideas into application data.

```sql
-- Synthetic row-label check for a lab table
CREATE TABLE labeled_report (
  id BIGINT PRIMARY KEY,
  classification TEXT NOT NULL,
  body TEXT NOT NULL
);

-- Application supplies the subject clearance from a trusted context.
SELECT id, body
FROM labeled_report
WHERE id = %(report_id)s
  AND %(subject_level)s >= CASE classification
        WHEN 'public' THEN 0
        WHEN 'internal' THEN 1
        WHEN 'secret' THEN 2
        WHEN 'top_secret' THEN 3
      END;
```

Purpose: show a label comparison at query time.

Prerequisites: a lab SQL database.

Explanation: the query returns a row only when the subject level meets the row classification. The subject level comes from the server-side security context, never from the request.

Expected output format: zero or one row.

Common errors: taking the level from a client parameter; forgetting category checks.

Security considerations: the mapping from text to number should live in a controlled table or function, not in user input.

Limitations: the example does not model categories. Add a set containment check for need to know.

Testing: insert synthetic rows at each level and assert access with synthetic subject levels.

## Advantages and limitations

Advantages:

- Strong central enforcement. Users cannot override policy.
- Prevents downward data flow in confidentiality models.
- Protects integrity with the Biba rules.
- Supports need to know through categories.
- Provides a basis for high-assurance certification.

Limitations:

- Complex to design and administer.
- Can be difficult to use for everyday collaboration.
- Label assignment errors can block legitimate work.
- Application support varies.
- Overclassification causes workarounds that weaken security.

> [!warning]+ People bypass what cannot be used
>
> If MAC makes normal work impossible, users will find side channels such as screenshots or personal storage. Involve users when designing labels.

## MAC in modern environments

Containers and virtual machines use MAC ideas for isolation. A container runtime applies a profile that limits file and system call access. A hypervisor enforces separation between virtual machines. These controls assume the guest may be compromised and still protect the host and other guests.

Zero Trust architecture shares the principle that access is never granted solely by network position. Policies are explicit and enforced. See [[09-Centralized-vs-Distributed-Authorization]] and `IAM-Fundamentals/` Zero Trust notes.

## Engineering guidance

When a system needs MAC properties:

1. Define labels and a dominance rule before writing policy.
2. Decide whether confidentiality or integrity is primary.
3. Assign labels through an administrative process, not user input.
4. Log every label change.
5. Combine MAC with DAC only where DAC cannot override MAC.
6. Test the matrix of subject levels against object levels.

For most business applications, full MAC is excessive. A simpler approach is centralized attribute-based policy with tenant and classification attributes. See [[13-Attribute-Based-Access-Control]].

## Summary

Mandatory access control enforces a central policy using labels on subjects and objects. Users cannot change labels or transfer rights. Bell-LaPadula protects confidentiality with no read up and no write down. Biba protects integrity with no read down and no write up. Categories add need to know. SELinux and AppArmor apply MAC in operating systems. The model is strong but complex, so use it where the data justifies the cost and test the full label matrix.

## Historical Background

Mandatory access control was formalized for military and government systems where information flow matters more than convenience. The Bell-LaPadula model was developed to express confidentiality rules. The Biba model followed to express integrity rules. Both models are mathematical statements about allowed flows between levels.

Early implementations were bespoke. Later systems such as SELinux brought MAC to general-purpose operating systems. AppArmor offered a path-based alternative. Today, MAC ideas appear in containers, virtualization, and cloud isolation.

## Dominance Rules in Detail

A subject label dominates an object label when its level is at least as high and its category set includes every object category. This is a partial order. Two labels with different categories may be incomparable even when one level is higher.

The star property for confidentiality restricts writes to objects at or above the subject level. This prevents a high subject from writing secret data into a low object. Some systems implement a trusted exception for downgrade, guarded by a formal process.

Biba reverses the inequalities for integrity. A subject should not read lower-integrity data and should not write to higher-integrity data. Systems that need both properties combine the models carefully.

> [!important+] Labels must be immutable by users
>
> If a subject can change its own label or an object's label, MAC collapses into DAC.

## MAC Versus DAC in Practice

| Question | DAC | MAC |
|---|---|---|
| Who sets access? | Owner | Administrator or policy |
| Can a user grant access? | Yes | No |
| Does data flow follow the policy? | No | Yes |
| Operational cost | Low | High |
| Assurance | Limited | Strong |

## Implementation Notes

SELinux decisions combine DAC and MAC. Both must allow an access. A DAC allow does not override a MAC denial. Troubleshooting therefore requires checking both layers.

AppArmor profiles restrict programs by path. A profile can allow read access to specific directories and deny everything else. This confines a compromised process.

Database row labels can implement MAC ideas for application data. The label check belongs in a trusted database function or a server-side query, never in client input.

## Common Mistakes and Misconceptions

Mistake one: disabling MAC to fix an application. Investigate and adjust policy instead.

Mistake two: assigning labels from user input.

Mistake three: overclassifying data so users seek workarounds.

Mistake four: forgetting categories and relying on levels alone.

Mistake five: assuming MAC replaces application authorization. It protects the platform, not business rules.

## Review Questions

1. State the simple security rule and the star property.
2. What does the Biba model protect?
3. What is dominance?
4. Why must labels be immutable by users?
5. How do DAC and MAC combine in SELinux?
6. Why is full MAC excessive for most business applications?

## Additional Practical Example: Label Matrix Test

```python
# Synthetic label matrix test, no real credentials
def can_read(subject_level, subject_categories, obj_level, obj_categories):
    if subject_level < obj_level:
        return False
    return obj_categories.issubset(subject_categories)
```

Explanation: the function applies the dominance rule.

Expected output: a boolean.

Testing: assert a high-level subject with missing categories is denied, and a matching subject is allowed.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-27.
- [AppArmor documentation](https://documentation.suse.com/sles/15-SP5/html/SLES-all/part-apparmor.html) — SUSE. Accessed 2026-11-27.
- [Bell-LaPadula model overview](https://csrc.nist.gov/glossary/term/bell_la_padula_model) — NIST. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Access Control Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Access_Control_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
