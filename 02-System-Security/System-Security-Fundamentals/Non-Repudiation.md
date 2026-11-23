---
title: Non-Repudiation
aliases:
  - Nonrepudiation
  - Proof of Origin
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Non-Repudiation

> [!info]+ Key idea
>
> Non-repudiation means producing evidence that makes it impractical for an actor to deny having performed an action. Technically it relies on signatures and protected records; legally its weight depends on how keys and evidence were handled, not on mathematics alone.

## Definition and relationship to accountability

Non-repudiation is the property that an entity cannot reasonably deny the authenticity of its signature or the origin of a message or action. It is the strongest member of the family of evidence-related objectives.

The distinction from [[Accountability]] matters. Accountability says a system can trace an action to an identity: the log names `labuser`. Non-repudiation says the system can prove the claim to a third party: a signature made with a key that only `labuser` controlled, a trusted timestamp, and a chain of custody for the evidence.

An ordinary server log gives accountability but weak non-repudiation. Any administrator with write access could have inserted the line. A signed transaction with a trusted timestamp is much harder to dispute. In short: accountability is internal attribution; non-repudiation is attributable evidence that survives challenge.

> [!note]+ What "cannot deny" really means
>
> It is a practical and legal claim, not a logical certainty. An actor can always claim their key was stolen. Good evidence makes that claim implausible or irrelevant; it does not make denial impossible.

## The technical basis: digital signatures

A digital signature scheme uses a key pair: a private key kept secret by the signer and a public key distributed to verifiers. Signing involves computing a digest of the data and applying a mathematical operation with the private key. Verification uses the public key to check that the signature corresponds to exactly that data.

Three properties make this useful:

- Only the holder of the private key could have produced a valid signature, assuming the key was not compromised.
- Any change to the data, even one character, invalidates the signature.
- Anyone with the public key can verify, without needing the private key or a live connection to the signer.

That third property is important for non-repudiation: verification does not depend on the system that produced the record, so a corrupted or compromised host cannot simply rewrite history.

FIPS 186-5, the Digital Signature Standard, specifies approved algorithms including RSA, DSA, and ECDSA. Hash functions such as SHA-256 are used to produce the digest; see [[Integrity]] for the digest properties.

### A worked example with GnuPG

The following is a lab-only demonstration. Generate a key, sign a file, and verify it. Use an isolated VM and dummy identities.

```bash
# Lab only. Generate a signing key; answer the prompts with dummy values.
gpg --batch --quick-generate-key "Lab Signer <lab@lab.local>" ed25519 sign 0

# Create a short file to sign.
echo "Lab transfer authorization for order 1001" > transfer.txt

# Create a cleartext signature; output goes to transfer.txt.asc.
gpg --clearsign transfer.txt

# Verify the signature.
gpg --verify transfer.txt.asc
# Example output (illustrative)
# gpg: Signature made Mon 23 Nov 2026 08:14:02 UTC
# gpg:                using EDDSA key A1B2C3D4E5F6...
# gpg: Good signature from "Lab Signer <lab@lab.local>"
```

`--quick-generate-key` creates a key with minimal prompts; `ed25519` selects the Ed25519 algorithm; `sign` limits its use to signing; `0` means no expiry for this lab example (production keys should have an expiry and rotation plan). `--clearsign` produces a readable file with the signature appended. `--verify` checks the signature against the signed content.

Reading the output: "Good signature" confirms the bytes match and the key made the signature. It does not confirm that you trust the key's owner — that depends on how you obtained and validated the public key, which is the role of a public-key infrastructure (PKI).

### A worked example with OpenSSL

This example signs a file directly with a private key and verifies with the matching public key.

```bash
# Lab only. Generate an RSA private key and extract its public key.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out lab_private.pem
openssl pkey -in lab_private.pem -pubout -out lab_public.pem

# Sign a digest of the file.
openssl dgst -sha256 -sign lab_private.pem -out transfer.sig transfer.txt

# Verify it.
openssl dgst -sha256 -verify lab_public.pem -signature transfer.sig transfer.txt
# Example output (illustrative)
# Verified OK
```

`genpkey` generates a private key; `rsa_keygen_bits:2048` selects the key size. `pkey -pubout` derives the public key. `dgst -sha256 -sign` hashes the file with SHA-256 and signs the digest, writing the signature to `transfer.sig`. The `-verify` form checks the signature using the public key and prints `Verified OK` on success.

Protect `lab_private.pem`: anyone holding it can sign as this identity. In production it would live in a hardware security module or protected keystore, with access logged.

### Signed commits as evidence

Version control can carry signatures too:

```bash
git log --show-signature -1
# Example output (illustrative, abbreviated)
# commit 9f3c1a2...
# gpg: Signature made Mon 23 Nov 2026 08:20:11 UTC
# gpg: Good signature from "Lab Signer <lab@lab.local>"
# Author: Lab Signer <lab@lab.local>
# Date:   Mon Nov 23 2026 08:20:11 2026 +0000
#     Add transaction approval step
```

`--show-signature` displays signature verification for the most recent commit (`-1`). It binds the commit content, author, and timestamp to a key, which helps establish who introduced a change.

## Supporting evidence: PKI, timestamps, and logs

