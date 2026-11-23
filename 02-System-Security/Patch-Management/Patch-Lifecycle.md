---
title: Patch Lifecycle
aliases:
  - Patch Management Lifecycle
  - Eight Stages of Patching
  - Patch Workflow
tags:
  - system-security
  - patch-management
  - lifecycle
  - process
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Lifecycle

> [!info]+ Key idea
>
> The patch lifecycle is a continuous eight-stage loop: discovery, identification, prioritisation, testing, deployment, verification, rollback, and reporting. Each stage has defined inputs, outputs, and owners, and the loop repeats forever because new vulnerabilities appear every week.

## Why a lifecycle instead of a checklist

A checklist implies that patching is finished once every box is ticked. A lifecycle recognises that the work never ends. Vendors release new fixes continuously, new assets appear, software changes, and the threat landscape shifts. A lifecycle also makes the process measurable: each stage can be timed, assigned, audited, and improved.

The eight stages are deliberately ordered. You cannot prioritise a patch you have not identified; you cannot identify a fix for software you have not discovered; you should not deploy a patch you have not tested; and you are not finished until you have verified the result and reported it. Skipping a stage does not make the work faster in the long run; it moves the failure to a later, usually more expensive, point.

```mermaid
flowchart TD
    A["1. Discovery: build and refresh the asset and software inventory"] --> B["2. Identification: map CVEs and advisories to exact fixed versions"]
    B --> C["3. Prioritisation: rank by severity, exploitability, exposure, and asset criticality"]
    C --> D["4. Testing: validate compatibility and behaviour in a representative environment"]
    D --> E["5. Deployment: install in staged waves with approvals and maintenance windows"]
    E --> F{"6. Verification: is the patch installed and the system healthy?"}
    F -->|"Yes"| H["8. Reporting: record evidence, measure compliance, close the change"]
    F -->|"No"| G["7. Rollback: restore the last known-good state using a rehearsed procedure"]
    G --> H
    H -->|"New advisories and new assets arrive"| A
```

The diagram shows the normal forward path through stages 1 to 6, the success branch to reporting, the failure branch through rollback, and the loop back to discovery. Rollback and reporting are not side activities; they are part of the main flow. Notice that both success and failure eventually reach reporting, because both outcomes must be recorded.

## Stage 1: Discovery

Goal: know what you own and what is installed on it.

Discovery produces the asset inventory (hostnames, IP addresses, operating systems, and owners) and the software inventory (installed packages, versions, and builds). Without it, an advisory about a vulnerable version cannot be matched to any machine, and an organisation cannot prove compliance.

Practical sources of discovery data include:

- Network discovery and authenticated scanning (covered conceptually in Module 5).
- Endpoint management agents that report installed software.
- Configuration management databases.
- Package manager queries on the hosts themselves.

Representative commands include `dpkg -l` and `rpm -qa` for local package lists, `Get-HotFix` or `Get-CimInstance Win32_QuickFixEngineering` for Windows updates, and `Get-ComputerInfo` for Windows OS details. These are explained in [[Linux-APT]], [[Linux-DNF]], and [[Windows-Update]].

Output of this stage: a living inventory that can be queried by version. For a worked example, see the sample inventory table later in this note.

## Stage 2: Identification

Goal: turn a public vulnerability into a precise, actionable statement of what needs changing.

Identification maps a CVE or vendor advisory to the exact package name and fixed version for each affected platform. This is harder than it sounds because the same CVE can have different fixed versions on different distributions, and because a vendor may backport (apply) a fix to an older version rather than requiring the newest upstream release.

Key activities:

- Read the vendor advisory to learn affected products and fixed builds.
- Use security trackers (such as Ubuntu CVE Tracker or Red Hat Security Data) to find the package version that contains the fix.
- Confirm what is currently installed on each affected host.
- Confirm whether a reboot or service restart is required.

Practical commands include `apt-cache policy <package>`, `apt-cache show <package>`, `dnf updateinfo list security`, and `rpm -q <package>`. See [[Patch-Identification]] for the full mapping procedure.

Output of this stage: a list of (host, package, current version, target version) tuples ready to be prioritised.

## Stage 3: Prioritisation

Goal: decide what to patch first, because resources and maintenance windows are limited.

Not every patch is equally urgent. Prioritisation combines several signals:

- Severity: the CVSS (Common Vulnerability Scoring System) score and rating.
- Exploitability: whether exploit code exists and whether the flaw is in CISA's KEV (Known Exploited Vulnerabilities) catalog.
- Exposure: whether the affected service is internet-facing or reachable only from a trusted internal network.
- Asset criticality: whether the host supports a critical business function.
- Compensating controls: whether a firewall, disabling a feature, or a virtual patch already reduces the risk.
- Timing: the next available maintenance window and any regulatory deadline.

