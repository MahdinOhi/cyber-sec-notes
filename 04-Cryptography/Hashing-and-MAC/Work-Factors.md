---
title: Work Factors
aliases:
  - Password Work Factor
  - Cost Parameters
  - Iteration Count
tags:
  - cryptography
  - passwords
  - kdf
  - performance
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Work Factors

> [!info]+ Key idea
>
> A work factor is the set of tunable parameters that makes a password hash expensive: iteration count for PBKDF2, cost exponent for bcrypt, N/r/p for scrypt, and memory, passes, and lanes for Argon2. It must be chosen from current guidance and measured on the actual deployment hardware, not copied as a fixed number.

Password hashing works by making each guess costly. The work factor controls how costly. Set too low, and an attacker with a stolen database can test billions of guesses. Set too high, and legitimate logins become slow, the service risks denial of service, and memory pressure can harm other workloads. Choosing work factors is an engineering trade-off guided by standards, measurement, and a plan for future increases.

This note defines the parameters for each major function, explains how they translate into attacker cost, summarises current guidance with its date sensitivity, and gives a benchmarking method. The individual algorithms are covered in [[PBKDF2]], [[bcrypt]], [[scrypt]], [[Argon2]], and [[Argon2id]].

## What the parameters mean

Different functions expose different knobs, but they all serve the same purpose.

PBKDF2 has an iteration count $c$. The derived key is computed by chaining $c$ applications of a pseudorandom function such as HMAC-SHA-256. Doubling $c$ roughly doubles the work for both defender and attacker. The formula is given in [[PBKDF2]].

bcrypt has a cost exponent. The internal key setup is repeated $2^{cost}$ times, so each increment doubles the work. A cost of 12 means $2^{12}=4096$ iterations of an expensive setup. See [[bcrypt]].

scrypt has three parameters: $N$ (CPU and memory cost, a power of two), $r$ (block size), and $p$ (parallelisation). Memory use is approximately:

$$
M_{\text{scrypt}} \approx 128 \cdot N \cdot r \ \text{bytes}
$$

With $N=2^{17}$ and $r=8$, this is $128 \cdot 131072 \cdot 8 = 134{,}217{,}728$ bytes, or 128 MiB. See [[scrypt]].

Argon2 has memory $m$ in kibibytes, passes $t$, and lanes $p$. Memory use is approximately $m$ KiB, rounded down to a multiple of $4p$ blocks. Increasing $m$ raises memory cost; increasing $t$ adds more passes over memory. Parallelism $p$ splits the work across lanes and does not by itself increase the cost of a single guess on a single-core attacker. See [[Argon2]] and RFC 9106 Section 3.1.

## Time cost versus memory cost

There are two ways to make guessing expensive. Time-hard functions require many sequential computations. Memory-hard functions require a large working set that must be written and read during computation.

Sequential time cost is effective because an attacker cannot simply add more cores to speed up a single guess; the dependency chain forces waiting. But specialised hardware can execute the same arithmetic far more efficiently per watt than a general-purpose CPU.

Memory cost changes the economics. If each guess needs 64 MiB of RAM, an attacker with 64 GiB of memory can run only about 1024 guesses in parallel, regardless of how many processor cores are available. Memory is expensive on ASICs, and the bandwidth needed to fill and read it is a physical bottleneck. This is the motivation behind [[Memory-Hard-Functions]].

Argon2id lets the defender tune both dimensions. RFC 9106 notes that for a fixed defender time budget, one pass with large memory tends to maximise attacker cost, because the defender pays the memory cost only once while the attacker must reproduce it for every guess.

## Current guidance and its limits

Work-factor recommendations change as hardware improves. Any fixed number in a note is a snapshot. The following figures reflect primary guidance available at the time of writing and must be rechecked before deployment.

OWASP Password Storage Cheat Sheet lists these Argon2id minimum configurations, described as providing equal defence with a trade-off between CPU and RAM:

- m=47104 KiB (46 MiB), t=1, p=1
- m=19456 KiB (19 MiB), t=2, p=1
- m=12288 KiB (12 MiB), t=3, p=1
- m=9216 KiB (9 MiB), t=4, p=1
- m=7168 KiB (7 MiB), t=5, p=1

For scrypt, OWASP lists N=2^17 with r=8 and p=1 as one minimum, with alternatives trading memory for parallelism. For PBKDF2 it lists 600,000 iterations with HMAC-SHA-256, 220,000 with HMAC-SHA-512, and 1,400,000 with HMAC-SHA-1 marked legacy only. For bcrypt it states that the cost should be as large as server performance allows, with a minimum of 10.

