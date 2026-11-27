---
title: SAML Assertion Replay
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - replay
  - assertion-id
  - session-security
  - validation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Assertion Replay

> [!info]+ Key idea
>
> Assertion replay is the reuse of a valid signed SAML response or assertion to create a second session. Time windows make replay harder but do not prevent it. A service provider must record the IDs it has already consumed and reject any assertion or message whose ID appears again while it is still valid.

## 1. Introduction: a signed message is a reusable credential

A SAML assertion is a bearer credential. Whoever can present it to the assertion consumer service (ACS) can obtain a session, provided the signature and conditions check out. Unlike a password, the assertion is not something the user types; it travels through the browser as a base64 form field. Anyone who can capture that field can copy it.

Replay is the act of presenting the same captured message again. The attacker does not need the IdP's private key and does not need to alter the XML. The original signature remains valid because the bytes are unchanged. If the assertion is still inside its time window and the SP has no memory of having consumed it, the attacker gets a session as the victim.

> [!warning]+ Authorized practice only
>
> Replay tests must run against a local or explicitly authorized SP with synthetic identities. Capturing a real user's SAML response and replaying it is an attack, not an exercise. Build the lab described in [[38-Local-IdP-SP-Setup]] first.

Replay matters because SAML was designed for browser redirects. The message passes through a URL or a form post that may be stored in browser history, proxy logs, referrer headers, or malware on the endpoint. The protocol assumes the browser is the intended channel, but it does not assume the browser is the only place a copy can exist. The SP therefore has to enforce single use.

## 2. What limits replay today

SAML 2.0 includes several time-based fields that narrow the replay window. A reader should know them before adding the controls that close the gap.

- `NotBefore` and `NotOnOrAfter` on `<saml:Conditions>` define when the assertion as a whole is valid. An assertion outside this interval is invalid.
- `NotOnOrAfter` on `<saml:SubjectConfirmationData>` limits how long the subject confirmation, and therefore the bearer assertion, may be used. This is often shorter than the conditions window.
- `SessionNotOnOrAfter` on `<saml:AuthnStatement>` tells the SP when the resulting session should expire. It is not a replay control; it limits session lifetime.
- `IssueInstant` on the response or assertion records when the IdP created the message.

These fields are mandatory for a correct SP to check. They ensure that a message captured yesterday cannot be used today if its window has closed. But they do not prevent replay inside the window. Typical windows range from a few minutes to an hour, which is ample time for an automated attacker. A captured assertion with a five-minute lifetime can be replayed many times in those five minutes.

> [!note]+ Bearer versus holder-of-key
>
> SAML subject confirmation supports different modes. The bearer mode, `urn:oasis:names:tc:SAML:2.0:cm:bearer`, is the common web mode and is replayable by design. A holder-of-key mode binds the assertion to a key the subject controls, which changes the threat model but is rarely used in browser SSO. See [[13-Issuer-and-Subject]] for subject structure.

## 3. Attack scenarios

### 3.1 Captured response from browser history or logs

An attacker with access to a browser profile, a shared workstation, or a proxy log can extract the `SAMLResponse` field. If the user's session at the SP has ended but the assertion window is still open, the attacker posts the same field to the ACS and obtains a session. No modification is needed.

### 3.2 Response replay to a second SP

An assertion intended for one service provider includes an `<saml:AudienceRestriction>` naming that SP. A different SP should reject it. If a misconfigured SP skips audience validation, the assertion can be replayed there. This is why audience checks and replay checks are complementary; see [[30-Audience-and-Recipient-Validation]].

### 3.3 Unsolicited and IdP-initiated responses

An SP that accepts any signed response without checking `InResponseTo` will accept a response the attacker obtained from a separate IdP session. The attacker starts a login at the IdP as themselves or the victim, captures the response, and posts it to the SP at a chosen moment. Request correlation limits this path; see [[31-InResponseTo-Validation]].

### 3.4 Logout message replay

Single logout messages are also signed and replayable. A captured `<samlp:LogoutRequest>` can be replayed to force repeated logout attempts, and a captured `LogoutResponse` can confuse logout state. The same ID-based defence applies to logout messages. See [[09-Single-Logout-Service]] and [[26-Single-Logout-Profile]].

### 3.5 Attack flow

```mermaid
flowchart TD
  A["User authenticates at IdP"] --> B["Browser posts signed response to SP"]
  B --> C["Attacker captures SAMLResponse field"]
  C --> D["Original session expires"]
  D --> E["Attacker posts captured field again"]
  E --> F["SP checks signature and time"]
  F --> G{"Assertion ID already consumed?"}
  G -->|No| H["Session created for victim"]
  G -->|Yes| I["Response rejected"]
```

