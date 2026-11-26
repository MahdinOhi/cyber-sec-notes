---
title: WebSocket Security Issues
aliases:
  - WebSocket Vulnerabilities
  - WS Security
tags:
  - web-security
  - websockets
  - realtime
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# WebSocket Security Issues

> [!info]+ Key idea
>
> A WebSocket opens a persistent, two-way connection after an HTTP upgrade. That connection bypasses many request-based defences, so origin checks, authentication, authorization, and message validation must be explicit. Cross-site WebSocket hijacking and missing per-message authorization are the most common flaws.

## 1. Definition and purpose

WebSocket is a protocol defined by RFC 6455. It starts as an HTTP request with an `Upgrade` header. If the server agrees, the connection becomes a persistent channel where either side can send messages at any time. It is used for chat, live updates, and collaborative tools.

The security model differs from normal HTTP. Many browser defences, such as CORS (Cross-Origin Resource Sharing), do not apply to WebSocket in the same way. The browser does send cookies on the handshake, which makes cross-site connection abuse possible.

> [!note+] Related notes
>
>Cross-site request forgery concepts are in [[CSRF-Fundamentals]]. Same-origin policy is in `Web-Fundamentals/Same-Origin-Policy-Overview.md`. Object authorization is in [[BOLA-Web]].

### Why it matters

Developers often treat the WebSocket as a trusted pipe after login. They authenticate once and then accept any message. An attacker who can open a connection from another site, or who controls one endpoint of a legitimate connection, can send privileged messages.

## 2. Fundamentals: the handshake

An illustrative handshake request:

```http
GET /ws HTTP/1.1
Host: 127.0.0.1:3000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: random-base64-value
Sec-WebSocket-Version: 13
Origin: http://127.0.0.1:3000
Cookie: sid=lab-session
```

The server responds with `101 Switching Protocols`. After that, HTTP rules no longer apply to the frames.

```mermaid
flowchart TD
  A["Client sends upgrade request with cookies"] --> B["Server validates Origin header"]
  B --> C{"Origin allowed?"}
  C -->|No| D["Reject handshake"]
  C -->|Yes| E["Authenticate session or token"]
  E --> F{"Authenticated?"}
  F -->|No| D
  F -->|Yes| G["Upgrade to WebSocket"]
  G --> H["Authorize every incoming message"]
```

The diagram shows four gates. Many implementations only perform the upgrade.

## 3. Technical internals: common issues

### Cross-site WebSocket hijacking

Because the browser attaches cookies to the handshake, a malicious site can open a WebSocket to the target. The server sees a valid session. If it does not check the `Origin` header, the attacker can send and receive messages as the victim. This is like cross-site request forgery on a persistent channel.

### Missing origin validation

The `Origin` header identifies the site that started the connection. The server should compare it with an allowlist. An absent or untrusted origin should be rejected. Note that non-browser clients can forge `Origin`, so it is a browser-focused control, not authentication.

### Authentication gaps

A WebSocket endpoint may be excluded from normal authentication middleware. The upgrade request must be authenticated, and the identity must be bound to the connection.

### Missing per-message authorization

Authentication at connection time is not enough. Each message may request a different object or action. Check authorization for every message, as described in [[BOLA-Web]].

### Unvalidated message content

Messages may carry JSON, commands, or file data. Apply the same validation as for HTTP input. Injection flaws can appear in message handlers.

### No rate limits or size limits

A persistent connection can send many messages or very large frames. Apply limits to frame size, message rate, and connection count. Unrestricted resource consumption is API4 in the API Security Top 10 2023.

### Token leakage in URLs

Some clients pass tokens in the WebSocket uniform resource locator (URL). URLs leak through logs and history. Prefer a cookie or a short-lived ticket exchanged during the handshake.

### Origin versus host confusion

A proxy may forward the handshake without preserving `Origin`. Test the deployed path, not only local code.

## 4. Root cause and affected components

The root cause is treating the WebSocket as a trusted extension of a logged-in page rather than a new entry point with its own trust boundary.

Affected components:

- Upgrade handler and handshake middleware.
- Origin validation logic.
- Message routers and handlers.
- Connection registry and session binding.
- Rate limiting and frame-size configuration.
- Client code that stores tokens.

## 5. Prerequisites and impact

For cross-site hijacking, the attacker needs the victim to visit a malicious page while logged in. For message abuse, the attacker needs a legitimate connection or a way to open one.

