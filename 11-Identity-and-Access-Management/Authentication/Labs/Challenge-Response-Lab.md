---
title: Challenge-Response Authentication Lab
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - challenge-response
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - FIDO2 specifications
  - WebAuthn Level 3
  - Python cryptography documentation
---

# Challenge-Response Authentication Lab

> [!info]+ Key idea
>
> This lab implements a small challenge-response proof with Ed25519. It shows that a signature is useful only when the challenge is fresh, bound to a session, and checked on the server.

> [!warning]+ Authorized lab only
>
> Perform this lab on a local machine or an isolated network that you own. Use only the synthetic identities provided below. Never point these commands at a production identity provider or a system that you do not control.

## Lab Title

This lab is named Challenge-Response Authentication Lab. It is part of the Authentication category of the Identity and Access Management learning path.
A note on evidence: this lab is written so that you can explain each result rather than merely reproduce it. When you report completion, describe the observation and the reason behind it. Do not claim that a command was executed here, because the instructions were authored without running them in your environment.

This lab is deliberately small so that each step can be inspected. The goal is understanding, not speed. Keep a short notebook beside the terminal and write down what you expected before you run each command. That habit makes surprises visible.

## Objective

Build a local proof where a verifier issues a random challenge, a signing agent signs the challenge with a session identifier, and the verifier checks the signature and rejects replay. By the end you can explain why a fixed message signature is unsafe and how challenge state prevents reuse.
The objective also has a defensive half. Private keys are generated in memory and discarded when the process ends. Never serialise them into a note or a repository. The verifier state is in memory only, which is acceptable for a lab but not for a production service. Understanding the defensive intent helps you recognise when a similar control is missing in a system you review later.

The objective is written as a behaviour you can demonstrate, not as a topic to skim. When you finish, you should be able to explain the result to somebody who has not run the lab and to point to the exact line of output that supports each claim. Implement both sides of a challenge-response exchange and demonstrate context binding, replay rejection, and safe failure handling.

## Difficulty

Difficulty: Intermediate. The lab assumes that you can read basic Python or shell commands and that you understand the difference between a secret and a verifier.

If you are new to the topic, read the related notes first and work through the steps slowly. If you are experienced, try to predict each result before running the command. Both approaches use the same material but engage different parts of the learning process.

## Estimated Duration

Estimated duration: 50 to 70 minutes. Allow extra time for package installation and for reading the verification output carefully.

The estimate covers the commands and the reading, not a deep study of the surrounding theory. A local Python environment with the cryptography package installed. All keys are generated during the lab and are ephemeral. No external service is contacted. If you pause to explore an error message, record what you learned before moving on.

## Prerequisites

Before you begin, read the related concept notes named in the Test Identities section. You need a local Python environment, a terminal, and permission to install packages in a virtual environment. You do not need an internet-facing server.
- Read [[13-Digital-Signatures-and-Challenge-Response]] and [[12-Public-Key-Cryptography-Authentication]].
- Be comfortable running Python scripts from a terminal.
- Understand that a private key must remain on the claimant side.

The prerequisites exist to keep the lab safe and reproducible. A virtual environment prevents package conflicts. An isolated directory prevents accidental changes to other work. Synthetic identities prevent real credentials from appearing in notes or logs.

## Environment

Environment: A local Python environment with the cryptography package installed. All keys are generated during the lab and are ephemeral. No external service is contacted.

Confirm the environment before you begin. A local Python environment with the cryptography package installed. All keys are generated during the lab and are ephemeral. No external service is contacted. If any part of that description does not match your setup, stop and correct it rather than adapting the commands to an unknown system.

## Required Tools

Required tools and why each one is needed.
- Python 3.10 or newer.
- The cryptography package, installed into a virtual environment.
- A terminal for running the script.

Use the versions that are available in your environment and record them. Implement both sides of a challenge-response exchange and demonstrate context binding, replay rejection, and safe failure handling. A version mismatch is the most common reason that a correct command produces an unexpected result.

## Setup Instructions

Setup creates an isolated workspace and installs pinned dependencies. Run these commands from a terminal in a directory that you created for the lab.
```bash
mkdir -p challenge-lab && cd challenge-lab
python -m venv .venv
.venv/bin/activate
pip install cryptography==44.0.0
python -c "import cryptography; print('library ready')"
```If a command fails, read the error before repeating it. Most failures in this lab come from a missing virtual environment or an unavailable package index.

Setup is part of the exercise. Read each command before running it and note which files it creates. A local Python environment with the cryptography package installed. All keys are generated during the lab and are ephemeral. No external service is contacted. If a step creates a key or a certificate, treat that artifact as synthetic and delete it during cleanup.

