---
title: Kubernetes Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - kubernetes
  - orchestration
  - cloud-native
url: https://kubernetes.io/docs/
related_modules:
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Kubernetes Documentation

> [!info]+ Key idea
>
> The official Kubernetes documentation explains container orchestration, cluster architecture, workload objects, networking, security, and administration. This note shows how to navigate it and which pages support security study.

> [!note]+ Observed redirect
>
> The documentation root `https://kubernetes.io/docs/` redirected to `https://kubernetes.io/docs/home/` when fetched on 2026-11-27. Both addresses are official. Record the final address when you cite a page.

## Introduction

Kubernetes is an open-source platform for running containerized applications across a cluster of machines. It schedules workloads, manages their lifecycle, and provides networking and storage abstractions. The documentation is published by the Kubernetes project at `kubernetes.io/docs`.

The site is large and organized by intent. Concepts explain how the system works. Tasks explain how to perform an operation. Tutorials walk through a complete exercise. Reference pages define API objects and commands. This structure is useful because a learner can choose depth by choosing section.

For cybersecurity study, the important topics are authentication and authorization, service accounts, network policies, secrets, pod security, and audit logging. These are documented across the concepts, tasks, and reference sections.

## Reference record

| Field | Value |
|---|---|
| Official organization | Kubernetes project and Cloud Native Computing Foundation |
| Documentation name | Kubernetes documentation |
| Official URL | https://kubernetes.io/docs/ |
| Purpose | Document cluster concepts, workload objects, administration, and security |
| Main sections | Concepts, Tasks, Tutorials, Reference, contributing, blog and releases |
| Important technical topics | Pods, deployments, services, RBAC, network policy, secrets, admission control, auditing |
| Version information | Documentation is versioned; use the version selector for your cluster version |
| Target audience | Platform engineers, cloud administrators, security engineers, advanced lab builders |
| Recommended starting point | Concepts on cluster architecture, then RBAC and network policy |
| Related vault modules | `03-Network-Security`, `06-Operating-System-Security`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Large site; version drift; a local lab cluster is not the same as a managed production cluster |
| Last verified | 2026-11-27 |

## Main sections

### Concepts

Concept pages explain the design. They cover cluster architecture, pods, workloads, services, storage, security, and scheduling. A learner should start here. Without the concept vocabulary, the task pages are hard to follow.

### Tasks

Task pages explain how to do something. Examples include configuring a service account, applying a network policy, and creating a secret. Tasks assume the concepts are understood.

### Tutorials

Tutorials give a guided end-to-end exercise. They are useful for a learner who wants to build a small cluster application from start to finish.

### Reference

The reference section includes the API reference, the `kubectl` command reference, and API conventions. Use it when you need an exact field name or command flag.

### Blog and releases

Release notes and blog posts explain changes. They matter because Kubernetes moves quickly. A feature documented in one release may not exist in another.

## Important technical topics

### Cluster architecture

A cluster has a control plane and worker nodes. The control plane manages state and scheduling. Worker nodes run pods. The documentation explains each component and its responsibility. A learner who understands the architecture can reason about where security controls belong.

### Pods and workloads

A pod is the smallest deployable unit. It contains one or more containers. Deployments manage replicas of pods. The documentation explains lifecycle and update behaviour. A security learner should understand that a pod is the unit of scheduling and isolation.

### Authentication and authorization

Kubernetes supports several authentication methods and uses role-based access control (RBAC) for authorization. The documentation explains users, service accounts, roles, role bindings, and cluster roles. This connects to `11-Identity-and-Access-Management` and to the identity material in `[[Microsoft-Learn-Documentation]]` and `[[AWS-Documentation]]`.

The safe habit is to grant the narrowest role that allows a task. A learner can test this in a local cluster by creating a service account with a limited role and checking what it can list.

### Network policy

Network policies control traffic between pods. The documentation explains selectors and default behaviour. A learner in `03-Network-Security` should compare a network policy with a traditional firewall rule. Both express allowed traffic, but they operate at different layers.

### Secrets and configuration

Kubernetes objects can hold sensitive values. The documentation explains how secrets are created and mounted, and it states their limits. A learner must not put a real key into a manifest committed to version control. Use synthetic values in every lab.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: lab-secret
type: Opaque
stringData:
  note: synthetic-lab-value
