---
title: API Security Report Lab
aliases:
  - Security Reporting Laboratory
  - Vulnerability Report Writing Lab
tags:
  - web-security
  - api-security
  - reporting
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Security Report Lab

> [!info]+ Key idea
>
> A finding is only useful when someone can understand, reproduce, and fix it. This lab turns the local flaws you found in earlier API labs into a clear security report with evidence, a severity score, and a remediation plan. You work only with dummy data from your own machine.

Security reporting is the practice of documenting a weakness so that an owner can verify and fix it. A good report states what was found, where, how to reproduce it, what impact it has, and how to remove it. This lab uses the local services from [[BOLA-Lab]] and [[API-Rate-Limiting-Lab]] as safe sources of dummy findings. Read [[OWASP-WSTG]] and [[OWASP-API-Security-Top-10-2023-Overview]] first.

## Title

API Security Report Lab: writing and validating a reproducible vulnerability report from local dummy findings.

## Objective

You will take one finding from a local lab, collect structured evidence, assign a severity using a recognized scoring system, and write a report that a developer can act on. You will then have a peer or yourself re-test the fix and record the result.

## Difficulty

Beginner to intermediate. The technical work is light. The emphasis is on clarity, accuracy, and honesty about what was tested.

## Learning Outcomes

After this lab you can:

1. List the required parts of a useful security finding.
2. Describe the steps of responsible disclosure.
3. Write reproduction steps that a colleague can follow exactly.
4. Explain the difference between evidence and interpretation.
5. Use CVSS version 3.1 or version 4.0 to score a finding.
6. Map a finding to the correct OWASP API Security Top 10 2023 category.
7. Write a remediation recommendation that removes the root cause.
8. Verify and document a fix without fabricating results.

## Prerequisites

- Completion of at least one earlier lab in this chapter, or a local service with a known flaw.
- A text editor and a terminal.
- Access to the official CVSS specification through the References section.
- An understanding that all targets are your own local systems.

## Required Tools

| Tool | Purpose |
|---|---|
| Text editor | Writes the report in Markdown |
| `curl` and `httpx` | Collect reproducible request and response evidence |
| Browser developer tools | Captures headers and console messages |
| CVSS calculator | Computes a severity score from a vector |
| Git (optional) | Versions the report and evidence files |

CVSS stands for Common Vulnerability Scoring System. It is an open standard that turns several factors into a numeric score from 0.0 to 10.0. A vector is a compact string that records those factors.

## Software Versions

- Python 3.11.8 or newer, if you rerun test scripts.
- curl 8.5 or newer.
- CVSS version 3.1 or version 4.0. State which one you used.
- Markdown renderer such as Obsidian, if you want a formatted preview.

Use one scoring version consistently. Mixing versions in a single report makes comparisons misleading.

## Lab Architecture

The workflow has four stages. You reproduce a flaw locally, capture evidence, write the report, and then verify the fix. Each stage produces an artefact the next stage uses.

```mermaid
flowchart LR
  A["Reproduce locally"] --> B["Capture evidence"]
  B --> C["Write report and score"]
  C --> D["Developer applies fix"]
  D --> E["Retest and close"]
```

The diagram shows that reporting is a loop, not a single document. A report that cannot be retested has little value. The final state is a closed item with evidence that the fix holds.

## Environment Setup

1. Reuse a lab service. For this example use the BOLA service from [[BOLA-Lab]].

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
python3 seed_bola.py
uvicorn vulnerable_bola:app --host 127.0.0.1 --port 8200
```

2. Create a folder for the report.

```bash
mkdir -p ~/websec-lab/report && cd ~/websec-lab/report
```

3. Keep evidence files small and labelled. Never place real credentials, real tokens, or personal data in a report.

## Safety Requirements

> [!warning+] Authorized reporting only
>
> This lab describes how to report findings from systems you own or are explicitly authorized to test. Do not use these steps to pressure an unrelated organization. Do not publish a report about a third party without following their disclosure policy.

- Use dummy data only and localhost targets.
- Keep the report factual. Separate what you observed from what you infer.
- Do not include exploit code that targets a real system.
- If you ever test an authorized external system, follow its published security policy and agree on a disclosure timeline.
- Snapshot the VM before you start if you use one.

Responsible disclosure means reporting a flaw privately to the owner, giving them reasonable time to fix it, and coordinating any public release. It protects users while still allowing researchers to receive credit.

## Step-by-Step Procedure

1. Reproduce the BOLA flaw against your own port 8200 service.
2. Capture one request and one response as evidence.
3. Decide the category and score the finding.
4. Write the report using the template below.
5. Ask a colleague to follow the reproduction steps without extra help, if possible.
6. Switch the service to secure mode, rerun the steps, and record that the flaw is gone.
7. Mark the report with a verification result.

## Commands and Code

Capture evidence with `curl`. The `-i` flag includes headers.

```bash
curl -s -i -H "X-Tenant: north" \
  http://127.0.0.1:8200/doc/2 > evidence-bola.txt
