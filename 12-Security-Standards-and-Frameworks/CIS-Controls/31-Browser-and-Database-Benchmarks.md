---
title: Browser and Database Benchmarks
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - browser-hardening
  - database-security
  - cis-benchmarks
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/cis-controls-list
---

# Browser and Database Benchmarks

This note explains Benchmark-style hardening for web browsers and database systems. It covers why these products matter, common setting categories, delivery methods, and verification. It does not reproduce official Benchmark text.

> [!info]+ Key idea
>
> Browsers are the front door to web threats and databases hold high-value data. Hardening them applies the same pattern as other products: choose the right guide, test a profile, deploy, and verify.

## Why browsers matter

A browser runs untrusted content from the internet. It holds cookies and tokens that grant access to corporate services. A weak browser configuration can leak credentials or allow unwanted downloads.

Browser hardening connects directly to CIS Control 9. Control 9 covers email and web browser protections. Benchmark-style settings provide one way to implement the browser part.

### Common browser setting categories

- Automatic updates and version currency.
- Extension and plugin control.
- Download restrictions.
- Safe browsing features.
- Password manager behavior.
- Pop-up and redirect handling.
- Certificate and TLS behavior.
- Enterprise policy enforcement.

A synthetic policy summary follows.

```json
{
  "profile": "synthetic-workstation",
  "auto_update": true,
  "extension_allowlist": true,
  "block_unauthorized_downloads": true,
  "safe_browsing": true,
  "owner": "lab-team"
}
```

These values are illustrative. Use real browser policy documentation for production settings.

## Browser delivery and verification

Enterprise browsers support central policy. Use the browser vendor's policy templates or MDM settings. Avoid hand-editing user profiles because users can change them.

Verification asks whether policy reached the browser. A common method is to open the browser's internal policy page and confirm the settings. A scripted method reads registry or configuration values.

```powershell
# Check a synthetic browser policy value on a Windows lab host.
$path = 'HKLM:\SOFTWARE\Policies\ExampleBrowser'
$value = Get-ItemProperty -Path $path -ErrorAction SilentlyContinue
if ($value -and $value.AutoUpdateEnabled -eq 1) {
  Write-Output 'PASS auto_update_enabled'
} else {
  Write-Output 'FAIL auto_update_enabled'
}
```

Run it in a lab. Replace the path with the real vendor policy key for actual work.

## Why databases matter

Databases store structured data, often with high confidentiality requirements. A weak database configuration can expose records directly or allow an attacker to escalate privileges.

Database hardening connects to Control 3 for data, Control 4 for configuration, and Control 8 for audit logs.

### Common database setting categories

- Authentication mode and password policy.
- Default accounts and passwords.
- Network exposure and listener configuration.
- Encryption at rest and in transit.
- Audit logging.
- Backup configuration.
- Privilege assignment.
- Patch level.

A synthetic database setting record follows.

```yaml
# Synthetic database baseline, not official Benchmark text.
profile: lab-server
authentication: integrated-or-strong
default_accounts: disabled
listener_bind: internal-interface-only
encryption_in_transit: required
audit_logging: enabled
backup_isolation: true
```

Use official Benchmark documents and vendor guidance for exact settings.

```mermaid
flowchart TD
  A["Choose product and version"] --> B["Select browser or database Benchmark"]
  B --> C["Define lab baseline"]
  C --> D["Apply through central policy or config"]
  D --> E["Test application behavior"]
  E --> F{"Acceptable?"}
  F -->|"no"| G["Adjust or record exception"]
  F -->|"yes"| H["Deploy and verify"]
  G --> C
  H --> I["Monitor version and drift"]
```

The diagram shows the same lifecycle used for other products. Version monitoring matters because both browsers and databases change quickly.

## Database verification

Verification checks both configuration and behavior. A configuration export shows settings. A test query confirms that audit logging records access.

The following Python script parses a synthetic YAML-like settings file using only string operations. It flags missing keys.

```python
#!/usr/bin/env python3
"""Check synthetic database baseline keys without external libraries."""
from pathlib import Path

REQUIRED = ["authentication", "listener_bind", "encryption_in_transit", "audit_logging"]

def missing(path):
    text = Path(path).read_text(encoding="utf-8")
    present = set()
    for line in text.splitlines():
        if ":" in line and not line.lstrip().startswith("#"):
            present.add(line.split(":", 1)[0].strip())
    return [key for key in REQUIRED if key not in present]

if __name__ == "__main__":
    print("missing:", missing("synthetic-db-baseline.yaml"))
```

Purpose. The script finds required keys absent from a synthetic baseline file. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. The parser reads lines and collects keys before a colon. It ignores comment lines. Execution. Save a synthetic YAML file and run `python3 db_keys.py`. Expected output. `missing: []` when all keys exist. Error handling. A missing file raises an error. Security considerations. Do not store real credentials in the file. Limitations. The parser is simplistic and does not validate YAML syntax. Validation. Remove one key and confirm it appears in the output. Code status: NOT_TESTED.

## Common mistakes

- Hand-editing browser profiles that policy later overwrites.
- Allowing all extensions by default.
- Exposing a database listener to the internet.
- Enabling audit logging without forwarding logs.
- Forgetting to patch after hardening.

## Limitations

Browsers change versions rapidly. A policy valid in one release may change. Databases may have application-specific requirements that conflict with strict settings. Coordinate changes with application owners.

## Related notes

Read [[27-CIS-Benchmarks-Architecture]], [[28-Level-1-and-Level-2-Recommendations]], [[17-Control-09-Email-Protection]], [[11-Control-03-Data-Management]], and [[33-Configuration-Drift-and-Exceptions]] in this domain. For web application depth see `OWASP/39-Security-Headers-and-CSP.md`.

## Detailed browser and database practice

### Browser profile design

A browser profile should match how people work. A general staff profile blocks risky extensions and enforces updates. A developer profile may allow local development extensions under strict conditions. An administrator profile should be separate from daily browsing.

A synthetic profile record follows.

```json
{
  "profile": "synthetic-admin-browser",
  "extension_mode": "block-all",
  "downloads": "block-untrusted",
  "separate_from_daily_use": true,
  "update": "automatic"
}
```

Values are illustrative. Use real vendor policy keys in production.

### Extension governance

Extensions are code running inside the browser. An allowlist is the strongest control. Where an allowlist is not practical, review installed extensions on a schedule and remove unused ones.

A request process keeps the allowlist current. Without one, users seek workarounds.

### Database hardening sequence

A useful sequence follows.

1. Inventory database instances from Control 1.
2. Identify data classification from Control 3.
3. Review accounts and privileges.
4. Change default credentials.
5. Restrict network listeners.
6. Enable encryption and audit logging.
7. Confirm backup coverage.
8. Test application function.
9. Deploy.
10. Verify with a report.

Order matters. Changing network listeners before confirming application dependencies can break services.

### Database audit logging

Log authentication, privilege changes, schema changes, and access to sensitive tables. Do not log full query bodies if they contain personal data. Send logs to the central store from Control 8.

### Verification

A configuration export shows settings. A test query shows behavior. Combine both. A useful test confirms that an unauthorized account is denied and that the denial is logged.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [Chrome Enterprise policy list](https://chromeenterprise.google/policies/) — Google. Accessed 2026-11-27.
- [Microsoft Edge policy documentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies) — Microsoft. Accessed 2026-11-27.
- [OWASP Secure Configuration Guide](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
