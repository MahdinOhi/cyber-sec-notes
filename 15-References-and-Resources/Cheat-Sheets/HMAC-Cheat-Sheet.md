---
title: HMAC Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, hmac, cryptography, integrity, authentication]
url: https://www.rfc-editor.org/rfc/rfc2104
related_modules: ["04-Cryptography", "07-Web-Security", "11-Identity-and-Access-Management"]
---

# HMAC Cheat Sheet

> [!info]+ Key idea
>
> HMAC is a keyed hash that proves both integrity and origin authenticity. Both sides share a secret key. Use a strong key and compare results in constant time.

## 1. Topic and purpose

A plain hash detects change but does not prove who made the data. An attacker who can change data can also recompute the hash. HMAC, short for Hash-based Message Authentication Code, adds a secret key. Only a party with the key can produce a valid code.

HMAC is used in API request signing, webhook verification, token systems, and protocol messages. It is defined in RFC 2104 and FIPS 198-1. HMAC works with different hash functions. HMAC-SHA256 is a common choice.

This cheat sheet explains the construction and shows safe verification. Examples use synthetic keys and local commands.

## 2. Background

Early designs appended a key to a message before hashing. That approach had weaknesses, including length extension attacks. HMAC was designed with a fixed structure that avoids those issues. It pads the key and uses two inner and outer hash operations.

The formula is often written as H(K xor opad, H(K xor ipad, message)). You do not need to implement it. Use a trusted library. Understanding the structure helps you see why the key matters.

> [!important]+ Key handling
>
> The shared secret must be random and protected. A short or reused key weakens the whole scheme.

## 3. Prerequisites

- OpenSSL or Python 3.
- Basic hashing knowledge. See the Hashing cheat sheet and `04-Cryptography/`.
- A synthetic key generated for the lab.

## 4. Algorithm summary

| Variant | Output length | Notes |
|---|---|---|
| HMAC-MD5 | 128 bits | Avoid for new systems |
| HMAC-SHA1 | 160 bits | Legacy use only |
| HMAC-SHA256 | 256 bits | Recommended default |
| HMAC-SHA512 | 512 bits | Strong alternative |
| HMAC-SHA3-256 | 256 bits | Alternative design |

## 5. Syntax and commands

```bash
# Compute an HMAC-SHA256 with OpenSSL and a lab key.
printf 'synthetic message' | openssl dgst -sha256 -hmac 'SYNTHETIC_LAB_KEY'

# Show the digest in hexadecimal form.
printf 'synthetic message' | openssl dgst -sha256 -hmac 'SYNTHETIC_LAB_KEY' -hex
```

```python
# Compute and verify an HMAC in Python.
import hmac
import hashlib

key = b"SYNTHETIC_LAB_KEY"
message = b"synthetic message"

tag = hmac.new(key, message, hashlib.sha256).hexdigest()
print(tag)

# Constant-time comparison prevents timing leaks.
expected = bytes.fromhex(tag)
actual = hmac.new(key, message, hashlib.sha256).digest()
print(hmac.compare_digest(expected, actual))
```

The `-hmac` flag supplies the key to OpenSSL. The `-sha256` flag selects the hash. In Python, `hmac.new` builds the code. `hmac.compare_digest` compares values without leaking timing information.

## 6. Parameters explained

The key should be at least as long as the hash block size for best strength. A random 32-byte key is a good default for HMAC-SHA256. Store it in a secret manager or environment variable. Never commit it to a repository.

The message is the exact bytes being protected. A change in whitespace or encoding changes the tag. Sign the canonical byte sequence, not a re-serialised copy.

A timestamp and nonce can be included to prevent replay. The receiver checks the timestamp window and tracks seen nonces. Without this, a valid signed message can be sent again.

## 7. Practical examples in an authorized lab

### Example A: create a synthetic tag

```bash
printf 'order=lab-1&amount=10' | openssl dgst -sha256 -hmac 'LAB_SECRET'
```

