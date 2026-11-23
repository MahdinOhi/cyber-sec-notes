---
title: Cache Attacks
aliases:
  - Cache Side-Channel Attack
  - Microarchitectural Attack
tags:
  - cryptography
  - cryptanalysis
  - side-channels
  - microarchitecture
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cache Attacks

> [!info]+ Key idea
>
> Cache attacks recover secrets by observing how a cryptographic program uses the CPU cache. Because cache hits are fast and misses are slow, an attacker sharing the hardware can infer which memory locations a victim accessed — and, for algorithms like AES with secret-dependent table lookups, the key.

---

## Definition and Scope

A cache attack is a microarchitectural side-channel attack that exploits the shared CPU cache. When a program accesses memory, it brings data into fast cache; the timing of later accesses reveals whether data was cached. If the pattern of cache accesses depends on secret data, an attacker who can observe the cache can infer the secret.

Cache attacks are implementation failures at the microarchitectural level. They belong to the [[Side-Channel-Attacks]] family. They do not break the mathematics of AES; they exploit how a particular implementation maps secret data to memory locations and cache lines.

> [!warning]+ Classification
>
> Cache attacks target shared hardware behaviour. They can be mounted by unprivileged code on the same machine or, in some cases, across virtual machines on the same physical host. This makes them especially relevant to cloud environments.

---

## Historical Background

Cache attacks were studied as early as the 1990s, but became prominent with Osvik, Shamir, and Tromer's 2006 work on AES, which showed that table lookups in AES implementations leaked key bits through cache state. Yuval Yarom and Katrina Falkner introduced FLUSH+RELOAD in 2014, a high-resolution technique that exploits shared pages and the `clflush` instruction to monitor access to specific cache lines with little noise. Other variants include PRIME+PROBE, which does not require shared pages, and Evict+Reload.

The 2018 disclosures of Spectre and Meltdown brought microarchitectural attacks to wide attention, showing that speculative execution and out-of-order processing leak data across isolation boundaries. While those are broader than classical cache attacks, they use similar observation techniques and have implications for cryptographic code.

---

## Target Algorithms and Protocols

Cache attacks target:

- AES implementations using lookup tables (T-tables) indexed by secret-dependent values. See [[Advanced-Encryption-Standard]].
- RSA and Diffie-Hellman implementations with secret-dependent memory access patterns. See [[RSA-Modular-Exponentiation]].
- Any code where the sequence of memory addresses accessed depends on secrets.
- Shared cloud environments where multiple tenants share CPU caches.

They do not affect implementations using constant-time techniques such as AES-NI hardware instructions, bitsliced AES, or constant-time libraries that avoid secret-dependent table lookups.

---

## Required Conditions and Attacker Capabilities

- Ability to execute code on the same physical CPU or shared cache as the victim, often as an unprivileged process or co-resident VM.
- For FLUSH+RELOAD, shared memory pages between attacker and victim, and the `clflush` instruction.
- For PRIME+PROBE, the ability to fill cache sets and measure access times, without shared pages.
- Many repetitions to build a statistically reliable access profile.
- Knowledge of the victim implementation's memory layout, such as AES T-table positions.

---

## Mathematical and Technical Foundation

A CPU cache is divided into sets and lines. When data is accessed, the processor loads its cache line into a set. If the attacker can evict a line and then measure how long it takes the victim to access the corresponding memory, a fast access means the victim used that line.

In a typical AES table implementation, the first round computes:

\[ S_i = T[\, P_i \oplus K_i \,] \]

where $T$ is a lookup table, $P_i$ is a known plaintext byte, and $K_i$ is a secret key byte. The index $P_i \oplus K_i$ determines which cache line is accessed. Because the attacker knows $P_i$, observing which cache line was touched reveals $K_i$ up to the cache-line granularity. With enough samples across different plaintexts, the full key is recovered.

The observation relies on timing: a cache hit takes a few cycles, a miss hundreds. The attacker measures access time and classifies it. Statistically, the candidate key byte whose predicted cache line best matches the observed access pattern is selected — the same correlation principle as in [[Side-Channel-Attacks]].

FLUSH+RELOAD works in three steps: flush a target cache line, wait for the victim to run, then reload the line and measure the time. If the reload is fast, the victim accessed it. PRIME+PROBE fills a cache set with attacker data, lets the victim run, then probes to see which lines were evicted.

---

## Attack Mechanism

- Determine the cache sets or lines corresponding to secret-dependent data in the victim, such as AES T-tables.
- Choose an observation technique: FLUSH+RELOAD or PRIME+PROBE.
- Repeat many times: prepare the cache state, trigger a victim cryptographic operation, and measure which lines were accessed.
- For each candidate key byte, predict which cache line should have been touched for each plaintext.
- Correlate predictions with observations and pick the best candidate.
- Repeat for all key bytes and verify against a known plaintext-ciphertext pair.

