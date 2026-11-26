---
title: Security Reporting Lab
aliases:
  - Security Reporting Lab
tags:
  - web-security
  - lab
  - security-testing
  - reporting
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Security Reporting Lab

> [!info]+ Key idea
>
> A finding is not real until someone can understand it and fix it. This lab turns raw evidence from a local test into a clear report with severity, proof, impact, and remediation.

## Title

Security Reporting Lab: Writing Findings That Developers Can Act On. This lab uses evidence from local lab tests and produces a structured report. The reader writes two findings, assigns severity with a simple method, and reviews the report for clarity.

## Objective

The reader will take crafted evidence from a local application, write two findings, assign severity, and produce a short report. One finding will be high severity and one will be low severity. The reader will include proof steps, impact, remediation, and a verification plan. No new exploitation is required.

## Difficulty

Beginner to intermediate. The reader needs basic HTTP knowledge and the evidence from earlier labs.

## Learning Outcomes

After this lab, the reader can:

1. Name the parts of a useful security finding.
2. Write a clear title and a short summary.
3. Assign severity using likelihood and impact.
4. Include proof steps that another person can replay.
5. Describe impact without exaggeration.
6. Give remediation advice that matches the root cause.
7. Separate observations from conclusions.
8. Explain why reports need a verification plan.

## Prerequisites

The reader should know:

- HTTP requests and responses.
- The meaning of authorization and output encoding.
- Basic Markdown formatting.

Complete [[Manual-Testing-Lab]] or [[Automated-Scanning-Lab]] first so you have evidence to report. Review [[OWASP-WSTG]] for category names.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the target app | Isolated container, loopback only |
| Python 3.11+ | Runs the app | No external calls |
| Flask 3.0+ | Hosts the target | Local service |
| `curl` 8+ | Reproduces evidence | Targets `127.0.0.1` |
| A text editor | Writes the report | No network use |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.

Versions belong in the report because behavior changes between releases. Record the exact target version and the exact tool versions used to find the issue.

## Lab Architecture

The lab has a target app, an evidence folder, and a report file. The diagram shows how evidence moves into the report.

```mermaid
flowchart LR
  T["Local target on 127.0.0.1"] --> E["Captured requests and responses"]
  E --> N["Notes with decisions and reasons"]
  N --> R["Report with two findings"]
  R --> S["Severity from likelihood and impact"]
  R --> V["Remediation and verification plan"]
  S --> Q["Peer review pass"]
  V --> Q
```

The report is a transformation of evidence. It must not add claims that the evidence does not support. That rule is the core of this lab.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/security-report && cd ~/labs/security-report
```

The command creates and enters a dedicated folder.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The file selects Python, installs Flask, copies the app, and starts the service.

3. Create a small target with two issues. Save it as `app.py`.

```python
from flask import Flask, request, jsonify, make_response

app = Flask(__name__)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/echo")
def echo():
    q = request.args.get("q", "")
    return make_response("<html><body><p>" + q + "</p></body></html>")

@app.get("/info")
def info():
    return jsonify({"server": "lab-flask-dummy", "debug": True})
```

The `/echo` route reflects input without encoding. The `/info` route reveals a debug flag. Both are safe in a local lab. The first finding will be high severity. The second will be low severity.

4. Build and start the container.

```bash
docker build -t sec-report-lab .
docker run -d --name report-lab -p 127.0.0.1:5000:5000 sec-report-lab
```

The port mapping binds to loopback only.

5. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Reproduce evidence only against the local container. Never publish a report that contains real customer data or real credentials.

- Use the dummy values in this lab. Do not paste real secrets into a report.
- Keep the container on loopback.
- Label sample output as illustrative when it is not captured.
- Take a VM snapshot before reproduction.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Reproduce the reflected input issue with `curl`. Save the raw response in the evidence folder.
3. Reproduce the information disclosure issue. Save the response.
4. Write a finding for each issue using the structure in this note.
5. Assign severity with the likelihood and impact method. Write the reason.
6. Write proof steps that another person can replay from a clean lab.
7. Write impact in one short paragraph. Do not exaggerate.
8. Write remediation that fixes the root cause.
9. Add a verification plan that states what a retest must show.
10. Review the report against the Verification section. Then clean up.

## Commands and Code

Reproduce the reflected input issue.

```bash
curl -s "http://127.0.0.1:5000/echo?q=%3Cb%3E REPORTMARK %3C%2Fb%3E" \
  | tee evidence-echo.txt
