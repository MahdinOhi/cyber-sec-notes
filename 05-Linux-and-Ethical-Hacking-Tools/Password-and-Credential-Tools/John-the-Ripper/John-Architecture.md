---
title: John the Ripper Architecture
aliases:
  - JtR Architecture
  - John Internals
tags:
  - john-the-ripper
  - password-cracking
  - internals
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Architecture

> [!info]+ Key idea
>
> John the Ripper is a pipeline: a loader turns input files into internal hashes, a format layer computes candidate hashes, a mode generates guesses, and a session layer records progress. Understanding each layer explains why some runs are fast and others are slow, and why a wrong format choice wastes the whole run.

## Introduction

This note looks inside John the Ripper rather than at its command line. The goal is to explain how data moves through the program, where the expensive work happens, and which configuration files influence each stage. The description applies to the free Jumbo edition on Linux, with the textbook baseline of 1.9.0 Jumbo. Builds differ, so confirm details with `john --list=build-info` on the installed system.

Understanding the architecture has practical value. When a run loads zero hashes, the fault is in the loader or the format choice. When a run is unexpectedly slow, the cause is usually salts, the key derivation function, or insufficient parallelism in the candidate generator. When a run stops and resumes correctly, the session layer is doing its job. Architecture knowledge turns troubleshooting from guesswork into a systematic process.

> [!warning+] Authorized lab only
>
> Everything described here assumes hashes generated locally from dummy passwords in an isolated lab. Do not point these tools at production shadow files or third-party systems.

## The four layers

It is useful to separate John into four logical layers, even though the source code does not expose them as cleanly as a diagram suggests.

- The input layer reads one or more files, applies format detection or a forced format, and builds the in-memory hash list. Converter utilities feed this layer when the original evidence is an archive or document rather than a text hash.
- The format layer holds the algorithm-specific code. It knows the salt layout, the number of key derivation iterations, the maximum password length, and how to compare a computed value with the stored one.
- The candidate layer produces guesses using a mode and, where applicable, the rules engine. It is deliberately decoupled from the format so that any mode can feed any format.
- The session and output layer checkpoints progress, coordinates parallel workers, writes the pot file, and renders the status display.

```mermaid
flowchart TD
    subgraph INPUT["Input layer"]
      F["Hash file"] --> L["Loader"]
      C["Converter output"] --> L
      L --> D["Detect or force format"]
    end
    subgraph GUESS["Candidate layer"]
      M["Mode"] --> R["Rules engine"]
      R --> P["Candidate password"]
    end
    subgraph VERIFY["Format layer"]
      P --> K["Salt plus KDF"]
      D --> K
      K --> CMP["Compare with stored hash"]
    end
    subgraph OUTPUT["Session and output layer"]
      CMP --> HIT{"Match?"}
      HIT -->|"Yes"| POT["Pot file"]
      HIT -->|"No"| NXT["Next candidate"]
      POT --> REC["Status and report"]
      S["Checkpoint file"] --> REC
    end
```

The diagram emphasizes an important fact: the format layer is shared. Every guess must pass through it, so its cost multiplies by the number of candidates. When many salts exist, the loader stores hashes grouped by salt, and the cost multiplies again. This is why a single raw MD5 hash can be tested millions of times per second while a set of bcrypt hashes with unique salts may manage only thousands.

## The input layer and format detection

John accepts hash files whose lines follow a documented textual syntax. For Unix crypt hashes, a line may be as simple as a hash string, or it may include a username and other fields separated by colons. The loader parses these fields and keeps the username for single crack mode and for reporting.

Format detection is automatic when `--format` is not supplied. John examines the structure of the loaded hashes and chooses a format that matches. Detection works well for clean files containing one hash type, because schemes have distinctive markers such as the `$1$`, `$5$`, `$6$`, and `$2a$` prefixes. It fails or chooses unexpectedly when a file mixes formats, because John can only process one format per invocation. In that case the correct approach is to split the file and run once per format with an explicit `--format`.

Converters are the other entry point. Utilities such as `zip2john`, `rar2john`, `7z2john`, `pdf2john`, and `ssh2john` parse a container or document and emit a hash line in John's syntax. They are separate programs because the extraction logic is unrelated to the guessing engine. A converter version mismatch is a known cause of failure, particularly for archive formats that changed their encryption scheme between releases.

The loader also applies selection options. The `--users`, `--groups`, and `--shells` options restrict which accounts are loaded, and `--salts` can prioritise salts with a certain number of hashes. These options reduce the working set and can be valuable in a large lab file, but they are unnecessary for small generated sets.

## Internal hash representation

