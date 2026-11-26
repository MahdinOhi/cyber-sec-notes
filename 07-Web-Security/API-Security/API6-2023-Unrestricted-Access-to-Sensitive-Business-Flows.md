---
title: "API6:2023 Unrestricted Access to Sensitive Business Flows"
aliases:
  - Unrestricted Access to Sensitive Business Flows
  - Business Flow Abuse
tags:
  - web-security
  - api-security
  - owasp-api-top-10
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API6:2023 Unrestricted Access to Sensitive Business Flows

> [!info]+ Key idea
>
> Unrestricted Access to Sensitive Business Flows happens when an API exposes a legitimate business action without limiting how heavily it can be automated. Buying tickets, posting comments, claiming coupons, and creating accounts are normal flows that can harm the business when a script repeats them. OWASP ranks this as API6 in the 2023 API Security Top 10.

## 1. Fundamentals

### What is a business flow

A business flow is a sequence of API calls that achieves a business outcome. Examples include registering an account, reserving a seat, redeeming a voucher, posting a review, requesting a quote, transferring a balance, or submitting a support ticket. Each step is valid on its own. The flow exists to serve a customer.

A sensitive business flow is one where excessive automated use causes harm that is not a classic technical vulnerability. The API may authenticate correctly, authorise correctly, validate input correctly, and still be abused. The harm is economic or operational: tickets bought by a bot and resold, coupons drained, comment sections flooded, stock reserved and never purchased, or a competitor scraping prices at scale.

The official OWASP description says APIs vulnerable to this risk expose a business flow such as buying a ticket or posting a comment without compensating for how the functionality could harm the business if used excessively in an automated manner. It adds an important point: this does not necessarily come from implementation bugs.

### Why this category is different

The first five API categories are largely about identity and access: who is calling, which object, which property, which function. API6 is about intent and volume. A perfectly authenticated, perfectly authorised caller can still abuse a flow. That makes the category a bridge between technical security and fraud, abuse, and business risk.

It also means the fix is rarely a single code change. Defences combine rate limits, behavioural signals, device and identity checks, CAPTCHA (a test that distinguishes humans from automated programs), queues, and business rules. Some defences live in product design rather than in security code.

### Simple examples

1. A ticketing API lets a authenticated user reserve ten seats per request. A script reserves every seat for a popular event within seconds and resells them.
2. A coupon endpoint accepts a code once per account. An attacker creates thousands of accounts and redeems the code each time.
3. A review endpoint accepts one review per order. A script buys low-value items solely to post promotional reviews.
4. A price quote endpoint returns a calculated discount with no cap. A competitor calls it millions of times to build a price database.
5. A signup endpoint sends a verification email per attempt. An attacker uses it to flood a victim's inbox.

> [!warning]+ This is not the same as API4
>
> [[API4-2023-Unrestricted-Resource-Consumption]] is about exhausting capacity or paying for requests. API6 is about using a legitimate flow at a scale that harms the business, even when capacity is fine. A single flow can raise both findings; document each with its own impact.

### Terminology

| Term | Meaning |
|---|---|
| Business flow abuse | Using a legitimate function in a way that harms the business. |
| Scalping | Buying scarce goods in bulk with automation to resell them. |
| Fraud | Obtaining a benefit through deception or abuse of a process. |
| Bot | An automated program that imitates a client. |
| Device fingerprint | A set of browser or device signals used to recognise a client. |
| CAPTCHA | A challenge designed to be easy for humans and hard for automated programs. |
| Idempotency key | A client-supplied value that prevents a repeated operation from taking effect twice. |

## 2. Technical Internals

### Anatomy of an abusable flow

A flow typically has four parts: an entry endpoint, a state change, a validation step, and a fulfilment step. Abuse becomes possible when the validation step checks only correctness and not legitimacy at scale.

Consider a local mock coupon endpoint. The validation asks: does the code exist, and has this account used it? Both checks are correct. The missing questions are: is this account new, does it look like a real customer, and how many accounts created this code from the same client in the last hour?

```python
# Vulnerable local mock - DO NOT USE
@app.post("/api/coupon/redeem")
def redeem(body: RedeemBody, user=Depends(current_user)):
    coupon = database.get_coupon(body.code)
    if coupon is None or database.used(coupon.id, user.id):
        raise HTTPException(status_code=400, detail="Invalid")
    database.mark_used(coupon.id, user.id)
    database.credit(user.id, coupon.value)
    return {"credited": coupon.value}
```

