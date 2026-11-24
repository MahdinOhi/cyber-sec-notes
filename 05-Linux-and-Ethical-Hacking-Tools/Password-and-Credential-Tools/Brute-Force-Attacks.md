---
title: Brute-Force Attacks
aliases:
  - Exhaustive Password Search
  - Brute Forcing Passwords
tags:
  - linux
  - passwords
  - attack-technique
  - authorized-lab
type: attack-technique
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Brute-Force Attacks

> [!info]+ Key idea
>
> A brute-force attack tries every string in a defined keyspace until a match is found. Its cost grows exponentially with password length, which makes it decisive against short passwords and infeasible against long random ones.

> [!warning]+ Authorized environments only
>
> Every demonstration here uses hashes generated locally from dummy strings and wordlists created in the lab. Never brute-force real accounts, real hashes, or data from a breach. Online brute force against a system you do not own is illegal and noisy; offline work stays on your own machine.

## Introduction

Brute force is the simplest search strategy: enumerate candidates in order and test each one. For passwords drawn from an alphabet of size a with length k, the number of candidates is a to the power of k. If lowercase letters only are allowed, a is 26; if uppercase, lowercase, digits, and symbols are allowed, a can be 94 or more.

The technique is old because the idea is obvious. What has changed is the speed at which candidates can be tested. Graphics processors and special-purpose hardware can evaluate billions of fast hashes per second, which brings passwords of eight or nine characters within reach when the hash is unsalted and fast. Against a memory-hard KDF with strong parameters, the same hardware may manage only thousands of guesses per second, and brute force becomes impractical beyond a few characters.

Brute force is rarely the first attack an experienced practitioner tries. Dictionary, rule-based, and mask attacks exploit human behaviour and find most weak passwords far sooner. Brute force is the final step when smarter strategies have failed, or the first step when a password is known to be short and random, such as a generated four-digit PIN.

## Fundamentals of the search

The search space for a fixed length and alphabet is a power. Adding one character to the length multiplies the space by a; adding one character to the alphabet also multiplies it by a. This is why length is the dominant variable.

For a lowercase-only password of length 6, there are 26^6, about 309 million candidates. On a fast hash at ten billion guesses per second that is a fraction of a second, assuming the hardware and implementation can sustain that rate. At ten thousand guesses per second against a memory-hard KDF, it is roughly 8.6 hours on one machine. With a 12-character alphabet the numbers change dramatically: 62^8 is about 2.2 times ten to the power of 14, which is roughly six hours at ten billion per second and many millennia at ten thousand per second.

These figures are calculations from the formula, not benchmarks from this vault. They assume uniform candidates and a constant rate, which real attacks only approximate. They are useful for seeing the exponential shape.

The average time to find a password is half the keyspace if candidates are tested in random order or if the target is uniformly distributed. For a smart ordering, the expected time is shorter because likely candidates come first. An exhaustive search that completes without a match is said to be exhausted; this is a normal outcome, not an error.

## Technical internals

A brute-force tool has three components: a candidate generator, a derivation engine, and a comparison step.

The generator enumerates positions in a mixed-radix counter. Think of an odometer where each wheel cycles through the alphabet. The rightmost position advances fastest, and a carry moves to the next position when it wraps. Increment mode starts at a minimum length and increases up to a maximum, so that shorter passwords are tried first.

The derivation engine computes the hash or KDF for each candidate. In GPU tools, thousands of candidates are processed in parallel across many cores. The kernel running on the device holds the algorithm logic, while the host feeds batches of candidates and collects matches. Data transfer between host and device is a bottleneck for small attacks, so tools use large batches.

The comparison step checks the derived value against the target. Optimisations such as bitmaps let the engine discard most candidates quickly when many targets are loaded. A salt or a pepper changes the derivation but not the search structure.

The following diagram shows the loop.

```mermaid
flowchart TD
    START["Initialise alphabet and length"] --> GEN["Generate next candidate"]
    GEN --> DERIVE["Derive verifier with KDF"]
    DERIVE --> COMPARE{"Matches target"}
    COMPARE -->|"Yes"| FOUND["Record recovered password"]
    COMPARE -->|"No"| NEXT{"Keyspace exhausted"}
    NEXT -->|"No"| GEN
    NEXT -->|"Yes"| END["Stop with no result"]
```

## Practical example in an authorized lab

The following Python generator prints brute-force candidates for a tiny dummy alphabet and length. It does not hash anything and cannot recover a real password; its purpose is to make the enumeration order concrete.

```python
import itertools

alphabet = "ab"
for length in (1, 2, 3):
    for tuple_chars in itertools.product(alphabet, repeat=length):
        print("".join(tuple_chars))
```

