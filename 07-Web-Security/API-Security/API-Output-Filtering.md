---
title: API Output Filtering
aliases:
  - Response Filtering
  - API Response Sanitization
tags:
  - web-security
  - api
  - data-exposure
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Output Filtering

> [!info]+ Key idea
>
> API output filtering controls which fields leave the server. An internal object often holds secrets, internal identifiers, and other users' data that a client must never see. Build every response from an explicit allowlist of fields. Returning a database model directly is one of the most common causes of data leakage in APIs.

## 1. Fundamentals: why output needs filtering

An API handler works with internal objects. A user record may contain a password hash, an email address, a role, an internal identifier, and a creation timestamp. A public profile response should contain only a name and perhaps a display picture. If the handler returns the whole object, the extra fields leak.

Output filtering is the decision about which fields are safe to expose. It is the mirror of input validation. Validation controls what enters the server. Filtering controls what leaves. Both are trust boundaries.

The risk is larger in APIs than in rendered pages. A page template usually selects a few values. An API serializer may be configured with a wildcard that includes every field. A single careless serializer can expose every column of a table on every endpoint.

> [!note]+ Terminology
>
> Output filtering selects fields for a response. An allowlist names the fields that are permitted. A response model or serializer declares the output shape. Over-exposure means returning more data than the client needs. Data minimisation means collecting and returning only what is necessary. A field is a single named value in an object.

### 1.1 Common leaks

Fields that are often exposed by mistake include:

- Password hashes and salt values.
- Authentication tokens and API keys.
- Internal database identifiers and foreign keys.
- Role and permission flags.
- Email addresses and phone numbers.
- Data belonging to another user or tenant.
- Debug information and stack traces.

The note [[Information-Disclosure]] in the common vulnerabilities chapter explains the general problem. The API-specific category is covered in [[API3-2023-Broken-Object-Property-Level-Authorization]], which includes excessive data exposure.

### 1.2 Filtering is not encoding

Output filtering removes fields. Output encoding changes how a value is written so that it is safe in a context such as HTML. A field may be safe to include as JSON but unsafe if a browser inserts it into a page. The note [[Context-Sensitive-Output-Encoding]] explains encoding. Filtering and encoding solve different problems and both are needed.

## 2. Architecture and technical internals

### 2.1 Where filtering happens

```mermaid
flowchart TD
  A["Handler builds internal object"] --> B["Select fields through allowlist"]
  B --> C["Check field-level permissions"]
  C --> D["Serialize to JSON or XML"]
  D --> E["Set cache and content headers"]
  E --> F["Response returns"]
```

The figure shows that field selection happens before serialization. A common error is to serialise first and then try to remove fields from the text. That is fragile because escaping and nesting make text manipulation unreliable. Select fields on the object, then serialise.

### 2.2 Separate schemas for read and write

A single model used for both input and output is a frequent source of leaks. A create model may accept fields that a response model should never return. Use separate schemas.

| Schema | Purpose | Typical fields |
|---|---|---|
| Create | Accept input for a new object | name, email |
| Update | Accept changes | name |
| Public response | Return to ordinary clients | id, name, displayName |
| Admin response | Return to privileged clients | id, name, email, role, status |

The admin response is a different shape for a different audience. Authorization decides which response model is used. The note [[API-Property-Level-Authorization]] explains field-level decisions.

### 2.3 Serializers and response models

Django REST Framework serializers declare fields explicitly. FastAPI response models filter output with Pydantic. Express.js needs an explicit mapping function or a schema library, because it does not provide response models by default. In every framework the developer must verify that unknown properties are dropped.

A useful test is to add a secret field to the internal object and confirm that it does not appear in the response. If it does, the serializer is too permissive.

### 2.4 Collection responses

List endpoints repeat the same filtering decision for every item. A serializer applied to a list filters each element. A common error is to filter detail responses but return raw objects from list queries. Test both. Pagination metadata, covered in [[Pagination-Filtering-Sorting]], must also be checked for sensitive totals.

## 3. Security analysis

### 3.1 Attack surface

The output surface includes:

- Every field of every object returned by every endpoint.
- List and detail endpoints separately.
- Nested objects and related resources.
- Error responses and validation messages.
- Debug endpoints and documentation.
- Cached responses that may hold older, unfiltered data.

