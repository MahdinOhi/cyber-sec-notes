---
title: Hashcat Output Formats
aliases:
  - Outfile Formats
  - --outfile-format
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

# Hashcat Output Formats

> [!info]+ Key idea
>
> Hashcat can write recovered results to an outfile in several field combinations. Choosing the right format makes a lab report reproducible, and understanding the status output makes a run interpretable.

> [!warning]+ Authorized use only
>
> All outputs here result from hashes generated locally from dummy strings. Treat recovered candidates as sensitive even in a lab.

## Introduction

The potfile is Hashcat's default result store, but it is not always convenient for reporting. `-o` writes recovered entries to a named outfile, and `--outfile-format` selects which fields appear. The 6.2.x help output lists six format numbers.

| Number | Fields |
|---|---|
| 1 | hash with salt |
| 2 | plain candidate |
| 3 | hexadecimal candidate |
| 4 | crack position |
| 5 | absolute timestamp |
| 6 | relative timestamp |

Formats can be combined with commas, for example `--outfile-format=1,2,4`. The exact separator between fields is controlled by `-p`, which defaults to a colon in the 6.2.x baseline.

## Choosing a format

Format 2, the plain candidate, is the simplest and is useful when the report only needs the recovered password. Format 1 includes the hash and salt, which lets a reader match entries back to the input file. Format 3 is valuable when the candidate contains characters that are hard to display. Format 4 records the position in the candidate stream, which is useful for analysing attack efficiency. Formats 5 and 6 add timing information.

For a lab report, a combination of hash, candidate, and crack position is often most informative. It shows what was recovered, when in the stream it appeared, and allows verification against the original hash file.

Remember that the potfile is written regardless of `-o` unless disabled. The outfile is an additional view of the results rather than the primary record.

## Practical example

Generate a target and recover it with a chosen outfile format:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-out.hash
printf 'alpha\nlab-only-dummy-1\nbravo\n' > lab-out.txt
hashcat -m 0 -a 0 lab-out.hash lab-out.txt \
  -o lab-results.txt --outfile-format=1,2,4 --potfile-path=lab-out.pot
cat lab-results.txt
```

The printed file is the output from your own run. It should contain one line with the hash, the recovered candidate, and its position. Do not paste a memorised line into a report; the value comes from the generated hash on your machine.

Change the separator if the default clashes with data in the hash string:

```bash
hashcat -m 0 -a 0 lab-out.hash lab-out.txt \
  -o lab-results-2.txt --outfile-format=1,2 -p '|' --potfile-path=lab-out2.pot
