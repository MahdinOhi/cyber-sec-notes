---
title: Rule-Based and Relationship-Based Access Control
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - access-control-model
  - rebac
  - relationships
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Rule-Based and Relationship-Based Access Control

> [!info]+ Key idea
>
> Rule-based access control applies explicit conditions to requests. Relationship-based access control, or ReBAC, decides access from the graph of relationships between subjects and objects. ReBAC fits sharing, collaboration, and nested groups.

## Introduction

Two models extend the basic ideas already covered. Rule-based access control uses a set of conditions that produce a decision. Relationship-based access control, shortened to ReBAC, stores relationships such as "alice is a member of team north" and "team north can view document 12". Access is computed by traversing that graph.

ReBAC became popular with large social and collaboration platforms. The Zanzibar system described by Google uses relationship tuples and a consistency model for global authorization. Open-source systems such as SpiceDB and OpenFGA implement similar ideas.

> [!note+] Relationship vocabulary
>
> A relationship tuple has three parts: a subject, a relation, and an object. For example, `(user:alice, member, group:north)` means alice is a member of group north.

## Rule-based access control

Rule-based access control applies rules to requests. A rule has a condition and an outcome. Rules are often combined with deny overrides or ordered evaluation.

A simple rule set might be:

1. Deny all requests outside business hours.
2. Permit owners to read their objects.
3. Permit members of the readers group to read objects in their tenant.
4. Deny everything else.

Rule-based systems overlap with ABAC. The distinction is one of emphasis. ABAC emphasizes attributes and policy languages. Rule-based control emphasizes ordered conditions and explicit outcomes. Many products use both terms for the same feature.

Rule-based control is useful when decisions follow a short list of business conditions. It becomes fragile when the number of rules grows or when relationships drive the decision. That is where ReBAC helps.

## ReBAC concepts

A ReBAC system stores a graph of tuples. The graph has namespaces such as `user`, `group`, `document`, and `folder`. Each namespace defines relations such as `member`, `owner`, `viewer`, and `parent`.

Tuple examples:

```text
(user:alice, member, group:north)
(group:north#member, viewer, document:12)
(user:bob, parent, folder:engineering)
(folder:engineering#viewer, viewer, document:12)
```

Explanation: the first tuple says alice is a member of group north. The second says members of group north can view document 12. This pattern is called a userset or a computed userset: the subject of a tuple is itself a relation.

The engine answers questions such as "is user:alice a viewer of document:12?" by traversing tuples. If alice is a member of group north and group north members are viewers of document 12, the answer is yes.

### Transitive relationships

ReBAC supports transitivity. If folder engineering contains document 12, and a user is a viewer of the folder, the user may view the document. The engine follows parent links.

Transitivity is powerful and dangerous. A broad grant high in a tree can reach many objects. Test the closure of relationships before deployment.

The diagram shows a simple traversal.

```mermaid
flowchart TD
  A["Question: can alice view document 12"] --> B["Find tuples for document 12 viewer relation"]
  B --> C["Tuple: group north member is viewer"]
  C --> D["Find tuples for group north member"]
  D --> E["Tuple: alice is member of group north"]
  E --> F["Answer yes"]
  G["Tuple: folder engineering viewer is viewer"] --> B
  H["Tuple: alice views folder engineering"] --> G
```

Explanation: there may be several paths to the same answer. The engine returns yes if any path exists. Auditing must consider all paths, not only direct grants.

## Consistency

Large ReBAC systems face a consistency challenge. Relationship data is replicated across regions. A write in one region may not be visible immediately in another. Zanzibar describes a consistency model that uses a revision token so a read can see a chosen point in time.

Practical implications:

1. Revocation may not be instant everywhere. Sensitive systems need a strong consistency path.
2. Cached decisions can outlive a relationship change. Keep cache times short for high-risk relations.
3. Audit records should include the revision used for a decision.

> [!warning+] Eventual consistency and revocation
>
> If a user is removed from a group but a cached decision still says they are a member, access continues. Treat revocation paths specially and verify them in tests.

## ReBAC compared with RBAC and ABAC

| Aspect | RBAC | ABAC | ReBAC |
|---|---|---|---|
| Core idea | Role membership | Attribute expression | Relationship graph |
| Sharing with others | Awkward | Possible | Natural |
| Nested groups | Limited | Hard | Natural |
| Fine-grained context | Weak | Strong | Moderate |
| Data model | Role tables | Attribute store | Tuple graph |
| Query cost | Low | Moderate | Higher, path traversal |
| Typical use | Job functions | Conditional policy | Collaboration and folders |

ReBAC and ABAC can be combined. Relationships supply facts that attribute rules consume.

## Advantages and limitations

Advantages:

- Natural model for sharing and team structures.
- Avoids role explosion for per-object sharing.
- Supports nested groups and folder inheritance.
- Central audit of relationships.
- Scales to large object counts with a tuned store.

Limitations:

- Traversal can be expensive.
- Consistency and caching require careful design.
- Hard to explain a denial without showing the graph path.
- Bad data can create unintended access paths.
- Requires a specialized store for large scale.

## Engineering example: a small ReBAC evaluator

Purpose: demonstrate tuple-based evaluation without a specialized database.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: Python standard library.

