---
title: ZAP Baseline Scanning
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - zap
  - baseline-scan
  - automation
  - ci
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.zaproxy.org/docs/docker/baseline-scan/
  - https://www.zaproxy.org/docs/automate/
---

# ZAP Baseline Scanning

> [!info]+ Key idea
>
> A ZAP baseline scan is a fast, largely passive check that can run in a pipeline. It finds common configuration weaknesses and candidates for further testing, not every vulnerability.

## Introduction

A baseline scan is the smallest useful automated check you can run against a web application. It is designed to be safe enough for regular use and quick enough for a developer pipeline. It normally combines a spider pass with passive analysis and a small set of active checks.

The baseline is not a full assessment. It does not understand business logic, and it usually does not authenticate. Its purpose is to catch the easy things: missing headers, insecure cookies, information disclosure, and common misconfigurations.

[[32-ZAP]] explains the tool architecture. This note focuses on running and interpreting the baseline. Use it only on a local application or a target you are authorized to test.

## What the Baseline Does

A typical baseline run has three phases.

1. The spider visits the target and builds a list of URLs.
2. Passive rules analyze the observed requests and responses. They do not send extra requests.
3. A limited set of active checks probes for a small number of common issues.

```mermaid
flowchart TD
  A["Start with local target URL"] --> B["Spider the application"]
  B --> C["Passive analysis of traffic"]
  C --> D["Small set of active checks"]
  D --> E["Generate report"]
  E --> F["Apply alert thresholds"]
  F --> G["Pass or fail the pipeline"]
```

The diagram shows the sequence. The report feeds a threshold decision, which is what makes the scan useful in automation. Without thresholds, a scan either fails everything or nothing.

## Prerequisites

You need three things before running a baseline scan.

1. A target application running on localhost or an authorized test host.
2. A ZAP installation or the official Docker image.
3. A defined decision about which alert levels will fail the build.

> [!warning]+ Authorization is mandatory
>
> Even a mostly passive scan sends requests. Do not scan a system you do not own or have written permission to test. In a learning environment, use [[33-Juice-Shop-and-WebGoat]] on loopback.

Verify the installed version and the available flags before use. ZAP is updated frequently, and command-line options can change. Run the tool's help command in your installation.

## Running a Baseline Scan

The following commands are illustrative. They assume the baseline script is available on your path. Docker users should consult the official baseline-scan documentation for the current image and invocation.

```bash
zap-baseline.py --help
```

Explanation: display the current flags. Use this to confirm option names before continuing.

```bash
zap-baseline.py \
  --target http://127.0.0.1:3000 \
  --report baseline-report.html
```

Explanation: `--target` names the local application. `--report` writes an HTML report. Some versions use `-t` and `-r` as short forms. Check `--help` for the spelling in your version.

Expected output format: console progress lines, a summary of alerts by risk level, and a report file. This note does not print invented counts. Exit status depends on the configured thresholds; a common default is to fail when medium or high alerts are found.

> [!important]+ Verify flag names locally
>
> This note does not assert an exact flag list because releases change. Use `--help` as the source of truth. An invented flag would produce a command that fails for everyone.

## Common Flags and Their Meaning

| Flag purpose | Typical spelling | What it controls |
|---|---|---|
| Target | `--target` or `-t` | The URL to scan |
| Report file | `--report` or `-r` | Where to write the report |
| Configuration | `--config` or `-c` | Alert thresholds and rules |
| Debug output | `--debug` | Verbose logging |
| AJAX spider | `--ajax` or `-j` | Use a browser-based spider for JavaScript applications |

Explanation of the table: the exact spelling must be confirmed with `--help`. The purposes are stable even when flag names change.

## Alert Thresholds

A baseline scan produces alerts with risk levels. A threshold rule says what to do with each level: ignore, warn, or fail.

- Ignore means the alert appears in the report but does not affect the exit status.
- Warn means the alert is recorded and reported but does not fail the build.
- Fail means the alert causes a non-zero exit status.

A sensible starting policy is to fail on high alerts, warn on medium, and ignore informational findings. Then review the first few reports and adjust. A policy that fails on low alerts usually creates so much noise that the gate is removed.

| Risk level | Suggested action | Reason |
|---|---|---|
| High | Fail | Clear and actionable |
| Medium | Warn during introduction, then fail if actionable | Needs triage first |
| Low | Warn | Often context-dependent |
| Informational | Ignore | Observations, not defects |

> [!tip]+ Treat the threshold file as code
>
> Store the configuration in the repository, review changes, and record why an alert level was changed. A silent change to thresholds can make a gate meaningless.

## Interpreting the Report

