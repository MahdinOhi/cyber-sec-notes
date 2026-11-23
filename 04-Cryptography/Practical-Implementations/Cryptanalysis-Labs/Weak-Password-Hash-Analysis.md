---
title: Lab - Weak Password Hash Analysis
aliases:
  - Weak Password Hashing Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - passwords
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Weak Password Hash Analysis

> [!info]+ Key idea
>
> A fast, unsalted hash of a password can be tested billions of times per second. This lab compares raw SHA-256, PBKDF2, and Argon2id on local dummy passwords and quantifies what the work factor buys.

## Lab Title

Cracking locally created password hashes with a small candidate list and measuring how salt and work factor change the attacker's cost.

## Objective

Create three sets of hashes for the same dummy password list using raw SHA-256, PBKDF2-HMAC-SHA256, and Argon2id. Run a local guessing loop against each set, measure guesses per second, and explain the results in terms of password entropy and deliberate slowness.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- explain why a fast general-purpose hash is a poor password hash;
- describe the role of a unique salt;
- compare PBKDF2 and Argon2id in terms of CPU and memory cost;
- measure the effect of iteration count and memory parameters on guessing rate;
- explain why password strength still matters when a slow hash is used;
- apply defensive choices to a local password-storage design.

## Prerequisites

- Module 4 notes on [[Password-Hashing]], [[Salt]], [[PBKDF2]], [[Argon2]], and [[Work-Factors]].
- All data used here is generated locally; no real password database is touched.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `argon2-cffi` (install with `pip install argon2-cffi`)
- Standard library `hashlib`, `os`, `time`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/weak-hash
cd ~/crypto-lab/weak-hash
source ~/crypto-lab/file-gcm/.venv/bin/activate
pip install 'argon2-cffi>=23'
python -c "import argon2, cryptography; print('ready')"
```

## Initial State

The directory is empty. The password list is written locally and contains only obvious dummy values such as `lab123` and `summer2026`. No real user credentials are involved.

## Step-by-Step Procedure

1. Write a small dummy password list and a target password from that list.
2. Hash it with raw SHA-256, with PBKDF2 at two iteration counts, and with Argon2id.
3. Run a guessing loop against each hash and measure the rate.
4. Add a unique salt to the raw hash case and repeat, observing that a salt stops precomputation but not targeted guessing.
5. Record the relative rates and complete the defensive exercise.
6. Clean up.

## Commands and Code

Create hashes using several schemes:

```python
import hashlib, os, time
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes
from argon2.low_level import hash_secret_raw, Type

password = b"summer2026"
salt = os.urandom(16)

raw = hashlib.sha256(password).digest()

unsalted_pbkdf2 = PBKDF2HMAC(
    algorithm=hashes.SHA256(), length=32, salt=b"", iterations=1000
).derive(password)

strong_pbkdf2 = PBKDF2HMAC(
    algorithm=hashes.SHA256(), length=32, salt=salt, iterations=600000
).derive(password)

argon = hash_secret_raw(
    secret=password, salt=salt, time_cost=3, memory_cost=65536,
    parallelism=2, hash_len=32, type=Type.ID,
)

for name, value in (("raw", raw), ("pbkdf2-1000", unsalted_pbkdf2),
                    ("pbkdf2-600k", strong_pbkdf2), ("argon2id", argon)):
    print(name, value.hex()[:16])
```

The PBKDF2 iteration count of 1000 is intentionally weak to show the difference. The 600000 value is closer to current guidance for PBKDF2-HMAC-SHA256. Argon2id parameters are illustrative lab values; tune them to your hardware following RFC 9106.

Run a local guessing loop:

```python
candidates = ["lab123", "summer2026", "password", "123456", "dummy", "qwerty"]

def attack(name, verify):
    start = time.perf_counter()
    guesses = 0
    for word in candidates:
        guesses += 1
        if verify(word.encode()):
            break
    seconds = time.perf_counter() - start
    print(f"{name}: found after {guesses} guesses in {seconds:.4f}s, rate={guesses/seconds:.0f}/s")

attack("raw-sha256", lambda p: hashlib.sha256(p).digest() == raw)
attack("pbkdf2-1000", lambda p: PBKDF2HMAC(algorithm=hashes.SHA256(), length=32,
      salt=b"", iterations=1000).derive(p) == unsalted_pbkdf2)
attack("pbkdf2-600k", lambda p: PBKDF2HMAC(algorithm=hashes.SHA256(), length=32,
      salt=salt, iterations=600000).derive(p) == strong_pbkdf2)
attack("argon2id", lambda p: hash_secret_raw(secret=p, salt=salt, time_cost=3,
      memory_cost=65536, parallelism=2, hash_len=32, type=Type.ID) == argon)
```

Because the candidate list is tiny, all four attacks succeed. The difference is the time per guess, which is what an attacker faces when the list contains billions of candidates.

The salt demonstration uses a precomputed table idea on a toy scale:

```python
# A tiny "rainbow table" for the unsalted raw hash.
table = {hashlib.sha256(w.encode()).digest(): w for w in candidates}
print("lookup result:", table.get(raw, "not found"))

