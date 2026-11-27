---
title: Identity and Access Management
aliases:
  - IAM Domain
tags:
  - identity-and-access-management
  - index
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Identity and Access Management

A beginner-to-advanced textbook on identity systems. The module covers IAM architecture, authentication, authorization, MFA, OAuth 2.0, OpenID Connect, privileged access, RBAC/ABAC, SAML, SSO, Active Directory, and cross-topic integration.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for the roadmap and [[PROGRESS]] for live status. Begin with [[01-Digital-Identity]] and [[01-Authentication-Fundamentals]].

> [!warning]+ Authorized practice
>
> Use synthetic identities, local test providers, and isolated Windows lab domains. Never store real credentials, tokens, MFA secrets, or recovery codes in notes or scripts.

> [!important]+ Verified specifications
>
> RFC 9700 (OAuth 2.0 Security BCP, January 2025), WebAuthn Level 3 (25 August 2026), NIST SP 800-63-4 (July 2025), SAML 2.0, and OASIS/OpenID specifications. See [[ISSUES]] for details.

---

## Navigation

| Module | Directory | Notes | Focus |
|---|---|---:|---|
| IAM Fundamentals | `IAM-Fundamentals/` | 39 | Identity, architecture, lifecycle, governance, Zero Trust |
| Authentication | `Authentication/` | 38 | Passwords, certificates, WebAuthn, attacks |
| Authorization | `Authorization/` | 35 | Models, PDP/PEP, broken access control, engineering |
| MFA | `MFA/` | 35 | Factors, TOTP/HOTP, phishing resistance, implementation |
| OAuth 2.0 | `OAuth2/` | 46 | Grants, PKCE, RFC 9700, tokens, protected APIs |
| OpenID Connect | `OpenID-Connect/` | 43 | ID tokens, discovery, flows, validation, logout |
| Privileged Access | `Privileged-Access-Management/` | 46 | Vaults, JIT, sessions, attacks, sudo and Windows admin |
| RBAC and ABAC | `RBAC-ABAC/` | 36 | Roles, attributes, XACML, policies, evaluators |
| SAML | `SAML/` | 46 | Assertions, bindings, SSO profile, security, local lab |
| SSO | `SSO/` | 39 | Architecture, protocols, sessions, multi-app lab |
| Active Directory | `Active-Directory/` | 69 | Forest, LDAP, Kerberos, NTLM, GPO, attacks, labs |
| Integration | `Integration/` | 22 | Cross-topic links, master architecture, end-to-end flow |

---

## Learning Order

1. IAM Fundamentals.
2. Authentication and MFA.
3. Authorization and RBAC/ABAC.
4. OAuth 2.0 and OpenID Connect.
5. SSO and SAML.
6. Privileged Access Management.
7. Active Directory.
8. Integration and the master IAM architecture.

Each topic folder has a `Labs/` subfolder. Use isolated environments only.

---

## Important Notes

- [[09-Enterprise-IAM-Architecture]] — IAM components and communication.
- [[07-Identity-vs-Account-vs-Principal-vs-Credential]] — core distinctions.
- [[30-RFC-9700-OAuth-Security-BCP]] — current OAuth security guidance.
- [[24-WebAuthn-Architecture]] — passkey internals.
- [[27-ID-Token-Validation-Steps]] — OIDC validation.
- [[33-AS-REQ-and-AS-REP]] — Kerberos message flow.
- [[20-Master-IAM-Architecture]] — integrated view.
- [[21-End-to-End-Identity-Flow]] — full lifecycle.

---

## Prerequisites

`01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`, `05-Linux-and-Ethical-Hacking-Tools/`, `06-Operating-System-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `12-Security-Standards-and-Frameworks/`.

---

## Progress

See [[PROGRESS]] for all 494 notes. See [[ISSUES]] for unresolved issues and manual review items.
