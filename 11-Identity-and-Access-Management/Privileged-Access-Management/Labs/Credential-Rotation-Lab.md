---
title: Credential Rotation Lab
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - lab
  - rotation
  - secrets
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault documentation
  - OWASP
---

# Credential Rotation Lab

> [!info]+ Key idea
>
> This lab practices safe secret rotation with overlapping credentials, verification, and revocation. You will see why the order of steps matters and how a runbook prevents outages when a secret must change.

> [!warning]+ Authorized practice only
>
> Use only local lab services and synthetic credentials. Never place a real password, token, or key in a script, a note, or source control. Read all values from environment variables at runtime.

## Lab Title

Credential Rotation Lab: Overlap, Verify, and Revoke in a Local Service

## Objective

By the end of this lab you will be able to:

1. Model a rotation with two overlapping static credentials.
2. Deploy a new secret to consumers before revoking the old one.
3. Verify that a consumer uses the new secret.
4. Revoke the old secret and confirm it no longer works.
5. Explain how dynamic secrets change the rotation problem.
6. Write a short runbook for rotating a lab credential.

## Difficulty

Advanced. You should understand environment variables, basic Python, and the rotation concepts in [[38-Secret-Rotation|Secret Rotation]]. Familiarity with a local vault is helpful but not required for the core exercise.

## Estimated Duration

75 to 105 minutes, including setup, simulation, verification, and cleanup.

## Prerequisites

- A local lab host running Linux or Windows with Python 3.11+.
- A simple lab service that can accept two credentials. A small local Python HTTP service is sufficient.
- Two synthetic credentials supplied at runtime through environment variables.
- Optional: a local Vault dev server for the dynamic secret extension.

## Environment

The lab runs entirely on one host with a loopback address. No external network access is required for the core exercise.

| Item | Value |
|---|---|
| Host | `lab-rotate-01`, local VM or container |
| Service | Local Python HTTP service on `127.0.0.1` |
| Credentials | `LAB_OLD_SECRET`, `LAB_NEW_SECRET` from environment |
| Optional vault | Local Vault dev server on `127.0.0.1:8200` |
| Synthetic identity | `svc_backup` |

> [!note+] Illustrative service
>
> The lab service is a teaching stub. It accepts either of two secrets and reports which one was used. It is not a production authentication system.

## Required Tools

- Python 3.11+ with the standard library.
- Optional: `requests` for a richer client (`pip install requests`).
- Optional: Vault CLI and a local dev server for the extension.
- A shell that can set environment variables.

## Setup Instructions

1. Create a working directory for the lab.

```bash
mkdir -p ~/lab-rotate
cd ~/lab-rotate
```

2. Create the lab service file `lab_service.py` with the following content.

```python
# Purpose: teaching stub that accepts two lab secrets and reports which was used.
# Prerequisites: Python 3.11+; loopback only.
# Dependencies: standard library only.
# Security: no real secrets; values come from environment variables.
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

old = os.environ.get("LAB_OLD_SECRET")
new = os.environ.get("LAB_NEW_SECRET")
if not old or not new or old == new:
    raise SystemExit("Set two different LAB_OLD_SECRET and LAB_NEW_SECRET values")


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        supplied = self.headers.get("X-Lab-Secret", "")
        if supplied == new:
            body, status = "accepted:new", 200
        elif supplied == old:
            body, status = "accepted:old", 200
        else:
            body, status = "denied", 401
        self.send_response(status)
        self.end_headers()
        self.wfile.write(body.encode("utf-8"))

    def log_message(self, fmt, *args):
        return


HTTPServer(("127.0.0.1", 8765), Handler).serve_forever()
```

Explanation: the service reads two secrets from environment variables and refuses to start if they are missing or identical. It accepts requests with either secret and reports which one was used. Expected output when started is silence because logging is suppressed. Code validation: `NOT_TESTED`.

3. Start the service in one terminal.

```bash
export LAB_OLD_SECRET="lab_old_value"
export LAB_NEW_SECRET="lab_new_value"
python3 lab_service.py
```

Explanation: the environment variables hold synthetic values for this lab only. The service listens on loopback. Expected result: the process runs without output. Code validation: `NOT_TESTED`.

