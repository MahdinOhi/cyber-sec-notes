---
title: API Penetration Testing
aliases:
  - API Pen Test
  - API Security Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# API Penetration Testing

> [!info]+ Key idea
>
> API penetration testing evaluates programmatic interfaces that applications use to exchange data. APIs often bypass browser defenses, so testing focuses on object-level authorization, authentication, parameter handling, and rate limits. The OWASP API Security Top 10 2023 is the main reference.

> [!warning]+ Authorization boundary
>
> Test only APIs you own or have written permission to assess. Use a local vulnerable API in an isolated lab. Do not call third-party APIs with abusive payloads or high request rates.

---

## 1. Definition and scope

An application programming interface (API) is a defined way for software components to communicate. Web APIs typically accept requests and return structured data, often in JavaScript Object Notation (JSON, a lightweight text format for data). Common styles include REST (Representational State Transfer, an architectural style using standard HTTP methods) and GraphQL (a query language for APIs).

API penetration testing assesses these interfaces for security flaws. A typical engagement covers:

- Endpoint discovery and documentation review.
- Authentication and token handling.
- Object-level and function-level authorization.
- Input validation and injection.
- Rate limiting and resource consumption.
- Business logic abuse.

The main reference is the OWASP API Security Top 10, current edition 2023.

> [!note]+ Why APIs need separate testing
>
> A browser enforces some protections, such as same-origin policy (a rule that limits how pages interact with other sites). An API client has no such protection. Flaws that a browser would block are directly reachable through an API.

---

## 2. Why API testing exists

APIs are the backbone of modern applications. Mobile apps, single-page web apps, and microservices all rely on them. They expose data and actions directly.

API testing exists because API flaws differ from web flaws. The most common serious issue is broken object-level authorization (BOLA). This happens when an endpoint accepts an object identifier but does not check whether the requesting user owns that object. An attacker changes the identifier and reads another user's data.

Another reason is documentation. Many APIs publish machine-readable descriptions, such as OpenAPI (a specification format for describing REST APIs). A tester can enumerate endpoints from this file. Attackers can too.

A third reason is automation. APIs are designed for programmatic access, so abusive requests are easy to script. Rate limits and quotas are important controls to test.

---

## 3. The API testing process

```mermaid
flowchart TD
  A["Authorized API and test accounts"] --> B["Obtain or build endpoint inventory"]
  B --> C["Review authentication model"]
  C --> D["Test object-level authorization"]
  D --> E["Test function-level authorization"]
  E --> F["Test input validation"]
  F --> G["Test rate limits and business logic"]
  G --> H["Verify and document findings"]
```

The diagram places authorization testing early because object-level flaws are the most impactful.

Inputs and outputs:

- Input: API base address, documentation, test accounts at different privilege levels.
- Inventory output: a list of endpoints, methods, and parameters.
- Finding output: verified issues with request and response evidence.

Dependencies: valid tokens for different users, a safe lab, and a way to capture requests. Decision points include which identifier to change and whether a request is safe to repeat.

---

## 4. Depth level 1: fundamentals

A beginner should understand a simple API request.

```http
GET /api/v1/users/1002 HTTP/1.1
Host: lab-api.local
Authorization: Bearer LAB_TEST_TOKEN
Accept: application/json
```

Objective: request a user record from the lab API. Structure: the path contains an object identifier `1002`, and the Authorization header carries a bearer token (a token used to authenticate API calls). Expected output: a JSON object with user fields. Interpretation: the identifier is a test point. If a token for user A can read user B's record, BOLA exists.

A safe lab request with a command-line client:

```bash
# Purpose: fetch a lab API record with a test token.
curl -s -i -H "Authorization: Bearer LAB_TEST_TOKEN" \
  http://192.168.90.30/api/v1/users/1001
```

Expected output: status line, headers, and a JSON body. Interpretation: a 200 status means the request succeeded; a 403 means access was denied. Common errors: 401 means the token is missing or invalid. Limitation: one endpoint does not prove the whole API is safe. Defensive relevance: API gateways should log identifier changes and rate-limit requests.

---

## 5. Depth level 2: core theory

API testing rests on several ideas.

Object-level authorization. Every request that names an object must be checked against the requesting identity. Changing an identifier must not reveal another user's data.

Function-level authorization. Some endpoints, such as administrative functions, must be restricted by role. A flaw here lets a normal user call admin functions.

Authentication. APIs use tokens such as bearer tokens or API keys. Tokens must be validated on every request. Expired or malformed tokens must be rejected.

