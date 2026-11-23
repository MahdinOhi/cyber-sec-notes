---
title: Memory-Hard Functions
aliases:
  - Memory Hard Function
  - Memory-Hard KDF
tags:
  - cryptography
  - passwords
  - kdf
  - hardware
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Memory-Hard Functions

> [!info]+ Key idea
>
> A memory-hard function requires a large working set of RAM to compute efficiently. This makes password guessing expensive on GPUs and custom ASICs, because those devices have abundant compute but relatively little fast memory per core. Argon2 and scrypt are the leading examples.

Password hashing must remain expensive even against an attacker with specialised hardware. Purely time-hard functions such as PBKDF2 can be accelerated dramatically by GPUs and ASICs, because the underlying arithmetic is simple and highly parallel. Memory-hard functions change the economics by forcing each guess to allocate and repeatedly access a large block of memory. The cost of that memory is a physical constraint that does not improve as quickly as transistor density.

This note explains the concept of memory hardness, the time-memory trade-off, the designs that have been proposed, and the practical limits of the idea. [[Work-Factors]] covers parameter selection, [[scrypt]] and [[Argon2]] cover the two dominant implementations, and [[Password-Cracking-Fundamentals]] describes the attacker's perspective.

## Why hardware changes the game

A general-purpose CPU is designed to be good at many tasks. A GPU contains thousands of simple cores optimised for massively parallel arithmetic. An application-specific integrated circuit (ASIC) can be even more efficient for one fixed computation. For a function like PBKDF2-HMAC-SHA-256, which is a long chain of simple, mostly independent operations across many guesses, a GPU can evaluate thousands of guesses in parallel at far lower cost per guess than a CPU.

The defender, however, runs one hash per login on a general-purpose server. The attacker runs billions of guesses. If the function's cost is only arithmetic, the attacker's specialised hardware gives a large advantage. Memory hardness aims to remove that advantage by making memory capacity and bandwidth the bottleneck. A GPU with 16 GiB of memory can hold only a limited number of 64 MiB workspaces; an ASIC must include large amounts of expensive RAM on chip or pay for external memory bandwidth.

## Defining memory hardness

Informally, a function is memory-hard if any algorithm that computes it with significantly less memory must pay a disproportionate penalty in time. Two common measures are used.

Memory capacity hardness asks: how much memory must any implementation allocate? A function with capacity $m$ requires roughly $m$ bytes of storage at some point during computation.

Cumulative memory complexity, sometimes called memory-bandwidth hardness, asks: how much memory is accessed over the whole computation, integrated over time? This captures functions that repeatedly read and write a large workspace, which may be vulnerable to an attacker who stores only a fraction and recomputes the rest.

The formal study uses pebbling games from complexity theory. A computation is modelled as a directed acyclic graph whose nodes are intermediate values. A "pebble" represents a value held in memory. The question is how many pebbles are needed to evaluate the graph, and what happens if the adversary uses fewer pebbles and recomputes values. [[Computational-Complexity-in-Cryptography]] in Module 1 introduces the relevant language.

## Time-memory trade-offs

An attacker is not forced to allocate the full memory. They can store a fraction of the workspace and recompute missing blocks when needed. This is a time-memory trade-off (TMTO). The relevant metric is the time-area product: the product of the area (memory and compute hardware) and the time needed for one guess. A good memory-hard function keeps this product high even when the attacker uses less memory.

For scrypt's ROMix, the best-known trade-offs require the attacker to store about half the memory and accept a modest time increase, which is why scrypt is considered memory-hard but not optimally so. For Argon2i, published attacks reduce the time-area product by factors of roughly 2 to 5 depending on the number of passes and memory size. RFC 9106 Section 7.2 summarises the best-known trade-off attacks and states that to completely prevent a specific class of trade-off, the number of passes must exceed the binary logarithm of memory minus 26. Argon2d and Argon2id have smaller known trade-off factors, around 1.33 for the ranking attack.

These numbers do not make the functions insecure. They mean that the effective memory cost is somewhat lower than the nominal parameter suggests. When tuning work factors, choose memory with a margin rather than exactly at the published minimum.

## Data dependence and side channels

Memory access patterns can be either data-dependent or data-independent. This distinction defines the Argon2 variants.

Data-dependent access means the next memory block to read depends on values computed from the password. This is good for resisting trade-off attacks, because an attacker cannot precompute the access pattern without computing the values. It is bad for side-channel resistance, because the memory addresses leak information about secrets through cache timing. Argon2d uses data-dependent access and is intended for proof-of-work and cryptocurrencies, where the attacker does not get to observe the victim's cache.

Data-independent access means the memory addresses are fixed by public parameters and do not depend on the password. This protects against cache-timing attacks but makes trade-off attacks easier, because an attacker can precompute index sequences. Argon2i uses data-independent access.

