---
title: "RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - oauth
  - pkce
  - authorization
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc7636
related_modules:
  - 07-Web-Security
  - 11-Identity-and-Access-Management
---

# RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients

> [!info]+ Key idea
>
> RFC 7636 defines PKCE, a defense against authorization code interception. The client proves possession of a one-time secret called the code verifier when it exchanges the code for a token.

## Verified identification

Metadata was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 7636 |
| Exact title | Proof Key for Code Exchange by OAuth Public Clients |
| Publication date | September 2015 |
| Authors | N. Sakimura (editor), J. Bradley, N. Agarwal |
| Standardization status | Proposed Standard |
| Obsoletes | No obsoletes relationship is listed |
| Updated by | No updates relationship is listed on the info page |
| Official text | https://www.rfc-editor.org/rfc/rfc7636 |
| Official info page | https://www.rfc-editor.org/info/rfc7636 |

> [!note]+ Pronunciation and scope
>
> The document says PKCE is pronounced "pixy." It is an extension to [[RFC-6749-OAuth-2]] and applies to public clients using the authorization code grant. RFC 9700 later recommends it for confidential clients too.

## The attack PKCE solves

OAuth public clients cannot keep secrets. A native application installed on a phone uses the same client identifier for every instance, and any secret embedded in the binary can be extracted. The authorization code is delivered through a redirection URI that often uses a custom scheme. On some operating systems, a malicious application can register itself as a handler for the same scheme.

The attack proceeds as follows. A legitimate app starts an authorization request. The authorization server returns a code. Because the malicious app is also registered as a handler, it can observe or intercept the code. It then sends the code to the token endpoint and obtains an access token.

The RFC lists preconditions. The attacker must register a malicious application using a shared custom scheme, the authorization code grant must be used, the attacker must know the client identifier, and the attacker must be able to observe either responses only or both requests and responses. The latter case requires the S256 transformation.

```mermaid
flowchart TD
  A["Client creates random code_verifier"] --> B["Client derives code_challenge"]
  B --> C["Authorization request carries code_challenge and method"]
  C --> D["Server stores challenge bound to authorization code"]
  D --> E["Token request carries code plus code_verifier"]
  E --> F["Server transforms verifier and compares"]
  F -->|Match| G["Issue access token"]
  F -->|Mismatch| H["Return invalid_grant"]
```

The diagram shows why an interceptor fails. It may obtain the code, but it does not know the verifier, which was sent over TLS in the original authorization request.

## Protocol details

A client creates a code verifier for each authorization request. It must be a cryptographically random string using unreserved characters, between 43 and 128 characters long. The recommendation is to generate 32 octets with a suitable random number generator and base64url-encode them to produce a 43-character string.

The client then derives a code challenge using one of two methods:

- plain: the challenge equals the verifier.
- S256: the challenge is the base64url encoding of the SHA-256 hash of the ASCII verifier.

If the client can use S256, it must. S256 is mandatory to implement on the server. The plain method exists only for compatibility with constrained environments where S256 is impossible, and only when the client knows through out-of-band configuration that the server supports it.

The authorization request adds two parameters. `code_challenge` is required. `code_challenge_method` is optional and defaults to plain. The server must associate the challenge and method with the issued code. The RFC recommends storing them encrypted inside the code, but the exact mechanism is out of scope.

At the token endpoint, the client adds `code_verifier`. The server transforms it according to the bound method and compares. Equal values allow normal processing. Unequal values must produce an `invalid_grant` error.

## Error handling and compatibility

If a server requires PKCE for public clients and the request lacks a code_challenge, the authorization endpoint must return an error response with `error` set to `invalid_request`. If the server does not support the requested transformation, it must also return `invalid_request`.

A server may accept clients that do not implement PKCE. If no code_verifier arrives, the server reverts to ordinary OAuth 2.0. Clients implementing PKCE do not need to know whether the server supports it and should send the extra parameters to all servers.

## Security considerations

The security model depends on the verifier remaining unknown. The client should create a verifier with at least 256 bits of entropy. A verifier derived from a password or other low-entropy source is not acceptable.

Clients must not downgrade from S256 to plain after trying S256. A server that supports PKCE must support S256, and a server that does not support PKCE will ignore the unknown parameter. Therefore an error on S256 means either a faulty server or a man-in-the-middle downgrade attempt.

The plain method does not protect against an attacker who can observe the authorization request. The S256 method protects against disclosure of the verifier because the challenge cannot be used without it. RFC 9700 states that S256 is currently the only method that does not expose the verifier in the authorization request.

Salt is not used in producing the challenge because the verifier already has sufficient entropy. The RFC explains that adding a public salt to a 256-bit verifier does not increase brute-force work.

## Example values

Appendix B of the RFC gives a worked example. The verifier is a 43-character base64url string, and its SHA-256 hash is base64url encoded to give the challenge. The authorization request carries the challenge and method S256. The token request carries the verifier. Those values are useful for unit tests but must never be reused in a real flow.

## Registries and protocol parameters