Store the tag beside the synthetic message in your lab notes.

### Example B: verify the tag

1. Recompute the tag from the received bytes.
2. Compare with the supplied tag using a constant-time function.
3. Accept only when both values match exactly.
4. Reject a message where one byte changed.

### Example C: add replay protection

1. Include a timestamp and a random nonce in the message.
2. Reject timestamps outside a small window.
3. Store seen nonces for the length of the window.
4. Replay the same message and confirm rejection.

## 8. Output format and interpretation

An HMAC is a fixed-length value shown in hexadecimal or base64. It looks like a hash. The difference is that a key was used. A valid tag proves that a holder of the key signed those exact bytes.

A failed comparison means either the message changed or the key is wrong. Do not reveal which. Return a generic error to the caller. Log details on the server only.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Tags never match | Different key or bytes | Check encoding and secret |
| Tag matches in one language only | Hex versus base64 format | Normalise before compare |
| Comparison leaks timing | Used plain equality | Use constant-time compare |
| Key appears in repository | Hardcoded secret | Move to environment variable |
| Replay accepted | No nonce or timestamp | Add replay controls |

## 10. Troubleshooting

Compare the exact input bytes. Print lengths and encodings in the lab. A trailing newline is a frequent cause of mismatch. Confirm both sides use the same hash algorithm and key.

If a webhook signature fails, check which part of the body is signed. Some systems sign the raw body. Others sign a constructed string with a separator. Read the provider documentation.

## 11. Security considerations

- Use a random high-entropy key.
- Use HMAC-SHA256 or stronger.
- Compare in constant time.
- Do not expose the key in logs or URLs.
- Include timestamps and nonces for replay protection.
- Rotate keys with an overlap window.
- Do not reuse one key across unrelated systems.

## 12. Limitations

HMAC gives integrity and authenticity between parties that share a key. It does not provide non-repudiation. Either party could have created the tag. It does not hide the message. Use encryption when confidentiality is required.

## 13. A repeatable learning workflow

1. Generate a synthetic key in the lab.
2. Compute a tag for a synthetic message.
3. Change one byte and recompute.
4. Compare the two tags.
5. Verify with constant-time comparison.
6. Add a timestamp and nonce.
7. Replay the message and confirm rejection.
8. Delete the key and message files.

## 14. Comparison: HMAC and digital signatures

HMAC uses one shared secret. Both sides can create and verify tags. A digital signature uses a private key to sign and a public key to verify. Only the signer can create it. HMAC is faster. Signatures provide non-repudiation. Choose based on the trust model.

## 15. Key terms

A tag is the output of an HMAC. A shared secret is a key known to both parties. Constant-time comparison takes the same time for all inputs. Replay means sending a valid message again. Non-repudiation means the signer cannot deny signing.

A nonce is a number used once. Entropy is unpredictability. Canonical bytes are a single agreed representation. Use these terms in a cryptographic design note.

## 16. Study questions

Question: What does HMAC add to a hash? Answer: A secret key, so only key holders can produce a valid tag.

Question: Why use constant-time comparison? Answer: Plain comparison can leak how many bytes matched through timing.

Question: Does HMAC hide the message? Answer: No. It proves integrity and origin. Use encryption for secrecy.

Question: Why add a nonce? Answer: To stop an attacker from replaying a valid signed message.

Question: Can HMAC provide non-repudiation? Answer: No. Both parties know the key. Use a digital signature.

## 17. Summary

HMAC is a keyed hash for integrity and authenticity. Use HMAC-SHA256 with a random secret. Compute over exact bytes and compare in constant time. Add timestamps and nonces to stop replay. Keep the key out of logs and code. Test each idea in a lab with synthetic values.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The HMAC topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to HMAC and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise HMAC. It keeps the exercise safe and repeatable.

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

The HMAC material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) — IETF. Accessed 2026-11-27.
- [NIST FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) — NIST. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/Hashing-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/JWT-Validation-Cheat-Sheet.md`.
