---
title: CIS Control 15 — Service Provider Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-15
  - third-party-risk
  - service-providers
  - supply-chain
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 15: Service Provider Management

> [!info]+ Key idea
>
> CIS Control 15 asks an organization to evaluate service providers that hold sensitive data or run critical platforms or processes, so those providers protect the data and systems they handle.

> [!note]+ Naming note
>
> The file name uses the earlier label "Firewall Configuration." In v8.1, Control 15 is Service Provider Management. Firewall and network device topics sit mainly in Controls 12 and 13, covered in [[20-Control-12-Boundary-Protection]] and [[21-Control-13-Data-Recovery]].

## Purpose and scope

The official description of Control 15 asks the organization to develop a process to evaluate service providers that hold sensitive data or are responsible for critical IT platforms or processes. The goal is to ensure that providers protect those platforms and data appropriately.

Version 8 placed more emphasis on supply chain and hybrid environments. A modern organization rarely runs everything itself. It uses cloud hosts, software vendors, payroll services, managed security providers, and many smaller services. Each is a dependency.

A provider incident becomes the customer's incident. If a provider holds sensitive data, a breach there affects the organization. If a provider runs a critical platform, an outage there stops the business. Control 15 brings these dependencies into the security program.

## Threat scenarios

1. A cloud provider account is compromised because the customer never configured multi-factor authentication.
2. A vendor's software update includes malicious code that reaches the customer network.
3. A support provider has excessive access and uses it to view data outside the contract.
4. A provider suffers a breach and does not notify the customer for months.
5. A contract ends, but the provider keeps a copy of data indefinitely.

Control 15 addresses these paths through selection, contracting, monitoring, and exit planning.

## Provider categories

| Category | Example | Main risk |
|---|---|---|
| Infrastructure | Cloud host, data center | Data exposure and outage |
| Software | SaaS application | Data exposure and supply chain |
| Managed services | Security operations, help desk | Excessive access |
| Development | Outsourced engineering | Code and secret exposure |
| Data processing | Payroll, analytics | Sensitive data handling |
| Hardware | Device vendor | Firmware and support risk |

Not every provider needs the same scrutiny. Start with those holding sensitive data or running critical platforms.

```mermaid
flowchart TD
  A["Identify providers"] --> B["Classify by data and criticality"]
  B --> C["Due diligence before selection"]
  C --> D["Contract with security terms"]
  D --> E["Onboard with least access"]
  E --> F["Monitor performance and security"]
  F --> G{"Risk still acceptable?"}
  G -->|"yes"| F
  G -->|"no"| H["Remediate or exit"]
  H --> I["Exit and data return"]
```

The diagram shows the full lifecycle. Exit planning is often missing. A contract should state how data is returned and destroyed.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Inventory | Maintain a list of service providers | Provider register |
| Classify | Rank providers by data and criticality | Tiering record |
| Evaluate | Assess provider security before selection | Due diligence report |
| Contract | Include security and notification terms | Signed agreement |
| Access | Limit provider access | Account and permission review |
| Monitor | Monitor provider performance and security | Review records |
| Incident | Require incident notification | Test notification |
| Exit | Plan for termination and data return | Exit checklist |

The official document supplies numeric identifiers. This note does not reproduce them.

### Evaluation criteria

Useful due diligence questions include the following.

- Does the provider encrypt data at rest and in transit?
- Does it use strong authentication for administrative access?
- How does it manage its own subcontractors?
- What certifications or audit reports can it share?
- How quickly will it notify the customer of an incident?
- Where is data stored and processed?
- How does it handle data deletion at contract end?

Answers should be recorded. A verbal promise is not evidence.

## Implementation steps

1. Build a provider inventory from procurement and finance records.
2. Classify providers by data sensitivity and criticality.
3. Define evaluation criteria per tier.
4. Require due diligence before signing.
5. Include security terms in contracts.
6. Grant least access during onboarding.
7. Review access quarterly.
8. Monitor service and security performance.
9. Require and test incident notification.
10. Maintain an exit checklist with data return steps.

Step 1 often reveals surprising dependencies. Teams discover services bought by individual departments without security review.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Vendor register | GRC or structured file | Store provider records |
| Risk questionnaire | Template | Collect due diligence answers |
| Attestation review | Provider audit reports | Independent assurance |
| Access review | IAM reports | Check provider access |
| Contract repository | Document store | Keep security terms |
| Monitoring | SLA and alert dashboards | Track performance |

## Linux implementation

There is no Linux command that evaluates a provider. The practical task is data analysis of a synthetic register. The following Python script flags providers that hold sensitive data but lack an incident notification clause.