Impact includes unauthorized actions, data theft from streams, injection into downstream systems, and denial of service through resource exhaustion. Because the channel persists, abuse can continue until the connection closes.

## 6. Request and response flow

Illustrative malicious handshake from another origin:

```http
GET /ws HTTP/1.1
Host: 127.0.0.1:3000
Origin: http://attacker.example
Cookie: sid=victim-session
Upgrade: websocket
Connection: Upgrade
```

A secure server rejects this because the origin is not allowed. Illustrative corrected message handling:

```text
receive message -> verify sender identity -> authorize action -> validate fields -> act
```

These are illustrative lab examples.

## 7. Detection

Testing in an authorized lab:

1. Open the WebSocket from a page on a different local origin and confirm rejection.
2. Open it without a session and confirm rejection.
3. Send a message that requests another user's object and confirm denial.
4. Send malformed and oversized frames and confirm limits.
5. Send messages rapidly and confirm rate limits.
6. Confirm tokens are not present in the URL.
7. Review the deployed proxy path for header preservation.

Illustrative browser test in JavaScript:

```javascript
// Illustrative lab test from a page on a different local origin.
const ws = new WebSocket("ws://127.0.0.1:3000/ws");
ws.onopen = () => console.log("unexpectedly connected");
ws.onclose = () => console.log("closed");
```

A secure server closes the connection or rejects the handshake. Run this only against your own lab.

## 8. Prevention and mitigation

### Prevention

- Validate the `Origin` header against a strict allowlist during the handshake.
- Authenticate the upgrade request using a verified session or token.
- Bind connection state to the authenticated user.
- Authorize every message, including object-level checks.
- Validate message structure and field values.
- Apply frame-size, message-rate, and connection-count limits.
- Use TLS for the WebSocket connection, using `wss://`.
- Avoid tokens in URLs; use a short-lived handshake ticket.
- Log connection and message decisions.

### Mitigation

If hijacking is found, reject the offending origin, close affected connections, rotate sessions for affected users, and review actions taken through the channel.

## 9. Practical implementation

### Vulnerable Node.js `ws` server

```javascript
// VULNERABLE - lab demonstration only.
const { WebSocketServer } = require("ws");
const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (ws) => {
  ws.on("message", (raw) => {
    const msg = JSON.parse(raw);
    if (msg.type === "delete") {
      db.notes.delete(msg.id);            // no authorization
    }
  });
});
```

The server accepts any origin, has no authentication, and deletes any object by identifier.

### Corrected Node.js `ws` server

```javascript
// CORRECTED - origin, auth, per-message authorization, limits.
const { WebSocketServer } = require("ws");

const ALLOWED_ORIGINS = new Set(["http://127.0.0.1:3000"]);

const wss = new WebSocketServer({
  port: 8080,
  maxPayload: 16 * 1024,
  verifyClient: (info, done) => {
    const origin = info.req.headers.origin || "";
    if (!ALLOWED_ORIGINS.has(origin)) return done(false, 403, "Bad origin");
    const user = authenticateSession(info.req.headers.cookie);
    if (!user) return done(false, 401, "Unauthorized");
    info.req.user = user;
    done(true);
  }
});

wss.on("connection", (ws, req) => {
  const user = req.user;
  ws.on("message", async (raw) => {
    let msg;
    try { msg = JSON.parse(raw.toString()); }
    catch { return ws.close(1003, "Invalid JSON"); }
    if (msg.type === "delete") {
      const removed = await db.notes.destroy({
        where: { id: msg.id, ownerId: user.id }
      });
      ws.send(JSON.stringify({ ok: removed === 1 }));
    }
  });
});
```

`verifyClient` checks origin and authentication before the upgrade. `maxPayload` limits frame size. Each delete is scoped to the owner. Add a rate limiter around the message handler in production. Install with `npm install ws`.

### Django Channels pattern

```python
# CORRECTED - Channels consumer with origin and user checks.
from channels.generic.websocket import AsyncWebsocketConsumer
import json

class NotesConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        user = self.scope.get("user")
        if not user or not user.is_authenticated:
            await self.close(code=4401)
            return
        origin = dict(self.scope["headers"]).get(b"origin", b"").decode()
        if origin != "http://127.0.0.1:3000":
            await self.close(code=4403)
            return
        await self.accept()

    async def receive(self, text_data=None, bytes_data=None):
        user = self.scope["user"]
        msg = json.loads(text_data)
        if msg.get("type") == "delete":
            removed = await delete_owned_note(user, msg["id"])
            await self.send(json.dumps({"ok": removed}))
```

