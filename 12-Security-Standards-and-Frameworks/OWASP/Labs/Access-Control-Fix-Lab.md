---
title: Access Control Fix Lab
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - lab
  - access-control
  - bola
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-api-security/
  - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
---

# Access Control Fix Lab

> [!info]+ Key idea
>
> This lab shows how changing one identifier in a request exposes another user's data, then fixes the flaw with a server-side ownership check derived from the authenticated caller.

## Lab Title

Access Control Fix Lab

## Objective

By the end of this lab, the learner can demonstrate broken object level authorization with two synthetic users, implement an ownership check, apply the same check to a batch endpoint, and verify the fix with a repeatable test.

## Difficulty

Intermediate. The learner needs basic Python and HTTP knowledge. A local API is used, so no external service is required.

## Estimated Duration

75 to 105 minutes. Setup takes 15 minutes. Demonstration takes 25 minutes. Fix and verification take 40 minutes. Review takes 25 minutes.

## Required Knowledge

- How a session cookie identifies a caller.
- The difference between authentication and authorization.
- [[40-API-Authorization-and-Rate-Limiting]] and [[17-API1-BOLA]].

## Prerequisites

1. Python 3.9 or later.
2. A virtual environment.
3. Flask and requests installed with `pip install flask requests`.
4. A local working directory.
5. No real user accounts or credentials.

## Environment Setup

```bash
mkdir -p access-control-lab && cd access-control-lab
python -m venv .venv
.\.venv\Scripts\activate
pip install flask requests
```

Explanation: the commands create an isolated Python environment and install the two dependencies. On Linux or macOS, activate with `source .venv/bin/activate`.

Create a file named `lab_api.py` and place the code from the next sections in it. Run the application with `python lab_api.py` on loopback only.

## Tools

| Tool | Purpose | Notes |
|---|---|---|
| Flask | Local API with two versions | Bind to 127.0.0.1 |
| requests | Verification client | Synthetic accounts only |
| Browser or proxy | Observe requests | Optional |
| Python unittest | Optional regression test | Standard library |

## Dataset or Sample Configuration

The dataset contains two synthetic users and four orders.

```python
USERS = {
    "alice-token": {"id": 1},
    "bob-token": {"id": 2},
}

ORDERS = {
    101: {"owner_id": 1, "total": 25},
    102: {"owner_id": 1, "total": 40},
    203: {"owner_id": 2, "total": 15},
    204: {"owner_id": 2, "total": 60},
}
```

The token names are synthetic values for a lab. In a real application, use a verified token from a trusted issuer. Never hardcode credentials outside a lab.

## Step-by-Step Procedure

1. Start with the vulnerable single-order endpoint that trusts an identifier in the URL.
2. Use one synthetic session to request an order belonging to the other user by changing the identifier.
3. Observe that the request succeeds.
4. Add an authentication helper that resolves the caller from a local header.
5. Add an ownership check before returning the order.
6. Return the same 404 response for a missing order and an unauthorized order.
7. Apply the same check inside the batch endpoint.
8. Add a field allowlist to the update endpoint.
9. Run the verification script and confirm that cross-user requests now fail.
10. Record the before and after results.

## Commands and Code

Purpose: demonstrate object-level authorization failure and its correction in a local Flask API.
Prerequisites: Python 3.9 or later, Flask, and requests. Installation: shown in Environment Setup.

### Vulnerable Version

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/api/orders/<int:order_id>")
def get_order_vulnerable(order_id):
    order = ORDERS.get(order_id)
    if order is None:
        return jsonify({"error": "not found"}), 404
    return jsonify(order)
```

Explanation: the endpoint returns any order whose identifier exists. It never asks who is calling. A learner can change `101` to `203` and read another user's order. Code status: NOT_TESTED.

### Corrected Version

```python
def authenticate(headers):
    token = headers.get("X-Lab-Token", "")
    record = USERS.get(token)
    return record

@app.get("/api/orders/<int:order_id>")
def get_order_corrected(order_id):
    caller = authenticate(request.headers)
    if caller is None:
        return jsonify({"error": "unauthorized"}), 401
    order = ORDERS.get(order_id)
    if order is None or order["owner_id"] != caller["id"]:
        return jsonify({"error": "not found"}), 404
    return jsonify({"id": order_id, "total": order["total"]})
