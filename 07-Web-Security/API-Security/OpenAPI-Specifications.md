---
title: OpenAPI Specifications
aliases:
  - OpenAPI Specification
  - OAS
tags:
  - web-security
  - api
  - documentation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OpenAPI Specifications

> [!info]+ Key idea
>
> The OpenAPI Specification is a machine-readable description of a REST API. It lists paths, methods, parameters, schemas, and security requirements. Tools use it to generate clients, tests, and documentation. For security it is valuable because it exposes the intended contract, but the document is not enforced unless the server validates against it.

## 1. Fundamentals: what OpenAPI is

The OpenAPI Specification (OAS) is a standard format for describing HTTP APIs. The OpenAPI Initiative maintains it. A specification document is written in JSON or YAML. It describes every path, method, parameter, request body, response, and security scheme that the API supports.

A document begins with metadata such as the OpenAPI version, the API title, and the server address. It then lists paths and operations. Each operation has an operation identifier, parameters, a possible request body, responses, and security requirements. Reusable definitions live in a components section.

The main purpose is tooling. A code generator reads the document and produces client libraries. A documentation tool renders it into a web page. A testing tool reads it and checks that the server behaves as described. These uses reduce the gap between documentation and implementation.

> [!note]+ Terminology
>
> An OpenAPI document is a JSON or YAML file that describes an API. A path is a URL template such as `/users/{id}`. An operation is a method applied to a path. A parameter is a value in the path, query, header, or cookie. A schema describes the shape of data. A security scheme describes how callers authenticate. A component is a reusable definition.

### 1.1 A minimal document

```yaml
openapi: 3.0.3
info:
  title: Local Orders API
  version: 1.0.0
servers:
  - url: http://127.0.0.1:8000
paths:
  /orders/{orderId}:
    get:
      operationId: getOrder
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: An order
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                  total:
                    type: number
```

This document declares one GET operation with an integer path parameter and a JSON response schema. It targets a local server address. The `operationId` gives the operation a stable name for tools. A common error is to leave the `servers` address pointing to a production host in a shared repository. Use localhost or a placeholder in examples.

### 1.2 Why OpenAPI helps security

OpenAPI gives a tester a complete map of the intended surface. Instead of guessing endpoints, the tester reads the document and checks each one. Security requirements in the document state which operations should need authentication. Automated tools compare that statement with runtime behaviour. The note [[OpenAPI-Based-Testing]] explains the technique.

The document also helps defenders. A schema can generate validation code, so the server rejects data that the document does not allow. It can generate response models, so private fields are not returned. The note [[Request-Validation-and-Response-Serialization]] explains the pipeline.

> [!warning]+ Documentation is not enforcement
>
> An OpenAPI document does not stop a request. It only describes what should happen. If the server does not validate against the schema, an attacker can send data outside the contract. Always enforce the same rules in code. Use the document as a source of truth for both code generation and tests.

## 2. Architecture and technical internals

### 2.1 Document structure

An OpenAPI 3 document has several top-level fields.

| Field | Purpose |
|---|---|
| `openapi` | Version of the specification |
| `info` | Title, version, description, contact |
| `servers` | Base addresses for the API |
| `paths` | Paths and operations |
| `components` | Reusable schemas, parameters, responses, security schemes |
| `security` | Default security requirements |
| `tags` | Grouping for documentation |

The `components` section avoids repetition. A schema defined once can be referenced with a JSON pointer such as `#/components/schemas/User`. References keep the document consistent.

### 2.2 Security schemes

OpenAPI can describe authentication requirements.

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
    apiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key

security:
  - bearerAuth: []

paths:
  /health:
    get:
      security: []
      responses:
        '200':
          description: OK
