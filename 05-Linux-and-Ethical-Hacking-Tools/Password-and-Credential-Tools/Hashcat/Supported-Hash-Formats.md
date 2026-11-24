---
title: Supported Hash Formats
aliases:
  - Hashcat Hash Formats
  - Hash Input Formats
tags:
  - linux
  - hashcat
  - tool
  - reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Supported Hash Formats

> [!info]+ Key idea
>
> Hashcat expects each hash mode to receive a specific textual format. Identifying that format correctly is the first step of any job, and the tool's `--identify` and `--example-hashes` options exist to prevent guesswork.

> [!warning]+ Authorized use only
>
> Every hash string shown here was generated locally from a dummy password. Never submit hashes obtained from real systems, and never collect real credentials while learning the formats.

## Introduction

A hash mode in Hashcat is more than a cryptographic algorithm. It is a complete description of the input format, the derivation steps, and the comparison rule. Two verifiers that use the same underlying hash function can be different modes because one includes a salt, a prefix, or a particular iteration count.

This is why input format matters so much. A bare MD5 digest is a 32-character hexadecimal string. An MD5 digest with a salt appended has a different layout and a different mode number. Loading the first format into the second mode produces either a parse error or a run that never matches. Learning to recognise formats is therefore a practical skill rather than trivia.

The official Hashcat mode list groups formats into categories: raw hashes, raw hashes with salt or iterations, generic KDFs, network protocols, operating system formats, document and archive formats, and user-defined constructions. This note explains the categories and how to work with them safely.

## Categories of formats

Raw hashes are the simplest. A digest is stored directly with no salt. Examples include MD5, SHA-1, SHA-256, and SHA-512. Because they are fast and unsalted, they are unsafe for password storage but common in legacy systems and in lab exercises.

Salted and iterated raw hashes combine a digest with a salt and possibly several rounds. Modes such as `md5($pass.$salt)` and `md5($salt.$pass)` differ in the order of concatenation, which changes the derivation. The input string carries both fields with a separator.

Generic KDFs include PBKDF2, bcrypt, scrypt, and Argon2. Their verifier strings are self-describing: they include the algorithm, the parameters, the salt, and the derived value. This makes them easy to recognise and easy to migrate.

Operating system formats include Unix crypt variants, Windows NT hashes, and macOS formats. The prefix on the string often reveals the algorithm, such as `$6$` for SHA-crypt.

Network protocol formats include WPA handshakes, NetNTLM responses, Kerberos tickets, and challenge-response pairs. These need more than a digest: they include nonces, challenges, or message pairs. Hashcat provides converters in the hashcat-utils collection to turn capture files into the expected input format.

Document and archive formats include office documents, PDFs, ZIP archives, and encrypted disks. These usually require the file or a extracted structure rather than a simple text hash.

User-defined constructions allow a recipe to be supplied for unusual derivations. This appears in newer versions; check the installed help before relying on it.

## Recognising a format

The first clue is length. A 32-character hexadecimal string suggests MD5 or a truncated hash. Forty characters suggest SHA-1, sixty-four suggest SHA-256, and one hundred and twenty-eight suggest SHA-512. Length alone is not conclusive because many constructions truncate digests.

The second clue is structure. A string beginning with `$` is usually a modular crypt format: a prefix identifies the algorithm, followed by parameters and encoded fields separated by dollar signs. A string containing a colon may separate a username from a verifier or a digest from a salt.

The third clue is context. A verifier taken from a Linux shadow file is likely a crypt format. A value captured from a web application database may be a raw hash or a KDF string depending on the framework. A handshake from a wireless capture is a network protocol format.

Hashcat's `--identify` option tests an input file against all supported parsers and lists the modes that accept it. This is the most reliable method and should be used before choosing `-m`. It does not prove which algorithm produced the digest when several formats have the same shape, but it narrows the field.

`--example-hashes`, also available as `-H`, prints a valid example for each mode. Supplying `-m` restricts the output to one mode. Comparing your generated line with the printed example reveals the expected field order and separators.

## Generating safe test hashes

The following commands create genuine test values from dummy strings using Python's standard library. Because they are generated locally, there is no need to trust a published sample.

A bare SHA-256 digest:

```bash
printf 'lab-only-dummy-1' | sha256sum | cut -d' ' -f1 > lab-sha256.hash
```

