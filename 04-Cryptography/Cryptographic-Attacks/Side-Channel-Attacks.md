---
title: Side-Channel Attacks
aliases:
  - Side Channel Cryptanalysis
  - Physical Cryptanalysis
tags:
  - cryptography
  - cryptanalysis
  - side-channels
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Side-Channel Attacks

> [!info]+ Key idea
>
> A side-channel attack recovers secrets from physical or observable effects of a cryptographic implementation — time, power use, electromagnetic radiation, cache behaviour, or error messages — rather than from flaws in the algorithm's mathematics. A perfectly secure algorithm can be completely broken by a leaky implementation.

---

## Definition and Scope

A side-channel attack exploits information leaked by the physical execution of a cryptographic operation. The attacker does not attack the equations; they measure something correlated with secret data, such as how long an operation takes or how much power a chip draws.

This is the most important category of practical cryptanalysis today. The algorithm may be mathematically unbreakable, but if its implementation reveals the key through timing or power, the system fails completely. Side-channel attacks are therefore implementation failures, not mathematical breaks of the algorithm.

The field divides into several families, each with a dedicated note:

- Timing attacks measure how long operations take. See [[Timing-Attacks]].
- Cache attacks observe how a process uses the CPU cache. See [[Cache-Attacks]].
- Power analysis measures electrical power consumption. See [[Power-Analysis]].
- Electromagnetic analysis measures radiated signals. See [[Electromagnetic-Analysis]].
- Fault injection induces errors and studies the result. See [[Fault-Injection]] and [[Differential-Fault-Analysis]].

> [!warning]+ Classification
>
> Side-channel attacks target implementations and hardware. They are distinct from mathematical attacks like [[Differential-Cryptanalysis]] and from protocol failures like [[Padding-Oracle-Attacks]], though the boundaries can blur: a padding oracle is often realized through a timing side channel.

---

## Historical Background

The modern era of side-channel cryptanalysis began with Paul Kocher's 1996 paper on timing attacks, which showed that the time taken by RSA and Diffie-Hellman computations could reveal secret exponents. Kocher, Joshua Jaffe, and Benjamin Jun introduced differential power analysis in 1999, demonstrating that simple statistical methods on power traces could recover keys from smart cards. A simple power analysis variant had been described earlier.

Cache attacks emerged as a serious threat on shared hardware. Osvik, Shamir, and Tromer's 2006 work on AES cache attacks, followed by the FLUSH+RELOAD technique of Yarom and Falkner in 2014, showed that cloud co-residency could leak keys across virtual machines. The Spectre and Meltdown disclosures in 2018 further highlighted how microarchitectural state leaks across isolation boundaries.

Fault analysis was pioneered by Boneh, DeMillo, and Lipton in 1997, who showed that inducing a fault in an RSA computation could reveal the factorization of the modulus. Biham and Shamir extended the idea to differential fault analysis of symmetric ciphers in 1997. These results made physical security a first-class concern for smart cards, hardware security modules, and embedded devices.

---

## The Side-Channel Landscape

The following diagram classifies the main side-channel families and shows what each measures.

```mermaid
flowchart TD
    SC["Side-channel attacks on implementations"] --> T["Timing: measure operation duration"]
    SC --> C["Cache: observe cache hits and misses"]
    SC --> P["Power: measure electrical consumption"]
    SC --> E["EM: measure electromagnetic radiation"]
    SC --> F["Faults: induce and exploit computational errors"]
    SC --> O["Other: acoustic, thermal, memory remnants"]

    T --> T1["Remote or local, software-only"]
    C --> C1["Requires shared microarchitecture"]
    P --> P1["Requires physical or lab access"]
    E --> E1["Requires proximity and probes"]
    F --> F1["Requires glitches, voltage or clock manipulation"]
```

The diagram separates families by what they observe and what access they need. Timing and cache attacks can often be mounted remotely or by unprivileged code on shared hardware, which makes them especially relevant for servers and cloud. Power and electromagnetic attacks usually require proximity to the device, which makes them central to smart card and embedded security. Fault attacks require the ability to disturb the device physically.

