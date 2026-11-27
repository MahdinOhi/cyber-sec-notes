---
title: Conditions and Audience
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - conditions
  - audience
  - one-time-use
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# Conditions and Audience

> [!info]+ Key idea
>
> Conditions limit where and when an assertion may be used. An SP must evaluate every condition it receives and reject the assertion if any condition fails or is not understood.

A signed assertion can still be useless or dangerous for a particular SP. It may have been created for a different application, or it may be too old, or it may be intended for single use. Conditions express these restrictions. This note explains the condition types defined by SAML 2.0 and how to evaluate them. Time attributes are covered more deeply in [[16-NotBefore-and-NotOnOrAfter]].

## 1. The Conditions element

`Conditions` is an optional child of `Assertion`. It has two optional attributes and zero or more child condition elements.

Attributes:

- `NotBefore` — the assertion must not be accepted before this time.
- `NotOnOrAfter` — the assertion must not be accepted at or after this time.

Child elements defined by the schema:

- `AudienceRestriction`
- `OneTimeUse`
- `ProxyRestriction`
- `Condition` — an abstract extension point

The following XML shows a conditions block with two restrictions.

```xml
<saml:Conditions xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    NotBefore="2026-11-27T16:00:00Z"
    NotOnOrAfter="2026-11-27T16:05:00Z">
  <saml:AudienceRestriction>
    <saml:Audience>https://app.example.test/metadata</saml:Audience>
  </saml:AudienceRestriction>
  <saml:OneTimeUse/>
</saml:Conditions>
```

This example is illustrative and `NOT_TESTED`. The SP checks the time window, confirms that its entity identifier is in the audience list, and enforces single use with a replay cache.

## 2. AudienceRestriction

`AudienceRestriction` contains one or more `Audience` elements. Each `Audience` is a URI. The condition is satisfied when the consuming SP matches at least one audience value.

In web browser SSO, the audience is normally the SP's entity identifier. The SP compares its own `entityID` from metadata with every `Audience` value using exact string comparison.

Several properties matter.

- Multiple `AudienceRestriction` elements are allowed. If there are several, each one must be satisfied. This is a logical AND across restrictions.
- Several `Audience` elements inside one restriction are alternatives. This is a logical OR within a restriction.
- An `Audience` value may name a group or a service rather than an entity identifier. The SP must know which values it accepts.

The diagram shows this logic.

```mermaid
flowchart TD
  A["Conditions contain restrictions"] --> B["First AudienceRestriction satisfied"]
  B --> C["Second AudienceRestriction satisfied"]
  C --> D["All time checks pass"]
  D --> E["Accept conditions"]
  B --> F["No match in first restriction"]
  F --> G["Reject assertion"]
```

The diagram shows two restrictions for simplicity. The rule generalizes to any number.

> [!warning]+ Audience is not the same as Destination
>
> `Audience` says which system is intended to consume the assertion. `Destination` on a response says which endpoint receives the message. Both must be checked. An assertion can have a correct audience but a wrong destination.

## 3. OneTimeUse

`OneTimeUse` has no attributes or children. It states that the assertion must be used at most once. The SP enforces this by storing the assertion `ID` in a replay cache and rejecting any later assertion with the same identifier.

The cache must be shared across all servers in the SP cluster. A local in-memory cache fails when a replay reaches a different server. The cache entry should live at least as long as the assertion's validity window.

`OneTimeUse` is different from the `InResponseTo` check. `InResponseTo` binds a response to a request. `OneTimeUse` prevents using the same assertion twice, even with two requests that have different identifiers.

## 4. ProxyRestriction

`ProxyRestriction` limits further assertions based on this one. It has an optional `Count` attribute and zero or more `Audience` children.

- `Count` states how many levels of proxying are allowed. A value of zero means the assertion may not be proxied.
- `Audience` values list the audiences for which a new assertion may be issued.

Proxying happens when an SP acts as an IdP toward another SP. Most web SSO deployments do not proxy. An SP that does not proxy should reject an assertion containing a proxy restriction it cannot honour, or at least not issue further assertions based on it.

## 5. Extension conditions

The `Condition` element is abstract. Other specifications may define concrete condition types using `xsi:type`. The SP must understand every condition it receives. If it encounters an unknown condition, the safe behaviour is to reject the assertion.

This rule is often called "fail closed." Accepting an unknown condition means accepting a restriction you did not evaluate. That can violate the issuer's intent.

## 6. Practical evaluation order

A validator evaluates conditions after signature verification but before creating a session. A reasonable order follows.

1. Confirm the `Conditions` element exists. Many profiles require it.
2. Check `NotBefore` and `NotOnOrAfter` on `Conditions`.
3. For each `AudienceRestriction`, confirm at least one audience matches.
4. If `OneTimeUse` is present, check and update the replay cache.
5. If `ProxyRestriction` is present, apply or reject according to policy.
6. If any extension condition is present, evaluate it or reject.
7. Check the conditions on `SubjectConfirmationData` as well.

