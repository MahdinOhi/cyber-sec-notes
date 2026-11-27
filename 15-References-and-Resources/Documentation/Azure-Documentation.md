---
title: Azure Documentation
module: References and Resources
category: Cloud Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - azure
  - cloud
  - microsoft
url: https://learn.microsoft.com/en-us/azure/
related_modules:
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Azure Documentation

> [!info]+ Key idea
>
> Azure documentation lives on Microsoft Learn and covers services, REST APIs, command references, architecture guidance, and security baselines. This note explains how to navigate it and which pages support identity and network security study.

> [!note+] Portal relationship
>
> Azure documentation is part of Microsoft Learn. `[[Microsoft-Learn-Documentation]]` explains the portal structure. This note focuses on the Azure security and identity material inside it.

## Introduction

Microsoft Azure is a cloud provider with a large service catalogue. Its documentation at `learn.microsoft.com/en-us/azure/` was fetched successfully on 2026-11-27. The site includes conceptual overviews, quickstarts, tutorials, how-to guides, reference material, and architecture guidance.

For cybersecurity study, the most important areas are Microsoft Entra ID for identity, role-based access control for authorization, virtual networks for isolation, Azure Monitor and Microsoft Sentinel for logging and detection, and Key Vault for secrets. The documentation also includes security baselines and the Azure Well-Architected Framework.

A learner should not try to read the whole catalogue. Start with the identity documentation and one network service. Then follow a specific question into the reference pages.

## Reference record

| Field | Value |
|---|---|
| Official organization | Microsoft |
| Documentation name | Azure documentation on Microsoft Learn |
| Official URL | https://learn.microsoft.com/en-us/azure/ |
| Purpose | Document Azure services, identity, networking, security, APIs, and architecture |
| Main sections | Services, identity, networking, security, monitoring, architecture center, reference, training |
| Important technical topics | Microsoft Entra ID, RBAC, virtual networks, Key Vault, Sentinel, policy, security baseline |
| Version information | Service pages carry product and applicability information; API references list stable and preview versions |
| Target audience | Cloud engineers, identity administrators, security analysts, developers |
| Recommended starting point | Microsoft Entra ID concepts, then role-based access control |
| Related vault modules | `03-Network-Security`, `06-Operating-System-Security`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Very large site; some services require paid subscriptions; preview features change |
| Last verified | 2026-11-27 |

## Main sections

### Services

Each Azure service has a documentation hub. The hub contains an overview, quickstarts, tutorials, how-to guides, and a reference section. A learner should begin with the overview, because it states what the service does and what it does not do.

### Identity

Microsoft Entra ID documentation covers users, groups, applications, roles, and conditional access. Conditional access evaluates sign-in signals and applies controls. The documentation explains the evaluation order and the available controls.

This is the most important area for `11-Identity-and-Access-Management`. A learner should read concepts before procedures, because the vocabulary is specific.

### Networking

Virtual network documentation explains subnets, network security groups, routing, and private endpoints. A learner in `03-Network-Security` can compare these constructs with traditional network controls. The documentation states which rules are stateful and which direction they apply.

### Security, monitoring, and compliance

Azure security documentation covers Defender services, Key Vault, policy, and security baselines. Azure Monitor collects logs and metrics. Microsoft Sentinel provides security information and event management functions. The documentation describes data sources and retention.

### Reference and APIs

REST API references define endpoints, parameters, and responses. CLI and PowerShell references document command syntax. A learner uses these pages for exact fields after understanding the concept.

### Architecture Center and Well-Architected Framework

The Architecture Center provides reference architectures and design guidance. The Well-Architected Framework organizes decisions into pillars. The security pillar is useful for structured review.

## Important technical topics

### Microsoft Entra ID and conditional access

Entra ID is the identity service. A tenant is the container for identities and applications. A principal is an identity that can be assigned access. Conditional access policies use signals such as user, location, and device state to decide whether to allow a sign-in and what controls to require.

The documentation places strong emphasis on policy evaluation. A learner should read that section before creating a policy in a lab tenant. A mistake can lock out an account.

### Role-based access control

Azure role-based access control assigns roles at a scope. A role is a set of permissions. A scope can be a subscription, a resource group, or a resource. The documentation explains inheritance and evaluation. The lab habit is to assign the narrowest role at the narrowest scope.

### Network security groups

A network security group contains rules that allow or deny traffic. The documentation explains rule priority and default rules. A learner can build a small virtual network in a lab and test a rule with a virtual machine.

### Key Vault and secrets

