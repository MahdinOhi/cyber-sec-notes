---
title: Secure Group Communication
aliases:
  - Group Key Agreement
  - MLS Protocol
tags:
  - cryptography
  - protocol
  - messaging
  - group-key
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Group Communication

> [!info]+ Key idea
>
> Group encryption is harder than pairwise encryption because members join and leave while everyone remains asynchronous. Sender keys are efficient but heal slowly after compromise; the Messaging Layer Security protocol uses ratchet trees and epochs to achieve forward secrecy and post-compromise security with cost that grows logarithmically with group size.

## Purpose and scope

A two-party secure channel can use X3DH and the Double Ratchet, described in [[Signal-Protocol-Fundamentals]] and [[Double-Ratchet-Algorithm]]. A group of fifty people cannot simply run a ratchet per pair and encrypt every message fifty times without unacceptable bandwidth. Nor can it use one static group key: removing a member would require rekeying everyone, and a member who leaves could still decrypt future messages.

This note surveys the cryptographic approaches to group communication. The main standards reference is RFC 9420, the Messaging Layer Security protocol, published in 2023. Older approaches include group key management with GDOI in RFC 3547, multicast security, and the sender-key scheme used by deployed messaging applications. Operational messaging concerns belong in `07-Web-Security/` and `03-Network-Security/`.

## Architecture, participants, and design goals

The participants in MLS are clients, an Authentication Service, and a Delivery Service. The AS lets members authenticate the credentials presented by other members; MLS assumes the AS is trusted. The DS routes messages between members; MLS is designed to remain confidential and intact even if the DS is compromised, although the DS can still refuse delivery.

The core abstraction is a group progressing through a linear sequence of epochs. In each epoch, the members agree on an epoch secret that only current members know. From it they derive keys for message encryption, membership authentication, and exports to other protocols. Membership changes create a new epoch, and the protocol ensures that removed members do not learn the new secret.

The goals are asynchronous group key establishment, forward secrecy, post-compromise security, efficiency from two members to thousands, and authenticated membership changes. Forward secrecy means a removed member or an attacker with old state cannot read new messages. Post-compromise security means a member whose keys were stolen can be healed by an update that introduces fresh entropy.

## The sender-key approach and its limits

A widely deployed approach distributes one symmetric sender key per member over pairwise Double Ratchet channels. Each member encrypts its messages with its own sender key; every other member holds a copy. A hash ratchet advances the sender key after each message, giving forward secrecy within that sender's stream.

The scheme is efficient: one encryption per message regardless of group size. Its weakness is post-compromise security. If an attacker learns a member's sender key, that attacker can passively read all of that member's future messages, because the hash ratchet is one-way and introduces no fresh entropy. Healing requires generating a new sender key and distributing it to every other member over pairwise channels, which costs O(n) messages per member and O(n^2) across the group. Removing a member requires the same redistribution.

This is acceptable for small, stable groups but scales poorly. It also places the delivery server in a powerful position for membership management because there is no cryptographic group state tying epochs together.

```mermaid
flowchart LR
    A["Member generates sender key"] --> B["Distribute over pairwise ratchet to every other member"]
    B --> C["Encrypt messages with sender key and hash ratchet"]
    C --> D{"Compromise or member removal?"}
    D -->|Yes| E["Generate new sender key and redistribute to all members"]
    D -->|No| C
```

The loop in the diagram is the problem. MLS replaces the quadratic redistribution with a tree structure.

## MLS ratchet trees and epochs

MLS arranges members at the leaves of a balanced binary tree. Each node holds a public key; the private key for a node is known only to members whose leaves are below it. To send fresh entropy to everyone except a removed member, a member encrypts to the sibling subtrees along the path from the removed leaf to the root. That takes O(log n) encryptions instead of O(n).

Each member holds only a partial view of the tree private keys, consistent with the invariant that a member knows a node's private key only if its own leaf is in that node's subtree. The resolution of a node lists the non-blank nodes that cover its descendants, which is what makes encryption to a subtree possible even when some nodes are blank.

The group's cryptographic state has three parts: the ratchet tree, a key schedule that derives an epoch secret and other secrets, and a secret tree used for per-message encryption. Each epoch has a distinct ratchet tree and secret tree. The key schedule takes the previous epoch's init secret and a new commit secret to produce the new epoch secret. Because the commit secret is generated fresh and is encrypted only to current members, removed members cannot derive it.

## KeyPackages, Proposals, Commits, and Welcome messages