Django Channels exposes the authenticated user in `scope`. Check origin from the headers and authorize each message.

## 10. Testing method

1. Run the local WebSocket server on `127.0.0.1`.
2. Connect from an allowed origin with a valid lab session.
3. Connect from a different origin and confirm rejection.
4. Connect without a session and confirm rejection.
5. Send a delete message for another user's object and confirm denial.
6. Send an oversized frame and confirm the connection closes.
7. Confirm no token appears in the URL.

Illustrative command:

```bash
curl -s -i -H "Origin: http://attacker.example" \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: labkey" -H "Sec-WebSocket-Version: 13" \
  http://127.0.0.1:8080/ws | head -n 10
```

Expect a rejection status. This targets only the lab host.

## 11. Advanced considerations

Load balancers must support WebSocket upgrades and preserve headers. A proxy that strips `Origin` breaks validation. Test the full deployed path, not just the application in isolation.

Backpressure and resource limits matter at scale. A slow client can cause memory growth if messages queue without bound. Configure queues and close idle connections.

Authentication can be refreshed during a long-lived connection. Tokens may expire while the socket remains open. Decide a policy: close on expiry or re-authenticate periodically. Document the choice.

> [!important]+ Key takeaway
>
>A WebSocket is a new entry point, not a trusted pipe. Validate origin, authenticate the handshake, authorize every message, and apply size and rate limits. Test the deployed proxy path as well as the application.

## 12. Summary

WebSocket issues include cross-site hijacking, missing origin checks, authentication gaps, missing per-message authorization, and resource abuse. The root cause is treating the connection as trusted. Detect with cross-origin and cross-user tests in a lab. Prevent with origin allowlists, handshake authentication, message authorization, validation, and limits. Close affected connections during mitigation.

## Background and protocol differences

WebSocket was standardised in RFC 6455 to support persistent two-way communication. It begins with an HTTP upgrade and then switches to framed messages. The browser sends cookies on the handshake, which makes cross-site connection abuse possible.

Many request-based defences do not apply after the upgrade. Cross-Origin Resource Sharing does not govern WebSocket in the same way. Same-origin policy prevents the attacker from reading a cross-origin document but does not prevent opening a connection. The server must therefore validate origin explicitly.

Frameworks sometimes exclude the upgrade route from normal authentication middleware. The handshake must be authenticated, and the identity bound to the connection. Every message then needs its own authorization, because a single connection can request many different objects.

## Worked example in a local lab

A lab WebSocket server accepts any connection and deletes notes by identifier from message content. A student connects from a page on another local origin and successfully deletes a note. After the fix, the server checks the Origin header and the session cookie during the handshake, and each delete is scoped to the authenticated owner.

The student then sends a very large frame and confirms the server closes the connection because of the payload limit. A rate limit stops rapid message floods.

Illustrative origin check:

```javascript
// CORRECTED - reject unexpected origins at handshake.
const allowed = new Set(["http://127.0.0.1:3000"]);
function verifyClient(info, done) {
  const origin = info.req.headers.origin || "";
  if (!allowed.has(origin)) return done(false, 403, "Bad origin");
  const user = authenticate(info.req.headers.cookie);
  if (!user) return done(false, 401, "Unauthorized");
  info.req.user = user;
  done(true);
}
```

This is illustrative lab code using the `ws` package.

## Resource consumption

A persistent connection can send many messages or very large frames. Set a maximum payload size and cap the message rate. Limit the number of simultaneous connections per user. Without these controls, a single client can exhaust memory or CPU.

Slow clients create backpressure problems. If messages queue without bound, memory grows. Configure queue limits and close connections that fall too far behind.

Use `wss://` in production so messages are encrypted in transit. A plain `ws://` channel exposes data and tokens to observers.

## Authentication lifecycle

Tokens can expire while a connection remains open. Decide a policy and document it. Close the connection when the session expires, or re-authenticate periodically. A long-lived socket with a stale session can outlive the security decision that created it.

Avoid placing tokens in the connection URL. URLs appear in logs and history. Use a cookie or a short-lived ticket exchanged during the handshake.

## Comparison with HTTP controls

| Control | HTTP | WebSocket |
|---|---|---|
| CORS | Applies to reads | Not the same model |
| Origin check | Often unnecessary | Required at handshake |
| Authentication | Middleware per request | Handshake plus messages |
| Rate limiting | Per request | Per message and connection |

