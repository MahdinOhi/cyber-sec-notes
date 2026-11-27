---
title: Requirement 6 — Secure Systems and Software
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - requirement-6
  - secure-development
  - vulnerability-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 6 — Secure Systems and Software

Requirement 6 addresses the software that runs the payment environment and the process used to build and maintain it. It covers commercial products, custom applications, web pages, and third-party components. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Secure software is built, not scanned into existence. The requirement expects a development lifecycle, vulnerability management, controlled change, and protection of payment pages from unauthorized scripts.

## Objective

The objective is to develop and maintain secure systems and software. It has two halves. The organization must keep systems protected from known vulnerabilities, and it must build and change software in a way that does not introduce new weaknesses.

The requirement also recognizes that payment applications often rely on web pages and external components. Those need the same discipline as server code. A third-party script on a checkout page can steal card data even when the server is patched and configured correctly.

## Risk addressed

Software contains flaws. Some are introduced by developers, some arrive in libraries, and some appear in the platforms that run the application. An attacker who finds a flaw before the organization patches it can gain access or steal data.

Custom payment applications add risk. A developer may write a query that can be manipulated. A test account may be left in production. A debugging endpoint may expose data. A dependency may be outdated. A script from an external provider may be changed by an attacker. Each of these issues is a path to account data.

Poor change control creates another class of risk. An untested change can break a security control. A change made directly in production bypasses review. A developer with production access can alter code without trace. The requirement expects separation and accountability.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Identify and assess vulnerabilities in systems and software. Maintain a process that finds, prioritizes, and remediates vulnerabilities based on risk.

Apply patches and updates. Install security updates on a defined schedule and faster for high-risk issues. Record completion.

Maintain an inventory of custom software. Know which applications were developed in-house, who owns them, and where they run.

Use a secure development lifecycle. Require security review, coding standards, and testing before release. Train developers in secure practices.

Separate development, test, and production. Prevent untested code from reaching production. Do not use real account data in development or test.

Review code and changes. Require peer review and record approvals. Restrict who can deploy to production.

Control third-party components. Track libraries and dependencies, assess their vulnerabilities, and update them.

Protect payment pages from unauthorized script. Know which scripts are allowed to run in a consumer browser and detect changes. The exact requirement language and effective dates belong to the standard.

Test web applications. Find common flaws through automated and manual testing before release and on a defined cycle.

## Technical components and interactions

```mermaid
flowchart TD
  A["Requirement and design"] --> B["Secure coding standards"]
  B --> C["Peer review"]
  C --> D["Build and dependency scan"]
  D --> E["Test in isolated environment"]
  E --> F["Approved deployment"]
  F --> G["Production monitoring"]
  G --> H["Vulnerability intake"]
  H --> I["Prioritize and patch"]
  I --> A
  D --> J["Payment page script inventory"]
  J --> G
```

The diagram shows a development loop. Security starts at design, continues through review and testing, and reaches production. Vulnerabilities discovered in production feed back into the cycle. Payment page scripts are tracked as part of the build inventory and monitored in production.

The loop matters. A team that treats security as a final scan before release will keep finding the same issues late. A team that puts security into design and review finds issues earlier, when they are cheaper to fix.

## Implementation guidance

1. Build a software inventory that includes custom applications, their owners, versions, and environments.
2. Create secure coding standards that reflect the technologies in use. Include input validation, output encoding, authentication, and error handling.
3. Require code review for every change. Record the reviewer and the date.
4. Use a build pipeline that runs automated tests and dependency scanning. Fail the build on high-risk findings.
5. Keep development and test environments separate from production. Use synthetic data only.
6. Restrict production deployment to a named group. Log every deployment.
7. Maintain a dependency inventory and update components with known vulnerabilities.
8. Maintain a list of scripts allowed on payment pages and monitor for changes.
9. Run web application testing on a defined cycle and after significant changes.
10. Record vulnerabilities, decisions, remediation, and closure in a register.

The secure development lifecycle should be proportionate. A small internal tool that handles no account data does not need the same process as a checkout application. The inventory identifies which applications need the stronger process. Document the criteria so that the decision is consistent.

