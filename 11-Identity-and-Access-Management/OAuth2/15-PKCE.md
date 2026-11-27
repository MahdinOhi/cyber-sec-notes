---
title: PKCE
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - pkce
  - rfc-7636
  - public-clients
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 7636
  - RFC 9700
  - RFC 6749
---

# PKCE

> [!info]+ Key idea
>
> Proof Key for Code Exchange (PKCE) binds an authorization code to the client that requested it. The client sends a hash of a secret in the front channel and reveals the secret only on the back channel. S256 is the only method that does not expose the verifier.

> [!important]+ PKCE is mandatory for public clients
>
> RFC 9700 requires public clients to use PKCE, requires authorization servers to support it, and requires mitigation of PKCE downgrade. The plain method MUST NOT be used.

## Introduction

Public clients cannot keep a secret. A single-page application ships its code to every browser. A mobile application can be reversed. A desktop tool can be inspected. An attacker who runs the same client can read any value stored in it.

Before PKCE, this created a problem for the authorization code grant. The code travels through the browser. An attacker who observes it can redeem it at the token endpoint because a public client has no secret to prove its identity.

RFC 7636 solves this with a temporary secret created for one authorization request. The client generates a random verifier. It sends a transformed challenge in the authorization request. It reveals the verifier only in the token request. An attacker who sees the request cannot recover the verifier from a properly hashed challenge.

This note explains the mechanism, the computation, the flow, and the current requirements. [[14-Authorization-Code-Grant]] shows where PKCE fits in the grant. [[26-Authorization-Code-Injection]] describes the attack it prevents.

## Terminology

RFC 7636 defines three terms.

The code verifier is a high-entropy random string created by the client for one authorization request. It must contain between 43 and 128 unreserved characters. Unreserved characters are letters, digits, hyphen, period, underscore, and tilde. The verifier must be unpredictable.

The code challenge is a transformed value derived from the verifier. It is sent in the authorization request. With S256 it is the BASE64URL-encoded SHA-256 hash of the verifier.

The code challenge method names the transformation. RFC 7636 defines `plain` and `S256`. RFC 9700 permits only `S256`.

## The problem in detail

Consider a public client on a shared device. An attacker installs a competing application that registers a similar redirect URI. The attacker observes the authorization request and the resulting code. Without PKCE, the attacker sends the code to the token endpoint with its own client identifier. If the authorization server does not bind the code to a client secret, it issues a token to the attacker.

Even without a competing application, codes can leak through browser history, proxy logs, and malicious script. A code is a short-lived credential. Short life reduces but does not remove the risk.

PKCE changes the requirement. The token request must include the verifier that matches the challenge in the original request. The attacker observed the challenge but not the verifier. With S256, recovering the verifier from the hash is infeasible for a high-entropy input.

## Computing the challenge

The verifier should be generated with a cryptographically secure random generator. A common method produces 32 random bytes and encodes them as a URL-safe base64 string without padding. That yields 43 characters, which meets the minimum length.

The S256 challenge is computed as follows: take the ASCII bytes of the verifier, compute the SHA-256 digest, then encode the digest with base64url without padding.

```python
import base64
import hashlib
import secrets
import string

ALPHABET = string.ascii_letters + string.digits + "-._~"

def make_verifier(length=64):
    return "".join(secrets.choice(ALPHABET) for _ in range(length))

def s256_challenge(verifier):
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    return base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")

verifier = make_verifier()
challenge = s256_challenge(verifier)
print("verifier length:", len(verifier))
print("challenge:", challenge)
```

Purpose: generate a compliant verifier and compute its S256 challenge.

Prerequisites: Python 3.

Dependencies: none beyond the Python standard library.

Explanation: `make_verifier` draws characters from the unreserved set using `secrets.choice`, which uses a cryptographically secure source. `s256_challenge` hashes the verifier and encodes the digest with base64url. The padding characters are removed because RFC 7636 uses unpadded base64url.

Expected output format: the verifier length and the challenge string.

Error handling: a verifier outside the allowed alphabet or length range should be rejected by the client.

Security considerations: never log the verifier. Generate a fresh verifier for every authorization request. Store it in session-scoped memory and delete it after the exchange.

Limitations: this demonstrates computation only. It does not perform a token request. It was not executed while writing this note, so no output is claimed.

## S256 versus plain