```python
# Synthetic ReBAC evaluator, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class Tuple:
    subject: str
    relation: str
    object_id: str


TUPLES = {
    Tuple("user:alice", "member", "group:north"),
    Tuple("group:north#member", "viewer", "document:12"),
    Tuple("user:bob", "viewer", "document:12"),
}


def is_viewer(user, object_id, depth=4):
    """Return True when a viewer path exists from user to object."""
    frontier = [user]
    seen = set()
    for _ in range(depth):
        nxt = []
        for node in frontier:
            if node in seen:
                continue
            seen.add(node)
            for t in TUPLES:
                if t.object_id == object_id and t.relation == "viewer":
                    if t.subject == node:
                        return True
                    if t.subject.endswith("#member") and node.startswith("group:"):
                        group = t.subject.split("#")[0]
                        if Tuple(node, "member", group) in TUPLES:
                            return True
                if t.object_id.startswith("group:") and t.relation == "member":
                    if t.subject == node:
                        nxt.append(t.object_id)
        frontier = nxt
    return False
```

Explanation: the evaluator searches for a direct viewer tuple or a group-member path. The `depth` limit prevents infinite traversal. `seen` prevents cycles.

Expected output format: a boolean. `is_viewer("user:alice", "document:12")` returns `True`. `is_viewer("user:carol", "document:12")` returns `False`.

Common errors: removing the cycle guard; increasing depth without performance testing; treating a subject string from a client as trusted.

Security considerations: the tuple store is authoritative. Never accept tuples from a client. Log the path that produced a decision.

Limitations: this toy evaluator does not support folder inheritance, caveats, or revisions. Use a maintained system for production.

Testing: assert the alice and bob cases, a denial for carol, and a cycle case with synthetic tuples.

## Rule-based evaluation with deny overrides

```python
# Synthetic ordered rules with deny precedence, no real credentials
RULES = [
    ("business-hours", lambda ctx: 8 <= ctx["hour"] < 18, "permit"),
    ("owner", lambda ctx: ctx["subject"] == ctx["owner"], "permit"),
    ("archived", lambda ctx: ctx["archived"] is True, "deny"),
]


def evaluate(ctx):
    """Any deny wins; otherwise any permit; otherwise deny."""
    effects = [effect for _, condition, effect in RULES if condition(ctx)]
    if "deny" in effects:
        return "deny"
    if "permit" in effects:
        return "permit"
    return "deny"
```

Explanation: the function collects matching effects. A deny overrides any permit. No match denies. Purpose: show a rule-based evaluator with a clear conflict rule.

Expected output: `permit` or `deny`.

Common errors: returning the first match without a defined ordering; allowing when no rule matches.

Security considerations: the context must be trusted. Add a reason string in production for audit.

Limitations: rules are code, so policy changes need a deployment.

Testing: assert deny wins when both archived and owner rules match. Assert no match denies.

## Summary

Rule-based access control applies ordered conditions with a defined conflict rule. ReBAC computes decisions from a graph of relationship tuples. It fits sharing, nested groups, and folder inheritance. Use deny overrides and closed defaults. Watch consistency and caching, because a stale relationship can keep access alive after revocation. For small cases a simple evaluator is enough. For large graphs use a maintained system with revisions and strong audit.

## Standards and Research Background

Relationship-based access control draws on research into social networks and authorization graphs. Google described Zanzibar, a global authorization system built on relationship tuples with a consistency model. Open-source systems such as SpiceDB and OpenFGA implement similar patterns.

The key insight is that many access rules are naturally statements about relationships. "Members of this team may view that folder" is a relationship, not an attribute or a role.

## Tuple Design

A good tuple namespace is small and stable. Define relations with clear meanings. Common relations include `owner`, `member`, `viewer`, `editor`, and `parent`.

Avoid encoding attributes in relation names. A relation named `viewer-north` mixes a relationship with a tenant attribute. Keep tenant as an attribute or as a separate namespace.

Userset tuples are the powerful part. A tuple whose subject is `group:north#member` means all members of the group hold the relation. This expresses group sharing without listing every user.

## Consistency in Practice

Replicated relationship stores may return stale answers. Use a revision token when a decision must see a specific point in time. Record the revision in the audit event.

Revocation deserves special handling. A removal must reach every replica before it is safe. Treat high-risk relations with a strong consistency read.

## Traversal Costs

A query may follow many paths. Bound traversal depth and prevent cycles. Measure the cost of the most common queries. Add indexes on tuple subjects and objects.

> [!note+] Auditing paths
>
> When a decision is allowed, record which tuple path produced it. Without that, a reviewer cannot explain the result.

## Common Mistakes and Misconceptions

Mistake one: unbounded traversal that loops on cycles.

Mistake two: encoding tenants in relation names.

Mistake three: assuming eventual consistency is safe for revocation.

Mistake four: omitting deny rules. ReBAC systems often support only positive tuples, so an explicit deny layer may be needed.

Mistake five: letting clients write tuples directly.

## Review Questions

1. What are the three parts of a relationship tuple?
2. What is a userset?
3. Why does transitivity need bounds?
4. Why is revocation hard in replicated stores?
5. How would you audit an allowed decision?

## Additional Practical Example: Bounded Traversal

```python
# Synthetic bounded path check, no real credentials
def has_path(start, target, edges, max_depth=4):
    frontier = [start]
    seen = set()
    for _ in range(max_depth):
        nxt = []
        for node in frontier:
            if node in seen:
                continue
            seen.add(node)
            for source, destination in edges:
                if source == node:
                    if destination == target:
                        return True
                    nxt.append(destination)
        frontier = nxt
    return False
```

Explanation: the traversal is bounded and cycle-safe. Purpose: avoid runaway graph walks.

Testing: assert a direct path, a two-hop path, and a denied target.

## References

- [Google Zanzibar paper](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) — Google Research. Accessed 2026-11-27.
- [SpiceDB documentation](https://docs.spicedb.com/) — Authzed. Accessed 2026-11-27.
- [OpenFGA documentation](https://openfga.dev/docs) — OpenFGA. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
