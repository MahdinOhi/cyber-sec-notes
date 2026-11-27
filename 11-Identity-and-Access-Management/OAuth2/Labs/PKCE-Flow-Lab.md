---
title: PKCE Flow Lab
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - lab
  - pkce
  - authorization-code
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# PKCE Flow Lab

> [!info]+ Key idea
>
> This lab demonstrates the Proof Key for Code Exchange flow end to end. It shows how a verifier and its S256 challenge bind an authorization code to the client, and how the flow fails when the verifier is missing or replaced.

## Lab Title

Authorization Code with PKCE and Downgrade Testing

## Objective

The reader will generate a PKCE verifier and S256 challenge, complete an authorization code flow, exchange the code with the verifier, and demonstrate that an attacker who holds only the authorization code cannot obtain a token. The reader will also observe the effect of a missing verifier and of a downgrade attempt.

## Difficulty

Intermediate. The reader should understand the authorization code flow from [[14-Authorization-Code-Grant]] and have a browser and Python available.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- The local authorization server from [[Local-Authorization-Server-Lab]], or another isolated server under the reader's control.
- Python 3.10 or newer with `authlib`, `flask`, and `requests`.
- A browser with developer tools.
- Synthetic users only.

## Environment

The lab uses a local authorization server at `http://localhost:8080` with a realm `lab-realm`. A Flask client runs at `http://localhost:9000`. All names are synthetic. No real accounts or tokens are used.

```text
Browser  <-->  Flask client (9000)  <-->  Authorization server (8080)
                     |
                     +-->  Python test harness for manual token requests
```

Explanation: the browser carries the authorization code; the client holds the verifier; the authorization server checks both. The test harness lets the reader replay requests deliberately.

## Required Tools

- Docker and Docker Compose for the authorization server.
- Python 3.10+, Flask 3.x, Authlib 1.x, requests.
- `curl` for manual token requests.
- A browser with a network inspector.

Install Python dependencies with `pip install flask authlib requests`.

## Setup Instructions

1. Start the local authorization server as described in [[Local-Authorization-Server-Lab]].
2. Register a public client named `lab-public-client` with the exact redirect URI `http://localhost:9000/oauth/callback`. Do not configure a client secret.
3. Enable the authorization code flow and require PKCE for this client.
4. Create the synthetic user `lab-user` with a locally generated password.
5. Start the Flask application from the Commands and Code section on port 9000.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `lab-user` | Resource owner | Synthetic, local only |
| `lab-public-client` | Public client | No secret, PKCE required |
| `attacker-harness` | Test script | Simulates an attacker with only a code |

## Step-by-Step Procedure

1. Open the client login page. In the network inspector, record the authorization request URL without including any token value.
2. Identify the `code_challenge` and `code_challenge_method` parameters. Confirm the method is S256.
3. Sign in as `lab-user`. Record the callback URL containing the code.
4. Allow the client to complete the exchange. Confirm the token response contains an access token.
5. Copy the authorization code into the test harness and attempt a token request without the verifier. The server must reject it.
6. Attempt a token request with a random verifier. The server must reject it.
7. Attempt a token request with the correct verifier. The server accepts it and issues a token; note that the code is now spent.
8. Replay the original callback in the browser. The client must reject it because state was removed.
9. Attempt a request with `code_challenge_method=plain`. The server must reject it under the configured policy.

## Commands and Code

Purpose: create a verifier and challenge, build an authorization URL, and perform a manual token exchange.

```python
import base64
import hashlib
import os
import secrets
import requests

AUTH_URL = "http://localhost:8080/realms/lab-realm/protocol/openid-connect/auth"
TOKEN_URL = "http://localhost:8080/realms/lab-realm/protocol/openid-connect/token"


def make_pkce():
    verifier = secrets.token_urlsafe(48)
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    return verifier, challenge


verifier, challenge = make_pkce()
state = secrets.token_urlsafe(32)
print("challenge:", challenge)
print("state:", state)
```

Explanation: the verifier is generated locally and never printed to the browser. The challenge is the base64url-encoded SHA-256 digest without padding. Dependencies: Python standard library. This is `NOT_TESTED` here.

```python
def exchange(code: str, verifier_value: str | None) -> dict:
    data = {
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": "http://localhost:9000/oauth/callback",
        "client_id": "lab-public-client",
    }
    if verifier_value:
        data["code_verifier"] = verifier_value
    response = requests.post(TOKEN_URL, data=data, timeout=10)
    return {"status": response.status_code, "body": response.json()}
```

Explanation: the harness omits or alters the verifier to simulate an attacker. The response is printed as a status and a generic body; do not store token values in the report.

