---
title: Authentication Logging Lab
aliases:
  - Authentication Logging Lab
  - Login Telemetry Exercise
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Logging Lab

> [!info]+ Key idea
>
> Security logs record authentication decisions without leaking secrets. You will build a local login service that logs failures, detects brute force and credential stuffing patterns, and then fix a noisy implementation that recorded passwords and enabled account enumeration through error messages.

## Title

Authentication Logging Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Generate dummy login events against a local service, inspect structured log records, and build a simple rule that flags repeated failures from one address and password spraying across many accounts. Then remove secret leakage from logs and error responses while keeping enough detail for detection.

Use invented users and passwords only. Never log a real password or a full session token. Keep all events inside the lab container.

## Difficulty

Intermediate

## Learning Outcomes

1. List the useful fields in an authentication log record.
2. Explain why passwords and tokens must never be logged.
3. Detect a brute force pattern from one source address.
4. Detect password spraying across many accounts.
5. Return uniform failures without revealing account existence.
6. Describe alerting thresholds and their false-positive trade-offs.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Account-Lockout-and-Rate-Limiting]], [[Broken-Authentication-Web]], [[Session-Revocation-and-Monitoring]].

You should know what a log line is and that JSON can represent a structured event. The lab writes logs to a file inside the container.

## Required Tools

Python with Flask and SQLite. Use curl to generate events. A small Python script parses the log and produces counts.

| Tool | Purpose in this lab |
|---|---|
| Docker Engine 27.x | Runs the isolated vulnerable application and helper services on a private bridge network. |
| `curl` 8.x | Sends hand-built HTTP requests and shows raw headers and bodies. |
| Python 3.12 with `requests` 2.32 | Drives the application and checks responses in scripts. |
| Burp Suite Community 2025.x or OWASP ZAP 2.16 | Intercepts and replays requests through a local proxy. |
| Chromium or Firefox (current stable) | Runs the browser side of the lab and exposes developer tools. |
| A text editor | Lets you read and change the lab source files. |

Install every tool inside the lab host or a dedicated virtual machine. Do not install test tooling on a production host.

## Software Versions

| Component | Version used in this lab | Notes |
|---|---|---|
| Docker Engine | 27.x | Confirmed with `docker version --format '{{.Server.Version}}'`. |
| Docker Compose | v2.29.x | Plugin form `docker compose version`. |
| Python | 3.12.x | Confirmed with `python3 --version`. |
| `requests` | 2.32.x | Confirmed with `python3 -c "import requests; print(requests.__version__)"`. |
| curl | 8.x | Confirmed with `curl --version`. |
| Base image | `python:3.12-slim` | Pinned by digest in a real lab; a tag is fine for this local exercise. |

Version numbers are the ones this lab was written against. Newer compatible versions usually work. Record the exact versions you run in your lab report.

## Lab Architecture

```mermaid
flowchart TD
  A["Login attempt"] --> B["Validate credentials"]
  B --> C["Write structured event"]
  C --> D["Aggregate by source address"]
  C --> E["Aggregate by account"]
  D --> F["Alert on repeated failures"]
  E --> F
```

The same event feeds two aggregations. One finds brute force from a single address. The other finds spraying across many accounts. Alerts come from patterns, not from a single failure.

## Environment Setup

Create the lab folder and start the stack.

```bash
mkdir -p ~/auth-logging-lab && cd ~/auth-logging-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and perform three successful logins with dummy accounts.
2. Inspect the log file. Confirm the early version writes the password value.
3. Generate ten failures from one address using curl. Run the analysis script and confirm a brute force flag.
4. Generate one failure for each of five different users with the same password. Confirm a spraying flag.
5. Change the app to log a password marker such as a hash prefix or omit the password entirely. Confirm the log no longer contains secrets.
6. Change error responses to a uniform message and status. Confirm an unknown user looks the same as a wrong password.
7. Re-run the analysis and confirm detection still works without secret values.
8. Add a simple rate limit that returns HTTP 429 after a threshold. Confirm it triggers.
9. Write a short note on false positives and why a shared network address can skew counts.

## Commands and Code

The early logger leaks the password.

```python
import logging
logging.warning(f"login failed user={user} password={password}")
```

This is a defect. Passwords in logs persist in backups and log pipelines and are readable by many people.

The fixed logger writes structured events without secrets.

```python
import json, time, logging

def log_event(event, user, source, success):
    record = {
        "ts": int(time.time()),
        "event": event,
        "user_hash": hashlib.sha256(user.encode()).hexdigest()[:12],
        "source": source,
        "success": bool(success)
    }
    logging.info(json.dumps(record))
```

A short hash of the username allows correlation without storing the identity in plain text. In many systems the username is not secret, so plain usernames are acceptable. The password is never included.

The detection script counts failures by source and by account.

```python
import json
from collections import Counter

events = [json.loads(line) for line in open("/app/auth.log")]
by_source = Counter(e["source"] for e in events if not e["success"])
by_user = Counter(e["user_hash"] for e in events if not e["success"])

print("sources:", by_source.most_common(3))
print("users:", by_user.most_common(3))
print("brute_force:", [s for s, n in by_source.items() if n >= 10])
```

A real system would use a time window. This lab counts across the whole file for clarity.

Generate failures with curl.

```bash
for i in $(seq 1 10); do
  curl -s -o /dev/null -X POST http://127.0.0.1:5000/login     -d 'user=lab-user' -d 'password=wrong-dummy'
