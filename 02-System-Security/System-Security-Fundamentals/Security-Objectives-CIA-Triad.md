---
title: Security Objectives — The CIA Triad
aliases:
  - CIA Triad
  - Confidentiality Integrity Availability
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Objectives — The CIA Triad

> [!info]+ Key idea
>
> Confidentiality, integrity, and availability are the three goals that security controls serve. They are a model for reasoning about protection, not a checklist: the objectives can conflict, and a real design must balance them against the system's purpose.

## What a security objective is

Before choosing a control, you need to say what the control is for. "Make the system secure" is not an answer you can test. A security objective is a property you want the system to maintain, stated clearly enough that you can ask whether it holds.

The oldest and most widely used set is the CIA triad: confidentiality, integrity, and availability. The phrase "CIA" here has nothing to do with any intelligence agency; it is simply the initials of the three words.

Each of the three has its own full note in this module: [[Confidentiality]], [[Integrity]], and [[Availability]]. This note explains the triad as a model, where it came from, how the objectives interact, and why later authors added more.

## Origins and development

The three properties grew out of earlier work on secure communications and, later, computer security. Keeping messages secret is an ancient concern; detecting tampering and ensuring a service is there when needed became explicit engineering requirements as information moved onto shared machines and networks.

In the 1960s and 1970s, researchers studying time-sharing systems formalised the idea that a protection system must control who may read information, who may change it, and whether legitimate users can still get service. Saltzer and Schroeder's 1975 paper, "The Protection of Information in Computer Systems," set out design principles and defined terms such as authorisation, authentication, and accountability that are still in use; see [[Security-Principles]].

By the 1980s the three properties were routinely named together, and government and standards guidance made them the basis for classifying systems. In the United States, FIPS 199 requires federal systems to be categorised by the potential impact on confidentiality, integrity, and availability. NIST SP 800-12 Rev. 1 uses the same three as the starting point for explaining information security, and FIPS 200 sets minimum controls for each impact level. ISO/IEC 27001 likewise organises security around these properties.

The exact wording varies between sources — some say secrecy instead of confidentiality, or authenticity instead of integrity in older texts — but the underlying ideas are stable. The triad is a model with wide agreement, not a law of nature.

> [!note]+ Model, not measurement
>
> The triad tells you what to protect. It does not tell you how much protection is enough. For that you need risk analysis ([[Threat-Vulnerability-Risk-and-Exploit]]) and a clear statement of what the system is for.

## The three objectives in brief

Confidentiality means that information is accessible only to those authorised to see it. It covers data at rest, in transit, and in use. Its mechanisms include encryption, access control, and classification.

Integrity means that information and systems are accurate, complete, and unaltered except by authorised actions. It has two faces: data integrity (the content is correct) and system integrity (the machine behaves as intended). Its mechanisms include hashing, digital signatures, transaction controls, and code integrity checks.

Availability means that authorised users can use the system and its data when they need to. It covers uptime, capacity, and recovery. Its mechanisms include redundancy, failover, capacity planning, backups, and denial-of-service defences.

A single control often serves more than one objective. Full disk encryption supports confidentiality when the machine is off, but it can complicate availability during recovery if keys are lost. A signed software update supports integrity, and it supports availability by preventing a malicious update from bricking the host.

## The triad as a reasoning tool

The real value of the triad appears when you analyse a change or an incident.

Consider adding a new remote access service to a server. Asking only "is it secure?" produces vague answers. Asking the triad produces specific ones:

- Confidentiality: does the service encrypt its traffic, and which accounts may connect?
- Integrity: can an attacker modify data through it, and is the service's own code verified?
- Availability: does it consume resources that other services need, and what happens if it fails?

The same structure works for incidents. A ransomware event is primarily an availability and integrity incident (files encrypted, records altered), but it can also be a confidentiality incident if the attacker threatened to publish stolen data. Labelling the objectives correctly determines which controls and response steps matter.

## Tensions between the objectives

A central lesson of system security is that the objectives compete. Optimising one at the expense of the others is easy; balancing them is the actual work.

### Confidentiality versus availability

Adding authentication steps, encrypted channels, and lockout rules makes unauthorised access harder, but each step adds delay and a new failure mode. A strict lockout policy that disables an account after five failed attempts protects against password guessing, yet it also lets an attacker deny service to a legitimate user simply by guessing wrong five times. Requiring a hardware token improves confidentiality but stops work if the token is lost.

Encryption illustrates the same tension. Encrypting a disk is cheap at runtime, but key management, recovery, and performance at high I/O rates all affect availability. Losing the only copy of a recovery key can turn a protective control into permanent data loss.

### Integrity versus availability

Strict integrity checks reject anything that fails validation. If a legitimate but malformed record arrives, the system refuses it — which may be correct behaviour for a financial ledger but unacceptable for a high-volume logging pipeline where losing records is worse than accepting a few imperfect ones.

Verification also costs time. Signature checking, transaction logging, and quorum decisions add latency. In a system with tight response-time requirements, designers sometimes batch verification to reduce overhead, accepting a small window in which unverified data is used.

### Confidentiality versus integrity

These two are often assumed to be the same thing. They are not. Encryption without authentication can hide data while allowing an attacker to modify it undetectably: changing ciphertext can produce a predictable change in the decrypted plaintext for some modes. A system that only encrypts, without a message authentication code or signature, has confidentiality but not integrity. Conversely, a signed but unencrypted file has integrity but no confidentiality at all.

