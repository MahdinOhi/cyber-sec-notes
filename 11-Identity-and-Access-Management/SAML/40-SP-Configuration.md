---
title: SAML Service Provider Configuration
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - service-provider
  - python3-saml
  - strict-mode
  - acs
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Service Provider Configuration

> [!info]+ Key idea
>
> The service provider configuration is where validation policy lives. A correct SP enables strict mode, pins the IdP certificate and endpoints, requires signatures at the expected levels, validates every condition, and keeps request and replay state on the server.

## 1. Introduction: configuration is a security control

A SAML toolkit is only as safe as its settings. The same library can enforce a strong validation funnel or accept almost anything, depending on a few flags. The python3-saml toolkit changed its default behaviour over time: strict mode became active by default in version 1.8.0, SHA-256 and RSA-SHA256 became defaults in 1.13.0, and older versions had signature wrapping bugs. An operator who copies an old configuration from the internet may silently disable years of security improvements.

This note explains the settings that matter and the endpoints an SP must implement. It uses the local federation from [[38-Local-IdP-SP-Setup]] and synthetic identities only.

> [!warning]+ Strict mode is mandatory
>
> The python3-saml documentation states that in production the `strict` parameter must be true, otherwise the environment is not secure. With strict mode off, the toolkit accepts messages that skip validation. Never disable it to make a broken integration work.

## 2. The settings files

python3-saml uses `settings.json` for entity and endpoint data and `advanced_settings.json` for security policy. Both can also be supplied as dictionaries.

### 2.1 Core entity settings

```json
{
  "strict": true,
  "debug": false,
  "sp": {
    "entityId": "https://sp.lab.example.test/metadata",
    "assertionConsumerService": {
      "url": "https://sp.lab.example.test/acs",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
    },
    "singleLogoutService": {
      "url": "https://sp.lab.example.test/sls",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "NameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified",
    "x509cert": "",
    "privateKey": ""
  },
  "idp": {
    "entityId": "https://idp.lab.example.test/metadata",
    "singleSignOnService": {
      "url": "https://idp.lab.example.test/sso",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "singleLogoutService": {
      "url": "https://idp.lab.example.test/slo",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
    },
    "x509cert": "PUBLIC_CERTIFICATE_WITHOUT_PEM_MARKERS"
  }
}
```

Purpose: define the SP's identity and endpoints and the IdP's identity, endpoints, and signing certificate. Explanation: `entityId` must match the SP metadata exactly. The ACS binding is HTTP-POST for python3-saml responses. The SLO binding is HTTP-Redirect. `idp.x509cert` is the public certificate from trusted IdP metadata, without PEM markers. The SP's own certificate and key go in `sp.x509cert` and `sp.privateKey` when the SP signs requests or receives encrypted assertions; in a lab they can be stored in the `certs` folder instead. Expected output: settings that pass the toolkit's validator. Error handling: read the named field in the validation error and correct it. Security considerations: never paste a private key into a shared document; keep it in a protected file. Limitations: illustrative, `NOT_TESTED` here. Testing: generate SP metadata and confirm the entity ID and endpoints match.

Multiple IdP certificates during rollover are handled with `idp.x509certMulti`, which holds lists of signing and encryption certificates. When that option is used, the single certificate and fingerprint settings are ignored. Remove the retired certificate after the transition. See [[33-Certificate-Management]].

### 2.2 Security policy settings

```json
{
  "security": {
    "authnRequestsSigned": false,
    "logoutRequestSigned": false,
    "logoutResponseSigned": false,
    "wantMessagesSigned": true,
    "wantAssertionsSigned": true,
    "wantNameId": true,
    "wantAttributeStatement": true,
    "wantAssertionsEncrypted": false,
    "rejectDeprecatedAlgorithm": true,
    "signatureAlgorithm": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
    "digestAlgorithm": "http://www.w3.org/2001/04/xmlenc#sha256",
    "allowRepeatAttributeName": false,
    "allowSingleLabelDomains": false,
    "failOnAuthnContextMismatch": false
  }
}
```

Purpose: require signatures and enforce modern algorithms. Explanation:

