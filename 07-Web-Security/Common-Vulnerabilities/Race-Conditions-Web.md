---
title: Race Conditions in Web Applications
aliases:
  - TOCTOU Web
  - Web Race Condition
tags:
  - web-security
  - business-logic
  - concurrency
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Race Conditions in Web Applications

> [!info]+ Key idea
>
> A race condition occurs when two requests act on the same data at the same time and the application assumes they are ordered. An attacker can send parallel requests to spend a balance twice or redeem a coupon many times. The fix is atomic operations and database constraints, not application-level hopes about timing.

## 1. Definition and purpose

A race condition is a timing flaw. The application reads a value, makes a decision, and writes a new value. If two requests interleave between the read and the write, both may decide they are allowed. This is a time-of-check to time-of-use (TOCTOU) problem: the state checked is not the state used.

On the web, attackers create races by sending many requests in parallel. A single request looks legitimate. Several at once break an assumption the developer did not protect.

> [!note+] Contrast with business logic
>
>[[Business-Logic-Vulnerabilities]] covers flawed rules that are wrong even when requests are sequential. A race condition uses a correct rule but exploits concurrency. Both are in OWASP Top 10 2025 A06 Insecure Design.

### A concrete example

An account has a balance of one unit. A purchase handler reads the balance, sees enough funds, and writes a new balance of zero. If two purchases run at the same time, both read one unit, both pass the check, and both complete. The user gets two items for the price of one.

## 2. Fundamentals: the check-then-act gap

The vulnerable pattern has three steps.

1. Read state: `balance = SELECT balance FROM accounts WHERE id = 1`.
2. Decide: `if balance >= price: proceed`.
3. Write state: `UPDATE accounts SET balance = balance - price`.

Between steps one and three, another request can change the balance. The decision in step two is then stale.

```mermaid
flowchart TD
  A["Request A reads balance"] --> B["Request B reads same balance"]
  B --> C["Request A decides and writes"]
  C --> D["Request B decides using stale value"]
  D --> E["Both actions succeed"]
```

The diagram shows the interleaving. The fix is to make the read, decision, and write a single atomic operation.

## 3. Technical internals: where races occur

### Financial operations

Transfers, withdrawals, purchases, and coupon redemption are classic targets. A limit that is checked then updated is vulnerable.

### One-time actions

A single-use token, an invite code, or a referral bonus may be redeemable several times if two requests pass the unused check together. See [[Insecure-Password-Reset]] for token single-use.

### Quotas and limits

A "one review per user" rule that checks then inserts can be bypassed with parallel inserts. A rate limit that increments a counter after checking can be overrun.

### File and resource creation

Two requests may create the same file or record. A unique constraint prevents duplicates; application checks alone do not.

### Session and privilege changes

A role change and a request may race, letting a user act briefly with elevated rights. See [[Privilege-Escalation-Web]].

### Distributed systems

Races are worse with several application instances. An in-memory lock in one process does not protect another process. Shared storage or database-level locking is required.

## 4. Root cause and affected components

The root cause is assuming sequential execution in a concurrent system. Web servers handle many requests in parallel by design. Developers often reason as if requests arrive one at a time.

Affected components:

- Handlers that read then write shared state.
- Database operations without transactions or constraints.
- Caches used as counters without atomic operations.
- File creation and upload paths.
- Any business rule enforced only in application code.

## 5. Prerequisites and impact

The attacker needs to send multiple requests at nearly the same time. A simple script or a proxy feature can do this. They need an endpoint with a check-then-act pattern.

Impact includes financial loss, duplication of one-time benefits, bypass of quotas, and data corruption. In severe cases, an attacker can drive a balance negative or gain repeated rewards.

## 6. Request and response flow

Illustrative vulnerable sequence with two parallel requests:

```http
POST /redeem HTTP/1.1
Host: 127.0.0.1:3000
Cookie: sid=lab-session

{"coupon": "SINGLE-USE"}
```

Both requests read `used = false`, both pass, and both write `used = true`. Illustrative corrected behaviour uses a single conditional update:

```sql
UPDATE coupons SET used = true WHERE code = %s AND used = false;
```

The number of affected rows tells the application whether the redemption succeeded. Only one request changes a row. These examples are illustrative.

## 7. Detection

Testing in an authorized lab:

