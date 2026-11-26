---
title: gRPC Fundamentals
aliases:
  - gRPC
  - gRPC API Security
tags:
  - web-security
  - api
  - grpc
  - rpc
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# gRPC Fundamentals

> [!info]+ Key idea
>
> gRPC is a high-performance remote procedure call framework that uses Protocol Buffers and HTTP/2. It is common in microservice environments, where services call each other many times. Its speed comes from binary encoding and connection reuse. Its security depends on strong transport protection and explicit service-to-service authorization, because the traffic is hard for humans and many tools to read.

## 1. Fundamentals: what gRPC is

gRPC is an open source remote procedure call framework originally developed at Google. It lets a client program call a method on a server program as if the method were local. The framework handles serialization, network transport, and method dispatch.

gRPC has two defining choices. First, it uses Protocol Buffers (protobuf) as the data format. Protocol Buffers is a language-neutral, platform-neutral mechanism for serialising structured data. It produces compact binary messages. Second, it uses HTTP/2 as the transport. HTTP/2 supports multiplexing, which means many requests share one connection without blocking each other.

A gRPC service is defined in a `.proto` file. The file describes messages and service methods. Code generators read the file and produce client stubs and server bases in the chosen language. The generated code gives developers type safety and removes hand-written parsing.

> [!note]+ Terminology
>
> A protobuf message is a structured record defined in a `.proto` file. A field is a named, typed value inside a message. A stub is generated client code that exposes remote methods as local calls. A service is a named collection of methods. A channel is a long-lived connection to a server. Unary means one request and one response. Streaming means a sequence of messages over one call.

### 1.1 A simple service definition

```protobuf
syntax = "proto3";

package bank.local;

service AccountService {
  rpc GetBalance (BalanceRequest) returns (BalanceReply);
}

message BalanceRequest {
  string account_id = 1;
}

message BalanceReply {
  double balance = 1;
}
```

This definition creates one service with one unary method. The `BalanceRequest` message has a string field with tag 1. The tag number is the wire identifier, so fields must never be renumbered once deployed. The `AccountService` method takes a request and returns a reply.

Security implications start here. Field tags are stable, but new fields can be added. A server built with a newer schema may accept fields that an older client never expected. A defensive server should still validate values such as `account_id` and authorize access to the account.

### 1.2 Why gRPC is popular

gRPC is fast. Binary messages are smaller than JSON, and HTTP/2 avoids opening a new connection for each call. This matters in microservice architectures where one user action may produce dozens of internal calls. gRPC also supports streaming, so a server can push a sequence of results to a client.

Developers like generated code. The contract lives in one `.proto` file, and both sides generate compatible code. This reduces protocol drift. The security benefit is strict typing. The security cost is that generated code can hide what happens on the wire, so developers may forget that every call crosses a trust boundary.

## 2. Architecture and technical internals

### 2.1 The HTTP/2 transport

gRPC rides on HTTP/2. Important HTTP/2 features include:

- Multiplexing, which allows many concurrent streams over one connection.
- Header compression, which reduces repeated header bytes.
- Server push, which lets a server send resources proactively.
- Binary framing, which replaces the text format of HTTP/1.1.

For security, the key point is that gRPC requires TLS for many deployments and for browser clients. A gRPC call typically uses the `POST` method and a content type of `application/grpc`. Status information is carried in trailers rather than in the body. Attackers who inspect only the body may miss error details.

> [!important]+ Verified standard
>
> Transport Layer Security version 1.3 is currently specified by RFC 9846, published in July 2026, which obsoletes RFC 8446. When a note discusses TLS 1.3 details, refer to RFC 9846 as the current document and mention RFC 8446 as the older specification. This status was verified on 2026-11-26.

### 2.2 Protobuf serialization

Protocol Buffers encodes each field as a tag and a value. Integers use variable-length encoding so that small numbers take few bytes. Strings are length-prefixed. The result is compact but not human-readable. An attacker who wants to tamper with a message must understand the wire format, but this is only a small barrier. Obscurity is not security.

Deserialization must be bounded. A message with an enormous declared string length could force the server to allocate large memory. Generated libraries usually include limits, but applications should still cap request size. The note [[API-Request-Limits]] explains request size controls.

### 2.3 The four call types

gRPC supports four patterns.

| Pattern | Client | Server | Typical use |
|---|---|---|---|
| Unary | One message | One message | Simple lookup |
| Server streaming | One message | Many messages | Large result sets, progress updates |
| Client streaming | Many messages | One message | Uploads, aggregation |
| Bidirectional streaming | Many messages | Many messages | Chat, real-time sync |

