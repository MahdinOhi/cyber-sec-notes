---
title: Attribute Based Access Control
aliases:
  - ABAC
  - Attribute Based Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Attribute Based Access Control

> [!info]+ Key idea
>
> Attribute based access control makes a decision by evaluating rules over attributes of the subject, the object, the action, and the environment. Instead of listing every user and file, it asks whether the properties of a request satisfy a policy.

## Introduction and purpose

Role based access control works well when jobs are stable and permissions fit a small set of roles. It struggles when decisions depend on context. A rule such as "allow access to salary records only from a managed device, during working hours, and only for the employee's own department" is awkward to express with roles alone. Attribute based access control (ABAC) is designed for this. It evaluates properties at decision time.

An ABAC system gathers attributes, applies rules, and returns allow or deny. The attributes may come from a directory, a token, a label, or the current environment. Because rules can combine many attributes, ABAC can express fine grained policies that would require hundreds of roles. The cost is complexity: a wrong attribute value or a subtle rule interaction can produce unexpected results.

> [!note]+ ABAC and policy engines
>
> ABAC is often implemented by a policy engine that receives a request with attributes and evaluates rules. The engine may run locally or as a network service. The enforcement point is still in the operating system or application. See [[Authorization]].

## Depth level 1: fundamentals

### The four attribute categories

ABAC usually groups attributes into four categories: subject attributes such as department and clearance, object attributes such as classification and owner, action attributes such as read or write, and environment attributes such as time, location, and device state. A rule is a logical expression over these values.

### Policy rules

A rule might be written as: allow read if subject.department equals object.department and environment.device_managed is true. Another rule might deny all access when object.classification is secret and subject.clearance is below secret. Rules can be combined with allow overrides or deny overrides. The resolution rule must be documented because it changes outcomes. See [[Permissions-and-Policies]].

### Why attributes help

Attributes replace a long list of explicit grants with a short rule that generalises. Adding a new employee with the correct department attribute immediately grants the right, with no permission edit. Removing the attribute removes the right. This is valuable in large, changing organisations.

## Depth level 2: technical internals

### The ABAC decision pipeline

A request arrives with an identity. The enforcement point collects attributes from several sources: a directory for user properties, object metadata for classification, and local sensors for device state. These are assembled into a request object, often in a structured format. The policy engine evaluates the rules against the request and returns a decision, sometimes with obligations such as log the access or require reauthentication. The enforcement point applies the decision.

```mermaid
flowchart TD
    A["Access request arrives"] --> B["Collect subject attributes"]
    B --> C["Collect object attributes"]
    C --> D["Collect action and environment attributes"]
    D --> E["Send request to policy engine"]
    E --> F["Evaluate rules and conflict resolution"]
    F --> G{"Decision"}
    G -->|Permit| H["Allow with any obligations"]
    G -->|Deny| I["Deny and record event"]
```

The engine does not enforce anything itself. It returns a decision to the enforcement point, which holds the authority over the object. This separation lets one policy serve many applications.

### ABAC in operating systems

Operating systems do not usually offer a full ABAC engine, but they contain ABAC-like checks. Windows mandatory integrity control compares the integrity level of the subject token with the level on the object, which is a rule over two attributes. SELinux type enforcement compares the type of a process with the type of an object and the requested operation, which is a rule over three attributes. Both are mandatory because the subject cannot change the attributes. See [[Windows-Mandatory-Integrity-Control]] and [[SELinux-Policy]].

### Attribute sources and freshness

Attributes are only useful if they are current. A token captures group membership at logon, which is a snapshot. A directory lookup can be fresher but adds network dependence. Systems must decide what happens when an attribute source is unavailable. Fail closed protects security but interrupts work; fail open keeps work moving but may grant access on stale data. Document the choice.

## Depth level 3: security analysis

### Attribute tampering

If a subject can change its own attributes, the policy is meaningless. Attributes must be signed or collected from trusted sources. In distributed systems, attributes travel in signed tokens; the enforcement point must validate the signature and the issuer before trusting them. A common error is accepting attributes supplied by the client itself. See `11-Identity-and-Access-Management/` in this vault.

### Rule complexity and conflicts

