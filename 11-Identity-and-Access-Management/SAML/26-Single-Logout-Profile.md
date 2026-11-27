---
title: Single Logout Profile
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - logout
  - profile
  - sessions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Profiles
  - OASIS SAML 2.0 Core
---

# Single Logout Profile

> [!info]+ Key idea
>
> The Single Logout profile defines how an IdP and its SPs exchange `LogoutRequest` and `LogoutResponse` messages to terminate related sessions. It is best effort because every participant must cooperate for logout to be complete.

The Web Browser SSO profile creates sessions at the IdP and at each SP. Single logout tries to end them together. This note explains the profile rules, the two initiation directions, and the practical limitations. See [[09-Single-Logout-Service]] for the service component and [[25-Web-Browser-SSO-Profile]] for how sessions were created.

## 1. Profile scope

The Single Logout profile defines the following.

- Which messages are used for logout.
- Which bindings may carry them.
- How session identifiers link logout to login.
- How responses are matched to requests.
- What each participant must validate.

The profile does not guarantee that every session ends. A participant may be offline, or the browser may be closed before front-channel messages complete.

## 2. Messages

Two protocol messages are used.

- `LogoutRequest` asks a recipient to end one or more sessions.
- `LogoutResponse` reports the outcome.

`LogoutRequest` contains the principal identifier and zero or more `SessionIndex` elements. It may carry a `Reason` attribute and a `NotOnOrAfter` expiry. `LogoutResponse` carries a `Status` and the usual `InResponseTo` link.

The schema summary in text form follows.

```text
LogoutRequest
  attributes: ID, Version, IssueInstant, Destination, Consent,
              Reason optional, NotOnOrAfter optional
  children: Issuer, Signature optional, Extensions optional,
            BaseID or NameID or EncryptedID, SessionIndex zero or more

LogoutResponse
  attributes: ID, Version, IssueInstant, Destination, Consent,
              InResponseTo optional
  children: Issuer, Signature optional, Extensions optional, Status
```

This is a schema summary, not executable code.

## 3. Session index linkage

At login, the IdP places a `SessionIndex` in the `AuthnStatement`. The SP records it. At logout, the value is sent back in `LogoutRequest`.

The linkage serves two purposes.

1. It tells the IdP which of its sessions is being ended.
2. It tells each SP which of its local sessions matches the request.

Without the index, a user with two sessions at the same SP cannot be logged out selectively. See [[09-Single-Logout-Service]].

## 4. SP-initiated logout

The user clicks logout at an SP. The flow follows.

```mermaid
sequenceDiagram
    participant U as Browser
    participant SP as Service provider one
    participant IdP as Identity provider
    participant SP2 as Service provider two
    U->>SP: Click logout
    SP->>SP: Clear local session
    SP->>IdP: LogoutRequest
    IdP->>SP: LogoutResponse
    IdP->>SP2: LogoutRequest
    SP2->>IdP: LogoutResponse
    IdP->>U: Show logout complete page
```

The initiating SP clears its own session first. It then asks the IdP to end the shared session. The IdP contacts other SPs that hold sessions from the same authentication event. Each responds.

The profile allows the IdP to send requests to other SPs before responding to the initiator. Implementations vary. The important rule is that every request is validated and every response is matched to a stored request identifier.

## 5. IdP-initiated logout

The user logs out at the IdP, or the IdP ends a session for policy reasons. The IdP sends `LogoutRequest` messages to all SPs in the session. There is no prior request from those SPs, so the first request is unsolicited.

Each SP must validate the signature, issuer, destination, time, identifier, and session index before clearing its session. It then returns a `LogoutResponse` to the IdP.

> [!warning]+ Unsolicited logout can be abused
>
> A forged logout request can deny service by repeatedly logging a user out. Require a valid signature from the expected IdP and check `NotOnOrAfter`.

## 6. Binding combinations

The profile allows front-channel and back-channel transport.

| Direction | Front-channel option | Back-channel option |
|---|---|---|
| Request | HTTP Redirect or HTTP POST | SOAP |
| Response | HTTP Redirect or HTTP POST | SOAP |

Front-channel messages pass through the browser. They work when systems have no direct network path. Back-channel messages go directly between systems. They are more reliable but require connectivity.

A deployment can mix them. For example, requests may travel through the browser while responses go directly. Metadata declares which bindings each `SingleLogoutService` endpoint supports. See [[21-HTTP-Redirect-Binding]] and [[24-SOAP-Binding]].

## 7. Validation rules

A recipient of a `LogoutRequest` checks the following.

