---
title: API Input Validation
aliases:
  - REST API Input Validation
tags:
  - web-security
  - api
  - validation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Input Validation

> [!info]+ Key idea
>
> API input validation checks every value that comes from a client before the application uses it. It rejects wrong types, out-of-range values, unexpected fields, and malformed documents. Validation narrows the input that reaches business logic and databases, but it does not replace parameterised queries, authorization, or output encoding. It is one layer in a defence-in-depth strategy.

## 1. Fundamentals: validating untrusted input

An API receives data through paths, query strings, headers, and bodies. All of it is untrusted. The client may be honest, buggy, or malicious. Validation asks whether the data matches the rules the application expects. A request that fails validation is rejected early with a generic error.

Validation should be strict and specific. A rule such as "the page size is an integer between 1 and 100" is useful. A rule such as "the input is a string" is weak. The more precise the rule, the less room an attacker has.

Validation differs from sanitization. Validation checks and rejects. Sanitization changes the value to make it safe, such as stripping markup. Rejection is usually safer because modified input can hide attacks. Where sanitization is needed, use a maintained library.

> [!note]+ Terminology
>
> Validation is the check that data matches expected rules. Sanitization modifies data to make it safe. Allowlisting permits only known-good values. Denylisting blocks known-bad values and is weaker. A schema is a formal description of valid data. Canonicalization converts data to a standard form before validation. Type coercion converts a value from one type to another.

### 1.1 Where validation belongs

Validation belongs at the trust boundary, which is the point where untrusted data enters the server. In practice this means middleware or framework mechanisms that run before handlers. A handler that validates its own inputs is easy to forget on new endpoints. The note [[Request-Validation-and-Response-Serialization]] explains the full pipeline.

Validation also belongs in deeper layers. A database constraint is the last defence against invalid data. A gateway may perform a coarse check on size. Each layer assumes the previous one failed.

### 1.2 What validation can and cannot stop

Validation stops malformed types, extreme values, unknown fields, and invalid formats. It reduces the chance that a payload reaches a database query or a command. It does not stop a valid-looking value that is unauthorized. For example, an integer order identifier is valid but may belong to another user. Authorization, covered in [[REST-API-Authorization]], handles that.

Validation also does not make output safe. A value that is valid on input may still need context-specific encoding when returned to a browser. The note [[API-Output-Filtering]] explains response controls.

## 2. Architecture and technical internals

### 2.1 Validation stages

```mermaid
flowchart TD
  A["Request arrives"] --> B["Check content type and size"]
  B --> C["Parse document safely"]
  C --> D["Validate structure against schema"]
  D --> E["Validate types and ranges"]
  E --> F["Validate business rules"]
  F --> G["Attach typed values"]
  G --> H["Handler and authorization"]
```

The figure shows that validation is a sequence. Each stage has a distinct purpose. A common error is to skip the structure stage and read fields from a raw dictionary. That lets an attacker add fields that no rule covers.

### 2.2 Rules by input location

| Location | Typical risk | Main validation rule |
|---|---|---|
| Path parameter | Enumeration and injection | Strict type and allowlist of formats |
| Query parameter | Oversized results and filtering abuse | Range limits and enumerated values |
| Header | Spoofed identity or injection | Expected scheme and bounded length |
| Body | Malformed data and mass assignment | Strict schema with unknown fields rejected |
| Cookie | Session and CSRF issues | Framework-managed validation |

Path identifiers deserve special care. A numeric identifier should be converted with a strict type check. A string identifier should match a fixed pattern. An identifier that is later used in a database query must still use a parameter, because validation does not replace parameterisation. The note [[SQL-Injection]] explains the attack.

### 2.3 Strict schemas and unknown fields

A strict schema rejects fields that are not declared. This prevents an attacker from adding a field such as `is_admin` or `balance`. A permissive schema may pass the field through to a database model. The note [[API-Mass-Assignment]] explains the consequence.

Different frameworks have different defaults. FastAPI with Pydantic can be configured with `extra='forbid'`. Django REST Framework serializers read only declared fields. Express.js with Zod uses `.strict()`. The developer must know the default and choose deliberately.

### 2.4 Validation error handling

A validation error should be generic to the client and detailed in private logs. A response that lists every schema rule helps an attacker map the API. A useful pattern is a short error code such as `invalid_input` with a field name, without internal detail. The note [[API-Error-Handling]] explains the balance.

## 3. Security analysis

### 3.1 Attack surface

The validation surface includes every field from every source.