4. In a second terminal, use a client to test both secrets.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "X-Lab-Secret: lab_old_value" http://127.0.0.1:8765/
curl -s -o /dev/null -w "%{http_code}\n" -H "X-Lab-Secret: lab_new_value" http://127.0.0.1:8765/
```

Explanation: `curl` sends each secret and prints the HTTP status. Expected output is `200` for both during the overlap. Code validation: `NOT_TESTED`.

## Test Identities

| Item | Value |
|---|---|
| Service identity | `svc_backup`, synthetic |
| Old credential | `LAB_OLD_SECRET`, synthetic, from environment |
| New credential | `LAB_NEW_SECRET`, synthetic, from environment |
| Client | Local shell on the same host |

Do not reuse any of these values outside the lab.

## Step-by-Step Procedure

1. Confirm the baseline: the old secret works and no other value works.

```bash
curl -s -H "X-Lab-Secret: lab_old_value" http://127.0.0.1:8765/
curl -s -o /dev/null -w "%{http_code}\n" -H "X-Lab-Secret: wrong" http://127.0.0.1:8765/
```

2. Create the new secret in the system, keeping the old one valid. In the stub this is already configured, so verify that both work.

3. Deploy the new secret to the consumer. In this lab the consumer is the `curl` command. Switch it to the new value and confirm that it succeeds.

```bash
curl -s -H "X-Lab-Secret: lab_new_value" http://127.0.0.1:8765/
```

Expected output: `accepted:new`.

4. Verify that all consumers use the new secret. List the consumers you have and check each one. In the lab there is a single client command.

5. Revoke the old secret. Stop the service and edit the stub so it no longer accepts the old value, then restart it.

```python
# Change the do_GET method so only the new secret is accepted.
# Replace the two branches with this single check:
if supplied == new:
    body, status = "accepted:new", 200
else:
    body, status = "denied", 401
```

6. Confirm the old secret fails and the new one still works.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "X-Lab-Secret: lab_old_value" http://127.0.0.1:8765/
curl -s -H "X-Lab-Secret: lab_new_value" http://127.0.0.1:8765/
```

Expected output: `401` for the old value and `accepted:new` for the new value.

7. Optional extension: retrieve a secret from a local Vault dev server at runtime using the pattern in [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]]. Do not write the secret to a file.

## Commands and Code

The rotation model in Python from [[38-Secret-Rotation|Secret Rotation]] prints the ordered steps without revealing values.

```python
# Purpose: print the ordered rotation steps with values redacted.
# Prerequisites: Python 3.11+; two different lab secrets in environment.
# Dependencies: standard library only.
# Security: never prints secret values.
import os

old = os.environ.get("LAB_OLD_SECRET")
new = os.environ.get("LAB_NEW_SECRET")
if not old or not new or old == new:
    raise SystemExit("Set two different lab secrets")

for line in [
    "1. new secret generated and stored (value redacted)",
    "2. both old and new accepted during overlap",
    "3. deploy new secret to all consumers",
    "4. verify each consumer authenticates with new secret",
    "5. revoke old secret",
    "6. confirm old secret no longer authenticates",
]:
    print(line)
```

Explanation: the script checks that two distinct secrets are set and prints six steps. Expected output is six numbered lines. Common errors include a missing variable or identical values. Limitations: it models the sequence but does not call a real service. Code validation: `NOT_TESTED`.

## Expected Results

- Before rotation, the old secret returns `accepted:old` and a wrong value returns `401`.
- During overlap, both the old and new secrets return `200`.
- After step 6, the old secret returns `401` and the new secret returns `accepted:new`.
- The rotation model prints the six steps in order.
- If you run the optional Vault extension, the secret is retrieved at runtime and never appears in a file.

> [!note+] Illustrative output
>
> Output shown here describes the intended lab behavior. It is not captured from a live run. Record your own observations.

## Technical Explanation

Safe rotation depends on overlap. If the old secret is revoked before consumers switch, those consumers fail. If it is never revoked, a stolen copy keeps working. The overlap period is the cost of a smooth transition, and the goal is to make it as short as practical while still allowing every consumer to update.

The order of operations matters. Create the new secret first, deploy it, verify it, then revoke the old one. Each verification step reduces the chance of an outage. A runbook records this order so that an operator under pressure does not skip a step.

Dynamic secrets remove most of this complexity. A vault issues a credential on demand with a lease, and the credential expires automatically. There is no old secret to revoke and no static value to leak. The application must handle re-requesting credentials, but the rotation problem disappears. See [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]] and [[08-Credential-Vault-Architecture|Credential Vault Architecture]].

The lab also demonstrates that a secret in an environment variable is still a secret. It is better than source code, but it is visible to the process and its children. The correct production pattern is in-memory retrieval from a vault with a narrow policy, described in [[26-Secrets-Protection|Secrets Protection]].

The stub service makes the abstract idea of overlap concrete. During the overlap both credentials are accepted. That is what prevents an outage when a consumer has not yet switched. But it also means that a stolen old credential still works during that window. Rotation is a trade-off between availability and containment, and the art is in making the window short but sufficient.