```

Explanation: the caller comes from a synthetic header. The ownership check compares the order owner with the caller identifier. Both a missing order and an unauthorized order produce 404, which avoids revealing existence. Code status: NOT_TESTED.

### Batch Endpoint

```python
@app.post("/api/orders/batch")
def batch_orders():
    caller = authenticate(request.headers)
    if caller is None:
        return jsonify({"error": "unauthorized"}), 401
    ids = request.get_json(silent=True) or {}
    values = ids.get("ids", [])
    if not isinstance(values, list) or len(values) > 20:
        return jsonify({"error": "invalid request"}), 400
    results = []
    for order_id in values:
        order = ORDERS.get(order_id)
        if order is None or order["owner_id"] != caller["id"]:
            return jsonify({"error": "not found"}), 404
        results.append({"id": order_id, "total": order["total"]})
    return jsonify(results)
```

Explanation: the ownership check is inside the loop, so every identifier is validated. The size limit prevents a single request from scanning many identifiers. Code status: NOT_TESTED.

### Field Allowlist

```python
EDITABLE_FIELDS = {"total"}

@app.patch("/api/orders/<int:order_id>")
def update_order(order_id):
    caller = authenticate(request.headers)
    if caller is None:
        return jsonify({"error": "unauthorized"}), 401
    order = ORDERS.get(order_id)
    if order is None or order["owner_id"] != caller["id"]:
        return jsonify({"error": "not found"}), 404
    payload = request.get_json(silent=True) or {}
    for key in payload:
        if key not in EDITABLE_FIELDS:
            return jsonify({"error": "field not allowed"}), 400
    order.update(payload)
    return jsonify({"updated": order_id})
```

Explanation: the caller may update only the `total` field. A request that tries to change `owner_id` is rejected. This is property-level authorization. Code status: NOT_TESTED.

### Verification Client

```python
import requests

BASE = "http://127.0.0.1:5000"

alice = {"X-Lab-Token": "alice-token"}
bob = {"X-Lab-Token": "bob-token"}

for name, headers in (("alice", alice), ("bob", bob)):
    response = requests.get(f"{BASE}/api/orders/101", headers=headers, timeout=5)
    print(f"{name} reads order 101: {response.status_code}")
```

Explanation: each synthetic caller requests the same order. Only Alice should receive 200. Bob should receive 404 after the fix.

Expected output format: two status lines. Before the fix both are 200. After the fix Alice is 200 and Bob is 404. This note does not claim execution. Code status: NOT_TESTED.

## Expected Results

- The vulnerable endpoint returns order 203 to Alice even though it belongs to Bob.
- The corrected endpoint returns 404 to Alice for order 203.
- The corrected endpoint returns 200 to Bob for order 203.
- Alice receives 404 for an order that does not exist.
- The batch endpoint rejects any list containing an order the caller does not own.
- The update endpoint rejects a change to `owner_id`.

## Technical Explanation

Authorization is a decision made by the server. It needs three inputs: the authenticated caller, the requested action, and the target object. If any input is missing, the decision cannot be trusted.

```mermaid
flowchart TD
  A["Request with token and identifier"] --> B["Resolve caller"]
  B --> C["Load target object"]
  C --> D{"Owner matches caller?"}
  D -->|no| E["Return 404"]
  D -->|yes| F["Return allowed fields"]
