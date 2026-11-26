---
title: Automated Scanning Lab
aliases:
  - Automated Scanning Lab
tags:
  - web-security
  - lab
  - security-testing
  - zap
  - scanning
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Automated Scanning Lab

> [!info]+ Key idea
>
> OWASP ZAP finds common issues quickly, but a scan is only as good as its scope and its interpretation. This lab scans a local dummy app, reads the alerts, and separates real findings from false positives.

## Title

Automated Scanning Lab: Running OWASP ZAP Against a Local Target. This lab runs ZAP in Docker against a Flask app on `127.0.0.1`. The reader performs a baseline scan, reads the report, and confirms one alert by hand.

## Objective

The reader will start a local vulnerable teaching app, run an OWASP ZAP baseline scan against it, collect the alert report, and triage the results. The reader will confirm at least one alert manually and explain at least one false positive. The lab stops short of exploitation. The goal is competent scanning and careful reading.

## Difficulty

Intermediate. The reader needs Docker and HTTP basics. ZAP is introduced from first principles.

## Learning Outcomes

After this lab, the reader can:

1. Describe what an automated web scanner does and what it cannot do.
2. Start OWASP ZAP in Docker with the correct network settings.
3. Run a baseline scan against `127.0.0.1` only.
4. Read a ZAP alert report and explain risk, confidence, and evidence fields.
5. Distinguish a true positive from a false positive.
6. Confirm one alert with a manual request.
7. Explain why authenticated scanning needs extra setup.
8. State the limits of automated scanning.

## Prerequisites

The reader should know:

- HTTP requests, responses, and headers.
- Basic Docker commands.
- The meaning of a security alert.

Complete [[Security-Test-Plan-Lab]] first. Review [[OWASP-WSTG]] for the test categories behind the alerts.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs target and ZAP | Separate containers on a local network |
| OWASP ZAP 2.15+ | Automated scanner | Pointed only at local target |
| Python 3.11+ | Runs the target app | No external calls |
| Flask 3.0+ | Hosts the target | Local service |
| `curl` 8+ | Confirms alerts manually | Targets `127.0.0.1` |
| A browser | Optional ZAP web interface | Opens localhost only |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- OWASP ZAP 2.15.0.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.

ZAP rules change between releases. Record the exact image tag you run. New rules can add alerts. Old rules can miss them.

## Lab Architecture

The target and ZAP run as two containers on one Docker bridge network. ZAP reaches the target by container name. The host reaches the target through a loopback port mapping. The diagram shows the paths.

```mermaid
flowchart LR
  Z["ZAP container on labnet"] --> T["Target container on labnet"]
  H["Host curl on 127.0.0.1 5000"] --> T
  Z --> R["JSON or HTML alert report"]
  H --> C["Manual confirmation request"]
  T --> A["Flask routes and dummy database"]
  R --> V["Triage notes in lab folder"]
  C --> V
```

ZAP does not scan the host network or the internet. The Docker network called `labnet` contains only the two lab containers. That is the safety boundary.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory and a Docker network.

```bash
mkdir -p ~/labs/automated-scan && cd ~/labs/automated-scan
docker network create labnet
```

The network command creates an isolated bridge network. Containers attached to it can reach each other by name. They cannot reach arbitrary hosts through it.

2. Create a `Dockerfile` for the target.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The file selects Python, installs Flask, copies the app, and starts the service.

3. Create a small target app with a few common issues. Save it as `app.py`.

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

@app.get("/admin")
def admin():
    return jsonify({"note": "dummy admin page"})
```

The `/echo` route reflects input without encoding. That is a reflected cross-site scripting issue. The `/admin` route has no access control. That is a missing authorization issue. Both are safe to demonstrate in a local lab.

4. Build the target image and start it on `labnet`.

```bash
docker build -t sec-scan-target .
docker run -d --name scan-target --network labnet \
  -p 127.0.0.1:5000:5000 sec-scan-target
```

The `--network labnet` flag attaches the container to the isolated network. The port mapping binds to loopback only.

5. Confirm the target responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Scan only `http://scan-target:5000` from inside ZAP. Never enter a public address into ZAP. Never scan the host network or a shared network.