1. Identify endpoints with a check-then-act pattern.
2. Use two accounts or a prepared resource in the lab.
3. Send ten requests in parallel with a local script.
4. Count successes. More than the allowed number confirms a race.
5. Repeat after the fix and expect exactly the allowed number.
6. Test with multiple application instances if the lab supports it.
7. Check database constraints as a last line of defence.

Illustrative parallel test:

```python
# Illustrative only. Local lab with a single-use coupon.
import concurrent.futures, requests

URL = "http://127.0.0.1:3000/redeem"
COOKIE = {"sid": "lab-session"}
BODY = {"coupon": "SINGLE-USE"}

def attempt(_):
    return requests.post(URL, cookies=COOKIE, json=BODY).status_code

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as pool:
    results = list(pool.map(attempt, range(10)))
print(results.count(200))
```

A secure application returns `200` exactly once. Values are illustrative lab data.

## 8. Prevention and mitigation

### Prevention

- Use atomic database operations such as conditional `UPDATE` statements.
- Wrap multi-step operations in transactions with appropriate isolation levels.
- Add unique constraints for resources that must be unique.
- Use database locks or optimistic versioning when a read is unavoidable.
- Make counters atomic with `INCREMENT` operations rather than read-modify-write.
- Move checks into the database where possible.
- Keep distributed locks in a shared store, not in process memory.
- Enforce business limits at several layers: database, service, and gateway.
- Add concurrency tests for critical flows.

### Mitigation

If a race is exploited, reverse the extra changes from a trusted ledger, disable the affected endpoint, patch the operation, and audit logs for parallel requests from the same account.

## 9. Practical implementation

### Vulnerable Express.js redemption

```javascript
// VULNERABLE - lab demonstration only.
app.post("/redeem", async (req, res) => {
  const coupon = await db.coupons.findOne({ where: { code: req.body.code } });
  if (!coupon || coupon.used) return res.status(400).send("Unavailable");
  coupon.used = true;
  await coupon.save();
  await creditAccount(req.session.userId, coupon.value);
  res.send("Redeemed");
});
```

Two requests can both read `used = false` before either saves.

### Corrected Express.js redemption

```javascript
// CORRECTED - atomic conditional update in a transaction.
app.post("/redeem", async (req, res) => {
  await db.transaction(async (tx) => {
    const [count] = await db.coupons.update(
      { used: true },
      { where: { code: req.body.code, used: false }, transaction: tx }
    );
    if (count !== 1) {
      await tx.rollback();
      return res.status(400).send("Unavailable");
    }
    const coupon = await db.coupons.findOne({
      where: { code: req.body.code }, transaction: tx
    });
    await creditAccount(req.session.userId, coupon.value, tx);
  });
  res.send("Redeemed");
});
```

The conditional update claims the coupon atomically. Only one request can change the row. The account credit happens in the same transaction.

### Vulnerable Django view

```python
# VULNERABLE - lab demonstration only.
from django.http import HttpResponse

def redeem(request, code):
    coupon = Coupon.objects.get(code=code)
    if coupon.used:
        return HttpResponse("Unavailable", status=400)
    coupon.used = True
    coupon.save()
    credit(request.user, coupon.value)
    return HttpResponse("Redeemed")
```

### Corrected Django view

```python
# CORRECTED - conditional update plus transaction.
from django.db import transaction
from django.http import HttpResponse

@transaction.atomic
def redeem(request, code):
    updated = Coupon.objects.filter(code=code, used=False).update(used=True)
    if updated != 1:
        return HttpResponse("Unavailable", status=400)
    coupon = Coupon.objects.get(code=code)
    credit(request.user, coupon.value)
    return HttpResponse("Redeemed")
```

`filter(...).update(...)` performs one atomic statement. Django's `transaction.atomic` groups the work. Add a unique constraint on any field that must be unique.

### Database constraint

```sql
-- CORRECTED - prevents duplicate redemption records.
ALTER TABLE redemptions ADD CONSTRAINT uq_coupon_user UNIQUE (coupon_id, user_id);
```

Even if application logic fails, the database rejects the second row.

## 10. Testing method

1. Deploy the local app with a single-use coupon and a dummy account.
2. Run the parallel script above.
3. Confirm exactly one success.
4. Confirm the database shows one redemption record.
5. Repeat with two application instances if possible.
6. Confirm a unique constraint exists.
7. Add the concurrency test to continuous integration.

Illustrative verification:

```bash
curl -s http://127.0.0.1:3000/redemptions | grep -c '"coupon"'
```

