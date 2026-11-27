---
title: Single Logout Service
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - logout
  - slo
  - sessions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Profiles
  - OASIS SAML 2.0 Core
---

# Single Logout Service

> [!info]+ Key idea
>
> The single logout service is the SAML component that terminates sessions across several systems. It uses `LogoutRequest` and `LogoutResponse` messages and the session index recorded at login to find the sessions that belong to one user.

Logging out of one application should ideally log the user out of all applications reached through the same identity provider. SAML defines the Single Logout profile to make this possible. This note describes the service, its messages, and the practical reasons why logout is harder than login. The complete profile is in [[26-Single-Logout-Profile]].

## 1. Why logout needs a protocol

A local logout only clears a cookie at one SP. The IdP session often remains, and other SP sessions remain too. A user who walks away from a shared computer may still be signed in elsewhere.

SAML solves this by letting any participant send a `LogoutRequest`. The IdP and each SP keep track of session identifiers. When a logout starts, the messages fan out to all participants holding a session for that principal.

The design has an important limitation. SAML cannot force a browser to forget a cookie it will never visit again. Logout is only as complete as the cooperation of every participant.

## 2. Logout messages

SAML 2.0 defines two messages for logout.

### 2.1 LogoutRequest

`LogoutRequest` extends `RequestAbstractType`. It has these attributes in addition to the common `ID`, `Version`, `IssueInstant`, `Destination`, and `Consent`.

- `NotOnOrAfter` — optional. The time after which the request must not be honoured.
- `Reason` — optional. A URI that explains why the logout happened.

The request contains an identifier for the principal (`BaseID`, `NameID`, or `EncryptedID`) and zero or more `SessionIndex` elements. The session index values come from the `AuthnStatement` of the original assertions.

### 2.2 LogoutResponse

`LogoutResponse` extends `StatusResponseType`. It carries a `Status` and the usual `InResponseTo` link back to the request. A successful response has status code `Success`.

The following XML shows a synthetic logout request.

```xml
<samlp:LogoutRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_logout-3301" Version="2.0"
    IssueInstant="2026-11-27T12:00:00Z"
    Destination="https://idp.example.test/saml/slo"
    Reason="urn:oasis:names:tc:SAML:2.0:logout:user">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent">
    demo-bob-77
  </saml:NameID>
  <samlp:SessionIndex>sid-demo-220</samlp:SessionIndex>
</samlp:LogoutRequest>
```

This example is illustrative and `NOT_TESTED`. A signature is omitted for readability, but a deployment should sign logout requests.

## 3. Session index as the linking key

The `SessionIndex` is the glue between login and logout. At login, the IdP puts a `SessionIndex` value in the `AuthnStatement`. The SP records it alongside the local session. At logout, the SP sends that value back in the `LogoutRequest`.

The IdP uses the index to know which of its sessions to end and which other SPs to contact. Without the index, the IdP would have to guess based on the NameID alone. That is unreliable when a user has several active sessions.

> [!important]+ Record the session index at login
>
> An SP that discards the `SessionIndex` cannot participate properly in single logout. It may still clear its own local session, but it cannot notify others and may fail to respond to IdP-initiated logout.

## 4. Front-channel and back-channel

SAML allows logout messages to travel in two ways.

| Channel | How messages travel | Advantage | Limitation |
|---|---|---|---|
| Front channel | Through the browser using HTTP Redirect or HTTP POST | Works when systems have no direct network path | Browser may be closed; state can be lost |
| Back channel | Direct system-to-system, usually SOAP | Reliable and independent of the browser | Requires network reachability and trust |

A deployment can use the front channel for requests and the back channel for responses, or any other combination that the endpoints support. Metadata declares the bindings available at each `SingleLogoutService` endpoint.

The diagram shows an IdP-initiated front-channel logout across two SPs.

```mermaid
sequenceDiagram
    participant U as Browser
    participant IdP as Identity provider
    participant SP1 as Service provider one
    participant SP2 as Service provider two
    U->>IdP: User clicks logout
    IdP->>SP1: LogoutRequest via browser
    SP1->>IdP: LogoutResponse via browser
    IdP->>SP2: LogoutRequest via browser
    SP2->>IdP: LogoutResponse via browser
    IdP->>U: Logout complete page
```

The diagram shows that the IdP contacts each SP in turn. In practice the IdP may send requests in parallel. Each SP clears its local session and returns a response.

## 5. Logout initiation

Logout can start at either side.

### 5.1 SP-initiated logout

The user clicks logout at an SP. The SP clears its local session and sends a `LogoutRequest` to the IdP. The IdP ends its session and sends `LogoutRequest` messages to the other SPs in that session. Those SPs respond to the IdP, and the IdP responds to the original SP.

