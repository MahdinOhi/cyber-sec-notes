---
title: ECC Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, ecc, elliptic-curve, cryptography, signatures]
url: https://csrc.nist.gov/pubs/sp/800/186/final
related_modules: ["04-Cryptography", "11-Identity-and-Access-Management"]
---

# ECC Cheat Sheet

> [!info]+ Key idea
>
> Elliptic curve cryptography gives strong security with smaller keys than RSA. It is used for signatures and key agreement. Choose a named curve from a trusted standard.

## 1. Topic and purpose

Elliptic curve cryptography, shortened to ECC, uses the mathematics of points on a curve over a finite field. The security relies on the difficulty of finding a scalar when only the starting point and result are known. This is the elliptic curve discrete logarithm problem.

ECC gives similar strength to RSA with much shorter keys. A 256-bit elliptic curve key is roughly comparable to a 3072-bit RSA key. Smaller keys mean faster operations and smaller certificates.

ECC supports two main uses. ECDSA produces digital signatures. ECDH agrees on a shared secret. Edwards curve variants such as Ed25519 and X25519 are also widely used.

## 2. Background

ECC was proposed in the 1980s and became common in the 2000s. Standard bodies define curves with specific parameters. NIST defines P-256, P-384, and P-521. Other standards define Curve25519 and Ed25519.

Curve choice matters. Do not invent your own curve. Use a named curve that has been reviewed. Some older curves have weaker properties. Check current guidance before selecting one.

> [!important]+ Use libraries
>
> Implement ECC with a maintained library. Custom curve arithmetic is easy to get wrong in ways that leak keys.

## 3. Prerequisites

- OpenSSL and Python 3.
- The `cryptography` package for lab examples.
- Basic public key concepts. See the RSA cheat sheet and `04-Cryptography/`.

## 4. Curve summary

| Curve | Key size | Typical use |
|---|---|---|
| P-256 | 256 bits | Signatures, key agreement |
| P-384 | 384 bits | Higher security signatures |
| P-521 | 521 bits | High security use |
| Ed25519 | 256 bits | Fast signatures |
| X25519 | 256 bits | Key agreement |

## 5. Syntax and commands

```bash
# Generate a synthetic P-256 private key in the lab.
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out /labs/ec-private.pem

# Extract the public key.
openssl pkey -in /labs/ec-private.pem -pubout -out /labs/ec-public.pem

# Show the key details and curve name.
openssl pkey -in /labs/ec-private.pem -text -noout
```

```bash
# Sign a synthetic file with ECDSA and SHA-256.
openssl dgst -sha256 -sign /labs/ec-private.pem -out /labs/ec.sig /labs/msg.txt

# Verify with the public key.
openssl dgst -sha256 -verify /labs/ec-public.pem -signature /labs/ec.sig /labs/msg.txt
```

```python
# Sign and verify with Ed25519 using the cryptography package.
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

private_key = Ed25519PrivateKey.generate()
public_key = private_key.public_key()
message = b"synthetic message"
signature = private_key.sign(message)
public_key.verify(signature, message)
print("signature verified")
```

Command flags depend on the OpenSSL version. Check `openssl genpkey -help` for your installation. Treat unchecked flags as `UNVERIFIED`.

## 6. Parameters explained

A curve name selects public domain parameters. Both parties must use the same curve. A private key is a random scalar. A public key is a point calculated from the scalar and a generator point.

ECDSA produces a signature with two values. It requires a random nonce per signature. Reusing that nonce can reveal the private key. Libraries handle this correctly. Never implement ECDSA nonce generation yourself.

Ed25519 uses a deterministic nonce derived from the key and message. This removes the nonce reuse risk. X25519 is designed for key agreement, not signing.

ECDH produces a shared secret from one party's private key and the other's public key. The raw shared value should be passed through a key derivation function before use.

## 7. Practical examples in an authorized lab

### Example A: generate a lab key pair