- Numeric fields that accept strings or extreme values.
- Arrays with no length limit.
- Nested objects with no depth limit.
- Fields that are valid in type but forbidden for the caller.
- Content types that select a permissive parser.
- Duplicate keys that different parsers resolve differently.

An attacker probes with boundary values, wrong types, extra fields, and deeply nested structures. The note [[API-Fuzzing]] explains automated probing in a lab.

### 3.2 Root causes

Validation failures come from four causes.

1. The handler reads raw data instead of validated objects.
2. The schema is permissive about unknown fields.
3. Type coercion accepts values the developer did not expect.
4. Validation happens after expensive work, so the damage is done.

The fixes are strict schemas, central validation before handlers, explicit coercion rules, and early rejection.

> [!warning]+ Common mistake
>
> A frequent mistake is to validate only the body and ignore query parameters. An attacker can send a huge `limit` in the query string and exhaust memory. Validate every source, not just the JSON body. The note [[Pagination-Filtering-Sorting]] covers query limits.

### 3.3 Impact

Weak validation enables injection, resource exhaustion, mass assignment, and business logic abuse. A single unbounded array can cause a query with thousands of elements. A single unvalidated string can reach a command or a template. The note [[API4-2023-Unrestricted-Resource-Consumption]] covers resource attacks.

### 3.4 Detection and prevention

Detection includes logging validation failures, alerting on repeated malformed requests, and monitoring field names that are not in the schema. Prevention follows these steps.

1. Define a strict schema for every endpoint and every input source.
2. Cap document size, nesting depth, and array length.
3. Reject unknown fields where practical.
4. Validate before expensive work.
5. Use parameterised queries for all database values.
6. Return generic errors and log details privately.
7. Test validation with the tools in [[API-Input-Validation-Testing]].

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure validation in Express.js and the secure version

```javascript
// INSECURE: raw body fields used directly
app.post('/transfer', (req, res) => {
  const amount = req.body.amount;      // any type accepted
  const to = req.body.to;              // any value accepted
  res.json(transfer(amount, to));
});
```

This handler accepts any type and any destination. An attacker can send a negative amount, a huge number, or a string. The secure version uses a strict schema and business rules.

```javascript
// SECURE: strict schema and explicit checks
const { z } = require('zod');

const TransferSchema = z.object({
  amount: z.number().positive().max(10000),
  to: z.string().regex(/^acct_[0-9]{8}$/)
}).strict();

app.post('/transfer', requireUser, (req, res) => {
  const parsed = TransferSchema.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: 'invalid input' });
  if (parsed.data.to === req.user.account) {
    return res.status(400).json({ error: 'invalid destination' });
  }
  res.json(transfer(req.user.id, parsed.data.amount, parsed.data.to));
});
```

The schema restricts amount to a positive number with a maximum, and destination to a fixed pattern. The `.strict()` call rejects unknown fields. A business rule prevents self-transfer. The source account comes from the authenticated user. Install with `npm install express zod`. Illustrative error response is `{"error":"invalid input"}` with status 400. This output is not captured evidence.

### 4.2 FastAPI validation with Pydantic

```python
from pydantic import BaseModel, ConfigDict, Field

class Transfer(BaseModel):
    model_config = ConfigDict(extra='forbid')
    amount: float = Field(gt=0, le=10000)
    to: str = Field(pattern=r'^acct_[0-9]{8}$')

@app.post('/transfer')
def transfer_endpoint(data: Transfer, user=Depends(require_user)):
    if data.to == user.account:
        raise HTTPException(status_code=400, detail='invalid destination')
    return do_transfer(user.id, data.amount, data.to)
```

Pydantic validates the body before the handler runs. The `extra='forbid'` setting rejects unknown fields. The `pattern` constraint restricts the destination. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. A common error is to forget that FastAPI may coerce numeric strings by default in some versions. Review coercion behaviour and enable strict mode where available.

### 4.3 Django REST Framework field validation

```python
from rest_framework import serializers

class TransferSerializer(serializers.Serializer):
    amount = serializers.DecimalField(max_digits=8, decimal_places=2, min_value=0.01, max_value=10000)
    to = serializers.RegexField(r'^acct_[0-9]{8}$', max_length=12)

    def validate(self, attrs):
        request = self.context['request']
        if attrs['to'] == request.user.account:
            raise serializers.ValidationError('invalid destination')
        return attrs
```

This serializer validates field types and ranges and adds a cross-field business rule. An insecure alternative accepts a plain dictionary. A common error is to use `min_value=0`, which permits a zero transfer. Choose bounds that match the business rule exactly.