The table shows why a WebSocket endpoint needs its own review even when the HTTP side is hardened.

## Common mistakes and misconceptions

- Authenticating only at connection time.
- Trusting the Origin header as authentication.
- Placing tokens in the URL.
- Accepting unlimited frame sizes.
- Skipping message validation.
- Testing only the application and not the proxy path.

## Defence in depth checklist

1. Validate Origin against an allowlist.
2. Authenticate the handshake.
3. Authorize every message.
4. Validate message structure and fields.
5. Apply payload, rate, and connection limits.
6. Use TLS for the connection.
7. Decide and document token expiry behaviour.
8. Test cross-origin and cross-user cases in the lab.

## Deployment and operational notes

Test the full proxy path. A load balancer must support the upgrade and preserve the Origin header. A proxy that strips the header breaks validation. Verify with a connection from another local origin.

Apply limits at the connection level. Maximum payload size, message rate, and simultaneous connections prevent resource abuse. Slow clients need queue bounds and idle timeouts.

Use `wss://` in production. A plain channel exposes messages and tokens to observers.

## Trade-offs and residual risk

Fingerprint-based binding is not a control. Use origin and authentication as the gates and treat extra signals as risk indicators. A false positive should trigger a challenge, not a denial.

Token expiry during a long connection needs a documented policy. Close on expiry or re-authenticate periodically. An indefinitely open socket with a stale session is risky.

## Worked observation

Connect from an allowed origin with a valid session, then from a different origin and without a session. Confirm only the first succeeds. Send a foreign object identifier in a message and confirm denial. Send an oversized frame and confirm the connection closes.

## Review checklist

1. Validate Origin against an allowlist.
2. Authenticate the handshake.
3. Authorize every message.
4. Validate message structure.
5. Apply payload, rate, and connection limits.
6. Use TLS for the connection.
7. Decide token expiry behaviour.
8. Test cross-origin and cross-user cases.

## Detailed review notes

A WebSocket begins as an HTTP upgrade request and then becomes a persistent two-way channel. The browser sends cookies on the handshake, which makes cross-site connection abuse possible. Many request-based defences do not apply after the upgrade. The server must validate the connection explicitly and then treat every message as a separate request needing its own checks.

Cross-site WebSocket hijacking is the best-known issue. A malicious page opens a connection to the target while the victim is logged in. The browser attaches the session cookie. If the server does not check the Origin header, it accepts the connection and the attacker can send and receive messages as the victim. This is like cross-site request forgery on a persistent channel.

Origin validation compares the header against an allowlist during the handshake. A missing or unexpected origin should be rejected. The header is a browser-focused control, not authentication, because a non-browser client can forge it. Authenticate the handshake using a verified session or token and bind the identity to the connection.

Authorization must continue for every message. A connection can request many objects and actions. A check performed only at connection time cannot tell which object a later message targets. Apply object-level authorization in each message handler. See BOLA Web for the underlying pattern.

Message content needs validation just like HTTP input. Arguments may reach databases or commands. Apply parameterized queries and schema validation. Rate limits and payload size limits prevent a persistent connection from consuming excessive resources. Cap simultaneous connections per user as well.

Transport security matters. Use wss:// so messages and tokens are encrypted. Avoid placing tokens in the connection URL, which appears in logs and history. Use a cookie or a short-lived ticket exchanged during the handshake.

Token expiry during a long connection needs a policy. Close the connection when the session expires or re-authenticate periodically. An indefinitely open socket with a stale session outlives the decision that created it. Document the choice and test it.

Test the deployed path. A proxy must support the upgrade and preserve the Origin header. Connect from an allowed origin, from a foreign origin, and without a session. Then send a message for another user's object and an oversized frame. Each case should be denied or closed.

## Final verification note

Confirm that a connection from a foreign origin is rejected after the final deployment. A proxy change can strip the header and silently disable the check. Verify through the path clients actually use.

Keep the connection limits in configuration so they can be tuned with observed load. Rerun the oversized-frame test after a change.

Verify the upgrade path after any proxy update.

## References

- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455) — IETF. Accessed 2026-11-26.
- [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Cross-site WebSocket hijacking](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) — Mozilla. Accessed 2026-11-26.
- [ws npm package documentation](https://github.com/websockets/ws) — ws project. Accessed 2026-11-26.
- [Django Channels documentation](https://channels.readthedocs.io/) — Django Channels project. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