Read a baseline report in a fixed order.

1. Confirm the target URL and scan timestamp.
2. Check which phases ran. A scan that failed during spidering has poor coverage.
3. Sort findings by risk and confidence.
4. Group repeated alerts by parameter or pattern.
5. Confirm each high alert manually with a proxy.
6. Decide remediate, accept, or escalate.

Informational alerts are useful. They often record response headers and technology details. See [[39-Security-Headers-and-CSP]] for the meaning of the header-related alerts.

## Parsing a Baseline Report

The following script reads a synthetic JSON alert report and summarizes counts by risk. It uses only the standard library.

Purpose: summarize baseline alerts for a local pipeline.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

```json
{
  "site": [
    {
      "@name": "http://127.0.0.1:3000",
      "alerts": [
        {"alert": "X-Content-Type-Options Missing", "riskcode": "1", "confidence": "2"},
        {"alert": "Web Browser XSS Protection Not Enabled", "riskcode": "1", "confidence": "2"},
        {"alert": "Application Error Disclosure", "riskcode": "2", "confidence": "1"}
      ]
    }
  ]
}
```

```python
import json
from collections import Counter
from pathlib import Path

RISK = {"0": "informational", "1": "low", "2": "medium", "3": "high"}

def summarize(path: Path) -> Counter:
    data = json.loads(path.read_text(encoding="utf-8"))
    counts = Counter()
    for site in data.get("site", []):
        for alert in site.get("alerts", []):
            label = RISK.get(str(alert.get("riskcode", "0")), "unknown")
            counts[label] += 1
    return counts

if __name__ == "__main__":
    for level, total in sorted(summarize(Path("zap-report.json")).items()):
        print(f"{level}: {total}")
```

Explanation: the script counts alerts by risk label. The sample data is synthetic and the CVE-free alert names are illustrative.

Expected output format: one line per risk level with a count. This note does not print results because it was not executed. Error handling: invalid JSON raises `json.JSONDecodeError`. Limitations: the script ignores confidence and duplicate alerts. Code status: NOT_TESTED.

Testing method: save the synthetic JSON and confirm that the script reports two low alerts and one medium alert. See [[43-Security-Testing-Script]] for a broader script.

## Continuous Integration Example

The following YAML shows where a baseline fits in a pipeline.

