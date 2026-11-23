---
title: Lab - Nonce Uniqueness Tests
aliases:
  - Nonce Collision Testing Lab
tags:
  - cryptography
  - testing
  - lab
  - nonces
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Nonce Uniqueness Tests

> [!info]+ Key idea
>
> A nonce generator must be tested for uniqueness, not just for randomness. This lab stresses several generator designs, measures collisions, and shows how a test can catch the counter-reset bug that breaks real systems.

## Lab Title

Testing random, counter-based, and prefix-plus-counter nonce generators for uniqueness under repeated calls, simulated restarts, and concurrent use.

## Objective

Generate large batches of nonces with three designs, count duplicates, simulate a process restart for each, and add a regression test that would catch a generator which resets its counter after restart.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- explain the uniqueness requirement for nonces under a fixed key;
- implement random, counter, and hybrid nonce generators;
- measure collision behaviour and relate it to the birthday bound;
- explain why a purely random 96-bit nonce is safe only at moderate volume;
- write a regression test for counter persistence;
- connect nonce testing to the failure demonstrated in [[Nonce-Reuse-Demonstration]].

## Prerequisites

- [[Nonce-Reuse-Demonstration]] and [[Round-Trip-Tests]] in this module.
- Module 2 notes on [[Nonces]] and [[Counter-Management]].

## Required Software

- Python 3.11+
- `os`, `secrets`, `struct`, `unittest`
- No external services.

## Environment Setup

```bash
mkdir -p ~/crypto-lab/nonce-tests
cd ~/crypto-lab/nonce-tests
python3 --version
```

## Initial State

The directory is empty. All generators use local dummy state. No real key or message is involved.

## Step-by-Step Procedure

1. Implement three nonce generators.
2. Generate 100000 nonces with each and count duplicates.
3. Simulate a restart by creating a new generator instance and check for overlaps across instances.
4. Add a persistence-aware generator that stores its counter in a local file.
5. Write a regression test that catches a reset bug.
6. Clean up.

## Commands and Code

Save as `nonce_tests.py`:

```python
import os, secrets, struct

class RandomNonce:
    def __call__(self):
        return secrets.token_bytes(12)

class CounterNonce:
    def __init__(self):
        self.counter = 0
    def __call__(self):
        n = self.counter.to_bytes(12, "big")
        self.counter += 1
        return n

class HybridNonce:
    def __init__(self):
        self.prefix = secrets.token_bytes(8)
        self.counter = 0
    def __call__(self):
        n = self.prefix + self.counter.to_bytes(4, "big")
        self.counter += 1
        return n

def batch(gen, count=100000):
    values = [gen() for _ in range(count)]
    return count - len(set(values))

for name, factory in (("random", RandomNonce), ("counter", CounterNonce), ("hybrid", HybridNonce)):
    print(name, "duplicates in 100000:", batch(factory()))
```

The expected duplicate count is zero for all three. A random 96-bit nonce has a collision probability of roughly $q^2 / 2^{97}$ for $q$ samples, which is about $4 \times 10^{-23}$ at $q = 100000$, so a collision is not expected.

A restart simulation shows the difference between the designs:

```python
a = CounterNonce(); first = {a() for _ in range(1000)}
b = CounterNonce(); second = {b() for _ in range(1000)}
print("counter overlap after restart:", len(first & second))

a = HybridNonce(); first = {a() for _ in range(1000)}
b = HybridNonce(); second = {b() for _ in range(1000)}
print("hybrid overlap after restart:", len(first & second))
```

A counter generator restarts at zero, so the overlap is 1000. The hybrid generator has a fresh random prefix, so the overlap is zero. A random generator also has zero expected overlap.

A persistence-aware generator keeps the counter across restarts:

```python
from pathlib import Path

class PersistentHybrid:
    def __init__(self, path="nonce-state.bin"):
        self.path = Path(path)
        if self.path.exists():
            data = self.path.read_bytes()
            self.prefix = data[:8]
            self.counter = int.from_bytes(data[8:16], "big")
        else:
            self.prefix = secrets.token_bytes(8)
            self.counter = 0

    def __call__(self):
        if self.counter >= (1 << 32) - 1:
            raise RuntimeError("counter exhausted, rotate key")
        nonce = self.prefix + self.counter.to_bytes(4, "big")
        self.counter += 1
        self.path.write_bytes(self.prefix + self.counter.to_bytes(8, "big"))
        return nonce
```

