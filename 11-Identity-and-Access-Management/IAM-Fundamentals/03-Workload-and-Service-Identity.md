---
title: Workload and Service Identity
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-fundamentals
  - workload-identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
  - https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
---

# Workload and Service Identity

> [!info]+ Key idea
>
> A workload identity is an identity assigned to a piece of software so it can authenticate to other systems without a human. A service identity is the same idea expressed at the level of a service or service account. Both let software prove who it is and receive only the access it needs.

## Introduction

Modern applications are made of many small services. A web application calls a database, a queue, and several application programming interfaces (APIs). Each of these calls must be authenticated. The caller must prove its identity to the receiver. Because no person is present, the software needs its own identity.

A workload identity is an identity assigned to a running piece of software, such as a container, a virtual machine, a serverless function, or a job. A service identity is an identity associated with a service account that represents a service. The two terms overlap and are often used interchangeably. This note explains how workload and service identities work, what credentials they use, and how to keep them safe. Related notes cover [[30-Service-Accounts-and-Workload-Identity]], [[31-Kubernetes-and-Cloud-Workload-Identity]], and the general concept in [[02-Human-and-Machine-Identity]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, private keys, or tokens in notes or scripts.

## What Is a Workload Identity

A workload is a unit of running software. Examples include a container in a cluster, a virtual machine, a background job, and a function that runs in response to an event. A workload identity is the identity that the platform gives to that unit.

The identity has the same parts as any [[01-Digital-Identity]]: an identifier, attributes, and a credential. What makes it special is how those parts are supplied and consumed.

- The platform creates the identity when the workload starts.
- The platform delivers the credential to the workload, often by mounting a file or exposing a local endpoint.
- The software reads the credential and presents it to another system.
- The credential is usually short-lived and rotated automatically.

## What Is a Service Identity

A service identity is an identity that represents a service rather than a person. It is often implemented as a service account in a directory or a cloud platform. A service account is an account whose primary purpose is to run an application or to call an API, not to represent a human being.

Service accounts are common in operating systems and cloud platforms. A database service may run under a service account that has permission to read its data files. A deployment pipeline may use a service account to push code. Service accounts are examined in detail in [[30-Service-Accounts-and-Workload-Identity]].

## Why Workload Identities Exist

Workload identities solve the problem of non-interactive authentication. Before workload identities, applications often shared a single static credential. This created several problems.

- The credential was long-lived and rarely rotated.
- All instances of the application shared the same identity, so access could not be scoped per instance.
- Leaking the credential from one instance compromised all instances.
- There was no clear owner for the credential.

Workload identities replace the shared static credential with a unique, short-lived credential per workload. This improves accountability and reduces the impact of a leak.

## Credential Types for Workloads

Workloads present different credential types depending on the platform.

### Service Account Tokens

A service account token is a signed token that the platform mounts into a workload. Kubernetes, for example, projects a token into a pod. The token identifies the service account and is signed by the platform. The receiving system verifies the signature and the audience. Kubernetes service accounts are covered in [[31-Kubernetes-and-Cloud-Workload-Identity]].

### Cloud Instance Metadata Credentials

Cloud platforms expose a local metadata service. A workload can request a credential from this service without storing a secret. The platform knows which virtual machine or function is making the request and returns a credential bound to that workload's identity. This is the basis of managed identities.

### Certificates and Mutual TLS

A workload can hold a private key and a certificate. When it connects to another service using Transport Layer Security (TLS), it presents the certificate. The other service verifies the certificate chain and checks that the certificate is valid for the client identity. This is mutual transport layer security (mTLS). Certificate-based machine authentication is covered in [[33-Certificate-Based-Machine-Authentication]].

### Signed Tokens from a Token Broker

Some systems exchange one identity for another. A workload presents a platform-issued token to a token broker and receives a token for a different system. This is called workload identity federation. The advantage is that no long-lived secret is stored in the workload. Federation is explained in [[32-Short-Lived-Credentials-and-Workload-Federation]].

## A Mermaid Diagram of Workload Authentication

The following diagram shows the typical flow for a workload calling a protected service.

```mermaid
flowchart TD
    W["Workload starts"] --> P["Platform issues short-lived credential"]
    P --> M["Credential mounted or exposed locally"]
    M --> C["Workload reads credential"]
    C --> S["Workload calls service with credential"]
    S --> V["Service validates signature issuer audience and time"]
    V --> D["Access decision"]
```

The platform issues the credential, the workload reads it, and the service validates it before making an access decision. Notice that the service does not trust the credential simply because it exists. It validates the signature, issuer, audience, and time window. This is a trust boundary. A token that is merely decoded is not validated.

## Security Analysis

### Assets

The assets include workload identities, their credentials, and the permissions attached to them.

### Threats

- Credential leakage through logs, source code, or container images.
- Workload impersonation, where an attacker runs software that obtains another workload's credential.
- Excessive privilege, where a service account holds more permissions than needed.
- Metadata service abuse, where an attacker tricks a workload into forwarding a credential.
- Stale identities that remain after a workload is retired.

### Trust Boundaries

The boundary between the workload and the service is the key trust boundary. The service must validate all claims in the credential. The boundary between the platform and the workload is also important. The platform must ensure it gives a credential only to the correct workload.

### Mitigations

- Use short-lived credentials that expire quickly.
- Bind the credential to the workload through platform attestation.
- Scope permissions tightly with least privilege.
- Assign an owner to every workload identity.
- Rotate and revoke credentials automatically.
- Monitor credential use for anomalous behavior, such as an unexpected source address.

### Residual Risk

Even a short-lived credential grants its permissions during its lifetime. If a workload is compromised, the attacker can use the credential until it expires. Rapid detection and narrow scope limit the damage. Continuous evaluation is discussed in [[36-Continuous-and-Context-Aware-Access]].

## Practical Example: Describing a Workload Identity in Python

This example builds a small record for a synthetic workload identity and applies a policy check.

### Purpose

To illustrate the metadata that should accompany every workload identity and a simple check for over-permissioning.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass, field

@dataclass
class WorkloadIdentity:
    identifier: str
    owner: str
    credential_type: str
    ttl_seconds: int
    scopes: list = field(default_factory=list)

def over_permissioned(w: WorkloadIdentity, approved_max: int) -> bool:
    # Flag a workload that holds more scopes than its owner approved.
    return len(w.scopes) > approved_max

workload = WorkloadIdentity(
    identifier="svc-checkout-7f3",
    owner="team-commerce",
    credential_type="projected_token",
    ttl_seconds=300,
    scopes=["orders:read", "orders:write", "payments:read"],
)

print(over_permissioned(workload, approved_max=2))
```

### Explanation

The dataclass records the identifier, owner, credential type, time to live in seconds, and scopes. The `over_permissioned` function compares the number of scopes to an approved maximum. The synthetic workload holds three scopes while the approved maximum is two, so the check returns true. No secret value appears in the record.

### Execution and Expected Output Format

Run with `python workload.py`. Illustrative output, not produced here:

```text
True
```

### Error Handling

Reject a workload record with an empty owner or a non-positive time to live, because those indicate a governance gap.

### Security Considerations

Keep the credential itself in a vault or platform-managed store. Store only metadata here. See [[34-Secret-Management]].

### Limitations

The example counts scopes but does not evaluate their sensitivity. Two powerful scopes may be riskier than ten weak ones.

### Testing

Add an assertion that the example returns true, and a second record with fewer scopes returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Reusing one service account across many workloads.
- Storing a static secret in a container image.
- Forgetting to assign an owner to a workload identity.
- Granting broad scopes to avoid troubleshooting access errors.
- Allowing workload credentials to live longer than necessary.

## Summary

Workload and service identities let software authenticate without a human. The platform creates the identity, supplies a short-lived credential, and the receiving service validates it before granting access. These identities are numerous and fast-changing, so they need strict least privilege, clear ownership, and automatic rotation. Treating them with the same care as human identities prevents secret leakage and privilege abuse.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [Kubernetes: Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) — Kubernetes. Accessed 2026-11-27.
- [Kubernetes: Service Account Token Volume Projection](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-token-volume-projection) — Kubernetes. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual TLS Client Authentication and Certificate Bound Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
