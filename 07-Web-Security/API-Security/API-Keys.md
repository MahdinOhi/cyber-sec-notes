---
title: API Keys
aliases:
  - API Key Authentication
tags:
  - web-security
  - api
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Keys

> [!info]+ Key idea
>
> An API key is a long random value that identifies an application rather than a person. Keys are simple to use but easy to leak through repositories, logs, and browser code. A key identifies a caller; it must never be the only authorization decision. Treat keys as secrets, rotate them, scope them, and keep them out of client-side code.

## 1. Fundamentals: what an API key is

An API key is a secret value issued to a client application. The client sends the key with each request, usually in a header. The server looks up the key and identifies the associated application or account. The key acts as a credential.

API keys are common because they are simple. A developer signs up for a service, receives a key, and adds it to a configuration file. No interactive login is required. This makes keys ideal for server-to-server integrations, scripts, and command-line tools.

A key identifies an application, not a human user. This distinction matters. If a key is shared by many people or services, the server cannot tell which one made a request. Accountability is weaker than with user tokens. The note [[REST-API-Authentication]] compares keys with bearer tokens.

> [!note]+ Terminology
>
> An API key is a random secret that identifies a caller. A key identifier is a public prefix that helps the server find the key record. A secret is the private part of the key. A scope is a permission attached to a key. Rotation is the replacement of a key with a new one. A service account is an identity used by a program rather than a person.

### 1.1 Where keys appear

Keys are transmitted in several ways.

| Location | Example | Security note |
|---|---|---|
| Header | `X-API-Key: abc...` | Preferred because headers are less likely to be logged than URLs |
| Authorization header | `Authorization: ApiKey abc...` | Clear and standard in style |
| Query parameter | `?api_key=abc...` | Avoid, because URLs appear in logs and history |
| Cookie | Cookie value | Rare for APIs and may create cross-site request forgery issues |

The header form is preferred. A query parameter leaks the key into server logs, proxy logs, and browser history. The note [[API-Logging]] explains how logs are handled and why secrets must be redacted.

### 1.2 Why keys are risky

The main risk is leakage. Developers paste keys into source code and commit them to repositories. A key in a browser application is public, because anyone can read the code. A key in a mobile application can be extracted from the package. Once leaked, a key works from any machine until it is revoked.

A second risk is over-privilege. A key is often created with full access for convenience. If it leaks, the attacker inherits all permissions. Scoped keys with minimal permissions reduce the damage. Least privilege applies to keys as much as to users.

## 2. Architecture and technical internals

### 2.1 Key structure

A well-designed key has two parts. A public identifier helps the server find the record. A secret portion proves possession. For example, a key might look like `pk_live_8f3a...` where the first part is an identifier and the rest is secret. The server stores a hash of the secret, not the secret itself.

Storing only a hash limits the damage if the key database leaks. Verification computes the hash of the presented secret and compares it with the stored value. The comparison should be constant time to avoid timing attacks. A maintained library or framework helper provides this.

```mermaid
flowchart TD
  A["Client sends key in header"] --> B["Server splits identifier and secret"]
  B --> C["Look up key record by identifier"]
  C --> D{"Record active?"}
  D -- "No" --> E["Return 401"]
  D -- "Yes" --> F["Hash presented secret"]
  F --> G["Constant time comparison"]
  G --> H{"Match?"}
  H -- "No" --> E
  H -- "Yes" --> I["Attach scopes to request"]
  I --> J["Authorization checks"]
```

The figure shows that the key is validated before authorization. A valid key only establishes which application is calling. The application still needs permission for each operation. A common error is to treat a valid key as full access.

### 2.2 Scopes and expiry

Keys should carry scopes such as `orders:read` or `orders:write`. The server checks the required scope for each endpoint. Keys should also have an expiry or a review date. A key that never expires accumulates risk over time.

When an old key is rotated, the server should accept both the old and new key for a short overlap. This lets clients update without downtime. After the overlap, the old key is revoked. The note [[Token-Revocation-and-Rotation]] explains rotation patterns.

### 2.3 Key storage on the client