## 5. Advanced topics

### 5.1 Canonicalization before validation

Canonicalization converts input to a standard form before checking. For example, Unicode characters can be normalised so that visually identical strings compare equal. Without canonicalization, an attacker can bypass a filter using an alternate encoding. The note [[JSON-and-XML]] explains encoding differences. Use a maintained normalisation library rather than hand-written rules.

### 5.2 Validation in GraphQL

GraphQL validates documents against the schema but does not validate business values. Resolvers must check values and authorize fields. Variables help prevent injection. The note [[GraphQL-Input-Validation-and-Errors]] explains the model. A deeply nested valid document can still be expensive, so depth limits are separate from validation.

### 5.3 Schema-driven validation

A single schema can drive validation, documentation, and testing. OpenAPI, covered in [[OpenAPI-Specifications]], is a common choice. Generating validators from the schema reduces drift. The risk is that generated validators may be permissive by default. Review the generated behaviour.

### 5.4 Research and current practice

Research on API validation highlights type coercion surprises, duplicate keys, and the gap between documented and enforced schemas. Automated fuzzing sends extreme values and checks for unexpected responses. The note [[API-Schema-Testing]] explains how to compare a specification with behaviour. OWASP publishes an Input Validation Cheat Sheet as a primary reference.

> [!important]+ Key takeaway
>
> Validate every input from every source before business logic runs. Use strict schemas with exact types, bounded ranges, and rejected unknown fields. Validate before expensive work. Validation does not replace parameterised queries, authorization, or output encoding. Return generic errors and test validation with automated fuzzing.

## 6. Summary

API input validation checks all client-controlled data against precise rules at the trust boundary. It rejects wrong types, extreme values, unknown fields, and malformed documents. Strict schemas are safer than permissive ones. Express.js with Zod, FastAPI with Pydantic, and Django REST Framework serializers provide the mechanisms, but their defaults differ. Validation reduces injection and resource risks but does not replace authorization, parameterised queries, or output controls.

## 7. Building a validation test matrix

A practical matrix lists each field in each endpoint with a set of test values. Include a missing value, a null value, a wrong type, a minimum and maximum valid value, a value just outside the range, an unexpected field, and an extreme length. Run the matrix against a local service and record the status code and response body. Every invalid case should return a generic 400 or 422 without executing the operation.

Pay special attention to fields that control scope. A tenant identifier, a role, a price, or an account identifier deserves a test that tries a valid-looking but unauthorized value. Such a value passes validation and must be stopped by authorization. This distinction is the most useful lesson in validation testing.

## 7. Extended analysis: validation across languages

Validation looks different in each framework, but the principles are identical. A useful comparison helps a developer move between services written in different languages. The table below summarises the common tools and the settings that matter.

| Language and framework | Validation tool | Strict unknown fields | Range constraints |
|---|---|---|---|
| Python, FastAPI | Pydantic models | `model_config = ConfigDict(extra='forbid')` | `Field(ge, le, min_length, max_length)` |
| Python, Django REST Framework | Serializers | Declared fields only | Field options such as `min_value` |
| JavaScript, Express.js | Zod or Joi | `.strict()` | `.min()`, `.max()`, `.regex()` |
| Java, Spring | Bean Validation | DTO with explicit fields | Annotations such as `@Min` |
| C#, ASP.NET | Data annotations | Explicit DTO properties | Range and regular expression attributes |

A common mistake is assuming that the framework validates automatically. Express.js parses JSON but does not validate it. Django serializers validate only declared fields, so a field omitted from the serializer cannot be validated or bound. FastAPI validates declared model fields but may coerce types depending on configuration. A developer must read the behaviour of the installed version, not rely on memory.

Coercion deserves special attention. A framework that accepts the string `"42"` for an integer field may be convenient, but it can hide an attacker's intent. A strict mode rejects it. An attacker who sends an array where a scalar is expected may reach a branch that the developer did not anticipate. Strict modes reduce the space of accepted inputs. The note [[Type-Confusion]] explains the underlying problem.

Validation must also cover parameter locations beyond the body. A path parameter that will be used in a database query needs a numeric type check. A query parameter that controls page size needs a range check. A header that selects a format needs an enumeration check. The note [[Pagination-Filtering-Sorting]] explains why query parameters are security controls. A single body schema does not cover these sources.

