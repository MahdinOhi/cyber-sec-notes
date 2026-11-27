---
title: Dependency Scanning
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - dependency-scanning
  - supply-chain
  - sbom
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-dependency-check/
  - https://cheatsheetseries.owasp.org/cheatsheets/Dependency_Graph_SBOM_Cheat_Sheet.html
---

# Dependency Scanning

> [!info]+ Key idea
>
> Dependency scanning compares the libraries in your project against public vulnerability data. The scan produces candidates; a review process turns candidates into decisions and fixes.

## Introduction

A modern application is mostly third-party code. A Python service may depend on a web framework, a database driver, a serialization library, and dozens of transitive packages. If one package has a published vulnerability, the application inherits the risk.

Dependency scanning is the practical activity of finding those packages. [[31-Dependency-Check]] explains the tool architecture. This note focuses on the workflow around the tool: how to declare dependencies, run a scan, interpret results, remediate, and verify.

> [!note]+ What a scan proves
>
> A scan proves that, at a point in time and with a particular data snapshot, the tool identified a set of components and matched some of them to published vulnerabilities. It does not prove absence of risk.

## The Scanning Workflow

A useful programme has five stages.

1. Inventory. Record the components and versions used by the application.
2. Scan. Run a tool against build output or manifests with fresh data.
3. Triage. Confirm identification, reachability, and applicability.
4. Remediate. Upgrade, remove, or mitigate.
5. Verify. Rescan and confirm that the change did not break the application.

```mermaid
flowchart TD
  A["Declare dependencies"] --> B["Generate inventory and SBOM"]
  B --> C["Run scanner with fresh data"]
  C --> D["Triage findings"]
  D --> E{"Action needed?"}
  E -->|no| F["Document acceptance"]
  E -->|yes| G["Upgrade remove or mitigate"]
  G --> H["Run functional tests"]
  H --> C
  F --> I["Evidence record"]
```

The diagram shows the loop. Verification returns to the scanner because a fix must be confirmed by a new scan. Functional tests sit in the loop because a dependency upgrade can break behaviour.

## Declaring Dependencies

A scan is only as good as the dependency declaration. Pin versions, keep a lock file, and commit it. A floating version such as `>=1.0` makes builds non-reproducible and makes scan results hard to interpret.

### Vulnerable Manifest

The following synthetic manifest represents a lab project with an old pinned version.

```text
requirements.txt (synthetic lab project)
web-framework==1.2.0
data-parser==0.4.1
legacy-helper==2.0.0
```

Explanation: the versions are synthetic. The point is that old pinned versions remain in the file until someone changes them. A scanner will report any published vulnerabilities matched to these components.

### Corrected Manifest

```text
requirements.txt (synthetic lab project after remediation)
web-framework==1.4.2
data-parser==0.6.0
```

Explanation: the corrected manifest upgrades two components and removes `legacy-helper` entirely. Removal is often the best remediation when a library is unused. Do not guess compatible versions in a real project; read the project's release notes and run tests.

Expected output format: a dependency file that resolves cleanly in a fresh environment. Error handling: a resolution error means the chosen versions conflict; consult the package metadata. Limitations: version numbers here are fictional. Code status: NOT_TESTED.

## Generating an Inventory

A software bill of materials (SBOM) is a structured list of components. It helps answer two questions quickly: what are we running, and are we affected by a newly announced vulnerability?

Common formats include CycloneDX and SPDX. Many language ecosystems have tools that generate these formats from lock files. Check the official tool documentation for current commands, because flags change between releases.

```bash
python -m pip install --user cyclonedx-bom
cyclonedx-py --help
```

Explanation: the first command installs a CycloneDX generator for Python environments. The second displays current usage. This note deliberately does not invent a generation command; use the flags shown by `--help` in your installed version.

> [!important]+ An SBOM is not a vulnerability report
>
> An SBOM lists what you have. A scanner tells you what is known to be wrong with it. Keep both. When a new CVE is published, the SBOM lets you check exposure before the next scheduled scan.

