---
title: John the Ripper Single Crack Mode
aliases:
  - JtR Single Mode
  - Single Crack
tags:
  - john-the-ripper
  - password-cracking
  - single-crack
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Single Crack Mode

> [!info]+ Key idea
>
> Single crack mode guesses passwords from the account information stored beside the hash itself, such as usernames, full names, and home directory names. It is fast, highly targeted, and the recommended first mode in an authorized audit.

## Introduction

Single crack mode is the mode John's documentation tells readers to start with. Instead of importing an external wordlist, it derives candidate passwords from the hash file's own fields. A user named `jsmith` with a full name of `John Smith` and a home directory of `/home/jsmith` supplies several natural guesses. John then applies a large set of mangling rules to those words.

The mode is fast for a subtle reason. A guess derived from one account is tested mainly against that account, not against every hash in the file. The exception is that successful guesses are also tried against all loaded hashes, because people sometimes reuse passwords. This targeted approach means a large rule set is affordable, which is why single crack rules are more extensive than wordlist rules.

> [!warning+] Authorized lab only
>
> Use generated account files with invented names and dummy passwords in a local VM. Never run this mode against production shadow files or harvested account data.

## Fundamentals and history

Single crack mode grew out of early Unix password auditing, where the password file contained far more than a hash. Historically, `/etc/passwd` was world-readable and held usernames, full names, office locations, and home directories. Attackers realised that these fields were excellent password guesses. John formalised the technique into a mode that reads the same fields and applies systematic transformations.

Modern systems moved hashes to a restricted shadow file, but the technique survives because converted lab files can still include username fields. The mode also works against application hash files where an email address or display name accompanies the hash. The underlying insight is unchanged: people often choose passwords related to their identity.

This is why the mode is both effective and ethically sensitive. It uses personal information, so a real-world run against accounts without permission would be a serious violation. In the lab, all identity data is fabricated, so the exercise is safe and instructive.

## What information the mode uses

The loader preserves several fields from each hash line.

- The login name, which is the primary source of guesses.
- The GECOS or full name field, which may contain one or more words.
- The home directory name, which often mirrors the login.
- The group or shell information when supplied through conversion utilities.

Word pair handling is a special feature of single crack rules. A full name such as `John Smith` yields the words `John` and `Smith`, and the single crack rule syntax has commands that act on the first word, the second word, or their concatenation. This allows rules such as lowercase the first word, uppercase the second, and join them, which produces candidates like `johnSMITH`.

The mode also uses salts intelligently. If several accounts share a salt, a guess derived from one account may be tested against the others at low additional cost. The documentation notes that running the mode on several password files at once can sometimes recover more passwords than running it on each file separately, because of this sharing.

## Configuration and rules

Single crack mode always enables its rule set; there is no flag to disable rules in this mode. The rules live in the `[List.Rules:Single]` section of `john.conf`. This separation matters because single rules use extra commands unavailable in wordlist rules, specifically the word pair controls described above.

A configuration section can include another section with a period directive, so a lab can define a compact custom rule list that includes the defaults. Editing a local copy of the configuration is safer than editing the packaged file, because package upgrades can replace the original.

Successful guesses discovered in single crack mode are added to a pool and tried against all hashes. This behaviour is built into the mode and cannot be switched off with a simple flag. It is one reason the mode recovers more than a naive reading of the rules would suggest.

## Commands and options

The simplest invocation names only the hash file.

```bash
john --single lab-hashes.txt
```

The `--single` option enables single crack mode explicitly. If no mode option is supplied, John runs its default sequence, which normally begins with single crack mode. Stating the mode explicitly makes the run reproducible and is good practice in an audit.

To combine account data that was split across two files, use `unshadow`.

```bash
unshadow lab-passwd.txt lab-shadow.txt > combined.txt
john --single combined.txt
```

The `unshadow` utility merges a passwd file and a shadow file into one input for John. In a lab, both files are generated and contain invented users. The benefit is that GECOS fields and home directories become available, which feeds the single crack rules. Without this merge, only the hash lines are present and many rules have no source words.

To preview the guesses without hashing them, note that `--stdout` is not available for single crack mode. The official documentation explicitly excludes single crack from that option. The practical alternative is to inspect the rule section in `john.conf` and reason about it, or to run the mode against a small generated file and observe recovered candidates through `john --show`.

