---
title: Third-Party Risk
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - third-party-risk
  - suppliers
  - due-diligence
  - supply-chain
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-161 Rev. 1
  - NIST Cybersecurity Framework 2.0
  - CIS Controls v8.1
---

# Third-Party Risk

> [!info]+ Key idea
>
> A supplier can create risk for an organization without ever touching its network. Third-party risk management checks a provider before engagement, sets duties in the contract, monitors during the relationship, and closes access cleanly at the end.

## Why third parties matter

Modern organizations rely on outside providers for hosting, payroll, support, analytics, and software. Each provider performs work that affects the organization's objectives. If a provider fails, the organization still faces the consequences: a customer is affected, a regulator asks questions, and a contract may be breached. Outsourcing a task does not outsource accountability.

Third-party risk is not only a technology question. A provider may hold personal data, process payments, or have privileged access to a system. It may also be a single point of failure for a critical service. A supplier's own suppliers, sometimes called fourth parties, extend the chain further. The organization cannot inspect every link, so it needs a method that focuses attention where exposure is greatest.

NIST SP 800-161 Rev. 1 addresses cybersecurity supply chain risk management and is a useful reference for the structure of a program. The note [[20-Vendor-Management-Policy-Template]] provides a policy template for the rules described here. [[06-Security-Governance-Structure]] explains where supplier decisions are made.

## Types of third parties

Not every supplier needs the same treatment. The level of effort should match the exposure.

| Type | Typical access or data | Risk focus |
|---|---|---|
| Cloud host | Systems and stored data | Configuration, isolation, location, exit |
| Software vendor | Code and updates | Secure development, update integrity, vulnerabilities |
| Managed service provider | Privileged operational access | Access control, logging, subcontracting |
| Processor of personal data | Personal data | Legal basis, processing terms, breach notice |
| Professional services | Temporary project access | Scoped access, offboarding |
| Physical services | premises access | Badges, escorting, equipment |

The table shows why a single questionnaire does not fit all. A cloud host and a cleaning contractor carry very different risks. Classify the relationship first, then choose the checks.

## The third-party risk lifecycle

The lifecycle runs from identification to offboarding. It is a loop because the provider's risk can change at any time.

```mermaid
flowchart TD
  A["Identify a need"] --> B["Classify and tier the supplier"]
  B --> C["Perform due diligence"]
  C --> D["Decide, reject, or require controls"]
  D --> E["Negotiate contract and security terms"]
  E --> F["Onboard with scoped access"]
  F --> G["Monitor performance and risk"]
  G --> H["Reassess on trigger or schedule"]
  H --> I["Renew, change, or exit"]
  I --> J["Offboard and transfer data"]
  J --> B
```

Each stage produces a record. Classification produces a tier. Due diligence produces an assessment. The contract produces obligations. Onboarding produces access grants. Monitoring produces review evidence. Offboarding produces confirmation that access and data were handled. An examiner may sample one supplier and ask for the whole chain.

## Tiering suppliers

Tiering focuses effort. A common approach considers three factors: the sensitivity of data the supplier can access, the criticality of the service to operations, and the level of access the supplier has to systems. A supplier with confidential data, critical service, and privileged access is high tier. A supplier with none of these is low tier.

Tiers drive the process. High-tier suppliers get a full assessment, a site or independent report review, specific contract clauses, continuous monitoring, and annual reassessment. Medium-tier suppliers get a questionnaire and annual review. Low-tier suppliers get a basic check at onboarding and event-driven review.

> [!note]+ Tiering is a decision, not a calculation
>
> Use the organization's approved method. Record the reasoning for each tier so a future reviewer understands why a supplier was treated as high or low risk.

## Due diligence

Due diligence gathers information before engagement. Common sources are a supplier questionnaire, independent assurance reports, certifications, public breach history, and technical tests where permitted. A questionnaire asks about controls, not just whether they exist. Ask for evidence: the last test date, the scope of a report, and the process for handling incidents.

Independent reports are useful but must be read carefully. A report has a scope and a date. A report on a different service or from two years ago does not cover the service being purchased. Read the exceptions section, not just the opinion. If a full standard is licensed and not publicly accessible, ask the supplier to share the relevant report rather than relying on marketing statements.

For high-tier suppliers, add a technical check where allowed: review the integration design, test the access boundaries in a lab, and confirm how data is separated from other customers. Any testing must be authorized in writing and limited to the agreed environment.

