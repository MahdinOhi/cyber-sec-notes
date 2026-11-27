---
title: SAML Clock Skew
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - time-validation
  - ntp
  - notbefore
  - conditions
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Clock Skew

> [!info]+ Key idea
>
> SAML validity windows are expressed as timestamps, so the identity provider and service provider must agree on the time. Clock skew is the small allowed tolerance applied when comparing those timestamps. Too little tolerance breaks legitimate logins; too much widens the window in which a captured assertion can be replayed.

## 1. Introduction: time is a security control

A SAML assertion is valid only during a specific interval. The identity provider (IdP) writes `NotBefore` and `NotOnOrAfter` into the `<saml:Conditions>` element and a `NotOnOrAfter` into `<saml:SubjectConfirmationData>`. The service provider (SP) compares those values with its own current time. If the SP's clock is ahead of the IdP's, it may reject a fresh assertion as not yet valid. If the SP's clock is behind, it may accept an assertion that has already expired at the IdP.

No pair of computers shares a perfectly identical clock. Even with network time synchronisation, there is residual error from network delay, operating system scheduling, and virtual machine pauses. SAML deployments therefore apply a tolerance, called clock skew, when comparing timestamps. The tolerance is a security decision: it is an explicit statement of how much time error the SP is willing to absorb.

> [!warning]+ Clock skew is not a repair for broken time synchronisation
>
> A few minutes of tolerance absorbs normal drift. It must not be used to hide an unsynchronised host. Fix the time source first, then set a small, documented skew. See [[29-Assertion-Replay]] for why a wide window increases replay risk.

The lab uses synthetic identities and a local IdP as in [[38-Local-IdP-SP-Setup]].

## 2. The timestamps in a SAML message

A reader should distinguish the fields, because they are compared differently.

| Field | Location | Meaning |
|---|---|---|
| `IssueInstant` | Response and assertion | When the IdP created the message |
| `NotBefore` | `<saml:Conditions>` | Start of assertion validity |
| `NotOnOrAfter` | `<saml:Conditions>` | End of assertion validity |
| `NotOnOrAfter` | `<saml:SubjectConfirmationData>` | End of bearer confirmation validity |
| `AuthnInstant` | `<saml:AuthnStatement>` | When the user authenticated at the IdP |
| `SessionNotOnOrAfter` | `<saml:AuthnStatement>` | Latest time the SP session should live |
| `validUntil` | Metadata | Expiry of the metadata document |
| `cacheDuration` | Metadata | How long metadata may be cached |

All of these use the XML Schema `xs:dateTime` type. In federations they are normally expressed in coordinated universal time (UTC) with a trailing `Z`, for example `2026-11-27T10:00:00Z`. A value with a numeric offset such as `+02:00` is also legal. A robust parser handles both.

The most important fields for validation are the two `NotOnOrAfter` values. The bearer confirmation value is often shorter than the conditions value, and the SP should use the earlier one as the effective end of usability. `SessionNotOnOrAfter` is not a validation condition for the response; it is a limit the SP applies to the local session after the login succeeds.

## 3. How skew is applied

Let `now` be the SP's current UTC time and `skew` be the tolerated difference. The rules are:

- An assertion with `NotBefore` is acceptable when `NotBefore` is not later than `now + skew`. The SP pretends its clock might be behind the IdP's by up to `skew`.
- An assertion with `NotOnOrAfter` is acceptable only while `now - skew` is earlier than `NotOnOrAfter`. The SP pretends its clock might be ahead by up to `skew`.
- `IssueInstant` is usually not enforced with a window of its own. It is informational for logging and for detecting obviously old messages when combined with the other fields.

```mermaid
flowchart TD
  A["Receive assertion"] --> B["Parse all timestamps as UTC"]
  B --> C{"NotBefore <= now plus skew?"}
  C -->|No| X["Reject: not yet valid"]
  C -->|Yes| D{"now minus skew < NotOnOrAfter?"}
  D -->|No| X
  D -->|Yes| E{"SubjectConfirmationData time also valid?"}
  E -->|No| X
  E -->|Yes| F["Continue other validation checks"]
```

The diagram shows that skew is applied on both sides of the interval. Applying it only to `NotBefore` or only to `NotOnOrAfter` produces asymmetric failures that are hard to diagnose.

### 3.1 A worked example

Assume an IdP issues an assertion at 10:00:00 with `NotBefore` 09:59:00 and `NotOnOrAfter` 10:05:00. The SP clock is 90 seconds fast, so it reads 10:02:00 when the real time is 10:00:30.

Without skew, the assertion is still valid at 10:02:00, so the fast clock causes no problem in this example. If the SP clock were 4 minutes fast, it would read 10:04:30 and the assertion would still pass, but only narrowly. With a 10-minute window and a 12-minute-fast clock, the SP would reject a message that the IdP considers valid. A skew of two minutes would not fix that; the clock error is far too large.

