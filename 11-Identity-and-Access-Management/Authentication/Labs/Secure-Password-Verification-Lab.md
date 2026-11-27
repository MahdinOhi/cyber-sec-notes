---
title: Secure Password Verification Lab
module: Identity and Access Management
category: Authentication
difficulty: Beginner
tags:
  - iam
  - authentication
  - passwords
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63B
  - OWASP Password Storage Cheat Sheet
---

# Secure Password Verification Lab

> [!info]+ Key idea
>
> This lab builds a small password registration and verification flow using a maintained Argon2id library. It stores only an encoded verifier and shows how to reject wrong values safely.

> [!warning]+ Authorized lab only
>
> Perform this lab on a local machine or an isolated network that you own. Use only the synthetic identities provided below. Never point these commands at a production identity provider or a system that you do not control.

## Lab Title

This lab is named Secure Password Verification Lab. It is part of the Authentication category of the Identity and Access Management learning path.
A note on evidence: this lab is written so that you can explain each result rather than merely reproduce it. When you report completion, describe the observation and the reason behind it. Do not claim that a command was executed here, because the instructions were authored without running them in your environment.

This lab is deliberately small so that each step can be inspected. The goal is understanding, not speed. Keep a short notebook beside the terminal and write down what you expected before you run each command. That habit makes surprises visible.

## Objective

Create a local Python program that hashes a synthetic password with Argon2id, verifies a correct and an incorrect candidate, and records structured events without writing the password to disk or to logs. By the end you can explain why a slow memory-hard verifier differs from a fast general-purpose hash and how a failed comparison should be handled.
The objective also has a defensive half. The lab demonstrates safe storage and comparison. Never replace the library with a hand-written hash loop. Never print the password or the encoded verifier in a real service. The environment variable is acceptable only because the value is synthetic and local. Understanding the defensive intent helps you recognise when a similar control is missing in a system you review later.

The objective is written as a behaviour you can demonstrate, not as a topic to skim. When you finish, you should be able to explain the result to somebody who has not run the lab and to point to the exact line of output that supports each claim. Show the complete registration and verification path with a maintained library, structured event output, and explicit failure handling.

## Difficulty

Difficulty: Beginner. The lab assumes that you can read basic Python or shell commands and that you understand the difference between a secret and a verifier.

If you are new to the topic, read the related notes first and work through the steps slowly. If you are experienced, try to predict each result before running the command. Both approaches use the same material but engage different parts of the learning process.

## Estimated Duration

Estimated duration: 45 to 60 minutes. Allow extra time for package installation and for reading the verification output carefully.

The estimate covers the commands and the reading, not a deep study of the surrounding theory. A local machine or disposable virtual machine with Python 3.10 or newer. All identities and passwords are synthetic. No network service is exposed and no real directory is contacted. If you pause to explore an error message, record what you learned before moving on.

## Prerequisites

Before you begin, read the related concept notes named in the Test Identities section. You need a local Python environment, a terminal, and permission to install packages in a virtual environment. You do not need an internet-facing server.
- Read [[05-Password-Storage-and-Hashing]] and [[11-Argon2id-bcrypt-scrypt-PBKDF2]] before starting.
- Know how to create and activate a Python virtual environment.
- Understand that an environment variable can carry a secret for a local exercise.

The prerequisites exist to keep the lab safe and reproducible. A virtual environment prevents package conflicts. An isolated directory prevents accidental changes to other work. Synthetic identities prevent real credentials from appearing in notes or logs.

## Environment

Environment: A local machine or disposable virtual machine with Python 3.10 or newer. All identities and passwords are synthetic. No network service is exposed and no real directory is contacted.

Confirm the environment before you begin. A local machine or disposable virtual machine with Python 3.10 or newer. All identities and passwords are synthetic. No network service is exposed and no real directory is contacted. If any part of that description does not match your setup, stop and correct it rather than adapting the commands to an unknown system.

## Required Tools

Required tools and why each one is needed.
- Python 3.10 or newer, to run the example.
- pip, to install the pinned library into a virtual environment.
- argon2-cffi, a maintained Python binding to Argon2 that handles salts and encoding.
- A terminal, to set environment variables and run the program.

Use the versions that are available in your environment and record them. Show the complete registration and verification path with a maintained library, structured event output, and explicit failure handling. A version mismatch is the most common reason that a correct command produces an unexpected result.

## Setup Instructions

Setup creates an isolated workspace and installs pinned dependencies. Run these commands from a terminal in a directory that you created for the lab.
```bash
mkdir -p password-lab && cd password-lab
python -m venv .venv
.venv/bin/activate
pip install argon2-cffi==23.1.0
python -c "from argon2 import PasswordHasher; print('library ready')"
```If a command fails, read the error before repeating it. Most failures in this lab come from a missing virtual environment or an unavailable package index.