The state file is not secret; the nonce is public. It must be written durably before the nonce is used, or a crash can cause reuse.

## Expected Output

Illustrative output from a local run:

```text
random duplicates in 100000: 0
counter duplicates in 100000: 0
hybrid duplicates in 100000: 0
counter overlap after restart: 1000
hybrid overlap after restart: 0
```

The duplicate counts are expected to be zero. The overlap result is the important one: a naive counter generator repeats its entire sequence after a restart.

## Technical Explanation

A nonce is a value used only once with a given key. Uniqueness, not unpredictability, is the requirement for modes such as GCM. A random 96-bit nonce satisfies uniqueness with high probability for moderate message counts, which is why NIST SP 800-38D recommends it for many uses.

A pure counter guarantees uniqueness within one process lifetime but fails across restarts unless the counter is persisted. It also leaks message counts, which may be acceptable because nonces are public.

A hybrid prefix-plus-counter design combines a random per-instance prefix with a deterministic counter. Two instances are distinguished by their prefixes, and within one instance the counter guarantees uniqueness. This is the pattern used in [[Streaming-File-Encryption]] and in many protocol nonce constructions.

Testing must cover restarts and concurrency. A generator that passes a single-process uniqueness test can still repeat values when two processes start with the same counter or when a snapshot is restored.

## Mathematical Explanation

For $q$ independently random $n$-bit nonces, the expected number of colliding pairs is approximately:

\[
E[\text{collisions}] \approx \frac{q^2}{2^{n+1}}
\]

For $q = 10^5$ and $n = 96$, this is about $4 \times 10^{-23}$, effectively zero. For $n = 32$, the same $q$ gives about 1.16 expected collisions, which is why short random nonces are dangerous. This is the birthday bound introduced in [[Birthday-Bound]].

A counter has no probabilistic collision risk within its range, because each value is distinct by construction. Its failure mode is state loss, not collision probability.

## Security Analysis

These tests run locally with dummy state. Their defensive value is preventing the exact failure demonstrated in [[Nonce-Reuse-Demonstration]], where one repeated nonce exposed plaintext XORs and potentially the GHASH subkey.

Operational controls include persisting counters durably, partitioning nonce spaces across senders, rotating keys before counter exhaustion, and monitoring nonce usage. A test that only checks duplicates within one batch is insufficient; always test across simulated restarts.

## Verification

Confirm four results. First, no duplicates within each 100000-value batch. Second, the naive counter overlaps completely after restart. Third, the hybrid generator has no overlap after restart. Fourth, the persistent hybrid resumes from the saved counter value. Add a regression test that asserts the second instance of `PersistentHybrid` does not produce any nonce from the first instance.

```python
import unittest

class NonceRegression(unittest.TestCase):
    def test_persistent_counter_no_reuse(self):
        p = "lab-nonce-state.bin"
        import pathlib
        pathlib.Path(p).unlink(missing_ok=True)
        a = PersistentHybrid(p)
        used = {a() for _ in range(50)}
        b = PersistentHybrid(p)
        again = {b() for _ in range(50)}
        self.assertEqual(used & again, set())

if __name__ == "__main__":
    unittest.main()
```

## Common Errors

- A duplicate appears in the counter generator because the batch function was called twice on the same instance. Create a fresh instance for each batch.
- The hybrid overlap is nonzero because the prefix was derived from a fixed seed. Use `secrets.token_bytes`, not `random`.
- The persistent generator reuses values because the state file was deleted between instances. Delete it only at the start of a test.
- Confusing uniqueness with unpredictability. A counter is predictable but valid as a nonce; a random value is unpredictable but can collide.

## Troubleshooting

Print the first and last nonce of each batch in hex. For the hybrid generator, confirm that the last four bytes increase by one each call. For persistence, print the counter after each instance is created.

## Cleanup

```bash
rm -f nonce_tests.py nonce-state.bin lab-nonce-state.bin
cd ~
```

## Knowledge Check

1. What is the actual requirement for a nonce, uniqueness or unpredictability?
2. Why can a pure counter fail after a process restart?
3. What collision probability applies to random 96-bit nonces?
4. Why test across restarts rather than only within one batch?

Answers: (1) uniqueness under a fixed key; (2) it resets to its initial value and repeats the sequence; (3) about $q^2 / 2^{97}$ for $q$ nonces; (4) state loss and concurrency are common causes of reuse that a single batch cannot reveal.

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [Python secrets documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