### Availability versus both

High availability can push designers toward faster failover and looser consistency. A replicated database that serves a read from a lagging replica during an outage improves availability but may return stale data, violating integrity. A cached authentication decision improves response time and availability but can keep a revoked user's access alive until the cache expires — a complete-mediation failure discussed in [[Complete-Mediation]].

> [!warning]+ There is no universal optimum
>
> The right balance depends on the system. A hospital's patient-record system and a public news website weigh the same objectives very differently. State the priority explicitly, and record who decided it.

## Why more objectives were added

By the 1990s and 2000s, distributed systems and electronic commerce exposed gaps in the triad. Three properties were repeatedly needed but did not fit neatly into the original three.

Authenticity answers "is this entity really who it claims to be?" Integrity tells you a message was not changed; it does not by itself tell you who sent it. A modified file and a file from the wrong sender are different failures. Digital signatures and certificates address this; see [[Authenticity]].

Accountability answers "which identity performed this action?" Logging and unique user IDs make it possible to attribute events. A system can be confidential, intact, and available while still being unable to say who changed a setting; see [[Accountability]].

Non-repudiation answers "can the actor reasonably deny having done it?" It is a stronger claim than accountability because it requires evidence that would convince a third party, usually a digital signature or a protected audit trail; see [[Non-Repudiation]].

Some authors proposed larger lists that also include properties such as possession or control and utility. These extensions are useful in specific contexts, but the expanded sets never displaced the triad because the three original properties map cleanly to the mechanisms engineers actually build. NIST guidance still categorises impact in terms of the original three.

> [!tip]+ A compact way to hold all six
>
> Confidentiality, integrity, and availability describe the state of the system. Authenticity, accountability, and non-repudiation describe the quality of the evidence about who interacted with it.

## Seeing the objectives on a host

A few read-only commands show how the objectives appear in practice. Assume a lab host running Ubuntu 24.04.

The `stat` command displays file metadata. Here it shows the permission string and owner of a sensitive system file, which is a confidentiality mechanism.

```bash
# Example output on Ubuntu 24.04 (illustrative)
stat -c '%A %U:%G %n' /etc/shadow
# -rw-r----- root:shadow /etc/shadow
```

`%A` prints the symbolic permission bits, `%U` and `%G` the owner and group, and `%n` the filename. The result says only root can write the file and only root and the shadow group can read it. If those bits were `-rw-rw-rw-`, confidentiality would be lost even though the file still exists.

The `sha256sum` command computes a cryptographic digest, a fixed-length value that changes if the input changes. It supports integrity verification.

```bash
sha256sum /etc/ssh/sshd_config
# Example output (illustrative)
# 3f9a...d41c  /etc/ssh/sshd_config
```

A saved digest can be compared later to detect changes. For real system files, package managers and file-integrity tools do this automatically; the manual command is useful for learning and for spot checks. Note that a digest stored on the same writable disk proves little against an attacker who can rewrite both — a point developed in [[Integrity]].

Availability appears in service and uptime checks:

```bash
# Example output (illustrative)
systemctl is-active ssh
# active

uptime
#  08:12:33 up 14 days,  3:11,  2 users,  load average: 0.12, 0.18, 0.21
```

`is-active` reports whether a service is running; `uptime` shows how long the machine has been running and the load average (a measure of how many processes are competing for CPU). A high load average relative to the CPU count can indicate a capacity problem or a denial-of-service condition.

## Advanced considerations

Two further points matter as you progress.

First, the objectives apply at every layer, not just to data. Firmware integrity, kernel availability, and service confidentiality are all meaningful phrases. [[What-Is-a-Computer-System]] introduced the stack; each layer has its own version of the triad.

Second, security objectives are not the only goals of a system. Performance, usability, cost, and maintainability also matter and often conflict with security. A design that maximises all three security objectives at any cost will probably be unusable. Risk management is the discipline of choosing how much of each objective is enough; [[Threat-Vulnerability-Risk-and-Exploit]] supplies the vocabulary, and [[Security-Controls]] shows how selected controls implement the choice.

## Summary

The CIA triad — confidentiality, integrity, availability — is the foundational model for security objectives. It emerged from decades of protection research and is embedded in standards such as FIPS 199 and NIST SP 800-12. Its usefulness lies in forcing specific questions, but the objectives can conflict, so designs must balance them explicitly. Authenticity, accountability, and non-repudiation were added later to describe identity and evidence about actions, and each has its own note in this module.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [FIPS 199: Standards for Security Categorization of Federal Information and Information Systems](https://doi.org/10.6028/NIST.FIPS.199) — National Institute of Standards and Technology, February 2004. Accessed 2026-11-23.
- [FIPS 200: Minimum Security Requirements for Federal Information and Information Systems](https://doi.org/10.6028/NIST.FIPS.200) — National Institute of Standards and Technology, March 2006. Accessed 2026-11-23.
- [ISO/IEC 27000:2018 — Information technology — Security techniques — Information security management systems — Overview and vocabulary](https://www.iso.org/standard/73906.html) — International Organization for Standardization, 2018. Accessed 2026-11-23.
- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), 1975. Accessed 2026-11-23.