> [!note]+ Diagram note
>
> The categories are not exclusive. Many real attacks combine them, for example a timing-based padding oracle, or cache observations used to infer a power-like trace.

---

## Required Conditions and Attacker Capabilities

Side-channel attacks generally require:

- A leakage source correlated with secret data, such as data-dependent timing or power.
- Many measurements or traces to average out noise, often thousands to millions.
- A model of how the leakage depends on the secret, such as the Hamming weight of a value in power analysis.
- Sophisticated statistical tools: correlation, differential analysis, or machine learning.
- Varying degrees of access: remote for timing and some cache attacks, local for software cache attacks, physical for power and EM, and hardware manipulation for faults.

The key condition is that the implementation's behaviour must depend on the secret in a measurable way. Constant-time implementations remove most of this dependency.

---

## Mathematical and Technical Foundation

Side-channel attacks are fundamentally statistical. Let a measurement $L$ be modelled as:

\[ L = \alpha \cdot f(S) + N \]

where $S$ is a secret-dependent quantity, $f$ is a leakage function such as Hamming weight, $\alpha$ is a scaling factor, and $N$ is random noise. By collecting many traces with known inputs and guessing a small part of the key, the attacker computes a correlation between the guessed intermediate value's predicted leakage and the observed traces. The correct guess produces a high correlation; wrong guesses produce near-zero correlation.

For correlation power analysis the Pearson correlation coefficient between predicted and measured values is used:

\[ \rho = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_i (x_i - \bar{x})^2}\ \sqrt{\sum_i (y_i - \bar{y})^2}} \]

where $x_i$ is the predicted leakage for trace $i$ and $y_i$ is the measured value. The key guess with the largest $|\rho|$ is likely correct. This statistical foundation is shared across timing, power, and EM attacks, with differences in how $y_i$ is measured.

A central design principle is constant-time execution: code whose time and observable behaviour do not depend on secret values. Another is masking, where secret values are split into random shares so that individual leakages are independent of the secret:

\[ S = s_1 \oplus s_2 \oplus \cdots \oplus s_d \]

A d-th order masked implementation requires an attacker to combine d leakages, making the attack exponentially harder as $d$ grows.

---

## Attack Mechanism Across Families

While details differ, most side-channel attacks follow the same loop:

- Choose many inputs and collect a measurement (time, power trace, cache state) for each.
- For each guess of a small secret-dependent value, predict the leakage function.
- Statistically correlate predictions with measurements.
- Select the best guess and repeat for other key portions.
- Combine partial key bits and verify against a known check.

Fault-based attacks differ: they induce a computational error and compare correct and faulty outputs algebraically, as described in [[Differential-Fault-Analysis]].

---

## Step-by-Step Conceptual Demonstration

Objective: illustrate the core statistical idea of a side-channel attack with a synthetic local example, offline.

Dependencies: Python 3.11 standard library.

The example simulates a device whose "power" measurement leaks the Hamming weight of a secret byte plus noise. By correlating measurements with predicted Hamming weights for each candidate key byte, the correct byte emerges.

```python
import random

secret = 0xA7

def hamming_weight(x):
    return bin(x).count("1")

# Simulated measurements: leakage proportional to Hamming weight plus noise.
traces = []
for _ in range(2000):
    data = random.randrange(256)
    leakage = hamming_weight(data ^ secret) + random.gauss(0, 0.8)
    traces.append((data, leakage))

scores = []
for guess in range(256):
    xs = [hamming_weight(d ^ guess) for d, _ in traces]
    ys = [y for _, y in traces]
    mx, my = sum(xs)/len(xs), sum(ys)/len(ys)
    num = sum((x-mx)*(y-my) for x, y in zip(xs, ys))
    den = (sum((x-mx)**2 for x in xs) * sum((y-my)**2 for y in ys)) ** 0.5
    scores.append((abs(num)/den if den else 0, guess))

best = max(scores)
print("best guess:", hex(best[1]), "correlation:", round(best[0], 3))
```