The output is `a`, `b`, `aa`, `ab`, `ba`, `bb`, and so on. An attacker with a real tool would feed each string into a KDF and compare the result with a target verifier.

For a genuine offline exercise, generate a test hash locally and confirm the candidate. The following computes a hash for the dummy string `abc` and then tests the three-letter lowercase space.

```python
import hashlib
from itertools import product
from string import ascii_lowercase

target = hashlib.sha256(b"abc").hexdigest()
print("target:", target)

found = None
for length in (1, 2, 3):
    for chars in product(ascii_lowercase[:3], repeat=length):
        candidate = "".join(chars)
        if hashlib.sha256(candidate.encode()).hexdigest() == target:
            found = candidate
            break
    if found:
        break
print("recovered:", found)
```

This is an educational reimplementation of the search loop using the standard library, not a tool you should use for real work. It uses a three-letter alphabet so that it finishes instantly. A maintained tool such as Hashcat is far faster and supports many hash formats and attack modes. See [[Hashcat-Overview]] and [[Mask-Mode]] for the tool-specific treatment.

For a tool-based lab, a minimal generated-hash file can be created as follows:

```bash
printf 'bc22cbf4321de43bb8b8fcaac67a31ce2289be6684953cee88b495dbf1c81287\n' > lab-md5.hash
```

That value was generated locally from the dummy password `lab-only-dummy-1` with Python's `hashlib` on 2026-11-25. It corresponds to Hashcat mode 0 for MD5 in current version lists. A mask that matches the dummy password's length would be a wide search, so this particular hash is better used with dictionary and rule attacks; brute force is demonstrated by the small Python example above.

## Security analysis

### Attack prerequisites

Offline brute force requires the verifier and knowledge of the algorithm. Online brute force requires only a login endpoint but is limited by rate controls and is visible in logs. The attacker also needs enough time and hardware to cover the expected keyspace.

### Mechanism and impact

The attack succeeds when the password lies inside the searched keyspace and the search reaches it before the attacker gives up. Short passwords, low-entropy PINs, and passwords drawn from small alphabets are vulnerable. The impact is account takeover, followed by lateral movement or data access depending on the account.

### Detection

Online brute force is visible as many failed logins from one source or across many accounts. Rate limiting and logging make detection straightforward. Offline brute force leaves no trace after the verifier database is stolen, so detection focuses on the exfiltration itself. Monitor bulk reads of credential tables, unusual database connections, and large outbound transfers.

### Prevention and mitigation

Use long passwords with high entropy, preferably generated by a password manager. Store verifiers with a slow memory-hard KDF so that each guess is expensive. Add a pepper so that database-only theft is insufficient. Enforce multi-factor authentication so that a recovered password is not enough. Rate-limit and monitor the online path.

### Limitations

Brute force is exponential and quickly becomes infeasible as length grows. It also assumes the password is drawn from the searched alphabet, which is often false for human passwords that include patterns. Attackers therefore use smarter orderings first and reserve exhaustive search for short or well-understood spaces.

## Advanced topics

### Increment mode and keyspace ordering

Increment mode tries length 1, then 2, and so on up to a maximum. This is correct because shorter passwords are more common and cheaper to test. Some tools support incrementing from right to left for special cases. The total candidates for lengths 1 through m is the sum of a to the k for k from 1 to m, which is dominated by the final term.

### Markov and probabilistic ordering

Pure brute force ignores the fact that some strings are much more likely than others. Markov models learn character-transition probabilities and generate likely strings first. This does not change the total keyspace but dramatically reduces the expected time for human-chosen passwords. In Hashcat, mask attacks use Markov chaining by default; the `--markov-disable` option emulates classic brute force.

### Hardware limits

GPU throughput depends on the algorithm. Fast hashes such as MD5 can saturate memory bandwidth and arithmetic units, reaching enormous rates. Memory-hard KDFs such as Argon2 constrain the number of concurrent guesses because each needs a block of RAM. An attacker with a large botnet can still parallelise across machines, which is why memory hardness narrows rather than eliminates the gap.

### Interaction with salts and peppers

A unique salt does not change the cost of brute-forcing one account; it prevents amortisation across accounts. A pepper, when stored outside the database, can stop the attack entirely for a database-only theft. Understanding this distinction prevents the common mistake of claiming that salting makes brute force impossible.

## Worked keyspace calculations

Numbers make the exponential behaviour concrete. The following table uses the formula a to the power of k for a few alphabets and lengths. These are arithmetic results, not benchmark measurements.

