---
title: Hashing Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, hashing, cryptography, sha-256, integrity]
url: https://csrc.nist.gov/pubs/fips/180-4/upd1/final
related_modules: ["04-Cryptography", "09-Digital-Forensics", "06-Operating-System-Security"]
---

# Hashing Cheat Sheet

> [!info]+ Key idea
>
> A cryptographic hash turns data of any size into a fixed-length value. It is one-way and sensitive to change. Use hashes for integrity checks and, with a salt and a slow function, for passwords.

## 1. Topic and purpose

A hash function maps input to a fixed-length output called a digest. The same input always gives the same digest. A small change to the input gives a very different digest. This makes hashes useful for detecting change.

Security properties matter. A hash should be one-way, so you cannot recover the input from the digest. It should resist collisions, so two different inputs do not share a digest. It should resist preimages, so finding an input for a given digest is hard.

Hashes are used for file integrity, digital signatures, password storage, and blockchain systems. Different jobs need different hash choices.

## 2. Background

Early hash functions such as MD5 and SHA-1 are broken for collision resistance. They must not be used for security decisions. SHA-256 and SHA-512 belong to the SHA-2 family defined in FIPS 180-4. SHA-3 uses a different design and is also approved.

Password hashing is a different problem. A fast general hash is bad for passwords because an attacker can test many guesses. Slow functions such as Argon2, bcrypt, and scrypt are designed for this.

> [!warning]+ Choose the right tool
>
> Use SHA-256 for integrity. Use Argon2id or bcrypt for passwords. Do not use a plain SHA hash for password storage.

## 3. Prerequisites

- A Linux terminal or Python 3.
- Basic binary and hexadecimal knowledge. See `04-Cryptography/`.
- A synthetic file to hash.

## 4. Algorithm summary

| Algorithm | Digest length | Status | Use |
|---|---|---|---|
| MD5 | 128 bits | Broken | Non-security checksums only |
| SHA-1 | 160 bits | Broken for collisions | Legacy verification only |
| SHA-256 | 256 bits | Approved | Integrity, signatures |
| SHA-512 | 512 bits | Approved | Integrity, signatures |
| SHA-3-256 | 256 bits | Approved | Alternative to SHA-2 |
| BLAKE2b | up to 512 bits | Widely used | Fast hashing |
| Argon2id | Variable | Recommended | Password hashing |
| bcrypt | 192 bits | Widely used | Password hashing |

## 5. Syntax and commands

```bash
# Hash a synthetic file with SHA-256.
sha256sum /labs/sample.txt

# Hash a string with OpenSSL.
printf 'synthetic-lab-value' | openssl dgst -sha256

# Show several algorithms on one file.
openssl dgst -sha256 -sha512 /labs/sample.txt

# Hash a file with Python.
python3 -c "import hashlib; print(hashlib.sha256(open('/labs/sample.txt','rb').read()).hexdigest())"
```

```python
# Hash a large file in chunks to avoid loading it all into memory.
import hashlib

def file_sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for block in iter(lambda: f.read(65536), b""):
            h.update(block)
    return h.hexdigest()

print(file_sha256("/labs/sample.txt"))
```

The `sha256sum` output is a hexadecimal digest followed by the file name. `openssl dgst` prints an algorithm name and digest. Python's `hexdigest` returns hexadecimal text.

## 6. Parameters explained

A digest length is measured in bits. SHA-256 produces 256 bits, shown as 64 hex characters. A salt is random data added before password hashing. A work factor or iteration count controls cost. A higher cost slows each guess.

A collision is two inputs with the same digest. A preimage is an input that produces a given digest. A length extension attack uses a hash output to compute another hash without knowing the input. HMAC avoids this issue.

For password storage, use a unique salt per password and a slow memory-hard function. Argon2id is a strong default. bcrypt is acceptable when Argon2 is unavailable.

## 7. Practical examples in an authorized lab

### Example A: create and verify a digest

```bash
# Create a synthetic file and record its digest.
printf 'synthetic content for hashing lab\n' > /labs/sample.txt
sha256sum /labs/sample.txt > /labs/sample.sha256

# Verify the file later.
sha256sum -c /labs/sample.sha256
```

The check prints `OK` when the file is unchanged.

