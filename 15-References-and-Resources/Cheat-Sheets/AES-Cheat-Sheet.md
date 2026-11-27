---
title: AES Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, aes, symmetric-encryption, cryptography, modes]
url: https://csrc.nist.gov/pubs/fips/197/final
related_modules: ["04-Cryptography", "06-Operating-System-Security"]
---

# AES Cheat Sheet

> [!info]+ Key idea
>
> AES is a symmetric block cipher that encrypts 128-bit blocks with a 128, 192, or 256-bit key. The mode of operation matters as much as the algorithm. Prefer an authenticated mode such as GCM.

## 1. Topic and purpose

Advanced Encryption Standard, shortened to AES, is defined in FIPS 197. It replaced the older Data Encryption Standard. AES is a block cipher. It transforms one 128-bit block of plaintext into one block of ciphertext under a key.

A block cipher alone cannot safely encrypt arbitrary messages. A mode of operation describes how to process many blocks. Some modes only provide confidentiality. Others also provide integrity. Modern designs should use an authenticated mode.

This cheat sheet explains the key sizes, the common modes, and safe usage. Commands use synthetic data in a local lab.

## 2. Background

NIST selected the Rijndael algorithm in 2001 as AES. It supports key sizes of 128, 192, and 256 bits. All variants use 128-bit blocks. The cipher applies a series of substitution and permutation rounds. The number of rounds depends on key size.

AES is fast in both software and hardware. Many processors include dedicated AES instructions. This is why it is used in disk encryption, TLS, and storage systems.

> [!warning]+ Mode matters
>
> ECB mode leaks patterns. CBC needs a fresh random IV and has padding pitfalls. Use GCM where possible.

## 3. Prerequisites

- OpenSSL and Python 3.
- The `cryptography` package in a lab virtual environment.
- Basic bitwise and hexadecimal knowledge. See `04-Cryptography/`.

## 4. Key sizes and modes

| Variant | Key size | Rounds |
|---|---|---|
| AES-128 | 128 bits | 10 |
| AES-192 | 192 bits | 12 |
| AES-256 | 256 bits | 14 |

| Mode | Integrity | Notes |
|---|---|---|
| ECB | No | Never use for messages |
| CBC | No | Random IV, padding oracle risk |
| CTR | No | Turns cipher into stream, nonce reuse is fatal |
| GCM | Yes | Authenticated encryption, preferred |
| XTS | No | Designed for disk encryption |

## 5. Syntax and commands

```bash
# Encrypt a synthetic file with AES-256-CBC using a key and IV in hex.
printf 'synthetic secret content' > /labs/plain.txt
openssl enc -aes-256-cbc -e -in /labs/plain.txt -out /labs/cipher.bin \
  -K 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff \
  -iv 000102030405060708090a0b0c0d0e0f

# Decrypt it again.
openssl enc -aes-256-cbc -d -in /labs/cipher.bin -out /labs/decrypted.txt \
  -K 00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff \
  -iv 000102030405060708090a0b0c0d0e0f
```

```python
# Authenticated encryption with AES-GCM using the cryptography package.
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

key = AESGCM.generate_key(bit_length=256)
aes = AESGCM(key)
nonce = os.urandom(12)  # Never reuse a nonce with the same key.
data = b"synthetic secret content"
ciphertext = aes.encrypt(nonce, data, None)
plaintext = aes.decrypt(nonce, ciphertext, None)
print(plaintext)
```

The `-K` and `-iv` flags take hexadecimal values. The CBC example is for learning only. In production derive a key from a password with a KDF and use a random IV. The GCM example also authenticates the data. A wrong key or changed ciphertext causes decryption to fail.

> [!note]+ Tool limitation
>
> The `openssl enc` command line does not support AEAD modes such as GCM in many versions. Use a library for authenticated encryption. Treat any `openssl enc -aes-256-gcm` syntax as `UNVERIFIED`.

## 6. Parameters explained

A key is secret data that controls the cipher. An IV is an initialisation value used once per message in CBC. A nonce is a number used once in GCM and CTR. Reusing a nonce with the same key can reveal plaintext or allow forgery.

Padding fills the last block when the message length is not a multiple of 16 bytes. PKCS#7 padding is common. A padding oracle arises when a system reveals whether padding was valid. That can let an attacker decrypt data.

