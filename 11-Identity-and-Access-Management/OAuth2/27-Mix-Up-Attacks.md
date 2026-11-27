---
title: Mix-Up Attacks
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - mix-up
  - issuer
  - multi-provider
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Mix-Up Attacks

> [!info]+ Key idea
>
> A mix-up attack targets a client that talks to more than one authorization server. The attacker makes the client send its code and PKCE verifier to the wrong server, or makes it trust a token from the wrong issuer. RFC 9207 fixes the authorization response with an `iss` parameter, and RFC 9700 recommends per-issuer redirect URIs and strict issuer checks.

## 1. Introduction: confusion between providers

Many applications support several identity providers. An enterprise portal may accept a corporate provider and a partner provider. A software-as-a-service product may let each tenant connect its own provider. The client then has several authorization endpoints, several token endpoints, and several sets of signing keys.

This flexibility creates a new attack surface. The client must remember which provider a transaction belongs to. If an attacker can swap that association, the client may send a code intended for one provider to another provider's token endpoint, or accept a token from a provider the transaction never used. This is a mix-up attack, described in RFC 9700 Section 4.4.

> [!important]+ PKCE alone does not stop mix-up
>
> In a classic mix-up, the attacker obtains a code from a provider they control and injects it into a transaction with the honest provider. The client sends the code and its verifier to the honest provider's token endpoint. PKCE is satisfied because the client generated the verifier. The failure is that the client did not check which provider produced the response.

## 2. Attack mechanics

The classic mix-up attack proceeds as follows.

1. The victim client supports two authorization servers, an honest one and one controlled or influenced by the attacker.
2. The attacker starts a flow with the client using the attacker-controlled server, or intercepts the authorization response from that server.
3. The attacker obtains an authorization code from the attacker-controlled server.
4. The attacker causes the victim client to believe this code belongs to a transaction with the honest server. This can happen when the client uses the same redirect URI for both servers and stores only one pending transaction.
5. The client sends the code and its PKCE verifier to the honest server's token endpoint.
6. If the honest server accepts the code, it issues a token from the honest server. The attacker may then be able to use the verifier or code at the attacker-controlled server, or obtain a token that the client treats as coming from the honest server.

The precise impact depends on implementation. A common outcome is that the client stores a token issued by the wrong provider, leading to privilege confusion or account linkage errors.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant X as Attacker controlled AS
    participant C as Client app
    participant H as Honest AS

    A->>X: Start authorization flow
    X->>A: Authorization code from attacker AS
    A->>C: Inject code into honest provider callback
    C->>H: Token request with code and client verifier
    H->>C: Token or error
    C->>C: Without iss check, trust wrong issuer
```

The diagram shows the central failure: the client cannot tell which server produced the response. The fix is to make that information explicit and to bind the transaction to one issuer.

## 3. Variants

### 3.1 Token substitution

An attacker returns a token from a different server after the client exchanges a code. If the client does not validate the token's issuer against the issuer expected for that transaction, it accepts the wrong token. This is why issuer validation on tokens is as important as issuer identification on responses.

### 3.2 Discovery poisoning

A client that fetches metadata from a URL the attacker can influence may use the wrong authorization and token endpoints. The attacker then collects codes and verifiers. Pin the issuer and fetch metadata from a trusted, HTTPS-protected well-known URL. See [[09-Authorization-Server-Metadata]].

### 3.3 Cross-tenant confusion

In a multi-tenant client, each tenant has its own provider. An attacker who controls one tenant's provider can inject a response into another tenant's callback if the client identifies the tenant from a mutable request parameter. Bind the issuer and tenant at transaction creation, not at callback time.

## 4. Mitigations

### 4.1 Issuer identification with RFC 9207

RFC 9207 defines an `iss` parameter in successful authorization responses for the authorization code and hybrid flows. The client compares it with the issuer it expected for the transaction. A response with a missing or unexpected `iss` is rejected when the server advertises support.

### 4.2 Per-issuer redirect URIs

Register a different redirect URI for each authorization server, such as `https://app.example.test/oauth/callback/provider-a`. A code from provider A cannot be delivered to the callback for provider B if provider B does not accept that URI. This is a structural defence that does not depend on parsing a parameter.

