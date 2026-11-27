---
title: AWS Documentation
module: References and Resources
category: Cloud Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - aws
  - cloud
  - iam
url: https://docs.aws.amazon.com/
related_modules:
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# AWS Documentation

> [!info]+ Key idea
>
> Amazon Web Services publishes documentation for every service, API, command, and security feature. This note explains how to navigate that large set and which pages support identity, network, and logging study.

> [!important+] Shared responsibility
>
> AWS secures the cloud infrastructure. The customer secures what they put into it. The documentation states this model and then documents both sides. A learner must know which side a page describes.

## Introduction

Amazon Web Services (AWS) is a cloud provider with many services. Each service has its own documentation set, API reference, and user guide. The main documentation portal at `docs.aws.amazon.com` was fetched successfully on 2026-11-27. The security documentation landing page was also reached.

The size of the site is the main challenge. A learner who searches broadly may find a pricing page, a tutorial, an API reference, and a re:Post answer for the same term. This note gives a navigation order that puts official service documentation first.

For cybersecurity study, the central topics are Identity and Access Management (IAM), virtual private clouds, logging with CloudTrail, encryption with Key Management Service, and the Well-Architected Framework. These appear across many notes in this vault.

## Reference record

| Field | Value |
|---|---|
| Official organization | Amazon Web Services |
| Documentation name | AWS Documentation |
| Official URL | https://docs.aws.amazon.com/ |
| Purpose | Document services, APIs, CLI, SDKs, security features, and architecture guidance |
| Main sections | Service user guides, API references, CLI reference, SDK guides, security documentation, Well-Architected Framework |
| Important technical topics | IAM, VPC, CloudTrail, KMS, S3, EC2, encryption, logging, network security |
| Version information | Documentation is per service and region; API references list current operations and versions |
| Target audience | Cloud engineers, security engineers, developers, governance staff |
| Recommended starting point | IAM user guide, then the security documentation landing page |
| Related vault modules | `03-Network-Security`, `06-Operating-System-Security`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Very large site; some guidance assumes paid resources; region differences matter |
| Last verified | 2026-11-27 |

## Main sections

### Service documentation

Each service has a landing page with a user guide and an API reference. The user guide explains concepts and procedures. The API reference defines operations, parameters, and responses. A learner should read the user guide first and use the API reference for exact fields.

### Security documentation

The AWS security documentation portal collects guidance on identity, infrastructure protection, data protection, detection, and incident response. It also describes the shared responsibility model. This is the best single entry point for a security learner.

### IAM documentation

The IAM user guide documents users, roles, policies, and permissions boundaries. It explains how a request is evaluated. This is the most important service documentation for security work. A learner can create a test role in a free-tier or lab account and check what it allows.

### CLI and SDK reference

The AWS Command Line Interface reference documents commands and options. SDK guides document language-specific libraries. A learner should use synthetic identifiers in all examples and avoid storing credentials in files committed to version control.

### Well-Architected Framework

The Well-Architected Framework organizes design guidance into pillars. The security pillar covers identity, detection, infrastructure protection, data protection, and incident response. It is a high-level companion to the detailed service pages.

### re:Post

AWS re:Post is a community question and answer service. Answers are useful as leads but are not official documentation. Confirm behaviour on a service page.

## Important technical topics

### Identity and access management

IAM controls who can do what in an AWS account. The documentation defines principals, policies, roles, and permissions. A policy is a statement that allows or denies actions on resources. The guide explains evaluation logic, including the rule that an explicit deny overrides an allow.

The lab habit is simple. Create a role with the narrowest policy that permits a task. Attach it to a test resource. Attempt an action outside the policy and confirm it fails. Record the policy and the result.

### Virtual private cloud

A virtual private cloud (VPC) is an isolated network in the AWS cloud. The documentation explains subnets, route tables, internet gateways, security groups, and network access control lists. A learner in `03-Network-Security` should compare security groups with host firewalls and network access control lists with network boundaries.

### Logging and detection

CloudTrail records API activity. CloudWatch handles logs and metrics. The documentation describes what each service records and how to retrieve it. A learner in forensics should know which service holds evidence of a control plane action.

### Encryption and key management

