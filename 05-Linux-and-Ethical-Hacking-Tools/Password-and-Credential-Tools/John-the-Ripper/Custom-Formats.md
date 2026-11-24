---
title: Custom Formats and Modes in John the Ripper
aliases:
  - JtR Custom Formats
  - Dynamic Formats in John
tags:
  - john-the-ripper
  - password-cracking
  - configuration
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Custom Formats and Modes in John the Ripper

> [!info]+ Key idea
>
> Jumbo's flexibility comes from describing new behaviour in configuration: dynamic formats express composed hash recipes, and external modes define candidate generators in a small compiled language. Both avoid modifying the core program.

## Introduction

John the Ripper ships with hundreds of built-in hash formats, but applications sometimes use a construction that is not in the list. Rebuilding the tool for every such case would be impractical. Jumbo addresses this with two extension mechanisms. Dynamic formats describe common composed hashing recipes in text, and external modes let a reader define a candidate generator in a restricted C-like language compiled at startup.

This note explains both mechanisms, how they fit into John's architecture, and how to use them safely in a lab. It does not attempt to teach new hash algorithm design; that belongs to `04-Cryptography/`. The focus is on representing a known construction so John can test guesses against it.

> [!warning+] Authorized lab only
>
> Use only hashes generated from dummy passwords in an isolated lab. Do not collect application hashes from systems you do not own or have written permission to test.

## Fundamentals

A hash format in John is a module that knows how to take a candidate password and produce a value comparable with the stored hash. For classic schemes such as MD5-crypt or bcrypt, the module is hand-written C code optimised for speed. For the long tail of application schemes, many of which are simple combinations of standard hash calls, a generic engine can interpret a recipe instead.

Dynamic formats are that generic engine. They are identified by names of the form `$dynamic_N$`, where N is a number assigned to a recipe. Jumbo ships a collection of predefined dynamic formats covering constructions such as a hash of a hash, or a hash of a salt concatenated with a password. The authoritative recipe list is in the installed configuration and the Jumbo documentation, because the set grows between releases.

External modes solve a different problem. They let a reader define how candidate passwords are generated, rather than how hashes are computed. This is useful for a generator that no built-in mode expresses, such as a deterministic pattern drawn from a local vocabulary. The official documentation describes external functions written in a subset of C and compiled by John at startup.

## Dynamic formats

A dynamic format line uses the `$dynamic_N$` marker followed by the stored value in the expected layout. When John loads such a line, it selects the generic engine and applies the recipe associated with N. The recipe tells the engine how to combine the password, salt, and intermediate hash values.

Common patterns include the following conceptual families.

| Family | Description |
|---|---|
| Single raw hash | A plain digest of the password with no salt |
| Iterated hash | A digest computed repeatedly, such as a hash of a hash |
| Salted concatenation | A digest of salt followed by password, or password followed by salt |
| Encoded output | A digest rendered in a particular text encoding, such as UTF-16LE |

Because the engine is generic, dynamic formats are usually slower than a dedicated module. The trade is acceptable for long-tail formats where no dedicated module exists. In an audit report, note that a dynamic format was used so that the performance figure is interpreted correctly.

Selecting a dynamic format follows the same pattern as any other.

```bash
john --list=formats | grep -i dynamic
john --format=dynamic_6 --wordlist=lab-words.txt lab-hashes.txt
```

The first command discovers which dynamic identifiers the installed build supports. The second forces one of them. If the name is wrong, John reports an unknown format rather than silently choosing another.

A lab can generate a compatible hash with a small Python script, as long as the recipe is known and the password is dummy data.

```python
import hashlib
password = b"DummyDynamic1"
digest = hashlib.md5(hashlib.md5(password).digest()).hexdigest()
print("$dynamic_6$" + digest)
```

This script computes a double MD5 digest, a common legacy construction. It is educational and must not be used to process real credentials. Before relying on the printed line, confirm that the chosen dynamic identifier in the installed build actually corresponds to that recipe; identifiers are assigned by the project and can differ across versions.

## External modes

External modes are defined in sections named `[List.External:MODE]`. The official MODES document states that the functions are coded in a subset of C and compiled by John when the mode is requested. The typical structure includes an initialisation function, a candidate generation function, and a filter function. The exact set of functions and the available language constructs are described in the `EXTERNAL` document shipped with John.

A minimal conceptual example is shown below. It illustrates the shape of an external mode, not a complete production generator.