### 4.3 Transaction binding

Store the issuer, client identifier, redirect URI, state, and PKCE verifier together in one pending transaction record keyed by state. On callback, look up the record by state, check the `iss` parameter against the stored issuer, and use the stored token endpoint. Never derive the provider from a query parameter supplied in the callback.

### 4.4 Token issuer validation

After the token response, validate the token's `iss` claim against the expected issuer. For JWTs, check the signature with keys from that issuer's JWKS endpoint. For opaque tokens, check `iss` in the introspection response. See [[23-Token-Audience-and-Issuer]].

### 4.5 Audience restriction

Bind tokens to the intended API with the resource indicator (RFC 8707). Even if a token from the wrong issuer is accepted by a confused client, the resource server will reject it if issuer and audience do not match its configuration.

## 5. Security analysis

| Defence | What it stops | Limitation |
|---|---|---|
| `iss` in authorization response | Response from unexpected server | Older servers may not send it |
| Per-issuer redirect URI | Delivery to the wrong callback | Requires registering several URIs |
| Transaction binding | Client using wrong endpoint or verifier | Requires disciplined session design |
| Token issuer validation | Token from wrong provider accepted | Needs correct metadata and keys |
| Audience restriction | Cross-API token replay | Does not identify the provider by itself |

The defences are complementary. Per-issuer redirect URIs are the strongest structural control because they prevent the response from reaching the wrong handler at all. Issuer parameters and token claims are necessary when a shared callback is unavoidable.

## 6. Practical implementation

### 6.1 Express client with per-issuer callbacks

```javascript
import { Issuer } from "openid-client";

const PROVIDERS = {
  "provider-a": {
    issuer: process.env.PROVIDER_A_ISSUER,
    redirectUri: "https://app.example.test/oauth/callback/provider-a",
  },
  "provider-b": {
    issuer: process.env.PROVIDER_B_ISSUER,
    redirectUri: "https://app.example.test/oauth/callback/provider-b",
  },
};

const clients = {};
for (const [key, cfg] of Object.entries(PROVIDERS)) {
  const issuer = await Issuer.discover(cfg.issuer);
  clients[key] = {
    client: new issuer.Client({
      client_id: process.env[`${key.toUpperCase()}_CLIENT_ID`],
      client_secret: process.env[`${key.toUpperCase()}_CLIENT_SECRET`],
      redirect_uris: [cfg.redirectUri],
    }),
    expectedIssuer: cfg.issuer,
    redirectUri: cfg.redirectUri,
  };
}

function callbackHandler(key) {
  return async (req, res) => {
    const entry = clients[key];
    const expected = req.session.oauthState;
    if (!expected || expected !== req.query.state) {
      return res.status(400).json({ error: "invalid_state" });
    }
    if (req.query.iss && req.query.iss !== entry.expectedIssuer) {
      return res.status(400).json({ error: "unexpected_issuer" });
    }
    const tokens = await entry.client.grant({
      grant_type: "authorization_code",
      code: req.query.code,
      redirect_uri: entry.redirectUri,
      code_verifier: req.session.verifier,
    });
    req.session.tokens = tokens;
    return res.redirect("/profile");
  };
}
```

Explanation: each provider has its own callback path, so a response for provider A cannot reach the provider B handler. The handler looks up the expected issuer from configuration, validates state, checks the `iss` parameter, and uses the correct client object for the token exchange. Dependencies: Node 20+, `openid-client`, `express-session`. This code is `NOT_TESTED` here.

### 6.2 Django transaction record

