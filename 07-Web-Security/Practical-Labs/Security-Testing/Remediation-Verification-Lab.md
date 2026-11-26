---
title: Remediation Verification Lab
aliases:
  - Remediation Verification Lab
tags:
  - web-security
  - lab
  - security-testing
  - remediation
  - verification
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Remediation Verification Lab

> [!info]+ Key idea
>
> A fix is not done until a retest proves it. This lab applies fixes to two local findings, replays the original proof steps, checks for regressions, and records a clear pass or fail decision.

## Title

Remediation Verification Lab: Proving That Fixes Work Without Breaking Normal Use. This lab starts from the findings of [[Security-Reporting-Lab]], applies code fixes, and verifies them with the same requests plus regression checks.

## Objective

The reader will apply two fixes to a local app: encode reflected output and remove a debug flag. The reader will replay the original proof requests, confirm the issues are gone, and confirm that normal requests still work. The reader will also run a scan to check for new issues and record a final decision.

## Difficulty

Intermediate. The reader needs the evidence from the reporting lab and basic Flask knowledge.

## Learning Outcomes

After this lab, the reader can:

1. Explain why a fix needs a retest.
2. Replay original proof steps against a patched build.
3. Confirm that the specific behavior changed as planned.
4. Run regression checks on normal traffic.
5. Check that a fix did not introduce a new issue.
6. Write a clear pass or fail decision with evidence.
7. Explain partial fixes and when to reject them.
8. Close the loop from finding to fix to proof.

## Prerequisites

The reader should know:

- HTTP requests and responses.
- Output encoding and information disclosure basics.
- Basic Docker commands.

Complete [[Security-Reporting-Lab]] first and keep its report. The proof steps from that report are the tests in this lab. Review [[Secure-Output-Encoding-Lab]] for the encoding fix.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs target and ZAP | Isolated containers, loopback only |
| Python 3.11+ | Runs the app | No external calls |
| Flask 3.0+ | Hosts the patched target | Local service |
| `curl` 8+ | Replays proof steps | Targets `127.0.0.1` |
| OWASP ZAP 2.15+ | Regression scan | Scans local target only |
| A text editor | Applies fixes and writes decision | No network use |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.
- OWASP ZAP 2.15.0.

Record the patched image tag. A retest against the wrong build proves nothing. Use a new tag such as `sec-report-lab:fixed` so the original and patched images stay distinct.

## Lab Architecture

The lab keeps the original app and builds a patched version. The same proof steps run against both. The diagram shows the comparison.

```mermaid
flowchart LR
  P["Proof steps from the report"] --> O["Original image sec-report-lab"]
  P --> F["Patched image sec-report-lab fixed"]
  O --> RO["Observed vulnerable responses"]
  F --> RF["Observed patched responses"]
  RO --> C["Comparison table"]
  RF --> C
  RF --> RG["Regression checks on normal traffic"]
  RG --> D["Pass or fail decision"]
  C --> D
```

The comparison is the heart of verification. The same request must produce a different, safer response. Normal traffic must stay the same.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory and copy the original app.

```bash
mkdir -p ~/labs/remediation-verify && cd ~/labs/remediation-verify
```

The command creates and enters a dedicated folder.

2. Create the original app from the reporting lab as `app-vulnerable.py`.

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

This is the pre-fix build. Keep it so the reader can compare responses. Do not delete it.

3. Create the patched app as `app.py`.

```python
from flask import Flask, request, jsonify, make_response
from markupsafe import escape

app = Flask(__name__)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/echo")
def echo():
    q = request.args.get("q", "")
    safe = escape(q)
    body = "<html><body><p>" + str(safe) + "</p></body></html>"
    response = make_response(body)
    response.headers["Content-Security-Policy"] = "default-src 'self'; script-src 'none'"
    response.headers["X-Content-Type-Options"] = "nosniff"
    return response

@app.get("/info")
def info():
    return jsonify({"server": "lab-flask-dummy"})
```

The patched `/echo` route encodes the input with `escape`. Angle brackets become entities. The Content Security Policy and `nosniff` header add defense in depth. The patched `/info` route removes the debug key. No other behavior changes.