## Secure coding practices in detail

Secure coding is a set of habits that reduce common flaws. Input validation checks that data has the expected form before the application uses it. Output encoding converts data into a safe form when it is written into a web page, so that a value cannot become executable script. Parameterized queries keep user input separate from database instructions, which prevents injection. Authentication checks identity. Authorization checks whether that identity may perform the requested action. Error handling returns a safe message to the user and records useful detail in the log without exposing sensitive values.

These habits matter in payment code because the application handles both money and identity. A flaw in authorization can let one user see another user's order. A flaw in output encoding can let an attacker run script in a customer's browser. A flaw in error handling can write an account number into a log. Code review should look for these patterns explicitly. A checklist helps reviewers stay consistent.

Secrets management is part of secure coding. An API key or a database credential should never be embedded in source code. It should be supplied at runtime from a controlled store. A repository scan can find an accidental commit, but rotation is still required once a secret is exposed. Developers should know the process before they need it.

Testing should include negative cases. A positive test shows that a valid input works. A negative test shows that an invalid input is rejected safely. A payment form should reject a malformed number, an unexpected character, and an oversized value without crashing or revealing detail. Automated tests that cover these cases become regression protection.

## Payment page script control

A checkout page often loads scripts from several sources. Some are first-party. Others come from analytics providers, tag managers, fraud tools, or content delivery networks. Each script executes with the same privilege in the browser. A compromised script can read the form fields where a customer types card data.

Control starts with an inventory. List every script that the page loads, its source, its purpose, and the team that owns it. Remove scripts that nobody can explain. For each remaining script, decide whether it truly needs access to the payment form. A script that only measures page performance does not need to touch input fields.

Next, detect change. A monitoring job can fetch the page in a controlled way and compare the loaded scripts with the inventory. An alert on an unexpected script is a strong signal. Some organizations use a content security policy to restrict which origins may load script. A strict policy takes tuning, but it limits the effect of an injected tag.

Third-party scripts need contracts and review. A provider that changes its script without notice changes the merchant's attack surface. Require notification of material changes where possible. Monitor independently regardless of the contract. The script inventory and monitoring records become evidence for the requirement.

## Third-party and supply chain components

Modern applications assemble components from many sources. An open source library, a commercial framework, a container base image, and a software development kit all become part of the deployed system. A vulnerability in any of them can affect payment data.

A software bill of materials is a list of the components in a product. It helps an organization answer the question of whether a newly announced vulnerability applies to it. Without such a list, the answer requires searching source code and build artifacts. Generate the list during the build and store it with the release record.

Updates should be deliberate. A dependency update can change behavior, so test it. Prioritize updates that fix security issues in reachable code. Track exceptions with an owner and a review date. A component that is no longer maintained should be replaced, because future vulnerabilities will not be fixed.

Suppliers should be assessed before use. Request evidence about their development practices, ask how they handle vulnerabilities, and define notification expectations in the contract. A Secure SLC qualification from the PCI SSC can be one input, but it does not remove the customer's responsibility for its own environment. The distinction is explained in [[03-PCI-SSC-and-Related-Standards]].

## Relevant systems

Systems include payment applications, web servers, application programming interfaces, databases used by applications, build servers, source code repositories, dependency repositories, test environments, and deployment tools. Payment terminals with custom software and mobile applications are also relevant.

Third parties matter. A provider that hosts a payment page, supplies a script, or develops a component is part of the software supply chain. The organization should define security expectations in the contract and request evidence. Requirement 12 covers service provider governance.

## Evidence to collect

Useful evidence includes the software inventory, coding standards, code review records, build pipeline configuration, dependency scan results, test results, deployment logs, vulnerability registers, patch records, training records, and the payment page script inventory with monitoring results.

Evidence should show the process over time. One code review is not a lifecycle. A series of reviews with dates and names shows that review is routine. A dependency scan from the day of an assessment is weak. A record of scans at each build is strong.

## How testing works conceptually

