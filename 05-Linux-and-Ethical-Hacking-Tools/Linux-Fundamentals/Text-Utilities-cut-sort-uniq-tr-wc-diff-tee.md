---
title: Text Utilities - cut, sort, uniq, tr, wc, diff, tee
aliases:
  - cut command
  - sort command
  - uniq command
  - tr command
  - wc command
  - diff command
  - tee command
tags:
  - linux
  - command-reference
  - shell
  - text
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Text Utilities: cut, sort, uniq, tr, wc, diff, tee

> [!info]+ Key idea
>
> These seven small utilities each do one job well: `cut` extracts columns, `sort` orders lines, `uniq` removes adjacent duplicates, `tr` translates characters, `wc` counts, `diff` compares files, and `tee` splits output to a file and the screen. They are the building blocks of shell pipelines.

The Unix philosophy of small, composable tools is clearest here. None of these commands tries to do everything. Instead, each reads a text stream, performs one transformation, and writes the result so the next command can consume it. A typical security-analysis pipeline might extract a field with `cut`, sort it, count duplicates with `uniq -c`, and display a ranked list.

Two concepts recur. A field is a portion of a line separated by a delimiter, such as a colon in `/etc/passwd`. A stream is a sequence of bytes delivered over time; standard input, standard output, and standard error are streams. Because these tools work on streams, they handle files of almost any size without loading everything into memory, though `sort` does need working space for large inputs.

---

## cut

Purpose. `cut` extracts selected fields or character ranges from each line of input. It is the simplest way to pull a column out of delimited data, such as a username from a colon-separated file or a timestamp from a comma-separated log. It does not reorder or transform the data beyond selecting portions.

Syntax.

```text
cut OPTION... [FILE]...
```

Important options. You must supply exactly one of `-b`, `-c`, or `-f`.

- `-f LIST` / `--fields=LIST`: select fields by number. The list can be comma-separated (`1,3`) or a range (`1-3`). Combine with `-d`.
- `-d DELIM` / `--delimiter=DELIM`: use DELIM as the field separator instead of the default tab. For `/etc/passwd`, use `-d:`.
- `-c LIST` / `--characters=LIST`: select characters by position, counted as characters.
- `-b LIST` / `--bytes=LIST`: select bytes by position. Differs from `-c` for multibyte UTF-8 text.
- `-s` / `--only-delimited`: suppress lines that contain no delimiter. By default such lines are printed unchanged.
- `--complement` (GNU): output everything except the selected fields or characters.
- `--output-delimiter=STRING` (GNU): use STRING between output fields instead of the input delimiter.

Arguments. One or more filenames. With no file or with `-`, `cut` reads standard input.

Privileges. Read permission on each file.

Expected output (illustrative). Given a line `student:x:1000:1000:Student:/home/student:/bin/bash`, the command `cut -d: -f1,3 /etc/passwd` prints pairs such as:

```text
root:0
student:1000
```

Practical examples.

```bash
cut -d: -f1 /etc/passwd
cut -d: -f1,3 /etc/passwd
cut -d, -f2-4 data.csv
cut -c1-8 access.log
cut -d: -f1 --complement /etc/passwd
cut -d: -f1 /etc/passwd | sort | uniq
```

The last pipeline lists usernames in sorted, deduplicated form. The `--complement` example prints every field except the first.

Common errors.

- `cut: you must specify a list of bytes, characters, or fields`: you forgot `-f`, `-c`, or `-b`.
- Wrong field numbers because the delimiter was not set: without `-d`, cut uses the tab character, so a colon-separated line is treated as one field.
- Empty output from `-f` on a line with no delimiter: add `-s` to skip such lines, or check the input format.
- Trying to use a multi-character delimiter: GNU `cut -d` takes a single character. For multi-character separators, use `awk -F` with a regular expression.
- Assuming `cut` can reorder fields: it outputs them in the order selected, so `-f3,1` still prints field three then field one. Actually GNU cut prints in the order given, so this works; the real limitation is that it cannot compute new fields.

Security implications. `cut` is read-only and commonly used to extract indicators such as usernames, source addresses, or ports from logs. When parsing untrusted data, verify the delimiter and field positions; a crafted line with an unexpected number of separators can shift fields and produce misleading output that feeds a detection rule. Be careful with sensitive data extracted by `cut`, since the output may be easier to share accidentally than the original file.

