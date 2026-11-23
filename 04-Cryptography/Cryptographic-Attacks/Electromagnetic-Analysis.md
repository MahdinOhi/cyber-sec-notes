---
title: Electromagnetic Analysis
aliases:
  - EMA Attack
  - EM Side-Channel Attack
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

# Electromagnetic Analysis

> [!info]+ Key idea
>
> Electromagnetic analysis recovers secrets by measuring the electromagnetic radiation a device emits while computing. Electric currents in a chip produce radio-frequency signals correlated with the data being processed, giving an attacker a power-analysis-like leakage signal that can be picked up with an antenna, often without a physical wire.

---

## Definition and Scope

Electromagnetic analysis (EMA) is a physical side-channel attack that observes the electromagnetic field produced by a device during cryptographic operations. Changing currents in transistors radiate signals, and those signals depend on the data and operations being performed. By capturing and analyzing them, an attacker can recover keys.

EMA is closely related to [[Power-Analysis]]. Power analysis measures current through a wire; EMA measures radiation with a probe. EMA can sometimes provide richer spatial information because a small probe can target a specific region of a chip, isolating particular operations. It belongs to the [[Side-Channel-Attacks]] family and is an implementation and hardware failure, not an algorithm weakness.

Two forms parallel power analysis: simple electromagnetic analysis (SEMA), which reads patterns from a single measurement, and differential electromagnetic analysis (DEMA), which uses statistical correlation across many traces.

> [!warning]+ Classification
>
> EMA requires proximity and specialized equipment. It is relevant to smart cards, embedded devices, and cryptographic hardware. It is not a remote threat to ordinary servers.

---

## Historical Background

Electromagnetic analysis was introduced by Jean-Jacques Quisquater and David Samyde in 2000 to 2001, who showed that electromagnetic emissions from smart cards could reveal secret operations, sometimes more effectively than power analysis. Their work established EMA as a distinct and practical side channel.

Subsequent research showed that EMA could be localized: near-field probes placed over specific parts of a chip could isolate the signal of a particular functional block. This spatial dimension made EMA useful for attacking implementations where power analysis was too noisy. In 2015 the DEMA attack known as "Dawn" and related work demonstrated practical key recovery from smartphones and embedded processors using inexpensive equipment, showing that the barrier to entry had fallen.

---

## Target Algorithms and Protocols

EMA targets:

- Smart cards and secure elements running AES, DES, RSA, or ECC.
- Embedded microcontrollers and IoT devices.
- Mobile devices and system-on-chips that process keys.
- Hardware where the electromagnetic signal correlates with data-dependent operations.

It does not break the algorithms mathematically. Implementations with masking, constant power, and shielding are harder to attack, though EMA's spatial resolution can defeat some simple countermeasures.

---

## Required Conditions and Attacker Capabilities

- Close physical proximity to the device, often millimeters to centimeters for near-field probes.
- Equipment such as a near-field or H-field probe, amplifier, and oscilloscope or software-defined radio.
- Ability to trigger many cryptographic operations with known or chosen inputs.
- Many traces and signal processing to separate the relevant emission from noise.
- Knowledge of the chip layout to position the probe over the active region, especially for localized attacks.

---

## The EMA Attack Flow

The diagram shows how electromagnetic measurements become a key.

```mermaid
flowchart TD
    A["Place EM probe near target chip"] --> B["Trigger crypto operations with chosen inputs"]
    B --> C["Capture electromagnetic traces"]
    C --> D["Filter, amplify and align signals"]
    D --> E["Choose a data-dependent intermediate value"]
    E --> F["Predict radiation pattern from value"]
    F --> G["Correlate prediction with traces"]
    G --> H{"Strong correlation?"}
    H -->|Yes| I["Recover subkey bit or byte"]
    H -->|No| J["Adjust probe position or model"]
    J --> B
    I --> K["Assemble and verify full key"]
```

The diagram highlights the iterative nature of EMA: probe placement and the leakage model may need adjustment before a clear correlation appears. This is what distinguishes localized EM attacks from straightforward power analysis.

---

## Mathematical and Technical Foundation

The physical basis is that a time-varying current produces a magnetic field, described by Ampere's law, and changing electric fields produce radiation. The measured voltage in a probe is proportional to the field strength, which is in turn related to the switching activity of the circuit. As with power analysis, the number of bit transitions or the Hamming weight of processed values influences the signal.

The statistical analysis is the same correlation framework used in [[Power-Analysis]] and [[Side-Channel-Attacks]]. If the attacker guesses a subkey $k$ and predicts an intermediate value $v_i$, a leakage model such as Hamming weight produces predicted leakage $x_i = \text{HW}(v_i)$. Correlation with measured signals $y_i$ is:

\[ \rho_k = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_i (x_i - \bar{x})^2}\ \sqrt{\sum_i (y_i - \bar{y})^2}} \]

The correct $k$ maximizes $|\rho_k|$. The difference from power analysis is the measurement channel: the attacker measures radiated field rather than conducted current. Because the field decays with distance and varies spatially, probe position becomes an additional parameter the attacker optimizes.

EMA can also exploit intentional emissions such as clock harmonics, and can target instruction-dependent patterns to distinguish operations, enabling simple analyses similar to SPA.

---

## Attack Mechanism