A client publishes a KeyPackage to a directory run by the DS. The KeyPackage is a signed object containing the client's credential, capabilities, and an HPKE public key used to encrypt secrets to it. HPKE is standardised in RFC 9180.

To add a member, a current member downloads that client's KeyPackage, issues an Add proposal, and sends a Commit that applies the proposal and injects fresh entropy. The committer broadcasts the proposal and commit to the group and sends a Welcome message directly to the new member. The Welcome gives the new member the information needed to initialise its view of the key schedule and ratchet tree for that epoch. Once everyone has processed the commit, all members share an epoch secret that the new member can use but that the new member cannot use to read older epochs.

Updates and removals follow the same pattern. An Update proposal replaces a member's leaf with fresh key material; committing it produces post-compromise security for that member. A Remove proposal followed by a commit provides new entropy that removed members cannot derive. Applications should send updates regularly, on the order of hours or days for active groups, and should remove members that do not update.

```mermaid
flowchart TD
    A["Clients publish KeyPackages to directory"] --> B["Member A fetches KeyPackage for C"]
    B --> C["A sends Add proposal and Commit to group"]
    C --> D["A sends Welcome to C"]
    D --> E["Group advances to new epoch with fresh epoch secret"]
    E --> F["Members encrypt application messages with secret tree"]
    F --> G["Update or Remove proposal plus Commit creates next epoch"]
    G --> E
```

The flow shows that epochs are the unit of group security. Every membership change and every healing update creates one.

## Cryptographic primitives and message protection

An MLS cipher suite specifies an HPKE KEM, KDF, and AEAD, a hash algorithm, a MAC, and a signature algorithm. HPKE public keys are used for tree encryption and Welcome messages. Signatures authenticate Proposal, Commit, and KeyPackage objects; RFC 9420 supports Ed25519, Ed448, and ECDSA with NIST curves, with encodings taken from RFC 8032 and RFC 8446. To avoid cross-protocol confusion, every signed value is prefixed with a label beginning `MLS 1.0`, and encryption operations use a similar labelled context.

Application messages are PrivateMessages: signed, authenticated as coming from a member of the current epoch, and encrypted with keys from the secret tree. Proposal and Commit messages may be PublicMessage objects, which are signed but not encrypted, or PrivateMessage objects when confidentiality is needed. Message numbers and epoch identifiers provide replay protection, and the signature covers the group context so a commit from one group cannot be replayed into another.

## Authentication, trust model, and membership policy

The Authentication Service validates credentials, but MLS itself does not decide whether a credential should be trusted; that is the application's job. Credentials in KeyPackages bind an identity to a signature key. A client that adds a new member must check that the credential belongs to the intended person, just as in pairwise systems.

The DS is untrusted for confidentiality and integrity of group secrets. It can drop, delay, or reorder messages, which affects availability and can cause members to diverge temporarily. MLS detects inconsistent state through the linear epoch structure and authenticated commits, but an application must define how forks are resolved.

Access-control policy is layered on top. The protocol allows any member to issue a Remove proposal, but an application may restrict who is permitted to do so by checking the proposer's credential. This is a policy decision, not a cryptographic primitive.

## Security assumptions, attacks, and defenses

MLS assumes the AS is trustworthy, clients protect their private keys, signatures and HPKE are secure, and applications authenticate credentials correctly. It assumes the DS may be malicious but not that it can break cryptography.

Attacks include a malicious DS that withholds commits to keep members in different epochs, key-package reuse that lets an attacker add a stale or compromised client, insufficiently frequent updates that prevent post-compromise security, and forged credentials if the application fails to check them. Removing a member does not erase messages they already received, and nothing in cryptography can retrieve them.

Defenses include regular updates, prompt removal of inactive members, validation of KeyPackage credentials, checking that commits come from authorised members, and using a transport that provides reliable delivery as recommended by the MLS architecture. Group sizes in the thousands are supported, but very large groups increase the cost of Welcome messages and the impact of a compromised member.

## Group operations in detail

Each MLS operation changes the group's state only when it is committed. A proposal is a request: Add introduces a client identified by a KeyPackage, Update replaces a member's leaf keys, Remove excludes a member, and PreSharedKey injects entropy from an earlier epoch. Several proposals may be gathered before a single commit applies them all, which reduces the number of epochs during a burst of membership changes.

The committer creates a Commit message that references the proposals and generates fresh entropy for the group. For each new member there is a corresponding Welcome message encrypted to that member's HPKE key. The Welcome carries the group context, the ratchet tree, and the information needed to derive the epoch secret. A new member can read messages from the new epoch forward but not from earlier epochs, which is the forward-secrecy property for joining.