```

This document declares two schemes. The global `security` field requires a bearer token for all operations. The `/health` operation overrides it with an empty list, making it public. This pattern makes exceptions explicit and reviewable. The notes [[REST-API-Authentication]] and [[API-Keys]] explain the mechanisms.

An important limitation is that OpenAPI describes authentication, not authorization. The document can say that a token is required. It cannot easily say that a user may read only their own orders. Authorization still needs application code and tests. The note [[API-Authorization-Testing]] explains how to test it.

### 2.3 Schema validation keywords

Common schema keywords include `type`, `required`, `properties`, `additionalProperties`, `minimum`, `maximum`, `minLength`, `maxLength`, `pattern`, `enum`, and `format`.

Setting `additionalProperties: false` makes a schema strict, so unknown fields are rejected. This is the OpenAPI equivalent of a strict validation mode. A permissive schema without that setting may let an attacker add fields. The note [[API-Input-Validation]] explains why unknown fields matter.

The `format` keyword is informative in some tooling. A validator may or may not enforce it. Do not assume that `format: email` is enforced by every server. Add explicit validation in code.

### 2.4 Generation and drift

Many frameworks generate an OpenAPI document from code. FastAPI does this automatically. Django REST Framework needs a package such as drf-spectacular. Express.js needs a library or hand-written document. Generated documents are convenient but can drift if developers bypass annotations. Hand-written documents can drift when code changes without an update. Automated tests reduce both risks by comparing the document with observed behaviour.

```mermaid
flowchart TD
  A["OpenAPI document"] --> B["Generate client code"]
  A --> C["Generate server validation"]
  A --> D["Render documentation"]
  A --> E["Generate test cases"]
  E --> F["Call running API"]
  F --> G["Compare response with schema"]
  G --> H{"Match?"}
  H -- "No" --> I["Report drift"]
  H -- "Yes" --> J["Contract holds"]
```

The figure shows how one document drives several activities. The feedback loop from tests to drift detection is the most valuable part for security. It catches a route that exists in code but not in the document, or a response that contains fields the document does not declare.

## 3. Security analysis

### 3.1 Attack surface

The document itself can become a source of leakage.

- It may list internal endpoints that were not meant to be public.
- It may expose example values that include real credentials.
- It may reveal internal host names in the `servers` field.
- An outdated document may advertise endpoints that no longer exist.

Attackers often fetch `/openapi.json`, `/swagger.json`, or `/docs` as a first step. If the document reveals an administrative endpoint that the team forgot to protect, the attacker has a lead. Treat the document as public even if you try to hide it. The note [[API-Discovery]] explains how such files are found.

### 3.2 Root causes

Failures come from three causes.

1. The document and the implementation drift apart.
2. The schema is permissive and does not reflect real validation.
3. The document contains sensitive example data or internal addresses.

The fixes are automated contract testing, strict schema keywords, and careful review before publishing.

> [!warning]+ Common mistake
>
> A frequent mistake is to publish an OpenAPI document that shows only the safe endpoints while the server exposes more routes. Attackers do not read only the document. They fuzz paths. An incomplete document misleads the defender more than the attacker. Keep the document accurate and use it to drive tests of every route.

### 3.3 Impact

A leaked document can accelerate reconnaissance. A permissive schema can hide weak validation from reviewers who assume the document enforces it. Drift can leave old versions untested. The note [[API9-2023-Improper-Inventory-Management]] covers the broader inventory problem.

### 3.4 Detection and prevention

Detection includes monitoring access to documentation endpoints and scanning documents for secrets or internal hosts. Prevention follows these steps.

1. Generate or update the document as part of the build.
2. Set `additionalProperties: false` on request schemas where practical.
3. Declare security requirements on every operation and make exceptions explicit.
4. Use dummy values in examples.
5. Keep one document per API version.
6. Run contract tests in the continuous integration pipeline.
7. Restrict or remove interactive documentation in production if it is not needed.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Inspecting the generated FastAPI document

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
curl http://127.0.0.1:8000/openapi.json
```

The first command starts the local server on the loopback address. The second command fetches the generated OpenAPI document. The output is a JSON document with an `openapi` field and a `paths` object. This output is not captured evidence. Verify it against the running service. Do not publish a document that contains real tokens or internal host names.

### 4.2 A strict schema in YAML

```yaml
components:
  schemas:
    UserCreate:
      type: object
      additionalProperties: false
      required:
        - name
        - email
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        email:
          type: string
          format: email
        role:
          type: string
          enum: [reader]
```

This schema rejects unknown fields through `additionalProperties: false`. It bounds the name length and restricts `role` to a single allowed value. An insecure alternative would omit `additionalProperties` and allow a client to send `is_admin`. The document states the contract, but the server must still enforce it in code. FastAPI can generate this structure from Pydantic models with strict configuration.

