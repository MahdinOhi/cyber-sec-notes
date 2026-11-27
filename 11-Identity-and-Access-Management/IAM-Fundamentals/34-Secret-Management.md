---
title: Secret Management
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Intermediate
tags:
  - identity-and-access-management
  - machine-identity
  - secrets
  - vault
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final
  - https://www.vaultproject.io/docs
---

# Secret Management

> [!info]+ Key idea
>
> A secret is any credential value that grants access, such as a password, token, private key, or API key. Secret management stores these values in a protected vault, delivers them on demand, rotates them automatically, and records every access.

## Introduction

Secrets leak when they are copied into source code, container images, configuration files, or chat messages. Once leaked, a static secret grants access until it is rotated. Secret management reduces this risk by removing secrets from code and configuration and issuing them at runtime from a central vault.

This note explains what secrets are, how a vault works, and the practices that keep secrets safe. Related notes include [[30-Service-Accounts-and-Workload-Identity]], [[33-Certificate-Based-Machine-Authentication]], and [[32-Short-Lived-Credentials-and-Workload-Federation]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, private keys, tokens, or recovery codes in notes or scripts.

## What Is a Secret

A secret is a piece of data that must be protected because it grants or enables access. Examples include:

- Passwords and passphrases.
- API keys and client secrets.
- Private keys and certificates.
- Access tokens and refresh tokens.
- Multi-factor seeds and recovery codes.
- Database connection strings containing credentials.

Secrets differ from identity attributes. Attributes describe an entity and may not be sensitive. Secrets prove control and must never be exposed. See [[07-Identity-vs-Account-vs-Principal-vs-Credential]].

## Why Static Secrets Are Dangerous

A static secret has a long life. If it leaks, it stays useful. Common leak paths include source repositories, build artifacts, log files, and error messages. A single leaked service account secret can grant broad access across many systems, as described in [[30-Service-Accounts-and-Workload-Identity]].

The best fix is to eliminate static secrets entirely by using short-lived credentials or platform identities. When that is not possible, a vault reduces exposure.

## Vault Architecture

A secret vault is a service that stores secrets encrypted and releases them only to authenticated, authorized clients.

Key features include:

- Encrypted storage, often with a master key that is itself protected.
- Authentication of clients through tokens, certificates, or platform identities.
- Access policies that scope which secrets a client may read.
- Dynamic secrets generated on demand, such as short-lived database credentials.
- Lease and renewal mechanisms that expire secrets automatically.
- Audit logging of every request.

A client authenticates to the vault, requests a secret, uses it, and lets it expire. No secret is stored in the client image or code.

### Dynamic Secrets

A dynamic secret is created when requested. For example, a vault can create a temporary database user with a limited lifetime. When the lease expires, the vault revokes the database user. This removes the long-lived credential entirely.

### Secret Rotation

Rotation replaces a secret with a new value on a schedule or after a suspicious event. Automated rotation is essential because manual rotation is slow and error prone. Rotation must update all consumers, and old values should be invalidated.

## A Mermaid Diagram of Secret Delivery

The diagram shows a workload retrieving a secret at runtime.

```mermaid
flowchart TD
    W["Workload starts with platform identity"] --> A["Authenticate to vault"]
    A --> P["Vault checks policy"]
    P --> D["Issue short-lived secret or dynamic credential"]
    D --> U["Workload uses secret"]
    U --> E["Lease expires and secret revoked"]
    A --> L["Audit every request"]
```

The workload authenticates with its platform identity rather than a stored secret. The vault applies policy and issues a short-lived credential. The lease expires automatically, and every request is audited.

## Security Analysis

### Assets

Assets include stored secrets, master keys, vault tokens, policies, and audit logs.

### Threats

- Secret leakage from source code or logs.
- A compromised vault administrator.
- Overly broad vault policies.
- Unprotected master keys.
- Secrets that never expire.
- Abuse of a dynamic secret before its lease ends.

### Trust Boundaries

The vault is a high-value trust boundary. Clients must authenticate strongly, and the vault must apply policy precisely. The boundary between the workload and the vault should use platform identity or certificates, not a shared static token.

### Mitigations

- Eliminate static secrets where possible.
- Use dynamic secrets and short leases.
- Apply least privilege in vault policies.
- Protect master keys with hardware or split control.
- Log all access, described in [[29-Identity-Audit-Trails]].
- Rotate secrets automatically.
- Scan repositories and images for leaked secrets.

### Residual Risk

A running workload that holds a secret can still leak it. Short leases and monitoring limit the window.

## Practical Example: Referencing a Secret Without Storing It

This example shows how code should read a secret from an environment variable supplied at runtime, never from a literal.

### Purpose

To demonstrate safe secret handling patterns.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages. Production systems should use a vault client library.

### Code

```python
import os

def load_api_key() -> str:
    # The value is injected at runtime by the platform or vault agent.
    value = os.environ.get("SYNTHETIC_API_KEY")
    if not value:
        raise RuntimeError("SYNTHETIC_API_KEY is not set")
    return value

try:
    key = load_api_key()
    print("credential loaded")
except RuntimeError:
    print("credential missing")
```

### Explanation

The function reads a value from an environment variable and raises an error if it is absent. No secret value is hardcoded or printed. The synthetic variable name makes clear this is a demonstration.

### Execution and Expected Output Format

Run with `python secret.py`. Without the variable set, illustrative output:

```text
credential missing
```

### Error Handling

Fail closed when a required secret is missing instead of using a default.

### Security Considerations

Environment variables can appear in process listings and crash dumps. A vault agent or mounted file with restricted permissions is stronger for sensitive production secrets.

### Limitations

This example does not implement vault authentication. Use a maintained client library.

### Testing

Assert that the function raises when the variable is unset.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Committing secrets to source repositories.
- Printing secrets in logs or errors.
- Using one secret across many services.
- Never rotating credentials.
- Giving every workload read access to every secret.

## Summary

Secret management protects credentials with a central encrypted vault, strong client authentication, least-privilege policies, dynamic secrets, automatic rotation, and audit logging. The best secret is one that never exists as a static value. Short-lived credentials and platform identities remove static secrets from code and images.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final) — NIST. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://www.vaultproject.io/docs) — HashiCorp. Accessed 2026-11-27.
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
