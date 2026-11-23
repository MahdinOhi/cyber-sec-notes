---
title: Chosen-Ciphertext Vulnerabilities
aliases:
  - CCA Vulnerabilities
  - Decryption Oracle Failures
tags:
  - cryptography
  - cryptanalysis
  - protocols
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chosen-Ciphertext Vulnerabilities

> [!info]+ Key idea
>
> A chosen-ciphertext vulnerability exists whenever a system decrypts attacker-supplied data and reveals enough about the result to be useful. Unauthenticated encryption is malleable, so an attacker can modify ciphertexts predictably and turn the system into a decryption oracle.

---

## Definition and Scope

This note covers the implementation and protocol conditions that make [[Chosen-Ciphertext-Attacks-Crypto|chosen-ciphertext attacks]] possible, as distinct from the attack model itself. The core failure is confidentiality without integrity: the system can decrypt, but it does not verify that the ciphertext is authentic before acting on or revealing the plaintext.

Typical manifestations include unauthenticated CBC mode, distinct error messages for different failure types, deterministic public-key encryption with flawed padding, and APIs that return decrypted data on partially invalid inputs. These are design and coding failures, not weaknesses in the underlying block cipher or RSA algorithm.

> [!warning]+ Classification
>
> Chosen-ciphertext vulnerabilities are protocol and implementation failures. The mathematics of AES or RSA remains intact; the system around it leaks or is malleable. This is why authenticated encryption, not just encryption, is the modern requirement.

---

## Historical Background

The gap between confidentiality and integrity was recognized in the 1990s as researchers formalized chosen-ciphertext security. The practical consequences appeared repeatedly. Bleichenbacher's 1998 attack on PKCS #1 v1.5 RSA encryption used distinct error responses to decrypt ciphertexts. The ROBOT attack in 2017 showed the same class of bug still existed in major TLS implementations. Vaudenay's 2002 padding-oracle attack and the Lucky Thirteen timing attack showed CBC deployments were vulnerable. See [[Bleichenbacher-Attack]], [[ROBOT-Attack]], and [[Padding-Oracle-Attacks]].

These incidents drove the universal recommendation to use authenticated encryption, and TLS 1.3 removed CBC and PKCS #1 v1.5 encryption entirely. See [[TLS-1.3]] and [[RSA-OAEP]].

---

## Target Algorithms and Protocols

Chosen-ciphertext vulnerabilities appear in:

- CBC mode without a MAC, where ciphertext blocks can be modified predictably. See [[CBC]].
- RSA encryption using PKCS #1 v1.5 padding with distinguishable validity errors. See [[RSA-Padding]].
- Any protocol that reveals whether decryption, padding, or authentication failed. See [[Insecure-Error-Handling]].
- Applications that decrypt tokens, cookies, or messages and echo plaintext or errors to the sender.
- Systems that compare MACs with non-constant-time operations, creating a timing oracle. See [[Timing-Safe-Comparison-Failures]].

They do not affect properly deployed AEAD with tag verification before any plaintext use. See [[AEAD]].

---

## Required Conditions and Attacker Capabilities

- A system that accepts attacker-controlled ciphertexts.
- Some observable difference in behaviour depending on the decryption result: an error string, timing, response length, or downstream action.
- Ability to submit many crafted ciphertexts adaptively.
- Knowledge of the encryption scheme and padding format.

---

## Technical Foundation

The enabling property is malleability. In CBC mode:

\[ P_i = D_K(C_i) \oplus C_{i-1} \]

Changing $C_{i-1}$ changes $P_i$ predictably, so an attacker can steer the plaintext toward a desired test value. If the system then reveals anything about whether the result was valid, that is a one-bit oracle.

In RSA with PKCS #1 v1.5, the multiplicative structure of RSA means a forged ciphertext $c' = c \cdot s^e \bmod n$ decrypts to $m' = m \cdot s \bmod n$. The padding check reveals whether $m'$ has the expected form, giving information that can be narrowed iteratively. See [[RSA-Security]].

The general principle is that decryption must be an all-or-nothing operation: either the ciphertext is authentic and the plaintext is released, or it is rejected with a uniform response and no observable timing difference. Verifying a MAC before decryption achieves this; verifying after decryption does not. See [[Authenticated-Encryption]].

---

## Attack Mechanism

- Find an interface that decrypts attacker-supplied ciphertexts and reveals something about the result.
- Determine which observable distinguishes success from failure, including timing.
- Craft modified ciphertexts that test a hypothesis about the plaintext or key.
- Use the oracle's answer to narrow possibilities adaptively.
- Recover plaintext or key material, then decrypt the target.

---

## Step-by-Step Conceptual Demonstration