4. Create two Dockerfiles. First the original.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app-vulnerable.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

Save this as `Dockerfile.vulnerable`. Then the patched one.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

Save this as `Dockerfile`. Two files keep the builds separate.

5. Build both images and start both containers on loopback with different host ports.

```bash
docker build -f Dockerfile.vulnerable -t sec-report-lab:original .
docker build -t sec-report-lab:fixed .
docker run -d --name report-original -p 127.0.0.1:5000:5000 sec-report-lab:original
docker run -d --name report-fixed -p 127.0.0.1:5001:5000 sec-report-lab:fixed
```

The original listens on host port 5000. The patched build listens on host port 5001. Both bind to loopback. The same proof steps can run against each by changing the port.

6. Confirm both respond.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5001/health
```

Expected output is `200` twice.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Test only the two local containers. Never expose them on a shared network. Never treat a patched build as verified until you replay the original proof steps.

- Use dummy values and harmless markers.
- Keep both containers on loopback.
- Take a VM snapshot before testing.
- Do not run an active scan against any host other than the patched container.
- Remove both containers and networks during cleanup.

## Step-by-Step Procedure

1. Start both containers. Confirm both `/health` routes return 200.
2. Copy each proof step from the report. Run it against the original build. Record the result.
3. Run the same proof step against the patched build. Record the result.
4. Compare the two results. Decide whether the specific behavior changed as planned.
5. Run regression checks with normal input. Confirm the app still works.
6. Confirm the new security headers appear on `/echo`.
7. Check for a partial fix. Ask whether the debug key was truly removed, not renamed.
8. Run a baseline ZAP scan against the patched build. Triage any new alerts.
9. Write a decision table with pass or fail for each finding.
10. Complete Verification and Cleanup.

## Commands and Code

Replay the reflected input proof against the original build.

```bash
curl -s "http://127.0.0.1:5000/echo?q=%3Cb%3E REPORTMARK %3C%2Fb%3E"
```

The original returns the bold tag as markup. Now run the same request against the patched build.

```bash
curl -s "http://127.0.0.1:5001/echo?q=%3Cb%3E REPORTMARK %3C%2Fb%3E"
```

The patched build returns encoded entities. The marker still appears as text, but the tag is inert.

Replay the information disclosure proof.

```bash
curl -s http://127.0.0.1:5000/info
curl -s http://127.0.0.1:5001/info
```

The original returns a `debug` key. The patched build returns only the server name. Confirm the key is gone. Check for a renamed key such as `dbg` or `debug_mode`. A fix that renames the key is a partial fix. It does not remove the disclosure.

Run regression checks with normal input.

```bash
curl -s -w "\n%{http_code}\n" "http://127.0.0.1:5001/echo?q=hello"
curl -s -w "\n%{http_code}\n" http://127.0.0.1:5001/info
curl -s -w "\n%{http_code}\n" http://127.0.0.1:5001/health
```

Expected status is 200 for all three. The normal name `hello` should appear as text. The info route should still return the server name. The health route should stay unchanged. A fix that breaks normal behavior is not acceptable.

Confirm the security headers.

```bash
curl -s -D - -o /dev/null "http://127.0.0.1:5001/echo?q=hello"
```

Confirm `Content-Security-Policy` and `X-Content-Type-Options` appear. These were not part of the original finding. They are extra defense. Record them as added controls.

Create a decision table in your notes.

```text
Finding | Proof step | Expected after fix | Observed | Decision
Reflected input | GET /echo?q=<b> REPORTMARK </b> | tag encoded in raw HTML | entities present | Pass
Debug flag | GET /info | no debug key | key absent | Pass
Regression | GET /echo?q=hello | 200 with text | 200 with text | Pass
Headers | GET /echo | CSP and nosniff present | both present | Pass
```

The decision column must say Pass or Fail. Do not use "probably". A retest is a binary decision backed by evidence.

Run a baseline scan on the patched build. Use an isolated network as in the scanning lab.

```bash
docker network create verify-net
docker run -d --name zap --network verify-net \
  -p 127.0.0.1:8080:8080 \
  ghcr.io/zaproxy/zaproxy:2.15.0 zap-webswing.sh