- Use the dedicated Docker network `labnet` for ZAP and the target.
- Keep the target port bound to `127.0.0.1` on the host.
- Do not enable ZAP's active scan against any system other than `scan-target`.
- Limit the scan to the target container name, not a subnet.
- Take a VM snapshot before the scan.
- Stop ZAP and the target during cleanup.

## Step-by-Step Procedure

1. Start the target container. Confirm `/health` returns 200.
2. Start ZAP on `labnet` in daemon mode. Allow connections only from the local machine.
3. Run a baseline scan against `http://scan-target:5000`. Save the report to the working directory.
4. Open the report. List each alert with its risk level and confidence.
5. Read the evidence for the cross-site scripting alert. Copy the exact request and response snippet.
6. Manually confirm that alert with `curl`. Record the response body.
7. Read the missing authorization alert. Decide whether it is a true positive for this lab.
8. Identify at least one alert that is a false positive or not applicable. Explain why.
9. Write triage notes. State which alerts you would report and which you would drop.
10. Complete Verification and Cleanup.

## Commands and Code

Start ZAP in Docker. This command runs a baseline scan and writes a JSON report.

```bash
docker run --rm --network labnet \
  -v "$PWD:/zap/wrk/:rw" \
  ghcr.io/zaproxy/zaproxy:2.15.0 \
  zap-baseline.py -t http://scan-target:5000 \
  -j -r zap-report.json
```

The `--rm` flag removes the scan container when it finishes. The `--network labnet` flag puts ZAP on the isolated network. The `-v` flag mounts the working directory so the report is written to the host. The `zap-baseline.py` script runs a short, safe set of checks. The `-t` flag names the target by container name. The `-j` flag writes JSON output. The `-r` flag names the report file. The target must be reachable as `scan-target` because Docker DNS resolves container names on a user-defined network.

Baseline scanning is passive by default. Passive scanning reads responses without changing the application. It is safer than active scanning. Active scanning sends crafted requests that can change state. This lab uses only the baseline scan. If an instructor adds active scanning, it must target `scan-target` only.

An alternative is the full ZAP interface in Docker. Start it with this command if you want to explore the desktop interface.

```bash
docker run -d --name zap --network labnet \
  -p 127.0.0.1:8080:8080 \
  ghcr.io/zaproxy/zaproxy:2.15.0 \
  zap-webswing.sh
```

The web interface opens at `http://127.0.0.1:8080`. The port mapping binds to loopback. Use the interface only for this lab target. Close it during cleanup.

Confirm the reflected input alert manually.

```bash
curl -s "http://127.0.0.1:5000/echo?q=ZAPTEST"
```

The response contains `ZAPTEST` inside a paragraph element. That confirms the reflection point. A scanner alert about reflected input is real at this point. To show that encoding is missing, send a harmless marker.

```bash
curl -s "http://127.0.0.1:5000/echo?q=%3Cb%3EZAPTEST%3C%2Fb%3E"
```

The encoded payload decodes to `<b>ZAPTEST</b>`. If the response contains the raw bold tag, the browser would render it as markup. That confirms the finding. Use only a bold tag in this lab. Do not craft a working script payload.

Inspect the report structure with Python.

```python
import json

with open("zap-report.json", encoding="utf-8") as fh:
    report = json.load(fh)

for site in report.get("site", []):
    for alert in site.get("alerts", []):
        print(alert["riskdesc"], "|", alert["name"], "|", alert["confidence"])
```

The JSON report groups alerts under sites. Each alert has a risk description, a name, and a confidence value. Risk describes impact if the alert is true. Confidence describes how sure the scanner is. Both matter. A high-risk, high-confidence alert deserves attention first. A low-confidence alert needs manual review.

Write triage notes with this structure.

```text
Alert: Web Browser XSS Protection Not Enabled
Risk: Low
Confidence: Medium
Decision: Drop for this lab
Reason: The target returns JSON in most routes and the header is advisory. Modern browsers ignore this header.

Alert: Cross Site Scripting Reflected
Risk: High
Confidence: High
Decision: Report
Reason: Manual curl request shows the marker inserted into live markup.
```

The reason is the most important line. A decision without a reason is not triage.

## Expected Output