The output is a ranked work queue with a target date for each item. [[Patch-Prioritization]] explains the scoring models and the difference between vendor severity and organisational risk.

Output of this stage: an approved, ranked list of patches with priorities and deadlines.

## Stage 4: Testing

Goal: prove, before production, that the patch does not break what the system does.

Testing happens in an environment that mirrors production: the same operating system version, the same application stack, and representative data. Where a full mirror is impossible, a canary group (a small set of real systems) can extend testing into production in a controlled way.

Testing covers:

- Installation success: does the patch apply cleanly?
- Smoke tests: do core functions still work after installation?
- Regression tests: do the things that used to work still work?
- Reboot behaviour: does the system come back healthy?
- Rollback rehearsal: can the previous state be restored?

Exit criteria must be defined before testing starts, and rollback criteria must be explicit (for example "any authentication failure" or "response time above 500 ms"). [[Patch-Testing]] covers this in detail.

Output of this stage: a pass or fail decision plus a tested deployment procedure.

## Stage 5: Deployment

Goal: install the approved patch in a controlled way.

Deployment uses the tested procedure and respects change control. Key practices:

- Staged rollout: pilot group, then a percentage of systems, then the remainder.
- Maintenance windows: agreed times when downtime is acceptable.
- Automation: use configuration management or update tools so the process is repeatable.
- Change records: a ticket that records what was changed, by whom, and with what approval.
- Communication: notify stakeholders before and after the change.

A deployment must always have a rollback plan ready before it begins. [[Patch-Deployment]] explains orchestration and approval gates.

Output of this stage: patches installed on the target systems, with a deployment log.

## Stage 6: Verification

Goal: confirm that the patch is really installed and that the system is healthy.

Verification is not the same as "the command returned successfully." It means checking the installed version, checking service health, and ideally re-scanning to confirm the vulnerability is gone. Representative commands include `dpkg -l <package>`, `rpm -q <package>`, `rpm -Va`, `Get-HotFix -Id <KB>`, and a vulnerability re-scan. See [[Patch-Verification]].

Only after verification passes is the change considered successful. An unverified patch is an assumption, and assumptions do not satisfy auditors.

Output of this stage: evidence that the target state was reached, or a trigger for rollback.

## Stage 7: Rollback

Goal: return to the last known-good state if verification fails or a serious problem appears.

Rollback methods include installing a specific older package version, undoing a package manager transaction, restoring a virtual machine or storage snapshot, or using a Windows restore point. Each has risks, and restoring a security patch re-opens the vulnerability, so rollback is always paired with a compensating control and a plan to re-attempt the fix. [[Patch-Rollback]] explains the methods and their limits.

Output of this stage: a restored system plus an incident record explaining why the rollback happened.

## Stage 8: Reporting

Goal: record what happened, measure how well the process performed, and feed lessons into the next cycle.

Reporting produces the patch status report and compliance metrics. It answers: how many systems were in scope, how many were patched, how many failed, what exceptions exist, and how long the average patch took. [[Patch-Compliance]] discusses KPIs and dashboards.

Reporting closes the loop. The data it produces improves the next round of discovery (new assets found), identification (faster mapping), and prioritisation (better estimates of effort).

## A complete example patch management workflow

The lifecycle above is the general model. The following worked example makes it concrete with a fictional scenario and fictional hosts. Everything here is dummy data for learning.

Scenario: on 2026-11-23, a critical vulnerability in a fictional package `libwebcore` is published as `CVE-2026-99999`. The fixed version is `3.4.2-1`. The security team must patch three fictional hosts before the next compliance deadline.

```mermaid
flowchart TD
    S["Advisory arrives: CVE-2026-99999, fixed in libwebcore 3.4.2-1"] --> INV["Query inventory: which hosts have libwebcore installed?"]
    INV --> MAP["Map advisory to packages: Ubuntu needs 3.4.2-1, RHEL needs 3.4.2-2.el9"]
    MAP --> RANK["Prioritise: web-prod-01 is internet-facing = P1; app-int-02 and build-lab-01 = P2"]
    RANK --> TEST["Test on patch-test-01: install update, run smoke tests, confirm service health"]
    TEST --> GATE{"Test passed?"}
    GATE -->|"No"| FIX["Investigate failure, adjust procedure, retest"]
    FIX --> TEST
    GATE -->|"Yes"| CAB["Raise change ticket CHG-2041, obtain approval and maintenance window"]
    CAB --> PILOT["Deploy to pilot: web-prod-01 in window 02:00-04:00"]
    PILOT --> VER["Verify: dpkg -l shows 3.4.2-1, service responds, re-scan clean"]
    VER --> WAVE["Deploy remaining hosts in one wave"]
    WAVE --> VER2["Verify all hosts, update inventory, close CHG-2041"]
    VER2 --> REPORT["Publish patch status report to stakeholders"]
```