Verification. Compare with `awk -F: '{print $1}'` for the same field, and check the delimiter with `head -1 file | cat -A`. Count output lines with `wc -l` to confirm no lines were dropped.

Related commands. `awk` extracts fields with more control and can use regex separators. `paste` joins lines side by side. `tr` translates characters. `sort` and `uniq` process the extracted fields. `column` aligns columns for display.

Implementation differences. POSIX specifies `-b`, `-c`, `-f`, `-d`, and `-s`. GNU adds `--complement` and `--output-delimiter`, and treats `-c` and `-b` identically for single-byte locales. BSD `cut` supports the POSIX options but not `--complement`. BusyBox `cut` supports `-f`, `-d`, `-c`, `-b`, and `-s` in typical builds. Multibyte handling of `-c` versus `-b` depends on locale settings, so prefer `-f` for structured data.

---

## sort

Purpose. `sort` arranges lines of text in a chosen order. By default it sorts lexicographically (by character sequence) using the current locale. It is essential for making output readable, for grouping identical values so `uniq` can work, and for producing ranked lists when combined with numeric and reverse options.

Syntax.

```text
sort [OPTION]... [FILE]...
```

Important options.

- `-n` / `--numeric-sort`: compare according to a leading numeric value. Without this, `10` sorts before `2` as text.
- `-r` / `--reverse`: reverse the comparison result.
- `-k POS` / `--key=POS`: sort by a key field rather than the whole line. A key can specify field and character positions, for example `-k2,2n` to sort numerically on the second field.
- `-t SEP` / `--field-separator=SEP`: use SEP as the field separator for key extraction.
- `-u` / `--unique`: output only the first of an equal run, effectively sorting and deduplicating in one step.
- `-f` / `--ignore-case`: fold case so uppercase and lowercase compare equally.
- `-b` / `--ignore-leading-blanks`: ignore leading whitespace when comparing.
- `-M` / `--month-sort`: sort by month name abbreviations.
- `-h` / `--human-numeric-sort` (GNU): understand values such as `2K` and `1G`.
- `-V` / `--version-sort` (GNU): sort version numbers naturally.
- `-o FILE` / `--output=FILE`: write to FILE instead of standard output. GNU allows this to be the same as an input file, which is safe because sort reads fully before writing.
- `-c` / `--check`: test whether input is already sorted and report the first disorder instead of sorting.

Arguments. One or more filenames. With no file or with `-`, `sort` reads standard input.

Privileges. Read permission on inputs and write permission for `-o` output.

Expected output (illustrative). Sorting a small numeric file containing `10`, `2`, `1` with `sort -n` produces:

```text
1
2
10
```

Without `-n`, the same input sorts as `1`, `10`, `2` because comparison is textual.

Practical examples.

```bash
sort names.txt
sort -n counts.txt
sort -nr counts.txt
sort -t: -k3,3n /etc/passwd
sort -u ips.txt
cat access.log | awk '{print $1}' | sort | uniq -c | sort -rn
sort -c sorted.txt
```

The second-to-last pipeline is a standard ranked-frequency pattern: extract addresses, sort so duplicates are adjacent, count them, then sort the counts in descending numeric order.

Common errors.

- Forgetting `-n` on numbers: produces text order that looks wrong.
- Using `uniq` before `sort`: `uniq` only removes adjacent duplicates, so unsorted input leaves many duplicates.
- Mis-specifying a key: `-k2` sorts from field two to the end of the line, while `-k2,2` sorts on field two only. This distinction matters a great deal.
- Locale surprises: accented characters and case sort differently depending on `LC_COLLATE`. Set `LC_ALL=C` for byte-order sorting when you need deterministic results.
- Running out of space on large inputs: `sort` uses temporary files in `/tmp`; set `-T` to a directory with room if needed.

Security implications. `sort` is read-only and safe on evidence copies. Its security relevance is in analysis: ranking failed-login sources or sorting event timelines helps identify patterns. Be aware that locale-dependent sorting can change results between machines, so forensic scripts should set `LC_ALL=C` for reproducibility. Sorting data from untrusted sources is safe because sort does not interpret the content as code.