An assessor examines the inventory and process documents, samples changes to see whether review and testing occurred, inspects the vulnerability register, and may review scan results. The assessor might ask how a critical vulnerability was handled or how a payment page script was approved. Exact testing procedure identifiers are not reproduced here.

Internal testing should mirror these questions. Pick a recent change and trace it from request to deployment. Pick a vulnerability from the register and confirm that it was prioritized, fixed, and verified. Pick a payment page and compare its scripts with the approved list. Record the findings.

## Common findings

Common findings include an incomplete software inventory, code deployed without review, test accounts left in production, real account data used in a test environment, outdated dependencies, a vulnerability register with no closure dates, development access to production, and an unmanaged script on a payment page.

A recurring pattern is a build pipeline that reports vulnerabilities but nobody owns the results. A second is a hotfix applied directly in production and never added to source control. A third is a web application that has never been tested for common flaws.

## Remediation

Remediate by fixing the immediate flaw and then the process gap. Update the vulnerable component. Remove test accounts and synthetic data from production controls. Move the untracked script into the approved inventory or remove it. Add the missing review step to the pipeline. Restrict production access. Record each fix with a date.

For process gaps, a short-term and long-term approach works well. In the short term, manually review the affected changes. In the long term, automate the check so that the process cannot be skipped. A pipeline that blocks a deployment without an approval is stronger than a policy that asks for one.

## Practical example: prioritizing a synthetic vulnerability report

Purpose: summarize a synthetic dependency report by severity. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All entries are invented.

```python
import json

REPORT = """
[
  {"component": "web-framework", "severity": "high", "fixed": false},
  {"component": "logging-lib", "severity": "medium", "fixed": true},
  {"component": "test-helper", "severity": "high", "fixed": false}
]
"""

def prioritize(raw):
    items = json.loads(raw)
    order = {"critical": 0, "high": 1, "medium": 2, "low": 3}
    open_items = [i for i in items if not i["fixed"]]
    open_items.sort(key=lambda i: order.get(i["severity"], 9))
    for item in open_items:
        print(f"{item['severity']:8s} {item['component']}")

if __name__ == "__main__":
    prioritize(REPORT)
```

Explanation: the report contains three synthetic findings. The function filters out fixed items and sorts the remainder by severity. In a real program the input would come from a dependency scanner, and priority would also consider whether the vulnerable code is reachable in production.

Execution: save as `vuln_priority.py` and run `python vuln_priority.py`. Expected output format: one line per open finding with the severity padded to eight characters and the component name. Error handling: malformed JSON raises a parser error. Security considerations: the data is invented and no network calls are made. Limitations: severity labels alone do not measure risk, and the script does not check whether a fix exists. Testing method: add a synthetic critical finding and confirm that it appears first. Code validation status: NOT_TESTED.

## Operational considerations

Vulnerability management is a flow of work, not a scan. Findings arrive from scanners, vendors, researchers, and internal tests. They need a single register with an owner, a priority, a due date, and a status. Without a register, findings sit in email and disappear.

Priority should reflect context. A high-severity flaw in a library that is not reachable from the payment flow is less urgent than a medium-severity flaw in the checkout handler. Document the reasoning. An assessor may ask why a finding was deferred, and a reasoned answer is acceptable.

Patch windows should be predictable. Routine updates follow a schedule. High-risk issues use an expedited path. The expedited path should still include testing, because a rushed patch can break payment processing. A rollback plan reduces the risk of an urgent change.

## Secure development lifecycle stages

A development lifecycle gives security a place at each stage. During planning, the team identifies which data the feature will handle and what trust boundaries it crosses. During design, the team decides how authentication, authorization, and data protection will work. During implementation, developers follow coding standards and use reviewed libraries. During verification, automated tests and manual review look for flaws. During release, an approved deployment moves the change to production. During operation, monitoring and vulnerability intake feed new information back to the team.

Each stage produces an artifact. Planning produces a short security note. Design produces a review record. Implementation produces reviewed code. Verification produces test results. Release produces a deployment record. Operation produces monitoring and vulnerability records. These artifacts are the evidence an assessor examines. A team that produces none of them cannot show that security was considered.

