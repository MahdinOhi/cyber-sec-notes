---
title: Dictionary Attacks
aliases:
  - Wordlist Attack
  - Password Dictionary Attack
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

# Dictionary Attacks

> [!info]+ Key idea
>
> A dictionary attack tests a list of candidate words instead of enumerating a keyspace. It works because real password choices are highly concentrated: a short list of common words and passwords recovers a large share of accounts.

> [!warning]+ Authorized environments only
>
> Use only wordlists you create yourself in the lab, such as a handful of dummy words written with `printf`. Never download or use real leaked credential databases, and never aim a wordlist at accounts you do not own. Offline exercises use hashes you generated locally.

## Introduction

A dictionary attack replaces exhaustive enumeration with a curated list. The list may contain ordinary words, common passwords, names, sports teams, local terms, or any strings the attacker believes the target might have chosen. Each entry is hashed and compared with the target verifier.

The reason this works is that human password choices are not uniform. Studies of large sets of exposed passwords repeatedly show a steep distribution: the most common password appears in a significant fraction of accounts, and the top few thousand entries cover a large proportion. Users pick words they can remember, often modified slightly to satisfy a policy. A list of a few thousand entries therefore outperforms a brute-force search of billions of random strings.

The attack is called a dictionary attack whether or not the list is an actual dictionary. In practice, practitioners use several lists: a general list of common passwords, a language wordlist, a domain-specific list, and a list derived from information about the target organisation. The last category is the most effective and the most invasive, which is why policy discourages using personal information in passwords.

Dictionary attacks can be used online, where each candidate is submitted through a login form, or offline, where candidates are hashed locally against a stolen verifier. Online use is constrained by rate limiting and lockout; offline use is limited only by hardware and the KDF.

## Fundamentals

The process has four steps.

First, the attacker chooses a wordlist. Its quality matters more than its size: a focused list of 10,000 likely entries often beats a random list of ten million.

Second, the attacker orders the list by likelihood. Common passwords come first so that a time-limited attack still finds the weak accounts.

Third, each entry is fed into the derivation function with the stored salt and parameters. The derived value is compared with the verifier.

Fourth, matches are recorded and the attacker moves to the next word or the next target hash.

The cost of the attack is the number of words tested multiplied by the cost per derivation. Unlike brute force, the list size can be chosen to fit a time budget. This makes dictionary attacks predictable and attractive.

A useful concept is the coverage of a wordlist: the fraction of accounts in a population whose passwords appear in the list. Coverage depends on the population, so a list built from one language or region may perform poorly elsewhere. Localisation matters.

## Technical internals

Hashcat implements a dictionary attack with attack mode 0, called Straight mode. The tool reads each line of the wordlist, optionally applies rules, generates candidates, and feeds them to the GPU kernel. The input file is plain text, one candidate per line, encoded according to the tool's expectations. Lines longer than the kernel's password limit are rejected and counted in the status output.

Several options shape the behaviour:

- `-a 0` selects Straight mode.
- `-r` applies a rules file to each word, multiplying the candidates.
- `--skip` and `--limit` split a large list across machines.
- `-j` and `-k` apply single rules to the left and right wordlists in combinator attacks, but can also be used with other modes in some versions.
- `--stdout` prints generated candidates instead of cracking, which is useful for checking that a wordlist or rule set produces what you expect.

Wordlist management tools from the hashcat-utils collection can sort, deduplicate, split, and convert lists. Using these maintained utilities is safer than writing ad-hoc scripts for large files.

The following diagram shows the offline flow.

```mermaid
flowchart TD
    WL["Dummy wordlist"] --> ORDER["Order by likelihood"]
    ORDER --> CAND["Take next candidate"]
    HASH["Generated test hash"] --> DERIVE["Derive verifier"]
    CAND --> DERIVE
    DERIVE --> CMP{"Match"}
    CMP -->|"Yes"| SAVE["Record recovery"]
    CMP -->|"No"| MORE{"More words"}
    MORE -->|"Yes"| CAND
    MORE -->|"No"| STOP["Attack exhausted"]
```

## Practical work in the lab

Create a small dummy wordlist locally. These words are invented for the exercise and carry no real credential meaning.

