---
title: CIS Control 16 — Application Software Security
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-16
  - application-security
  - sdlc
  - secure-coding
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 16: Application Software Security

> [!info]+ Key idea
>
> CIS Control 16 asks an organization to manage the security life cycle of in-house developed, hosted, or acquired software so weaknesses are prevented, detected, and remediated before they affect the enterprise.

> [!note]+ Naming note
>
> The file name uses the earlier label "Secure Account Practices." In v8.1, Control 16 is Application Software Security. Account practices sit in Controls 5 and 6, covered in [[13-Control-05-Access-Control-Management]] and [[14-Control-06-Access-Control-Administration]].

## Purpose and scope

The official description of Control 16 asks the organization to manage the security life cycle of software that is developed in house, hosted, or acquired. The goal is to prevent, detect, and remediate security weaknesses before they affect the enterprise.

This Control covers the whole life cycle. It starts with requirements and design. It continues through coding, testing, deployment, and maintenance. It includes third-party components and acquired products.

The Control matters because applications are a major attack surface. A flaw in a web application can expose data directly. A vulnerable library can affect many products at once. A secret embedded in code can give an attacker production access.

## Threat scenarios

1. A web application accepts user input without validation. An attacker injects a command.
2. A developer commits an API token to a public repository. An attacker uses it.
3. A dependency has a known flaw. Nobody tracks the version, so the flaw ships.
4. An acquired product ships with an insecure default configuration.
5. A change bypasses review and introduces an authorization flaw.

Control 16 addresses these through process, tooling, and review at each stage.

## The secure development lifecycle

The lifecycle has six stages. Each stage has a security activity.

1. Requirements. Define security requirements alongside functional ones.
2. Design. Threat model the design and identify trust boundaries.
3. Implementation. Use secure coding standards and reviewed components.
4. Verification. Run static analysis, dependency scanning, and testing.
5. Deployment. Harden configuration and manage secrets.
6. Maintenance. Monitor, patch, and respond to reports.

```mermaid
flowchart TD
  A["Requirements"] --> B["Threat model"]
  B --> C["Secure implementation"]
  C --> D["Static and dependency analysis"]
  D --> E["Security testing"]
  E --> F["Secure deployment"]
  F --> G["Monitoring and patching"]
  G --> H["Lessons back to requirements"]
  H --> A
```

The loop returns lessons to requirements. A flaw found in production should change future design rules.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Define secure development practices | Approved SDLC standard |
| Train | Train developers in secure coding | Course records |
| Threat model | Model threats for new designs | Threat model document |
| Analyze | Run static and dynamic analysis | Tool reports |
| Dependencies | Track and scan components | Bill of materials and scan report |
| Test | Perform security testing | Test report |
| Secrets | Keep secrets out of code | Scan results and vault policy |
| Remediate | Fix findings before release | Ticket history |
| Acquired software | Review third-party products | Evaluation record |

The official document gives numeric identifiers. This note does not reproduce them.

### Key practices

- Input validation and output encoding.
- Parameterized database queries.
- Authorization checks on every request.
- Secure session handling.
- Cryptography used correctly.
- Error messages that do not leak internals.
- Logging without sensitive data.
- Dependency pinning and scanning.

For deeper web application detail, use the OWASP module in this vault. See `OWASP/02-Secure-Development-Lifecycle.md` and `OWASP/04-OWASP-Top-10-2025-Overview.md`.

## Implementation steps

1. Write secure coding standards.
2. Train developers by role.
3. Add security requirements to templates.
4. Threat model new features.
5. Integrate static analysis into the build.
6. Generate and scan a software bill of materials.
7. Run dynamic tests in a lab.
8. Block releases with unfixed critical findings.
9. Manage secrets through a vault.
10. Review acquired software before adoption.

Step 5 works only if developers act on results. A scanner that floods the team with low-value findings will be ignored. Tune rules.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Static analysis | Semgrep, Bandit | Find code patterns |
| Dependency scanning | OWASP Dependency-Check | Find vulnerable components |
| SBOM | CycloneDX, SPDX | Record components |
| Dynamic testing | OWASP ZAP | Test running applications |
| Secrets scanning | Git history scanners | Find committed secrets |
| Threat modeling | OWASP Threat Dragon | Document threats |

## Linux implementation

The following Python example performs a simple synthetic check for hard-coded secrets in source files. It is an educational aid, not a full scanner.

