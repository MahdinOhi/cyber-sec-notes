---
title: Threat Models
aliases:
  - Threat Modeling
tags:
  - cryptography
  - fundamentals
  - security-models
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Threat Models

> [!info]+ Key idea
>
> A threat model is a structured description of what a system must protect, who might attack it, what those attackers can do, and what happens if controls fail. Cryptography uses threat models to decide which security goals matter and which adversary capabilities a proof must withstand.

## Why threat modelling comes first

Security is relative to a threat. A lock that stops a careless visitor does not stop a burglar with bolt cutters. A cipher that hides a message from a passive observer may fail against an attacker who can submit chosen inputs and inspect results. Without a stated threat, any security claim is ambiguous.

Threat modelling is the process of making the threat explicit. It answers questions that otherwise remain implicit: what are we protecting, from whom, under what assumptions, and what is the cost of failure? The output is a list of assets, attack surfaces, adversary capabilities and controls, which then guide design decisions. See [[Security-Goals]] and [[Adversary-Models]].

In this series the term is used in two related ways. In system-security practice, a threat model describes a whole application or organisation and includes non-technical factors. In cryptographic proofs, the adversary model is a precise formal description of an attacker's capabilities and resources. This note covers the broader process; [[Adversary-Models]] covers the formal cryptographic version. The two must line up: a proof under a weak model does not address a real-world attacker with more capability.

> [!note]+ A threat is not a vulnerability
>
> A threat is a potential cause of harm, such as an attacker recording traffic. A vulnerability is a weakness that lets the threat occur, such as a nonce reuse bug. A risk combines the likelihood of the threat and the impact of the harm. See [[Passive-and-Active-Attacks]].

## The core questions

A useful threat model answers a small set of questions clearly.

What are the assets? Assets include data, keys, credentials, identities, availability and reputation. In a messaging system the assets are message content, metadata, private keys and the user's device.

Who are the adversaries? Possible actors include a passive network observer, a malicious server, another user, a compromised insider, a supply-chain attacker, a state-level actor and a future attacker with a quantum computer. Each has different capabilities and motivations.

What are the attack surfaces? These are the points where an attacker can interact with the system: the network, the user interface, APIs, logs, error messages, hardware boundaries, key storage, and the software supply chain.

What are the adversary's capabilities? Can they observe, modify, inject, delete or replay messages? Can they choose plaintexts or ciphertexts? Can they measure timing or power? Can they compromise endpoints? See [[Adversary-Models]].

What assumptions does the design rely on? Examples include secure randomness, honest certificate authorities, protected endpoints, and limited attacker computation; see [[Secure-Random-Number-Generation]] and [[Public-Key-Infrastructure]].

What controls mitigate each threat, and what residual risk remains? No model ends with perfect safety. It ends with an explicit statement of what is accepted.

## A worked example: a messaging feature

Suppose a team is adding an encrypted messaging feature. Threat modelling might proceed as follows.

The assets are the message content, the identity of the participants, the long-term private keys, and the metadata about who talks to whom.

The adversaries include a network observer who can record and modify packets, a malicious service operator who controls the server, and an attacker who later steals a user's device.

For the network observer, the relevant capabilities are passive observation and active injection. The controls are authenticated encryption, forward secrecy and replay protection; see [[AEAD]], [[Perfect-Forward-Secrecy]], and [[Replay-Protection]].

For the malicious server, encryption must be end to end so that the server never holds content keys, and key verification must let users detect substitution; see [[End-to-End-Encryption]] and [[Public-Key-Infrastructure]].

For the stolen device, cryptography offers limited protection because the attacker can read the screen or the decrypted message store. The mitigations are operational: local authentication, short retention, remote deletion. The residual risk is explicitly accepted.

For the long-term record of traffic, the team considers an attacker who stores ciphertext today and decrypts it later with a quantum computer. The control is a post-quantum or hybrid key exchange; see [[Hybrid-Post-Quantum-Key-Exchange]].

This example shows why a single algorithm choice cannot be the whole answer. Different threats require different controls, and some threats cannot be solved cryptographically.

## Methodologies and tools

Several structured methods help make threat modelling repeatable.

Asset-centric analysis starts by listing what matters and tracing every place it is stored, processed or transmitted. It is simple and effective for small systems.

Attack trees describe an attacker's goal as a root node and the possible ways to achieve it as branches. Leaves are concrete actions such as "guess password" or "steal backup." Attack trees help compare attack paths and identify cheap routes.

STRIDE is a mnemonic for six categories: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service and Elevation of privilege. Each category prompts questions about a component. STRIDE is a general security-engineering method rather than a cryptographic proof tool.

