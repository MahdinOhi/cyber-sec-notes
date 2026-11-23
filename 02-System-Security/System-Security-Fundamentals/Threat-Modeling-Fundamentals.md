---
title: Threat Modeling Fundamentals
aliases:
  - Threat Modelling
  - Threat Model Basics
tags:
  - system-security
  - fundamentals
  - risk
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Threat Modeling Fundamentals

> [!info]+ Key idea
>
> Threat modeling is the structured practice of asking what can go wrong with a system before someone else finds out. It identifies assets, adversaries, trust boundaries, and likely attack paths, then turns those findings into specific controls.

## What threat modeling is

Threat modeling is a systematic examination of a system's design to identify security weaknesses before they are exploited. It answers four questions, attributed to a common framing of the discipline:

1. What are we building?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good job?

The value is in the structure. Instead of brainstorming random threats, you decompose the system, walk the data through it, and ask a fixed set of questions at each boundary. This finds design flaws — a missing authentication check, a backup reachable from production, an untrusted network segment — that code review and scanning often miss.

Threat modeling is not a one-time document. It should be revisited when the design changes, when new threats become known, and after incidents. [[Security-Lifecycle]] places it in the requirements and design phases; Module 7 adapts these ideas specifically for software in [[Threat-Modeling-for-Applications]], which covers STRIDE per component and abuse cases. This note is the general introduction and does not duplicate that material.

> [!note]+ Models are not prophecy
>
> A threat model is a reasoned argument about what could happen, not a list of certainties. Its quality depends on how well the system is understood and how creatively the team thinks about adversaries.

## Core concepts

### Assets

An asset is anything worth protecting. In a threat model, name assets concretely rather than saying "the system." Typical system-level assets include credentials, private keys, configuration files, logs, backups, customer data, the availability of a service, and the integrity of the boot chain.

For each asset, state which security objective matters most, using [[Security-Objectives-CIA-Triad]]. A log's confidentiality may matter, but its integrity and availability usually matter more. A password database is primarily a confidentiality asset.

### Adversaries

An adversary is an actor with motivation and capability. Give them a name and a goal: "a criminal seeking resale value of customer records," "a careless administrator who copies files to personal storage," or "a competitor aiming to cause an outage."

Characterise capability realistically. Consider access (remote, local, physical, or insider), knowledge (public information, product documentation, or source code), resources (time, money, tooling), and risk tolerance. An attacker willing to be detected behaves differently from one seeking stealth.

Do not restrict models to hackers. Structural threats — hardware failure, power loss, human error — belong in the same exercise, as [[Threat-Vulnerability-Risk-and-Exploit]] established.

### Trust boundaries

A trust boundary exists wherever data or control passes from one trust level to another. Crossing a boundary means the receiving component should not simply believe what it is told; it must validate.

Examples on a host:

- Network boundary: traffic arriving from an external network into a host.
- Process boundary: one process calling another through an inter-process interface.
- User boundary: a service acting on behalf of a user versus acting on its own.
- Privilege boundary: code running in user mode requesting a kernel service.
- Machine boundary: a host talking to a database or identity service.

Trust boundaries are where controls belong. If a design places no check at a boundary, the component beyond it is being trusted without evidence. [[Security-Boundaries-and-Trust-Boundaries]] develops this idea in depth.

### Attack trees

An attack tree is a diagram that decomposes a goal into the ways an attacker could achieve it. The root is the attacker's goal; branches are alternative approaches; leaf nodes are concrete actions. AND nodes mean all children are required; OR nodes mean any one is sufficient.

Attack trees are useful because they expose combinations. A goal may be unreachable by one weakness but reachable by chaining two. They also support cost comparison: a branch requiring physical access and a stolen badge is more expensive than one requiring an internet connection.

A small example for the goal "read the payroll file on a host":

```mermaid
flowchart TD
    G["Goal: read payroll file"]
    G --> A["Get valid credentials"]
    G --> B["Bypass access control"]
    G --> C["Read from a copy"]
    A --> A1["Phish a payroll user"]
    A --> A2["Guess a weak password"]
    B --> B1["Exploit service running as root"]
    B --> B2["Escalate with a kernel flaw"]
    C --> C1["Read an unencrypted backup"]
    C --> C2["Find a copy in a shared folder"]
```