- `wantMessagesSigned` requires a signature on the response or logout message.
- `wantAssertionsSigned` requires a signature on the assertion itself.
- `wantNameId` requires a NameID in the response.
- `wantAttributeStatement` requires an attribute statement.
- `wantAssertionsEncrypted` requires encrypted assertions when the IdP supports encryption.
- `authnRequestsSigned`, `logoutRequestSigned`, and `logoutResponseSigned` make the SP sign its outgoing messages. Enable them when the IdP requires it.
- `rejectDeprecatedAlgorithm` rejects legacy algorithms; keep it true. See [[36-Weak-Algorithms]].
- `allowRepeatAttributeName` should stay false; duplicate attribute names are ambiguous.
- `allowSingleLabelDomains` is for container and Kubernetes test environments and should stay false in normal deployments.
- `failOnAuthnContextMismatch` enforces the requested authentication context. Enable it when the SP requires a specific assurance level, and coordinate with the IdP.

Expected output: unsigned responses are rejected. Error handling: fix the IdP signing configuration rather than relaxing these flags. Security considerations: requiring both message and assertion signatures narrows the structural freedom an attacker has. Limitations: illustrative settings, `NOT_TESTED` here. Testing: remove one signature in a lab response and confirm rejection.

## 3. The request dictionary

The toolkit does not read the web framework request directly. The application maps it to a dictionary. The python3-saml documentation gives the exact keys, shown here for Flask.

```python
from urllib.parse import urlparse


def prepare_request(request):
    url_data = urlparse(request.url)
    return {
        "http_host": request.netloc,
        "script_name": request.path,
        "get_data": request.args.copy(),
        "post_data": request.form.copy(),
        "https": "on" if request.scheme == "https" else "off",
        "query_string": request.query_string.decode(),
        "validate_signature_from_qs": False,
    }
```

Purpose: adapt a framework request to the toolkit's expected shape. Prerequisites: a Flask request or equivalent. Explanation: the toolkit uses `http_host` and `script_name` to build the current URL for destination checks. `get_data` and `post_data` hold the SAML parameters. `https` tells the toolkit whether the request arrived over TLS. `validate_signature_from_qs` can be set to true to validate Redirect binding signatures from the raw query string, which works across IdPs that differ in URL encoding. Expected output: a dictionary accepted by `OneLogin_Saml2_Auth`. Error handling: missing keys cause destination validation failures. Security considerations: set `https` accurately; a wrong value breaks validation or weakens cookie handling. Limitations: illustrative, `NOT_TESTED` here. Testing: start a login and confirm no destination error.

For HTTP-Redirect binding signature issues, the toolkit also offers `lowercase_urlencoding` for IdPs that use lowercase hex encoding. Use the raw query string option first because it avoids guessing.

## 4. Endpoints

An SP needs four routes. Each is a security boundary.

### 4.1 Metadata route

Publish the SP metadata from the toolkit, validate it before serving, and set the content type to `application/samlmetadata+xml`. See [[39-Metadata-Generation]].

### 4.2 Login route

The login route starts SSO and stores the request ID before redirecting.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth

auth = OneLogin_Saml2_Auth(prepare_request(request))
url = auth.login()
request_id = auth.get_last_request_id()
if not request_id:
    raise RuntimeError("No request ID")

session.setdefault("saml_pending_requests", {})
session["saml_pending_requests"][request_id] = {"issuer": EXPECTED_IDP_ENTITY_ID}
session.modified = True
return redirect(url)
```

Purpose: record the outgoing AuthnRequest ID for later correlation. Prerequisites: server-side session storage. Explanation: `login()` builds the AuthnRequest URL. The ID is stored in a collection so multiple browser tabs work. Expected output: the browser is redirected to the IdP. Error handling: a missing ID stops the flow. Security considerations: the session must not be writable by the browser. See [[31-InResponseTo-Validation]].

### 4.3 Assertion consumer service

The ACS is the most sensitive endpoint. It must validate everything before creating a session.

```python
auth = OneLogin_Saml2_Auth(prepare_request(request))
auth.process_response()
errors = auth.get_errors()
if errors or not auth.is_authenticated():
    app.logger.warning("ACS reject %s %s", errors, auth.get_last_error_reason())
    return generic_error()

received = auth.get_last_response_in_response_to()
pending = session.get("saml_pending_requests", {})
if not received or pending.pop(received, None) is None:
    return generic_error()

if EXPECTED_SP_ENTITY_ID not in auth.get_audiences():
    return generic_error()