Each pattern changes the authorization problem. A unary call is checked once. A streaming call must consider whether authorization can change during a long-lived stream. A user whose permission is revoked mid-stream should stop receiving data. Applications must re-check on a schedule or close the stream on revocation events.

```mermaid
flowchart LR
  A["Client builds stub call"] --> B["Protobuf serializes request"]
  B --> C["HTTP/2 stream over TLS"]
  C --> D["Server deserializes request"]
  D --> E["Interceptor authenticates caller"]
  E --> F["Interceptor authorizes method"]
  F --> G["Service method runs"]
  G --> H["Protobuf serializes reply"]
  H --> I["Client stub returns reply"]
```

The figure shows the gRPC request path. Interceptors are middleware that run before the method. They are the right place for authentication, authorization, logging, and limits. A method that runs without interceptors is a security gap.

### 2.4 Interceptors and gateways

An interceptor is gRPC's version of middleware. It can inspect metadata, verify tokens, record logs, and reject calls. A gateway such as grpc-gateway can expose a gRPC service as JSON over HTTP for browser clients. The gateway becomes another trust boundary. It must translate authorization decisions correctly, or a client may use the JSON route to bypass a gRPC interceptor.

## 3. Security analysis

### 3.1 Attack surface

The gRPC attack surface includes:

- The `.proto` contract, which lists every service and method.
- Metadata headers, which often carry tokens.
- The binary body, which can carry oversized or malformed values.
- Long-lived streams, which can hold resources.
- Interceptors, which may be missing or misordered.
- Gateways, which translate between protocols.

Because gRPC traffic is binary, many security tools inspect it poorly. An attacker benefits from this visibility gap. A defender must configure tools that understand gRPC or rely on application-level logging.

### 3.2 Root causes

Common causes of gRPC failures:

1. TLS is disabled on internal channels, exposing tokens and data to network observers.
2. Metadata tokens are trusted without verification.
3. Authorization is applied only at the gateway, so direct gRPC calls bypass it.
4. Request and message sizes are unbounded, allowing memory exhaustion.
5. Streams are never closed or re-authorised, allowing indefinite resource use.

### 3.3 Impact

An attacker who reaches an internal gRPC service may call administrative methods, read another service's data, or exhaust memory through large messages. In a microservice environment, one compromised service can move laterally through gRPC calls. The note [[Service-to-Service-Authorization]] explains how to limit this movement.

### 3.4 Detection and prevention

Detection relies on interceptors that log method names, caller identity, and decisions. Network monitoring should understand HTTP/2 and gRPC content types. Prevention follows these steps.

1. Require TLS on every channel, including internal ones. Use mutual TLS where both sides must prove identity, as covered in [[Mutual-TLS]].
2. Verify tokens in an interceptor before the method runs.
3. Authorize each method against the verified caller, not against a metadata field that the client can set.
4. Cap request size, message size, and stream duration.
5. Re-authorise long streams or close them on revocation.
6. Apply the same controls at gateways and direct endpoints.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 An insecure gRPC server in Python and a secure interceptor

The insecure server below accepts calls with no check.

```python
# INSECURE: no authentication or authorization interceptor
import grpc
from concurrent import futures
import account_pb2
import account_pb2_grpc

class AccountService(account_pb2_grpc.AccountServiceServicer):
    def GetBalance(self, request, context):
        return account_pb2.BalanceReply(balance=100.0)

server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
account_pb2_grpc.add_AccountServiceServicer_to_server(AccountService(), server)
server.add_insecure_port('127.0.0.1:50051')
server.start()
server.wait_for_termination()
```

This code binds to the loopback address, which limits exposure on a developer machine, but it uses `add_insecure_port` and performs no checks. In a container network another service could call it freely. The fix is to add an interceptor and use TLS credentials.

```python
# SECURE: interceptor verifies a token and authorizes the method
import grpc
from concurrent import futures

class AuthInterceptor(grpc.ServerInterceptor):
    def intercept_service(self, continuation, handler_call_details):
        metadata = dict(handler_call_details.invocation_metadata)
        token = metadata.get('authorization', '')
        if not verify_token(token):
            def deny(request, context):
                context.abort(grpc.StatusCode.UNAUTHENTICATED, 'missing credentials')
            return grpc.unary_unary_rpc_method_handler(deny)
        return continuation(handler_call_details)

server = grpc.server(
    futures.ThreadPoolExecutor(max_workers=10),
    interceptors=(AuthInterceptor(),)
)
account_pb2_grpc.add_AccountServiceServicer_to_server(AccountService(), server)
server.add_secure_port('127.0.0.1:50051', server_credentials)
```