The decision at G is the control this note adds. Without a consumed-ID record, every replay reaches H.

## 4. The consumed-ID defence

The reliable defence is a replay cache: a short-lived store of identifiers the SP has already processed. The rule is simple. On receipt, derive the identifiers, check whether they are already in the store, and if not, store them atomically and proceed. If they are present, reject.

### 4.1 Which identifiers to store

- The `ID` attribute of the assertion, `<saml:Assertion ID="...">`. This is the most important value because the assertion carries the identity and attributes.
- The `ID` of the response message, `<samlp:Response ID="...">`. Signed logout requests and responses also have IDs.
- The ID of the outgoing `<samlp:AuthnRequest>` for request correlation, stored separately as a pending request rather than a consumed ID.

The python3-saml toolkit provides helper methods for these values. `get_last_assertion_id()` returns the ID of the last processed assertion, `get_last_message_id()` returns the ID of the last processed response message, and `get_last_request_id()` returns the ID of the last generated request. The project documentation recommends checking that the current ID is not in the list of already processed IDs to prevent replay.

### 4.2 How long to keep IDs

Keep an ID until the message can no longer be accepted. That means until its latest validity time plus the SP's allowed clock skew. For an assertion, use `NotOnOrAfter` from the subject confirmation and the conditions, take the later value, and add the configured skew. The python3-saml toolkit exposes `get_last_assertion_not_on_or_after()` for the subject confirmation value when strict mode is active. After that point the assertion is expired by time alone, so the cache entry can be removed.

A common mistake is to keep IDs forever. This grows storage without bound and provides no extra security, because expired assertions fail the time check anyway. A short retention window also limits the privacy impact of storing identity-linked identifiers.

### 4.3 Atomic check and store

In a single-process application, a local dictionary with a lock is enough. In a horizontally scaled deployment, the store must be shared, for example Redis or a database table. The check and the insert must be one atomic operation. Two requests that arrive at the same time with the same assertion must not both see an empty cache. Use a `SETNX` style operation or a unique constraint on the ID column and handle the duplicate-key error as a rejection.

```python
import redis
from onelogin.saml2.auth import OneLogin_Saml2_Auth

# The cache is shared across SP instances. A local dict breaks under scaling.
cache = redis.Redis.from_url(os.environ["REDIS_URL"])

auth = OneLogin_Saml2_Auth(req)
auth.process_response()
if auth.get_errors():
    raise ValueError("SAML response rejected")

assertion_id = auth.get_last_assertion_id()
message_id = auth.get_last_message_id()

if not assertion_id or not message_id:
    raise ValueError("Missing identifiers")

# Keep the key only as long as the assertion could still be accepted.
# A fixed short TTL is used here for clarity; a production system derives it
# from get_last_assertion_not_on_or_after() plus configured clock skew.
ttl_seconds = 600
keys = [f"saml:assertion:{assertion_id}", f"saml:message:{message_id}"]

pipe = cache.pipeline()
for key in keys:
    pipe.set(key, "1", ex=ttl_seconds, nx=True)
results = pipe.execute()

if not all(results):
    raise PermissionError("Replayed SAML message rejected")

if not auth.is_authenticated():
    raise PermissionError("Not authenticated")

session["name_id"] = auth.get_nameid()
```

Purpose: reject an assertion whose ID was already consumed, using a shared atomic store. Prerequisites: Python 3, `redis` client, `python3-saml`, a Redis instance, and strict mode in the toolkit settings. Explanation: `set(..., nx=True)` returns true only when the key did not exist, so a replay fails `all(results)`. The TTL matches the acceptance window. Expected output: first presentation sets both keys and creates a session; second presentation within the TTL raises `PermissionError`. Error handling: a Redis outage must fail closed, not open; catch connection errors and reject. Security considerations: derive the TTL from the assertion time window rather than a hard-coded value, and never log the full assertion. Limitations: illustrative code, `NOT_TESTED` in this environment. Testing: replay a captured lab response twice and confirm the second attempt is rejected.

### 4.4 Where to place the check

The replay check must happen after signature and condition validation and before session creation. If it happens earlier, an attacker can poison the cache with invalid messages and cause a denial of service against legitimate users. If it happens later, a session may already exist when the replay is detected. The correct position is in the same atomic step that finalises the login.

## 5. Request correlation as a second defence

Replay of an unsolicited response is limited by `InResponseTo`. The SP records the ID of every outgoing `AuthnRequest` in a pending store. When a response arrives, it must carry an `InResponseTo` value that matches one of those IDs, and the SP removes the entry on first use. A captured response then fails because its request ID was already consumed. In python3-saml strict mode, `get_last_response_in_response_to()` exposes the value from the processed response for comparison.