```bash
cat > lab-wordlist.txt <<'EOF'
alpha
bravo
charlie
delta
lab-only-dummy-1
echo
foxtrot
EOF
```

Inspect it and count the entries:

```bash
wc -l lab-wordlist.txt
sort -u lab-wordlist.txt | wc -l
```

`wc -l` counts lines; `sort -u` removes duplicates before counting, which is useful because duplicate entries waste work.

Generate a test hash for one of the dummy words and confirm it appears in the list:

```bash
printf 'lab-only-dummy-1' | sha256sum
```

This prints a hexadecimal digest on your own machine. Because the exact digest depends on whether a newline is included, do not rely on a memorised value. Capture the output from your own machine into a file:

```bash
printf 'lab-only-dummy-1' | sha256sum | cut -d' ' -f1 > lab-sha256.hash
```

Now a dictionary attack over the dummy list would include the correct candidate. To inspect candidates without cracking, Hashcat's `--stdout` mode can be used with a dummy hash file:

```bash
hashcat -a 0 --stdout lab-wordlist.txt | head -5
```

This prints the first five words from the list. It requires no hash file and no GPU work, and it is a safe way to confirm the tool is reading the file correctly. Expected errors include a wrong path, an unsupported encoding, or a wordlist with Windows line endings that include a carriage return in each candidate. Normalise line endings if matches fail unexpectedly.

For online testing inside your own lab service, a tool such as a simple loop with `curl` can demonstrate why rate limiting matters, but only point it at a service you control. Never send guesses to a third-party site.

## Security analysis

### Prerequisites and mechanism

Offline dictionary attacks need the verifier and algorithm. Online attacks need only a login endpoint. The attack succeeds when the password appears in the list, possibly after rules are applied.

### Impact

Common passwords lead to quick account takeover. Because people reuse passwords, a dictionary attack on one service can enable access to others. Administrative accounts with weak passwords are especially damaging.

### Detection

Online dictionary attacks appear as bursts of failed logins, often with a recognisable word sequence. Per-source rate limits and alerts on repeated failures across accounts are effective. Offline attacks leave no trace beyond the database theft, so protect and monitor the credential store.

### Mitigation

Screen new passwords against a list of common and breached choices. Enforce length and encourage passphrases or password managers. Use a slow memory-hard KDF with unique salts and a pepper. Enable multi-factor authentication. These controls apply at different points: screening removes weak choices, the KDF slows offline testing, and multi-factor authentication limits the consequence.

### Limitations

A dictionary attack cannot find a password outside the list unless rules or other transformations are applied. It is also ineffective against randomly generated passwords. Large lists consume disk and memory, and duplicates waste effort. Attackers therefore combine lists with rules, which leads to [[Rule-Based-Attacks]].

## Advanced topics

### Wordlist construction for a lab

A safe wordlist for study can be built from system dictionaries, a list of common English words, or terms from a fictional scenario you invent. Keep the list small at first so that you can reason about every candidate. Record how the list was created and never mix it with material from real breaches.

### Combining lists

Multiple wordlists can be used in sequence or combined with rules. Hashcat supports several input files in some modes, and utilities can concatenate and deduplicate lists. Ordering by likelihood matters more than raw size; a carefully ordered list finds weak passwords earlier.

### Coverage and guessing entropy

The effectiveness of a list is measured by the fraction of dummy test accounts it recovers within a fixed number of guesses. This is related to guessing entropy, the expected number of guesses needed. Because real distributions are skewed, a small list can have high coverage. Researchers use large corpora to build better lists, but this vault deliberately avoids such data.

### Defensive use of wordlists

The same concept helps defenders. At password creation, compare the candidate against a weak-password list. Do this with a privacy-preserving range query or a local hashed list so the plaintext password is not sent anywhere. The industrial implementation of this idea is described in [[Password-Complexity]].

## Where wordlists come from in a lab

This vault never uses breached data. A safe lab wordlist can be assembled from several permitted sources.

System dictionaries are a natural starting point. On many Linux systems a word list is installed at `/usr/share/dict/words`; check whether the package is present with `ls /usr/share/dict/`. The words are ordinary language and make a good illustration of how a dictionary attack differs from brute force.

Purpose-built dummy lists are better for controlled experiments. Write a few dozen invented words with `cat` or `printf`, record how they were chosen, and reuse them across exercises so that results are comparable. Because the list is yours, you can reason about every candidate and about why a particular password was or was not found.