The Key Management Service documentation explains keys, policies, and use in other services. S3 documentation explains encryption at rest and in transit. Pair these pages with `[[OpenSSL-Documentation]]` for certificate concepts and `04-Cryptography` for algorithm concepts.

### Well-Architected security pillar

The pillar gives a structured review method. It is not a certification. Use it to organize a study review, then open the relevant service page for details.

## Navigating the documentation

The following diagram shows how to reach a verified answer.

```mermaid
flowchart TD
  A["Security question"] --> B["Open the security documentation portal"]
  B --> C["Identify the service"]
  C --> D["Open the service user guide"]
  D --> E{"Need exact fields"}
  E -->|No| F["Apply in a lab account"]
  E -->|Yes| G["Open the API reference"]
  G --> F
  F --> H["Verify with a read-only call"]
  H --> I["Record service and region"]
```

The final verification step uses a read-only call where possible. A learner should avoid changing resources unnecessarily. The region matters because behaviour and availability differ.

A practical sequence for IAM study looks like this. Open the security documentation portal. Open the IAM user guide. Read the page on policies. Create a test policy in a lab account. Attach it to a test role. Attempt one allowed and one denied action. Record the result.

```text
https://docs.aws.amazon.com/
https://docs.aws.amazon.com/security/
https://docs.aws.amazon.com/iam/latest/UserGuide/
```

The third address is a version-style documentation path used by AWS. If it redirects, record the final address.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Documentation home | Service directory | Starting a task |
| Security documentation | Shared responsibility and security guidance | Security study entry point |
| IAM user guide | Users, roles, policies | Identity and access labs |
| VPC user guide | Network constructs | Network security labs |
| CloudTrail user guide | API activity records | Detection and forensics |
| KMS user guide | Keys and encryption | Data protection |
| CLI reference | Command syntax | Automation |
| Well-Architected security pillar | Structured review | Program design |

> [!warning]+ Lab hygiene
>
> Use a dedicated lab account. Do not attach broad policies to test roles. Remove resources when the exercise ends. Never commit credentials to a repository.

## Practical example

A learner wants to confirm that a policy denies an action. Read the IAM policy evaluation page. Create a test role with a narrow policy in a lab account. Attempt an action outside the policy using a read-only call where possible. Record the observed result. No command output is fabricated because it depends on your account.

```text
1. Read the IAM policy evaluation page
2. Create a narrow test policy
3. Attach it to a test role
4. Attempt one allowed and one denied action
5. Record the results and remove the test resources
```

The documentation supplies the rule. The lab supplies the evidence. Cleanup prevents leftover resources.

## Target audience and prerequisites

The site suits cloud engineers and developers. Security learners should know basic networking and identity concepts before reading IAM and VPC pages. The vault modules in `03-Network-Security` and `11-Identity-and-Access-Management` provide that foundation.

## Reliability and limitations

AWS documentation is a primary source for AWS products. It changes often, and services are added or renamed. Record the service, page title, region, and date in your notes.

Some guidance assumes paid resources. A learner using a free tier may not reproduce every step. Read prerequisites before planning an exercise. Community answers on re:Post are not official. Confirm them on a service page.

## Recommended starting point

Open the security documentation portal and read the shared responsibility description. Then open the IAM user guide and read the policy section. Create one narrow test role in a lab account and verify its limits. That exercise teaches both the model and the mechanism.

For governance study, move to the Well-Architected security pillar. For detection study, read the CloudTrail user guide.

## Related vault notes

