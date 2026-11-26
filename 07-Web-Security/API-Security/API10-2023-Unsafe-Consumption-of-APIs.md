---
title: "API10:2023 Unsafe Consumption of APIs"
aliases:
  - Unsafe Consumption of APIs
  - Third Party API Trust
tags:
  - web-security
  - api-security
  - owasp-api-top-10
  - third-party
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API10:2023 Unsafe Consumption of APIs

> [!info]+ Key idea
>
> Unsafe Consumption of APIs happens when a system trusts data from a third-party API more than data from its own users. Attackers compromise the weaker third party, or feed it crafted values, and the trusted system accepts the result without validation. OWASP ranks this as API10 in the 2023 API Security Top 10.

## 1. Fundamentals

### The direction of trust

Most security training focuses on input from users. Developers validate form fields, request bodies, and headers. Data arriving from another API often receives less scrutiny because it is assumed to be structured and trustworthy. The official OWASP description states that developers tend to trust data received from third-party APIs more than user input and so adopt weaker standards. Attackers go after the integrated service instead of attacking the target directly.

The weakness is not the integration itself. Integrations are normal: payment providers, identity providers, shipping services, email services, map services, and data enrichment services. The weakness is an asymmetry. The same string is rejected when a user sends it but accepted when a partner API returns it.

### Why the third party is attractive

Attacking a partner can be easier than attacking the primary target for several reasons:

- The partner may have weaker authentication or a public webhook endpoint.
- The attacker may control data that the partner will later return, such as a profile name or a shipping address.
- A compromise of one partner can affect many customers of that partner, which is a supply chain style impact.
- Defenders often monitor inbound traffic to their own API and forget outbound integrations.

### Simple examples

1. A profile enrichment service returns a display name. The application inserts it into HTML without encoding, creating stored cross-site scripting.
2. A shipping API returns a tracking URL. The application redirects to it, creating an open redirect.
3. A payment webhook posts a JSON body. The application trusts it without verifying a signature and marks an order paid.
4. An external weather API returns a string used in a shell command. The attacker controls the string through a crafted query.
5. A partner API returns a huge response. The application loads it entirely into memory and exhausts capacity.

> [!note]+ Adjacent note
>
> [[API7-2023-Server-Side-Request-Forgery]] is about where the server sends a request. This note is about what the server believes when a response comes back. Both can occur in the same integration.

### Terminology

| Term | Meaning |
|---|---|
| Third-party API | An API operated by another organisation or another team outside the trust boundary. |
| Webhook | An HTTP callback where the provider sends an event to a subscriber. |
| Signature verification | Checking a cryptographic tag that proves a message came from the expected sender. |
| Data enrichment | Adding external information to a local record. |
| Supply chain | The chain of components and services a system depends on. |
| Canonicalisation | Converting data to a single standard form before validation. |

## 2. Technical Internals

### The integration trust boundary

Every outbound call and every inbound webhook crosses a trust boundary. On the outbound side, the application is a client and must protect itself from the response. On the inbound side, the application is a server and must authenticate the sender. Both directions need the same input validation that applies to user data.

A useful rule is that data does not become trustworthy because of how it arrived. A field is either validated or it is not. Its source changes the likelihood of malice, not the need for validation.

### Webhook verification

A webhook handler should verify a signature before parsing business fields. A common scheme uses an HMAC (Hash-based Message Authentication Code) over the raw request body with a shared secret:

```python
# Local illustration of webhook signature verification
import hmac
import hashlib

SECRET = b"lab-webhook-secret"

def verify(raw_body: bytes, signature_header: str) -> bool:
    expected = hmac.new(SECRET, raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header)
```

The function computes a SHA-256 HMAC over the exact bytes received and compares it with a constant-time comparison. `hmac.compare_digest` avoids timing leaks. The secret is a lab value. Verification must happen on the raw body before any JSON parsing, because parsers can normalise whitespace and change the signed bytes. A missing or invalid signature means reject with `401` and log the event.

