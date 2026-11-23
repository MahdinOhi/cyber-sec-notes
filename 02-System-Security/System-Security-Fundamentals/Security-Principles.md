---
title: Security Principles
aliases:
  - Classic Security Design Principles
  - Saltzer and Schroeder Principles
tags:
  - system-security
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Principles

> [!info]+ Key idea
>
> Security principles are time-tested guidelines for designing mechanisms that resist attack. They do not guarantee security, but ignoring them reliably produces systems with predictable, preventable weaknesses.

## Where the principles came from

In 1975, Jerome Saltzer and Michael Schroeder published "The Protection of Information in Computer Systems" in the Proceedings of the IEEE. The paper is a tutorial on protection mechanisms, but its most enduring contribution is a section listing eight design principles for secure systems. Those principles were drawn from experience with early time-sharing systems, where many users shared one machine and the operating system had to keep them apart.

The paper's glossary is still instructive. It defines a principal as "the entity in a computer system to which authorizations are granted; thus the unit of accountability," and a domain as "the set of objects that currently may be directly accessed by a principal." Those two ideas — principals and the domains they may reach — underlie almost every principle that follows.

The principles are not laws of physics. They are heuristics: rules of thumb that tend to produce better designs because they account for how software is actually built, used, and misused. A system can follow all eight and still be insecure; a system that violates several will almost certainly have exploitable weaknesses.

> [!note]+ Objectives versus principles
>
> [[Security-Objectives-CIA-Triad]] defines what you want (confidentiality, integrity, and so on). Principles describe how good mechanisms behave. [[Security-Controls]] describes the concrete safeguards that implement both.

## The eight classic principles

### 1. Economy of mechanism

Keep the design as small and simple as possible. A small mechanism has fewer places for bugs to hide, is easier to review, and is easier to verify. Every extra feature, option, and configuration branch adds a potential failure.

In host security this supports attack-surface reduction ([[Attack-Surface]]): remove services, accounts, and features the system does not need. A minimal kernel configuration and a minimal set of installed packages are easier to defend than a general-purpose installation.

### 2. Fail-safe defaults

The default action should be denial of access, and the mechanism should start with the most restrictive state. Access is granted explicitly, not assumed. A firewall that drops everything unless a rule permits it, and a file permission model where new files are not world-readable, are examples.

The opposite — allowing by default and trying to block known bad cases — fails whenever the blocking list is incomplete. See [[Fail-Safe-Defaults]].

### 3. Complete mediation

Every access to every object must be checked, every time, and the check must not be bypassable. Checking once at login and trusting the result forever leaves a gap when permissions change or when a cached decision becomes stale.

This principle also explains time-of-check to time-of-use problems and why caches of authorisation decisions are dangerous. See [[Complete-Mediation]].

### 4. Open design

The security of a mechanism should not depend on keeping its design secret. Security should rest on keys, credentials, and well-reviewed algorithms, not on obscurity. A design that is only secure while nobody understands it tends to fail as soon as it is examined.

This is why cryptographic algorithms are published and standardised, while keys remain secret. It is also why proprietary security mechanisms viewed only by their vendors deserve scepticism.

### 5. Separation of duty

A critical operation should require more than one party, so that no single compromised or malicious individual can complete it alone. Requiring two people to authorise a large payment, or separating the role that creates an account from the role that approves it, reduces insider risk.

See [[Separation-of-Duties]].

### 6. Least privilege

Each principal should operate with the minimum privileges needed to accomplish its task, and only for as long as needed. A service that only needs to write one log file should not run as root.

See [[Principle-of-Least-Privilege]].

### 7. Least common mechanism

Mechanisms shared by many users should be minimised, because every shared component is a potential channel between parties who should be isolated. Shared temporary directories, shared caches, and a single global service account are examples where one user's activity can affect another's.

The modern equivalents are tenant isolation, process separation, and careful design of shared libraries and caches. Side channels described in [[Confidentiality]] are often a failure of this principle.

### 8. Psychological acceptability

Security mechanisms must be usable, or people will work around them. If a control is slower or more confusing than the task it protects, users will find a shortcut — writing passwords on notes, disabling prompts, or sharing accounts.

This principle is a reminder that human behaviour is part of the system. It connects to [[Security-Policies-and-Procedures]] and to the authentication guidance in [[Authenticity]].

## Related modern principles

Four further ideas are widely used alongside the original eight. They are not all in the 1975 list, but they are standard practice now.

Defense in depth means layering controls so that one failure does not expose the whole system. It is a strategy for applying the other principles rather than an independent rule; see [[Defense-in-Depth]].