Argon2id combines them: it behaves like Argon2i for the first half of the first pass over memory and like Argon2d for the rest. This gives side-channel protection during the phase where the memory is being filled with password-dependent data, and strong trade-off resistance afterwards. RFC 9106 requires Argon2id support and recommends it as the default for password hashing; see [[Argon2id]].

scrypt uses data-independent access patterns in its ROMix construction, which gives it side-channel resistance similar to Argon2i.

## Major designs

scrypt, specified in RFC 7914, was one of the first widely deployed memory-hard KDFs. It builds a large pseudorandom vector using Salsa20/8, then repeatedly reads and updates randomly chosen positions through the ROMix function. Its memory use is approximately $128Nr$ bytes. It is used in password managers, cryptocurrency key derivation, and some operating systems. [[scrypt]] explains the algorithm.

Argon2, standardised as RFC 9106, was the winner of the 2015 Password Hashing Competition. It fills a matrix of 1 KiB blocks using a compression function based on BLAKE2b, with the three variants described above. It is the current recommended choice for new systems. [[Argon2]] provides the internals.

Balloon hashing, proposed by Boneh, Corrigan-Gibbs, and Schechter in 2016, provides a provable security reduction against sequential attacks and is simple to implement. It is a theoretical alternative rather than a common deployment choice.

Catena and its variants were submitted to the Password Hashing Competition and influenced later designs. They are not widely deployed today.

Lyra2 and its successors were also competition entrants with memory-hard properties. Again, Argon2 and scrypt dominate practice.

## What memory hardness does not solve

Memory hardness does not eliminate GPU or ASIC attacks; it raises their cost. Attackers with large memory resources still benefit from parallelism. A well-funded attacker can buy or rent machines with terabytes of RAM, and cloud instances with high memory are available.

It does not fix weak passwords. A password with 20 bits of entropy can still be guessed quickly if the cost per guess is only a fraction of a second. Memory hardness multiplies the cost, but entropy is the exponential factor.

It does not protect against side-channel attacks in all modes. Argon2d is explicitly not suitable when an attacker can observe cache behaviour on the same machine. Choosing Argon2id matters.

It does not make the function suitable for every environment. A memory requirement of 2 GiB per hash, as in RFC 9106's first recommended Argon2id profile, is impossible in many embedded or high-throughput server settings. The second recommended profile uses 64 MiB, and OWASP lists minimums as low as 7 to 46 MiB. These are engineering compromises, not changes to the underlying security goal.

Finally, memory hardness can create a denial-of-service risk for the defender. If each login allocates a large workspace, an attacker who floods the login endpoint can exhaust server memory. Rate limiting and concurrency caps are necessary; see [[Work-Factors]].

## Measuring memory cost

For scrypt the relationship is explicit:

$$
M_{\text{scrypt}} = 128 \cdot N \cdot r \ \text{bytes}
$$

With $N = 2^{15}$, $r = 8$, memory is $128 \cdot 32768 \cdot 8 = 33{,}554{,}432$ bytes, or 32 MiB.

For Argon2 the memory parameter $m$ is given directly in kibibytes, so $m = 65536$ means 64 MiB. RFC 9106 rounds $m$ down to a multiple of $4p$ blocks, so the effective value may be slightly smaller than requested.

These are per-hash values. Total server memory under concurrency is roughly:

$$
M_{\text{total}} \approx c \cdot M_{\text{per hash}}
$$

where $c$ is the number of concurrent hash operations. A 64 MiB hash with 100 concurrent logins needs about 6.4 GiB just for the hashing workspaces.

## Selecting a memory-hard function

Use Argon2id for new password storage where the library is available. It has the strongest combination of side-channel resistance and trade-off resistance, is an RFC, and is supported by maintained libraries including `argon2-cffi`, libsodium, and recent versions of OpenSSL.

Use scrypt where Argon2 is unavailable, such as certain FIPS-constrained or legacy environments. It is standardised in RFC 7914 and widely supported. [[Work-Factors]] gives current parameter suggestions.

Use PBKDF2 only when compliance requires a FIPS-validated implementation, and then with a high iteration count. It is not memory-hard.

Do not use bcrypt for new systems. Its memory footprint is small and its input length limit creates additional problems; [[bcrypt]] explains why.

## Summary

Memory-hard functions make password guessing expensive by requiring large RAM workspaces, reducing the advantage of GPUs and ASICs. The key concepts are memory capacity, cumulative memory complexity, time-memory trade-offs, and data-dependent versus data-independent access. scrypt and Argon2 are the leading designs, with Argon2id the recommended default. Memory hardness is not a substitute for password entropy, careful parameters, side-channel awareness, and rate limiting, and it can itself create server-side resource pressures.

## The pebbling model in more detail

