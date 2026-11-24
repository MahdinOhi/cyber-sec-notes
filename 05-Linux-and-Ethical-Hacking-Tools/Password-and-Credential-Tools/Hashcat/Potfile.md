---
title: Hashcat Potfile
aliases:
  - Pot File
  - Recovered Candidate Store
tags:
  - linux
  - hashcat
  - tool
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Hashcat Potfile

> [!info]+ Key idea
>
> The potfile is Hashcat's persistent record of recovered candidates. It prevents a found password from being reported again in later runs and supports the `--show` and `--left` queries.

> [!warning]+ Authorized use only
>
> Potfile entries here come from hashes generated locally from dummy strings. Treat the potfile as sensitive because it contains recovered passwords, even in a lab.

## Introduction

When Hashcat recovers a candidate, it writes an entry to the potfile. The entry format depends on the hash mode and generally includes the derived value, a separator, and the candidate. On a later run, the tool checks this file so that an already-recovered target is not reported again.

The potfile is created in the user's home directory by default. Its exact path depends on the platform and version. `--potfile-path` selects a different file, which is useful for isolating lab exercises. `--potfile-disable` stops writing it, which means every run rediscovers the same candidates.

Understanding the potfile matters because it affects results. A run against a hash already in the potfile may report it as recovered immediately, or skip it, depending on the mode. A lab that wants a clean measurement should use a fresh potfile path.

## Querying recovered results

`--show` compares the input hash file with the potfile and prints recovered entries:

```bash
hashcat -m 0 lab-file.hash --show
```

This performs no derivation. It is a lookup against stored results.

`--left` prints the hashes that are still unrecovered:

```bash
hashcat -m 0 lab-file.hash --left
```

These two options are useful for a lab report: they let you state exactly which generated hashes were recovered and which were not.

`--remove` goes further and rewrites the input hash file to remove cracked entries. It changes the input file, so keep a copy. `--remove-timer` sets how often the update happens during a run.

## Potfile entry structure

The format varies by mode. For many modes it is a separator followed by the hash and the candidate. For salted modes it includes the salt. For modular crypt formats the full verifier string may appear.

Because the format is mode-specific, a potfile entry should always be interpreted with the mode recorded. A line copied into a report without the mode number is ambiguous.

The candidate may be encoded. `$HEX[...]` notation is used when a recovered password contains characters that cannot be safely represented as plain text. `--outfile-autohex-disable` affects the outfile rather than the potfile; check the installed help for the exact behaviour in your version.

## Lab walkthrough