### Example B: observe the avalanche effect

```bash
printf 'lab1' | sha256sum
printf 'lab2' | sha256sum
```

Compare the two digests. One character changed and most output bits changed. This is the avalanche effect.

### Example C: hash a password safely

```python
# This example needs the argon2-cffi package installed in a lab environment.
from argon2 import PasswordHasher

ph = PasswordHasher()
stored = ph.hash("synthetic-lab-password")
print(stored)
print(ph.verify(stored, "synthetic-lab-password"))
```

The stored value includes a salt and parameters. It is not a plain digest. Never store only `sha256(password)`.

## 8. Output format and interpretation

A digest is usually shown in hexadecimal. A base64 form is also common. The digest does not reveal the input length or content. A matching digest supports integrity but does not prove authenticity. An attacker who can change the file can also change the hash file.

For signatures, the digest is signed with a private key. That adds authenticity. See the HMAC and Certificates cheat sheets.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `sha256sum: No such file` | Wrong path | Check the file name |
| Check says FAILED | File changed | Investigate before replacing hash |
| Digest differs from a guide | Different input bytes | Check line endings and encoding |
| Password check always works | Verification missing | Call verify, not a new hash |
| Hash collision claimed | Mis understanding | Use a modern algorithm |

## 10. Troubleshooting

Confirm the exact bytes. A trailing newline changes the digest. Use `printf` instead of `echo` when you need no newline. Check text encoding and line endings across systems.

If a checksum check fails, compare file sizes and timestamps. Decide whether the change was expected. In forensics, record both digests and explain the difference.

## 11. Security considerations

- Use SHA-256 or SHA-3 for integrity.
- Avoid MD5 and SHA-1 for security decisions.
- Use a unique salt and a slow function for passwords.
- Protect hash files from the same attacker who can change data.
- Use constant-time comparison when checking stored values.
- Never hardcode keys or secrets in scripts.

## 12. Limitations

A hash detects accidental or intentional change only when the reference value is trusted. It does not tell you what changed. It cannot recover the original data. A fast hash is not suitable for passwords. Collisions exist mathematically, though modern functions make them hard to find.

## 13. A repeatable learning workflow

1. Create a synthetic file.
2. Compute its SHA-256 digest.
3. Change one byte and compute again.
4. Compare the two digests.
5. Store a checksum file and verify it.
6. Hash a synthetic password with Argon2id.
7. Verify the correct password and a wrong one.
8. Record which hash fits which job.

## 14. Comparison: hashing and encryption

Hashing is one-way. There is no key to reverse the result. Encryption is two-way. A key converts ciphertext back to plaintext. Use hashing for integrity and password verification. Use encryption when you need to read the data again.

## 15. Key terms

A digest is the output of a hash function. One-way means the input cannot be recovered from the output. A salt is random data added before hashing. A collision is two inputs with one digest. Entropy is a measure of unpredictability.

A work factor controls password hashing cost. Hexadecimal uses base 16. Avalanche means a small input change affects many output bits. Use these terms in a cryptography note.

## 16. Study questions

Question: Why is SHA-256 preferred over MD5? Answer: MD5 has practical collision attacks. SHA-256 remains resistant.

Question: Can you decrypt a hash? Answer: No. A hash is not encryption. You can only guess and compare.

Question: Why salt passwords? Answer: A unique salt prevents identical passwords from sharing a digest and blocks precomputed tables.

Question: Why is a slow hash better for passwords? Answer: It raises the cost of each guess for an attacker.

Question: Does a matching hash prove authenticity? Answer: No. It proves the bytes match the reference. The reference must be trusted.

## 17. Summary

Hashes are fixed-length fingerprints for data. Use SHA-256 or SHA-3 for integrity. Use Argon2id or bcrypt with a salt for passwords. Avoid MD5 and SHA-1 in security contexts. Verify with commands and understand what a match does and does not prove. Keep all examples synthetic and local.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Hashing topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Hashing and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Hashing. It keeps the exercise safe and repeatable.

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

The Hashing material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [NIST FIPS 180-4 (SHA Standard)](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `09-Digital-Forensics/`, `15-References-and-Resources/Cheat-Sheets/HMAC-Cheat-Sheet.md`.