## Continuous Integration Configuration

The following YAML is an illustrative pipeline stage. Adapt it to your CI system and installed tool version.

```yaml
dependency-scan:
  stage: verify
  script:
    - dependency-check.sh --project local-lab --scan ./target --format JSON --out ./reports
    - python scripts/enforce_policy.py ./reports/dependency-check-report.json
  artifacts:
    paths:
      - ./reports/
  allow_failure: false
```

Explanation: the scanner writes a JSON report and a Python policy script decides whether the build passes. `allow_failure: false` makes the gate real. Use a local lab project and protected credentials.

Security considerations: the scan job needs outbound network access for data updates. Do not run it with production registry credentials. Limitations: this configuration does not warm the NVD cache; a fresh worker may be slow on first run. Code status: NOT_TESTED.

## Policy Script

A policy script converts a report into a decision. The following example uses synthetic data and the standard library.

```json
{
  "projectName": "local-lab-app",
  "dependencies": [
    {
      "fileName": "old-parser-1.0.jar",
      "vulnerabilities": [
        {"name": "CVE-2026-00001", "severity": "CRITICAL"},
        {"name": "CVE-2026-00002", "severity": "LOW"}
      ]
    },
    {
      "fileName": "accepted-helper-1.1.jar",
      "vulnerabilities": [
        {"name": "CVE-2026-00003", "severity": "HIGH"}
      ]
    }
  ]
}
```

```python
import json
import sys
from pathlib import Path

BLOCKING = {"CRITICAL", "HIGH"}
ACCEPTED = {"CVE-2026-00003"}  # synthetic, with a documented owner and date

def violations(report_path: Path) -> list:
    data = json.loads(report_path.read_text(encoding="utf-8"))
    found = []
    for dependency in data.get("dependencies", []):
        for item in dependency.get("vulnerabilities", []):
            identifier = item.get("name", "?")
            severity = item.get("severity", "").upper()
            if severity in BLOCKING and identifier not in ACCEPTED:
                found.append(f"{dependency.get('fileName', '?')}: {identifier} ({severity})")
    return found

if __name__ == "__main__":
    issues = violations(Path(sys.argv[1]))
    for issue in issues:
        print(f"blocking: {issue}")
    sys.exit(1 if issues else 0)
```

Explanation: the script reads a local report, treats critical and high findings as blocking, and skips one synthetic accepted identifier. It exits with status 1 when blocking issues exist, which makes it usable as a CI gate.

Expected output format: one `blocking:` line per issue and an exit code. This note does not print results because it was not executed. Error handling: invalid JSON raises `json.JSONDecodeError`; a missing argument raises `IndexError`. In production, validate arguments and catch parse errors. Limitations: the script uses severity only and does not consider reachability or whether a fix exists. Code status: NOT_TESTED.

Testing method: save the synthetic JSON and run the script. It should report two blocking issues: the critical and the high finding that is not in the accepted set. Then add the critical identifier to `ACCEPTED` and confirm that only one issue remains.

## Triage and Acceptance

A finding needs a decision. The decision has four options.

1. Upgrade to a fixed version. This is the preferred outcome.
2. Remove the dependency if it is unused.
3. Mitigate by limiting reachability, such as rejecting the input format that triggers the flaw.
4. Accept the risk temporarily with an owner and a review date.

An accepted finding is not ignored. It stays in a register with a reason. The acceptance set in the policy script must be generated from that register, not edited by hand in an emergency.

| Acceptance field | Purpose |
|---|---|
| Component and CVE | Identifies the finding |
| Reason | Records why it is not fixed now |
| Compensating control | Describes what limits exposure |
| Owner | Names the accountable person |
| Review date | Forces reassessment |

> [!warning]+ Acceptance expires
>
> A temporary acceptance that never expires becomes permanent. Set a review date and enforce it. When the date arrives, either fix the issue or renew the decision with a new reason.