Mass assignment. If an API binds input directly to an internal object, a user may set fields they should not control, such as a role or price. The fix is explicit allow-lists of writable fields.

Rate limiting. Without limits, an attacker can brute-force credentials or scrape data. Testing rate limits requires care: use a small number of requests in a lab and respect the rules.

Schema validation. A JSON schema defines expected structure. APIs that accept unexpected fields or types may behave unpredictably.

---

## 6. Depth level 3: technical internals

Several internals matter.

JSON parsing. The server parses the request body into objects. If parsing is permissive, duplicate keys or unexpected types can change behavior. A tester observes how the API responds to harmless variations.

Token validation. A JWT has three parts: header, payload, and signature. The signature proves the token was issued by the server. A tester checks whether the API verifies the signature and the expiry. Testing uses locally generated tokens in the lab.

HTTP methods. REST APIs use GET to read, POST to create, PUT to update, and DELETE to remove. Function-level authorization must apply to each method. A tester checks whether a user can call a method they should not.

GraphQL. A GraphQL API accepts queries that specify exactly which fields are needed. Testing focuses on introspection (querying the schema), depth limits, and authorization per field. A deeply nested query can consume resources, so labs test this carefully.

CORS (Cross-Origin Resource Sharing, a browser mechanism that controls cross-site requests) matters for browser-based APIs. A permissive CORS policy can allow other sites to read responses, though this is mainly a browser concern.

---

## 7. Depth level 4: practical implementation in a lab

Use a deliberately vulnerable API in an isolated network, such as the API component of OWASP Juice Shop or a local practice API.

Step 1, inventory endpoints. If an OpenAPI document is available, read it. Otherwise, record endpoints observed through normal use.

Step 2, test object-level authorization with two test accounts. Use the token for account A to request an object owned by account B.

```bash
# Purpose: verify object-level authorization in a lab API.
# LAB ONLY: both accounts belong to the tester.
curl -s -i -H "Authorization: Bearer LAB_ACCOUNT_A_TOKEN" \
  http://192.168.90.30/api/v1/orders/2002
```

Expected output: either the order belonging to account B or a denial. Interpretation: returning account B's data proves BOLA. Common errors: 401 means token format is wrong. Limitation: a single endpoint does not prove all endpoints are affected. Defensive relevance: the gateway should log cross-account identifier access.

Step 3, test mass assignment with a harmless field. Submit an extra field such as a role value in a lab account update and observe whether it changes. Do not use this against real systems.

Step 4, document findings with request, response, and account context. State the limitation that only provided endpoints were tested.

> [!important]+ Harmless proofs
>
> Use only test accounts and test objects. Do not modify real records, do not scrape data, and do not exceed agreed request rates. The goal is proof of a flaw, not data collection.

---

## 8. Depth level 5: advanced practice

At an advanced level, API testing scales through automation. Scripts iterate over endpoints and systematically change identifiers and methods. Results are reviewed manually to remove false positives.

API gateways and service meshes add layers. A tester checks whether authorization is enforced at the gateway, in the service, or both. Relying only on the gateway is risky if internal services are reachable directly.

Microservices create chains. A flaw in one service can expose data from another through internal calls. Threat modeling helps find these chains. See [[Threat-Modeling-for-Penetration-Testers]].

GraphQL testing requires schema analysis. A tester checks whether introspection is disabled in production and whether field-level authorization is consistent. Query depth limits protect against resource abuse.

Reporting maps findings to OWASP API Security Top 10 2023 categories. Severity uses CVSS version 4.0, with business impact explained separately. Rate-limit findings describe the potential for abuse without claiming unverified impact.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing only endpoints shown in the user interface.
- Using one account, missing object-level flaws.
- Sending high request rates without authorization.
- Ignoring documentation files.
- Treating CORS settings as the only access control.
- Reporting a rate-limit issue without a safe measurement.

Decision points:

- Which identifiers should be changed?
- Which accounts are needed?
- Is a request rate acceptable under the rules?
- Is the API REST, GraphQL, or another style?

Completion criteria for this note:

1. Define BOLA and explain why it is common.
2. Name four API test categories.
3. Describe a safe two-account test.
4. Explain why browser defenses do not protect APIs.

---

## 10. Connection to Module 01

This note is the API target view from [[Types-of-Penetration-Testing]]. It relates to [[Web-Application-Penetration-Testing]], [[Mobile-Application-Penetration-Testing]], [[Gray-Box-Testing]], and [[Vulnerability-Discovery]]. Full API flaw detail is in `07-Web-Security/`.

---

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP, 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
