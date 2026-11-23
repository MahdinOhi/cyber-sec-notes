---
title: Password Cracking Fundamentals
aliases:
  - Offline Password Guessing
  - Password Recovery Fundamentals
tags:
  - cryptography
  - passwords
  - attacks
  - authorized-lab
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Password Cracking Fundamentals

> [!info]+ Key idea
>
> Password cracking is the process of testing candidate passwords against a verifier. Offline cracking is bounded by password entropy multiplied by the cost of one KDF evaluation, which is why weak passwords fall quickly even with strong hashing. The material here is for understanding defences and for use only in authorized labs.

> [!warning]+ Authorized environments only
>
> This note describes how attackers think so that defenders can design better systems. All practical work must stay inside personal virtual machines, intentionally vulnerable applications, local Docker labs, CTF platforms, or systems for which explicit written permission exists. Never test passwords against real accounts or use leaked credential data outside an approved exercise.

Password cracking is not a single technique. It is a search problem: given a target verifier, generate candidate passwords in a smart order and test each one until a match is found. The defender's tools are slow KDFs, unique salts, peppers, rate limits, and multi-factor authentication. To choose those defences well, it helps to understand the attacker's cost model. [[Password-Hashing]] and [[Work-Factors]] describe the defensive side; [[Salt]] and [[Pepper]] explain two of the controls.

## Online versus offline attacks

An online attack submits guesses through the normal login endpoint. Every attempt is visible to the service, so rate limiting, account lockout, and CAPTCHA can stop it. The attacker usually gets only a handful of attempts per account before being blocked. Credential stuffing, where credentials leaked from one site are tried on others, is a common form.

An offline attack begins after the attacker has obtained a copy of the credential database. They can test guesses locally at full speed with no interaction with the service. The salt, algorithm, and work factors are stored with the hash and are assumed known. This is the scenario that password hashing is designed to slow down.

The two settings require different defences. Online attacks are stopped by rate limiting and multi-factor authentication. Offline attacks are made expensive by slow, salted, memory-hard KDFs. A common mistake is to invest only in the first and leave weak hashes that make the second trivial.

## What the attacker needs

For an offline attack against a modern password hash, the attacker needs the stored hash string, which includes the salt and parameters, and a candidate list. They do not need the pepper if one is used correctly and stored outside the database; the pepper is the main reason such attacks sometimes fail entirely.

For an unsalted fast hash, a precomputed lookup table can map digests directly to passwords. Salts defeat this because each user needs a separate table. Rainbow tables are a space-efficient variant that trades computation for storage, and they are likewise defeated by unique salts.

The attacker also needs a way to recognise a successful guess. For password verifiers this is straightforward: recompute the hash and compare. For encrypted data, the attacker needs a way to distinguish correct decryption from random bytes, such as known plaintext or a format check.

## Search strategies

Attackers order candidates by likelihood, because the goal is usually to crack as many accounts as possible within a limited time.

A dictionary attack tries wordlists: common passwords, leaked password sets, words from the target's language, names, and domain-specific terms. Real-world password distributions are highly concentrated, so a short list cracks a large fraction of accounts.

Rule-based attacks transform dictionary words with predictable substitutions: appending digits, changing case, replacing "a" with "4" or "o" with "0", adding punctuation, and combining two words. These rules exploit the fact that human password creation follows patterns.

Brute-force attacks enumerate all strings of a given character set and length. They are exponential in length and become infeasible quickly, but they are effective for short passwords. For an alphabet of size $a$ and length $k$, the search space is $a^k$.

Markov-model and probabilistic attacks use statistical models of character or word sequences to generate likely candidates first. Neural approaches have also been studied. These methods improve the order of guesses rather than changing the total space.

Combinator attacks join words from multiple lists, which is effective against passphrases built from common words.

Targeted attacks incorporate information about the victim: username, birth date, pet names, company name, and keyboard patterns. This is why password policies discourage including personal information.

Hybrid attacks combine several of the above, for example a dictionary with rules plus a mask for known password-structure patterns.

## The entropy calculation

Password strength is measured in bits of entropy. For a password chosen uniformly from a space of size $N$, the entropy is:

$$
H = \log_2 N \ \text{bits}
$$

For a password of length $k$ chosen uniformly from an alphabet of size $a$:

$$
H = k \log_2 a
$$

A 12-character password from a 62-character alphabet (uppercase, lowercase, digits) has about $12 \times \log_2 62 \approx 71$ bits if chosen uniformly at random. A human-chosen 12-character password has far less, often 20 to 40 bits, because the choices are not uniform and follow patterns.

An attacker making guesses at rate $R$ needs on average:

$$
t \approx \frac{2^{H-1}}{R}
$$

