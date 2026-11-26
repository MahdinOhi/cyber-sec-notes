---
title: Authentication Bypass Lab
aliases:
  - Authentication Bypass Lab
  - Login Flaw Exercise
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Bypass Lab

> [!info]+ Key idea
>
> Authentication bypass happens when a login check can be skipped or tricked. You will exploit three local flaws: a direct object check on a boolean parameter, a type-confusion value in JSON, and a SQL condition that trusts string concatenation, then fix each at the root.

## Title

Authentication Bypass Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local Flask app with three separate flawed login checks. Demonstrate a bypass for each using dummy users. Replace the flaws with strict server-side checks, parameterised queries, and a uniform authentication function. Verify that all bypasses fail while legitimate logins still work.

Use the dummy accounts `lab-user` and `lab-admin` with invented passwords. All data is local. Do not reuse any bypass against a system you do not own.

## Difficulty

Advanced

## Learning Outcomes

1. Identify a trust boundary where client data influences an authentication decision.
2. Exploit a boolean flag trusted from a request parameter.
3. Explain type confusion in JSON authentication values.
4. Exploit and then parameterise a concatenated SQL check.
5. Centralise authentication in one server-side function.
6. Add tests that fail when a bypass returns.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Broken-Authentication-Web]], [[Weak-Passwords]], [[Password-Based-Authentication]], [[SQL-Injection]].

You should know what an SQL WHERE clause is and that JSON values have types such as string, number, and boolean. The lab stays inside localhost.

## Required Tools

Python with Flask and SQLite. curl sends crafted requests. Burp Suite Community can replay them if you prefer a graphical tool.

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
  A["Login request arrives"] --> B["Route reads request fields"]
  B --> C{"Server decides authenticated"}
  C -->|Flawed check| D["Bypass succeeds"]
  C -->|Strict check| E["Bypass rejected"]
```

The decision point is always on the server. The lab shows three ways a flawed decision can be influenced by the request, and one central function that makes the decision correctly.

## Environment Setup

Create the lab folder and start the stack.

```bash
mkdir -p ~/auth-bypass-lab && cd ~/auth-bypass-lab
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

1. Start the app and confirm a legitimate login as `lab-user` works.
2. Route one accepts a parameter `is_admin=true`. Send it as a normal user and confirm privilege gain.
3. Route two accepts a JSON value for `authenticated`. Send the boolean `true` and confirm bypass.
4. Route three builds SQL by concatenation. Send a password containing a quoted condition and confirm bypass.
5. Replace all three routes with one function that reads credentials from the backend, hashes the supplied password, and compares with a constant-time function.
6. Use parameterised SQL for the user lookup. Reject unexpected JSON types explicitly.
7. Repeat steps 2 to 4. Confirm every bypass fails with a generic 401.
8. Confirm legitimate logins still succeed for both dummy users.
9. Add a simple test script that asserts each bypass is rejected.

## Commands and Code

The three flawed checks are deliberately short.

```python
# Flaw one: trust a client flag
@app.get("/flag-login")
def flag_login():
    if request.args.get("is_admin") == "true":
        return "admin access granted"
    return "denied"

# Flaw two: type confusion on a JSON value
@app.post("/json-login")
def json_login():
    data = request.get_json()
    if data.get("authenticated") is True:
        return "admin access granted"
    return "denied"

# Flaw three: concatenated SQL
@app.post("/sql-login")
def sql_login():
    user = request.form["user"]
    password = request.form["password"]
    query = f"SELECT * FROM users WHERE user='{user}' AND password='{password}'"
    row = con.execute(query).fetchone()
    return "login ok" if row else "denied"
```

A password value such as `x' OR '1'='1` makes the third condition always true.

The fixed version uses one authentication function.

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()

def authenticate(user, password):
    if not isinstance(user, str) or not isinstance(password, str):
        return False
    row = con.execute("SELECT hash FROM users WHERE user = ?", (user,)).fetchone()
    if not row:
        return False
    try:
        return ph.verify(row[0], password)
    except VerifyMismatchError:
        return False

@app.post("/login")
def login():
    data = request.get_json(silent=True) or {}
    user, password = data.get("user"), data.get("password")
    if not authenticate(user, password):
        abort(401)
    return "login ok"
```

Type checks reject booleans and objects. The SQL lookup uses a parameter. Password verification uses Argon2id and a constant-time comparison inside the library.

Test commands:

```bash
curl -s 'http://127.0.0.1:5000/flag-login?is_admin=true'
curl -s -X POST http://127.0.0.1:5000/json-login   -H 'Content-Type: application/json' -d '{"authenticated":true}'
curl -s -X POST http://127.0.0.1:5000/sql-login   -d 'user=lab-user' --data-urlencode "password=x' OR '1'='1"
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, each crafted request returns `admin access granted` or `login ok`.

