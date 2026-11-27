---
title: Discretionary Access Control
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - access-control-model
  - dac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Discretionary Access Control

> [!info]+ Key idea
>
> Discretionary access control lets the owner of an object decide who may access it. It is flexible and familiar, but it lets users pass rights to others, so a central policy cannot easily constrain the flow of data.

## Introduction

Discretionary access control, shortened to DAC, is the model most people meet first. In a DAC system, each object has an owner. The owner can grant or remove access to that object. The word discretionary means the owner has discretion over the grants.

Unix-like file permissions and Windows file security descriptors are DAC systems. When you create a file and change its permissions, you are exercising discretionary control.

> [!note]+ The defining property
>
> In DAC, a subject that holds a grant can often pass that grant to another subject. This property is called transitive access. It is the key difference from mandatory access control in [[11-Mandatory-Access-Control]].

## Core concepts

A DAC system has three main elements.

1. Objects hold data.
2. Subjects access objects.
3. An owner controls the ACL or permission set on each object.

The owner is usually the subject that created the object. Some systems allow ownership to be transferred. The owner can usually grant rights to other subjects or groups.

Rights are commonly read, write, and execute. Some systems add delete, change permissions, and take ownership. The right to change permissions is especially powerful because it lets a holder reshape the ACL.

> [!warning]+ Ownership is a privilege
>
> A subject that can change an object's ACL can grant access to anyone. Treat ownership like an administrative privilege and review it.

## How DAC decisions work

When a subject requests access, the system checks the object's ACL. The subject's identifier and group memberships are compared with entries. If a matching allow entry exists, access is granted. Deny entries usually take precedence.

The diagram shows the decision.

```mermaid
flowchart TD
  A["Subject requests access"] --> B["Resolve subject and group identifiers"]
  B --> C["Load object ACL"]
  C --> D["Check deny entries"]
  D --> E{"Deny match"}
  E -- Yes --> F["Deny"]
  E -- No --> G["Check allow entries"]
  G --> H{"Allow match"}
  H -- Yes --> I["Allow"]
  H -- No --> F
  I --> J["Owner may later change the ACL"]
```

Explanation: the decision uses only the object's ACL and the subject's identifiers. There is no system-wide rule that overrides the owner, unless a separate mandatory layer is present.

## Strengths of DAC

DAC is popular for good reasons.

1. Simple to understand. Owners control their own files.
2. Flexible. New collaborators can be added without an administrator.
3. Supported everywhere. Operating systems, databases, and storage platforms implement it.
4. Low overhead. The ACL is stored with the object and checked locally.
5. Good for collaboration. Workgroups can share resources easily.

For small teams and non-sensitive data, DAC is practical.

## Weaknesses of DAC

The same flexibility creates security problems.

1. Uncontrolled propagation. A user who can read a file may copy it into a new file they own. The copy has a new owner and a new ACL. The original policy no longer follows the data.
2. Trojan horse risk. A program running with a user's rights can change that user's files. If the user can read sensitive data, the program can copy it into a location accessible to others.
3. No central constraint. An owner can grant access that violates company policy.
4. Orphaned grants. When users leave, files they owned may keep stale ACL entries.
5. Coarse conditions. DAC cannot easily express time, location, or purpose.

> [!important]+ DAC cannot enforce a need-to-know policy by itself
>
> If policy says "only the finance team may read salary data", DAC relies on every owner to configure every file correctly. One mistake leaks the data. Mandatory labels or centralized policy are stronger.

## DAC compared with MAC

| Aspect | DAC | MAC |
|---|---|---|
| Who decides access | Object owner | System policy administrator |
| Can users transfer rights | Usually yes | No |
| Granularity | Per object ACL | Per label and clearance |
| Flexibility | High | Low |
| Policy enforcement | Distributed among owners | Central and mandatory |
| Typical example | Unix file modes | SELinux, Bell-LaPadula |

See [[11-Mandatory-Access-Control]] for the label-based model.

## Worked examples

### Unix-like file sharing

Purpose: show a DAC grant in a synthetic lab directory.

Prerequisites: a Linux shell and an isolated lab directory.

Dependencies: standard shell tools.

```bash
# Synthetic users and group in an isolated lab
mkdir -p /srv/dac-lab
printf 'synthetic finance data\n' > /srv/dac-lab/salaries.txt
chgrp finance-team /srv/dac-lab/salaries.txt
chmod 640 /srv/dac-lab/salaries.txt

# Owner grants read to a named user through a POSIX ACL
setfacl -m u:labviewer:r /srv/dac-lab/salaries.txt
getfacl /srv/dac-lab/salaries.txt
```

Explanation: `chgrp` assigns the file to a synthetic group. `chmod 640` gives the owner read and write, group read, and nothing to others. `setfacl` grants read to a named synthetic user. `getfacl` displays the resulting ACL.

Expected output format: a `getfacl` listing with the named user entry and a mask line.

Common errors: using octal mode that removes group read after setting an ACL; granting write when only read is needed.

Security considerations: check the mask, because a restrictive mask can silently reduce the named user's effective rights.

Limitations: the ACL cannot say "read only during business hours".

Testing: in the lab, attempt to read as `labviewer` and confirm success; attempt to write and confirm failure.

