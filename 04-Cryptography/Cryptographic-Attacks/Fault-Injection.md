---
title: Fault Injection
aliases:
  - Fault Attack
  - Glitch Attack
tags:
  - cryptography
  - cryptanalysis
  - side-channels
  - hardware
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Fault Injection

> [!info]+ Key idea
>
> A fault-injection attack deliberately causes a cryptographic device to make a computational error — by glitching its voltage, clock, or environment — and uses the incorrect output to learn secrets. A single well-placed fault can reveal a key that would resist passive observation.

---

## Definition and Scope

Fault injection is an active physical attack. The attacker disturbs a device so that it computes incorrectly, then compares the faulty result with the correct one or uses the faulty result in a protocol. Unlike passive side channels, fault attacks actively manipulate the target.

Faults can be induced by voltage glitches, clock glitches, electromagnetic pulses, laser beams, temperature changes, or software that exploits hardware features. The attack is an implementation and hardware failure, not an algorithm weakness, though the analysis of faulty outputs is often algebraic. It belongs to the [[Side-Channel-Attacks]] family; the related [[Differential-Fault-Analysis]] develops the algebraic exploitation in detail.

> [!warning]+ Classification
>
> Fault injection requires physical or privileged access to the device. It is central to smart card and embedded security and to the design of tamper-resistant hardware. It is not a remote threat to ordinary servers.

---

## Historical Background

Fault analysis was introduced by Dan Boneh, Richard DeMillo, and Richard Lipton in 1997, who showed that inducing a fault during RSA signing could reveal the factorization of the modulus, breaking the key. Their result demonstrated that a device must not merely compute correctly — it must also fail safely.

In 1997 Eli Biham and Adi Shamir introduced differential fault analysis (DFA), applying fault-based attacks to symmetric ciphers such as DES. Later work extended DFA to AES, showing that a small number of faults could recover an AES key. Practical fault injection against real smart cards was demonstrated in the 2000s and 2010s using glitches and lasers. Research has also shown that faults can be induced through software mechanisms such as exploiting dynamic voltage and frequency scaling, as in the CLKSCREW attack.

---

## Target Algorithms and Protocols

Fault injection targets:

- RSA implementations, especially signing with the Chinese Remainder Theorem (CRT), where one faulty computation can reveal a private factor. See [[RSA-Security]] and [[RSA-Digital-Signatures]].
- Symmetric ciphers such as AES and DES, where faults in late rounds enable differential fault analysis. See [[Differential-Fault-Analysis]].
- Authentication and key-agreement protocols where a faulty output leaks key material or bypasses a check.
- Digital signature and verification hardware where skipping a check accepts invalid signatures. See [[Invalid-Signature-Verification]].
- Devices where fault behaviour can be used to bypass security fuses or boot checks.

It does not break the mathematics of the algorithms; it exploits incorrect computation.

---

## Required Conditions and Attacker Capabilities

- Physical access or a software mechanism to disturb the device's execution.
- Precise timing to inject the fault at the right point in the computation.
- Knowledge of the device and algorithm structure to know where a fault is useful.
- Ability to observe the faulty output, and often the correct output for comparison.
- Sometimes the ability to repeat the attack with many faults.

---

## Fault Injection and Exploitation Flow

The diagram shows the path from a physical disturbance to key recovery.

```mermaid
flowchart TD
    A["Attacker selects injection method"] --> B["Glitch voltage, clock, EM, laser or temperature"]
    B --> C["Device computes with an induced error"]
    C --> D["Faulty output produced or check skipped"]
    D --> E["Compare faulty and correct outputs"]
    E --> F["Apply algebraic or differential analysis"]
    F --> G["Recover key or bypass security check"]
```

The diagram emphasizes that injection is only the first half. The value comes from analyzing how the error differs from correct behaviour, which is the subject of [[Differential-Fault-Analysis]].

---

## Mathematical and Technical Foundation

The mathematical exploitation depends on the algorithm. A classic example is RSA with CRT. The signature modulo a prime $p$ is $S_p = m^d \bmod p$, and modulo $q$ it is $S_q = m^d \bmod q$. A correct signature combines them with CRT. If the computation modulo $p$ is faulty, producing $S_p'$, the resulting signature $S'$ satisfies:

\[ S'^e \equiv m \pmod q \quad \text{but} \quad S'^e \not\equiv m \pmod p \]

Therefore:

\[ \gcd(S'^e - m,\, n) = q \]

if the reverse fault occurred, or $p$ for a fault in $q$. Computing a greatest common divisor reveals a prime factor of $n$, and the private key follows immediately. This is why fault attacks on RSA CRT are so powerful.

For symmetric ciphers, a fault in a late AES round changes a few bytes of the state. By comparing correct and faulty ciphertexts and guessing the last-round key, the attacker solves for the key bytes that map the difference to the observed output difference. This differential fault analysis is developed in [[Differential-Fault-Analysis]].

Fault models matter: attackers distinguish bit flips, byte faults, random faults, and instruction skips. A useful fault must be neither too small nor too destructive. Countermeasures aim to detect faults before the output is released.

---

## Attack Mechanism

- Choose a fault injection method suitable for the device: voltage glitch, clock glitch, EM pulse, laser, or temperature.
- Determine the timing and location that produce a useful fault in the target operation.
- Run the cryptographic operation and inject the fault while capturing the output.
- Obtain both correct and faulty outputs, often by rerunning the operation.
- Analyze the difference algebraically to recover key bits or to bypass a check.
- Repeat with additional faults if needed to recover the full key.

---

## Step-by-Step Conceptual Demonstration

Objective: illustrate CRT fault exploitation on a toy RSA setup, offline with small numbers.

Dependencies: Python 3.11 standard library.

The example uses tiny primes and a toy RSA key, simulates a single faulty CRT signature component, and shows that the gcd reveals a factor. The values are educational and insecure.

```python
from math import gcd

p, q = 61, 53
n = p * q
e = 17
d = pow(e, -1, (p - 1) * (q - 1))
m = 42

sp = pow(m, d, p)
sq = pow(m, d, q)
# CRT combination
q_inv = pow(q, -1, p)
h = ((sp - sq) * q_inv) % p
correct = (sq + q * h) % n

# Fault: corrupt the computation modulo p only.
sp_faulty = (sp + 1) % p
h_faulty = ((sp_faulty - sq) * q_inv) % p
faulty = (sq + q * h_faulty) % n

leak = gcd(pow(faulty, e, n) - m, n)
print("correct:", correct)
print("leaked factor:", leak)
print("matches q:", leak == q)
```

`sp` and `sq` are the CRT components, `correct` is the valid signature, and `faulty` uses a corrupted `sp`. Expected output: a leaked factor equal to 53 (q). This is illustrative and not recorded from a verified run; the tiny modulus is insecure on purpose.

Common errors include using real RSA parameters in a demonstration and forgetting that the fault must affect only one CRT branch. Production limits: real RSA uses large primes and padding; this toy shows only the algebraic idea. A safe environment is an offline venv; never glitch hardware you do not own.

---

## Security Impact

A successful fault attack can recover a full private key from a single or small number of faults, completely breaking confidentiality and authenticity. It can also bypass security checks such as signature verification or secure boot, allowing unauthorized code or invalid data to be accepted. For hardware security modules and smart cards this is a severe threat.

---

## Detection

Fault attacks may be detectable by the abnormal conditions they create: voltage dips, clock irregularities, unusual temperature, or repeated failures. Devices can include sensors for glitches, light, and temperature. At the algorithm level, redundant computations and consistency checks can detect an incorrect result before it is used. Monitoring for repeated failed operations with error patterns is also useful.

---

## Prevention and Mitigation

- Use fault detection: recompute and compare, or verify results before releasing them.
- For RSA CRT, verify the signature by re-encrypting it and comparing with the message before output.
- Use infective countermeasures that randomize output on detected faults rather than signaling the fault.
- Add sensors for voltage, clock, light, and temperature anomalies.
- Use balanced designs where faults do not produce a clean algebraic relationship.
- Use certified tamper-resistant hardware for high-value keys. See [[Insecure-Key-Storage]].

---

## Current Relevance

Fault injection is highly practical against unhardened embedded hardware and smart cards and is a standard part of hardware security evaluation. It is not a remote threat to servers. Modern certified devices include substantial countermeasures, but new fault techniques and software-induced faults continue to appear, making it an active research area.

> [!important]+ Practicality statement
>
> Highly practical against unhardened physical hardware with fault access. Not a remote threat. Not effective against certified devices with redundancy, sensors, and infective countermeasures. The defence is hardware fault detection.

---

## Related Concepts

A member of the [[Side-Channel-Attacks]] family developed algebraically in [[Differential-Fault-Analysis]]. Related to hardware threats in [[Electromagnetic-Analysis]] and [[Power-Analysis]]. Applies to RSA CRT in [[RSA-Security]] and signature checks in [[Invalid-Signature-Verification]].

---

## References

- Boneh, D., DeMillo, R. A., and Lipton, R. J. "On the Importance of Checking Cryptographic Protocols for Faults." *EUROCRYPT '97*, LNCS 1233, Springer, 1997. Accessed 2026-11-24.
- Biham, E. and Shamir, A. "Differential Fault Analysis of Secret Key Cryptosystems." *CRYPTO '97*, LNCS 1294, Springer, 1997. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 140-3: Security Requirements for Cryptographic Modules*. 2019. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf — Accessed 2026-11-24.
- Skorobogatov, S. and Anderson, R. "Fault Induced Alterations to the Security of Cryptographic Devices." *IEEE Workshop on Fault Detection and Tolerance in Cryptography*, 2002. Accessed 2026-11-24.
- Tang, A., Sethumadhavan, S., and Stanziano, J. "CLKSCREW: Exposing the Perils of Security-Oblivious Energy Management." *USENIX Security Symposium*, 2017. Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 14. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