```yaml
baseline-scan:
  stage: verify
  script:
    - zap-baseline.py --target http://127.0.0.1:3000 --report baseline-report.html
    - python scripts/summarize_zap.py zap-report.json
  artifacts:
    paths:
      - baseline-report.html
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

Explanation: the scan runs on the main branch, produces an HTML report, and runs a local summary script. The artifacts block preserves the report. Use a protected test environment and never place credentials in the YAML.

Security considerations: the test environment must be disposable. A baseline can still change state through its active checks. Limitations: the scan is not a full assessment and does not replace manual testing. Code status: NOT_TESTED.

## Limitations of Baseline Scanning

A baseline scan is deliberately limited.

- It usually does not authenticate, so protected areas are not covered.
- It does not understand business logic, authorization, or multi-step workflows.
- JavaScript-heavy applications need a browser-based spider to discover content.
- It produces candidates, not confirmed findings.
- It checks the application as deployed, so a configuration change can alter results without a code change.

For deeper coverage, use the full scanner features described in [[32-ZAP]] and the manual procedures in [[28-WSTG]]. The baseline is the first layer, not the last word.

## Common Mistakes

1. Scanning a production system because it is convenient.
2. Treating a clean baseline as proof of security.
3. Reporting raw alerts without confirmation.
4. Changing thresholds to make a failing build pass without fixing anything.
5. Forgetting to check the scan timestamp and target URL.
6. Running the scan before the application is fully started.
7. Ignoring confidence levels on high-risk alerts.

## Mapping to Standards

| Activity | Supporting guidance |
|---|---|
| Automated check | [[30-SAMM]] Security Testing practice |
| Test evidence | [[28-WSTG]] |
| Requirements coverage | [[27-ASVS]] |
| Practice target | [[33-Juice-Shop-and-WebGoat]] |

## Preparing the Target

A baseline scan works best against a predictable target. Prepare the local application before the scan.

1. Start the application and wait until it is fully ready. A scan during startup produces misleading results.
2. Confirm the URL from a browser on the same machine.
3. Use a clean data set with synthetic records.
4. Note any endpoints that must not be touched, such as logout or data deletion.
5. Decide whether the application needs authentication for the pages you care about. A baseline usually sees only anonymous content.

If the application uses HTTPS with a local certificate, configure the scanner environment to trust that certificate. Do not disable certificate validation globally as a shortcut; verify it only for the local lab certificate.

> [!note]+ Record the environment
>
> Save the application version, the target URL, the scan date, and the tool version with the report. A baseline result without these details cannot be compared with a later run.

## Exit Status and Gates

Automation needs a machine-readable outcome. A baseline scan communicates success or failure through its exit status. The configured thresholds decide which alerts cause a non-zero status.

A pipeline should treat the exit status as a decision, not as a verdict about security. A failing scan means that something needs review. It may be a genuine issue, a known accepted finding, or a threshold that needs adjustment.

A common pattern is to run the scan in a non-blocking mode during the first two weeks. Collect reports, triage findings, and tune thresholds. Then switch to a blocking gate. This avoids the situation where a new pipeline immediately fails every build and gets disabled.

| Mode | Exit behaviour | When to use |
|---|---|---|
| Observation | Never fails | Initial rollout and threshold tuning |
| Warning | Records but does not fail | Findings are known and tracked elsewhere |
| Blocking | Fails on selected levels | Stable policy with an owner for each finding |

## Handling Findings

Every finding needs one of four outcomes.

1. Fix it. Missing headers and verbose error messages are usually quick fixes. See [[39-Security-Headers-and-CSP]].
2. Confirm it. Use a proxy to reproduce the alert with a controlled request.
3. Accept it. Record the reason, the owner, and a review date.
4. Escalate it. If the alert indicates a serious flaw, move to manual testing with [[28-WSTG]].

Group repeated alerts before acting. One missing header on twenty pages is one configuration fix, not twenty defects. Grouping also makes the trend line meaningful.

> [!important]+ Do not suppress without evidence
>
> A suppression should name the component and the reason. "False positive" without a supporting observation is not a decision. It is an unverified claim.

## Baseline Versus Full Scan

Knowing which mode to use saves time and avoids false expectations.

| Aspect | Baseline scan | Full assessment |
|---|---|---|
| Speed | Minutes | Hours or days |
| Authentication | Usually none | Configured contexts and roles |
| Spider | Limited | Deep and browser-based |
| Active checks | Small set | Broad |
| Business logic | Not covered | Manually tested |
| Best use | Regression gate | Periodic or pre-release assessment |

Use the baseline on every deployment to a test environment. Use a full assessment before a major release and after significant design changes. The two are complementary.

## Troubleshooting Common Failures

A scan can fail for reasons unrelated to application security. Recognising them prevents wasted effort.

- Connection refused means the application is not running or the port is wrong. Check the URL in a browser first.
- Empty sites tree means the spider discovered nothing. Check that the target returns HTML and that redirects are not blocking access.
- Immediate timeouts can mean the application is still starting. Add a readiness check before the scan.
- Repeated authentication redirects mean the scanner is being sent to a login page. A baseline is not the right tool for protected content.
- A certificate error means the local certificate is not trusted in the scanner environment. Fix the trust store rather than disabling validation.
- Reports with no alerts can mean a stale or failed update. Check the tool log and data timestamp.

Record each failure and its resolution in a local runbook. This turns a one-off debugging session into reusable knowledge.

## Choosing What to Scan

A baseline is most valuable on applications that change often. Add it to the test deployment of a web application and run it after each release candidate. For a static site, a weekly scheduled scan is enough. For an application with a login, remember that the baseline sees only anonymous pages; schedule deeper authenticated checks separately.

Do not point a baseline at a production system to "check security quickly". The active checks are small but not zero-risk. A test environment with synthetic data gives the same signal without customer impact.

List the endpoints you expect to see in the report. After a scan, compare the discovered URLs with that list. A large difference means the spider missed content or found something unexpected. Both are worth investigating.

## Working with JavaScript Applications

A traditional spider follows links in HTML. A single-page application may render its links with JavaScript, so the spider sees only the initial page. A browser-based spider can handle this, but it is slower.

For a baseline on a JavaScript-heavy application, use a browser-based spider if the option is available in your version. Confirm coverage by checking that the sites tree contains the application's main views. If it does not, the baseline result is not meaningful. See [[33-Juice-Shop-and-WebGoat]] for a suitable local target.

Authentication is another common gap. If the interesting views require login, the baseline will report only the login page. Treat that as a known limitation rather than a clean result. Move authenticated checks to a configured context in the full scanner.

## From Alert to Ticket

A finding becomes useful when it enters the normal work process. Create a ticket with the following fields.

- Target URL and parameter.
- Alert name and risk level.
- Confidence level.
- A redacted request and response.
- The verification step a developer can repeat.
- A proposed fix with a link to the relevant OWASP guidance.

Do not paste a raw scanner report into a ticket. It contains noise and may include tokens. A short, verified description is faster to act on.

| Ticket field | Why it matters |
|---|---|
| URL and parameter | Makes the finding reproducible |
| Confidence | Tells the developer how certain the tool is |
| Redacted evidence | Protects secrets |
| Proposed fix | Converts a problem into an action |

## Measuring Improvement

Track the number of confirmed high and medium findings over time. Do not track raw alert counts as a target. A rule update can double the count without any change in your application.

A useful chart has two lines: confirmed findings open and confirmed findings closed. If the open line grows, remediation is slower than discovery. If both lines are flat, the gate may be measuring nothing new. Review the scan scope when either pattern appears.

Record the tool version on the chart. A step change that coincides with a version update is a tool change, not an application change.

## Building a Runbook

Write a short runbook for the baseline scan so that any team member can run it.

1. Confirm the target environment and URL.
2. Confirm the tool version and check `--help`.
3. Run the scan and save the report.
4. Compare with the previous report.
5. Confirm new high alerts manually.
6. Create tickets for confirmed findings.
7. Update the decision record for accepted findings.
8. Archive the report with the date.

A runbook turns a specialist task into a routine one. It also makes it clear who does each step. Keep it short; a long runbook will not be followed.

## Reading a Baseline Report in Practice

Open the report and start with the metadata. Confirm the target address, the scan date, and the number of URLs discovered. A scan that discovered one URL on a large application is incomplete. Fix the spider configuration before interpreting the alerts.

Next, look at the risk distribution. A report with many informational alerts and no high alerts is common for a modern framework with good defaults. It does not prove that the application is secure; it proves that no low-hanging issues were found in the pages the spider saw.

Then read the confidence column. A high-risk alert with low confidence needs immediate manual confirmation. A low-risk alert with high confidence is probably real but may be acceptable. Combining risk and confidence gives a better priority than either alone.

## Building a Repeatable Command

Wrap the scan command in a small script so that every run uses the same options. The script can set the target, the report path, and the configuration file. It should print the tool version at the start so that the report can be interpreted later.

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET="${1:?usage: run-baseline.sh <target>}"
zap-baseline.py --version
zap-baseline.py --target "$TARGET" --report baseline-report.html
```

