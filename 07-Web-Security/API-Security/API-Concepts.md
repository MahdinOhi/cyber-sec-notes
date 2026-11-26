---
title: API Concepts
aliases:
  - Application Programming Interface
  - API Fundamentals
tags:
  - web-security
  - api
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Concepts

> [!info]+ Key idea
>
> An application programming interface (API) is a formal contract that lets one program talk to another. In web security the API is often the most exposed part of a system, because it is designed to be called by untrusted clients. Understanding what an API is, how it is shaped, and where its trust boundaries lie is the first step toward securing it.

## 1. Fundamentals: what an API is

An application programming interface (API) is a defined set of rules that allows one software component to request services from another. The word "interface" matters. An interface is a boundary with an agreed language on both sides. A program on one side does not need to know how the program on the other side works internally. It only needs to know the language, the available operations, and the expected answers.

Consider a weather application on a phone. The phone does not calculate the weather itself. It sends a request to a remote service asking for the forecast of a city. The service answers with structured data. The phone then draws that data on the screen. The agreed language between the phone and the service is an API.

The two programs in an API relationship have names. The caller is the client. The provider is the server. The server exposes operations. Each operation is a named action with a defined input and output. A client sends an input, the server performs the action, and the server returns an output. This request and response pattern is the basic unit of API communication.

An API is not a physical thing. It is a specification of behaviour. The same API can be implemented in many programming languages and hosted on many machines. What makes it an API is the stable contract. If the contract stays the same, clients keep working even when the server code changes.

### 1.1 Why APIs exist

APIs solve a problem of scale and specialisation. No single program can do everything well. A company may run a payment service, a mapping service, and an email service. Each service has experts and dedicated infrastructure. APIs let other programs use these services without rebuilding them.

APIs also separate concerns. A web storefront can focus on presentation. It calls a payment API to handle money, an inventory API to check stock, and a shipping API to arrange delivery. Each service can be updated independently. This separation is the foundation of modern microservices, which are small independent services that communicate over APIs.

For an attacker, this separation creates opportunity. Every API call crosses a trust boundary. Data moves from an untrusted client into a trusted server. If the server trusts the client too much, the attacker can abuse the service. Most API security failures are failures of trust at this boundary.

> [!note]+ Terminology
>
> A client is the program that starts a request. A server is the program that answers. An endpoint is a specific address where an operation is available. A resource is a named thing that an API manages, such as a user or an order. A payload is the data carried inside a request or response.

### 1.2 Kinds of APIs

APIs come in several shapes. The shape determines how clients and servers talk.

| Kind | Communication style | Typical data format | Common use |
|---|---|---|---|
| Web API over HTTP | Request and response over the web | JSON or XML | Public web services, mobile apps |
| Remote procedure call (RPC) | Call a function on another machine | Binary or JSON | Internal service-to-service calls |
| GraphQL | Client asks for exactly the fields it needs | JSON | Complex client applications |
| Library API | Function calls inside one program | Native objects | Operating systems, programming languages |

This chapter focuses on web APIs, because they are reachable from the public internet and therefore carry the greatest risk. The notes [[REST-Architecture]], [[RPC-and-SOAP]], [[GraphQL-Fundamentals]], and [[gRPC-Fundamentals]] explain the main styles in detail.

> [!important]+ Key distinction
>
> An API is a contract, not a security control. A documented contract tells a client how to call a service. It does not stop a malicious client from calling the service in an unexpected way. Security controls must be built around the contract and enforced on the server for every request.

## 2. Architecture and technical internals

To secure an API, a engineer must understand what happens during one call. This section follows a single request from the client to the server and back.

### 2.1 The request and response model

A web API call begins when a client builds a request. The request contains several parts.

1. A method, which states the desired action, such as GET to read or POST to create.
2. A path, which identifies the resource, such as `/users/42`.
3. Headers, which carry metadata such as authentication credentials and content type.
4. A body, which carries data for methods that create or update resources.

The server receives the request and passes it through a chain of processing steps. This chain is often implemented as middleware (software that sits between the network and the application logic). Each step performs one task.