Domain vocabulary is useful when studying targeted attacks. A fictional company scenario with invented project names and product names models how an attacker builds a list from public information, without using real organisations or people.

Generated variants can be produced with a rule engine, which is the subject of [[Rule-Based-Attacks]]. The key is that the base list remains small and dummy. Large lists from untrusted sources are not acceptable in this vault, both for ethical reasons and because their provenance is unknown.

## Measuring coverage safely

Coverage is the fraction of target accounts recovered by a list within a budget. In a lab, create a set of dummy passwords, generate their hashes locally, and run a list against them. Record the number recovered after the first hundred, first thousand, and full list. The shape of that curve shows why ordering matters: most recoveries happen early when the list reflects common choices.

Repeat the exercise with a list ordered randomly and compare. The total recovery at the end will be the same, but the early recovery will be lower. This demonstrates why attackers invest in ordering rather than only in size.

Repeat again with a memory-hard KDF verifier instead of a fast hash. The set of recovered passwords will be the same given enough time, but the wall-clock time will be far longer. This connects the attack strategy to the storage defence.

## Common misconceptions

A bigger list is not always better. A list of random strings has poor coverage because real passwords are not random. A focused list of likely choices outperforms it per candidate and finishes sooner.

A dictionary attack is not limited to words. The term covers any list of candidate strings, including common passwords, names, and invented dummy values. What matters is that candidates are drawn from a list rather than generated by enumerating a keyspace.

Rules do not make a list complete. They transform existing words, so a password whose base is absent remains invisible. This is a common surprise for learners who expect a large rule set to find everything.

Finding a password does not prove the list was good. It proves that one password happened to be in the list. Coverage over many dummy accounts is the meaningful measure.

## Operational checklist for a lab exercise

Prepare a disposable virtual machine with a snapshot. Create the dummy wordlist and the test hashes from strings you invented. Confirm the hash format with the tool's example hashes before building a target file. Run the attack with a small limit first so that you can verify the command and the output format. Inspect the candidate stream with `--stdout` before spending time on a full run. Record the tool version, the hash mode, the wordlist size, and the observed result. Clean up generated files when the exercise ends.

Never reuse a wordlist from an unknown source, never target a real account, and never copy output from documentation into a report as if it were your own measurement.

## Encoding and line-ending details

Wordlists are plain text, but small differences in encoding cause confusing failures. A list created on Windows may end each line with a carriage return followed by a line feed. If the tool treats the carriage return as part of the candidate, every derived value will be wrong and the attack will report exhausted with no recovery. Normalise the file with a tool such as `dos2unix` before use, or create the list on the Linux lab machine as shown earlier.

Character encoding matters too. Most tools expect UTF-8 by default. A list containing Latin-1 characters will produce different byte sequences unless the tool is told to convert it. Hashcat provides encoding options for this purpose, but the simplest lab practice is to keep dummy lists to plain ASCII so that encoding cannot be a source of confusion.

Duplicate entries waste work. Sorting and deduplicating a list before an attack reduces the candidate count without changing coverage. The same applies to trailing spaces: a line that ends with a space is a different candidate, usually unintentionally. Inspect a new list with `cat -A` to reveal invisible characters before using it.

Empty lines are normally skipped, but a list with many of them still costs parsing time. A small utility script that trims whitespace, removes duplicates, and preserves order is a reasonable lab aid, provided it is written with the standard library and tested on dummy data.

## Summary

A dictionary attack tests a curated list of likely passwords and succeeds because human choices are concentrated. Hashcat's Straight mode implements it with `-a 0`, optionally applying rules to multiply candidates. Defence combines screening at creation time, slow salted KDFs at storage time, and multi-factor authentication at login time. Keep all lists and hashes in the lab, generated locally, and never use real credentials or breached data.

## Related notes

- [[Rule-Based-Attacks]]
- [[Hybrid-Attacks]]
- [[Brute-Force-Attacks]]
- [[Password-Complexity]]
- [[Straight-Mode]]

## References

- [Hashcat Wiki — dictionary attack](https://hashcat.net/wiki/doku.php?id=dictionary_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) — Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) — T. Hunt, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-25.