```c
[List.External:LabPattern]
void init()
{
    int i = 0;
}
void generate()
{
    word[0] = 'a' + (i++ % 26);
    word[1] = 0;
}
```

The `init` function prepares state, and `generate` writes a null-terminated candidate into the `word` buffer. Real external modes are longer and must respect John's buffer limits and state restoration rules. Because the language is a restricted subset, an ordinary C compiler will not necessarily accept the code; it is compiled by John itself.

External modes can also act as filters in wordlist mode. A filter function accepts or rejects each word before it is hashed, which is useful for restricting a wordlist to candidates matching a policy. For example, a filter could reject words shorter than a minimum length, complementing the length commands available in rules.

To run an external mode, name the section.

```bash
john --external=LabPattern lab-hashes.txt
```

The option selects the defined mode. If the section is missing or the code fails to compile, John reports an error at startup. This is preferable to a silent failure, but it means external modes should be tested with `--stdout` before use.

```bash
john --external=LabPattern --stdout | head -20
```

This preview prints the first generated candidates without hashing. It is the correct way to validate a custom generator.

## Configuration management

All custom behaviour lives in configuration sections. The main file is `john.conf`, and a local override is usually named `john.local.conf`. Keeping custom definitions in the local file protects them from package upgrades and makes them easy to archive with an audit.

Sections relevant to this note are the rule lists, the incremental definitions, the mask placeholders, the user character classes, and the external modes. Dynamic format recipes are also configured in Jumbo builds, though the exact section names are build-specific and should be read from the installed file.

Because configuration files are plain text, they can be reviewed and version controlled. A good lab practice is to record a checksum of the configuration in the audit report, alongside the hash file and wordlist. Without that record, a result cannot be reproduced later.

## Flow diagram

```mermaid
flowchart TD
    A["Input hash line"] --> B{"Known built-in format?"}
    B -->|"Yes"| C["Dedicated format module"]
    B -->|"No"| D["Dynamic recipe engine"]
    E["Mode or external generator"] --> F["Candidate"]
    C --> G["Verify candidate"]
    D --> G
    F --> G
    G --> H{"Match?"}
    H -->|"Yes"| I["Pot file"]
    H -->|"No"| E
```

The diagram shows that custom formats and custom generators enter the same verification step. A format extension changes how a candidate is checked; an external mode changes where the candidate comes from.

## Practical lab exercise

The exercise defines a tiny external generator and validates it before using it against a generated hash.

```bash
mkdir -p ~/jtr-lab/custom
cd ~/jtr-lab/custom
cat > john.local.conf <<'EOF'
[List.External:LabDigits]
void init()
{
    int i = 0;
}
void generate()
{
    word[0] = '0' + (i++ % 10);
    word[1] = 0;
}
EOF
john --config=john.local.conf --external=LabDigits --stdout | head -15
```

The here-document writes a local configuration with one external mode. The `generate` function emits single digit strings. The preview confirms that the code compiles and produces the intended candidates. If the build rejects the code, consult the shipped `EXTERNAL` document for the supported subset.

Next generate a hash from a single digit and test it.

```bash
openssl passwd -6 -salt Custom1 '7' > lab-hash.txt
john --config=john.local.conf --external=LabDigits --format=sha512crypt lab-hash.txt
john --show lab-hash.txt
```

The forced format avoids detection ambiguity. The generated password is a single digit, so the external generator should recover it after at most ten candidates. Clean up the configuration and hash files when the exercise is complete.

## Security analysis

Custom formats and external modes increase flexibility but also increase the chance of error. A wrong recipe produces a run that loads hashes yet can never succeed, because the computed value will not match the stored one. A buggy generator can produce duplicates or skip candidates, making results misleading.

Detection of misuse is unchanged from other offline modes. Watch for access to credential material and for long-running local compute. In addition, the presence of custom configuration files with dynamic recipes or external generators can indicate a prepared, targeted effort. Preserve these files during incident response.

Remediation is about reducing the value of recovered passwords rather than about blocking the tool. Use modern hashed storage, strong salting, and multi-factor authentication. For legacy applications that use composed hashes, migrate to a standard password hashing function instead of trying to make the legacy construction stronger. Document the migration so future audits do not depend on custom recipes.

## Advanced usage

External modes can implement filters that complement rules. A filter that rejects non-ASCII words, for example, can speed up a run when the lab population is known to be ASCII only. Because filters run before hashing, they are effectively free for slow formats.