## Questionnaires and evidence

A questionnaire is a starting point, not proof. Suppliers often answer optimistically. Reduce the gap by asking for artifacts: a policy with a version, a sample of a review, a configuration standard, or a dated test result. Ask the same question in two ways to check consistency. For example, ask both how quickly access is revoked for a departing employee and what evidence exists for the last three departures.

Store the questionnaire and its attachments with the supplier record. Record who answered and when. A completed questionnaire with no date is hard to use during an investigation. If the supplier refuses to answer a question, record the refusal; it is information.

## Contract and security terms

The contract is the main control over a supplier. Security terms should cover the data the supplier may process, permitted purposes, access restrictions, notification deadlines, subcontracting rules, audit rights, data location, return or destruction at exit, and service levels. Notification deadlines should be at least as short as the organization's own duties to customers, otherwise the organization cannot meet its promises.

Subcontracting deserves attention. A supplier may use a fourth party to perform part of the service. The contract should require notice and equivalent obligations, or forbid subcontracting for high-risk functions. Without this, the organization's data may move to a provider it never assessed.

Service levels are risk controls too. A recovery time commitment is meaningful only if the supplier can demonstrate it. Ask for test results where possible. [[10-Business-Continuity-and-Disaster-Recovery]] explains how to derive recovery objectives from business impact.

## Onboarding and access

Onboarding is where policy becomes practice. Grant only the access needed for the contracted work, with a defined start and end date. Use separate accounts for supplier staff and apply the same authentication rules as for internal staff. Log supplier access so it can be reviewed. A shared account used by a supplier breaks attribution and should not be allowed.

The onboarding checklist should include a named internal owner for the relationship, a record of the agreed data flows, a confirmation that the contract terms are active, and a schedule for reviews. The internal owner is accountable even though the work is done elsewhere. [[07-Roles-and-Responsibilities]] explains why an internal accountable role must remain.

## Monitoring during the relationship

A supplier's risk changes during the relationship. The provider may be acquired, change its subcontractors, suffer a breach, or alter its service. Monitoring uses several signals: periodic reviews, contract renewals, news and threat intelligence, control reports, and performance data. The organization should define triggers that force a reassessment, such as a change of ownership or a material incident.

Annual review is a floor, not a ceiling. A high-tier supplier with privileged access should have more frequent check-ins. Ask for evidence of the controls that matter most, not a full questionnaire every time. A short focused review is more likely to be completed properly.

> [!warning]+ Do not rely only on the annual questionnaire
>
> A supplier can fail between reviews. Require notification of material changes in the contract and make the internal owner responsible for raising concerns at any time.

## Fourth parties and concentration

A fourth party is a supplier of your supplier. The organization usually has no direct contract with it, but its failure still matters. Manage this by requiring disclosure of critical subcontractors, assessing the ones that handle important data or functions, and including flow-down obligations in the main contract. Maintain a map of the chain for critical services.

Concentration risk occurs when many important services depend on one provider or one region. It is difficult to see from a supplier-by-supplier view. Build a portfolio view that shows which providers support which critical functions. Where one provider appears many times, consider alternatives or an exit plan. This is a governance decision because diversification has a cost.

## Incidents involving suppliers

A supplier incident can become the organization's incident. The contract should require prompt notice, cooperation, and information sharing. The organization's incident policy should name the internal owner who contacts the supplier and the legal counsel who assesses notification duties. Do not wait for a perfect final report before starting the organization's own timeline; record what is known and update it.

After the incident, reassess the supplier and the control set. Did the provider meet its notice deadline? Did the organization have the information it needed? Were access paths to the organization still valid? The answers may change the tier, the contract, or the decision to continue the relationship. [[17-Incident-Response-Policy-Template]] covers the internal side.

## Offboarding

Offboarding ends access and handles data. Steps include revoking accounts and credentials, removing network connections, returning or destroying data under the contract, confirming that subcontractors also removed data, and closing the supplier record with a dated note. Retain the record for the period required by the organization's retention rules.

Offboarding fails most often for temporary project staff. A contractor finishes work but the account stays active because no one raised a leaver request. Tie supplier offboarding to the contract end date and to the project closure process, so it happens automatically rather than by memory.

## Scoring supplier risk with Python