- Position an electromagnetic probe near the target, scanning if necessary to find a strong signal.
- Trigger many cryptographic operations with known inputs while capturing EM traces.
- Preprocess traces by filtering, amplification, and alignment.
- Choose an intermediate value that depends on a small part of the key, such as an AES S-box output.
- For each candidate subkey, predict the leakage and correlate with the traces.
- Select the best subkey, repeat for all portions, and verify the full key.

Simple EMA instead identifies key-dependent operation patterns directly in a single trace, such as distinguishing the branches of a modular exponentiation.

---

## Step-by-Step Conceptual Demonstration

Objective: illustrate EM-style correlation analysis with a synthetic local signal, offline.

Dependencies: Python 3.11 standard library.

The example simulates a radiated signal whose amplitude depends on the Hamming weight of a secret-dependent value, with spatial attenuation modelled as a probe-quality factor. It recovers the secret byte by correlation.

```python
import random

secret = 0x5A

def hw(x):
    return bin(x).count("1")

probe_quality = 0.7  # simulated spatial alignment, 0 to 1
traces = []
for _ in range(2500):
    data = random.randrange(256)
    signal = probe_quality * hw(data ^ secret) + random.gauss(0, 0.6)
    traces.append((data, signal))

def corr(k):
    xs = [hw(d ^ k) for d, _ in traces]
    ys = [s for _, s in traces]
    mx, my = sum(xs)/len(xs), sum(ys)/len(ys)
    num = sum((x-mx)*(y-my) for x, y in zip(xs, ys))
    den = (sum((x-mx)**2 for x in xs) * sum((y-my)**2 for y in ys)) ** 0.5
    return abs(num)/den if den else 0

best = max(range(256), key=corr)
print("recovered byte:", hex(best), "correlation:", round(corr(best), 3))
```

`hw` is the leakage model, `probe_quality` models spatial attenuation, and the loop correlates each guess. Expected output: recovered byte 0x5a with the highest correlation. This is illustrative and not recorded from a verified run.

Common errors include confusing this synthetic signal with real RF measurements, which require filtering and shielding, and assuming a fixed probe position works for all devices. Production limits: this is a simulation only. A safe environment is an offline venv; never probe hardware you do not own or are not authorized to test.

---

## Security Impact

A successful EMA recovers secret keys from hardware, compromising signing, encryption, and authentication. Because EM can be localized, it may bypass some countermeasures that protect only the power supply. For smart cards and HSMs this is a serious physical-security threat.

---

## Detection

EMA is a passive observation attack and is difficult to detect while it occurs. Defensive measures include physical tamper detection, shielding, and restricting physical access to devices. Evaluation labs test emissions under controlled conditions to quantify leakage, using standards such as FIPS 140-3 and ISO/IEC 17825 for side-channel testing.

---

## Prevention and Mitigation

- Use masking and hiding at the circuit and algorithm level to break the data-leakage link.
- Use shielded enclosures and electromagnetic interference (EMI) hardening to reduce emissions.
- Use constant-power and balanced logic styles where feasible.
- Add noise and randomization to operations.
- Keep keys in certified secure elements designed to resist physical attacks. See [[Insecure-Key-Storage]].
- Limit physical access and use tamper-evident or tamper-responsive hardware.

---

## Current Relevance

EMA is highly practical against unhardened hardware and increasingly accessible as equipment costs fall. It remains a core concern for smart cards, IoT, and mobile device security. It is not a remote threat to servers. As with power analysis, the defence is specialized hardware design and certification, not changing the cryptographic algorithm.

> [!important]+ Practicality statement
>
> Highly practical against unhardened physical hardware with probe access. Not a remote threat. Not effective against certified, shielded, masked hardware. The defence is hardware-level countermeasures and physical security.

---

## Related Concepts

A member of the [[Side-Channel-Attacks]] family closely related to [[Power-Analysis]] and [[Differential-Fault-Analysis]]. Uses correlation methods from [[Side-Channel-Attacks]]. Relevant to hardware key protection in [[Insecure-Key-Storage]] and to FIPS 140-3 evaluation in `12-Security-Standards-and-Frameworks/`.

---

## References

- Quisquater, J.-J. and Samyde, D. "Electromagnetic Analysis (EMA): Measures and Countermeasures for Smart Cards." *Smart Cards and TLS: E-smart 2001*, LNCS 2140, Springer, 2001. https://doi.org/10.1007/3-540-45418-7_17 - Accessed 2026-11-24.
- Kocher, P. C., Jaffe, J., and Jun, B. "Differential Power Analysis." *CRYPTO '99*, LNCS 1666, Springer, 1999. Accessed 2026-11-24.
- Brier, E., Clavier, C., and Olivier, F. "Correlation Power Analysis with a Leakage Model." *CHES 2004*, LNCS 3156, Springer, 2004. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 140-3: Security Requirements for Cryptographic Modules*. 2019. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf — Accessed 2026-11-24.
- ISO/IEC. *ISO/IEC 17825:2016 Information technology — Security techniques — Testing methods for the mitigation of non-invasive attack classes against cryptographic modules*. 2016. Accessed 2026-11-24.
- Mangard, S., Oswald, E., and Popp, T. *Power Analysis Attacks: Revealing the Secrets of Smart Cards*. Springer, 2007. Accessed 2026-11-24.