```

This manifest uses a synthetic value and no real credential. Its purpose is to show the object structure. A production design requires stronger protection and a review of who can read the object.

### Auditing and admission

Audit logging records requests to the API server. Admission controllers can reject requests that do not meet policy. The documentation describes both. These topics connect to forensics and governance work.

## Navigating the documentation

The following diagram shows a route from a security question to a documented object.

```mermaid
flowchart TD
  A["Cluster security question"] --> B["Read the relevant concept page"]
  B --> C["Open the task page"]
  C --> D["Check the version selector"]
  D --> E["Read the API reference for exact fields"]
  E --> F["Apply in a local lab"]
  F --> G["Verify with kubectl"]
  G --> H["Record cluster version"]
```

The version selector is placed before the reference step. API fields can change. A manifest copied from another version may be rejected. The final verification step matters because a manifest can be accepted while producing a different result than intended.

A practical sequence for studying RBAC looks like this. Open the concepts section on authorization. Read the RBAC page. Open the task page for a role binding. Check the API reference for the field names. Create a test service account in a local cluster and check what it can list.

```text
https://kubernetes.io/docs/
https://kubernetes.io/docs/concepts/security/
https://kubernetes.io/docs/reference/kubectl/
```

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| Documentation home | Section navigation | Starting a task |
| Cluster architecture concepts | Component responsibilities | Understanding the control plane |
| Security concepts | Authentication and authorization overview | Security study |
| RBAC documentation | Roles and bindings | Least-privilege labs |
| Network policy documentation | Traffic rules between pods | Network security labs |
| Secrets documentation | Sensitive value handling | Configuration work |
| API and `kubectl` reference | Exact fields and commands | Writing manifests |

> [!warning]+ Local lab only
>
> Use a local or dedicated lab cluster. Do not apply experimental security settings to a shared cluster. Keep all values synthetic.

## Practical example

A learner wants to confirm that a service account cannot list secrets in a namespace. Read the RBAC concepts. Create a role that allows listing pods only. Bind it to a test service account. Use `kubectl` in a local cluster to attempt both actions. Record the results.

```text
1. Read the RBAC concepts
2. Create a synthetic role in a local cluster
3. Bind it to a test service account
4. Attempt two list operations
5. Record what succeeded and what failed
```

No command output is fabricated. The result depends on your cluster and version. The documentation supplies the object definitions; the lab supplies the evidence.

## Target audience and prerequisites

Kubernetes documentation suits learners who understand containers and basic networking. A beginner should read `[[Docker-Documentation]]` first. Security learners benefit from prior study in network security and identity.

## Reliability and limitations

The documentation is a primary source maintained by the project. Its limitation is scale and speed. Use the version selector and record the cluster version. Managed providers add their own behaviour, which is documented by AWS, Azure, and Google Cloud in their own notes.

Kubernetes does not secure an application automatically. It provides mechanisms that must be configured correctly. A misconfigured role or an unrestricted network policy can expose a service.

## Recommended starting point

Read the cluster architecture concepts. Then read the security concepts and the RBAC page. Build one small local cluster and create one limited service account. Test what it can and cannot do. Record the version.

For cloud deployments, continue with `[[AWS-Documentation]]`, `[[Azure-Documentation]]`, or `[[Google-Cloud-Documentation]]` depending on the provider.

## Related vault notes

- [[Docker-Documentation]] — the container platform behind Kubernetes workloads.
- [[AWS-Documentation]] — a managed Kubernetes provider.
- [[Linux-Documentation]] — the operating system layer under cluster nodes.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `11-Identity-and-Access-Management/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is Kubernetes a container runtime? No. It orchestrates containers across nodes. The documentation explains the distinction in the architecture concepts.

Where do I find the exact field name? Use the API reference for your version. The task pages often omit fields that are not needed for the example.

Can I use a lab cluster for learning? Yes, if it is local or dedicated. Keep all values synthetic and do not expose the cluster to a public network.

## Common mistakes

The first mistake is applying a manifest from another version without checking fields. API objects change between releases. A field accepted in one version may be rejected in another. Use the version selector and the API reference.

The second mistake is granting a broad role to a service account. A convenient cluster-wide role gives an application far more power than it needs. Create a narrow role at the narrowest scope and test its limits. The RBAC documentation explains how.

The third mistake is assuming network isolation exists by default. Pods can often communicate unless a network policy restricts them. The documentation explains the default behaviour. A learner should read that section before claiming a lab network is isolated.

