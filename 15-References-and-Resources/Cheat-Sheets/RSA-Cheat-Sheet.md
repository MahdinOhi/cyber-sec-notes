---
title: RSA Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, rsa, asymmetric-cryptography, cryptography, keys]
url: https://www.rfc-editor.org/rfc/rfc8017
related_modules: ["04-Cryptography", "11-Identity-and-Access-Management", "15-References-and-Resources"]
---

# RSA Cheat Sheet

> [!info]+ Key idea
>
> RSA is a public key algorithm used for signatures and key transport. A private key signs or decrypts. A public key verifies or encrypts. Use modern padding such as OAEP and PSS.

## 1. Topic and purpose

RSA is an asymmetric algorithm. It uses two related keys. The public key can be shared. The private key must stay secret. This design solves key distribution and enables digital signatures.

RSA is defined for encryption and signatures in RFC 8017, also called PKCS#1. Modern systems use OAEP for encryption and PSS for signatures. Older padding called PKCS#1 v1.5 has known pitfalls and should be avoided in new designs.

RSA is no longer recommended for new key exchange. Elliptic curve methods offer similar security with smaller keys. RSA remains common in certificates and legacy systems.

## 2. Background

RSA was published in 1977. Its security relies on the difficulty of factoring the product of two large primes. Key size determines strength. A 2048-bit key is a common minimum. A 3072-bit key gives a higher margin.

The mathematics involves modular exponentiation. You do not need to implement it. Use a trusted library or OpenSSL. Understanding the key roles is enough for safe use.

> [!warning]+ Padding matters
>
> Raw RSA is unsafe. Always use a defined padding scheme. OAEP for encryption and PSS for signatures are preferred.

## 3. Prerequisites

- OpenSSL and Python 3.
- Basic modular arithmetic and public key concepts. See `04-Cryptography/`.
- A lab directory for synthetic keys.

## 4. Operations summary

| Operation | Key used | Common scheme |
|---|---|---|
| Encrypt | Public key | RSA-OAEP with SHA-256 |
| Decrypt | Private key | RSA-OAEP with SHA-256 |
| Sign | Private key | RSA-PSS with SHA-256 |
| Verify | Public key | RSA-PSS with SHA-256 |
| Key exchange | Not recommended | Prefer ECDHE |

## 5. Syntax and commands

```bash
# Generate a synthetic 2048-bit RSA private key in the lab.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out /labs/rsa-private.pem

# Extract the public key.
openssl pkey -in /labs/rsa-private.pem -pubout -out /labs/rsa-public.pem

# Encrypt a small synthetic message with OAEP and SHA-256.
printf 'synthetic secret' > /labs/msg.txt
openssl pkeyutl -encrypt -pubin -inkey /labs/rsa-public.pem \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 \
  -in /labs/msg.txt -out /labs/msg.enc

# Decrypt it.
openssl pkeyutl -decrypt -inkey /labs/rsa-private.pem \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 \
  -in /labs/msg.enc -out /labs/msg.dec
```

```bash
# Sign a file with PSS and SHA-256.
openssl dgst -sha256 -sign /labs/rsa-private.pem \
  -sigopt rsa_padding_mode:pss -out /labs/msg.sig /labs/msg.txt

# Verify the signature.
openssl dgst -sha256 -verify /labs/rsa-public.pem \
  -sigopt rsa_padding_mode:pss -signature /labs/msg.sig /labs/msg.txt
```

Padding option names depend on the OpenSSL version. Check `openssl pkeyutl -help` and `openssl dgst -help` on your system. Treat unchecked flags as `UNVERIFIED`.

## 6. Parameters explained

The modulus size is the key length in bits. A larger modulus is stronger but slower. The public exponent is usually 65537. It does not need to be secret.

OAEP adds random padding before encryption. The hash used for OAEP should match the security level. PSS adds random salt before signing. Both schemes avoid structural attacks on raw RSA.

RSA can only encrypt a message shorter than the modulus minus padding overhead. For large data, encrypt a random symmetric key instead. This is called hybrid encryption. TLS uses this pattern.

