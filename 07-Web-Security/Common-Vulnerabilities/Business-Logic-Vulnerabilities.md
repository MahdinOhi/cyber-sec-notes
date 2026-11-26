---
title: Business Logic Vulnerabilities
aliases:
  - Logic Flaws
  - Application Logic Vulnerabilities
tags:
  - web-security
  - insecure-design
  - business-logic
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Business Logic Vulnerabilities

> [!info]+ Key idea
>
> A business logic vulnerability lets an attacker misuse a correct feature to achieve an unintended result. The code works as written, but the rules it enforces are incomplete. Detect these flaws by thinking like a user who breaks assumptions, and fix them by defining invariants and enforcing them on the server.

## 1. Definition and purpose

Business logic is the set of rules that make an application useful: prices, discounts, approvals, ordering, limits, and workflows. A logic vulnerability exists when those rules can be bypassed or misused without breaking any technical control.

Unlike injection or cross-site scripting, there is no malformed input. The requests look normal. The attacker simply performs actions in an order or combination the designer did not expect.

> [!note+] OWASP category
>
>Business logic flaws are usually mapped to OWASP Top 10 2025 A06 Insecure Design. In the API Security Top 10 2023, the related category is API6 Unrestricted Access to Sensitive Business Flows. [[Race-Conditions-Web]] covers the concurrency variant.

### Why scanners miss them

Automated tools look for known malformed patterns. A logic flaw uses valid requests. Only a human who understands the workflow, or a test that models abuse cases, can find it.

## 2. Fundamentals: assumptions that fail

Logic flaws come from hidden assumptions.

- "Users will follow the steps in order."
- "A negative value will never be submitted."
- "The client will only send fields from the form."
- "A discount code applies once."
- "The first request always finishes before the second."
- "Only administrators know this parameter."

An attacker violates each assumption. The application has no rule to stop them.

```mermaid
flowchart TD
  A["Rapid or out-of-order requests"] --> B["Server applies rules locally"]
  B --> C{"Global invariant still holds?"}
  C -->|No| D["Unintended result"]
  C -->|Yes| E["Expected result"]
```

The diagram shows the idea of an invariant: a condition that must always hold, such as "total price equals the sum of items minus approved discounts".

## 3. Technical internals: common patterns

### Price and quantity manipulation

An attacker changes a price, quantity, or discount in a request. If the server trusts the client value, the order total is wrong. See [[Mass-Assignment]] for the binding flaw that often enables this.

### Workflow skipping

A multi-step process assumes the user completes step one before step two. The attacker calls step two directly. See [[Forced-Browsing]].

### Negative and boundary values

A quantity of `-1` may reduce the total. A large value may overflow an integer. Validate ranges, not just types.

### Replay and reuse

A valid request is replayed to gain a benefit twice. A one-time code, a referral credit, or a free trial may be repeatable. See [[Race-Conditions-Web]].

### Inconsistent validation

A rule is checked in the browser but not the server, or checked in one endpoint but not another. A mobile client may skip the check.

### Trusting client-computed totals

If the client sends the final price, the attacker can set it. The server must recompute prices from trusted catalog data.

### Abuse of legitimate features

Password reset, referral, and review features can be used for spam or fraud even when they work as designed. Rate limits and abuse detection are part of the design.

## 4. Root cause and affected components

The root cause is an incomplete model of how the application can be used. Developers model the happy path. Attackers model every path.

Affected components:

- Checkout, pricing, and discount logic.
- Multi-step workflows and state machines.
- Referral, loyalty, and reward systems.
- Limit and quota enforcement.
- Administrative approval flows.
- Any feature that grants a benefit.

## 5. Prerequisites and impact

The attacker needs an account and an understanding of the workflow. No malformed input is needed. They may need to inspect requests with browser developer tools.

Impact is financial loss, fraud, spam, and reputational damage. A logic flaw in a checkout flow can be drained at scale. A flaw in an approval workflow can bypass controls that protect high-value actions.

## 6. Request and response flow

Illustrative vulnerable order request:

```http
POST /checkout HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json

{"itemId": 7, "quantity": 1, "unitPrice": 1.00, "discount": 500}
```