Removal works by encrypting the commit secret to the resolution of every subtree except the one containing the removed leaf. Because the removed member does not know the private keys for those sibling subtrees, it cannot decrypt the secret and therefore cannot derive the new epoch secret. This is the cryptographic enforcement of removal, independent of whether the delivery service cooperates.

Update proposals provide post-compromise security. When a member's leaf key is replaced and committed, the new entropy flows into the epoch secret. An attacker who had compromised the old leaf key loses access from that epoch onward, provided they do not control the committer or continuously substitute keys. The RFC recommends updates on the order of hours or days for active groups, not milliseconds, because the purpose is to bound a compromise window rather than to protect each message.

## Approaches compared

| Approach | Message encryption cost | Membership change cost | Forward secrecy | Post-compromise security |
|---|---|---|---|---|
| Pairwise mesh | O(n) encryptions per message | O(n) | Yes, per ratchet | Yes |
| Sender keys | One encryption per message | O(n) redistribution | Yes, via hash ratchet | Slow and expensive |
| MLS ratchet tree | One encryption per message | O(log n) | Yes, per epoch | Yes, per update |
| Static group key | One encryption per message | Full rekey | No | No |

The table explains why MLS was designed. It combines the per-message efficiency of sender keys with membership-change costs that grow logarithmically, while keeping the forward secrecy and post-compromise security of pairwise channels.

## Deployment considerations

MLS assumes a trusted Authentication Service and a largely untrusted Delivery Service. In practice the AS is often part of the identity provider and the DS is the messaging server. Applications must define how credentials are validated, how authorisation policies decide who may remove whom, and how forks caused by a malicious DS are resolved. The protocol provides the cryptographic tools; it does not provide the policy.

External joins are possible without a Welcome when a member publishes a GroupInfo object and an outsider creates an external Commit. Subgroups and successor groups can be linked to an existing group through resumption pre-shared keys, which lets members prove they belonged to an earlier epoch. These advanced features are useful for open communities and for reconfiguring groups after a compromise.

Interoperability requires agreement on an application profile: cipher suite, credential format, transport, and how the DS publishes KeyPackages. Implementations should validate against the RFC's test vectors and should test group operations with hundreds of members before deployment, because tree maintenance is easy to get subtly wrong.

## Epochs, forks, and recovery

A group has a single linear sequence of epochs, but a malicious delivery service can try to show different commits to different members. If two members apply different commits, they end up with different epoch secrets and can no longer communicate. MLS detects this through the group context, which includes the epoch identifier and a hash of the ratchet tree, and through the resumption pre-shared keys that can link epochs. Applications must define how to resolve a detected fork, typically by having a trusted member publish a canonical GroupInfo or by reinitialising the group.

Reinitialisation closes one group and creates a new one with the same members but different parameters. Branching starts a new group from a subset of participants while leaving the original intact. Both operations use a resumption pre-shared key from the old group, which proves that the creators were members of that group. This is useful after a serious compromise: the old group can be abandoned and a new one created with a clean cipher suite and fresh credentials.

Members that do not update their keys should eventually be removed, as the RFC recommends. A member who has been offline for a long time may be unable to process a commit because it lacks the intermediate tree state. Applications should define how much history the delivery service must retain and should remove members that exceed that bound rather than allowing the group's security to depend on indefinite message storage.

## Relationship to the rest of the vault

Pairwise messaging is covered in [[Signal-Protocol-Fundamentals]] and [[Double-Ratchet-Algorithm]]. The overall E2EE properties are in [[End-to-End-Encryption]]. HPKE is described in [[Key-Encapsulation]], and the signature primitives in [[Ed25519]] and [[ECDSA]]. Architectural design principles are in [[Protocol-Design-Principles]].

## References

- [RFC 9420: The Messaging Layer Security (MLS) Protocol](https://www.rfc-editor.org/rfc/rfc9420) — IETF, 2023. Accessed 2026-11-24.
- [RFC 9180: Hybrid Public Key Encryption](https://www.rfc-editor.org/rfc/rfc9180) — IETF, 2022. Accessed 2026-11-24.
- [RFC 3547: The Group Domain of Interpretation](https://www.rfc-editor.org/rfc/rfc3547) — IETF, 2003. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [The Double Ratchet Algorithm, revision 4](https://signal.org/docs/specifications/doubleratchet/) — Trevor Perrin and contributors, 2025. Accessed 2026-11-24.