- [[Azure-Documentation]] — the equivalent provider documentation set.
- [[Google-Cloud-Documentation]] — another cloud provider source.
- [[Kubernetes-Documentation]] — orchestration offered as a managed service by AWS.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `11-Identity-and-Access-Management/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Are re:Post answers official? No. They are community contributions. Use a service documentation page as the authority.

Which IAM page should I read first? Start with the policy evaluation logic. It explains why an action is allowed or denied.

Does the documentation include pricing? Some pages do, but pricing changes. Check the official pricing page for current values. This vault does not record prices.

## Common mistakes

The first mistake is attaching a broad policy to a test role. An administrator policy in a lab teaches the wrong habit and creates risk if the account is shared. Start with a narrow policy and test its limits. The IAM guide explains evaluation logic.

The second mistake is reading a community answer as official guidance. re:Post answers are useful leads. Confirm behaviour on a service documentation page before writing it into a vault note.

The third mistake is ignoring region differences. A service or feature may not be available in every region. The documentation states availability. A learner should record the region used in a lab.

The fourth mistake is leaving lab resources running. A forgotten resource can persist and incur cost. Remove test roles, instances, and buckets when the exercise ends. Keep an inventory of what you created.

## Practice plan

A useful routine connects one document to one verified action. Read the security documentation overview. Open one service user guide. Read the concept page. Apply one narrow setting in a lab account. Verify with a read-only call. Record the service, region, and date.

For identity study, use this order. Start with policy evaluation logic. Move to roles and trust relationships. Then test a narrow role. Finish by reading the CloudTrail documentation to see where the change was recorded. This path links identity, authorization, and detection.

For network study, build one virtual network with a subnet and a security group. Apply one rule and test it from a lab instance. Compare the result with the documented rule evaluation order.

For governance study, read the Well-Architected security pillar and map each recommendation to a service page. This turns high-level guidance into something you can verify.

## Deep dive: the four areas that matter most

### Policy evaluation

The IAM guide explains how a request is evaluated. A principal makes a request against a resource. Policies may allow or deny the action. An explicit deny overrides any allow. The documentation gives the evaluation order in detail. A learner should read it before writing a policy.

A useful lab exercise uses two policies with conflicting statements. The learner predicts the result, then verifies it. This makes the evaluation rule concrete and prevents the common assumption that policies simply add permissions.

### Virtual private cloud constructs

The VPC guide describes subnets, route tables, internet gateways, security groups, and network access control lists. Security groups are stateful and attach to resources. Network access control lists are stateless and attach to subnets. The documentation states this distinction clearly.

A learner can build one small network with a public and a private subnet. Apply one rule in each control type and test the difference. Record the result. This exercise connects the documentation to observable behaviour.

### CloudTrail as evidence

CloudTrail records API activity. The user guide explains which events are recorded and where they are stored. A learner in forensics should know that this is control plane evidence. It answers who called an API and when. It does not record every packet or every application action.

Pair the CloudTrail documentation with `[[Wireshark-Documentation]]` for network evidence and `[[NIST-Publications]]` for incident response vocabulary.

### Lab cost and discipline

AWS labs can create real costs. The documentation states which resources may have charges. A learner should use a dedicated account, create only what the exercise needs, and remove resources at the end. Keep a short inventory of created resources.

Do not attach broad policies to test roles. A narrow role is both safer and more instructive. When the exercise ends, delete the role. These habits matter more than any single command.

## Verification record

The documentation portal and the security documentation landing page were both reached on 2026-11-27. Those two addresses are recorded in the references. No specific service version is asserted because AWS documents services independently.

Verification here means the official addresses were reached. It does not mean every service guide was rechecked. A learner who needs exact behaviour should open the relevant service page and record the date.

Region differences are not captured in this note. A service may behave differently or be unavailable in a given region. The documentation states availability. A learner should record the region with every lab observation.

Pricing is not recorded in this note. Prices change and must be checked on the official pricing page. This vault does not store prices that would become inaccurate.

## Scope and limitations

The documentation describes AWS services. It does not decide which architecture is right for a learner's lab. A service page explains capabilities and limits. The design choice remains with the reader.

Account permissions matter. A learner may be unable to reproduce a step because the IAM role lacks permission. The error is not a documentation error. Read the required permissions listed on the service page before attempting a lab exercise.

Some services span several regions. A resource created in one region is not visible in another. Record the region with every observation. This simple habit prevents many false conclusions.

The documentation changes often. A page read today may be revised tomorrow. Record the service name, the page title, and the date in your notes. When a detail matters, verify it again before using it in a report.

Community answers are useful leads but are not official. Confirm behaviour on a service page. This distinction is part of the source quality framework used across this vault.

## References

- [AWS Documentation](https://docs.aws.amazon.com/) — Amazon Web Services. Accessed 2026-11-27.
- [AWS Security Documentation](https://docs.aws.amazon.com/security/) — Amazon Web Services. Accessed 2026-11-27.