Once loaded, hashes are kept in structures that separate the salt from the digest and, where relevant, from the username. This separation matters because the expensive computation is a function of password and salt; if several accounts share one salt, one computation can be compared against several stored digests. That is the reason single crack mode is fast: it restricts each guess to the accounts whose information produced it, and it exploits shared salts where they exist.

For salted formats, John groups work by salt. A candidate password is combined with one salt, the slow derivation runs once, and the result is compared with every hash using that salt. For saltless formats such as raw MD5, one computation is compared with every loaded hash, which is why large saltless sets are relatively cheap to test. The number of distinct salts is therefore a better predictor of runtime than the number of hashes.

The maximum password length is another format property stored at this stage. Traditional DES crypt only uses the first eight characters, so longer candidates collapse onto the same effective password. bcrypt has a limit around 72 bytes in the common implementation. John enforces these limits when generating candidates and when reporting, which prevents wasted work but can surprise a reader who expects the full input string to matter.

## The format layer and key derivation

The format layer implements the cryptographic check. For a classic DES crypt hash, the password is truncated and expanded into a DES key, then used to encrypt a constant block repeatedly. For MD5-crypt and SHA-crypt, the password and salt are mixed through many rounds of a hash function. For bcrypt, the Blowfish key schedule is repeatedly rekeyed, which is expensive in both time and memory. For yescrypt and scrypt, memory hardness adds a large random-access working set to slow down specialised hardware.

Each format module exposes a small interface to the rest of John: initialise a database from loaded hashes, generate a key from a candidate, compare against stored values, and report format properties. This uniform interface is why adding a new format does not require rewriting the modes. The Jumbo edition contains a large collection of such modules, and the list can be inspected with `john --list=formats`.

The dynamic formats are a notable extension. They describe common web-application constructions such as `md5(md5(password))` or `sha256(salt.password)` using a symbolic recipe, without compiling a dedicated C module. This gives Jumbo enormous breadth for legacy application hashes. The recipe is parsed at startup and mapped onto a generic engine, so it is slower than a hand-optimised module but far more flexible. See [[Custom-Formats]] for the syntax and its limits.

## The candidate layer and the rules engine

Candidate generation is where the cracking modes live. Single crack derives guesses from account data. Wordlist mode reads a file. Incremental mode walks a frequency-ordered keyspace. Mask mode enumerates a pattern. External mode runs user-supplied code. All of them eventually call the same format layer with one candidate at a time.

The rules engine is a compact transformation language applied to each word. A rule is a sequence of commands such as lowercase, uppercase, reverse, append a character, or insert a string. John's rule syntax also supports character classes and a preprocessor that expands a single source line into many rules. The preprocessor is important for performance: it lets a reader express a hundred related rules compactly, and John expands them at startup without holding all expanded rules in memory.

Rule reject flags are evaluated before commands run. A flag can reject a rule when the hash type is not case sensitive, when the hash type does not support eight-bit characters, or when the resulting word would fall outside the minimum or maximum length. These flags avoid wasted computation and are one reason the same rule set behaves differently on DES crypt and on bcrypt.

Rules are shared between modes in the sense that the same engine is used, but the rule sets are separate sections in the configuration file. Wordlist mode uses `[List.Rules:Wordlist]` when `--rules` is supplied. Single crack mode always uses `[List.Rules:Single]`, which contains extra commands for word pairs drawn from full names. Confusing the two is a common mistake. The full syntax is documented in [[Rules-John]].

## The session and output layer

A session is a named run with its own checkpoint file. When `--session=NAME` is supplied, John writes state to a file named after the session with a `.rec` suffix. At intervals, and when the user interrupts cleanly, the current position in the candidate stream is saved. `--restore=NAME` reads that state and continues. Without a session name, the default file is `john.rec`.

Progress reporting uses the same state. Pressing a key during a run prints a status summary; `--status=NAME` prints the status of a named or detached session. On Unix systems, sending a hangup signal to a running John process causes it to flush its state so that a separate `--status` invocation can read fresh information. These mechanics are covered in detail in [[Session-Management-John]] and [[Restore-John]].

Parallelism is coordinated here too. John supports OpenMP threading in builds compiled with it, `--fork` to spawn several processes on Unix-like systems, and `--node=MIN-MAX/TOTAL` to divide a keyspace across machines. With `--fork`, each worker keeps its own checkpoint file, and the main file records the fork count so that restore can reconstruct the set. There is limited communication between workers: a hash cracked by one worker may still be tested by others until the session is interrupted and restored. This matters most when many salts are present.

## Configuration files and their role