```

The payload decodes to `<b> REPORTMARK </b>`. The `tee` command writes the response to a file and also prints it. Save raw evidence exactly as received. Do not clean it up.

Reproduce the information disclosure issue.

```bash
curl -s http://127.0.0.1:5000/info | tee evidence-info.txt
```

The response contains a debug flag. This is a small disclosure in a local lab. The report must say so plainly.

Write the first finding. Use this structure in your report file.

```text
### Finding 1: Reflected input reaches HTML without encoding

Severity: High

Summary:
The /echo route places the q parameter directly into an HTML response.
A visitor who opens a crafted link sees attacker-controlled markup in the page.

Evidence:
Request: GET /echo?q=<b> REPORTMARK </b>
Response: <html><body><p><b> REPORTMARK </b></p></body></html>
File: evidence-echo.txt

Impact:
An attacker can supply markup that the browser interprets as part of the page.
In a real application this can lead to script execution in a user's browser.
This lab uses a bold tag only, so no script was run.

Root cause:
The route concatenates untrusted input into HTML instead of encoding it at output.

Remediation:
Encode the value for HTML body context before it enters the page.
Use a template engine with autoescaping. Add a Content Security Policy as a second layer.

Verification plan:
After the fix, send the same request and confirm that the marker appears as plain text.
Confirm that angle brackets are encoded in the raw HTML.
Confirm that no markup from the payload appears in the DOM.
```

Each part has a job. Summary gives the reader the point in two sentences. Evidence proves the claim. Impact explains why it matters. Root cause names the defect. Remediation tells the developer what to change. Verification plan tells the tester how to prove the fix.

Write the second finding.

```text
### Finding 2: Debug flag disclosed by /info

Severity: Low

Summary:
The /info route returns a debug flag in its JSON response.
The value is a dummy from the lab target.

Evidence:
Request: GET /info
Response: {"debug": true, "server": "lab-flask-dummy"}
File: evidence-info.txt

Impact:
In a real application a debug flag can reveal internal state or enable extra features.
Here the value is dummy data with no effect.

Root cause:
The route includes an internal flag in a public response.

Remediation:
Remove the flag from public responses. Keep diagnostic data behind authentication or in logs.

