---
title: Security Test Plan Lab
aliases:
  - Security Test Plan Lab
tags:
  - web-security
  - lab
  - security-testing
  - test-planning
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Security Test Plan Lab

> [!info]+ Key idea
>
> A security test plan turns a vague goal into bounded work. This lab scopes a test against a local dummy application, maps it to OWASP WSTG and ASVS, defines rules of engagement, and produces a plan that a tester can follow without guessing.

## Title

Security Test Plan Lab: Scoping and Documenting an Authorized Local Assessment. This lab builds a test plan for a Flask application running on `127.0.0.1`. The reader defines scope, threats, methods, stop conditions, and evidence rules before any testing begins.

## Objective

The reader will inspect a small local application, write a scope statement, identify assets and trust boundaries, select relevant test cases from the OWASP Web Security Testing Guide, set rules of engagement, and create a test matrix. The reader will then justify each choice in writing. No exploitation is required in this lab. The output is a plan document.

## Difficulty

Beginner to intermediate. The reader needs basic web knowledge. No prior assessment experience is required.

## Learning Outcomes

After this lab, the reader can:

1. Define scope, objective, and rules of engagement for a test.
2. Distinguish in-scope from out-of-scope targets.
3. Identify assets, trust boundaries, and attack surface from an application description.
4. Map test areas to OWASP WSTG categories and OWASP ASVS controls.
5. Write a simple threat model using a data-flow diagram.
6. Define stop conditions and safety limits.
7. Build a test matrix with technique, tool, and expected evidence.
8. Explain why planning prevents harm and wasted effort.

## Prerequisites

The reader should know:

- HTTP requests and responses.
- Basic authentication concepts.
- The client-server model.
- The meaning of a security finding.

Review [[OWASP-WSTG]] and [[OWASP-ASVS]] before this lab. See also `08-Penetration-Testing/` for assessment methodology in another domain.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the target app | Isolated container, loopback only |
| Python 3.11+ | Runs the app | No external calls |
| Flask 3.0+ | Hosts the target | Local service |
| A text editor | Writes the plan | No network use |
| A Mermaid-capable viewer | Reviews diagrams | Optional |

No scanning tool is required in this lab. Planning comes before tools.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.

The plan document does not depend on versions. Record versions anyway. A test plan should describe the exact environment it covers.

## Lab Architecture

The target has three routes and one database. The reader writes the plan from this description. The diagram shows the data flow that the plan must cover.

```mermaid
flowchart LR
  B["Browser on localhost"] --> W["Flask app on 127.0.0.1 5000"]
  W --> L["Login route sets session cookie"]
  W --> P["Profile route reads session"]
  W --> A["Admin route checks role"]
  L --> D["SQLite dummy database"]
  P --> D
  A --> D
  D --> R["JSON response"]
  R --> B
```

The trust boundaries are the browser to app link and the app to database link. User input crosses the first boundary. Session cookies cross it in both directions. The plan must cover input handling, session handling, and access control.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/test-plan && cd ~/labs/test-plan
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

3. Create a minimal target app. Save it as `app.py`.

```python
from flask import Flask, request, jsonify, make_response

app = Flask(__name__)
USERS = {"alice": ("user", "note one"), "bob": ("user", "note two"), "admin": ("admin", "note three")}

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/login")
def login():
    name = request.json.get("user", "")
    if name not in USERS:
        return jsonify({"error": "unknown"}), 401
    resp = make_response({"user": name})
    resp.set_cookie("user", name)
    return resp

@app.get("/profile")
def profile():
    name = request.cookies.get("user", "")
    if name not in USERS:
        return jsonify({"error": "no session"}), 401
    return jsonify({"role": USERS[name][0], "note": USERS[name][1]})

@app.get("/admin")
def admin():
    name = request.cookies.get("user", "")
    if name not in USERS or USERS[name][0] != "admin":
        return jsonify({"error": "forbidden"}), 403
    return jsonify({"secret": "dummy admin value"})
```

This target has intentionally simple flaws. It is the subject of the plan, not a production app. The app uses a client-controlled cookie so testers can see access control behavior clearly.

