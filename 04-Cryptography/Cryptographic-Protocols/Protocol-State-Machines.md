---
title: Protocol State Machines
aliases:
  - Handshake State Machine
  - Protocol FSM
tags:
  - cryptography
  - protocols
  - implementation
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Protocol State Machines

> [!info]+ Key idea
>
> A protocol is a finite-state machine: each received message is valid only in certain states, and each transition may create or activate keys. A correct implementation treats unexpected messages as fatal errors rather than trying to continue.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Why Protocols Need States

A protocol execution is not a bag of independent messages. The meaning of a message depends on what happened before it. The same bytes representing a Certificate message are legitimate in one phase and an attack in another.

A finite-state machine, or FSM, makes this explicit. It defines:

- a set of states, such as START, WAIT_SERVER_HELLO, WAIT_SERVER_FINISHED, and CONNECTED;
- a set of events, usually the arrival of a message or a timer;
- transitions that move the machine from one state to another;
- actions performed on a transition, such as deriving keys or verifying a signature;
- error transitions that end the protocol with an alert.

The FSM is the implementation's specification of "what am I allowed to do next". [[Protocol-Design-Principles]] calls this fail-closed behavior: if the event is not expected in the current state, the protocol stops.

---

## 2. A Simplified TLS 1.3 Client State Machine

RFC 8446 Appendix A defines detailed client and server state machines. The following diagram is a simplified version that shows the main cryptographic transitions.

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> WaitServerHello: "send ClientHello with key_share"
    WaitServerHello --> WaitEncryptedExtensions: "verify ServerHello and derive handshake keys"
    WaitServerHello --> WaitHelloRetryRequest: "server asks for different group"
    WaitHelloRetryRequest --> Start: "send second ClientHello"
    WaitEncryptedExtensions --> WaitCertificate: "decrypt and process extensions"
    WaitCertificate --> WaitCertificateVerify: "validate certificate chain"
    WaitCertificateVerify --> WaitServerFinished: "verify signature over transcript"
    WaitServerFinished --> WaitClientFinished: "verify server Finished hash"
    WaitClientFinished --> Connected: "send client Finished and install application keys"
    Connected --> Connected: "application data and KeyUpdate"
    Connected --> Closed: "close_notify or fatal alert"
    WaitCertificate --> Closed: "certificate validation failure"
    WaitServerFinished --> Closed: "Finished verification failure"