```python
# Vulnerable local mock - DO NOT USE
@app.post("/api/webhooks/payment")
def payment_hook(body: PaymentEvent):
    if body.status == "paid":
        database.mark_paid(body.order_id)
    return {"ok": True}
```

This handler accepts any caller who can reach the endpoint. An attacker who knows an order identifier can mark it paid. It depends on a lab `PaymentEvent` model and `database`. Expected behaviour is that a forged event succeeds. That is the finding.

```python
# Corrected local mock
@app.post("/api/webhooks/payment")
async def payment_hook_safe(request: Request):
    raw = await request.body()
    if not verify(raw, request.headers.get("X-Lab-Signature", "")):
        raise HTTPException(status_code=401, detail="Unauthorized")
    body = PaymentEvent.model_validate_json(raw)
    if body.status == "paid":
        database.mark_paid(body.order_id)
    return {"ok": True}
```

The corrected handler reads the raw body, verifies the signature, then parses and acts. It also needs replay protection: a valid event captured once can be sent again. Store a short-lived event identifier and reject duplicates.

### Outbound response handling

An application calling a partner API should treat the response like untrusted input:

1. Enforce a timeout and a maximum response size.
2. Parse with a strict schema and reject unknown or unexpected types.
3. Validate each field used in a security decision, a URL, a query, or an output context.
4. Encode or escape values before placing them in HTML, SQL, shell commands, or headers.
5. Log validation failures with the partner name and field, not the raw payload when it may contain secrets.

### Integration flow diagram

```mermaid
flowchart TD
  P["Partner sends webhook or response"] --> V{"Signature or TLS identity verified?"}
  V -- "No" --> F["Return 401 and log"]
  V -- "Yes" --> S["Parse with strict schema"]
  S --> X{"Fields valid and bounded?"}
  X -- "No" --> R["Reject and alert"]
  X -- "Yes" --> C["Use validated values in business logic"]
  C --> O["Return response"]
```

The diagram places verification before parsing and validation before use. A design that parses first often fails because the parser accepts structures the verifier did not sign.

## 3. Security Analysis

### Root cause

The root cause is an asymmetry in validation. Data from partners bypasses controls applied to user data. A related cause is missing authentication on inbound callbacks, which lets an attacker impersonate the partner entirely.

### Prerequisites

For a webhook attack, the attacker needs to reach the callback endpoint and either forge a signature or find a handler with no signature check. For a response attack, the attacker needs to influence data that the partner will return, or to compromise the partner. A public profile field is a common influence point.

### Exploitation mechanism

The attacker sends crafted values to the partner, which stores them and later returns them in an API response. The target application consumes that response and uses the value in a dangerous context. The chain hides the origin: logs at the target show a normal partner response, and logs at the partner show a normal user profile update. This is why the category is a supply chain problem.

### Impact

Impact follows the sink. A value placed in HTML can cause cross-site scripting. A value used as a redirect target can cause an open redirect. A value placed in a database query can cause injection if the query is not parameterized. A forged webhook can create financial state such as marking an order paid. An oversized response can exhaust memory. In a supply chain compromise, many downstream customers can be affected at once.

### Detection

Detection focuses on validation failures. Log and alert when a partner response violates its schema, when a signature check fails, or when a field from a partner appears in an unusual context. Monitor the size and rate of webhook bodies. A sudden change in a partner's data shape is often a sign of compromise or a breaking change.

### Prevention and mitigation

1. Authenticate every inbound callback with a signature or a verified client certificate.
2. Verify signatures on raw bytes with a constant-time comparison.
3. Add replay protection with a short-lived event identifier.
4. Validate every field from a partner with the same strictness used for user input.
5. Encode values for the context where they are used.
6. Bound response size, timeout, and retry behaviour.
7. Pin partner endpoints and validate TLS certificates.
8. Keep secrets for partner authentication in a managed store. See [[Secrets-Management]].
9. Monitor and alert on validation failures and signature failures.

> [!important]+ Replay is separate from forgery
>
> A correctly signed event can still be replayed. Signature verification proves who sent a message, not that the message is new. Add an event identifier and a deduplication store.

### Common mistakes

