---
title: Client Registration
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - client-registration
  - redirect-uri
  - client-secret
  - federation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Dynamic Client Registration 1.0
  - OAuth 2.0 Dynamic Client Registration Protocol RFC 7591
---

# Client Registration

> [!info]+ Key idea
>
> Registration creates the client record at the provider. It fixes the redirect URIs, response types, grant types, and authentication method. Those values are security policy. A wrong redirect URI or a leaked client secret undermines the whole login.

## Why registration exists

The authorization endpoint must know which clients it may serve. It must know where a response may be sent. It must know how the client will authenticate at the token endpoint. Registration supplies those facts.

OpenID Connect supports two models. Manual registration uses an administrator console or a support process. Dynamic Client Registration uses an HTTP endpoint. The dynamic model is defined by OpenID Connect Dynamic Client Registration 1.0 and builds on RFC 7591.

This note focuses on registration as an architecture component. The URL of the registration endpoint is discovered through provider metadata. See [[07-Provider-Metadata-and-Discovery]] for metadata details.

## The registration request

A client sends an HTTP POST to the `registration_endpoint`. The content type is `application/json`. The body is a JSON object of client metadata.

An illustrative request follows. All values are synthetic.

```json
{
  "redirect_uris": [
    "https://rp.example.test/callback"
  ],
  "response_types": [
    "code"
  ],
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "application_type": "web",
  "subject_type": "pairwise",
  "token_endpoint_auth_method": "private_key_jwt",
  "jwks_uri": "https://rp.example.test/jwks.json",
  "client_name": "Synthetic Lab Client",
  "client_uri": "https://rp.example.test/",
  "post_logout_redirect_uris": [
    "https://rp.example.test/logged-out"
  ]
}
```

Explanation of the values.

- `redirect_uris` lists the only destinations allowed for authorization responses.
- `response_types` and `grant_types` limit which flows the client may use.
- `application_type` distinguishes web from native clients.
- `subject_type` chooses public or pairwise subject identifiers.
- `token_endpoint_auth_method` selects the authentication method.
- `jwks_uri` supplies the client's public keys for private key JWT.
- `client_name` and `client_uri` appear on consent screens.
- `post_logout_redirect_uris` enables RP-initiated logout redirects.

## Client metadata fields

The following table lists common fields and their security meaning.

| Field | Meaning |
|---|---|
| `redirect_uris` | Array of exact callback URIs. Required for most interactive clients. |
| `response_types` | Allowed response types. |
| `grant_types` | Allowed grant types. |
| `application_type` | `web` or `native`. |
| `subject_type` | `public` or `pairwise`. |
| `token_endpoint_auth_method` | Authentication method at the token endpoint. |
| `client_secret_expires_at` | Returned expiry time for the secret. |
| `jwks_uri` | Client public key location. |
| `client_name` | Display name for consent. |
| `client_uri` | Client home page. |
| `logo_uri` | Client logo. |
| `contacts` | Contact addresses for responsible parties. |
| `post_logout_redirect_uris` | Allowed post-logout destinations. |
| `backchannel_logout_uri` | Endpoint for back-channel logout tokens. |
| `frontchannel_logout_uri` | Endpoint rendered in an iframe for front-channel logout. |
| `default_max_age` | Default maximum authentication age. |
| `require_auth_time` | Whether auth_time is required in ID tokens. |
| `sector_identifier_uri` | URL used to compute pairwise identifiers. |

A provider may require additional fields. A provider may also reject a request. It returns an OAuth-style error object with HTTP 400.

## The registration response

A successful response uses HTTP 201 with `application/json`.

```json
{
  "client_id": "synthetic-client-4471",
  "client_secret": "placeholder-not-a-secret",
  "client_id_issued_at": 1764163200,
  "client_secret_expires_at": 0,
  "registration_access_token": "synthetic-registration-token",
  "registration_client_uri": "https://idp.example.test/register/synthetic-client-4471",
  "redirect_uris": [
    "https://rp.example.test/callback"
  ],
  "token_endpoint_auth_method": "client_secret_basic"
}
```

Field meanings follow.

- `client_id` is required. It is public.
- `client_secret` appears for confidential clients that use a shared secret.
- `client_id_issued_at` records the issue time.
- `client_secret_expires_at` is zero when the secret has no expiry.
- `registration_access_token` is a credential for managing the registration.
- `registration_client_uri` is the management endpoint.

The `client_secret` and `registration_access_token` are credentials. They must be stored in a secret manager. They must never appear in notes, logs, or browser code.

> [!warning]+ A browser cannot keep a secret
>
> A single-page application must be registered as a public client. It must use PKCE. It must not request a client secret that would be shipped to the browser. See [[15-Authorization-Code-with-PKCE]].