## Test Identities

Test identities are synthetic. They exist only inside this lab and must never be copied into a real directory.
| Identity | Purpose | Secret handling |
| --- | --- | --- |
| lab-claimant | Synthetic claimant that holds a generated private key | Key exists only in process memory |
| lab-verifier | Synthetic verifier that issues challenges | Stores challenge state for the lab session only |

Related concept notes: [[13-Digital-Signatures-and-Challenge-Response]], [[12-Public-Key-Cryptography-Authentication]], [[26-Origin-Binding-and-Challenge-Validation]]

Keep the identity table visible while you work. It tells you which names are safe to use and where secret material is allowed to live. [[13-Digital-Signatures-and-Challenge-Response]], [[12-Public-Key-Cryptography-Authentication]], [[26-Origin-Binding-and-Challenge-Validation]] contain the theory behind these identities.

## Step-by-Step Procedure

Follow the steps in order. Each step produces evidence that the next step uses.
1. Create the lab directory and install the cryptography package.
2. Write the program from Commands and Code to challenge_lab.py.
3. Run the program and observe a successful verification.
4. Modify the session identifier in the verification call and confirm failure.
5. Replay the same signature with the same challenge after it is marked used and confirm rejection.
6. Generate a second challenge and confirm that the old signature no longer verifies.
7. Read the event output and confirm that no key material appears.

Do not skip a step because the output looks obvious. Each step sets up state that a later step depends on. The first array contains true and ok. The replay array contains false and replayed-challenge. The wrong-session array contains false and session-mismatch. If you need to repeat a step, clear the lab directory and start again so that old state cannot hide a mistake.

## Commands and Code

Purpose: Implement both sides of a challenge-response exchange and demonstrate context binding, replay rejection, and safe failure handling.
Prerequisites and dependencies: a working virtual environment and the packages installed in Setup Instructions. Installation is already complete, so no further packages are required.
```python
import json
import os
import time
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric import ed25519

TTL = 60

def build_payload(challenge, session, purpose):
    return challenge + b"|" + session.encode() + b"|" + purpose.encode()

class Verifier:
    def __init__(self, public_key):
        self.public_key = public_key
        self.challenges = {}

    def issue(self, session):
        value = os.urandom(32)
        self.challenges[value] = {"session": session, "expires": time.time() + TTL, "used": False}
        return value

    def check(self, challenge, session, purpose, signature):
        record = self.challenges.get(challenge)
        if not record:
            return False, "unknown-challenge"
        if record["used"]:
            return False, "replayed-challenge"
        if time.time() > record["expires"]:
            return False, "expired-challenge"
        if record["session"] != session:
            return False, "session-mismatch"
        try:
            self.public_key.verify(signature, build_payload(challenge, session, purpose))
        except InvalidSignature:
            return False, "bad-signature"
        record["used"] = True
        return True, "ok"

def main():
    private = ed25519.Ed25519PrivateKey.generate()
    verifier = Verifier(private.public_key())
    session = "lab-session-1"
    challenge = verifier.issue(session)
    signature = private.sign(build_payload(challenge, session, "login"))

    ok, reason = verifier.check(challenge, session, "login", signature)
    replay_ok, replay_reason = verifier.check(challenge, session, "login", signature)
    wrong_ok, wrong_reason = verifier.check(challenge, "lab-session-2", "login", signature)

    print(json.dumps({"first": [ok, reason], "replay": [replay_ok, replay_reason],
                      "wrong_session": [wrong_ok, wrong_reason]}))

if __name__ == "__main__":
    main()
```

Explanation: The payload joins the random challenge, a session identifier, and a purpose string. The verifier issues a challenge with an expiry and a used flag. The second check fails because the challenge was consumed. The third check fails because the session differs from the one bound at issuance.
Code validation status: NOT_TESTED in this vault. Output described here is illustrative and was not captured from an executed run.
Execution: Save as challenge_lab.py and run python challenge_lab.py. No environment variables are required.
Expected output format: One JSON line with three arrays containing a boolean and a reason string.

Read the code before you execute it. Identify every place where input enters, every place where a decision is made, and every place where output is written. Private keys are generated in memory and discarded when the process ends. Never serialise them into a note or a repository. The verifier state is in memory only, which is acceptable for a lab but not for a production service. Marking those places in a printed copy is a useful revision technique.

## Expected Results

The first array contains true and ok. The replay array contains false and replayed-challenge. The wrong-session array contains false and session-mismatch.