Server-side applications store keys in environment variables or a secrets manager. A secrets manager provides access control, audit logs, and rotation. The note [[Secrets-Management]] explains the options. A key must never be committed to a repository.

Browser and mobile clients cannot keep a secret. Any key shipped to a client is public. For these clients, use an OAuth flow that issues short-lived user tokens, or a backend-for-frontend that holds the key on the server. The note [[Backend-for-Frontend]] explains the pattern.

## 3. Security analysis

### 3.1 Attack surface

The key attack surface includes:

- Source repositories and build artefacts.
- Server and proxy logs.
- Browser code and mobile packages.
- Key management endpoints that create or revoke keys.
- The lookup and comparison code.
- Third-party services that receive the key.

An attacker scans public repositories for key patterns. Automated scanners find leaked keys within minutes of a commit. A key that grants broad access is immediately valuable.

### 3.2 Root causes

Key failures come from five causes.

1. A key is committed to source control.
2. A key is embedded in client-side code.
3. A key has more permissions than needed.
4. A key never expires or is never rotated after a leak.
5. The server treats key validity as authorization.

The fixes are secret storage, server-side only usage, scoped keys, rotation, and separate authorization checks.

> [!warning]+ Common mistake
>
> A frequent mistake is to place an API key in a JavaScript file so that a browser can call a backend directly. Every visitor can read that key. Move the call to a server component that holds the key, or use a user-scoped token issued by your own backend.

### 3.3 Impact

A leaked key can let an attacker read data, write data, or consume paid resources under the victim's account. Because keys often identify a service account with broad access, the impact can be large. If the key is used for billing, the attacker can create charges.

### 3.4 Detection and prevention

Detection includes scanning repositories for key patterns, monitoring use from unexpected addresses, and alerting on calls to endpoints outside the key's normal scope. Prevention follows these steps.

1. Store keys in a secrets manager or environment variables.
2. Never ship a key to a browser or mobile client.
3. Send keys in headers, never in URLs.
4. Scope keys to the minimum permissions.
5. Set expiry and rotate on a schedule.
6. Store only a hash of the key on the server.
7. Revoke immediately after a suspected leak.
8. Log key identifiers, never full secrets.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure key handling in Express.js and the secure version

```javascript
// INSECURE: key in URL, stored in plain text, no scope check
const express = require('express');
const app = express();

app.get('/data', (req, res) => {
  const key = req.query.api_key; // leaks into logs
  const record = plainTextKeys[key];
  if (!record) return res.status(401).json({ error: 'unauthorized' });
  res.json(readAllData()); // valid key grants everything
});
```

This code reads the key from a query parameter, stores keys in plain text, and grants all data to any valid key. The secure version uses a header, hashes, and scopes.

```javascript
// SECURE: header, hashed lookup, scope and object checks
const crypto = require('crypto');

function hashKey(secret) {
  return crypto.createHash('sha256').update(secret).digest('hex');
}

app.get('/data', async (req, res) => {
  const header = req.headers['x-api-key'] || '';
  const [id, secret] = header.split(':');
  if (!id || !secret) return res.status(401).json({ error: 'unauthorized' });
  const record = await findKeyRecord(id);
  const presented = Buffer.from(hashKey(secret), 'hex');
  const stored = Buffer.from(record.keyHash, 'hex');
  if (!crypto.timingSafeEqual(presented, stored)) {
    return res.status(401).json({ error: 'unauthorized' });
  }
  if (record.revoked || !record.scopes.includes('data:read')) {
    return res.status(403).json({ error: 'forbidden' });
  }
  res.json(readOwnedData(record.ownerId));
});
```

This version reads a header, hashes the presented secret, compares in constant time, checks revocation and scope, and reads only data owned by the key's account. The identifier and secret are separated by a colon in this illustration. A production design should use a standard format and a maintained library. Install with `npm install express`. Illustrative response for a valid scoped key is a JSON array of owned records. This output is not captured evidence.

### 4.2 FastAPI key dependency with hashed storage