- Skipping signature checks because the callback endpoint uses a secret path.
- Parsing JSON before verifying the signature.
- Using a plain string comparison for HMAC values.
- Trusting a partner's `status` field as a final authority.
- Retrying a webhook indefinitely without bounds, creating a self-inflicted denial of service.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests httpx
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with a webhook endpoint. The local secret is a dummy value. Expected output is a startup line, which is illustrative.

### Sending a signed and unsigned webhook

```bash
# Unsigned attempt - should be rejected by the corrected handler
curl -s -i -X POST "http://127.0.0.1:8000/api/webhooks/payment" \
  -H "Content-Type: application/json" \
  -d '{"orderId":"lab-1","status":"paid"}'
```

The request has no signature header. Against the vulnerable handler it returns `200` and marks the dummy order paid. Against the corrected handler it returns `401`. These are illustrative lab outcomes, not captured output.

```python
import hmac
import hashlib
import requests

body = b'{"orderId":"lab-1","status":"paid"}'
secret = b"lab-webhook-secret"
signature = hmac.new(secret, body, hashlib.sha256).hexdigest()

r = requests.post(
    "http://127.0.0.1:8000/api/webhooks/payment",
    data=body,
    headers={
        "Content-Type": "application/json",
        "X-Lab-Signature": signature,
    },
    timeout=5,
)
print(r.status_code)
```

This script signs the exact bytes it sends and posts them to the local mock. Install `requests` first. A corrected handler returns `200` for this legitimate event. The expected `200` is illustrative; run the lab to confirm. Do not send events to a real payment system.

### Validation of an outbound response

```python
from pydantic import BaseModel, HttpUrl, constr

class PartnerProfile(BaseModel):
    displayName: constr(max_length=64)
    homepage: HttpUrl | None = None

data = partner_client.get_profile(user_id)   # lab client
profile = PartnerProfile.model_validate(data)
```

The `PartnerProfile` model limits the name length and requires a valid URL for the homepage. A value that fails validation is rejected before use. The lab client is illustrative. In real code, wrap the call with a timeout and a size limit before validation.

### Framework support

Django REST Framework parsers and serializers can enforce schemas on webhook bodies. Express middleware can verify signatures before route handlers. FastAPI uses dependencies as shown. Every framework supports the pattern; none applies it automatically.

## 5. Advanced Topics

### Supply chain governance

Each integration needs an owner, a data classification, a documented list of fields used, and an exit plan. When a partner changes its schema, the contract test should fail in a controlled way rather than in production. Version pinning and a staging endpoint help. A register of integrations is a natural extension of the API inventory in [[API9-2023-Improper-Inventory-Management]].

### Zero-trust posture toward partners

A zero-trust posture means a partner identity is authenticated and authorised for each action, just like an internal service. No partner is trusted because of its network address. Mutual TLS can bind a specific workload identity to the connection. See [[Mutual-TLS]] and [[Service-to-Service-Authorization]]. The same posture applies to internal teams: a service owned by another department is still outside the local trust boundary.

### Handling compromise of a partner

Assume a partner may be compromised. Limit the fields consumed from it, avoid using partner data as the sole authority for high-value decisions, and require a second signal before acting. A payment status from a webhook may be followed by a direct query to the provider before goods are released. This adds a call but reduces the impact of a forged event.

### Relationship to other categories

Unsafe consumption often creates a classic vulnerability at the sink. If partner data is placed unencoded into HTML, the finding is cross-site scripting; API10 explains why the input was trusted. If partner data drives a server-side fetch, API7 applies. Reports should name the root category and the resulting technical impact.

> [!note]+ What was not tested
>
> The HMAC examples and curl commands are lab illustrations written for this note. They were not executed. The shared secret is a dummy value. Confirm the exact signature format with each provider's documentation.

### A second worked scenario: the redirect sink

Consider an application that offers a "track shipment" feature. It calls a carrier API, receives a tracking object with a `trackingUrl`, and redirects the user to that URL when they click a button. The developer assumes the carrier controls the value. In fact, the merchant sets a free-text reference field that the carrier echoes back inside the tracking object. An attacker who controls a merchant account places an address for a site they operate in that field. The application redirects the victim there. The page looks like the trusted application because the redirect came from it. This is an open redirect caused by unsafe consumption.