## Expected Results

A valid exchange returns HTTP 200 with an access token. An exchange without a verifier returns HTTP 400 with an `invalid_grant` error. A wrong verifier returns the same error. A replayed code returns an error because codes are single use. A `plain` challenge request is rejected by policy. State mismatch in the browser produces a 400 response from the client with no token request.

## Technical Explanation

PKCE binds the authorization code to the party that created the challenge. The verifier has 43 to 128 unreserved characters. The challenge is `BASE64URL(SHA256(ASCII(verifier)))`. An attacker who intercepts the code cannot derive the verifier from the challenge because SHA-256 is one way. RFC 9700 requires public clients to use PKCE and requires servers to support it and mitigate downgrade. S256 is the only method that does not expose the verifier in the challenge. See [[15-PKCE]] and [[36-Authorization-Code-with-PKCE-Flow]].

State is a separate control. It binds the response to the browser session. PKCE does not replace state, and state does not replace PKCE. See [[20-State-Parameter]].

## Verification

1. Confirm the challenge in the authorization request equals the computed S256 value.
2. Confirm that the client stores the verifier server-side and that it does not appear in the browser.
3. Confirm that an exchange without a verifier fails.
4. Confirm that a wrong verifier fails.
5. Confirm that a successful exchange makes the code single use.
6. Confirm that state mismatch prevents any token request.

Record status codes and error names only.

## Troubleshooting

- If the server reports `invalid_grant`, check that the code has not already been used and that the redirect URI string matches exactly.
- If PKCE verification fails, recompute the challenge without padding and confirm the verifier length is between 43 and 128 characters.
- If the browser cannot reach the client, confirm that port 9000 is listening and that the registered redirect URI uses the same port.
- If the server accepts `plain`, change the client policy to require S256.

## Security Considerations

Use only synthetic users and a local server. Do not copy real codes or tokens into notes. Do not point the harness at a provider outside the lab. Keep the client secret absent for the public client; adding one would change the client type and weaken the demonstration.

## Cleanup

Stop the authorization server and the Flask process. Delete any generated code or token values from the test harness output. Remove the lab users and client from the realm if the server will be reused.

## Review Questions

1. What value is sent in the authorization request and what value is kept secret?
2. Why is S256 preferred over the plain method?
3. Which control stops code interception and which stops login CSRF?
4. What happens when a code is presented twice?
5. Why must the redirect URI string match exactly?

### Extension Activities

1. Open two tabs and start a flow in each. Confirm that both complete when state values are stored in a collection.
2. Remove state from one callback and confirm that no token request occurs.
3. Enable PKCE downgrade protection at the server and confirm that `plain` is rejected.
4. Add a DPoP proof to the token request if the server supports it and confirm that the token is bound to the key.

### Background Notes

PKCE was standardised in RFC 7636 in 2015. RFC 9700 (BCP 240, January 2025) requires public clients to use PKCE, recommends it for confidential clients, requires authorization servers to support it, and requires downgrade mitigation. PKCE stops code interception; state stops login CSRF. Both are needed.

> [!note]+ Illustrative output
>
> All responses described here are illustrative. No commands were executed in this environment, and code examples are `NOT_TESTED`. Check current product behaviour before repeating the lab.

### Additional Review Questions

6. Why must the challenge use base64url without padding?
7. What is the minimum verifier length?
8. Why does PKCE not replace state?
9. What does a downgrade attack try to achieve?
10. Why should the verifier never appear in the browser network panel?

### Case Study 1: Stolen Code Without Verifier

An attacker obtains an authorization code from the callback URL of a deliberately weakened client. The token request without a verifier is rejected after PKCE is enabled. The same code cannot be used twice, so the attacker has no second chance. Record the status code and error category.

### Case Study 2: Multiple Tabs

A user opens two tabs and starts a login in each. The client stores state in a collection keyed by the state value. Both callbacks succeed. If the client uses one global slot, the second callback fails because the first overwrote the stored state. This demonstrates why a pending-transaction collection is required.

### Case Study 3: Downgrade Attempt

An attacker modifies the authorization request to use `code_challenge_method=plain`. Under the configured policy the server rejects it. S256 is the only method that does not expose the verifier in the challenge. See [[15-PKCE]].

### Operational Notes

Keep the public client free of a static secret. Store the verifier server-side. Do not copy codes or tokens into notes. All responses described here are illustrative and the code is `NOT_TESTED`.

### Detailed Verification Matrix