```

The diagram shows the decision. The owner value comes from stored data, not from the request. The caller identity comes from a verified credential, not from a parameter.

A hidden button in the user interface is not part of this decision. An attacker sends requests directly to the API. See [[05-A01-2025-Broken-Access-Control]] and [[21-API5-Broken-Function-Level-Authorization]].

### Why 404 Is Preferred

Returning 403 tells the caller that the object exists but is not permitted. That is a small information disclosure. Returning 404 for both missing and unauthorized objects removes the difference. The two cases should also take a similar amount of time, although perfect timing equality is difficult in practice.

Choose one behaviour and apply it to every object endpoint. Inconsistent denial responses make testing harder and can leak existence through the differences.

### The Three Authorization Questions

Before shipping an endpoint, answer three questions in writing.

1. How is the caller identified, and how is that identity verified?
2. Which roles or permissions may use this action?
3. Which objects may this caller affect, and which fields may they change?

If you cannot answer all three, the endpoint is not ready. The lab covers all three: the header identifies the caller, the admin route shows a role check, and the order route shows an object check. The field allowlist covers the third part of the object question.

### Central Checks and Handler Checks

A central layer can answer the first two questions for every route. The handler must still answer the object question because only it knows what the identifier refers to. Expecting a central layer to know every object relationship is a common design mistake.

## Verification

The lab is complete when the following hold.

1. All four endpoints are present in the local API.
2. The cross-user single-order request returns 404 after the fix.
3. The legitimate owner still receives 200.
4. The batch test rejects a mixed list.
5. The field allowlist rejects `owner_id`.
6. No real credentials or personal data were used.

### Recording the Matrix

Write the before and after status codes in a table with two rows per caller. This is the evidence that the fix changed behaviour. Add the timestamp and the endpoint path. A short table is easier to review than a long console transcript.

Keep the matrix for the next assessment. If a later code change reintroduces the flaw, the same test will show a different code, and the change will be obvious.

## Troubleshooting

- If both callers receive 401, check the header name and the synthetic token keys.
- If both callers receive 200, confirm that the corrected function is registered on the same route as the vulnerable one.
- If the batch endpoint returns 400, confirm the JSON body uses an `ids` list.
- If the update endpoint accepts `owner_id`, check the `EDITABLE_FIELDS` set.
- If Flask reports an address in use, choose a different local port.
- If a legitimate owner receives 404, check that the owner identifier in the dataset matches the caller identifier.
- If the batch endpoint returns partial data, confirm that the ownership check is inside the loop.

### Debugging Authorization Decisions

Add a temporary log line that records the caller identifier, the object identifier, and the decision, without logging tokens. Compare the log with the expected matrix. Remove the line after debugging, or keep it as a structured audit event if your design requires one.

Never log the raw token. A log that contains bearer credentials becomes a secondary problem. Use a correlation identifier instead.

### Adding a Third Caller

A useful extension is a third synthetic caller with an administrative role. Give that caller access to all orders but not to the update endpoint. Run the matrix again. This shows that authorization is not a single boolean: a caller may be allowed to read broadly and write narrowly.

Record the new results in the same table. The goal is to see how quickly the matrix grows and why it needs automation. A manual test of three callers over five endpoints is already fifteen cases.

### Why the Header Is Not Authentication

The `X-Lab-Token` header is trusted directly in this lab. That is acceptable only because the goal is to study authorization. In a real system, the token must be verified before any claim is used. A caller could otherwise set any header value and become any user. See [[35-Secure-Authentication-Example]] for the authentication flow.

## Security Considerations

Everything is local and synthetic. The `X-Lab-Token` header is a teaching shortcut, not an authentication mechanism. A real API must verify a signed token or session. Do not reuse the pattern outside the lab.

Authorization checks must be applied on the server for every request. Client-side checks, hidden fields, and identifier obscurity are not controls. Keep logs of denied decisions without recording tokens.

### Scope of the Lesson

This lab covers authorization, not authentication strength, input validation, or rate limiting. The local API deliberately leaves those areas simple so that the authorization behaviour is easy to see. A complete application needs all of them. See [[40-API-Authorization-and-Rate-Limiting]] for the combined design.

### Reproducing the Flaw in a Real Application

If you later test a real application with permission, the same pattern applies. Log in as two synthetic accounts, capture an object request, and change the identifier. Confirm the result before reporting. Do not bulk enumerate identifiers. Use one or two controlled values and stop when the behaviour is clear.

## Cleanup

1. Stop the Flask process.
2. Delete `lab_api.py` and the verification script.
3. Remove the virtual environment.
4. Confirm that no service is listening on the lab port.

### Before You Finish

Confirm that the final API version is the corrected one. A common mistake is to leave the vulnerable route registered under the same path, so the last change you made did not take effect. Restart the application once and rerun the two-caller check before deleting files.

### What You Should Be Able to Explain

Explain why the caller identity must come from a verified credential rather than a request parameter. Explain why the ownership check belongs in the handler even when middleware checks permissions. Explain why a batch request needs one check per identifier. These three points cover most object-level authorization flaws.

### Where This Leads

A complete API also needs input validation, rate limiting, and secure transport. This lab isolated authorization so that the pattern is visible. [[40-API-Authorization-and-Rate-Limiting]] combines the controls, and [[17-API1-BOLA]] describes the risk in the API Security Top 10.

### Final Reflection

Authorization is a decision about relationships. The relationship in this lab is "this order belongs to this caller". Every other authorization rule is a variation on that idea. Once you see it, you start asking the question automatically whenever you read an endpoint that accepts an identifier.

Notice how little code the fix required. The difference between a serious flaw and a safe endpoint was one comparison. This is typical in access control. The difficulty is not complexity; it is remembering to ask the question on every path.

Keep the two-caller matrix as a reusable test. You can apply the same idea to any application with roles and objects. Create two synthetic identities, run the same requests, and compare the answers.

### One More Check

Before closing the note, confirm that the legitimate owner still receives a successful response. A fix that denies everyone is easy to write and useless. The matrix in this lab always includes an allowed case for that reason. Keep that habit in every authorization test you write, whether the target is a lab or an authorized engagement.

## Review Questions

1. Why does changing an identifier expose another user's data in the vulnerable version?
2. Why return 404 instead of 403 for an unauthorized object?
3. Why must the batch endpoint check every identifier?
4. What does a field allowlist prevent?
5. Why is the lab header not suitable for production authentication?

## References

- [OWASP API Security Project](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
