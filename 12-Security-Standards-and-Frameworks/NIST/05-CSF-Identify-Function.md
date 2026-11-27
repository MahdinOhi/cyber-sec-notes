---
title: CSF Identify Function
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - identify
  - asset-management
  - risk-assessment
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# CSF Identify Function

> [!info]+ Key idea
>
> Identify builds the understanding that security decisions need. It covers asset management, risk assessment, and improvement. An organization cannot protect, detect, or recover what it does not know it has.

## Why Identify matters

The Identify function answers three questions. What do we have? What can go wrong? How do we get better at answering those questions? The answers support every other function. Protect uses the asset inventory to decide where safeguards belong. Detect uses the risk picture to choose what to monitor. Respond and Recover use knowledge of critical assets to prioritize work.

Identify is often treated as a documentation exercise. That view is too narrow. An accurate asset inventory is an operational capability. It changes when systems change. It includes cloud resources that appear and disappear in minutes. It includes data flows that cross organizational boundaries. It includes third-party services that hold organizational data.

Risk assessment is also more than a form. It is a structured way to think about threats, vulnerabilities, likelihood, and consequence. A good assessment changes decisions. A poor assessment produces a spreadsheet that nobody reads.

> [!important]+ Identify is a foundation
>
> If an asset is missing from the inventory, no control is assigned to it, no monitoring covers it, and no recovery plan includes it. Missing assets are a common root cause of security failures.

## Categories in Identify

Version 2.0 contains three categories in Identify. The new Improvement category did not exist as a named category in version 1.1.

| Code | Category | Purpose in plain language |
|---|---|---|
| ID.AM | Asset Management | Inventory hardware, software, data, services, and people, and rank their importance |
| ID.RA | Risk Assessment | Identify threats and vulnerabilities, estimate consequences, and prioritize |
| ID.IM | Improvement | Use lessons and reviews to improve cybersecurity risk management |

Each category contains subcategories such as ID.AM-01 and ID.RA-05. The framework also supplies implementation examples and informative references. SP 800-53 families such as Asset Management related controls and Risk Assessment controls often appear as references.

## Asset Management in detail

Asset Management begins with a definition of asset. An asset is anything of value that supports the mission. This includes physical devices, virtual machines, containers, applications, source code, data sets, credentials, and services. People are also part of the picture because their knowledge and access create both value and risk.

A useful inventory records several attributes for each asset.

- A unique identifier and a clear owner.
- A description of the business function.
- The data it stores or processes.
- The environment, such as production, test, or development.
- Dependencies on other assets and suppliers.
- A criticality rating with a reason.
- The last time the record was confirmed.

Ownership matters more than the tool. An inventory that is accurate for one week and stale afterward is of limited value. Assign an owner who confirms changes. Connect the inventory to provisioning so new resources appear automatically where possible.

Criticality should be tied to business impact, not technical interest. A small service that handles payments may be more critical than a large cluster of test servers. A dependency can raise criticality. If many services depend on one identity provider, that provider becomes critical.

Data inventory deserves separate attention. Knowing where sensitive data lives supports protection and response. A data inventory records the type of data, its owner, its storage locations, its transmission paths, and the retention period. It does not need to record every record. It needs to record every place where the data exists.

## Risk Assessment in detail

Risk assessment turns inventory information into decisions. The assessment asks what threats could exploit vulnerabilities and what consequences would follow.

Several terms need precise meaning.

- A threat is a possible cause of harm. A threat source could be a criminal group, a careless user, or a storm.
- A vulnerability is a weakness that a threat can exploit. An unpatched service or a missing access control is a vulnerability.
- Likelihood is an estimate of how often an event may occur. It is not a certainty.
- Impact is the consequence if the event occurs. Impact can include financial loss, harm to people, legal penalties, and loss of trust.
- Risk is the possibility that a threat exploits a vulnerability and causes harm.

Risk assessment methods vary. Some use qualitative levels such as low, medium, and high. Some use numeric scores. NIST SP 800-30 describes a structured approach suitable for federal systems, and its ideas transfer well to other organizations. The important rule is consistency. A scale must mean the same thing to every team that uses it.

A risk register records identified risks with their owners, ratings, treatments, and status. Treatment options include accepting the risk, avoiding the activity, transferring it, or mitigating it with controls. Acceptance belongs to an accountable authority. A security team cannot accept risk on behalf of the business.

> [!note]+ Risk assessment and risk management
>
> An assessment produces information. Risk management uses that information to make and track decisions. Do not treat the register as the whole program.

## Improvement in detail