| Check | Expected result | Meaning on failure |
|---|---|---|
| Challenge is S256 digest | Matches computation | Wrong method or padding |
| Verifier length 43 to 128 | Yes | Invalid verifier |
| Verifier absent from browser | Yes | Stored in client-visible location |
| Exchange without verifier | Rejected | PKCE not enforced |
| Wrong verifier | Rejected | Binding broken |
| Replayed code | Rejected | Code not single use |
| State mismatch | 400, no token request | State check missing |

Record status codes and error categories only. These procedures are `NOT_TESTED` here.

### Extended Case Study

A developer computes the challenge with standard Base64 including padding. The authorization server computes the expected value with base64url without padding. Every token exchange fails with `invalid_grant`. The fix is to use base64url and strip padding. This is a common implementation error that appears in many support forums.

### Additional Operational Notes

Generate the verifier with a cryptographically secure random source. Never reuse a verifier across flows. Keep the public client free of a static secret. Do not copy codes or tokens into notes. All responses described here are illustrative and the code is `NOT_TESTED`.

### Extended Practical Exercise

Add a second public client to the realm with a different client identifier and the same callback path. Start a flow with the first client and attempt to exchange the code using the second client identifier. The server must reject the request because the code is bound to the original client. This demonstrates that PKCE and client binding are separate controls.

Add a third exercise where the verifier is deliberately truncated by one character. The token endpoint must reject the exchange. Record the error category, not the verifier value.

### Additional Review Material

PKCE was designed for public clients because they cannot keep a secret. RFC 7636 defines the verifier rules and the S256 transform. RFC 9700 (BCP 240, January 2025) requires public clients to use it, recommends it for confidential clients, requires server support, and requires downgrade mitigation. See [[15-PKCE]] and [[30-RFC-9700-OAuth-Security-BCP]].

### Additional Operational Notes

Keep all users synthetic. Do not point the harness at a production provider. Delete the lab clients when finished. All responses described here are illustrative and the code is `NOT_TESTED`.

### Additional Technical Notes

The verifier must contain 43 to 128 unreserved characters. Unreserved means letters, digits, hyphen, period, underscore, and tilde. A generator that uses 32 random bytes and base64url encoding produces 43 characters without padding, which is acceptable. A generator that uses 48 bytes produces 64 characters.

The challenge is computed over the ASCII representation of the verifier. An implementation that hashes the base64url-decoded bytes instead of the ASCII string produces a different value and fails verification. Use `hashlib.sha256(verifier.encode("ascii"))` in Python.

The callback must validate state before the token request. A client that exchanges the code first and checks state afterwards has already leaked the code to the token endpoint and may have created a session.

### Additional Verification

Confirm that the token endpoint rejects a code presented with a verifier from a different transaction. Confirm that the client does not exchange a code when state is missing. Record status codes and error categories only. These procedures are `NOT_TESTED` here.

### Practice Questions With Answers

1. What is the minimum verifier length? Forty-three unreserved characters.
2. Why is S256 required? The plain method exposes the verifier in the challenge.
3. Does PKCE replace state? No. PKCE binds the exchange; state binds the browser transaction.
4. What happens when a code is replayed? The server rejects it because codes are single use.
5. Why must the redirect URI match exactly? A different string sends the code to a different destination.
6. What does a downgrade attack try? To make the client use the plain method or omit PKCE.
7. Where should the verifier be stored? Server-side session or protected memory, never browser-readable storage.
8. What error does a missing verifier produce? Typically `invalid_grant` from the token endpoint.

### Final Verification Checklist

1. Verifier generated with a secure random source, 43 to 128 characters.
2. Challenge computed as base64url SHA-256 without padding.
3. Verifier stored in server-side session, absent from browser.
4. State random, single use, and bound to the transaction.
5. Callback validates state before any token request.
6. Token request includes the verifier and exact redirect URI.
7. Code replay, wrong verifier, and downgrade cases rejected.
8. Client secret absent for the public client.
9. Logs contain categories and digests, never codes or tokens.
10. Lab identities and clients deleted during cleanup.

### Additional Case Study: Cross-Client Code

A second public client is registered with a different client identifier but the same callback path. A code issued to the first client is sent to the token endpoint with the second client identifier. The server rejects it because the code is bound to the original client. Record the error category. This confirms that code-to-client binding is enforced independently of PKCE.

### Additional Case Study: Truncated Verifier

A test harness truncates the verifier by one character. The token endpoint rejects the exchange because the computed challenge no longer matches. Record the status code and error category. This confirms that verification uses the exact verifier, not a prefix.

## References

- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
- [openid-client Documentation](https://github.com/panva/openid-client) — Panva and contributors. Accessed 2026-11-27.