done
```

## Expected Output

The output below is illustrative and was not captured from a live run.

An early log line:

```text
login failed user=lab-user password=wrong-dummy
```

A fixed log line:

```json
{"ts": 1764164100, "event": "login", "user_hash": "3f9a2b1c0d4e", "source": "172.18.0.1", "success": false}
```

Analysis output:

```text
sources: [('172.18.0.1', 10)]
users: [('3f9a2b1c0d4e', 5)]
brute_force: ['172.18.0.1']
```

No password appears in the fixed log. Uniform error responses return the same text for all failures.

## Technical Explanation

Authentication logs support detection, incident response, and compliance. A useful record includes a timestamp, event type, source address, a user identifier, and the outcome. Correlation fields let an analyst reconstruct a sequence of events.

Passwords, session identifiers, and full tokens must never be logged. Logs are copied into central systems, indexed, backed up, and read by many people. A secret written once can persist for years. If a value must be correlated, store a short hash or a marker.

Detection rules come from patterns. Brute force is many failures from one source against one account. Password spraying is a small number of failures across many accounts from one source, using a common password. Credential stuffing is many accounts with different passwords, often from many sources. The lab implements the first two in a simple form.

Time windows matter. A threshold of ten failures in one hour is very different from ten in one minute. A shared network address, such as a corporate proxy, creates false positives because many users appear from one source. Combine source counts with account counts and known context before alerting.

Uniform responses are both a security control and a logging concern. An error message that says the account does not exist enables enumeration. The log can still record the internal reason for an analyst, while the response says only that login failed.

Rate limiting and alerting are different controls. Rate limiting stops an attack in progress. Alerting tells a human that it happened. Use both. Log the decision to apply a limit so analysts can see when it triggered.

Event ordering matters during an incident. Each record should carry a timestamp from the server, not from the client. Use a common time standard such as Coordinated Universal Time and synchronise hosts with a time service. When several services log the same login, a shared request identifier lets an analyst join their records. Without it, reconstructing a sequence across a load balancer and an identity service is slow and error prone.

Retention is a policy decision that belongs in the design. Authentication events are valuable for months after an incident, but they describe individuals. Define how long raw source addresses are kept and when they are replaced with a daily hash. Restrict access to the log store and record who reads it. A log that contains secrets or excessive personal data becomes a liability of its own.

Finally, think about what is not logged. A successful login after a long absence, a new device, and a change of multi-factor settings are all worth recording. A failed login is only one signal. A quiet attacker with valid credentials produces no failures. Alerting on unusual success patterns, such as a new source for an account, closes part of that gap.

## Security Analysis

The root cause addressed is insufficient visibility into authentication abuse and excessive detail in logs and responses.

Prerequisites for detection are structured records, reliable timestamps, and a place to aggregate events.

Impact of good logging is faster detection of brute force, spraying, and stuffing. Impact of poor logging is missed attacks and leaked secrets.

Detection rules need tuning. Start with conservative thresholds and measure false positives. Review alerts after deployment.

Prevention guidance has four parts. Log decisions without secrets. Use consistent structured fields. Build patterns for source and account aggregates. Keep user-facing errors uniform.

Limitations include clock skew across services, log loss, and attackers who use many source addresses. Distributed attackers require correlation across accounts rather than sources. Privacy rules may restrict storing raw addresses, so consider a daily hash of the source for long-term retention.

Test the detection rules with synthetic events before you rely on them. Generate a burst from one address and confirm the alert fires. Then generate the same burst spread over a day and confirm it does not. Tuning in a lab is cheaper than tuning during a real incident. Record the thresholds you chose and the reason for each one in your report. Revisit the thresholds when the user population or network layout changes.

## Verification

Confirm the early log contained the password and that the fixed log does not. Confirm each fixed record is valid JSON with the expected fields.

Confirm the brute force rule flags the single source after ten failures. Confirm the spraying rule flags five accounts with one password. Confirm a single failure does not trigger an alert.

Confirm uniform error responses. Confirm an unknown user and a wrong password produce the same text and status.

Confirm the rate limit returns HTTP 429 after the threshold and that the event appears in the log.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Log file empty | Wrong path or buffering. | Flush the handler and confirm the file path in the container. |
| Analysis script finds nothing | Failure records missing `success` field. | Use consistent structured events. |
| Alert flags legitimate traffic | Shared proxy address. | Add account diversity and time-window logic. |
| Password still appears | Old logger path still active. | Remove the flawed route or route it through the fixed logger. |


| Symptom | Likely cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect` | The container is still starting or the port is not published. | Run `docker compose ps` and wait until the service shows `Up`. |
| Port already in use | Another process holds the host port. | Change the host port in the compose file or stop the conflicting process. |
| Empty response body | The route does not match the path or method. | Check the route table in the source and the `-X` method in your request. |
| Browser shows cached content | The browser cached an earlier response. | Hard reload with `Ctrl+F5` or clear site data in developer tools. |
| Script raises `ModuleNotFoundError` | A Python package is missing. | Install it inside the lab virtual environment with `pip install`. |

## Cleanup

Cleanup removes the containers, network, and files you created. Run it from the lab folder.

```bash
docker compose down --volumes --remove-orphans
docker network prune -f
rm -rf ./lab-artifacts
```

The `down` command with `--volumes` removes the named volumes that held dummy data. `--remove-orphans` removes containers from an older compose project with the same name. `network prune` removes unused bridge networks; run it only on a lab host. The `rm` command deletes local scratch output. Check with `docker ps -a` and `docker network ls` that no lab resource remains.

## Review Questions

1. Which fields belong in a useful authentication log record?
2. Why must passwords never be written to logs?
3. How does password spraying differ from brute force?
4. Why should user-facing errors be uniform?
5. Why is a shared proxy address a source of false positives?

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-26.
- [RFC 6238: TOTP Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
