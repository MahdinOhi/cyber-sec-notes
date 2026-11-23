---
title: Patch Compliance
aliases:
  - Measuring Patch Compliance
  - Patch KPIs
  - Patch Status Reporting
tags:
  - system-security
  - patch-management
  - compliance
  - metrics
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Compliance

> [!info]+ Key idea
>
> Patch compliance is the measured degree to which systems are at an approved patch level. It turns patching into evidence: coverage percentages, time-to-patch metrics, open exceptions, and dashboards that show where risk remains.

## What compliance means

A system is compliant when it is running an approved version that includes all required fixes within the allowed time. Compliance is not the same as "we ran the update tool." A host that failed the update, needs a reboot, or has an approved exception is not in the same state as a host that is fully patched.

Compliance answers several questions:

- What percentage of in-scope systems have the required patch?
- How long does it take, on average, to patch a critical vulnerability?
- Which systems are overdue?
- Which exceptions are open, and are they still justified?
- Are we meeting the requirements of a standard or regulator?

> [!important]+ Compliance is a measurement, not an assumption
>
> If a number cannot be produced from evidence, it is not a compliance measurement. The data comes from verification ([[Patch-Verification]]), not from the fact that a deployment job was started.

## The data foundation

Compliance measurement needs three data sets:

1. The scope: the systems that should be patched, from the asset inventory.
2. The requirement: which versions or KBs are required, from advisories and policy.
3. The observed state: what is actually installed, from verification and scanning.

These are compared to produce a compliance result per host. The comparison is repeated on a schedule so the organisation can see trends.

```mermaid
flowchart TD
    A["Scope: asset inventory"] --> D["Compare"]
    B["Requirement: approved versions and deadlines"] --> D
    C["Observed: installed versions and scan results"] --> D
    D --> E["Compliant: version present and verified"]
    D --> F["Non-compliant: missing or failed"]
    D --> G["Exception: approved deviation with owner and expiry"]
    E --> H["Dashboard and KPIs"]
    F --> H
    G --> H
```

Reading the diagram: each host ends in one of three states. Reporting must show all three, because a host hidden in an exception category still carries risk and must be tracked.

## Core KPIs

### Patch coverage

Coverage is the percentage of in-scope systems that are compliant.

```text
coverage = (compliant hosts / in-scope hosts) × 100
```

If 93 of 100 servers have the required patch verified, coverage is 93 percent. Coverage should be broken down by priority and by environment, because an overall number can hide a critical gap. Ninety-nine percent coverage is not reassuring if the one missing host is an internet-facing payment server.

### Time to patch

Time to patch measures the interval from advisory publication to verified deployment. Related metrics include:

- Mean time to patch (MTTP): the average across a set of patches.
- Median time to patch: less distorted by a few very slow cases.
- 90th percentile time: shows the slow tail, which is often where risk sits.
- Time to remediate: used more broadly for vulnerabilities, including those without patches.

```text
time to patch = verification timestamp - advisory publication timestamp
```

Measure from publication, not from when the team got around to the ticket, otherwise the metric rewards delay.

### SLA compliance

Most organisations define service-level targets by priority band, for example P1 within 72 hours and P2 within 14 days. SLA compliance is the percentage of patches closed within the target.

### Exception rate and age

Exceptions are approved deviations, such as a system that cannot be patched because a vendor has gone out of business. Track both the number of open exceptions and their age. An exception that has been open for a year without review is a likely governance failure.

### Reboot pending

The number of hosts with a pending reboot is a useful operational KPI, because an installed but inactive fix is not protection. This is especially relevant on Windows ([[Windows-Update]]).

### Recurring failures

The percentage of patch jobs that fail, and the reasons, indicate the health of the process. A high failure rate in one group suggests a test environment that does not match production.

## Sample patch inventory

The following table is a fictional patch inventory of the kind that feeds compliance measurement. All hostnames and versions are invented.

| Hostname | OS | Role | Component | Installed version | Required version | Environment | Priority | Owner (fictional) |
|---|---|---|---|---|---|---|---|---|
| web-prod-01 | Ubuntu 24.04 LTS | Web server | libwebcore | 3.4.2-1ubuntu1 | 3.4.2-1ubuntu1 | Production | P1 | web-team |
| web-prod-02 | Ubuntu 24.04 LTS | Web server | libwebcore | 3.4.1-6ubuntu1 | 3.4.2-1ubuntu1 | Production | P1 | web-team |
| app-int-02 | RHEL 9.4 | Application server | libwebcore | 3.4.2-2.el9 | 3.4.2-2.el9 | Production | P2 | app-team |
| build-lab-01 | Ubuntu 24.04 LTS | Build agent | libwebcore | 3.4.0-2ubuntu1 | 3.4.2-1ubuntu1 | Lab | P3 | dev-team |
| patch-test-01 | Ubuntu 24.04 LTS | Test host | libwebcore | 3.4.2-1ubuntu1 | 3.4.2-1ubuntu1 | Test | N/A | sec-ops |
| db-prod-01 | Windows Server 2022 | Database | OS update | KB5033118 | KB5034121 | Production | P1 | dba-team |
| dc-prod-01 | Windows Server 2022 | Domain controller | OS update | KB5034121 | KB5034121 | Production | P1 | infra-team |
| legacy-kiosk-01 | Windows 10 21H2 | Kiosk | OS update | (unsupported) | No fix available | Production | P2 | facilities |

This inventory reveals several compliance issues: web-prod-02 and db-prod-01 are behind, build-lab-01 is well behind but low priority, and legacy-kiosk-01 has no available fix, which requires a different response ([[Unsupported-Software]]).

