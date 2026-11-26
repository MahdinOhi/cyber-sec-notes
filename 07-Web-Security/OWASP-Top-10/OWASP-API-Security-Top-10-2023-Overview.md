---
title: OWASP API Security Top 10 2023 Overview
aliases:
  - API Security Top 10 2023
  - OWASP API Top 10
tags:
  - web-security
  - owasp
  - api
  - risk-framework
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP API Security Top 10 2023 Overview

The API Security Top 10 is a separate OWASP list focused on application programming interfaces (APIs). The current release is the 2023 edition. APIs have different risk patterns from traditional web pages because they expose structured endpoints and machine-readable data. This note lists the verified 2023 categories, explains how they differ from the web Top 10, and shows how to apply them. The current web list is [[OWASP-Top-10-2025-Overview]].

> [!info]+ Key idea
>
> The API Security Top 10 2023 is the current API risk list. Its top risk is Broken Object Level Authorization. API7 is Server-Side Request Forgery, which is still a standalone API category even though SSRF was folded into A01 in the web Top 10 2025.

## Fundamentals

### Why APIs need their own list

An API is an interface that lets one program interact with another. Web APIs often use Representational State Transfer (REST) conventions over HTTPS, with JSON (JavaScript Object Notation) as the data format. GraphQL is another common style. The 2023 list applies to both.

APIs differ from browser-facing pages in several ways.

- Clients are programs, not only humans, so requests can be high volume and precise.
- Endpoints expose objects directly through identifiers.
- Documentation such as OpenAPI describes many routes that can be enumerated.
- Authentication is often token-based rather than cookie-based.
- Business logic is reachable through structured calls that bypass user interface constraints.

These differences make object-level and function-level authorization the dominant concerns.

### The verified 2023 categories

The table below lists all ten categories with their official identifiers and names. These names are verified against the official OWASP API Security project.

| Identifier | Category |
|---|---|
| API1 | Broken Object Level Authorization |
| API2 | Broken Authentication |
| API3 | Broken Object Property Level Authorization |
| API4 | Unrestricted Resource Consumption |
| API5 | Broken Function Level Authorization |
| API6 | Unrestricted Access to Sensitive Business Flows |
| API7 | Server-Side Request Forgery |
| API8 | Security Misconfiguration |
| API9 | Improper Inventory Management |
| API10 | Unsafe Consumption of APIs |

> [!important]+ Verified fact
>
> The current API Security Top 10 is the 2023 release. It is not the 2019 release. Use the identifiers API1 through API10 with the 2023 names. In this list, SSRF is API7. Do not apply the web Top 10 2025 rule that folds SSRF into A01 when you are reporting an API finding.

### Terminology

- BOLA (Broken Object Level Authorization, the failure to check whether a caller may access a specific object).
- BFLA (Broken Function Level Authorization, the failure to check whether a caller may invoke a specific function).
- Object property (an individual field of a resource, such as `email` or `role`).
- Mass assignment (binding client input directly to object fields, which can change protected properties).
- Rate limiting (restricting the number of requests a caller may make).
- Inventory (a complete list of APIs, versions, and environments).

## Technical internals

### The API request model

A typical API request carries a method, a path, headers, and a body. The path often includes an object identifier, such as `/api/v1/orders/1042`. The authorization header carries a bearer token. The server resolves the token to a caller, then decides whether that caller may access the object and perform the action.

The diagram below shows the decision points and the API categories that map to them.

```mermaid
flowchart TD
  Client["API client"] --> Gateway["Gateway and rate limit"]
  Gateway --> Auth["Token validation"]
  Auth --> Func["Function level authorization"]
  Func --> Obj["Object lookup by identifier"]
  Obj --> Own["Object level authorization"]
  Own --> Prop["Property level authorization"]
  Prop --> Logic["Business flow controls"]
  Logic --> Data["Data store"]
  Gateway --> API4["API4 Resource Consumption"]
  Auth --> API2["API2 Broken Authentication"]
  Func --> API5["API5 BFLA"]
  Own --> API1["API1 BOLA"]
  Prop --> API3["API3 Object Property"]
  Logic --> API6["API6 Business Flows"]
  Data --> API7["API7 SSRF on fetch features"]
  Client --> API9["API9 Inventory"]
  Data --> API8["API8 Misconfiguration"]
  Client --> API10["API10 Unsafe Consumption"]
```

