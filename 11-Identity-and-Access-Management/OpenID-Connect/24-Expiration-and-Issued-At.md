---
title: Expiration and Issued At
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - id-token
  - claims
  - time
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7519
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Expiration and Issued At

> [!info]+ Key idea
>
> The expiration claim sets the last moment at which an ID token may be accepted, and the issued-at claim records when the provider created it. A relying party must reject expired tokens and treat both values with a small, deliberate allowance for clock differences between machines.

## Introduction

Time is one of the simplest and most important security controls in an ID token. A statement about an authentication event is useful only for a short window. After that window, the account may have been disabled, the user may have signed out, or the token may have been stolen. The expiration claim limits the window.

The issued-at claim records when the token was created. It does not prove that the user was present at that moment; that role belongs to the authentication time claim described in [[25-Nonce-and-Auth-Time]]. Issued-at is useful for detecting tokens that are implausibly old or implausibly new, and for troubleshooting.

This note explains how time is represented in JWTs, what each time claim means, how to choose a clock allowance, and how to implement the checks with maintained libraries. It also explains why token expiration and application session expiration are different controls that must both be present.

## How Time Is Represented

JWT claims use a number format called NumericDate. A NumericDate is the number of seconds that have passed since 1 January 1970 at 00:00:00 Coordinated Universal Time, not counting leap seconds. This reference point is called the Unix epoch. The value is an integer in most tokens, although the specification permits a non-integer value.

For example, the value `1764227200` represents a point in late November 2026. A human-readable date is more convenient for people, but machines prefer a number because comparison is a single arithmetic operation. Libraries convert the number to a local time object when needed.

A common beginner error is to treat the value as milliseconds. JWT NumericDate values use seconds. A millisecond value would be about one thousand times too large and would appear to expire decades in the future. If a token never expires in your tests, check this first.

## The Time Claims at a Glance

The following table lists the time-related claims that matter in OpenID Connect.

| Claim | Name | Required when | Purpose |
|---|---|---|---|
| `exp` | Expiration time | Always in an ID token | Latest acceptable time |
| `iat` | Issued at | Always in an ID token | Time the token was created |
| `nbf` | Not before | Optional | Earliest acceptable time |
| `auth_time` | Authentication time | When requested or when `max_age` is used | Time of the actual user authentication |

All four use NumericDate values. The expiration and issued-at claims are required by OpenID Connect Core 1.0 for ID tokens. A relying party should reject a token that lacks either one.

## Expiration Time in Depth

### What Expiration Means

The expiration claim names a moment after which the token must not be accepted. Verification checks whether the current time is earlier than that value. The comparison is not inclusive in most library implementations: at the exact expiration second the token is considered expired.

Short lifetimes are a deliberate design choice. An ID token is a proof of a past authentication event. The older the event, the weaker the proof, because the user may have left, changed roles, or been deprovisioned. A typical ID token lifetime is a few minutes. Some providers issue tokens valid for one hour; that is still short compared with an application session that lasts a working day.

A short lifetime limits the value of a stolen token. If an attacker captures a token from a network trace or a log file, they can use it only until it expires. This is one reason to avoid long-lived ID tokens and to keep them out of URLs and logs.

### Expiration Is Not Revocation

An unexpired token cannot be revoked by the relying party. Once issued and signed, it remains valid until its expiration time, wherever it is presented. Revocation endpoints exist for access and refresh tokens, but they do not invalidate a signed ID token that is already in someone's hands.

This limitation is a strong argument for short lifetimes and for a separate local session that can be terminated immediately. When a user clicks sign out, the relying party destroys its own session. It cannot make a previously issued ID token unusable, but it no longer accepts it as the basis of a session.

### Clock Skew and Leeway

Two machines rarely agree on the exact time. Network time synchronization keeps them close, but small differences remain. If a relying party's clock runs a few seconds ahead of the provider's clock, it may reject a token that is still valid at the provider. To avoid this, libraries accept a leeway value, usually called clock tolerance, that extends the accepted window.

A leeway of thirty to sixty seconds is common in lab and enterprise deployments. Larger values weaken the control. A five-minute leeway effectively adds five minutes to every token lifetime, which may be more than the lifetime itself. Choose the smallest value that accommodates your measured clock difference, and keep time synchronization healthy with a network time protocol daemon.

## Issued At in Depth

The issued-at claim records when the provider created the token. It is not a measure of freshness by itself. A token issued thirty seconds ago is not necessarily safer than one issued two minutes ago if the attacker stole it at the moment it was issued.