After the fix, all three return HTTP 401. A legitimate request with the correct dummy password returns `login ok`. The generic error text is the same for an unknown user and a wrong password.

## Technical Explanation

Authentication is a decision made on the server. Any input that influences that decision is part of the authentication surface. A client flag such as `is_admin=true` should never grant authority, because the client can set it freely. Authorization data belongs in a server-side session or token, not in a request parameter.

Type confusion occurs when a system expects one type and receives another. A JSON boolean `true` is not a password. A check that asks whether a value is truthy can be satisfied by many unexpected types. Explicit type validation at the trust boundary prevents this.

Concatenated SQL is a separate flaw class with a similar outcome. A password string that contains SQL syntax can change the query meaning. Parameterised queries separate code from data so the database treats the value strictly as data. This fix does not replace password hashing; an authentication check should verify a hash, not compare plain text.

A uniform error response prevents account enumeration. Unknown user and wrong password should produce the same status and similar timing. Otherwise an attacker can learn which accounts exist.

Centralisation matters. Three routes with three checks mean three chances for a mistake. A single authentication function used by every route is easier to review and test. Authorization decisions should follow the same pattern.

Testing should assert negative cases. Most test suites verify that correct credentials work. A security test also verifies that crafted values fail. Keep those tests in the repository so a future change cannot reintroduce the bypass silently.

The three flaws in this lab share a theme: the boundary between request data and server decision is not enforced. A request parameter, a JSON field, and a form string are all attacker-controlled. None of them should carry authority. Authority is created after a successful check and stored in a server-side session or a signed token. Every later route reads that stored authority rather than a request field. When you review a new route, ask where its decision comes from. If the answer is a request field, the route needs redesign.

Parameterised queries deserve a precise statement. The placeholder in SQL is not string substitution. The database driver sends the query text and the values separately, so the database parses the query before it sees the values. A value that contains quotes or keywords is treated as data. This is why the fix works for every input, not just the one payload in the lab. String escaping functions try to make the value safe by changing it, but they fail when encodings differ. Parameterisation removes the need to trust an escaping routine.

A final consideration is error handling. A generic 401 response is both a security control and a reliability feature. It avoids leaking account existence and it avoids exposing internal stack traces. Keep detailed reasons in the server log for an analyst, but never in the response body. Confirm that framework debug mode is off in any deployed build, because debug pages can reveal source and configuration.

Review every route that creates a session, including single sign-on callbacks and remember-me cookies. Each is an alternative authentication path and needs the same checks as the password form. A bypass fixed in one route but present in another remains a finding. Keep the negative tests in the repository and run them whenever a new login path is added.

## Security Analysis

The root cause is trusting request data for a decision that must be made from server state.

Prerequisites for bypass are a decision influenced by client input and no independent verification of identity.

Impact includes unauthorized access and privilege escalation. An authentication bypass often outranks other findings because it exposes every downstream feature.

Detection involves sending unexpected types, flags, and quoted strings to each login route. Review code for string-built SQL and for conditions based on request fields.

Prevention guidance has four parts. Keep authentication state in server-side sessions. Validate types explicitly. Use parameterised queries and password hashing. Centralise checks and test negative cases.

Limitations include alternate routes such as password reset, API keys, andRemember Me tokens. Each is an authentication path and needs the same review. A central function only helps if every path calls it.

## Verification

Confirm each original bypass succeeds before the fix. Confirm all three fail after the fix with the same status code. Confirm legitimate logins still work.

Confirm type checks reject booleans, numbers, and lists. Confirm the SQL query is parameterised by searching the source for f-strings in query construction. Confirm password verification uses Argon2id.

Confirm the error response is identical for unknown user and wrong password. Run the test script and confirm it fails if you temporarily reintroduce a flaw.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bypass still works after fix | Old route still present. | Remove the flawed routes or make them call the central function. |
| Legitimate login returns 401 | Hash was created by a different function. | Hash dummy passwords with the same Argon2id settings. |
| JSON boolean still accepted | Type check placed after the decision. | Validate types before any comparison. |
| SQL error on quoted input | Query still concatenated. | Replace with a parameter placeholder. |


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

1. Why must authorization data never come from a request parameter?
2. What is type confusion in the JSON login example?
3. Why do parameterised queries stop the SQL bypass?
4. Why should unknown user and wrong password return the same response?
5. Why should a central authentication function be used by every route?

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-26.
- [RFC 6238: TOTP Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
