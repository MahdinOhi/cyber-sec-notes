---
title: Cloud Penetration Testing
aliases:
  - Cloud Pen Test
  - Cloud Security Assessment
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Cloud Penetration Testing

> [!info]+ Key idea
>
> Cloud penetration testing assesses cloud identities, configurations, workloads, and services under a shared responsibility model. Provider rules and identity permissions shape every action, so authorization includes both the client and the cloud provider.

> [!warning]+ Authorization boundary
>
> Cloud testing needs written permission from the account owner and must follow the provider's acceptable use policy. Some providers require advance notification for testing. Never test a tenant you do not own. Use a dedicated lab subscription or account.

---

## 1. Definition and scope

Cloud penetration testing evaluates systems hosted with a cloud service provider (a company that delivers computing resources over the internet). Examples include Amazon Web Services, Microsoft Azure, and Google Cloud.

A typical engagement covers:

- Identity and access management policies.
- Storage permissions and exposure.
- Compute workloads such as virtual machines and containers.
- Network configuration such as security groups and virtual private clouds.
- Secrets and key management.
- Logging and monitoring.
- Infrastructure as code templates.

The main difference from traditional testing is the shared responsibility model. The provider secures the underlying infrastructure. The customer secures what they put in the cloud: identities, data, configurations, and workloads. A tester must know which side owns each control.

> [!note+] Terminology note
>
> A virtual private cloud (VPC) is an isolated network inside a cloud provider. A security group is a virtual firewall attached to a workload. Infrastructure as code (IaC) is text that defines cloud resources, such as a Terraform file.

---

## 2. Why cloud testing exists

Cloud misconfiguration is a leading cause of exposure. A storage bucket can be public by accident. A role can grant broad permissions through a wildcard. A key can be embedded in a public repository.

Cloud testing exists to find these issues before attackers do. It also validates the customer's side of the shared responsibility model. A provider may secure the data center perfectly while the customer leaves an admin console open to the internet.

A third reason is identity complexity. Cloud environments have many identities: users, roles, service accounts, and workload identities. Testing checks whether each has only the permissions it needs.

---

## 3. The cloud testing process

```mermaid
flowchart TD
  A["Written client and provider authorization"] --> B["Define shared responsibility boundary"]
  B --> C["Enumerate identities and policies"]
  C --> D["Review storage and network exposure"]
  D --> E["Inspect workloads and secrets"]
  E --> F["Test permission boundaries safely"]
  F --> G["Review logging and detection"]
  G --> H["Verify and document findings"]
```

The diagram starts with authorization because cloud testing has two layers of permission.

Inputs and outputs:

- Input: a lab account or subscription, scoped credentials, and written rules.
- Inventory output: identities, resources, and policies.
- Finding output: verified misconfigurations with impact.

Dependencies: provider notification, scoped test credentials, and a isolated lab tenant. Decision points include which actions are allowed by the provider and whether an identity test is safe.

---

## 4. Depth level 1: fundamentals