Issued-at is most useful in combination with expiration. The difference between the two values tells you the intended lifetime. If a token claims an issued-at time many hours in the past and an expiration time far in the future, the provider may be misconfigured, or an attacker may be experimenting with claim values. A relying party can add a sanity check that rejects tokens whose lifetime exceeds a locally configured maximum.

Another useful check is against the future. A token with an issued-at time well ahead of the local clock is suspicious. A small leeway allows for clock skew. A large difference suggests that the token was crafted or that the provider's clock is broken. Treat that as a rejection, not a warning.

> [!note]+ Issued at versus authentication time
>
> Issued-at says when the token was minted. Authentication time says when the user actually proved their identity. A single sign-on session can produce a new token with a recent issued-at value even though the user logged in hours ago. Use authentication time, not issued-at, when you need to know how recent the login was.

## Not Before and Authentication Time

The not-before claim, `nbf`, sets the earliest time at which a token may be accepted. It is optional and appears less often in ID tokens. When present, the relying party must reject the token until that moment. This claim is useful when a token is created in advance but should only become usable later.

The authentication time claim, `auth_time`, records the moment of the actual authentication event. It becomes required when the request includes the `max_age` parameter or asks for the `auth_time` claim. A relying party that requests a fresh login must check that the authentication time is close enough to the current time. [[25-Nonce-and-Auth-Time]] explains that check in detail.

## A Token Timeline

The diagram below shows how the time claims relate to each other and to the acceptance window.

```mermaid
flowchart TD
  A["Authentication event at auth_time"] --> B["Token created at iat"]
  B --> C["Optional not-before at nbf"]
  C --> D["Acceptance window"]
  D --> E["Expiration at exp"]
  E --> F["Reject after exp plus leeway"]
  G["Current time must fall inside acceptance window"] --> D
```

The authentication event comes first. The token is created afterwards, sometimes much later in a single sign-on session. The acceptance window is bounded by expiration. The current time at the relying party must fall inside that window, with a small leeway at each boundary.

## Practical Validation Code

### Python with PyJWT

Purpose: verify expiration and issued-at claims with a maintained library and a deliberate leeway. Prerequisites: Python 3.9 or later and a synthetic ID token. Dependencies: `PyJWT` and `requests`. Installation: `python -m pip install PyJWT requests`. The expected values come from environment variables; the leeway comes from configuration.

```python
import os
import jwt
import requests

issuer = os.environ["OIDC_ISSUER"]
client_id = os.environ["OIDC_CLIENT_ID"]
token = os.environ["OIDC_ID_TOKEN"]
leeway = int(os.environ.get("OIDC_CLOCK_LEEWAY", "30"))

metadata = requests.get(
    issuer.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
jwks = requests.get(metadata["jwks_uri"], timeout=10).json()
key = jwt.algorithms.RSAAlgorithm.from_jwk(jwks["keys"][0])

claims = jwt.decode(
    token,
    key,
    algorithms=["RS256"],
    issuer=issuer,
    audience=client_id,
    leeway=leeway,
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(claims["exp"], claims["iat"])
```

The `leeway` argument extends the accepted window at both ends. The `require` option forces the presence of expiration and issued-at. Expected output format: two integers on one line, the expiration followed by the issued-at time. An expired token raises `ExpiredSignatureError`. A token with an issued-at time too far in the future raises `ImmatureSignatureError`. A network failure raises a `requests` exception.

Security considerations: keep the leeway small and measured. Do not set it to a large value to make flaky tests pass. Limitations: this snippet does not check authentication time or nonce. Testing: generate a token with a one-second lifetime in the local provider, wait two seconds, and confirm rejection. Then set a leeway of five seconds and confirm that the same token is accepted, demonstrating the effect of the setting.

### Node.js with jose

Purpose: apply the same time checks in a Node.js relying party. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = process.env.OIDC_ISSUER;
const clientId = process.env.OIDC_CLIENT_ID;
const token = process.env.OIDC_ID_TOKEN;
const tolerance = Number(process.env.OIDC_CLOCK_TOLERANCE ?? "30");