Now reverse the case. The SP clock is 3 minutes slow. At real time 10:06:00 the assertion has expired at the IdP, but the SP reads 10:03:00 and accepts it. A skew of two minutes is not needed to cause the problem; the clock error itself is the problem. Skew of even one minute extends the false acceptance further. This is why monitoring matters more than tuning the tolerance.

## 4. Choosing a tolerance

There is no universal value. Common deployments use between one and five minutes. The right value depends on three factors:

1. The quality of time synchronisation. A well-managed network with chrony or the Windows Time service can keep drift well under a second, so a one- or two-minute skew is generous.
2. The assertion lifetime. A five-minute assertion with a five-minute skew doubles the effective window. Short-lived assertions argue for a small skew.
3. The replay-control posture. The consumed-ID cache is the primary replay defence, but a smaller time window reduces the period during which a captured assertion is useful. See [[29-Assertion-Replay]].

> [!important]+ Document the value and review it
>
> Write the chosen skew in the SP configuration with a comment explaining why. Review it when the federation changes or after an incident. An undocumented tolerance tends to grow over time as operators try to fix login failures without diagnosing the clock.

## 5. Verifying time synchronisation

Check both the IdP and the SP host. On Linux, `timedatectl` shows the synchronisation status and `chronyc tracking` shows the offset when chrony is in use. On Windows, `w32tm /query /status` shows the time service state.

```bash
# Linux: show whether the system clock is synchronised.
timedatectl status

# Linux with chrony: show the current estimated offset.
chronyc tracking
```

```powershell
# Windows: query the Windows Time service status.
w32tm /query /status
```

Purpose: confirm that both federation hosts have a reliable time source before tuning skew. Prerequisites: `systemd-timesyncd` or chrony on Linux, and the Windows Time service on Windows. Explanation: `timedatectl status` reports the synchronisation state and the configured time zone. `chronyc tracking` reports the last offset and frequency. `w32tm /query /status` reports the source and last synchronisation time. Expected output format: a status block containing a synchronised flag or an offset in seconds. Error handling: if no source is configured, fix that before changing SAML settings. Security considerations: use an trusted internal time source where possible; an attacker who controls time can affect validity decisions. Limitations: these commands are illustrative and `NOT_TESTED` here. Testing: compare the reported offsets on both hosts in the lab.

## 6. Implementation patterns

A maintained toolkit validates the SAML time conditions in strict mode. The python3-saml project states that strict mode validates Conditions. Do not disable strict mode to work around a time problem; correct the clock or adjust the tolerance in a documented way.

When a deployment needs an explicit check, use a small helper rather than scattering comparison logic through the code. The function below parses UTC timestamps and applies symmetric skew. It is ordinary time arithmetic, not cryptography, so it is safe to implement directly.

```python
from datetime import datetime, timedelta, timezone


def parse_utc(value: str) -> datetime:
    """Parse an xs:dateTime string and return an aware UTC datetime."""
    text = value.strip()
    if text.endswith("Z"):
        text = text[:-1] + "+00:00"
    parsed = datetime.fromisoformat(text)
    return parsed.astimezone(timezone.utc)


def within_window(not_before, not_on_or_after, skew_seconds: int = 120) -> bool:
    """Return True when now falls inside the window with symmetric skew."""
    now = datetime.now(timezone.utc)
    skew = timedelta(seconds=skew_seconds)
    if not_before is not None and parse_utc(not_before) > now + skew:
        return False
    if not_on_or_after is not None and now - skew >= parse_utc(not_on_or_after):
        return False
    return True
```

Purpose: check a SAML validity window with a bounded, symmetric tolerance. Prerequisites: Python 3.11 or newer for `fromisoformat` with offsets, or an ISO 8601 parser such as `isodate` on older versions. Explanation: `parse_utc` normalises a trailing `Z` to an explicit UTC offset. `within_window` applies the skew on both ends. The comparison at the upper end uses `>=` because `NotOnOrAfter` is exclusive: at exactly that instant the assertion is no longer valid. Expected output: `True` for a fresh assertion and `False` for one too early or too late. Error handling: an unparsable timestamp must cause rejection, not default acceptance. Security considerations: keep the skew small and constant; never accept a missing required timestamp. Limitations: this helper does not replace the toolkit's full validation; it illustrates the arithmetic only. It is `NOT_TESTED` in this environment. Testing: feed timestamps two minutes outside each boundary and confirm the expected result.

## 7. Metadata time fields

SAML metadata also carries time values. `validUntil` marks the point after which the metadata must not be used, and `cacheDuration` says how long a consumer may cache it. These fields protect against stale trust information, including old signing certificates. A metadata refresh that ignores `validUntil` can leave an SP trusting a key that the IdP has retired. See [[05-Metadata]] and [[10-Metadata-Exchange]].

