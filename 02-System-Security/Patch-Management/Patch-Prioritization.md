---
title: Patch Prioritization
aliases:
  - Patch Prioritisation
  - Risk-Based Patching Order
  - KEV and EPSS for Patching
tags:
  - system-security
  - patch-management
  - risk
  - prioritization
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Prioritization

> [!info]+ Key idea
>
> You rarely have time to patch everything at once. Prioritisation ranks patches by the real risk they pose to your organisation, combining severity, evidence of exploitation, exposure, asset importance, and practical timing, rather than by CVSS score alone.

## Why prioritisation is necessary

A large organisation may face hundreds of applicable patches in a single month, but only a limited number of maintenance windows and administrators to apply them. If every patch is treated as equally urgent, the most dangerous ones wait behind trivial ones. Prioritisation is the process of deciding which patch goes first.

The mistake that beginners make is to sort by CVSS (Common Vulnerability Scoring System) score and stop there. CVSS is useful, but it describes the technical severity of a flaw in a general sense; it does not know whether you run the affected product, whether the service is reachable from the internet, whether attackers are exploiting it, or whether a compensating control already protects you. Organisational risk is a different thing from vendor severity.

A simple way to express the idea is:

```text
organisational risk ≈ severity × exploitability × exposure × asset criticality
                      multiplied by the absence of compensating controls
```

This is not a precise formula but a mental model. If any factor is near zero, risk drops sharply. A critical-severity flaw in software you do not run has zero risk to you. A severe flaw on an isolated lab host with no sensitive data is lower priority than a moderate flaw on an internet-facing payment server that attackers are actively exploiting.

## The inputs to prioritisation

```mermaid
flowchart TD
    A["Severity: CVSS base and temporal scores"] --> DEC["Prioritisation decision"]
    B["Exploitability: KEV listing, EPSS score, public exploit code"] --> DEC
    C["Exposure: internet-facing, internal, or isolated"] --> DEC
    D["Asset criticality: business function and data sensitivity"] --> DEC
    E["Compensating controls: firewall, feature disabled, virtual patch"] --> DEC
    F["Operational factors: maintenance window, reboot need, test status"] --> DEC
    DEC --> P1["P1: emergency or urgent, patch immediately"]
    DEC --> P2["P2: high, patch in next scheduled window"]
    DEC --> P3["P3: moderate, patch in routine cycle"]
    DEC --> P4["P4: low, patch when convenient or defer with acceptance"]
```

The diagram shows six inputs feeding one decision that produces a priority band. Operational factors are included because a patch that requires a reboot on a critical database server may need more scheduling than one that can be applied hot, even if the underlying severity is similar.

### 1. Severity

CVSS produces a score from 0.0 to 10.0 and a qualitative rating: None, Low, Medium, High, or Critical. The base score reflects intrinsic properties such as how the flaw is exploited (network or local), the complexity of the attack, the privileges required, and the impact on confidentiality, integrity, and availability. Temporal metrics add factors such as whether exploit code exists. Environmental metrics let an organisation adjust the score to its own context.

Use severity as a starting point. A Critical rating gets attention, but it is not the final word. Module 5 covers [[CVSS]] in depth.

### 2. Exploitability: KEV and EPSS

Two public resources help answer "are attackers actually using this?"

CISA's KEV (Known Exploited Vulnerabilities) catalog is a list of vulnerabilities that the US Cybersecurity and Infrastructure Security Agency has evidence are being actively exploited. Inclusion is a strong signal: this is not theoretical. CISA's Binding Operational Directive 22-01 requires US federal agencies to remediate KEV vulnerabilities on a strict schedule, and many private organisations use the list as a priority trigger. If a CVE is in KEV, it jumps to the top of the queue for affected assets.

EPSS (Exploit Prediction Scoring System), maintained by FIRST, estimates the probability that a vulnerability will be exploited in the wild in the next 30 days, on a scale from 0 to 1. It uses statistical modelling over many features. EPSS is useful for large sets of vulnerabilities where KEV only covers a small subset: a CVE with a high EPSS but not yet in KEV may be worth accelerating.

> [!important]+ Severity, KEV, and EPSS answer different questions
>
> CVSS asks "how bad is this flaw technically?" KEV asks "is it being exploited now?" EPSS asks "how likely is exploitation soon?" A high CVSS with low EPSS can wait behind a moderate CVSS with high EPSS and a KEV listing, depending on exposure and asset value.

### 3. Exposure

Exposure describes how reachable the affected system is.

- Internet-facing: anyone on the internet can attempt exploitation. This is the highest exposure.
- Partner-facing: reachable from a partner network or VPN.
- Internal: reachable only from inside the corporate network.
- Isolated: on a separate network with no general connectivity.

Exposure interacts with the vulnerability's attack vector. A flaw that requires network access is far more dangerous on an internet-facing host than on an isolated one. Network segmentation (Module 1 and `03-Network-Security/`) is therefore both a security control and a prioritisation input.

### 4. Asset criticality

Not all hosts matter equally. Criticality considers:

- The business function the host supports, such as payment processing or identity services.
- The sensitivity of the data it holds, such as personal or financial records.
- Whether it is a security control itself, such as a domain controller or firewall manager.
- Whether it is a single point of failure.
- Its role in an attack chain, such as a domain controller that could enable lateral movement.

A vulnerability on a domain controller is usually higher priority than the same vulnerability on a lab machine, because compromise of the controller can cascade across the organisation.

### 5. Compensating controls