Objective: show how unauthenticated CBC is malleable, using a local toy XOR construction.

Dependencies: Python 3.11 standard library.

The example shows that flipping a bit in the previous ciphertext block flips the corresponding plaintext bit, with no MAC to detect the change. This is the root of chosen-ciphertext malleability.

```python
def toy_cbc_decrypt(cipher_blocks, key_byte, iv):
    prev = iv
    out = bytearray()
    for block in cipher_blocks:
        dec = bytes(b ^ key_byte for b in block)  # toy block decryption
        out.extend(a ^ b for a, b in zip(dec, prev))
        prev = block
    return bytes(out)

key_byte = 0x00  # toy: identity-like block decryption
iv = bytes([0x10, 0x20, 0x30, 0x40])
c1 = bytes([0x41, 0x42, 0x43, 0x44])
original = toy_cbc_decrypt([c1], key_byte, iv)
modified_c1 = bytes([c1[0] ^ 0x01]) + c1[1:]
modified = toy_cbc_decrypt([modified_c1], key_byte, iv)
print("original plaintext:", original.hex())
print("modified plaintext:", modified.hex())
print("first byte changed:", original[0] != modified[0])
```

`toy_cbc_decrypt` models CBC decryption with an XOR-based block function, and changing one byte of `c1` changes the first plaintext byte. Expected output: the two plaintexts differ only in the first byte. This is illustrative and not recorded from a verified run; a real system with a MAC would reject the modified ciphertext.

Common errors include thinking this toy is secure encryption and forgetting that without a MAC the change goes undetected. Production limits: never use unauthenticated CBC. A safe environment is an offline venv.

---

## Security Impact

Chosen-ciphertext vulnerabilities allow plaintext recovery and, in RSA cases, can enable signature forgery and key compromise. Because such oracles are often legitimate server behaviours, attacks can be remote and repeated, leading to large-scale exposure of sensitive data.

---

## Detection

Detection signals include high rates of malformed ciphertexts, distinguishable error responses, and timing differences between failure paths. Auditing error handling and testing whether different failure types produce different responses or timings are effective proactive checks. Using AEAD removes most of these signals because there is only a tag failure.

---

## Prevention and Mitigation

- Use AEAD for all encryption so authenticity is verified before plaintext is used. See [[AEAD]], [[GCM]], and [[ChaCha20-Poly1305-Implementation]].
- If CBC is unavoidable, use encrypt-then-MAC and verify the MAC before decryption. See [[Authenticated-Encryption]].
- Use RSA-OAEP for encryption and RSA-PSS for signatures. See [[RSA-OAEP]] and [[RSA-PSS]].
- Return uniform errors and make all failure handling constant time. See [[Insecure-Error-Handling]].
- Avoid echoing decrypted data or detailed error reasons to untrusted parties.

---

## Current Relevance

These vulnerabilities are highly practical in legacy systems but are eliminated by correct use of AEAD. TLS 1.3 removed the problematic CBC and RSA encryption modes, which is the clearest evidence that the industry solution is authenticated encryption rather than patching each oracle individually.

> [!important]+ Practicality statement
>
> Highly practical against unauthenticated encryption and distinguishable error handling. Not practical against AEAD with tag verification before use. The defence is authenticated encryption and uniform errors.

---

## Related Concepts

The implementation counterpart to the [[Chosen-Ciphertext-Attacks-Crypto]] model. Includes [[Padding-Oracle-Attacks]], [[Bleichenbacher-Attack]], and [[ROBOT-Attack]]. Rooted in [[CBC]] and [[RSA-Padding]]. Defended by [[AEAD]] and [[Insecure-Error-Handling]].

---

## References

- Bellare, M., Desai, A., Pointcheval, D., and Rogaway, P. "Relations Among Notions of Security for Public-Key Encryption Schemes." *CRYPTO '98*, LNCS 1462, Springer, 1998. Accessed 2026-11-24.
- Bleichenbacher, D. "Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1." *CRYPTO '98*, LNCS 1462, Springer, 1998. Accessed 2026-11-24.
- Vaudenay, S. "Security Flaws Induced by CBC Padding." *EUROCRYPT 2002*, LNCS 2332, Springer, 2002. Accessed 2026-11-24.
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*, RFC 8446. IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446 — Accessed 2026-11-24.
- Moriarty, K. et al. *PKCS #1: RSA Cryptography Specifications Version 2.2*, RFC 8017. IETF, 2016. https://www.rfc-editor.org/rfc/rfc8017 — Accessed 2026-11-24.
- Black, J. and Urtubia, H. "Side-Channel Attacks on Symmetric Encryption Schemes: The Case for Authenticated Encryption." *USENIX Security Symposium*, 2002. Accessed 2026-11-24.