GCM produces an authentication tag. The receiver checks the tag after decryption. A mismatch means the data changed or the key is wrong.

## 7. Practical examples in an authorized lab

### Example A: observe ECB patterns

```python
# ECB leaks repeated blocks. This is a lab demonstration only.
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b"0123456789abcdef" * 2
cipher = Cipher(algorithms.AES(key), modes.ECB())
enc = cipher.encryptor()
block = b"A" * 16
first = enc.update(block)
second = enc.update(block)
print(first.hex(), second.hex(), first == second)
```

The two outputs are identical. That shows why ECB is unsafe for messages.

### Example B: use a random IV in CBC

Generate a fresh IV for every message with `os.urandom(16)`. Store the IV beside the ciphertext. It does not need to be secret.

### Example C: test authentication

1. Encrypt a synthetic message with AES-GCM.
2. Change one byte in the ciphertext.
3. Attempt decryption and record the error.
4. Confirm the tampered data is not returned.

## 8. Output format and interpretation

Ciphertext is binary. Store it in a file or encode it with base64 for text channels. Never treat ciphertext as text unless it has been encoded.

A GCM tag is commonly 16 bytes. Libraries often append it to the ciphertext. Check your library's layout before you parse stored data.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Wrong key length | Key is not 16, 24, or 32 bytes | Use a correct key size |
| Decryption produces garbage | Wrong key, IV, or mode | Check all parameters |
| GCM authentication fails | Data changed or nonce reused | Use fresh nonce and preserve bytes |
| Cannot decrypt with `openssl enc` GCM | Mode unsupported on CLI | Use a library |
| Padding error repeated | Possible oracle in app | Return generic errors |

## 10. Troubleshooting

Confirm key and IV lengths in bytes. Confirm the same mode on both sides. Check whether the library appends a tag. Compare hex dumps of input bytes.

For failures after transfer, check base64 decoding and line endings. Binary data is easily changed by text editors.

## 11. Security considerations

- Use AES-256 or AES-128 with a strong key.
- Prefer GCM or another authenticated mode.
- Never reuse a nonce with the same key.
- Never use ECB for messages.
- Do not implement AES from scratch for production.
- Keep keys in a secret store.

## 12. Limitations

AES is symmetric. Both parties need the same key. Key distribution is a separate problem. AES does not provide key exchange or identity. It also does not decide when to encrypt. Protocol design is still required.

## 13. A repeatable learning workflow

1. Create a synthetic plaintext file.
2. Encrypt with CBC and decrypt it again.
3. Show the ECB pattern problem.
4. Encrypt with AES-GCM in Python.
5. Tamper with the ciphertext and observe failure.
6. Record key sizes, IV sizes, and tag size.
7. Delete all keys and ciphertext files.

## 14. Comparison: CBC and GCM

CBC provides confidentiality only. It requires careful padding handling and a random IV. GCM provides confidentiality and integrity. It uses a nonce and produces an authentication tag. GCM is faster on hardware with AES instructions. Prefer GCM for new designs.

## 15. Key terms

A block cipher encrypts fixed-size blocks. A mode describes how to process many blocks. An IV initialises the first block. A nonce must be unique per message. A tag proves authenticity.

Padding fills a final block. An oracle leaks information through error behaviour. Authenticated encryption provides confidentiality and integrity together. Use these terms in a cryptography note.

## 16. Study questions

Question: Why is ECB unsafe? Answer: Identical plaintext blocks produce identical ciphertext blocks. Patterns leak.

Question: What does GCM add over CBC? Answer: An authentication tag that detects changes.

Question: Why must a nonce be unique? Answer: Reuse can expose plaintext relationships and break authentication.

Question: Is the IV secret? Answer: No. It must be random or unique but can be stored with the ciphertext.

Question: Where should keys live? Answer: In a secret store or key management system, not in code.

## 17. Summary

AES is a strong cipher when used correctly. Choose an authenticated mode such as GCM. Use unique nonces and strong keys. Avoid ECB and be careful with CBC padding. Use libraries rather than custom code. Test ideas with synthetic data in a local lab.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The AES topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to AES and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise AES. It keeps the exercise safe and repeatable.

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

The AES material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## References

- [NIST FIPS 197 (AES)](https://csrc.nist.gov/pubs/fips/197/final) — NIST. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/Key-Derivation-Cheat-Sheet.md`.
