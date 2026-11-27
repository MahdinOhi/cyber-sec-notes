---
title: OIDC Session Creation
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - session
  - flask
  - express
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9700
  - https://pages.nist.gov/800-63-4/
---

# OIDC Session Creation

> [!info]+ Key idea
>
> A local session is created only after the ID token is validated. It stores a reference to the local account and the assurance information from the token, while the browser receives only a random identifier in a hardened cookie.

## Introduction

An ID token is a proof of a past authentication event. A web session is the ongoing state that lets a user keep working. Turning one into the other is a critical step: everything the application does afterwards depends on the session being created from verified data.

[[33-OIDC-Session-Security]] explains the security properties of sessions. This note implements the creation step. It shows which claims to carry forward, how to decide which local account is being signed in, how to generate the identifier, and how to set the cookie.

The implementation assumes the login flow in [[35-OIDC-Login-Flow]] has already exchanged the code and the validation module in [[36-ID-Token-Validation-Code]] has returned verified claims. If UserInfo attributes are needed, [[37-UserInfo-Retrieval]] has already supplied them and the subject has been checked.

## Inputs from Validated Claims

The session record should contain only what the application needs. The following table lists useful inputs and their role.

| Value | Source | Role in the session |
|---|---|---|
| Local account identifier | Link table lookup by issuer and subject | Primary identity for the application |
| Issuer | Validated `iss` claim | Part of the external identity key |
| Subject | Validated `sub` claim | Part of the external identity key |
| Authentication time | Validated `auth_time` claim | Step-up decisions |
| Assurance level | Validated `acr` claim | Step-up decisions |
| Profile attributes | UserInfo response, after subject match | Display and non-security features |

Do not store the ID token, access token, refresh token, nonce, state, or PKCE verifier in the session. Those values belong to the login flow and are no longer needed. Keeping them expands the impact of a session store disclosure.

## Deciding the Local Account

The application looks up the link table by the pair of issuer and subject. If a record exists, the session belongs to that local account. If none exists, the application applies its provisioning policy.

A closed deployment may reject unknown identities and require an administrator to create the account. An open deployment may create a local account automatically for a trusted issuer. Automatic creation must use issuer and subject as the key, never the email claim. [[32-Account-Linking-Vulnerabilities]] explains why.

If the login was started as an explicit linking flow, the session must not be treated as a normal login until the link record is written. The pending link intent in the pre-authentication session tells the callback which path to take. Write the link only after validation succeeds and the local session is authenticated.

## Session Record Diagram

The diagram below shows the path from verified claims to a browser cookie.

```mermaid
flowchart TD
  C["Verified claims"] --> L["Look up link by issuer and subject"]
  L --> R["Build session record"]
  R --> G["Generate random session identifier"]
  G --> S["Store record on server"]
  S --> K["Set HttpOnly Secure cookie"]
  K --> B["Browser stores identifier only"]
  L --> X["No link means reject or provision"]
```

The browser never sees the claims. It holds only a random identifier. The server resolves that identifier to the record on each request.

## Session Record Design

A session record contains the account identifier, the external identity pair, assurance data, timestamps, and a step-up flag. The following fields are a practical minimum.

- `account`: the local account identifier.
- `issuer` and `subject`: the validated external identity.
- `auth_time`: the time of the authentication event.
- `acr`: the assurance level returned by the provider.
- `created`: session creation time.
- `last_seen`: time of the most recent request.
- `idle_expiry` and `absolute_expiry`: the two timeout values.
- `step_up_at`: time of the most recent elevated check, or empty.

Add a version number if the record format may evolve. A migration can then update records gradually without guessing their structure.

## Python Implementation

Purpose: create a session from verified claims in a Flask application. Prerequisites: Python 3.9 or later. Dependencies: `Flask` and `secrets` from the standard library. Installation: `python -m pip install Flask`. The signing key for Flask's session cookie comes from an environment variable; the example keeps the records in a server-side dictionary suitable only for a lab.

```python
import os
import secrets
import time
from flask import Flask, session, redirect

app = Flask(__name__)
app.secret_key = os.environ["SESSION_SIGNING_KEY"]
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_SAMESITE="Lax",
    PERMANENT_SESSION_LIFETIME=1800,
)

sessions = {}

def create_session(claims, link_table):
    key = (claims["iss"], claims["sub"])
    account = link_table.get(key)
    if account is None:
        raise ValueError("No local account for external identity")
    old_id = session.get("sid")
    if old_id in sessions:
        del sessions[old_id]
    sid = secrets.token_urlsafe(32)
    now = int(time.time())
    sessions[sid] = {
        "account": account,
        "issuer": key[0],
        "subject": key[1],
        "auth_time": int(claims.get("auth_time", claims["iat"])),
        "acr": claims.get("acr"),
        "created": now,
        "last_seen": now,
        "idle_expiry": now + 1800,
        "absolute_expiry": now + 28800,
        "step_up_at": None,
    }
    session.clear()
    session["sid"] = sid
    return redirect("/dashboard")
```

