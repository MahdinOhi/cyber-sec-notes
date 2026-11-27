---
title: Credential Vault Architecture
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - credential-vault
  - encryption
  - secrets-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault Documentation
  - NIST SP 800-57
---

# Credential Vault Architecture

> [!info]+ Key idea
>
> A credential vault is a specialized database for secrets that combines strong encryption, strict access policy, automatic rotation, and complete audit logging. Its architecture must protect stored values, control every retrieval, and remain available even when the systems it serves are under stress.

> [!warning]+ Authorized practice
>
> This note describes a synthetic lab design. Never place real passwords, private keys, tokens, encryption keys, or production secret paths in notes, scripts, or examples.

## Introduction

A credential vault is a system built for one purpose: to hold secrets safely and release them only under approved conditions. A general database with encryption at rest is not a vault. The difference is in the access model. A vault treats every read as a security event, binds secrets to policies, records every operation, and often replaces long-lived values with short-lived ones.

The need for a dedicated system becomes clear when considering how secrets are used. Applications need database passwords. Administrators need local account credentials. Automation needs application programming interface keys. If these values are stored in configuration files, they are copied into source control, container images, backups, and logs. A vault centralizes storage so that there is one place to protect, one place to rotate, and one place to audit.

This note explains the architecture of a vault rather than the features of a particular product. The components and principles apply across implementations. Product-specific configuration should be taken from official documentation, which is listed in the references.

## Core requirements

A vault must satisfy four requirements simultaneously. These requirements often pull against each other, and the architecture is largely about balancing them.

Confidentiality means that a stored secret cannot be read by an unauthorized party, including someone who obtains a copy of the storage medium. This requires encryption with keys that are not stored beside the encrypted data.

Integrity means that a secret or policy cannot be changed without detection. This requires authenticated encryption, access control on writes, and tamper-evident logs.

Availability means that authorized systems can obtain the secrets they need when they need them. A vault that is down can stop deployments, break services at restart, and block emergency administration.

Auditability means that every operation can be reconstructed later. This requires a durable log that is separate from the vault's own storage so that a compromised vault cannot erase its history.

> [!important]+ The central tension
>
> Stronger protection often reduces convenience and availability. A vault design is successful when it makes the secure path the easy path, so users do not bypass it.

## Architecture components

The table below lists the major components of a typical vault deployment and their responsibilities.

| Component | Responsibility | Failure impact |
|---|---|---|
| Secret storage engine | Holds encrypted secret values | Loss of stored secrets |
| Key management service | Protects encryption keys | Inability to decrypt secrets |
| Authentication module | Verifies people and workloads | Unauthorized or blocked access |
| Policy engine | Decides whether a request is allowed | Over-permissive or denied access |
| Lease manager | Tracks expiry and revocation | Credentials remain valid too long |
| Audit subsystem | Records every operation | Loss of evidence |
| Rotation worker | Changes credentials on schedule | Stale credentials |
| Replication layer | Copies state to other sites | Reduced availability or split state |
| Administration interface | Allows configuration and review | Configuration drift |

Each component has its own trust boundary. The authentication module must not trust a claim from the requester. The policy engine must not trust a policy file that anyone can edit. The lease manager must not depend on the requester to report expiry.

## Reference architecture diagram

The diagram below shows how the components interact during a secret retrieval. It is an illustrative architecture, not a product diagram.

```mermaid
flowchart TD
  C["Client: person or workload"] --> A["Authentication module"]
  A --> I["Identity proof verified"]
  I --> P["Policy engine evaluates request"]
  P --> D{"Request allowed"}
  D -->|No| L["Audit subsystem records denial"]
  D -->|Yes| K["Key management service unseals data key"]
  K --> S["Secret storage engine decrypts value"]
  S --> M["Lease manager creates expiry record"]
  M --> C
  M --> L
  R["Rotation worker"] --> S
  R --> L
```