Verification. Use `sort -c` to confirm output is sorted. Compare with `sort -u | wc -l` to count unique lines. For key-based sorts, inspect a few lines with `awk` to confirm the key values are in the expected order.

Related commands. `uniq` removes adjacent duplicates after sorting. `wc` counts lines. `cut` and `awk` extract fields to sort on. `shuf` randomises order. `comm` compares two sorted files. `jq` sorts JSON data when applicable.

Implementation differences. POSIX specifies `-n`, `-r`, `-k`, `-t`, `-u`, `-f`, `-b`, `-o`, and `-c`. GNU adds `-h`, `-V`, `--parallel`, and long options. BSD `sort` supports most POSIX options and also `-H` for human numeric in some versions, but not GNU's `--parallel`. BusyBox `sort` supports `-n`, `-r`, `-u`, `-k`, `-t`, `-f`, `-b`, and `-o` in typical builds but omits `-h` and `-V`. The `+POS` syntax found in ancient scripts is obsolete and no longer supported by GNU sort; convert to `-k`.

---

## uniq

Purpose. `uniq` filters adjacent matching lines from input. It is almost always used after `sort`, because it only compares a line with the one immediately before it. Its most common form, `sort file | uniq -c`, produces a count for each distinct line, which is the basis of many frequency analyses.

Syntax.

```text
uniq [OPTION]... [INPUT [OUTPUT]]
```

Important options.

- `-c` / `--count`: prefix each output line with the number of occurrences.
- `-d` / `--repeated`: output only lines that appear more than once, once each.
- `-D` (GNU): output all copies of repeated lines.
- `-u` / `--unique`: output only lines that appear exactly once.
- `-i` / `--ignore-case`: compare lines without regard to case.
- `-f N` / `--skip-fields=N`: skip the first N fields when comparing, where fields are separated by whitespace.
- `-s N` / `--skip-chars=N`: skip the first N characters when comparing.
- `-w N` / `--check-chars=N`: compare at most N characters.
- `-z` / `--zero-terminated` (GNU): use NUL as the line separator.

Arguments. An optional input file and an optional output file. With no input, `uniq` reads standard input. With no output, it writes to standard output. GNU allows the input and output to be the same file in some cases, but using a pipeline is clearer.

Privileges. Read permission on the input and write permission on the output.

Expected output (illustrative). Given sorted input containing `error` twice and `info` once, `uniq -c` prints:

```text
      2 error
      1 info
```

Practical examples.

```bash
sort ips.txt | uniq -c
sort ips.txt | uniq -c | sort -rn
sort log.txt | uniq -d
sort -f names.txt | uniq -i
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -20
```

The last example gives the twenty most frequent source addresses in a web log, a common triage step during scanning detection.

Common errors.

- Using `uniq` on unsorted data: duplicate values that are not adjacent are treated as separate. Always sort first.
- Expecting `uniq` to sort: it does not. Use `sort -u` if you just want unique lines without counts.
- Misreading the count column: with `-c`, the number is right-aligned and followed by a space; scripts should use `awk` to read it reliably.
- Using `-f` without understanding field definition: fields are separated by whitespace, not by the delimiter used in a previous `cut`.

Security implications. `uniq -c` turns logs into frequency tables, which is how brute-force attempts and scanning behaviour become visible as repeated values. Attackers may try to evade frequency analysis by spreading activity across many source addresses or by adding noise. Be aware that counting lines from untrusted logs can be skewed by log injection, where an attacker injects fake entries that look like legitimate events. Validate the source field and time window before making decisions from counts.

Verification. Confirm that input is sorted with `sort -c`. Cross-check totals by summing the count column with `awk '{s+=$1} END {print s}'` and comparing with `wc -l` of the original input.

Related commands. `sort` prepares input and can deduplicate with `-u`. `comm` compares two sorted lists. `awk` can count with associative arrays. `wc` counts lines. `uniq` is not related to the `unique` constraint in databases beyond the shared idea of distinctness.