A policy with hundreds of rules can contain contradictions. Deny rules and allow rules may both match. The resolution rule determines the outcome, and a mistaken assumption here causes real breaches. Test policies with a matrix of representative requests and record the expected decision for each. Automated testing is essential because human review does not scale to thousands of combinations.

### Stale attributes

Device posture and location change during a session. A policy that checks these values only at logon may grant access after the device becomes non-compliant. Continuous evaluation addresses this, but it adds cost and availability concerns. Choose the evaluation frequency based on the sensitivity of the resource.

### Detection

Log the decision together with the attributes that produced it. Without the attributes, an analyst cannot tell why access was granted. Protect the log because it may contain sensitive attribute values. Alert on decisions that used an unusual rule or an unexpected attribute value. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

The following examples use Linux tools to approximate ABAC decisions in a lab script. They are illustrative and read-only.

### A Bash attribute check

```bash
#!/usr/bin/env bash
# Allow a lab action only if the user is in the auditors group
# and the current hour is between 8 and 17.

user="$(whoami)"
hour="$(date +%H)"

if id -nG "$user" | grep -qw auditors && [ "$hour" -ge 08 ] && [ "$hour" -le 17 ]; then
    echo "permit"
else
    echo "deny"
fi
```

- `whoami` supplies the subject attribute.
- `date +%H` supplies an environment attribute: the hour in 24 hour form.
- `id -nG "$user"` lists group names. `grep -qw auditors` searches quietly for the whole word auditors.
- The `[ ... ]` tests compare the hour numerically with `-ge` and `-le`.
- The logical `&&` requires all conditions, which is an allow rule.

Expected output is the word permit or deny. This is a teaching example, not a real engine: the script itself is trusted code and can be modified by the user, so it cannot enforce anything against a determined attacker. Real ABAC enforcement lives in the kernel or a protected service. See [[Reference-Monitor]].

### A Windows attribute check

```powershell
# Check two token attributes before allowing an action
$identity = [System.Security.Principal.WindowsIdentity]::GetCurrent()
$isAdmin = $identity.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)
$hour = (Get-Date).Hour

if ($isAdmin -and $hour -ge 8 -and $hour -le 17) {
    "permit"
} else {
    "deny"
}
```

- `GetCurrent()` returns the current Windows identity.
- `IsInRole` checks a built-in role, here Administrator. It is a subject attribute.
- `Get-Date` supplies the hour, an environment attribute.
- The `if` combines them with `-and`, which is the policy rule.

Expected output is permit or deny. Reading the token needs no elevation. The script demonstrates the idea but is not a security boundary because a user can modify or bypass it. See [[Authorization]].

## Depth level 5: advanced topics

### Policy languages and standards

The eXtensible Access Control Markup Language, usually called XACML, is a standard for expressing ABAC policies and requests. It defines a policy decision point and a policy enforcement point, along with a request and response format. It is widely used in enterprise and government systems. Its expressiveness is also its difficulty: policies require careful testing and specialised tools.

### Relationship to zero trust

Zero trust architectures rely heavily on ABAC. Every request is evaluated using identity, device health, location, and resource sensitivity. There is no implicit trust based on network position. This shifts decisions from a one-time logon to continuous evaluation. The tradeoff is dependence on attribute sources and a larger audit trail.

### ABAC and MAC compared

Both use attributes and rules, but MAC fixes the attributes as trusted labels and the policy is set by a security administrator. ABAC attributes can be dynamic and come from many sources. MAC is harder to change but stronger against tampering; ABAC is flexible but needs rigorous protection of attribute sources. Many systems use MAC labels as one input to a broader ABAC decision.

### Performance

Evaluating a rule over many attributes costs more than checking a mode bit. Systems cache decisions and fetch attributes in batches. The cache must expire when attributes change, or stale values will be used. Designers balance freshness against load on directory services. This is an active area of engineering in large distributed systems.

## Comparison of ABAC with RBAC

| Aspect | RBAC | ABAC |
|---|---|---|
| Decision basis | Assigned role | Attributes and rules |
| Change to add user | Assign a role | Set attributes |
| Context awareness | Low | High |
| Audit clarity | High | Medium |
| Complexity | Moderate | High |
| Best fit | Stable job functions | Dynamic, context rich policy |

## Policy evaluation in practice