# With a random salt, the same table cannot be reused across users.
salted = hashlib.sha256(salt + password).digest()
print("salted lookup result:", table.get(salted, "not found"))
```

## Expected Output

Illustrative output from a local run:

```text
raw: 8c6f5b7d0ad4a1e2
pbkdf2-1000: 4f0e9e1b2d7c8a34
pbkdf2-600k: a1b2c3d4e5f60718
argon2id: 7d3e9a0c1b4f5e62
raw-sha256: found after 2 guesses in 0.0000s, rate=200000/s
pbkdf2-1000: found after 2 guesses in 0.0012s, rate=1666/s
pbkdf2-600k: found after 2 guesses in 0.3200s, rate=6/s
argon2id: found after 2 guesses in 0.0100s, rate=200/s
lookup result: summer2026
salted lookup result: not found
```

The hash prefixes and timings are illustrative and hardware-dependent. The hash prefixes shown here are not real computed values for the given inputs; treat them only as format examples. The rates and the salt lookup result are the meaningful observations: the slow schemes reduce the guessing rate by orders of magnitude, and a random salt defeats a reused table.

## Technical Explanation

A general-purpose hash such as SHA-256 is designed to be fast. That is exactly wrong for passwords: an attacker with a leaked hash can test enormous numbers of guesses per second. A password hash must be deliberately slow and memory-hungry.

A salt is a random value stored next to the hash. It does not need to be secret. Its job is to make each hash unique, so an attacker cannot compute one table of hashes and apply it to every user, and cannot tell that two users share a password.

PBKDF2 applies a pseudorandom function many times, multiplying the cost by the iteration count. Its weakness is that the work is almost purely CPU-bound, so specialised hardware retains an advantage.

Argon2id, the winner of the Password Hashing Competition and specified in RFC 9106, combines data-independent and data-dependent memory access. Requiring a large block of memory makes parallel attacks on GPUs and ASICs much more expensive. It is the current recommended choice for new systems.

No hashing scheme saves a genuinely weak password. If the password is in the first million guesses, a slow hash only delays the inevitable.

## Mathematical Explanation

For an unsalted hash, an attacker computes $H(w)$ once per candidate $w$ and compares with the stored digest. With a salt $s$, the computation becomes $H(s \| w)$, so the table must be rebuilt for each salt.

PBKDF2 with $c$ iterations costs approximately $c$ times one hash evaluation:

\[
\text{DK} = \text{PRF}(P, S \oplus \text{INT}(1)) \oplus \cdots \oplus \text{PRF}(P, S \oplus \text{INT}(c))
\]

Argon2id adds a memory cost $m$ and parallelism $p$; the area-time cost of an attack scales with $m \times t$, where $t$ is the number of passes.

Password entropy is $E = \log_2 N$ bits for a password chosen uniformly from $N$ possibilities. A password from a list of 1000 words has about 10 bits, which is far below what any work factor can rescue.

## Security Analysis

The defensive design follows from the measurements. Use a unique random salt per password, at least 16 bytes. Use Argon2id with parameters tuned to the deployment, or PBKDF2-HMAC-SHA256 with a high iteration count where Argon2 is unavailable. Store the algorithm identifier, parameters, salt, and hash together so verification is reproducible and future migrations are possible.

Never use a raw hash of a password. Never reuse a salt. Do not rely on hiding the salt. Consider a pepper, a secret value stored outside the database, as an additional layer; see [[Pepper]].

## Verification

Confirm four results. First, all four schemes recover the target password from the small list. Second, the raw hash has the highest guessing rate. Third, increasing the PBKDF2 iteration count reduces the rate. Fourth, the salted lookup fails while the unsalted lookup succeeds. Store the measured rates in your notes with the hardware description.

## Common Errors

- Argon2 verification always fails because the salt or parameters differ between creation and checking. Store them with the hash.
- An iteration count so high that legitimate logins take seconds. Tune to a target verification time, typically well under one second.
- Confusing a salt with a pepper. A salt is public and per-user; a pepper is secret and usually shared.
- Believing the lab proves a password is strong. The candidate list is tiny; real attacks use far larger lists.

## Troubleshooting

Print the encoded hash with algorithm and parameters to confirm what will be needed for verification. If timing results are noisy, increase the candidate list to 20 words and report the average of several runs.

## Cleanup

```bash
rm -f *
cd ~
```

Run only inside the isolated lab directory.

## Knowledge Check

1. Why is SHA-256 unsuitable for password storage?
2. What problem does a per-user salt solve?
3. Why is Argon2id preferred over PBKDF2 for new systems?
4. Can a slow hash rescue a password that appears in a small dictionary?

Answers: (1) it is fast, so guesses are cheap; (2) it prevents reuse of precomputed tables and hides shared passwords; (3) its memory hardness raises the cost of parallel hardware attacks; (4) no, it only slows the attack.

## References

- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — Hynek Schlawack, current. Accessed 2026-11-24.