### 5.2 IdP-initiated logout

The user logs out at the IdP or the IdP ends the session for policy reasons. The IdP sends `LogoutRequest` messages to all SPs associated with the session. Each SP responds. There is no `InResponseTo` chain for the first request, so SPs must be prepared to handle unsolicited logout requests.

> [!warning]+ Validate unsolicited logout requests
>
> An attacker who can send a forged `LogoutRequest` could log a user out repeatedly. Verify the signature, the issuer, and the session index, and check that the request is not expired using `NotOnOrAfter`.

## 6. Reason codes

The `Reason` attribute is optional. SAML defines URI values for common cases, including logout by the user, by an administrator, by a global timeout, by an IdP timeout, and by an SP timeout. These values help logs and user messages. They are informational; an SP should not change its security behaviour based only on the reason value.

## 7. Validation at the logout endpoint

A logout service must validate the following.

1. The XML signature on the `LogoutRequest`, using the pinned key from metadata.
2. The issuer against the expected entity identifier.
3. The `Destination` against the endpoint that received the message.
4. The `NotOnOrAfter` time, if present.
5. The `InResponseTo` value for a response, against stored requests.
6. The NameID or encrypted identifier, which must match a known local session.
7. The session index, which must match the stored value for that session.

Only after these checks should the SP clear its session cookie and server-side session state.

## 8. Why logout is unreliable

Single logout has well-known limitations.

- A browser may be closed before the front-channel messages complete.
- An SP may be offline and never receive the request.
- A user may have sessions that the IdP does not know about.
- Some SPs do not implement SAML logout at all.
- Responses may arrive out of order.

The practical result is "best effort" logout. Applications should also use short session lifetimes and clear local state aggressively. The SSO module discusses logout propagation across protocols.

## 9. State required for logout

| State | Owner | Use |
|---|---|---|
| IdP session and its session index | IdP | Find the sessions to end |
| Mapping from local session to session index | SP | Answer logout requests |
| List of SPs in a session | IdP | Know where to send requests |
| Pending logout request identifiers | Sender | Match responses |

All of this state must be shared across servers in a cluster. The same caveat from [[07-SAML-Architecture]] applies.

## 10. Inspecting logout configuration in metadata

The following Python snippet lists the single logout endpoints declared in a metadata file. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
root = ET.parse(sys.argv[1]).getroot()

for slo in root.iter(f"{MD}SingleLogoutService"):
    print("Binding:", slo.get("Binding"))
    print("Location:", slo.get("Location"))
    print("ResponseLocation:", slo.get("ResponseLocation"))