seconds to find a password with $H$ bits of entropy. If a GPU fleet tests $10^{10}$ guesses per second against a fast hash, a 30-bit password falls in about $2^{29}/10^{10} \approx 0.05$ seconds. Against Argon2id with a 64 MiB memory cost, the rate might be around $10^4$ guesses per second on the same hardware, giving roughly 14 hours for the same password. These are illustrative magnitudes, not measured benchmarks; real rates depend heavily on hardware and parameters.

The key lesson is that entropy is exponential while KDF cost is a linear multiplier. A slow KDF buys time, but a weak password is still weak. [[Entropy]] in Module 1 gives the information-theoretic background.

## How work factors change the cost

The attacker's total cost is approximately:

$$
C_{\text{attack}} \approx G \cdot c_{\text{per guess}}
$$

where $G$ is the number of guesses required and $c_{\text{per guess}}$ is the cost of one KDF evaluation in time, memory, and hardware.

A password KDF raises $c_{\text{per guess}}$ in two ways. Iteration-based cost such as PBKDF2's $c$ increases arithmetic work linearly. Memory-hard cost such as Argon2's $m$ increases RAM allocation and bandwidth per guess, which limits parallelism. [[Memory-Hard-Functions]] explains why this matters.

The defender also pays $c_{\text{per guess}}$ once per login, which is why the work factor cannot be raised without limit. An attacker with a stolen database may have thousands of machines, while the defender has one server. Memory hardness narrows this gap but does not remove it.

Salts do not change $c_{\text{per guess}}$. They remove amortisation: without a salt, one precomputation serves all accounts; with a salt, each account requires its own effort.

## Tools and their role

Tools such as Hashcat and John the Ripper implement many hash formats and attack modes, and they use GPUs to parallelise guessing. In a learning context they are useful for understanding how parameters affect cracking speed and for validating that a chosen work factor makes an attack impractical.

This note deliberately does not provide command lines or wordlist sources. Cracking tools are dual-use, and the skills must be confined to authorized labs. The conceptual model is sufficient for a defender: choose the hash format, run guesses in priority order, and measure guesses per second.

A safe learning exercise is to generate a few hashes locally with known weak passwords, run a cracking tool in a disposable virtual machine, and record how guess rate changes with PBKDF2 iterations or Argon2 memory. Never use real credentials or data obtained from a breach.

## Defensive implications

The attacker model leads directly to defensive choices.

Use Argon2id with the largest Parameters that deployment performance allows. A high work factor moves the cost curve in the defender's favour. [[Work-Factors]] gives the tuning process.

Use a unique random salt per password so that no precomputation amortises across accounts. [[Salt]] explains the details.

Consider a pepper so that database-only theft is insufficient. [[Pepper]] covers the operational trade-offs.

Encourage high-entropy passwords and passphrases, and check against known-breached password lists at registration. Length is a better policy lever than arbitrary character-composition rules.

Add multi-factor authentication. Even a cracked password then leaves the attacker short of a second factor.

Rate-limit online guesses and monitor for credential-stuffing patterns.

Never reuse passwords across sites. Password managers make unique random passwords practical, which is more valuable than any marginal improvement in the hashing algorithm.

## Detecting credential compromise

Organisations can check whether user passwords have appeared in known breaches using a hashed-range query service or a local bloom filter, without transmitting the password itself. If a match is found, force a reset.

On the server side, watch for unusual authentication patterns: many failures across many accounts from one source, successful logins from new locations, and large reads of the credential table. These may indicate an online guessing campaign or database exfiltration.

After a breach, assume that all unsalted or weakly hashed passwords are compromised and force resets. For strongly hashed passwords, the work factor and password entropy determine how much time the defender has.

## Summary

Offline password cracking is a search problem whose cost equals the number of guesses multiplied by the cost per guess. Human-chosen passwords have low entropy, so dictionary and rule-based attacks succeed quickly unless the KDF is slow and memory-hard. Salts prevent precomputation amortisation, peppers can block database-only attacks, and multi-factor authentication limits the damage of a cracked password. Study these mechanisms only in authorized lab environments, and use the insights to choose stronger parameters and better authentication policies.

## Entropy examples

A password made of four random common words has about $4 \times \log_2(20000) \approx 57$ bits if the words are chosen uniformly from a 20,000-word list. Human choices are not uniform, so the real entropy is lower. A random 12-character password from 62 symbols has about 71 bits. A date of birth has maybe 15 bits. The difference of a few dozen bits is the difference between seconds and centuries of guessing.