The client never reads storage directly. Authentication happens before policy evaluation. Only an allowed request causes the key management service to unseal a data key and decrypt a value. A lease is created at the moment of release, and both the release and the denial are written to the audit subsystem. The rotation worker acts on storage independently, which means rotation does not require a user request.

The separation between the key management service and the secret storage engine is important. If the same component held both the encrypted data and the keys, an attacker who reached storage would obtain everything. Real deployments often use a hardware security module or a separate key service to enforce this boundary.

## Storage and encryption model

Vaults use a layered encryption model. A master key protects a data encryption key, and the data encryption key protects individual secret values. The master key is itself protected by a mechanism that may involve multiple key shares. This is called unsealing, and it is why a vault may start in a sealed state after a restart. Unsealing requires a defined number of key holders to contribute their shares.

Layered keys give two benefits. The master key can be rotated less often, while data keys can be rotated or replaced more easily. Also, the set of people who can unseal the vault is separate from the set of people who can read secrets, which provides separation of duties.

Encryption should be authenticated, meaning it detects tampering as well as hiding content. A value that has been modified in storage must fail decryption rather than being returned silently. This protects against an attacker who gains write access to storage but not to the keys.

Backups deserve special thought. An encrypted backup is useful only if the keys are available when restoration is needed. Backups of key material must be protected with the same or greater care as the secrets themselves. A backup strategy that stores encrypted secrets and keys in the same location defeats the separation.

## Access control and policy

Vault policies are typically deny by default. A policy lists the paths a requester may access and the operations allowed on each path. Reads, writes, deletions, and listing should be separate operations, because the ability to list secret names is itself sensitive.

Policies should bind secrets to callers. A secret intended for one application should not be readable by a general administrative role. Where a human needs access, the policy should require an additional condition such as an active just-in-time grant. This connects the vault to the approval and grant systems described in `[[05-Just-in-Time-Access]]` and `[[13-Approval-Workflow]]`.

Workload authentication is a particular strength of modern vaults. Instead of a static password, a workload presents a platform-issued identity token or a certificate. The vault verifies it with the issuing platform. This removes the circular problem of storing a secret in order to fetch a secret.

Policy changes must be reviewed. A single edit that widens access to all secrets is a serious event. Version control, two-person review, and alerting on broad policy changes are standard controls.

## The secret lifecycle inside a vault

A secret moves through several states. Creation writes an initial value with an owner and a purpose. Assignment attaches policies that define who may read it. Use produces lease records and audit events. Rotation changes the value and invalidates old copies. Expiry ends short-lived credentials automatically. Retirement removes the secret and confirms that no consumer still depends on it.

Each state needs evidence. Creation should record who created the secret. Rotation should record whether the change succeeded at the target. Retirement should record which consumers were checked. Without this evidence, a vault becomes an unmanaged collection of values.

> [!note]+ Static versus dynamic secrets
>
> A static secret is stored and changed periodically. A dynamic secret is generated on demand and expires automatically. Dynamic secrets reduce the lifetime of a credential and remove the need to distribute a permanent value. See `[[09-Password-Rotation]]` for rotation of static values.

## Practical example: a synthetic policy and retrieval script

This example combines a policy document with a small Python script that reads a secret path from an environment variable. No real secret value appears anywhere.

Purpose: demonstrate policy structure and the shape of a retrieval request without exposing credentials.

Prerequisites: Python 3.10 or newer, a lab directory, and access to a lab vault endpoint supplied through environment variables.

Dependencies and installation: the script uses only the standard library. A real client would use the official vault software development kit, which must be installed from the product's official documentation.

```json
{
  "path": "lab/pam/apps/web01/db",
  "allowed_roles": ["lab-role-web01"],
  "operations": ["read"],
  "max_lease_seconds": 900,
  "rotation_policy": "lab-daily-0300",
  "owner": "lab-app-team@example.invalid",
  "purpose": "synthetic lab web application database access"
}
```

The JSON document describes one synthetic secret. `allowed_roles` names the only role that may read it. `operations` limits access to reading. `max_lease_seconds` bounds the lifetime of a returned credential. `rotation_policy` names a schedule. `owner` and `purpose` provide accountability. The document contains no secret value.