```python
import os
from django.http import HttpResponseBadRequest

PENDING = {}  # use a shared cache in production


def start(request, provider):
    state = os.urandom(24).hex()
    PENDING[state] = {
        "provider": provider,
        "issuer": os.environ[f"{provider.upper()}_ISSUER"],
        "redirect_uri": os.environ[f"{provider.upper()}_REDIRECT_URI"],
    }
    # build authorization request with state and PKCE challenge
    return state


def callback(request):
    state = request.GET.get("state")
    record = PENDING.pop(state, None)
    if not record:
        return HttpResponseBadRequest("Unknown transaction")
    if request.GET.get("iss") and request.GET["iss"] != record["issuer"]:
        return HttpResponseBadRequest("Unexpected issuer")
    # exchange using the client and endpoint for record["provider"]
```

Explanation: the pending record is created before the redirect and contains all binding information. The callback never reads the provider from the URL. In production, store the record in a shared cache with a short expiry, not in a process-local dictionary.

## 7. Advanced considerations

### 7.1 When `iss` is absent

RFC 9207 support is not universal. A client that must support older servers should rely on per-issuer redirect URIs and transaction binding, and treat a missing `iss` as acceptable only for servers known not to support the parameter. Record per-provider capability in configuration.

### 7.2 Metadata pinning

Pin the issuer string per provider and fetch metadata only from that issuer's well-known URL. Validate that the metadata document's `issuer` field equals the pinned value before using any endpoint. A mismatch indicates a configuration error or an active attack.

### 7.3 Client identifier in the response

Some providers include `client_id` in the authorization response. When present, check it against the expected client identifier for the transaction. It is another binding signal, though weaker than `iss` because it does not identify the server.

### 7.4 Multi-tenant discovery

In a tenant-aware client, the tenant is determined before the authorization request, for example from the hostname the user visited. Store it in the transaction record. Never accept a tenant identifier from the callback query string, because an attacker can change it.

### 7.5 Monitoring

Log the issuer seen in each authorization response and compare it with the expected issuer. A mismatch is a high-value signal. Alert on responses with missing state, unknown state, or unexpected issuer. Keep the token value out of these logs.

## 8. Common mistakes and misconceptions

- Using one callback URL for every provider and trusting a query parameter to select the provider.
- Ignoring the `iss` parameter because state is present.
- Fetching metadata from a URL taken from user input.
- Validating the token signature but not the token issuer.
- Assuming PKCE prevents mix-up by itself.
- Reusing a client identifier across providers without separate registration records.
- Treating an audience mismatch as an issuer problem.

## 9. Summary

Mix-up attacks exploit clients that cannot tell which authorization server produced a response. Use per-issuer redirect URIs where possible, check the RFC 9207 `iss` parameter, bind every transaction to one issuer and endpoint, and validate issuer and audience on the resulting token. These controls protect both the authorization response and the token that follows it.

## 8. Background: why multi-provider clients are harder

A client with one authorization server has a simple mental model. Every response comes from one place, and every token has one issuer. A client with several providers must track which provider owns each transaction. That tracking is state, and state is where mix-up attacks live.

RFC 6749 did not describe multiple authorization servers in detail. As federated login and customer-managed identity providers became common, researchers found that clients often stored a single "current provider" variable. An attacker could change that variable indirectly by controlling which provider produced a response. RFC 9207 was published to add an explicit issuer parameter to the authorization response. RFC 9700 (BCP 240, January 2025) recommended per-issuer redirect URIs and documented the attack as a distinct class.

> [!note]+ Standards status
>
> RFC 9207 is a published RFC and is the current mechanism for issuer identification in authorization responses. Its use is recommended by RFC 9700. Support varies by provider, so check metadata and product documentation before relying on it.

## 9. Worked mix-up scenario in a lab

Use synthetic tenants and two local authorization servers.

Setup: a client supports provider A and provider B with one shared callback. It stores one pending transaction globally. Both servers issue valid codes and JWT access tokens.

Step 1: the victim starts a flow with provider A. The client stores a state value and a PKCE verifier, but does not record which provider the transaction belongs to.