>See [[31-InResponseTo-Validation]] for the full rules, including the IdP-initiated exception. An SP that allows unsolicited responses must apply the replay cache even more carefully, because there is no request ID to bind to.

## 6. Detection and monitoring

Replay attempts leave traces. Useful signals include:

- Two responses with the same assertion ID within a short interval.
- A response whose `InResponseTo` refers to a request that was already used.
- A spike in rejected responses at the ACS endpoint.
- A successful login from an unusual location shortly after another login for the same subject.

Log the assertion ID, message ID, issuer, subject identifier, source address, and result. Do not log the base64 response itself. Aggregation over these fields detects both replays and brute-force probing. Retention should follow the organisation's privacy policy, because the subject identifier is personal data.

> [!important]+ A signature log alone is not enough
>
> A replayed assertion has a perfectly valid signature. If the only monitoring is "signature verification failures," a replay attack produces no alert. The consumed-ID store must emit its own metric.

## 7. Security analysis

### 7.1 Assets and trust boundaries

The assets are the user session and the identity asserted in the message. The trust boundary is the ACS endpoint, which is public and receives attacker-controlled input. The replay cache is a security control and must be protected like one: an attacker who can delete or flush cache entries can re-enable replay.

### 7.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Replay inside time window | Reuse captured `SAMLResponse` | Consumed-ID cache with atomic insert |
| Replay after cache expiry | Wait beyond TTL | Derive TTL from assertion validity plus skew |
| Race across instances | Two requests at once | Shared store with atomic set or unique constraint |
| Cache flushing | Attacker deletes keys | Restrict cache admin access, authenticate writes |
| Poisoning with invalid messages | Store IDs before validation | Check IDs only after full validation |
| Replay of logout messages | Reuse `LogoutRequest` | Apply same ID cache to logout IDs |

### 7.3 Residual risk

If the attacker captures the assertion and uses it before the legitimate user does, the SP cannot tell which presentation is the genuine one. Both carry a valid signature. The SP can only enforce single use; it cannot enforce first use by the right browser. Stronger protection requires binding the assertion to the TLS connection or to a key held by the client, which moves beyond standard browser SSO. This is a known limit of bearer assertions, not a configuration mistake.

## 8. Common mistakes and misconceptions

- Believing that `NotOnOrAfter` prevents replay. It only closes the window.
- Storing only the response ID and not the assertion ID. A new response can wrap the same assertion.
- Using a separate check and write, which allows a race between two simultaneous requests.
- Keeping IDs forever. Expired messages are already rejected by time checks.
- Letting a cache outage fall open. It must fail closed.
- Running with `strict` disabled. The helper methods that expose the assertion validity window depend on strict processing.
- Assuming TLS protects against replay. TLS protects the channel, not a message copied out of it.

## 9. Relation to other validation topics

Replay is one part of a complete validation chain. Related notes:

- [[28-Signature-Validation-Errors]] covers failures in the cryptographic stages.
- [[30-Audience-and-Recipient-Validation]] ensures the assertion was meant for this SP.
- [[31-InResponseTo-Validation]] binds the response to a request.
- [[32-Clock-Skew]] explains how to choose the time margin used in TTL calculation.
- [[27-XML-Signature-Wrapping]] covers an attack that can change which assertion is consumed.
- [[09-Single-Logout-Service]] applies the same replay discipline to logout messages.
- [[37-SAML-Assertion-Validation-Steps]] gives the ordered sequence that includes the replay check.

## 10. Summary

SAML assertions are bearer credentials, and a captured assertion can be replayed until its time window closes. Time conditions reduce but do not remove the risk. Record the IDs of consumed assertions and messages in a shared, atomic, short-lived store, reject duplicates, and derive the retention period from the assertion validity window plus clock skew. Combine the replay cache with signature, issuer, audience, destination, time, and InResponseTo validation. Never create a session from an assertion that failed any check.


## 11. Replay protection across distributed service providers

A single-process SP can use a local dictionary for consumed IDs. A real service often runs several instances behind a load balancer. The replay cache must then be shared, and the check-and-insert must be atomic across all instances. Otherwise an attacker can send the same assertion to two instances at the same time. Both see an empty cache entry, and both create a session.

Redis is a common choice. A single `SET key value NX EX ttl` command performs the test and the insert in one operation. A relational database works too, with a unique constraint on the identifier and careful handling of the duplicate-key error. Do not implement the check as two separate operations; the gap between them is exactly the race an attacker needs.

The cache itself is a security control. Restrict administrative access to it. An attacker who can delete keys can re-enable replay of any assertion still inside its time window. Use a dedicated cache or a dedicated key prefix with its own access policy, and alert on bulk deletes. Treat a cache outage as a failure of authentication, not as a reason to skip the check.

