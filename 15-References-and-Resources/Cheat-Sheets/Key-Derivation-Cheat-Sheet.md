---
title: Key Derivation Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, kdf, cryptography, pbkdf2, hkdf]
url: https://csrc.nist.gov/pubs/sp/800/108/r1/final
related_modules: ["04-Cryptography", "06-Operating-System-Security", "11-Identity-and-Access-Management"]
---

# Key Derivation Cheat Sheet

> [!info]+ Key idea
>
> A key derivation function turns a password or shared secret into strong key material. Use a slow memory-hard KDF for passwords and HKDF for high-entropy secrets. Never use a plain hash as a key.

## 1. Topic and purpose

Cryptographic algorithms need keys of a specific length and shape. Users supply passwords, which are short and often predictable. A key derivation function, shortened to KDF, converts input into suitable key material.

There are two different jobs. The first is deriving a key from a low-entropy password. This needs a deliberately slow function with a salt. The second is expanding high-entropy material, such as an ECDH shared secret, into several keys. This uses a fast KDF such as HKDF.

Mixing these jobs up causes real failures. A fast hash of a password is easy to attack. A slow KDF on a random shared secret wastes resources and adds no security.

## 2. Background

Early systems used a hash of a password as a key. That allowed rainbow table attacks and fast guessing. PBKDF2 was standardised to add a salt and an iteration count. bcrypt and scrypt added cost and memory use. Argon2 won the Password Hashing Competition and is now recommended.

HKDF was defined in RFC 5869. It uses HMAC in two steps: extract and expand. NIST SP 800-108 revision 1 describes KDFs in counter, feedback, and pipeline modes.

> [!important]+ Separate the cases
>
> Password KDF: Argon2id or bcrypt with a unique salt. Key expansion from high entropy: HKDF with a clear info label.

## 3. Prerequisites

- Python 3 with the `cryptography` package and `argon2-cffi` in a lab environment.
- Basic hashing and HMAC knowledge. See the Hashing and HMAC cheat sheets.
- Synthetic passwords and secrets only.

## 4. KDF summary

| Function | Input type | Strength control | Use |
|---|---|---|---|
| PBKDF2 | Password | Iteration count | Legacy-compatible password KDF |
| bcrypt | Password | Cost factor | Password hashing |
| scrypt | Password | Cost and memory | Password hashing |
| Argon2id | Password | Time, memory, parallelism | Recommended password KDF |
| HKDF | High-entropy secret | Hash choice | Key expansion |
| SP 800-108 KDF | High-entropy secret | Counter mode | Protocol key expansion |

## 5. Syntax and examples

```python
# Derive a key from a synthetic password with PBKDF2-HMAC-SHA256.
import os
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

salt = os.urandom(16)
kdf = PBKDF2HMAC(
    algorithm=hashes.SHA256(),
    length=32,
    salt=salt,
    iterations=600_000,
)
key = kdf.derive(b"synthetic-lab-password")
print(key.hex())
```

```python
# Expand a high-entropy secret with HKDF-SHA256.
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

shared_secret = bytes(range(32))  # Synthetic stand-in for ECDH output.
hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32,
    salt=None,
    info=b"lab-encryption-key",
)
key = hkdf.derive(shared_secret)
print(key.hex())
```

```python
# Hash a synthetic password with Argon2id.
from argon2.low_level import hash_secret_raw, Type

key = hash_secret_raw(
    secret=b"synthetic-lab-password",
    salt=b"0123456789abcdef",
    time_cost=3,
    memory_cost=65536,
    parallelism=2,
    hash_len=32,
    type=Type.ID,
)
print(key.hex())
```

Iteration counts and memory costs must be tuned to your hardware. The values shown are illustrative lab settings. Check current guidance for production parameters.

## 6. Parameters explained

A salt is random data unique to each password. It prevents identical passwords from producing the same key. A salt is not secret and is stored with the result.

An iteration count controls PBKDF2 cost. A higher count slows each guess. Memory cost makes hardware attacks harder. Parallelism controls lanes in Argon2. Time cost sets the number of passes.

HKDF uses an optional salt and an info string. The info string labels the derived key's purpose. Use a different info value for each key you need. This prevents one derived key from being reused in another context.