RFC 9106 gives two Argon2id recommendations: the first is t=1, p=4, m=2^21 KiB (2 GiB) with a 128-byte salt and 256-bit tag; the second, for memory-constrained environments, is t=3, p=4, m=2^16 KiB (64 MiB). Section 4 of the RFC also gives worked examples for backend and frontend authentication and notes that parameters should be selected by measuring affordable memory and time on the target machine.

These sources differ because they optimise for different assumptions. OWASP's minimums are floors for web applications; RFC 9106's first option is a stronger general default for environments that can afford it. Neither is a universal constant. A service handling 100,000 logins per second cannot allocate 2 GiB per login. An offline password manager can afford far more.

> [!important]+ No fixed work factor fits all deployments
>
> Treat published numbers as lower bounds and as evidence of the current state of the art. Benchmark on hardware equivalent to production, choose the largest cost that meets latency and throughput targets with headroom, record the choice and date, and schedule periodic review.

## Benchmarking method

A practical tuning procedure follows.

1. Define the acceptable login latency. For interactive web login, 100 to 500 ms of hashing is often tolerable, but the product and load profile decide. Include network and database time in the total budget.
2. Define the peak authentication rate. Multiply expected logins per second by a safety factor for retries and attacks.
3. Choose a candidate algorithm and parameter set from current guidance. Prefer Argon2id where available.
4. Measure on production-like hardware, including the same CPU generation, container memory limits, and concurrency. Use the actual library and version that will run in production.
5. Check peak memory. Argon2id with m=2 GiB per concurrent login can exhaust a server even if each individual login is fast enough. Consider concurrency limits or a smaller $m$ with more passes.
6. Test under concurrency, not just single-threaded. Cache and memory bandwidth contention can change the optimum.
7. Record the parameters, the measured latency, the hardware description, the library version, and the date in configuration or documentation.
8. Store parameters with each hash so future logins use the correct values; see [[Password-Storage-Design]].

A small benchmark script illustrates the idea.

```python
# Objective: measure Argon2id latency for candidate parameters.
# Dependencies: pip install argon2-cffi, Python 3.11+
# Run on hardware equivalent to the target deployment.

import time
from argon2.low_level import hash_secret_raw, Type

password = b"benchmark password"
salt = b"0123456789abcdef"   # fixed only for this local benchmark

for memory_kib, passes in [(8192, 1), (19456, 2), (47104, 1)]:
    start = time.perf_counter()
    for _ in range(5):
        hash_secret_raw(secret=password, salt=salt, time_cost=passes,
                        memory_cost=memory_kib, parallelism=1,
                        hash_len=32, type=Type.ID)
    elapsed = time.perf_counter() - start
    print(f"m={memory_kib} KiB t={passes}: {elapsed / 5:.3f}s per hash")
```

The salt is fixed here only so the benchmark is deterministic; production code must generate a random salt per password. Printed timings are intentionally not asserted because they depend on hardware. Run the script on the target system and record the observed values.

## Upgrading work factors

Hardware improves and guidance changes, so stored hashes will eventually need stronger parameters. The standard approach is lazy migration:

- Store the algorithm and parameters with each hash, as the PHC string format does.
- On successful login, check whether the stored parameters meet current policy.
- If not, rehash the supplied password with current parameters and replace the stored hash.
- Optionally force a reset for accounts that have not logged in within a defined period.

During a transition, the verifier must accept both old and new formats. This requires parsing the stored parameters rather than assuming a single global setting. [[Password-Storage-Design]] describes the flow, and [[bcrypt]] notes the pitfalls of layering hashes as a shortcut.

## Costs for attacker and defender

The work factor affects both sides, but not always equally. A memory-hard function with a large $m$ imposes a huge cost on an attacker who must allocate that memory for every parallel guess, while the defender may be able to reuse memory across sequential logins. An attacker with custom hardware may still have cheaper arithmetic, so memory hardness narrows but does not eliminate the gap.

The defender also pays for failed logins. An attacker can send a flood of login attempts and force expensive hash computations, creating a denial-of-service vector. Mitigations include rate limiting per account and per IP, CAPTCHA after failures, and a cheap preliminary check where appropriate, though care is needed not to reintroduce side channels. [[Password-Cracking-Fundamentals]] describes the attacker's cost calculations from the other side.

## Summary

Work factors are the tunable cost parameters of a password hashing function: iterations for PBKDF2, cost exponent for bcrypt, N/r/p for scrypt, and m/t/p for Argon2. Choose them from current primary guidance and then benchmark on production-like hardware, because no fixed value suits every deployment. Prefer Argon2id where possible, balance memory and time against concurrency and latency, store parameters with every hash, and plan lazy upgrades. Recheck OWASP and RFC 9106 guidance before changing production settings.

## A more detailed benchmarking procedure