```python
import hashlib
import hmac
from fastapi import FastAPI, Depends, HTTPException, Header

app = FastAPI()

def require_key(x_api_key: str = Header(...)):
    identifier, _, secret = x_api_key.partition(':')
    record = find_key_record(identifier)
    if record is None or record.revoked:
        raise HTTPException(status_code=401, detail='unauthorized')
    digest = hashlib.sha256(secret.encode()).hexdigest()
    if not hmac.compare_digest(digest, record.key_hash):
        raise HTTPException(status_code=401, detail='unauthorized')
    return record

@app.get('/data')
def get_data(key=Depends(require_key)):
    if 'data:read' not in key.scopes:
        raise HTTPException(status_code=403, detail='forbidden')
    return read_owned_data(key.owner_id)
```

This dependency centralises key verification. `hmac.compare_digest` gives constant-time comparison. The key record supplies scopes and owner. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. A common error is to compare hashes with `==`, which may leak timing information.

### 4.3 Scanning a repository for leaked keys locally

```bash
grep -RInE '(api[_-]?key|secret)[[:space:]]*[:=][[:space:]]*["'"'"'][A-Za-z0-9]{16,}' ./src
```

This command searches a local source tree for assignments that look like keys. The `-R` flag recurses, `-I` skips binary files, `-n` shows line numbers, and `-E` enables extended regular expressions. Run it inside a repository you own. A common error is to run it over an entire drive, which produces noise. The output lists candidate lines for review. Any real key found must be revoked, not merely deleted from the file, because it remains in history.

## 5. Advanced topics

### 5.1 Keys in service meshes and gateways

An API gateway can validate keys centrally before forwarding requests. The note [[API-Gateways]] explains the role. Central validation reduces duplicate code. The gateway must pass the resulting identity to the backend in a way the backend can trust. An unsigned header that the client can also set is not safe. Use mutual TLS or a signed internal token.

### 5.2 Short-lived credentials

Long-lived keys are convenient but risky. A stronger design exchanges a long-lived credential for a short-lived token at the gateway. The backend sees only the short-lived token. The note [[Access-and-Refresh-Tokens]] explains the pattern. This reduces the window in which a leaked key is useful.

### 5.3 Key rotation at scale

Rotating keys across many clients requires an overlap period and good telemetry. Issue a new key, publish it through the secrets manager, monitor use of both keys, then revoke the old one. The note [[Secrets-Management]] explains tooling. Automated rotation reduces the chance that a key lives forever.

### 5.4 Research and current practice

Research on secret leakage shows that automated scanners find committed keys quickly. Providers often revoke a key automatically when a public leak is detected. Teams should assume that any committed key is compromised. The OWASP API Security Top 10 2023 covers related issues under Broken Authentication and Security Misconfiguration.

> [!important]+ Key takeaway
>
> An API key identifies an application, not a person, and it is not authorization. Keep keys server-side, send them in headers, store only hashes, scope and expire them, and rotate after any suspected leak. A valid key must still pass object, function, and property authorization before data is returned.

## 6. Summary

API keys are random secrets that identify calling applications. They are simple but prone to leakage through repositories, logs, and client code. Secure handling means server-side storage, header transmission, hashed comparison, scopes, expiry, and rotation. A key establishes identity only. Authorization checks must still apply. Express.js and FastAPI examples show hashed, scoped verification with constant-time comparison.

## 7. Key lifecycle in practice

A key has a lifecycle: issue, distribute, use, rotate, revoke. At issue, record the owner, scopes, and expiry. At distribution, use a secrets manager rather than email or chat. During use, log only the key identifier and monitor scope usage. At rotation, issue the replacement and keep an overlap window. At revocation, remove the record and confirm that the key is rejected.

A useful review question is whether every key still needs its current scopes. Permissions accumulate over time as clients gain new features. A quarterly review that removes unused scopes reduces the impact of a leak. This operational discipline matters more than the exact key format.

## 8. Extended analysis: key formats and leak response