1. The XML signature using the pinned key from metadata.
2. The issuer against the expected entity identifier.
3. The destination against the endpoint that received the message.
4. The `NotOnOrAfter` value when present.
5. The principal identifier against a known local session.
6. The session index against the stored value for that session.

A recipient of a `LogoutResponse` checks the following.

1. The signature and issuer.
2. The `InResponseTo` against a stored logout request identifier.
3. The status code.

Only after these checks should local session state be cleared.

## 8. Reason codes

The `Reason` attribute is optional. SAML defines URI values for several cases, including logout by the user, by an administrator, by a global timeout, by an IdP timeout, and by an SP timeout. Treat the value as informational. It helps logs and user messages but should not change security behaviour by itself.

## 9. Partial logout

Partial logout is a frequent outcome. Some SPs do not implement SAML logout. Some are offline. Some sessions were created before logout support was enabled. The result is that logout succeeds at some participants and not others.

Practical mitigations follow.

- Keep local session lifetimes short.
- Clear the SP session immediately when the user clicks logout.
- Log which participants responded and which did not.
- Use a user-facing message that does not promise complete logout unless all responses were received.

## 10. A sample LogoutRequest

The following XML is illustrative and `NOT_TESTED`.

```xml
<samlp:LogoutRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_lo-22001" Version="2.0"
    IssueInstant="2026-11-28T00:00:00Z"
    Destination="https://idp.example.test/saml/slo"
    NotOnOrAfter="2026-11-28T00:05:00Z"
    Reason="urn:oasis:names:tc:SAML:2.0:logout:user">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent">
    demo-helen-88
  </saml:NameID>
  <samlp:SessionIndex>sid-demo-1100</samlp:SessionIndex>
</samlp:LogoutRequest>
```

The `NotOnOrAfter` value limits how long the request remains usable. The session index identifies the exact session to end.

## 11. Common mistakes

1. Not recording the session index at login.
2. Clearing a session before validating the logout request.
3. Ignoring `InResponseTo` on responses.
4. Assuming logout always completes everywhere.
5. Sending logout over an untrusted channel without a signature.
6. Not sharing logout state across servers in a cluster.

## 12. Relationship to other notes

[[25-Web-Browser-SSO-Profile]] creates the sessions. [[09-Single-Logout-Service]] describes the service component. [[17-Authentication-Context]] shows where the session index is issued. [[05-Metadata]] declares logout endpoints. The `SSO/` module covers logout propagation across protocols.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `LogoutRequest` | Ask to end sessions |
| `LogoutResponse` | Report the result |
| `SessionIndex` | Session correlation value |
| `Reason` | Informational cause |
| `NotOnOrAfter` | Request expiry |
| `Front channel` | Browser-carried messages |
| `Back channel` | Direct messages |
| `Partial logout` | Incomplete coordination |
| `Unsolicited request` | No prior request |
| `Status` | Success or failure |

| Common mistake | Correct approach |
|---|---|
| Clearing session before validation | Validate first |
| Assuming all sessions end | Use short lifetimes |
| Ignoring response matching | Check InResponseTo |
| Trusting the Reason value | Treat as information |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the profile coordinate?

   Answer: Session termination across participants.

2. Which messages are used?

   Answer: LogoutRequest and LogoutResponse.

3. What does SessionIndex link?

   Answer: A login event to its logout.

4. Can logout start at the SP?

   Answer: Yes.

5. Can logout start at the IdP?

   Answer: Yes.

6. Why is logout best effort?

   Answer: Participants may not cooperate.

7. What does NotOnOrAfter limit?

   Answer: Replay.

8. What is the difference between channels?

   Answer: Browser-carried versus direct.

9. Why sign responses?

   Answer: To prove the sender.

10. What is partial logout?

   Answer: Some sessions remain.

11. How do you test logout?

   Answer: Cover both initiation directions and failures.

12. What should a user message say?

   Answer: Only what the SP knows.

## Deep review of the Single Logout profile

SAML sessions exist at multiple systems. The Single Logout profile defines how they are terminated together.

Two messages are used. `LogoutRequest` asks a recipient to end one or more sessions. `LogoutResponse` reports the result. The request carries the principal identifier and one or more session index values. The session index was created at login and recorded by the SP.

Logout may start at the SP or at the IdP. An SP-initiated request follows a prior login. An IdP-initiated request is unsolicited from the receiving SP's point of view. Either way, the receiver validates the signature, issuer, destination, expiry, identifier, and session index.

The optional `Reason` attribute explains the cause. It is informational. An attacker who can sign a request can set any reason value.

`NotOnOrAfter` limits request replay. A captured signed logout request should not remain usable forever.