Read the diagram as a layered chain. Each decision must pass before the next. A failure at any point maps to a specific API category. API9 and API10 sit at the edges: inventory concerns which APIs exist, and unsafe consumption concerns how the application trusts third-party APIs.

### Category details

API1 Broken Object Level Authorization is the most common and most severe API flaw. It occurs when an endpoint accepts an identifier and returns or modifies the object without checking ownership. It is the API equivalent of an insecure direct object reference. Defense requires an authorization check against the session identity for every object access.

API2 Broken Authentication covers weak token handling, predictable tokens, tokens in URLs, missing expiry checks, and weak credential flows. Defense uses vetted token formats, short lifetimes, secure storage, and strict verification.

API3 Broken Object Property Level Authorization covers excessive data exposure and mass assignment. Excessive exposure happens when an endpoint returns all fields of an object, including fields the caller should not see. Mass assignment happens when input is bound directly to an object, allowing a caller to set protected fields. Defense uses explicit response schemas and explicit input allowlists.

API4 Unrestricted Resource Consumption covers missing limits on requests, payload size, query complexity, and expensive operations. Defense applies rate limits, pagination, timeouts, and resource quotas.

API5 Broken Function Level Authorization covers administrative or privileged functions that are reachable by ordinary users. Defense applies role checks at the function level, not only at the object level.

API6 Unrestricted Access to Sensitive Business Flows covers abuse of legitimate functionality, such as buying out inventory or automating a workflow. It is closely related to insecure design. Defense uses rate limits, anomaly detection, and business rules that understand abuse cases.

API7 Server-Side Request Forgery occurs when an API fetches a URL supplied by the caller. Defense uses allowlists, address validation, and egress controls.

API8 Security Misconfiguration covers verbose errors, exposed documentation, weak transport settings, and permissive cross-origin resource sharing (CORS).

API9 Improper Inventory Management covers unknown or deprecated API versions, undocumented endpoints, and environments that are not tracked. Defense maintains a complete inventory and retires old versions.

API10 Unsafe Consumption of APIs covers trusting responses from third-party APIs without validation. A compromised or malicious upstream can return data that harms the consumer. Defense validates every field from an external API and treats it as untrusted.

### Relationship to the web Top 10 2025

The two lists overlap but are not interchangeable. The table below shows broad alignment.

| API 2023 category | Web Top 10 2025 alignment |
|---|---|
| API1 BOLA | A01 Broken Access Control |
| API2 Broken Authentication | A07 Authentication Failures |
| API3 Broken Object Property Level Authorization | A01 and A06 |
| API4 Unrestricted Resource Consumption | A06 and A10 |
| API5 BFLA | A01 Broken Access Control |
| API6 Sensitive Business Flows | A06 Insecure Design |
| API7 SSRF | A01 Broken Access Control in 2025, standalone in web 2021 |
| API8 Security Misconfiguration | A02 Security Misconfiguration |
| API9 Improper Inventory Management | A02 and A03 |
| API10 Unsafe Consumption of APIs | A08 and A03 |

The SSRF row is the most important. In the API list, SSRF is API7. In the web list, it was A10:2021 and is now inside A01:2025. State which list you are using in every report. The full web mapping is in [[OWASP-Top-10-2021-to-2025-Comparison]].

## Security analysis

### Threat model

The API attacker is often an authenticated user who manipulates identifiers, fields, or call patterns. Automation makes enumeration fast. Documentation makes endpoints discoverable. Prerequisites are usually low: an account, a token, and a tool such as a local proxy.

The attack surface includes every endpoint, every object field, every query parameter, and every upstream integration.

### Impact

- Mass data exposure across tenants.
- Privilege escalation through administrative functions.
- Financial abuse through business flow automation.
- Internal network access through SSRF.
- Denial of service through unbounded queries.
- Compromise through trusted upstream data.

### Detection and testing

Authorized testing uses local API stacks. Useful steps include:

1. Enumerate documented endpoints from an OpenAPI file in your own lab.
2. Use two dummy accounts and swap object identifiers.
3. Add unexpected fields to a request body to test mass assignment.
4. Call administrative routes with a normal user token.
5. Send large payloads and deep queries to test limits.
6. Submit internal URLs to fetch features to test SSRF defenses.
7. Check responses for fields the caller should not see.