| Property | S256 | plain |
|---|---|---|
| What is sent in the request | Hash of the verifier | The verifier itself |
| Can an observer redeem the code | No | Yes |
| Current status under RFC 9700 | Only permitted method | MUST NOT be used |
| Extra computation | One SHA-256 hash | None |

The plain method was defined for clients that could not compute a hash. Modern platforms all support SHA-256. There is no valid reason to use plain today.

> [!warning]+ A hash is not encryption, but it protects the verifier here
>
> S256 works because the verifier has high entropy. An attacker cannot guess it from a short list. A low-entropy verifier such as a counter would be recoverable from the hash.

## PKCE flow diagram

The diagram below shows where PKCE values are created, sent, and verified. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client generates random verifier"] -->|"SHA-256 and base64url"| CH["Client computes S256 challenge"]
  CH -->|"authorization request with challenge"| AZ["Authorization endpoint"]
  AZ -->|"store challenge with code"| DB["Authorization server code record"]
  AZ -->|"redirect with code"| C
  C -->|"token request with verifier"| TE["Token endpoint"]
  TE -->|"hash verifier and compare with stored challenge"| CMP["PKCE comparison"]
  CMP -->|"match"| ISS["Issue access token"]
  CMP -->|"mismatch"| REJ["Return invalid_grant"]