Messages may travel through the browser with Redirect or POST, or directly with SOAP. Front-channel messages need no direct connectivity but depend on the browser completing the sequence. Back-channel messages are more reliable but need reachability and TLS.

Matching responses to requests uses `InResponseTo`. The sender stores each request identifier and ignores unsolicited responses.

Complete logout cannot be guaranteed. A participant may be offline or may not implement logout. Use short session lifetimes and clear local state immediately. Tell users only what the SP actually knows.

Study questions:

1. Which two messages are used? Answer: LogoutRequest and LogoutResponse.
2. What identifies the session? Answer: the session index.
3. Who may start logout? Answer: either the SP or the IdP.
4. What is an unsolicited logout? Answer: one without a prior request from the recipient.
5. Is Reason authoritative? Answer: no.
6. What limits replay? Answer: NotOnOrAfter.
7. What is the front channel? Answer: browser-carried messages.
8. What is the back channel? Answer: direct messages, usually SOAP.
9. Why sign responses? Answer: to prove the sender.
10. Why is logout best effort? Answer: participants may not cooperate.


## Advanced design considerations

Single logout is the hardest part of SAML to get right because it depends on state created at login. The session index is the key. Without it, an IdP cannot identify which sessions to end and an SP cannot match a request to a local session.

The profile allows both initiation directions. SP-initiated logout follows a login the SP requested. IdP-initiated logout arrives without a prior request from the recipient. Both require validation. A forged logout request can deny service, so signature, issuer, destination, expiry, identifier, and session index checks are all required.

The optional `Reason` attribute explains the cause. It is informational. An attacker who can sign a request can set any reason value. Do not change security behaviour based on it.

`NotOnOrAfter` on the request limits replay. A captured signed request should not remain usable indefinitely. A short window is appropriate.

Message transport can be front-channel or back-channel. Front-channel messages pass through the browser using Redirect or POST. They work across organizational boundaries but depend on the browser completing the sequence. Back-channel messages go directly, usually with SOAP. They are more reliable but require reachability and TLS.

Responses are matched to requests with `InResponseTo`. The sender stores each request identifier and ignores unsolicited responses. Responses should be signed so the sender can prove which participant replied.

Complete logout is not guaranteed. A participant may be offline or may not implement the profile. Use short session lifetimes and clear local state immediately. Communicate honestly with users about what was ended.

## Further case study: the session that survived

A user logs out at an SP. The SP clears its local cookie and sends a logout request to the IdP. The IdP clears its session and sends requests to two other SPs. One responds, the other is offline. The user closes the browser.

Later the same day, the user opens the offline SP again. The local session cookie is still there because that SP never received the request. The user appears still signed in.

The root cause is not a protocol bug. SAML logout is best effort. The mitigation is a short local session lifetime at every SP. The offline SP should expire the session on its own within minutes or hours.

A second case involves an SP that discarded the session index at login. It clears its local session when the user clicks logout, but it never tells the IdP. Other SPs remain signed in. Recording the index fixes this.

A third case accepts a logout response without checking `InResponseTo`. An attacker injects a fake success response, and the IdP stops waiting for a real participant. Matching prevents this.

## Further operational checklist

1. Record the session index at login.
2. Map each local session to its own index.
3. Clear local state immediately on user logout.
4. Sign logout requests and responses.
5. Check issuer, destination, expiry, and index on requests.
6. Match responses to stored request identifiers.
7. Support both front and back channels as declared in metadata.
8. Log which participants responded.
9. Use short local session lifetimes.
10. Give users an accurate logout message.

## Further worked example

The following Python snippet models the session index mapping. It is teaching code and is `NOT_TESTED`.

```python
sessions = {}

def record(local_cookie, session_index, idp):
    sessions[local_cookie] = {
        "index": session_index,
        "idp": idp,
    }

def find_by_index(session_index):
    return [cookie for cookie, data in sessions.items()
            if data["index"] == session_index]
```

Purpose: to show per-session mapping for logout. Prerequisites: Python 3.9. Installation: none. Execution: record sessions at login and look them up at logout. Expected output: a list of cookies. Error handling: none needed. Security considerations: store this in a shared expiring store. Limitations: no locking or encryption is shown. Testing: `NOT_TESTED`.

## Further integration notes

Sessions begin in [[25-Web-Browser-SSO-Profile]]. The service component is [[09-Single-Logout-Service]]. Session index originates in [[17-Authentication-Context]]. Logout endpoints are declared in [[05-Metadata]] and bindings in [[21-HTTP-Redirect-Binding]] and [[24-SOAP-Binding]].

## Further study questions

