---
title: Client Credentials Grant
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - client-credentials
  - service-identity
  - rfc-6749
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 8705
---

# Client Credentials Grant

> [!info]+ Key idea
>
> The client credentials grant lets an application obtain an access token for itself. No resource owner is involved. The token subject is the client, so this grant suits service-to-service and background work, not actions on behalf of a user.

> [!warning]+ No user context
>
> A token from this grant cannot tell an API which person caused the request. Do not use it for operations that require user-level authorization or audit attribution to a person.

## Introduction

Many automated tasks need API access. A nightly export job reads records. A microservice calls another microservice. A monitoring tool writes metrics. None of these has a person sitting at a browser.

RFC 6749 defines the client credentials grant for this case. The client authenticates at the token endpoint and receives an access token. The authorization server decides whether that client may receive a token and with what scopes.

The grant is simple, which makes it attractive. That simplicity is also a risk. Because there is no user, the token's authority is entirely a property of the client. A leaked client credential gives the attacker that authority.

This note explains the grant, its flow, client authentication, token meaning, and security controls. [[17-Device-Authorization-Grant]] covers the case where a person exists but cannot type.

## When to use the grant

Use the client credentials grant when all of the following are true.

- The work is performed by the client itself, not for a user.
- No resource owner needs to approve the request.
- The API can accept a client identity as the subject.
- The client can authenticate strongly at the token endpoint.

Typical examples include a batch job, a daemon, a service in a mesh, and a command-line tool operating on its own resources.

Do not use it when the application acts on a user's data. A reporting tool that displays a signed-in user's private records needs a user-delegated grant. Using client credentials there removes the user from the audit trail and may give the tool access to all users' data.

## The flow

The grant has one protocol step. There is no authorization endpoint interaction.

1. The client is registered with the authorization server. The registration records the grant type, scopes, and client authentication method.
2. The client sends a POST request to the token endpoint with `grant_type=client_credentials` and optionally `scope`.
3. The client authenticates using the registered method.
4. The authorization server checks the registration and authenticates the client.
5. The authorization server issues an access token with a subject that identifies the client.
6. The client presents the token to the resource server.

The diagram below shows the flow. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client service"] -->|"POST grant type and optional scope over TLS"| TE["Token endpoint"]
  C -->|"client credential or certificate"| AUTH["Client authentication"]
  AUTH -->|"verify against registration"| REG["Registration record"]
  REG -->|"allowed"| ISS["Issue access token with client subject"]
  ISS -->|"token response"| C
  C -->|"API call with bearer token"| RS["Resource server"]
  RS -->|"validate issuer, audience, scope, expiry"| DEC["Authorization decision"]
```

Read the diagram as a short path. There is no browser and no consent step. All trust comes from the registration and the authentication method.

## Request and response

A token request looks like this:

```http
POST /token HTTP/1.1
Host: auth.synthetic.example
Content-Type: application/x-www-form-urlencoded
Authorization: Basic Y2hhcnRib3QtbGFiOi1zeW50aGV0aWMtc2VjcmV0LW9ubHkt