To restrict which accounts are loaded, use selection options.

```bash
john --single --users=jsmith,ademo lab-hashes.txt
```

The `--users` option loads only named accounts, which is useful when a lab file contains many entries and the exercise focuses on a few. A leading dash inverts the selection. Related options include `--groups` and `--shells`, which filter on group membership and login shell.

## Practical lab exercise

The exercise creates a passwd and shadow pair with invented users and a password that is derived from one username. It stays entirely inside a local directory.

```bash
mkdir -p ~/jtr-lab/single
cd ~/jtr-lab/single
printf '%s\n' 'labuser:x:1001:1001:Lab User,,,:/home/labuser:/bin/bash' > lab-passwd.txt
openssl passwd -6 -salt Single1 'labuser2026' > lab-shadow.txt
unshadow lab-passwd.txt lab-shadow.txt > combined.txt
```

The first line creates the working directory. The second writes a fabricated passwd entry with a full name and home directory. The third generates a hash from a dummy password that deliberately resembles the username. The fourth merges the files. Note that a real shadow line would contain the username before the hash; prepend it with the same name if the local `openssl` output lacks it.

Now run the mode.

```bash
john --single combined.txt
john --show combined.txt
```

The first command derives guesses from `labuser`, `Lab User`, and `/home/labuser`, applies single crack rules, and tests them. The second reports the recovered plaintext. If the password is recovered, the exercise demonstrates why identity-derived passwords are weak. If it is not, confirm that the hash line includes the username and that the full name field is present.

To compare with wordlist mode, run a small list that does not contain the derived variants.

```bash
printf '%s\n' 'winter' 'garden' > tiny.txt
john --wordlist=tiny.txt --rules combined.txt
```

This run should not recover the dummy password, illustrating that single crack exploits information the wordlist does not have.

Clean up the generated files and pot entries when finished.

## Flow diagram

```mermaid
flowchart TD
    A["Generated passwd and shadow"] --> B["unshadow merge"]
    B --> C["Loader keeps username and full name"]
    C --> D["Extract source words"]
    D --> E["Apply single crack rules"]
    E --> F["Word pair commands"]
    F --> G["Candidate password"]
    G --> H["Test against that account"]
    G --> I["Test successful guesses globally"]
    H --> J["Pot file"]
    I --> J
```

The two arrows from candidate to testing show the distinctive behaviour of this mode: local testing first, then global reuse of any successful guess.

## Security analysis

The prerequisite for single crack mode is access to account metadata together with hashes. That is exactly why shadow files are restricted and why full names are considered sensitive when paired with credentials. The impact of a successful run is measured in recovered accounts, and the attack leaves no trace on the target service because no login is attempted.

Detection focuses on the hash store. Monitor reads of `/etc/shadow`, database exports containing password columns, and unusual access to identity stores. Endpoint rules can look for the `unshadow` utility or for processes opening both a passwd and a shadow file in a short window. These signals produce false positives during legitimate audits, so correlate them with authorized change records.

Remediation has several parts. Use a password hashing scheme that makes each guess expensive, so a large single crack rule set is not affordable. Enforce password policies that reject any password containing the username or parts of the full name; proactive checkers such as passwdqc can do this at creation time. Remove unnecessary fields from converted files when they are not needed for the audit. Add multi-factor authentication so one recovered password is insufficient.

From an ATT&CK perspective, this maps to T1110.002 Password Cracking and to collection techniques for account data. Linking the lab exercise to those techniques helps build detection content.

## Advanced usage

Running several generated hash files together can increase the recovery count because shared salts and global reuse of guesses interact. In a lab, combine two small files and compare the result with separate runs. Record both outcomes to understand the effect.

Rule selection can be tailored by editing a local configuration copy. A reader can remove rules that are irrelevant to the lab password policy, which speeds up the run, or add rules that reflect a specific pattern being tested. Because `--stdout` is unavailable for this mode, changes should be validated by running against a tiny hash file where every outcome can be inspected.

Single crack mode can be combined with named sessions so an interrupted run resumes cleanly. This is less important than for wordlist mode because single crack usually finishes quickly, but it matters when a lab file is large or the format is slow.