Start by writing down the constraints before running any numbers. Record the target p99 login latency, the peak concurrent logins, the memory available per container, and the CPU architecture. These numbers turn an abstract parameter choice into an engineering decision.

Next, build a benchmark that uses the exact library and version that will run in production, on hardware of the same generation. Measure both a single-threaded call and a batch under the expected concurrency. Memory-hard functions behave differently under concurrency because multiple threads compete for memory bandwidth, so a single-threaded result can be misleading.

Plot latency against memory for a few candidate values, and then adjust passes to meet the latency target. RFC 9106's advice is informative here: for a fixed defender time, a larger memory with fewer passes generally maximises the attacker's cost. Do not assume that more passes are always better.

Finally, add a safety margin for hardware variation and future load. Record the measured values, the date, and the person or team responsible for the decision. Put the parameters in configuration rather than in code, so that a policy change does not require a code deployment. [[Password-Storage-Design]] explains why stored hashes must then carry their own parameters.

## The attacker cost model

Let $H$ be the password entropy in bits and $c$ the cost of one KDF evaluation. The expected number of guesses is about $2^{H-1}$, and the expected total attacker cost is:

$$
C \approx 2^{H-1} \cdot c
$$

Doubling the iteration count or memory doubles $c$ and therefore doubles the attacker's cost. Doubling the password's entropy squares the number of guesses. This asymmetry is why password quality dominates work-factor tuning.

Hardware changes $c$ differently for different functions. For PBKDF2, a GPU may reduce $c$ by a factor of a hundred or more compared with a CPU. For Argon2id with a large memory parameter, the reduction is much smaller because memory capacity and bandwidth are shared with the CPU. This is the quantitative reason to prefer memory-hard functions.

## Concurrency and memory arithmetic

If the memory parameter is $m$ KiB and the service allows $c$ concurrent hash operations, the working-set requirement is approximately $c \times m$ KiB, plus the application's normal memory. A 64 MiB setting with 50 concurrent logins needs about 3.2 GiB. A 2 GiB setting allows only a handful of concurrent operations on the same host.

The mitigation is not to abandon memory hardness but to bound concurrency. A semaphore in front of the hashing step limits the number of simultaneous operations; excess requests wait in a queue. The queue itself must be bounded and monitored, because an attacker can fill it and cause timeouts. Rate limiting per account and per source address reduces the arrival rate before requests reach the queue.

## How guidance evolves

NIST's early guidance suggested a minimum of 10,000 iterations for PBKDF2, a number that was appropriate when it was written and is now far too low. OWASP revised its PBKDF2 recommendation from 310,000 to 600,000 iterations for HMAC-SHA-256. RFC 9106's parameter profiles reflect a different hardware model from the OWASP web-application minimums.

These changes are not contradictions. They reflect different years, different threat models, and different hardware. The correct response to a changing recommendation is a migration plan, not a one-time choice. [[Password-Storage-Design]] shows how lazy rehashing supports that plan.

## Work factors in password managers and offline systems

An offline password manager runs the KDF on the user's device rather than a server. The constraints are different: latency is measured in seconds rather than milliseconds, and memory may be limited on a phone. A memory-hard KDF with a large parameter is still valuable because an attacker who steals the vault can only test a limited number of guesses in parallel on their own hardware. The user can afford a two-second derivation once at unlock, while an attacker pays that cost for every guess.

For such systems, choose parameters that the slowest supported device can handle, then document that weaker devices produce weaker protection. Do not silently reduce the work factor on low-end hardware without telling the user, because the security depends on it. [[Password-Storage-Design]] notes that parameters must be stored with the hash so that the verifier can reproduce the computation.

## Recording and reviewing decisions

A work-factor decision should be recorded with the algorithm name, parameters, measured latency on a named hardware profile, the library and version, the date, and the source of the guidance used. Review the entry at least annually and whenever a major guidance document is updated. A parameter that was strong three years ago may be merely adequate now.

Automated tests should assert that new hashes use the current policy. Without such a test, a configuration regression can silently weaken every new account. A separate test should confirm that hashes created with older parameters still verify, because migration must not break existing users.

## Work factors in test environments

Test suites should not use production work factors, because hashing thousands of test passwords at 100 ms each makes the suite slow. Use a deliberately weak profile in tests and a strong profile in production, selected through configuration. The test profile must be clearly labelled as insecure so it is never copied into a deployment. `argon2-cffi` provides a `CHEAPEST` profile explicitly marked as testing only.

A separate conformance test should assert that the production configuration meets the current policy. This catches the common failure where a developer leaves the test profile active in a release build. [[Password-Storage-Design]] recommends the same split for storage formats.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival, S. Josefsson, IETF, August 2016. Accessed 2026-11-24.
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [`argon2-cffi` documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