Apply the same principle: a small skew is acceptable for metadata, but an expired document must be refreshed. Unlike assertion windows, metadata lifetimes are usually days or weeks, so a one-minute skew is irrelevant to security and useful for operational smoothness.

## 8. Security analysis

### 8.1 Assets and trust boundaries

The asset is the validity decision for a bearer assertion. The trust boundary includes the time source, which is often overlooked. An attacker who can shift a host's clock can extend the life of a captured assertion or cause a denial of service by making all assertions appear invalid.

### 8.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Acceptance after expiry | SP clock behind IdP | NTP, small skew, upper-bound check |
| Rejection of fresh assertion | SP clock ahead of IdP | NTP, small skew, lower-bound check |
| Extended replay window | Large skew plus short assertion lifetime | Keep skew small, use consumed-ID cache |
| Stale metadata trusted | Ignoring validUntil | Enforce metadata expiry with refresh |
| Timestamp parsing failure | Unexpected offset or malformed value | Reject on parse error, use ISO 8601 parser |

### 8.3 Residual risk

Even perfect clocks leave a window between issuance and consumption. The IdP signs at one instant and the SP processes later. That delay is normal and is covered by the validity window. The remaining risk is interception and replay inside that window, which the consumed-ID cache addresses. Clock skew tuning cannot fix interception.

## 9. Common mistakes and misconceptions

- Increasing skew until a failing login works, without checking the time source.
- Applying skew to only one end of the interval.
- Treating `SessionNotOnOrAfter` as a condition for accepting the response. It limits the session after acceptance.
- Using a local time zone instead of UTC for comparisons.
- Assuming an assertion without `NotOnOrAfter` is always valid. Require it for bearer confirmations.
- Treating `IssueInstant` as an expiry field.
- Ignoring metadata `validUntil` while carefully validating assertion timestamps.

## 10. Relation to other validation topics

- [[16-NotBefore-and-NotOnOrAfter]] explains the time condition elements in detail.
- [[29-Assertion-Replay]] explains why a shorter window reduces replay risk.
- [[31-InResponseTo-Validation]] explains the pending-request lifetime that uses similar time reasoning.
- [[30-Audience-and-Recipient-Validation]] covers the other conditions checked alongside time.
- [[37-SAML-Assertion-Validation-Steps]] places the time check in the ordered sequence.
- [[33-Certificate-Management]] covers certificate validity, another time-dependent check.

## 11. Summary

SAML validity depends on timestamps, so both federation hosts must keep accurate time. Apply a small symmetric tolerance when comparing `NotBefore` and `NotOnOrAfter`, including the shorter subject confirmation value. Choose the tolerance from the quality of time synchronisation and the assertion lifetime, document it, and monitor clock drift. Enforce metadata expiry as well. Never use a large skew to mask an unsynchronised host, and never accept an assertion whose timestamps cannot be parsed.


## 11. Time synchronisation architecture

Reliable SAML time checks start with the host, not the application. A federation should use a small number of trusted time sources, reached through authenticated or otherwise protected channels where the threat model calls for it. On Linux, chrony or systemd-timesyncd maintains the clock and reports an offset through `chronyc tracking` or `timedatectl`. On Windows, the Windows Time service reports its source and last synchronisation through `w32tm /query /status`. Both hosts in a federation should be monitored, not just the SP.

Virtual machines need special attention. A paused and resumed VM can have a clock that jumps, and a snapshot restored from an old image can carry a stale clock until it synchronises. Containers inherit the host clock, so a host problem affects every container. Hypervisor time synchronisation should be enabled, but the guest should still run its own time daemon.

The monitoring target is drift, not just synchronisation status. A host can report itself synchronised while slowly drifting if the time source is poor. Alert when the absolute offset exceeds a small threshold, well below the SAML skew. That gives the operator time to correct the problem before assertions start failing. Record the offset in the same dashboard as SAML validation errors so a correlation is visible.

For high-assurance federations, consider a local time source under organisational control and authenticated time transfer. An attacker who can influence a public time source can shift a host's clock, which extends the usable life of a captured assertion or causes widespread denial of service. This is a rare but real concern in environments where time is a security input.

## 12. A worked false rejection

An IdP issues an assertion at 10:00:00 with `NotBefore` 09:59:00 and `NotOnOrAfter` 10:05:00. The SP host has drifted four minutes fast, so its clock reads 10:04:30 at real time 10:00:30. The assertion passes `NotBefore` easily. The upper check subtracts the configured two-minute skew, giving an effective limit of 10:03:00 on the SP's clock. Because 10:04:30 is later than 10:03:00, the SP rejects the assertion as expired, even though the IdP considers it valid.