```

For a simpler command-line check, run the baseline script with a loopback host override. Because ZAP runs in a container, use the host gateway address or place the patched app on the same network. The safest approach is to start a second patched container on `verify-net`.

```bash
docker run -d --name verify-target --network verify-net sec-report-lab:fixed
docker run --rm --network verify-net \
  -v "$PWD:/zap/wrk/:rw" \
  ghcr.io/zaproxy/zaproxy:2.15.0 \
  zap-baseline.py -t http://verify-target:5000 -j -r verify-report.json
```

The target is named `verify-target` on the isolated network. ZAP cannot reach any other host through this scope. Compare the new report with the report from the scanning lab. Confirm that the reflected input alert is gone or reduced. Triage any remaining alerts with reasons.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Original reflected input:

```html
<html><body><p><b> REPORTMARK </b></p></body></html>
```

Patched reflected input:

```html
<html><body><p>&lt;b&gt; REPORTMARK &lt;/b&gt;</p></body></html>
```

Original info response:

```json
{"debug": true, "server": "lab-flask-dummy"}
```

Patched info response:

```json
{"server": "lab-flask-dummy"}
```

Patched response headers, abbreviated:

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'; script-src 'none'
X-Content-Type-Options: nosniff
```

The difference is the whole point of verification. The hostile marker is still visible as text. The markup is no longer live. The debug key no longer exists.

## Technical Explanation

Remediation verification is the retest that closes a finding. It answers one question: did the fix change the specific behavior that was reported? The retest must use the original proof steps. A new test can miss the defect. A tester who invents a different payload has not verified the fix.

Verification needs the original build and the patched build. Running both makes the comparison visible. The original shows the bad behavior. The patched build shows the corrected behavior. If only the patched build is available, the tester relies on memory. Memory is weak evidence. Keeping both images is cheap.

A pass decision has three conditions. First, the reported behavior changed in the expected way. Second, normal traffic still works. Third, no new issue was introduced. Missing any one condition means the fix is incomplete. A fix that removes a feature to remove a bug may pass the first condition and fail the second. That is a regression.

Partial fixes are common. A developer may rename a leaked key instead of removing it. A developer may encode output on one route but not on a shared helper. A developer may add a header without fixing the underlying output encoding. Each case looks fixed at a glance. The original proof step exposes it. Always check for variants of the same issue.

Regression testing is the second half. A fix changes code. Code changes can break other behavior. Run normal requests through the patched build. Confirm status codes and response bodies match the expected baseline. If a fix breaks normal use, it must be revised even if the security issue is gone.

A scan after the fix checks for new issues. Compare reports, not just alert counts. An alert may disappear while a new one appears. Record the differences. Triage new alerts with reasons. A scan is a broad check. It does not replace the specific proof step.

Evidence for verification is as important as evidence for the finding. Save raw responses from both builds. Record the image tags and timestamps. A future reader should be able to see why the decision was pass. Store the decision table with the report.

The loop from finding to verification is a core secure development practice. It fits inside a secure software development lifecycle. The steps are plan, test, report, fix, verify, and close. Skipping verification leaves findings open in a tracker long after the code changed. That is a common failure in real teams.

In OWASP terms, the reflected input finding maps to A05 Injection in the 2025 release. The debug flag disclosure may map to A01 Broken Access Control or A04 Cryptographic Failures depending on the data. In this lab the value is a dummy flag, so the lower category is not claimed. State what the data actually is.

Change control surrounds the retest. A fix should arrive with a build tag and a short description. The tester checks out or deploys that exact build. Without this link, a pass may apply to different code than the one that ships. Record the tag in the decision table. Keep the old build until the decision is final.

A false pass is the main risk. It happens when the tester uses a payload that never triggered the original issue. It also happens when the tester checks the symptom but not the cause. A header added without encoding is a symptom fix. The proof step still shows live markup. Always use the original request. Add variants only after the original passes.

Closing a finding is a decision with evidence. Mark a finding closed only when the proof fails, the regression checks pass, and no new alert appears. Mark it open again if any condition fails. Do not close a finding on a verbal claim. The tracker should show who verified and when. That record protects the team when a question comes later.