### 4.3 A simple contract check in Python

```python
import json
import urllib.request

doc = json.load(urllib.request.urlopen('http://127.0.0.1:8000/openapi.json'))
declared = set(doc['paths'])
expected = {'/orders', '/orders/{orderId}'}

if declared - expected:
    print('undocumented paths:', sorted(declared - expected))
if expected - declared:
    print('missing paths:', sorted(expected - declared))
```

This script fetches the local document and compares its paths with an expected set. It prints differences, which reveal drift. Install nothing beyond the Python standard library. Run it only against the localhost server. Illustrative output when no drift exists is empty. This output is not captured evidence. A production version should fail the build when drift is found.

### 4.4 Securing documentation endpoints in Express.js

```javascript
const swaggerUi = require('swagger-ui-express');

app.use('/docs', (req, res, next) => {
  if (process.env.NODE_ENV === 'production') {
    return res.status(404).json({ error: 'not found' });
  }
  next();
}, swaggerUi.serve, swaggerUi.setup(spec));
```

This code disables interactive documentation in production. The document may still be needed by partners, so a separate controlled endpoint can serve it. An insecure alternative exposes Swagger UI in production with no access control. Install with `npm install swagger-ui-express`.

## 5. Advanced topics

### 5.1 OpenAPI 3.1 and JSON Schema

OpenAPI 3.1 aligns more closely with JSON Schema. It supports the `$schema` keyword and newer validation vocabulary. Teams should state the exact version they use, because tooling support differs. The note [[JSON-and-XML]] explains JSON Schema validation concepts.

### 5.2 Contract testing in continuous integration

A contract test reads the document and sends requests to a running test instance. It checks status codes, response fields, and declared security requirements. It also fuzzes parameters with boundary values. The note [[API-Schema-Testing]] explains the approach. Running this on every change prevents drift from accumulating.

### 5.3 API gateways and imported specifications

Some gateways can import an OpenAPI document and configure routes, validation, and rate limits from it. This reduces manual configuration. The note [[API-Gateways]] explains gateway roles. The risk is that a generated gateway policy may be too permissive, so review the resulting configuration.

### 5.4 Research and current practice

Studies of public APIs show that documentation often disagrees with deployed behaviour, especially for older versions. Researchers use OpenAPI documents to generate test cases and find undocumented endpoints. The OpenAPI Initiative publishes the specification and a version history. Teams should pin the version used in their tooling and upgrade deliberately.

> [!important]+ Key takeaway
>
> OpenAPI is a machine-readable contract that drives documentation, code generation, and testing. It describes security requirements but does not enforce them. Keep the document accurate, set strict schema keywords, declare security on every operation, avoid real data in examples, and run contract tests that compare the document with the running API.

## 6. Summary

The OpenAPI Specification describes an HTTP API in JSON or YAML. It lists paths, operations, parameters, schemas, and security schemes. Tools generate clients, documentation, and tests from it. Security benefits include a complete view of the intended surface and automated drift detection. Risks include leaked internal endpoints, permissive schemas, and false assumptions that documentation enforces rules. FastAPI, Express.js, and Python examples show inspection, strict schemas, and documentation control.

## 7. Extended analysis: writing a security-reviewable specification

A specification that is easy for a machine to parse is not always easy for a human to review. A security reviewer needs to answer three questions quickly. Which operations require authentication? What data does each operation accept and return? Which exceptions are public? A document designed around these questions makes review faster and reduces mistakes.

Start with a global security requirement. Declare the default scheme at the top level so that every operation inherits it. Then mark public operations with an empty security list. This pattern makes exceptions visible in one place. A document that declares security per operation invites omissions. A reviewer scanning for `security: []` can find every public route immediately. The note [[REST-API-Authentication]] explains the mechanisms behind the schemes.

Next, define schemas in the components section and reference them. Reuse a single request schema for all create operations on the same object. Set `additionalProperties: false` so that unknown fields are rejected. Declare every sensitive field as read-only where the schema language supports it. OpenAPI 3.1 aligns with JSON Schema and supports richer constraints, but tooling support varies, so state the version used.

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    OrderCreate:
      type: object
      additionalProperties: false
      required: [item, quantity]
      properties:
        item:
          type: string
          maxLength: 100
        quantity:
          type: integer
          minimum: 1
          maximum: 100