Verification plan:
After the fix, confirm the response no longer contains the debug key.
```

The low-severity finding is still worth reporting. It shows that the tester reports what they see and does not hide small issues. It also shows honest impact language. The note says the value is dummy. That is accurate.

Assign severity with a simple method. Use a table in the report.

| Finding | Likelihood | Impact | Severity | Reason |
|---|---|---|---|---|
| Reflected input | High | Medium | High | Easy to trigger from a link, affects any visitor |
| Debug flag | Medium | Low | Low | Public but harmless dummy value in this lab |

Likelihood asks how easy the issue is to trigger. Impact asks how much harm it causes. Severity combines them. A high likelihood and medium impact gives high severity here. A medium likelihood and low impact gives low severity. Record the reason so another person can challenge the rating.

Keep observations separate from conclusions. An observation is the raw response. A conclusion is the claim that encoding is missing. Write them in different paragraphs. A reader can then check the conclusion against the observation.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Evidence for finding one:

```html
<html><body><p><b> REPORTMARK </b></p></body></html>
```

Evidence for finding two:

```json
{"debug": true, "server": "lab-flask-dummy"}
```

The finished report is roughly three to five pages. It has an introduction, a scope reminder, two findings, a severity table, and a verification plan for each finding.

## Technical Explanation

A security report is a communication tool. Its audience includes developers, managers, and future testers. Each group needs something different. Developers need the defect and the fix. Managers need severity and impact. Future testers need proof steps to replay. A good report serves all three without padding.

The parts of a finding are stable across frameworks. Title, summary, evidence, impact, root cause, remediation, and verification plan form a complete unit. The title should name the defect and the location. "Reflected input reaches HTML without encoding on /echo" is better than "XSS found". The first tells a developer where to look.

Severity is a ranking, not a verdict. A common method combines likelihood and impact. Likelihood asks how easily an attacker can trigger the issue. Impact asks what happens if they do. Some frameworks add factors such as exploit maturity and affected users. A simple two-factor method is enough for a lab. Write the reason alongside the rating. A number without a reason cannot be reviewed.

Evidence must be replayable. Include the exact request, the exact response, and a file reference. Another tester should be able to copy the request and see the same result. Raw output belongs in an evidence file. The report references it. Do not paste large raw dumps into the main text.

Impact language must be honest. A lab marker that renders a bold tag is not proof of script execution. Say what was observed. Then say what could happen in a real system with the same defect. Separate the two with a sentence that names the difference. Exaggeration damages trust. A developer who reads an inflated report will discount the next one.

Root cause and remediation must match. If the cause is missing output encoding, the fix is output encoding. A vague fix such as "sanitize input" does not help. A fix that changes the wrong layer leaves the defect in place. Name the layer and the control.

Verification plan closes the loop. It states what the retest must show. This turns a finding into a test case. See [[Remediation-Verification-Lab]] for the full retest workflow. A finding without a verification plan invites an argument about whether the fix worked.

Reports also need a scope reminder. State the target, the date, and the rules of engagement. This protects the reader from assuming the finding applies to other systems. It also protects the tester by showing the work was authorized.

When a finding maps to a standard, name the category. Horizontal access findings map to A01 Broken Access Control in OWASP Top 10 2025. Reflected input without encoding maps to A05 Injection. Information disclosure may map to A01 or A04 depending on the data. Use the 2025 names. Readers may know older labels. Add a short note when a category changed.

Severity models vary. CVSS gives a numeric score based on attack vector, complexity, privileges, user interaction, scope, confidentiality, integrity, and availability. It is useful for comparing many findings. It is weak at business context. A flaw with a moderate score can be critical in a specific system. Use a model, but keep the written reason. The reason carries the context the number misses.

Disclosure rules matter in real work. A report may be shared only with the system owner. Details may need to be withheld until a fix ships. This lab has no external audience. Still practice careful wording. Do not include data that is not yours to share.

Report structure helps the reader. Start with an executive summary of two or three sentences. Follow with scope, then findings ordered by severity. End with a verification plan and a short appendix of evidence filenames. Keep each finding self-contained. A reader should be able to open one finding without reading the others. Repetition across findings is acceptable. Confusion is not.

Tone is part of quality. Describe the defect, not the developer. Say 'the route concatenates input into HTML' rather than a personal remark about the coder. Neutral language keeps the review focused on code. It also makes the report safe to share. A hostile tone reduces cooperation and delays fixes.

## Security Analysis

The threat model of the report is about trust in the assessment. The asset is the accuracy of the findings. A poor report can cause a wrong fix or no fix.

The attack surface in this lab is the two routes. The evidence comes from local requests. There is no live exploitation of a real system.

The root cause of finding one is concatenation into HTML. The root cause of finding two is inclusion of internal state in a public response. Both are simple. The reporting skill is in describing them precisely.

Detection is the earlier lab work. Reporting is the transformation of that work into a shared artifact. A finding that cannot be replayed is weak evidence.

Prevention of reporting errors comes from structure. Use the same parts for every finding. Keep observation and conclusion separate. Write the severity reason. Add a verification plan. Review the report with a partner.

Mitigation of the underlying issues belongs in code. Encode output. Remove internal flags from public responses. The report points to those fixes but does not apply them.

Limitations matter. This lab uses dummy data. Real reports must handle sensitive evidence carefully. Some organizations require classification labels and encrypted storage. This lab does not model those rules. Note that gap in your report.

Residual risk remains if evidence is lost. Store evidence files with the report. Use stable filenames. Record timestamps. A report without evidence cannot be verified later.

Evidence handling deserves a final word. Keep raw files unchanged. A report may quote them, but it should not rewrite them. Give each file a stable name that includes the date and the target. Store them next to the report so nothing is lost. If evidence contains sensitive data, restrict access and say so in the report. Never paste a captured secret into a finding just because it proves the point. Describe the shape of the value instead.

The reader of a report may not share your background. Define terms on first use. Write `cross-site scripting (XSS, a flaw where attacker script runs in a browser)` rather than assuming the acronym is known. Short sentences and active voice help. Avoid long chains of clauses. A finding that takes three readings to parse will be skimmed. Clear writing is part of the technical work, not decoration.

## Verification

Check the report before finishing.

1. Confirm each finding has all seven parts.
2. Confirm each title names the defect and the location.
3. Confirm evidence includes a request and a response.
4. Confirm impact separates observed behavior from possible real-world impact.
5. Confirm root cause and remediation refer to the same layer.
6. Confirm the severity table has a reason for each rating.
7. Confirm each finding has a verification plan.
8. Confirm a scope reminder names the target and date.
9. Confirm no real credentials or personal data appear anywhere.
10. Confirm all sample output is labeled as captured or illustrative as appropriate.

Ask a partner to read only the report and answer two questions: "What is wrong?" and "How do I fix it?" If they cannot answer both, revise the report.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Use your own captured output in the report and label it as captured.

## Troubleshooting

Problem: The response file contains shell escapes or control characters.
Solution: Use `curl -sS` and redirect to a file. Avoid terminal color. Record the raw bytes.

Problem: A partner says the impact is unclear.
Solution: Add one sentence that states what was observed and one that states what could happen in a real system. Keep them separate.

Problem: The severity rating is disputed.
Solution: Return to likelihood and impact. Write the reason for each factor. A rating with a reason can be discussed. A rating without one cannot.

Problem: The remediation sounds too vague.
Solution: Name the exact control. Replace "sanitize" with "encode for HTML body context at output". Replace "harden" with "remove the debug key from the public response".

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop report-lab
docker rm report-lab
docker rmi sec-report-lab
rm -rf ~/labs/security-report
```

These commands stop and remove the container and image and delete the working directory and evidence files. Keep a copy of the report if you want to reuse it. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. Name the seven parts of a useful finding.
2. Why must evidence be replayable?
3. How do likelihood and impact combine into severity?
4. Why separate observation from conclusion?
5. What is wrong with a fix that says only "sanitize input"?
6. Why does each finding need a verification plan?
7. What belongs in a scope reminder?
8. Which OWASP Top 10 2025 categories apply to the two findings in this lab?

## References

- [OWASP Web Security Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/latest/6-Reporting/) — OWASP. Accessed 2026-11-26.
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Writing reports](https://portswigger.net/web-security/how-to-test) — PortSwigger. Accessed 2026-11-26.
- [CVSS v3.1 Specification Document](https://www.first.org/cvss/specification-document) — FIRST. Accessed 2026-11-26.
- [curl Documentation](https://curl.se/docs/manpage.html) — curl contributors. Accessed 2026-11-26.
- [Flask Documentation: Request](https://flask.palletsprojects.com/en/stable/api/#flask.request) — Pallets Projects. Accessed 2026-11-26.
