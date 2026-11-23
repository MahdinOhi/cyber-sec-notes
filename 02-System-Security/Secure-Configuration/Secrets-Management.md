---
title: Secrets Management
aliases:
  - Secret Store Concepts
  - HashiCorp Vault Basics
tags:
  - system-security
  - secure-configuration
  - secrets
  - vault
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secrets Management

> [!info]+ Key idea
>
> A secret is any credential that grants access: a password, API token, private key, or certificate. Secrets management means storing them in a dedicated system, delivering them only to authorised workloads, rotating them regularly, and auditing every access. The central rule is never to hardcode a secret in source code, configuration, or an image.

## Version assumptions

Assume HashiCorp Vault 1.16 or later, AWS Secrets Manager, Azure Key Vault, or Google Secret Manager, accessed from Ubuntu 24.04. Product interfaces and CLI flags change, so confirm versions with `vault version` and consult the official documentation for your cloud provider.

> [!warning]+ Options differ by version
>
> This note explains concepts rather than a complete production deployment. Vault policies, auth methods, and cloud IAM are version- and platform-specific. Use dummy credentials in labs and never paste a real token, root key, or unseal key into notes or tickets.

## What counts as a secret

Secrets include database passwords, API keys, OAuth client secrets, SSH private keys, TLS private keys, encryption keys, webhook tokens, and service account credentials. Anything that authenticates or decrypts belongs in this category.

Secrets are different from ordinary configuration. Configuration such as a hostname or port is safe to store in version control; a secret is not. The distinction is about consequence: a leaked secret grants capability to an attacker immediately.

## Why hardcoding fails

INSECURE example, a secret in source code:

```python
# INSECURE: hardcoded credential, never do this
DATABASE_PASSWORD = "P@ssw0rd-Lab-Only"
```

Why it fails: the value is copied into every clone, build artefact, and container image. It cannot be rotated without a code change and redeploy. Anyone with repository read access has it forever, and secret-scanning tools will flag it. It also appears in the Git history even after deletion.

SECURE replacement, retrieving a short-lived credential at runtime:

```python
# Secure: fetch a short-lived credential from a secret store at startup
import os
import requests

VAULT_ADDR = os.environ["VAULT_ADDR"]
ROLE_ID = os.environ["APP_ROLE_ID"]
SECRET_ID = os.environ["APP_SECRET_ID"]

def get_db_password():
    # Authenticate using AppRole and read a dynamic credential
    login = requests.post(
        f"{VAULT_ADDR}/v1/auth/approle/login",
        json={"role_id": ROLE_ID, "secret_id": SECRET_ID},
        timeout=5,
    )
    login.raise_for_status()
    token = login.json()["auth"]["client_token"]

    secret = requests.get(
        f"{VAULT_ADDR}/v1/database/creds/lab-app",
        headers={"X-Vault-Token": token},
        timeout=5,
    )
    secret.raise_for_status()
    data = secret.json()["data"]
    return data["username"], data["password"]
```

What changed and why:

- No long-term password appears in code or configuration. The AppRole role ID and secret ID identify the workload to the secret store.
- The credential returned is dynamic: Vault creates a short-lived database user and leases it, so a leaked value expires automatically.
- The token used to read it is itself short-lived and scoped by policy.
- API calls use timeouts to avoid hanging during an outage.

Required privileges: the workload needs network access to Vault and an AppRole with a policy permitting the specific path. Expected result: the function returns a username and password that work for a limited time. Common errors: an incorrect policy path, an expired secret ID, or a revoked token; each should be handled with a clear startup failure rather than a fallback to a hardcoded value.

> [!note+] Bootstrap trust
>
> The role ID and secret ID still need to reach the workload. They should be delivered through the platform's identity mechanism, such as a cloud instance role, a Kubernetes service account token, or a managed identity, not baked into an image. [[Environment-Variable-Security]] explains why environment variables are only a transport.

## Secret store concepts

A secret store (or vault) is a system designed to protect secrets and control access to them. Core features are:

- Encrypted storage at rest, often with a master key that is itself protected by a hardware security module or a split-key process.
- Authentication of clients through identity mechanisms such as tokens, cloud roles, or Kubernetes service accounts.
- Authorisation through policies that grant read or write rights on specific secret paths.
- Audit logging of every request, including who accessed which secret and when.
- Leasing and rotation so credentials are short-lived.
- An API or CLI for programmatic retrieval.

The diagram shows the flow from a workload to a secret store and onward to the protected resource.

```mermaid
flowchart TD
    W["Workload with managed identity"] --> A["Authenticate to secret store"]
    A --> P{"Policy allows path?"}
    P -->|No| D["Access denied and audited"]
    P -->|Yes| I["Issue short-lived token"]
    I --> R["Request secret at specific path"]
    R --> L["Secret store returns leased credential"]
    L --> U["Workload uses credential on target system"]
    U --> T["Lease expires and credential is revoked"]
```