## Sample patch status report

This fictional status report shows how the inventory translates into a compliance view for stakeholders.

> [!note]+ Patch status report PC-2026-11-23 (fictional)
>
> Campaign: CVE-2026-99999 and November cumulative updates. Period: 2026-11-16 to 2026-11-23. Prepared by: sec-ops. All data is invented for teaching.

| Hostname | Priority | Required version | Status | Verified on | Exception expiry | Notes |
|---|---|---|---|---|---|---|
| web-prod-01 | P1 | 3.4.2-1ubuntu1 | Compliant | 2026-11-23 | - | Pilot, clean re-scan |
| web-prod-02 | P1 | 3.4.2-1ubuntu1 | Non-compliant | - | - | Deploy scheduled 2026-11-24 |
| app-int-02 | P2 | 3.4.2-2.el9 | Compliant | 2026-11-22 | - | Reboot completed |
| build-lab-01 | P3 | 3.4.2-1ubuntu1 | Non-compliant | - | - | Low priority, queued |
| patch-test-01 | N/A | 3.4.2-1ubuntu1 | Compliant | 2026-11-23 | - | Test system |
| db-prod-01 | P1 | KB5034121 | Non-compliant | - | - | Rollback after service failure, retry planned |
| dc-prod-01 | P1 | KB5034121 | Compliant | 2026-11-23 | - | Verified with Get-HotFix |
| legacy-kiosk-01 | P2 | No fix available | Exception | - | 2027-02-23 | Isolated network, compensating controls |

Summary metrics computed from the fictional data:

| Metric | Value | Comment |
|---|---|---|
| Coverage overall | 4 of 8 (50 percent) | Includes test and exception hosts |
| Coverage production only | 3 of 6 (50 percent) | Excludes test host |
| P1 compliant | 2 of 4 (50 percent) | Highest concern |
| Open exceptions | 1 | legacy-kiosk-01, reviewed quarterly |
| Reboots pending | 0 | All required reboots completed |

A report like this is useful because it shows the exceptions and failures alongside the successes. Hiding non-compliant hosts would make the coverage look better while leaving the risk unmanaged.

## Exceptions

An exception is a formally approved decision not to meet a patch requirement. Legitimate reasons include a vendor that no longer supplies a fix, an application that cannot tolerate the update, or a system scheduled for retirement.

A good exception record contains:

- The host and the missing patch.
- The business or technical reason.
- The compensating controls in place, such as network isolation.
- The name of the person accepting the risk.
- An approval date and an expiry date.
- A plan to resolve the issue, such as a migration project.

> [!warning]+ An exception without an expiry date is a permanent vulnerability
>
> Require every exception to be reviewed before it expires. If the underlying problem cannot be solved, the decision must be renewed explicitly with fresh evidence.

## Dashboards and reporting cadence

A dashboard gives a current view of compliance, usually with filters by environment, priority, and owner. Useful panels include coverage by priority, patches overdue, exceptions nearing expiry, recent failures, and reboot-pending hosts.

Reporting cadence depends on the audience:

- Daily operational view for the patch team: failures, active waves, and pending reboots.
- Weekly summary for system owners: overdue items in their area.
- Monthly governance report for management: coverage trends, SLA compliance, and exception age.
- Ad hoc reports for audits: evidence that required patches were verified.

## Showing trends over time

A single snapshot is less informative than a trend. A fictional monthly view shows whether the programme is improving.

| Month (fictional) | In-scope hosts | Compliant | Coverage | P1 mean time to patch | Open exceptions |
|---|---|---|---|---|---|
| 2026-08 | 112 | 94 | 84 percent | 9.2 days | 7 |
| 2026-09 | 115 | 101 | 88 percent | 7.5 days | 6 |
| 2026-10 | 118 | 109 | 92 percent | 5.1 days | 5 |
| 2026-11 | 120 | 114 | 95 percent | 3.8 days | 4 |

This fictional data tells a story: coverage rose while the critical patching time fell and exceptions were worked down. A single month of 95 percent coverage would not reveal whether the trend was improvement or decline. Always show direction, not just a point value.

Two cautions when reading trends. First, a rising in-scope host count means discovery is improving, which can temporarily lower coverage even though nothing got worse. Second, a falling exception count is good only if exceptions were resolved by fixing the underlying problem, not by deleting them from the register.

## Security and governance implications

Low compliance is a measurable risk indicator. Attackers exploit known vulnerabilities, so a host that is behind on patches is a likely entry point. Regulators and frameworks such as NIST SP 800-53 and CIS Controls expect organisations to patch in a timely way and to track exceptions. A compliance report is often the evidence an auditor asks for.

However, metrics can be gamed. To avoid this:

- Measure from advisory publication, not from ticket creation.
- Base results on verification data, not on job completion.
- Report exceptions and failures openly.
- Break numbers down so a good average cannot hide a critical gap.

## Summary

Patch compliance measures whether systems are at an approved patch level, using coverage, time-to-patch, SLA compliance, exception age, and reboot metrics. It depends on three data sets: scope, requirement, and observed state. The sample inventory and status report show how fictional hosts, versions, priorities, and exceptions become a usable picture for stakeholders. Exceptions must be explicit, time-bound, and reviewed, and metrics must be based on verification evidence rather than job completion.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
- [CIS Controls v8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Microsoft Learn: Troubleshoot Windows Update problems](https://learn.microsoft.com/en-us/windows/deployment/update/windows-update-troubleshooting) — Microsoft, current. Accessed 2026-11-23.