```mermaid
flowchart TD
  C["Client builds request"] --> T["TLS transport encrypts request"]
  T --> G["Gateway checks rate limit"]
  G --> A["Authentication middleware identifies caller"]
  A --> Z["Authorization middleware checks permission"]
  Z --> V["Validation layer checks input shape and values"]
  V --> L["Business logic reads or writes data"]
  L --> D["Database stores or returns data"]
  D --> S["Serialization layer builds response"]
  S --> R["Response returns to client"]
```

The figure shows the typical path of an API request. Each arrow is a place where a control can be applied. A weakness at any stage can be exploited. For example, if the authorization step is missing, an attacker can reach business logic without permission. If the validation step is weak, malicious data can reach the database.

### 2.2 Trust boundaries

A trust boundary is a point where data passes from one security domain to another. An API has several trust boundaries.

- The boundary between the public network and the server. Transport Layer Security (TLS) protects data in transit and proves the server identity.
- The boundary between the request and the authentication layer. Credentials must be checked before any other work.
- The boundary between the authorization layer and business logic. The server must decide whether this caller may perform this action.
- The boundary between business logic and the database. Queries must be parameterised so that data cannot become code.
- The boundary between the server and the response. Output must be filtered so that private fields do not leak.

The chapter [[Multi-Tier-Trust-Boundaries]] in another part of the vault explains this idea in more depth. Within this domain, [[API-Endpoints-and-Resources]] and [[Stateless-Communication]] build directly on it.

### 2.3 Serialization and deserialization

APIs move structured data. Serialization is the process of turning an internal object into a format that can travel over the network. Deserialization is the reverse process of turning received data back into an internal object.

For example, a Python object representing a user may be serialized into JSON text. The client receives the JSON text and turns it into a JavaScript object. Later the client sends a JSON body back, and the server deserializes it into a Python object again.

Serialization sounds harmless, but it has security consequences. During deserialization the server decides which fields to accept. If it accepts every field that the client sends, an attacker can set fields that should be server-controlled. This flaw is called mass assignment and is covered in [[API-Mass-Assignment]]. During serialization the server decides which fields to include in the response. If it includes internal fields, private data leaks. This is covered in [[API-Output-Filtering]].

The note [[JSON-and-XML]] compares the two most common data formats. The note [[Request-Validation-and-Response-Serialization]] explains the validation and serialization pipeline in detail.

### 2.4 Stateless communication

Many web APIs are stateless. Stateless means the server does not keep a record of the client's conversation between requests. Each request must contain everything the server needs to understand and authorise it. This design improves scale, because any server in a pool can answer any request. The cost is that credentials travel with every request.

The alternative is stateful communication with server-side sessions. The note [[Stateless-Communication]] compares both models and explains why most modern APIs favour stateless design with tokens.

## 3. Security analysis

This section examines what can go wrong and how defenders reason about API risk.

### 3.1 Attack surface

The attack surface of an API is the total set of places where an attacker can send input or observe output. It includes every endpoint, every parameter, every header, and every response. A large API has a large attack surface.

Common elements of the attack surface include:

- Public endpoints that expose data or actions.
- Identifiers in paths and bodies that reference objects.
- Query parameters that control filtering, sorting, and pagination.
- Authentication headers and tokens.
- Error messages that reveal internal detail.
- Documentation that describes the whole API.

An attacker begins by mapping this surface through API discovery and endpoint enumeration, which are covered in [[API-Discovery]] and [[Endpoint-Enumeration]].

### 3.2 Root cause of most API failures

The single most common root cause is misplaced trust. The server assumes that a client will behave as documented. Attackers do not follow the documentation. They change identifiers, add unexpected fields, repeat requests, and call functions out of order.

The OWASP API Security Top 10 2023 organises the ten most serious API risks. The release is important and verified. The list is: API1 Broken Object Level Authorization, API2 Broken Authentication, API3 Broken Object Property Level Authorization, API4 Unrestricted Resource Consumption, API5 Broken Function Level Authorization, API6 Unrestricted Access to Sensitive Business Flows, API7 Server Side Request Forgery, API8 Security Misconfiguration, API9 Improper Inventory Management, and API10 Unsafe Consumption of APIs. The overview note [[OWASP-API-Security-Top-10-2023-Overview]] explains the list. The ten dedicated notes in this chapter explain each risk.