The correction has three parts. The application validates the returned URL against an allowlist of carrier domains. It uses a relative redirect to its own tracking page instead of redirecting externally. It encodes the displayed value for the HTML context. Each part addresses a different sink, and none of them depends on the carrier being trustworthy.

The same pattern applies to every field from a partner. Ask what context the field will reach. If it reaches HTML, encode it. If it reaches a query, parameterize it. If it reaches a shell, avoid the shell entirely. If it reaches a redirect, allowlist the destination. A data classification of "came from a partner" does not change any of those decisions.

### Testing checklist for integrations

A review of an integration should answer the following questions with evidence.

1. Which fields from the partner are consumed, and where does each field end up?
2. Is every inbound callback authenticated with a signature or certificate?
3. Is the signature verified on raw bytes before parsing?
4. Is there replay protection, and how long is an event identifier retained?
5. Are timeouts and maximum response sizes set on every outbound call?
6. Does a strict schema validate the response before use?
7. Are partner secrets stored in a managed store and rotated?
8. Are validation failures logged and alerted on?
9. Is there a second signal before a high-value action is taken?
10. Can the integration be disabled quickly if the partner is compromised?

The tenth question is often neglected. A kill switch that disables an integration without a deployment gives responders a fast way to contain an incident. It should be reachable by the on-call team and tested during an exercise.

### Why this category grows

Modern applications consume more external data each year: identity providers, analytics, fraud scores, maps, payment status, shipping, and generative model outputs. Every new integration expands the amount of data that crosses a trust boundary. Organisations that apply strict validation only to user input will see this category grow. The scalable fix is a single shared policy for all external data, regardless of whether it came from a browser, a partner, or a queue.

### Model outputs as external data

A newer variant appears when an application consumes output from a machine learning model, including large language models. The output is text generated from inputs that may be influenced by an attacker. It must be treated like any other untrusted value. Placing model output directly into HTML, a shell command, a database query, or a redirect recreates classic injection problems under a new name. A model may also return a URL that the application fetches, which combines with [[API7-2023-Server-Side-Request-Forgery]].

The practical control is the same: define the exact shape the application accepts, validate against it, and encode the value for the destination context. Where a model is asked to choose an action, keep the set of allowed actions server-side and map the output to one of them. Never let generated text become executable code or an unrestricted destination. Logging is important because model behaviour changes without a code deployment; a validation failure rate that rises over time is a signal that the model's output distribution changed.

### Building a reusable integration policy

A single policy module for external data avoids the asymmetry that creates this category. The module exposes functions such as "validate string for this context" and "validate URL against this allowlist". Both user input and partner data pass through the same functions. A code review then asks whether an external value reached business logic without passing through the module. Static analysis can help by flagging fields from integration models used in sinks such as redirects, HTML templates, or command execution.

The policy module also gives security a single place to improve. When a new context is added, the encoding rule is added once. When a partner changes its schema, the strict parser is updated in one place. This is the same centralisation argument made for authorization in [[API1-2023-Broken-Object-Level-Authorization]], applied to data instead of decisions.

## References

- [OWASP API Security Top 10 2023 — API10:2023 Unsafe Consumption of APIs](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [RFC 2104 — HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF. 1997. Accessed 2026-11-26.
- [OWASP Webhook Security guidance](https://cheatsheetseries.owasp.org/cheatsheets/Web_Service_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Pydantic documentation — Validation](https://docs.pydantic.dev/latest/concepts/validation/) — Pydantic maintainers. Accessed 2026-11-26.
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html) — MITRE. Accessed 2026-11-26.
- [Stripe documentation — Webhook signature verification](https://docs.stripe.com/webhooks/signature) — Stripe. Accessed 2026-11-26.
- [OWASP Software Supply Chain guidance](https://owasp.org/www-project-software-component-verification-standard/) — OWASP. Accessed 2026-11-26.