This counts redemption records in a lab endpoint. Expect one.

## 11. Advanced considerations

Isolation levels matter. A transaction at a low isolation level may still allow phantom reads. Understand the database default and set the level needed for critical operations. Higher isolation reduces races but can lower throughput.

Optimistic locking uses a version column. Each update includes the version read earlier. If another request changed the row, the update affects zero rows and the application retries. This works well when conflicts are rare.

Distributed locks with Redis or similar stores can coordinate across instances, but they add failure modes. A lock that expires too early permits a race. Database constraints are usually simpler and more reliable.

> [!important]+ Key takeaway
>
>Web servers are concurrent. A check followed by a write is a race waiting to happen. Move the check into an atomic database operation, add constraints, and test with parallel requests in the lab.

## 12. Summary

Race conditions exploit the gap between checking state and using it. They enable double spending, repeated redemption, and quota bypass. Detect by sending parallel requests in a lab and counting successes. Prevent with atomic updates, transactions, unique constraints, and shared locks. Reverse changes and audit logs if a race was exploited.

## Background and concurrency model

Web servers handle many requests in parallel by design. Developers often reason as if requests arrive one at a time. A check-then-act pattern looks correct in that mental model and fails in reality. The attack is a time-of-check to time-of-use problem: the state that was checked is not the state that is used.

Race conditions were studied long before the web, but web applications made them easy to trigger. An attacker can send many requests in parallel with a script. No special privileges are needed. The rise of multi-instance deployments made in-process locks unreliable, so database-level controls became essential.

OWASP places race conditions under A06 Insecure Design in the 2025 Top 10. The API Security Top 10 2023 covers resource limits under API4. [[Business-Logic-Vulnerabilities]] in this section covers the sequential misuse of correct rules.

## Worked example in a local lab

A lab endpoint redeems a single-use coupon. The handler reads the used flag, checks it, then writes true. A student sends ten requests in parallel. Several succeed. After the fix, a conditional update claims the coupon atomically and only one request succeeds.

The student repeats the test with two application instances to confirm that a process-local lock would not be enough. A unique constraint on the redemption table provides a second layer.

Illustrative conditional update:

```sql
UPDATE coupons SET used = true WHERE code = %s AND used = false;
```

The affected row count tells the application whether it won the race. One request changes the row; the rest see zero.

## Database techniques

Atomic statements are the simplest defence. A conditional update performs the check and the write in one operation. Database transactions group several operations, but the isolation level matters. A low isolation level may still allow stale reads.

Optimistic locking uses a version column. Each update includes the version that was read. If another request changed the row, the update affects zero rows and the application retries. This works well when conflicts are rare.

Unique constraints prevent duplicate records even if application logic fails. Add them for any resource that must be unique, such as one review per user or one redemption per coupon.

## Testing and detection

Use a parallel script with ten or more workers on a local endpoint. Count successes and compare with the allowed number. Repeat after the fix. Run the test with multiple application instances if the lab supports it.

Detection in production relies on anomalies. More redemptions than coupons issued, a negative balance, or duplicate records are strong signals. Alert on these invariants rather than on request shapes.

## Comparison with sequential logic flaws

| Property | Race condition | Sequential logic flaw |
|---|---|---|
| Timing | Parallel requests | Ordered requests |
| Rule | Usually correct | Incomplete |
| Fix | Atomic operation | Better rule |
| Example | Double redemption | Negative quantity |

Both are design issues, but the controls differ. A better rule does not fix a race, and atomicity does not fix a wrong rule.

## Common mistakes and misconceptions

- Using a process-local lock in a distributed deployment.
- Assuming a transaction alone guarantees serial behaviour.
- Checking in application code and writing separately.
- Forgetting unique constraints.
- Testing with one request at a time.
- Ignoring expiry races in token single-use logic.

## Defence in depth checklist

1. Replace check-then-act with conditional updates.
2. Use transactions with suitable isolation.
3. Add unique constraints.
4. Consider optimistic versioning.
5. Carry checks into background jobs.
6. Test with parallel requests in continuous integration.
7. Monitor business invariants for violations.
8. Reverse unauthorised changes from a trusted ledger after an incident.

## Deployment and operational notes

Move checks into atomic database statements. A conditional update performs the check and the write in one operation. This works across application instances without a shared process lock.

Add unique constraints for resources that must be unique. Even if application logic fails, the database rejects the duplicate. Treat the constraint as a last line of defence.