If the server uses `unitPrice` and `discount` from the body, the attacker controls the total. Illustrative corrected behaviour reads price and discount rules from the server catalog and ignores client values. These examples are illustrative lab data.

## 7. Detection

Testing in an authorized lab:

1. Map the workflow, including every step and state change.
2. List assumptions the design makes about order and values.
3. Violate each assumption with a valid request.
4. Change numeric fields to negative, zero, and very large values.
5. Skip steps and call later steps directly.
6. Repeat beneficial actions and observe whether limits hold.
7. Send parallel requests to test races.
8. Confirm the server recomputes trusted values such as prices.

Illustrative numeric test:

```python
# Illustrative only. Local lab checkout.
import requests
s = requests.Session()
s.post("http://127.0.0.1:3000/login", data={"u": "labuser", "p": "labpass"})
body = {"itemId": 7, "quantity": -1, "unitPrice": 0.01}
r = s.post("http://127.0.0.1:3000/checkout", json=body)
print(r.status_code, r.text[:120])
```

A secure application rejects the negative quantity and ignores the client price.

## 8. Prevention and mitigation

### Prevention

- Define explicit invariants for every workflow and enforce them on the server.
- Recompute prices, totals, and discounts from trusted server data.
- Validate ranges and types for all numeric input.
- Model workflows as state machines and reject out-of-order transitions.
- Make beneficial actions single-use with atomic operations.
- Apply rate limits to features that can be abused.
- Treat client input as a request, not as a decision.
- Add abuse-case tests alongside normal tests.
- Log and alert on unusual patterns, such as repeated discounts.

### Mitigation

If a logic flaw is exploited, disable the affected feature, reverse fraudulent changes from a trusted ledger, patch the rule, and notify affected users or finance teams.

## 9. Practical implementation

### Vulnerable Express.js checkout

```javascript
// VULNERABLE - lab demonstration only.
app.post("/checkout", async (req, res) => {
  const { itemId, quantity, unitPrice, discount } = req.body;
  const total = quantity * unitPrice - discount;
  await db.orders.create({ userId: req.session.userId, itemId, quantity, total });
  res.json({ total });
});
```

The server trusts client price and discount and does not validate quantity.

### Corrected Express.js checkout

```javascript
// CORRECTED - server-owned pricing and validation.
app.post("/checkout", async (req, res) => {
  const { itemId, quantity } = req.body;
  if (!Number.isInteger(quantity) || quantity < 1 || quantity > 100) {
    return res.status(400).send("Invalid quantity");
  }
  const item = await db.items.findByPk(itemId);
  if (!item || !item.active) return res.status(404).send("Unavailable");
  const discount = await db.discounts.forUser(req.session.userId, itemId);
  const total = item.priceCents * quantity - discount.cents;
  const order = await db.orders.create({
    userId: req.session.userId, itemId, quantity, totalCents: total
  });
  res.json({ totalCents: order.totalCents });
});
```

The price and discount come from server records. Quantity is validated as an integer in range. Client values for price and discount are ignored.

### Vulnerable Django workflow

```python
# VULNERABLE - lab demonstration only.
from django.http import HttpResponse

def approve(request, request_id):
    obj = Approval.objects.get(pk=request_id)
    obj.approved = True
    obj.save()
    return HttpResponse("Approved")
```

Any user can approve any request, and there is no check that the request was submitted.

### Corrected Django workflow

```python
# CORRECTED - state machine and role gate.
from django.db import transaction
from django.http import HttpResponse, HttpResponseForbidden

@transaction.atomic
def approve(request, request_id):
    if not request.user.has_perm("approvals.can_approve"):
        return HttpResponseForbidden("Forbidden")
    updated = Approval.objects.filter(
        pk=request_id, state="submitted"
    ).update(state="approved", approved_by=request.user)
    if updated != 1:
        return HttpResponse("Invalid state", status=409)
    return HttpResponse("Approved")
```

The role gate stops vertical abuse. The conditional update enforces the state transition atomically. A second approval returns a conflict.

## 10. Testing method

