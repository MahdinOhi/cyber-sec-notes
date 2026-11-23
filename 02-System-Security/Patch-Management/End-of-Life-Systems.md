---
title: End-of-Life Systems
aliases:
  - EOL Systems
  - Vendor Lifecycle and Extended Support
  - Migration Planning for Legacy Systems
tags:
  - system-security
  - patch-management
  - lifecycle
  - legacy
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# End-of-Life Systems

> [!info]+ Key idea
>
> End of life is the point where a vendor stops supporting a product. Because security fixes stop too, organisations must track lifecycle dates, consider extended support, and plan migration before the deadline rather than after it.

## Understanding vendor lifecycles

Every commercial software product has a lifecycle: a planned period during which it is developed, supported, and eventually retired. Vendors publish lifecycle policies that define the phases.

Common phases include:

- Preview or early access: the product is being tested and is not suitable for production.
- Mainstream support: the product receives full support, including new features, security fixes, and technical assistance.
- Extended support: the product receives security fixes and limited assistance, but no new features. This phase has a cost or conditions in some ecosystems.
- End of support or end of life: the vendor stops providing security updates and assistance.

The exact names and durations vary by vendor. Microsoft publishes a Windows lifecycle fact sheet with dates for each version. Canonical publishes Ubuntu release cycles, with standard support for LTS releases and an optional Extended Security Maintenance (ESM) programme. Red Hat publishes product life cycles with phases such as Full Support, Maintenance Support, and Extended Life Phase.

> [!note]+ Dates change, so verify with the vendor
>
> Lifecycle dates are time-sensitive and occasionally extended. Always check the vendor's official lifecycle page before making a decision. This note explains the concepts, not a fixed set of dates.

## Why end of life is a security event

When a product reaches end of life, security fixes stop. Any vulnerability discovered after that date remains unfixed by the vendor forever. Attackers monitor lifecycle dates because they know that a newly unsupported product will accumulate permanent weaknesses.

The risk increases over time:

1. At the end-of-support date, the product is still roughly as secure as it was the day before.
2. Months later, newly discovered flaws have no fixes.
3. Security tools and agents progressively drop support for the old platform.
4. Staff familiarity declines and spare parts or drivers become hard to find.
5. Compliance frameworks increasingly treat the system as an exception requiring justification.

This is why end of life should be treated as a scheduled security deadline, not a distant administrative detail.

```mermaid
timeline
    title Lifecycle of a product from release to retirement
    section Supported
        Release : Mainstream support : Security fixes and features
        Extended support : Security fixes only : Plan the migration now
    section Unsupported
        End of life : No security fixes : Compensating controls required
        Legacy operation : Risk grows : Exception must be reviewed
    section Resolution
        Migration or retirement : Supported platform : Exception closed
```

The timeline shows that planning should happen during extended support, well before the end-of-life date. Once the system is unsupported, the organisation is managing risk rather than preventing it.

## Extended support options

Vendors often provide a way to continue receiving security fixes for a fee or under conditions. These programmes buy time for migration.

- Microsoft Extended Security Updates (ESU): provides security updates for eligible Windows versions for a limited period after end of support, typically available to volume licensing or cloud subscribers and with annual enrolment.
- Ubuntu Extended Security Maintenance (ESM): extends security maintenance for LTS releases beyond the standard support window, available through Ubuntu Pro.
- Red Hat Extended Life Phase or Extended Life Support: extends support for eligible RHEL versions under specific subscriptions.

> [!important]+ Extended support is a bridge, not a solution
>
> These programmes are time-limited and usually paid. They give an organisation months or a few years to complete migration; they do not make a legacy platform indefinitely safe. Track the end date of the extension itself.

## Migration planning

A migration plan is a project plan with security goals. It should contain:

1. Inventory: which systems run the product, what they do, and who owns them. This builds on [[Patch-Compliance]].
2. Dependencies: applications, drivers, integrations, and data formats that depend on the old platform.
3. Target: the supported platform or replacement product, with its own support timeline.
4. Compatibility testing: verify that critical applications work on the target, following [[Patch-Testing]] principles.
5. Data migration: how data is moved, validated, and protected in transit.
6. Rollback: the plan if migration fails, including snapshots or parallel running.
7. Schedule: a timeline with milestones that start well before the end-of-support date.
8. Communication: stakeholders informed of downtime and change.
9. Decommissioning: a plan to retire the old system so it cannot be quietly reused.

The most common cause of migration failure is discovering a critical dependency too late. Start with discovery and testing early.

```mermaid
flowchart TD
    A["Lifecycle date published"] --> B["Inventory affected systems"]
    B --> C["Map dependencies and criticality"]
    C --> D["Choose target platform"]
    D --> E["Compatibility test in a lab"]
    E --> F["Build and rehearse migration procedure"]
    F --> G["Migrate in waves with rollback ready"]
    G --> H["Decommission old systems"]
    H --> I["Close exceptions and update inventory"]
```

Reading the flow: the process begins when a lifecycle date is published, not when support ends. Testing and rehearsal come before migration waves, and the process ends with decommissioning and closing the risk exception.

## Risk acceptance for end-of-life systems