Test with parallel requests in continuous integration. A single request will never reveal the flaw. Ten concurrent workers against a lab endpoint usually will.

## Trade-offs and residual risk

Higher transaction isolation reduces races but can lower throughput. Choose the level needed for the critical operation and keep other operations lighter.

Distributed locks add failure modes. A lock that expires early permits a race. Prefer database constraints where possible.

## Worked observation

Send ten parallel redemption requests in the lab and count successes. The vulnerable version succeeds more than once. After a conditional update and a unique constraint, exactly one succeeds. Repeat with two application instances.

## Review checklist

1. Replace check-then-act with atomic updates.
2. Use transactions with suitable isolation.
3. Add unique constraints.
4. Consider optimistic versioning.
5. Carry checks into background jobs.
6. Test with parallel requests.
7. Monitor business invariants.

## Detailed review notes

A race condition appears when two requests act on the same data at the same time and the application assumes they are ordered. The vulnerable pattern reads a value, makes a decision, and writes a new value. Between the read and the write, another request can change the value. The decision is then stale, and both requests may proceed when only one should.

Web servers are concurrent by design, so the assumption of ordered execution is always risky. Attackers exploit it by sending several requests in parallel. No special access is needed. Multi-instance deployments make process-local locks ineffective because another instance does not see them.

Atomic database operations are the simplest defence. A conditional update performs the check and the write in one statement. The number of affected rows tells the application whether it succeeded. This works across instances without shared process state. Add unique constraints for records that must be unique, so the database rejects duplicates even if application logic fails.

Transactions group several operations, but isolation level matters. A low level may still permit stale reads. Optimistic locking uses a version column: each update includes the version that was read, and a mismatch means another request won. This works well when conflicts are rare.

Background jobs and scheduled tasks need the same discipline. If a job reads a flag and then performs an action, two jobs can both pass the check. Carry the relevant state with the job and claim the work atomically.

Testing requires parallel requests. Send ten or more at once to a lab endpoint and count successes. Compare with the allowed number. Repeat with two application instances if the lab supports it. A sequential test will never reveal the flaw.

Detection in production relies on business invariants. More redemptions than coupons issued, a negative balance, or duplicate records are strong signals. Alert on the invariant rather than on a request pattern. After an incident, reverse unauthorised changes from a trusted ledger.

## Detailed final review

A race condition exploits the gap between a check and the action that relies on it. The application reads a value, decides, and writes. Two requests can interleave so that both decide using the same stale value. Web servers process requests in parallel, so the assumption of ordered execution is unsafe.

The pattern appears in coupons, balances, quotas, one-time tokens, and unique creations. It is not a malformed-input problem. Each request looks legitimate. Only the timing reveals the attack. This is why sequential testing never finds it.

Atomic database operations are the primary defence. A conditional update performs the check and the write in one statement. The row count tells the caller whether it succeeded. This works across application instances without process-local state. Add unique constraints so the database rejects duplicates even when application logic is wrong.

Transactions group related operations, but isolation matters. A low isolation level can still allow stale reads. Optimistic locking adds a version column; an update that includes the old version affects zero rows if another request won. This suits cases where conflicts are rare.

Background jobs need the same treatment. A job that reads a flag and then acts can race with another job. Claim the work atomically and carry the necessary state with the message. Avoid locks that live only in one process.

Testing uses parallel requests. Send ten or more at once to a lab endpoint and count successes. Compare with the allowed number. Repeat with multiple instances where possible. Keep the script in the suite so a future change cannot reintroduce the flaw.

Detection relies on invariants. More redemptions than coupons, a negative balance, or duplicate records are clear signals. Alert on the invariant rather than on request shape. After an incident, reverse unauthorized changes from a trusted ledger and patch the operation.

## References

- [OWASP Race Condition attack description](https://owasp.org/www-community/vulnerabilities/Race_Conditions) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Race conditions](https://portswigger.net/web-security/race-conditions) — PortSwigger. Accessed 2026-11-26.
- [Django transactions documentation](https://docs.djangoproject.com/en/5.2/topics/db/transactions/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [PostgreSQL documentation: UPDATE](https://www.postgresql.org/docs/current/sql-update.html) — PostgreSQL Global Development Group. Accessed 2026-11-26.
- [Sequelize transactions documentation](https://sequelize.org/docs/v6/other-topics/transactions/) — Sequelize project. Accessed 2026-11-26.
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