Setup is part of the exercise. Read each command before running it and note which files it creates. A local machine or disposable virtual machine with Python 3.10 or newer. All identities and passwords are synthetic. No network service is exposed and no real directory is contacted. If a step creates a key or a certificate, treat that artifact as synthetic and delete it during cleanup.

## Test Identities

Test identities are synthetic. They exist only inside this lab and must never be copied into a real directory.
| Identity | Purpose | Secret handling |
| --- | --- | --- |
| lab-alice | Synthetic account used for hashing and verification | Password supplied only through an environment variable |
| lab-bob | Synthetic account used for a wrong-password test | Never stored in the source file |

Related concept notes: [[05-Password-Storage-and-Hashing]], [[06-Salt-Pepper-and-Entropy]], [[11-Argon2id-bcrypt-scrypt-PBKDF2]]

Keep the identity table visible while you work. It tells you which names are safe to use and where secret material is allowed to live. [[05-Password-Storage-and-Hashing]], [[06-Salt-Pepper-and-Entropy]], [[11-Argon2id-bcrypt-scrypt-PBKDF2]] contain the theory behind these identities.

## Step-by-Step Procedure

Follow the steps in order. Each step produces evidence that the next step uses.
1. Create the lab directory and activate the virtual environment as shown in Setup Instructions.
2. Install the pinned argon2-cffi package and confirm that the import succeeds.
3. Write the program from the Commands and Code section to a file named verify_lab.py.
4. Set LAB_PASSWORD to a synthetic long passphrase in the shell, not in the source file.
5. Run the program once to register a verifier and observe the encoded verifier length.
6. Run the program again with the same value to confirm a successful verification.
7. Run with a different value to confirm a denied result and a reason code.
8. Inspect the printed events and confirm that no password value appears in them.

Do not skip a step because the output looks obvious. Each step sets up state that a later step depends on. Correct input produces a JSON event with result true and reason match. A wrong candidate produces result false and reason mismatch. The encoded verifier length is a stable positive number that depends on the library version. If you need to repeat a step, clear the lab directory and start again so that old state cannot hide a mistake.

## Commands and Code

Purpose: Show the complete registration and verification path with a maintained library, structured event output, and explicit failure handling.
Prerequisites and dependencies: a working virtual environment and the packages installed in Setup Instructions. Installation is already complete, so no further packages are required.
```python
import json
import os
import sys
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, VerificationError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2)

def register(password):
    return ph.hash(password)

def verify(encoded, candidate):
    try:
        return ph.verify(encoded, candidate)
    except (VerifyMismatchError, VerificationError):
        return False

def event(subject, result, reason):
    return json.dumps({
        "subject": subject,
        "result": result,
        "reason": reason,
        "algorithm": "argon2id"
    })

def main():
    subject = os.environ.get("LAB_SUBJECT", "lab-alice")
    password = os.environ.get("LAB_PASSWORD")
    if not password:
        print(event(subject, False, "missing-password"))
        return 1
    encoded = register(password)
    candidate = sys.argv[1] if len(sys.argv) > 1 else password
    ok = verify(encoded, candidate)
    print(event(subject, ok, "match" if ok else "mismatch"))
    print("encoded verifier length:", len(encoded))
    return 0 if ok else 1

if __name__ == "__main__":
    raise SystemExit(main())
```

Explanation: PasswordHasher creates a random salt and encodes parameters, salt, and derived value in one string. The verify call reads those parameters from the encoded value. Two exception classes are handled so that a wrong password is reported as a denied decision rather than a crash. Event output contains a subject, a result, a reason, and an algorithm name only.
Code validation status: NOT_TESTED in this vault. Output described here is illustrative and was not captured from an executed run.
Execution: Run export LAB_PASSWORD='synthetic long passphrase' and python verify_lab.py. Then run python verify_lab.py wrong-candidate. The first run exits with status 0 and the second with status 1.
Expected output format: One JSON event line per run followed by a line reporting the encoded verifier length. No password text should appear in either line.

Read the code before you execute it. Identify every place where input enters, every place where a decision is made, and every place where output is written. The lab demonstrates safe storage and comparison. Never replace the library with a hand-written hash loop. Never print the password or the encoded verifier in a real service. The environment variable is acceptable only because the value is synthetic and local. Marking those places in a printed copy is a useful revision technique.

## Expected Results

Correct input produces a JSON event with result true and reason match. A wrong candidate produces result false and reason mismatch. The encoded verifier length is a stable positive number that depends on the library version.

Expected results are a prediction, not a guarantee. One JSON event line per run followed by a line reporting the encoded verifier length. No password text should appear in either line. Compare the shape of your output with this description. If the values differ but the structure matches, the difference is often randomness or versioning rather than an error.