## 7. Practical examples in an authorized lab

### Example A: generate and inspect keys

1. Generate a lab key pair.
2. Print the public key text and note the modulus size.
3. Confirm the private key file is restricted to your user.

### Example B: encrypt and decrypt

1. Encrypt a short synthetic message with OAEP.
2. Decrypt it with the private key.
3. Change one byte in the ciphertext and confirm decryption fails.

### Example C: sign and verify

1. Sign a synthetic file with PSS.
2. Verify with the public key.
3. Change one byte in the file and confirm verification fails.

## 8. Output format and interpretation

A private key file begins with a marker such as `BEGIN PRIVATE KEY`. A public key file begins with `BEGIN PUBLIC KEY`. These are PEM text files encoded in base64.

Ciphertext and signatures are binary. Encode them with base64 when you need text transport. A successful verification prints `Verified OK` in OpenSSL. A failure prints an error and a non-zero status.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `data too large for key size` | Message exceeds limit | Use hybrid encryption |
| Decrypt fails | Wrong padding option or key | Match encryption settings |
| Verify fails | File changed or wrong key | Recheck file and public key |
| Unsupported padding option | Older OpenSSL | Check help output |
| Private key permission error | File mode too open | Restrict permissions |

## 10. Troubleshooting

Confirm key and padding settings match on both sides. Print the key modulus size. Check whether the tool expects PEM or DER. If verification fails, compare file hashes before and after transfer.

For library work, confirm the hash algorithm in both signing and verification. A mismatch gives a failure that looks like tampering.

## 11. Security considerations

- Use at least 2048 bits. Prefer 3072 bits for longer life.
- Use OAEP and PSS, not raw RSA or v1.5 in new systems.
- Protect the private key with a passphrase or hardware module.
- Do not reuse one key for signing and encryption.
- Never share a private key.
- Rotate keys when they may be exposed.

## 12. Limitations

RSA is slow compared with symmetric encryption. It cannot encrypt large messages directly. It does not provide forward secrecy by itself. Key generation is slower than elliptic curve generation. New designs should prefer elliptic curves for signatures and key agreement.

## 13. A repeatable learning workflow

1. Generate a synthetic key pair.
2. Inspect the modulus size.
3. Encrypt and decrypt a short message with OAEP.
4. Sign and verify a file with PSS.
5. Tamper with the file and confirm failure.
6. Try a large file and observe the size limit.
7. Delete all keys and files when done.

## 14. Comparison: RSA and AES

RSA is asymmetric and uses two keys. AES is symmetric and uses one key. RSA is slower and suited to small data or signatures. AES is fast and suited to bulk data. Systems combine them: RSA protects a symmetric key, and AES protects the data.

## 15. Key terms

A private key is kept secret. A public key can be shared. A modulus is the large number at the heart of RSA. Padding adds structure before the mathematical operation. A signature proves origin and integrity.

OAEP is a padding scheme for encryption. PSS is a padding scheme for signatures. Hybrid encryption combines asymmetric and symmetric methods. Use these terms in a cryptography note.

## 16. Study questions

Question: Which key signs a message? Answer: The private key. The public key verifies.

Question: Why not use raw RSA? Answer: It has mathematical structure that attackers can exploit. Padding prevents that.

Question: What is the message size limit? Answer: It depends on key size and padding. Use hybrid encryption for large data.

Question: Why use separate keys for signing and encryption? Answer: It limits the impact of a key being exposed in one context.

Question: Does RSA give forward secrecy? Answer: Not by itself. Key agreement protocols add it.

## 17. Summary

RSA provides signatures and key transport with a key pair. Use OAEP for encryption and PSS for signatures. Choose a strong modulus and protect the private key. Use hybrid encryption for large data. Test with synthetic keys in a lab and check every failure path.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The RSA topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to RSA and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise RSA. It keeps the exercise safe and repeatable.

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

The RSA material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [RFC 8017: PKCS #1](https://www.rfc-editor.org/rfc/rfc8017) — IETF. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/ECC-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Certificates-Cheat-Sheet.md`.