A beginner should understand a policy statement. Cloud policies are often written in JSON. A simplified example:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::lab-bucket/*"
}
```

Objective: allow reading objects in a lab storage bucket. Structure: Effect permits or denies, Action names the operation, Resource names the target. Expected output: an identity with this policy can read objects in that bucket. Interpretation: a wildcard in Action or Resource can broaden access. Limitation: policies combine in complex ways. Security implication: an overly broad policy is a finding.

A safe lab exercise lists resources with a command-line tool:

```bash
# Purpose: list storage buckets in an authorized lab cloud account.
# Authorization: lab account only, credentials are test credentials.
aws s3api list-buckets
```

Expected output: a JSON list of bucket names. Interpretation: each bucket needs a permission review. Common errors: expired credentials or wrong region. Defensive relevance: cloud audit logs record the call.

---

## 5. Depth level 2: core theory

Cloud testing rests on several ideas.

Shared responsibility. The provider owns physical security and the base platform. The customer owns identities, data, configuration, and workloads. A finding must be assigned to the correct owner.

Identity as the perimeter. In cloud, network boundaries matter less than identities. A role with broad permissions can reach many resources from anywhere. Testing focuses on permission paths.

Least privilege. Every identity should have only the permissions it needs. A wildcard or an unused permission is a gap.

Exposure versus access. A public storage bucket is exposed. Whether data is sensitive depends on what it holds. A tester verifies exposure safely without extracting real data.

Infrastructure as code. Templates define resources. A flawed template replicates the flaw everywhere. Reviewing templates catches issues before deployment.

---

## 6. Depth level 3: technical internals

Several internals matter.

Policy evaluation. Cloud systems combine multiple policies. An explicit deny overrides an allow. A tester reads attached policies, inherited policies, and resource-based policies to understand effective access.

Trust relationships. A role may trust another identity or service. A misconfigured trust policy lets an unexpected principal assume the role. A tester reads the trust document.

Service endpoints and metadata. Cloud workloads can query an instance metadata service to obtain temporary credentials for their role. If an application is vulnerable to server-side request forgery (SSRF), an attacker may reach this service. See [[Web-Application-Penetration-Testing]].

Containers and orchestration. Container platforms may run with excessive privileges. A tester reviews the workload configuration, not just the image. See Module 07 for container privilege boundaries.

Logging. Cloud audit logs record management actions. A tester checks whether logging is enabled and whether alerts exist for risky actions. A missing log is a detection finding.

Provider rules. Each provider defines which tests are allowed. Some prohibit port scanning of provider-managed addresses. The tester reads these rules before acting.

---

## 7. Depth level 4: practical implementation in a lab

Use a dedicated lab account with no real data.

Step 1, inventory identities:

```bash
# Purpose: list IAM users in the authorized lab account.
aws iam list-users
```

Expected output: JSON list of users. Interpretation: each user needs a permission review. Limitation: this does not show roles. Defensive relevance: audit logs record the call.

Step 2, review a storage bucket for public exposure. Attempt a read from an unauthenticated context in the lab:

```bash
# Purpose: verify whether a lab bucket allows anonymous reads.
# LAB ONLY: the bucket contains a harmless test object.
curl -s -i https://lab-bucket.example.invalid/test-object.txt
```

Expected output: either a 200 response with the test object or an access denied response. Interpretation: a 200 confirms public exposure. Common errors: a fake domain will not resolve, so use your own lab endpoint. Limitation: one object does not prove all objects are public. Defensive relevance: block public access settings should be enabled.

Step 3, review an identity policy for wildcards. Record the exact policy text and explain the potential reach.

Step 4, verify logging is enabled and write findings mapped to the shared responsibility boundary. State clearly which actions were performed in the lab.

> [!important]+ Illustrative endpoints
>
> The domain above is a placeholder. Use your own lab resources. Do not call real cloud endpoints. Mark illustrative examples honestly.

---

## 8. Depth level 5: advanced practice

At an advanced level, cloud testing uses automated scanners that check configuration against benchmarks such as the Center for Internet Security (CIS) Benchmarks. A tester interprets the results and verifies important findings.

Attack path analysis maps identities to resources. A tester asks: if this role were compromised, what could it reach? The answer may include storage, databases, and other accounts through trust relationships.

Multi-cloud and hybrid environments add complexity. Identities may be federated across providers and on-premises systems. A tester maps these bridges.

Incident readiness is part of the test. The tester checks whether the client can detect and respond to suspicious cloud actions. This connects to [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Reporting assigns each finding to the responsible party. A provider-side issue is reported to the provider through proper channels. A customer-side issue is reported to the client with a fix. CVSS version 4.0 can be used, with environmental metrics reflecting cloud context.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing without provider notification when required.
- Ignoring the shared responsibility boundary.
- Extracting real data during a test.
- Assuming a missing alert means no logging exists.
- Reporting a wildcard without explaining its reach.
- Scanning provider-managed addresses in violation of policy.

Decision points:

- Which account or subscription is in scope?
- Which provider actions are allowed?
- Is an identity test safe in the lab?
- Which benchmark applies?

Completion criteria for this note:

1. Explain shared responsibility.
2. Describe how a policy statement works.
3. Name three cloud finding categories.
4. Run a safe lab inventory and interpret the result.

---

## 10. Connection to Module 01

This note is the cloud target view from [[Types-of-Penetration-Testing]]. It relates to [[Internal-vs-External-Penetration-Testing]], [[API-Penetration-Testing]], [[Web-Application-Penetration-Testing]], and [[Threat-Modeling-for-Penetration-Testers]]. Provider rules connect to [[Professional-Ethics-and-Legal-Responsibilities]].

---

## References

- [Cloud Security Alliance Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix/) — Cloud Security Alliance. Accessed 2026-11-26.
- [NIST Cloud Computing Security Reference Architecture](https://csrc.nist.gov/pubs/sp/800/146/final) — NIST. Accessed 2026-11-26.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-26.
- [AWS Penetration Testing Policy](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Azure Penetration Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
