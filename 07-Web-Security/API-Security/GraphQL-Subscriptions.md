---
title: "GraphQL Subscriptions"
aliases:
  - GraphQL Subscriptions
tags:
  - web-security
  - api-security
  - graphql
  - websockets
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Subscriptions

> [!info]+ Key idea
>
> A GraphQL subscription keeps a connection open and pushes events to a client. It is a long-lived read operation over WebSocket. Security must be applied when the stream is opened, for every event delivered, and when the connection is closed.

## 1. Fundamentals

### What a subscription does

A query returns one response. A subscription asks the server to send a response each time a particular event occurs. A client might subscribe to new messages in a chat room, changes to an order status, or updates to a dashboard.

```graphql
subscription OrderUpdates {
  orderUpdated(orderId: "7") {
    id
    status
    updatedAt
  }
}
```

The server keeps the connection open. When an event matching `orderId` 7 happens, it runs the subscription resolvers and pushes a result. This is a different lifecycle from a request and response. Authentication, authorization, and resource limits must cover the entire lifetime of the stream.

### Transport

Subscriptions usually travel over WebSocket. The client first makes an HTTP upgrade request, and the connection then carries messages in both directions. Some implementations support Server-Sent Events as an alternative. The HTTP request that starts the upgrade is the only moment when ordinary headers such as `Authorization` are available. After the upgrade, the client may send messages that include re-authentication tokens.

Because the upgrade request is a normal HTTP request, gateways can validate the token at that point. They cannot easily inspect each event unless they understand the WebSocket subprotocol. That is why authorization inside the subscription resolver is still required.

### Simple examples

1. A client subscribes to all order updates with no filter. The server sends events for every tenant.
2. A token expires after an hour but the stream continues indefinitely.
3. A client opens thousands of subscriptions from one connection, exhausting server memory.
4. A subscription resolver returns a full user object including fields the client did not request.
5. A client subscribes to another user's private channel by changing an identifier.

> [!warning]+ Opening the stream is not the same as authorising every event
>
> A client may be allowed to subscribe at the start and later lose access to the data. Each event must be checked against the current policy, or the stream must be closed when permissions change.

### Terminology

| Term | Meaning |
|---|---|
| WebSocket | A protocol that provides a persistent, full-duplex connection over HTTP. |
| Upgrade | The HTTP exchange that switches a connection to WebSocket. |
| Pub/Sub | Publish and subscribe, a messaging pattern where events are sent to subscribers. |
| Backpressure | Slowing delivery so a slow client is not overwhelmed. |
| Heartbeat | A periodic message that keeps a connection alive and detects failure. |
| Fan-out | Sending one event to many subscribers. |

## 2. Technical Internals

### Subscription lifecycle

A subscription has five stages:

1. The client sends an HTTP upgrade request with credentials.
2. The gateway or server authenticates the connection and establishes the WebSocket.
3. The client sends a subscription document with variables.
4. The server validates the document, authorises the filter, and registers a listener.
5. Events arrive, resolvers produce results, and the server pushes them until the client or server closes the stream.

Each stage has a control. Stage two validates the token. Stage four checks that the requested filter is within the principal's scope. Stage five applies field policy and resource limits. Stage three also needs input validation: a filter variable is attacker-controlled.

```mermaid
flowchart TD
  C["Client sends HTTP upgrade"] --> A["Validate token on upgrade"]
  A --> W["Establish WebSocket connection"]
  W --> S["Client sends subscription document"]
  S --> V["Validate document and filter"]
  V --> X{"Filter within principal scope?"}
  X -- "No" --> F["Close stream and log"]
  X -- "Yes" --> L["Register event listener"]
  L --> E["Event arrives"]
  E --> P["Apply field policy"]
  P --> O["Push result to client"]
```

The diagram shows both a gate at connection time and a check at event time. A design that only performs the first gate misses revocation and filter changes.

### Filter authorization

The filter arguments of a subscription are as important as the identifier of a query. A client that subscribes to `orderUpdated(orderId: "7")` must own order 7. A client that subscribes with no filter may receive events for all tenants, which is often a cross-tenant data leak. A safe implementation derives the filter from the principal when possible: subscribe to "my orders" rather than accepting an order identifier.