Implementation differences. POSIX specifies `-c`, `-d`, `-u`, `-f`, `-s`, and `-n` (an older form of skip-fields). GNU adds `-D`, `-i`, `-w`, `-z`, and long options. BSD `uniq` supports `-c`, `-d`, `-u`, `-f`, `-s`, and `-i` but not `-D` or `-w`. BusyBox `uniq` supports `-c`, `-d`, `-u`, `-f`, `-s`, and `-i` in typical builds. The `-n` form is obsolete; use `-f`.

---

## tr

Purpose. `tr` translates or deletes characters in a stream. It works on single characters, not patterns, which makes it fast and simple for tasks such as converting case, replacing separators, removing carriage returns, and squeezing repeated characters. It always reads standard input and writes standard output.

Syntax.

```text
tr [OPTION]... SET1 [SET2]
```

Important options.

- `-d`: delete characters in SET1 instead of translating them.
- `-s` / `--squeeze-repeats`: collapse consecutive occurrences of a character into one. When used with SET1 and SET2, it squeezes characters from SET2 after translation.
- `-c` / `--complement`: use the complement of SET1, meaning every character not in SET1.
- `-t` / `--truncate-set1`: truncate SET1 to the length of SET2 before translating.

SET syntax supports ranges (`a-z`), character classes (`[:upper:]`, `[:digit:]`, `[:space:]`), repeated characters (`[a*5]` meaning five a's in GNU), and backslash escapes such as `\\n` for newline and `\\t` for tab.

Arguments. One or two sets. With two sets and no `-d`, characters in SET1 are replaced by the corresponding characters in SET2. With one set and `-d`, those characters are removed.

Privileges. No special privileges; it operates on standard input.

Expected output (illustrative). The command `echo 'Hello World' | tr '[:upper:]' '[:lower:]'` prints:

```text
hello world
```

Practical examples.

```bash
tr '[:lower:]' '[:upper:]' < file.txt
tr -d '\\r' < windows.txt > unix.txt
tr -s ' ' < spaced.txt
tr ':' '\\n' < /etc/passwd
echo 'abc123' | tr -cd '[:digit:]'
tr -cs '[:alpha:]' '\\n' < text.txt
```

The last example is a simple word-extraction trick: it replaces every run of non-alphabetic characters with a single newline, producing one word per line. The `tr -cd '[:digit:]'` example strips everything except digits, which is a quick way to clean a number field.

Common errors.

- Forgetting that `tr` reads only standard input: `tr a b file.txt` does not work as expected. Use `tr a b < file.txt`.
- Mismatched set lengths: without `-t`, GNU `tr` pads or behaves in a way that may surprise; with `-t` it truncates SET1 to match SET2.
- Using a multi-character string as a single unit: `tr 'ab' 'XY'` maps a to X and b to Y, not "ab" to "XY".
- Quoting mistakes with backslashes: use single quotes so the shell passes `\\n` through to `tr`.
- Misunderstanding `-c -d` together: `tr -cd '[:digit:]'` deletes everything that is not a digit, which is correct but easy to misread.

Security implications. `tr` is read-only with respect to files and is used to normalise data before analysis. In security pipelines it cleans line endings, splits fields, and extracts character classes from suspicious strings. Be careful with `tr -d` on data you need to preserve, and remember that transforming input can hide evidence of encoding tricks used by attackers, such as mixed case or inserted control characters. Normalising case with `tr` before comparison can be useful, but it may also merge distinct values that matter in case-sensitive systems.

Verification. Inspect output with `cat -A` to confirm control characters were handled. Check line counts with `wc -l` before and after when squeezing or splitting. Compare a small sample with an equivalent `sed` or `perl` transformation.

Related commands. `sed` performs richer substitutions. `cut` extracts fields. `dos2unix` converts Windows line endings. `fold` wraps long lines. `expand` and `unexpand` convert tabs and spaces. `iconv` converts character encodings.

Implementation differences. POSIX specifies `-d`, `-c`, `-s`, and character classes. GNU adds `-t`, `--truncate-set1`, and long options. BSD `tr` supports the POSIX options but its SET syntax for repetitions differs, and it does not support GNU's `[c*n]` repetition form in the same way. BusyBox `tr` supports `-d`, `-s`, `-c`, and character classes in typical builds. Character classes such as `[:digit:]` are the most portable way to express groups of characters.

---

## wc

Purpose. `wc` counts lines, words, and bytes in files or standard input. The name stands for "word count". It is a quick way to measure input size, verify that a pipeline produced the expected amount of data, and count matches when combined with a filter.

Syntax.

```text
wc [OPTION]... [FILE]...
```

Important options.

- `-l` / `--lines`: print only the number of lines.
- `-w` / `--words`: print only the number of words. A word is a sequence of characters separated by whitespace.
- `-c` / `--bytes`: print only the number of bytes.
- `-m` / `--chars`: print only the number of characters, which differs from bytes for multibyte UTF-8 text.
- `-L` / `--max-line-length`: print the length of the longest line rather than counts.

Arguments. One or more filenames. With no file or with `-`, `wc` reads standard input. With multiple files, a total line is added at the end.

Privileges. Read permission on each file.

Expected output (illustrative). Running `wc notes.txt` on a file with two lines, eleven words, and sixty bytes prints:

```text
  2  11  60 notes.txt
```

The columns are lines, words, bytes, then filename. With `wc -l`, only the first number is printed.

Practical examples.

```bash
wc /etc/passwd
wc -l /var/log/auth.log
grep -c 'error' app.log
grep 'error' app.log | wc -l
find /tmp -type f | wc -l
wc -L config.ini
```

Note that `grep -c` counts matching lines directly, while piping `grep` into `wc -l` does the same job but also works when the filter emits more than one line per match.

Common errors.

- Confusing bytes and characters: use `-m` for characters when the file contains UTF-8 text and you care about human-visible length.
- Assuming word count matches text-editor counts: whitespace and punctuation rules differ between tools.
- Getting a total line you did not expect with multiple files: `wc` adds one automatically. Use a single file or standard input if you want only one number.
- Piping a command that produces no output: `wc -l` prints `0`, which is correct and easy to overlook in scripts.

Security implications. `wc` is read-only and useful for sanity checks: confirming a log has the expected number of events, measuring the size of an extracted dataset, or detecting an unexpectedly large output that suggests a pattern matched too broadly. Counting files with `find | wc -l` is a quick inventory step, though filenames containing newlines can inflate the count; use `find -printf '.' | wc -c` on GNU systems for accuracy. In incident response, line counts recorded at the time help establish the completeness of evidence.

Verification. Cross-check line counts with `grep -c ''` or with `awk 'END {print NR}'`. For byte counts, compare with `stat -c '%s' file` on GNU systems. Check word counts on a small sample manually if precision matters.

Related commands. `grep -c` counts matches directly. `awk` can count with variables and arrays. `du` measures disk usage rather than content size. `stat` reports the exact byte size from metadata. `nl` numbers lines.

Implementation differences. POSIX specifies `-l`, `-w`, `-c`, and `-m`. GNU adds `-L` and long options. BSD `wc` supports the POSIX options and also `-L` in recent versions. BusyBox `wc` supports `-l`, `-w`, `-c`, and `-m` in typical builds. The definition of a word is consistent across implementations for ordinary text, but locale settings can affect how multibyte characters are treated.

---

## diff

Purpose. `diff` compares two files line by line and reports how they differ. It is the standard tool for reviewing changes, checking configuration modifications, and verifying that a backup matches the original. Its output can be a normal diff, a unified diff suitable for patches, or a brief status.

Syntax.

```text
diff [OPTION]... FILES
```

Important options.

- `-u` / `-U N` / `--unified[=N]`: output a unified diff with N lines of context, three by default. This is the format used by `git diff` and `patch`.
- `-c` / `-C N` / `--context[=N]`: output a context diff, an older format.
- `-q` / `--brief`: report only whether files differ, not the details.
- `-s` / `--report-identical-files`: also report when files are identical.
- `-i` / `--ignore-case`: ignore case differences.
- `-w` / `--ignore-all-space`: ignore all whitespace differences. `-b` ignores changes in the amount of whitespace.
- `-B` / `--ignore-blank-lines`: ignore changes that only add or remove blank lines.
- `-y` / `--side-by-side`: display files in two columns.
- `-r` / `--recursive`: compare directories recursively.
- `-N` / `--new-file`: treat absent files in one directory as empty, useful with `-r`.
- `--exclude=PATTERN` (GNU): skip files matching PATTERN during recursive comparison.
- `-e`, `-n`, `-f`: output an ed script, an RCS script, or a normal script that can transform one file into the other.

Arguments. Two files, or two directories with `-r`. A filename of `-` means standard input.

Privileges. Read permission on both files.

Expected output (illustrative). A unified diff between an original and edited configuration file looks like this:

```text
--- config.conf.orig
+++ config.conf
@@ -1,3 +1,3 @@
 Port 22
-PermitRootLogin yes
+PermitRootLogin no
 Protocol 2
```

Lines starting with `-` are in the original but not the new file; lines starting with `+` are new. The `@@` line gives line ranges in each file.

Practical examples.

```bash
diff old.txt new.txt
diff -u old.conf new.conf
diff -q original backup
diff -r dir1 dir2
diff -u before.txt after.txt > change.patch
diff -y --width=120 a.txt b.txt
```

Saving a unified diff to a patch file lets you apply the same change elsewhere with `patch`, and gives you a reviewable record of exactly what changed.

Common errors.

- Comparing a file to itself: no output means identical, which can be mistaken for a failure. Add `-s` to get an explicit message.
- Using plain `diff` when you need context: the default output is terse and lacks surrounding lines. Prefer `-u`.
- Comparing files with different line endings: every line appears different. Normalise with `tr -d '\\r'` first.
- `diff: dir1: No such file or directory`: a path is wrong, or you forgot that `-r` is needed for directories.
- Expecting `diff` to modify files: it only reports. Use `patch` to apply changes.

Security implications. `diff` is a key verification tool after configuration hardening: it shows exactly what changed, which supports change control and rollback. Attackers use `diff` to spot modifications to files they want to tamper with or to compare a compromised system against a clean baseline. In forensics, comparing a suspect file with a known-good copy can reveal injected code. Be careful that diff output may contain sensitive data such as passwords from configuration files, so protect patch files and logs accordingly. Hashing files with `sha256sum` is a faster way to detect any difference when you do not need the details.

Verification. Confirm that a patch applies cleanly with `patch --dry-run < change.patch`. After applying a change, rerun `diff -q` and expect no output. Compare with `cmp` for a byte-level check when line-based diff is not sufficient.

Related commands. `patch` applies diffs. `cmp` compares files byte by byte. `git diff` uses the same unified format for version control. `comm` compares sorted line lists. `sha256sum` detects differences via hashes. `vimdiff` shows differences in an editor.

Implementation differences. POSIX specifies the normal, context, and ed-script outputs plus `-b`, `-c`, `-C`, `-e`, `-f`, `-n`, `-r`, `-u`, `-U`, and `-i` in various forms. GNU adds `-q`, `-s`, `-y`, `-N`, `-B`, `-w`, `--exclude`, and `--color`. BSD `diff` supports the core options and context diffs but not all GNU long options. BusyBox `diff` supports `-u`, `-c`, `-r`, `-q`, `-i`, `-w`, and `-y` in typical builds. The unified diff format itself is consistent and widely understood.

---

## tee

Purpose. `tee` reads standard input and writes it both to standard output and to one or more files. The name comes from the plumbing T junction: one stream splits into two. It is used when you want to see output live and also save it, or when you need to feed a stream to another command while recording it.

Syntax.

```text
tee [OPTION]... [FILE]...
```

Important options.

- `-a` / `--append`: append to the files instead of overwriting them.
- `-i` / `--ignore-interrupts`: ignore interrupt signals, which can help in pipelines that should finish writing even if interrupted.
- `-p` (GNU): diagnose errors when writing to pipes, especially when used with standard error as an output target.
- `--output-error[=MODE]` (GNU): control behaviour on write errors, with modes such as `warn`, `warn-nopipe`, `exit`, and `exit-nopipe`.

Arguments. One or more filenames. With no file, `tee` simply copies standard input to standard output, which is rarely useful on its own. A filename of `-` refers to standard output again.

Privileges. Write permission on each output file. When writing to a protected file such as a system log, use `sudo tee` rather than `sudo` with shell redirection, because redirection is performed by the unprivileged shell before `sudo` runs.

Expected output (illustrative). The command `echo 'test line' | tee out.txt` prints `test line` to the screen and writes the same text into `out.txt`. There is no separate report from `tee` itself on success.

Practical examples.

```bash
ls -la | tee listing.txt
echo 'nameserver 192.168.56.1' | sudo tee -a /etc/resolv.conf
ping -c 4 192.168.56.10 | tee ping-results.txt
make 2>&1 | tee build.log
printf 'settings\n' | tee file1 file2
```

The `sudo tee -a` pattern is the correct way to append to a root-owned file from an unprivileged shell. The `2>&1` in the build example merges standard error into standard output so both are captured.

Common errors.

- Using `sudo echo ... > /etc/file`: the redirection happens in the shell before sudo, so it fails with permission denied. Use `sudo tee`.
- Forgetting `-a` and overwriting an existing log each time.
- Assuming `tee` modifies the stream: it passes the data through unchanged, so downstream commands receive the original text.
- Writing to several files where one is unwritable: tee reports the error but continues with the others; check exit status in scripts.
- Piping into tee without realising it waits for end of file before the pipeline completes in some shells.

Security implications. `tee` is often used with `sudo` to write system configuration, which means it can be a path for privilege misuse if the command being piped contains untrusted data. Always validate content before piping it into a root-owned file. Capturing command output to a file with `tee` creates a record that may contain credentials or sensitive host details, so protect those files. In penetration testing, `tee` is useful for saving tool output for reports, but remember that a saved transcript can become evidence that must be handled carefully.

Verification. Compare the saved file with the output shown on screen, and check the file with `wc -l` or `cat`. After appending, confirm the original content is still present with `head`. Use `stat` to check ownership and permissions of files written with `sudo tee`.

Related commands. Shell redirection (`>`, `>>`) writes to a file only. `script` records an entire terminal session. `logger` writes to the system log. `xargs` consumes streams. `awk` and `sed` can also write files explicitly.

Implementation differences. POSIX specifies `-a` and `-i`. GNU adds `-p`, `--output-error`, and long options. BSD `tee` supports `-a` and `-i` but not GNU's output-error modes. BusyBox `tee` supports `-a` and `-i` in typical builds. The behaviour of writing to multiple files and to standard output is consistent across implementations.

---

## Cross-cutting notes for this group

A frequency-analysis pipeline. Many security tasks reduce to counting distinct values: `cut -d' ' -f1 access.log | sort | uniq -c | sort -rn | head`. Understand each stage: cut extracts a column, sort groups duplicates, uniq -c counts them, the second sort ranks them, and head limits output. If any stage is wrong, the ranking is meaningless.

Interactive versus scripted use. Commands such as `sort -o` and `tee` write files, so be deliberate about destinations in scripts. Use temporary files with `mktemp` when building multi-step pipelines and clean them up afterwards.

Locales and delimiters. Sorting and character classification depend on locale. Set `LC_ALL=C` when you need byte-for-byte deterministic results, especially in forensic or compliance work. Confirm delimiters with `cat -A` before using cut.

Authorized-lab framing. All seven commands are read-only except when writing output files, and all are safe in a personal VM. Practise on generated log data or your own lab services. Do not capture or store data from systems outside your authorized scope, and protect any saved output that contains sensitive information.

## Related commands

- [[Text-Processing-grep-sed-awk]] for selecting and transforming text before these utilities.
- [[Text-Viewing-cat-less-head-tail]] for viewing files and check results.
- [[Find-Locate-File-Stat]] for locating input files.
- [[Bash-Pipes]] and [[Bash-Redirection]] for combining these tools (planned shell-concept notes in this module).

## References

- [GNU Coreutils Manual: cut invocation](https://www.gnu.org/software/coreutils/manual/html_node/cut-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: sort invocation](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: uniq invocation](https://www.gnu.org/software/coreutils/manual/html_node/uniq-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: tr invocation](https://www.gnu.org/software/coreutils/manual/html_node/tr-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: wc invocation](https://www.gnu.org/software/coreutils/manual/html_node/wc-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU diffutils Manual](https://www.gnu.org/software/diffutils/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: tee invocation](https://www.gnu.org/software/coreutils/manual/html_node/tee-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: sort](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sort.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