The secure version registers an interceptor that runs before every method. The `verify_token` function must validate a signed token from a trusted issuer. The `add_secure_port` call requires server credentials built from a local development certificate. A common error is reading metadata keys with the wrong case. gRPC normalises metadata keys to lowercase. Another error is trusting a metadata field such as `x-user-id` without verification. Generate the stub code with `python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. account.proto`. Install dependencies with `pip install grpcio grpcio-tools`.

### 4.2 Node.js gRPC server with a check on caller identity

```javascript
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDefinition = protoLoader.loadSync('account.proto');
const proto = grpc.loadPackageDefinition(packageDefinition).bank.local;

function getBalance(call, callback) {
  const meta = call.metadata.get('authorization')[0];
  if (!meta || !verifyToken(meta)) {
    return callback({ code: grpc.status.UNAUTHENTICATED, details: 'missing credentials' });
  }
  const accountId = call.request.account_id;
  if (!ownsAccount(call.user, accountId)) {
    return callback({ code: grpc.status.PERMISSION_DENIED, details: 'forbidden' });
  }
  callback(null, { balance: 100 });
}

const server = new grpc.Server();
server.addService(proto.AccountService.service, { GetBalance: getBalance });
server.bindAsync('127.0.0.1:50051',
  grpc.ServerCredentials.createSsl(serverCert, privateKey, null),
  () => server.start());
```

This code checks a token from metadata and then authorizes the account. The insecure alternative omits both checks and uses `createInsecure`. The secure version uses server credentials and returns standard gRPC status codes. Install dependencies with `npm install @grpc/grpc-js @grpc/proto-loader`. Illustrative error output is a status of `UNAUTHENTICATED` with details `missing credentials`. This output is not captured evidence.

### 4.3 Testing a local call with grpcurl

```bash
grpcurl -plaintext -d '{"account_id":"1001"}' 127.0.0.1:50051 bank.local.AccountService/GetBalance
```

This command calls the local service. The `-plaintext` flag disables TLS and should be used only against a local development server. The `-d` flag supplies the JSON representation of the request. Against the insecure server the illustrative response is `{"balance":100}`. Against the secure server the call fails with an unauthenticated status until a valid token is supplied in metadata. This output is illustrative and not captured evidence. Do not use `-plaintext` against any remote target.

## 5. Advanced topics

### 5.1 Mutual TLS in service meshes

A service mesh can issue a certificate to every service and enforce mutual TLS automatically. Both sides prove identity, so a client certificate can carry the service identity used for authorization. The note [[Service-Meshes]] explains the architecture, and [[Mutual-TLS]] explains the certificate exchange. This removes token handling from application code but adds operational complexity. Certificate rotation and revocation must work correctly.

### 5.2 gRPC-Web and browsers

Browsers cannot speak raw HTTP/2 gRPC. gRPC-Web is a wrapper that allows browser calls through a proxy. The proxy translates between gRPC-Web and gRPC. It becomes a trust boundary and must preserve identity information. A misconfigured proxy may allow a browser to set metadata that impersonates an internal service. The note [[API-CORS]] explains browser cross-origin rules that interact with this design.

### 5.3 Rate limiting and streaming

Standard HTTP rate limiting may count one HTTP request, while a gRPC stream carries many messages. A limit based only on connection count can miss abuse. Limits should count messages, bytes, and stream duration. The note [[Gateway-Rate-Limiting]] explains gateway controls.

### 5.4 Research and current practice

Research on gRPC security focuses on transport misconfiguration, metadata spoofing, and observability gaps. Because binary frames are hard to inspect, many organisations add a logging sidecar that decodes messages. Sensitive fields must be redacted before logging. The note [[Distributed-Tracing]] explains how traces connect calls across services without exposing raw payloads.

> [!important]+ Key takeaway
>
> gRPC provides fast typed remote calls over HTTP/2 with Protocol Buffers. Interceptors are the correct place for authentication, authorization, logging, and limits. Use TLS on every channel, verify tokens from metadata, authorize each method, cap message and stream size, and re-authorise long streams. Treat gateways as separate trust boundaries, because a control applied only there can be bypassed by a direct gRPC call.

## 6. Summary

gRPC is a binary RPC framework built on Protocol Buffers and HTTP/2. Services and messages are declared in a `.proto` file, and stubs are generated for each language. It supports unary and three streaming patterns. Security depends on TLS, verified metadata tokens, method authorization in interceptors, and bounded messages and streams. Python and Node.js examples show an insecure server and its secure counterpart. gRPC-Web and service meshes introduce extra boundaries that need the same controls.

## 7. Extended analysis: operating gRPC securely