```python
#!/usr/bin/env python3
"""Scan synthetic source files for obvious secret patterns."""
from pathlib import Path
import re

ROOT = Path("./synthetic-src")
PATTERN = re.compile(r"(api_key|password|token)\s*=\s*['\"][A-Za-z0-9]{8,}['\"]")

def scan(root):
    findings = []
    for path in root.rglob("*.py"):
        for number, line in enumerate(path.read_text(encoding="utf-8").splitlines(), 1):
            if PATTERN.search(line):
                findings.append(f"{path}:{number}")
    return findings

if __name__ == "__main__":
    found = scan(ROOT)
    print("findings:", len(found))
    for item in found:
        print(item)
```

Purpose. The script demonstrates a simple secret pattern scan. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. The regular expression looks for assignment of a long literal to a key-like name. `rglob` walks the tree. Execution. Create `synthetic-src` with a sample file, then run `python3 secret_scan.py`. Expected output. A finding count and file positions. Error handling. The example assumes readable UTF-8 files. Security considerations. The code never prints the secret value. Do not run it on real repositories without authorization. Limitations. The pattern misses many real secrets and flags false positives. Validation. Add a synthetic line with `api_key = "SYNTHETIC123"` and confirm a finding. Code status: NOT_TESTED.

## Windows implementation

PowerShell can check a build pipeline log for a synthetic marker.

```powershell
# Search a synthetic build log for a security gate marker.
Select-String -Path .\build.log -Pattern 'SECURITY_GATE_FAILED' |
  Select-Object LineNumber, Line |
  Format-Table -AutoSize -Wrap
```

Run it in a lab. A real pipeline should fail the build, not only write a log line.

## Cloud implementation

Cloud application security includes secret stores and build pipelines. A synthetic policy record follows.

```json
{
  "application": "synthetic-web",
  "sbom_enabled": true,
  "secret_store": "managed-vault",
  "static_analysis": "required",
  "critical_findings_block_release": true,
  "owner": "lab-team"
}
```

Use real provider settings for production. Keep tokens in a vault.

## Verification and monitoring

Verification asks whether the pipeline actually blocks bad code. Test with a synthetic vulnerable snippet in a lab branch and confirm the build fails.

Monitoring should track four metrics.

1. Percentage of builds running analysis.
2. Critical findings older than a target age.
3. Components without a known version.
4. Secrets detected in commits.

> [!warning]+ Analysis is not proof of security
>
> A clean static scan does not find design flaws. Pair tooling with threat modeling and testing.

## Common mistakes

- Scanning only at release time.
- Ignoring dependency updates.
- Storing secrets in configuration files.
- Treating acquired software as inherently safe.
- Skipping threat modeling for small changes.

## Limitations

Application security requires judgment. Automated tools find patterns, not intent. A small team should prioritize the highest-risk applications first.

## Related controls

Control 2 inventories software. Control 4 secures runtime configuration. Control 7 tracks vulnerable versions. Control 10 protects running applications. Control 15 evaluates acquired software. Control 18 tests applications as an attacker.

Read [[10-Control-02-Software-Inventory]], [[23-Control-15-Firewall-Configuration]], and [[26-Control-18-Security-Awareness-Training]] in this domain.

## Advanced application security operations

### Threat modeling in practice

A threat model names the important assets, trust boundaries, and likely attackers. A simple method asks four questions for each feature. What do we protect? Where are the boundaries? What can go wrong? How do we detect it?

A synthetic record follows.

```text
feature: synthetic file upload
asset: uploaded documents
boundary: internet to application
threats: malicious file, oversized file, unauthorized download
controls: type check, size limit, authorization check, scan
```

Use real tools and methods for production work. The example shows the structure, not a complete model.

### Building gates into the pipeline

A gate is a check that can stop a release. Useful gates include a passing static analysis job, a clean dependency scan, a secret scan, and a passing test suite.

A gate that always passes is useless. A gate that blocks every release will be bypassed. Tune thresholds with real data. Start with a warning stage before enforcing a hard block.

### Software bill of materials

A software bill of materials, often abbreviated SBOM, lists the components in a product. CycloneDX and SPDX are common formats. An SBOM makes a new vulnerability actionable because it says which products contain the affected component.

Generate an SBOM for each release. Store it with the release artifacts. Compare it against vulnerability feeds when a new advisory appears.

### Secret management

Secrets should never live in source code. Use a vault or a managed secret store. Inject secrets at runtime. Rotate them when a developer leaves or when a leak is suspected.

A secret scanner in the pipeline catches accidental commits. It should run on every branch, not only the main branch.

### Acquired software review

Acquired software needs the same scrutiny as in-house code. Ask about secure development practices, update policy, default settings, and vulnerability response. Review the configuration after installation. An insecure default can undo the vendor's good work.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — OWASP Foundation. Accessed 2026-11-27.
- [CycloneDX specification](https://cyclonedx.org/specification/overview/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
