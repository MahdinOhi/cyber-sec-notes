---
title: Passkey Concepts Lab
aliases:
  - Passkey Concepts Lab
  - WebAuthn Exercise
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Passkey Concepts Lab

> [!info]+ Key idea
>
> Passkeys use public-key cryptography bound to a relying party identity. You will simulate registration and authentication with a local WebAuthn-style flow, showing why a fake site cannot reuse a credential, then compare with weak password-only login.

## Title

Passkey Concepts Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Model the WebAuthn registration and assertion ceremonies with local scripts and dummy data. Show that the private key never leaves the authenticator, that the credential is scoped to a relying party identifier, and that a replayed assertion fails. Contrast this with a password that a fake site can capture.

This is a concept lab. It uses simulated keys in Python and does not require real hardware or a browser authenticator. No external identity provider is contacted.

## Difficulty

Advanced

## Learning Outcomes

1. Describe the roles of relying party, client, and authenticator.
2. Explain registration with a challenge and a public key.
3. Explain authentication with a challenge and a signed assertion.
4. Show why the relying party identifier blocks credential reuse on a fake site.
5. Explain replay protection through challenges and signatures.
6. List the usability and recovery trade-offs of passkeys.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Multi-Factor-Authentication]], [[Authentication-Factors]], [[Password-Based-Authentication]].

You should know the basic idea of public-key cryptography: a private key signs and a public key verifies. The deep mathematics belongs in the cryptography domain; this lab uses a library.

## Required Tools

Python with the `cryptography` library. No browser or hardware token is required because the lab simulates the two ceremonies with clear printed steps.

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
  participant U as User
  participant R as Relying party
  participant A as Authenticator model
  U->>R: Request registration
  R->>A: Send challenge and relying party id
  A->>R: Return public key and credential id
  U->>R: Request login
  R->>A: Send new challenge
  A->>R: Return signed assertion
  R->>R: Verify signature with stored public key
```

```mermaid
flowchart TD
  A["Relying party sends challenge"] --> B["Authenticator signs with private key"]
  B --> C["Relying party stores public key"]
  C --> D["New challenge for login"]
  D --> E["Signature verified"]
```

Registration stores a public key. Authentication proves possession of the private key by signing a fresh challenge. The relying party never sees the private key.

## Environment Setup

Create the lab folder with the cryptography library.

```bash
mkdir -p ~/passkey-lab && cd ~/passkey-lab
docker compose up --build -d
docker compose exec app python register.py
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the container and run registration. Record the relying party id, credential id, and public key.
2. Run authentication with a fresh challenge. Confirm the signature verifies.
3. Reuse the same signed assertion. Confirm it fails because the challenge changed.
4. Change the relying party id to a fake site value and attempt to use the same credential. Confirm the origin binding fails.
5. Attempt login with a password at a fake site and note that the password can be captured.
6. Explain which properties make the passkey phishing resistant.
7. Discuss device loss and account recovery options in your notes.

## Commands and Code

Registration creates a key pair and stores only the public part.

```python
import os
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes, serialization

RP_ID = "lab.example.local"
challenge = os.urandom(32)
private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()
credential_id = os.urandom(16)

pub_bytes = public_key.public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo)
print("rp_id:", RP_ID)
print("credential_id:", credential_id.hex())
print("public_key:", pub_bytes.decode().splitlines()[0])
```

The challenge prevents replay during registration. The relying party identifier is stored with the credential.

Authentication signs a new challenge.

```python
new_challenge = os.urandom(32)
signature = private_key.sign(
    new_challenge + RP_ID.encode(),
    padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=padding.PSS.MAX_LENGTH),
    hashes.SHA256())

public_key.verify(
    signature,
    new_challenge + RP_ID.encode(),
    padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=padding.PSS.MAX_LENGTH),
    hashes.SHA256())
print("assertion verified")
```

Replaying the old signature with a new challenge raises an invalid signature error. The relying party identifier is included in the signed data, so a fake site with a different identifier cannot reuse the assertion.

A fake-site check is explicit in this model.

```python
presented_rp = "fake.example.local"
if presented_rp != RP_ID:
    raise SystemExit("credential not bound to this relying party")
```

This is a simulation. A real WebAuthn implementation performs the checks inside the browser and the server using defined binary formats and attestation structures. Use a maintained server library in production.

The requirements file:

```text
cryptography==43.0.1
```

## Expected Output

The output below is illustrative and was not captured from a live run. Keys and signatures are random and will differ.

Registration output:

```text
rp_id: lab.example.local
credential_id: 9f2c1a77b4e0...
public_key: -----BEGIN PUBLIC KEY-----
```

Authentication prints `assertion verified`. Replaying the previous signature raises `InvalidSignature`. Presenting `fake.example.local` as the relying party prints `credential not bound to this relying party`.

The password demo prints the captured password, which illustrates why a fake page can steal it.

## Technical Explanation

WebAuthn is a browser standard for public-key authentication. The relying party is the website. The client is the browser. The authenticator is the software or hardware that holds the private key and performs signing. A passkey is a discoverable credential that can sync across a user's devices.