The function deletes the old record and creates a fresh identifier, which prevents session fixation. Cookie attributes are set in the Flask configuration. Expected behaviour is a redirect and a new cookie value containing only the session identifier.

Error handling: a missing link raises `ValueError`; the handler should show a generic sign-in failure. Security considerations: the signing key is an environment variable and the record store is server-side. Limitations: a dictionary is not shared across processes; use Redis or a database in production. Testing: log in twice and confirm the identifier changes, then confirm the old record is gone.

### Expiry Middleware

Purpose: enforce idle and absolute timeouts on every request.

```python
from flask import g, redirect

@app.before_request
def load_session():
    sid = session.get("sid")
    if not sid:
        return None
    record = sessions.get(sid)
    now = int(time.time())
    if record is None or now > record["absolute_expiry"]:
        session.clear()
        return redirect("/login")
    if now > record["idle_expiry"]:
        del sessions[sid]
        session.clear()
        return redirect("/login")
    record["last_seen"] = now
    record["idle_expiry"] = now + 1800
    g.session_record = record
    return None
```

Expected behaviour is that an expired session is removed and the browser is redirected. Security considerations: the absolute timeout is not extended by activity. Limitations: the example does not persist sessions across restarts.

## Node.js Implementation

Purpose: create a session from verified claims in an Express application. Prerequisites: Node.js 18 or later. Dependency: `express-session`. Installation: `npm install express-session`.

```javascript
import session from "express-session";

app.use(session({
  name: "__Host-oidc.sid",
  secret: process.env.SESSION_SIGNING_KEY,
  resave: false,
  saveUninitialized: false,
  rolling: false,
  cookie: {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/",
    maxAge: 30 * 60 * 1000,
  },
}));

function createSession(req, claims, linkTable) {
  const key = `${claims.iss}::${claims.sub}`;
  const account = linkTable.get(key);
  if (!account) throw new Error("No local account for external identity");
  return new Promise((resolve, reject) => {
    req.session.regenerate((err) => {
      if (err) return reject(err);
      Object.assign(req.session, {
        account,
        issuer: claims.iss,
        subject: claims.sub,
        authTime: claims.auth_time ?? claims.iat,
        acr: claims.acr,
        createdAt: Date.now(),
        stepUpAt: null,
      });
      resolve();
    });
  });
}
```

`regenerate` creates a fresh identifier and discards the old session. Expected behaviour is a new cookie value after login. Security considerations: the separator in the constructed key must not appear in issuer values; use a structured tuple if in doubt. Limitations: the absolute timeout needs separate middleware.

## Provisioning Policies

A relying party must decide what happens when no link record exists. Three policies are common.

A closed policy rejects the login and asks an administrator to provision the account. This suits internal tools with a fixed user population. It is the safest option because no account is created from an external claim.

An invitation policy accepts the login only when a pending invitation exists for the external identity or for a verified address. The invitation is created by an authorised administrator and carries an expiry. This suits organisations that want self-service sign-in with controlled onboarding.

An open policy creates a local account automatically from a trusted issuer and subject pair. This suits public services. It must not copy profile claims into privileged fields, and it must apply the same authorisation defaults as any other new account.

Whichever policy is chosen, the session creation function should not decide it alone. Put the policy in a separate service that takes the validated claims and returns a local account or a rejection. That separation makes the policy testable and keeps the session code small.

## Step-Up State Management

The session record carries an authentication time and an assurance level. A sensitive route compares them with its policy before acting. If the login is too old or too weak, the route starts a new OpenID Connect request with `max_age` and `acr_values`.

When the step-up flow returns, the callback validates a new ID token and updates the session record. Set `step_up_at` to the current time and refresh `auth_time` and `acr` from the new token. Give the step-up flag its own short expiry, such as five minutes, so that one strong login does not authorise sensitive actions indefinitely.

Do not replace the session identifier during step-up. The browser already has a verified session, and regenerating the identifier would complicate the flow. The identifier is regenerated only at the initial login to prevent fixation.

Log step-up decisions with the route name and the outcome. Do not log the full token. A rise in step-up failures may indicate a provider policy change or an attempt to bypass assurance checks.

## Testing the Session Creation