RFC 7636 registers three parameters in the IANA OAuth Parameters registry: code_verifier with usage location token request, and code_challenge and code_challenge_method with usage location authorization request. It also establishes the PKCE Code Challenge Methods registry as a sub-registry. The initial contents are plain and S256.

New challenge methods are registered on a Specification Required basis with designated expert review. The reviewer must ensure at least a two-week review period and must evaluate the security properties of the method. New methods must not disclose the verifier value in the authorization request. This rule is why S256 is preferred and why plain is retained only for compatibility.

## Why the hash works

The S256 transformation is a one-way function over the verifier. An observer of the authorization request learns the hash but cannot derive the verifier. An observer of the authorization code learns the code but still cannot derive the verifier. Only the original client, which created and retained the verifier, can satisfy the check at the token endpoint.

Unlike password hashing, no salt is needed. A salt helps when the input has low entropy and can be looked up in a dictionary. A 256-bit random verifier cannot be enumerated, so adding a public value to it does not increase the work of an attacker. The RFC makes this point explicitly to prevent implementers from adding unnecessary complexity.

The code verifier must be stored by the client between the two requests. A browser-based client typically keeps it in session storage. A native application keeps it in memory associated with the authorization transaction. Losing it, reusing it across transactions, or writing it to a log breaks the security property.

## Study path

Read Section 1 for the attack, Section 4 for the protocol, and Section 7 for security considerations. A useful exercise is to generate a verifier, compute both a plain and an S256 challenge, and verify the transformations locally. Then capture a lab authorization request and confirm which parameters are sent over TLS.

## Practical observation

```bash
# Generate a code verifier and S256 challenge locally
VERIFIER=$(openssl rand -base64 32 | tr '+/' '-_' | tr -d '=')
CHALLENGE=$(printf '%s' "$VERIFIER" | openssl dgst -binary -sha256 | openssl base64 -A | tr '+/' '-_' | tr -d '=')
printf 'verifier=%s\nchallenge=%s\n' "$VERIFIER" "$CHALLENGE"
```

This command uses only local randomness and produces synthetic values for a lab. Never log real verifiers in production systems.

## Relationship to other RFCs

RFC 7636 extends [[RFC-6749-OAuth-2]] and depends on TLS recommendations that supersede the ones in that document. RFC 9700 makes PKCE mandatory for public clients and recommended for confidential clients, and RFC 8252 covers native applications. Tokens used in the flow may be JWTs as defined in [[RFC-7519-JWT]]. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Deployment considerations

PKCE protects the authorization code, not the access token. An access token returned from the token endpoint still travels over TLS and must be stored securely by the client. The RFC notes that the verifier is sent to the token endpoint, so an attacker with control of that endpoint could capture it. This is one reason OAuth Authorization Server Metadata matters: it helps the client find the genuine endpoints rather than attacker-controlled ones.

A code verifier should be generated for each authorization request and discarded after use. Reusing a verifier across transactions does not directly reveal it, but it breaks the property that each code is bound to a unique proof. Authorization servers are encouraged by RFC 9700 to detect constant challenge values, which would indicate a broken client.

For browser-based applications, the verifier must survive the redirect to the authorization server and back. Session storage or an encrypted cookie can hold it. A client that stores the verifier in a URL or a log defeats the protection, because those locations are exactly where observers can read it.

## Compatibility with existing servers

Servers without PKCE support ignore the unknown authorization parameters. This is why a client implementation can send code_challenge and code_challenge_method to every server without breaking older deployments. A client should not downgrade to plain after using S256. If a server rejects S256, the correct interpretation is a faulty server or an active downgrade attempt, not a reason to retry with plain.

A server that wants backward compatibility can accept token requests without code_verifier for clients that did not send a challenge. It must still reject a verifier when no challenge was recorded, because that is the downgrade case. This single rule is the most important implementation detail for preventing bypass.

## Limitations and common misconceptions

- PKCE does not authenticate the client. It proves possession of a one-time verifier.
- PKCE does not replace TLS. The verifier is protected because the authorization request uses TLS.
- The plain method is weak and should not be used in new implementations.
- It is a Proposed Standard.

## Related vault notes

- `07-Web-Security/`: code interception, redirect handling, and token endpoint attacks.
- `11-Identity-and-Access-Management/`: native application and single-page application authorization.
- `15-References-and-Resources/Cheat-Sheets/OAuth2-Cheat-Sheet.md`: practical reference.

PKCE is a small extension with a large security effect. Its strength comes from binding the authorization code to a proof that never leaves the client in the front channel. When reviewing a client implementation, verify that the verifier is random, unique per request, sent only over TLS, and checked by a server that records the original challenge.

A final exercise is to simulate an interceptor in a local lab: capture the authorization code only, then attempt the token exchange without the verifier. The server must return invalid_grant. Record the request parameters in a table so the difference between the legitimate and intercepted token requests is obvious.

## References

- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — RFC Editor, September 2015. Accessed 2026-11-27.
- [RFC 7636 info page](https://www.rfc-editor.org/info/rfc7636) — RFC Editor, status information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