## Common errors

Zero recovered passwords often means the input file lacks a username field. Use `unshadow` to merge generated files and confirm that each line begins with an account name.

An unexpected format detection error means the hash line was not in the expected syntax. Inspect the generated file with `head` and force the format if necessary.

Very slow progress usually indicates a slow hash format or many unique salts, not a problem with the mode. Benchmark with `john --test`.

A message about `--stdout` being unsupported is expected behaviour for single crack mode and does not indicate a broken installation.

## Why the mode is fast: a cost model

The speed advantage of single crack mode is best understood with a simple model. Suppose a lab file contains one hundred accounts. A wordlist with ten thousand lines and one hundred rules produces one million candidates. If each candidate were tested against every account, the format layer would perform one hundred million comparisons, before considering salts. Single crack mode instead derives a small number of guesses per account and tests them mainly against that account. With ten source words and one hundred rules per account, the total is roughly one hundred thousand targeted tests plus the global reuse of any guesses that succeed.

This is a reduction of about three orders of magnitude in the common case. It is why the mode can afford a much larger rule set than wordlist mode. It also explains the limitation: if the password has no relationship to any identity field, single crack mode will not find it, no matter how many rules are applied. The mode trades breadth for focus.

Salts modify the model. If all one hundred accounts share one salt, one derivation can be compared against many stored digests, which speeds up both modes. If each account has a unique salt, each candidate must be combined with each salt, which multiplies the cost. Modern systems use unique salts, so the advantage of targeted testing remains important.

## Detection engineering in detail

A defender who wants to detect offline password auditing must look at the host where the cracking runs, because the target service sees nothing. Useful telemetry sources include process creation events, command line logging, file access audits on credential stores, and endpoint detection alerts for known tool names. John itself is a legitimate administrative tool in some environments, so tool-name detections alone generate false positives. Correlate a process event with a large read of a shadow file or an unusual archive of hash data.

A second signal is resource consumption. A long wordlist or incremental run keeps one or more CPU cores busy for an extended period. On a workstation that normally idles, sustained high CPU combined with a large temporary file is suspicious. GPU-based tools such as Hashcat produce a comparable signal on graphics hardware. These signals are weak on their own and strong when combined with access to credential material.

A third signal is data movement. Exporting a database table containing password hashes, copying a shadow file to a home directory, or staging archive files for conversion are all preparation steps. Data loss prevention rules can flag them. The ATT&CK collection and credential access tactics provide a structured way to map these behaviours to detection coverage.

Remediation is layered. Restrict read access to hash stores, audit that access, rotate credentials after suspected theft, migrate weak hash formats, and deploy multi-factor authentication. Each layer is independent: even if one fails, the others still raise the cost of an attacker.

## Troubleshooting scenarios

If the run reports zero loaded hashes, the most likely cause is that the input file has no username field or the hash syntax is malformed. Rebuild the generated files and inspect the first line. If the merged file was produced by `unshadow`, confirm that both source files use the same account names.

If the run finishes immediately with no recoveries, the rules may not be reaching the intended candidates. Because single crack mode does not support candidate output to standard output, create a tiny generated file with a password that matches a simple rule and confirm the mode recovers it. That isolates configuration problems from data problems.

If the process uses unexpectedly high memory, the hash file may contain many unique salts or very long GECOS fields. The `--save-memory` option offers levels that trade detail for lower memory use, though level one is only valid when a mode other than single crack is explicitly requested. For this mode, reducing the generated file size is the simpler lab fix.

If a run is interrupted, restore it with `--restore` using the same configuration and input files. Changing the configuration between an interrupt and a restore changes the candidate sequence and wastes the checkpoint.

## Summary

Single crack mode turns account metadata into a focused guessing run. It is fast, rule-rich, and normally the first mode in a structured audit. Because it depends on identity data, it must be confined to generated lab accounts, and its results should drive policies that reject identity-derived passwords and hash schemes that make guessing expensive.

## References

- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper wordlist rules syntax](https://www.openwall.com/john/doc/RULES.shtml) - Openwall, current. Accessed 2026-11-25.
- [passwdqc password strength checker](https://www.openwall.com/passwdqc/) - Openwall, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
