---
title: Refresh Token Rotation Lab
aliases:
  - Refresh Token Rotation Lab
  - Token Rotation Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Refresh Token Rotation Lab

> [!info]+ Key idea
>
> Refresh token rotation exchanges a used refresh token for a new pair and invalidates the old one. You will build a local token service, steal a refresh token in the lab, and observe detection through replay, then fix the flow with rotation families and reuse detection.

## Title

Refresh Token Rotation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Create a local service that issues a short-lived access token and a long-lived refresh token. Show the weakness of a reusable refresh token that never changes. Then implement rotation on every refresh, single-use enforcement, and family revocation when a used token is replayed.

Use the dummy subject `lab-user` and dummy tokens stored in memory. No external identity provider is contacted. Never store a real credential in these tokens.

## Difficulty

Advanced

## Learning Outcomes

1. Distinguish access tokens from refresh tokens by lifetime and use.
2. Issue a short-lived access token and a longer-lived refresh token.
3. Rotate the refresh token on every exchange and invalidate the old value.
4. Detect reuse of a consumed refresh token.
5. Revoke an entire token family on replay.
6. Explain storage choices for browser clients and mobile clients.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Token-Revocation-and-Rotation]], [[Access-and-Refresh-Tokens]], [[Token-Theft-and-Storage]], [[JWT-Verification]].

You should know that an access token authorizes API calls and a refresh token obtains a new access token. The lab keeps both in memory so the flow is easy to inspect.

## Required Tools

Python with Flask and PyJWT. curl tracks tokens in shell variables. A second client simulates a thief replaying a consumed token.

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
sequenceDiagram
  participant C as Client
  participant S as Token service
  participant A as Attacker
  C->>S: Login
  S-->>C: Access token and refresh token R1
  C->>S: Refresh with R1
  S-->>C: New access token and refresh token R2
  A->>S: Replay R1
  S->>S: Detect reuse and revoke family
```

```mermaid
flowchart TD
  A["Client sends refresh token"] --> B["Service checks use record"]
  B --> C["Old token consumed"]
  C --> D["New pair issued"]
  B --> E["Replay detected"]
  E --> F["Family revoked"]
```

Each refresh consumes the old token and issues a new one. A replay of the consumed token signals theft, so the service revokes the whole family and forces reauthentication.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/refresh-rotation-lab && cd ~/refresh-rotation-lab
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

1. Start the service and log in as `lab-user`. Record the access and refresh tokens.
2. In the weak version, use the same refresh token twice to obtain two new access tokens. Confirm it never changes.
3. Simulate theft by replaying the refresh token from a second client. Confirm the service cannot tell it is a replay.
4. Switch to the fixed version. Log in and record refresh token R1 and its family identifier.
5. Refresh with R1. Confirm the response returns R2 and that R1 is now invalid.
6. Replay R1 from the attacker client. Confirm HTTP 401 and a family revocation record.
7. Try to refresh with R2. Confirm it is also rejected because the family was revoked.
8. Log in again and confirm a clean family works.
9. Write notes on storage options and the trade-off between bearer refresh tokens and sender-constrained tokens.

## Commands and Code

The weak refresh endpoint accepts any stored token repeatedly.

```python
REFRESHES = {"lab-refresh-token": {"sub": "lab-user"}}

@app.post("/refresh")
def refresh():
    token = request.form.get("refresh_token")
    if token not in REFRESHES:
        return "invalid", 401
    return {"access_token": issue_access(REFRESHES[token]["sub"])}
```

The fixed version uses rotation families and reuse detection.

```python
import secrets, time, jwt
from flask import abort

FAMILIES = {}
USED_TOKENS = set()
KEY = "lab-signing-key"

def issue_pair(sub, family=None):
    family = family or secrets.token_urlsafe(16)
    refresh = secrets.token_urlsafe(32)
    FAMILY = FAMILIES.setdefault(family, {"active": True, "tokens": set()})
    FAMILY["tokens"].add(refresh)
    now = int(time.time())
    access = jwt.encode({"sub": sub, "exp": now + 300, "iat": now},
                        KEY, algorithm="HS256")
    return {"access_token": access, "refresh_token": refresh,
            "family": family}

@app.post("/login")
def login():
    return issue_pair("lab-user")

@app.post("/refresh")
def refresh():
    token = request.form.get("refresh_token", "")
    family = request.form.get("family", "")
    record = FAMILIES.get(family)
    if not record or not record["active"] or token not in record["tokens"]:
        abort(401)
    if token in USED_TOKENS:
        record["active"] = False
        abort(401)
    record["tokens"].discard(token)
    USED_TOKENS.add(token)
    return issue_pair("lab-user", family)