## Verifying Remediation

After a fix, repeat three checks.

1. Rerun the dependency scan with fresh data and confirm that the finding is gone.
2. Run functional tests and confirm that the upgrade did not change behaviour.
3. Regenerate the SBOM and confirm that the inventory reflects the new version.

If the finding remains, the upgrade may not have applied. Check lock files, cached build layers, and container images. A surprising amount of scanning failure comes from scanning an old artifact.

## Common Mistakes

1. Scanning source code but not the built artifact that ships.
2. Ignoring transitive dependencies.
3. Blocking the build on every low-severity finding until the team disables the gate.
4. Accepting findings without an owner or a review date.
5. Treating a clean report as proof of supply-chain security.
6. Forgetting to regenerate the SBOM after a change.
7. Running scans only at release time, so new CVEs are missed between releases.

## Mapping to Standards

| Activity | OWASP area | Supporting project |
|---|---|---|
| Inventory | [[07-A03-2025-Software-Supply-Chain-Failures]] | [[31-Dependency-Check]] |
| Scanning | Supply-chain failures | [[30-SAMM]] Security Testing |
| Triage | Configuration and design | [[27-ASVS]] |
| Automation | Continuous verification | [[42-ZAP-Baseline-Scanning]] pattern |

## Scanning Different Ecosystems

Different languages expose dependency information in different ways. Knowing where to look prevents an empty scan.

- Python: lock files and installed environments. Scanners can inspect site-packages, a virtual environment, or a generated SBOM. Pin versions in a lock file.
- Java and JVM languages: JAR and WAR files, Maven and Gradle descriptors. Scan the built artifact because transitive dependencies are resolved at build time.
- JavaScript and TypeScript: package lock files and the `node_modules` tree. Scan the lock file for reproducibility and the installed tree for accuracy.
- Go: module files and the built binary. Module versions are recorded in the binary, which makes deployed artifact scanning practical.
- Ruby, PHP, and .NET: their respective lock files and package manifests. Check the tool documentation for supported analyzers.

A useful rule is to scan both the declaration and the artifact. The declaration tells you what you intended. The artifact tells you what you shipped. Differences between the two are a finding in their own right.

## Supply Chain Beyond CVEs

Known vulnerable versions are only one part of [[07-A03-2025-Software-Supply-Chain-Failures]]. A mature program also considers the following.

1. Provenance: can you trace a component back to its source and build?
2. Integrity: can you verify that the package you installed matches the published artifact?
3. Maintainer health: is the project maintained, and does it have a security policy?
4. Build pipeline: can an attacker change the build through a compromised runner or script?
5. License obligations: do the dependencies permit your intended use?

Dependency scanning does not answer these questions. A signed build and a verified checksum help with integrity. A vendor review helps with maintainer health. Hardened runners and pinned actions help with build security. Keep these activities separate but link their records to the same component inventory.

> [!note]+ Malicious packages are different
>
> A package published with malicious code may have no CVE at all. Scanning known vulnerabilities will not find it. Behavioural review, provenance checks, and limiting install scripts are the relevant controls.

## Setting Thresholds That Work

A gate that fails on everything is a gate that gets disabled. Choose thresholds with the team that must act on the results.

- Start by measuring without blocking. Collect one month of findings and see how many are actionable.
- Block on high severity findings that have a known fix. These are clear and fixable.
- Track high severity findings without a fix as accepted risks with a review date.
- Report lower severities as warnings with an owner, not as build failures.
- Review the threshold quarterly against the defect data.

The goal is a gate that changes behaviour. If a threshold produces ten blocking findings a day, nobody can keep up. If it produces none for a year, it is not measuring anything useful.

## A Complete Local Exercise

The following exercise ties the workflow together. It uses a synthetic project and a local environment.