grant_type=client_credentials&scope=metrics.read
```

Purpose: show a client credentials token request.

Explanation: the Authorization header carries HTTP Basic credentials for the client. The body selects the grant and requests a scope. The credential string is synthetic and contains no real secret.

A successful response is a JSON document with `access_token`, `token_type`, `expires_in`, and optionally `scope`. RFC 6749 does not include a refresh token for this grant. The client simply obtains a new token when the old one expires.

Common errors are `invalid_client` for failed authentication and `invalid_scope` for a disallowed scope.

## Client authentication methods

RFC 6749 defines HTTP Basic authentication with the client identifier and secret. The values are form-encoded before being combined. A shared secret must be protected in a secret store and rotated periodically.

Stronger methods avoid sending a reusable secret. RFC 8705 defines mutual TLS client authentication. The client presents a certificate during the TLS handshake. The authorization server maps the certificate to a registered client. A stolen token is harder to use if the token is also bound to that certificate.

A signed client assertion is another option. The client signs a short-lived assertion with a private key. The authorization server verifies it with a registered public key. The assertion has a short lifetime, so replay is limited.

[[22-Client-Authentication]] compares these methods in detail.

## What the token means

The token subject identifies the client. A JWT may carry the client identifier in the `sub` claim. The authorization server should not place a user identifier in the token because there is no user.

The audience should name the target API. RFC 8707 can be used with client credentials. The client sends a resource indicator, and the authorization server sets the audience. Without it, a broad default audience weakens isolation between services.

The scope set should be narrow. A background job that reads metrics should not receive write permission. The registration record should cap the scopes the client may request.

The token lifetime should match the job. A short-lived process may request a token at startup. A long-running service should refresh before expiry.

## Use cases

A synthetic example clarifies the design. Northwind Labs runs a metrics service at `metrics.synthetic.example` and a nightly reporting job. The job is registered as client `report-job` with scope `metrics.read`. It authenticates with a certificate under RFC 8705.

At 02:00 the job requests a token with `grant_type=client_credentials` and `scope=metrics.read`. The authorization server validates the certificate and checks the registration. It issues a token whose subject is `report-job` and whose audience is the metrics API. The job calls the API. The API validates the token and accepts the request because the scope matches.

If the job is compromised, the administrator revokes its registration and certificate. No user accounts are affected.

## Security considerations

The client credential is the main asset. Store it in a secret manager or use a certificate. Never embed it in source code or a container image layer that can be pulled by others.

The authorization server should enforce the registration. A client that is registered for client credentials only should not be able to use other grants. A client registered for a single scope should not obtain a broader one.

The token endpoint should be rate limited. A compromised client may attempt to mint many tokens. Monitoring issuance rate per client is useful.

Resource servers must not infer a human user from a client credentials token. If an API needs user attribution, the request must carry a user-delegated token instead.

## Practical example: requesting a token

The example below uses `curl` in a lab. Credentials come from environment variables.

```bash
curl --request POST \
  --url https://auth.synthetic.example/token \
  --user "$OAUTH_CLIENT_ID:$OAUTH_CLIENT_SECRET" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "scope=metrics.read" \
  --data-urlencode "resource=https://metrics.synthetic.example/api"
