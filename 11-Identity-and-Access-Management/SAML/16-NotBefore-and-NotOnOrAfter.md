---
title: NotBefore and NotOnOrAfter
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - time
  - clock-skew
  - conditions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# NotBefore and NotOnOrAfter

> [!info]+ Key idea
>
> SAML uses time windows to limit assertion replay. An assertion is valid from NotBefore up to, but not including, NotOnOrAfter. The receiver compares those values with its own clock and a small allowed skew.

Time is one of the most important defences against replay in SAML. A signed assertion remains valid only for a short window. This note explains where the time attributes appear, how to compare them, and how to handle clock differences safely. Related validation order is in [[37-SAML-Assertion-Validation-Steps]].

## 1. Where the attributes appear

SAML 2.0 uses `NotBefore` and `NotOnOrAfter` in several places.

| Element | Meaning of the window |
|---|---|
| `Conditions` | When the whole assertion is valid |
| `SubjectConfirmationData` | When the bearer confirmation is valid |
| `LogoutRequest` (`NotOnOrAfter`) | When a logout request expires |
| `SessionNotOnOrAfter` on `AuthnStatement` | When the IdP session ends |

They are XML `dateTime` values. A typical value is `2026-11-27T10:05:00Z`, where `Z` means UTC. Values with a numeric offset such as `+02:00` are also valid.

> [!note]+ NotOnOrAfter is exclusive
>
> The name means "not on or after." At exactly the `NotOnOrAfter` instant, the assertion is no longer valid. An implementation should use a strict comparison: reject when `now >= NotOnOrAfter`.

## 2. Two windows at once

A typical assertion has two windows.

1. The `Conditions` window limits the assertion.
2. The `SubjectConfirmationData` window limits the bearer confirmation.

Both must be satisfied. The SP must not accept an assertion that passes one window but fails the other.

The following XML shows matching windows.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    Version="2.0" ID="_a-7001" IssueInstant="2026-11-27T10:00:00Z">
  <saml:Issuer>https://idp.example.test/idp</saml:Issuer>
  <saml:Subject>
    <saml:NameID>demo-frank-22</saml:NameID>
    <saml:SubjectConfirmation
        Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:SubjectConfirmationData
          NotBefore="2026-11-27T09:59:30Z"
          NotOnOrAfter="2026-11-27T10:05:00Z"
          Recipient="https://app.example.test/saml/acs"/>
    </saml:SubjectConfirmation>
  </saml:Subject>
  <saml:Conditions NotBefore="2026-11-27T09:59:30Z"
                   NotOnOrAfter="2026-11-27T10:05:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://app.example.test/metadata</saml:Audience>
    </saml:AudienceRestriction>
  </saml:Conditions>
</saml:Assertion>
```

This example is illustrative and `NOT_TESTED`. Many IdPs use the same values in both windows. Others shorten the confirmation window. The validator must read both.

## 3. Clock skew

Two computers never agree perfectly on time. A small difference is normal. If the SP rejects an assertion because its clock is 200 milliseconds ahead of the IdP, users see random failures.

Clock skew is an allowed tolerance. A typical value is between one and five minutes. The validator compares as follows.

- Reject as too early when `now + skew < NotBefore`.
- Reject as expired when `now - skew >= NotOnOrAfter`.

The first formula accepts an assertion that starts slightly in the future according to the SP. The second accepts one that ended slightly in the past.

> [!warning]+ Skew is a trade-off
>
> A larger skew improves reliability but extends the replay window. Keep the skew small and fix time synchronization with NTP instead of raising the tolerance to hide a broken clock.

## 4. Setting the validity window

The IdP chooses the assertion lifetime. A short window limits replay. A long window tolerates slow browsers and clock differences. Common values are two to ten minutes.

The IdP should consider the slowest realistic path through the browser. A user who leaves a login page open for a long time will have an expired response. Most implementations create the assertion only after authentication succeeds, so the window starts just before the response is sent.

`SessionNotOnOrAfter` is different. It describes the IdP session lifetime, which may be hours. The SP may use it to cap its own session, but it is not a replay control for the assertion.

## 5. Time comparison in Python

The following snippet compares both windows with a configurable skew. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
from datetime import datetime, timezone, timedelta

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
SKEW = timedelta(minutes=3)

def parse(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def within(value, now):
    start = parse(value.get("NotBefore")) if value.get("NotBefore") else None
    end = parse(value.get("NotOnOrAfter")) if value.get("NotOnOrAfter") else None
    if start and now + SKEW < start:
        return False
    if end and now - SKEW >= end:
        return False
    return True

root = ET.parse("assertion.xml").getroot()
now = datetime.now(timezone.utc)

conditions = root.find(f"{S}Conditions")
data = root.find(f".//{S}SubjectConfirmationData")

print("Conditions time ok:", within(conditions, now) if conditions is not None else False)
print("Confirmation time ok:", within(data, now) if data is not None else False)
```