Generate a target and recover it:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-pot.hash
printf 'lab-only-dummy-1\n' > lab-pot.txt
hashcat -m 0 -a 0 lab-pot.hash lab-pot.txt --potfile-path=lab-pot.pot
```

Inspect the query results:

```bash
hashcat -m 0 lab-pot.hash --potfile-path=lab-pot.pot --show
hashcat -m 0 lab-pot.hash --potfile-path=lab-pot.pot --left
```

The first command should show the recovered candidate; the second should show nothing. Both read from the specified potfile.

Now run the same attack with a different potfile path. The tool should rediscover the candidate, demonstrating that the potfile is what caused the earlier skip.

Cleanup removes the lab potfile:

```bash
rm -f lab-pot.pot lab-pot.hash lab-pot.txt
```

## Potfile and sessions

The potfile and session files serve different purposes. A session file records where an attack stopped; the potfile records what was found. A resumed session will still consult the potfile, so a candidate found before the interruption is not reported twice.

Using a lab-specific potfile path alongside a named session gives clean isolation. This is good practice when running several exercises on one machine.

## Management considerations

Potfiles grow over time. A long-lived lab machine accumulates entries from many exercises. Archive or delete them at the end of a project so that a future exercise is not affected.

Backups of a potfile should be treated like backups of credentials, because they contain recovered passwords. Do not store them in a shared location or commit them to source control.

In an authorised audit, the potfile is evidence. Record its path, hash mode, and the time of the run. Preserve a copy with the report.

## Troubleshooting

`--show` reports nothing: the hash may not be in the potfile, or the wrong mode or potfile path was used. Check both.

A recovered candidate is reported again: a fresh potfile path may be in use, or potfile writing was disabled.

Unexpected candidate text: check for `$HEX[...]` encoding and the correct mode.

Permission errors: the potfile may be owned by another user, often because a previous run used root. Run Hashcat as a normal user.

Stale results: an old potfile may contain an entry for a different hash that happens to share a digest. Verify with the mode and full verifier string.

## Security analysis

The potfile is sensitive because it contains plaintext candidates. In a real engagement it should be protected, logged, and destroyed according to the agreed retention policy. In the lab it is still a record of dummy passwords, so it is safe but should be cleaned up.

Defensively, the existence of a potfile is a reminder that once one password is recovered, the tool avoids redundant work. This mirrors how an attacker operates: recovered credentials are stored and reused. It reinforces the case for multi-factor authentication and unique passwords.

## How the potfile integrates with the tool

The potfile is consulted at several points in a run. When a hash file is loaded, Hashcat checks whether each target already has an entry and adjusts the recovered count accordingly. When a candidate is recovered, an entry is appended. When `--show` or `--left` is used, the potfile is the only source of truth; no derivation occurs. This design makes results persistent across processes but also means that a stale potfile can change what a run appears to do.

The write happens incrementally rather than only at the end of a job. If a long attack is interrupted, candidates recovered before the interruption remain in the potfile even if the session restore data is incomplete. This is why the potfile and the restore file must be considered together when diagnosing an interrupted run.

For modes with salts, the entry normally includes the salt so that the same derived value with a different salt is treated as a distinct result. For modular crypt formats the full verifier string may be stored. The exact encoding is mode-specific, which is why a potfile entry should never be interpreted without the mode number.

## Lab isolation and clean experiments

A single lab machine accumulates potfile entries across many exercises. That is convenient for general use but bad for reproducible experiments. A candidate recovered last week may cause a new run to report an immediate result, which distorts a measurement of how long the attack actually took.

Use a unique potfile path for each exercise:

```bash
hashcat -m 0 -a 0 lab-a.hash lab-a.txt --potfile-path=lab-a.pot
hashcat -m 0 -a 0 lab-b.hash lab-b.txt --potfile-path=lab-b.pot
```

This keeps the exercises independent. At the end of the lab, remove the potfiles along with the generated hashes and wordlists. If you need to preserve a result for a report, copy the relevant line into the report and then delete the file.

`--potfile-disable` is another option for a clean run, but it means `--show` and `--left` cannot be used afterwards. An isolated path is usually more useful because it preserves the ability to query results.

## Relationship to the outfile

The potfile and the outfile serve different purposes. The potfile is an internal, mode-specific store used for deduplication and queries. The outfile is a user-facing report with selectable fields, controlled by `-o` and `--outfile-format`. A result normally appears in both.

If an outfile is empty but the potfile has an entry, check the outfile format and separator. If the potfile is empty but the outfile has an entry, check whether potfile writing was disabled. The two files should agree about the set of recovered candidates.

For an audit report, preserve both: the outfile for readable results and the potfile as the tool's own record. Record their paths and the mode used.

## Encoding of recovered candidates

A recovered password that contains non-printable bytes or characters that would confuse a text format may be encoded. Hashcat uses a hexadecimal notation in some contexts, shown as `$HEX[...]` around the encoded bytes. `--outfile-autohex-disable` changes this behaviour in the outfile in versions that support it.

For lab exercises using printable dummy strings, encoding should not appear. If it does, inspect the wordlist for hidden characters with `cat -A`; a stray byte is a more likely cause than a genuine need for hex notation.

When writing a report, state whether the candidate was printed plainly or encoded. A reader cannot reproduce a hexadecimal candidate without knowing the encoding convention.

## Troubleshooting deeper

`--show` returning nothing has three common causes: the hash is not recovered, the wrong mode was supplied, or the wrong potfile path was used. Check each in turn. A recovered candidate reported again usually means a fresh potfile path or disabled potfile writing.

Permission errors often come from an earlier run as root, which created a potfile owned by root. Run Hashcat as a normal user and correct ownership with `chown` if needed, or delete the stale file.

A potfile with a very large number of entries can slow startup because the tool parses it. Archive old lab potfiles rather than letting them grow indefinitely.

A stale entry that matches the wrong hash is possible when two generated hashes share a digest. This cannot happen with a cryptographic hash for different inputs, but it can happen if you reuse the same dummy password across exercises. Use distinct dummy strings per exercise.

## Security and evidence handling

A potfile contains plaintext passwords. In a real engagement it is one of the most sensitive artefacts produced, and its handling should be defined in the scope and data protection plan. Store it with restricted permissions, encrypt it at rest, and destroy it at the agreed retention date. Never commit it to source control or copy it into a shared document.

In the lab the values are dummy, so the risk is low, but the habit matters. Treat the potfile as a password-bearing file from the start.

For an authorised audit, record the potfile path, the tool version, the hash mode, and the run time. Preserve a copy with the evidence. This makes it possible to verify the reported results later.

## Worked multi-run scenario

Consider two lab exercises run one after the other on the same machine. The first generates a hash for `lab-only-dummy-1` and recovers it with a small wordlist. The entry is written to the default potfile. The second exercise generates a different hash whose password is `bravo2026`, and its wordlist contains only `alpha` and `bravo`. Without rules or masks the second attack cannot recover the password, so the run ends exhausted.

Now suppose a third exercise reuses the first hash file but with a fresh potfile path. The candidate must be rediscovered, and the timing reflects the actual attack. With the old potfile path, the tool would report it immediately, which would be misleading in a measurement of speed.

This scenario shows why lab isolation matters. A result is only meaningful when the state that produced it is known. Record the potfile path in the report alongside the version, mode, attack, and candidate count.

## Common misconceptions

The potfile is not the same as the outfile. The potfile is internal and mode-specific; the outfile is a configurable report. Both normally contain the recovered candidate, but their formats and purposes differ.

A potfile entry does not mean the password is correct for every hash with the same digest. Because a cryptographic digest uniquely determines its input in practice, a matching derived value is strong evidence, but the mode and salt must still be right.

Disabling the potfile does not make an attack anonymous. It only prevents Hashcat from recording results locally; the tool still processes the same candidates.

Deleting the potfile does not remove recovered candidates from an outfile or a report. Clean up all result artefacts at the end of an exercise.

An empty potfile does not prove that nothing was recovered. Check the configured path first; a different path may have been used.

## Advanced use in automation

A script that runs several generated exercises can use a unique potfile path per exercise, derived from the session name. This gives deterministic isolation without manual cleanup between runs. After each run, the script uses `--show` to produce a structured result and archives it with the exercise record.

The script should validate that the potfile path lies inside the lab directory. A path outside that directory could write recovered candidates to an unexpected location. It should also check that the path does not already exist before starting, which prevents stale results from contaminating a run.

For long jobs, monitor potfile growth as a progress indicator. A rising number of entries means candidates are being recovered. A flat potfile with a progressing status means the attack is still searching.

## Verification checklist

Before finishing an exercise, confirm three things. First, run `--show` with the chosen hash mode and potfile path and confirm that the expected generated hashes are listed. Second, run `--left` and confirm that nothing remains. Third, inspect the potfile entry format and confirm that the candidate matches the dummy password you used to generate the hash.

If any of these checks fails, do not report success. A run that ends with status Cracked but an empty `--show` output usually indicates a potfile path mismatch. A run that reports Exhausted with a populated potfile may mean the hash was recovered in an earlier exercise.

Record the checks in the lab report. They turn a claim of recovery into a verifiable statement.

## Final checklist

Record the potfile path, hash mode, and tool version with every result. Use a lab-specific path for each exercise, verify with `--show` and `--left`, and delete the file when the report is complete. Never treat a potfile entry as evidence without the mode and the generated hash it corresponds to.

## Closing perspective

Persistence is convenient and dangerous in equal measure. It lets a tool avoid redundant work across runs, and it silently changes what a new run appears to do. Treat it as part of the experiment configuration, not as background state. Lab isolation and careful cleanup are the habits that keep results honest.

## Summary

The potfile is Hashcat's persistent store of recovered candidates. Use `--show` and `--left` to query it, `--potfile-path` to isolate lab exercises, and `--remove` carefully because it edits the hash file. Keep potfiles separate from session restore data, protect them as password-bearing files, and clean them up. All entries here come from locally generated dummy hashes.

## Related notes

- [[Output-Formats-Hashcat]]
- [[Session-Management-Hashcat]]
- [[Restore-Hashcat]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, potfile and output options](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat GitHub repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat FAQ](https://hashcat.net/faq/) - Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
