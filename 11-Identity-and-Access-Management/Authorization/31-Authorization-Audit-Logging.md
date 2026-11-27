---
title: Authorization Audit Logging
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - audit
  - logging
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authorization Audit Logging

> [!info]+ Key idea
>
> Authorization audit logs record who asked to do what, which object was involved, what decision was made, and why. They make decisions reproducible and turn silent failures into detectable events.

## Introduction

A denial without a log is invisible. A suspicious allowance without a log cannot be investigated. Authorization logging is the bridge between enforcement and detection.

This note covers what to record, what never to record, how to structure events, and how to use them in monitoring. Cross-module logging and forensics belong in `09-Digital-Forensics/` and `IAM-Fundamentals/` notes.

> [!warning+] Never log secrets
>
> Do not log passwords, tokens, cookies, MFA secrets, recovery codes, private keys, or full request bodies. Use synthetic identifiers in examples.

## What to record

A useful authorization event contains these fields.

- Timestamp with time zone.
- Event identifier, unique for correlation.
- Request identifier, shared with other logs for the same request.
- Subject identifier from the verified identity.
- Original subject when a deputy acts on behalf of someone. See [[23-Confused-Deputy]].
- Tenant identifier from server-side context.
- Action, such as `invoice.approve`.
- Object identifier and object type.
- Decision: permit, deny, not-applicable, or indeterminate.
- Reason code, such as `tenant-mismatch`.
- Policy version used.
- Source network or region, when available.
- Session age or authentication method, when relevant.

Record both successes and failures for sensitive actions. For routine reads, record failures and sample successes to control volume.

## What never to record

1. Raw tokens or cookies.
2. Passwords and password hashes.
3. MFA secrets and recovery codes.
4. Private keys and certificates with private material.
5. Full request or response bodies that may hold personal data.
6. Unnecessary personal data such as full names or addresses.
7. Secrets from environment variables.

> [!important]+ Log the identifier, not the secret
>
> A subject identifier, object identifier, and reason code are enough to reconstruct a decision. Extra data adds privacy and breach risk without adding security value.

## Event structure

Use structured events, not free-form text. JSON lines are common.

```json
{
  "event": "authorization.decision",
  "ts": "2026-11-27T10:15:00Z",
  "request_id": "req-77",
  "subject": "usr-10021",
  "original_subject": "usr-10021",
  "tenant": "north",
  "action": "document.read",
  "object": {"id": "doc-8842", "type": "document"},
  "decision": "deny",
  "reason": "tenant-mismatch",
  "policy_version": "doc-policy-4"
}
```

Explanation: the event is compact and iterable by a log pipeline. Purpose: support searching and alerting.

Common errors: logging the raw `Authorization` header; omitting the reason; using local time without a zone.

## Logging in Django

Purpose: emit a structured decision event from a view.

Prerequisites: Django with a configured logger and a synthetic decision function.

Dependencies: Python standard library logging.

```python
# Synthetic Django audit logging, no real credentials
import json
import logging

audit = logging.getLogger("authz.audit")


def emit_decision(request, decision, object_id):
    event = {
        "event": "authorization.decision",
        "request_id": getattr(request, "request_id", None),
        "subject": str(request.user.pk),
        "tenant": request.user.tenant_id,
        "action": "document.read",
        "object": {"id": str(object_id), "type": "document"},
        "decision": decision.effect,
        "reason": decision.reason,
        "policy_version": decision.policy_version,
    }
    audit.info(json.dumps(event, separators=(",", ":")))
```

Explanation: the function builds a dictionary and writes compact JSON. Purpose: keep one event per decision.

Expected output: a JSON line in the audit log.

Common errors: including `request.META` wholesale; logging the session dictionary; using string formatting that breaks JSON.

Security considerations: restrict access to audit logs. Do not let application code edit or delete them.

Limitations: this example has no integrity protection. Forward events to a tamper-evident store.

### Logging middleware

A middleware can log every denial centrally.

```python
# Synthetic denial middleware, no real credentials
class DenialLoggingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        if response.status_code in (401, 403):
            audit.warning(json.dumps({
                "event": "authorization.denied",
                "path": request.path,
                "method": request.method,
                "subject": getattr(getattr(request, "user", None), "pk", None),
                "request_id": getattr(request, "request_id", None),
            }))
        return response
```

Explanation: the middleware logs after the response is produced. Purpose: cover routes that deny in middleware.

Expected output: a warning event for each 401 or 403.

Common errors: logging the full query string; forgetting that 404 may also represent a denial.

## Logging in Express

```javascript
// Synthetic Express decision logging, no real secrets
function logDecision(req, decision, objectId) {
  audit.info(JSON.stringify({
    event: "authorization.decision",
    requestId: req.requestId,
    subject: req.ctx && req.ctx.subjectId,
    tenant: req.ctx && req.ctx.tenantId,
    action: req.actionName,
    object: { id: objectId, type: "document" },
    decision: decision.effect,
    reason: decision.reason,
    policyVersion: decision.policyVersion,
  }));
}
```