security:
  - bearerAuth: []
paths:
  /health:
    get:
      security: []
      responses:
        '200':
          description: OK
  /orders:
    post:
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderCreate'
      responses:
        '201':
          description: Created
```

This document declares one bearer scheme, a strict create schema with bounds, a global requirement, and one public health route. A common error is to omit bounds on `quantity`, which lets a client request an enormous value. Another error is to forget `additionalProperties: false`, which allows a privileged field. The note [[API-Input-Validation]] explains why these details matter.

Responses deserve equal care. Declare a response schema for every documented status code, including error responses. A schema for 400 with a short error object encourages the server to return a consistent shape. A response that omits sensitive fields in the document but leaks them in reality is found by contract testing. The note [[API-Output-Filtering]] explains the server-side control.

```bash
python -m pip install openapi-spec-validator
openapi-spec-validator openapi.yaml
curl -s http://127.0.0.1:8000/openapi.json > local-spec.json
```

The first command installs a validator in a local environment. The second checks that a YAML document is syntactically valid. The third fetches a generated document from a local service for comparison. Install tools inside a lab environment. A common error is validating only syntax and assuming the document matches the implementation. A validator does not compare the document with running routes.

A review checklist keeps the process consistent.

| Review question | Where to look |
|---|---|
| Is there a global security requirement? | Top-level `security` field |
| Are public exceptions explicit and minimal? | Operations with `security: []` |
| Are request schemas strict? | `additionalProperties` and bounds |
| Are sensitive fields read-only? | Schema field attributes |
| Are error responses documented? | Response objects under each operation |
| Is there one document per version? | Repository and server paths |
| Do examples contain only dummy values? | `examples` and `example` fields |

> [!important]+ Contract discipline
>
> A specification is useful to security only when it reflects deployed behaviour. Generate it from code where possible, validate it in the build, and test it against a running local instance. Keep one document per version and remove documents when a version is retired.

The final step is automation. A pipeline can validate syntax, check the checklist rules with a script, and call every documented route with invalid values. The note [[OpenAPI-Based-Testing]] explains the test generation. A pipeline that fails on drift prevents a route from being deployed without documentation. This closes the loop between the contract and the implementation.

## 8. Closing considerations

A specification is a living artefact. A document that was accurate at release becomes misleading after a few changes. Generate it from code where the framework supports it, and review the generated output as carefully as hand-written text. Generated documents can still omit a security requirement if a developer forgets to declare it on a route.

The security value of a document is proportional to its accuracy. A partial document gives defenders false confidence while attackers find the undocumented routes by probing. A complete document supports inventory, contract testing, client generation, and review. The note [[API9-2023-Improper-Inventory-Management]] explains why completeness matters at the programme level.

A final practical tip is to keep example values obviously fake. A token in an example should be a string such as `dummy-local-token`. A server address should point to localhost. A reviewer who sees real-looking credentials in a document will assume they are live and may treat the document as sensitive, which discourages sharing and review.

## 9. Final note

Keep the document under version control beside the code. A change to a route and a change to its description should arrive in the same review so that drift cannot be introduced silently.

## References

- [OpenAPI Specification 3.1.0 - OpenAPI Initiative](https://spec.openapis.org/oas/v3.1.0) - OpenAPI Initiative. Accessed 2026-11-26.
- [OpenAPI Initiative](https://www.openapis.org/) - OpenAPI Initiative. Accessed 2026-11-26.
- [FastAPI OpenAPI documentation](https://fastapi.tiangolo.com/tutorial/first-steps/) - FastAPI project. Accessed 2026-11-26.
- [drf-spectacular documentation](https://drf-spectacular.readthedocs.io/) - drf-spectacular project. Accessed 2026-11-26.
- [swagger-ui-express documentation](https://github.com/scottie1984/swagger-ui-express) - Express community. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API9 Improper Inventory Management](https://owasp.org/API-Security/2023/en/9-improper-inventory-management/) - OWASP. 2023. Accessed 2026-11-26.
- [JSON Schema specification](https://json-schema.org/specification) - JSON Schema project. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