1. Run the local app with dummy items and accounts.
2. Submit negative and large quantities and confirm rejection.
3. Send client price and discount fields and confirm they are ignored.
4. Call later workflow steps before earlier ones and confirm rejection.
5. Replay a beneficial action and confirm limits hold.
6. Run a parallel test for atomic-state checks.
7. Review logs for the test events and confirm anomalies are visible.

Illustrative command:

```bash
curl -s -X POST http://127.0.0.1:3000/checkout \
  -b lab-cookies.txt -H "Content-Type: application/json" \
  -d '{"itemId":7,"quantity":-5,"unitPrice":0.01,"discount":999999}'
```

The response must be an error. This targets only the lab host.

## 11. Advanced considerations

Abuse cases belong in the design phase. A method such as abuse case modelling asks how each feature could be misused for gain. It complements threat modelling, which asks how an attacker breaks confidentiality, integrity, and availability.

Business rules drift as products change. A discount added for a promotion may interact with an older loyalty rule. Keep rules in a central service where possible, and add tests that combine features.

Monitoring catches what tests miss. Track metrics such as average discount per order, refunds per user, and approvals per day. Sudden changes often reveal logic abuse before a customer complains.

> [!important]+ Key takeaway
>
>Logic flaws use valid requests to produce invalid outcomes. Define invariants, make the server own all decisions, model workflows as state machines, and test abuse cases. Add monitoring for unusual business patterns.

## 12. Summary

Business logic vulnerabilities misuse correct features through broken assumptions. They include price manipulation, workflow skipping, negative values, replay, and abuse of legitimate features. Detect by violating assumptions in a lab. Prevent with server-owned values, invariants, state machines, validation, and monitoring. Patch rules and reverse fraudulent changes if exploited.

## Background and abuse-case thinking

Business logic flaws are as old as automated transactions. They became prominent when online commerce began letting users control prices, quantities, and workflow steps. The code worked as written; the rules were incomplete. Attackers did not need malformed input. They needed only to use the system in an unintended order or combination.

Threat modelling asks how an attacker breaks confidentiality, integrity, and availability. Abuse case modelling adds a different question: how can a legitimate feature be used for gain? This question finds logic flaws that technical scanning misses.

OWASP maps these issues to A06 Insecure Design in the 2025 Top 10. The API Security Top 10 2023 describes API6 Unrestricted Access to Sensitive Business Flows. [[Race-Conditions-Web]] covers the concurrency variant of the same design weakness.

## Worked example in a local lab

A lab checkout accepts `unitPrice` and `discount` from the request body. A student sets a tiny price and a large discount. The vulnerable server computes the total from those values. After the fix, the server reads the price from a catalog and the discount from a rules table, and ignores client values. Quantity is validated as an integer in range.

The student then skips the cart step and calls checkout directly. The corrected handler requires a cart in the correct state and rejects the request.

Illustrative server-side total:

```python
# CORRECTED - price from catalog.
item = catalog.get(item_id)
if not item.active:
    raise NotAvailable()
discount = rules.discount_for(user.id, item_id)
total = item.price_cents * quantity - discount
```

The client cannot influence the numbers.

## Invariants and state machines

An invariant is a condition that must always hold. Examples include "a total never goes negative" and "an order cannot ship before payment". Write invariants down and enforce them in code close to the data. A single check in the interface is not enough.

Model workflows as state machines. Each state allows a defined set of transitions. A request that attempts an illegal transition is rejected with a conflict. This prevents step skipping and out-of-order approvals.

Business rules drift as products change. A new promotion may interact with an old loyalty rule. Keep rules in a central service where possible and add tests that combine features.

## Detection and monitoring

Manual testing is essential. Map the workflow, list the assumptions, then violate each one with a valid request. Include boundary values, negative numbers, repeated actions, and parallel requests.

Monitoring catches what tests miss. Track metrics such as average discount per order, refunds per user, and approvals per day. A sudden change often reveals abuse before a complaint arrives.

## Comparison with input validation flaws

| Property | Logic flaw | Injection flaw |
|---|---|---|
| Input | Valid | Malformed |
| Rule | Incomplete | Missing validation |
| Detection | Human reasoning | Scanners and fuzzing |
| Fix | Invariants and state machines | Parameterised queries and encoding |

The two classes need different testing approaches. A scanner will not find a negative quantity that the server accepts, but it may find SQL injection in the same form.

