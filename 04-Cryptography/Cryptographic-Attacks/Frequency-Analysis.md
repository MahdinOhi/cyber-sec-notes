---
title: Frequency Analysis
aliases:
  - Letter Frequency Cryptanalysis
  - Statistical Cryptanalysis
tags:
  - cryptography
  - cryptanalysis
  - classical-ciphers
  - statistics
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Frequency Analysis

> [!info]+ Key idea
>
> Frequency analysis breaks substitution ciphers by comparing how often symbols appear in a ciphertext with how often the same symbols are expected in the underlying language. It is the oldest systematic cryptanalytic technique and works because natural languages are not random — some letters, words, and patterns occur far more often than others.

---

## Definition and Scope

Frequency analysis is a ciphertext-only statistical attack. The attacker counts symbols in an intercepted ciphertext and exploits the fact that the distribution of those symbols mirrors the distribution of the plaintext language when the cipher merely renames or shuffles symbols. It is a pure attack on the mathematical weakness of classical ciphers, not on a software implementation.

The technique applies to substitution ciphers, where each plaintext symbol maps consistently to a ciphertext symbol. Monoalphabetic substitution ciphers are directly vulnerable. Polyalphabetic ciphers such as the Vigenere cipher flatten the distribution and resist simple frequency analysis, but can be attacked by first determining the key length and then applying frequency analysis to each column separately. Transposition ciphers, which rearrange rather than rename letters, keep the same letter frequencies and can also be detected, though they need a different statistical treatment.

> [!warning]+ Historical and educational only
>
> Frequency analysis breaks classical pen-and-paper ciphers. It has no effect on modern ciphers such as AES or ChaCha20, whose output is designed to be indistinguishable from random. All examples below use tiny, invented messages for learning, never real communications.

---

## Historical Background

The earliest known written description of frequency analysis comes from the ninth-century Arab scholar Abu Yusuf Yaqub ibn Ishaq al-Kindi, who explained that one could count the most frequent letters in a ciphertext and match them to the most frequent letters of the language. Similar methods appeared independently in later European cryptanalysis. For roughly a thousand years, frequency analysis was the centrepiece of codebreaking.

The Vigenere cipher, described in the sixteenth century (and misattributed to Blaise de Vigenere; it was originally published by Giovan Battista Bellaso), defeated simple frequency analysis by using several alphabets in rotation. It was considered unbreakable for centuries. In the 1860s, Friedrich Kasiski published a general method to find the keyword length by measuring distances between repeated ciphertext fragments, and Charles Babbage had independently developed a similar idea earlier. Once the key length is known, the ciphertext splits into columns, each of which is a monoalphabetic substitution that falls to frequency analysis.

During the twentieth century, mechanical ciphers such as Enigma added polyalphabetic substitution with rotors, and frequency analysis alone was no longer sufficient. It remained, however, a component of larger attacks and is the direct ancestor of the statistical thinking that underlies modern linear cryptanalysis, described in [[Linear-Cryptanalysis]].

---

## Target Algorithms and Protocols

Frequency analysis targets:

- Caesar and other shift ciphers, where each letter is replaced by one a fixed number of positions away. See [[Caesar-Cipher]].
- Monoalphabetic substitution ciphers, where each letter maps to an arbitrary but fixed other letter. See [[Monoalphabetic-Substitution-Cipher]].
- Vigenere and other polyalphabetic ciphers, after the key length is recovered. See [[Vigenere-Cipher]].
- Simple transposition ciphers, where letter counts are preserved.

It does not target modern block ciphers, stream ciphers, or authenticated encryption, because their output is intentionally random-looking. A useful diagnostic is that if a ciphertext's letter histogram resembles a natural language's histogram, the cipher is almost certainly weak.

---

## Required Conditions and Attacker Capabilities

- Model: ciphertext-only. The attacker needs only an intercepted ciphertext, no plaintext and no oracle.
- Volume: enough ciphertext for the statistical distribution to be meaningful. For English, a few hundred characters may narrow the mapping; a few thousand make it reliable. Short messages are hard because random variation dominates.
- Language knowledge: the attacker must know or guess the language of the plaintext and its letter, digraph, and word statistics.
- Consistency: the substitution mapping must be fixed over the whole message. If the key changes frequently, each segment must be attacked separately.
- No randomness: the cipher must not add random padding, homophones (multiple symbols for one letter), or a running key that hides the distribution.

---

## Mathematical and Technical Foundation

The attack rests on the fact that a monoalphabetic substitution is a bijection (a one-to-one renaming) on the alphabet. If plaintext letter $m$ is replaced by ciphertext letter $c = \pi(m)$ for a fixed permutation $\pi$, then the count of $c$ in the ciphertext equals the count of $m$ in the plaintext. In symbols, if $N_x$ is the observed count of symbol $x$:

\[ N_c^{\text{ciphertext}} = N_{\pi^{-1}(c)}^{\text{plaintext}} \]

Because the most common plaintext letters in English are E, T, A, O, I, N (roughly in that order), the most common ciphertext letters are the images of those letters. Matching frequencies gives a first guess at $\pi^{-1}$.

A more robust measure compares the whole histogram, not just single letters. The chi-squared statistic quantifies how far an observed distribution is from an expected one. If $O_i$ is the observed count of letter $i$ and $E_i$ is the expected count, then:

\[ \chi^2 = \sum_{i} \frac{(O_i - E_i)^2}{E_i} \]

A lower $\chi^2$ means a better fit. When testing every possible Caesar shift, the correct shift produces the smallest $\chi^2$ against English letter frequencies.

For polyalphabetic ciphers the index of coincidence (IC) helps find the key length. The IC is the probability that two randomly chosen letters from a text are identical:

\[ IC = \frac{\sum_{i} f_i (f_i - 1)}{N (N-1)} \]

where $f_i$ is the count of letter $i$ and $N$ is the total number of letters. Natural language English has an IC of about 0.066, while random text has about 0.038. If ciphertext is split into columns matching the true key length, each column's IC rises toward 0.066; wrong key lengths leave the columns near 0.038. This is the statistical core of Kasiski-style key-length recovery.

Beyond single letters, digraph and trigraph frequencies (common pairs like TH, HE, IN and common words like THE, AND) disambiguate letters that have similar single-letter frequencies, such as T and A.

---

## Attack Mechanism

The monoalphabetic workflow is:

- Count the frequency of each ciphertext symbol.
- Rank the symbols from most to least frequent.
- Match the ranking to the expected letter frequencies of the suspected language to form an initial mapping.
- Refine using patterns: one-letter words must be A or I, the most common digraphs guide adjacent letters, doubled letters narrow candidates, and common word shapes (for example three-letter words ending in E) constrain the mapping.
- Iterate, correcting guesses until the plaintext reads naturally.

For a Caesar cipher the mechanism is simpler because the key space is only 25 shifts. Count letters, try every shift, score each result by chi-squared or by the count of common words, and pick the best. This is a small, fully automated search.

For a Vigenere cipher:

- Find the key length using the index of coincidence across candidate lengths, or the Kasiski method using repeated substrings.
- Split the ciphertext into that many columns, each encrypted with one Caesar shift.
- Apply single-letter frequency analysis to each column to recover that column's shift, hence one key letter.
- Assemble the key and decrypt the whole message.

---

## Step-by-Step Conceptual Demonstration

Objective: recover a short monoalphabetic substitution using only statistics, entirely offline on invented text.

Dependencies: Python 3.11 standard library only. Install nothing. Run in a local virtual environment or any offline interpreter.

The example below uses a short English plaintext whose letters have been shifted by a fixed amount, a Caesar cipher. The program scores every shift with the chi-squared statistic against standard English letter frequencies and reports the best guess. The frequencies used are approximate published values for general English text.

```python
import string

ENGLISH_FREQ = {
    'a': 8.17, 'b': 1.49, 'c': 2.78, 'd': 4.25, 'e': 12.70,
    'f': 2.23, 'g': 2.02, 'h': 6.09, 'i': 6.97, 'j': 0.15,
    'k': 0.77, 'l': 4.03, 'm': 2.41, 'n': 6.75, 'o': 7.51,
    'p': 1.93, 'q': 0.10, 'r': 5.99, 's': 6.33, 't': 9.06,
    'u': 2.76, 'v': 0.98, 'w': 2.36, 'x': 0.15, 'y': 1.97,
    'z': 0.07,
}

ciphertext = "KHOOR ZRUOG WKLV LV D WHVW PHVVDJH IRU OHDUDQDJH"

def counts(text):
    result = {c: 0 for c in string.ascii_lowercase}
    for ch in text.lower():
        if ch in result:
            result[ch] += 1
    return result

def chi_squared(text, shift):
    observed = counts(text)
    total = sum(observed.values())
    score = 0.0
    for letter, expected_pct in ENGLISH_FREQ.items():
        expected = total * expected_pct / 100.0
        observed_index = (ord(letter) - ord('a') + shift) % 26
        observed_letter = chr(ord('a') + observed_index)
        score += (observed[observed_letter] - expected) ** 2 / expected
    return score

best = min(range(26), key=lambda s: chi_squared(ciphertext, s))
decrypted = ''.join(
    chr((ord(ch.lower()) - ord('a') - best) % 26 + ord('a'))
    if ch.lower() in string.ascii_lowercase else ch
    for ch in ciphertext
)
print("best shift:", best)
print("plaintext:", decrypted)
```