## Client types and authentication methods

Registration records the client type. The type controls what is safe.

A confidential client can hold a secret or a private key. A server-side web application is the usual example. It may use `client_secret_basic`, `client_secret_post`, `client_secret_jwt`, or `private_key_jwt`.

A public client cannot hold a secret. A browser-only application or a mobile application is the usual example. It uses `none` for token endpoint authentication and must use PKCE. RFC 9700 requires PKCE for public clients and recommends it for confidential clients.

Private key JWT is the strongest common method. The client signs a JWT with its private key. The provider verifies with the public key from `jwks_uri`. A key compromise is local to the client. A shared secret compromise affects both parties.

## Redirect URI rules

The redirect URI is the most security-sensitive registration value.

The specification requires exact string comparison. A provider must compare the URI in the authentication request with a registered value using simple string comparison. A wildcard is not allowed.

The URI should use HTTPS. HTTP is allowed only for confidential clients when the provider permits it. A native application may use `http` with `localhost`, `127.0.0.1`, or `[::1]` as the host. An alternate custom scheme may be used for a native callback.

A client should register the smallest possible set of redirect URIs. Each extra URI is another place where a code may be delivered.

## Registration architecture diagram

The following diagram shows registration in context. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Discovery exposes registration_endpoint"] --> B["Client sends JSON metadata"]
  B --> C["Provider validates redirect URIs and client type"]
  C --> D["Provider assigns client id and optional secret"]
  D --> E["Client stores credentials in secret manager"]
  E --> F["Client uses client id at authorization endpoint"]
  E --> G["Client authenticates at token endpoint"]
  E --> H["Client uses logout redirect registration"]
```

Read the diagram as a setup phase. Everything downstream depends on correct registration values.

## Full flow after registration

The sequence diagram below shows registration followed by the complete authentication flow.

```mermaid
sequenceDiagram
  participant Dev as Client Operator
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant U as End User and Browser

  Dev->>OP: POST registration metadata
  OP->>Dev: Client id and credentials
  U->>RP: Request login
  RP->>U: Redirect with registered client id and redirect uri
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code
  RP->>OP: Token request with client auth
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token
  RP->>U: Create session
```

Registration is a one-time setup. The client identifier and redirect URI then appear on every login.

## Registration management

If the provider supports management, the client can read, update, and delete its registration.

- Read uses GET at `registration_client_uri` with the registration access token.
- Update uses PUT or POST with the full metadata object.
- Delete uses DELETE at the same URI.

Rotation is the common use. A client may rotate its client secret by updating the registration. The provider returns a new secret. The client must store it before it stops using the old one.

Adding a redirect URI is also an update. It should be reviewed, because it changes where codes can be sent.

## Security analysis

### Assets

Client credentials, registered redirect URIs, and the registration access token are the main assets. The client name and logo also matter because they appear on consent screens.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Wildcard redirect URI | Code theft | Reject wildcards and use exact matching |
| Leaked client secret | Client impersonation | Secret manager and rotation |
| Malicious client name | Consent phishing | Provider review of names and logos |
| Anonymous mass registration | Resource abuse | Initial access token and rate limits |
| Registration token theft | Client metadata change | Restrict and rotate the token |
| Key substitution in jwks_uri | Client impersonation | Secure hosting of client JWKS |

Residual risk remains. A provider that allows anyone to register a convincing name can be used to phish consent. Federation governance addresses this outside the protocol.

## Practical example: registration request builder

The following Python example builds a registration request body. It uses the standard library. It uses synthetic values and a placeholder secret.

Purpose. Construct a complete registration request without hardcoding secrets.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os

client_name = os.environ.get("OIDC_CLIENT_NAME", "Synthetic Lab Client")
redirect_uri = os.environ.get("OIDC_REDIRECT_URI", "https://rp.example.test/callback")

metadata = {
    "redirect_uris": [redirect_uri],
    "response_types": ["code"],
    "grant_types": ["authorization_code", "refresh_token"],
    "application_type": "web",
    "subject_type": "pairwise",
    "token_endpoint_auth_method": "client_secret_basic",
    "client_name": client_name,
    "post_logout_redirect_uris": ["https://rp.example.test/logged-out"]
}

body = json.dumps(metadata, indent=2)
print(body)
```

Explanation of the code.

- Values come from environment variables with synthetic defaults.
- Only the `code` response type is allowed. The implicit flow is not enabled.
- The grant list includes refresh token. A password grant is not requested.
- `subject_type` is pairwise to reduce correlation across clients.
- The client uses a shared secret in this example. A browser client would use `none` plus PKCE.
- The script prints the body for review. It does not send it.

