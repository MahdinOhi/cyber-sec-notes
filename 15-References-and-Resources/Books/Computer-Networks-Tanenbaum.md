---
title: "Computer Networks (Tanenbaum)"
module: References and Resources
category: Books
resource_type: book
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - book
  - networking
  - protocols
  - reference-model
url: https://www.cs.vu.nl/~ast/books/
related_modules:
  - 01-Networking-Fundamentals
  - 03-Network-Security
  - 15-References-and-Resources
---

# Computer Networks (Tanenbaum)

> [!info]+ Key idea
>
> A broad networking text organized around a layered reference model. It explains how each layer solves a distinct communication problem and how the layers cooperate in real networks.

---

## Purpose and audience

This book is useful when a learner needs one coherent model of the whole network stack. It connects physical signaling, framing, routing, end-to-end delivery, and application protocols inside a single vocabulary. The value is not memorization of layer names. The value is seeing why a design choice at one layer constrains the choices available at another.

The intended reader is a computer science student or a practitioner who already writes simple programs and now wants to understand the network beneath them. It suits a reader who prefers conceptual architecture before packet-level detail.

## Bibliographic record

The table below records only metadata that was confirmed from an official source.
A value of `not verified` means no official page available to this session confirmed the field.

| Field | Recorded value | Verification |
|---|---|---|
| Title | Computer Networks | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| Author | Andrew S. Tanenbaum | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| Publisher | not verified | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| Edition | 4th edition listed on the author's page; later editions not verified | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| Year | not verified | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| ISBN | not verified | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |
| Official URL | https://www.cs.vu.nl/~ast/books/ | Title, author, and edition confirmed from the author's official page; publisher, year, and ISBN not verified |

## Official source and verification

The official page of Andrew S. Tanenbaum at Vrije Universiteit Amsterdam was retrieved on 2026-11-27. The page lists software and supplementary material for his books and explicitly lists Computer Networks, 4th edition. A Pearson catalog URL was also tried, but the retrieved page described an unrelated title, so no Pearson-specific metadata is recorded here.

> [!note]+ Verification limit
>
> The publisher product page was not retrieved in a form that confirmed edition, year, or ISBN. Later editions may exist. The study map below is a learning aid assembled by this vault and must be checked against the book's own contents page.

## Organization and main topics

The work presents networking as a hierarchy of layers. Each layer offers a service to the layer above it and hides the mechanism that provides that service. The discussion moves from the physical medium upward to the application layer, with cross-cutting treatment of addressing, routing, congestion, and security. Protocol examples are used to show how abstract services become concrete message formats and state machines.

The following study map is a vault learning aid. It is not the publisher's table of contents.
Each entry names a subject and states the practical question that the subject answers.
Check the map against the book before relying on it for exam or course planning.

1. Physical layer — how bits become electrical, optical, or radio signals.
2. Data link layer — how frames, framing, error detection, and medium access work.
3. Network layer — how packets are addressed and forwarded across many networks.
4. Routing algorithms — how distance-vector and link-state methods build forwarding tables.
5. Congestion control — how a network reacts when too many senders compete for capacity.
6. Transport layer — how end-to-end delivery, ordering, and reliability are provided.
7. Application layer — how DNS, electronic mail, and the web use the transport service.
8. Reference models — how the book's layer model compares with the OSI model.
9. Addressing — how IPv4, IPv6, and subnetting structure network locations.
10. Quality of service — how delay, jitter, and loss are treated differently from throughput.
11. Network security — how authentication, encryption, and key distribution fit between layers.
12. Wireless networks — how shared media and mobility change the assumptions of wired design.
13. Performance measurement — how latency, bandwidth, and queueing are reasoned about.
14. Protocol design — how a service definition becomes a header and a state machine.
15. Case study reading — how to use a protocol description as a model for lab work.
16. Limitations of layering — where a strict layer model hides cross-layer behavior.

```mermaid
flowchart TD
  A["Physical signals"]
  B["Frames"]
  A --> B
  C["Routing"]
  B --> C
  D["Transport"]
  C --> D
  E["Applications"]
  D --> E
```