Step 2: the attacker, controlling provider B, obtains a code from provider B and induces the victim's browser to deliver it to the shared callback with the victim's state value. If the attacker can observe the state in the URL, this is straightforward in a lab.

Step 3: the client matches state, retrieves the verifier, and sends the code to the token endpoint recorded as current, which may be provider B's endpoint. A token is issued. If the client stores it as a provider A token, subsequent issuer and audience checks fail or, in a weak client, are skipped.

Step 4: configure per-provider callback paths. The injected callback arrives at the provider B handler and cannot be processed as a provider A transaction.

Step 5: add an issuer parameter check. A response from provider B delivered to the provider A handler is rejected even if the path is shared.

Record which handler processed each callback and whether a token was issued. Do not record token values. These are `NOT_TESTED` procedures here.

## 10. Validation checklist for reviewers

1. Does each provider have its own issuer configuration loaded from trusted metadata?
2. Does each provider have its own registered redirect URI?
3. Is the transaction record keyed by state and containing the expected issuer?
4. Does the callback derive the provider only from the transaction record?
5. Is the `iss` parameter checked when present?
6. Is a missing `iss` accepted only for providers known not to support RFC 9207?
7. Is the token issuer validated against the transaction's issuer?
8. Is the token audience validated against the target API?
9. Are signing keys fetched only from the expected issuer's JWKS endpoint?
10. Are metadata documents pinned and their issuer field verified?
11. Are mismatches logged as security events without token values?
12. Is there a test that injects a provider B response into a provider A callback?

Items 3, 4, and 7 are critical. A client that reads the provider from the callback URL is vulnerable regardless of other controls.

## 11. Operational considerations

Multi-provider clients need configuration management. Store issuer strings, client identifiers, redirect URIs, and metadata URLs in version-controlled configuration with review. When a provider changes its issuer, deploy the change to all client instances before the provider switches. A partial rollout produces valid responses that some instances reject.

Monitor issuer mismatch events by provider. A spike for one provider may indicate a configuration error or an active attack. Keep per-provider metrics for state failures and token validation failures.

Document which providers support issuer identification in the authorization response. Do not infer support from a single successful response; test it in a controlled flow. Record the capability in configuration so that the client can enforce a strict check where support exists.

## 12. Relationship to the token lifecycle

Mix-up defence spans two points in the token lifecycle. The first is the authorization response, where RFC 9207 identifies the issuer. The second is token validation, where the issuer claim and signature must match the transaction's provider. A failure at either point can lead to a token from the wrong provider being accepted.

```mermaid
flowchart TD
    A["Client starts transaction with provider A"] --> B["Store issuer state and verifier together"]
    B --> C["Authorization response arrives"]
    C --> D{"iss matches stored issuer"}
    D -->|"No"| E["Reject response"]
    D -->|"Yes"| F["Exchange at stored token endpoint"]
    F --> G["Token issued"]
    G --> H{"Token iss matches stored issuer"}
    H -->|"No"| E
    H -->|"Yes"| I["Audience and scope checks at API"]
```

The diagram shows that issuer checks repeat. Related notes are [[20-State-Parameter]], [[23-Token-Audience-and-Issuer]], [[26-Authorization-Code-Injection]], and [[30-RFC-9700-OAuth-Security-BCP]].

## 13. What PKCE does and does not do here

PKCE is a binding between a code and the client instance that created the challenge. In a mix-up attack, the client itself is confused about which provider it is talking to. It may hold a valid verifier and send it to the wrong token endpoint. The proof that PKCE provides is then true but irrelevant.

This is why RFC 9700 treats issuer identification and per-provider redirect URIs as separate controls. PKCE still helps in some mix-up variants. If an attacker injects a code from a provider for which they do not know the client's verifier, the exchange fails. But a classic mix-up uses a code from a provider the attacker controls and the client's own verifier, so PKCE is satisfied. Do not present PKCE as the fix for mix-up.