This handler depends on lab objects `RedeemBody` and `database`. It validates the code and per-account reuse. It has no account-age check, no device signal, no global redemption cap, and no velocity limit. An attacker who can create accounts can repeat it indefinitely. The expected behaviour is that each new account receives the credit. That is the finding.

```python
# Corrected local mock with flow controls
@app.post("/api/coupon/redeem")
def redeem(body: RedeemBody, user=Depends(current_user),
           device=Depends(device_signal)):
    if account_age_days(user) < 1:
        raise HTTPException(status_code=403, detail="Not eligible")
    if device.risk_score > 70:
        raise HTTPException(status_code=403, detail="Not eligible")
    with transaction():
        coupon = database.get_coupon_for_update(body.code)
        if coupon is None or database.used(coupon.id, user.id):
            raise HTTPException(status_code=400, detail="Invalid")
        if database.global_redemptions(coupon.id) >= coupon.cap:
            raise HTTPException(status_code=409, detail="Exhausted")
        database.mark_used(coupon.id, user.id)
        database.credit(user.id, coupon.value)
    return {"credited": coupon.value}
```

The corrected version adds account age, a device risk signal, a global cap, and a transaction. `get_coupon_for_update` represents a row lock that prevents two concurrent requests from both spending the last coupon. The functions `account_age_days`, `device_signal`, and `transaction` are lab abstractions. Expected output for a new or high-risk account is `403`; for an eligible account it is the credit.

### Why concurrency matters

A per-account check followed by a write is a race. Ten simultaneous requests can all observe "not used" before any writes the record. A database transaction with a row lock or a unique constraint closes the race. A unique index on `(coupon_id, user_id)` makes the second insert fail even if the application check raced. This pattern belongs in every flow that grants a one-time benefit.

### Flow diagram with controls

```mermaid
flowchart TD
  C["Client requests a business action"] --> A["Authenticate and identify client"]
  A --> V["Validate business rules"]
  V --> R{"Velocity and account age acceptable?"}
  R -- "No" --> F["Return 403 and raise risk score"]
  R -- "Yes" --> T["Begin transaction and lock state"]
  T --> X{"Benefit still available?"}
  X -- "No" --> E["Return 409"]
  X -- "Yes" --> W["Apply benefit and record event"]
  W --> O["Return response"]
```

The diagram inserts two checks that a naive flow omits. `Velocity and account age acceptable?` is the abuse control. `Benefit still available?` is the concurrency control. Both happen before the state change.

### Signals used to judge legitimacy

A system can evaluate:

- Account age and verification status.
- Request velocity per account, per device, and per network.
- Number of accounts created from one device or network.
- Payment history and chargeback history.
- Consistency of client headers and timing.
- Known bot signatures and IP reputation.
- Behavioural patterns such as navigation before checkout.

Each signal is imperfect. Combining several reduces both false positives and false negatives. The trend in this area is towards risk scoring: each signal contributes to a score, and the flow applies a threshold that depends on the value of the action. A high-value redemption demands a higher score than a low-value one.

## 3. Security Analysis

### Root cause

The root cause is a missing control for excessive automated use of a legitimate function. It is not a parsing bug or a missing authentication check. The flow works as designed; the design did not account for an attacker who repeats it at machine speed or scales it across many accounts.

### Prerequisites

The attacker needs a valid client identity. Many flows allow anonymous use or cheap account creation, which lowers the barrier. The attacker also needs automation, which is inexpensive. For scalping, the attacker needs the ability to hold many sessions. For scraping, the attacker needs to read responses at scale.

### Exploitation mechanism

The attack has three phases. First, the attacker maps the flow by observing a legitimate client. Second, the attacker builds a script that reproduces the requests, often with many accounts or identities. Third, the attacker runs the script at a rate chosen to stay below crude detection thresholds. If the API has no behavioural signal, any rate below the availability limit works.

Scalpers often add jitter to request timing to look human. Coupon abusers distribute attempts across accounts. Comment spinners rotate user agents and network addresses. This is why a simple requests-per-second cap is rarely sufficient.

### Impact

