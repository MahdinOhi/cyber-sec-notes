---
title: NoSQL Injection
aliases:
  - NoSQLi
  - NoSQL Injection Attack
tags:
  - web-security
  - injection
  - nosql
  - mongodb
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# NoSQL Injection

> [!info]+ Key idea
>
> NoSQL injection happens when untrusted input is placed into a database query document so that it becomes an operator or a command. The database then applies the attacker's logic. The fix is to treat input as values only and to enforce types and schemas at the trust boundary.

## 1. Fundamentals

NoSQL injection is a vulnerability in applications that use non-relational databases. The term NoSQL covers many database families. Document databases such as MongoDB store JSON-like documents. Key-value stores, column stores, and graph databases use other models. Injection is possible in each when a query is built from untrusted input.

[[SQL-Injection]] changes the meaning of a SQL statement. NoSQL injection changes the meaning of a query document or a query expression. The root cause is the same. The application mixes data with instructions. The database follows the instructions it receives.

This note focuses on document databases because they are common in web applications. The same principles apply elsewhere. All examples use a local lab with dummy data.

### 1.1 How a document query differs from SQL

A relational query is text. A document query is often a structure. In MongoDB, a query is a document with field names and values. A driver converts it to a binary format called BSON. The application builds the structure in code. If user input is placed into that structure without care, the user can supply a field name or an operator instead of a plain value.

For example, a login lookup might search for a user by name. If the application builds the query from a request field, an attacker can supply a structured value. That value can turn an equality test into a "not equal" test. The result can include every user in the collection.

### 1.2 Why this is easy to miss

Many developers believe NoSQL databases are immune to injection because they do not use SQL strings. That belief is wrong. The database still parses a query. The query still has a structure that distinguishes operators from data. If the application lets a user control that structure, injection occurs.

### 1.3 A short history

NoSQL databases became popular in the 2000s and 2010s. They offered flexible schemas and horizontal scaling. Early security guidance focused on SQL injection, so many teams assumed the new databases were safer. Researchers later showed that query documents could be abused in the same way. Public demonstrations used login forms that accepted structured input. The lesson was clear: the storage format changes, but the trust boundary does not.

### 1.4 Comparison with SQL injection

The two families are more alike than different.

| Property | SQL injection | NoSQL injection |
|---|---|---|
| Query form | Text statement | Structured document or expression |
| Attacker control | Adds syntax to text | Adds operators to structure |
| Common enabler | String concatenation | Unvalidated structured input |
| Code execution path | Some databases via privileges | JavaScript expressions where enabled |
| Primary fix | Bound parameters | Fixed structure plus typed values |
| Secondary fix | Input validation, least privilege | Schema validation, least privilege |

The table shows that the fixes mirror each other. In both cases the developer keeps the query shape under code control.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not apply these methods to any database you do not own or have written permission to test.

## 2. Technical internals

### 2.1 Operators as code

Document databases provide operators that express comparisons and logic. An equality operator matches a value. A "not equal" operator matches everything else. A greater-than operator matches a range. These operators are code. They belong in the query structure that the developer writes.

If an application copies a request value into the query directly, an attacker can supply an operator object. The driver passes it through. The database interprets it. The application's intended equality test becomes something else.

There is a second form. Some databases support JavaScript expressions in queries. If user input reaches such an expression, the attacker can run script inside the database server. This is far more dangerous than a changed comparison. Modern systems disable this feature by default.

### 2.2 Type confusion

Type confusion is a common path to NoSQL injection. A request parser may accept a value as a string. It may also accept a structured object. If the application does not enforce the type, an attacker sends a structure where the code expects a string. The query builder passes the structure through. The database sees an operator.

A simple defence is to check the type at the trust boundary. A username should be a string. An identifier should be a string of digits. Reject anything else. This is validation, and it is a real control here. It is still not a replacement for building queries safely.

A second form of type confusion involves arrays. A request parser may turn repeated parameter names into an array. A handler that expects a single string receives several values. If that array reaches a query, the database may treat it as a set of alternatives. Validate that every field has exactly the type and shape the application expects.

A third form involves field names. Some query builders accept a map from field name to value. If the attacker controls a field name, they can target a field the developer never intended. Always copy known fields into a new object. Never pass a request body directly as a query.

### 2.3 Request and response flow

The flow of a NoSQL injection resembles SQL injection. The browser sends a request. The framework parses it. The application builds a query document. The driver sends it to the database. The database evaluates it. The application renders the result.

```mermaid
flowchart TD
    A["Browser sends request value"] --> B["Framework parses input"]
    B --> C["Application builds query document"]
    C --> D["Driver sends BSON query"]
    D --> E["Database evaluates operators"]
    E --> F["Rows returned to application"]
    F --> G["Response rendered"]
    C -. "Injection point" .-> H["Attacker value becomes operator"]
    H --> E
```

The injection point sits where the request value enters the query structure. Everything downstream trusts that structure. The fix belongs at that point.

### 2.4 Vulnerable and secure code in Express and Mongoose