The following output is illustrative. It was not captured from a live run. ZAP alert names and counts vary by release and by the rules enabled.

Terminal output from the baseline scan:

```text
Total of 3 URLs
100% complete
3 alerts
1 High, 1 Medium, 1 Low
```

Summary from the Python report reader:

```text
High | Cross Site Scripting (Reflected) | High
Medium | Missing Anti-CSRF Tokens | Medium
Low | X-Content-Type-Options Header Missing | Medium
```

Manual confirmation of reflection:

```html
<html><body><p>ZAPTEST</p></body></html>
```

Manual confirmation of missing encoding:

```html
<html><body><p><b>ZAPTEST</b></p></body></html>
```

The bold tag appears as markup. That proves the browser would interpret it. Record your own exact output in the lab folder.

## Technical Explanation

An automated web scanner sends requests to a target and looks for signs of known issues. Passive scanning inspects traffic without changing the application. Active scanning sends crafted inputs and observes responses. The baseline scan in this lab is passive. It is the right starting point because it is safe and fast.

ZAP is a proxy and a scanner. In desktop mode it sits between a browser and the target. It records requests and applies rules to them. In baseline mode it crawls the target and applies rules to responses. Rules are small checks for specific patterns. A rule may look for a missing header, a reflected parameter, or an error message.

Risk and confidence are separate values. Risk is the impact if the finding is real. Confidence is the scanner's certainty. A high-risk alert might be a false positive. A low-risk alert might be certain. Triage uses both. The combination tells the tester where to spend time.

False positives are alerts that are wrong or not applicable. Scanners cannot understand business context. A missing header on a JSON API may have no practical impact. A warning about a technology version may be based on a banner that the application intentionally sends. Triage removes these from the report with a written reason. Never delete an alert without a reason. The reason is the audit trail.

False negatives are issues the scanner missed. They are harder to find. Scanners struggle with business logic flaws, multi-step flows, and authorization checks that need two user accounts. This is why automated scanning complements manual testing. It does not replace it. See [[Manual-Testing-Lab]] for the human side.

Authenticated scanning adds complexity. ZAP needs a valid session to reach protected pages. The tester must provide a login request, a session identifier, and a way to verify the session. Without this setup the scan sees only public pages. Many serious findings live behind login. A plan should state whether authenticated scanning is in scope and how the session will be supplied.

Crawling is another limit. A scanner finds links and forms from responses. Routes that appear only after a JavaScript action may be missed. Modern applications render content on the client. A scan of the raw HTML can be shallow. ZAP has an AJAX spider for this case, but it needs a browser environment and more time.

Scope configuration is a safety control. ZAP can be given a target list. It can also be given an exclude list. In this lab the target is a single container name. That is the narrowest possible scope. In a real engagement, a typo in the target field can send a scan to the wrong system. Always re-read the target before starting an active scan.

Reporting closes the loop. ZAP exports JSON, HTML, and other formats. The report is evidence, not a final finding list. A tester converts alerts into findings after triage. Each finding needs a description, impact, proof, and remediation. See [[Security-Reporting-Lab]] for that step.

Alert fields deserve a closer read. The URL names the exact request that triggered the rule. The parameter identifies the input that mattered. The evidence field shows the raw request and response. The solution field offers generic advice. The reference links point to background material. A tester uses the evidence field, not the solution field, to decide whether the alert is real. Generic advice cannot know the application's design.

Scan policies shape the result. A policy enables a set of rules and sets thresholds. ZAP ships with default policies. A lab can use the defaults. A real engagement should tune the policy to the technology stack. Rules for a technology the target does not use add noise. Noise wastes triage time. Record the policy in the plan so the scan can be repeated.

Scan speed is a safety setting. A scanner that sends many requests can overwhelm a small service. Baseline mode is gentle. Active mode is louder and needs a rate limit. ZAP exposes delays and thread counts. In a shared environment, ask before increasing them. In this lab the only rule is to keep requests inside `labnet`.

## Security Analysis

The threat model in this lab has an automated tool acting as a tester. The asset is the accuracy of the assessment. The target is a local app with intentional issues.

The attack surface from the scanner's view is the set of discovered URLs and parameters. The baseline scan does not attempt exploitation. It observes. That limits risk.