Reading the workflow: the process starts with an advisory and immediately consults the inventory rather than guessing which hosts are affected. Identification produces platform-specific target versions, which is important because the fictional Ubuntu and RHEL builds have different suffixes. Prioritisation elevates the internet-facing host to P1. Testing happens on a dedicated host and has a formal gate; a failure loops back to investigation rather than pushing forward. Only after approval and a maintenance window does deployment begin, starting with the highest-risk host as a pilot. Verification checks both the package version and service health, plus a re-scan. The remaining hosts follow, and the cycle ends with an updated inventory and a status report.

This example deliberately shows that testing happens before change approval and that verification happens after each wave. Those two orderings prevent the most common failures: deploying an untested patch and declaring success without evidence.

## Sample patch inventory

A patch inventory is the foundation of the whole lifecycle. The table below is entirely fictional and uses invented hostnames and versions. In a real inventory you would also record IP addresses, owners, and support contacts; those are omitted here for brevity.

| Hostname | OS and version | Role | Key package | Installed version | Target version | Environment | Owner (fictional) |
|---|---|---|---|---|---|---|---|
| web-prod-01 | Ubuntu 24.04 LTS | Internet-facing web server | libwebcore | 3.4.1-6 | 3.4.2-1 | Production | web-team |
| web-prod-02 | Ubuntu 24.04 LTS | Internet-facing web server | libwebcore | 3.4.1-6 | 3.4.2-1 | Production | web-team |
| app-int-02 | RHEL 9.4 | Internal application server | libwebcore | 3.4.1-3.el9 | 3.4.2-2.el9 | Production | app-team |
| build-lab-01 | Ubuntu 24.04 LTS | Build agent | libwebcore | 3.4.0-2 | 3.4.2-1 | Lab | dev-team |
| patch-test-01 | Ubuntu 24.04 LTS | Patch test host | libwebcore | 3.4.1-6 | 3.4.2-1 | Test | sec-ops |
| db-prod-01 | Windows Server 2022 | Database server | OS cumulative update | KB5033118 | KB5034121 | Production | dba-team |
| dc-prod-01 | Windows Server 2022 | Domain controller | OS cumulative update | KB5033118 | KB5034121 | Production | infra-team |

The inventory shows why identification must be platform-specific: the fictional Ubuntu target is `3.4.2-1` while the RHEL target is `3.4.2-2.el9`. It also shows that different hosts have different owners and environments, which affects scheduling and approval.

## Sample patch status report

A status report communicates the state of a patch campaign to stakeholders. It is produced at the end of the workflow and possibly at checkpoints during a long rollout. Again, all data is fictional.

> [!note]+ Status report: patch campaign PC-2026-11-23 (fictional)
>
> Advisory: CVE-2026-99999, libwebcore. Prepared: 2026-11-23. Prepared by: sec-ops.
>
> Scope: 7 hosts. Target: 100 percent patched within 7 calendar days.

| Hostname | Priority | Environment | Status | Installed version | Verification | Notes |
|---|---|---|---|---|---|---|
| web-prod-01 | P1 | Production | Patched | 3.4.2-1 | Passed | Pilot; clean re-scan |
| web-prod-02 | P1 | Production | Patched | 3.4.2-1 | Passed | Second wave |
| app-int-02 | P2 | Production | Patched | 3.4.2-2.el9 | Passed | Required reboot |
| build-lab-01 | P2 | Lab | Patched | 3.4.2-1 | Passed | No reboot needed |
| patch-test-01 | N/A | Test | Patched | 3.4.2-1 | Passed | Used for pre-deployment test |
| db-prod-01 | P1 | Production | Failed | KB5033118 | N/A | Rollback after service start failure; retry planned |
| dc-prod-01 | P1 | Production | Exception | KB5033118 | N/A | Awaiting change window; compensating firewall rule in place |

Summary: 5 of 7 hosts patched and verified, 1 failed with a scheduled retry, 1 approved exception with a compensating control. The failed host and the exception are tracked to closure rather than hidden. A mature report explicitly shows failures and exceptions because they are the items that still carry risk.

## Entry and exit criteria for each stage

