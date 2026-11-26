---
title: Password Hashing Lab
aliases:
  - Password Hashing Lab
  - Argon2id and bcrypt Exercise
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Hashing Lab

> [!info]+ Key idea
>
> Passwords must be stored as salted, memory-hard hashes, never as plain text or fast digests. You will compare SHA-256, bcrypt, and Argon2id on dummy passwords, then implement Argon2id with per-user salts and a pepper held outside the database.

## Title

Password Hashing Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local Python script that stores three dummy users with different hashing schemes. Show that a fast SHA-256 hash is cheap to attack in a simulated offline test. Replace it with bcrypt and then Argon2id, verify that hashes differ for identical passwords, and confirm verification succeeds with the trusted library.

Use only invented passwords such as `lab-password-123`. Never paste a real password into the lab. Do not implement a cryptographic primitive by hand; use maintained libraries.

## Difficulty

Intermediate

## Learning Outcomes

1. Explain why a fast general-purpose hash is unsuitable for passwords.
2. Describe the role of a salt and why it must be unique per user.
3. Hash and verify a password with bcrypt using a maintained library.
4. Hash and verify a password with Argon2id using RFC 9106 parameters.
5. Explain memory hardness and its effect on offline attacks.
6. Describe peppering and where the pepper must be stored.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Password-Hashing]], [[Password-Storage]], [[Argon2id]], [[bcrypt-and-scrypt-and-PBKDF2]], [[Salting-and-Peppering]].

You should know that a hash function turns input into a fixed-size value and that the same input normally gives the same output. The lab builds on that idea.

## Required Tools

Python 3.12 in a container. Install `argon2-cffi` and `bcrypt` from pinned versions. A small SQLite database holds the dummy hash records.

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
  A["Plain password from user"] --> B["Add unique random salt"]
  B --> C["Argon2id memory-hard function"]
  C --> D["Encoded hash stored in database"]
  E["Pepper from secret store"] --> C
  D --> F["Verify with stored hash and pepper"]
```

The salt is stored with the hash. The pepper is kept outside the database in an environment variable. Both feed the hashing step. Verification repeats the computation with the same salt and pepper and compares the result with a constant-time function.

## Environment Setup

Create the lab folder and install the libraries.

```bash
mkdir -p ~/password-hashing-lab && cd ~/password-hashing-lab
docker compose up --build -d
docker compose exec app python --version
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the container and confirm both libraries import.
2. Run the SHA-256 demo. Observe that two users with the same password produce the same digest and that guessing is fast.
3. Run the bcrypt demo. Confirm two hashes of the same password differ and that both verify.
4. Run the Argon2id demo. Confirm the encoded hash contains the parameters and a random salt.
5. Measure the time for one hash and one verification with each scheme. Record the results.
6. Add a pepper from an environment variable and confirm changing it breaks verification.
7. Store the dummy records in SQLite and confirm the database contains no plain password.
8. Run a small simulated guess loop against SHA-256 and Argon2id. Compare how many guesses each allows in the same time budget.
9. Write notes explaining why the slow scheme is the correct choice.

## Commands and Code

The weak baseline uses a fast digest with no salt.

```python
import hashlib

def weak_hash(password):
    return hashlib.sha256(password.encode()).hexdigest()

print(weak_hash("lab-password-123"))
```

SHA-256 is designed to be fast. An attacker with a stolen database can try billions of guesses per second on suitable hardware. Two users with the same password get the same digest, which reveals password reuse.

The bcrypt version uses a maintained library.

```python
import bcrypt

password = b"lab-password-123"
hashed = bcrypt.hashpw(password, bcrypt.gensalt(rounds=12))
print(hashed)
print(bcrypt.checkpw(password, hashed))
```

`gensalt(rounds=12)` sets the cost factor. Each increment of rounds roughly doubles the work. `checkpw` performs a constant-time comparison.

The Argon2id version follows RFC 9106 parameters.

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4,
                    hash_len=32, salt_len=16)
stored = ph.hash("lab-password-123")
print(stored)
try:
    ph.verify(stored, "lab-password-123")
    print("verified")
except VerifyMismatchError:
    print("wrong password")