Key Vault stores secrets, keys, and certificates. The documentation explains access policies and role assignments. A learner must not place a real credential in a template or a repository. Use synthetic values in labs.

```azurecli
az keyvault secret set --vault-name "lab-vault" --name "synthetic-name" --value "synthetic-value"
```

This command uses synthetic values and is intended only for a dedicated lab subscription. It requires the Azure CLI and authenticated access. No output is fabricated because it depends on your environment. The purpose is to show the documented command shape, not to recommend a production design.

### Logging and detection

Azure Monitor and Microsoft Sentinel documentation explains where logs are stored and how queries are written. A learner in forensics should know which log category records an identity decision and which records a resource change.

## Navigating the documentation

The following diagram shows the route from a question to a verified detail.

```mermaid
flowchart TD
  A["Azure security question"] --> B["Open the Azure documentation hub"]
  B --> C["Choose identity or network or logging"]
  C --> D["Read the concept page"]
  D --> E{"Need exact fields"}
  E -->|No| F["Test in a lab subscription"]
  E -->|Yes| G["Open the API or CLI reference"]
  G --> F
  F --> H["Verify with a read-only view"]
  H --> I["Record service and date"]
```

The diagram separates concepts from references. Reading an API reference before the concept usually produces confusion. The verification step uses a read-only view where possible.

A practical sequence for identity study looks like this. Open the Azure documentation. Find the Microsoft Entra section. Read the conditional access overview. Open the policy evaluation page. In a lab tenant, create a simple policy with a synthetic test account. Record the result.

```text
https://learn.microsoft.com/en-us/azure/
https://learn.microsoft.com/en-us/azure/active-directory/
https://learn.microsoft.com/en-us/azure/architecture/framework/
```

A product rename may redirect the second address. Record the final address when it does.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Azure documentation home | Service directory | Starting a search |
| Microsoft Entra documentation | Identity concepts and policy reference | Identity study |
| RBAC documentation | Roles and scope | Access control labs |
| Virtual network documentation | Network constructs | Network security labs |
| Key Vault documentation | Secret and key handling | Data protection |
| Monitor and Sentinel documentation | Logs and detection | Detection engineering |
| Architecture Center | Reference designs | Program design |
| CLI and REST reference | Exact syntax | Automation |

> [!warning]+ Dedicated lab only
>
> Use a dedicated subscription or tenant for labs. Do not apply conditional access policies to a tenant with real users. Keep all identifiers synthetic.

## Practical example

A learner wants to confirm how a role assignment at a resource group affects a child resource. Read the RBAC documentation on scope inheritance. Create a test resource group in a lab subscription. Assign a narrow role. Check access on a child resource. Record the result.

```text
1. Read the RBAC scope documentation
2. Create a synthetic resource group
3. Assign a narrow role
4. Check access on a child resource
5. Remove the test resources
```

No output is fabricated. The result depends on your environment. The documentation supplies the rule; the lab supplies the evidence.

## Target audience and prerequisites

Azure documentation suits cloud engineers, identity administrators, and developers. Security learners should know basic cloud concepts and identity vocabulary before reading conditional access material.

## Reliability and limitations

Microsoft Learn is the primary source for Azure. It changes frequently. Record the service, page title, and date. Preview features may change or be withdrawn. Check the applicability statement on each page.

Some exercises require a paid subscription. Read prerequisites before planning a lab. A learner without a subscription can still study the concepts and reference pages.

## Recommended starting point

Read the Microsoft Entra concepts and then the RBAC documentation. Create one narrow role assignment in a lab subscription and verify it. Then read the logging documentation to see where that change is recorded. That path connects identity, authorization, and detection.

For governance study, continue with the Well-Architected security pillar. For network study, read the virtual network and network security group pages.

## Related vault notes