Use the Web Security Testing Guide for detailed procedures; see [[OWASP-WSTG]]. Record evidence with request and response pairs.

> [!warning]+ Safety boundary
>
> Test only local or authorized APIs. Do not enumerate endpoints on a public service. Do not point SSRF payloads at real internal networks.

### Prevention principles

1. Authorize every object access against the caller.
2. Authorize every function call against the caller's role.
3. Use explicit request and response schemas.
4. Apply rate limits and resource quotas.
5. Add abuse cases to business flow design.
6. Validate and constrain outbound URLs.
7. Harden configuration and hide verbose errors.
8. Maintain a complete API inventory.
9. Validate all data from upstream APIs.

## Practical implementation

### Vulnerable and secure object access

```python
# Vulnerable illustrative API handler for a local lab only.
@app.get("/api/orders/{order_id}")
def get_order_vulnerable(order_id: int, user_id: int = 4):
    return db.fetch_order(order_id)  # No ownership check, BOLA.
```

```python
# Secure alternative with object level authorization.
@app.get("/api/orders/{order_id}")
def get_order_secure(order_id: int, user_id: int = 4):
    order = db.fetch_order(order_id)
    if order is None or order["owner_id"] != user_id:
        raise HTTPException(status_code=404, detail="Not found")
    return {
        "id": order["id"],
        "total": order["total"],
        "status": order["status"],
    }
```

Explain the code. The vulnerable version returns any order by identifier. The secure version checks ownership and returns an explicit response schema with only permitted fields. That second part addresses API3 as well as API1. Dependencies are Python 3.11 and FastAPI. Expected output is the order for the owner and a 404 otherwise. Security implication: object checks and field filtering are separate controls. A common error is relying on the client to hide fields. Verify with two dummy accounts in the lab.

### Preventing mass assignment with an explicit schema

```python
# Secure Pydantic model allowing only safe fields.
from pydantic import BaseModel

class ProfileUpdate(BaseModel):
    display_name: str
    locale: str

@app.patch("/api/profile")
def update_profile(update: ProfileUpdate, user_id: int = 4):
    db.update_profile(user_id, update.model_dump())
    return {"status": "ok"}
```

Purpose: the model lists only fields the caller may change. A request containing `role` or `is_admin` is rejected or ignored because it is not in the model. Dependencies are Python 3.11, FastAPI, and Pydantic. Expected output is a status object for valid input and a validation error for extra fields depending on configuration. Security implication: explicit schemas remove mass assignment. A common error is accepting a raw dictionary from the request body. Verify by sending a field named `role` in the lab and confirming it is not stored.

### Rate limiting configuration

```yaml
# Illustrative API rate limits for a local gateway.
routes:
  /api/login:
    max_requests: 5
    window_seconds: 60
    key: ip_and_account
  /api/search:
    max_requests: 30
    window_seconds: 60
    key: account
  /api/export:
    max_requests: 2
    window_seconds: 3600
    key: account
```

Explain the configuration. Login, search, and export get different limits based on cost and risk. Keys use account or combined identity. Prerequisites are a local gateway that supports these rules. Expected output is a 429 response after the threshold. Security implication: limits address API4 and reduce API6 abuse. A common error is applying one global limit that is too loose for expensive routes. Verify by sending requests above the threshold in the lab.

## Advanced topics

### API inventory and version retirement

API9 is often overlooked. Maintain a registry of every endpoint, version, environment, and owner. Include internal and partner APIs. Scan gateway logs for routes that are not in the registry. Retire deprecated versions on a schedule. An undocumented old version is a common entry point.

### GraphQL-specific concerns

GraphQL exposes a single endpoint with a flexible schema. Risks include deeply nested queries, introspection in production, and field-level authorization gaps. Apply query depth limits, complexity analysis, and field-level checks. The API Security folder covers GraphQL in depth.

### Trust boundaries with upstream APIs

API10 reminds us that data from a partner API is not trustworthy. Validate types and ranges, cap response sizes, and set timeouts. Treat an upstream compromise as a plausible scenario. Apply the same output encoding and query parameterization rules you would use for user input.

### Relationship to program frameworks

Use ASVS for detailed API verification requirements and WSTG for test cases. Use SAMM to ensure inventory, design review, and testing are repeatable program activities. The Top 10 2025 can still be used to communicate risk to a general audience, but technical API findings should cite the API 2023 identifiers.

