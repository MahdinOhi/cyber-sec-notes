---
title: Stateful Protocol Analysis
aliases:
  - SPA
  - Protocol analysis IDS
  - Stateful inspection detection
tags:
  - network-security
  - detection
  - protocol
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Stateful Protocol Analysis

> [!info]+ Key idea
>
> Stateful protocol analysis (SPA) detects attacks by tracking the state of a protocol conversation and checking that each step obeys the protocol's rules. Instead of looking for a malicious string, it notices that a packet is impossible or out of place in the current state, such as data arriving before a TCP connection is established.

> [!important]+ Where this note sits
>
> [[Network-Signature-Based-Detection]] matches known patterns and [[Anomaly-Based-Detection]] models statistical norms. This note covers the third classic method identified by NIST in SP 800-94: comparing traffic to protocol specifications and expected state transitions. [[Detection-Rules]] shows how protocol-aware conditions are written into rules.

---

## 1. What "Stateful" Means

Many network protocols are conversations with a defined order. Transmission Control Protocol ([[TCP]]) requires a three-way handshake (SYN, SYN-ACK, ACK) before data flows. A File Transfer Protocol (FTP) session has a login phase before file commands are valid. A Domain Name System ([[DNS]]) query is normally followed by a response, not the other way around.

A stateless inspector looks at each packet in isolation. A stateful inspector remembers where the conversation is. It maintains a state machine (a model with a finite set of conditions and defined transitions between them) for each connection and checks that observed packets are valid in the current state.

The value is that many attacks are not malicious-looking strings; they are violations of protocol logic. An attacker might send a TCP packet with an unexpected flag combination, or send a command before authenticating. A signature might have nothing to match, but protocol analysis sees an illegal transition.

> [!note]+ Stateful inspection also appears in firewalls
>
> Stateful firewalls (covered in the firewall section of this module) use the same core idea to decide whether a packet belongs to an established connection. The difference is purpose: a firewall uses state to enforce policy, while an IDS uses it to detect attacks. The mechanism is similar.

---

## 2. The TCP State Machine as a Detection Tool

TCP is the clearest example. A normal connection moves through states: CLOSED, SYN-SENT, SYN-RECEIVED, ESTABLISHED, FIN-WAIT, and others.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: send SYN
    SYN_SENT --> ESTABLISHED: receive SYN-ACK, send ACK
    SYN_SENT --> CLOSED: timeout / RST
    ESTABLISHED --> FIN_WAIT: send FIN
    FIN_WAIT --> CLOSED: handshake complete
    ESTABLISHED --> CLOSED: receive RST
    note right of ESTABLISHED
        Data is valid only here.
        Data before this state is anomalous.
    end note
```

The detector flags violations such as:

- A packet with data arriving while the connection has not reached ESTABLISHED.
- A SYN-ACK with no matching SYN (a sign of spoofed traffic or a reflection attack).
- A Reset (RST) from a third party that does not match the connection's endpoints.
- TCP segments whose sequence numbers fall outside the expected window.
- Half-open connections that never complete, which can indicate a SYN flood ([[SYN-Flood]]).

Tracking all states for all connections consumes memory, so sensors use tables keyed by the connection tuple (source address, source port, destination address, destination port, protocol). This is the same connection tracking concept used by stateful firewalls and Network Address Translation ([[NAT]]).

---

## 3. Protocol-Specific Analysis

Beyond TCP, a stateful analyser understands application protocols.

- DNS. Checks that responses follow queries, that transaction identifiers match, and that response codes are valid. A response with no prior query, or a mismatched identifier, is suspicious and can indicate cache poisoning ([[DNS-Cache-Poisoning]]).
- HTTP. Verifies request structure, valid methods, and header syntax. Malformed requests can indicate an attack or an exploit attempt.
- SMTP (Simple Mail Transfer Protocol, used for email). Tracks the command sequence (HELO, MAIL FROM, RCPT TO, DATA) so that a command out of order is flagged.
- TLS. Tracks handshake messages to ensure they follow the expected order for the negotiated version, which can reveal downgrade attempts or malformed handshakes. The TLS protocol itself is documented in [[TLS]].

Suricata implements this through protocol parsers and keywords such as `flow` for connection state and protocol-specific buffers such as `http.uri` and `dns.query`. Zeek's protocol analyzers similarly track state and emit detailed logs.

---

## 4. Writing State-Aware Rules

The `flow` keyword in Suricata expresses state conditions. Consider a rule that alerts when a TCP packet reaches a server before the three-way handshake completes.

```text
alert tcp any any -> 10.0.0.10 80 (msg:"DATA without established session"; \
    flow:not_established,to_server; \
    flags:PA; \
    sid:1000050; rev:1;)