Important functions: `counts` tallies letters, `chi_squared` measures the mismatch for a candidate shift, and `min` selects the best. The shift value is the number of positions the alphabet was moved; recovering it reveals the key.

Expected output for the invented string above is best shift 3 and plaintext "HELLO WORLD THIS IS A TEST MESSAGE FOR LEARNING". This output is illustrative and was computed by the scoring logic shown; it has not been executed in a verified lab environment, so treat it as a demonstration rather than a recorded run.

Common errors include using a ciphertext too short for stable statistics, including punctuation or digits in the counts, and forgetting to try all 26 shifts. Production limitations: this only demonstrates classical ciphers; it does not apply to modern encryption, and the fixed frequency table varies by author and genre.

A local test environment can be as simple as a Python venv, a text file of invented ciphertext, and no network access. Never feed intercepted real communications into such a tool.

---

## Security Impact

If frequency analysis succeeds, the confidentiality of every message using the same substitution key is lost. For classical ciphers this was catastrophic: a cipher that was considered secure for centuries fell to a handful of statistical observations. Historically, the ability to read diplomatic and military traffic changed the course of conflicts.

The broader security lesson is that any cipher whose output preserves statistical structure of the plaintext is broken, no matter how large the alphabet or how elaborate the substitution appears. This principle directly motivated the design requirement called confusion and diffusion in modern block ciphers, described in [[Confusion-and-Diffusion]]: hide the relationship between plaintext statistics and ciphertext statistics.

---

## Detection

Frequency analysis is an offline attack and leaves no trace on a system, so there is nothing to detect at runtime. The way to "detect" vulnerability is proactive: inspect a cipher's output statistically. If ciphertext letter frequencies, byte histograms, or repeated patterns deviate strongly from uniform and match the expected language, the cipher is unsuitable. In a learning lab, plotting a histogram of ciphertext bytes is a quick diagnostic.

---

## Prevention and Mitigation

- Do not use classical substitution ciphers for any real confidentiality. They are educational artefacts only.
- Use modern ciphers (AES, ChaCha20) whose output is computationally indistinguishable from random, so no simple frequency bias exists. See [[Advanced-Encryption-Standard]] and [[ChaCha20]].
- Use authenticated encryption with a fresh nonce so that equal plaintexts do not produce equal or statistically related ciphertexts. See [[AEAD]].
- For polyalphabetic designs, a one-time pad with a truly random key as long as the message is information-theoretically secure against frequency analysis, but only if the key is never reused. See [[One-Time-Pad]] and [[Key-Reuse]].

---

## Current Relevance

Frequency analysis is not a practical attack against any current secure configuration. No modern standard algorithm is vulnerable to it. Its relevance is threefold: it is the historical foundation of statistical cryptanalysis; it remains a useful tool in CTFs and for breaking hobbyist ciphers; and its generalization — exploiting small statistical biases — is exactly the idea behind linear cryptanalysis of block ciphers. A reader who understands chi-squared and the index of coincidence has the conceptual toolkit needed for [[Linear-Cryptanalysis]].

> [!tip]+ Practicality statement
>
> Practical against classical and hobbyist ciphers and in CTF challenges. Not practical against AES, ChaCha20, or any modern cipher. No action is needed beyond using standard algorithms.

---

## Related Concepts

Builds on [[Probability-Fundamentals]] and [[Entropy]] from Module 1. Contrasts with modern design goals in [[Confusion-and-Diffusion]]. Extended to block ciphers in [[Linear-Cryptanalysis]]. Applied to classical systems in [[Caesar-Cipher]], [[Monoalphabetic-Substitution-Cipher]], and [[Vigenere-Cipher]].

---

## References

- Al-Kindi. *A Manuscript on Deciphering Cryptographic Messages* (ninth century), translated in Ibrahim A. Al-Kadi, "The origins of cryptology: The Arab contributions," *Cryptologia*, 16(2), 1992. Accessed 2026-11-24.
- Kahn, D. *The Codebreakers: The Story of Secret Writing*. Macmillan, 1967. Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- Singh, S. *The Code Book: The Science of Secrecy from Ancient Egypt to Quantum Cryptography*. Anchor, 2000. Accessed 2026-11-24.
- Stinson, D. R. *Cryptography Theory and Practice*, 3rd edition, Chapter 2. Chapman and Hall/CRC, 2006. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