4. Build and start the container.

```bash
docker build -t sec-plan-lab .
docker run -d --name plan-lab -p 127.0.0.1:5000:5000 sec-plan-lab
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
> The only authorized target is the container you created at `127.0.0.1:5000`. The plan must say so explicitly.

- Write the scope in the plan before any test. An unscoped test is an unsafe test.
- The plan must forbid scanning or requesting any host other than `127.0.0.1`.
- The plan must forbid destructive actions such as deleting the database or stopping the host.
- The plan must define a stop condition for unexpected behavior.
- Take a VM snapshot before testing.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container and confirm `/health` returns 200.
2. Read the app file. List every route, parameter, and response.
3. Write a scope statement. Name the exact host, port, and routes. Name what is out of scope.
4. Identify assets. List the session cookie, the user database, and the admin secret.
5. Draw the data-flow diagram. Mark each trust boundary.
6. Select WSTG categories that apply. Justify each selection in one sentence.
7. Select ASVS chapters that apply. Choose a verification level and explain the choice.
8. Write rules of engagement. Include allowed times, allowed tools, stop conditions, and contact method.
9. Build a test matrix. Each row names a test, a technique, a tool, and the evidence to capture.
10. Review the plan against the Verification section. Then perform cleanup.

## Commands and Code

The plan is a Markdown document. There is no exploit code in this lab. The following commands help the reader gather facts for the plan. Each command is explained.

List the routes from the app file.

```bash
grep -n "@app\." app.py
```

The `grep` command finds decorator lines. The `-n` flag adds line numbers. The output gives an exact route inventory. A plan should be based on evidence, not memory.

Probe each route with `curl` to learn the response shape.

```bash
curl -s -w "\n%{http_code}\n" http://127.0.0.1:5000/health
curl -s -w "\n%{http_code}\n" -X POST -H "Content-Type: application/json" \
  -d '{"user":"alice"}' http://127.0.0.1:5000/login
curl -s -w "\n%{http_code}\n" -H "Cookie: user=alice" http://127.0.0.1:5000/profile
curl -s -w "\n%{http_code}\n" -H "Cookie: user=bob" http://127.0.0.1:5000/admin
```

The `-w` flag prints the status code. These requests are read-only. They reveal the shape of normal responses. A tester needs a baseline before sending hostile input.

Write the scope statement. Use this template in your plan file.

```text
Scope statement:
Authorized target: http://127.0.0.1:5000 only.
In scope: routes /health, /login, /profile, /admin and the HTTP headers they accept.
Out of scope: any other host, any public website, the Docker host, the virtual machine network, and all real user data.
Testing window: the duration of this lab session only.
Authorization: self-owned lab container created for this exercise.
```

The statement removes ambiguity. It names the target and the limits. Ambiguity is a common source of harm in real assessments.

Write the WSTG mapping. Use a table in the plan.

| WSTG area | Applies | Reason |
|---|---|---|
| Information Gathering | Yes | Learn routes and headers from the local app |
| Authentication Testing | Yes | The login route sets a session cookie |
| Session Management Testing | Yes | The cookie is client controlled |
| Authorization Testing | Yes | The admin route uses a role check |
| Input Validation Testing | Yes | JSON body and cookie values are parsed |
| Error Handling | Yes | Observe status codes and error bodies |
| Client-Side Testing | No | The app returns JSON only, no script |

Each row has a reason. A mapping without a reason is a guess.

Write the test matrix. Each row should follow this pattern.

```text
Test ID: AT-01
Area: Authentication Testing
Technique: Send a login request with an unknown user.
Tool: curl
Expected evidence: status 401 and an error body.
Stop condition: stop if the service returns a 500 or becomes unresponsive.
```

Repeat the pattern for each planned test. A good matrix is specific enough that another tester can run it unchanged.

Define rules of engagement in the plan.

```text
Allowed tools: curl, browser developer tools, OWASP ZAP in a local container, Python requests.
Forbidden tools: any tool that scans a network range, any tool that contacts a public host.
Rate limit: no more than five requests per second.
Stop conditions: service unavailable, unexpected process on the host, any request leaving loopback.
Evidence: status codes, response bodies, response headers, and timestamps. Store all evidence in the lab folder.
```

The rate limit protects the small lab app. The stop conditions protect the host. The evidence rule makes the report reproducible.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Route inventory:

```text
15:@app.get("/health")
19:@app.post("/login")
27:@app.get("/profile")
34:@app.get("/admin")
```

Baseline requests, shown in the order the commands were run:

```text
/health      -> 200 {"status":"ok"}
/login       -> 200 {"user":"alice"}
/profile     -> 200 {"role":"user","note":"note one"}
/admin       -> 403 {"error":"forbidden"}
```

The admin request uses Bob's cookie, so the role check denies it. Your own run prints each status on its own line with its body. Record exactly what you see.

The final deliverable is a plan file of roughly two to four pages. It contains a scope statement, asset list, data-flow diagram, WSTG mapping, ASVS selection, rules of engagement, test matrix, and stop conditions.

## Technical Explanation

A security test plan defines what will be tested, how, and under what limits. It exists for three reasons. First, it keeps the tester safe. Clear scope prevents accidental tests of systems that the tester does not own. Second, it keeps the work focused. A plan maps goals to techniques, so time is not wasted on irrelevant checks. Third, it makes results repeatable. Another tester can read the plan and reproduce the same steps.

Scope is the boundary of the test. It names targets, systems, and data that are allowed. It also names what is excluded. A good scope is precise. "Test the local app" is vague. "Test `http://127.0.0.1:5000` routes `/health`, `/login`, `/profile`, and `/admin` during this session" is precise. Precision matters more when tests are automated. A scanner given a broad scope can touch many hosts.

