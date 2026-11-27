---
title: Identity and Access Management Learning Plan
aliases:
  - IAM Learning Plan
tags:
  - identity-and-access-management
  - learning-plan
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Identity and Access Management Learning Plan

This plan builds a beginner-to-advanced IAM textbook in `11-Identity-and-Access-Management/`. It starts with identity concepts and ends with integrated enterprise architecture and Active Directory security.

> [!info]+ Key idea
>
> Authentication answers "who are you". Authorization answers "what may you do". Identity management answers "which identities exist and what access do they hold". A secure system needs all three.

> [!warning]+ Authorized practice
>
> Use synthetic identities, local test providers, and isolated Windows lab domains. Never test production identity systems without written permission. Never store real credentials, tokens, or recovery codes in notes.

> [!important]+ Verified specifications
>
> Verified on 2026-11-27: RFC 9700 (OAuth 2.0 Security Best Current Practice, January 2025); RFC 6749, 7636, 8707, 9207, 9449, 8414; WebAuthn Level 3 (W3C Recommendation, 25 August 2026); NIST SP 800-63-4 (July 2025); SAML 2.0 (OASIS). See [[ISSUES]] for items needing manual verification.

---

## 1. Learning Objectives

After this module, the reader can:

1. Explain digital identity, accounts, principals, and credentials.
2. Design an enterprise IAM architecture.
3. Manage the identity lifecycle from joiner to leaver.
4. Implement secure password, certificate, and passwordless authentication.
5. Build authorization into applications with RBAC and ABAC.
6. Implement MFA with TOTP and WebAuthn.
7. Explain and implement OAuth 2.0, OIDC, SAML, and SSO.
8. Design privileged access controls.
9. Administer and secure Active Directory.
10. Integrate identity systems into a Zero Trust architecture.

---

## 2. Prerequisites

- `01-Networking-Fundamentals/` — DNS, TCP, TLS, HTTP.
- `02-System-Security/` — hardening and configuration.
- `03-Network-Security/` — network defenses and attacks.
- `04-Cryptography/` — hashing, signatures, certificates.
- `05-Linux-and-Ethical-Hacking-Tools/` — Linux commands.
- `06-Operating-System-Security/` — Windows and Linux access control.
- `07-Web-Security/` — web vulnerabilities and headers.
- `08-Penetration-Testing/` — authorized assessment methods.
- `09-Digital-Forensics/` — evidence handling and logs.
- `12-Security-Standards-and-Frameworks/` — NIST, ISO, CIS, OWASP.

Use path text for cross-module references. Do not duplicate full explanations.

---

## 3. Learning Roadmap

```mermaid
flowchart TD
  A["IAM Fundamentals"] --> B["Authentication"]
  B --> C["Authorization"]
  B --> D["MFA"]
  D --> E["OAuth 2.0"]
  E --> F["OpenID Connect"]
  F --> G["SSO"]
  G --> H["SAML"]
  C --> I["RBAC and ABAC"]
  I --> J["Privileged Access Management"]
  A --> K["Active Directory"]
  K --> J
  J --> L["Integration"]
  L --> M["Master IAM Architecture"]
```

---

## 4. Topic Dependencies

```mermaid
flowchart TD
  ID["Identity Concepts"] --> AUTHN["Authentication"]
  AUTHN --> AUTHZ["Authorization"]
  AUTHN --> MFA["MFA"]
  MFA --> PASSKEYS["WebAuthn and Passkeys"]
  AUTHN --> OAUTH["OAuth 2.0"]
  OAUTH --> OIDC["OpenID Connect"]
  OAUTH --> SSO["SSO"]
  SAML["SAML"] --> SSO
  AUTHZ --> RBAC["RBAC and ABAC"]
  RBAC --> PAM["Privileged Access"]
  AD["Active Directory"] --> KERB["Kerberos"]
  AD --> LDAP["LDAP"]
  AD --> PAM
  KERB --> SSO
  LDAP --> AD
```

---

## 5. Category Counts

Total planned notes: **494** plus four tracker files. `PROGRESS.md` is authoritative.

| Module | Directory | Notes |
|---|---|---:|
| IAM Fundamentals | `IAM-Fundamentals/` | 39 |
| Authentication | `Authentication/` | 38 |
| Authorization | `Authorization/` | 35 |
| MFA | `MFA/` | 35 |
| OAuth 2.0 | `OAuth2/` | 46 |
| OpenID Connect | `OpenID-Connect/` | 43 |
| Privileged Access Management | `Privileged-Access-Management/` | 46 |
| RBAC and ABAC | `RBAC-ABAC/` | 36 |
| SAML | `SAML/` | 46 |
| SSO | `SSO/` | 39 |
| Active Directory | `Active-Directory/` | 69 |
| Integration | `Integration/` | 22 |

---

## 6. Module Descriptions

### 6.1 IAM Fundamentals
Identity types, attributes, proofing, lifecycle, enterprise IAM architecture, IdPs, SPs, directories, PDP/PEP/PIP/PAP, provisioning, JML, governance, machine identity, and Zero Trust.