If another control already blocks exploitation, priority can drop, but the control must be reliable and documented. Examples include a firewall rule that allows only trusted sources, a vulnerable feature that has been disabled, a web application firewall rule that blocks the known exploit, or an endpoint detection rule. These measures are temporary; the patch is still the real fix. See [[Unsupported-Software]] for how compensating controls are formalised.

### 6. Operational factors

Practical constraints shape the final priority and schedule:

- Maintenance windows: agreed periods when changes are permitted.
- Reboot requirements: a patch that needs a restart may need more coordination.
- Change approval: high-risk changes may require a change advisory board.
- Test status: a patch that failed testing cannot be deployed yet.
- Regulatory deadlines: some frameworks set maximum remediation times.

## A prioritisation model you can actually use

A simple scoring approach avoids false precision while producing a defensible order. Score each factor from 1 to 3 and add them.

| Factor | 1 (low) | 2 (medium) | 3 (high) |
|---|---|---|---|
| Severity | Low or Medium | High | Critical |
| Exploitation signal | No known exploit, low EPSS | Public exploit or medium EPSS | In KEV or high EPSS |
| Exposure | Isolated or internal | Partner-facing | Internet-facing |
| Asset criticality | Lab or non-critical | Standard business system | Critical or security infrastructure |
| Compensating control | Strong control in place | Partial control | None |

A total of 13 to 15 maps to P1 (urgent), 9 to 12 to P2 (high), 6 to 8 to P3 (moderate), and 5 or below to P4 (low). The numeric thresholds are a starting point, not a law; adjust them to your organisation.

Worked example using fictional data:

- web-prod-01, CVE-2026-99999: severity 3 (Critical), exploitation 2 (public exploit), exposure 3 (internet-facing), criticality 2 (web server), control 3 (none). Total 13, so P1.
- build-lab-01, same CVE: severity 3, exploitation 2, exposure 1 (isolated), criticality 1 (lab), control 3. Total 10, so P2, but with a wide deadline because it is low impact.
- db-prod-01, a different High CVE: severity 2, exploitation 1, exposure 1 (internal only), criticality 3 (database), control 2 (firewall restricts access). Total 9, so P2.

Notice that the lab host and the database host land in the same band for different reasons. The database's criticality raises it; the lab's isolation lowers it. A human reviews the result before the schedule is fixed.

## Priority bands and what they mean

| Band | Meaning | Typical action | Example target |
|---|---|---|---|
| P1 | Active exploitation or critical exposed asset | Emergency or urgent change, often within hours to days | 24 to 72 hours |
| P2 | High risk but no confirmed active exploitation | Next scheduled maintenance window | 7 to 14 days |
| P3 | Moderate risk | Routine patch cycle | 30 days |
| P4 | Low risk or well-compensated | Defer, bundle, or formally accept | Next major upgrade |

Exact targets depend on organisational policy and regulatory obligations. CISA's KEV remediation targets for US federal agencies are among the strictest and are often borrowed as a benchmark (for example 14 days for many KEV entries, and much shorter for the most urgent).

> [!warning]+ A deferral is a decision, not an omission
>
> Lower-priority patches must still be tracked. "We decided to wait" is acceptable when it is recorded, time-bound, and has an owner. "We forgot" is not acceptable. Exceptions are covered in [[Patch-Compliance]].

## Security analysis: what goes wrong without prioritisation

- Patch fatigue: the team is overwhelmed by volume and stops responding quickly to anything.
- Score-chasing: effort goes to high-CVSS flaws that are not reachable, while exploited low-CVSS flaws linger.
- Inconsistent decisions: different administrators rank the same flaw differently, making compliance impossible to measure.
- Ignoring exposure: an internal-only flaw is treated as urgently as an internet-facing one, wasting a scarce maintenance window.
- Missing context: a critical asset with a known exploit is delayed because a lab host with the same CVE was patched first.

The mitigation is a documented model, a single ranked queue, and a requirement that deviation from the model be justified in writing.

## Advanced considerations

At scale, prioritisation is partly automated. Vulnerability management platforms ingest CVE feeds, KEV, and EPSS, join them to the asset inventory with criticality tags, and produce a ranked queue. The human role shifts from calculating scores to tuning the model and approving exceptions.

Two caveats matter. First, EPSS scores are statistical estimates and can change over time; a CVE that is low today may be high next month, so re-prioritisation must be continuous. Second, attackers chain flaws: a medium-severity privilege escalation combined with a low-severity information leak can become a full compromise. Threat modelling (Module 1) helps identify such chains. Module 5's [[Risk-Based-Vulnerability-Management]] extends these ideas to all vulnerabilities, not only those with patches.

## Summary

Prioritisation ranks patches by organisational risk, not by CVSS score alone. The key inputs are severity, exploitation evidence (KEV and EPSS), exposure, asset criticality, compensating controls, and operational factors. A simple scoring model produces priority bands that drive scheduling, with human review for context. The result is a defensible, measurable order of work that focuses scarce effort where it reduces the most risk.

## References

- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [CISA: Binding Operational Directive 22-01 — Reducing the Significant Risk of Known Exploited Vulnerabilities](https://www.cisa.gov/news-events/directives/binding-operational-directive-22-01) — CISA, 3 November 2021. Accessed 2026-11-23.
- [FIRST: Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/) — Forum of Incident Response and Security Teams, current. Accessed 2026-11-23.
- [CVSS v3.1 Specification Document](https://www.first.org/cvss/v3.1/specification-document) — FIRST, current. Accessed 2026-11-23.
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://doi.org/10.6028/NIST.SP.800-30r1) — National Institute of Standards and Technology, September 2012. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
