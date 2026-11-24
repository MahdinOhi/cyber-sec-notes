---
title: Rainbow Tables
aliases:
  - Time-Memory Trade-Off Tables
  - Precomputed Hash Tables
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

# Rainbow Tables

> [!info]+ Key idea
>
> A rainbow table is a precomputed structure that trades disk space for guessing speed when reversing unsalted hashes. Unique salts make one table useless across accounts, which is the main reason modern systems salt every password.

> [!warning]+ Authorized environments only
>
> This note uses only hashes generated locally from dummy strings. It does not provide or link to real tables, and it does not use breached data. The technique is explained so that the defensive value of salting and memory-hard hashing is clear.

## Introduction

If a service stores `MD5(password)` with no salt, the mapping from password to digest is the same everywhere. An attacker can compute the digests of a large wordlist once, store them in a table, and reverse any matching digest with a single lookup. The precomputation may take hours or days, but it is paid once and reused against every target that uses the same hash function.

A simple table of every candidate and its digest consumes a lot of storage. A rainbow table is a more compact way to store the same information using a time-memory trade-off. It stores chains of values rather than every pair, saving space at the cost of some work during lookup. The concept was introduced by Martin Hellman and refined by Philippe Oechslin, who named the chain structure a rainbow table because different reduction functions give each column a different colour in diagrams.

Rainbow tables were a serious threat against unsalted Windows LAN Manager hashes and early web applications that used fast unsalted hashes. Their practical importance has declined because most systems now salt, and because GPUs make direct guessing cheap for fast hashes. They remain a standard teaching example of why salts and slow KDFs matter.

## Fundamentals of the time-memory trade-off

A plain lookup table stores pairs of the form (digest, password). With N candidates, storage is proportional to N and lookup is constant time. A brute-force attack stores nothing and takes time proportional to N. A time-memory trade-off sits between these extremes.

Hellman's idea was to build chains. A reduction function R maps a digest back into the space of candidate passwords; it is not the inverse of the hash, just a deterministic way to produce a new candidate. Starting from a candidate, you hash it, reduce the digest to a new candidate, hash that, and so on. You store only the start and end of each chain.

To look up a target digest, you apply the same hash-reduce steps and check whether each value appears as a chain endpoint. When you find an endpoint, you rebuild the chain from its start and look for the target digest along the way. This costs computation during lookup but stores far fewer entries.

Oechslin's improvement was to use a different reduction function at each position in the chain. This reduces the chance that two chains merge and makes the structure more efficient. The sequence of different reduction functions is what gives the table its name.

## How chains work

Consider a tiny illustrative example. Let H be a hash function and let R1, R2, and R3 be reduction functions for positions one, two, and three. A chain begins with a candidate p0:

p0 → H(p0) → R1 → p1 → H(p1) → R2 → p2 → H(p2) → R3 → p3

The table stores only (p0, p3). To find a password whose digest equals some target d, you compute R3(d) and look for that value as an endpoint. If found, you regenerate the chain from the stored start and check each digest against d. If not, you compute H(R3(d)), reduce with R2, and look again, moving backward through the positions.

False alarms happen when a digest matches an endpoint but the target is not actually in that chain. Regenerating the chain and checking each step resolves the ambiguity. Chain merges happen when two starting points eventually produce the same value, which wastes storage; choosing distinct reduction functions and enough tables reduces this.

The following diagram shows the chain structure conceptually.

```mermaid
flowchart LR
    P0["Start candidate"] --> H1["Hash"]
    H1 --> R1["Reduce one"]
    R1 --> P1["Next candidate"]
    P1 --> H2["Hash"]
    H2 --> R2["Reduce two"]
    R2 --> P2["Next candidate"]
    P2 --> H3["Hash"]
    H3 --> R3["Reduce three"]
    R3 --> END["Stored endpoint"]
    END --> STORE["Table stores start and end only"]
```

## Why salts defeat rainbow tables

A rainbow table is built for one hash function and one salt assumption. If every account uses a different random salt, the derivation is effectively a different function per account. A table built for one salt does not apply to another. To attack a database of a million uniquely salted accounts, the attacker would need a million tables, which is far more expensive than guessing directly.

This is the central lesson: salt does not slow down a single guess, but it destroys amortisation. The cost that a table pays once now has to be paid for every account. See [[Salting]] for the details.

