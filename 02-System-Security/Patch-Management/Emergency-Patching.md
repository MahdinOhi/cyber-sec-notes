---
title: Emergency Patching
aliases:
  - Out-of-Band Patching
  - Emergency Change Process
  - Accelerated Patching
tags:
  - system-security
  - patch-management
  - incident-response
  - change-control
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Emergency Patching

> [!info]+ Key idea
>
> Emergency patching is the accelerated path used when waiting for the normal cycle would leave a critical, actively exploited weakness open. It compresses testing and approval into hours, accepts more risk deliberately, and always ends with an after-action review.

## When the normal process is too slow

The normal patch lifecycle is designed to balance speed and safety. Sometimes that balance is wrong because the threat has changed. If a vulnerability is being actively exploited, if an affected asset is internet-facing and critical, or if a regulatory deadline is imminent, delaying for a scheduled window may be more dangerous than the risk of a rushed change.

An emergency patch is not a reckless patch. It is the same lifecycle, compressed: discovery and identification are already partly done (the advisory is known), testing is shortened but not skipped, approval is expedited through an emergency change route, deployment happens in one or two waves, and verification is immediate. The rollback plan is stronger than usual because the margin for error is smaller.

> [!important]+ Acceleration changes the timing, not the accountability
>
> Every emergency change still has an owner, an approval, a record, verification, and a review. "It was an emergency" is not an excuse for an undocumented change.

## Criteria for an emergency

Organisations define explicit triggers so that the decision is not made on impulse. Typical criteria include:

- The CVE is listed in CISA's KEV catalog, meaning active exploitation is known.
- Trusted threat intelligence reports exploitation in the wild against your sector or technology.
- The affected asset is internet-facing and supports a critical function.
- The vulnerability allows remote code execution or full compromise with little or no user interaction.
- There is a short regulatory or contractual remediation deadline.
- An internal detection has already shown attempted exploitation against your environment.
- A compensating control is unavailable or has failed.

If several of these apply, the case for emergency action is strong. If only a high CVSS score applies, the normal prioritisation process ([[Patch-Prioritization]]) is usually sufficient.

```mermaid
flowchart TD
    A["New advisory or intelligence received"] --> B{"Meets emergency criteria?"}
    B -->|"No"| C["Normal lifecycle and scheduled window"]
    B -->|"Yes"| D["Declare emergency change and assign incident owner"]
    D --> E["Rapid identification: map CVE to fixed versions on affected assets"]
    E --> F["Compressed test: smoke tests and rollback rehearsal only"]
    F --> G["Emergency approval: incident commander or emergency CAB"]
    G --> H["Immediate compensating controls on all affected hosts"]
    H --> I["Deploy patch in one or two waves"]
    I --> J["Verify immediately and monitor closely"]
    J --> K["After-action review and return to normal process"]
```

Reading the flow: the decision gate separates emergency from normal handling. Once an emergency is declared, a single owner takes charge, identification is rapid, testing is compressed to essential checks, approval goes through an emergency route, compensating controls are applied broadly and immediately, deployment and verification are fast, and the process ends with a review.

## Roles in an emergency

Clear roles prevent confusion when time is short.

- Incident commander: owns the decision and coordinates the response.
- Security analyst: confirms the advisory, exploitability, and affected assets.
- System owners: confirm which hosts can be patched and when.
- Implementers: apply the patch and the compensating controls.
- Verifier: an independent check that the patch is installed and effective.
- Communications lead: keeps stakeholders informed.
- Approver: an emergency change authority, such as an on-call manager or an emergency change advisory board.

Separation of duties still applies where staffing allows: the implementer should not be the sole verifier.

## Compressed testing

Testing is shortened but not eliminated. In an emergency, a full regression suite may take too long, so the focus shifts to the checks most likely to prevent a catastrophic failure:

- Does the patch install cleanly?
- Do the core service and authentication still work?
- Does the host reboot healthily if required?
- Can the change be reversed quickly?

A canary of one low-risk host, observed for a short period, replaces the longer staged rollout. If the patch has already been widely deployed by other organisations without reports of failure, confidence is higher; if it is brand new and poorly understood, caution is higher.

> [!warning]+ Emergency does not mean skipping the rollback plan
>
> The faster the change, the more important it is to know how to undo it. Keep snapshots, previous versions, and restore points ready until verification is complete and the observation period ends.

## Accelerations by platform

Different platforms support fast deployment in different ways.

On Ubuntu, a targeted install of the fixed version can be applied without a full upgrade:

```bash
# Ubuntu: install only the fixed package (illustrative)
sudo apt update
sudo apt install --only-upgrade libwebcore=3.4.2-1ubuntu1
```

`--only-upgrade` prevents a new installation if the package is absent, making the change more predictable. `sudo` is required. Verify with `dpkg -l libwebcore`.

On RHEL-family systems:

```bash
# Rocky Linux 9: update only security-related packages (illustrative)
sudo dnf upgrade --security -y
```

`--security` limits the change to security fixes. Verify with `rpm -q` and review `dnf history`.

On Windows, emergency deployment typically uses the organisation's management tooling rather than manual clicking. If PSWindowsUpdate is available:

```powershell
# Requires PSWindowsUpdate module (illustrative)
Install-WindowsUpdate -KBArticleID KB5034121 -AcceptAll -AutoReboot
```

`-KBArticleID` targets a specific update, which is preferable to installing everything during an emergency because it limits the change. Verify with `Get-HotFix -Id KB5034121`.

In all cases, automatic approval flags such as `-y` and `-AcceptAll` trade control for speed. They are acceptable in an emergency when the change is narrow and monitored, but they must be recorded.

## Communications

Emergency patches affect people. Communication should be short, frequent, and factual.

Before deployment:

- State the reason: which CVE or threat, and why immediate action is needed.
- State the scope: which systems and services are affected.
- State the expected impact: downtime, reboots, or degraded performance.
- State the rollback plan and who can trigger it.

During deployment:

- Report which waves are complete.
- Report any problems immediately, including a decision to roll back.

After deployment:

- Confirm the outcome, including verification results.
- Note any follow-up work or remaining exceptions.
- Schedule the after-action review.

A single communications lead prevents contradictory messages. Stakeholders who are kept informed are far more tolerant of short outages than those who are surprised.

## After-action review

An after-action review (AAR) is a structured discussion held after the emergency ends. Its purpose is learning, not blame.

Questions to answer:

1. What happened, and what triggered the emergency?
2. How did we detect it, and how quickly?
3. What went well?
4. What was slow or confusing?
5. Were our inventory and identification data accurate and current?
6. Did testing catch problems, or did we discover them in production?
7. Did communication reach the right people in time?
8. What will we change before the next emergency?

The outputs are concrete improvements: a faster identification runbook, a better inventory field, a pre-approved emergency change template, an extra test case, or a new alert. Without an AAR, the organisation repeats the same scramble each time.

## Security analysis: risks of the emergency path

- Rushed testing can miss a compatibility problem, causing an outage during an already stressful incident.
- Broad automatic approval can install unrelated updates, expanding the change surface.
- Poor communication can cause users to lose trust in the IT team.
- Missing records make it impossible to prove compliance later.
- Skipping the AAR wastes the learning opportunity.

The mitigation is not to avoid emergencies but to prepare for them: keep an emergency change template, maintain an accurate inventory, pre-authorise a small group of approvers, rehearse rollback, and automate the narrow commands used for fast patching.

## A worked emergency scenario

To see how the pieces fit, consider a fictional incident. At 08:10 on 2026-11-23, a CVE affecting an internet-facing web component is added to the KEV catalog. The fictional organisation runs it on `web-prod-01` and `web-prod-02`.

| Time (fictional) | Action | Owner (fictional) |
|---|---|---|
| 08:10 | KEV alert received; emergency criteria met | sec-ops |
| 08:20 | Incident commander appointed; bridge opened | sec-ops lead |
| 08:35 | Inventory query confirms two affected hosts | sec-ops |
| 08:50 | Fixed version identified; advisory confirms no reboot needed | security analyst |
| 09:10 | Compensating firewall rule applied to both hosts | network-team |
| 09:30 | Compressed test passes on patch-test-01; rollback snapshot confirmed | web-team |
| 09:45 | Emergency change approved by on-call manager | change manager |
| 10:00 | Patch applied to web-prod-01 as canary | web-team |
| 10:20 | Verification and health checks pass on canary | sec-ops |
| 10:30 | Patch applied to web-prod-02 | web-team |
| 10:45 | Both hosts verified; re-scan clean; stakeholders informed | sec-ops |
| Next day | After-action review held; findings recorded | incident commander |

Two details make this work. First, the compensating control was applied before the patch, so the window of exposure started closing while testing was still underway. Second, verification was repeated after each host, so a problem on the second host would not have been hidden by success on the first.

A short communications template for the initial notification:

```text
Subject: Emergency patch EMG-2026-04 - CVE-2026-99999
Reason: CVE added to CISA KEV; active exploitation known.
Scope: web-prod-01, web-prod-02 (internet-facing web service).
Impact: brief service restart possible around 10:00-10:45.
Interim control: firewall rule applied at 09:10.
Rollback: snapshot taken; reverting takes about 15 minutes.
Next update: 10:45 or sooner if the canary fails.
```

Factual and specific messages like this let stakeholders plan around the change and reduce the pressure to skip steps.

## Summary

Emergency patching is the compressed lifecycle used when delay is more dangerous than a controlled fast change. It is triggered by explicit criteria such as KEV listing, active exploitation, or critical exposure, and it assigns a single owner, compressed testing, emergency approval, immediate compensating controls, and rapid verification. Communication and an after-action review are mandatory. The goal is to close the exposure window quickly without losing the accountability that keeps the response safe.

## References

- [CISA: Binding Operational Directive 22-01 — Reducing the Significant Risk of Known Exploited Vulnerabilities](https://www.cisa.gov/news-events/directives/binding-operational-directive-22-01) — CISA, 3 November 2021. Accessed 2026-11-23.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, August 2012. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
- [Microsoft Learn: Microsoft Intune documentation](https://learn.microsoft.com/en-us/intune/) — Microsoft, current. Accessed 2026-11-23.