| Alphabet size | Length 4 | Length 6 | Length 8 | Length 10 |
|---|---|---|---|---|
| 10 digits | 10,000 | 1,000,000 | 100,000,000 | 10,000,000,000 |
| 26 lowercase | 456,976 | 308,915,776 | about 2.1e11 | about 1.4e14 |
| 62 mixed | 14,776,336 | about 5.7e10 | about 2.2e14 | about 8.4e17 |
| 94 printable | about 7.8e7 | about 6.9e11 | about 6.1e15 | about 5.4e19 |

A four-digit PIN has only ten thousand possibilities, which is why it is recovered almost instantly against a fast hash and remains feasible against a slow KDF. An eight-character mixed-alphabet password has roughly two hundred trillion possibilities, which is out of reach for exhaustive search on a fast hash within a reasonable time and completely out of reach with a memory-hard KDF.

Increment mode changes the total from a single power to the sum of powers up to the maximum length. For digits with a maximum of six, the sum is 1,111,110 candidates, dominated by the six-digit term. This is why setting a high maximum in a mask is not much more expensive than setting the maximum alone, provided shorter lengths are included.

The average search length is half the space when the target is uniformly distributed and candidates are ordered without bias. If a smart ordering is used, the target may be found much earlier. An attack that reaches the end without a match is exhausted; the order of candidates does not change the total work, only the expected time to success.

## Where brute force fits in a toolkit

An attacker normally reaches brute force after other strategies. Dictionary attacks exploit common choices, rules exploit predictable modifications, and masks exploit known structure. Each of these has a much higher hit rate per candidate than pure random enumeration. Brute force becomes relevant in three situations: the password is known to be short, the password is known to be randomly generated from a small alphabet, or all smarter strategies have been exhausted and the remaining budget allows it.

For a defender, this ordering is useful. If a password falls to a dictionary or rule attack, the problem is password choice. If it only falls to an exhaustive search of a short space, the problem is length. The remediation differs: screening and user education address the first, while minimum length and generated passwords address the second.

## Common misconceptions

More hardware does not make an exponential problem disappear. Doubling the number of machines halves the expected time, which is a linear improvement against an exponential function. Going from eight to nine lowercase characters multiplies the space by 26, so it would take twenty-six times as many machines to keep the same runtime.

A failed exhaustive search does not prove the password is strong. It proves only that the password was outside the searched alphabet and length range. A word with a symbol outside the mask would evade the search while still being weak.

A fast hash makes brute force look deceptively easy in a lab. Repeating the same exercise against Argon2id with a realistic memory cost shows the intended effect of the KDF. Always record which hash mode produced a given rate.

## Defensive implications in practice

Choose a minimum length that puts exhaustive search out of reach for the expected attacker budget. Twelve characters from a broad alphabet is a common floor for user-chosen passwords, and more is better for privileged accounts. Allow longer generated passwords so that password managers are not constrained.

Benchmark the verifier cost on production-like hardware and record the result. A KDF parameter that exists only in documentation provides no protection. Combine it with rate limiting so that an online attacker cannot outsource the work to your own servers.

Treat any password that falls to a short exhaustive search as a design failure. The remedy is not another composition rule but a longer, randomly generated secret and a second factor.

## Recording results honestly

A lab report should distinguish three things: the command that was run, the output that was observed, and the interpretation. Copying a sample output block from documentation into a report is not acceptable because it misrepresents evidence. Record the tool version, hash mode, hardware, candidate count, elapsed time, and the observed status line from your own run. If a value was calculated from a formula, label it as a calculation rather than a measurement.

This discipline also helps when comparing algorithms. A rate measured against MD5 says nothing about Argon2id on the same host. A rate measured against a memory-hard KDF is meaningful only with the memory cost, iteration count, and parallelism recorded alongside it. Without those fields, the number cannot be reproduced or compared, and the conclusion drawn from it is unreliable.

## Summary

Brute force enumerates a keyspace and is exponential in password length. It is effective against short passwords and fast hashes, and impractical against long passwords protected by a memory-hard KDF. The search loop has a generator, a derivation engine, and a comparison step, with increment mode trying shorter lengths first. Defences are high-entropy passwords, slow salted KDFs with peppers, multi-factor authentication, and rate limiting. Practise only with locally generated hashes and dummy data.

## Related notes

- [[Dictionary-Attacks]]
- [[Mask-Attacks]]
- [[Password-Entropy]]
- [[Password-Hashing]]
- [[Attack-Modes]]

## References

- [Hashcat Wiki — attack modes](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [Password Security: A Case History](https://doi.org/10.1145/359146.359148) — R. Morris and K. Thompson, Communications of the ACM, 1979. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-25.
