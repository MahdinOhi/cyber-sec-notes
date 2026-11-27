---
title: Kubernetes and Cloud Workload Identity
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Advanced
tags:
  - identity-and-access-management
  - machine-identity
  - kubernetes
  - cloud
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
  - https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/
---

# Kubernetes and Cloud Workload Identity

> [!info]+ Key idea
>
> Kubernetes and cloud platforms create identities for workloads automatically. A pod gets a service account identity, and a cloud virtual machine or function gets a managed identity. These platform-issued identities replace static secrets with short-lived, attested credentials.

## Introduction

Container and cloud platforms run software that constantly starts and stops. Static credentials do not fit this world. Platforms therefore issue identities to workloads at runtime.

This note explains how Kubernetes service accounts and cloud managed identities work, how credentials are delivered, and how to keep them secure. Related notes include [[03-Workload-and-Service-Identity]], [[30-Service-Accounts-and-Workload-Identity]], [[32-Short-Lived-Credentials-and-Workload-Federation]], and [[33-Certificate-Based-Machine-Authentication]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab clusters or accounts. Never place real credentials, tokens, or cluster secrets in notes or scripts.

## Kubernetes Service Accounts

A Kubernetes service account is an identity for processes running in a pod. Every namespace has a default service account, and pods can be assigned a specific one.

### How the Identity Works

- The service account is a namespaced object.
- When a pod starts, the platform projects a token into the pod's filesystem.
- The token is signed by the cluster and identifies the service account.
- The pod uses the token to call the Kubernetes application programming interface (API) or another system.
- Role-based access control bindings grant permissions to the service account.

The projected token has an audience and an expiration. Audience binding prevents a token intended for one system from being used at another. Short expiration limits the value of a stolen token.

### Security Practices

- Do not use the default service account for workloads.
- Disable automatic token mounting where it is not needed.
- Give each workload its own service account.
- Bind only the permissions the workload requires.
- Avoid long-lived service account token secrets; prefer projected tokens.
- Treat service account tokens as credentials and never print them into logs.

## Cloud Managed Identities

Cloud platforms offer managed identities for virtual machines, functions, and containers. The platform knows which resource is making a request and issues a credential from a local metadata endpoint or an identity service.

### How the Identity Works

- An administrator creates a managed identity and grants it roles on cloud resources.
- The identity is assigned to a compute resource.
- Software on that resource requests a token from the platform endpoint.
- The platform returns a short-lived token bound to the identity.
- The software presents the token to the target service.

No secret is stored in the application code or image. The credential is obtained at runtime from the platform.

### Security Practices

- Use one identity per workload or service.
- Grant roles at the narrowest scope.
- Separate identities between environments.
- Disable unused identities.
- Monitor token requests for anomalies.
- Include managed identities in the identity inventory, built in [[Identity-Inventory-Lab]].

## A Mermaid Diagram of Platform-Issued Identity

The diagram shows both paths.

```mermaid
flowchart TD
    P["Pod starts in cluster"] --> SA["Kubernetes service account identity"]
    SA --> PT["Projected short-lived token"]
    PT --> API["Kubernetes API or service"]
    VM["Cloud workload starts"] --> MI["Managed identity"]
    MI --> ME["Metadata endpoint issues token"]
    ME --> CLOUD["Cloud resource API"]
```

Both platforms issue a short-lived token at runtime. The software never stores a static secret. The receiving API validates the token before granting access.

## Security Analysis

### Assets

Assets include service account objects, projected tokens, managed identities, role bindings, and metadata endpoints.

### Threats

- A pod using the default service account with unnecessary permissions.
- Token leakage through logs or application errors.
- Metadata service abuse by a compromised workload.
- Overly broad role bindings.
- Cross-environment identity reuse.

### Trust Boundaries

The platform attests the workload before issuing a credential. The metadata endpoint is a sensitive boundary because any process on the workload may query it. Network controls and identity binding protect this boundary.

### Mitigations

- Use dedicated service accounts and disable default token mounting.
- Enforce short token lifetimes and audience binding.
- Apply least privilege in role bindings.
- Isolate environments.
- Monitor token issuance and use, described in [[16-Audit-and-Monitoring-Systems]].
- Use workload federation for external systems, described in [[32-Short-Lived-Credentials-and-Workload-Federation]].

### Residual Risk

A compromised workload can request its own token until identity is revoked. Detection and narrow scope limit impact. See [[36-Continuous-and-Context-Aware-Access]].

## Practical Example: Describing a Kubernetes Workload Identity in Python

This example models a synthetic service account and checks for risky defaults.

### Purpose

To show how to audit workload identity configuration.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class ServiceAccountConfig:
    name: str
    automount_token: bool
    roles: list

def risky(config: ServiceAccountConfig) -> bool:
    return config.automount_token or "cluster-admin" in config.roles

config = ServiceAccountConfig("svc-checkout", False, ["orders-read"])
print(risky(config))
```

### Explanation

The function flags automatic token mounting or a cluster-wide administrative role. The synthetic configuration is safe. Real audits check many more settings.

### Execution and Expected Output Format

Run with `python k8s_identity.py`. Illustrative output:

```text
False
```

### Error Handling

Treat an unknown role as needing review.

### Security Considerations

Do not include token values in configuration records. Use settings only.

### Limitations

This example covers two checks. Real cluster auditing is broader.

### Testing

Assert that a config with cluster-admin returns true.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Using the default service account.
- Mounting tokens in pods that do not need them.
- Granting cluster-wide roles to namespace workloads.
- Storing cloud secrets in container images.
- Reusing one identity across environments.

## Summary

Kubernetes service accounts and cloud managed identities give workloads automatic, short-lived credentials. The platform attests the workload and issues a token at runtime. Security depends on dedicated identities, narrow roles, audience binding, and monitoring. These patterns replace static secrets and fit fast-changing environments.

## References

- [Kubernetes: Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) — Kubernetes. Accessed 2026-11-27.
- [Kubernetes: Service Account Token Volume Projection](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-token-volume-projection) — Kubernetes. Accessed 2026-11-27.
- [Kubernetes: Service Account Administration](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/) — Kubernetes. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