1. Create a directory with a `requirements.txt` file containing synthetic pinned packages.
2. Create a virtual environment and install those packages from a local or approved index.
3. Generate an SBOM with a CycloneDX tool. Confirm that the output lists the installed components.
4. Run a dependency scan against the environment. Confirm that the report includes a scan timestamp.
5. Parse the report with the policy script from this note. Record which findings block.
6. Choose one synthetic finding, upgrade the dependency in the manifest, and reinstall.
7. Regenerate the SBOM and rescan. Confirm that the inventory changed.
8. Write a short record with the before and after states.

Expected result: a short evidence pack with a manifest, an SBOM, a report, and a decision record. This note does not claim that the exercise was executed here. Keep the exercise inside a local lab and use only synthetic components.

## Common Questions

How often should a scan run? On every dependency change and on a schedule. The scheduled run catches new CVEs that appear after the last code change.

Should developers run scans locally? Yes, for fast feedback. The authoritative gate still runs in CI with a warmed data cache.

What if a fix does not exist? Limit exposure, document acceptance with a review date, and monitor for a fix. Do not silently ignore the finding.

What if a scanner reports a component that is not used? Confirm that it is not present in the deployed artifact. If it is present but unreachable, record that reasoning and consider removing it to reduce future noise.

## Building an Inventory File

A simple inventory helps when no SBOM tool is available. The following script reads a requirements file and writes a JSON inventory. It uses only the standard library and synthetic data.

```python
import json
from pathlib import Path

def build_inventory(source: Path, target: Path) -> int:
    components = []
    for line in source.read_text(encoding="utf-8").splitlines():
        entry = line.strip()
        if not entry or entry.startswith("#"):
            continue
        name, separator, version = entry.partition("==")
        components.append({"name": name.strip(), "version": version.strip() if separator else "unpinned"})
    target.write_text(json.dumps({"components": components}, indent=2), encoding="utf-8")
    return len(components)

if __name__ == "__main__":
    total = build_inventory(Path("requirements.txt"), Path("inventory.json"))
    print(f"recorded {total} components")
```

Explanation: the script skips comments and blank lines, splits each pinned entry on `==`, and writes a JSON file. An unpinned entry is flagged in the output rather than guessed.

Expected output format: a console count and a JSON file with a `components` array. This note does not print results because it was not executed. Error handling: a missing file raises `FileNotFoundError`. Limitations: this handles only one pinning syntax and is not a full SBOM. Code status: NOT_TESTED.

Testing method: create a requirements file with two pinned packages and one comment. Confirm that the inventory contains two components and no comment.

## Evidence and Reporting

Every stage produces an artefact that can be reviewed. Keeping these artefacts together makes the workflow auditable.

| Stage | Artefact | What it proves |
|---|---|---|
| Inventory | SBOM or inventory JSON | What components were present |
| Scan | JSON report and console log | What the tool found and when |
| Triage | Decision record per finding | Why each finding was fixed or accepted |
| Remediation | Updated manifest and test output | What changed and that it works |
| Verification | Second scan report | That the finding is gone |

Store the artefacts with a consistent naming scheme that includes the date and the application version. Do not include credentials in logs. A report that cannot be reproduced has little value in an assessment.

This evidence supports [[27-ASVS]] verification and [[30-SAMM]] maturity scoring. It also supports the cross-framework mapping work described in `Security-Compliance/Cross-Framework-Mapping/`. Use path text for that cross-domain reference.

## Handling False Positives in Practice

A false positive is a finding that does not apply. Common causes include a wrong component identification, a vulnerable function that is never called, and a patched version reported under an old name.

To handle one, gather three facts: the exact component and version in the artifact, the vulnerable condition published in the advisory, and evidence that your application cannot reach that condition. Then write the decision and set a review date.

> [!important]+ Reachability is evidence, not assumption
>
> Saying "we do not use that feature" is not enough. Point to the code path or configuration that proves it. If you cannot, treat the finding as applicable until you can.

## Trade-offs

Scanning has costs. Data downloads take time. Findings need review. Gates can block releases. These costs are real, but they are small compared with shipping a known vulnerable component.