- [[AWS-Documentation]] — another cloud provider documentation set.
- [[Microsoft-Learn-Documentation]] — the portal that hosts Azure documentation.
- [[Google-Cloud-Documentation]] — a third provider source for comparison.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `11-Identity-and-Access-Management/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is Azure documentation the same as Microsoft Learn? It is a section of Microsoft Learn. The portal note explains the wider structure.

Where is conditional access documented? In the Microsoft Entra section. Search for the concept first, then the policy reference.

Do I need a paid subscription to study? No. The documentation is free. Some labs require resources that may have a cost. Check the pricing page before deploying.

## Common mistakes

The first mistake is assigning a broad role at a wide scope. A role at subscription level affects every resource in it. The RBAC documentation explains inheritance. A learner should assign the narrowest role at the narrowest scope.

The second mistake is applying a conditional access policy to a tenant with real users. A mistake can lock out accounts. Use a dedicated lab tenant and a synthetic test account. Read the policy evaluation page before creating anything.

The third mistake is ignoring preview status. A preview feature can change or be withdrawn. Check the applicability statement on each page. A lab exercise that must be repeatable should avoid preview features when possible.

The fourth mistake is leaving lab resources in place. A forgotten resource group can persist. Remove test resources when the exercise ends and keep a short inventory.

## Practice plan

A learner can use a small weekly cycle. Read one Azure overview. Open the matching reference page. Apply one setting in a lab subscription. Verify with a read-only view. Record the service and the date.

For identity study, use this order. Read the Microsoft Entra concepts. Read conditional access evaluation. Create one narrow role assignment. Check where the change appears in the logs. This path connects identity, authorization, and detection.

For network study, build one virtual network with a subnet and a network security group. Apply one rule and test it. Compare the result with the documented evaluation order.

For data protection, read the Key Vault documentation and create a synthetic secret. Confirm who can read it. Then read the monitor documentation to see how access is recorded.

Compare the same task in `[[AWS-Documentation]]` and `[[Google-Cloud-Documentation]]`. The concepts transfer, but the names and scopes differ. Comparing them is an effective way to learn cloud security vocabulary.

## Deep dive: the four areas that matter most

### Conditional access evaluation

The Microsoft Entra documentation describes how conditional access policies are evaluated. Signals include the user, the application, the location, and the device state. Controls include requiring multifactor authentication or blocking access. The documentation states the order of evaluation and the effect of multiple policies.

A learner should read the evaluation page before creating a policy. A policy that blocks access can affect every user in a tenant. Use a dedicated lab tenant and a synthetic test account. Record the exact policy you create.

### Role-based access control scope

Azure role assignments have a scope. A scope may be a subscription, a resource group, or a single resource. Permissions inherit downward. The documentation explains this with examples. A learner should assign a narrow role at the narrowest scope and verify the result on a child resource.

The exercise teaches a transferable principle. The same idea appears in `[[AWS-Documentation]]` and `[[Google-Cloud-Documentation]]` under different names. Comparing them helps a learner understand authorization independently of a vendor.

### Logging and detection

Azure Monitor collects logs and metrics. Microsoft Sentinel adds security analysis. The documentation describes data sources, retention, and queries. A learner should identify which log records an identity decision and which records a resource change.

Pair this with `[[MITRE-Documentation]]` when mapping detection coverage. The log source tells you what you can observe. ATT&CK tells you what behaviour you might want to observe.

### Preview features

Azure marks some features as preview. A preview can change or be withdrawn. The documentation states the status on each page. A learner should avoid preview features in exercises that must be repeatable. If a preview is required, record the date and the exact page.

Keep lab resources in a dedicated subscription. Remove them at the end. A forgotten resource can persist and affect later exercises.

## Verification record

The Azure documentation root was reached on 2026-11-27. It lives on Microsoft Learn, and the broader portal is described in `[[Microsoft-Learn-Documentation]]`. No service version is asserted in this note because Azure documents each service independently.

Verification here means the official address was reached. It does not mean every service page was rechecked. A learner who needs exact behaviour should open the relevant page and record the date.

Preview status changes often. A feature that is preview today may become stable or be withdrawn. The documentation states the status on each page. A learner should record the status beside any claim about a preview feature.

Pricing and licence requirements are not recorded in this note. They change and must be checked on the official pages. This vault states the limitation rather than storing a value that would become inaccurate.

## Scope and limitations

The documentation describes Azure services. It does not choose an architecture for the reader. A service page states capabilities and limits. The decision about which service to use remains with the learner and depends on the lab goal.

Tenant permissions matter. A learner may be unable to read a configuration or create a policy because the assigned role lacks permission. The error is not a documentation error. Read the required permissions on the page before starting an exercise.

Some settings take time to apply. A learner who changes a policy and immediately tests it may see the old behaviour. The documentation states where propagation delays can occur. Record the time of the change and the time of the test.

The documentation changes often. Record the service name, the page title, and the date. When a detail matters, verify it again before writing it into a report.

Community answers are leads, not authority. Confirm behaviour on a product page. `[[Microsoft-Learn-Documentation]]` explains the wider portal structure and its separation of training from reference material.

## References

- [Azure documentation](https://learn.microsoft.com/en-us/azure/) — Microsoft. Accessed 2026-11-27.