Registration has two ceremonies. The relying party sends a random challenge and its identifier. The authenticator creates a key pair scoped to that identifier and returns the public key with a credential identifier. The relying party stores the public key. The private key never leaves the authenticator.

Authentication also begins with a random challenge. The authenticator signs the challenge together with the relying party identifier. The relying party verifies the signature with the stored public key. Because the challenge is fresh, a recorded assertion cannot be replayed. Because the identifier is part of the signed data and the browser enforces the origin binding, a fake site cannot obtain a signature for the real site.

This is the phishing resistance that passwords and TOTP lack. A user tricked into visiting a fake site reveals a password to the attacker. A TOTP code can be relayed in real time. A passkey signature for the fake site is useless at the real site.

User presence and user verification are separate flags. User presence means a human interacted with the authenticator. User verification means the authenticator checked a PIN or biometric. A relying party can require either.

Recovery is the main operational challenge. If a device is lost, a synced passkey may still be available through the user's account. When it is not, recovery codes or another registered credential are needed. Recovery paths must not weaken the primary factor.

The lab uses RSA for clarity and a library for the primitive. Real WebAuthn commonly uses Elliptic Curve Digital Signature Algorithm credentials. The standard defines precise binary encodings, attestation statements, and extension handling that this simulation omits.

Registration also produces an attestation statement. Attestation lets a relying party learn something about the authenticator model, such as whether it is hardware-backed. Most consumer passkeys use self attestation or no attestation, because the user's synced credential is not tied to a specific device. An enterprise that requires hardware keys can check attestation against an allowlist of authenticators. That decision belongs in policy, not in the default configuration.

Discoverable credentials, often called resident keys, change the user experience. With a discoverable credential the authenticator can list the accounts available for a relying party, so the user does not type a username first. This is what makes a passkey feel like a login rather than a security key. It also means the authenticator stores data, so sync and backup behaviour matters. A non-discoverable credential needs the relying party to provide a credential identifier first.

The server side must still handle ordinary account lifecycle events. When a user removes a passkey, the stored public key must be deleted. When a user changes their email address, the account identifier must remain stable so credentials keep working. A careless migration that changes the user handle can silently invalidate every passkey. Treat the credential record as durable account data and test these flows before release.

## Security Analysis

The root cause addressed is the reuse of shared secrets across sites.

Prerequisites for passkeys are a browser and authenticator that support WebAuthn and a relying party implementation that verifies signatures and origin binding correctly.

Impact of a correct implementation is strong resistance to phishing, credential stuffing, and password reuse. It does not protect a session that has already been issued.

Detection and review focus on verification logic. Check that challenges are random and single use, that the relying party identifier is validated, and that signature verification uses the stored public key. Missing origin checks are a common implementation flaw.

Prevention guidance has four parts. Use a maintained WebAuthn library. Validate the challenge, origin, and relying party identifier on every ceremony. Require user verification for sensitive accounts. Provide a recovery process that is itself protected.

Limitations include device loss, sync account compromise, and malware on the authenticator platform. Not every browser or device supports every authenticator feature. Enterprise deployments need inventory and enrolment policies.

Keep the recovery path at least as strong as the passkey login. If an attacker can reset an account with only an email address, the phishing resistance of the passkey is lost. Recovery codes, a second registered credential, or an identity proofing process are stronger options. Document the chosen path and test it with the same care as the primary flow.

## Verification

Confirm the private key never appears in the printed output. Confirm registration stores only the public key. Confirm a fresh challenge produces a valid signature.

Confirm replay fails with a new challenge. Confirm a different relying party identifier fails. These two checks are the core of the lab.

Confirm the password demo shows why a fake site can capture a shared secret. Write a short comparison table in your notes.

Record clearly that this lab is a simulation and that a production build needs a maintained WebAuthn library and browser-supported ceremonies. Note which parts of the real standard were not implemented.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Signature verification fails | Challenge bytes changed between sign and verify. | Sign and verify the same concatenated bytes. |
| Replay appears to succeed | Challenge was reused in the test. | Generate a new challenge each run. |
| Fake site accepted | Relying party check omitted. | Compare the presented identifier exactly. |
| Import error for cryptography | Package not installed. | Rebuild after adding it to requirements. |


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

1. Which three roles appear in a WebAuthn ceremony?
2. Why is a random challenge needed in authentication?
3. Why does binding a credential to a relying party identifier stop phishing?
4. What is the difference between user presence and user verification?
5. What is the main operational trade-off of passkeys?

## References

- [Web Authentication: An API for accessing Public Key Credentials Level 3](https://www.w3.org/TR/webauthn-3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [WebAuthn Guide](https://webauthn.guide/) — Duo Labs. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Multi-Factor Authentication](https://pages.nist.gov/800-63-3/sp800-63b.html#sec511) — NIST. Accessed 2026-11-26.
- [cryptography documentation](https://cryptography.io/en/latest/) — cryptography contributors. Accessed 2026-11-26.
- [Passkeys](https://developers.google.com/identity/passkeys) — Google Developers. Accessed 2026-11-26.