```

A pipe character is less likely to appear in a dummy word than a colon, though the correct choice depends on the data.

## Hexadecimal output

A recovered candidate may contain bytes that are awkward to display. Format 3 prints the candidate in hexadecimal, which is unambiguous. Hashcat also uses `$HEX[...]` notation in some contexts when a plain representation is unsafe. `--outfile-autohex-disable` changes this behaviour in the outfile; check the installed help because details vary by version.

For a lab using printable dummy strings, plain output is sufficient. Keeping the dummy alphabet to letters and digits avoids encoding questions entirely.

## Status output fields

The status display is a different kind of output: a live view of progress. The official wiki documents the fields, which include:

Session, the session name.
Status, one of Paused, Running, Exhausted, or Cracked. Exhausted means the attack completed without recovering everything and is not an error.
Hash.Mode, the selected mode number and name.
Hash.Target, the hash file or target string.
Time.Started and Time.Estimated, absolute and relative times.
Kernel.Feature, kernel type and supported password length.
Guess.Base, Guess.Mod, Guess.Mask, and Guess.Queue, describing the candidate source.
Speed per device, in hashes per second with internal parameters.
Recovered, the count of recovered digests.
Progress, candidates tested against total.
Rejected, candidates the kernel could not process.
Restore.Point and Restore.Sub, the position in the stream.
Candidate.Engine and per-device candidate fields.
Hardware.Mon, temperature and related values.

`--status` enables the display; `--status-timer` sets the update interval. `--status-json` produces structured output for automation, and `--machine-readable` offers another parseable form.

## Reading a status screen

The first line of the status screen gives the session name, and the second gives the current status. Later lines give the hash mode, target, times, kernel feature, guess inputs, speed, recovered count, progress, rejected count, restore point, and hardware monitoring values. The field names are stable enough to recognise across versions, but the layout and the set of fields can change, so describe the values you actually saw rather than reproducing a sample block from documentation.

A report should state the session name, status, mode, speed, recovered count, progress, and any rejected candidates. Those fields are enough to reconstruct what happened. A report that copies illustrative text as if it were measured output is not valid evidence.

## Machine-readable output

Automation should use `--status-json` where available, because a structured format is less likely to break when the tool changes its text layout. A supervisor script can parse the JSON, record the rate and progress, and decide when to stop or resume.

`--quiet` suppresses normal output. It is useful in scripts but removes the information needed for a report, so pair it with structured logging.

## Troubleshooting

Outfile is empty: no candidates were recovered, or the mode or potfile caused entries to be skipped. Check with `--show`.

Fields are hard to parse: change the separator with `-p` and avoid characters present in your data.

Status shows many rejected candidates: the kernel rejected long inputs. Check `Kernel.Feature` for the length limit.

Status fields differ from documentation: check the installed version. Newer releases add fields.

Structured output missing: confirm the option exists in your version with `-hh`.

## Security analysis

Recovered output contains plaintext passwords and is therefore sensitive. In a lab it contains only dummy values, but the habit of protecting result files matters. Store them in a restricted directory, do not commit them to source control, and delete them at the end of an exercise.

For an authorised audit, the outfile and status log form part of the evidence. Record the tool version, mode, attack, candidate count, and workload alongside them.

## Outfile formats in detail

The six outfile formats select which fields are written for each recovered entry. Understanding them helps you choose the right report for an audience.

Format 1 writes the hash with its salt. This is the most useful format for matching a result back to the input file, because the derived value is unique to the target. When a hash file contains many entries, format 1 makes it possible to join results with the original rows.

Format 2 writes the plain candidate. This is the simplest human-readable result and is what most people expect from a recovered password. It is less useful for auditing because it does not identify which hash it belongs to.

Format 3 writes the candidate in hexadecimal. Use it when the recovered value contains bytes that are hard to display or when a downstream tool expects hex. In lab exercises with printable dummy strings, plain output is sufficient.

Format 4 writes the crack position, the index of the candidate in the stream. This is useful for analysis: a low index means the password was easy to find under that ordering. It also lets you compare strategies quantitatively.

Formats 5 and 6 add absolute and relative timestamps. They are useful when reconstructing a long run or correlating a recovery with an event.

Formats can be combined with commas. A combination of the hash, plain candidate, and crack position is a good general-purpose report. Remember that `-p` changes the field separator, so choose a character that does not appear in your data.

## Working with structured status output

`--status-json` emits status information in JSON, which is easier for a script to parse than the human display. `--machine-readable` provides another parseable form in versions that support it. Use these when a supervisor process needs to record progress, decide when to stop, or trigger an alert.

A script should not rely on the exact text of the human status display, because the layout changes between versions. The field names are stable enough for a person to recognise, but a parser should use the structured form.

`--quiet` suppresses ordinary output. In automation it is often paired with structured logging so that the script produces its own record rather than relying on the tool's display.

## Worked reporting example

Generate a hash from a dummy password and recover it with an outfile format of hash, plain candidate, and position. Write the result to a file and read it back. Confirm that the hash in the outfile matches the generated hash file and that the candidate equals the dummy password.

Now run the same attack with a different potfile path and a different outfile format using only the plain candidate. Compare the two files. The first is suitable for an audit report; the second is suitable for a quick human check. Both are correct answers to different questions.

Record the version, mode, attack, candidate total, outfile format, separator, and potfile path in the lab report. Without those fields a result file is hard to interpret.

## Common misconceptions

The outfile is not the potfile. The potfile is the tool's internal record; the outfile is a configurable report.

Changing `--outfile-format` does not change what is recovered, only how it is presented.

`-p` changes the separator in files, not the parser's expected input format.

Hexadecimal output is not encryption; it is a display encoding.

An empty outfile does not prove failure if the potfile contains the result. Check both.

## Troubleshooting deeper

If fields run together, the separator appears in the data. Choose a different `-p` character. If the outfile is empty but the potfile has entries, check the format and the output path permissions. If the status display lacks expected fields, check the version. If JSON parsing fails, confirm the option exists and that no human-readable text was mixed into the stream.

## Security and evidence handling

Recovered output contains plaintext passwords. In a real engagement, protect it as a credential-bearing artefact with restricted permissions, encryption at rest, and a defined retention period. Never commit it to source control or paste it into an unsecured ticket. In the lab the values are dummy, but building the habit matters.

For an authorised audit, store the outfile, potfile, session data, and command record together as one evidence package. Include the tool version and hash mode so that a reviewer can verify the result.

## Choosing fields for different audiences

A developer wanting to verify a result needs the hash and the candidate, so formats 1 and 2 are appropriate. An analyst studying attack efficiency wants the crack position, so format 4 is added. A compliance reviewer wants timestamps and a reproducible record, so formats 5 or 6 are useful. A tool consuming results programmatically prefers JSON output where the version supports it.

Because the fields are selected by number, it is easy to supply a combination that omits something important. Check the first line of the outfile after a short trial run. If a field is missing, adjust `--outfile-format` before the full job rather than re-deriving later.

The separator choice interacts with the fields. A colon is the default in the 6.2.x baseline, but a hash string in modular crypt format contains colons only rarely; a salted record separated by colons does. Choose a character that cannot appear in any field when combined output is needed.

## Relationship to the potfile query commands

`--show` prints recovered entries using the tool's own format, which is not the same as the outfile format. `--left` prints unrecovered targets. These commands are useful for verification but should not be confused with the report file produced by `-o`. When an audit report is assembled, use the outfile as the primary result and the potfile as the internal record.

A discrepancy between `--show` and the outfile usually indicates a wrong potfile path or a mode mismatch. Check both before concluding that a recovery failed.

## Final checklist for output work

Record the outfile format numbers, the separator character, the potfile path, and the hash mode. Inspect the first line of the outfile after a short trial run and confirm that every expected field appears. Use structured status output when a script will consume the result. Verify recovered entries with `--show` and remaining targets with `--left`.

Protect the result files as password-bearing artefacts even though the lab values are dummy. Delete them when the report is complete, keeping only the recorded result. A report should describe the fields actually observed rather than reproducing a sample layout from documentation.

## Closing perspective

The way results are recorded is part of the quality of an exercise. A rate with no mode, no device, and no candidate count is a number that cannot be checked. An outfile with no recorded format is a file whose columns are ambiguous. A status screen described from memory rather than from the run is not evidence. Taking a few extra seconds to record the configuration turns a demonstration into a reproducible result, and that is the habit this textbook is meant to build.

## Final reminder on evidence

A result file is only as good as the configuration recorded with it. Keep the command, version, mode, format numbers, and potfile path together. When a report quotes a recovered candidate, trace it back to the generated hash and the dummy password used to create it. That chain of evidence is the difference between a classroom observation and a defensible audit finding.

## Last check

Before closing a lab, open the outfile and confirm that the number of lines matches the number of recovered generated hashes. A mismatch means the format or separator dropped a field, not that the recovery failed. Correct the report from the potfile entry rather than re-running the attack.

## Closing note on accuracy

Every field in the outfile should be traceable to the run that produced it. The hash should match the generated target, the candidate should match the dummy password, and the position should fall within the candidate total. A line that fails any of these checks is a formatting error, not a recovery. Resolve it from the potfile and the recorded command rather than guessing.

## Summary

Use `-o` and `--outfile-format` to choose result fields, `-p` to set the separator, and `--status` options to control the live display. Understand the documented status fields so that you can interpret a run. Keep output files restricted, replace illustrative field names with your own measured values, and record the configuration with every result. All outputs here come from locally generated dummy hashes.

## Related notes

- [[Potfile]]
- [[Session-Management-Hashcat]]
- [[Benchmarking]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, status output and outfile formats](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat GitHub repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat FAQ](https://hashcat.net/faq/) - Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat issue tracker](https://github.com/hashcat/hashcat/issues) - Hashcat Project, current. Accessed 2026-11-25.