Notice that the client in this lab is a single command. Real systems have many consumers, often spread across teams. A consumer inventory is therefore the first deliverable of any rotation. Build it from vault audit logs, application configuration, source repositories, and owner interviews. An undocumented consumer is the most common cause of a failed rotation. Keep the inventory updated after every application change.

The order of steps is deliberate. You created the new secret while the old one remained valid. You deployed the new secret to the consumer. You verified that it worked. Only then did you revoke the old secret and confirm it failed. Skipping the verification step is the classic mistake: the new secret may be syntactically valid but wrong for the consumer, and revoking the old one then causes an outage.

When verification fails, use a rollback. Keep the old secret valid, restore the consumer, and diagnose. Set a deadline for the overlap so it does not extend indefinitely. After the deadline, containment takes priority and you accept a controlled failure. Document the decision and the reason.

Dynamic secrets are the alternative to this whole procedure. A vault can issue a database credential with a lease of minutes. There is no static value to store, no old value to revoke, and no long-lived secret to leak. The application must request credentials and handle expiry, which is more complex than reading a fixed value. Start with a non-critical lab service to learn the pattern. See [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]] for the retrieval side.

The environment variable in this lab is worth a second look. It is better than a hardcoded value in source code, but it is readable by the process and often by child processes. It can also appear in a process listing in some configurations. For a long-lived privileged secret, prefer in-memory retrieval from a vault with a narrow policy. Use environment variables for the lab because they are simple and keep values out of files.

Finally, consider the audit trail. A real rotation should record who requested it, who approved it, when each step ran, and whether verification succeeded. Those records support compliance and help diagnose a failed change. Add them to a runbook so the next rotation does not depend on memory.


Before you verify the final state, reflect on what the stub service did not model. A real rotation may involve consumers that cache credentials, services that need a restart, and caches that survive configuration changes. It may also involve a revocation that takes time to propagate. Add those realities to a runbook rather than assuming the simple sequence is always enough. Keep a record of which secret version is current and when it was deployed. If a consumer fails after the change, you need to know whether it is still using the old value. A rotation that cannot be rolled back is a reliability risk, so plan the rollback before you start. Finally, remember that deleting a leaked value from a repository is hygiene, not containment; the credential must be rotated because copies may already exist.


## Verification

Confirm success by checking:

1. The baseline shows the old secret accepted and a wrong value denied.
2. Both secrets work during the overlap.
3. The new secret works after the consumer switch.
4. The old secret fails after revocation.
5. The new secret still works after revocation.
6. No secret value appears in any file you created.

If the old secret still works after step 6, the revocation was incomplete. Re-check the service code and restart it.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Service exits at startup | Missing or identical secrets | Set two different environment variables |
| Connection refused | Service not running or wrong port | Start the service and confirm port 8765 |
| Old secret still accepted | Stub code not changed | Replace the branch logic and restart |
| `401` for both secrets | Wrong header name | Use `X-Lab-Secret` exactly |
| Python script exits | Environment variables not exported in that shell | Export them in the same terminal |

## Security Considerations

- Use only synthetic values in the lab.
- Do not commit the lab service file with real values to any repository.
- Clear environment variables when you finish.
- Do not log secret values. The stub suppresses request logging for this reason.
- In production, use TLS even on internal networks and retrieve secrets from a vault.
- Treat a leaked secret as compromised and rotate immediately, as described in [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]].

## Cleanup

1. Stop the lab service with `Ctrl+C` in its terminal.
2. Remove the working directory.

```bash
rm -rf ~/lab-rotate
```

3. Clear the environment variables in each terminal.

```bash
unset LAB_OLD_SECRET LAB_NEW_SECRET
```

4. If you used a Vault dev server, stop it and remove any temporary policy files. Do not keep dev-mode data.

Explanation: cleanup removes the stub, the secrets, and any temporary vault state. Deleting a disposable VM is even stronger. Code validation: `NOT_TESTED`.

## Review Questions

1. Why must the new secret be deployed before the old one is revoked?
2. What is the risk of a long overlap period?
3. How do dynamic secrets change the rotation procedure?
4. Why should a secret never be printed by a rotation script?
5. Is an environment variable a safe place for a long-lived secret? Explain the limitation.
6. What would you do differently if the secret had leaked to a public repository?
7. How does a runbook reduce the chance of an outage during rotation?

## References

- [HashiCorp Vault documentation: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/secrets) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault documentation: KV secrets engine](https://developer.hashicorp.com/vault/docs/secrets/kv) — HashiCorp. Accessed 2026-11-27.
- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: IA-5 Authenticator Management](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [HashiCorp Vault documentation: AppRole auth method](https://developer.hashicorp.com/vault/docs/auth/approle) — HashiCorp. Accessed 2026-11-27.