A simple script can help rank suppliers for review. The example below combines three synthetic factors and applies weights that a fictional organization has approved. It is an illustration; the weights are not a universal rule.

```python
# Purpose: rank fictional suppliers for review priority.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input is a JSON array of supplier records with 1-5 ratings.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from pathlib import Path

WEIGHTS = {"data_sensitivity": 0.4, "criticality": 0.4, "access_level": 0.2}

def load(path):
    # Example record: {"id": "SUP-01", "data_sensitivity": 4, ...}
    return json.loads(Path(path).read_text(encoding="utf-8"))

def priority(supplier):
    total = sum(float(supplier[k]) * w for k, w in WEIGHTS.items())
    return round(total, 2)

if __name__ == "__main__":
    for item in sorted(load("suppliers.json"), key=priority, reverse=True):
        print(f"{item['id']}: {priority(item)}")
```

Create `suppliers.json` with records such as `{"id": "SUP-01", "data_sensitivity": 4, "criticality": 5, "access_level": 3}` and run `python rank_suppliers.py`. Expected output is one line per supplier in descending priority order. Error handling is deliberately simple: a missing key raises a Python exception so bad data is visible. Security considerations: the input may contain commercially sensitive supplier names, so restrict file access and avoid printing full records. Testing method: use two suppliers where one has clearly higher ratings and confirm it appears first. Limitation: the weights are a local policy choice and the output is a review aid, not a decision. Document the rationale and revisit the weights when incidents reveal that a factor was undervalued.

## A fictional example

Northwind Example Ltd uses a fictional analytics provider called Blue Harbour. The provider processes aggregated customer data but has no access to production systems. It is rated medium tier. During due diligence the organization asks for a recent independent report and a data flow diagram. The contract requires notice of a material incident within twenty-four hours, disclosure of subcontractors, and deletion of data on exit.

Two years later Blue Harbour announces it is being acquired. The trigger forces a reassessment. The new owner operates in a different jurisdiction, so the data location question is reopened. The organization reviews the contract, asks for updated subcontractor details, and performs a focused review of access and retention. It decides to continue with added reporting requirements. The reassessment and decision are recorded. This is the lifecycle working as intended.

## Common mistakes and limitations

- Treating a certification as proof that the specific service is secure.
- Reading only the opinion paragraph of an assurance report.
- Letting the business owner skip due diligence because the supplier is convenient.
- Granting broad access before the contract is signed.
- Ignoring subcontractors until an incident occurs.
- Letting supplier accounts remain active after project end.
- Applying one questionnaire to every supplier.
- Assuming the organization has no duty because the provider caused the failure.

Third-party risk management also has limits. The organization cannot inspect every provider or control every fourth party. It relies on contracts, reports, and sampling. A supplier can fail despite good diligence. The goal is to reduce the likelihood and to be prepared when failure happens, not to eliminate the possibility. [[01-Governance-Risk-and-Compliance]] places these limits in the broader GRC context.

## How supplier assurance reports are read

An assurance report is a conclusion by an independent practitioner about a system or service at a stated time. Reading it well is a skill. Start with the scope statement. Identify which service, location, and period were covered. A report for a different region or a different product line does not answer the question. Next read the criteria, which are the standard or criteria used. Two reports with the same headline can reflect very different criteria.

Then read the exceptions and qualifications. A clean opinion with a list of exceptions still tells a story. Note whether an exception was remediated and when. Ask the supplier for the current status rather than assuming the report's date. Check the period of the report, which is often a span of months, and confirm that the service being purchased was inside that span.

Finally, match the report to the risk question. If the concern is data location, a report that does not cover the data centre is not useful. If the concern is access control, a report that did not test privileged accounts leaves the main question open. Ask focused follow-up questions. A supplier that can answer with dated evidence is more credible than one that sends a brochure.

> [!note]+ Publicly unavailable standards
>
> Some standards are licensed and their full text is not publicly accessible. When a supplier claims conformance to such a standard, request the relevant report or certificate rather than relying on a summary. This vault explains requirements in original words and does not reproduce full standard text.

## Cloud-specific considerations

Cloud providers shift responsibilities rather than remove them. The provider secures the underlying infrastructure, while the customer remains responsible for configuration, identity, data classification, and the applications it runs. This division is often called the shared responsibility model. Confusion about the boundary causes many incidents, such as a publicly accessible storage bucket that the customer assumed the provider would block.