1. Generate a P-256 private key.
2. Extract the public key.
3. Print the curve name and key size.
4. Restrict permissions on the private key file.

### Example B: sign and verify

1. Create a synthetic message file.
2. Sign it with ECDSA and SHA-256.
3. Verify with the public key.
4. Change one byte in the message and confirm failure.

### Example C: compare key sizes

Generate an RSA 3072-bit key and a P-256 key. Compare the file sizes and generation time. This shows why ECC is attractive for constrained devices.

## 8. Output format and interpretation

A PEM private key for EC begins with `BEGIN PRIVATE KEY` or `BEGIN EC PRIVATE KEY`. The text view lists the curve name and the public point. A signature is binary and can be encoded in base64.

OpenSSL prints `Verified OK` on success. A verification failure indicates a changed file, wrong key, or wrong hash. Check each in turn.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Unknown curve name | Typo or old OpenSSL | List supported curves |
| Verify fails | Wrong key or changed message | Recheck both |
| Signature length wrong | Different curve expected | Use matching curve |
| Algorithm not supported | Old library version | Upgrade in the lab |
| Key generated on wrong curve | Parameter typo | Regenerate correctly |

## 10. Troubleshooting

Start by printing the key details. Confirm the curve. Confirm the hash algorithm matches between signing and verification. If a library fails, check the expected signature encoding. Some systems use DER, others use a raw pair of values.

For key agreement, confirm both sides use the same curve and derive the same key. Compare a synthetic shared value in the lab only.

## 11. Security considerations

- Use named standard curves.
- Prefer Ed25519 for new signatures where supported.
- Never reuse an ECDSA nonce.
- Pass ECDH output through a KDF.
- Protect private keys with passphrases or hardware.
- Do not reuse a signing key for key agreement.

## 12. Limitations

ECC depends on correct curve choice and implementation. Some curves have questionable parameters. Quantum computers would break current elliptic curve assumptions. Post-quantum algorithms are being standardised for long-term use. ECC does not solve revocation or identity by itself.

## 13. A repeatable learning workflow

1. Generate a P-256 lab key pair.
2. Print and record the curve name.
3. Sign and verify a synthetic file.
4. Tamper and confirm failure.
5. Generate an Ed25519 key and repeat.
6. Compare key sizes with RSA.
7. Delete all keys and signatures.

## 14. Comparison: ECC and RSA

Both are asymmetric. ECC gives similar strength with smaller keys and faster operations. RSA is simpler and widely supported in legacy systems. ECC needs careful curve choice and library quality. TLS and modern protocols favour elliptic curves for key agreement.

## 15. Key terms

A curve is a mathematical set of points. A scalar is a private number. A point is a public value on the curve. A generator is a fixed starting point. A nonce is a value used once per signature.

ECDSA is an elliptic curve signature scheme. ECDH is an elliptic curve key agreement scheme. Domain parameters are public curve constants. Use these terms in a cryptography note.

## 16. Study questions

Question: Why are ECC keys smaller? Answer: The underlying problem is harder per bit than factoring.

Question: What is the ECDSA nonce risk? Answer: Reusing a nonce can reveal the private key. Libraries avoid this.

Question: Is Ed25519 a NIST curve? Answer: No. It is a different standard curve widely used in modern systems.

Question: Can ECDH output be used directly as a key? Answer: No. Pass it through a key derivation function first.

Question: Does ECC resist quantum attacks? Answer: No. Current curves are vulnerable to a large quantum computer.

## 17. Summary

ECC provides strong asymmetric cryptography with compact keys. Use standard curves and trusted libraries. Prefer Ed25519 for signatures where possible. Derive keys from ECDH output. Keep private keys protected and test with synthetic lab data.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The ECC topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to ECC and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise ECC. It keeps the exercise safe and repeatable.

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

The ECC material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [NIST SP 800-186 (Elliptic Curve Cryptography)](https://csrc.nist.gov/pubs/sp/800/186/final) — NIST. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/RSA-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Certificates-Cheat-Sheet.md`.