The fourth mistake is placing a real credential in a manifest. Objects such as secrets hold sensitive values. Use synthetic values in labs and keep manifests out of public repositories.

## Practice plan

A learner should follow a deliberate order. Read the cluster architecture concepts. Read the pod and workload concepts. Then read the security concepts. Build one small local cluster and deploy a synthetic application. Create one limited service account and test what it can list.

For network study, apply one narrow network policy and confirm its effect from a second pod. For detection study, review where audit records are stored and how to retrieve them. Record the cluster version beside every observation.

Compare the managed offerings documented in `[[AWS-Documentation]]`, `[[Azure-Documentation]]`, and `[[Google-Cloud-Documentation]]`. Each provider adds behaviour on top of the upstream project. The upstream documentation explains the common model; the provider documentation explains the implementation.

Clean up lab resources after each exercise. A forgotten cluster or role can persist longer than the lesson.

## Deep dive: the four areas that matter most

### Control plane components

The architecture concepts describe the API server, the scheduler, the controller manager, and the data store. Each component has a narrow responsibility. The API server is the front door. The scheduler decides where pods run. Controllers reconcile desired state with observed state. A learner who understands this division can follow what happens after a manifest is submitted.

The documentation explains that the desired state is stored and continuously reconciled. This is different from running a command once. A learner should think in terms of declared state rather than imperative steps.

### Role-based access control in detail

The RBAC documentation defines roles, cluster roles, role bindings, and cluster role bindings. A role grants permissions within a namespace. A cluster role applies across the cluster. A binding connects a role to a principal. The documentation gives exact examples.

A learner should build a small exercise. Create a service account. Give it a role that allows listing pods in one namespace. Confirm that it cannot list secrets. Record the result and the version. This is the clearest way to understand least privilege in a cluster.

### Network policy in detail

A network policy selects pods and describes allowed traffic. The documentation explains pod selectors, namespace selectors, and port rules. A policy can restrict ingress, egress, or both. A learner should confirm the default behaviour in the cluster, because it depends on the network plugin.

Pair this with `[[Docker-Documentation]]` networking, which operates at a smaller scale. The concepts transfer. A network policy is a declarative rule; a firewall rule in a host is an imperative setting.

### Version discipline

The API reference is versioned. A manifest written for one release may be rejected by another. The version selector is not optional. Record the cluster version in every lab note. When a manifest fails, check the API version before looking for a syntax error.

Managed providers add their own behaviour. The provider documentation in `[[AWS-Documentation]]`, `[[Azure-Documentation]]`, and `[[Google-Cloud-Documentation]]` describes those differences.

## Verification record

The documentation root was reached on 2026-11-27 and redirected to the documentation home address recorded in the references. Both addresses are official. The redirect is recorded so a learner who follows an old bookmark understands what happened.

No cluster version is asserted in this note. Kubernetes documentation is versioned, and a learner should select the version that matches the cluster. API fields and default behaviour change between releases. Record the cluster version beside every manifest you keep.

Verification here means the official address was reached. It does not mean every concept page and API reference was rechecked. A learner who needs exact field names should open the API reference for the selected version.

The upstream documentation describes the open-source project. Managed providers add behaviour that is documented separately in `[[AWS-Documentation]]`, `[[Azure-Documentation]]`, and `[[Google-Cloud-Documentation]]`.

## Scope and limitations

The upstream documentation describes the open-source project. It does not describe every managed provider implementation. Cloud providers add networking plugins, identity integrations, and default settings. Read the provider documentation in `[[AWS-Documentation]]`, `[[Azure-Documentation]]`, or `[[Google-Cloud-Documentation]]` after the upstream concepts.

The documentation does not grant permission to test a cluster. Use a local or dedicated lab cluster. Do not apply experimental policies to a shared environment. A wrong network policy can cut off legitimate traffic, and a wrong role assignment can expose resources.

API behaviour changes between releases. A manifest that works on one cluster version may be rejected on another. Record the version with every manifest you keep. When a manifest fails, check the API version first.

The tool documentation also does not cover application security. A pod can be configured correctly while an application inside it remains vulnerable. Use `[[OWASP-Documentation]]` for the application layer and `[[CIS-Documentation]]` for host hardening.

## References

- [Kubernetes documentation](https://kubernetes.io/docs/) — Kubernetes project. Accessed 2026-11-27.
- [Kubernetes documentation home](https://kubernetes.io/docs/home/) — Kubernetes project. Redirect target recorded on 2026-11-27.