## Technical Explanation

Argon2id is memory hard, which raises the cost of each guess on specialised hardware. The salt is unique per hash, so two accounts with the same password produce different verifiers. The encoded string carries the parameters, which allows later migration without a separate schema. Verification is deliberately the only path that compares input with stored state.
```mermaid
flowchart LR
  A["Synthetic password"] --> B["Argon2id hash with random salt"]
  B --> C["Encoded verifier stored"]
  D["Login candidate"] --> E["Library verify against stored verifier"]
  C --> E
  E --> F["Allow or deny event"]
```

The diagram below shows the components and the order of the checks. Registration and verification use the same library, but only the encoded verifier is stored.

The explanation connects the observable output to the underlying mechanism. Argon2id is memory hard, which raises the cost of each guess on specialised hardware. The salt is unique per hash, so two accounts with the same password produce different verifiers. The encoded string carries the parameters, which allows later migration without a separate schema. Verification is deliberately the only path that compares input with stored state. Try to restate that connection in one sentence before you continue, because the ability to do so is the real measure of understanding.

## Verification

Verification is the act of proving that the lab produced the intended result, not simply that a command exited without an error.
1. Confirm that the program prints a JSON event with no password field.
2. Confirm that a wrong candidate returns a non-zero exit status.
3. Confirm that registering the same password twice produces different encoded verifiers because the salt changes.
4. Search the source file for the literal test password and confirm that it is absent.

Verification should include at least one negative case. A positive case can pass for the wrong reason, while a negative case shows that the control actually rejects what it should. Correct input produces a JSON event with result true and reason match. A wrong candidate produces result false and reason mismatch. The encoded verifier length is a stable positive number that depends on the library version.

## Troubleshooting

Use this table to interpret common failures.
| Symptom | Likely cause | Action |
| --- | --- | --- |
| ImportError for argon2 | The virtual environment is not active | Activate .venv and reinstall the pinned package |
| KeyError or missing-password event | LAB_PASSWORD is unset in this shell | Export a synthetic value and run again |
| Verification always false | Parameters changed between registration and verification | Use the same PasswordHasher configuration in both calls |


Work from the simplest explanation first. Check the directory, the environment, and the package installation before suspecting the logic. Correct input produces a JSON event with result true and reason match. A wrong candidate produces result false and reason mismatch. The encoded verifier length is a stable positive number that depends on the library version. Record the fix you applied so that a future run does not repeat the same mistake.

## Security Considerations

This lab demonstrates defensive behaviour. The lab demonstrates safe storage and comparison. Never replace the library with a hand-written hash loop. Never print the password or the encoded verifier in a real service. The environment variable is acceptable only because the value is synthetic and local.

The habits in this lab transfer to real work. The lab demonstrates safe storage and comparison. Never replace the library with a hand-written hash loop. Never print the password or the encoded verifier in a real service. The environment variable is acceptable only because the value is synthetic and local. Never relax a control just because the lab data is synthetic, because the habit will follow you into production.

## Cleanup

Cleanup removes synthetic data and installed packages from the lab directory. It does not affect any other system.
```bash
unset LAB_PASSWORD
unset LAB_SUBJECT
deactivate
rm -rf password-lab
```
Cleanup is a control, not housekeeping. It removes credentials that were generated for the exercise and confirms that no synthetic secret remains on disk. The lab demonstrates safe storage and comparison. Never replace the library with a hand-written hash loop. Never print the password or the encoded verifier in a real service. The environment variable is acceptable only because the value is synthetic and local.

## Review Questions

Answer the questions in your own words before reading the related notes again.
1. Why is a salt stored next to the verifier rather than kept secret?
2. What would change if SHA-256 were used instead of Argon2id?
3. Why does the verifier return false on a mismatch instead of raising an error?
4. Which fields in the event are safe to send to a log pipeline?
If you cannot answer a question, return to the corresponding section rather than guessing. Argon2id is memory hard, which raises the cost of each guess on specialised hardware. The salt is unique per hash, so two accounts with the same password produce different verifiers. The encoded string carries the parameters, which allows later migration without a separate schema. Verification is deliberately the only path that compares input with stored state. Explaining the mechanism in plain language is the most reliable test of learning in this lab.

Use the questions to check whether you can explain causes rather than recall commands. Create a local Python program that hashes a synthetic password with Argon2id, verifies a correct and an incorrect candidate, and records structured events without writing the password to disk or to logs. By the end you can explain why a slow memory-hard verifier differs from a fast general-purpose hash and how a failed comparison should be handled.

## References

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [Argon2 specification](https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf) — PHC. Accessed 2026-11-27.

- [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.

- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.

- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack. Accessed 2026-11-27.
