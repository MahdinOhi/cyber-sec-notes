---
title: "RFC 4511 — Lightweight Directory Access Protocol (LDAP): The Protocol"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - ldap
  - directory
  - identity
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc4511
related_modules:
  - 11-Identity-and-Access-Management
  - 03-Network-Security
---

# RFC 4511 — Lightweight Directory Access Protocol (LDAP): The Protocol

> [!info]+ Key idea
>
> RFC 4511 defines the LDAP protocol elements, their semantics, and their encoding. It is the core protocol document of the LDAP version 3 technical specification and describes bind, search, modify, and the other directory operations.

## Verified identification

The metadata below was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 4511 |
| Exact title | Lightweight Directory Access Protocol (LDAP): The Protocol |
| Publication date | June 2006 |
| Editor | J. Sermersheim |
| Standardization status | Proposed Standard |
| Obsoletes | RFC 2251, RFC 2830, RFC 3771 |
| Updated by | No update relationship is listed on the info page |
| Official text | https://www.rfc-editor.org/rfc/rfc4511 |
| Official info page | https://www.rfc-editor.org/info/rfc4511 |

> [!note]+ One part of a specification set
>
> RFC 4511 is an integral part of the LDAP technical specification defined by RFC 4510. Other documents in the set cover directory structure, authentication, and string preparation. This note covers only the protocol as defined here.

## Why LDAP was rewritten

LDAP provides access to distributed directory services that follow the X.500 data and service models. It is a lighter protocol than the X.500 Directory Access Protocol, abbreviated DAP, on which its operations are based. RFC 4511 consolidates earlier LDAPv3 documents into a clearer specification and obsoletes RFC 2251, RFC 2830, and RFC 3771.

The document is explicit about which parts of older RFCs it replaces and which parts are replaced by companion documents. For example, portions of RFC 2251 are obsoleted by RFC 4512 and RFC 4513. That division matters when verifying a claim: not everything about LDAPv3 lives in one RFC.

## The protocol model

The general model is one of clients performing operations against servers. A client sends a request describing an operation, and the server performs the necessary actions in the directory. The server then returns a response when one is defined.

Operations are generally independent and are processed atomically, leaving the directory in a consistent state. There is no requirement for synchronous behavior. Requests and responses for several operations may be exchanged in any order. If synchronous behavior is needed, the client application must impose it.

Four layers are named in the document:

- Transport connection: the underlying transport service and its association.
- TLS layer: Transport Layer Security services used for security.
- SASL layer: Simple Authentication and Security Layer services used for security.
- LDAP message layer: the LDAP protocol data unit service.

The combination of these layers is called an LDAP session. This model explains why StartTLS is an LDAP operation rather than a separate port: it adds the TLS layer to an existing session.

## The message envelope

All protocol operations are carried in a common envelope called LDAPMessage. It contains a message identifier, a choice of protocol operation, and optional controls.

| Field | Purpose |
|---|---|
| messageID | A positive integer identifying the request. Responses carry the same value. Zero is reserved for unsolicited notifications. |
| protocolOp | The operation, such as bindRequest, searchRequest, or modifyRequest. |
| controls | Optional request or response controls that extend semantics. |

A client must not reuse a message identifier for a new request until the earlier request is finished. Servers must return a protocolError response and terminate the session when they receive an unrecognizable envelope or malformed encoding.

## Operations

The core operations are:

- Bind: authenticate the client and establish security associations.
- Unbind: terminate the LDAP session. Despite the name, this is the quit operation, not the opposite of bind.
- Search: request entries matching a complex filter.
- Modify: change attribute values of an entry.
- Add: create an entry.
- Delete: remove an entry.
- Modify DN: change the name or position of an entry.
- Compare: test whether an entry has a given attribute value.
- Abandon: cancel an outstanding operation.
- Extended: invoke an operation defined elsewhere, such as StartTLS.
- Intermediate Response: carry information during a multi-step operation.

The Search operation is the most complex. A SearchRequest carries a base object, a scope, alias dereferencing rules, size and time limits, a types-only flag, a filter, and an attribute selection. Scope values are baseObject, singleLevel, and wholeSubtree. Filter choices include and, or, not, equalityMatch, substrings, greaterOrEqual, lessOrEqual, present, approxMatch, and extensibleMatch.

## Distinguished names, attributes, and result codes

LDAPString values are UTF-8 encoded ISO-10646 characters. A distinguished name, abbreviated DN, is the encoded form defined in a companion document. An attribute description consists of an attribute type and zero or more options. An attribute value is an OCTET STRING encoded according to the syntax of its attribute type, and there is no defined size limit, so values can be very large.

The LDAPResult construct returns success or failure. Its resultCode enumeration includes success, operationsError, protocolError, timeLimitExceeded, sizeLimitExceeded, compareFalse, compareTrue, authMethodNotSupported, strongerAuthRequired, referral, invalidCredentials, insufficientAccessRights, noSuchObject, invalidDNSyntax, entryAlreadyExists, and other values. Servers may substitute result codes to prevent unauthorized disclosure, and clients must not rely on the diagnostic message text.

```mermaid
flowchart TD
  A["Client sends BindRequest"] --> B["Server returns BindResponse"]
  B --> C["Client sends SearchRequest with base, scope, filter"]
  C --> D["Server returns zero or more SearchResultEntry messages"]
  D --> E["Server returns SearchResultDone"]
  E --> F["Client sends UnbindRequest to close session"]
```

The diagram shows a typical sequence. Notice that one Search request can produce several entry responses followed by one final result. That is why clients cannot assume a single response per request.

## Bind and StartTLS