The diagram follows the data path upward. A learner who understands frames before routing can interpret a packet capture without confusing link addresses with network addresses.

## Where this resource fits

The difficulty level recorded for this resource is `intermediate`. That level describes the reading effort, not the importance of the subject. A resource at a higher level can still be useful to a beginner when it is consulted one section at a time.

The vault position of this note is in `15-References-and-Resources/Books`. The subject belongs primarily to 01-Networking-Fundamentals. Related notes listed below give alternative explanations or a structured revision plan. Read this note as a guide to choosing and using a resource, not as a replacement for the resource itself.

A learner should revisit this note after finishing the book. The verification fields record what was known at the time of writing. A later edition, a retired URL, or a corrected author list changes the record. Updating one field with evidence is better than replacing the entire note with a fresh but untraceable summary.

## Deep dive: concepts that matter

The paragraphs below explain the ideas that make this resource worth studying.
They are original vault writing. They do not reproduce or paraphrase the book's text.

Layering is an abstraction that lets one group reason about its own problem without solving every problem below it. A transport designer can speak in terms of a reliable byte stream and ignore the exact wiring, because the layer below promises to move frames. The benefit is manageable complexity. The cost is that a strict layer boundary can hide behavior that matters, such as a wireless link that loses packets for reasons the transport layer mistakes for congestion. A careful reader looks for those seams rather than treating the model as a physical law.

A service is what a layer promises to the layer above. A protocol is the set of rules that the peers in that layer follow to provide the service. These two ideas are easy to confuse because they are described in the same chapter. Keeping them separate clarifies many later subjects. For example, the network layer service is to move a datagram toward a destination, while the routing protocol is the distributed procedure that decides the next hop. A change to the protocol does not change the service definition.

Framing turns a continuous stream of bits into discrete units that a receiver can recognize. The receiver must know where a frame starts and ends, and it must detect damage without asking the sender to resend everything. Length fields, delimiter bytes, and cyclic redundancy checks are the common tools. A learner should ask what each mechanism guarantees and what it cannot detect. A checksum that detects random errors does not provide authentication, because an attacker can recompute it after changing the content.

Routing is a distributed computation. No single machine holds the whole answer, and every router works from a partial and slightly stale view of the network. Distance-vector methods exchange summaries of what each neighbor knows. Link-state methods flood local topology information so that each router builds its own map. Both approaches trade convergence speed against message overhead. Understanding that trade explains why a route can be temporarily wrong after a link change, which in turn explains transient loss in a real network.

Congestion is a resource-allocation problem, not simply a defect. When many senders share a bottleneck link, each sender increasing its rate hurts all the others. A system without feedback drives queues to overflow and wastes bandwidth on packets that will be dropped. Congestion control is the set of rules that infer how much capacity is available and back off when inference is wrong. The important lesson is that loss is both a symptom and a signal. Modern designs distinguish loss from delay because both can indicate pressure.

Reliability can be provided hop by hop or end to end. A hop-by-hop design asks each link to guarantee delivery, which duplicates work and still cannot protect against a failing middle box. An end-to-end design lets the endpoints detect gaps and retransmit, using sequence numbers and acknowledgments. TCP follows the end-to-end approach. This choice explains why sequence numbers belong to the transport layer and why an acknowledgment tells the sender what arrived, not what a router promised. It also explains why middle boxes that reorder packets complicate the design.

Addressing and naming solve different problems. An address identifies a location in the network so that a packet can be forwarded. A name identifies a resource that a human or an application wants to reach. Name resolution maps one to the other, and the mapping can change without the resource changing. Confusing the two leads to bad assumptions, such as expecting a name to imply a fixed location. A learner should trace a request from a typed name to a resolved address to a route, noting which system owns each step.

Security cuts across the layered model. Encryption can be placed at the link, network, transport, or application layer, and each placement protects a different span of the path. Authentication at one layer does not prove identity at another. A learner should ask which hops are trusted under each design and what the endpoints actually verify. This question prepares the reader for later study of transport security and network-layer security, where the same application can be protected in two different places with different guarantees.