```

Purpose: obtain an access token for a machine client.

Prerequisites: a registered confidential client at the lab authorization server and three environment variables.

Dependencies: the `curl` tool.

Explanation: `--user` supplies HTTP Basic client authentication. The grant type selects the flow. The scope requests read access. The resource parameter from RFC 8707 binds the token to the metrics API.

Expected output format: a JSON object with `access_token`, `token_type`, `expires_in`, and `scope`. No refresh token is expected.

Error handling: HTTP 400 with `invalid_client` or `invalid_scope`.

Security considerations: use HTTPS, keep secrets out of shell history, and do not print the response body in shared logs.

Limitations: this is a lab example. It was not executed while writing this note, so no captured output is claimed.

## Comparison with user-delegated grants

| Property | Client credentials | Authorization code with PKCE |
|---|---|---|
| Resource owner involved | No | Yes |
| Consent | None | Required |
| Token subject | Client | User |
| Refresh token | Not normally issued | Commonly issued |
| Suitable for background work | Yes | Usually no |
| Suitable for user data | No | Yes |

## Common mistakes

A common mistake is using client credentials for a user-facing application because it avoids a redirect. Another is granting broad scopes to a service because it might need them later. A third is storing the client secret in a configuration file committed to a repository.

A fourth mistake is assuming that a client credentials token identifies a person in audit logs. It identifies a client. A fifth is omitting audience restriction.

## Token subject and audit design

A client credentials token identifies a client, not a person. Logs that record only the token subject will show a service name rather than a human. This is correct for machine work, but it matters for investigations.

An organization should add operational context to the request. A job run identifier, a deployment identifier, or a workflow identifier can be sent as a custom header and logged by the API. The authorization server does not need to know it. The API can correlate the token subject with the specific job run.

The token subject should be stable and unique. A shared service account used by many applications makes attribution impossible. Give each workload its own client registration. [[30-Service-Accounts-and-Workload-Identity]] discusses service identity more broadly.

## Secret rotation for service clients

A shared secret in a service client must be rotated. Rotation means issuing a new secret while allowing the old one for a short overlap. The client reads the new secret from the secret store before the old one expires.

A hard cutover breaks running instances. A rolling deployment may have old and new instances at the same time. The overlap window must be long enough for all instances to restart.

Mutual TLS changes the rotation problem. The certificate has a validity period. The client must reload its certificate before expiry. Monitoring certificate expiry is essential.

A signed client assertion has a short lifetime and does not require a stored secret. The private key still needs protection, but rotation can be graceful by publishing a new public key while keeping the old one.

## Workload identity patterns

Cloud platforms offer workload identity features that map a workload to an identity without a static secret. A pod may receive a signed token from the platform. The authorization server can validate that token and issue an OAuth access token.

This pattern reduces long-lived secrets. It also moves the trust boundary to the platform's token service. The authorization server must validate the platform token's issuer, audience, and signature.

A deployment should document which party issues the initial credential and how it is renewed. Without that documentation, an incident responder cannot reason about the chain.

## Multi-service token strategy

A service that calls several APIs should obtain a separate token for each one. Use the resource indicator from RFC 8707 so each token has a narrow audience. A single broad token across services defeats isolation.

The service should cache tokens by audience and scope. A cache key that omits the audience can cause a token for one API to be sent to another. The API will reject it if it checks audience, but the failure is avoidable.

Refresh is simple. When a token expires, request a new one with the same parameters. No user interaction is involved.

## Testing the grant

A lab test should verify the following cases.

- A registered client obtains a token with its allowed scope.
- A request for an unregistered scope fails with `invalid_scope`.
- A request with wrong client credentials fails with `invalid_client`.
- A token with the wrong audience is rejected by the API.
- A token from a client credentials grant is rejected at an endpoint requiring user consent.

Use synthetic clients and a local authorization server.

## Review questions

1. Why must a client credentials token not be treated as proof of a user?
2. Which client authentication methods avoid a reusable shared secret?
3. How should a service obtain tokens for several APIs?
4. What operational identifier helps audit a machine token?
5. Why is an overlap window needed for secret rotation?

## Synthetic case study: a metrics pipeline

Northwind Labs operates a metrics pipeline. A synthetic ingestion service writes measurements to a central store. A synthetic reporting service reads them. Both are machines with no interactive user.

The team registers each service as a confidential client. The ingestion service receives the scope `metrics.write`. The reporting service receives `metrics.read`. Both authenticate with mutual TLS certificates issued by the organization's internal certificate authority. The authorization server maps each certificate to the registered client.

At startup, each service fetches authorization server metadata from `https://auth.northwind.synthetic.example/.well-known/oauth-authorization-server`. It checks that the issuer matches its configuration. It then requests a token with the client credentials grant and a resource indicator naming the metrics API.

The API validates each token's signature, issuer, audience, and scope. It records the token subject in an audit event along with a deployment identifier supplied in a header. When the ingestion service is compromised, the team revokes its certificate and disables the registration. The reporting service continues to work because it has a separate identity.

This case study shows why per-workload registration matters. A single shared service account would have forced both services to share a secret and a scope set. The compromise of one would have affected both.

## Security analysis with STRIDE

STRIDE is a threat model mnemonic: spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege. Applying it to this grant clarifies the controls.

Spoofing. An attacker who steals a client secret can impersonate the client. Mitigate with mutual TLS or signed assertions, and rotate secrets.

Tampering. An attacker may modify a token request in transit. TLS protects it. The token endpoint should reject malformed or duplicate parameters.

Repudiation. A service may deny performing an action. Log the token subject, a job identifier, and the request identifier at the API. Do not log the token.

Information disclosure. A broad scope lets a service read data it should not. Narrow the registration and use a resource indicator for the audience.

Denial of service. A compromised client may mint many tokens or flood an API. Rate limit the token endpoint and per-client API traffic.

Elevation of privilege. A client may request a scope it was not registered for. The authorization server must enforce the registration record and reject `invalid_scope`.

## Operational runbook

A runbook for this grant should cover the following tasks.

Onboard a client by recording the owner, purpose, scopes, audience, and authentication method. Verify that the requester is authorized.

Rotate a secret by issuing a new value with an overlap window. Confirm that all instances have loaded it before the old value expires. For certificates, monitor expiry dates.

Suspend a client by disabling the registration. Existing access tokens remain valid until expiry, so keep their lifetime short. Revoke refresh tokens if any were issued.