The Bind operation exchanges authentication information. A BindRequest carries a version number, a name, and an authentication choice. The choices are simple and SASL. The document notes that textual passwords should be prepared using the SASLprep profile of the stringprep algorithm before transfer.

StartTLS is an ExtendedRequest and ExtendedResponse pair. It upgrades an existing LDAP session to use TLS. After the TLS layer is established, the client and server can continue on the same transport connection. Security semantics of bind and TLS are detailed in a companion RFC, not fully in this one.

## Referrals and controls

A referral tells the client that the contacted server cannot perform the operation but that another server may be able to. The referral field contains one or more URIs. Clients that follow referrals must avoid loops and must not repeatedly contact the same server with the same request. The document states that clients must be able to handle at least ten nested referrals.

Controls extend the semantics of an operation. A control has a type, a criticality flag, and an optional value. If a server does not recognize a critical control, it must not perform the operation and must return unavailableCriticalExtension. If the control is not critical, the server must ignore it. This mechanism is the standard way LDAP features such as paged results are added.

## LDAP URLs and the root DSE

RFC 4511 defines the URI form used in referrals: the LDAP URL specified in a companion document. An LDAP URL can carry a distinguished name, a filter, a scope, attribute selections, and controls. When a referral arrives, the client uses the values in the URL to continue the operation, falling back to the original request values when parts are absent.

The root DSE, or DSA-Specific Entry, is an entry with an empty name that exposes server capabilities. A client can read attributes such as supportedLDAPVersion, supportedControl, and supportedExtension to learn what the server supports. This is the LDAP equivalent of capability discovery and is the reason a client can adapt to different servers without hard coding features.

## Schema awareness

Implementations must not display or attempt to decode an attribute value whose syntax is unknown. Instead, a client may retrieve the subschema of the source entry and read the attributeTypes descriptions. This rule prevents a client from misinterpreting binary values such as certificates or photographs.

Attribute values in a SET OF must be unique, and the set is unordered. Implementations must not rely on the ordering being repeatable. A client that assumes a particular order will eventually fail against a server with a different encoding implementation.

## Study path

Read Section 3 for the protocol model, Section 4.1 for the message envelope and common types, Section 4.2 through Section 4.14 for the operations, and Section 6 for security. A useful exercise is to capture a simple bind and search, then map each packet to the LDAPMessage fields. Another is to send a search with an unknown noncritical control and then the same search with a critical control, observing the difference in server behavior.

## Practical observation

```bash
# Query a local directory anonymously
ldapsearch -x -H ldap://127.0.0.1 -b "dc=lab,dc=example" "(objectClass=*)"

# Query with simple bind against a local lab server
ldapsearch -x -H ldap://127.0.0.1 -D "cn=admin,dc=lab,dc=example" -W -b "dc=lab,dc=example"

# Upgrade a session using StartTLS
ldapsearch -x -H ldap://127.0.0.1 -ZZ -b "dc=lab,dc=example" "(objectClass=*)"
```

Use a directory you control. The `-ZZ` option requires StartTLS to succeed. In Wireshark, the filter `ldap` shows the operations, and `ldap.messageID` lets you match requests to responses.

## Security considerations

- Simple bind without TLS sends credentials in a form that can be observed. Use StartTLS or LDAPS in production.
- Anonymous binds may expose directory content if access controls are weak.
- Referral following can lead a client to an attacker-controlled server if the client does not validate the target.
- Controls with criticality false may be ignored, so clients must not rely on them for security.
- Attribute values can be arbitrarily large, which creates memory and resource exhaustion risks.

Study these topics in `11-Identity-and-Access-Management/` and test only in a local directory.

## Relationship to other RFCs

RFC 4511 obsoletes RFC 2251, RFC 2830, and RFC 3771 and belongs to the RFC 4510 specification set. Within this vault it complements [[RFC-4120-Kerberos]] for authentication and [[RFC-9700-OAuth-Security]] for web authorization. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Extended operations and session handling

The ExtendedRequest and ExtendedResponse operations allow features to be added without changing the base protocol. Each extended operation has an object identifier that names it and an optional value. StartTLS is the extended operation defined in RFC 4511. Others, such as Password Modify, are defined elsewhere. An unsupported extended operation returns protocolError or another appropriate result code.

IntermediateResponse messages allow a server to send information during a multi-step operation. They carry a response name and an optional value. Clients that do not understand an intermediate response may ignore it, which is why new multi-step features can be introduced safely.

Session termination deserves attention. An UnbindRequest causes both client and server to gracefully terminate the LDAP session. When the transport connection closes, any uncompleted operations are abandoned where possible or completed without sending a response. A client must not assume that an uncompleted update succeeded or failed after the connection closes. That rule is essential when writing retry logic for directory updates.

## Limitations and common misconceptions

- This RFC defines the protocol, not schema design or directory deployment.
- Unbind is not the inverse of bind.
- A single Search request can yield several responses.
- It is a Proposed Standard.

## Related vault notes

- `11-Identity-and-Access-Management/`: directory services, authentication, and authorization.
- `03-Network-Security/`: TLS configuration and protocol abuse.
- `15-References-and-Resources/Cheat-Sheets/LDAP-Cheat-Sheet.md`: command reference.

This note records the protocol as published in 2006. Directory deployments often depend on companion specifications for schema, authentication, and naming. Verify which document defines a feature before adding it to a design.

## References

- [RFC 4511: Lightweight Directory Access Protocol (LDAP): The Protocol](https://www.rfc-editor.org/rfc/rfc4511) — RFC Editor, June 2006. Accessed 2026-11-27.
- [RFC 4511 info page](https://www.rfc-editor.org/info/rfc4511) — RFC Editor, status and obsoletes information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