1. Which two messages are used? Answer: LogoutRequest and LogoutResponse.
2. What identifies the session? Answer: The session index.
3. Who may start logout? Answer: Either the SP or the IdP.
4. What is an unsolicited logout? Answer: One without a prior request from the recipient.
5. Is Reason authoritative? Answer: No.
6. What limits replay? Answer: NotOnOrAfter.
7. What is the front channel? Answer: Browser-carried messages.
8. What is the back channel? Answer: Direct messages, usually SOAP.
9. Why sign responses? Answer: To prove the sender.
10. Why is logout best effort? Answer: Participants may not cooperate.
11. How do you handle two sessions per user? Answer: Map each to its own index.
12. What should a user message say? Answer: Only what the SP knows.

## Final review: Single Logout profile

This final section consolidates the operational view of Single Logout profile. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. Two messages? Answer: LogoutRequest, LogoutResponse.
2. Session identified by? Answer: Session index.
3. Who can start? Answer: SP or IdP.
4. Unsolicited logout? Answer: No prior request from recipient.
5. Reason authoritative? Answer: No.
6. Limits replay? Answer: NotOnOrAfter.
7. Front channel? Answer: Browser-carried.
8. Back channel? Answer: Direct, usually SOAP.
9. Sign responses? Answer: Yes.
10. Best effort? Answer: Yes.
11. Two sessions per user? Answer: Map each to own index.
12. User message? Answer: Only what the SP knows.

## Logout profile trade-offs

Logout is coordinated but not guaranteed. The IdP needs the session index to know which sessions to end. The SP needs it to match a request to local state. Without that record, logout is partial.

Front-channel messages work across organizations but depend on the browser. Back-channel messages are reliable but need reachability. A deployment may use both, declared in metadata.

Validation is required even for unsolicited requests. Signature, issuer, destination, expiry, identifier, and index all matter. A forged request is a denial-of-service tool.

Responses are matched to stored request identifiers. Use short session lifetimes to reduce the gap left by participants that do not respond.

### Additional review questions

1. What is the session index? Answer: A link to a login event.
2. Where does it originate? Answer: AuthnStatement at login.
3. Who can initiate logout? Answer: SP or IdP.
4. What is unsolicited logout? Answer: No prior request from recipient.
5. Why validate it? Answer: Prevent denial of service.
6. What limits replay? Answer: NotOnOrAfter.
7. Is Reason authoritative? Answer: No.
8. What is front channel? Answer: Browser-carried messages.
9. What is back channel? Answer: Direct messages.
10. Which is more reliable? Answer: Back channel.
11. Why sign responses? Answer: Prove the sender.
12. How matched? Answer: InResponseTo.
13. Why short sessions? Answer: Reduce residual access.
14. What is partial logout? Answer: Some sessions remain.
15. Clear local state when? Answer: Immediately on user logout.
16. Map per user or per session? Answer: Per session.
17. Where endpoints declared? Answer: Metadata.
18. What to tell users? Answer: Only what is known.
19. Test both directions? Answer: Yes.
20. Why log responses? Answer: To know who replied.

## Key takeaways

1. Single logout coordinates session termination across an IdP and its SPs.
2. LogoutRequest and LogoutResponse are the two protocol messages used.
3. The session index links a logout request to a login event.
4. An SP must record the session index at login to participate in logout.
5. One mapping per local session is needed when a user has several sessions.
6. Logout can start at the SP or at the IdP. An IdP-initiated request is unsolicited from the recipient's view.
7. Unsolicited logout requests must still be validated. A forged request is a denial-of-service tool.
8. NotOnOrAfter limits replay of a captured logout request.
9. The Reason attribute is informational and must not control security behaviour.
10. Front-channel messages use the browser. Back-channel messages are direct and more reliable.
11. Match responses to stored request identifiers and require signatures.
12. Complete logout is not guaranteed. Short session lifetimes reduce the residual gap.

## Final deployment checklist

- Confirm that the session index is recorded at login.
- Confirm that each local session maps to its own session index.
- Confirm that local state is cleared immediately on user logout.
- Confirm that logout requests are signed with the expected key.
- Confirm that issuer, destination, expiry, identifier, and index are checked.
- Confirm that logout responses are matched to stored request identifiers.
- Confirm that unsolicited requests are validated rather than trusted.
- Confirm that both front and back channel endpoints are declared in metadata.
- Confirm that short timeouts prevent browser-side stalls.
- Confirm that session lifetimes are short enough to limit residual access.
- Confirm that logs record which participants responded.
- Confirm that user-facing messages describe only what the SP knows.

## References

- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