gRPC behaves differently from JSON APIs in ways that affect daily security work. A call travels over a long-lived HTTP/2 connection. Metadata carries credentials. Trailers carry status. The body is binary. Each of these differences changes how a defender configures tools, writes logs, and tests controls. A team that treats gRPC exactly like REST will miss important details.

The first change is visibility. A proxy that logs JSON bodies sees nothing useful in a gRPC message. A security tool must understand the `application/grpc` content type and the length-prefixed frame format. Many organisations add a logging sidecar that decodes messages and redacts sensitive fields before writing them. The note [[Distributed-Tracing]] explains how trace identifiers can connect calls without exposing payloads. A useful rule is to log method names, caller identity, status codes, and durations while omitting message bodies unless a specific investigation requires them.

The second change is client identity. Metadata is a set of key-value pairs attached to a call. A key named `authorization` is common. An attacker can set any metadata key on a call, so the server must verify the value. A more robust design uses mutual TLS and derives identity from the client certificate. The note [[Mutual-TLS]] explains the exchange. A service mesh can issue certificates automatically, as described in [[Service-Meshes]]. When both a token and a certificate are present, decide which one is authoritative and document the choice.

The third change is connection reuse. A single HTTP/2 connection carries many concurrent streams. A rate limit that counts connections sees one client and misses thousands of calls. Limits must count messages, bytes, and stream duration. The note [[Gateway-Rate-Limiting]] explains gateway controls. A gateway that understands gRPC can apply limits per method. An application interceptor can apply limits per caller. Both are useful because internal callers may bypass the gateway.

The following commands call a local service with a development certificate. The certificate and key are generated locally and must never be used outside the lab.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout dev-key.pem -out dev-cert.pem -days 30 -subj '/CN=localhost'
grpcurl -cacert dev-cert.pem -d '{"account_id":"1001"}' localhost:50051 bank.local.AccountService/GetBalance
grpcurl -cacert dev-cert.pem -H 'authorization: dummy-token' -d '{"account_id":"1001"}' localhost:50051 bank.local.AccountService/GetBalance
```

The first command creates a self-signed certificate for local testing. The second calls the service without credentials and should receive an unauthenticated status. The third includes a dummy token, which a verifying server should also reject. The `-cacert` flag supplies the trust anchor, `-H` adds metadata, and `-d` supplies the request body. Illustrative output is an `UNAUTHENTICATED` status with details `missing credentials`. This output is not captured evidence. Verify it against the running service.

A common error is using the `-plaintext` flag against anything beyond a local process. That flag disables transport security and exposes metadata. Another error is trusting a metadata key such as `x-user-id`. A client chooses that value freely. Identity must come from a verified token or certificate. A third error is omitting message size limits, which lets a caller send a large string field and exhaust memory. Generated libraries often include defaults, but the application should set explicit bounds.

| Area | Insecure default | Secure practice |
|---|---|---|
| Transport | Plaintext port | TLS with verified certificates |
| Client identity | Metadata field from client | Verified token or client certificate |
| Method access | Any method callable | Authorization interceptor per method |
| Message size | Unlimited | Explicit maximum receive size |
| Stream duration | Unlimited | Deadline and periodic re-authorization |
| Logging | Full payload | Method, identity, status, duration |
| Gateway | Counts connections | Counts messages and bytes |

Streaming introduces a subtle authorization problem. A stream may run for minutes. A user whose permission is revoked during that time continues to receive data unless the server re-checks. A secure implementation sets a deadline and re-evaluates permission at intervals or closes the stream on a revocation event. This is similar to the revocation difficulty of long-lived tokens, covered in [[Stateless-Communication]].

A final operational point is dependency management. gRPC frameworks and Protocol Buffers compilers are libraries with their own vulnerabilities. Pin versions and monitor advisories. Generated code is part of the attack surface because it performs deserialization. Review generated options such as unknown field handling. A tolerant reader that keeps unknown fields can behave differently from the service that produced the message. That difference is a parser differential, covered in [[Parser-Differential-Behavior]].

## References

- [gRPC documentation](https://grpc.io/docs/) - gRPC project, Cloud Native Computing Foundation. Accessed 2026-11-26.
- [Protocol Buffers documentation](https://protobuf.dev/) - Google. Accessed 2026-11-26.
- [gRPC authentication guide](https://grpc.io/docs/guides/auth/) - gRPC project. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) - Internet Engineering Task Force. 2026. Accessed 2026-11-26.
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [gRPC-Web documentation](https://github.com/grpc/grpc-web) - gRPC project. Accessed 2026-11-26.
- [grpcurl repository](https://github.com/fullstorydev/grpcurl) - Full Story Development. Accessed 2026-11-26.
