---
title: Multi-Factor Authentication with TOTP Lab
aliases:
  - MFA TOTP Lab
  - TOTP Lab
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Multi-Factor Authentication with TOTP Lab

> [!info]+ Key idea
>
> Time-based one-time passwords add a second factor that changes every 30 seconds. You will enrol a dummy account, verify a TOTP code with a trusted library, test clock skew and replay, and compare with a weak implementation that accepts any six-digit number.

## Title

Multi-Factor Authentication with TOTP Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local login flow with TOTP based on RFC 6238. Generate a secret and an otpauth URI, verify codes with a small window for clock skew, reject reused codes, and show that a weak check that only looks at length is trivially bypassed.

Use the dummy account `lab-user@example.test`. Record the shared secret in your lab notes only. Never use a real authenticator app account for this lab.

## Difficulty

Intermediate

## Learning Outcomes

1. Describe HOTP and TOTP and how time replaces the counter.
2. Generate a random base32 secret for a dummy user.
3. Verify a six-digit code with a permitted clock-skew window.
4. Reject a code that was already used within its time step.
5. Explain why a six-digit code alone is not a second factor.
6. Explain recovery codes and their storage requirements.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Multi-Factor-Authentication]], [[Authentication-Factors]], [[Password-Based-Authentication]], [[JWT-Verification]].

You should know that one-time passwords are short numeric codes that change over time. The lab uses Python instead of a phone app so verification is repeatable.

## Required Tools

Python with `pyotp` and `qrcode` installed in the container. The console prints the current code so no phone is needed.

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
  A["Password accepted"] --> B["Prompt for TOTP code"]
  B --> C["Compute expected code from secret and time"]
  C --> D["Compare with submitted code within skew"]
  D --> E{"Match and not replayed"}
  E -->|Yes| F["Mark step used and issue session"]
  E -->|No| G["Reject login"]
```

The second factor is checked after the password. The server keeps a small record of used time steps so a code cannot be replayed while it is still valid.

## Environment Setup

Create the lab folder and start the container.

```bash
mkdir -p ~/mfa-totp-lab && cd ~/mfa-totp-lab
docker compose up --build -d
docker compose exec app python enroll.py
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the container and run the enrolment script. Record the base32 secret and otpauth URI.
2. Print the current code with Python. Confirm it changes when the 30-second step advances.
3. Log in with the dummy password and the current code. Confirm success.
4. Replay the same code within the same step. Confirm the fixed version rejects it.
5. Submit a code from 30 seconds in the future. Confirm it is accepted with the configured skew.
6. Submit a code from five minutes away. Confirm rejection.
7. Switch to the weak check that only validates length. Confirm any six-digit value succeeds.
8. Generate recovery codes and confirm each works once and is then removed.
9. Write notes on why TOTP is stronger than SMS and what it does not protect against.

## Commands and Code

Enrolment creates a random secret and an otpauth URI.

```python
import pyotp

secret = pyotp.random_base32()
uri = pyotp.TOTP(secret).provisioning_uri(
    name="lab-user@example.test", issuer_name="Lab App")
print("secret:", secret)
print("uri:", uri)
```

`random_base32` uses a secure random source. The URI can be turned into a QR code by a real authenticator app, but the lab prints the code directly.

Verification uses a small skew window and a replay record.

```python
import pyotp, time

USED_STEPS = set()

def verify_totp(secret, code, skew=1):
    totp = pyotp.TOTP(secret)
    ok = totp.verify(code, valid_window=skew)
    if not ok:
        return False
    step = int(time.time()) // 30
    if step in USED_STEPS:
        return False
    USED_STEPS.add(step)
    return True
```

`valid_window=1` allows one step before and one step after the current time. The replay set stores accepted steps in memory for the lab. A real application stores them in a shared cache with a lifetime slightly longer than the window.

The weak check accepts any six-digit value.

```python
def weak_check(code):
    return len(code) == 6 and code.isdigit()
```

This is not multi-factor authentication. It only checks the shape of the input.

Recovery codes are random strings stored as hashes.

```python
from argon2 import PasswordHasher
ph = PasswordHasher()
codes = [f"lab-recovery-{i}-{secrets.token_hex(4)}" for i in range(3)]
hashes = [ph.hash(c) for c in codes]
```

Each code is consumed once. Store only the hash, as with passwords.

Print the current code for the lab.

```bash
docker compose exec app python -c "import pyotp; print(pyotp.TOTP('PASTE_SECRET').now())"
```

## Expected Output

The output below is illustrative and was not captured from a live run. Codes are time-dependent and will differ.

Enrolment output:

```text
secret: JBSWY3DPEHPK3PXP
uri: otpauth://totp/Lab%20App:lab-user%40example.test?secret=JBSWY3DPEHPK3PXP&issuer=Lab%20App
```

A login with the correct current code returns `login ok`. A replay of that code within the same step returns `code already used`. A code from five minutes away returns `invalid code`. The weak check returns success for `000000`.

A recovery code works once and is then removed from the list.

## Technical Explanation

HOTP, the HMAC-based one-time password algorithm, uses a counter that increments on each use. TOTP, time-based one-time passwords, replaces that counter with a value derived from the current time. RFC 6238 defines TOTP as an extension of RFC 4226.

The typical time step is 30 seconds. The server and the authenticator app share a secret key. Both compute an HMAC using the secret and the current step, then truncate the result into a six-digit number. Because both sides derive the step from their clocks, no communication is needed beyond showing the code.

Clock skew is inevitable. A phone clock may be a few seconds ahead or behind. A verification window of one step before and one step after is common. A wider window improves usability but increases the chance that a guessed code is accepted. Six digits give one million possibilities, so a wide window matters.

Replay within the valid window is a real concern. If a code is phishing-resistant only because it expires, an attacker who captures it can use it immediately. Tracking used steps prevents a second use. The record must be shared across servers in a cluster, or an attacker can replay against a different node.

Recovery codes matter because users lose devices. They must be long, random, single use, and stored as hashes. Showing them once at enrolment and requiring the user to save them is standard.

TOTP is stronger than SMS because it does not depend on the phone network and cannot be redirected by SIM swapping. It is still vulnerable to real-time phishing, where an attacker relays the code to the real site. Phishing-resistant factors such as WebAuthn address that gap.

The secret must be protected. An attacker who steals the secret can generate valid codes forever. Store it encrypted at rest and restrict access. Never display it again after enrolment unless the user explicitly starts a re-enrolment flow.

Enrolment is itself an attack surface. A rushed implementation may accept an otpauth URI for an attacker-controlled secret, effectively enrolling the attacker's app as the second factor. Require the user to submit a valid code from the new secret before marking enrolment complete. Bind the enrolment session to the authenticated user and expire it quickly. Log enrolment and removal events so an analyst can spot an unexpected change.

Operationally, decide what happens when a user has several authenticators. The most common design accepts a code from any enrolled credential and allows the user to name each device. Removal should require a fresh authentication with a current factor, not just a password. That prevents an attacker with only a stolen password from removing the second factor and simplifying future attacks.

## Security Analysis

The root cause addressed is relying on a password alone for authentication.

Prerequisites for TOTP are a shared secret, reasonably synchronised clocks, and safe storage of used steps.

Impact of a correct implementation is strong protection against password reuse and credential stuffing. It does not protect against a compromised session after login.

Detection involves checking whether any six-digit input is accepted and whether codes can be replayed. Review the verification window and the replay store.

Prevention guidance has four parts. Generate secrets with a secure random source. Use a trusted library rather than implementing the algorithm. Keep a small skew window and record used steps. Store recovery codes as hashes and consume them once.

Limitations include real-time phishing, malware on the device, and secret theft from the server. TOTP codes are not bound to a specific site in the protocol, although the otpauth URI includes an issuer label that apps display. Users can be tricked into entering a code on a fake page.

Operationally, monitor for repeated enrolment events and for many failed codes on one account. Those patterns often precede account takeover. Rate limit the verification endpoint so an attacker cannot search the six-digit space quickly. A six-digit code with a one-step window and no rate limit is weaker than it appears.

## Verification

Confirm the secret is random and long enough. Confirm the code changes at the step boundary. Confirm a correct code succeeds and a wrong one fails.

Confirm replay rejection within one step. Confirm the configured skew accepts one adjacent step and rejects a distant one. Test these cases several times because the boundary can be timing sensitive.

Confirm the weak check accepts any six-digit value, which demonstrates why shape validation is not security.

Confirm recovery codes work once. Confirm only hashes are stored. Confirm the used-step record is cleared after the window expires so legitimate users are not blocked permanently.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Correct code rejected | Container clock drift or wide skew mismatch. | Check the clock and set `valid_window=1`. |
| Replay accepted | Used steps stored only in a local variable across processes. | Use a shared cache in production. |
| Recovery code works twice | Code stored in plain form and not removed. | Delete or mark used inside the same transaction. |
| Weak check passes in fixed mode | You did not switch the verification function. | Confirm which function the route calls. |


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

1. How does TOTP differ from HOTP?
2. Why is a small clock-skew window a trade-off?
3. Why must used time steps be tracked across servers?
4. How should recovery codes be stored?
5. Which phishing attack still works against TOTP but not WebAuthn?

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-26.
- [RFC 6238: TOTP Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