```mermaid
flowchart LR
  A["Path"] --> D["Schema per source"]
  B["Query"] --> D
  C["Header and body"] --> D
  D --> E["Typed object"]
  E --> F["Handler"]
```

The figure shows that every source feeds a schema before the handler. A common error is a middleware that validates only the JSON body. An attacker then sends a hostile query parameter that reaches the handler unchanged. A review should list each source and point to its rule.

Error handling closes the loop. A validation failure returns a short code and a private log entry. A response that echoes the rejected value may reflect a token or a password. A response that lists every validation rule maps the schema for an attacker. The note [[API-Error-Handling]] explains the balance. A useful test sends a value containing a secret and confirms that it does not appear in the response.

## 8. Final considerations

Validation rules should be owned by the contract rather than scattered across handlers. A schema in the OpenAPI document, covered in [[OpenAPI-Specifications]], can generate validators in several languages. This reduces the chance that two services interpret the same field differently. A gateway that validates one way and a backend that validates another creates a parser differential, which an attacker can exploit.

A last practical point is observability. A validation layer that silently drops unknown fields hides attack attempts. Log the field name and the endpoint when a field is rejected, but never log the value if it may contain a secret. A sudden rise in unknown-field events may indicate that an attacker is probing for mass assignment. The note [[API-Logging]] explains which fields to record.

Validation is necessary but never sufficient. A value that passes every rule can still be unauthorized, expensive, or unsafe in a downstream context. Keep the other controls in place. The note [[REST-API-Authorization]] covers the decision that validation cannot make.

## Closing analysis

Validation is the first server-side control that untrusted data meets. Its job is narrow but important: reject data that does not match the contract before anything expensive or dangerous happens. A strict schema with bounded types, lengths, and ranges removes a large class of attacks. But it does not authorize the value, and it does not make the value safe in every output context.

A final review asks where each input source is checked. The path, the query string, the headers, and the body all need rules. A body schema alone leaves the other sources unguarded. A good test sends an invalid value through each source and confirms a generic rejection. A second test sends a valid-looking but unauthorized value and confirms that authorization, not validation, stops it.

The operational view completes the picture. Log rejected field names without logging their values. A pattern of unknown fields across many requests may be a probing campaign. Keep the schema under version control and update it in the same change as the code so that documentation and enforcement stay aligned.

## Final deep dive: building a validation test suite

A validation test suite is a set of cases that proves the schema is enforced. The suite is organised by endpoint and by field. For each field, include a valid value, a missing value, a null value, a wrong type, a value below the minimum, a value above the maximum, and a string longer than the limit. Each case has an expected status code. The suite should assert both the code and the absence of the rejected value in the response body.

Unknown fields deserve their own cases. Send a request with an extra field that looks harmless and confirm the configured behaviour. A strict schema rejects it. A permissive schema ignores it. Either policy is acceptable if it is deliberate, but mass assignment protection depends on knowing which one is active. The note [[API-Mass-Assignment]] explains why. A test that sends `is_admin` and then reads the stored object verifies the effective behaviour.

Coercion cases are often overlooked. Send a numeric string where an integer is expected, a boolean-like string where a boolean is expected, and an array where a scalar is expected. A strict mode rejects all three. A permissive mode may accept some. The test records the actual behaviour so that the team can decide whether it is acceptable. The note [[Type-Confusion]] explains the risk.

A second group of cases covers the request envelope. Send a body with an unsupported content type. Send a body larger than the configured limit. Send a deeply nested document. Send a document with duplicate keys. Each should be rejected before business logic runs. The note [[API-Request-Limits]] explains why limits belong early.

The suite should run in the build against a local instance. A new field added to a model without a matching schema change will fail a case. A framework upgrade that changes strictness will fail a case. This feedback loop is more reliable than manual review because it runs on every change. The note [[API-Input-Validation-Testing]] explains how to structure the cases.

A final practice is to log validation failures with the field name but not the value. A field name reveals what an attacker is probing without exposing any secret the client sent. A spike in one field name across many requests is a useful detection signal. The note [[API-Logging]] explains the log schema.

## References

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/2023/en/4-unrestricted-resource-consumption/) - OWASP. 2023. Accessed 2026-11-26.
- [Zod documentation](https://zod.dev/) - Zod project. Accessed 2026-11-26.
- [Pydantic documentation](https://docs.pydantic.dev/) - Pydantic project. Accessed 2026-11-26.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) - Django Software Foundation. Accessed 2026-11-26.
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [JSON Schema specification](https://json-schema.org/specification) - JSON Schema project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Input Validation Testing](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-26.