The Improvement category closes the loop. It asks the organization to learn. Sources of learning include incidents, near misses, assessments, audits, metrics, and changes in technology or threats.

Improvement work has several steps. Identify the lesson. Decide what should change. Assign an owner. Implement the change. Verify that the change worked. Record the result. A lesson that produces no change is not a lesson learned. It is an observation.

This category connects Identify to Govern. Oversight reviews the program. Improvement carries the resulting changes into practice. It also connects to Recover, because incident reviews produce recovery improvements.

## Framework architecture diagram

The diagram below shows how the three categories feed the other functions and how results return to Improvement.

```mermaid
flowchart TD
  AM["ID.AM Asset Management"] --> RA["ID.RA Risk Assessment"]
  RA["ID.RA Risk Assessment"] --> DEC["Risk-based decisions"]
  AM["ID.AM Asset Management"] --> PR["Protect"]
  RA["ID.RA Risk Assessment"] --> DE["Detect"]
  AM["ID.AM Asset Management"] --> RS["Respond"]
  AM["ID.AM Asset Management"] --> RC["Recover"]
  PR["Protect"] --> LESS["Lessons and metrics"]
  DE["Detect"] --> LESS["Lessons and metrics"]
  RS["Respond"] --> LESS["Lessons and metrics"]
  RC["Recover"] --> LESS["Lessons and metrics"]
  LESS["Lessons and metrics"] --> IM["ID.IM Improvement"]
  IM["ID.IM Improvement"] --> AM["ID.AM Asset Management"]
  IM["ID.IM Improvement"] --> RA["ID.RA Risk Assessment"]
```

Read the diagram from left to right. Asset information supports risk assessment. Together they produce decisions. The same information supports Protect, Detect, Respond, and Recover. Results from those functions produce lessons. Improvement feeds the first two categories again.

## Practical work: ranking assets in Python

The example below ranks assets by a simple impact score. It shows how an inventory can support prioritization.

### Purpose

The script reads synthetic asset records, computes a score from criticality and data sensitivity, and lists the highest priority assets.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create a file named `assets.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("assets.json")

SAMPLE = [
    {"id": "A-01", "name": "customer portal", "criticality": 5, "sensitivity": 4, "owner": "Platform team"},
    {"id": "A-02", "name": "test web server", "criticality": 1, "sensitivity": 1, "owner": "Dev team"},
    {"id": "A-03", "name": "identity provider", "criticality": 5, "sensitivity": 5, "owner": "IAM team"},
    {"id": "A-04", "name": "analytics database", "criticality": 3, "sensitivity": 5, "owner": "Data team"}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def score(asset):
    c = asset.get("criticality", 0)
    s = asset.get("sensitivity", 0)
    if not isinstance(c, int) or not isinstance(s, int):
        raise ValueError("criticality and sensitivity must be integers 1 to 5")
    return c * s

def rank(assets, limit=3):
    scored = [(score(a), a) for a in assets]
    scored.sort(key=lambda pair: pair[0], reverse=True)
    return scored[:limit]

if __name__ == "__main__":
    try:
        for value, asset in rank(load(DATA)):
            print(f"{value:>3}  {asset['id']}  {asset['name']}  owner: {asset['owner']}")
    except ValueError as exc:
        print(f"Input error: {exc}")
```

### Explanation of the code

The `score` function multiplies criticality by sensitivity. Both inputs use a local one-to-five scale. Multiplication makes a high score in either dimension matter. The `rank` function sorts descending and returns the top results. The `try` block catches bad numeric input.

### Execution

Run `python asset_rank.py`. To use real data, create `assets.json` with the same fields.

### Expected output format

Illustrative output, not tested here:

```text
 25  A-03  identity provider  owner: IAM team
 20  A-01  customer portal  owner: Platform team
 15  A-04  analytics database  owner: Data team
```

### Error handling and security considerations

A non-integer rating raises a clear message. The script reads only local data. Do not place real credential stores or personal data in the sample file. Use role names for owners.

### Limitations and testing method

A multiplicative score is a simple heuristic. It does not consider threats, existing controls, or dependencies. Use it to start a conversation, not to make a final decision. To test it, add an asset with a string rating and confirm the error message. Add an asset with a high score and confirm it appears first. Code validation status: NOT_TESTED in this environment.

## Deep theory: why inventories decay

Inventory work fails in predictable ways. Understanding the causes helps a team design better processes.

The first cause is manual entry. A spreadsheet filled in by hand is accurate on the day of the exercise. New virtual machines, containers, and cloud functions appear without anyone updating the sheet. Automation is the remedy. Where automation is not possible, the process must include a short confirmation cycle.

