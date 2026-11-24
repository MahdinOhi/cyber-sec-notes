---
title: Hash Modes
aliases:
  - hashcat hash modes
  - Hash Type Numbers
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

# Hash Modes

> [!info]+ Key idea
>
> A hash mode is a number that tells Hashcat which algorithm, input format, and derivation to use. Selecting the right mode is a prerequisite for every job, and the tool provides `--identify` and `--example-hashes` to make that decision evidence-based.

> [!warning]+ Authorized use only
>
> All examples use hashes generated locally from dummy strings. Never test modes against verifier strings from real accounts.

## Introduction

Hashcat's hash modes are numbered identifiers. Each number maps to a module that knows how to parse an input line, derive a value from a candidate, and compare it with the target. There are hundreds of modes covering raw digests, salted constructions, password KDFs, operating system verifiers, network protocols, and encrypted file formats.

Mode numbers are not stable across major releases. A number that exists in one version may be renamed, replaced, or supplemented by a bridged variant in another. The official wiki list accessed on 2026-11-25 reflects the 8.x series, while this vault documents the 6.2.x baseline. Never copy a mode number from a webpage without checking the installed help.

The tool can sometimes autodetect a mode from the input format, but autodetection is unreliable when many algorithms produce the same digest length. For a 32-character hexadecimal string, for example, MD5 is only one of several possibilities. Set `-m` explicitly whenever you know the format.

## Finding the right mode

The recommended sequence is:

Generate or obtain a test hash in a controlled way. In this vault it is always generated locally from a dummy string.

Run `hashcat --identify` on the file. The tool lists modes whose parsers accept the input.

Run `hashcat -m <candidate> --example-hashes` to see a valid example for each candidate mode.

Compare the example field by field with your generated line, including separators and ordering.

Run a known-answer attack: put the dummy password in a one-word list and confirm that a short job recovers it.

Only then run the real lab workload.

This sequence converts mode selection from guesswork into a verified decision. Skipping it is the most common reason a job reports exhausted without finding a password that is in the wordlist.

## Common modes and their meaning

The following table lists frequently encountered modes. Numbers are from the official lists; confirm on your version with `-hh`.

| Mode | Name | Category | Typical use in labs |
|---|---|---|---|
| 0 | MD5 | Raw hash | Teaching fast hashes |
| 100 | SHA1 | Raw hash | Legacy formats |
| 1400 | SHA2-256 | Raw hash | Generated digest exercises |
| 1700 | SHA2-512 | Raw hash | Generated digest exercises |
| 10 | md5($pass.$salt) | Salted raw | Salt order demonstration |
| 20 | md5($salt.$pass) | Salted raw | Salt order demonstration |
| 2600 | md5(md5($pass)) | Iterated raw | Legacy application format |
| 400 | phpass | Generic KDF | Older CMS verifiers |
| 8900 | scrypt | Generic KDF | Memory-hard comparison |
| 34000 | Argon2 | Generic KDF | Memory-hard comparison |
| 40024 | PBKDF2-HMAC-SHA256 | Generic KDF | Standard KDF format |
| 5600 | NetNTLMv2 | Network protocol | Prepared lab captures |
| 22000 | WPA PMKID and EAPOL | Network protocol | Owned AP capture |

Mode 3200 is bcrypt in the 6.2.x series; newer lists include several bcrypt variants with bridged implementations. Check `--example-hashes` before using it.

## Salt order matters

Modes 10 and 20 illustrate a subtle but important point. Both use MD5 with a password and a salt, but they concatenate in different orders. `md5($pass.$salt)` and `md5($salt.$pass)` produce different digests for the same inputs. A tool cannot guess the order from the digest; the mode must be chosen from knowledge of how the verifier was produced.

The same issue appears with UTF-16 encodings. Modes such as `md5(utf16le($pass))` exist because some systems convert the password to UTF-16 before hashing. A byte-for-byte difference in the input changes the output completely.

This is why a known-answer test is valuable. Generate the digest locally with the exact construction you believe the mode represents, then confirm that the mode recovers it. If it does not, try the alternative order or encoding.

## Mode information options

`--example-hashes` prints a valid hash string for one or all modes. With `-m` it restricts output to a single mode, which is the most useful form.