A practical way to make the lifecycle enforceable is to define what must be true before a stage starts and what must be true before it ends.

| Stage | Entry criteria | Exit criteria |
|---|---|---|
| Discovery | Asset sources are reachable | Inventory is current within an agreed age |
| Identification | Advisory and inventory exist | Fixed versions mapped per platform |
| Prioritisation | Severity and exposure data available | Ranked queue with owners and deadlines |
| Testing | Target versions identified | Pass or fail decision with evidence |
| Deployment | Test passed and change approved | Patch installed on all in-scope hosts |
| Verification | Deployment complete | Version confirmed and services healthy |
| Rollback | Failure criteria met | Last known-good state restored and recorded |
| Reporting | All outcomes collected | Metrics published and lessons recorded |

These criteria turn a vague process into an auditable one. An auditor can ask for the exit evidence of each stage, and the answer is a concrete artifact: an inventory, a mapping, a test result, a change ticket, a verification log, or a report.

## Common lifecycle failures

- Treating discovery as a one-time project, so new or forgotten assets are never patched.
- Letting identification stall because nobody owns the mapping from CVE to package version.
- Prioritising by CVSS score alone and ignoring exposure and asset criticality.
- Skipping testing because of deadline pressure, then suffering an outage that costs more than the delay would have.
- Declaring success from a package manager's exit code without verifying the running version and service health.
- Having no rollback plan, so a failed patch becomes a prolonged outage.
- Failing to report failures and exceptions, which hides risk from decision makers.

## Who does what across the lifecycle

A lifecycle only works when each stage has an accountable owner. The table below assigns each stage a lead role and the evidence that role produces. This is a lightweight responsibility map rather than a formal matrix; the point is that no stage is left without a name against it.

| Stage | Lead role | Supporting roles | Evidence produced |
|---|---|---|---|
| Discovery | Security operations | Asset owners, network team | Current asset and software inventory |
| Identification | Security analyst | System administrators | CVE-to-version mapping per platform |
| Prioritisation | Security manager | Asset owners, compliance | Ranked queue with deadlines |
| Testing | QA or test engineer | Application owners, administrators | Test result and exit criteria |
| Deployment | System administrator | Change manager, application owners | Change ticket and deployment log |
| Verification | Independent verifier or automation | Administrator | Version query, health check, re-scan |
| Rollback | System administrator | Incident commander, application owners | Rollback record and compensating control |
| Reporting | Security manager | Compliance team | Status report and KPI dashboard |

The verifier should be independent of the implementer where staffing allows. This is an application of separation of duties (Module 1): the person who made the change is not the only person who decides it worked.

## Evidence artifacts and failure modes

Each stage produces an artifact that can be audited later. When a patch campaign is reviewed, the question is not "did you patch?" but "where is the evidence for each gate?" The artifacts are: the inventory query that showed the affected version, the advisory mapping, the prioritisation decision, the test result, the approved change ticket, the verification output, and the status report.

Common failure modes and the gate that should catch them:

- An asset is missing from the inventory, so no advisory is matched to it. The discovery gate catches this if inventories are refreshed and reconciled against network data.
- A version is mapped incorrectly, so the wrong package is installed. The identification gate catches this by requiring the advisory to name the fixed version explicitly.
- A patch is deployed without testing and breaks an application. The testing gate catches this with exit criteria and a canary.
- A patch is installed but not effective because a reboot is pending. The verification gate catches this with a running-version check and a pending-reboot check.
- A failed patch is rolled back and the vulnerability returns without anyone noticing. The rollback gate catches this by requiring a compensating control and a scheduled re-attempt.

Notice that every failure mode is associated with a gate, not with a person's memory. A process that relies on people remembering steps will eventually fail; a process with gates and evidence degrades more gracefully.

## Summary

The patch lifecycle is a closed loop of eight stages with clear inputs, outputs, and gates. Discovery and identification produce the facts; prioritisation and testing produce decisions; deployment, verification, and rollback produce the actual change; and reporting closes the loop and improves the next cycle. The worked example and the two sample tables show how the abstract stages look with real-looking hosts, versions, priorities, and outcomes. The same structure is used by the compliance metrics in [[Patch-Compliance]] and the automation in [[Patch-Management-Automation]].

## References

- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — National Institute of Standards and Technology, July 2013. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Microsoft Learn: Update management in Windows Server and Windows client](https://learn.microsoft.com/en-us/windows/deployment/update/) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Security: CVEs and security notices](https://ubuntu.com/security/cve) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Security Data](https://access.redhat.com/security/data) — Red Hat, current. Accessed 2026-11-23.