---

## Step-by-Step Conceptual Demonstration

Objective: illustrate the cache observation concept with a local simulated cache timing, offline.

Dependencies: Python 3.11 standard library.

The example simulates a lookup table where the accessed line depends on a secret byte XOR a known plaintext byte, and models a timing difference between hit and miss. It shows how correlation reveals the secret. No real hardware is touched.

```python
import random

secret = 0x3C

def accessed_line(index):
    # Simulated cache line number from a 256-entry table, 16 bytes per line.
    return index // 16

def simulated_observation(p):
    line = accessed_line(p ^ secret)
    # Simulate: attacker probes lines and sees which one was 'fast'.
    return line

samples = [(random.randrange(256), simulated_observation(p)) for p in range(256)]

scores = []
for guess in range(256):
    correct = sum(1 for p, line in samples if accessed_line(p ^ guess) == line)
    scores.append((correct, guess))

best = max(scores)
print("best guess:", hex(best[1]), "matching samples:", best[0], "of", len(samples))
```

`accessed_line` maps an index to a cache line, `simulated_observation` stands in for a cache probe, and the loop scores each guess. Expected output: best guess 0x3c with a high match count (exact candidates within the same cache line may tie, which is why multiple plaintexts are used). This is illustrative and not recorded from a verified run.

Common errors include assuming one sample reveals a full byte — cache-line granularity means several candidates tie — and ignoring noise from other processes. Production limits: this is a simulation; real cache attacks need careful timing and hardware knowledge. A safe environment is an offline venv; never probe hardware you do not own.

---

## Security Impact

A successful cache attack recovers cryptographic keys from a victim process or VM, compromising all data protected by those keys. In cloud settings a malicious tenant could attack neighbors. Cache attacks also underpin transient-execution attacks that read memory across security boundaries.

---

## Detection

Cache attacks may produce anomalous cache-miss rates, unusual use of `clflush`, or patterns of short repeated operations by an untrusted process. Hardware performance counters can detect some microarchitectural probing, though sophisticated attacks evade simple detection. In cloud environments, monitoring for co-residency and suspicious cache behaviour is difficult. The primary defence is prevention through implementation choices.

---

## Prevention and Mitigation

- Use constant-time implementations that avoid secret-dependent table lookups and branches.
- Use hardware AES instructions such as AES-NI, which do not use data-dependent tables. See [[Advanced-Encryption-Standard]].
- Use bitsliced implementations where memory access patterns are independent of data.
- Apply cache partitioning, page coloring, or core isolation in cloud environments to reduce sharing.
- Disable simultaneous multithreading for sensitive workloads where cross-thread leakage is a concern.
- Keep cryptographic keys in protected hardware such as HSMs where possible.

---

## Current Relevance

Cache attacks are highly practical on shared hardware and remain relevant in cloud and multi-tenant environments. They are a primary reason modern cryptographic libraries use constant-time and hardware-accelerated implementations. While Meltdown and Spectre led to hardware and software mitigations, new microarchitectural leakages continue to be discovered, so cache resistance remains an active design requirement.

> [!important]+ Practicality statement
>
> Highly practical against table-based implementations on shared hardware. Not effective against constant-time, AES-NI-based implementations. The defence is constant-time code and hardware isolation, not a different algorithm.

---

## Related Concepts

A member of the [[Side-Channel-Attacks]] family with [[Timing-Attacks]] and [[Power-Analysis]]. Exploits AES table lookups described in [[AES-SubBytes]]. Related to transient-execution research and to cloud isolation concerns in `02-System-Security/`.

---

## References

- Osvik, D. A., Shamir, A., and Tromer, E. "Cache Attacks and Countermeasures: The Case of AES." *CT-RSA 2006*, LNCS 3860, Springer, 2006. https://doi.org/10.1007/11605805_1 - Accessed 2026-11-24.
- Yarom, Y. and Falkner, K. "FLUSH+RELOAD: A High Resolution, Low Noise, L3 Cache Side-Channel Attack." *USENIX Security Symposium*, 2014. Accessed 2026-11-24.
- Gullasch, D., Bangerter, E., and Krenn, S. "Cache Games — Bringing Access-Based Cache Attacks on AES to Practice." *IEEE Symposium on Security and Privacy*, 2011. Accessed 2026-11-24.
- Kocher, P. C., Jaffe, J., and Jun, B. "Differential Power Analysis." *CRYPTO '99*, LNCS 1666, Springer, 1999. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
- Yarom, Y. and Genkin, D. "Cache Side-Channel Attacks In The Cloud." *IEEE Security & Privacy*, 15(3), 2017. Accessed 2026-11-24.