Execution.

```bash
export OIDC_CLIENT_NAME="Synthetic Lab Client"
python3 build_registration.py
```

Expected output format. A formatted JSON object. Illustrative output follows. It is not captured output.

```json
{
  "redirect_uris": ["https://rp.example.test/callback"],
  "response_types": ["code"],
  "grant_types": ["authorization_code", "refresh_token"],
  "application_type": "web",
  "subject_type": "pairwise",
  "token_endpoint_auth_method": "client_secret_basic",
  "client_name": "Synthetic Lab Client",
  "post_logout_redirect_uris": ["https://rp.example.test/logged-out"]
}
```

Error handling. A production client should validate the response status and parse OAuth errors. It should store returned credentials immediately and securely.

Security considerations. Do not log the registration access token. Do not place the client secret in a source file. Review every redirect URI before registration.

Limitations. The example does not send the request. It does not manage registration updates. It does not validate provider metadata. Code status: NOT_TESTED in this note.

Testing. Change the redirect URI and confirm the printed value changes. Run with a name containing special characters and confirm correct JSON escaping.

## Manual versus dynamic registration

Both registration models create the same logical client record. They differ in who performs the work and how often.

Manual registration uses a provider console or a support ticket. An administrator enters redirect URIs, chooses a client type, and receives credentials. The process is slow but gives a review point. It suits a small number of long-lived clients in a controlled organisation.

Dynamic registration uses an HTTP endpoint. It suits automation, federation, and multi-tenant services. It removes the review point unless the provider adds controls.

A provider that supports dynamic registration may require an initial access token. The token is obtained through an enrolment process. It limits who can create clients. A provider may also rate limit registration requests.

A hybrid model is common. An organisation enrols once through a manual process. It receives an initial access token. It then registers many applications dynamically. Each registration still uses exact redirect URIs and a defined client type.

The security question is the same in both models. Who approved this redirect URI and this client name? A manual process answers with a person. A dynamic process must answer with a signed software statement, an enrolment token, or a governance control.

## Redirect URI threat model

The redirect URI is the destination for authorization responses. If an attacker can make the provider send a code there, the attacker can try to redeem it.

Attack one is URI manipulation. The client sends a valid registered URI with an extra path or query value. A provider that uses prefix matching accepts it. The code goes to a location influenced by the attacker. Exact string matching stops this.

Attack two is wildcard registration. The client registers `https://rp.example.test/*`. Any path under that host becomes valid. An open redirect on the host can then be used to forward codes. The specification forbids wildcards. Clients should register exact URIs.

Attack three is scheme confusion. A native application registers a custom scheme that another application can also claim. The code may be delivered to the wrong app. Platform-level scheme ownership controls are needed.

Attack four is loopback abuse. Native applications may use `http` with loopback hosts. A local process may bind the port first. PKCE reduces the value of the captured code. The provider should allow only the exact loopback URI.

Attack five is token endpoint mismatch. The authorization request uses one redirect URI. The token request uses another. The provider must compare the two values and registration.

A client can reduce risk by using HTTPS, a dedicated callback path, and a narrow registration set. It should not accept a redirect URI from a user input at login time.

## Worked scenario: client secret rotation

Consider a synthetic confidential client with client identifier `synthetic-rp-one`. Its secret is stored in a secret manager. The provider sets `client_secret_expires_at` to a future time.

As the expiry approaches, the operator rotates the secret. The client uses the registration access token to update its registration. The provider returns a new secret.

The client stores the new secret immediately. It keeps the old secret available for a short overlap. The token endpoint may have in-flight requests that used the old secret. The overlap prevents those requests from failing.

After the overlap, the client removes the old secret. It records the rotation event in the audit log. The log includes the client identifier and issuer, not the secret.

Now assume the secret leaked. The response is faster. The client rotates the secret at once. The provider revokes tokens issued to the old credential. The client reviews recent token events for signs of misuse.

The same pattern applies to private key JWT. The client publishes a new public key at its `jwks_uri` before it starts signing with the new private key. The provider refreshes the client keys when it sees an unknown key identifier. The old key remains published until in-flight requests complete.

Rotation is not optional in a mature deployment. A secret with no expiry and no rotation is a long-lived credential with a large blast radius.

## Common mistakes and misconceptions

Mistake one. Registering a wildcard redirect URI such as `https://rp.example.test/*`. The specification requires exact matching.

Mistake two. Registering a browser client as confidential. The secret will leak.

Mistake three. Forgetting to register the post-logout URI. The provider will refuse the redirect.