Purpose: verify that a session is created only from validated claims. Prerequisites: the local provider, the login flow, and the session code above. Use synthetic users only.

Procedure. Complete a login as `alice-test` and confirm that the session record contains the correct local account and the issuer and subject pair. Confirm the cookie has `HttpOnly`, `Secure`, and `SameSite` attributes. Record the cookie value, log in again, and confirm it changed.

Next, call the session function with claims that have no matching link record and confirm rejection. Set a short idle timeout and confirm that a request after the timeout redirects to login. Set an absolute timeout shorter than the idle timeout and confirm that activity does not extend it.

Expected output format is a table of observed behaviours and cookie attributes. Error handling: a missing signing key raises at start-up; a missing link raises the account error. Security considerations: clear cookies between tests. Limitations: the lab store is a dictionary; repeat with a shared store to test multi-server behaviour.

## Operational Concerns

A session store must be monitored. Track active session count, creation rate, idle expiries, absolute expiries, and failed lookups. A sudden increase in failed lookups may mean a provider changed its subject values or a link table was corrupted.

Set a retention policy for expired records. Remove them promptly so that a store disclosure does not include old sessions. Most managed caches support a time-to-live on each entry, which is simpler than a cleanup job.

Include sessions in incident response. When an account is compromised, an operator must be able to list and delete its sessions immediately. Confirm that your store supports lookup by account, not only by session identifier. If it does not, add an index from account to session identifiers at creation time.

## Multi-Server Stores

A dictionary works for a single process. A deployment with several servers needs a shared store such as a managed cache or database. The store must support creation with an expiry, atomic deletion, and lookup by account for incident response.

Write the session record after identifier generation and before sending the redirect. If the write fails, do not set the cookie; the user should see a failure rather than a cookie pointing to a missing record.

A cross-region deployment adds replication delay. A session created in one region may not be visible immediately in another. Keep a user pinned to a region, or accept a short delay and retry the lookup once. Do not fall back to creating a new session from stale claims, because that would bypass the validation decision.

## Security Analysis

The session creation step crosses a trust boundary. Verified claims come from the validation module; the session record becomes trusted local state. Everything after this point relies on the correctness of the lookup and the freshness of the identifier.

The assets are the local account identifier, the assurance data, and the session identifier. An attacker who chooses the account gains access to another person's data. An attacker who fixes the identifier gains a session they already know. An attacker who reads the cookie gains the ability to act as the user.

The controls are the issuer and subject lookup, identifier regeneration, and cookie attributes. Each addresses one threat. None replaces the others. A session with a hardened cookie but an email based account lookup is still vulnerable to account linking attacks.

Residual risk includes a compromised server, a compromised browser, and a provider that reassigns subjects. Short timeouts and immediate revocation limit the impact.

## Cookie Configuration Details

The session cookie is configured in the web framework. `HttpOnly` blocks script access. `Secure` blocks plain HTTP. `SameSite=Lax` allows the top-level redirect from the provider while blocking many cross-site requests. `Path=/` scopes the cookie to the application.

The `__Host-` name prefix, used in the Node.js example, tells the browser to enforce Secure transport, a host-only scope, and a root path. If any of those rules is not met, the browser rejects the cookie. Use it when the application owns the whole host.

The cookie maximum age should match the idle timeout. A session cookie without a maximum age is removed when the browser closes, which is appropriate for shared machines. A persistent cookie supports remember-me behaviour but increases the chance of theft on an unattended device.

Do not put the account name, subject, or any claim in the cookie name or value. The cookie holds a random identifier and nothing else. The server resolves everything else from the record.

## Integration Checklist

Before deploying, confirm that the login callback calls session creation only after validation succeeds. Confirm that the link lookup uses issuer and subject. Confirm that the old identifier is removed and a new one generated. Confirm that the cookie attributes appear in a real HTTP response.

Then confirm timeouts. Test idle expiry, absolute expiry, and step-up flag expiry. Confirm that an expired record is deleted, not merely marked. Confirm that logout can delete the record immediately.

Finally, confirm that tokens are not present in the session record or cookie. Search the serialised session for token shaped strings as a sanity check.

## Common Framework Pitfalls

Web frameworks differ in how they store sessions. A default configuration may sign the cookie but keep the data on the browser side. That design cannot revoke a session immediately, because deleting the server record has no effect on a valid signed cookie. Check the store adapter before assuming that logout works.

A framework may also regenerate the session identifier automatically on login, or may not. Do not rely on undocumented behaviour. Call the regeneration function explicitly and verify with a test that the cookie value changes.

Some frameworks set `Secure` only when a proxy header is present. In a deployment behind a TLS terminating proxy, confirm that the application knows the original request was secure. A missing `Secure` attribute is easy to miss in local tests and serious in production.