Explanation: the script requires a target argument and fails if none is given. It prints the version before scanning. The command spelling must be verified with `--help` in your installed version.

Expected output format: a version line, progress messages, and a report file. Code status: NOT_TESTED.

## Explaining Results to a Team

A scan report is not a team result until someone acts on it. Present three numbers: confirmed findings, accepted findings, and findings fixed since the last run. Add one sentence about coverage, such as "anonymous pages only".

Avoid presenting a raw alert count as a security score. Counts change with rules and add-ons. A team that chases a number will suppress alerts instead of fixing issues.

> [!note]+ State the limitation
>
> Say explicitly that the baseline did not authenticate and did not test business logic. A stakeholder who believes otherwise may gain false confidence.

## Final Checklist

A baseline run is ready for review when the following are true.

1. The target is local or explicitly authorized.
2. The tool version and command are recorded.
3. The spider discovered the expected pages.
4. The report has a timestamp and a target address.
5. High alerts were confirmed manually.
6. Accepted findings have an owner and a review date.
7. The result is stored with the application version.

If the spider coverage is wrong, stop and fix that before reading the alerts. Alert data from an incomplete crawl is misleading.

## Closing Thought

The baseline is a habit, not a project. A short scan on every test deployment gives a steady stream of small signals. Those signals are cheap to fix and prevent larger problems later. Combined with manual testing from [[28-WSTG]], they form a practical verification loop.

## Last Reminder

A clean baseline is a small piece of evidence, not a certificate. State what was scanned, what was not scanned, and who confirmed the alerts. That sentence is more useful to a reviewer than a score.

## Summary

A ZAP baseline scan is a fast, repeatable check for common web weaknesses. Keep the target local, define thresholds, confirm alerts manually, and treat the result as one layer of verification.

## References

- [ZAP Baseline Scan Documentation](https://www.zaproxy.org/docs/docker/baseline-scan/) — ZAP Dev Team. Accessed 2026-11-27.
- [ZAP Automation Documentation](https://www.zaproxy.org/docs/automate/) — ZAP Dev Team. Accessed 2026-11-27.
- [OWASP ZAP](https://www.zaproxy.org/) — ZAP Dev Team. Accessed 2026-11-27.
- [ZAP GitHub Repository](https://github.com/zaproxy/zaproxy) — ZAP Dev Team. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — OWASP. Accessed 2026-11-27.