Pebbling games give a way to reason about memory hardness formally. Imagine a directed acyclic graph where each node is an intermediate value and edges indicate which values are needed to compute the next one. A pebble placed on a node means that value is currently stored in memory. To compute a node, all its predecessors must have pebbles. The question is how many pebbles are needed to reach the final node, and what happens if the player is allowed only a limited number.

A function is capacity-hard if any pebbling of its computation graph needs a number of pebbles proportional to a parameter $m$. It is depth-robust if an attacker who uses fewer pebbles must take much longer because of the recomputation required. Argon2's design aims for both properties, and its reference block selection is intended to make the graph depth-robust.

The theory matters because it explains why simply writing a large array is not enough. A function that fills memory once and then uses only a few values can be computed with much less memory by recomputing the array when needed. A memory-hard design forces random, repeated access to the array so that skipping storage causes substantial extra work. [[Computational-Complexity-in-Cryptography]] in Module 1 introduces the complexity background.

## Graph-based and other designs

Balloon hashing uses a graph in which each new block depends on a pseudo-random earlier block plus the previous block. It has a proof of memory hardness against sequential attacks and is simple enough to implement from a short specification. It has seen less deployment than Argon2 but remains a useful reference point.

Catena was another competition entry with a formal structure based on a stack of bit-reversal graphs. Lyra2 used a duplex-based construction and a triangular memory layout. Both influenced later thinking, but neither achieved the library support that Argon2 enjoys.

The practical lesson from this variety is that memory hardness is a design goal, not a single algorithm. When evaluating a new proposal, ask what graph it uses, what the best-known trade-off attack is, and whether the parameters are expressed in a way that can be benchmarked. A claim of GPU resistance without a trade-off analysis is not sufficient.

## Memory bandwidth versus capacity

Two physical resources matter. Capacity is how much RAM can be allocated; bandwidth is how quickly it can be read and written. A design that allocates a large array but touches it only a few times is capacity-hard but not bandwidth-hard. A design that repeatedly reads random locations is bandwidth-hard as well.

Argon2's multiple passes over the memory matrix make it bandwidth-hard. The reference block selection spreads reads across previously computed blocks, so an attacker cannot keep only a small cache of hot values. This is why increasing passes can compensate for reducing memory up to a point, and why OWASP lists combinations such as 46 MiB with one pass and 7 MiB with five passes as roughly equivalent.

ASIC designers face a hard trade-off: on-chip memory is fast but expensive, while external memory is cheap but slower and power-hungry. Memory-hard functions exploit this by requiring both capacity and random access, which narrows the advantage of custom hardware. [[Work-Factors]] explains how to translate this into parameters.

## Practical selection

For password storage, Argon2id is the first choice and scrypt the second. PBKDF2 should be reserved for compliance cases, and bcrypt is a legacy option. For proof-of-work applications where side-channel observation is not a threat, Argon2d is appropriate because its data-dependent access gives the best trade-off resistance. For key derivation from a password on a constrained device, scrypt with reduced parameters may be the only feasible memory-hard option.

When comparing published parameter sets, remember that memory-hard functions spend both time and space. A function with a small memory parameter but many passes can be cheaper for an attacker than one with a large memory parameter and a single pass, even at the same defender latency. [[Work-Factors]] gives the method for evaluating this on real hardware.

## Comparison summary

The practical ranking for new systems is clear. Argon2id offers the best balance of trade-off resistance, side-channel resistance, standardisation, and library support. scrypt is a strong fallback with over a decade of deployment experience. PBKDF2 is acceptable where compliance demands it, but its lack of memory hardness makes it the weakest of the four against well-equipped attackers. bcrypt is legacy and should be used only for compatibility.

No memory-hard function makes a weak password safe. The function multiplies the cost of each guess; password entropy determines the number of guesses. [[Password-Cracking-Fundamentals]] shows the combined calculation, and [[Work-Factors]] explains how to choose parameters.

## References

- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival, S. Josefsson, IETF, August 2016. Accessed 2026-11-24.
- [Balloon Hashing: A Memory-Hard Function Providing Provable Protection Against Sequential Attacks](https://eprint.iacr.org/2016/027.pdf) — D. Boneh, H. Corrigan-Gibbs, S. Schechter, ASIACRYPT 2016, 2016. Accessed 2026-11-24.
- [Tradeoff Cryptanalysis of Memory-Hard Functions](https://eprint.iacr.org/2015/227.pdf) — A. Biryukov, D. Khovratovich, ASIACRYPT 2015, 2015. Accessed 2026-11-24.
- [Argon2: the memory-hard function for password hashing and other applications](https://www.cryptolux.org/images/0/0d/Argon2.pdf) — A. Biryukov, D. Dinu, D. Khovratovich, 2017. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
