---
title: Insecure Default Permissions
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Insecure Default Permissions

> [!info]+ Key idea
>
> Insecure default permissions occur when a system ships with access rights that are too broad. Users often accept defaults, so a permissive setting becomes the effective policy across every installation.

## Introduction

Defaults are powerful. Most users never change them. If a product installs with a world-readable configuration file, a public administrative endpoint, or a database role with full rights, the default becomes the security posture of the whole deployment.

The common weakness identifier is CWE-732, Incorrect Permission Assignment for Critical Resource. OWASP and CIS Benchmarks both emphasize secure defaults.

> [!warning+] Authorized practice only
>
> Inspect permissions only in lab systems or systems you administer. Never scan or probe production defaults without permission.

## Where insecure defaults appear

1. Filesystem permissions on configuration and secret files.
2. Database user roles with broad privileges.
3. Cloud storage buckets open to the public.
4. Default admin accounts with well-known credentials.
5. Framework debug or admin consoles enabled by default.
6. Open network ports and services bound to all interfaces.
7. API routes that allow all callers unless configured otherwise.
8. Container images running as root.
9. Logging that writes sensitive data to world-readable paths.
10. Directory listings enabled on web servers.

## Principles for secure defaults

1. Deny by default. No rule means no access. See [[29-Deny-by-Default]].
2. Least privilege. Grant the minimum rights needed to start.
3. Fail closed. A missing configuration must not open access.
4. Explicit over implicit. Require the administrator to opt in to broader access.
5. Safe for the common case. The default should work without weakening security.

> [!important]+ Installation should not grant administrator rights by default
>
> An application installer often creates a service account. That account should have only the permissions the application needs. Broad database rights are a common starting mistake.

## Examples

### Filesystem permissions

Purpose: check that a synthetic configuration file is not world-readable.

Prerequisites: a Linux shell in an isolated lab directory.

Dependencies: standard shell tools.

```bash
# Create a synthetic configuration file and check its mode
mkdir -p /srv/default-lab
printf 'synthetic configuration value\n' > /srv/default-lab/app.conf
chmod 600 /srv/default-lab/app.conf
stat -c '%a %n' /srv/default-lab/app.conf
find /srv/default-lab -type f -perm -o+w -print
```

Explanation: `chmod 600` gives the owner read and write only. `stat` prints the numeric mode. `find` with `-perm -o+w` lists files writable by others. The expected result is no output from `find`.

Expected output format: a line such as `600 /srv/default-lab/app.conf`. The exact output depends on the environment and is not captured evidence.

Common errors: using `chmod 777` during setup and forgetting to restore; copying files from a shared location with inherited modes.

Security considerations: files that hold secrets, keys, or tokens deserve mode 600 and a dedicated owner.

Limitations: filesystem modes do not protect against a compromised root process. Combine with other layers.

Testing: add a synthetic world-writable file and confirm `find` reports it.

### Database role

```sql
-- Synthetic least-privilege role for a lab application
CREATE ROLE app_reader LOGIN PASSWORD 'synthetic-placeholder';
GRANT CONNECT ON DATABASE labdb TO app_reader;
GRANT USAGE ON SCHEMA app TO app_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_reader;
```

Purpose: create a read-only application role.

Prerequisites: a lab PostgreSQL database.

Explanation: the role can connect and read tables but cannot insert, update, or delete. In production, supply the password through a secret manager, never in a note or a source file. The placeholder shown is synthetic and not a real credential.

Expected output: the role is created and can run SELECT.

Common errors: granting `ALL PRIVILEGES` by default; reusing a superuser for the application.

Security considerations: separate read and write roles where the application supports it. Rotate credentials through a secret manager.

Limitations: table-level grants do not restrict rows. Combine with row-level security for tenant isolation.

Testing: attempt an INSERT as the synthetic role and confirm it fails.

### Deny-by-default API configuration