The important detail is the two-stage flow: authenticate with an identity, then request a scoped secret. A stolen workload identity is still limited by policy, and a leaked credential is limited by the lease.

## HashiCorp Vault concepts

Vault is a widely used secret store. Key concepts:

- Secret engines store or generate secrets. The KV engine stores key-value secrets; the database engine generates dynamic credentials; the PKI engine issues certificates; the transit engine performs encryption without exposing keys.
- Paths identify secrets, for example `secret/data/labapp/db`. Version 2 of the KV engine includes `data` in the path.
- Policies are HCL documents granting capabilities such as `read` or `create` on paths.
- Auth methods include AppRole, Kubernetes, AWS IAM, Azure, and tokens.
- Tokens carry policies and have a time-to-live. Periodic tokens can be renewed.
- Leases attach to dynamic secrets; when a lease expires, Vault revokes the credential.
- Audit devices record requests to a file or syslog.

A minimal lab policy for an application:

```hcl
# lab-app-policy.hcl
path "secret/data/labapp/*" {
  capabilities = ["read"]
}

path "database/creds/lab-app" {
  capabilities = ["read"]
}
```

Apply it in a lab only:

```bash
vault policy write lab-app lab-app-policy.hcl
vault kv put secret/labapp/config api_url='https://lab.example.test'
vault kv get secret/labapp/config
```

Expected result: `vault kv get` returns the dummy `api_url` value. Common errors: a path mismatch between the policy and the request, which produces a permission denied error, or writing to a v1 path when the engine is v2.

> [!note+] Do not run a production Vault in a single-process lab mode
>
> The `vault server -dev` mode is for learning only. Production needs Highly Available storage, sealing with a hardware security module or auto-unseal, TLS, and a documented recovery process. Those topics belong in advanced operations material.

## Cloud secret managers

All major clouds provide a managed secret store.

- AWS Secrets Manager stores secrets with automatic rotation through Lambda functions and access control through IAM policies.
- Azure Key Vault stores secrets, keys, and certificates with access policies or Azure RBAC and managed identities.
- Google Secret Manager stores secrets with IAM-based access and versioning.

The common pattern is to give a workload an identity, grant that identity permission on a specific secret, and retrieve the value at runtime through an SDK. This removes long-term credentials from the host. When using a cloud manager, understand the pricing, the rotation mechanism, and the audit log destination.

## Rotation and lifecycle

A secret has a lifecycle: creation, distribution, use, rotation, and revocation.

- Rotation replaces a secret on a schedule or after an incident. Short-lived dynamic secrets rotate automatically by expiring.
- Distribution delivers the new value to workloads. Applications should reload secrets without a restart where possible, or restart cleanly on failure.
- Revocation invalidates a secret immediately when compromise is suspected.
- Inventory tracks where each secret is used so rotation does not break an unknown consumer.

INSECURE example, a static password reused for years with no rotation record.

SECURE replacement: use dynamic database credentials with a one-hour lease, or schedule rotation with an overlap window in which both old and new values are accepted. Test rotation in a lab and monitor for authentication failures after each rotation.

## Detection and auditing

Secret-related detections include a secret appearing in a repository, a workload requesting an unusual secret, access from an unexpected identity or location, and a spike in failed reads. Secret scanning tools such as GitLeaks or trufflehog can find committed secrets; enable them in CI. Audit logs from the secret store should be shipped to a central system and retained. Module 7's `Secrets-Detection` note covers the application-security view.

## Summary

Secrets management keeps credentials out of code, config, and images. Use a secret store with identity-based authentication, path-scoped policies, audit logging, leasing, and rotation. Vault concepts such as secret engines, paths, policies, tokens, and leases illustrate the model; cloud providers offer equivalents. Retrieve short-lived credentials at runtime, rotate and revoke them deliberately, and scan repositories to catch accidental commits.

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp, current. Accessed 2026-11-23.
- [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/) — Amazon Web Services, current. Accessed 2026-11-23.
- [Microsoft Learn — Azure Key Vault documentation](https://learn.microsoft.com/en-us/azure/key-vault/) — Microsoft, current. Accessed 2026-11-23.
- [Google Cloud Secret Manager Documentation](https://cloud.google.com/secret-manager/docs) — Google Cloud, current. Accessed 2026-11-23.
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [NIST SP 800-57 Part 1 Rev. 5 — Key Management](https://doi.org/10.6028/NIST.SP.800-57pt1r5) — NIST, 2020. Accessed 2026-11-23.