Expiry aligns with the assertion window. Keep an entry until the latest time at which the assertion could be accepted, plus the configured clock skew, then let it lapse. Keeping entries longer offers no security benefit and stores identity-linked data for longer than necessary. The python3-saml helper `get_last_assertion_not_on_or_after()` gives the subject confirmation limit in strict mode; use the later of that value and the conditions value.

## 12. A worked incident

Consider a federation where an attacker captures a response from a user on a shared workstation. The assertion has a five-minute window. The attacker posts it within that window. The SP verifies the signature, confirms the audience and destination, and sees that the time window is still open. If the SP has no consumed-ID cache, the attacker gets a session. The logs show two successful logins for the same subject from different addresses within seconds, which is the only evidence.

With a replay cache, the first presentation inserts the assertion ID and message ID. The second presentation finds both keys and is rejected before session creation. The log now has a clear signal: a replay rejection with the same identifiers as a recent success. That is a high-value detection because it is unambiguous. A signature failure can be a configuration mistake; a duplicate assertion ID inside the acceptance window is not.

The incident also shows why request correlation helps. If the SP issued only one AuthnRequest for the user's session, the pending store has one entry. The attacker's replay refers to that same request ID, which was removed on first use. Even without the replay cache, correlation would have rejected the second presentation. The two controls overlap but are not identical: correlation also stops injected responses that were never requested, while the replay cache also stops responses in flows where no request ID exists.

## 13. Interaction with session management

Replay protection ends at session creation. After that, the SP's session management takes over. `SessionNotOnOrAfter` from the `AuthnStatement` should cap the session lifetime. The session identifier must be regenerated at login to prevent session fixation. If the SP keeps the pre-login session identifier, an attacker who set that identifier in the victim's browser can ride the authenticated session. See the session notes in the Authentication folder.

Logout introduces a second identifier to track. The NameID and SessionIndex from the assertion are used to correlate logout requests across systems. A replayed logout message can disrupt a user, so apply the same consumed-ID discipline to logout message IDs. See [[26-Single-Logout-Profile]].

A final consideration is the audit trail. Store the assertion ID, message ID, subject, issuer, source address, and result for each login attempt. These fields let an investigator reconstruct a replay without keeping the assertion itself. Apply the organisation's retention policy, because the subject identifier is personal data. Never log the base64 field or the full XML.


## 14. Common questions about replay defence

Does a shorter assertion lifetime remove the need for a replay cache? No. A lifetime of two minutes still allows many automated submissions. The cache is the only control that makes an assertion single use. Time limits and single-use records solve different problems.

Should the SP store the raw assertion hash as well as the ID? The ID is the identifier the IdP guarantees to be unique per assertion. A hash of the full document changes if whitespace or encoding changes, which can cause inconsistent detection. Store the ID. If the deployment needs a secondary key, store a hash of the signed bytes, not a hash of a reserialised copy.

Can an attacker guess an assertion ID and poison the cache? Assertion IDs are generated by the IdP and should have high entropy. If an IdP uses predictable IDs, a cache-poisoning denial of service is possible. Check that the IdP uses random identifiers. The SP should also bind cache keys to the issuer, so a value from one IdP cannot collide with a value from another.

What happens when the cache is unavailable? The SP must reject. Falling open turns a cache outage into a replay window. A short outage during a login wave is preferable to accepting a captured credential. Alert on cache failures and treat them as authentication incidents.

## 15. Testing replay handling in the lab

1. Complete a login and capture the base64 `SAMLResponse` field.
2. Let the original session expire or clear the browser cookies.
3. Post the captured field again to the ACS endpoint through a local form. Confirm rejection and no session.
4. Repeat the post immediately from two different browser sessions at the same time. Confirm only one succeeds, which verifies atomic insertion.
5. Wait beyond the cache TTL and post again. The assertion should now fail the time check even though the cache entry is gone. Confirm that the time check, not the cache, is the rejecting control at that point.
6. Inspect the logs and confirm the replay rejection is distinguishable from a signature failure.

Record only identifiers and outcomes. See [[Signed-Assertion-Validation-Lab]] for the full negative test matrix.


One more operational detail is worth noting. The consumed-ID cache should be keyed by issuer as well as identifier. Two IdPs may, by coincidence or by poor random generation, issue the same identifier. Without the issuer in the key, a value from one federation could suppress a legitimate login from another. A key of the form `saml:<issuer-hash>:<assertion-id>` avoids that collision. The same reasoning applies to the pending-request store when an SP supports several IdPs. Keep issuer scoping consistent across both stores so that correlation and replay checks refer to the same trust anchor.
## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [MITRE CWE-294: Authentication Bypass by Capture-replay](https://cwe.mitre.org/data/definitions/294.html) — MITRE. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