A production ABAC system separates collection, evaluation, and enforcement. Understanding each phase helps you debug a decision and explain it to an auditor.

1. Collection. The enforcement point gathers attributes from trusted sources. User attributes come from a directory or a signed token. Object attributes come from metadata or a label. Environment attributes come from the local system or a posture service. Each value should carry a source and a time so that a reviewer can judge freshness.
2. Normalisation. Different sources name the same idea differently. One directory calls a field department and another calls it orgUnit. A normalisation layer maps them to a common vocabulary before evaluation. Without it, rules become full of special cases.
3. Evaluation. The policy engine applies rules and resolves conflicts. A deny overrides rule and an allow overrides rule produce different results when several rules match. Pick one and document it. Test with a table of representative requests and expected decisions.
4. Decision and obligations. The engine returns a decision, which may include obligations such as record this access or require step up authentication. The enforcement point must carry out the obligations, not just the allow or deny.
5. Logging. Record the decision, the rule identifier, and the attributes used. Omitting attributes makes later analysis guesswork.

A useful debugging technique is to replay a recorded request against the engine after a policy change. Because the request carries its attributes, you can see exactly which rule now applies. This turns a vague complaint into a reproducible case.

## Deployment patterns

ABAC appears in several common architectures. A local engine runs inside each application and reads policy from a file. It is fast and works offline, but policy changes require deployment. A central decision service receives requests over the network and returns decisions. It gives consistent policy and easy updates, but availability matters. A hybrid design keeps a local cache of policy and refreshes it periodically.

Choose based on the sensitivity of the resources. A local engine suits a single application with stable rules. A central service suits an organisation with many applications that must make identical decisions. In both cases the enforcement point stays close to the resource so that a decision cannot be skipped. See [[Reference-Monitor]].

Attribute quality matters more than engine speed. A wrong department value or a stale device posture produces a wrong decision even with a perfect engine. Put effort into source trust, refresh intervals, and exception handling before tuning performance.

## Governance and lifecycle

An ABAC policy is a living asset. Treat it like code: keep it in version control, review changes, test it, and roll it out gradually. A policy that is edited directly in a production console has no history and no review, which makes an incorrect rule hard to trace.

Every attribute used in a rule needs an owner. The owner decides how the value is set, how fresh it must be, and what happens when it is missing. An attribute with no owner tends to become stale and silently changes decisions. Document the source and the refresh interval next to the rule that uses it.

Lifecycle events deserve special attention. When a user changes role, their attributes change and decisions change with them. When a device stops being compliant, access that depended on posture should stop. When an object is reclassified, rules over its classification immediately apply. Test these transitions because they are where stale values cause real exposure.

Record a rationale for each rule. A rule without a stated purpose cannot be reviewed for necessity, and it will survive long after the need disappears. During periodic review, remove any rule whose purpose cannot be explained. This is the same discipline used for role review in [[RBAC]], applied to rules instead of roles.

## Common mistakes and misconceptions

- Trusting attributes supplied by the requester instead of a trusted source.
- Combining deny and allow rules without a documented resolution rule.
- Checking device posture only at logon when it can change later.
- Logging the decision but not the attributes that caused it.

## Summary

Attribute based access control evaluates rules over subject, object, action, and environment attributes. It handles context that fixed roles cannot express. Enforcement still belongs in the kernel or a protected service. Protect attributes from tampering, document conflict resolution, test policies thoroughly, and log the attributes behind each decision. Give every attribute an owner and every rule a written purpose, because an unowned attribute becomes stale and an unexplained rule survives long after its need has passed. Replay recorded requests after a change so you can see exactly which decision shifted and why.


## Scenario review

Attribute rules replace fixed grants, so the quality of an attribute decides the quality of a decision.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A rule allows read when department matches and device is managed; remove the device attribute and predict the outcome.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user changes role; list which decisions change immediately and which wait for a refresh.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

Two rules both match, one allow and one deny; explain how the resolution rule decides.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [NIST SP 800-192: RBAC](https://doi.org/10.6028/NIST.SP.800-192) — NIST. Accessed 2026-11-25.
- [OASIS: XACML 3.0](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-25.
- [Microsoft Learn: Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[RBAC]] and [[Authorization]].