```

Field by field:

- `alert tcp` selects TCP packets.
- `-> 10.0.0.10 80` targets the lab web server.
- `flow:not_established,to_server;` matches only packets in a connection that has not completed the handshake and that travel toward the server. This is the stateful condition.
- `flags:PA;` matches packets with the Push and Acknowledge TCP flags set, typical of data-carrying packets.
- `sid` and `rev` identify the rule.

A second example checks that a DNS response has a matching query direction:

```text
alert udp any 53 -> any any (msg:"Unsolicited DNS response"; \
    flow:stateless; \
    sid:1000051; rev:1;)
```

Here `flow:stateless;` requires that the sensor has no matching request in its state table, so a response arriving without a prior query is flagged. In a real deployment you would scope `any any` to your own address ranges and validate with `suricata -T -c` before use.

> [!warning]+ State tables are finite
>
> Attackers can try to exhaust the sensor's connection table with many fake connections, a resource-exhaustion technique. Sensors cap table size and age out old entries. Understand these limits when sizing a sensor; see [[IDS-IPS-Deployment]].

---

## 5. Steps in Stateful Analysis

```mermaid
flowchart TD
    P["Packet captured"] --> K["Extract connection key<br/>addresses, ports, protocol"]
    K --> L{"State entry<br/>exists?"}
    L -->|No| C["Create new state / expect handshake"]
    L -->|Yes| R["Retrieve current state"]
    C --> V
    R --> V["Validate packet against<br/>state and protocol rules"]
    V --> OK{"Transition<br/>legal?"}
    OK -->|Yes| U["Update state, continue"]
    OK -->|No| AL["Flag as protocol anomaly"]
```

The diagram highlights the two moments that matter: creating state for a new conversation, and validating each subsequent packet against the expected transition. An illegal transition produces a protocol-anomaly alert without needing a content signature.

---

## 6. Strengths and Limitations

Strengths:

- Detects attacks defined by protocol misuse even with no known signature.
- Harder to evade with simple encoding tricks than raw string matching.
- Provides meaningful context, since state is tracked per connection.
- Complements signatures well: signatures catch known payloads, SPA catches structural abuse.

Limitations:

- Requires a parser and state machine for every protocol, which is development-intensive.
- Encrypted protocols expose only handshake metadata, limiting deep analysis.
- State tracking consumes memory and is itself a target for resource-exhaustion attacks.
- Normalization differences between the sensor and the target can still be exploited; see the evasion discussion in [[Network-Signature-Based-Detection]].

---

## 7. Relationship to False Positives and Negatives

Stateful analysis tends to produce fewer false positives ([[IDS-False-Positives]]) than statistical anomaly detection because protocol rules are objective. A packet either violates the specification or it does not.

However, it can produce false negatives ([[IDS-False-Negatives]]) when the attack uses a perfectly valid protocol sequence, such as using stolen credentials to log in legitimately. It also misses anything the parser does not understand. Combining SPA with signatures, anomaly detection, and behaviour analysis gives the broadest coverage.

> [!warning]+ Lab-only traffic
>
> Generate malformed packets only against isolated virtual machines or prepared captures on private ranges such as `10.0.0.0/24`. malformed-protocol testing against real systems can disrupt services and is outside authorized learning.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Postel, J. *RFC 793: Transmission Control Protocol*. IETF, September 1981. https://www.rfc-editor.org/rfc/rfc793. Accessed 2026-11-23.
- Mockapetris, P. *RFC 1035: Domain Names - Implementation and Specification*. IETF, November 1987. https://www.rfc-editor.org/rfc/rfc1035. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata Rules: Flow Keyword and Protocol Keywords*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/rules/flow-keywords.html. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation: Protocol Analyzers*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