```python
# Synthetic DRF settings with a restrictive default, no real credentials
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

Explanation: every view requires authentication unless it explicitly overrides the setting. Purpose: prevent an accidental public endpoint.

Expected output: unauthenticated requests receive 401 or 403.

Common errors: setting default to `AllowAny` and relying on developers to add checks.

Security considerations: combine with object-level checks. Authentication alone is not authorization.

Limitations: public endpoints must be marked explicitly. Keep that list small and reviewed.

Testing: register a synthetic view without permissions and assert anonymous access is denied.

## Default accounts and credentials

Many appliances and applications ship with a default administrator account. If the product does not force a password change at first login, that account remains a predictable entry point.

Controls:

1. Force a password change on first use.
2. Disable default accounts after initial setup.
3. Require a unique administrator username.
4. Block known default credentials at login.
5. Alert on use of a default account after setup.

Use synthetic credentials in labs. Never record real credentials in notes.

## Cloud and infrastructure defaults

Cloud storage buckets often start private, but misconfiguration can make them public. Review:

- Bucket access policies and block-public-access settings.
- Security groups and network access control lists.
- Identity and access management roles attached to compute instances.
- Container images that run as root.
- Logging and monitoring enabled by default.

Infrastructure as code helps because the desired state is versioned and reviewed. Add policy checks that reject overly broad rules.

## Auditing defaults

A practical audit checks the following:

1. List accounts with administrative roles and verify each is intentional.
2. Find files and directories writable by others.
3. Find services bound to all interfaces without a firewall.
4. Find storage resources with public access.
5. Find database roles with broad privileges.
6. Find debug endpoints reachable in production.
7. Compare installed configuration with a hardened baseline.

CIS Benchmarks provide baselines for many platforms. See references.

## Engineering guidance

1. Write configuration templates with safe defaults.
2. Add automated tests that assert restrictive defaults.
3. Treat any broadening of rights as a reviewed change.
4. Document why an exception exists and when it expires.
5. Re-audit defaults after upgrades, because products may change them.

```python
# Synthetic default-configuration test
def test_default_permission_is_authenticated():
    setting = REST_FRAMEWORK["DEFAULT_PERMISSION_CLASSES"]
    assert "rest_framework.permissions.IsAuthenticated" in setting
    assert "rest_framework.permissions.AllowAny" not in setting
```

Explanation: the test prevents a permissive default from being merged. Expected output: the assertion passes with the shown settings.

## Summary

Insecure default permissions happen when a product ships with rights that are too broad and users accept them. Secure defaults deny by default, use least privilege, fail closed, and require explicit opt in for broader access. Check files, database roles, API settings, default accounts, cloud resources, and container settings. Automate baseline tests and re-audit after upgrades.

## Standards Mapping

CWE-732 covers incorrect permission assignment for critical resources. OWASP Top 10 A05 covers security misconfiguration. CIS Benchmarks provide hardened baselines for many platforms.

## Baseline Management

A baseline is a documented set of secure settings. Compare each installation with the baseline at deployment and after upgrades. Automate the comparison so drift is detected.

Baselines should cover file modes, service accounts, network bindings, database roles, and public storage settings. Keep exceptions explicit and time-limited.

> [!important+] Upgrades can reset defaults
>
> After an upgrade, re-check the baseline. A product may change a default or reintroduce a permissive setting.

## Secure Installation Checklist

1. Change or disable default accounts.
2. Create a dedicated service account with minimum rights.
3. Set restrictive file and directory modes.
4. Disable debug endpoints and development consoles.
5. Bind management interfaces to localhost or a management network.
6. Confirm storage is private.
7. Enable audit logging.
8. Verify with the baseline test.

## Common Mistakes and Misconceptions

Mistake one: using a superuser for the application.

Mistake two: making configuration files world-readable.

Mistake three: leaving a default administrator password.

Mistake four: assuming a private cloud bucket stays private after a policy edit.

Mistake five: skipping the post-upgrade check.

## Review Questions

1. Which CWE covers broad permission assignment?
2. What should a baseline include?
3. Why re-check after upgrades?
4. Name three installation checklist items.

## Additional Practical Example: Baseline Test

```python
# Synthetic baseline check, no real credentials
def check_baseline(settings):
    failures = []
    if settings.get("debug"):
        failures.append("debug enabled")
    if settings.get("db_role") == "superuser":
        failures.append("excessive database role")
    if settings.get("default_admin_password"):
        failures.append("default credential")
    return failures
```

Explanation: the function reports baseline violations.

Expected output: a list of strings.

Testing: assert a hardened setting returns an empty list.

## References

- [CWE-732: Incorrect Permission Assignment for Critical Resource](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-27.
- [OWASP Top 10: A05 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [PostgreSQL GRANT documentation](https://www.postgresql.org/docs/current/sql-grant.html) — PostgreSQL Global Development Group. Accessed 2026-11-27.