Impact is business specific. OWASP deliberately avoids a single technical impact rating. Outcomes include lost revenue, inflated costs, distorted inventory, destroyed trust in a platform, legal exposure from promotional fraud, and competitive leakage of pricing data. A scalping incident can also create safety concerns when scarce goods are essential products.

### Detection

Detection combines application logs with business metrics. Useful signals include a sudden rise in a flow's completion rate, a high ratio of new accounts to completed actions, many actions from one device fingerprint, and a concentration of redemptions of one coupon. Fraud dashboards are often more effective than security dashboards here because they already track business anomalies.

Logs should capture the principal, device fingerprint, flow name, decision, and risk score. They must not store raw personal data beyond what the privacy policy allows. See [[API-Logging]] and [[Distributed-Tracing]].

### Prevention and mitigation

1. Apply velocity limits to the flow itself, not only to the API key.
2. Require account age, verification, or payment history for high-value actions.
3. Use device and behavioural signals with a risk score and a threshold that scales with value.
4. Add CAPTCHA or a similar challenge at suspicious points, while remembering accessibility obligations.
5. Enforce the business rule in a transaction with a unique constraint so concurrency cannot bypass it.
6. Cap the total benefit per coupon, per user, and per time window.
7. Design flows to be idempotent, so retries do not multiply effects.
8. Monitor business metrics and alert on anomalies.
9. Consider product changes such as waiting rooms, verified accounts, or purchase limits.

> [!important]+ Product design is part of the control
>
> If a scarce item can be bought instantly by any new account, no amount of request filtering fully removes the abuse. Limits on quantity, verified identity, and time-based release address the business rule directly.

### Common mistakes

- Treating a flow abuse incident as a denial-of-service problem and solving it with a higher rate limit.
- Checking per-account limits only, when account creation is cheap.
- Applying a challenge to every user, which damages legitimate experience.
- Recording risk decisions but not the inputs, which prevents investigation.
- Ignoring concurrency and relying on a read-then-write check.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts the loopback mock with the coupon flow. The database contains dummy coupons and dummy accounts only. Expected output is a local startup line, which is illustrative.

### Reproducing the abuse safely

```bash
curl -s -i -X POST "http://127.0.0.1:8000/api/coupon/redeem" \
  -H "Authorization: Bearer $NEW_ACCOUNT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code":"WELCOME10"}'
```

The request redeems a coupon with a newly created account. Against the vulnerable handler it returns `200` and credits the account. Against the corrected handler it returns `403` because the account is younger than one day. These are illustrative lab outcomes, not captured output. Use only dummy coupons in the lab.

### A scripted velocity probe

```python
import requests

BASE = "http://127.0.0.1:8000/api/coupon/redeem"

for i in range(5):
    r = requests.post(
        BASE,
        json={"code": f"LAB{i}"},
        headers={"Authorization": "Bearer <lab-token>"},
        timeout=5,
    )
    print(i, r.status_code)
```

This script sends five redemptions to the local mock and prints each status. Install `requests` first. A corrected API returns an error once the per-account or global cap is reached. The printed lines are expected classes, not captured output. Keep all codes local and dummy.

### Idempotency example

```python
# Local illustration of an idempotent action
@app.post("/api/orders")
def create_order(body: OrderBody, user=Depends(current_user)):
    key = body.idempotency_key
    existing = database.find_idempotency_key(key, user.id)
    if existing:
        return existing
    order = database.create_order(body, user.id)
    database.save_idempotency_key(key, user.id, order.id)
    return order
```

The `idempotency_key` lets a client retry safely after a timeout. A repeated key returns the original order instead of creating a second one. The lab `database` methods are illustrative. A production implementation needs a unique constraint on the key and a transaction, otherwise two concurrent requests can both create an order.

### Framework and service support

Gateway rate limits help with raw volume but not with account age or risk scoring. A dedicated fraud service or a rule engine usually evaluates the flow. Burp Suite and OWASP ZAP can capture the flow for manual replay; Postman collections can encode the steps. See [[API-Fuzzing]] for automated parameter abuse and [[API-Security-Automation]] for pipeline checks.

## 5. Advanced Topics

### Risk scoring design