An attacker reads a response and looks for unexpected fields. A field that reveals an internal identifier can be used in another attack. A leaked email address can feed phishing.

### 3.2 Root causes

Output failures come from four causes.

1. A serializer uses a wildcard such as `fields = '__all__'`.
2. A handler returns a raw database model.
3. A field is filtered in one endpoint but not in another.
4. An older API version keeps a permissive serializer.

The fixes are explicit field allowlists, response models, consistent reuse of one serializer per object, and applying fixes to every version.

> [!warning]+ Common mistake
>
> A frequent mistake is to filter fields in the browser client and assume the data is hidden. If a field is present in the API response, an attacker can read it with a script or a command-line tool regardless of what the interface displays. Filtering must happen on the server.

### 3.3 Impact

Excessive output exposes private data, secrets, and internal structure. A leaked token can be replayed. A leaked password hash enables offline cracking. A leaked internal identifier can help an attacker call hidden endpoints. The impact is often a compliance issue as well as a security issue.

### 3.4 Detection and prevention

Detection includes scanning responses for sensitive field names, checking that responses match the OpenAPI schema, and reviewing serializers for wildcards. Prevention follows these steps.

1. Define an explicit allowlist for every response.
2. Never return a raw database model.
3. Use separate schemas for create, update, and read.
4. Apply field-level authorization to sensitive fields.
5. Filter list and detail endpoints with the same rules.
6. Redact secrets in logs and errors.
7. Test output against the documented schema, as described in [[API-Schema-Testing]].

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure output in FastAPI and the secure version

```python
# INSECURE: raw object returned with all fields
@app.get('/users/{user_id}')
def get_user(user_id: int):
    return fetch_user_row(user_id)
```

If `fetch_user_row` returns a database row with `password_hash`, `email`, and `role`, all of them are exposed. The secure version uses a response model.

```python
# SECURE: explicit response model filters fields
from pydantic import BaseModel

class PublicUser(BaseModel):
    id: int
    name: str
    display_name: str

@app.get('/users/{user_id}', response_model=PublicUser)
def get_user_secure(user_id: int, user=Depends(require_user)):
    row = fetch_user_row(user_id)
    if row is None or row.id != user.id:
        raise HTTPException(status_code=404, detail='not found')
    return row
```

FastAPI builds the response from `PublicUser`, so fields not declared there are dropped. The handler also checks ownership. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. Illustrative response is `{"id":42,"name":"alice","display_name":"Al"}`. This output is not captured evidence.

### 4.2 Django REST Framework serializer with an allowlist

```python
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'name', 'display_name']  # never '__all__'
        read_only_fields = fields
```

This serializer declares three fields and marks all of them read-only. An insecure alternative uses `fields = '__all__'`, which exposes every column including `password_hash` and `is_superuser`. A common error is to add a field for debugging and forget to remove it.

### 4.3 Express.js explicit response mapping

```javascript
app.get('/users/:id', requireUser, async (req, res) => {
  const row = await fetchUserRow(req.params.id);
  if (!row || row.ownerId !== req.user.id) {
    return res.status(404).json({ error: 'not found' });
  }
  // SECURE: build response from an allowlist
  res.json({ id: row.id, name: row.name, displayName: row.displayName });
});
```

An insecure alternative is `res.json(row)`, which leaks every property. The secure version constructs a new object from three fields. Install with `npm install express`. Illustrative response is `{"id":42,"name":"alice","displayName":"Al"}`. This output is not captured evidence.

### 4.4 Checking a response for unexpected fields

```python
import requests

resp = requests.get('http://127.0.0.1:8000/users/42', timeout=5)
fields = set(resp.json().keys())
unexpected = fields - {'id', 'name', 'display_name'}
print('unexpected:', sorted(unexpected))
```

This script calls the local service and reports any field outside the expected set. An empty result is the desired outcome. Install with `pip install requests`. This output is not captured evidence. A production version should fail a build when unexpected fields appear.

## 5. Advanced topics

### 5.1 Field-level authorization

Some fields are visible only to certain callers. A user may see their own email but not another user's. An administrator may see a status field that ordinary users cannot. The response model can be chosen dynamically based on the verified role. The note [[API-Property-Level-Authorization]] explains the policy.