```

This saves the full reply to a text file. The response shows South's document even though the header says North. That is the observation.

You can also capture structured evidence in a small JSON file.

```json
{
  "finding_id": "LAB-BOLA-001",
  "target": "http://127.0.0.1:8200/doc/2",
  "request": {
    "method": "GET",
    "headers": {"X-Tenant": "north"},
    "note": "Identities are dummy values from the local lab"
  },
  "observed": {
    "status": 200,
    "returned_title": "South planning note",
    "expected": "Denied because the caller is North"
  },
  "category": "OWASP API Security Top 10 2023 API1 Broken Object Level Authorization",
  "data_classification": "dummy"
}
```

The JSON file records facts: what was sent, what came back, and what was expected. It does not claim an impact beyond the lab.

Here is a report template in Markdown.

```markdown
# Finding LAB-BOLA-001: Cross-tenant document read

## Summary
The document read endpoint returns a record owned by another tenant
when an authenticated caller changes the document identifier.

## Affected component
GET /doc/{doc_id} on the local lab service at 127.0.0.1:8200.

## Severity
High in the lab model. CVSS v3.1 base score 6.5, vector
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N.
Scoring version used: v3.1. Scored on 2026-11-26.

## Steps to reproduce
1. Start the local service with `python3 seed_bola.py` and
   `uvicorn vulnerable_bola:app --host 127.0.0.1 --port 8200`.
2. Send `curl -s -i -H "X-Tenant: north" http://127.0.0.1:8200/doc/2`.
3. Observe that the response contains the South planning note.

## Evidence
See evidence-bola.txt and evidence-bola.json. All data is dummy.

## Expected behaviour
A North caller must not receive a South record. The service should
return 404 for a foreign or missing object.

## Root cause
The SQL query filters only on the document identifier and does not
include the caller's tenant. Authentication is not the issue.

## Impact in the lab
A fictional tenant can read another fictional tenant's dummy note.
No real data was accessed.

## Remediation
Add the tenant to the query predicate and derive the tenant from a
verified token, not from a client header. Apply the same filter to
list and batch endpoints. See API1:2023 guidance.

## Verification
After the fix, repeat step 2. Expected result is 404. Record the
actual result and the date here.
```

The template separates summary, evidence, root cause, and remediation. That separation helps a reader who only has thirty seconds and a reader who needs full detail.

A CVSS vector records several metrics. `AV:N` means the attack vector is the network. `AC:L` means low attack complexity. `PR:L` means low privileges are required. `UI:N` means no user interaction. `S:U` means scope is unchanged. `C:H` means high confidentiality impact. `I:N` and `A:N` mean no integrity or availability impact. The score is illustrative for the lab and should be recalculated for any real system.

## Expected Output

The following output is illustrative. It shows the shape of a captured reply, not a graded result.

```http
HTTP/1.1 200 OK
content-type: application/json

{"tenant_header":"north","title":"South planning note","body":"dummy south content"}
```

After the fix, the captured reply shows denial.

```http
HTTP/1.1 404 Not Found