### 6.2 Authentication
Factors, password storage with Argon2id/bcrypt/scrypt/PBKDF2, public-key and certificate authentication, WebAuthn Level 3 passkeys, and authentication attacks with detection and defense.

### 6.3 Authorization
Subjects, objects, permissions, policy architecture, DAC/MAC/RBAC/ABAC/ReBAC/capabilities, broken access control, IDOR/BOLA/BFLA, tenant isolation, and secure authorization engineering.

### 6.4 MFA
Factor independence, SMS/OTP/TOTP/HOTP/push/security keys, HMAC internals, code drift, replay prevention, fatigue and phishing proxies, and Django/Flask implementations.

### 6.5 OAuth 2.0
Roles, endpoints, grants, PKCE, device flow, RFC 9700 security BCP, sender-constrained tokens with DPoP and mTLS, token introspection, and protected API implementation.

### 6.6 OpenID Connect
ID tokens, discovery, JWKS, flows, ID token validation, nonce and state, logout, algorithm confusion, and a full OIDC client implementation.

### 6.7 Privileged Access Management
Vaults, rotation, session recording, gateways, JIT and JEA, approvals, privileged attacks, sudo, Windows admin accounts, and secret rotation.

### 6.8 RBAC and ABAC
Core, hierarchical and constrained RBAC; ABAC attributes and XACML architecture; combining algorithms; hybrid models; database schemas; policy evaluators; and tests.

### 6.9 SAML
Assertions, metadata, bindings, Web Browser SSO, single logout, signature wrapping, replay, validation steps, and a local IdP/SP lab.

### 6.10 SSO
SSO architecture, SAML/OIDC/Kerberos comparisons, session boundaries, logout propagation, IdP compromise, and a multi-application lab.

### 6.11 Active Directory
Forest and domain architecture, LDAP, Kerberos message flows, NTLM, Group Policy, AD security, attack mechanisms, detection, and seven isolated labs.

### 6.12 Integration
22 notes connecting all topics, plus the master IAM architecture and end-to-end identity flow.

---

## 7. Required Diagrams

Create and explain diagrams for: enterprise IAM architecture; identity lifecycle and JML; authentication architecture; challenge-response; passwordless authentication; MFA enrollment and TOTP verification; authorization decision flow; PDP/PEP; RBAC and ABAC; OAuth architecture; Authorization Code with PKCE; Client Credentials flow; token lifecycle; OIDC flow and ID token validation; PAM architecture and privileged session; SAML Web Browser SSO; SSO architecture; Kerberos authentication; LDAP query flow; AD forest and replication; Group Policy processing; AD attack paths; and the master end-to-end identity flow. Use flowcharts, sequence diagrams, architecture diagrams, and state diagrams as appropriate.

---

## 8. Practical Code

Use Python as the primary automation language. Use PowerShell for AD, Bash for Linux, JavaScript/TypeScript for web integration, SQL for schemas, and JSON/YAML/XML for policies.

Cover: password hashing and verification; TOTP; JWT validation; OIDC discovery; OAuth token handling; LDAP queries; identity inventory; RBAC and ABAC evaluation; access review reports; lifecycle automation; audit log analysis; AD user/group/OU management; GPO inspection; inactive account detection; Linux user management; sudo and SSH configuration; web login, sessions, MFA, OIDC client, protected API, middleware, tenant isolation, and logout.

Every substantial example must include purpose, prerequisites, dependencies, installation, complete code, explanation, execution, expected output format, error handling, security considerations, limitations, and testing. Never hardcode secrets. Use environment variables. Do not implement cryptographic primitives from scratch. Do not claim execution without evidence.

---

## 9. Labs

Each topic folder has a `Labs/` subfolder. Every lab must include: lab title, objective, difficulty, estimated duration, prerequisites, environment, required tools, setup instructions, test identities, step-by-step procedure, commands and code, expected results, technical explanation, verification, troubleshooting, security considerations, cleanup, review questions, and references.

Use synthetic identities and isolated lab domains. Never use real user credentials.

---

## 10. Cross-Topic Integration

The `Integration/` folder contains 22 mandatory notes. They explain how authentication, MFA, OAuth, OIDC, SAML, SSO, authorization, RBAC/ABAC, AD, Kerberos, LDAP, PAM, MFA, Zero Trust, NIST, ISO, CIS, and OWASP relate. It also contains the master IAM architecture, the end-to-end identity flow, and a note distinguishing protocols, architectures, products, models, and disciplines.

---

## 11. Completion Criteria

- [x] All 494 notes exist with non-empty content.
- [x] All eleven major topics and integration notes are complete.
- [x] Protocol internals and security analysis are present.
- [x] Practical code and labs are included.
- [x] Diagrams are valid.
- [x] Internal links resolve or are documented.
- [x] Specifications and RFC numbers are verified.
- [x] No plaintext credentials or secrets appear in notes.
- [x] PROGRESS.md and root records are updated.

---

## 12. References

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OpenID Foundation](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [Microsoft Learn](https://learn.microsoft.com/) — Microsoft. Accessed 2026-11-27.