## 7. Combining with SubjectConfirmationData

Conditions appear in two places. `Conditions` applies to the whole assertion. `SubjectConfirmationData` applies to a specific confirmation of the subject. Both must pass.

A common mistake is to check only the assertion's time window and ignore the confirmation data. An attacker may craft an assertion with a long validity window but a short confirmation window, or the other way around. The SP must satisfy both.

The following table compares the two.

| Location | Controls | Checked by |
|---|---|---|
| `Conditions` | Assertion validity, audience, one-time use | SP before accepting the assertion |
| `SubjectConfirmationData` | Bearer confirmation, recipient, request linkage | SP before treating the subject as confirmed |

## 8. Conditions validation snippet

The following Python snippet evaluates the conditions shown earlier. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
from datetime import datetime, timezone, timedelta

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
SP_ENTITY = "https://app.example.test/metadata"
SKEW = timedelta(minutes=3)

def parse(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

root = ET.parse("assertion.xml").getroot()
conditions = root.find(f"{S}Conditions")
if conditions is None:
    raise SystemExit("no conditions")

now = datetime.now(timezone.utc)
if parse(conditions.get("NotBefore")) - SKEW > now:
    raise SystemExit("not yet valid")
if parse(conditions.get("NotOnOrAfter")) + SKEW <= now:
    raise SystemExit("expired")

for restriction in conditions.findall(f"{S}AudienceRestriction"):
    audiences = [a.text.strip() for a in restriction.findall(f"{S}Audience")]
    if SP_ENTITY not in audiences:
        raise SystemExit("audience mismatch")

if conditions.find(f"{S}OneTimeUse") is not None:
    print("OneTimeUse present: enforce replay cache")
if conditions.find(f"{S}ProxyRestriction") is not None:
    print("ProxyRestriction present: apply policy")
print("conditions ok")
```

Purpose: to demonstrate condition evaluation with clear rejection points.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python check_conditions.py`.

Expected output format: a series of notes ending with `conditions ok`, or an error message.

Error handling: missing attributes raise `TypeError`. Malformed XML raises `ParseError`. A production implementation must catch both.

Security considerations: this snippet does not verify the signature and does not implement a replay cache. Both are required in production.

Limitations: extension conditions are not handled and would be silently ignored here. A real validator rejects them.

Testing: `NOT_TESTED`.

## 9. Common mistakes

1. Treating multiple `AudienceRestriction` elements as alternatives.
2. Using substring matching for audience values.
3. Ignoring `OneTimeUse` because replay seems unlikely.
4. Accepting unknown extension conditions for compatibility.
5. Checking only the assertion time and not the confirmation time.
6. Allowing a very long validity window because clocks might differ.

## 10. Relationship to other notes

[[16-NotBefore-and-NotOnOrAfter]] explains time handling and clock skew. [[29-Assertion-Replay]] explains replay caches. [[30-Audience-and-Recipient-Validation]] connects audience and recipient checks. [[37-SAML-Assertion-Validation-Steps]] gives the complete order.

## 9. Audience values in practice

An audience value is a URI. In a web SSO assertion it is almost always the service provider's entity identifier. The SP compares its own identifier with every audience value it receives. The comparison is exact.

Some federations use audience values that name a class of services rather than one entity. An SP can accept such a value only if the federation agreement defines it and the SP is configured to recognize it. Accepting an arbitrary extra audience because it "looks similar" to the SP identifier is unsafe.

Multiple `AudienceRestriction` elements combine with logical AND. Each restriction must have at least one matching audience. This means two restrictions can make an assertion unusable even though each one contains the SP identifier, if they are structured as alternatives incorrectly. A validator should loop over restrictions and require a match in each.

Multiple `Audience` elements inside one restriction combine with logical OR. One match satisfies that restriction. This distinction is a frequent implementation bug.

## 10. OneTimeUse implementation details

`OneTimeUse` requires a replay cache. The cache key is normally the assertion identifier. When an assertion with this condition is accepted, the identifier is stored with an expiry equal to the assertion's validity window. A later assertion with the same identifier is rejected.

The store must be shared across all servers and must support atomic check-and-insert. A two-step read-then-write allows two simultaneous requests to both succeed. Use a store operation that fails if the key already exists.

The cache entry should outlive the assertion by a small margin. If it expires exactly when the assertion expires, a request arriving at the boundary may slip through. A few minutes of extra retention is cheap.

`OneTimeUse` does not replace `InResponseTo`. The first binds an assertion to a single use. The second binds it to a request. Both are needed in a strong implementation.

## 11. ProxyRestriction

`ProxyRestriction` limits chained assertions. Its `Count` attribute states how many further assertions may be issued from this one. A value of zero prohibits proxying. Audience values list the systems for which new assertions may be created.

Most web SPs do not proxy. An SP that never issues assertions can safely ignore the count, but it should not issue new assertions based on a restricted one. If an SP acts as an IdP toward another application, it must evaluate the restriction.

Chain length matters because each hop weakens the link to the original authentication. A short chain keeps accountability clear. Federation agreements often prohibit proxying entirely.

## 12. Unknown conditions

The `Condition` element is an extension point. A concrete condition type may be defined by another specification using `xsi:type`.

A validator must decide what to do with a condition it does not understand. The safe answer is rejection. Accepting an unknown condition means accepting a restriction you did not evaluate. An attacker could define a condition that your software ignores but that the issuer considered essential.

Compatibility pressure often pushes teams to ignore unknown conditions. If that choice is made, document it and accept the risk explicitly. It should never be a silent default.

## 13. Study questions and answers

Question one: what does an audience restriction control? Answer: which systems may consume the assertion.

Question two: how do multiple audience restrictions combine? Answer: with logical AND. Each restriction must be satisfied.

Question three: how do multiple audience values inside one restriction combine? Answer: with logical OR. One match satisfies the restriction.

Question four: what does `OneTimeUse` require of the SP? Answer: a shared replay cache keyed by assertion identifier.

Question five: is `InResponseTo` the same as `OneTimeUse`? Answer: no. The first binds a response to a request; the second prevents using an assertion twice.

Question six: what does `ProxyRestriction/Count` limit? Answer: how many levels of further assertions may be issued.

Question seven: what should a validator do with an unknown condition? Answer: reject the assertion unless the condition is explicitly understood.

Question eight: why must audience comparison be exact? Answer: near matches can name different systems.

Question nine: can a condition appear on the subject confirmation instead? Answer: time and recipient constraints appear in `SubjectConfirmationData`; both locations must be checked.

Question ten: do conditions replace signature verification? Answer: no. They restrict a signed assertion; they do not prove its origin.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Conditions` | Restrictions on an assertion |
| `AudienceRestriction` | Intended consumers |
| `Audience` | A URI naming a consumer |
| `OneTimeUse` | Single-use condition |
| `ProxyRestriction` | Limit on chaining |
| `Count` | Number of allowed proxy levels |
| `Condition` | Abstract extension condition |
| `NotBefore` | Earliest time |
| `NotOnOrAfter` | Exclusive latest time |
| `Replay cache` | Store of used identifiers |

| Common mistake | Correct approach |
|---|---|
| Treating restrictions as alternatives | Require each restriction to match |
| Ignoring OneTimeUse | Implement a replay cache |
| Accepting unknown conditions | Reject |
| Using substring audience matching | Compare exactly |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does AudienceRestriction control?

   Answer: Which systems may consume the assertion.

2. How do multiple restrictions combine?

   Answer: With logical AND.

3. How do multiple audiences combine?

   Answer: With logical OR.

4. What does OneTimeUse require?

   Answer: A shared replay cache.

5. Is InResponseTo the same as OneTimeUse?

   Answer: No.

6. What does Count limit?

   Answer: Proxy chain length.

7. What should happen with an unknown condition?

   Answer: Reject.

8. Which other context must be checked?

   Answer: SubjectConfirmationData times and recipient.

9. Do conditions replace signatures?

   Answer: No.

10. Why exact audience comparison?

   Answer: Near matches name different systems.

11. Why should the replay entry outlive the assertion?

   Answer: To catch boundary replays.

12. Can proxying be prohibited?

   Answer: Yes, with Count equal to zero.

## Further case study: the wrong audience

An IdP serves two applications. An administrator copies an assertion from a login to application A and replays it at application B. The signature is valid and the time window is still open. Application B accepts it because it checks only the signature and the time.

The assertion contained an audience restriction naming application A. Had application B compared its own entity identifier with the audience value, it would have rejected the message. This is one of the most common serious SAML bugs.

A second case involves two audience restrictions. The assertion contains one naming application A and one naming a group that includes application B. A validator that treats all audiences as one flat list accepts it. A correct validator requires one match in each restriction.

A third case involves `OneTimeUse`. An SP validates the signature and audience but never records the assertion identifier. The same assertion is used twice within its short window. A replay cache would have stopped the second attempt.

These examples show that conditions are not decoration. They are the instructions from the issuer about where the assertion may be used.

## Further operational checklist

1. Require a `Conditions` element in web SSO assertions.
2. Check `NotBefore` and `NotOnOrAfter` with a small skew.
3. Loop over every `AudienceRestriction` and require a match in each.
4. Compare audience values exactly.
5. If `OneTimeUse` is present, check and insert the assertion identifier atomically in a shared cache.
6. If `ProxyRestriction` is present, apply the policy or reject.
7. Reject unknown extension conditions.
8. Check subject confirmation conditions separately.
9. Log a reason code for each condition failure.
10. Test each condition with a negative case.

## Further worked example

The following Python function illustrates restriction logic. It performs no signature validation and is `NOT_TESTED`.

```python
S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
SP_ENTITY = "https://app.example.test/metadata"

def audience_ok(conditions):
    restrictions = conditions.findall(f"{S}AudienceRestriction")
    if not restrictions:
        return False
    for restriction in restrictions:
        values = [a.text.strip() for a in restriction.findall(f"{S}Audience")]
        if SP_ENTITY not in values:
            return False
    return True
```

Purpose: to show AND across restrictions and OR within one restriction. Prerequisites: Python 3.9 and an assertion. Installation: none. Execution: call with the Conditions element. Expected output: a boolean. Error handling: missing text yields empty strings. Security considerations: signatures and times are not checked here. Limitations: group audience values are not handled. Testing: `NOT_TESTED`.

## Further integration notes

Condition evaluation sits after signature verification and before session creation in [[37-SAML-Assertion-Validation-Steps]]. Time handling is detailed in [[16-NotBefore-and-NotOnOrAfter]], replay in [[29-Assertion-Replay]], and recipient checks in [[30-Audience-and-Recipient-Validation]]. The schema order comes from [[12-XML-Assertion-Structure]].

## Further study questions

1. What does an audience restriction control? Answer: The systems allowed to consume the assertion.
2. How do multiple restrictions combine? Answer: AND; each must match.
3. How do multiple audiences combine? Answer: OR; one match suffices.
4. Why is audience checking critical? Answer: A signature does not show intended recipient.
5. What does OneTimeUse require? Answer: A shared replay cache.
6. How long should a replay entry live? Answer: At least as long as the assertion window.
7. What does ProxyRestriction Count limit? Answer: Proxy chain depth.
8. What should happen with an unknown condition? Answer: Reject.
9. Are SubjectConfirmation conditions also checked? Answer: Yes.
10. Why exact comparison? Answer: Near matches can name other systems.
11. Can conditions be absent? Answer: Yes in schema, but profiles normally require them.
12. Who sets conditions? Answer: The issuing IdP.

## Advanced topics

### Threat analysis

Audience confusion is a serious threat. An assertion meant for one application can be replayed at another if the audience is not checked. Multiple restrictions must all be satisfied. Multiple values inside one restriction are alternatives.

Replay is limited by `OneTimeUse`, but only if the SP implements a shared cache. A local cache fails across servers.

Unknown conditions are a threat because they may express a restriction the SP did not evaluate. Reject them.

Proxy chains can exceed the issuer's intent. `ProxyRestriction` limits them.

### Implementation patterns

Require a Conditions element. Check times with small skew. Loop over restrictions and require a match in each.

Implement `OneTimeUse` with an atomic check-and-insert in a shared store. Keep the entry beyond the assertion window.

Evaluate proxy restrictions or reject. Reject unknown conditions.

Log a reason for each failure. Test each condition with a negative case.

### Troubleshooting guide

If an assertion is rejected for audience, compare the SP entity identifier with every audience value. A trailing slash is a common cause.

If two restrictions seem contradictory, remember that each must be satisfied.

If replay is accepted, check the replay cache. It may be local to one process.

If an unknown condition causes failure, decide explicitly whether to support or reject it.

If times fail, check clock synchronization before widening skew.

### Extended review questions

1. What controls consumers? Answer: AudienceRestriction.
2. How do restrictions combine? Answer: AND.
3. How do audiences combine? Answer: OR.
4. Why check audience? Answer: Signature does not show intent.
5. What does OneTimeUse need? Answer: A shared cache.
6. How long to keep entries? Answer: Beyond the assertion window.
7. What does Count limit? Answer: Proxy depth.
8. What about unknown conditions? Answer: Reject.
9. Are confirmation conditions separate? Answer: Yes.
10. Why exact comparison? Answer: Near matches name others.
11. Can conditions be absent? Answer: Yes, but profiles require them.
12. Who sets them? Answer: The IdP.

## Final review: conditions and audience

This final section consolidates the operational view of conditions and audience. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What controls consumers? Answer: AudienceRestriction.
2. How do restrictions combine? Answer: AND.
3. How do audiences combine? Answer: OR.
4. Why check audience? Answer: Signature does not show intent.
5. What does OneTimeUse need? Answer: A shared cache.
6. How long to keep entries? Answer: Beyond the assertion window.
7. What does Count limit? Answer: Proxy depth.
8. What about unknown conditions? Answer: Reject.
9. Are confirmation conditions separate? Answer: Yes.
10. Why exact comparison? Answer: Near matches name others.
11. Can conditions be absent? Answer: Yes, but profiles require them.
12. Who sets them? Answer: The IdP.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