> [!warning]+ Common mistake
>
> A frequent mistake is to treat the API documentation as a security boundary. Documentation describes honest use. An attacker sends dishonest use. Every documented rule must be enforced again in code on the server, on every request, before any data is returned or changed.

### 3.3 Impact

A successful API attack can expose private data, modify records, perform actions as another user, exhaust resources, or bypass business rules. Because APIs often connect directly to databases and internal services, an API flaw can have a wider impact than a flaw in a visual page. An API endpoint may return an entire table of customer records in one call.

### 3.4 Detection and prevention

Detection starts with logging. Every request should produce a structured log entry that records the caller, the endpoint, the decision, and the outcome. The note [[API-Logging]] explains the fields to capture.

Prevention follows a simple rule. Never trust client input. Enforce authentication, authorization, validation, and limits on the server for every request. Use the checklist below as a starting point.

1. Require TLS for all traffic and reject plaintext.
2. Authenticate every request except a small explicit public list.
3. Authorize every object, function, and property access.
4. Validate every input against a strict schema.
5. Filter every response to remove private fields.
6. Limit request size, rate, and resource use.
7. Return generic errors and log details privately.
8. Keep an inventory of every version and endpoint.

## 4. Practical implementation

This section shows how the concepts appear in real frameworks. All examples target localhost only. Output shown next to commands is illustrative unless captured from a live run.

### 4.1 A minimal FastAPI service

FastAPI is a Python web framework that builds APIs and validates input with type hints. Install it in a local virtual environment.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn
```

These commands create an isolated Python environment, activate it on Windows, and install FastAPI with the Uvicorn server. FastAPI generates validation from Python type hints. Uvicorn serves the application over HTTP. A common error is running the activate script in the wrong shell. On Linux use `source .venv/bin/activate`.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id, "name": "lamp", "price": 12.5}

@app.post("/items")
def create_item(item: Item):
    return item
```

This code defines two endpoints. The GET endpoint reads an item by an integer identifier. FastAPI converts the path segment to an integer and rejects non-numeric values automatically. The POST endpoint accepts a JSON body that must match the `Item` model. If a field is missing or has the wrong type, FastAPI returns a validation error before the function runs. The security benefit is that malformed data never reaches business logic.

Run the service locally and test it.

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
curl http://127.0.0.1:8000/items/42
curl -X POST http://127.0.0.1:8000/items -H "Content-Type: application/json" -d "{\"name\":\"lamp\",\"price\":12.5}"
```

The first command binds the server to the loopback address only, so it is not reachable from other machines. The two curl commands read an item and create an item. Illustrative response to the GET request is `{"item_id":42,"name":"lamp","price":12.5}`. This output is not captured evidence. It follows directly from the code.

### 4.2 The same idea in Express.js

Express.js is a minimal Node.js web framework. It does not validate input by default. A developer must add a validation library such as `zod`.

```javascript
const express = require('express');
const { z } = require('zod');

const app = express();
app.use(express.json());

const ItemSchema = z.object({
  name: z.string().min(1),
  price: z.number().positive()
});

app.post('/items', (req, res) => {
  const result = ItemSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ error: 'invalid input' });
  }
  res.status(201).json(result.data);
});

app.listen(3000, '127.0.0.1');
```

This code parses JSON bodies and validates them against a schema. The `safeParse` method returns a success flag instead of throwing. Invalid input produces a generic 400 response. The server listens on the loopback address only. The security lesson is that Express needs an explicit validation step, while FastAPI builds it into the framework. Neither framework provides authorization automatically.

> [!note]+ Framework comparison
>
> FastAPI validates from type hints with minimal extra code. Express.js requires an explicit schema library and a check in each handler. Django REST Framework provides serializers that validate and filter at the same time. The correct choice depends on the team, but every option requires the developer to add authorization and response filtering.

### 4.3 A minimal Django REST Framework view

Django REST Framework (DRF) is a toolkit for building web APIs with Django. Serializers validate input and control output fields.

```python
from rest_framework import serializers
from rest_framework.decorators import api_view
from rest_framework.response import Response

class ItemSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=100)
    price = serializers.FloatField(min_value=0)

@api_view(['POST'])
def create_item(request):
    serializer = ItemSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)
    return Response(serializer.validated_data, status=201)
```

This code defines a serializer with two fields and a POST view. The `is_valid` call checks the incoming data against the field rules. Invalid data raises a response with field errors. The `validated_data` dictionary contains only allowed fields, so unexpected client fields are dropped. This behaviour prevents mass assignment.

## 5. Advanced topics

### 5.1 APIs in distributed systems

A single user action may trigger a chain of API calls across many services. A payment may call an order service, a ledger service, and a notification service. Each hop adds latency, a new trust boundary, and a new place where authorization can fail. Distributed tracing, covered in [[Distributed-Tracing]], records the path of a request through these services so that failures can be investigated.

Service meshes, covered in [[Service-Meshes]], move common controls such as mutual TLS and observability out of application code and into a dedicated infrastructure layer. The benefit is consistency. The risk is complexity and a new component to secure.

### 5.2 API gateways and inventory

An API gateway is a single entry point that sits in front of many services. It can enforce rate limits, authentication, and routing. The note [[API-Gateways]] explains the model. A gateway is not a complete defence. A vulnerability in an internal service is still exploitable if the attacker can reach it through an allowed route.

Inventory management matters because old API versions often remain deployed. An attacker looks for a forgotten staging endpoint with weaker controls. The note [[API-Versioning-Risks]] and [[API-Inventory-and-Shadow-APIs]] explain how retired versions become attack paths.

### 5.3 Secure development lifecycle

API security works best when it is part of the development lifecycle rather than a final review.

1. Define a strict schema before writing code. The OpenAPI Specification is a common choice, covered in [[OpenAPI-Specifications]].
2. Generate validation and documentation from the schema so that they cannot drift.
3. Add authorization tests for every endpoint and every object identifier.
4. Run automated schema and fuzz tests in the build pipeline.
5. Monitor production traffic for unusual patterns and update the schema as the API evolves.

The note [[API-Security-Automation]] describes the tooling in detail.

### 5.4 Trade-offs and limitations

Strict schemas reduce flexibility. Clients may want to send new fields without a server release. A tolerant reader can accept unknown fields, but this choice reopens mass assignment. A safe compromise is to ignore unknown fields for writes while logging them for review.

Stateless APIs scale well but make revocation harder. A stolen token stays valid until it expires. Short token lifetimes and refresh tokens reduce the window. The notes [[Access-and-Refresh-Tokens]] and [[Token-Revocation-and-Rotation]] in the authentication chapter explain the pattern.

> [!important]+ Key takeaway
>
> An API is a contract between programs, but the contract is not a defence. Security comes from enforcing the contract on the server for every request. Authentication proves who calls. Authorization decides what they may do. Validation and output filtering protect data. Limits protect availability. Logs make abuse visible. Each of these topics has a dedicated note in this chapter.

## 6. Summary

An application programming interface defines how programs communicate. Web APIs expose operations over HTTP and move structured data such as JSON or XML. The request passes through transport, gateway, authentication, authorization, validation, business logic, and serialization before a response returns. Each stage is a trust boundary. Most API failures come from trusting client input. The defences are TLS, authentication, object and function authorization, strict validation, response filtering, resource limits, and complete logging. Frameworks such as FastAPI, Django REST Framework, and Express.js provide different levels of built-in validation, but none provide authorization by default. The rest of this chapter examines each control in depth.

## References

- [Web API guidelines - Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) - Microsoft. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [FastAPI documentation](https://fastapi.tiangolo.com/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework documentation](https://www.django-rest-framework.org/) - Django Software Foundation. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Zod documentation](https://zod.dev/) - Zod project. Accessed 2026-11-26.