if not acquire_replay_ids(auth):   # atomic insert into shared cache
    return generic_error()

session.modified = True
session["samlUserdata"] = auth.get_attributes()
session["samlNameId"] = auth.get_nameid()
session["samlSessionIndex"] = auth.get_session_index()
session["samlSessionExpiry"] = auth.get_session_expiration()
```

Purpose: validate the response, correlate the request, enforce single use, and create a session. Prerequisites: strict mode, a pending-request store, and a shared replay cache. Explanation: `process_response` performs the protocol and cryptographic checks. The remaining code handles correlation, audience defence in depth, and replay. Expected output: a session containing NameID, attributes, and session limits. Error handling: every failure returns a generic error and sets no session data. Security considerations: do not redirect to `RelayState` without checking it against an allowlist; the toolkit documentation warns about open redirects through RelayState. Limitations: illustrative and `NOT_TESTED` here. Testing: replay a captured lab response and confirm the second attempt fails.

### 4.4 Single logout service

The SLS endpoint processes both logout requests from the IdP and logout responses to the SP's own requests. Use `process_slo` with a callback that clears the local session. Validate the response ID against the outgoing logout request ID. See [[09-Single-Logout-Service]] and [[41-IdP-Configuration]].

## 5. Request handling flow

```mermaid
flowchart TD
  A["User visits login"] --> B["SP stores request ID"]
  B --> C["Redirect to IdP"]
  C --> D["IdP posts response to ACS"]
  D --> E["process_response in strict mode"]
  E --> F{"Errors or not authenticated?"}
  F -->|Yes| X["Generic error, no session"]
  F -->|No| G{"InResponseTo matches pending?"}
  G -->|No| X
  G -->|Yes| H{"Audience and replay checks pass?"}
  H -->|No| X
  H -->|Yes| I["Create session"]
  I --> J["Allowlisted redirect or attributes page"]