Training supports the lifecycle. Developers need to understand the mistakes that lead to common flaws. Training should be relevant to the languages and frameworks in use. A generic annual presentation is less useful than short sessions tied to real findings from the team's own code. Record attendance and dates.

Segregation of duties prevents a single person from carrying a change from idea to production without review. A developer writes code, another person reviews it, an automated pipeline tests it, and a controlled process deploys it. In a small team, the same person may hold several roles, but the review step should still exist. A documented exception with a compensating check is better than no review.

## Questions readers often ask

Does this requirement apply to purchased software? Yes, through inventory, patching, and secure configuration. The vendor may own the code, but the organization owns the environment and the update process.

Can developers access production? Only where there is a documented, controlled need. Broad developer access to production is a common finding. Use a separate deployment identity and log the activity.

Is synthetic test data required? Real account data should not be used outside the protected environment. Synthetic data avoids creating new stores of sensitive information. The practice is reinforced by Requirement 3.

What is a payment page script inventory? A list of scripts that are permitted to execute on the page where a customer enters payment data. It supports detection of unauthorized changes. The exact expectation belongs to the current standard.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The development practices described are examples of current engineering. The current standard and program rules decide exact expectations and dates.

Secure development has a cost. Review, testing, and scanning slow delivery. The right response is to automate routine checks and reserve human review for changes that matter. A process that is too heavy will be bypassed. A process that is too light will miss flaws. The balance depends on the application and should be reviewed as the team changes.

The vulnerability example is synthetic. Severity ordering is a simplification of real prioritization, which also considers exposure and business context. The script is not a vulnerability scanner. Payment page script control is described conceptually; the exact expectations and dates in the standard must be read directly. A note cannot replace the current document or the advice of the managing payment brand.

## A short case study

A fictional retailer adds a new field to its checkout form. A developer implements the field and writes a test that submits a valid value. A reviewer notices that the value is written to the application log for debugging. The developer changes the logging call to emit a masked value and adds a negative test that asserts the full value never appears in the log output. The build pipeline runs the test and the dependency scan. A dependency used by the form has a known high-severity issue. The pipeline blocks the deployment until the dependency is updated.

Five minutes later, an approved deployment moves the change to production. The deployment record links the request, the review, the test result, the dependency scan, and the approval. At the next assessment, the assessor samples this change. The entire chain is available without a meeting.

Six months later, a script appears on the payment page through a tag manager. The script inventory detects it. The team removes the tag and updates the monitoring rule. The event is recorded as a change with a security review. The case shows that secure development and production monitoring are one system, not two separate programs.

## Where the process breaks

Development processes usually fail in predictable places. Review is skipped when a deadline is tight. Tests are added after the code rather than with it. Dependency scans are run but results are not owned. Deployment uses a shared account so that attribution is lost. Emergency changes bypass the pipeline and are never reconciled. Each break leaves a trace. A regular audit of recent changes finds them before an assessor does.

The remedy is to reduce the cost of the secure path. A pipeline that runs checks automatically makes review easier. A template for the security note makes planning faster. A shared account should be replaced by a controlled break-glass procedure with logging and later review. A process that is easy to follow is followed.

## Documentation that supports the lifecycle

Keep the development artifacts where the team can find them. A security note written during planning should be linked to the ticket. A review record should be linked to the code change. A build result should be linked to the release. These links create a chain that an assessor can follow in minutes. Without them, the same information must be reconstructed from memory.

A small team can use a lightweight set of templates. One page for the security note, one checklist for review, and one record for each release are enough. The templates should ask for the data handled, the trust boundary crossed, the tests run, and the approval given. Filling them becomes routine after a few releases.

## Related requirements and notes

Requirement 2 configures the systems that run the software. Requirement 5 protects endpoints from malware. Requirement 11 tests security. See also [[27-Secure-Software-Development-PCI]] and [[26-Vulnerability-Management-PCI]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [PCI Secure Software](https://www.pcisecuritystandards.org/standards/secure-software/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