Mongoose is a popular object modelling library for MongoDB in Node.js. The example below shows a login lookup in two forms.

```javascript
// Label: deliberately vulnerable Express and Mongoose handler, lab use only.
app.post("/login-vulnerable", async (req, res) => {
  const { username, password } = req.body;
  // Mistake: request values are copied straight into the query document.
  const user = await User.findOne({ username: username, password: password });
  res.json({ found: Boolean(user) });
});

// Label: secure Express and Mongoose handler.
app.post("/login-safe", async (req, res) => {
  const username = String(req.body.username || "");
  const password = String(req.body.password || "");
  if (!/^[A-Za-z0-9_-]{1,64}$/.test(username)) {
    return res.status(400).json({ error: "invalid username" });
  }
  const user = await User.findOne({ username: username }).lean();
  const ok = user ? await verifyPassword(password, user.passwordHash) : false;
  res.json({ found: ok });
});
```

The vulnerable handler passes both values directly. If `username` is a structured object, it can change the query. The secure handler converts values to strings, validates the shape, and uses a password hash check instead of a plain-text comparison. It never lets the request decide the operator.

The helper `verifyPassword` stands for a trusted password hashing library such as bcrypt or Argon2id. Do not implement password hashing yourself. See `04-Cryptography/` for the theory.

Walk through the secure handler line by line. The first two lines coerce values to strings. This removes structured input before any query is built. The regular expression rejects characters that are not needed in a username. The query finds a user by a fixed field name and a validated string value. The password is then verified against a stored hash. At no point does the request decide an operator or a field. This is the complete defence in a few lines.

The vulnerable handler is shorter, but that is not an advantage. It saves a few checks and creates a serious flaw. Security code is often longer than insecure code. The extra lines are the trust boundary.

### 2.5 Python with PyMongo

The same pattern appears in Python.

```python
# Label: deliberately vulnerable PyMongo lookup, lab use only.
def vulnerable_find(username):
    return db.users.find_one({"username": username})

# Label: secure PyMongo lookup with explicit type enforcement.
def secure_find(username):
    if not isinstance(username, str):
        raise ValueError("username must be a string")
    if len(username) > 64 or not username.isalnum():
        raise ValueError("invalid username")
    return db.users.find_one({"username": {"$eq": username}})
```

The secure version enforces the type before the query. It uses the explicit equality operator so the intent is clear. The value itself is a string. An attacker cannot supply a structure.

### 2.6 Django-style document mapping

Some Django applications use a document database alongside a relational one. The rule stays the same. Build queries from typed values. Do not pass request dictionaries into a query builder as query structure. Copy only the fields you need, validate them, and place them as values.

## 3. Security analysis

### 3.1 Root cause

The root cause is treating untrusted input as query structure. The application allows a request value to become an operator, a field name, or an expression. The fix is to keep the structure fixed and the values separate.

### 3.2 Affected component

The affected component is the data access layer and the request parser. A parser that accepts nested structures makes the problem easier to reach. A query builder that accepts a plain object from a request is dangerous. Check every place where a request body is passed to a database call.

### 3.3 Prerequisites

The attacker needs an endpoint that builds a query from request data. The endpoint must accept a structured value or fail to enforce a string type. The response must reveal whether a match was found. Login forms and search endpoints are common examples.

### 3.4 Impact

The impact includes authentication bypass, data disclosure, and data modification. Query operators can return many records. JavaScript expressions can run code in the database process where that feature is enabled. Even without code execution, an attacker can read other users' documents and change fields that should be protected.

A further impact is privilege escalation through field manipulation. If an application copies a returned document into a session, an attacker who can change a role field may gain administrator rights. This is why data from the database should still be treated carefully when it is used in an authorization decision.

A document database often stores data from many tenants. A query that returns too many documents can cross a tenant boundary. The resulting breach can affect unrelated customers. Apply a tenant filter in every query and enforce it in a shared data access layer.

### 3.5 Detection

Static analysis looks for request objects passed directly to database calls. Code review finds missing type checks. Dynamic testing sends a structured value where a string is expected and observes whether the response changes. Defensive monitoring watches for unusual query shapes and for login endpoints that return a user object for many inputs.

> [!note]+ Illustrative result
>
> Any result shown in a lab example is illustrative. It was not captured from a live database.

## 4. Prevention and mitigation

### 4.1 Primary control

Keep query structure fixed. Build the query document in code. Insert request values only as values. Enforce types at the trust boundary. A string field must be a string. A numeric identifier must be a number or a validated digit string.

### 4.2 Schema validation

Use a schema validator to reject unexpected shapes. Validate the whole request body before any database call. Reject unknown fields. This also helps against mass assignment, where an attacker sets fields such as `role` that the client should not control.

### 4.3 Database configuration

Disable server-side JavaScript execution where the database supports it. Use a database account with limited rights. Restrict which collections the application can read and write. Apply network controls so the database is not reachable from untrusted networks.

### 4.4 Secondary controls