```

The diagram places all decisions before session creation. A failure at any stage leads to the same generic error.

## 6. Encryption options

If the IdP encrypts assertions, the SP needs a private key. Generate a separate SP encryption certificate and key, publish the public certificate in SP metadata, and configure the private key in the settings. The `wantAssertionsEncrypted` flag requires encrypted assertions. The toolkit also supports `wantNameIdEncrypted` for encrypted NameIDs. Encryption protects confidentiality on the browser path but does not replace signature validation; a signed and encrypted assertion still needs every condition check. See [[20-XML-Encryption]].

## 7. Monitoring and failure handling

Log validation failures with an error code, a reason, and a correlation identifier. Do not log full assertions or base64 fields. Track rejected responses, replay rejections, and signature errors separately. See [[28-Signature-Validation-Errors]] for a triage method.

A toolkit error must never be handled by continuing with raw attributes. The only safe outcome is rejection. When a partner changes configuration, fix the IdP or update metadata; do not relax the SP.

## 8. Common mistakes and misconceptions

- Copying settings from an old tutorial with `strict` set to false.
- Using a certificate fingerprint as the only IdP trust value.
- Storing the pending request ID in a browser cookie the user can edit.
- Redirecting to `RelayState` without an allowlist.
- Treating an empty error list as authentication without calling `is_authenticated()`.
- Forgetting to set the `https` flag correctly behind a reverse proxy.
- Keeping one global pending request slot, which breaks multiple tabs.
- Disabling `rejectDeprecatedAlgorithm` to accept an old IdP signature.

## 9. Relation to other topics

- [[38-Local-IdP-SP-Setup]] builds the lab this configuration runs in.
- [[39-Metadata-Generation]] produces the metadata the SP publishes and consumes.
- [[37-SAML-Assertion-Validation-Steps]] defines the checks the SP must complete.
- [[30-Audience-and-Recipient-Validation]] explains the audience and destination checks.
- [[31-InResponseTo-Validation]] explains the pending-request store.
- [[29-Assertion-Replay]] explains the shared replay cache.
- [[42-Assertion-Inspection]] shows how to inspect the resulting message.

## 10. Summary

Configure the SP with strict mode, exact entity IDs and endpoints, a trusted IdP certificate, and signature requirements at the expected levels. Map web framework requests accurately, store outgoing request IDs in a server-side session, and make the ACS validate signature, correlation, audience, replay, and conditions before creating a session. Keep `rejectDeprecatedAlgorithm` enabled, protect private keys, log failures privately, and treat RelayState as untrusted.


## 8. Configuration review and change control

SP settings change more often than teams expect. A new partner is added, an endpoint moves behind a proxy, a certificate rolls, or a library upgrade changes a default. Each change is a chance to weaken validation accidentally. Keep the settings in version control without private keys, review diffs, and record the reason for each change.

Build a short review checklist around the settings that affect security. Confirm `strict` is true. Confirm `rejectDeprecatedAlgorithm` is true. Confirm both signature requirements are enabled. Confirm the IdP certificate comes from trusted metadata. Confirm the entity ID and endpoints match the published metadata. Confirm no single-label domain exception is present in production. Confirm pending request and replay stores are configured and shared. Run the checklist after every change, not only at deployment.

Test configuration changes in a copy of the lab first. The local federation from [[38-Local-IdP-SP-Setup]] is small enough that a full login cycle takes seconds. A change that passes there is ready for review; a change that fails there should never reach a live environment. Record the test result with the configuration diff so a later reader can see why the change was accepted.

Be cautious with settings that loosen validation. `allowSingleLabelDomains`, a disabled signature requirement, and a fingerprint-only trust configuration are all convenient in a container and dangerous in production. If one is needed temporarily, give it an owner and an expiry date. Remove it through a reviewed change rather than waiting for someone to notice.

## 9. End-to-end failure handling

A rejected login should fail in the same way regardless of cause. The browser sees a generic message with no detail. The server log receives the error codes, reason, correlation identifier, issuer, assertion ID, and source address. No session is created, no pending request entry remains consumed, and no replay cache entry is inserted. This uniform behaviour prevents an attacker from using error differences to learn about the configuration.

Implement the failure path once, not per check. A single function that logs and returns the generic error is easier to audit than scattered error branches. Ensure that every validation stage calls it on failure. Review the code for paths that continue after a check fails, even if they appear harmless. A path that reads attributes for a log line can still leak personal data.

Test failure handling in the lab. Break one field at a time using the cases in [[Signed-Assertion-Validation-Lab]] and confirm the same generic page appears each time. Then inspect the log to confirm the specific reason was recorded. This separation of internal detail and external message is a small but important part of the security boundary.

## 10. Operational metrics for the SP

Track accepted logins, rejected responses, replay rejections, correlation failures, signature failures, and cache errors as separate counters. A change in one counter is more informative than a change in the total. Alert on sudden changes, especially replay rejections and cache errors, which are more likely to indicate an attack or a broken control than routine configuration drift.

Track the number of pending request entries and the size of the replay cache. Both should stay bounded. A growing pending store suggests entries are not expiring or that an attacker is starting many flows. A replay cache that grows without bound suggests the TTL is too long. These are operational signs that the security design is not being applied as intended.

Record library and toolkit versions in the same dashboard. When an advisory appears, the version list tells immediately which deployments are affected. The python3-saml project has shipped security fixes for signature wrapping, entity expansion, and signature validation bugs; knowing the version is the difference between a quick patch and a long investigation.

## 11. Summary of required behaviour

The SP must enable strict mode, publish valid metadata, trust the IdP certificate from a trusted source, require signatures, and complete the full validation sequence before session creation. It must keep pending request IDs and consumed assertion IDs in server-side state with atomic operations and short lifetimes. It must treat RelayState as untrusted, log failures privately, and fail closed on every error. A configuration that satisfies these points gives the validation policy a solid foundation.


## 12. Detailed walkthrough of a login in the configured SP

With the settings in place, follow one login through the code. The browser requests the login route. The application constructs a toolkit request dictionary, creates an `OneLogin_Saml2_Auth` object, and calls `login()`. The toolkit builds an AuthnRequest whose ID the application stores in the pending-request collection. The browser is redirected to the IdP SSO URL from the settings.

The IdP authenticates the synthetic user and posts a response to the ACS URL. The application rebuilds the request dictionary, including the `https` flag, and calls `process_response()`. With strict mode enabled, the toolkit verifies signatures, checks the status, and validates issuer, audience, destination, and conditions. The application checks `get_errors()` and `is_authenticated()`. Any failure returns the generic error page.

Next the application reads `get_last_response_in_response_to()`, looks up the pending entry, and removes it. It checks the audience through `get_audiences()` as defence in depth. It then inserts the assertion and message IDs into the shared replay cache with an atomic operation. Only after all of these steps does it write the NameID, attributes, session index, and session expiry to the session.

Logout follows the reverse path. `logout()` builds a LogoutRequest containing the NameID and SessionIndex stored at login. The IdP returns a LogoutResponse to the SLS endpoint. `process_slo()` validates it with the ID of the outgoing request and invokes a callback that clears the local session. The toolkit documentation provides complete demos for each endpoint; adapt them rather than reconstructing the request mapping.

## 13. Choosing between toolkit checks and application checks

A question that often arises is whether to duplicate a toolkit check in application code. For cryptographic and protocol checks, no. The toolkit is the right place for signature verification, canonicalization, and condition parsing. Duplicating them creates a second implementation that can disagree with the first.

For stateful and policy checks, yes. The toolkit does not know the application's pending request store, its Redis instance, or its allowlist of redirect targets. Those belong in the application. An audience check in application code is acceptable defence in depth if it uses an accessor such as `get_audiences()` and exact comparison. It must never replace the toolkit's own validation.

Keep the boundary clear in code comments and in the runbook. A future maintainer should be able to answer "which component enforces this check?" for every item in the validation sequence. If the answer is ambiguous, the check may be skipped by accident during a refactor.

## 14. Special cases

A response delivered to a different endpoint than the one in the settings fails the destination check. Behind a reverse proxy, set the public URL in the settings and pass forwarded values only from a trusted proxy. A misconfigured `https` flag in the request dictionary produces the same class of failure because the toolkit reconstructs the current URL from it.

Multiple IdPs are supported by storing several trust configurations, but each response must be matched to the correct one before its certificate is used. Use the issuer from the signed assertion, then select the configuration, then verify. Selecting the configuration from an unsigned value would let an attacker choose which key verifies the message. The toolkit's metadata parser can help build these entries, but only from allowlisted sources.

Encrypted assertions require the SP private key. Keep it in a protected file or a secrets manager, never in the settings file in source control. Rotation of the encryption key must be coordinated with the IdP, which publishes the matching public certificate in SP metadata. Encryption protects confidentiality; it does not reduce the need for signature and condition validation.

## 15. Final checklist

Before declaring the SP ready, confirm: strict mode is true; signatures are required; algorithms are modern; the IdP certificate is from trusted metadata; endpoints and entity IDs match the published metadata; pending requests and replay IDs use shared atomic stores with short TTLs; RelayState is allowlisted; failures are logged privately with correlation identifiers; no session is created before validation completes; and library versions are tracked. Every item corresponds to a control described elsewhere in this module. The configuration is the point where those controls become real.

## 16. Practice exercises

Reconfigure the lab SP one setting at a time and predict the outcome. Set `wantAssertionsSigned` to false and send a response with an unsigned assertion; observe whether the SP accepts it. Change the SP entity ID without updating metadata and observe the audience failure. Remove `rejectDeprecatedAlgorithm` and send a SHA-1 response signed by the lab IdP. Disable strict mode temporarily and observe which checks stop being enforced. Restore every setting after each exercise.

These experiments are valuable because they show what a flag actually does, not what its name suggests. A setting that appears minor can be the only control standing between the SP and a forged session. Keep a table of setting, prediction, observation, and lesson. Use only the local federation and synthetic identities; never perform these experiments against a real system.

Finish by restoring the reviewed baseline and running the negative tests in [[Signed-Assertion-Validation-Lab]]. A configuration is not ready until the baseline succeeds and every negative case fails without creating a session.

### Note on library defaults

Library defaults change between releases, which is why the settings in this note are explicit rather than implicit. Setting `strict` to true and choosing the algorithm identifiers yourself means an upgrade cannot silently weaken the SP. After any upgrade, compare the effective configuration with the reviewed baseline and run the negative tests. A default that changed upstream should be noticed in the test results, not in an incident report.

### Closing reminder

The SP configuration is the enforcement point for nearly every control in this module. When an integration is broken, the temptation is to relax a setting. The better habit is to capture a message, identify the failing field, and change the partner's configuration instead. Each setting described here exists because removing it reopens a specific attack. Treat the reviewed baseline as a security artifact and test every change against it.
## References

- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OWASP Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [Flask documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-27.