```

`memory_cost` is in kibibytes, so 65536 means 64 mebibytes. `time_cost` is the number of passes. `parallelism` is the number of lanes. The encoded string stores the parameters and salt, so verification needs no separate columns.

A pepper is held outside the database.

```python
import os, hmac, hashlib
pepper = os.environ["LAB_PEPPER"].encode()
peppered = hmac.new(pepper, b"lab-password-123", hashlib.sha256).digest()
stored = ph.hash(peppered.decode("latin-1"))
```

HMAC with a secret key is the standard way to combine a pepper. Keep the pepper in a secret manager or environment variable, never in the same database. Rotating a pepper requires rehashing on next login.

The requirements file pins versions.

```text
argon2-cffi==23.1.0
bcrypt==4.2.0
flask==3.0.3
```

## Expected Output

The output below is illustrative and was not captured from a live run. Hash strings are randomised, so exact values differ.

SHA-256 of the dummy password is a fixed 64-character hex string. Both users show the same value.

A bcrypt hash looks like:

```text
$2b$12$KIX9n3vQe8pR8uQe8pR8uO7yQ1wJ2k5mN6s0cH3aV4bT7gE9rY2zC
```

An Argon2id encoded hash looks like:

```text
$argon2id$v=19$m=65536,t=3,p=4$c29tZXNhbHRzYWx0$9f2c...truncated
```

Verification prints `verified` for the correct password and `wrong password` for a close variant. Changing the pepper causes verification to fail until records are rehashed.

## Technical Explanation

Password hashing is not the same as general hashing. A general hash such as SHA-256 is fast by design. Fast is useful for file integrity and signatures but harmful for passwords, because an attacker with a stolen hash can test guesses very quickly.

A password hash function is deliberately slow and memory-hungry. bcrypt is based on the Blowfish cipher and has a configurable cost factor. It has been widely deployed for many years. Its output embeds the cost and salt. Its main limitation is that it does not use much memory, so specialised hardware can parallelise attacks.

Argon2 won the Password Hashing Competition and is standardised in RFC 9106. The Argon2id variant combines a data-independent mode and a data-dependent mode. It resists both side-channel leaks and GPU attacks. The memory cost forces an attacker to allocate large memory per guess, which raises hardware cost. OWASP recommends Argon2id as the first choice and bcrypt as an acceptable alternative when Argon2id is unavailable.

A salt is a random value unique to each user. It makes identical passwords produce different hashes and prevents precomputed rainbow tables. The salt does not need to be secret. It is stored with the hash.

A pepper is a secret added to the password before hashing. Unlike a salt, it is not stored in the database. It lives in a secret manager or environment variable. If the database leaks but the pepper does not, the attacker cannot test guesses effectively. Peppering adds operational complexity because rotation requires rehashing.

The encoded hash stores the algorithm, parameters, salt, and digest. That design lets you upgrade parameters over time. On successful login, check the encoded parameters and rehash with current settings if they are old. This is called lazy migration.

Never write your own password hashing from a raw cryptographic primitive. Use a maintained library and keep its version pinned.

A final practical point concerns upgrades. The encoded hash records the old parameters, so you can raise memory or time cost without forcing a global password reset. Verify the password first with the old settings, then write a fresh hash with the new settings. This is the lazy migration path. It spreads CPU cost over time and avoids a disruptive reset campaign. Record the parameter change in your deployment notes so an auditor can see when the policy changed.

## Security Analysis

The root cause addressed is storing passwords in a form that is cheap to attack after a database leak.

Prerequisites for a strong scheme are a trusted implementation, unique salts, and parameter choices that match your hardware and traffic.

Impact of a correct implementation is that offline guessing becomes expensive. Impact of a weak implementation is that a single database leak exposes many accounts, especially those with common passwords.

Detection includes scanning the codebase for `md5`, `sha1`, or bare `sha256` on passwords. Check that every stored credential string begins with a recognised prefix such as `$argon2id$` or `$2b$`.

Prevention guidance has four parts. Use Argon2id with documented parameters. Generate a unique random salt per password through the library. Consider a pepper stored outside the database. Rehash on login when parameters change.

Limitations matter. A slow hash increases server CPU cost and can be abused in denial-of-service attacks if login is unauthenticated. Balance parameters with rate limiting. A pepper in an environment variable can leak through misconfiguration. Argon2id memory settings must be tested under production load. bcrypt silently truncates very long passwords in some implementations, so document input limits.

## Verification

Confirm the stored records contain no plain password. Open the SQLite file and inspect the hash column. Confirm the encoded string contains parameters and a salt.

Confirm two hashes of the same dummy password differ. Confirm verification succeeds for the correct password and fails for a wrong one. Confirm changing the pepper breaks verification, then restore it.

Compare timing results. The fast SHA-256 path should allow far more guesses in the same budget than Argon2id. Record the numbers as illustrative measurements from your lab, not as universal benchmarks.

Confirm the library versions in the requirements file match what you installed. Note that the numbers in this lab are examples and that no real account data was used.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No module named argon2` | Library not installed in the container. | Rebuild after adding it to requirements. |
| Verification always fails with pepper | Pepper changed between runs. | Use the same environment value for hashing and verifying. |
| Hash looks like plain hex | You are still on the SHA-256 demo path. | Switch to the Argon2id function. |
| Argon2id is very slow | Memory cost is too high for the lab machine. | Lower `memory_cost` for the lab and document the production target. |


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

1. Why is SHA-256 a poor choice for password storage?
2. What does the salt accomplish and why does it not need to be secret?
3. How does Argon2id memory hardness raise the cost of offline attacks?
4. Where must a pepper be stored and why?
5. What is lazy migration of hash parameters?

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-26.
- [RFC 6238: TOTP Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