`hamming_weight` models the leakage function, `traces` simulates noisy measurements, and the loop correlates each guess. Expected output: best guess 0xa7 with a high correlation. This is illustrative and not recorded from a verified run; noise may shift results slightly.

Common errors include assuming the leakage model matches real hardware exactly and using too few traces. Production limits: this is a synthetic simulation, not a real capture. A safe environment is an offline venv; never probe hardware you do not own.

---

## Security Impact

A successful side-channel attack recovers secret keys and defeats all protection provided by the algorithm. Because keys are often long-lived and reused, one successful attack compromises large amounts of data. Side-channel attacks have been demonstrated against smart cards, hardware security modules, embedded devices, and cloud virtual machines.

---

## Detection

Detection varies. Timing side channels can be found by statistical analysis of response times. Cache attacks may show unusual cache-access patterns or high cache-miss rates. Power and EM attacks generally require physical security controls to detect — tamper sensors, enclosure monitoring, and anomaly detection on device behaviour. Fault attacks may leave abnormal error rates or corrupted outputs.

Proactive testing is essential: measure whether timing or power depends on secrets, and use side-channel evaluation labs for critical hardware.

---

## Prevention and Mitigation

General countermeasures:

- Use constant-time implementations so behaviour does not depend on secrets. See [[Timing-Safe-Comparison-Failures]].
- Use masking and hiding to break the link between secret values and leakage.
- Add noise and randomization where physical attacks are expected.
- Use hardware with side-channel resistance certifications for sensitive applications.
- Keep cryptographic operations in protected environments such as HSMs or secure enclaves where appropriate.
- For key management, limit key lifetime and use forward secrecy to reduce the value of a leaked key. See [[Forward-Secrecy-DH]].

Family-specific countermeasures are detailed in each sub-note.

---

## Current Relevance

Side-channel attacks are highly practical and among the most relevant threats in modern cryptography. They are regularly demonstrated against real hardware and cloud systems. Unlike mathematical breaks, they do not require a weak algorithm — they require only a leaky implementation, which is easy to produce accidentally. Their relevance is increasing as attackers target cloud co-residency and embedded devices.

> [!important]+ Practicality statement
>
> Highly practical against vulnerable implementations even when the algorithm is strong. Not a threat to a correctly implemented constant-time, masked implementation on trusted hardware, but such implementations are hard to achieve and verify.

---

## Related Concepts

The parent note for [[Timing-Attacks]], [[Cache-Attacks]], [[Power-Analysis]], [[Electromagnetic-Analysis]], [[Fault-Injection]], and [[Differential-Fault-Analysis]]. Contrasts with mathematical attacks such as [[Differential-Cryptanalysis]] and protocol failures such as [[Padding-Oracle-Attacks]]. Defended by secure implementation practices in Module 7.

---

## References

- Kocher, P. C. "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems." *CRYPTO '96*, LNCS 1109, Springer, 1996. https://doi.org/10.1007/3-540-68697-5_9 - Accessed 2026-11-24.
- Kocher, P. C., Jaffe, J., and Jun, B. "Differential Power Analysis." *CRYPTO '99*, LNCS 1666, Springer, 1999. Accessed 2026-11-24.
- Osvik, D. A., Shamir, A., and Tromer, E. "Cache Attacks and Countermeasures: The Case of AES." *CT-RSA 2006*, LNCS 3860, Springer, 2006. https://doi.org/10.1007/11605805_1 - Accessed 2026-11-24.
- Yarom, Y. and Falkner, K. "FLUSH+RELOAD: A High Resolution, Low Noise, L3 Cache Side-Channel Attack." *USENIX Security Symposium*, 2014. Accessed 2026-11-24.
- Boneh, D., DeMillo, R. A., and Lipton, R. J. "On the Importance of Checking Cryptographic Protocols for Faults." *EUROCRYPT '97*, LNCS 1233, Springer, 1997. Accessed 2026-11-24.
- Quisquater, J.-J. and Samyde, D. "Electromagnetic Analysis (EMA): Measures and Countermeasures for Smart Cards." *Smart Cards and TLS: E-smart 2001*, LNCS 2140, Springer, 2001. Accessed 2026-11-24.