```

The important feature is that each state carries cryptographic state. In START there are no traffic keys. After WAIT_SERVER_HELLO the handshake traffic keys exist and all later messages are encrypted. After WAIT_CLIENT_FINISHED the application traffic keys exist. An implementation that accepts a Finished message before installing handshake keys has a logic bug regardless of how good its cryptography is.

> [!note]+ HelloRetryRequest is not a reset
>
> When the server sends HelloRetryRequest because it cannot accept the client's key share, the client sends a second ClientHello. The transcript is not cleared; it contains the first ClientHello, the HelloRetryRequest, and the second ClientHello. Implementations handle this with a synthetic message_hash that represents the first ClientHello. This detail prevents an attacker from stripping the first flight.

---

## 3. States, Secrets, and Key Activation

A protocol's states can be classified by which secrets are available.

| Phase | Available secrets | Protected traffic |
|---|---|---|
| Before Hello | None | Cleartext only |
| After ServerHello | Handshake traffic secrets | Handshake messages |
| After server Finished | Client and server application traffic secrets | Application data from server |
| After client Finished | Both application traffic secrets active | Application data both ways |
| After KeyUpdate | Next generation application secrets | Continued application data |

TLS 1.3 derives application traffic secrets before the client's Finished message is verified, but it installs them for sending and receiving at different points. The server may send application data immediately after its Finished, even though the client has not yet authenticated itself. The specification notes that such data goes to an unauthenticated peer. See [[Finished-Messages]] and [[TLS-Handshake]].

---

## 4. Invariants

An invariant is a property that must hold in every reachable state. Stating invariants helps implementers and helps formal analysis.

- No message is processed before the keys needed to verify it are installed.
- A public key used to verify CertificateVerify comes from a Certificate message that has already been validated.
- The transcript hash always covers exactly the messages received so far, in order.
- A traffic key is never used after a newer generation has been activated.
- A fatal alert moves the machine to CLOSED and prevents further processing.

Violating an invariant usually produces a vulnerability rather than a crash. For example, using an unvalidated certificate's public key to verify a signature would let an attacker supply its own certificate and sign the transcript with the matching private key.

---

## 5. Error Handling and Alerts

TLS defines alert messages with levels. A warning alert may allow the connection to continue; a fatal alert terminates it. TLS 1.3 implementations must send a fatal alert for most handshake failures and must not send a close_notify after a fatal alert.

Common alerts include:

- unexpected_message: a message arrived in the wrong state;
- bad_record_mac: AEAD authentication failed;
- illegal_parameter: a field had an invalid value, including a downgrade sentinel in ServerHello.random;
- certificate_unknown or bad_certificate: validation failed;
- decrypt_error: a signature or MAC could not be verified;
- protocol_version: the negotiated version is unacceptable.

Error handling must be uniform where secrets are involved. A TLS 1.3 implementation returns a single decrypt_error or bad_record_mac outcome regardless of which internal check failed, so that an attacker cannot distinguish padding errors from MAC errors.

---

## 6. Middlebox Compatibility and Compatibility Mode

Real networks contain devices that expect TLS 1.2-looking records. TLS 1.3 therefore supports a compatibility mode: the client may send a dummy TLS 1.2 session_id and after ServerHello send a ChangeCipherSpec record that has no cryptographic meaning. The state machine must treat these as compatibility artifacts and not as real TLS 1.2 protocol steps.

This is a good example of how backward compatibility complicates state. An implementation that literally treated ChangeCipherSpec as a key-change event would install keys too early and fail. The specification describes these records in Appendix D of RFC 8446; [[Protocol-Versioning]] discusses the broader problem.

---

## 7. State Machines and Formal Analysis

Finite-state machines are the natural input to model checkers. A tool can explore all reachable states and ask whether an insecure state is reachable by any sequence of attacker-controlled messages. [[Formal-Protocol-Analysis]] explains symbolic tools such as ProVerif and Scyther, which work at a higher level of abstraction than an implementation FSM.

There is a gap between the specification's FSM and the implementation's FSM. A specification may say "verify certificate" without saying how to handle a certificate with a malformed extension. Implementation bugs live in that gap. This is why fuzzing and differential testing are used alongside formal verification.

---

## 8. A Minimal Python FSM Skeleton

The following educational sketch shows how a state machine can reject out-of-order messages. It is not a TLS implementation.

```python
from enum import Enum, auto


class State(Enum):
    START = auto()
    WAIT_SH = auto()
    WAIT_FIN = auto()
    CONNECTED = auto()
    CLOSED = auto()


class Error(Exception):
    pass


class ClientFSM:
    def __init__(self):
        self.state = State.START

    def receive(self, msg_type: str) -> None:
        expected = {
            State.WAIT_SH: "server_hello",
            State.WAIT_FIN: "finished",
            State.CONNECTED: "application_data",
        }.get(self.state)
        if expected is None or msg_type != expected:
            raise Error("unexpected message in state " + self.state.name)
        if self.state == State.WAIT_SH:
            self.state = State.WAIT_FIN
        elif self.state == State.WAIT_FIN:
            self.state = State.CONNECTED


fsm = ClientFSM()
fsm.receive("server_hello")
fsm.receive("finished")
```

Objective: show that message validity is state-dependent. Dependencies: Python 3.11 standard library. Expected result: the two calls succeed; adding `fsm.receive("finished")` at the start would raise an Error. A real implementation would also derive keys, verify transcripts, and handle alerts on every transition. Illustrative code, not executed here.

---

## 9. Summary

A protocol state machine defines which messages are legal at each point and which secrets become available at each transition. TLS 1.3's states progress from no keys, to handshake keys after ServerHello, to application keys after Finished. Strict ordering, clear invariants, uniform fatal errors, and careful handling of compatibility records are what keep the machine from being manipulated by an attacker who chooses message order.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