Rules of engagement are the agreed conditions for testing. They include timing, tools, rate limits, stop conditions, and communication. In a professional engagement the client signs them. In this lab the tester writes them for themselves. The habit matters. Stop conditions are especially important. If a target becomes unavailable, testing must pause. If a request leaves loopback, the test must stop.

Assets are things of value that need protection. In this lab the assets are the session cookie, the user database records, and the admin secret. Attack surface is the set of places where an attacker can send input. The routes and their parameters form the attack surface. A data-flow diagram shows how input moves between them. Trust boundaries are the crossings. Each crossing deserves a control and a test.

The OWASP Web Security Testing Guide is a catalogue of test cases. It organizes tests into categories such as Information Gathering, Authentication Testing, and Authorization Testing. The guide is a source of test ideas, not a script. A tester selects the categories that apply to the target. A JSON-only API has no client-side script tests. A login form has authentication tests. Selection is a reasoning step.

The OWASP Application Security Verification Standard is a catalogue of requirements. WSTG asks "how do I test?" ASVS asks "what must be true?" A plan can use both. Choose a verification level that matches the risk. ASVS Level 1 is a baseline for low-risk applications. Level 2 suits most business applications. Level 3 suits high-value systems. This lab uses Level 1 because the app is a teaching target. The plan should state the level and the reason.

A test matrix turns categories into actions. Each row names a test identifier, an area, a technique, a tool, expected evidence, and a stop condition. The expected evidence is important. Without it, a tester cannot tell a finding from normal behavior. The stop condition keeps each test bounded.

Threat modeling is the practice of asking what can go wrong. A simple approach names assets, boundaries, and threats. For each boundary, ask how an attacker might cross it without permission. That question generates test cases. It also explains why a test matters. A test without a threat behind it is busywork.

Planning also sets evidence rules. Evidence includes status codes, bodies, headers, and timestamps. Screenshots help for browser behavior. Raw request and response files help for replay. Evidence must be stored in the lab folder. Never paste real customer data into a report.

Threat modeling gives the matrix a reason. A simple method names assets, boundaries, and threats. For each boundary ask how an attacker might cross it without permission. That question generates tests. It also lets the tester explain why a test is in the plan. A test without a threat behind it is busywork.

Deliverables belong in the plan. Name the files the test will produce. A typical set includes the plan itself, raw evidence, a findings report, and a remediation tracker. Naming them early prevents lost evidence. It also tells the reviewer what to expect.