Purpose: to show the exact comparison rules for both time windows.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python check_times.py`.

Expected output format: two labelled boolean lines.

Error handling: a missing attribute is treated as no bound. A bad date raises `ValueError`.

Security considerations: the snippet does not verify the signature. A forged assertion can contain any time values.

Limitations: it does not enforce that a time limit is present. A production validator should require `NotOnOrAfter` on bearer confirmation data.

Testing: `NOT_TESTED`.

## 6. IssueInstant is not a validity window

`IssueInstant` records when the message was created. It is useful for logging and for detecting obviously old messages, but SAML does not define it as a validity condition. Do not treat it as a replacement for `NotBefore` and `NotOnOrAfter`.

Similarly, `AuthnInstant` records when authentication happened. It can be much earlier than `IssueInstant` when an IdP reuses an existing session. A warning when authentication is very old can be useful for step-up policy, but it is not part of basic assertion validation.

## 7. Failure table

| Problem | Effect | Fix |
|---|---|---|
| IdP clock ahead of SP | Assertion appears too early | Add small skew or fix NTP |
| IdP clock behind SP | Assertion appears expired | Add small skew or fix NTP |
| Window too short | Slow browser causes expiry | Increase IdP assertion lifetime modestly |
| Window too long | Larger replay window | Shorten lifetime and rely on session |
| Missing confirmation time | No replay limit on bearer | Require `NotOnOrAfter` |
| Using `>=` incorrectly | Assertion accepted at expiry instant | Use exclusive comparison |

## 8. Relationship to other notes

[[15-Conditions-and-Audience]] covers the conditions container. [[32-Clock-Skew]] covers operational clock handling in more detail. [[29-Assertion-Replay]] explains why short windows matter. [[37-SAML-Assertion-Validation-Steps]] places time checks in the full sequence.

## 9. Time sources and synchronization

A SAML validator compares values from the assertion with its own clock. If that clock is wrong, valid assertions fail or expired assertions pass. Time synchronization is therefore a security control.

Use Network Time Protocol with redundant sources. Monitor the offset and alert when it grows beyond the configured skew. A host that drifts out of tolerance should stop accepting assertions rather than silently widening the window.

Containers and virtual machines need special attention. A suspended machine may resume with a stale clock. Ensure the time service runs on resume. Cloud instances should use the provider's time source.

Do not solve synchronization problems by increasing the skew to an hour. That extends the replay window and weakens the protocol. Fix the clock instead.

## 10. Comparing dateTime values

XML `dateTime` values may include a UTC designator `Z` or a numeric offset. A robust validator parses both forms and converts to a common instant. String comparison is wrong because lexicographic order does not match chronological order across offsets.

Fractional seconds are allowed. A validator must handle them without truncation that could move a boundary. Use a proper date-time library.

Missing values matter. If `NotOnOrAfter` is absent on bearer confirmation data, there is no replay limit at that layer. A strong validator requires it. If `NotBefore` is absent, the assertion is valid from any earlier time, which is acceptable if the upper bound is present and short.

## 11. SessionNotOnOrAfter

`SessionNotOnOrAfter` appears on the authentication statement. It is not a condition on the assertion. It tells the SP when the IdP considers the session to end.

An SP can use this value to cap its own session. Setting a local expiry no later than this value prevents a local session from outliving the IdP session by a large margin. It does not create a live dependency; the SP simply uses the value as an upper bound.

If the value is absent, the SP chooses its own lifetime. Short lifetimes reduce the gap caused by incomplete logout.

## 12. Logout request expiry

`LogoutRequest` has an optional `NotOnOrAfter` attribute. It limits how long the request remains usable. A recipient should reject a request whose expiry has passed.

This matters because logout requests are signed and may be captured. Without an expiry, a captured request could be replayed indefinitely to log a user out. The window should be short, typically a few minutes.

The same clock and skew rules apply. A recipient with a slow clock might accept a request that the sender considers expired. Keep synchronization healthy on both sides.

## 13. Common time failures

| Failure | Effect | Fix |
|---|---|---|
| IdP clock ahead | Assertion appears too early | Add small skew, fix NTP |
| IdP clock behind | Assertion appears expired | Add small skew, fix NTP |
| Skew too large | Replay window grows | Reduce skew and fix clocks |
| Missing upper bound | No replay limit | Require `NotOnOrAfter` |
| String comparison | Wrong results across offsets | Use date-time parsing |
| Viewer in another timezone | Confusing logs | Log all times in UTC |

## 14. Study questions and answers

Question one: what is the exact meaning of `NotOnOrAfter`? Answer: the assertion is not valid at or after that instant. It is an exclusive upper bound.

Question two: how much clock skew is reasonable? Answer: a few minutes for most deployments. The correct answer depends on measured clock accuracy.

Question three: should skew be increased to hide a broken clock? Answer: no. Fix synchronization. A large skew weakens replay protection.

Question four: are both time windows required to pass? Answer: yes. The assertion conditions and the subject confirmation data both have windows.

Question five: is `IssueInstant` a validity condition? Answer: no. It records creation time. Validity comes from `NotBefore` and `NotOnOrAfter`.

Question six: what does `SessionNotOnOrAfter` control? Answer: the IdP session lifetime, not the assertion validity window.

Question seven: why should times be logged in UTC? Answer: to avoid ambiguity when staff in different timezones read logs.

Question eight: can a logout request expire? Answer: yes, through its `NotOnOrAfter` attribute.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `NotBefore` | Earliest valid time |
| `NotOnOrAfter` | Exclusive latest valid time |
| `Skew` | Allowed clock difference |
| `IssueInstant` | Creation time |
| `AuthnInstant` | Authentication time |
| `SessionNotOnOrAfter` | Session end time |
| `NTP` | Time synchronization service |
| `UTC` | Coordinated universal time |
| `dateTime` | XML time type |
| `Exclusive upper bound` | Value not valid at the bound |

| Common mistake | Correct approach |
|---|---|
| String-comparing times | Parse to instants |
| Huge skew to hide drift | Fix the clock |
| Missing upper bound | Require NotOnOrAfter |
| Logging local times | Log UTC |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does NotOnOrAfter mean?

   Answer: The assertion is invalid at and after that instant.

2. How much skew is normal?

   Answer: A few minutes.

3. Should skew hide clock problems?

   Answer: No.

4. Are both windows checked?

   Answer: Yes.

5. Is IssueInstant a validity condition?

   Answer: No.

6. What does SessionNotOnOrAfter limit?

   Answer: The IdP session lifetime.

7. Can logout requests expire?

   Answer: Yes.

8. Why parse dateTime values?

   Answer: Offsets and fractional seconds make string comparison wrong.

9. What does a suspended machine risk?

   Answer: A stale clock.

10. Why log in UTC?

   Answer: To avoid ambiguity.

11. What happens with a fast clock at the IdP?

   Answer: Assertions appear expired.

12. What happens with a slow clock at the IdP?

   Answer: Assertions appear too early.

## Further case study: the clock that drifted

A lab IdP and SP run on separate virtual machines. After the host sleeps overnight, the SP's clock is three minutes behind. Assertions issued with a five-minute window are rejected as too early at first and then accepted later. Users see intermittent login failures that seem random.

The team increases the skew to thirty minutes. Failures stop, but the replay window grows. A captured assertion can now be used for a longer period. The correct fix is to repair time synchronization and keep a small skew.

A second case involves a `NotOnOrAfter` value exactly equal to the current time. A validator using a strict comparison rejects it. A validator using a greater-than comparison accepts it. The specification says "not on or after," so rejection at the boundary is correct.

A third case involves offsets. The IdP sends times with `+02:00` while the SP parses only values ending in `Z`. Parsing fails and logins break. A proper date-time library handles both forms.

A fourth case involves `SessionNotOnOrAfter`. An SP ignores it and sets a local session that lasts longer than the IdP session. After logout at the IdP, the user still has access. Using the value as an upper bound closes most of that gap.

## Further operational checklist

1. Synchronize all hosts using a reliable time service.
2. Monitor clock offset and alert before it exceeds the configured skew.
3. Keep the skew small, typically one to five minutes.
4. Parse XML dateTime values with a library that handles offsets and fractions.
5. Convert to UTC before comparison.
6. Use strict exclusive comparison for `NotOnOrAfter`.
7. Require an upper bound on bearer confirmation data.
8. Check both the assertion window and the confirmation window.
9. Cap local sessions with `SessionNotOnOrAfter` when present.
10. Honour `NotOnOrAfter` on logout requests.

## Further worked example

The following Python function illustrates both checks. It is teaching code and is `NOT_TESTED`.

```python
from datetime import datetime, timezone, timedelta