`-H` and `-HH` show hash information in greater detail, depending on version. These options report the mode number, name, and category. They do not replace the help output for option syntax.

`--identify` tests an input file against parsers and lists matching modes. It is read-only and performs no cracking, so it is safe as a first step.

`-m` selects the mode for the run. It is required for almost all lab work.

The following commands demonstrate the workflow with a generated MD5 hash:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-md5.hash
hashcat --identify lab-md5.hash
hashcat -m 0 --example-hashes | head -8
hashcat -m 0 -a 0 lab-md5.hash <(printf 'lab-only-dummy-1\n') --status
```

The process substitution supplies a one-word dummy list. If the shell does not support it, write the word to a file instead. The run should report a recovery; if it does not, re-check the mode and the file contents.

## Version differences

The 6.2.x help output lists modes by number and category in a generated table. The 8.x wiki list adds many bridged modes, including FPGA or Python backed variants, and a user-defined hash recipe mode with its own option.

A few consequences for this series:

Bridged modes in newer versions should not be assumed present in 6.2.x.

A mode number from a recent forum post may refer to a construction that did not exist in the baseline.

Mode names can change even when the number stays the same, so record both in a lab report.

When in doubt, use `hashcat -hh` on the installed machine and treat that output as authoritative.

## Custom recipes and user-defined modes

Newer releases include a mode that accepts a hash recipe string, allowing constructions such as nested hashes with a salt to be described without compiling a kernel. This is useful for unusual legacy formats. It is not part of the 6.2.x baseline, so a lab using 6.2.x should not depend on it. If your version supports it, record the exact recipe string in the report because it is part of the result.

## Security analysis

Mode knowledge is a defensive capability. An auditor can classify a verifier store by mode and identify records that need migration. A fast unsalted mode in a production database is a clear finding; a memory-hard KDF mode with strong parameters is a positive finding.

Mode knowledge also clarifies an incident. If a breach exposes verifiers in a mode that is cheap to attack, assume compromise and force resets. If the mode is a memory-hard KDF and a pepper was used, the response can be more measured.

The limitation is that modes describe the verifier, not the password. A strong mode cannot rescue a weak password, and a weak mode is not the only route to account takeover. Phishing and reuse bypass the offline problem entirely.

## Troubleshooting mode selection

No hashes loaded: the parser rejected every line. Compare with `--example-hashes`.

Several modes identified: use context and a known-answer test to choose.

Run completes but never matches: the mode is probably wrong even if the line parsed. A salt order or encoding mismatch is common.

Unexpectedly slow or fast: different modes have very different costs. Confirm the mode before interpreting a benchmark.

Mode not found: the installed version may not include it. Check `-hh` and consider a different documented mode for the lab.

## Categories in more detail

The official mode list groups modes by category, and the category tells you a lot about the practical behaviour of a job.

Raw hash modes take a bare digest. They are fast, have no salt, and are useful mainly for teaching and for legacy formats. Because there is no salt, a single precomputation could serve many targets. In a lab exercise this makes them convenient; in a production system it is a serious weakness.

Salted and iterated raw hash modes include a salt and possibly repeated application of the underlying hash. The concatenation order is part of the mode definition, which is why two modes with the same hash function are not interchangeable. The mode list includes many such variants, reflecting the many ways applications have combined passwords and salts over the years.

Generic KDF modes cover PBKDF2, bcrypt, scrypt, Argon2, phpass, and yescrypt. Their verifier strings are self-describing, so the parameters travel with the hash. These modes are slow by design; a benchmark against one is a measure of both the algorithm and the chosen parameters.

Operating system modes cover Unix and Windows verifier formats. The prefix on the string usually identifies the algorithm. Linux shadow entries may use SHA-crypt or yescrypt depending on the distribution and version, so read the actual file rather than assuming a prefix.

Network protocol modes need structured input: challenges, nonces, message pairs, or handshake data. A raw digest is not enough. Converters in hashcat-utils turn capture files into the expected textual format. Using an owned access point or a prepared capture is essential.

Document and archive modes operate on extracted structures from files. They are outside the scope of this lab series, but the same principle applies: use files you created.

## Reading the mode list

The help output arranges modes in a table with number, name, and category. Reading it is a skill worth practising. Identify the algorithm in the name, then check the category to see whether a salt or extra data is implied. A name containing `$salt` means the salt is part of the derivation. A name containing a hash function inside another, such as `md5(md5($pass))`, indicates iterated construction.

UTF-16 variants appear in the list because some systems convert passwords before hashing. A mode named with `utf16le` expects a different byte sequence from the plain variant. If a generated hash uses one encoding and the mode expects another, no candidate will match.

Bridged modes in current releases delegate to another implementation, such as a reference KDF or a hardware bridge. They are not part of the 6.2.x baseline. Their presence in online documentation is a frequent source of confusion.

## Worked disambiguation example

Generate two digests from the same dummy password with different constructions. The first is a bare MD5 digest. The second is an MD5 digest with a salt prefix.

```bash
python3 - <<'PY' > lab-two-modes.hash
import hashlib
p = b"lab-only-dummy-1"
s = b"salt1234"
print(hashlib.md5(p).hexdigest())
print(hashlib.md5(s + p).hexdigest() + ":" + s.decode())
PY
```

Run `--identify` on the file. The tool will report different candidate modes for each line. Use `--example-hashes` on the candidate modes to see which format includes the salt field and where it sits.

Then run a known-answer attack on each line with the correct mode. Both should recover the same dummy password. The exercise demonstrates that the digest alone does not identify the construction; the format and context do.

## Mode selection in an audit

When auditing a verifier store, group records by their encoded prefix and count each group. This reveals which modes are present without exposing plaintext. A group using a fast raw hash should be flagged for migration. A group using a memory-hard KDF with strong parameters is acceptable. Records lacking a self-describing format are harder to classify and should be reviewed manually.

After a breach, the mode determines the response. Fast unsalted modes mean immediate forced resets. A memory-hard KDF with a pepper may allow time for a measured response. Record the finding with the mode number and the date.

## Common misconceptions

Autodetection is not a substitute for identification. It narrows possibilities but cannot distinguish constructions that produce the same digest length.

A mode number is not an algorithm name. The same underlying hash can appear in several modes with different salt orders or encodings.

A higher mode number does not mean a newer or stronger algorithm. Numbers are identifiers assigned as modes were added.

Mode lists change between versions. Record the version and the mode name together.

A self-describing KDF string still does not reveal a pepper. The pepper is outside the verifier by design.

## Validation checklist

Confirm the version, run `--identify`, print `--example-hashes`, compare fields, generate a known-answer hash in the same format, and confirm recovery before committing to a longer job. Record all of these steps in the lab report.

## Practical mode audit checklist

When presented with a verifier store in an authorised audit, work in this order. Count lines. Group by visible prefix or length. Run identification on a representative sample rather than the whole file, because parsers behave the same on every line of a format. Print example hashes for the candidate modes. Compare field counts and lengths. Generate a known-answer hash in each suspected format and confirm recovery. Only then process the full file.

Record the counts, the identified modes, the version of Hashcat used, and the date. Flag any record whose format cannot be identified, because it may use a deprecated or custom construction that needs manual review. A format audit is a cheap, high-value activity that does not require recovering any password.

## Final checklist

Record the tool version, the mode number and name, the identification result, the example hash used for comparison, and the result of the known-answer test. A job reported without the mode number and version cannot be reproduced, because numbering changes between releases. Confirm the input format field by field and keep the generated test hash with its dummy password in the lab notes.

## Defensive takeaway

A mode audit is a cheap way to find weak verifier storage. Group records by prefix and length, identify the modes on a sample, and report the counts. Any fast unsalted mode in production should be flagged for migration and forced resets if a breach is suspected. A self-describing memory-hard KDF with strong parameters is a positive finding. Record the mode numbers and the version used for identification so the audit can be repeated.

## Summary

A hash mode ties together an input format, a derivation, and a comparison. Identify unknown inputs with `--identify`, confirm the format with `--example-hashes`, and validate with a known-answer test on a hash you generated. Mode numbers change between releases, so record the version and the mode name alongside every result. Keep every exercise on dummy data.

## Related notes

- [[Supported-Hash-Formats]]
- [[Attack-Modes]]
- [[Benchmarking]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, hash mode list](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat GitHub repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