## Topic-to-module study table

This table turns the study map into a plan. The module column names a vault folder as path text.
The exercise column points to one of the practical tasks listed earlier in this note.

| Subject | Vault module | Suggested exercise |
|---|---|---|
| Physical layer | `01-Networking-Fundamentals` | Draw a five-layer diagram |
| Data link layer | `03-Network-Security` | Trace a synthetic web request from an application message down to frames |
| Network layer | `15-References-and-Resources` | Given a small synthetic topology, compute a forwarding table by hand |
| Routing algorithms | `01-Networking-Fundamentals` | Compare two routing choices |
| Congestion control | `03-Network-Security` | Capture traffic from a local lab host |
| Transport layer | `15-References-and-Resources` | Draw a five-layer diagram |
| Application layer | `01-Networking-Fundamentals` | Trace a synthetic web request from an application message down to frames |
| Reference models | `03-Network-Security` | Given a small synthetic topology, compute a forwarding table by hand |
| Addressing | `15-References-and-Resources` | Compare two routing choices |
| Quality of service | `01-Networking-Fundamentals` | Capture traffic from a local lab host |
| Network security | `03-Network-Security` | Draw a five-layer diagram |
| Wireless networks | `15-References-and-Resources` | Trace a synthetic web request from an application message down to frames |

## Technical depth and learning curve

The text is conceptual and moderately mathematical. Routing and queueing sections use simple algebra and graphs, but the main demand is careful reading rather than advanced mathematics. The depth is sufficient to support later study of protocol specifications. It is not a substitute for a protocol reference or for hands-on capture analysis.

## Prerequisites

Readers who already know the items below move through Computer Networks (Tanenbaum) without frequent interruptions.

- Basic binary and hexadecimal notation
- Introductory programming in any language
- Familiarity with the idea of a client and a server
- Willingness to read a diagram alongside prose
- Basic arithmetic for routing and prefix examples
- Access to a packet capture tool for reinforcement

## Exercises and practical work

1. Draw a five-layer diagram and write one service offered by each layer
2. Trace a synthetic web request from an application message down to frames and back
3. Given a small synthetic topology, compute a forwarding table by hand
4. Compare two routing choices and explain which metric each one optimizes
5. Capture traffic from a local lab host and label each observed field with its layer

Use only a local lab or a packet capture you generated yourself. Do not capture traffic from shared or production networks without explicit authorization.

## Programming languages and tools

The practical material associated with Computer Networks (Tanenbaum) uses the following languages and tools.

- Prose and diagrams are the main teaching tools
- C appears in some editions for protocol examples
- Pseudocode is used for algorithms
- Wireshark display filters are useful for reinforcement
- Python is suitable for small addressing exercises

## Mapping to vault modules

The list below connects Computer Networks (Tanenbaum) to the vault modules that teach the same concepts.

- `01-Networking-Fundamentals/Network-Models` — the layered model discussed here.
- `01-Networking-Fundamentals/Protocols` — protocol behavior that the book motivates.
- `01-Networking-Fundamentals/Addressing-and-Routing` — addressing and forwarding exercises.
- `03-Network-Security/Security-Fundamentals` — where security is treated as a primary topic.

Related notes inside this domain: [[Study-Guide-Computer-Networks]], [[TCP-IP-Illustrated-Stevens]], [[00-Book-Index]].

## Strengths

- A single vocabulary covers the whole stack
- Layer boundaries are explained instead of assumed
- Routing and congestion are treated with unusual clarity
- The author's official page provides a stable verification anchor
- Good preparation for reading protocol specifications later

## Limitations

- Edition and ISBN are not verified in this vault
- Conceptual breadth leaves little room for packet-level detail
- Some examples predate current protocols and should be cross-checked
- Layered presentation can understate cross-layer optimization
- No verified publisher page was available during this check

## Recommended reading order

Read the reference-model chapters first. Move next to physical and data link ideas, then network and routing, then transport, then applications. Finish with security and wireless material. Pair each stage with the Computer Networks study guide in this folder and with a local packet capture exercise.