The main trade-off is between noise and coverage. A strict gate with broad rules generates noise that people learn to ignore. A narrow gate reduces noise but misses some findings. Start broad, measure, and narrow with documented rules rather than silent exclusions.

## Reading an Advisory

A scanner links a component to a vulnerability record. The review needs more than the severity score. Read the advisory and answer four questions.

1. Which versions are affected? Your installed version may be outside the range.
2. Which conditions trigger the flaw? A specific configuration or input may be required.
3. Is a fix available, and in which version?
4. Does the fix change behaviour that your application depends on?

Record the answers with the finding. A severity score alone cannot support a decision. Two findings with the same score can have very different implications for your application.

> [!important]+ Published does not mean exploited
>
> A published record does not prove that anyone is exploiting the flaw in your environment. Combine advisory data with threat intelligence and reachability before setting urgency. Keep the reasoning in the decision record.

## Keeping the Programme Alive

A scanning programme fails through neglect rather than through a single mistake. Keep three small habits.

1. Schedule a weekly data refresh and a monthly full scan of each deployed artifact.
2. Review the accepted-findings register at the same cadence and delete entries that no longer apply.
3. Run a remediation drill once a quarter: pick one finding, fix it in a branch, and verify the gate passes.

The drill matters because it tests the whole chain. A tool that has not been exercised under a fix may fail when a real incident occurs.

## Coordination with Vendors

For commercial software, you may not be able to upgrade a dependency yourself. Open a support case with the vendor and ask for a fixed version or a documented mitigation. Attach your SBOM so that the vendor can identify the exact component.

Track the case in the same register as internal findings. A vendor dependency without an owner is a gap that will be discovered during an audit. If the vendor cannot provide a fix, document the compensating control and the review date.

## Comparing Scanner Outputs

Two scanners can produce different results for the same project. This is normal. They use different data sources, identification logic, and ecosystems. Treat the difference as a question to investigate, not as proof that one tool is wrong.

When comparing, align the scope first. A scan of the source tree and a scan of the built artifact are not comparable. Align the data snapshot date as well. A finding published between two scans will appear in only one.

Use the overlap as high-confidence findings. Use the differences to improve coverage. If one tool reports a component the other misses, check whether your manifest or artifact exposes the evidence that tool needs.

## Recording Decisions in One Place

A decision register is the single source of truth for why a finding is open, fixed, or accepted. Keep it separate from the raw scanner report. The report changes with every run; the decision persists.

Each entry should link to a component, a vulnerability identifier, a severity, an owner, a decision, and a review date. Export the accepted set from the register for the policy script. Never edit the script as a substitute for a decision.

> [!important]+ A decision without an owner is not a decision
>
> If nobody is accountable, the finding will drift. Assign an owner and a date before closing any item.

## Final Checklist

Before closing a scanning cycle, confirm the following.

- The inventory matches the deployed artifact.
- The scan used fresh data and recorded its timestamp.
- Every blocking finding has a confirmed reachability assessment.
- Every accepted finding has an owner and a review date.
- Fixes were verified with a second scan and functional tests.
- The SBOM was regenerated after changes.

A cycle that skips the last step will report a fix that never reached the deployed artifact. This is a common and avoidable mistake.

## Summary

Dependency scanning is a workflow, not a command. Keep a reproducible inventory, scan with fresh data, triage with reachability in mind, remediate or accept with ownership, and verify with a second scan and functional tests.

## References

- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — OWASP. Accessed 2026-11-27.
- [OWASP Dependency Graph and SBOM Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Dependency_Graph_SBOM_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
- [CycloneDX Documentation](https://cyclonedx.org/docs/) — OWASP CycloneDX. Accessed 2026-11-27.
- [SPDX Specification](https://spdx.dev/specifications/) — SPDX. Accessed 2026-11-27.
- [NVD Vulnerability Data](https://nvd.nist.gov/) — NIST. Accessed 2026-11-27.
- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-27.