Investigate an incident by querying token issuance logs for the client identifier. Correlate with API logs using the request identifier. Determine which scopes were used.

Retire a client by revoking credentials, disabling registration, and deleting stale consent or grant records according to retention policy.

## Common failure patterns

A client that hardcodes a token at build time will fail when the token expires. A client that caches a token without checking expiry will send expired tokens. A client that requests a scope with a typo receives `invalid_scope`.

A client that uses one token across several APIs will see rejection at the APIs that check audience. A client that sends its secret in a URL will leak it to logs.

## Review questions

1. Why should each workload have its own registration?
2. How does mutual TLS reduce the risk of a stolen secret?
3. What does the STRIDE category repudiation mean for machine clients?
4. What should a runbook include for client suspension?
5. Why must a cached token be checked for expiry?

## Comparison with other machine grants

A machine can use client credentials, token exchange, or a workload identity federation flow. Client credentials is the simplest when the machine has its own credential registered at the authorization server. Token exchange is useful when a service needs to trade an incoming token for one suited to a downstream API. Workload federation is useful when the platform already issues a signed identity token.

The three differ in where the initial trust comes from. Client credentials trusts a secret or certificate issued by the authorization server. Token exchange trusts an incoming token. Federation trusts a platform token service. An organization should choose one model per trust boundary and document it.

## Handling token renewal

A machine client should request a new access token before the current one expires. A simple scheduler with a lead time of half the lifetime works well. A client that waits for a 401 response adds latency to the request that discovers the expiry.

A cached token must be keyed by audience and scope. A single cache slot can cause a token for one API to be reused at another. The API will reject it if audience checks are correct, but the extra failure is avoidable.

A client should handle `invalid_client` by alerting rather than retrying. A wrong or expired secret will not fix itself. The secret needs rotation.

## Review questions

1. Which trust source does client credentials use?
2. When is token exchange more appropriate?
3. How should a machine client schedule renewal?
4. Why should a token cache be keyed by audience?
5. How should a client respond to `invalid_client`?

## Limitations worth restating

The grant cannot express a user's consent. It cannot support per-user scopes or per-user audit attribution. It cannot use a refresh token in the normal case. A team that needs any of these should choose a user-delegated grant instead.

The grant also depends entirely on credential management. A weak secret, a shared secret, or a secret in source code undermines every other control. Strong authentication and careful rotation are not optional extras.

## Relationship to workload identity

A workload identity is an identity assigned to software rather than a person. The client credentials grant is one way to express that identity at an OAuth authorization server. A cloud platform may offer a federation option where the platform issues a signed token that the authorization server exchanges for an access token. The choice depends on where the organization wants to manage credentials. [[03-Workload-and-Service-Identity]] explains the identity side.

## Checklist for a machine client

A deployment should confirm the following points. The client has its own registration. It uses a strong authentication method. Its scope set is minimal. Its token audience names one API. Its credential is stored in a secret manager or certificate store. Rotation or renewal is automated. Tokens are cached by audience and scope. Logs record the client subject and a job identifier. No token or secret appears in logs. A suspension procedure exists.

A machine client with a shared credential across several workloads fails the first item and undermines the rest. Per-workload identity is the foundation of machine authorization.

## Common questions

Does the grant support multi-factor authentication? No. There is no human to challenge. The equivalent control is strong client authentication such as a certificate or a signed assertion.

Does the token identify a user? No. It identifies a client. An API that needs user context must receive a user-delegated token.

Can the token be refreshed? Not normally. RFC 6749 does not include a refresh token in this grant. The client obtains a new token when needed.

Can the grant be used from a browser? No. A browser cannot keep a client secret and cannot hold a certificate privately. Use authorization code with PKCE.

These answers cover the questions that arise most often in design reviews.

## Final perspective

The grant is simple because the trust decision is simple. There is no user to authenticate and no consent to collect. Everything depends on the client credential and the registration record. An organization that manages machine identities well will deploy this grant safely. An organization with shared secrets and unclear ownership will not.

## Summary

The client credentials grant issues a token to the client itself. It has no user and no consent. Use it for machine work with strong client authentication, narrow scopes, and a clear audience. Do not use it for user data.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