### 5.2 Output filtering in GraphQL

GraphQL returns only requested fields, but a resolver can still expose a field that the caller should not see. Field-level authorization must run in each resolver. Introspection, covered in [[GraphQL-Introspection]], can reveal field names even if data is denied. Disable or restrict introspection in production.

### 5.3 Caching and stale responses

A response that was filtered correctly may be cached before a control was added. A shared cache may also serve a response intended for one user to another if `Vary` and `Cache-Control` are wrong. The note [[HTTP-Caching-and-Conditional-Requests]] explains caching. After a filtering fix, invalidate caches and confirm that old responses are gone.

### 5.4 Research and current practice

Studies of API data exposure show that excessive fields are common even when authorization is correct. Developers often reuse an internal model for convenience. Automated schema testing compares response fields with the documented schema and finds extras. The note [[API-Schema-Testing]] explains the technique. OWASP lists excessive data exposure under API3 in the API Security Top 10 2023.

> [!important]+ Key takeaway
>
> Build every response from an explicit allowlist of fields. Never return a raw database model. Use separate schemas for create, update, and read. Apply field-level authorization for sensitive fields. Filter list and detail endpoints consistently, and check every version. A field that appears in the response is public, no matter what the interface displays.

## 6. Summary

API output filtering controls which fields leave the server. Internal objects often contain secrets and private data that clients must never see. Explicit allowlists, response models, and separate read and write schemas are the core controls. Express.js needs manual mapping, while FastAPI and Django REST Framework provide model-based filtering. List endpoints, older versions, and cached responses need the same attention. Output filtering is distinct from output encoding and from authorization.

## 7. Reviewing serializers in a codebase

A practical review starts by listing every serializer, response model, and mapping function. Mark each one that uses a wildcard or returns a whole object. For each, write down the fields that a client should see and compare that list with the code. Any extra field is a finding.

Next, trace each list endpoint to confirm it uses the same filter as the detail endpoint. Then check that every version uses the corrected filter. Finally, add a regression test that injects a sentinel field into the internal object and asserts that it does not appear in the response. This test catches future changes that accidentally widen the output.

## 7. Extended analysis: auditing response shapes

An audit of response shapes is a systematic comparison between what an object contains and what each endpoint returns. The internal object is the source of truth for the data the application holds. The response model is the source of truth for what the client may see. Any field in the first that is not deliberately excluded from the second is a potential leak.

Begin by listing every model that reaches a serializer. A database model often contains columns that were added for internal reasons. A column such as `last_login_ip`, `password_hash`, or `is_superuser` may be present on the object even if no endpoint intends to expose it. A wildcard serializer includes all of them. An explicit allowlist excludes everything not named.

The second step is to compare endpoints that return the same object. A detail endpoint, a list endpoint, a search endpoint, and an export endpoint may each have their own serializer. A field removed from one but not the others creates an inconsistency. Attackers look for the endpoint with the widest response. A single shared serializer, selected by role if needed, removes the inconsistency. The note [[API-Property-Level-Authorization]] explains how role-based shapes work.

The third step is to check nested objects. A response may include a related object with its own fields. A user response that embeds a team object may expose team members that the caller should not see. Apply the same allowlist discipline at every level of nesting. A common error is filtering the top level and returning a raw related object.

```python
class SafeUser(BaseModel):
    id: int
    name: str

class SafeTeam(BaseModel):
    id: int
    display_name: str

class SafeMembership(BaseModel):
    user: SafeUser
    team: SafeTeam
```

This nested model filters both levels. An insecure alternative annotates the outer model with a raw dictionary, which lets nested fields pass through. Install FastAPI and Pydantic locally. Illustrative response is a JSON object with two nested objects, each containing only declared fields. This output is not captured evidence.

> [!warning]+ Common audit finding
>
> A frequent finding is a debug endpoint that returns raw objects. It may be intended for internal use but remains reachable in production. Remove the endpoint or protect it with the same authentication and filtering as the rest of the API. The note [[API-Inventory-and-Shadow-APIs]] explains how such endpoints are discovered.

The fourth step is automated verification. A test reads the documented response schema, calls every endpoint, and compares the set of returned field names with the schema. Any extra field is a finding. A second test injects a sentinel field into the internal object and asserts that it does not appear. The note [[API-Schema-Testing]] explains the technique. Running these tests in the build prevents a new field from widening the response silently.