- Return generic errors to users.
- Log failed validation attempts.
- Rate limit authentication endpoints.
- Monitor query shapes for unexpected operators.
- Keep drivers and libraries patched.

### 4.5 Common mistakes

A common mistake is to trust a client-side check. The browser can be bypassed. Another is to validate in one handler but forget another. Centralize validation. A third mistake is to rely on an object modelling library to sanitize input automatically. It does not. The developer still controls the query structure.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a local MongoDB instance in a container bound to the loopback address. Run an Express application on `127.0.0.1`. Insert two dummy users with hashed passwords. Do not use real data. Record the Node.js, MongoDB, and driver versions.

```javascript
// Label: dummy seed data for the local lab.
await db.collection("users").insertMany([
  { username: "alice", passwordHash: "dummy-hash-a", role: "student" },
  { username: "bob", passwordHash: "dummy-hash-b", role: "student" }
]);
```

This code inserts two dummy documents. The password hashes are placeholders. Run it only in the local lab database.

### 5.2 Observing the normal response

Send a normal JSON login request to the vulnerable route. Record the response.

```bash
curl -s -X POST "http://127.0.0.1:3000/login-vulnerable" \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"dummy"}'
```

Explain the command. `-X POST` sets the method. `-H` sets the content type. `-d` supplies a JSON body. The host is the localhost lab service. Illustrative output:

```json
{"found": false}
```

This output is illustrative. The result is false because the dummy password does not match a stored hash.

### 5.3 Testing for structural confusion

In your own lab, send a value with a different JSON type where the username is expected. Compare the response with the secure route. If the vulnerable route behaves differently based on structure, the query is being influenced by input shape. Record the request and response. Stop once the mechanism is confirmed.

### 5.4 Testing the secure route

Send the same requests to `/login-safe`. The handler should reject a non-string value with status 400. It should return a normal result for a valid string. No structural value should affect the query.

### 5.5 Verification checklist

1. Confirm the vulnerable route accepts a structured value.
2. Confirm the secure route rejects it.
3. Confirm the secure route validates username shape.
4. Confirm passwords are hashed and never compared as plain text.
5. Confirm no database error text reaches the response.
6. Confirm the source has no request object inside a query document.

### 5.6 Troubleshooting the lab

- If the database refuses connections, check the container port mapping.
- If the request body is empty, confirm the content type header.
- If validation rejects valid names, adjust the allowlist pattern.
- If the secure route still changes with structure, check for a second query call.

## 6. Advanced topics

### 6.1 Other NoSQL families

Key-value stores and graph databases use different query languages. Injection risk appears wherever a query is assembled from input. The general rule holds. Keep the structure fixed and the values separate. Consult the official driver documentation for safe query patterns in each system.

### 6.2 Relationship to mass assignment

Mass assignment happens when a request body is copied into an object without a field allowlist. In a document database this can let an attacker set a role field. NoSQL injection and mass assignment often appear together because both involve request structures reaching data layer objects. Defend both with validation and explicit field copying. See [[Mass-Assignment]].

### 6.3 Prototype pollution and query builders

JavaScript applications can be affected by prototype pollution, where an attacker changes an object prototype through a crafted key. A query builder that reads from a polluted object may construct a different query. Defensive steps include freezing prototypes, rejecting dangerous keys such as `__proto__`, and using schema validation that lists allowed fields.

### 6.4 Secure development practices

Add a lint rule that flags request body objects passed to database methods. Add tests that send structured values to string fields and assert rejection. Use a schema validator at every entry point. Train reviewers to ask whether a value is a value or a structure.

### 6.5 Defense in depth summary

Bind values by building fixed query documents. Validate types and shapes. Disable dangerous database features. Apply least privilege. Monitor query shapes. Only the first control removes the root cause. The rest raise the cost of an attack.

NoSQL injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Structured input also matters in other parts of the application. See [[Insecure-Deserialization]] for a related class of flaws where data becomes code.

## 7. Summary

NoSQL injection turns request data into query operators. It thrives where structured input reaches a query builder and no type check exists. The fix is to keep query structure fixed and validate types at the trust boundary. Disable dangerous database features and apply least privilege. Test only in a local lab.

> [!important]+ Key takeaway
>
> A value from a request must never decide the operator in a query. Build the query structure in code and insert only validated values.

## References

- [OWASP NoSQL Injection](https://owasp.org/www-community/attacks/NoSQL_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [MongoDB: SQL to MongoDB Mapping Chart](https://www.mongodb.com/docs/manual/reference/sql-comparison/) — MongoDB. Version: current. Accessed 2026-11-26.
- [MongoDB manual: prevent injection attacks](https://www.mongodb.com/docs/manual/core/security-injection-prevention/) — MongoDB. Version: current. Accessed 2026-11-26.
- [PortSwigger NoSQL injection](https://portswigger.net/web-security/nosql-injection) — PortSwigger. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Mongoose documentation](https://mongoosejs.com/docs/guide.html) — Mongoose project. Version: current. Accessed 2026-11-26.
