---
title: Power Analysis
aliases:
  - Power Side-Channel Attack
  - Simple Power Analysis
  - Differential Power Analysis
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

# Power Analysis

> [!info]+ Key idea
>
> Power analysis recovers secrets by measuring the electrical power a device consumes while it performs cryptography. Because a processor's power use depends on the data it processes, statistical analysis of power traces can reveal keys — especially in smart cards and embedded devices.

---

## Definition and Scope

Power analysis is a physical side-channel attack that exploits the relationship between a device's power consumption and the data it processes. Complementary metal-oxide-semiconductor (CMOS) circuits consume power when transistors switch, and the number of bits that change depends on the values being handled. This creates a measurable correlation between power and secrets.

Two main forms exist: simple power analysis (SPA), which reads secrets from a single trace by recognizing patterns such as branch behaviour, and differential power analysis (DPA), which uses statistical correlation across many traces to extract keys even when individual traces are noisy. Correlation power analysis (CPA) is a refined DPA using a precise leakage model.

Power analysis is an implementation and hardware failure, not an algorithm weakness. It belongs to the [[Side-Channel-Attacks]] family.

> [!warning]+ Classification
>
> Power analysis usually requires physical access or close proximity to the device and specialized equipment. It is central to smart card, embedded, and hardware security module (HSM) security, and less relevant to ordinary servers unless an attacker has hardware-level access.

---

## Historical Background

Simple power analysis was described in the 1990s, notably by Quisquater and Samyde. In 1999 Kocher, Jaffe, and Jun published differential power analysis, a major breakthrough because it recovered keys from noisy traces without needing a detailed understanding of every instruction. DPA turned power analysis from a laboratory curiosity into a practical threat to smart cards.

The field subsequently developed correlation power analysis with Hamming-weight and Hamming-distance leakage models, higher-order attacks against masked implementations, and sophisticated countermeasures. Evaluation standards such as the Common Criteria and FIPS 140-3 include side-channel testing requirements for cryptographic modules. See `12-Security-Standards-and-Frameworks/`.

---

## Target Algorithms and Protocols

Power analysis targets:

- Smart cards, secure elements, and embedded microcontrollers running AES, DES, RSA, or ECC.
- Hardware security modules and trusted platform modules.
- IoT devices and any hardware that processes keys with data-dependent power.
- Algorithms whose implementations have identifiable power patterns: modular exponentiation, scalar multiplication, and S-box lookups.

It does not break the mathematics of these algorithms. Constant-time and masked hardware implementations are much harder, though not impossible, to attack.

---

## Required Conditions and Attacker Capabilities

- Physical or near-physical access to the device and its power supply.
- Equipment such as an oscilloscope and a current probe, or a specialized side-channel evaluation board.
- Ability to trigger many cryptographic operations with known or chosen inputs.
- Many traces, often thousands to millions, depending on noise and countermeasures.
- A leakage model, such as Hamming weight of an intermediate value.

---

## The Power Analysis Attack Flow

The diagram below shows how a correlation power analysis recovers a key.

```mermaid
flowchart TD
    A["Attacker chooses many inputs"] --> B["Device performs crypto operation"]
    B --> C["Measure power trace for each input"]
    C --> D["Pick an intermediate value depending on a small key guess"]
    D --> E["Predict leakage from Hamming weight model"]
    E --> F["Correlate predicted leakage with measured traces"]
    F --> G{"Correlation peak found?"}
    G -->|Yes| H["Accept key guess for that portion"]
    G -->|No| I["Try next key guess"]
    I --> D
    H --> J["Repeat for all key portions"]
    J --> K["Reconstruct full key and verify"]
```

The flow shows that power analysis is a search over small key portions. The attacker never guesses the whole key at once; instead, each subkey is found by the strength of a statistical correlation, then assembled.

---

## Mathematical and Technical Foundation

CMOS power consumption is related to the number of transistor transitions. A common model is the Hamming-weight model, where power is proportional to the number of 1 bits in a processed value:

\[ P \approx \alpha \cdot \text{HW}(v) + \beta + N \]

where $\text{HW}(v)$ is the Hamming weight of an intermediate value $v$, $\alpha$ and $\beta$ are constants, and $N$ is noise. The Hamming-distance model instead uses the number of bit transitions between successive values.

In correlation power analysis the attacker guesses a subkey $k$, computes the predicted intermediate value $v_i = f(\text{input}_i, k)$ for each trace, predicts leakage $x_i = \text{HW}(v_i)$, and computes the Pearson correlation with measured power $y_i$:

\[ \rho_k = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_i (x_i - \bar{x})^2}\ \sqrt{\sum_i (y_i - \bar{y})^2}} \]

The correct key guess produces the largest $|\rho_k|$ because its predicted leakage matches the real power behaviour. Wrong guesses produce correlations near zero.

For AES, a common target is the output of the first S-box:

\[ v = S(P_i \oplus K_i) \]

where $P_i$ is a known plaintext byte and $K_i$ is one key byte. Guessing all 256 values of $K_i$ and correlating $\text{HW}(v)$ with the traces reveals $K_i$ one byte at a time. See [[AES-SubBytes]].