A signature is only as meaningful as the identity bound to the key. A PKI (public-key infrastructure) supplies that binding through certificates signed by a Certificate Authority (CA) that verified the subject according to a documented policy. Module 3 covers certificate lifecycle in [[Certificate-Management]]. If the CA's verification was weak, the signature proves little about the real-world person.

A trusted timestamp proves that a signature existed at a particular time, which matters when a key is later revoked or expired. RFC 3161 defines a Time-Stamp Protocol in which a trusted authority signs a digest together with the current time. Without it, a signer could claim a document was created after their key was compromised.

Logs contribute when they are protected. Append-only storage, immediate shipping to an independent collector, and synchronised time ([[Time-Synchronization]]) make a log harder to dispute. A record signed by the generating system and timestamped by an independent service is stronger still. [[Accountability]] covers the logging foundations.

Together these form an evidence chain: identity proofing, key protection, signature, trusted timestamp, and preserved record. A weakness in any link weakens the claim.

> [!important]+ Mathematics is only one link
>
> A valid signature from a key whose private half was shared among ten people provides almost no non-repudiation. The organisational handling of keys is as important as the algorithm.

## Legal and technical meaning

In a technical context, non-repudiation is about verifiable evidence: can we demonstrate the origin and integrity of a record to an independent verifier? In a legal context, it is about admissibility and persuasive weight. A court or regulator asks different questions:

- Was the key under the actor's sole control at the time?
- Was identity proofing adequate when the certificate was issued?
- Has the evidence been preserved with a documented chain of custody?
- Are the algorithms and key lengths still considered sound?
- Do local laws recognise electronic signatures for this kind of transaction?

Many jurisdictions recognise electronic signatures, but the rules differ. Some distinguish a simple electronic signature from a qualified or advanced one with specific identity-proofing and key-storage requirements. This series does not give legal advice; it explains the technical conditions that make a legal argument possible.

NIST SP 800-53 Rev. 5 includes a dedicated Non-Repudiation control family objective (AU-10), which requires the system to be able to prove the origin, submission, and delivery of information and to protect the evidence from alteration. That framing captures the engineering task precisely.

## Limitations and failure modes

- Private key compromise: an attacker who steals the key can produce valid signatures indistinguishable from the owner's. Revocation helps only if verifiers check it promptly.
- Key sharing: common with shared service accounts, it removes the link between key and person.
- Weak identity proofing: a certificate tied to an unverified email address proves control of that address, not a real-world identity.
- Algorithm or hash weakness: deprecated algorithms such as MD5 and SHA-1 undermine evidence even when the process was honest.
- Timestamp gaps: without a trusted timestamp, it is hard to show a signature predates a key compromise or expiration.
- Insider access to evidence stores: if administrators can alter the evidence repository, the chain of custody breaks.
- Metadata manipulation: clocks, IPs, and user-agent strings can be spoofed; signatures cover data, not necessarily every contextual claim attached to it.
- Operational reality: people can be coerced, tricked, or simply mistaken. Technical evidence does not settle every dispute.

## Chain of custody

Evidence loses weight when its handling is unclear. Chain of custody is the documented history of who collected, transferred, stored, and examined an item, with times and reasons. For digital evidence this includes the original hash of the data, the tools and versions used, the identity of the examiner, and the storage location with access controls. [[Integrity]] explains why a digest must be computed before analysis and preserved: any later change to the evidence makes the digest mismatch.

In a system designed for non-repudiation, chain of custody extends to the signing keys. Record how a key was generated, who had access, when it was used, and how it was retired. A signature is much harder to dispute when the key's entire lifecycle can be shown. This is also why trusted timestamps matter: they place the signature at a point in the key's valid lifetime.

Operational logs contribute when they are collected independently and retained without alteration. [[Accountability]] covers the logging mechanisms; this note adds the requirement that the evidence itself be protected and its handling recorded. Without that, a technically valid signature can still fail to persuade.

## Detection, verification, and good practice

Always verify signatures rather than trusting a filename or a claim of authenticity. Check which key made the signature, whether that key is trusted and unexpired, and whether revocation information is current. Preserve the original signed bytes; converting a document can invalidate the evidence.

For systems that need strong non-repudiation:

1. Issue keys to individuals, not groups, with documented proofing.
2. Store private keys in protected hardware where possible.
3. Use trusted timestamps and long-term validation data.
4. Send audit records to append-only, independently controlled storage.
5. Restrict and log access to the evidence store itself.
6. Retain evidence according to a defined schedule with a documented chain of custody.
7. Recheck algorithm and key-length guidance as standards evolve.

## Summary

Non-repudiation turns internal attribution into evidence that can withstand challenge. Digital signatures provide the core mechanism, while PKI, trusted timestamps, and protected logs supply identity and context. Its limits are mostly organisational: key handling, proofing, and evidence custody matter as much as the cryptography. It is the strongest of the evidence objectives and the one most easily overclaimed.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://doi.org/10.6028/NIST.FIPS.186-5) — National Institute of Standards and Technology, February 2023. Accessed 2026-11-23.
- [RFC 3161: Time-Stamp Protocol (TSP)](https://www.rfc-editor.org/rfc/rfc3161) — IETF, August 2001. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [GnuPG documentation](https://gnupg.org/documentation/) — GNU Project, current. Accessed 2026-11-23.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project, current. Accessed 2026-11-23.