## Summary

The OWASP API Security Top 10 2023 is the current API risk list. Its categories are API1 BOLA, API2 Broken Authentication, API3 Broken Object Property Level Authorization, API4 Unrestricted Resource Consumption, API5 Broken Function Level Authorization, API6 Unrestricted Access to Sensitive Business Flows, API7 SSRF, API8 Security Misconfiguration, API9 Improper Inventory Management, and API10 Unsafe Consumption of APIs. Remember that API7 SSRF remains standalone even though web SSRF moved into A01:2025.


## Review questions with worked answers

Question one. Which edition of the API Security Top 10 is current? The 2023 edition. It is separate from the web Top 10 2025.

Question two. What is API1? Broken Object Level Authorization, the most common and severe API flaw.

Question three. What is the difference between API1 and API5? API1 concerns whether the caller may access a specific object. API5 concerns whether the caller may invoke a specific function.

Question four. What does API3 cover? Broken Object Property Level Authorization, including excessive data exposure and mass assignment.

Question five. Is SSRF a standalone API category? Yes. It is API7. In the web Top 10 it was A10:2021 and is now inside A01:2025.

Question six. What is API9? Improper Inventory Management, meaning undocumented or deprecated endpoints and versions.

## Extended scenario: an object access review

An endpoint returns an order by identifier. The caller is authenticated but no ownership check exists. Two dummy accounts can read each other's orders. The finding is API1 Broken Object Level Authorization. Fix it by comparing the order owner with the session identity before returning the object. Add a response schema that includes only permitted fields, which also addresses API3.

```python
# Illustrative object and property authorization for a local lab.
from fastapi import HTTPException

@app.get("/api/orders/{order_id}")
def read_order(order_id: int, user_id: int = 4):
    order = db.fetch_order(order_id)
    if order is None or order["owner_id"] != user_id:
        raise HTTPException(status_code=404, detail="Not found")
    return {"id": order["id"], "total": order["total"]}
```

Explain the code. The ownership check protects the object. The explicit response dictionary protects the properties. Dependencies are Python 3.11, FastAPI, and a data stub. Expected output is the order for the owner and a 404 otherwise. Security implication: both decisions are separate. A common error is returning the full database row. Verify with two local accounts.

## Extended scenario: an administrative function

A regular user calls an administrative endpoint and succeeds. The route checks that a token is valid but not that the caller has the admin role. This is API5 Broken Function Level Authorization. Fix it with a role check at the function level. Object level checks do not protect a function that has no ownership concept.

## Extended scenario: resource consumption

A search endpoint accepts a limit parameter with no upper bound. A caller requests a million records. The query exhausts memory. This is API4 Unrestricted Resource Consumption. Validate the limit, cap page size, set timeouts, and apply rate limits. Add a test with an extreme value.

## Extended scenario: business flow abuse

A promotion allows one free item per customer. An attacker automates account creation and claims it repeatedly. The requests are valid and authenticated. This is API6 Unrestricted Access to Sensitive Business Flows. Defense uses abuse-case design, rate limits, anomaly detection, and business rules that understand identity.

## Extended scenario: upstream trust

A service calls a partner API and inserts the returned text into a page without encoding. The partner is compromised and returns markup. This is API10 Unsafe Consumption of APIs. Validate every field, cap sizes, set timeouts, and apply output encoding. Treat external responses as untrusted input.

## Extended scenario: inventory

A deprecated version of an API remains deployed with weaker controls. It is not in the documentation. This is API9 Improper Inventory Management. Maintain a registry of endpoints, versions, environments, and owners. Scan gateway logs for routes not in the registry. Retire old versions on a schedule.

## Extended scenario: mapping to the web list

Use API identifiers for API findings and web identifiers for web findings. The two lists overlap but are not interchangeable. A BOLA finding is API1; at the web level it would be A01:2025. An API SSRF is API7; a web SSRF in 2025 is A01. State which list you used. Cite the current editions and the access date.

## Final notes

The API Security Top 10 2023 has ten categories with API1 BOLA at the top. Use it for API assessments, keep the identifiers current, and remember that API7 SSRF remains standalone even though web SSRF moved into A01:2025.

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP API Security Project](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 GitHub repository](https://github.com/OWASP/API-Security) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Security Documentation](https://fastapi.tiangolo.com/tutorial/security/) — FastAPI. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