Change control is part of the plan. Applications change during an engagement. A new route may appear. A scope item may need to be added. The plan should state how changes are recorded. Write the change, update the scope, and continue. Never widen scope silently.

## Security Analysis

The threat model in the plan covers an unauthenticated or low-privileged user who sends HTTP requests to the local app. The assets are the session cookie, the user records, and the admin secret.

The attack surface is four routes. `/health` reveals service state. `/login` accepts JSON and sets a cookie. `/profile` reads a cookie. `/admin` reads a cookie and checks a role.

The plan does not itself test vulnerabilities. It prevents unsafe testing. The main risk in this lab is scope creep. A tester who forgets scope may point a tool at the host network. The plan forbids that. A second risk is destructive testing. The plan forbids deleting data and stopping the host. A third risk is rate-based denial of service. The plan sets a rate limit.

Detection during testing means watching for signals that the target is stressed. Response time, error rates, and container health are signals. The plan names them as stop conditions.

Prevention of harm comes from rules, not tools. A tool will happily scan any address it is given. The plan is the control. This is why planning precedes tool use.

Mitigation if a stop condition triggers follows a clear order. Stop the test. Record what happened. Revert the VM snapshot. Review the plan and fix the gap. Resume only after the target is healthy.

Limitations matter. A plan cannot predict every behavior. New routes may be discovered during testing. The plan needs a change process. Record the change, update the scope, and continue. This lab keeps the app static so the plan stays simple.

Residual risk remains even with a good plan. A tester may misread a response. Evidence rules reduce that risk. Peer review of the plan reduces it further.

## Verification

Check the plan before you finish.

1. Confirm the scope statement names one host and one port.
2. Confirm an explicit out-of-scope list.
3. Confirm an asset list with at least three entries.
4. Confirm a data-flow diagram with marked trust boundaries.
5. Confirm a WSTG mapping where every row has a reason.
6. Confirm an ASVS level and a one-sentence reason.
7. Confirm rules of engagement include tools, rate limit, stop conditions, and evidence rules.
8. Confirm the test matrix has at least eight rows with identifiers.
9. Confirm every test row names expected evidence.
10. Confirm the plan forbids public hosts in writing.

Ask a partner to read the plan and answer this question: "What exactly may I test?" If they cannot answer from the plan alone, revise it.

> [!note]+ Evidence quality
>
> Baseline output shown above is illustrative and was not captured from a live run. Record your own observations in the plan and label them as captured.

## Troubleshooting

Problem: The route inventory command returns nothing.
Solution: Confirm you are in the working directory that holds `app.py`. Use `pwd` to check. Use `ls` to list files.

Problem: Baseline requests return connection refused.
Solution: The container is not running. Run `docker ps` and start it again if needed.

Problem: The plan feels too short.
Solution: Add reasons. A short plan with clear reasons is better than a long plan full of generic text. Check each row for a specific target and a specific rule.

Problem: The WSTG mapping includes categories that do not apply.
Solution: Remove them. A mapping is a selection, not a checklist to complete.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop plan-lab
docker rm plan-lab
docker rmi sec-plan-lab
rm -rf ~/labs/test-plan
```

These commands stop and remove the container and image and delete the working directory. Keep a copy of the plan document if you want to reuse it in later labs. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. Why must scope be written before testing starts?
2. Give one example of an in-scope item and one out-of-scope item from this lab.
3. What is the difference between an asset and an attack surface?
4. What question does WSTG answer? What question does ASVS answer?
5. Why does each WSTG mapping row need a reason?
6. What is a stop condition, and why is it required?
7. What evidence should a test matrix name?
8. Why is a plan a safety control and not just paperwork?

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Testing Guide: Scope and Engagement](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/README) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [PTES Technical Guidelines](http://www.pentest-standard.org/index.php/PTES_Technical_Guidelines) — Penetration Testing Execution Standard. Accessed 2026-11-26.
- [Flask Documentation: Request](https://flask.palletsprojects.com/en/stable/api/#flask.request) — Pallets Projects. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Testing methodology](https://portswigger.net/web-security/how-to-test) — PortSwigger. Accessed 2026-11-26.