A risk score combines weighted signals. Each signal produces a number, and a policy maps the sum to allow, challenge, or deny. Weights should be derived from observed fraud data rather than intuition. A model that is too aggressive blocks customers; one that is too loose loses money. A/B testing and careful monitoring are normal practice. The score and its inputs must be logged so a denial can be explained, which matters both for support and for fairness.

### Distributed abuse and sybil accounts

Attackers create many identities, called sybils, to dilute per-account limits. Defences include verified phone numbers, payment instruments, proof of human interaction, device attestation, and graph analysis that links accounts through shared devices or addresses. Each defence raises the attacker's cost. No single defence is perfect, so the goal is to make abuse more expensive than the benefit.

### Machine learning and its limits

Behavioural models can detect patterns that fixed rules miss, such as subtle timing regularity. They also introduce false positives and require ongoing retraining as attacker behaviour changes. A robust design keeps a deterministic rule layer for hard limits and uses the model to decide when to challenge. Explainability matters: a decision that cannot be explained is hard to contest and hard to debug.

### Connection to other categories

API6 overlaps with [[API4-2023-Unrestricted-Resource-Consumption]] when a flow triggers paid calls, and with [[API2-2023-Broken-Authentication]] when weak registration enables mass account creation. [[API1-2023-Broken-Object-Level-Authorization]] is different: it concerns another user's object, not repeated use of one's own flow. Clear categorisation helps a report give the right remedy.

### Trade-offs

Strong checks add friction to legitimate flows. A waiting room protects a ticket sale but annoys customers. CAPTCHA helps but creates accessibility problems. The best approach scales friction to risk: low-risk users pass quickly, high-risk users face more checks. Document the trade-off and measure it with real metrics.

> [!note]+ What was not tested
>
> All code and commands are lab illustrations written for this note. They were not executed. Account ages, device scores, and status codes are illustrative. Do not deploy a risk model without measured data.

### Mapping a flow before testing it

Testers should draw the flow as a sequence before sending requests. A ticket purchase might be: search event, hold a seat, enter details, pay, receive confirmation. Each step has its own endpoint and its own state. Abuse may occur at any step. A scalper may hold seats without paying. A scraper may call only the search step. A fraudster may call the confirmation step repeatedly to harvest data. The test plan follows one path through every step and records which controls apply at each point.

The map also reveals where state is stored. If the hold is stored in a client cookie, the attacker can discard it and start again with a clean slate. If it is stored server-side against an identity, account age and velocity controls can see it. Server-side state is a prerequisite for most flow defences. This is one reason stateless designs, otherwise excellent for scaling, need an external abuse store.

### Recording decisions for later analysis

A useful abuse log records the flow name, step, principal, device identifier, risk score, rule that fired, and outcome. It does not record a password, a full card number, or other secrets. With those fields, an investigator can answer why a legitimate customer was blocked and which rule caused a false positive. Without them, the only option is to loosen the control for everyone. Logging the rule identifier also makes it possible to measure each rule's contribution to false positives and to tune weights with evidence.

A privacy review is part of the design. Device identifiers and behavioural signals can be personal data under some laws. Keep retention short, restrict access, and document the purpose. Security controls that violate privacy expectations create a different kind of harm.

### Measuring the effectiveness of controls

Track two numbers for each protected flow: the abuse rate and the false positive rate. The abuse rate measures how many completed actions were later reversed, refunded, or flagged. The false positive rate measures how many legitimate customers were challenged or blocked. A control that removes abuse but blocks real customers has simply moved the loss. A control with no measurable effect should be removed rather than kept as reassurance.

Set the thresholds from a baseline period before enabling enforcement. Run the new rule in log-only mode first, count how often it would fire, and inspect a sample of those events. This practice prevents a rule based on assumptions from blocking a large group of legitimate users on day one. It also produces evidence for the design review.

## References

- [OWASP API Security Top 10 2023 — API6:2023 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Business Logic Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Rate Limiting Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Rate_Limiting_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-799: Improper Control of Interaction Frequency](https://cwe.mitre.org/data/definitions/799.html) — MITRE. Accessed 2026-11-26.
- [W3C Web Accessibility Initiative — CAPTCHA accessibility](https://www.w3.org/WAI/GL/wiki/CAPTCHA) — W3C. Accessed 2026-11-26.
- [Stripe documentation — Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — Stripe. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Testing for Business Logic](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/10-Business_Logic_Testing/) — OWASP. Accessed 2026-11-26.