Each leaf suggests a control: multi-factor authentication for A1 and A2, least privilege and patching for B1 and B2, and protected backups plus data handling rules for C1 and C2. Notice that the tree includes non-technical paths — a badly placed backup is just as valid a route as an exploit.

## Methods: STRIDE and PASTA

### STRIDE overview

STRIDE is a mnemonic from Microsoft for six categories of threat. It is quick to apply and maps neatly onto the security objectives.

| Letter | Category | Question | Related objective |
|---|---|---|---|
| S | Spoofing | Is the identity genuine? | Authenticity |
| T | Tampering | Can data be changed without authorisation? | Integrity |
| R | Repudiation | Can an actor deny doing something? | Non-repudiation |
| I | Information disclosure | Can data be seen by unauthorised parties? | Confidentiality |
| D | Denial of service | Can legitimate users be blocked? | Availability |
| E | Elevation of privilege | Can rights be increased? | Authorisation and least privilege |

The six links in the table are exact: each section of [[Introduction-to-System-Security]] and the objective notes in this module provide the underlying definitions. Applying STRIDE means walking each component and boundary and asking all six questions, recording only plausible answers.

STRIDE is fast and broad, but it is a prompt list, not a complete method. It says little about adversary motivation or business impact, so teams often combine it with a risk-scoring step from [[Threat-Vulnerability-Risk-and-Exploit]].

### PASTA overview

PASTA — the Process for Attack Simulation and Threat Analysis — is a risk-centric method with seven stages:

1. Define objectives and scope. Decide what you are modelling and what business outcomes matter.
2. Decompose the application or system. Map components, data flows, and trust boundaries.
3. Analyse threats. Identify threat sources and plausible attack scenarios.
4. Analyse weaknesses and vulnerabilities. Find the flaws that make scenarios possible.
5. Model and simulate attacks. Build attack trees or kill-chain narratives and test whether controls stop them.
6. Analyse risk and impact. Score likelihood and impact, using the vocabulary already defined.
7. Identify countermeasures and residual risk. Choose controls and record what risk remains.

PASTA is heavier than STRIDE but connects technical findings to business decisions at each step. It is well suited to systems where the cost of a mistake is high and stakeholders need a defensible rationale. For learning, a useful approach is to use STRIDE to find threats and PASTA's stages to organise scope, impact, and treatment.

> [!note]+ Method choice
>
> The method matters less than the habit. A simple, honest model that is updated regularly beats a sophisticated one produced once and filed away.

## A worked model of a small system

Consider a lab system: one Ubuntu VM running a web application for expense reports, with a local PostgreSQL database, an SSH service for administration, and nightly backups to a separate storage account. Administrators connect from a management VLAN. Staff connect over HTTPS from the office network. This is the kind of system introduced in the breach story in [[Introduction-to-System-Security]].

### Step 1: define scope and assets

In scope: the VM, its operating system, the application, the database, SSH, and the backup destination. Out of scope: the office workstations and the internet connection.

Assets, with their primary objective:

- Expense records: confidentiality and integrity.
- Application credentials and database password: confidentiality.
- Audit logs: integrity and availability.
- Nightly backups: availability and integrity.
- SSH administrative access: authenticity and accountability.

### Step 2: decompose and find boundaries

Data flows:

1. Staff browser to web application over HTTPS, crossing the network boundary into the VM.
2. Web application to database, crossing a process boundary and a privilege boundary (different accounts).
3. Administrator to SSH, crossing the network boundary and into an elevated session.
4. Backup job to storage, crossing a machine boundary with its own credentials.
5. System processes writing logs, crossing into the journal and then to an off-host collector.

Each flow crosses a trust boundary and therefore needs a check at the receiving end.

### Step 3: apply STRIDE at the boundaries

| Boundary | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| Staff to web app | Stolen session impersonates a user | Expense amount changed in transit or at rest | User denies submitting a report | Another user's report visible | Upload of huge file exhausts disk | User reaches admin functions |
| App to database | App uses a shared DB credential | Unauthorised UPDATE | Database actions not attributed | DBA role can read all tables | Long query exhausts connections | SQL flaw grants DBA rights |
| Admin to SSH | Stolen key | Host key not verified | sudo actions not logged | Config files world-readable | Failed logins lock out admin | Service runs as root |
| Backup to storage | Backup credentials reused | Backups modified or deleted | Backup jobs untraceable | Backup copies unencrypted | Backup fills storage | Backup account can delete production data |