const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));
const { payload } = await jwtVerify(token, JWKS, {
  issuer,
  audience: clientId,
  algorithms: ["RS256"],
  clockTolerance: tolerance,
  requiredClaims: ["iss", "sub", "aud", "exp", "iat"],
});
console.log(payload.exp, payload.iat);
```

The `clockTolerance` option controls leeway in seconds. Expected output is the two time values. A thrown error indicates a claim failure. Security considerations and limitations match the Python example. Testing: repeat the short-lived token experiment and confirm that the tolerance changes the result.

## Expiration and Application Sessions

An application session is a local record that says this browser is signed in. It is created after the ID token is validated and is stored in a server-side session store with a cookie that holds only a random session identifier. The session lifetime is a separate decision from the ID token lifetime.

A typical design uses an ID token that is valid for five minutes but an application session that lasts eight hours with idle timeout. The short token lifetime reduces the value of a stolen token. The longer session gives the user a practical working day without repeated logins. When the session expires, the user starts a new OpenID Connect flow, which produces a fresh token.

The risky design is to keep the ID token in the browser and treat it as the session. That design loses the ability to end the session on the server, exposes the token to scripts, and ties session length to token length. Use a local session instead, as described in [[38-OIDC-Session-Creation]].

Refresh tokens can extend access without repeating the user interaction. Their handling is a separate topic covered in [[18-Refresh-Token-Usage]] and in the OAuth 2.0 notes at `OAuth2/40-Refresh-Token-Handling.md`. RFC 9700 requires refresh tokens issued to public clients to be sender-constrained or rotated, and that rule applies to OpenID Connect clients that request them.

## Clock Synchronization in Detail

Every time check depends on the relying party knowing the correct time. A machine whose clock is wrong by minutes will reject valid tokens or accept expired ones. The fix is not a larger leeway but a healthy time source.

Use a network time protocol service on every host that validates tokens. Virtual machines and containers need particular attention, because their clocks can drift after a pause or a snapshot restore. Check that the host and the guest agree, and that a container is not using a frozen clock source. Monitor the offset and alert when it exceeds a threshold well below your leeway. If your measured offset is two seconds and your leeway is thirty seconds, you have room to detect a developing problem before it causes failures.

Clock problems often appear as intermittent authentication failures. A token works on one application server and fails on another, or fails in the morning and works after a time update. When you see that pattern, compare the clocks of the provider and each relying party before changing any validation code. Log the current time, the token expiration, and the configured leeway so that the comparison is possible.

Leeway is a tolerance, not a repair. It should absorb ordinary drift, not compensate for a host that has no time synchronization. A large leeway also creates a real window in which an expired token is accepted, and an attacker who can capture tokens will use any available window.

## Choosing Token Lifetimes

The right lifetime balances security against user experience and replay risk. The following table gives starting points for common scenarios. Treat these as examples to reason from, not universal rules.

| Scenario | Suggested ID token lifetime | Reasoning |
|---|---|---|
| Administrative console | Two to five minutes | High value target; short window for stolen tokens |
| Ordinary business application | Five to fifteen minutes | Balance between replay risk and login frequency |
| Read-only public portal | Fifteen to sixty minutes | Lower impact; longer sessions are acceptable |
| Automated service client | Provider default, often five minutes | Client can repeat the flow cheaply |

When a provider issues a token with a lifetime longer than your policy allows, you can reject tokens whose issued-at and expiration difference exceeds a configured maximum. This is an application-side control that does not require changing the provider. Implement it as a separate check after standard verification and record the rejection reason in logs.

If your application needs long sessions, do not extend the ID token. Extend the local session and start a fresh OpenID Connect flow when stronger assurance is needed. A new flow produces a fresh token with a fresh authentication time, which is exactly what a sensitive operation should require.

## Lab Exercise: Observing Time Failures

Purpose: demonstrate that expiration is enforced and that leeway changes the outcome. Prerequisites: a local test provider, a synthetic client registration, and the Python validation code from this note. Dependencies: `PyJWT`, `requests`, and the `jq` command line tool for reading token claims. Installation follows the code section above. Use only synthetic identities.

Procedure. Sign in as `alice-test` and capture the ID token in an environment variable named `OIDC_ID_TOKEN`. Read the time claims from the token by decoding it for inspection only, and record the difference between expiration and issued-at. This decoding step is a diagnostic; it is not validation.

```bash
export OIDC_ID_TOKEN="$(cat /tmp/lab-id-token.txt)"
echo "$OIDC_ID_TOKEN" | cut -d '.' -f 2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq '{iat, exp}'
python id_token_check.py
```

The expected output format is a JSON object with two integer values, followed by the validation result. Next, ask the provider to issue a token with a lifetime of one second, wait several seconds, and run the validation again. The expected result is an expiration error. Then set `OIDC_CLOCK_LEEWAY` to a value larger than the wait and repeat. The token is accepted, which shows the exact effect of leeway.

Error handling: if the provider does not allow short lifetimes, create a synthetic token with a local signing key for this experiment and validate it against that key. Do not modify a production token. If `jq` is not installed, use the Python inspection example in [[21-JWT-Structure-and-JOSE]] instead.

Security considerations: never paste a real token into a shell history or a shared terminal. Write it to a temporary file with restrictive permissions and delete it during cleanup. Limitations: this exercise tests time claims only. Include nonce, signature, and audience in [[ID-Token-Validation-Lab]].

## Time Claims in Logout and Revocation

Time checks also matter at the end of a session. OpenID Connect logout tokens carry an expiration claim and an issued-at claim, and a relying party that receives a back-channel logout token should apply the same limits as for an ID token. An expired logout token must not be honoured, because an attacker could otherwise replay an old logout message to disrupt sessions.

When a client revokes an access token at the provider, revocation takes effect immediately for that token. A previously issued ID token is unaffected and remains valid until its expiration. This difference is another reason to keep ID tokens short lived and to rely on the local session for immediate sign-out. [[39-OIDC-Logout-Implementation]] covers the local cleanup steps.

## Working with NumericDate Values

Application code sometimes needs to convert a NumericDate into a readable value for logs or for a user interface. The conversion should be done by a standard library, not by manual arithmetic, because time zones and leap years introduce easy mistakes. The following Python snippet converts a claim value into an explicit UTC timestamp and also checks whether the value looks like milliseconds.

```python
from datetime import datetime, timezone