Using the earlier formula, a 40-bit password at $10^{10}$ guesses per second against a fast hash is found in about $2^{39}/10^{10}$ seconds, roughly 55 seconds. Against a slow KDF at $10^{4}$ guesses per second, the same password takes about $2^{39}/10^{4}$ seconds, roughly 1,750 years on a single core. With a thousand parallel cores that becomes about two years, which is why memory hardness matters for well-resourced attackers.

These calculations are illustrative magnitudes, not measured benchmarks. Substitute your own measured guess rate from an authorized lab exercise. The purpose is to see the structure: entropy dominates, and the KDF cost is a multiplier.

## Defensive metrics that matter

Rather than asking whether a hash is uncrackable, measure how much time and money an attacker needs for a defined fraction of accounts. A useful metric is the expected cost to crack 10 percent of a breached database with a given wordlist and hardware. This turns an abstract debate into a budget comparison.

Track the distribution of password quality in your own organisation through breach-list checks and password-strength meters at registration. If many users choose weak passwords, investing in a stronger KDF yields less benefit than promoting password managers or passkeys.

Measure actual KDF latency on production hardware and record it. A work factor that exists only in configuration but causes the service to disable it under load provides no protection. [[Work-Factors]] covers the benchmarking process.

## Incident response perspective

After a credential breach, determine which hashing scheme was used and whether salts and peppers were present. If passwords were stored with a fast unsalted hash, assume complete compromise and force resets immediately. If a strong memory-hard KDF with a pepper was used and the pepper is not in the stolen data, offline cracking may be infeasible and resets may be prioritised differently.

Notify affected users and warn about credential stuffing against other services. Provide guidance on password managers and multi-factor authentication. Preserve evidence for investigation, including logs of access to the credential store. [[Password-Storage-Design]] describes the controls that make this response possible.

## Attack modes in more detail

A dictionary attack tries a predefined list. Its power comes from the fact that real password distributions are extremely skewed. A short list of a few thousand entries often cracks a large percentage of accounts because users choose the same common passwords.

Rule-based attacks apply transformations to each dictionary word. Rules are typically expressed as a small language: append a year, capitalise the first letter, substitute symbols for letters, repeat a character, or concatenate two words. The most effective rules are derived from analysing previously leaked passwords, because they reflect how real users modify words to satisfy composition policies.

Mask attacks enumerate strings matching a pattern, such as one uppercase letter followed by six lowercase letters and two digits. They are useful when intelligence about a target's password policy narrows the structure. Brute force removes the pattern constraint and tries everything in length order, which is exponential and only feasible for short passwords.

Combinator and markov attacks build candidates from word combinations or character-transition statistics. They are particularly effective against passphrases where the words are common but the combination is unpredictable. [[Entropy]] explains why word count matters more than symbol substitution.

## A cost comparison table

The following table is illustrative and uses approximate orders of magnitude. Actual rates depend on hardware, parameters, and implementation quality.

| Hash function | Typical parameters | Approximate guesses per second on a GPU fleet | Time for a 30-bit password |
|---|---|---|---|
| Unsalted SHA-256 | one hash | $10^{10}$ or more | under a second |
| PBKDF2-HMAC-SHA256 | 600,000 iterations | $10^{4}$ to $10^{5}$ | hours to days |
| bcrypt | cost 12 | $10^{3}$ to $10^{4}$ | days to weeks |
| scrypt | $N=2^{17}, r=8$ | $10^{2}$ to $10^{3}$ | weeks to months |
| Argon2id | 64 MiB, t=3 | $10^{2}$ to $10^{3}$ | weeks to months |

These are not measured figures from this note and must not be quoted as benchmarks. They illustrate how memory-hard functions reduce the guess rate by orders of magnitude. To get real numbers, run an authorized lab exercise on your own hardware and record the output. [[Work-Factors]] explains how to turn a measured rate into a parameter decision.

## Detection and response

Online guessing is visible in logs. Indicators include many failed logins across accounts from a single source, attempts against accounts that do not exist, and a sudden change in the distribution of user agents. Rate limiting and alerting should be based on these patterns.

Offline cracking leaves no trace on the victim's systems after the initial exfiltration. Detection therefore focuses on the breach itself: unusual reads of the credential table, large exports, or access from unexpected service accounts. Once a breach is confirmed, assume that weakly hashed passwords are compromised and force resets. Strongly hashed passwords with peppers may give the organisation time to respond deliberately. [[Password-Storage-Design]] describes the controls that support this response.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-24.
- [Elements of Information Theory, Chapter 4](https://www.wiley.com/en-us/Elements+of+Information+Theory-p-9780471241959) — T. Cover, J. Thomas, Wiley, 2nd edition, 2006. Accessed 2026-11-24.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST SP 800-63B-4 discussion and errata](https://pages.nist.gov/800-63-3/) — NIST, current. Accessed 2026-11-24.