```

Purpose: to confirm that an IdP or SP publishes the logout endpoints used by the deployment.

Prerequisites: Python 3.9 or later and a metadata file.

Installation: none.

Execution: `python list_slo.py metadata.xml`.

Expected output format: three lines per endpoint. A missing response location prints `None`.

Error handling: malformed XML raises `ParseError`.

Security considerations: metadata must be trusted before its endpoints are used.

Limitations: the snippet does not show which bindings are preferred.

Testing: `NOT_TESTED`.

## 11. Relationship to other notes

[[02-Identity-and-Service-Provider]] introduces both roles. [[07-SAML-Architecture]] shows where logout fits. [[26-Single-Logout-Profile]] gives the full choreography. [[25-Web-Browser-SSO-Profile]] shows how the session index is created.

## 12. Why logout is harder than login

Login is a single, well-defined exchange. The user wants access, the IdP authenticates, the SP validates, and a session begins. Logout has no equivalent symmetry. The IdP may not know every SP the user visited. An SP may be offline. The browser may have been closed. A user may hold several sessions at the same SP. These facts make complete logout impossible to guarantee.

SAML defines the messages that make logout possible, but the protocol cannot force cooperation. This is why documentation should describe logout as best effort. Users should understand that logging out of one application does not necessarily end every session. Applications can reduce the gap with short session lifetimes and aggressive local cleanup.

The asymmetry also affects design. The SP should clear its local session immediately when the user clicks logout, before waiting for any SAML response. That way, the most important local state is gone even if the back-channel exchange fails. Then it sends the logout request and records the identifier for matching the response.

## 13. Correlating sessions precisely

The session index is a string chosen by the IdP. It appears in the authentication statement of the assertion. The SP records it when the session is created. At logout, the IdP includes the same value in the request.

An SP with several sessions for one user must keep a mapping from each local session to its index. A single mapping per user is not enough. If the IdP sends a logout request with one index, only the matching local session should be cleared. Clearing all sessions for the user may log them out of a different device unexpectedly.

The identifier also needs to match the principal. A `LogoutRequest` contains a NameID as well as the session index. Both should agree with local records. If the session index matches but the NameID does not, treat it as a mismatch and reject. This prevents a logout request from ending the wrong session because of an index collision.

## 14. Front-channel state management

Front-channel logout messages pass through the browser. This creates a state problem. The IdP sends a request to SP one, waits for a response, then sends a request to SP two. Each step involves a browser redirect. The browser must complete each redirect for the sequence to continue.

If the user closes the tab during the sequence, later requests are never delivered. Some SPs may retain sessions. A well-designed IdP tracks which responses arrived and can retry, but retry through a closed browser is impossible.

Back-channel logout avoids this dependency. The IdP sends SOAP messages directly to each SP and receives direct responses. It does not need the browser to cooperate. The trade-off is network reachability and additional TLS configuration.

Many deployments use a hybrid. Logout requests go through the browser because that works across organizational boundaries. Responses may go over the back channel when available. Metadata declares which endpoints support which bindings, so the sender can choose.

## 15. Validation failures at logout

A logout endpoint must reject a request when any of the following is true.

- The signature is missing or invalid.
- The issuer is not the expected IdP.
- The destination does not match the logout endpoint.
- `NotOnOrAfter` has passed.
- The NameID does not match any known session.
- The session index is unknown or belongs to another session.

A rejection should be logged and reported with a status response when possible. The response itself must be signed, because an attacker may forge a success response to make the IdP believe logout completed.

Responses are matched to stored request identifiers. The sender stores each logout request identifier and expects a response with that `InResponseTo` value. An unsolicited response should be ignored. This prevents an attacker from injecting a fake response into the sequence.

## 16. Reason values and user communication

The `Reason` attribute helps explain why a session ended. Values exist for user-initiated logout, administrator action, global timeout, IdP timeout, and SP timeout. These values are useful for logs and for choosing a user-facing message.

Do not let the reason value control security behaviour. An attacker who can sign a logout request can also set any reason. Treat it as informational. The SP should clear the session regardless of the reason, as long as the request is valid.

A good user-facing message states what happened without overpromising. "You have been signed out of this application" is accurate. "You have been signed out of all applications" is only accurate when every participant responded successfully.

## 17. Testing logout

A logout test plan should cover the following cases.

1. SP-initiated logout with all participants responding.
2. IdP-initiated logout received at an SP.
3. A logout request with an expired `NotOnOrAfter`.
4. A logout request signed by the wrong key.
5. A logout response with an unknown `InResponseTo`.
6. A logout request with an unknown session index.
7. A participant that does not respond.
8. Two sessions for the same user at the same SP.

For each case, verify local session state after the exchange. A test that only checks that an HTTP response was returned is insufficient.

## 18. Learning checklist

You should now be able to do the following.

1. Explain why logout is best effort.
2. Describe how the session index links login and logout.
3. Compare front-channel and back-channel logout.
4. List the validation checks on a logout request.
5. Explain why the reason value is informational.
6. Name three logout test cases.
7. Describe the SP state needed for logout.

## 19. Study questions and answers

Question one: why can an SP not simply delete its own session and ignore SAML logout? Answer: because the IdP session and other SP sessions remain. A user who logs out of one application may still be signed in elsewhere. SAML logout exists to coordinate those sessions. Ignoring it leaves a gap that users notice when they share a computer.

Question two: what exactly does the session index identify? Answer: it identifies one authentication event at the IdP. The IdP creates it when authentication succeeds and writes it into the authentication statement. The SP records it and returns it during logout. It is not a user identifier and not a session cookie value.

Question three: can logout be initiated by the IdP? Answer: yes. The IdP may send a logout request when the user logs out at the IdP or when policy ends the session. The receiving SP must validate the request even though no request of its own preceded it. Unsolicited logout is normal in this direction.

Question four: why should a logout request carry an expiry time? Answer: to limit replay. A signed logout request could otherwise be captured and replayed later to log a user out repeatedly. `NotOnOrAfter` gives the request a short window, just as it does for assertions.

Question five: what is the difference between front-channel and back-channel logout? Answer: front-channel messages pass through the browser using redirects or forms. Back-channel messages go directly between systems, usually with SOAP. Front channel needs no direct connectivity but depends on the browser completing the sequence. Back channel is more reliable but needs network access and TLS configuration.

Question six: should an SP trust the `Reason` attribute? Answer: only as information. It explains why the IdP says the session ended. It is not a security signal. An attacker who can sign a request can set any reason value. The SP should clear the session based on the validated request, not on the reason.

Question seven: what should an SP do if a logout request names an unknown session index? Answer: reject it. An unknown index means the request does not match local state. Clearing some other session would be wrong. Log the failure and return a non-success status when possible.

Question eight: why do logout responses need signatures? Answer: because the sender needs proof that the response came from the expected SP. An unsigned response could be forged by anyone who observes the request. A forged success response could make the IdP stop waiting for a real participant.

Question nine: how does an SP support two sessions for the same user? Answer: by storing a mapping for each local session to its own session index. A logout request carrying one index clears only the matching session. A single mapping per user cannot do this.

Question ten: what is a realistic user-facing message after logout? Answer: a statement about what the SP knows. "You have been signed out of this application" is safe. A claim that all applications were signed out is only safe when every participant reported success.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `LogoutRequest` | Message asking a party to end sessions |
| `LogoutResponse` | Report of the logout result |
| `SessionIndex` | Identifier linking a session to login |
| `Reason` | Informational logout cause |
| `NotOnOrAfter` | Expiry of a logout request |
| `Front channel` | Messages carried by the browser |
| `Back channel` | Direct system-to-system messages |
| `SingleLogoutService` | Metadata endpoint for logout |
| `Partial logout` | Only some sessions ended |
| `Unsolicited logout` | Request without a prior request |

| Common mistake | Correct approach |
|---|---|
| Clearing a session before validating the request | Validate first |
| Assuming logout always completes | Use short session lifetimes |
| Not recording the session index at login | Store it with the session |
| Trusting the Reason value for security | Treat it as informational |

## Additional study questions

Answer each question in your own words before reading the answer.

1. Why is logout best effort?

   Answer: Participants may be offline or the browser may not complete the sequence.

2. What links login to logout?

   Answer: The session index recorded from the authentication statement.

3. Can logout start at the IdP?

   Answer: Yes. The IdP sends requests to all SPs in the session.

4. What does NotOnOrAfter limit?

   Answer: Replay of a captured logout request.

5. What is the difference between channels?

   Answer: Front channel uses the browser; back channel is direct.

6. Why should responses be signed?

   Answer: To prove which SP sent the result.

7. How are responses matched?

   Answer: Through InResponseTo against stored request identifiers.

8. What is partial logout?

   Answer: A state where some sessions ended and others remain.

9. What should a user-facing message say?

   Answer: Only what the SP actually knows.

10. Why must an unknown session index be rejected?

   Answer: It does not match local state.

11. How do you support two sessions per user?

   Answer: Map each local session to its own index.

12. Where is logout state stored?

   Answer: Alongside the session, in a shared store.

## Advanced topics

### Threat analysis

Logout threats focus on denial of service and incomplete termination. A forged logout request can repeatedly log a user out. Signatures, issuer checks, and `NotOnOrAfter` limits stop this.

Incomplete logout is not an attack but a design limitation. A participant may be offline. To reduce residual access, keep session lifetimes short and clear local state immediately.

A mismatched session index can end the wrong session. Validate both the identifier and the index against local records. A user with several sessions needs a mapping per session.

Injected responses can make the IdP stop waiting. Match every response to a stored request identifier and require a signature.

Parser attacks apply here as well. Use safe parsing and bounded input.

### Implementation patterns

Clear the local session first when the user clicks logout. That guarantees local termination even if the rest of the exchange fails. Then send the request and store its identifier.

Record the session index at login. Store a mapping from each local session to its index. Support several sessions per user.

Validate incoming requests completely. Check signature, issuer, destination, expiry, identifier, and index. Only then clear the matching session.

Match responses with `InResponseTo`. Ignore unsolicited responses. Sign outgoing responses.

Choose front-channel or back-channel transport based on network reachability. Declare both in metadata when possible. Use short timeouts and clear error handling.

### Troubleshooting guide

If logout does nothing, check whether the session index was recorded at login. Missing state is the most common cause.

If only some sessions end, look at the participants that did not respond. Short session lifetimes are the mitigation.

If a request is rejected, check the signature, issuer, destination, expiry, and index in that order.

If responses arrive but are ignored, check `InResponseTo` matching. The sender may not be storing request identifiers.

If the browser hangs, a front-channel sequence may have stalled. Check each redirect and response. Consider back-channel logout where reachability allows.

### Extended review questions

1. Why clear local state first? Answer: To guarantee local termination.
2. What does the session index identify? Answer: One authentication event.
3. How many mappings per user? Answer: One per local session.
4. What limits request replay? Answer: NotOnOrAfter.
5. Why sign responses? Answer: To prove the sender.
6. How are responses matched? Answer: By InResponseTo.
7. What is partial logout? Answer: Some sessions remain.
8. Which channel needs direct reachability? Answer: Back channel.
9. What causes a stalled sequence? Answer: A front-channel redirect that never completes.
10. Why short session lifetimes? Answer: To reduce residual access.
11. Is Reason authoritative? Answer: No.
12. What is an unsolicited request? Answer: One with no prior request from the recipient.

## References

- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