## Security Analysis

The threat model of verification has a tester checking a patched build. The asset is confidence in the fix. A false pass is the main risk. A false pass happens when the tester uses a weak proof or skips regression checks.

The attack surface is the same two routes. The proof steps are unchanged. Only the build changes.

The root cause of the original issues was concatenation into HTML and inclusion of an internal flag. The patched code addresses both roots. Encoding happens at output. The debug key is removed from the response.

Detection of a partial fix uses variant checks. Try uppercase markers. Try nested tags. Check for renamed keys. These checks are cheap and catch common mistakes.

Prevention of a false pass comes from method. Use the original proof. Compare both builds. Run regression checks. Scan for new issues. Write a binary decision.

Mitigation if a retest fails follows a clear order. Mark the finding as open again. Send the evidence to the developer. Ask for a corrected fix. Rebuild with a new tag. Retest from the start. Do not accept a verbal claim that the fix works.

Limitations matter. This lab uses two simple issues. Real fixes can touch many files and services. Verification may need a staged environment and a longer test window. The method stays the same.

Residual risk remains. A fix may work in the lab build but fail in production configuration. Environment differences such as proxies and caches can change behavior. A production retest is still needed after deployment.

## Verification

Perform these checks before finishing.

1. Confirm the original and patched images have different tags.
2. Confirm both containers respond on their loopback ports.
3. Confirm the original proof step still shows the bad behavior on the original build.
4. Confirm the same proof step shows the corrected behavior on the patched build.
5. Confirm at least one variant payload also fails on the patched build.
6. Confirm the debug key is absent and no renamed key carries the same value.
7. Confirm three normal requests return 200 with expected bodies.
8. Confirm the new headers appear on the patched `/echo` route.
9. Confirm the baseline scan report exists and was triaged.
10. Confirm each row in the decision table says Pass or Fail with a file reference.

Write a final paragraph that states which findings are closed and which remain open.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Save your own raw responses from both builds and label them as captured.

## Troubleshooting

Problem: Both builds return the same response.
Solution: The containers may share an image tag or the port mapping may be wrong. Use `docker images` to check tags. Confirm port 5000 maps to the original and 5001 to the patched build.

Problem: The patched build returns encoded output but the marker is missing.
Solution: Confirm the query string is correct. The marker includes spaces. `curl` encodes them. Check the raw URL.

Problem: The debug key is gone but a similar key remains.
Solution: Treat this as a partial fix. Record it as Fail. Ask for the internal state to be removed, not renamed.

Problem: The scan reports an alert on the patched build.
Solution: Triage it. Compare it with the earlier report. If it is new and real, mark the finding as open and retest after another fix.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop report-original report-fixed verify-target zap
docker rm report-original report-fixed verify-target zap
docker network rm verify-net
docker rmi sec-report-lab:original sec-report-lab:fixed
rm -rf ~/labs/remediation-verify
```

If you did not start the ZAP web interface, remove `zap` from the stop and rm commands. These commands stop and remove all lab containers, delete the network, remove both images, and delete the working directory and reports. Revert the virtual machine snapshot if you used one. Confirm no lab containers remain with `docker ps -a`.

## Review Questions

1. Why must verification replay the original proof steps?
2. What three conditions make a retest a pass?
3. Give one example of a partial fix from this lab.
4. Why keep the original build available?
5. Why run regression checks after a fix?
6. What should a tester do when a retest fails?
7. Why compare scan reports instead of alert counts?
8. Where does verification fit in the plan-test-report-fix loop?

## References

- [OWASP Web Security Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/latest/6-Reporting/) — OWASP. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/) — OWASP ZAP. Accessed 2026-11-26.
- [MarkupSafe Documentation](https://markupsafe.palletsprojects.com/en/stable/) — Pallets Projects. Accessed 2026-11-26.
- [Flask Documentation: Response headers](https://flask.palletsprojects.com/en/stable/api/#flask.Response.headers) — Pallets Projects. Accessed 2026-11-26.
- [Docker Documentation: docker build](https://docs.docker.com/reference/cli/docker/image/build/) — Docker. Accessed 2026-11-26.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