Expected results are a prediction, not a guarantee. One JSON line with three arrays containing a boolean and a reason string. Compare the shape of your output with this description. If the values differ but the structure matches, the difference is often randomness or versioning rather than an error.

## Technical Explanation

Ed25519 signatures are checked with the public key. The signature covers the exact payload built by both sides. Freshness comes from the random challenge and the expiry. Replay protection comes from the used flag. Context binding comes from the session and purpose fields. Removing any of these weakens the proof without changing the signature algorithm.
```mermaid
flowchart LR
  A["Verifier issues random challenge"] --> B["Agent signs with private key"]
  B --> C["Verifier checks signature and freshness"]
  C --> D["Challenge marked used"]
```

The diagram below shows the components and the order of the checks. The challenge is consumed after one successful response, which blocks replay.

The explanation connects the observable output to the underlying mechanism. Ed25519 signatures are checked with the public key. The signature covers the exact payload built by both sides. Freshness comes from the random challenge and the expiry. Replay protection comes from the used flag. Context binding comes from the session and purpose fields. Removing any of these weakens the proof without changing the signature algorithm. Try to restate that connection in one sentence before you continue, because the ability to do so is the real measure of understanding.

## Verification

Verification is the act of proving that the lab produced the intended result, not simply that a command exited without an error.
1. Confirm that the first verification succeeds.
2. Confirm that replaying the same signature is rejected with replayed-challenge.
3. Confirm that a different session identifier is rejected.
4. Change the purpose string in one check and confirm that verification fails.

Verification should include at least one negative case. A positive case can pass for the wrong reason, while a negative case shows that the control actually rejects what it should. The first array contains true and ok. The replay array contains false and replayed-challenge. The wrong-session array contains false and session-mismatch.

## Troubleshooting

Use this table to interpret common failures.
| Symptom | Likely cause | Action |
| --- | --- | --- |
| bad-signature reason | The signed payload differs from the verified payload | Use the same build_payload function on both sides |
| expired-challenge reason | System time moved beyond the 60 second window | Issue a new challenge and rerun |
| ImportError | The virtual environment is not active | Activate the environment and reinstall cryptography |


Work from the simplest explanation first. Check the directory, the environment, and the package installation before suspecting the logic. The first array contains true and ok. The replay array contains false and replayed-challenge. The wrong-session array contains false and session-mismatch. Record the fix you applied so that a future run does not repeat the same mistake.

## Security Considerations

This lab demonstrates defensive behaviour. Private keys are generated in memory and discarded when the process ends. Never serialise them into a note or a repository. The verifier state is in memory only, which is acceptable for a lab but not for a production service.

The habits in this lab transfer to real work. Private keys are generated in memory and discarded when the process ends. Never serialise them into a note or a repository. The verifier state is in memory only, which is acceptable for a lab but not for a production service. Never relax a control just because the lab data is synthetic, because the habit will follow you into production.

## Cleanup

Cleanup removes synthetic data and installed packages from the lab directory. It does not affect any other system.
```bash
deactivate
rm -rf challenge-lab
```
Cleanup is a control, not housekeeping. It removes credentials that were generated for the exercise and confirms that no synthetic secret remains on disk. Private keys are generated in memory and discarded when the process ends. Never serialise them into a note or a repository. The verifier state is in memory only, which is acceptable for a lab but not for a production service.

## Review Questions

Answer the questions in your own words before reading the related notes again.
1. What property does the random challenge add that a timestamp alone would not?
2. Why is the session identifier included in the signed payload?
3. What is the difference between signature verification and replay protection?
4. Where would you store challenge state in a real distributed service?
If you cannot answer a question, return to the corresponding section rather than guessing. Ed25519 signatures are checked with the public key. The signature covers the exact payload built by both sides. Freshness comes from the random challenge and the expiry. Replay protection comes from the used flag. Context binding comes from the session and purpose fields. Removing any of these weakens the proof without changing the signature algorithm. Explaining the mechanism in plain language is the most reliable test of learning in this lab.

Use the questions to check whether you can explain causes rather than recall commands. Build a local proof where a verifier issues a random challenge, a signing agent signs the challenge with a session identifier, and the verifier checks the signature and rejects replay. By the end you can explain why a fixed message signature is unsafe and how challenge state prevents reuse.

## References

- [cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [OpenSSH manual](https://man.openbsd.org/ssh) — OpenBSD. Accessed 2026-11-27.

- [RFC 4086](https://www.rfc-editor.org/rfc/rfc4086) — IETF. Accessed 2026-11-27.