```python
#!/usr/bin/env python3
"""Describe a vault retrieval request using environment variables only."""
import json
import os
import sys


def build_request():
    """Build a synthetic request description containing no secret."""
    address = os.environ.get("PAM_LAB_VAULT_ADDR")
    role = os.environ.get("PAM_LAB_VAULT_ROLE")
    path = os.environ.get("PAM_LAB_SECRET_PATH")
    missing = [name for name, value in (
        ("PAM_LAB_VAULT_ADDR", address),
        ("PAM_LAB_VAULT_ROLE", role),
        ("PAM_LAB_SECRET_PATH", path),
    ) if not value]
    if missing:
        raise EnvironmentError("missing: " + ", ".join(missing))
    return {
        "address": address,
        "identity_source": "platform_issued_token",
        "role": role,
        "secret_path": path,
        "purpose": "lab retrieval demonstration",
    }


def main():
    try:
        request = build_request()
    except EnvironmentError as error:
        print(error)
        return 2
    print(json.dumps(request, indent=2))
    print("No secret value is read or printed by this script.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. `build_request` collects three environment variables: the lab vault address, the role name, and the secret path. It refuses to continue if any is missing. It returns a dictionary describing the request, including the fact that identity comes from a platform-issued token rather than a static password. `main` prints the request description and a reminder that no secret is handled. In a real client, the next step would be an authenticated call using the official software development kit; that step is intentionally not implemented here.

Execution. Set the three environment variables to synthetic lab values and run `python3 vault_request.py`.

Expected output format. A formatted JSON object with keys `address`, `identity_source`, `role`, `secret_path`, and `purpose`, followed by the reminder line. Exact values depend on the environment, so no captured output is shown. This code is NOT_TESTED; treat displayed output as illustrative.

Error handling. Missing environment variables produce a short message and exit code 2. The script never attempts a network call, so connection errors are outside its scope.

Security considerations. Never print a retrieved secret. In a real program, store it only in memory, avoid logging it, and clear it when done. Do not place the vault token in an environment variable that is visible to every process on a shared host; prefer a platform identity where possible.

Limitations. This script describes a request; it does not authenticate or retrieve. It also does not handle leases, renewal, or revocation. Those concepts are described above and in `[[39-Vault-Secret-Retrieval]]` in the Implementation section.

Testing. Run the script with all variables set and confirm the JSON contains the expected paths. Remove one variable and confirm the error message names it. Confirm that no output contains the word `password` with a value.

## Security analysis

Assets. Stored secrets, encryption keys, policies, leases, and audit logs are the assets. The unsealing key shares are the most sensitive of all.

Threats. An attacker may steal storage media, compromise a vault administrator, edit a policy, replay a leaked token, exhaust service capacity, or erase logs. A malicious insider may read secrets within their policy scope and copy them elsewhere.

Trust boundaries. Boundaries exist between the client and the authentication module, between policy evaluation and storage, between the key service and storage, and between the audit subsystem and the log store. Each boundary requires verification of identity and integrity.

STRIDE summary. Spoofing is addressed by workload identity and strong human authentication. Tampering is addressed by authenticated encryption and signed logs. Repudiation is addressed by comprehensive audit events. Information disclosure is addressed by encryption and output filtering. Denial of service is addressed by replication and capacity planning. Elevation of privilege is addressed by policy scoping and two-person approval for policy changes.

Residual risks. A compromised vault administrator may still read many secrets. A workload that legitimately holds a credential can leak it. A bug in a client library may write a secret to a log. These risks justify narrow policies, short leases, and log monitoring.

## Availability and disaster recovery

A vault is a critical service. Deployments use clusters so that the failure of one node does not stop retrievals. Replication across sites protects against regional failure, but it introduces a consistency decision. If a secret is rotated in one site and a client reads from another, the client may receive an old value. Systems must define acceptable staleness and handle rotation carefully.

Recovery exercises should include unsealing. Organizations sometimes discover after an incident that the key holders are no longer available or that the backup of key shares cannot be read. Test unsealing in a lab on a schedule, using synthetic key shares.

Availability must not be achieved by creating an unauthenticated read path. A common failure is a break-glass script that reads secrets directly from storage when the vault is down. That script becomes a permanent bypass. The correct approach is a designed emergency path with its own controls; see `[[20-Emergency-Access]]`.

## Common mistakes

Mistake one: storing the encryption keys beside the encrypted secrets. This removes the benefit of encryption against storage theft.

Mistake two: allowing the same identity to both unseal the vault and read secrets. This concentrates too much power in one role.

Mistake three: granting broad listing rights. The ability to enumerate secret paths reveals the structure of the environment.

Mistake four: ignoring lease expiry. A credential that is returned but never revoked remains usable indefinitely at the target.

Mistake five: treating the vault as a backup system. A vault is not a general file store, and putting large or unrelated data in it complicates protection and recovery.

## Advanced considerations

Dynamic secret engines are the most important advanced feature. A database secret engine creates a temporary account with defined privileges, issues credentials, and revokes them at lease end. This eliminates static database passwords from application configuration. Similar engines exist for cloud platforms, secure shell certificates, and tokens.

Certificate issuance turns the vault into a short-lived certificate authority. A workload requests a certificate, the vault signs it with a protected private key, and the target validates it. This avoids distributing a reusable password and supports mutual authentication.

Multi-cloud designs place a vault in each platform and replicate policies rather than secrets. Replication of secret material across providers increases exposure, so many organizations keep secrets local and share only metadata and audit events.

At scale, secret paths become a naming problem. A clear hierarchy such as environment, platform, application, and purpose makes policies readable and reduces mistakes. A poorly designed path structure leads to broad wildcards, which weaken access control.

## Background: how secret storage evolved

Secret storage has followed a clear path. Early applications embedded credentials directly in source code. This was convenient and dangerous, because source control preserved every value forever and every developer could read it. The next step moved secrets into configuration files outside the code. This reduced exposure slightly but created a new problem: configuration files were copied into deployment packages, container images, and backups.

Environment variables became a popular improvement. A secret supplied at run time is not stored in the image, which fits container workflows. However, environment variables are visible to other processes in some environments, appear in crash dumps, and are often printed by debugging tools. They solve storage but not access control or rotation.

The vault model appeared to address the full problem. A central service holds secrets under encryption, authenticates every caller, evaluates policy, records every operation, and can change values automatically. The application authenticates with a platform-issued identity rather than a stored password. This removes the circular dependency of needing a secret to fetch a secret.

The latest step is dynamic issuance. Instead of storing a value, the vault creates one for each request and revokes it when the lease ends. This changes the architecture from a secure store to a secure issuer. The distinction matters because an issuer has no long-lived secret to leak, but it depends heavily on the availability and correctness of its revocation mechanism.

## Unsealing and key custody

Many vaults start in a sealed state after a restart. In this state, stored data cannot be decrypted because the master key is not available. Unsealing reconstructs the master key from a threshold of key shares held by different custodians. This is a deliberate design choice: it prevents an attacker who obtains a single backup of storage from decrypting it.

Key custody design must answer several questions. How many shares are required? Who holds them? What happens if a custodian leaves? How are shares stored so that they survive a disaster but cannot be copied easily? A common pattern uses five shares with a threshold of three, so that three custodians can recover the system while no two can act alone.

The unsealing role should be separate from the secret-reading role. A person who can unseal the vault should not automatically be able to read every secret. This separation of duties limits the damage from a compromised administrator account.

Unsealing procedures need regular testing. Organizations sometimes discover during an outage that key shares were stored on a device that has been replaced, or that former custodians are no longer reachable. A quarterly lab test with synthetic shares is a small cost compared with a failed recovery.

## Practical example: reviewing a synthetic vault policy

This example checks a policy document for broad access patterns. It reads no secrets and contacts no vault.

Purpose: detect policy mistakes that would expose many secrets at once.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Flag broad patterns in a synthetic vault policy document."""
import json
import os
import sys

BROAD_PATHS = {"lab/*", "lab/pam/*", "*"}


def review(policy):
    """Return findings for a policy dictionary."""
    findings = []
    paths = policy.get("paths", [])
    if not paths:
        findings.append("policy grants no paths")
    for entry in paths:
        path = entry.get("path", "")
        if path in BROAD_PATHS or path.endswith("/*/*"):
            findings.append(f"{path}: overly broad path")
        operations = set(entry.get("operations", []))
        if "*" in operations:
            findings.append(f"{path}: wildcard operation")
        if "list" in operations and path in BROAD_PATHS:
            findings.append(f"{path}: broad listing right")
    return findings


def main():
    path = os.environ.get("PAM_LAB_POLICY")
    if not path:
        print("Set PAM_LAB_POLICY to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        policy = json.load(handle)
    findings = review(policy)
    print(f"Findings: {len(findings)}")
    for finding in findings:
        print(finding)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script rejects wildcard paths, wildcard operations, and broad listing rights. Listing is treated separately because the ability to enumerate secret paths reveals the shape of the environment even when values remain hidden. Empty policies are also flagged, because they usually indicate a configuration mistake rather than a deliberate decision.

Execution. Create a synthetic JSON policy with a `paths` list, set `PAM_LAB_POLICY`, and run `python3 policy_review.py`.

Expected output format. A count of findings followed by one line per finding. Exact numbers depend on the input, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error. Missing fields are treated as empty and reported.

Security considerations. The policy file is not secret, but it describes access to secrets. Store it in a controlled location. Never include token values in it.

Limitations. The checker uses simple string patterns. A path that is narrow in text may still expose many secrets if the naming hierarchy is poorly designed. Human review remains necessary.

Testing. Create a policy with one narrow path and one wildcard path. Confirm one finding. Add a wildcard operation and confirm a second finding.

## A synthetic operational scenario

A lab application needs a database password. It starts with a platform-issued identity token and asks the vault for the secret at a specific path. The vault authenticates the token with the issuing platform, evaluates a policy that permits only this role to read this path, and creates a lease of fifteen minutes. The application receives the value in memory and never writes it to disk.

At the same time, a rotation worker changes the stored value on a daily schedule. Because the application reads from the vault at start-up and refreshes on a short cycle, the change causes no outage. An auditor later examines the vault log and sees the retrieval, the policy decision, and the rotation result, all tied to the same secret path.

Now consider a mistake in the policy. If the role had been granted a wildcard path, the application could read every secret under that prefix. A compromise of the application would then expose far more than the database password. This is why the policy checker in the practical example matters: it catches the mistake before deployment.

## Audit and compliance view

Vault logs should answer who accessed which secret, when, from which workload, under which policy, and with what result. They should also record policy changes, rotation events, unsealing operations, and failed attempts. Because the vault is a high-value target, logs should be forwarded to a separate system immediately.

NIST SP 800-53 controls for audit and for protection of information at rest support this design, and NIST SP 800-57 provides key management guidance. Auditors commonly test whether any account can read all secrets, whether old secret versions remain accessible, and whether unsealing requires multiple people. A well-designed vault makes these tests straightforward.

## Key takeaways

1. A vault is defined by its access model and audit model, not merely by encryption at rest.
2. Encryption keys must be protected separately from encrypted secrets.
3. Policies are deny by default and bind secrets to roles, operations, and conditions.
4. Leases bound credential lifetime and require reliable expiry.
5. Availability must be achieved without creating an unauthenticated bypass.
6. Dynamic secrets and short-lived certificates reduce long-lived credential risk.

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault: Secrets Engines](https://developer.hashicorp.com/vault/docs/secrets) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault: Policies](https://developer.hashicorp.com/vault/docs/concepts/policies) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: SC-28 Protection of Information at Rest](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 3 Data Protection](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Credential Access Tactic](https://attack.mitre.org/tactics/TA0006/) — MITRE. Accessed 2026-11-27.