### Application-level DAC

Many applications let a record owner share the record. This is DAC in business logic. The owner can add another user as a viewer.

```python
# Synthetic sharing helper, no real credentials
def grant_view(user, document, target_user_id):
    """Only the owner may grant view access to another subject."""
    if document.owner_id != user.pk:
        raise PermissionDenied("only the owner may share")
    if document.tenant_id != user.tenant_id:
        raise PermissionDenied("tenant mismatch")
    document.viewers.add(target_user_id)
```

Explanation: the function checks ownership before adding a viewer. The tenant check prevents cross-tenant sharing.

Expected output: the target user appears in `viewers` for an allowed call. A denied call raises `PermissionDenied`.

Common errors: allowing any reader to grant access; omitting the tenant check.

Security considerations: add an audit event for every grant. Consider expiry for temporary shares.

Limitations: a viewer who can download and re-upload the content creates a new object with a new owner. This is the propagation problem in application form.

Testing: assert that owner, non-owner, and cross-tenant calls produce the expected outcomes.

## Engineering guidance

When using DAC in an application:

1. Keep grants in a central table, not scattered across handlers.
2. Always scope grants by tenant.
3. Log grant, revoke, and ownership changes.
4. Review grants that have no expiry.
5. Consider read-only sharing to reduce propagation.
6. Combine DAC with a mandatory layer for high-sensitivity data.

Use a helper that enforces these rules and unit test it. See [[26-Resource-Ownership-Checks]] and [[30-Authorization-Testing]].

## Detection and monitoring

Signals of DAC abuse include:

- A sudden increase in ACL changes on sensitive objects.
- A user granting access to many objects in a short time.
- Ownership transfers before an account is disabled.
- New world-readable or world-writable objects.

Collect ACL change events in the audit pipeline. Alert on changes to high-value resources. See [[31-Authorization-Audit-Logging]].

## Summary

Discretionary access control gives object owners the power to grant access. It is flexible, supported by operating systems, and easy to use. Its weakness is propagation: data can be copied into new objects with new owners, and one owner's mistake can violate policy. Use DAC for collaboration, but add central policy, tenant checks, audit logging, and mandatory labels where data sensitivity demands it.

## Historical Background

Discretionary access control was the default model for early multi-user operating systems. The owner of a file decided who could read it. This matched the mental model of personal ownership and required little administration.

The model's weakness became clear as networks grew. Data copied into a new file acquired a new owner and a new ACL. The original control did not follow the data. Security researchers used this to demonstrate that DAC cannot enforce a system-wide information flow policy.

## The Propagation Problem

Propagation is the central DAC weakness. A user who may read a file can copy its contents into a file they own. The copy may have broader permissions. The original owner loses control.

This is not a bug in the implementation. It follows from giving owners discretion. A policy that must survive copying needs labels or central rules. Mandatory access control addresses this directly. See [[11-Mandatory-Access-Control]].

> [!warning+] Collaboration tools amplify propagation
>
> A single download and re-upload can create a new object outside the original policy. Combine DAC with data classification and central rules.

## DAC in Application Design

Application-level DAC appears when users can share records. The owner grants access to a peer. This is natural for collaboration but needs guardrails.

Guardrails include tenant checks, expiry on shares, read-only sharing, audit events, and a limit on how far a share can be delegated. Without them, sharing becomes an uncontrolled graph.

## Comparison Summary

| Question | DAC answer |
|---|---|
| Who decides? | The object owner |
| Can rights be transferred? | Usually yes |
| Does policy follow copied data? | No |
| Is it good for collaboration? | Yes |
| Is it good for regulated data? | No |

## Common Mistakes and Misconceptions

Mistake one: assuming a restrictive ACL on one file protects the data. Copies may be open.

Mistake two: giving every user ownership of records they merely edit.

Mistake three: skipping share expiry.

Mistake four: trusting a shared link as a permanent secret. Links leak.

Mistake five: allowing a viewer to re-share without policy checks.

## Review Questions

1. What defines a DAC system?
2. What is transitive access?
3. Why does copying defeat DAC policy?
4. Name three guardrails for application-level sharing.
5. When is DAC appropriate?
6. Why should share links have expiry?

## Additional Practical Example: Temporary Share Helper

```python
# Synthetic share helper with expiry, no real credentials
from datetime import datetime, timedelta, timezone


def create_share(owner, document, viewer_id, hours=24):
    if document.owner_id != owner.pk:
        raise PermissionDenied("only owner may share")
    if document.tenant_id != owner.tenant_id:
        raise PermissionDenied("tenant mismatch")
    expires = datetime.now(timezone.utc) + timedelta(hours=hours)
    return {"document": document.pk, "viewer": viewer_id,
            "expires_at": expires.isoformat()}
```

Explanation: the helper enforces ownership and tenant, then sets an expiry.

Expected output: a share record.

Security considerations: enforce expiry on every access, not only at creation.

Limitations: no re-share control. Add a depth limit if delegation is allowed.

Testing: assert non-owner sharing is denied and expiry is set.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Access Control Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Access_Control_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Linux man page: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [Microsoft Learn: Access control](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [CWE-732: Incorrect Permission Assignment for Critical Resource](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-27.