Logs deserve a final check. A serializer may be correct while logging code writes the whole object. A log with a password hash is a leak even if the API response is clean. The note [[API-Logging]] explains redaction. A review is complete only when responses, logs, and error messages all apply the same field discipline.

## 8. Final considerations

Output filtering is easy to add and easy to lose. A field added to a model during a feature change will appear in responses if the serializer uses a wildcard. A code review should treat any new model field as a security decision. Ask who may read it and who may write it, then update the serializers and input models accordingly. The note [[API-Property-Level-Authorization]] explains the policy.

A second consideration is third-party libraries. A serialization library may include extra metadata, type information, or debug fields. Review the output of the library with a real object before assuming it is minimal. A test that asserts an exact set of field names catches unexpected additions.

The final principle is to treat every byte that leaves the server as public. If a field should not be public, it must not be in the response. Browser-side hiding is not a control. Caching, logs, and error messages are part of the output surface and need the same discipline as the main response body.

## Closing analysis

Output filtering is the last server-side control before data reaches a client. Its job is to ensure that the response contains only the fields the caller is allowed to see. An explicit allowlist is the reliable mechanism. A raw object return is the reliable failure. A test that injects a sentinel field and checks that it does not appear is the simplest verification.

The review should extend beyond the main response. Logs, error messages, exports, and cached responses are all output surfaces. A secret omitted from the JSON body but written to a log is still exposed. A field hidden in the interface but present in a CSV export is still public. Apply the same field discipline everywhere.

A final principle is that filtering is not authorization. A field can be safe to expose and still be unauthorized for this caller. Role-based response models, covered in [[API-Property-Level-Authorization]], handle that decision. Keep the two controls separate in code and in tests so that a failure in one does not hide a failure in the other.

## Final deep dive: verifying field policies at scale

A small API can be reviewed by reading each serializer. A large API cannot. A team with dozens of endpoints needs an automated way to compare responses with intended field policies. The OpenAPI document, covered in [[OpenAPI-Specifications]], supplies the declared response schema. A test reads that schema, calls every documented endpoint with a valid identity, and compares the set of returned keys with the declared set. Any extra key is a finding.

The test must use more than one identity. A role-based serializer may return extra fields to an administrator, which is correct. The same response to a normal user is a finding. Run the test with at least two accounts and record the expected field set for each. A third case uses an object owned by another user and checks that the response is a denial rather than a filtered object.

Nested objects need a recursive check. A top-level response may declare only safe fields while an embedded object exposes everything. A comparison function should walk the response tree and check each level against a schema. A common error is checking only the first level, which leaves nested leakage invisible. The note [[JSON-and-XML]] explains the structural differences that a walker must handle.

A second test injects sentinel values. A sentinel is a field added to the internal object with a distinctive value. If the value appears anywhere in the response, the filter has failed. This test is stronger than comparing field names because it detects fields that are renamed or moved during serialization. Run it for each response model in the application.

Caching deserves a separate check. A response that was filtered correctly may be cached with a key that ignores identity. A second user can then receive the first user's response. Send a request as one user, then the same request as another, and compare. If they match, inspect the `Cache-Control` and `Vary` headers. The note [[HTTP-Caching-and-Conditional-Requests]] explains the rules.

Logs are part of the output surface. A serializer that omits a field is not useful if the logging middleware writes the whole object. Scan a sample of log entries for sensitive field names. A secret in a log is as exposed as a secret in a response. The note [[API-Logging]] explains redaction.

> [!important]+ Verification standard
>
> Output filtering is verified only when every endpoint, role, nested object, cached response, and log entry has been checked. A test that covers the detail endpoint alone is incomplete.

## References

- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/2023/en/3-broken-object-property-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Data Validation Cheat Sheet on excessive exposure](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [FastAPI response model documentation](https://fastapi.tiangolo.com/tutorial/response-model/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) - Django Software Foundation. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [OWASP Information Disclosure guidance](https://owasp.org/www-community/attacks/Information_exposure) - OWASP. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) - OpenAPI Initiative. Accessed 2026-11-26.
- [Mozilla: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching) - Mozilla. Accessed 2026-11-26.