Due diligence for a cloud service should examine the configuration controls available to the customer. Can access be restricted by network location? Are logs exported in a usable format? Can data be encrypted with keys the customer controls? Where is data stored, and can a region be enforced? What is the process for a support engineer to access customer data? Each answer becomes a control in the organization's baseline for that service.

Exit planning is especially important in cloud. Data must be exported in a usable format before the account closes, and evidence of deletion should be obtained. An exit that depends on a proprietary format can leave the organization unable to move. Include export and deletion obligations in the contract and test the export process while the service is still active.

## Software supply chain risk

A software vendor can introduce risk through updates rather than through direct access. A compromised update can reach every customer that installs it. Controls include verifying update signatures, pinning versions, reviewing release notes, and testing updates in a lab before broad deployment. The organization should know where its software comes from and how a compromised package would be detected.

Software composition analysis and dependency scanning help with open source components. These tools identify known vulnerable libraries and missing updates. They do not prove that a component is free of unknown flaws, so they are one input among several. [[09-Third-Party-Risk]] connects to the broader supply chain topic, and the OWASP material in this vault covers dependency scanning through path text in `12-Security-Standards-and-Frameworks/OWASP/`.

Contract terms for software should cover vulnerability notification, support for security updates, and the process for reporting a compromise in the vendor's own build or distribution system. A vendor that cannot describe its release integrity process has a gap that should be recorded.

## Supplier records and evidence

The supplier record should hold the classification, tier, due diligence results, contract references, access list, review history, incidents, and offboarding confirmation. Store it under version control with stable identifiers. A reviewer should be able to answer when the supplier was last assessed, who made the decision, and what evidence supported it.

Useful metrics include the percentage of high-tier suppliers reviewed on schedule, the number of suppliers with overdue reassessments, the number of supplier accounts still active after contract end, and the count of material supplier incidents. The last metric is a lagging indicator, but the others are leading and can be acted on. Report them with the risk register so leadership sees supplier exposure alongside other risks.

## Building an inventory of suppliers

A program cannot manage suppliers it does not know about. Start with procurement records, then add accounts in the identity system, network connections, and data flow diagrams. Compare the lists. Suppliers found only in one source are a signal: an account with no contract is an access leak, and a contract with no account may be an unfinished engagement. Assign each supplier an identifier and an internal owner.

The inventory should include what the supplier can access, not just its name. Record systems, data classes, connection methods, and account counts. When an incident occurs, this inventory is the first place responders look to understand the blast radius. When a contract ends, it is the checklist for offboarding. Review the inventory quarterly against the discovery sources, because new suppliers appear faster than formal processes record them.

## Building a supplier portfolio view

A list of suppliers is not the same as a view of supplier risk. A portfolio view groups suppliers by the function they support and shows where several important services depend on one provider, one region, or one technology. This reveals concentration that a supplier-by-supplier review misses. A provider that appears in five critical functions is a different kind of exposure than one that supports a single low-impact tool.

Build the view from three sources: the contract register, the asset inventory, and the access list. Reconcile them, because a supplier may appear in one and not the others. For each supplier, record the function supported, the data class, the tier, the review date, and the exit plan status. A supplier with a critical function and no exit plan is a finding even if its assessment is current.

Review the portfolio with the continuity plan in [[10-Business-Continuity-and-Disaster-Recovery]]. A concentration risk is a business continuity problem as much as a supplier problem. The decision to diversify has a cost, so it belongs with leadership. Record the decision and the rationale in the risk register so it can be revisited when the market or the organization changes.

A supplier record is only useful when it is current. Set a review date on every entry and record the result of each review, including a decision that nothing changed. An examiner can then see not just that a supplier was assessed once but that the organization kept watching it. This is the practical difference between a vendor list and a risk program.

## Summary

Third parties create risk through data access, privileged access, service criticality, and their own suppliers. Tier the relationship, perform due diligence, set duties in the contract, scope access at onboarding, monitor with triggers, and offboard cleanly. Keep an internal accountable owner throughout. Outsourcing work never removes accountability.

> [!success]+ Key takeaways
>
> Classify before assessing. Ask for evidence, not just answers. Set notice deadlines shorter than your own duties. Disclose and assess critical fourth parties. Tie offboarding to contract and project end dates.

## References

- [NIST SP 800-161 Rev. 1, Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CISA Supply Chain resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