If a system cannot be migrated before the deadline, the organisation must accept the risk formally. This is similar to the exception process in [[Unsupported-Software]] but with a stronger emphasis on an exit plan.

The acceptance should include:

- The system and the support deadline that has passed.
- The business reason it cannot yet be migrated.
- The vulnerabilities and likely impact.
- Extended support purchased, if any, and its expiry date.
- Compensating controls: isolation, least functionality, virtual patching, monitoring, and backups.
- The accountable owner.
- A dated migration commitment with milestones.

> [!warning]+ Do not accept risk indefinitely
>
> A risk acceptance with no migration date is a decision to live with permanent exposure. Require senior review and a credible plan, and revisit it at every review cycle.

## Practical identification

Use lifecycle data and local version checks to find systems approaching end of life.

```bash
# Illustrative: identify the distribution release
cat /etc/os-release
# PRETTY_NAME="Ubuntu 20.04.6 LTS"
```

```powershell
# Illustrative: identify the Windows version and build
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
# WindowsProductName  WindowsVersion  OsBuildNumber
# ------------------  --------------  -------------
# Windows 10 Pro      21H2            19044.1288
```

Compare these against the vendor's official lifecycle tables. Record the support end date in the inventory as a field, so systems approaching end of life can be reported on before the deadline. A useful KPI is the number of assets reaching end of support in the next 6 or 12 months.

## Security analysis

- Waiting until after end of life removes the option of a calm, planned migration.
- Extended support reduces risk for a limited time but creates a new deadline to manage.
- Legacy systems often lack modern security agents, weakening detection (Module 6).
- Migration projects introduce their own risk, so testing and rollback are essential.
- A system that is decommissioned without being removed from the network or inventory can be rediscovered later and reused unknowingly.

## Building an end-of-life register

A lifecycle is only useful if it is tracked. Add support dates to the asset inventory as first-class fields so that systems can be reported on before the deadline. A fictional register might look like this:

| Product (fictional) | Version | Support end (fictional) | Extension available | Hosts | Owner (fictional) | Next action |
|---|---|---|---|---|---|---|
| Desktop OS | Windows 10 22H2 | 2025-10-14 | ESU for a fee | 40 | infra-team | Migrate 40 devices by 2026-06 |
| Server OS | Ubuntu 20.04 LTS | 2025-05-31 | ESM via Ubuntu Pro | 6 | platform-team | Enrol in ESM, migrate by 2027 |
| Database | ExampleDB 12 | 2026-12-31 | Extended Life Support | 2 | dba-team | Test upgrade in lab Q1 2026 |
| Network appliance | ExampleFW 8.x | 2027-03-31 | None announced | 3 | network-team | Request roadmap from vendor |

All dates and names above are invented for teaching. The value of the register is that it turns a future deadline into a current work item. A useful KPI is the number of assets reaching end of support in the next 6 and 12 months; this gives management lead time to fund a migration.

## Communicating the decision

End-of-life decisions are business decisions with technical input. When presenting a migration proposal, translate the technical facts into consequences:

- What stops working: security updates for this product end on a specific date.
- What it means: any vulnerability found after that date is permanent until migration.
- What the options are: migrate, pay for extended support, isolate with compensating controls, or retire.
- What it costs: each option has a price in money, time, and residual risk.
- What happens if nothing is done: the organisation accumulates an exception that grows riskier over time.

This framing helps decision makers choose deliberately. Security teams often have to make the case for a migration that appears to offer no visible benefit, because "nothing bad happened yet" is a tempting argument. The counter is that the absence of incidents is not evidence of safety when the control has been removed.

## Questions to ask a vendor

When a product approaches end of life, ask the vendor these questions in writing:

1. What is the exact end-of-support date, and does it cover security fixes only or all support?
2. Is an extended support programme available, what does it cost, and when does that programme itself end?
3. Are there known incompatibilities between the current version and the proposed target?
4. Will the vendor provide migration tooling or compatibility assessment?
5. What is the upgrade path: direct, or through an intermediate version?
6. How long will security fixes for the current version continue if an extension is purchased?

The answers should be recorded in the migration plan. A vendor's marketing statement that a product is "still supported" is not precise enough for planning; a dated commitment is. If the vendor cannot give a clear answer, that uncertainty is itself a risk factor to include in the decision.

## Summary

End of life is the point when a vendor stops providing security fixes, so it is a security deadline. Understand the vendor's lifecycle phases, track support end dates in the inventory, and use extended support programmes only as a time-limited bridge. Plan migration early with inventory, dependency mapping, compatibility testing, staged execution, and decommissioning. If the deadline passes, accept the risk formally with compensating controls and a credible exit plan, as described in [[Unsupported-Software]].

## References

- [Microsoft Learn: Microsoft Lifecycle Policy](https://learn.microsoft.com/en-us/lifecycle/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Extended Security Updates](https://learn.microsoft.com/en-us/windows-server/get-started/extended-security-updates) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu: Release cycle and maintenance](https://ubuntu.com/about/release-cycle) — Canonical, current. Accessed 2026-11-23.
- [Ubuntu Pro: Extended Security Maintenance](https://ubuntu.com/pro) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Product Life Cycle](https://access.redhat.com/support/policy/updates/errata) — Red Hat, current. Accessed 2026-11-23.