The root cause of the reported XSS alert is concatenation of input into HTML without encoding. The prerequisite is a reflected parameter. The mechanism is reflection. The impact in this lab is rendering a bold tag. The scanner cannot judge impact. The tester must.

Detection by scanner uses signatures. A rule sends a marker and looks for the marker in the response. If the marker appears in a risky location, an alert is raised. This method is fast but noisy. Manual confirmation is required.

Prevention of scan errors comes from setup. Narrow scope. Correct target. Known rule set. Recorded version. Triage with reasons. These steps keep the report trustworthy.

Mitigation of the found XSS issue belongs in the app code. Encode output for HTML body context. Add a Content Security Policy. The fix is shown in [[Secure-Output-Encoding-Lab]]. This lab stops at detection and triage.

Limitations matter. Passive scanning cannot find issues that need state changes. Active scanning on a lab app is safe but can alter data. Always use dummy data. A scanner also cannot judge whether a function is privileged. Authorization needs manual tests with two accounts.

Residual risk remains if a tester accepts the report without triage. False positives waste developer time. False negatives create a false sense of safety. Both are reduced by combining automated and manual work.

## Verification

Perform these checks before finishing.

1. Confirm the scan container used `--network labnet` and target `http://scan-target:5000`.
2. Confirm the report file exists in the working directory.
3. Confirm the report lists at least two alerts with risk and confidence fields.
4. Manually confirm the reflected input alert with `curl`. Record the raw response.
5. Write a triage note for each alert with a decision and a reason.
6. Confirm at least one alert is marked as a false positive or not applicable, with a reason.
7. Confirm no request in the lab touched an address other than the target container or loopback.
8. Confirm the target is still healthy after the scan with a `/health` request.

Record a short summary of what the scan found and what you confirmed by hand.

> [!note]+ Evidence quality
>
> All scan output shown above is illustrative and was not captured from a live run. Save your own ZAP report and label excerpts as captured.

## Troubleshooting

Problem: ZAP reports "connection refused" for the target.
Solution: Confirm the target container is attached to `labnet`. Use `docker inspect scan-target` to check the network name. Confirm the target listens on `0.0.0.0` inside the container.

Problem: The report file is empty.
Solution: Check the volume mount path. The working directory must be writable. Confirm the `-j` and `-r` flags appear in the command.

Problem: Too many alerts appear.
Solution: The baseline policy may include more rules than expected. Record the ZAP version and the enabled rules. Triage each alert instead of changing rules mid-run.

Problem: The manual confirmation shows encoded output.
Solution: The parameter may be encoded by the framework. Record the difference from the scanner alert. This is a likely false positive. Explain why.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop scan-target
docker rm scan-target
docker network rm labnet
docker rmi sec-scan-target
rm -rf ~/labs/automated-scan
```

If you started the ZAP web interface, also run the following.

```bash
docker stop zap
docker rm zap
```

These commands stop and remove all lab containers, delete the network, remove the image, and delete the working directory and reports. Revert the virtual machine snapshot if you used one. Confirm no lab containers remain with `docker ps -a`.

## Review Questions

1. What is the difference between passive and active scanning?
2. Why does this lab use a baseline scan?
3. What does risk mean in a ZAP alert? What does confidence mean?
4. Give one reason to drop an alert as a false positive.
5. What can a scanner not find without two user accounts?
6. Why must authenticated scanning be configured carefully?
7. How does a narrow scope act as a safety control?
8. Why is a report not the same as a finding list?

## References

- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/) — OWASP ZAP. Accessed 2026-11-26.
- [OWASP ZAP Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/) — OWASP ZAP. Accessed 2026-11-26.
- [OWASP ZAP Docker Images](https://www.zaproxy.org/docs/docker/about/) — OWASP ZAP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [ZAP Alert Definitions](https://www.zaproxy.org/docs/alerts/) — OWASP ZAP. Accessed 2026-11-26.
- [Docker Bridge Network Documentation](https://docs.docker.com/network/drivers/bridge/) — Docker. Accessed 2026-11-26.
- [Flask Documentation: Request](https://flask.palletsprojects.com/en/stable/api/#flask.request) — Pallets Projects. Accessed 2026-11-26.