Defense in depth should not be confused with redundancy of the same control. Two identical locks from the same manufacturer with the same key do not provide depth; they provide the same single point of failure twice.

Minimise attack surface means reducing the sum of points where an unauthorised user can interact with the system; see [[Attack-Surface]].

Zero trust is a modern architectural stance: never trust a request solely because it came from inside a network boundary; verify each request. It is an application of complete mediation and least privilege at organisational scale, and it relates to [[Security-Boundaries-and-Trust-Boundaries]].

Secure by default means that products ship in a safe configuration, with dangerous features off until deliberately enabled. This overlaps with fail-safe defaults but is often used about product and vendor behaviour.

## How to apply the principles

A practical method is to take a design and ask a fixed set of questions:

1. What is the smallest mechanism that could do the job? (Economy of mechanism)
2. What happens when something is missing, malformed, or fails? (Fail-safe defaults)
3. Is every access checked at the moment of use? (Complete mediation)
4. Does security depend on a secret design, or only on keys and credentials? (Open design)
5. Can one person complete the sensitive operation alone? (Separation of duty)
6. Does each component have only the rights it needs? (Least privilege)
7. What do components share that could leak or interfere? (Least common mechanism)
8. Will people follow the control, or work around it? (Psychological acceptability)

These questions are used implicitly throughout the series. Module 2 applies them to host hardening, Module 3 to configuration, and Module 7 to software design.

> [!warning]+ Principles can conflict
>
> Psychological acceptability may push toward fewer prompts, while complete mediation wants more checks. Economy of mechanism may remove a feature that separation of duty relied on. There is no formula for resolving this; state the trade-off and decide based on risk.

## A worked example: adding a backup service

Suppose a team adds a backup agent to a server. Applying the principles produces a concrete checklist.

- Economy of mechanism: choose an agent with a single clear purpose, and remove the old, unused backup scripts.
- Fail-safe defaults: the agent's configuration file is readable only by its service account; it does not start with a default password.
- Complete mediation: the agent authenticates on every job, and its credentials are revoked when it is decommissioned.
- Open design: rely on standard authentication and encryption, not an undocumented protocol.
- Separation of duty: the account that configures backup jobs is not the account that can delete backups.
- Least privilege: the agent can read only the directories it must back up and write only to the backup destination.
- Least common mechanism: it does not share a credential with the monitoring agent or the application.
- Psychological acceptability: restore instructions are simple enough that an operator can follow them under pressure at 3 a.m.

The result is a design with clear limits. If the agent is compromised, the attacker inherits only its narrow rights, cannot erase the backups, and cannot use its credentials elsewhere.

## Principles in modern architectures

The eight principles were written for time-sharing systems, yet they map directly onto current designs. Container isolation and microservices are modern forms of least common mechanism and process separation: each service gets narrow rights and a small shared surface. Infrastructure as code supports economy of mechanism, because a declared configuration can be reviewed and diffed instead of being recreated by hand. Zero trust is complete mediation applied across network boundaries, requiring verification at each request rather than once at login.

Open design is visible in the way standard cryptographic algorithms are published and scrutinised, with security resting on keys rather than on secret methods. Psychological acceptability explains why a secure mechanism that users cannot tolerate will be bypassed, and why single sign-on with strong authentication often beats multiple weak prompts.

The principles also expose modern failure modes. A shared service account used by many microservices violates least common mechanism and accountability at once. A cloud role with wildcard permissions violates least privilege. A system that trusts an internal network implicitly violates complete mediation and fail-safe defaults. Recognising the old principle in a new technology is often the fastest way to see what is wrong.

## Common misconceptions

- "Principles are the same as controls." A principle is guidance; a control is an implemented safeguard. [[Security-Controls]] makes this concrete.
- "Following principles means a system is certified secure." They reduce common failure modes but cannot cover every bug or every threat.
- "Security through obscurity never helps." Keeping details private can raise the cost of casual attack, but it must not be the primary defence. Open design says security should not depend on secrecy.
- "Least privilege means no one can do their job." It means giving exactly enough privilege, with a controlled path to more when genuinely needed.

## Summary

The eight principles from Saltzer and Schroeder — economy of mechanism, fail-safe defaults, complete mediation, open design, separation of duty, least privilege, least common mechanism, and psychological acceptability — remain the core design guidance for secure systems. Modern ideas such as defense in depth and zero trust extend them. The individual notes in this module examine the most operationally important principles in detail.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [NIST SP 800-27 Rev. A: Engineering Principles for Information Technology Security](https://doi.org/10.6028/NIST.SP.800-27rA) — National Institute of Standards and Technology, 2004. Accessed 2026-11-23.
- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