> [!important]+ Layered reasoning
>
> Ask which question each control answers. PKCE asks whether the party exchanging the code created the challenge. The `iss` parameter asks which server produced the response. State asks which browser transaction the response belongs to. Audience asks which API the token is for. A mix-up attack defeats the first question unless the others are also checked.

## 14. Provider capability matrix

Maintain a per-provider capability record in configuration. A useful format is a small table.

| Provider | Supports `iss` | Dedicated callback | Token format | Key source |
|---|---|---|---|---|
| Corporate provider A | Yes | `/oauth/callback/corp-a` | JWT | Its JWKS URL |
| Partner provider B | No | `/oauth/callback/partner-b` | Opaque | Introspection endpoint |
| Legacy provider C | Unknown | Shared callback | JWT | Pinned key set |

Explanation: provider B lacks issuer identification in the response, so the client relies on its dedicated callback and transaction binding. Provider C lacks both, so it should be scheduled for migration or isolated from other providers. Recording capabilities explicitly prevents a developer from assuming that all providers behave the same way.

## 15. Testing checklist for mix-up defences

Use two synthetic providers and an isolated client.

1. Start a transaction with provider A and deliver a response with `iss` set to provider B. Expect rejection.
2. Deliver a provider B code to the provider A callback path. Expect rejection by path isolation.
3. Remove the `iss` parameter for a provider that advertises support. Expect rejection.
4. Change the provider identifier in the callback query string. Expect no effect, because the provider comes from the transaction record.
5. Present a token whose `iss` claim matches the wrong provider. Expect rejection at validation.
6. Present a token signed by a key from the wrong JWKS endpoint. Expect rejection.
7. Point metadata discovery at a URL with a mismatched issuer field. Expect the client to refuse to use it.
8. Confirm that each provider uses its own registered redirect URI in the authorization request.

Record status codes and reason categories only. These are `NOT_TESTED` procedures here.

## 16. Shared callback trade-off

Some products must use one callback URL for all providers, often because of platform constraints or a legacy registration. In that case the structural defence of per-provider paths is unavailable. The client must compensate with strict transaction binding: state maps to a record that contains the expected issuer, token endpoint, client identifier, and verifier. The callback handler uses only the record, never request parameters other than state and code.

Add a second binding signal when the provider supports it. The `iss` parameter from RFC 9207 and, where present, a `client_id` in the response both help. For JWT tokens, validate the issuer claim against the stored value and use only the JWKS endpoint belonging to that issuer. For opaque tokens, use the introspection endpoint belonging to that issuer. A shared callback without these checks is the configuration in which mix-up attacks succeed.

## 17. Threat model of multi-provider clients

Spoofing: an attacker supplies a response from a different authorization server. Issuer checks and per-provider callbacks prevent it. Tampering: a modified issuer parameter is rejected. Repudiation: log issuer mismatches with transaction identifiers. Information disclosure: a code sent to the wrong handler may leak; dedicated callbacks prevent it. Denial of service: unknown state values must be discarded without allocating records. Elevation of privilege: a token from the wrong provider is rejected by token issuer and audience checks.

## 18. Decision record

```yaml
callback_strategy: per_issuer_path
transaction_binding: state_to_issuer_and_endpoint
issuer_parameter_check: when_supported
token_issuer_check: always
metadata_source: pinned_issuer_well_known
allow_missing_iss: known_legacy_providers_only
```

Explanation: the record makes the policy reviewable. See [[30-RFC-9700-OAuth-Security-BCP]].

## 19. Migration to per-provider callbacks

Register a new callback path for each provider. Update the client to use the correct path per provider and to bind state to the provider. Complete a login for each provider and confirm the correct handler processes it. Remove the shared callback registration only after all providers have migrated. Monitor issuer mismatch events during the overlap.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240), Section 4.4](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [openid-client Documentation](https://github.com/panva/openid-client) — Panva and contributors. Accessed 2026-11-27.