{"detail":"Document not found"}
```

Your report should state both observations and the date you made them.

## Technical Explanation

A finding is a claim that must be supported. The claim is that the service returned data it should not have returned. The support is a request, a response, and a clear statement of the expected behaviour. Without all three, a reader cannot tell whether the behaviour is a bug or a feature.

Reproduction steps must be deterministic. State the exact command, the exact identifier, and the expected observation. Avoid phrases such as "try some IDs" because they force the reader to guess. A good test can be run by someone who has never seen the system.

Evidence and interpretation are different. Evidence is the raw response. Interpretation is the conclusion that the response represents a broken access control. Keep them in separate sections so a reviewer can challenge the conclusion without disputing the facts.

Severity scoring adds a shared language. CVSS gives a numeric base score from environmental-independent factors. Many teams also apply temporal and environmental metrics, which change the score based on whether an exploit exists and how important the asset is. Always state the version because you must not mix v3.1 and v4.0 semantics.

Category mapping connects the finding to wider guidance. BOLA maps to API1:2023 in the API Security Top 10 and to A01 Broken Access Control in the OWASP Top 10 2025. Mapping helps a team find established remediation advice.

Remediation should target the root cause. For BOLA the root cause is a missing tenant predicate in the query, not the numeric identifier. Recommending only a switch to UUIDs would leave the logic flaw in place.

Verification closes the loop. Re-run the same steps after the fix and record the new observation. If the result changed, the fix works for that case. If it did not, the report remains open.

## Security Analysis

This lab does not exploit a live target, so the security analysis is about the reporting process itself. A poor report can cause harm. It can expose sensitive data if the author pastes real tokens or personal information. It can damage trust if the author overstates impact. It can waste time if the steps are vague.

The threat model for a report is that it will be read by people who were not present during the test, and possibly by people outside the organization. Write accordingly. Redact anything sensitive. Label all data as dummy when it is dummy.

Disclosure ethics matter. For a system you own, report internally and track the item. For an authorized client, follow the agreed channel and severity definitions. For an unexpected flaw in a third-party service, use the vendor's published security policy, avoid public details until a fix is available, and keep communication factual.

Detection of reporting problems is simple peer review. Ask another person to reproduce the finding from your document alone. If they cannot, improve the steps. Check that every claim has an evidence reference.

Prevention of poor reports comes from templates and checklists. Use a consistent structure. Record the tool versions and the date. State clearly what was not tested. The style guide for this vault requires that unverified output be labelled illustrative, and that rule applies here too.

Limitations: CVSS is a general scoring system. It does not capture business context, regulatory impact, or the likelihood that a specific API is reachable. Many organizations add their own risk rating on top of the base score.

A final point concerns reproducibility over time. A report written today may be read months later, after the service has changed. Record the software versions, the date, and any configuration flags that matter. In this lab the `MODE` constant and the port number are part of the reproduction recipe. Leaving them out would make the finding impossible to retest. The same principle applies to a real engagement: note the build version or commit hash of the system you tested.

Keep the tone neutral. Write that the response contained another tenant's record, not that the developers were careless. A report that focuses on behaviour and evidence is easier to accept and less likely to start an argument. Save judgements for the impact section, where they belong, and support them with the observed facts.

## Verification

Verify your report with this checklist.

1. Does the report name the exact affected endpoint?
2. Can a colleague reproduce it without asking you questions?
3. Is every data value labelled dummy?
4. Is the category correct for the year of the standard?
5. Is the CVSS version stated?
6. Does remediation address the root cause?
7. Is there a verification section with a dated retest?

You can also assert that the fixed service denies the request.

```python
# verify_report_fix.py - retest after remediation
import httpx

r = httpx.get("http://127.0.0.1:8201/doc/2", headers={"Authorization": "Bearer north-token"})
assert r.status_code == 404
assert "South planning note" not in r.text
print("Fix verified on 2026-11-26")
```

Run this after starting the secure service from [[BOLA-Lab]] on port 8201. Put the printed line and the date into the verification section of your report. If you did not actually run it, write that it was not tested instead of inventing a result.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Colleague cannot reproduce | Missing setup steps | Add seed and start commands |
| Report contains real data | Copy from another environment | Replace with dummy values and reissue |
| Score disputed | Version or metrics unclear | State version and list every metric |
| Category looks outdated | Using 2021 names | Check the 2025 and 2023 editions |
| Fix retest still succeeds | Wrong port or mode | Confirm the secure service is running |

## Cleanup

Stop any local services you started with Ctrl+C. Deactivate the virtual environment. Keep the report and evidence files if you want a writing sample, otherwise remove the report folder. If you shared a report with a colleague, confirm that no dummy value was mistaken for a real credential. Restore your VM snapshot if you used one.

## Review Questions

1. Name the four parts of a useful finding.
2. Why must evidence and interpretation be separated?
3. What does `PR:L` mean in a CVSS vector?
4. Which category covers BOLA in the API Security Top 10 2023?
5. Why is a peer reproduction test valuable?
6. What is responsible disclosure?
7. Why should a report state what was not tested?

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. 2025 release. Accessed 2026-11-26.
- [CVSS v3.1 Specification Document](https://www.first.org/cvss/v3.1/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CISA: Vulnerability and Exposure Disclosure Policy](https://www.cisa.gov/resources-tools/resources/coordinated-disclosure-guidance) — CISA. Accessed 2026-11-26.
- [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