Mistake four. Using the registration access token for API calls. It is only for registration management.

Mistake five. Ignoring `client_secret_expires_at`. A non-zero value means rotation is required.

Mistake six. Allowing every response type by default. Limit the registration to the flow the client uses.

## Advanced considerations

Sector identifiers support pairwise subjects. The provider combines the subject with a sector value so that different clients receive different identifiers. The sector value is often the host of a sector identifier URI. This reduces cross-client correlation.

Large estates use automated registration pipelines. An enrolment service obtains an initial access token and registers each application. The pipeline records the returned credentials in a secret manager. Human review is applied to names and redirect URIs.

Providers may require a signed software statement for registration. The statement is a JWT issued by a trusted authority. The provider validates it before it creates the client. This is an extension used in some regulated ecosystems.

Multi-tenant clients need separate registrations per issuer. A single client identifier is not portable across providers. Keys and secrets must be stored per issuer.

Audit records should record client identifier, issuer, registration events, and redirect URI changes. They must not record secrets.

## Registration in a regulated environment

Some sectors add controls around client registration. The goal is to prove that the registering party is a known organisation.

A software statement is a signed assertion about the client. A trusted authority issues it. The provider validates the signature and the stated values. The client cannot change the redirect URIs without breaking the statement.

An initial access token is issued through a separate enrolment process. The enrolment may require an out-of-band check. The token is short-lived and scoped to registration only.

A provider may require a review step before a client becomes active. The review checks the client name, logo, and redirect URIs. This reduces consent phishing.

These controls sit outside OpenID Connect Core. They are deployment policy. The underlying registration request is still the same JSON POST.

## Governance of registration data

Registration data becomes stale. Applications move hosts. Teams change. Secrets expire. A governance process keeps the data accurate.

Run a periodic review of registered clients. Confirm that each redirect URI is still in use. Confirm that each client name is still accurate. Remove registrations for retired applications.

Track ownership. Each client record should name a responsible team. The `contacts` metadata field can hold contact information. Treat it as operational data, not as a secret.

Review response types and grant types. A client that registered the implicit flow years ago may no longer need it. Narrow the registration to the flow in use. This reduces the attack surface.

Review logout configuration. A client that now supports logout should register the post-logout URIs and a logout URI. A client that moved to back-channel logout should update its registration.

Automate where possible. A configuration repository can be the source of truth. A pipeline can compare it with live registration data and report drift.

## Final guidance

Registration is a security control, not paperwork. Every redirect URI is a destination for codes. Every response type is a permitted flow. Every authentication method is a trust decision. Keep the registration narrow and reviewed. Rotate credentials before they expire. Remove clients that are no longer used.

For a new integration, choose the smallest metadata set that works. Register one exact HTTPS callback. Allow only the Authorization Code flow. Choose private key JWT when the provider supports it. Request only the scopes the application needs. Register post-logout URIs if logout is part of the design. This baseline avoids most of the weaknesses seen in older deployments.

## Why registration is a trust boundary

The provider makes several decisions based on registration data. It decides where a code may be delivered. It decides which flows a client may use. It decides how to authenticate the client at the token endpoint. It decides what name to show on a consent screen. Each decision is an input to a security control.

This makes the registration record a trust boundary. Data inside the record is trusted. Data outside it is not. An authentication request that names an unregistered redirect URI must fail. A token request that uses an unregistered grant type must fail. A consent screen that shows a name chosen by an attacker can mislead the user.

The boundary is only useful when the provider enforces it. A provider that accepts a redirect URI that merely resembles a registered one has moved the boundary. A provider that allows any response type has removed it. A client that registers more than it needs widens it.

On the client side, the boundary appears at credential storage. The client identifier is public. The secret or private key is not. Anything that can read the client credential can act as the client. A browser bundle cannot keep a secret. A server-side secret manager can.

A useful way to review registration is to ask what an attacker gains by changing each field. Changing a redirect URI can deliver codes to the attacker. Changing a grant type can enable a weaker flow. Changing a client name can support phishing. Changing a JWKS URI can allow attacker-signed client assertions. The answers rank the fields by importance.

## Final reminder

Keep a copy of the approved registration metadata in version control. Compare it with live registration data during each release. Drift is easier to fix when you know what changed.

## Summary

Registration fixes the client's security policy at the provider. It sets redirect URIs, response types, grant types, subject type, and authentication method. Dynamic registration uses a JSON POST to the discovered endpoint. Returned secrets and registration tokens need secure storage. Exact redirect URI matching and strong client authentication protect the flow.

The next note presents the complete OIDC architecture diagram.

## References

- [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Dynamic Client Registration Protocol, RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) — IETF. July 2015. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