> [!note]+ Leakage model note
>
> The Hamming-weight model is an approximation. Real devices have switching noise, parasitic capacitance, and algorithmic noise. Attackers often try several models and use the one giving the strongest correlation.

---

## Attack Mechanism

- Gain physical access and capture power traces while the device encrypts known inputs.
- Align the traces so that the same operation occurs at the same time offset.
- Choose a target intermediate value that depends on a small part of the key.
- For each candidate subkey, compute predicted leakage and correlate with measured traces.
- Select the subkey with the highest correlation.
- Repeat for all subkeys, reconstruct the key, and verify with a known test vector.

Simple power analysis follows a similar path but reads patterns directly from one or a few traces, for example distinguishing RSA multiplication steps that reveal exponent bits.

---

## Step-by-Step Conceptual Demonstration

Objective: simulate correlation power analysis on a synthetic AES-like S-box intermediate, offline.

Dependencies: Python 3.11 standard library.

The example generates synthetic power traces whose value depends on the Hamming weight of an S-box output with a secret key byte, then recovers the key by correlation. No hardware is touched.

```python
import random

SBOX = [((i * 3 + 7) % 256) for i in range(256)]  # toy bijection over all 256 byte values

def hw(x):
    return bin(x).count("1")

secret_key = 0x2A
traces = []
for _ in range(3000):
    plaintext = random.randrange(256)
    power = hw(SBOX[plaintext ^ secret_key]) + random.gauss(0, 1.0)
    traces.append((plaintext, power))

def correlation(k):
    xs = [hw(SBOX[p ^ k]) for p, _ in traces]
    ys = [y for _, y in traces]
    mx, my = sum(xs)/len(xs), sum(ys)/len(ys)
    num = sum((x-mx)*(y-my) for x, y in zip(xs, ys))
    den = (sum((x-mx)**2 for x in xs) * sum((y-my)**2 for y in ys)) ** 0.5
    return abs(num)/den if den else 0

best = max(range(256), key=correlation)
print("recovered key byte:", hex(best), "correlation:", round(correlation(best), 3))
```

`SBOX` is a toy bijective byte substitution covering all 256 values (not the real AES S-box), `hw` is the leakage model, `traces` simulates noisy power, and the correlation search recovers the key byte. Expected output: recovered key byte 0x2a with the highest correlation. This is illustrative and not recorded from a verified run.

Common errors include using the wrong leakage model and insufficient trace alignment. Production limits: this is synthetic, not a real capture; real attacks need equipment and signal processing. A safe environment is an offline venv; never probe hardware you do not own.

---

## Security Impact

A successful power analysis recovers secret keys and breaks all protection the key provides. For smart cards and HSMs this can expose signing keys, credentials, and payment secrets. Because the attack targets physical implementations, it undermines trust in hardware security assumptions.

---

## Detection

Power attacks are difficult to detect electronically because the attacker often only observes. Defensive measures include tamper detection, power-supply monitoring, anomaly detection in device behaviour, and physical security controls. The main approach is evaluation: test devices under controlled conditions to measure how much information leaks, using standards such as FIPS 140-3 and Common Criteria methodologies.

---

## Prevention and Mitigation

- Use masking to split secrets into random shares so single-point leakage reveals nothing.
- Use hiding techniques such as constant-power logic, noise generation, and random delays.
- Use balanced algorithms with uniform instruction sequences and no secret-dependent branches.
- Use hardware with certified side-channel resistance for sensitive applications.
- Limit the number of operations performed with the same key and use fresh keys where possible.
- Store keys in secure elements designed to resist physical attacks. See [[Insecure-Key-Storage]].

---

## Current Relevance

Power analysis is highly practical against unhardened smart cards, embedded devices, and IoT hardware. It is a mandatory consideration in certified cryptographic modules. It is not a threat to ordinary server software where the attacker lacks physical access, but it remains a core concern for hardware security and for any device holding long-lived keys.

> [!important]+ Practicality statement
>
> Highly practical against unhardened hardware with physical access. Not practical remotely and much harder against certified, masked, constant-power implementations. The defence is hardware-level countermeasures.

---

## Related Concepts

A member of the [[Side-Channel-Attacks]] family with [[Electromagnetic-Analysis]] and [[Timing-Attacks]]. Closely related to [[Differential-Fault-Analysis]] in hardware attack methodology. Targets AES intermediates in [[AES-SubBytes]]. Defended by secure hardware design in Module 7.

---

## References

- Kocher, P. C., Jaffe, J., and Jun, B. "Differential Power Analysis." *CRYPTO '99*, LNCS 1666, Springer, 1999. Accessed 2026-11-24.
- Quisquater, J.-J. and Samyde, D. "Electromagnetic Analysis (EMA): Measures and Countermeasures for Smart Cards." *E-smart 2001*, LNCS 2140, Springer, 2001. Accessed 2026-11-24.
- Brier, E., Clavier, C., and Olivier, F. "Correlation Power Analysis with a Leakage Model." *CHES 2004*, LNCS 3156, Springer, 2004. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 140-3: Security Requirements for Cryptographic Modules*. 2019. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
- Mangard, S., Oswald, E., and Popp, T. *Power Analysis Attacks: Revealing the Secrets of Smart Cards*. Springer, 2007. Accessed 2026-11-24.