```python
# Local illustration of subscription filter policy
def on_subscribe(root, info, order_id=None):
    principal = info.context["principal"]
    if order_id is not None:
        order = database.get_order(order_id)
        if order is None or order.owner_id != principal.id:
            raise PermissionError("not allowed")
        return order_stream(order_id)
    return order_stream_for_principal(principal.id)
```

This resolver depends on a lab `database` and an `order_stream` helper. It validates an explicit identifier against the principal and otherwise builds a stream scoped to the principal. Expected behaviour is that another user's identifier is rejected. The same check must be repeated when an event is delivered if ownership can change.

### Event delivery and field policy

A subscription result is shaped like a query result. Each field in the selection set has a resolver, and each resolver must apply the same field policy as in a query. A common mistake is to implement policy for queries and mutations but treat subscription fields as internal. An attacker can request any field in the schema in a subscription, so the gap is real.

### Resource management

Every open subscription consumes memory, a socket, and a listener registration. A client can open many subscriptions on one connection or many connections. Controls include a maximum number of subscriptions per connection, a maximum number of connections per principal, message size limits, heartbeat timeouts, and a global cap on listeners. Backpressure prevents a slow client from accumulating an unbounded queue of undelivered events.

## 3. Security Analysis

### Root causes

1. No authentication on the upgrade request.
2. Authorization checked only when the stream opens, not per event.
3. A caller-supplied filter that is not scoped to the principal.
4. Missing field policy on subscription results.
5. No limits on connection count, subscription count, or queue size.
6. Tokens that expire while the stream stays open.
7. Events containing data from other tenants because the pub/sub channel is global.

### Prerequisites

An attacker needs a WebSocket client and a valid token if one is required. WebSocket tooling is widely available in browsers and command line clients. Because the connection is long-lived, an attacker can keep probing without repeating the HTTP handshake.

### Exploitation mechanism

The attacker opens a connection and sends documents with different filters. A response reveals whether the filter was accepted and what data arrives. If a global channel is used, the attacker may receive another tenant's events without any filter. If the token is not rechecked, the attacker continues receiving data after logout or role removal. If there is no connection cap, the attacker opens many streams to exhaust capacity.

### Impact

Impact includes real-time disclosure of private events, cross-tenant leakage, continued access after revocation, and denial of service through resource exhaustion. Because events arrive continuously, a leak can be larger than a single query response.

### Detection and prevention