Kill-chain and MITRE ATT&CK style models describe the stages an attacker moves through, from reconnaissance to impact. They are valuable for detection engineering and are used in the network and system security domains.

Formal adversarial models describe capabilities mathematically, as in the CPA and CCA games; see [[Chosen-Plaintext-Attacks]] and [[Chosen-Ciphertext-Attacks]].

NIST SP 800-30 provides a general risk-assessment process, and NIST SP 800-53 catalogues controls. These are governance-level references rather than cryptographic proofs; see [[Cryptographic-Standards-and-Recommendations]].

No methodology is magic. The value comes from asking the questions consistently and recording the answers. A short, honest threat model is more useful than a long template filled with generic statements.

> [!tip]+ A minimal template
>
> Write four lists: assets, adversaries, assumptions, and controls with residual risk. Under each control, state which adversary it addresses. Anything with no control is a gap; anything a control does not address is residual risk.

## Trust boundaries

A trust boundary is a place where data passes from one security domain to another. Threat models should mark these boundaries because controls often fail there.

Examples include the boundary between a browser and a server, between an application and an operating system, between a process and a hardware security module, and between a user's device and a cloud service.

At a boundary, the receiving component must not assume that the sending component was honest or correct. Data must be validated, authenticated and interpreted consistently. A signature verified on one side of a boundary and trusted on the other without passing evidence across is a classic failure; see [[Authentication]] and [[Protocol-Design-Principles]].

Cryptographic keys often sit at trust boundaries. A key generated in hardware and used in software crosses a boundary when it is exported; a session key derived in a protocol crosses a boundary when it is handed to an application. Each crossing creates an opportunity for exposure; see [[Keys-and-Keyspaces]] and [[Insecure-Key-Storage]].

## Assumptions and their failure

Every threat model contains assumptions. Making them explicit is more important than making them optimistic.

Common assumptions include the following. The operating system is trusted. The random number generator is secure. Certificate authorities behave correctly. Users verify key fingerprints. Attackers are computationally bounded. Physical access is restricted. The network is hostile.

When an assumption fails, the controls built on it may fail. If users do not verify fingerprints, a key-substitution attack succeeds even though the cryptography is sound; see [[Key-Substitution]]. If the random generator is weak, keys become predictable; see [[Weak-Random-Number-Generation]]. If physical access is not restricted, hardware keys may be extracted.

Assumptions should be reviewed when the deployment changes. A system designed for a controlled data centre may be insecure when moved to a public cloud or a user's laptop. See [[History-and-Evolution-of-Cryptography]] for historical systems whose operational assumptions changed.

## Threat models versus adversary models

The distinction is worth stating precisely because the terms are sometimes used interchangeably.

A threat model is system-specific and broad. It includes assets, attackers, surfaces, assumptions, controls and residual risk. It answers "what are we protecting against in this deployment?"

An adversary model is mathematical and narrow. It specifies what a formal attacker can query, what information they see, how much time they have and what counts as winning. It answers "under which capabilities is this scheme proved secure?"

A cryptographic proof is valid only if the adversary model covers the relevant real-world attackers. A scheme proven secure against passive observers is not appropriate for a setting where attackers can inject messages. A scheme proven secure with perfect randomness is not safe if the deployment uses a weak generator. The threat model tells you which adversary model you need; see [[Adversary-Models]].

```mermaid
flowchart TD
    A["System and assets"] --> B["Threat model"]
    B --> C["Relevant adversary capabilities"]
    C --> D["Choose cryptographic adversary model"]
    D --> E["Select scheme with matching security definition"]
    E --> F["Check implementation and deployment"]
    F --> G{"Assumptions still hold?"}
    G -->|"No"| B
    G -->|"Yes"| H["Accepted residual risk"]
```

The diagram shows the loop between system-level and formal modelling. If deployment assumptions change, the threat model must be revisited, which may require a different security definition and a different scheme.

## Current threats in cryptography

A few broad threat classes dominate current cryptographic design.

Mass surveillance and passive recording favour strong encryption and long-term confidentiality; see [[Confidentiality]].

Active manipulation and protocol attacks favour authenticated encryption, transcript binding and strict error handling; see [[Passive-and-Active-Attacks]].

Endpoint compromise and credential theft favour short-lived keys, forward secrecy and hardware-backed storage; see [[Perfect-Forward-Secrecy]] and [[Insecure-Key-Storage]].

Supply-chain attacks favour reproducible builds, signed updates and diverse implementations; see [[Digital-Signatures]].

Quantum adversaries favour migration to the final post-quantum standards FIPS 203, 204 and 205; see [[Cryptographic-Standards-and-Recommendations]].

Implementation attacks favour constant-time code and hardware countermeasures; see [[Side-Channel-Attacks]].