Configuration is plain text in an INI-like format. Sections are named in square brackets, and entries are simple assignments or rule lines. The main file is `john.conf` in John's home directory, and a local override file such as `john.local.conf` can be included so upgrades do not destroy custom work.

The sections that matter most are the rule lists, the incremental mode definitions, the mask placeholders, and the user character classes. `[List.Rules:Wordlist]` and `[List.Rules:Single]` hold rules. `[Incremental:NAME]` defines a charset file and length limits. `[Mask]` defines numbered placeholders for mask mode. `[UserClasses]` defines custom classes usable in rules. Editing these sections changes behaviour without recompiling, which makes configuration the main lever for advanced users.

With Jumbo, additional configuration files may be included for format-specific settings. The installed `john.conf` is the authoritative reference for section names on a given build, and reading it is faster than guessing.

## Where the time goes

A useful mental model for runtime is a product of three factors: the number of candidates generated, the cost of one format computation for one salt, and the number of distinct salts. Reducing any factor reduces total time. Wordlist mode with rules reduces candidates by focusing on likely guesses. A memory-hard hash increases the cost per candidate and is therefore a defence. Removing unused accounts reduces the salt count in an audit file.

Overhead from the candidate generator also matters. For a slow hash, the generator can easily stay ahead of the cryptographic workers, so rules and complex modes are effectively free. For a fast hash such as LM or raw MD5, generator overhead can dominate, and `--fork` is often more efficient than OpenMP because it avoids thread synchronisation on each candidate. Benchmarking both approaches on the actual lab hardware is the only reliable way to choose.

## A single guess through the pipeline

Following one candidate end to end makes the layers concrete. Assume a lab file contains a SHA-crypt hash with a known salt, and the user runs wordlist mode with rules.

1. The loader reads the hash line, extracts the username and the `$6$` prefix, and records the salt and the stored digest in the hash database. If the line had been malformed, it would be skipped and the loaded count would drop.
2. Because no `--format` was given, detection selects the SHA-crypt module. The module reports its maximum length and the fact that the scheme is case sensitive, so case-changing rules will not be rejected.
3. Wordlist mode reads one source word. The rules engine applies each rule in order, producing a candidate such as a capitalised word with a digit appended. A reject flag might discard the candidate before hashing if it is too long.
4. The candidate and the salt enter the format layer. SHA-crypt performs its many rounds of mixing and produces a digest.
5. The digest is compared with the stored value. If they differ, the candidate is discarded and the generator produces the next one. If they match, the username and plaintext are written to the pot file.
6. Periodically the session layer records how far the generator has progressed, so an interruption can resume at the same point rather than starting over.

Nothing in this sequence touches the network or changes any account. The entire run is a local computation over data the reader generated. That property is precisely what makes offline recovery both useful for audits and dangerous in the wrong hands.

## The configuration home directory

John's notion of a home directory is a recurring source of confusion. In the documentation, `$JOHN` refers to the directory where John looks for `john.conf`, writes `john.pot`, and stores checkpoint files. Distribution packages usually set this to a system path such as `/etc/john` for configuration and a user-writable path for the pot file, while source builds use the `run/` directory of the checkout. Environment variables can override this location.

This design has two consequences. First, a reader may run `john --show` and see no results even though a run succeeded, because the two invocations used different home directories and therefore different pot files. Second, checkpoint restore is tied to the same directory; changing environment between runs can make a session appear missing. Confirming the effective home directory and keeping it constant across a lab exercise avoids both problems.

## Failure modes rooted in architecture

Several failures follow directly from the design. A format mismatch loads zero hashes or detects the wrong scheme. A mixed-format file causes some hashes to be ignored. A wrong charset file makes incremental mode explore an unhelpful keyspace. A rule set with too many expanded rules produces so many candidates that even a fast mode never finishes. A session restored with a different format or hash file resumes at a position that no longer makes sense, wasting time.

Each of these has a diagnostic that follows from the layer involved. Loader problems are visible in the loaded count. Format problems are visible in the detected format name and in `john --test`. Candidate problems are visible with `--stdout`, which prints guesses without hashing them. Session problems are visible in the checkpoint file and in `--status`. This mapping is the basis of [[Troubleshooting-John]].

## Summary

John's architecture is a clean separation between reading hashes, generating guesses, verifying them through a format-specific expensive computation, and recording progress. The separation explains the tool's flexibility and its performance characteristics. Once the reader can name the layer responsible for a symptom, most operational problems become straightforward to diagnose and fix.

## References

- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper wordlist rules syntax](https://www.openwall.com/john/doc/RULES.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