## Relationship to Logout

Session creation and logout are mirror images. Creation writes the record and sets the cookie; logout deletes the record and clears the cookie. If either side is incomplete, a user may retain access after logout or lose access immediately after login.

The record created here includes the issuer and subject pair. That information helps a back-channel logout handler find the right session when the provider announces the end of a session. [[39-OIDC-Logout-Implementation]] shows how to receive that notification and delete the record.

Keep the session store index by account up to date. A logout request may carry only a subject value, and the handler needs to find every session for that subject. Without the index, the handler must scan all records, which is slow and error prone.

## Common Mistakes

The first mistake is storing the ID token in the session. The second is keeping the pre-login session identifier. The third is looking up the account by email. The fourth is omitting cookie attributes.

The fifth mistake is never enforcing an absolute timeout. The sixth is copying every ID token claim into the session. The seventh is using a default framework session store that keeps records in each process. Each mistake leaves a path to stale access, fixation, or broken sessions across servers.

### Authorisation Data in the Session

Authentication and authorisation are separate decisions. The validated ID token says who the user is and how they authenticated. It does not normally say what they may do. If the application needs roles or groups, obtain them from a trusted source and store them separately in the session.

A provider may return group claims in an ID token or UserInfo response. Treat those values as attributes that must be mapped through local policy. Do not grant an administrative role solely because a token contains a string that looks like a role name. The mapping from external attribute to local permission is a policy decision that belongs in the application.

Keep authorisation data versioned. If a role changes, the session should either reflect the change promptly or expire. A long-lived session with stale roles can retain privileges after they were revoked. A short session lifetime or a policy check on sensitive actions limits that window.

### Session Migration and Upgrades

An application change may alter the session record format. Add a version field at creation time and handle older records explicitly. A migration can read an old record, fill in missing fields from safe defaults, and write a new record. If a field cannot be inferred, delete the session and require a new login rather than guessing.

A mandatory re-login after a major upgrade is acceptable and sometimes desirable. It confirms that the new validation and session code works for every active user. Announce the change and choose a time when users are unlikely to be interrupted.

Avoid copying security values from an old session into a new one without revalidation. A record created before a provider change may contain an issuer or assurance level that no longer applies. Re-login is the clean way to rebuild that state.

### Cookie Rotation and Refresh

A session identifier does not need to change on every request. Changing it constantly breaks concurrent requests and complicates recovery. Change it at authentication and at any point where privilege changes, such as step-up. This is a deliberate balance between fixation protection and usability.

If the application supports remember-me, use a separate, long-lived token stored in its own cookie and issue a fresh short session from it. Never make the session cookie itself long-lived for every user. A remember-me token should be revocable and should be exchanged for a new session with full validation of its own state.

Clear cookies with the same domain and path used when setting them. A mismatch leaves a stale cookie in the browser. Verify by inspecting the response headers in the lab rather than assuming the framework handled it.

### Failure Modes

A session store outage blocks logins and breaks existing sessions. Decide in advance whether to fail closed or to degrade to read-only mode. For an application handling sensitive data, fail closed. Show a clear message and avoid writing partial records.

A write failure after identifier generation is dangerous. The browser might receive a cookie that points to no record. Write the record first, then set the cookie. If the write fails, do not redirect with a new identifier.

A race between login and logout can recreate a record after deletion. Use atomic operations on the store and check the account state when a session is revived. If the account was disabled, do not create the session.

### Monitoring Session Creation

Track creation rate, identifier regeneration events, failed link lookups, and store errors. A rise in failed lookups may mean the provider changed subject values or a link table was damaged. A rise in store errors may mean the cache is full or unreachable.

Alert on a session created for an account that is disabled or suspended. That indicates a gap between the identity lifecycle and the login path. The deprovisioning process should delete sessions as well as disable accounts, but a check at creation time adds defence.

Keep retention bounded. Expired records should be removed by the store's expiry mechanism or a cleanup job. A session store that grows without limit is both a performance problem and a larger disclosure risk.

## Summary

Create the session from a validated ID token after looking up the local account by issuer and subject. Store only the account reference, assurance data, and timeouts on the server. Generate a fresh identifier at login, set an `HttpOnly`, `Secure`, `SameSite` cookie, and enforce both idle and absolute expiry. Use a shared store in multi-server deployments and keep tokens out of the session.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Flask documentation: Sessions](https://flask.palletsprojects.com/) — Flask contributors. Accessed 2026-11-27.
- [express-session documentation](https://github.com/expressjs/session) — Express contributors. Accessed 2026-11-27.