SKEW = timedelta(minutes=3)

def parse(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def in_window(node, now):
    start = node.get("NotBefore")
    end = node.get("NotOnOrAfter")
    if start and now + SKEW < parse(start):
        return False
    if end and now - SKEW >= parse(end):
        return False
    return True
```

Purpose: to show the comparison rules. Prerequisites: Python 3.9. Installation: none. Execution: pass a parsed element and current UTC time. Expected output: a boolean. Error handling: invalid dates raise `ValueError`. Security considerations: a missing upper bound returns True, so a production validator must require it explicitly. Limitations: no signature validation. Testing: `NOT_TESTED`.

## Further integration notes

Time checks appear in the full validation sequence in [[37-SAML-Assertion-Validation-Steps]]. Operational clock handling connects to [[32-Clock-Skew]]. Replay risk is explained in [[29-Assertion-Replay]], and session bounds in [[17-Authentication-Context]].

## Further study questions

1. What does NotOnOrAfter mean? Answer: The value is not valid at or after that instant.
2. How large should skew be? Answer: A few minutes, based on measured accuracy.
3. Why not use a huge skew? Answer: It extends the replay window.
4. Are both windows checked? Answer: Yes.
5. Is IssueInstant a condition? Answer: No.
6. Can times carry offsets? Answer: Yes.
7. What does SessionNotOnOrAfter limit? Answer: The IdP session.
8. Can logout requests expire? Answer: Yes.
9. Why log UTC? Answer: To avoid ambiguity.
10. What happens with a slow IdP clock? Answer: Assertions appear too early.
11. What happens with a fast IdP clock? Answer: Assertions appear expired.
12. Why require an upper bound? Answer: Otherwise there is no replay limit.

## Advanced topics

### Threat analysis

Time errors create both availability and security problems. A skewed clock rejects valid assertions. A large skew extends the replay window. A missing upper bound removes replay protection entirely.

Parsing errors occur with offsets and fractional seconds. String comparison is wrong. Use a date-time library.

Logout requests can be replayed if they lack an expiry. Session lifetime mismatch leaves access after logout.

### Implementation patterns

Synchronize clocks and monitor offset. Keep skew small. Parse dateTime values into instants in UTC.

Use strict exclusive comparison for `NotOnOrAfter`. Require an upper bound on bearer data.

Check both assertion and confirmation windows. Cap local sessions with `SessionNotOnOrAfter`. Honour expiry on logout requests.

Log UTC times everywhere.

### Troubleshooting guide

If assertions appear expired, check whether the IdP clock is behind. If they appear too early, check whether it is ahead.

If failures are intermittent, look for a drifting or suspended clock.

If parsing fails, check for offset values and fractional seconds.

If replay is possible, confirm an upper bound exists and is enforced.

If sessions outlive logout, check whether `SessionNotOnOrAfter` is honoured.

### Extended review questions

1. What does NotOnOrAfter mean? Answer: Invalid at and after that instant.
2. How big should skew be? Answer: A few minutes.
3. Why not widen skew? Answer: Replay window grows.
4. Are both windows checked? Answer: Yes.
5. Is IssueInstant a condition? Answer: No.
6. Can times have offsets? Answer: Yes.
7. What does SessionNotOnOrAfter do? Answer: Limits the IdP session.
8. Can logout requests expire? Answer: Yes.
9. Why UTC logs? Answer: Avoid ambiguity.
10. Slow IdP clock effect? Answer: Assertions appear too early.
11. Fast IdP clock effect? Answer: Assertions appear expired.
12. Why require an upper bound? Answer: For replay protection.

## Final review: time conditions

This final section consolidates the operational view of time conditions. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What does NotOnOrAfter mean? Answer: Invalid at and after that instant.
2. How big should skew be? Answer: A few minutes.
3. Why not widen skew? Answer: Replay window grows.
4. Are both windows checked? Answer: Yes.
5. Is IssueInstant a condition? Answer: No.
6. Can times have offsets? Answer: Yes.
7. What does SessionNotOnOrAfter do? Answer: Limits the IdP session.
8. Can logout requests expire? Answer: Yes.
9. Why UTC logs? Answer: Avoid ambiguity.
10. Slow IdP clock effect? Answer: Assertions appear too early.
11. Fast IdP clock effect? Answer: Assertions appear expired.
12. Why require an upper bound? Answer: For replay protection.

## Time control trade-offs

Time windows are a trade-off between security and reliability. A short window limits the value of a captured assertion. A long window tolerates slow networks and clock differences. There is no single correct value. Choose it from measured conditions, then monitor failures to see whether it needs adjustment.

Clock synchronization is a prerequisite, not an optional improvement. A host with an accurate clock needs only a small skew. A host with a drifting clock forces the operator to choose between login failures and a wider replay window. Both are bad outcomes. Fix the clock.

The two time windows serve different purposes. The assertion window bounds the whole statement. The confirmation window bounds the bearer proof. A validator must check both. A common error is to read only the conditions and ignore the confirmation data, which leaves replay protection incomplete.

Session lifetime is separate again. A short assertion may create a long session. That is normal, but the local session should respect SessionNotOnOrAfter when present. Otherwise a session may outlive the IdP session by hours.

### Additional review questions

1. What is an exclusive upper bound? Answer: The value is invalid at the bound itself.
2. Should skew be measured or guessed? Answer: Measured from actual clock accuracy.
3. Why are two windows better than one? Answer: They bound the statement and the bearer proof separately.
4. What does a suspended VM risk? Answer: A stale clock.
5. Why parse dates instead of comparing strings? Answer: Offsets and fractions break string order.
6. What is UTC? Answer: Coordinated universal time, used to avoid ambiguity.
7. Can IssueInstant replace a condition? Answer: No.
8. Does AuthnInstant control validity? Answer: No.
9. What happens at exactly NotOnOrAfter? Answer: The assertion is rejected.
10. Why log in UTC? Answer: To avoid timezone ambiguity.
11. Can assertion windows be too short? Answer: Yes, causing slow-path failures.
12. Can they be too long? Answer: Yes, extending replay exposure.
13. What does a clock offset alert indicate? Answer: A host drifting out of tolerance.
14. Should skew hide drift? Answer: No.
15. What does a logout request expiry do? Answer: Limits replay of the request.
16. Is time validation enough for replay? Answer: No; request linkage and cache are also needed.
17. What does SessionNotOnOrAfter cap? Answer: The local session.
18. Why check confirmation times? Answer: They are an independent constraint.
19. What does NTP provide? Answer: Clock synchronization.
20. Why monitor time failures? Answer: They reveal drift early.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