An MD5 digest:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-md5.hash
```

A salted SHA-256 record in a simple `salt:digest` layout:

```bash
python3 - <<'PY' > lab-salted.hash
import hashlib
salt = b"salt1234"
password = b"lab-only-dummy-1"
print(salt.decode() + ":" + hashlib.sha256(salt + password).hexdigest())
PY
```

The exact digest strings are not reproduced here because they are produced on your machine. The point is that the format is created by you from a known dummy password, so the correct answer is known and no external data is used.

For a modular-crypt style record, use a maintained library rather than hand-writing the encoding. `argon2-cffi` produces a valid Argon2 string with parameters and salt embedded:

```bash
python3 - <<'PY' > lab-argon2.hash
from argon2 import PasswordHasher
print(PasswordHasher().hash("lab-only-dummy-1"))
PY
```

Confirm the mode with `hashcat --identify lab-argon2.hash` and print the expected format with `hashcat -m 34000 --example-hashes` on a version that includes that mode. Mode numbers can change, so the help output is the authority.

## Format comparison table

The following table summarises common formats at a conceptual level. Mode numbers are from the official lists accessed on 2026-11-25; confirm with `-hh` on your installed version.

| Format | Typical appearance | Identifier | Notes |
|---|---|---|---|
| MD5 | 32 hex characters | mode 0 | Fast, unsalted, unsafe for storage |
| SHA-1 | 40 hex characters | mode 100 | Fast, unsalted |
| SHA-256 | 64 hex characters | mode 1400 | Fast, unsalted |
| SHA-512 | 128 hex characters | mode 1700 | Fast, unsalted |
| Salted MD5 | digest plus salt | modes 10, 20 | Concatenation order matters |
| bcrypt | `$2b$cost$salt...` | mode 3200 in 6.2.x | Self-describing, cost embedded |
| Argon2 | `$argon2id$...` | mode 34000 | Self-describing, memory parameters |
| PBKDF2 | algorithm, iterations, salt, digest | mode 40024 for HMAC-SHA256 | Iterations embedded |
| WPA handshake | EAPOL and PMKID data | mode 22000 | Needs a converter for capture files |

The mode for bcrypt differs across versions because newer releases include bridged variants. Always verify with `--example-hashes`.

## Practical workflow for an unknown hash file

Copy the hash file into an isolated lab directory. Check the number of lines and confirm that each line has the same shape. Mixed formats in one file usually cause parsing errors.

Run `--identify` and note the candidate modes. If several are reported, use context to decide. A value from a Linux system is more likely a crypt format; a value from an application database is more likely a raw or KDF string.

Print the example hash for the chosen mode and compare field by field. Pay attention to separators. A colon in one mode may mean a username separator, while in another it separates the digest from the salt.

Generate a known test hash in that same format from a dummy password and confirm that a short attack recovers it. This end-to-end check proves that the mode, format, and command agree before you invest in a longer run.

## Troubleshooting format problems

No hashes loaded usually means a field is missing or a separator is wrong. Compare with `--example-hashes` character by character.

Hash rejected by parser may indicate an invalid character, such as a space at the end of a line. Inspect the file with `cat -A` to reveal hidden characters.

Several modes identified means the format is ambiguous. Use context and a generated known-answer test to disambiguate.

A run that never matches despite a correct password in the wordlist strongly suggests a wrong mode. Re-run identification and the known-answer test.

Mixed line formats cause some lines to be skipped. Normalise the file so that every line matches one mode.

## Security analysis

Understanding formats is a defensive skill because it lets an auditor classify stored verifiers without exposing passwords. Grouping records by prefix reveals which algorithms are in use and how many records need migration. A store dominated by fast unsalted formats should be treated as high risk.

Format knowledge also matters for incident response. If a breach exposes a database, the first question is which format the verifiers use. Fast unsalted hashes mean immediate forced resets; a memory-hard KDF with a pepper may allow a more deliberate response.

The limitation is that format identification does not reveal the work factor unless the format embeds it. A raw digest tells you nothing about how it was produced beyond the algorithm. A self-describing KDF string tells you everything except any pepper.

## Understanding modular crypt strings

Many modern verifier strings follow a structure inherited from Unix crypt. Fields are separated by dollar signs: an algorithm identifier, possibly a version, the parameters, the salt, and the derived value. This structure exists so that a verifier can be checked years later without external documentation.

An Argon2 string begins with an algorithm and version, followed by a parameter field naming memory, iterations, and parallelism, then an encoded salt and derived value. A bcrypt string begins with a version marker and a cost, followed by a combined salt and derived value. An SHA-crypt string begins with a numeric prefix identifying the hash function, then a salt and derived value.

Reading these fields is a defensive skill. An auditor can tell at a glance whether a verifier uses a memory-hard function and whether the cost is plausible. A query over the prefix field counts how many records still use an old algorithm. This can be done on a copy of the data without exposing derived values widely.

The absence of a self-describing structure is also informative. A bare hexadecimal digest carries no parameters, so an auditor cannot tell from the record alone how expensive the derivation was. Such records should be flagged for migration regardless of the algorithm.

## Converting capture formats

Network protocol modes need structured input that a packet capture does not provide directly. Hashcat-utils contains converters that extract the required fields from captures into a textual hash file. The exact workflow depends on the protocol and is outside the scope of this fundamentals series, but two principles apply.

First, use only captures you created from an owned access point or a prepared lab file. Capturing traffic from a third party is not acceptable. Second, preserve the original capture and the converted file together, and record the converter version and options. A conversion can fail silently, producing a file that parses but cannot be recovered.

For a lab exercise, generate a known handshake from your own equipment and confirm that a dummy password can be recovered from the converted file. That end-to-end test proves the conversion is correct.

## Field separators and escaping

The separator between fields is part of the mode definition. A colon may separate a username from a verifier in one mode and a digest from a salt in another. `--username` tells Hashcat to ignore a username field in some modes; check the installed help for the exact behaviour.

`-p` changes the separator used in hash lists and output. It does not change what a mode expects on input. Trying to make a mode accept a different layout by changing `-p` is a common mistake; the parser is defined by the module.

Hexadecimal input is supported through `--hex-salt`, `--hex-wordlist`, and related options. These are useful when a field contains bytes that cannot be represented in plain text. For printable lab data they are unnecessary and add a source of error.

## Practical classification exercise

Generate four test hashes: a bare MD5 digest, a salted MD5 record, an Argon2 string, and a PBKDF2 string from a maintained library. Place each in its own file. Run `--identify` on each and record the reported modes. Print `--example-hashes` for the expected mode and compare field by field. Then run a known-answer attack on each file with a one-word dummy list.

This exercise builds the habit of treating format identification as evidence. It also makes the difference between self-describing and non-self-describing formats concrete.

## Troubleshooting deeper

If a file with several formats produces parsing errors, split it by shape and process each group separately. If a line is rejected, inspect it with `cat -A` for hidden characters and compare its length with the documented example. If a mode is reported but the known-answer test fails, try the alternative salt order or encoding for that construction.

A run that finishes instantly with no recovery usually means the parser loaded no targets. Confirm the loaded count in the status output before investing time in a longer attack.

## Security and scope

Format knowledge helps defenders classify verifier stores and respond to breaches. It also helps an attacker, which is why this vault restricts every exercise to locally generated data. Never use real credential databases, and never submit hashes obtained from someone else's system.

For an audit, record the mode and format counts, the version of Hashcat used for identification, and the date. Preserve the evidence and clean up generated files afterwards.

## Keeping a format reference in the lab

Maintain a small local reference of generated test hashes, each with a note recording the dummy password, the generation command, and the identified mode. This gives you known-answer fixtures for every format you study. Because the values are generated locally, there is no provenance concern and no real credential involved.

Store the fixture directory outside any shared location and remove it when the lab ends. A fixture file without its accompanying note is much less useful, because the mode and construction cannot be recovered from the digest alone.

## Summary

Hashcat modes define both the derivation and the input format. Recognise formats by length, structure, and context, then confirm with `--identify` and `--example-hashes`. Generate your own test hashes from dummy strings so that the correct answer is known. Keep every hash file in an isolated lab directory, and record the mode used in any result.

## Related notes

- [[Hash-Modes]]
- [[Hashcat-Overview]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, hash mode list and example hashes](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) — Hashcat Project, current. Accessed 2026-11-25.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Wu and contributors, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