Dynamic recipes are useful for demonstrating why composition is not the same as strength. A double hash of a password is barely stronger than a single hash, because both are fast and can be computed in a tight loop. A lab can compare candidate throughput for a single MD5, a double MD5, and bcrypt, then discuss why iteration count and memory hardness matter.

Automation should validate configuration before every run. A script can call `--stdout`, count candidates, and abort if the count is zero or unexpectedly large. This guard prevents a broken custom mode from consuming hours of compute.

## Why extension mechanisms exist

John's core is written in C for speed. Every new hash format historically required a new C module, careful review, and a rebuild. That model works well for widely deployed schemes but poorly for the long tail of application-specific constructions, where a developer may combine a few standard hash calls in an unusual order. Dynamic formats were introduced so that these recipes can be described once in configuration and interpreted by a generic engine.

The same reasoning applies to candidate generation. A tester sometimes needs a generator that reflects a local pattern, such as identifiers with a fixed prefix and a numeric counter. Writing a new C module for a one-off exercise is disproportionate. External modes provide a smaller, safer surface: a restricted language compiled by John at startup, with no access to arbitrary system calls.

Both mechanisms trade speed for flexibility. A dedicated module can vectorise a hash computation and exploit CPU features; a generic recipe cannot. A built-in mode can generate candidates in a tightly optimised loop; an external function is interpreted through a defined interface. In a lab this trade is acceptable, and it teaches an important engineering lesson: generality and peak performance are often in tension.

## Comparison of extension options

| Mechanism | What it changes | Where defined | Speed relative to built-in |
|---|---|---|---|
| Dynamic format | How a candidate is verified | Configuration recipe | Usually slower |
| External mode | Where candidates come from | Compiled C subset | Usually slower |
| Built-in format | Both verification and optimisations | Core C module | Fastest |
| Rule set | How words are transformed | Configuration rules | Depends on rule count |

Choosing among these options is a practical decision. If a built-in format exists, use it. If a composed hash has no module but matches a dynamic recipe, use the recipe and record it. If a candidate pattern cannot be expressed by a mode and rules, use an external mode. Do not build a custom generator when a mask or a rule set already expresses the pattern, because the simpler option is easier to validate and review.

## Detection engineering detail

Custom configuration is not inherently suspicious; administrators use dynamic formats in legitimate audits. The context matters. A dynamic recipe combined with a large hash file and a long-running process on an endpoint that does not normally perform password audits is a meaningful signal. Preserve command line logs where available, because `--format` and `--external` values record the intent of the run.

Incident responders should treat pot files and custom configuration as evidence. They show which accounts were recovered and which strategy was used, which supports scope decisions. Because pot files contain plaintext, they must be handled under the same controls as credentials.

Remediation for legacy composed hashes is migration. Move the application to a standard password hashing function with a salt and an adjustable work factor, then force credential resets. Until migration is complete, restrict access to the hash store and add multi-factor authentication. These steps reduce the value of any hash that an attacker manages to obtain.

## Common errors

Unknown external mode indicates that the section name does not match the value passed to `--external` or that the configuration file was not loaded. Check `--config`.

Compilation errors point to language constructs outside John's supported subset. Simplify the function and consult the official EXTERNAL document.

No candidates from a generator usually means the `generate` function did not write a null-terminated string into the buffer. Verify with `--stdout`.

Hashes load but nothing is recovered with a dynamic format, which usually means the recipe identifier does not match the construction. Confirm the identifier against the installed documentation and regenerate the lab hash.

## Summary

Custom formats and external modes extend John without changing its core. Dynamic recipes describe how to verify a hash; external generators describe where guesses come from. Both are configuration-driven, both should be validated with `--stdout`, and both belong only in generated, authorized lab exercises.

## Verification checklist

Before relying on a custom format or generator in an audit, work through a short checklist. Confirm that the installed build lists the format or mode, that a locally generated hash loads with a nonzero count, that a preview produces the expected candidates, and that a known dummy password is recovered. Record the configuration file used for each check.

A custom recipe is only as correct as the assumption behind it. If a recipe produces a computed value that cannot match the stored hash, the run will finish with zero recoveries and no error, which is easy to misread as strong passwords. A single known-answer test eliminates that ambiguity. Generate a hash from a chosen dummy password with a local tool, run the recipe against it, and confirm recovery before scaling up.

## References

- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper configuration guide](https://www.openwall.com/john/doc/CONFIG.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper external mode documentation](https://www.openwall.com/john/doc/EXTERNAL.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