This table produces concrete findings without any scanning. For example, "backup account can delete production data" is a separation-of-duties problem; "service runs as root" is a least-privilege problem.

### Step 4: build an attack tree for the top goal

Goal: read every expense report and prevent recovery.

- OR branch 1: obtain application access
  - AND: phish a staff credential, then use a stolen session.
  - OR: exploit an unpatched application flaw.
- OR branch 2: compromise the host
  - OR: exploit a service running as root.
  - OR: use an over-privileged SSH account.
- OR branch 3: go around the application
  - AND: obtain backup credentials from the VM, then read the backup copy.
  - OR: read a misconfigured shared folder.

Branch 3 is the one a checklist focused only on the web application would miss. Threat modeling finds it because the model includes backups as an asset and the machine boundary as a trust boundary.

### Step 5: choose controls and record residual risk

- Multi-factor authentication and session expiry for staff access (S, E).
- TLS for the web channel (I, T).
- Strict authorisation checks per report, not just at login (E, I).
- Dedicated database account with rights to specific tables (E); audit logging for changes (R).
- Application and database services running as narrow accounts (E); patching (T).
- Host firewall limiting SSH to the management VLAN (D, S).
- Verified host keys and sudo delegation with logs (S, R).
- Backup credentials distinct from production credentials, immutable copies, and tested restores (T, D, E).
- Audit records shipped off-host so a compromised VM cannot erase them (R).

For each threat, record likelihood and impact using [[Threat-Vulnerability-Risk-and-Exploit]], then state residual risk and an owner. The model becomes an input to hardening (Module 2), configuration review (Module 3), and assessment (Module 8).

> [!important]+ A model is a living document
>
> Add a step for "did we do a good job?": review the model after an incident, a major change, or a quarterly cycle. A model that has not been revisited in a year is a historical artefact.

## Common mistakes

- Modelling only software and ignoring hosts, accounts, and backups.
- Listing threats without naming assets or boundaries, so nothing actionable emerges.
- Assuming that an attacker knows only what you know. Assume public documentation and, for widely used software, source code.
- Treating STRIDE categories as mutually exclusive. One flaw can be several categories at once.
- Stopping at finding; every threat needs a treatment decision or an explicit acceptance.
- Modelling once at design time and never again.

## Advanced considerations

Large organisations maintain threat intelligence feeds and map findings to frameworks such as MITRE ATT&CK, which catalogues real adversary techniques. ATT&CK is not a threat model by itself, but it helps check whether a model accounts for techniques that are actually used. MITRE CAPEC provides a complementary catalogue of attack patterns.

Threat models also support testing. Each attack tree leaf can become a test case in an authorised lab, and each control can be verified. Module 8 asks you to produce exactly this kind of model and control mapping for a small network.

Privacy-focused variants such as LINDDUN extend the same decomposition idea to privacy properties. The mechanics — decompose, find boundaries, ask structured questions, treat findings — remain the same.

## Summary

Threat modeling decomposes a system into assets, adversaries, data flows, and trust boundaries, then asks structured questions about what can go wrong. Attack trees reveal combinations of weaknesses; STRIDE gives a fast six-question prompt; PASTA adds scope, risk, and treatment stages. The output is a list of specific controls with owners and residual risk, not a document for its own sake.

## References

- [Threat Modeling: Designing for Security](https://www.wiley.com/en-us/Threat+Modeling%3A+Designing+for+Security-p-9781118809990) — Adam Shostack, Wiley, 2014. Accessed 2026-11-23.
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://doi.org/10.6028/NIST.SP.800-30r1) — National Institute of Standards and Technology, September 2012. Accessed 2026-11-23.
- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [MITRE CAPEC](https://capec.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [Microsoft Learn: The STRIDE threat model](https://learn.microsoft.com/en-us/security/engineering/threat-modeling) — Microsoft, current. Accessed 2026-11-23.