The error appears as a time condition failure. An operator who increases skew to six minutes makes the test pass, but that also widens the window for a captured assertion by four minutes. The correct fix is to correct the SP clock and then restore the small skew. This example shows why skew is a tolerance for residual error, not a repair for a broken clock.

The opposite case is more dangerous. If the SP clock is four minutes slow, it reads 10:02:00 when the real time is 10:06:00. With a two-minute skew, the effective acceptance limit is 10:07:00 on its clock, so it accepts an assertion that expired at the IdP two minutes ago. No error appears. Only clock monitoring reveals the problem. This is the reason section 5 recommends checking offsets on both hosts rather than waiting for login failures.

## 13. Time fields beyond assertions

The SP should also enforce time on metadata. `validUntil` and `cacheDuration` are not parsed by every toolkit automatically; check the documentation of the library in use and add an explicit refresh job where needed. An expired metadata document may still contain a certificate the IdP has retired. Continuing to trust it allows an attacker with the old private key to sign acceptable assertions.

Session lifetime is a third time domain. `SessionNotOnOrAfter` tells the SP when to expire the local session. This value is usually hours, not minutes, and it is not a validation condition for the response. Confusing it with `NotOnOrAfter` on the assertion leads to sessions that end too early or too late.

Finally, logging timestamps should be UTC. A log line written in local time next to an assertion timestamp in UTC invites a false diagnosis. Standardise on UTC in the SP, keep the raw assertion timestamps in the log, and record the computed decision. That makes a later incident review straightforward.


## 14. Choosing skew for different assertion profiles

Not all SAML traffic has the same lifetime. An interactive web login may use a five-minute assertion, while a high-assurance application may issue one valid for sixty seconds. A batch or artifact flow may tolerate longer windows. The skew should be small relative to the shortest window the SP accepts.

A useful rule is to keep skew below ten percent of the assertion lifetime. For a five-minute assertion, a two-minute skew is already large, and a thirty-second skew is cleaner if the time sources are good. For a sixty-second assertion, a two-minute skew would exceed the entire lifetime and make expiry meaningless. In high-assurance deployments, invest in precise time synchronisation rather than a generous tolerance.

Document the value next to the configuration, with the date it was chosen and the observed host offset at that time. When an operator is tempted to raise it, the documented baseline makes the decision visible. A change to skew should go through the same review as a change to algorithm policy, because it affects the acceptance window for a bearer credential.

If different IdPs have different time quality, configure skew per IdP where the toolkit supports it, rather than raising a global value for everyone. A single unreliable partner should not widen the window for all partners. If the toolkit does not support per-IdP skew, improve that partner's time source or isolate it behind a separate SP instance with its own setting.

## 15. What to record when a time check fails

A time failure log should include the assertion ID, the issuer, `NotBefore`, `NotOnOrAfter`, the subject confirmation value, the SP time in UTC, the configured skew, and the decision. These fields let an operator reconstruct the comparison without capturing the assertion. Add the offset reported by the host's time daemon if the system can provide it.

Do not log only the error code. A code such as "assertion expired" does not say whether the SP clock is fast or the IdP issued a short window. With full fields, the comparison is immediate. In the worked example in section 12, the observed SP time and the effective limit make the four-minute drift obvious.

Track time failures as a metric over time. A sudden spike across many users points to a clock problem on one host. A single user failing while others succeed points to a stale assertion or a replay attempt. The distribution of failures is diagnostically useful.

## 16. Time and metadata refresh scheduling

Choose a metadata refresh interval shorter than `cacheDuration` and well before `validUntil`. A consumer that refreshes only after expiry will run with stale keys for a period. A consumer that refreshes too often wastes resources and may depend on an unavailable metadata endpoint.

A practical pattern is to refresh on a schedule, for example every twelve hours for metadata with a seven-day cache duration, and also refresh on demand when a signature failure suggests a recent rollover. On-demand refresh must use an allowlisted URL and a timeout. Do not let a failed signature trigger a fetch from an arbitrary address embedded in the message.

Keep a copy of the last known good metadata. If the source is temporarily unavailable, decide explicitly whether to continue with the cached copy until `validUntil` or to reject all logins. Continuing is usually preferable for availability, but only if the cached document has not expired. Rejecting is safer when a compromise is suspected. Make this a documented policy rather than an ad hoc reaction.


A closing operational note: record the skew value in the same deployment manifest as the IdP certificate and endpoint URLs. It is part of the security configuration even though it looks like a timing detail. When the manifest is reviewed, an unusual skew stands out next to the other trust settings. Changes to it should require the same approval as a change to the algorithm policy, because both define what the SP is willing to accept.
## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [W3C XML Schema Part 2: Datatypes, dateTime](https://www.w3.org/TR/xmlschema-2/#dateTime) — W3C. Accessed 2026-11-27.
- [NIST Network Time Protocol guidance](https://csrc.nist.gov/) — NIST. Accessed 2026-11-27.