```python
#!/usr/bin/env python3
"""Find synthetic providers missing a notification clause."""
from typing import Dict, List

PROVIDERS: List[Dict[str, object]] = [
    {"name": "lab-cloud", "sensitive": True, "notification_clause": True},
    {"name": "lab-payroll", "sensitive": True, "notification_clause": False},
    {"name": "lab-forms", "sensitive": False, "notification_clause": False},
]

def flags(records):
    return [str(r["name"]) for r in records
            if r["sensitive"] and not r["notification_clause"]]

if __name__ == "__main__":
    found = flags(PROVIDERS)
    print("review needed:", ", ".join(found) if found else "none")
```

Purpose. The script turns register fields into an actionable review list. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. The list comprehension selects records that are sensitive and lack a clause. Execution. Save as `provider_flags.py` and run `python3 provider_flags.py`. Expected output. `review needed: lab-payroll`. Error handling. The example assumes complete records. Security considerations. Use synthetic provider names. Real registers are confidential. Limitations. The script checks presence of a field, not the quality of the clause. Validation. Set `notification_clause` true for lab-payroll and confirm no flags. Code status: NOT_TESTED.

## Windows implementation

PowerShell can read a synthetic provider register from CSV.

```powershell
# List synthetic providers with sensitive data.
$rows = Import-Csv -Path .\providers.csv
$rows | Where-Object { $_.sensitive -eq 'true' } |
  Select-Object name, tier, review_due |
  Format-Table -AutoSize
```

Use a synthetic CSV in a lab. Keep real vendor information in an access-controlled store.

## Cloud implementation

Cloud providers expose shared responsibility information. The customer remains responsible for identity, data, and configuration even when the provider runs the physical platform. A synthetic provider record follows.

```json
{
  "provider": "synthetic-cloud",
  "services": ["compute", "object-storage"],
  "data_sensitivity": "confidential",
  "criticality": "high",
  "notification_hours": 24,
  "access_model": "federated",
  "review_due": "2027-02-27"
}
```

Use real provider terms for production. Never store API keys in the record.

## Verification and monitoring

Verification asks whether the register is complete and reviews happen. Compare it with invoices and procurement records. Unbilled services may still exist.

Monitoring should track four signals.

1. New providers without evaluation.
2. Provider access that has not been reviewed.
3. Missed notification tests.
4. Contracts nearing renewal without a security review.

> [!note]+ Incident notification needs testing
>
> A clause is only useful if the provider actually notifies. Run a tabletop exercise that includes a provider notification step.

## Common mistakes

- Evaluating a provider only once.
- Ignoring subcontractors.
- Granting broad standing access to support staff.
- Assuming a certification covers all services.
- Forgetting data return at contract end.

## Limitations

Provider audits give limited assurance. They are snapshots and often scoped narrowly. A contract cannot fully control a provider's behavior. Pair Control 15 with technical limits such as encryption and least access.

## Related controls

Control 3 classifies shared data. Control 5 and Control 6 govern provider accounts. Control 8 collects provider logs where available. Control 16 addresses acquired software. Control 17 coordinates provider incidents.

Read [[11-Control-03-Data-Management]], [[14-Control-06-Access-Control-Administration]], [[25-Control-17-Application-Security]], and [[22-Control-14-Incident-Response]] in this domain.

## Advanced provider governance

### Tiering providers

Not every provider needs the same process. A tiering model helps.

- Tier 1 handles critical platforms or highly sensitive data. Full due diligence and quarterly review.
- Tier 2 handles internal data or important services. Standard evaluation and annual review.
- Tier 3 provides commodity services with little data. Light review at purchase.

A synthetic tier record follows.

```json
{
  "provider": "synthetic-payroll",
  "tier": 1,
  "data": "employee-financial",
  "criticality": "high",
  "notification_hours": 24,
  "review_due": "2027-02-27"
}
```

Values are synthetic. Use real contract terms in production.

### Due diligence evidence

Useful artifacts include completed questionnaires, audit reports, architecture descriptions, and data flow diagrams. A certification can be useful but often covers only part of a service. Read the scope statement.

A questionnaire answer is stronger when it names a control and an owner. "Yes, we encrypt data" is weaker than "Object storage uses server-side encryption with customer-managed keys, managed by the platform team."

### Contract clauses

Security-relevant clauses include encryption duties, incident notification times, subcontractor rules, audit rights, data location, and deletion duties. Each clause should be measurable. A promise to "maintain security" is not measurable.

### Ongoing monitoring

A provider relationship changes over time. The provider may add subcontractors or change data locations. Schedule reviews and require notice of material changes.

Monitor actual access. Provider accounts with no recent use should be disabled. A provider support session should be logged and reviewed.

### Exit planning

An exit plan lists the data the provider holds, the format for return, the deletion duty, and the deadline. Test the plan before the contract ends. A provider that goes out of business creates an urgent exit. Having the plan ready reduces damage.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-161 Revision 1](https://csrc.nist.gov/pubs/sp/800/161/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CISA supply chain resources](https://www.cisa.gov/resources-tools/resources/supply-chain) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