The second cause is unclear boundaries. Two teams may both believe a service belongs to the other. The result is an asset with no owner. Define boundaries in writing. A useful rule is that every asset has exactly one accountable owner, even if several teams operate it.

The third cause is environment drift. Development environments often receive less attention than production. Attackers know this. A compromised development system can lead to production credentials. Include all environments in the inventory, with different criticality ratings.

The fourth cause is supplier opacity. A service used by the organization may be hosted by a third party. The organization still needs to know that the service exists and what data it holds. Contractual visibility and internal inventories must match.

## Operational considerations for Identify

Successful Identify programs share several habits.

- Connect asset creation to inventory updates through automation.
- Review the inventory against the cloud provider's own listings each month.
- Assign an owner to every data store.
- Use one risk scale across all teams.
- Record the reason for a criticality rating.
- Review the register after every incident.

Measurement should focus on coverage and freshness. Coverage asks what fraction of known systems have an owner and a rating. Freshness asks how many records were confirmed recently. Both are more useful than the total number of records.

## Data inventory deep dive

A data inventory answers a different question from a device inventory. It asks where information lives and why. Teams often assume they know this, then discover forgotten copies in backups, exports, analytics tools, and shared folders during an incident.

Build the inventory around data categories rather than individual records. A category might be customer contact data, employee records, authentication secrets, or research results. For each category, record the owner, the purpose, the systems that hold it, the parties that receive it, the retention period, and the legal basis for processing.

Retention deserves special attention. Data kept longer than necessary increases impact if it is exposed. A retention rule should name the period and the authority that set it. Deletion evidence matters as much as collection evidence. A backup can preserve data long after the primary store removes it.

Transmission paths also belong in the inventory. Data moving between systems can cross trust boundaries. A partner integration, an analytics pipeline, or a support tool can create a path that the system owner did not intend. Map the paths in a diagram. Keep the diagram next to the risk assessment so reviewers can see both.

Sensitivity ratings should follow a consistent rule. A rating of high should mean the same thing in every record. Otherwise two teams will protect similar data differently. Link the rating to a consequence statement. For example, a high rating means that unauthorized disclosure would cause legal penalties or serious harm to a person.

This inventory feeds Protect, because data protection controls need locations. It feeds Detect, because monitoring can focus on the most sensitive stores. It feeds Respond and Recover, because an incident team needs to know where affected data exists.

## Worked example

A fictional team reviews its portal service. It finds that the service uses a managed database, an identity provider, and a object storage bucket. The inventory names all three. The identity provider receives the highest criticality because every sign-on depends on it. The database receives high sensitivity because it holds personal data.

The risk assessment identifies a missing recovery test for the database. The team records a medium likelihood and high impact. The treatment is a quarterly restore exercise with an owner. The exercise result becomes evidence for both Protect and Recover outcomes.

Six months later, a review finds the restore exercise happened once and then stopped. Improvement assigns a recurring calendar task and adds the result to the oversight report. The loop is complete.

## Asset lifecycle and classification in depth

Assets are not static. They enter the organization, change, and eventually leave. Each stage creates risk that Identify should record.

Acquisition is the first stage. A new service may be purchased by a team without security involvement. The inventory must capture it at this point. Record the business reason, the owner, the data involved, and the supplier. If security review happens later, the asset already exists in production.

Operation is the longest stage. During operation, assets change. Software receives updates, configurations drift, and access lists grow. A configuration management process connects these changes to the inventory. When an asset changes function, its criticality may change. A test server promoted to production needs a new rating.

Transfer and retirement are often neglected. A retired server that still holds a copy of sensitive data is a risk. A cloud storage bucket left active after a project ends is a risk. The inventory should record a retirement decision and evidence that data was removed or retained according to policy.

Classification helps teams handle assets consistently. A common approach uses two dimensions. The first is criticality, which reflects business importance. The second is sensitivity, which reflects the harm that disclosure or alteration would cause. These dimensions are different. A public web server can be highly critical but not sensitive. A small research data set can be highly sensitive but not critical. Recording both prevents bad decisions.

A third dimension is useful in larger programs. Trust or access level describes what the asset can reach. A build server with deployment credentials has high access even if it holds little data. An attacker who compromises it can reach production. This dimension often changes a priority ranking.

The practical output is an asset record that a reader can understand in thirty seconds. Include the identifier, owner, function, criticality, sensitivity, access level, environment, supplier, and last confirmed date. Keep longer analysis in a linked document.

## Risk assessment methods in depth

A risk assessment is a chain of reasoning. Each link should be visible so that a reviewer can follow it.