## 7. Practical examples in an authorized lab

### Example A: compare a hash and a KDF

1. Hash a synthetic password with SHA-256.
2. Derive a key from it with Argon2id.
3. Time both operations in the lab.
4. Record why the slow one is better for passwords.

### Example B: derive two keys from one secret

1. Use HKDF with info `lab-encryption-key`.
2. Use HKDF again with info `lab-authentication-key`.
3. Confirm the two keys differ.
4. Record the labels in your notes.

### Example C: verify a password

1. Store an Argon2id hash with its salt and parameters.
2. Verify the correct synthetic password.
3. Verify a wrong password and confirm failure.
4. Confirm the stored value does not contain the password.

## 8. Output format and interpretation

A derived key is binary. Show it in hex or base64. Do not print real keys to logs. A stored password hash usually contains the algorithm, parameters, salt, and digest in one string.

A verification function returns a boolean or raises an error. Use a constant-time comparison when you build one yourself. Prefer library verification.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Same key for two users | Salt reused or omitted | Use a unique random salt |
| Derived keys are identical | Same info label | Use distinct labels |
| Very slow derivation | High cost on lab hardware | Tune for the lab |
| Verification always fails | Wrong parameters stored | Store and reload parameters |
| Key length mismatch | Wrong length argument | Match algorithm requirement |

## 10. Troubleshooting

Confirm the input bytes and encoding. A trailing newline changes the result. Confirm the salt and parameters used at derivation are the same at verification. For HKDF, confirm the info string matches on both sides.

If two parties derive different keys, compare each input separately. Start with the shared secret. Then the salt. Then the info label. Then the output length.

## 11. Security considerations

- Use Argon2id with a unique salt for passwords.
- Use HKDF for key expansion from high-entropy input.
- Tune cost to your hardware and review it over time.
- Keep salts non-secret but unique.
- Never hardcode passwords or keys.
- Use constant-time verification.

## 12. Limitations

A KDF cannot make a weak password strong. It only raises the cost of guessing. Very weak passwords still fall. Memory-hard functions need careful parameter choice. HKDF assumes the input secret has enough entropy. It cannot create entropy from nothing.

## 13. A repeatable learning workflow

1. Create a synthetic password and secret.
2. Derive a PBKDF2 key and record the time.
3. Derive an Argon2id key and record the time.
4. Expand a synthetic ECDH value with HKDF.
5. Derive two labelled keys and compare them.
6. Verify a correct and incorrect password.
7. Delete all derived keys and inputs.

## 14. Comparison: password KDF and HKDF

A password KDF is slow and memory-hard. It defends against guessing. HKDF is fast and deterministic. It expands an already strong secret. Using HKDF on a password offers no guessing resistance. Using Argon2 on an ECDH secret adds no useful protection.

## 15. Key terms

Entropy is unpredictability measured in bits. A salt is random non-secret data. A work factor controls cost. A label or info string separates derived keys. Extract and expand are the two HKDF steps.

A rainbow table is a precomputed set of hashes. Memory-hard means the function needs large memory. A parameter set is the stored cost configuration. Use these terms in a cryptography design note.

## 16. Study questions

Question: Why not hash a password once? Answer: It is too fast. An attacker can test billions of guesses.

Question: What does a salt prevent? Answer: Reuse of precomputed tables and shared results between users.

Question: When is HKDF appropriate? Answer: When the input already has high entropy, such as an ECDH shared secret.

Question: Why use different info labels? Answer: To derive separate keys for separate purposes from one secret.

Question: Can a KDF fix a weak password? Answer: No. It only increases the cost of guessing.

## 17. Summary

Key derivation converts input into usable key material. Use Argon2id for passwords with a unique salt and tuned cost. Use HKDF to expand high-entropy secrets with clear labels. Keep parameters with stored hashes. Test with synthetic data in a lab and delete derived keys afterwards.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Key Derivation topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Key Derivation and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Key Derivation. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Key Derivation material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [NIST SP 800-108 Revision 1](https://csrc.nist.gov/pubs/sp/800/108/r1/final) — NIST. Accessed 2026-11-27.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — IETF. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/HMAC-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Hashing-Cheat-Sheet.md`.