A memory-hard KDF adds a second barrier. Even if an attacker built a table, each derivation would require tens of megabytes of memory and significant time, making precomputation impractical. See [[Password-Hashing]].

A pepper adds a third barrier. If the secret is not in the database, the attacker cannot build a table without it. See [[Peppering]].

## Practical considerations in the lab

This vault does not include real rainbow tables or links to them. For a safe learning exercise, you can build a tiny illustrative table for a toy hash so that the mechanism is visible. The following Python code uses the standard library only, applies a deliberately weak custom hash for demonstration, and uses dummy inputs. It is an educational reimplementation, not a tool for real use.

```python
# Educational toy: a tiny "hash" and a reduction function.
def tiny_hash(text: str) -> int:
    return sum(bytearray(text.encode("ascii"))) % 997

def reduce_value(value: int) -> str:
    return "lab" + str(value % 1000)

start = "lab7"
chain = [start]
current = start
for _ in range(3):
    current = reduce_value(tiny_hash(current))
    chain.append(current)

print(" -> ".join(chain))
print("stored pair:", chain[0], chain[-1])
```

The output is a short chain of dummy strings and the stored start-end pair. It demonstrates the structure without producing anything usable against a real hash. In a real table, the hash would be cryptographic, the chains would be thousands of steps long, and the wordlist would be large.

To confirm that unique salts break reuse, generate two digests for the same dummy password with different salts:

```python
import hashlib

password = b"lab-only-dummy-1"
for salt in (b"saltA", b"saltB"):
    digest = hashlib.sha256(salt + password).hexdigest()
    print(salt.decode(), digest)
```

The two digests differ, so a precomputation for one salt cannot be reused for the other. This is the property that makes tables impractical against properly salted stores.

## Security analysis

### Attack surface

Rainbow tables apply only when the attacker can precompute against a known, unsalted function. They are most dangerous against legacy systems, unsalted fast hashes, and hashes of short fixed structure such as old LAN Manager password halves.

### Prerequisites and mechanism

The attacker needs the hash function, a candidate space, storage for the tables, and time to build them. They also need the target digest to be unsalted or salted with a known constant. The attack succeeds when the password lies in the precomputed space.

### Impact

For an unsalted fast hash, a table turns a long guessing campaign into a quick lookup, which can expose most accounts in a breached database. This is a historical reason for the widespread adoption of salting.

### Detection

Table use is offline and leaves no trace. Detection is the same as for any offline cracking: watch for exfiltration of the verifier store. A defensive audit that finds unsalted hashes should treat them as already compromised.

### Prevention and mitigation

Use a unique random salt per password, a memory-hard KDF with strong parameters, and a pepper where practical. Migrate legacy unsalted hashes, forcing password resets where necessary. Never store passwords in plaintext or with fast general-purpose hashes.

### Limitations

Tables require substantial precomputation and storage. They are ineffective against unique salts, peppers, and memory-hard KDFs. They also only cover the candidate space they were built for, so a password outside that list will not be found. GPUs have reduced their relative advantage because direct guessing is now very fast for unsalted hashes.

## Advanced topics

### Distinguished points

Large table implementations use distinguished points to simplify endpoint lookup. A distinguished point is a value with a easily tested property, such as a fixed number of leading zero bits. Chains are stored only when they reach such a point, which reduces the number of lookups needed during a search and helps detect merges. This is an implementation detail rather than a defensive concern.

### Table construction cost

The work to build a table is proportional to the total number of chain steps. A table that covers a large alphabet and long passwords can require enormous computation even before it is used. This is why tables historically targeted limited spaces such as uppercase letters and digits up to a certain length.

### Relationship to GPU cracking

Modern GPU tools often make tables unnecessary for fast hashes: brute force and rule-based attacks reach the same candidates quickly without precomputation. Tables still matter when the same hash type is encountered repeatedly and the attacker wants instant lookups, or when the hashing is moderately expensive but the candidate space is small. For memory-hard KDFs, both tables and direct guessing become impractical.

### Defensive auditing

A credential audit should check every stored verifier for the presence of a unique salt and a modern KDF identifier. Any record lacking those properties should be flagged for migration. This can be done with a query over the algorithm column without exposing the verifiers themselves.

## Anatomy of a table build