Start with the scope. State which system, service, or process is being assessed. A scope that covers the whole enterprise is too broad for one assessment. Break it into manageable units.

Identify threats. Use several sources. Threat intelligence describes what adversaries do. Incident history describes what happened here. Checklists describe common issues. Workshops with staff reveal local knowledge. Do not rely on a single source.

Identify vulnerabilities. Vulnerabilities come from software defects, weak configurations, missing controls, and human factors. A scan can find technical defects. An interview can reveal a process gap. Both matter.

Estimate likelihood. Likelihood should reflect the current environment. A known exploited vulnerability with public exploit code is more likely to be used than a theoretical weakness. A service exposed to the internet faces more attempts than an internal one.

Estimate impact. Impact should reflect business consequences. Ask what the organization cannot do if the asset fails or data is lost. Consider safety, legal obligations, contracts, and reputation.

Determine risk and prioritize. A simple matrix maps likelihood and impact to a level. Two risks with the same score can still differ in priority. Legal obligations and safety concerns can override a numeric rank.

Choose treatment. Mitigation reduces likelihood or impact. Transfer moves some consequence to another party, such as an insurer. Avoidance removes the activity. Acceptance leaves the risk as is, with approval. Record the chosen treatment and the person who approved it.

Verify and review. A treatment that is never checked may not work. Set a review date. Record evidence. Feed results into the improvement category.

> [!warning]+ Scores are estimates
>
> A risk score is not a measurement in the scientific sense. It organizes judgement. Never present a score as objective fact without explaining the scale and the assumptions.

## Improvement and learning organizations

The Improvement category is small in the framework but large in practice. It asks whether the organization gets better at managing risk. This requires a culture where problems can be reported without fear.

A learning organization distinguishes between a mistake and a concealment. A person who reports a misconfiguration early allows the team to fix it. A person who hides the same misconfiguration creates a silent exposure. Governance sets the reporting rules. Improvement uses the reports.

Sources of learning should be diverse. Post-incident reviews find major failures. Near-miss reports find weaknesses before harm occurs. Control assessments find design and operation gaps. Metrics reveal trends. External events reveal new threats. Each source has a different bias, so use several.

Turning a lesson into change requires discipline. Write the change as a specific action with an owner and a date. General statements such as improve training do not help. A specific action might be add a restore test to the quarterly calendar and record the result in the evidence register.

Verification closes the loop. After the action, check whether the problem disappeared. If it did not, the first change was wrong. Record that finding and try again. This honesty is a sign of maturity, not failure.

## Operational governance of Identify

Identify work needs a small operating rhythm. Suggested activities are listed below.

- Weekly: confirm that new production assets appear in the inventory.
- Monthly: compare the inventory with cloud and endpoint management listings.
- Quarterly: review criticality ratings and owners.
- After every incident: add or update risks and lessons.
- Before each authorization decision: refresh the relevant risk assessment.

Assign each activity to a role. If an activity has no owner, it will stop. Keep evidence of each activity, such as a review note or a signed register entry. Evidence is not paperwork for its own sake. It allows an assessor to see that the process operates.

Common measures include inventory coverage, owner coverage, rating freshness, and the percentage of high risks with an approved treatment. Each measure should have a target. A measure without a target cannot tell you whether you improved.

## Common mistakes and misconceptions

- Equating asset inventory with a list of IP addresses.
- Ignoring data and services in the inventory.
- Rating criticality by technical complexity instead of business impact.
- Letting a security team accept business risk alone.
- Treating risk scores as precise measurements.
- Skipping the Improvement category after an incident.

## Links to later notes

The categories continue in [[12-NIST-RMF-Overview]] and [[13-RMF-Prepare-and-Categorize]], where system categorization is described. Risk assessment methods appear in [[20-SP-800-30-Risk-Assessments]]. Asset concepts from another framework appear in [[09-Control-01-Asset-Inventory]].

## Closing perspective

Identify is a habit, not a document. A team that knows its assets, understands its risks, and learns from experience makes better decisions in every other function. A team that skips this work will spend its time guessing. The three categories form a practical loop. Inventory feeds risk assessment. Risk assessment drives priorities. Improvement changes both. Keep the loop short and evidence close to the work.

## Self-check questions

1. Name the three categories in the Identify function.
2. Why is asset inventory a foundation for the other functions?
3. Define threat, vulnerability, likelihood, and impact in your own words.
4. What does the Improvement category add?
5. Why do inventories decay over time?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework Tool](https://csrc.nist.gov/Projects/cybersecurity-framework/Filters) — NIST. Accessed 2026-11-27.