## Common mistakes and misconceptions

- Trusting a client-computed total.
- Validating only types, not ranges.
- Letting users skip workflow steps.
- Assuming a rule checked once remains true later.
- Ignoring repeated beneficial actions.
- Relying only on frontend validation.

## Defence in depth checklist

1. Define invariants for every workflow.
2. Recompute prices and benefits on the server.
3. Validate ranges and types.
4. Model workflows as state machines.
5. Make beneficial actions single use.
6. Apply rate limits to abuse-prone features.
7. Test abuse cases alongside normal cases.
8. Monitor business metrics for anomalies.

## Deployment and operational notes

Logic flaws are discovered by people who understand the workflow. Pair a developer with a tester and ask them to list every assumption the design makes. Then violate each assumption with a valid request. This exercise finds issues that scanners cannot.

Business rules change often. A promotion, a refund policy, or a new approval step can interact with older rules. Add integration tests that combine features rather than testing each in isolation.

Monitoring should watch business outcomes. A sudden change in average discount, refund rate, or approval volume is a signal. Alert on the metric rather than on a request pattern.

## Trade-offs and residual risk

Strict invariants can block unusual but legitimate cases. Provide a documented override path with approval and logging rather than weakening the rule for everyone.

Rate limits prevent bulk abuse but not a single clever request. Keep them as one layer among several.

## Worked observation

In the lab, send a negative quantity, a client-supplied price, and a large discount to checkout. Then skip the cart step and call checkout directly. Record which values the server accepts. After the fix, all attempts should fail or be ignored, with prices read from the catalog.

## Review checklist

1. Define invariants for every workflow.
2. Recompute prices and benefits on the server.
3. Validate ranges and types.
4. Model workflows as state machines.
5. Make beneficial actions single use.
6. Apply rate limits to abuse-prone features.
7. Test abuse cases alongside normal cases.
8. Monitor business metrics.

## Detailed review notes

A logic flaw is different from a technical bug because the application does exactly what the code says. The mistake is in the rule. This makes the flaw hard to find with scanners and easy to miss in review, because a reader who shares the designer's assumptions sees nothing wrong. The only reliable way to surface these issues is to question every assumption about how users will behave.

Start each review by describing the workflow in plain language. Write down what is supposed to happen, in order, and who is allowed to do each step. Then look for places where the implementation permits a different order. A checkout that can be called before a cart exists, an approval that can be granted before a request is submitted, and a discount that can be applied after an order is complete are all examples of the same pattern.

Next examine every number that comes from a client. Price, quantity, discount, balance, and limit are typical. Each one should be recomputed or validated against server data. A client may send a value for display purposes, but the server must not use it as a decision input. This rule is simple to state and surprisingly often violated in handlers that were written quickly.

Repeat operations are another rich source of flaws. A benefit that is meant to be used once must be claimed with an atomic operation. A limit that is meant to apply per day needs a clear definition of the day and a reliable counter. A workflow that can be repeated may grant rewards many times. Test these with both sequential and parallel requests, because the two expose different weaknesses.

Business rules change over time, and changes interact. A promotion added this month may combine badly with a loyalty rule added last year. Integration tests that combine features catch these interactions. Tests that exercise each feature alone will not. Keep a small set of composite scenarios in the suite and run them on every release.

Monitoring is the final layer. Track outcomes rather than requests. A sudden change in the average discount per order or the number of approvals per day is a signal that someone found a way to misuse the workflow. Alert on the metric and investigate before customers complain. Preserve logs because they show the sequence of actions that led to the result.

When a flaw is found, fix the rule rather than blocking the specific request. Blocking one payload leaves other ways to reach the same outcome. Write the invariant in code close to the data, add a test that expresses it, and review related workflows for the same pattern.

## Final note

Keep a short written description of each invariant beside the code that enforces it. When a rule changes, the description makes the intent reviewable and helps a tester design the next abuse case.

## References

- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API6 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/) — OWASP. 2023. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws) — PortSwigger. Accessed 2026-11-26.
- [Django transactions documentation](https://docs.djangoproject.com/en/5.2/topics/db/transactions/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html) — Express.js project. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