## Quick reference table

Use this table to find a subject and the question it answers. The module column gives a path text entry.

| Subject | Question answered | Vault module |
|---|---|---|
| Physical layer | how bits become electrical, optical, or radio signals. | `01-Networking-Fundamentals` |
| Data link layer | how frames, framing, error detection, and medium access work. | `01-Networking-Fundamentals` |
| Network layer | how packets are addressed and forwarded across many networks. | `01-Networking-Fundamentals` |
| Routing algorithms | how distance-vector and link-state methods build forwarding tables. | `01-Networking-Fundamentals` |
| Congestion control | how a network reacts when too many senders compete for capacity. | `01-Networking-Fundamentals` |
| Transport layer | how end-to-end delivery, ordering, and reliability are provided. | `01-Networking-Fundamentals` |
| Application layer | how DNS, electronic mail, and the web use the transport service. | `01-Networking-Fundamentals` |
| Reference models | how the book's layer model compares with the OSI model. | `01-Networking-Fundamentals` |
| Addressing | how IPv4, IPv6, and subnetting structure network locations. | `01-Networking-Fundamentals` |
| Quality of service | how delay, jitter, and loss are treated differently from throughput. | `01-Networking-Fundamentals` |
| Network security | how authentication, encryption, and key distribution fit between layers. | `01-Networking-Fundamentals` |
| Wireless networks | how shared media and mobility change the assumptions of wired design. | `01-Networking-Fundamentals` |

## Study session workflow

Before reading, open the bibliographic record and the verification section of this note. Decide whether the status is strong enough for your purpose. If the status is `UNVERIFIED`, treat the description as a learning goal rather than as a statement about a specific publication. Confirm the official URL yourself when the field is `not verified`.

During reading, keep the study map beside you. Mark each topic that you can explain without looking at another source. Return to the deep-dive paragraphs for the topics you cannot yet explain. Write a short answer in your own words and record where you found the evidence.

After reading, choose one exercise from this note and one vault module from the mapping section. Complete the exercise in an isolated lab using synthetic data. Record what you observed separately from what you inferred. That separation is the habit that makes security study reliable.

## Study checklist

Use these questions to test understanding after each reading session.
Answer them in your own words and check each answer against the official source listed below.

1. Explain in your own words: Physical layer?
2. Explain in your own words: Data link layer?
3. Explain in your own words: Network layer?
4. Explain in your own words: Routing algorithms?
5. Explain in your own words: Congestion control?
6. Explain in your own words: Transport layer?
7. Explain in your own words: Application layer?
8. Explain in your own words: Reference models?
9. Explain in your own words: Addressing?
10. Explain in your own words: Quality of service?
11. Explain in your own words: Network security?
12. Explain in your own words: Wireless networks?
13. Explain in your own words: Performance measurement?
14. Explain in your own words: Protocol design?
15. Explain in your own words: Case study reading?
16. Explain in your own words: Limitations of layering?

## Verification checklist for future maintainers

Run through these checks before changing a field in this note.

1. Open the official URL listed in the frontmatter and confirm that it still resolves.
2. Confirm that the page names the same title: Computer Networks.
3. Confirm the author field against the same page before changing it.
4. Check whether a newer edition exists and record the publisher's own wording.
5. Compare the edition field with the page: 4th edition listed on the author's page; later editions not verified.
6. Compare the year field with the page: not verified.
7. Verify the ISBN before using it in a purchase or library request.
8. Update `last_verified` only on the day the check is actually performed.

## Verification status

Status is `ACTIVE` because the author's official page was retrieved successfully on 2026-11-27. Title, author, and the fourth-edition label were confirmed there. Publisher, publication year, ISBN, and the existence of later editions were not confirmed and are recorded as `not verified`.

## References

- - [Software and supplementary material for Andrew S. Tanenbaum's Books](https://www.cs.vu.nl/~ast/books/) — Vrije Universiteit Amsterdam. Accessed 2026-11-27.
- `15-References-and-Resources/LEARNING-PLAN.md` — vault planning document and quality framework. Accessed 2026-11-27.