A key format should help both the server and the operator. The server needs a fast way to find the record. The operator needs to identify a key in logs without exposing the secret. A common format has a public prefix, an environment marker, an identifier, and a secret part. For example, a key might read `pk_test_8f3a_27bd9c`. The prefix and environment are visible, the identifier is safe to log, and the final segment is secret. Only a hash of the full secret is stored.

Storing only a hash is important because a database backup then does not contain usable keys. The hash must be computed over the secret part with a standard algorithm such as SHA-256. A salt is not needed for a high-entropy random secret, unlike a password. The comparison must be constant time. The note [[API-Logging]] explains why the identifier, not the full key, appears in log entries.

A leak response has three stages. First, revoke the key immediately. Deleting it from source control is not enough, because the value remains in history and in any clone. Second, issue a replacement through the secrets manager and update the client. Third, review usage of the leaked key from the audit log. Look for calls to endpoints outside its normal pattern and for traffic from unexpected addresses. The note [[Secrets-Management]] explains the tooling.

> [!warning]+ Common mistake
>
> A frequent mistake is to delete a leaked key from the current file and consider the issue closed. Automated scanners find keys in commit history within minutes of a public push. Treat every committed key as compromised and rotate it.

```bash
git log --all -p -- '*.env' '*.json' | grep -iE 'api[_-]?key'
```

This command searches local Git history for key-like strings in environment and JSON files. Run it inside a repository you own. The `-p` flag shows patches and `--all` includes every branch. The output is a list of candidate lines for review. A common error is searching only the working tree, which misses history. Any real key found must be revoked, not merely removed.

Prevention is better than response. A pre-commit hook can scan staged files for key patterns. A code review checklist can require that every credential comes from configuration. A secrets manager can issue short-lived credentials so that a leaked value has a small window. The note [[Access-and-Refresh-Tokens]] explains how a long-lived credential can be exchanged for a short-lived token.

A final consideration is scope creep. A key created for one integration is often reused for another because it is convenient. Over time it gains permissions and becomes a single point of failure. Issue one key per integration with the minimum scopes. The operational overhead is small compared with the impact of a broad key leak. The note [[REST-API-Authorization]] explains why a valid credential is not permission for every action.

## 9. Final note on key rotation

Rotation is a planned event, not an emergency reaction. Issue the new key, distribute it through the secrets manager, monitor both keys for a short overlap, then revoke the old one. A rotation that skips the overlap breaks clients and encourages developers to keep the old key alive. A rotation that never revokes the old key leaves two usable credentials. The note [[Token-Revocation-and-Rotation]] explains the same pattern for tokens.

A key without an owner is a governance problem. Every key should map to a team or a service that is responsible for rotating it. An unowned key tends to live forever. Record the owner at issue time and review the list periodically.

## Closing analysis

A key is a bearer credential. Whoever holds it can act as the application it identifies. That simple fact drives every control in this note. Keep the key on a server, send it in a header, store only a hash, scope it narrowly, expire it, and rotate it. A design that follows these rules limits the impact of a leak. A design that ignores them turns one committed file into a full compromise.

The distinction between identity and permission deserves a final statement. A valid key answers which application is calling. It does not answer what that application may do. The note [[REST-API-Authorization]] explains the separate decision. A key with broad scopes is dangerous not because it is invalid but because it is powerful. Issue the smallest scope that lets the integration work.

Operational hygiene completes the picture. Record an owner for every key. Review the list on a schedule. Monitor use from unexpected addresses and calls to unfamiliar endpoints. Revoke immediately when a leak is suspected, and treat a key found in commit history as already compromised. These steps are mundane but they prevent the long-lived credentials that attackers prize.

## References

- [OWASP API Security Top 10 2023: API2 Broken Authentication](https://owasp.org/API-Security/2023/en/2-broken-authentication/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Google API keys best practices](https://cloud.google.com/docs/authentication/api-keys) - Google. Accessed 2026-11-26.
- [FastAPI security documentation](https://fastapi.tiangolo.com/tutorial/security/) - FastAPI project. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [Node.js crypto timingSafeEqual documentation](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b) - Node.js project. Accessed 2026-11-26.
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) - Internet Engineering Task Force. 2012. Accessed 2026-11-26.