## Worked example: a backup system

A second example shows how threat modelling changes when the setting changes. Consider an organisation that stores encrypted backups off site.

The assets are the backup data, the encryption keys, metadata about what is backed up, and the ability to restore when needed.

Adversaries include a thief who steals a backup medium, a cloud provider with administrative access to stored files, a former employee who knows the key management procedures, and a future attacker with a quantum computer.

A passive thief who only obtains the medium is stopped by strong encryption at rest, provided the key is not stored with the data; see [[XTS]] and [[Insecure-Key-Storage]].

A cloud provider that controls the storage infrastructure may access file names, sizes and access times unless those are protected separately. Cryptography on the file contents does not solve metadata exposure; see [[Confidentiality]].

A former employee who knows procedures may exploit weak key rotation or recover old keys from archived systems. The mitigation is a documented key lifecycle with rotation and destruction; see [[Keys-and-Keyspaces]].

A future quantum attacker who recorded encrypted backup traffic is a concern if the backup keys were transported using RSA or elliptic-curve key exchange. The mitigation is post-quantum key establishment; see [[Post-Quantum-Cryptography]].

An important residual risk is key loss. A backup system that is perfectly confidential but cannot be restored after the key is lost has failed its primary purpose. Threat modelling forces this trade-off into the open; see [[Security-Goals]].

## Attack trees and quantitative thinking

Attack trees help when a goal can be reached in several ways. The root is the attacker's objective, such as "read a user's messages." Branches are approaches: steal the device, compromise the server, break the transport encryption, or trick the user into revealing a credential. Each branch decomposes further.

The value of an attack tree is not the drawing but the questions it prompts. Which branch is cheapest? Which requires capabilities we assumed the attacker lacked? Which control covers several branches at once? If one branch has no control, the model has a gap.

Some teams add estimates of cost, likelihood or required skill to each leaf. This turns the tree into a quantitative aid, although the numbers are often rough. Even coarse estimates are useful for comparison: an attack costing a few hours of work deserves more attention than one requiring a state laboratory; see [[Computational-Security]] and [[Brute-Force-Attacks-Crypto]].

Attack trees also expose dependencies. If two branches rely on the same weak random generator, fixing that generator addresses both; see [[Weak-Random-Number-Generation]]. If two controls appear independent but share a key, a single compromise breaks both; see [[Cross-Protocol-Attacks]].

## Communicating the model

A threat model is useful only if the team can act on it. A short written document with a fixed structure works better than an elaborate diagram that nobody reads.

The document should list assets, adversaries, assumptions, trust boundaries, controls and residual risks. Each control should name the adversary it addresses. Each accepted risk should say why it is acceptable and who approved it. The model should be dated, because deployments change; see [[Cryptographic-Standards-and-Recommendations]] for the same practice applied to algorithm status.

Review triggers are worth defining in advance. A change in deployment environment, a new integration, a reported vulnerability in a dependency, or a standards update should prompt a review. Without such triggers, models become stale and give false comfort.

> [!tip]+ Keep it honest
>
> The most valuable sentence in a threat model is often "we accept this risk because...". It forces a decision rather than an assumption. A model with no accepted risks is usually either incomplete or unrealistic.

## Relationship to risk assessment frameworks

Organisational risk frameworks such as NIST SP 800-30 describe a broad process: identify assets and threats, assess likelihood and impact, select controls, and monitor. Cryptographic threat modelling fits inside this process as the technical analysis of which mechanisms are needed; see [[Cryptographic-Standards-and-Recommendations]].

The vocabularies differ slightly. An organisational risk assessment speaks of likelihood and impact. A cryptographic analysis speaks of adversary capability and advantage. The two connect through the decision about whether a control is adequate: a control is adequate when it reduces the relevant risk to an acceptable level under the stated assumptions; see [[Cryptographic-Security-Levels]].

Keeping the two levels distinct avoids confusion. A proof that a cipher is IND-CCA secure does not tell an organisation whether its overall risk is acceptable, because risk also depends on endpoint security, user behaviour and operational response; see [[Adversary-Models]].

## Summary

A threat model states what a system protects, who might attack, what they can do, which assumptions hold, and what residual risk remains. It guides the choice of security goals and cryptographic schemes. Trust boundaries and assumptions deserve special attention because failures usually occur there. The formal adversary models used in proofs must cover the capabilities identified by the threat model.

The next note, [[Adversary-Models]], formalises those capabilities and explains the standard attack games.

## References

- [NIST SP 800-30 Revision 1: Guide for Conducting Risk Assessments](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf) — National Institute of Standards and Technology, 2012. Accessed 2026-11-24.
- [NIST SP 800-53 Revision 5: Security and Privacy Controls](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