def numericdate_to_utc(value):
    if value > 10_000_000_000:
        raise ValueError("Value looks like milliseconds, not NumericDate seconds")
    return datetime.fromtimestamp(value, tz=timezone.utc).isoformat()

print(numericdate_to_utc(1764227200))
```

The guard value is deliberately conservative. A NumericDate in the far future would be unusual in an ID token, while a millisecond timestamp for a current date has thirteen digits. Expected output is an ISO formatted UTC timestamp. A `ValueError` means the value should be investigated before use.

When logging time claims, log both the raw number and the converted value. That makes it possible to compare logs from systems in different time zones without ambiguity. Always label the time zone explicitly; a timestamp without a zone invites interpretation errors.

## Additional Failure Modes

A token may pass the time checks and still be unacceptable. For example, an attacker can take a valid token from a slow single sign-on session and replay it within its short lifetime. The nonce check described in [[25-Nonce-and-Auth-Time]] detects that replay. A stolen token can also be used immediately, before expiration, which is why transport security and careful cookie handling matter.

Another failure mode is a provider that issues tokens with expiration exactly equal to issued-at. Such a token is expired on arrival and will be rejected by every correct relying party. This is a provider configuration error. Because the rejection happens during validation, it can look like a library problem. Check the raw claims first.

A third failure appears when an application validates a token once at login and then trusts the claims indefinitely in a long-lived session. Time claims are only meaningful at the moment of validation. If the application needs to know whether a login is still fresh, it should re-check authentication time or start a new flow rather than relying on a stale validation result stored in the session.

## Common Mistakes

The first mistake is ignoring expiration because the token was just received. Even a fresh token can be delayed in a queue, cached by a proxy, or replayed later. The second mistake is using milliseconds instead of seconds. The third is setting a large leeway to hide clock problems.

The fourth mistake is treating issued-at as proof of a recent login. Use authentication time for that. The fifth is making the application session equal to the ID token lifetime, which causes surprising sign-outs. The sixth is storing the ID token in a browser cookie and using it as the session credential. Each mistake weakens the boundary between a short-lived proof and a long-lived session.

A final mistake is comparing time values in local time without a zone. NumericDate values are always relative to Coordinated Universal Time. Convert them with a library and label the result. That habit prevents subtle errors in applications that run across several regions.

## Summary

Expiration and issued-at are required NumericDate claims in an ID token. Expiration sets the last acceptable moment; issued-at records creation time. A relying party rejects expired tokens, rejects implausible future times, and allows a small measured leeway for clock differences. Expiration is not revocation, so sessions must be managed locally. Authentication time, not issued-at, answers how recent the user's login was.

## References

- [OpenID Connect Core 1.0, Section 2 and Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