Understanding the construction cost shows why tables are less attractive today. Building a table requires choosing a candidate space, a hash function, a chain length, and a number of tables. The chain length controls the probability that a given password appears in some chain; longer chains improve coverage but increase build time and lookup work.

For each starting point, the builder repeatedly hashes and reduces until a chain of the chosen length is complete. Only the first and last values are stored. The total work is roughly the number of chains multiplied by the chain length, while storage is proportional to the number of chains. This is the trade-off: more storage reduces lookup time, more computation increases coverage.

Reduction functions must map a digest into the candidate space. For a space of eight-character lowercase strings, a reduction might interpret part of the digest as a number and convert it into letters. The exact mapping is not cryptographically important, but it must be deterministic and should spread values uniformly to avoid collisions.

During lookup, the attacker walks backward from the target digest through the reduction functions, checking each intermediate value against the stored endpoints. When an endpoint matches, the chain is regenerated from its start and each digest is compared with the target. A regeneration that does not contain the target is a false alarm, which is expected and handled by continuing the search.

## Why modern systems are resistant

Three independent properties make tables impractical against a well-designed store.

Unique salts change the hash function per account. A table built for one salt cannot be used for another, so the attacker would need a separate table per user. The cost of building them usually exceeds the cost of direct guessing.

A memory-hard KDF makes each chain step expensive in both time and memory. Tables rely on being able to compute many chains cheaply once; a function that needs tens of megabytes per evaluation makes precomputation prohibitive.

A pepper held outside the database means the attacker does not know the full function even if they have the table-building software. Without the pepper, every derived value is wrong.

Legacy systems that store unsalted fast hashes have none of these properties, which is why they were the main target of table attacks. An audit that finds such hashes should treat them as compromised and plan a reset.

## Practical defensive validation

A lab can demonstrate the resistance without building a real table. Generate one hash with a fixed salt and one with a unique salt for the same dummy password. Build a tiny lookup structure for the fixed-salt case using a small candidate list. Show that it finds the password. Then show that the same structure fails for the unique-salt case, even though the password is identical.

Repeat with a memory-hard KDF and observe that even the fixed-salt case becomes slow enough to discourage the exercise. This is the practical lesson: the salt removes reuse, and the KDF raises the cost of everything else.

Never construct a table from real passwords or download one. The toy example described earlier is sufficient to understand the mechanism, and it uses only dummy strings.

## Common misconceptions

Rainbow tables are not a kind of cracking software. They are data structures built for a specific hash function and candidate space. A tool that uses tables is only as good as the tables available for that hash type.

A table does not crack every password. It only reveals passwords inside the precomputed space. A password with a character outside the alphabet or longer than the assumed length will not be found.

Salting does not make tables theoretically impossible. An attacker could build one per salt. The point is that doing so is usually more expensive than guessing directly, which is enough to make the attack unattractive.

GPU cracking has not made tables obsolete in every case, but it has reduced their advantage for fast hashes. A direct attack with a good wordlist often reaches the same candidates faster than a table lookup plus chain regeneration.

## Summary

Rainbow tables are a time-memory trade-off that precomputes chains of hash and reduction steps, storing only endpoints to save space. They reverse unsalted fast hashes quickly and were a major historical threat. Unique random salts make one table useless across accounts, and memory-hard KDFs plus peppers make precomputation impractical. Treat any unsalted hash in a store as compromised and migrate it. Keep all demonstrations local and dummy.

## Related notes

- [[Salting]]
- [[Password-Hashing]]
- [[Peppering]]
- [[Dictionary-Attacks]]
- [[Brute-Force-Attacks]]

## References

- ["Rainbow" table](https://en.wikipedia.org/wiki/Rainbow_table) — overview of the Oechslin construction, current. Accessed 2026-11-25.
- [A Cryptanalytic Time-Memory Trade-Off](https://doi.org/10.1109/TIT.1980.1056220) — M. Hellman, IEEE Transactions on Information Theory, 1980. Accessed 2026-11-25.
- [Making a Faster Cryptanalytic Time-Memory Trade-Off](https://doi.org/10.1007/978-3-540-45146-4_36) — P. Oechslin, CRYPTO 2003. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Password Security: A Case History](https://doi.org/10.1145/359146.359148) — R. Morris and K. Thompson, Communications of the ACM, 1979. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