```

Read the diagram as a round trip. The challenge goes out in the front channel. The verifier goes out in the back channel. The authorization server connects them by hashing the verifier and comparing.

## Combining PKCE with client authentication

A confidential client can authenticate at the token endpoint and still use PKCE. The two mechanisms are independent. Client authentication proves the identity of the application. PKCE proves that the client started this specific request.

RFC 9700 recommends PKCE for confidential clients as well as requiring it for public clients. A confidential client with a leaked secret gains a second layer of protection.

The authorization server should not allow a public client to authenticate with a secret as a way to skip PKCE. The registration record determines the client type. If the client is public, PKCE must be present and S256 must be used.

## Downgrade prevention

An attacker who can modify a front-channel request may try to remove the PKCE parameters or change the method to `plain`. If the authorization server accepts the modified request, the protection is gone.

RFC 9700 requires authorization servers to mitigate PKCE downgrade. A common implementation records at registration whether the client must use PKCE. For such a client, a request without a challenge is rejected. A request with a method other than S256 is rejected. If a challenge was sent, the token request must include a verifier.

The client can also protect itself. It should always send PKCE parameters and should check that the token endpoint does not report a missing verifier.

## Verification at the token endpoint

The token endpoint receives the verifier. It recomputes the S256 transformation and compares the result with the challenge stored with the code. The comparison must be exact.

A mismatch produces `invalid_grant`. The code should be consumed or invalidated after the attempt so that an attacker cannot try again with a different verifier.

The endpoint must also confirm that the code belongs to the client making the request. PKCE does not replace client binding.

## Operational guidance

Generate the verifier in memory at the start of the flow. Store it in a session-scoped structure that expires. Delete it after the token response arrives. A verifier that persists beyond the flow can be reused accidentally.

Do not place the verifier in a URL, a cookie readable by script, or a log. A single leaked verifier defeats the mechanism for that request.

In a browser application, session storage is a common temporary location. It is cleared when the tab closes. The callback handler must read and then remove both the verifier and the state value.

## Common mistakes

A frequent mistake is using the plain method for compatibility. RFC 9700 forbids it. Another is generating the verifier with a simple random function instead of a cryptographically secure one.

A third mistake is reusing a verifier across requests. A fourth is computing the challenge with standard base64 instead of base64url without padding. A fifth is skipping PKCE because the client also has a secret.

## Verifier entropy and length rules

RFC 7636 requires the verifier to contain between 43 and 128 unreserved characters. The unreserved set is letters, digits, hyphen, period, underscore, and tilde. A verifier outside this set must be rejected by the client before it computes the challenge.

The entropy comes from the random source, not from the length alone. A 43-character verifier built from a predictable sequence is weak. Use a cryptographically secure generator such as `secrets` in Python, `crypto.getRandomValues` in a browser, or `SecRandomCopyBytes` on Apple platforms.

A common construction uses 32 random bytes encoded as unpadded base64url. That yields 43 characters and about 256 bits of entropy. A 64-character verifier from the unreserved alphabet is also common.

The verifier must be generated per authorization request. Reusing it across requests would let an attacker who learned it from one flow attack another.

## PKCE in browser clients

A single-page application generates the verifier in the page. It stores the verifier and state in session storage. The callback handler reads both, checks state, sends the verifier with the code, and clears the stored values.

Session storage is scoped to the tab. A user who opens the authorization request in one tab and the callback in another will fail. The client must keep the flow in one tab.

Any script running on the page can read session storage. A third-party analytics script is therefore a risk. A minimal callback page that loads no third-party code reduces exposure.

The verifier should not be placed in a cookie. Cookies are sent with requests and may be readable by script unless protected. A cookie also persists beyond the flow unless explicitly expired.

## PKCE in mobile and desktop clients

A native application generates the verifier at the start of the flow. It must survive the switch to the system browser and back. Store it in a session-scoped structure in the application, not in a file that persists indefinitely.

RFC 8252 recommends the system browser for authorization. An embedded web view is unsafe because the application controls it and the user cannot see the true address. PKCE protects the code, but an embedded web view can still capture credentials.

A custom URI scheme or a loopback address carries the callback. Both can be claimed by other processes. PKCE is mandatory for these clients because client authentication is not possible.

## PKCE with confidential clients

A confidential client can authenticate at the token endpoint and still use PKCE. The two checks are independent. Client authentication proves which application is calling. PKCE proves which request the token belongs to.

RFC 9700 recommends PKCE for confidential clients. A deployment that has a leaked secret gains a second barrier. The authorization server should enforce PKCE for all code requests rather than allowing a per-client exception.

A client registered as confidential must not be allowed to omit PKCE and fall back to public behaviour. The registration record fixes the client type.

## Downgrade scenarios

An attacker who can edit the authorization request may try three tricks. The first is removing the challenge and method parameters. The second is changing the method to `plain`. The third is replacing the challenge with a value the attacker generated.

RFC 9700 requires authorization servers to mitigate downgrade. A server can require PKCE for a client based on registration. It can reject any code request from a public client without a challenge. It can reject a method other than S256. It can store the challenge with the code and require the verifier at exchange.

The third trick, replacing the challenge, does not help the attacker if they do not know the verifier. The attacker would need the victim client to redeem a code bound to the attacker's challenge, which fails at the token endpoint.

## Testing PKCE

A lab test should cover the following cases.

- A valid challenge and verifier succeed.
- A wrong verifier produces `invalid_grant`.
- A missing verifier produces `invalid_grant`.
- A plain challenge method is rejected.
- A request without a challenge from a public client is rejected.
- A code bound to one challenge cannot be redeemed with a verifier from another request.

Use synthetic clients and a local authorization server. Never test against a real provider without permission.

## Review questions

1. What are the allowed characters and length range for a verifier?
2. Why must the verifier be regenerated for each request?
3. Why is the system browser recommended for native clients?
4. How does an authorization server mitigate PKCE downgrade?
5. What result should a wrong verifier produce?

## Synthetic case study: a captured code

A synthetic public client runs in a browser. It generates a verifier with high entropy and computes the S256 challenge. It sends the challenge in the authorization request. The authorization server stores the challenge with the code.

An attacker observes the authorization request in a proxy log. They see the client identifier, the redirect URI, the state, and the challenge. They do not see the verifier. They also observe the redirect containing the code.

The attacker sends a token request to the token endpoint with the code and their own client identifier. The authorization server recomputes the hash of the attacker's verifier. It does not match the stored challenge. The request returns `invalid_grant`.

The attacker then tries to reverse the challenge. The verifier was generated from 256 bits of randomness, so the search space is infeasible. The attacker gains nothing.

The legitimate client sends the code with its original verifier. The hash matches. The code is consumed and tokens are issued.

If the platform had used the plain method, the attacker would have read the verifier directly from the authorization request and redeemed the code. This is why RFC 9700 permits only S256.

## Security analysis with STRIDE

Spoofing. An attacker may try to redeem a code as the client. PKCE prevents it because the attacker lacks the verifier.

Tampering. An attacker may change the challenge method to plain. Authorization servers must reject plain and must detect downgrade.

Repudiation. Log the client identifier and the PKCE outcome without logging the verifier.

Information disclosure. The challenge is public by design. It does not reveal the verifier when S256 is used with high entropy.

Denial of service. An attacker may send many failed exchanges. Rate limit the token endpoint.

Elevation of privilege. A client registered as public must not bypass PKCE by authenticating with a secret. Enforce the registration type.

## Operational runbook

Generate a fresh verifier for every request from a cryptographically secure source. Store it in session-scoped memory. Delete it after the exchange.

Use S256 everywhere. Reject plain at both the client and the authorization server.

Configure the authorization server to require PKCE for public clients and to detect removal of the parameters.

Test negative cases on every release: wrong verifier, missing verifier, plain method, and code from another request.

## Review questions

1. What did the attacker observe in the proxy log?
2. Why could the attacker not reverse the challenge?
3. What would have happened with the plain method?
4. How does the authorization server detect downgrade?
5. Where should a browser client store the verifier?

## PKCE and token endpoint policy

The token endpoint must treat the verifier as a required check, not an optional enhancement. A public client without a verifier must be rejected even if it supplies a client identifier. A confidential client that sent a challenge must supply the matching verifier.

The authorization server should bind the challenge to the code record at issuance. A challenge supplied in a later request must not override the stored value. This prevents an attacker from swapping the challenge after the code is created.

A successful exchange should consume the code atomically. Two simultaneous requests with the same code and verifier must not both succeed. A race here would allow a replay.

A failed PKCE check should produce `invalid_grant`. The response should not reveal whether the code existed, the verifier was wrong, or the method was disallowed. A uniform error avoids helping an attacker probe the system.

## Common implementation defects

A developer may compute the challenge with standard base64 and padding. The verifier and challenge will not match when the authorization server expects base64url without padding. The result is `invalid_grant`.

A developer may generate the verifier with a simple random integer converted to a string. The entropy is too low and the value may be outside the allowed length. The result is a weak or rejected request.

A developer may store the verifier in a cookie and forget to clear it. A later flow may reuse the old value. The result is another failed exchange.

A developer may send the verifier in the authorization request by mistake. That exposes it in the front channel and defeats PKCE entirely.

## Review questions

1. How should a token endpoint handle a public client without a verifier?
2. Where must the challenge be stored?
3. Why must code consumption be atomic?
4. What error should a failed PKCE check return?
5. What is wrong with standard base64 for the challenge?

## PKCE in the broader security baseline

PKCE is one control among several. It protects the code. State protects the redirect. Exact redirect URI matching prevents code delivery to an attacker. The issuer parameter detects mix-up. Short code lifetimes limit the replay window. None of these replaces the others.

RFC 9700 brings them together as a baseline. A deployment that implements PKCE but allows wildcard redirect URIs is still vulnerable. A deployment that validates redirects but omits state is still exposed to request forgery. The controls are complementary.

## PKCE standards context

RFC 7636 is a narrow specification with one purpose. RFC 8252 recommended it for native applications. RFC 9700 made it a baseline requirement for public clients and recommended it for confidential clients. A reader who follows this sequence understands why PKCE moved from a niche technique to a universal requirement.

## PKCE checklist for deployments

A client deployment should confirm the following points. A fresh verifier is generated for every request. The verifier uses only unreserved characters and a valid length. A cryptographically secure generator is used. The challenge uses S256 with unpadded base64url. The verifier is stored in session-scoped memory. The callback checks state before the exchange. The verifier is sent only to the token endpoint. Stored values are cleared after use.

An authorization server deployment should confirm these points. S256 is supported. Plain is rejected. PKCE is required for public clients. Downgrade attempts are detected. The challenge is stored with the code. The exchange checks the verifier exactly. Codes are consumed atomically.

Both sides must agree. A client that does all its part but talks to a server that ignores PKCE is still vulnerable.

## The cost of skipping PKCE

Without PKCE, a public client has no way to prove it started a code request. An observer of the front channel can redeem the code. A malicious application on the same device can claim a redirect. An attacker who reads a log can reuse a value that was never meant to be secret.

The cost of adding PKCE is small. One random value, one hash, one extra parameter, and one comparison. The benefit is that a code becomes useless to anyone who only saw it in the browser.

## Summary

PKCE binds a code to the client that requested it. Generate a high-entropy verifier, send its S256 hash in the authorization request, and reveal the verifier in the token request. Only S256 is permitted. Public clients must use PKCE, and authorization servers must support it and prevent downgrade.

## References

- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