```

`USED_TOKENS` holds consumed tokens. A replay means a token was used twice, which suggests theft. The family is marked inactive so every descendant token fails.

Test the flow.

```bash
PAIR=$(curl -s -X POST http://127.0.0.1:5000/login)
echo "$PAIR"
curl -s -X POST http://127.0.0.1:5000/refresh   -d 'refresh_token=PASTE_R1' -d 'family=PASTE_FAMILY'
```

## Expected Output

The output below is illustrative and was not captured from a live run.

A login response:

```json
{"access_token": "eyJ...truncated", "refresh_token": "AbC9...longrandom", "family": "Fam123"}
```

A refresh returns a new token pair with the same family. Replaying the old refresh token returns HTTP 401 and marks the family inactive. A subsequent refresh with the new token also returns HTTP 401 because the family is revoked. A fresh login returns a new active family.

## Technical Explanation

Access tokens and refresh tokens have different jobs. An access token is short-lived and is sent with every API request. A refresh token is longer-lived and is used only to obtain a new access token. Keeping access tokens short limits the value of a stolen token. Keeping refresh tokens out of routine API calls reduces their exposure.

Rotation means issuing a new refresh token on every exchange and invalidating the one just used. Without rotation, a stolen refresh token works until it expires or is explicitly revoked. With rotation, the first use by the attacker produces a new token for the attacker, and the legitimate client's next use is a replay. The server detects that replay.

Family identifiers group related tokens. When reuse is detected, the server disables the whole family. This stops an attacker from continuing to use a token obtained just before the replay was noticed. It does force the legitimate user to reauthenticate, which is an acceptable cost.

Detection relies on server state. A stateless refresh token cannot be consumed exactly once unless the server records its use. That record is a small database or cache entry keyed by token identifier or a hash of the token. Store a hash rather than the raw token to limit damage if the store leaks.

Clock and concurrency details matter. Two legitimate refresh requests may race if a client retries. A robust implementation uses an atomic transaction to mark a token used and issue its replacement. A small grace window can reduce false positives but weakens detection. Document the chosen behaviour.

Browser storage is a trade-off. A refresh token in an HttpOnly cookie limits script access but is sent automatically and needs CSRF protection. A token in memory disappears on reload, which improves theft resistance but hurts usability. Local storage persists and is readable by script, so XSS can steal it. Sender-constrained tokens based on mutual TLS or proof of possession remove the value of a copied token but add complexity.

## Security Analysis

The root cause addressed is a long-lived credential that can be replayed without detection.

Prerequisites for rotation are server-side state, atomic consumption, and a policy for family revocation.

Impact of a correct design is detection of many token thefts and containment of the affected session family.

Detection uses replay events. Alert on a consumed token being presented again. Correlate the event with source address and user agent.

Prevention guidance has four parts. Rotate on every refresh. Store consumed tokens or their hashes. Revoke the family on reuse. Choose client storage deliberately and document the risk.

Limitations include false positives from retries, the need for shared state across servers, and the fact that rotation does not protect the first use by an attacker. Sender-constrained tokens address that gap. Expiry still matters because a token that is never refreshed remains valid until it expires.

Token binding is worth understanding even if you do not build it. A sender-constrained refresh token can only be used by the client that obtained it. Mutual TLS binds the token to a client certificate. Proof-of-possession schemes bind it to a key held by the client. A stolen token is useless without that key. The trade-off is client complexity and limited browser support, so many applications stay with bearer tokens plus rotation.

Logging should record rotation events without writing token values. A useful record contains the family identifier, a hash of the consumed token, the source address, and the outcome. A replay event deserves an alert because it often means an account is under attack. Correlate it with a new refresh from the same family to understand the sequence.

Finally, decide how a user sees revocation. A forced logout after family revocation can be confusing. Explain it in the product message and offer reauthentication. Security controls that surprise users are often removed later, so design the user experience with the same care as the protocol.

## Verification

Confirm the weak refresh token can be reused indefinitely. Confirm the fixed token cannot be reused and that a replay revokes its family.

Confirm the new token works before replay and fails after. Confirm a fresh login creates a new family. Confirm consumed tokens are stored as hashes in a production design, even though the lab keeps raw values for readability.

Confirm the access token expires after its short lifetime. Confirm no external service was contacted.

Finally, write a short comparison of cookie storage and memory storage for the refresh token, including the CSRF and XSS trade-offs.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| First refresh fails | Family value missing or mismatched. | Send both the token and its family from login. |
| New token rejected immediately | Family was already revoked by a test replay. | Log in again for a clean family. |
| Concurrent refresh rejected | Two requests used the same token. | Use a separate token per request or add an atomic transaction. |
| Revocation not visible | Consumed token stored only in a local process. | Use a shared store in a clustered deployment. |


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

1. Why is an access token short-lived compared with a refresh token?
2. What does rotation add beyond expiry?
3. Why revoke the whole family on reuse detection?
4. Why should consumed tokens be stored as hashes?
5. What are the XSS and CSRF trade-offs of cookie versus local-storage token handling?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