Explanation: the function writes a structured event. Purpose: consistent format across services.

Expected output: one JSON line per decision.

Common errors: logging `req.headers`; omitting the tenant.

## Using logs for detection

Alert on these signals:

1. Many denials from one subject in a short window.
2. Calls to administrative actions by low-privilege subjects.
3. Repeated cross-tenant denials, which may indicate enumeration.
4. A denial reason spike, such as many `tenant-mismatch` events.
5. Privileged actions outside normal hours.
6. Decisions with `indeterminate` or `pdp-unavailable`, which indicate dependency problems.
7. A sudden drop in decision volume, which may indicate bypass.

```sql
-- Synthetic detection query for cross-tenant enumeration
SELECT subject, count(*) AS denials
FROM authz_events
WHERE reason = 'tenant-mismatch'
  AND ts > now() - interval '10 minutes'
GROUP BY subject
HAVING count(*) > 20;
```

Explanation: the query finds subjects with many cross-tenant denials. Purpose: flag possible enumeration.

Expected output format: rows with subject and denial count.

Common errors: alerting on single events; ignoring baseline traffic.

## Integrity and retention

Audit logs used for investigation should be:

1. Append-only from the application's perspective.
2. Forwarded to a separate system that the application cannot edit.
3. Time-synchronized with Network Time Protocol.
4. Retained according to policy and legal requirements.
5. Access-controlled, with reads recorded.

Signed or hash-chained logs provide tamper evidence. Forensics details belong in `09-Digital-Forensics/` notes.

## Testing audit logging

1. Assert that an allowed sensitive action emits one event.
2. Assert that a denied action emits an event with the correct reason.
3. Assert that no event contains a token or secret.
4. Assert that the policy version is present.
5. Assert that the subject is the verified subject, not a client value.

```python
# Synthetic audit test
def test_denial_logs_reason():
    with capture_audit() as events:
        response = client.get("/api/documents/doc-2")
    assert response.status_code == 403
    assert len(events) == 1
    assert events[0]["reason"] == "no-read-relationship"
    assert "authorization" not in events[0]
```

Explanation: the test captures events and checks the reason. It also asserts that the word authorization, which might appear in a header value, is not present. Purpose: catch accidental secret logging.

Expected output: the assertions pass.

## Summary

Authorization audit logs record subject, action, object, decision, reason, tenant, and policy version. Never log secrets or unnecessary personal data. Use structured events, centralize denial logging, and forward events to a tamper-evident store. Alert on denial spikes, cross-tenant attempts, and dependency failures. Test that events are complete and free of secrets.

## Log Pipeline Considerations

Authorization events are high volume. Use a structured format and batch delivery. Keep the application Write path fast by writing to a local buffer and forwarding asynchronously.

Preserve ordering per request with a request identifier. Alerting needs correlated events across services.

## Retention and Privacy

Retention should follow policy and legal requirements. Keep enough detail to investigate an incident without collecting unnecessary personal data. Restrict read access to the log store and record those reads.

> [!important+] Never treat an application log as immutable
>
> Forward events to a separate store that the application cannot modify. Use hash chaining or signatures for tamper evidence.

## Alert Design

Start with a small set of high-signal alerts. Cross-tenant denials, administrative actions by low-privilege subjects, and dependency failures are good candidates. Tune thresholds with baseline data to avoid noise.

## Common Mistakes and Misconceptions

Mistake one: logging only successful decisions.

Mistake two: logging tokens or cookies.

Mistake three: using unstructured messages that are hard to query.

Mistake four: omitting the policy version.

Mistake five: alerting on every single denial.

## Review Questions

1. What fields belong in a decision event?
2. What must never be logged?
3. Why forward logs to a separate store?
4. Which alerts have high signal?

## Additional Practical Example: Sanitization

```python
# Synthetic log sanitizer, no real credentials
FORBIDDEN = {"authorization", "cookie", "password", "token"}


def sanitize(fields):
    return {k: v for k, v in fields.items() if k.lower() not in FORBIDDEN}
```

Explanation: the sanitizer drops sensitive field names.

Expected output: a reduced dictionary.

Testing: assert a `token` field is removed.

## References

- [OWASP Logging Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Logging_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Audit and Accountability family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [Django logging documentation](https://docs.djangoproject.com/en/5.2/topics/logging/) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [CWE-778: Insufficient Logging](https://cwe.mitre.org/data/definitions/778.html) — MITRE. Accessed 2026-11-27.
- [OWASP Top 10: A09 Security Logging and Monitoring Failures](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/) — OWASP. Accessed 2026-11-27.