Log connection establishment, subscription documents, filter values with secrets redacted, and the principal. Alert on many subscriptions from one principal, on a connection that outlives its token, and on rejected filter attempts. Prevent with authentication at upgrade, filter authorization at subscribe and per event, field policy on every resolver, token expiry enforcement with periodic rechecks, and strict resource caps. See [[GraphQL-Authorization]] and [[API4-2023-Unrestricted-Resource-Consumption]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn websockets requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with WebSocket support and a dummy event stream. Expected output is a local startup line, which is illustrative. Events are generated locally with dummy data.

### A Python subscription client

```python
import asyncio
import json
import websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:8000/graphql",
                                  additional_headers={
                                      "Authorization": "Bearer <lab-token>"}
                                  ) as ws:
        await ws.send(json.dumps({
            "type": "subscribe",
            "payload": {"query": "subscription { orderUpdated(orderId: \"7\") { id status } }"},
        }))
        message = await asyncio.wait_for(ws.recv(), timeout=10)
        print(message)

asyncio.run(main())
```

This script connects to the local WebSocket endpoint, sends a subscription document, and prints one message. Install `websockets` first. A secure server rejects the document when order 7 does not belong to the token's principal. The printed value is illustrative; run the lab to see the real message. Do not connect to a production WebSocket.

### A filter rejection check

```python
import json
import asyncio
import websockets

DOC = "subscription { orderUpdated(orderId: \"999\") { id status } }"

async def main():
    async with websockets.connect("ws://127.0.0.1:8000/graphql") as ws:
        await ws.send(json.dumps({"type": "subscribe",
                                  "payload": {"query": DOC}}))
        print(await asyncio.wait_for(ws.recv(), timeout=5))

asyncio.run(main())
```

This script attempts to subscribe with an identifier that does not belong to the client. A corrected server returns an error message and does not register a listener. The output is an expected class, not captured output.

### Gateway considerations

A gateway can authenticate the upgrade request and cap connection counts. It can also inspect the first subscription document if it understands the subprotocol. Deep field policy remains the GraphQL server's job. Some deployments use a dedicated WebSocket proxy that enforces connection limits and idle timeouts before forwarding to the application.

## 5. Advanced Topics

### Reauthentication and expiry

A long-lived stream outlives a typical access token. Three designs are common: close the stream when the token expires, require the client to send a refreshed token periodically, or issue a long-lived stream token with a narrow scope. The first is simplest and safest. The second supports seamless user experience but needs careful handling of the refresh message. The third reduces complexity but extends the value of a stolen token, so the scope must be minimal.

### Fan-out architecture

Production subscriptions use a pub/sub broker. Events are published to channels that correspond to a tenant, a user, or a resource. Authorization determines which channels a principal may join. A global channel is dangerous because every subscriber receives every event. Prefer per-principal channels or a broker feature that filters by claim. When an event leaves the broker, the subscription resolver still applies field policy.

### Backpressure and slow clients

A client that cannot keep up accumulates undelivered events. A bounded queue with a drop or close policy prevents unbounded memory growth. A slow consumer should be disconnected rather than allowed to affect the service. These are availability controls but they also limit how much data an attacker can buffer by opening many streams.

### Relationship to other notes

Subscriptions combine ideas from [[GraphQL-Queries-and-Mutations]], [[GraphQL-Authorization]], and [[API4-2023-Unrestricted-Resource-Consumption]]. They are a reminder that a security decision has a lifetime. A query decision lasts one response. A subscription decision lasts as long as the stream, which makes revocation and rechecks essential.

> [!note]+ What was not tested
>
> The WebSocket scripts are lab illustrations written for this note. They were not executed. Message formats depend on the server implementation and library version.

### Worked example: a private notification stream

A messaging product wants to push new messages to a user. The safe design derives the channel from the authenticated principal. The client sends `subscription { myMessages { id body from } }` with no identifier argument. The server reads the subject from the validated token and registers a listener on a channel named for that subject. An attacker cannot name another channel because the document has no argument to change.

An unsafe design uses `subscription { messages(userId: "7") { ... } }`. The client chooses the identifier. If the resolver does not compare it with the principal, the attacker receives another user's messages. Even with a check at subscription time, a channel registered for user 7 may keep delivering events after the principal loses access. A per-event check or a revocation message that closes affected streams is needed.

The same example shows field policy. If `from` returns a user object with an `email` field in the schema, the attacker can add `email` to the selection set. The subscription resolver must apply the same field authorization as a query. The stream is not a private implementation detail; it is another way to ask the schema for data.

### Connection lifecycle controls in practice

A robust server sets four numbers. The maximum connections per principal stops one account from opening thousands of sockets. The maximum subscriptions per connection stops one socket from registering thousands of listeners. The idle timeout closes connections that send no messages and receive no heartbeats. The maximum queue length bounds undelivered events for a slow client. These numbers belong in configuration with a review date, exactly like the limits in [[API8-2023-Security-Misconfiguration]].

The close path matters as much as the open path. When a connection closes, the server must remove every listener registered for it. Leaked listeners cause events to be delivered to a dead connection and consume memory. A stress test that opens and closes many subscriptions detects the leak. Run that test in the local lab, never against a shared service.

### Testing a subscription like a query

Security testing of subscriptions mirrors query testing with an added lifecycle dimension. Send a document with a filter that names another user's object. Add a field to the selection set that should be denied. Open many subscriptions and measure whether limits apply. Keep a connection open past token expiry and check whether events continue. Close the connection abruptly and confirm that listeners are removed. A test suite that covers these five cases catches the common failures. See [[GraphQL-Security-Testing]] for the broader workflow.

### Relationship to availability

Subscriptions are long-lived, which makes them a convenient tool for resource exhaustion. One client can hold many connections while doing nothing. Connection limits, heartbeats, and idle timeouts are availability controls with security value. They are described further in [[API4-2023-Unrestricted-Resource-Consumption]] and [[Gateway-Rate-Limiting]].

### Applied context

This section applies the ideas above to GraphQL subscriptions. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses long lived event streams, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

The fastest way to learn this material is to make the failure visible. On the local mock, create the smallest possible version of the feature this note discusses. Give it one endpoint, one record, and two identities. Exercise the normal path first so the baseline is clear. Then introduce the single change that breaks the assumption: a different identity, a different object, an unexpected field, or a value beyond the allowed range.

Watch what the server does. Does it reject the request before doing work, or after? Does the error describe the internal reason? Does the state change anyway? Each answer maps to a control described in this note. When an answer surprises you, trace the request through the layers discussed in the internals section and find the decision that was missing.

Finish by correcting the mock and rerunning both cases. The corrected behaviour should be obvious from the pair of results. Keeping this small lab alongside the notes turns abstract guidance into something you can reason about from memory.

### What the client controls

The most common conceptual error in API security is treating the client as a partner in enforcement. A client can cooperate, but it cannot be relied upon. It can be replaced by a script that sends the same request with different values. Those values are the raw material of most API attacks.

Make a habit of marking every request value that the caller can influence. Path segments, query parameters, headers, cookies, and body fields all qualify. Even a value the frontend never displays qualifies, because an attacker can add it. The server side check must exist for each value that influences a security decision.

This principle explains why the controls in this note belong on the server even when they feel redundant. A duplicate server side check is cheap. A missing one can expose data to every user at once.

### Common mistakes in review

Teams often assume that a control applied at one layer covers the whole request path. A gateway can reject an anonymous request but cannot judge object ownership. An application can check ownership but may forget a rate limit. A database can scope a query but cannot decide whether an external callback came from the expected sender. Each layer sees only part of the picture.

Write down which layer makes which decision. A gap in that document is a gap in the design. When a new feature arrives, add its decisions to the same document before code is written. This takes minutes and prevents the long debugging sessions that follow a missing check.

The final common mistake is treating documentation as a control. Documentation helps reviewers and testers, but it does not stop a request. Only enforcement points stop requests. Keep the documentation accurate so reviewers know what to expect, then verify by sending the request.

### Operational checklist

For day to day operation, watch a few concrete signals. A rise in rejected requests from one principal may mean probing. A rise in successful requests from a principal that rarely uses a feature may mean a stolen credential. A change in average request size or shape may mean a new client or a new attack. An unexpected destination in outbound logs may mean a server side request forgery attempt.

Keep a small set of dashboards that show these signals with identity and request id. A dashboard that shows only total traffic will miss all of them. Link the dashboard to the log records so an analyst can move from a signal to the individual decision quickly.

Review the thresholds after a month of baseline data. A threshold chosen before data exists is a guess. Record why each value was chosen so a future operator can tell whether it is still appropriate.

### How this fails in production

The most dangerous production failure is a control that exists but does not run on every path. A check placed in one handler misses a sibling handler. A middleware configured for one route group misses another. A gateway rule applied to one hostname misses an old hostname that still resolves. Attackers find these gaps by comparing behaviour across paths.

Prevent them by placing the decision in a shared component that every path must pass through, and by testing from outside the application. An internal unit test proves the function works; an external request proves the function is wired in. Both are needed.

After a fix, verify the paths that were not changed. A correction to one version should be checked against every version. A rule added at the edge should be checked against a direct backend address. This habit catches the bypasses that are otherwise discovered by an attacker.

## References

- [GraphQL specification — Subscriptions](https://spec.graphql.org/October2021/#sec-Subscription) — GraphQL Foundation. Accessed 2026-11-26.
- [RFC 6455 — The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455) — IETF. 2011. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Apollo documentation — Subscriptions](https://www.apollographql.com/docs/graphql/subscriptions) — Apollo. Accessed 2026-11-26.
- [MDN — WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) — Mozilla. Accessed 2026-11-26.
- [GraphQL over WebSocket protocol](https://github.com/graphql/graphql-over-http/blob/main/spec/GraphQLOverWebSocket.md) — GraphQL Foundation. Accessed 2026-11-26.
- [Python websockets documentation](https://websockets.readthedocs.io/) — websockets maintainers. Accessed 2026-11-26.
- [CWE-613: Insufficient Session Expiration](https://cwe.mitre.org/data/definitions/613.html) — MITRE. Accessed 2026-11-26.
