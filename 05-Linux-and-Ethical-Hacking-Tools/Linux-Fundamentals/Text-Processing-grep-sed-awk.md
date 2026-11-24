---
title: Text Processing - grep, sed, awk
aliases:
  - grep command
  - sed command
  - awk command
  - text processing trio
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

# Text Processing: grep, sed, awk

> [!info]+ Key idea
>
> `grep` finds lines that match a pattern, `sed` edits text as it streams through, and `awk` reads structured records and applies a small program with fields and variables. They are the three classic text-processing filters and appear in almost every shell-based security workflow.

These three tools share the Unix filter model: they read standard input or named files, process the text, and write results to standard output. This makes them composable with pipes. A regular expression (often shortened to regex) is a compact notation for describing a pattern of text, such as `^Failed` meaning "the line starts with Failed". All three use regular expressions, but with different dialects, which is a common source of confusion.

`grep` answers "which lines match?". `sed` (stream editor) answers "what does the text look like after these substitutions and edits?". `awk` (named after its creators Aho, Weinberger, and Kernighan) answers "what result do I get when I apply this program to each record, splitting it into fields?". An awk record is usually one line, and a field is a piece of that line separated by whitespace by default.

```mermaid
flowchart TD
    IN["Text stream or file"] --> G["grep - select matching lines"]
    G --> S["sed - substitute or transform"]
    S --> A["awk - field based program"]
    A --> OUT["Result on standard output"]
```

The pipeline shows a typical order: select relevant lines first so later stages do less work, transform them, then compute with fields. Each stage is optional and each writes plain text, so you can insert other commands anywhere.

---

## grep

Purpose. `grep` searches input line by line and outputs the lines that match a pattern. The name comes from the editor command "globally search for a regular expression and print". It is indispensable for log analysis, searching source code, and filtering the output of other commands. Variants `egrep` and `fgrep` exist as compatibility wrappers for extended regex and fixed-string search.

Syntax.

```text
grep [OPTION]... PATTERN [FILE]...
```

Important options.

- `-i` / `--ignore-case`: match without regard to case.
- `-v` / `--invert-match`: output lines that do not match. Useful for excluding noise.
- `-r` / `-R` / `--recursive`: search directories recursively. `-R` follows symbolic links found during traversal on GNU systems, while `-r` does not follow a symlink given on the command line in some versions.
- `-n` / `--line-number`: prefix each result with its line number. Essential when you need to locate a match in a file.
- `-c` / `--count`: print only the number of matching lines per file instead of the lines.
- `-l` / `--files-with-matches`: print only the names of files that contain a match. `-L` prints names of files with no match.
- `-E` / `--extended-regexp`: use extended regular expressions, where `+`, `?`, `|`, and unescaped parentheses are special.
- `-F` / `--fixed-strings`: treat the pattern as literal text, not a regex. This is faster and avoids surprises with dots and brackets.
- `-P` / `--perl-regexp` (GNU): use Perl-compatible regular expressions, enabling lookahead and `\\d`. Not available in BSD or BusyBox grep.
- `-w` / `--word-regexp`: match only whole words.
- `-x` / `--line-regexp`: match the entire line exactly.
- `-A N` / `--after-context=N`, `-B N` / `--before-context=N`, `-C N` / `--context=N`: include N lines after, before, or around each match.
- `-o` / `--only-matching`: print only the matched portion rather than the whole line.
- `-m N` / `--max-count=N`: stop after N matches per file.
- `--color=auto` / `--colour=auto`: highlight matches when writing to a terminal.
- `--exclude=GLOB`, `--exclude-dir=DIR`, `--include=GLOB`: GNU options to filter which files are searched during recursion.
- `-z` / `--null-data` (GNU): treat the input as null-separated records, useful with `find -print0`.
- `-q` / `--quiet`: produce no output; exit status tells whether a match was found. Very useful in scripts.

Arguments. A pattern followed by zero or more filenames. With no file, or when the filename is `-`, `grep` reads standard input. A pattern beginning with a dash needs `--` before it.

Privileges. Read permission on each file is required. Recursive searches skip unreadable directories with an error on standard error unless errors are redirected.

Expected output (illustrative). Searching an authentication log:

```text
Nov 25 09:20:01 host sshd[1234]: Failed password for invalid user admin from 192.168.56.10 port 54321 ssh2
Nov 25 09:20:03 host sshd[1236]: Failed password for invalid user admin from 192.168.56.10 port 54324 ssh2
```

With `-n`, each line is prefixed by its line number and a colon. With `-c`, the output would be just a number such as `2`. With multiple files, each result line is prefixed by the filename.

Practical examples.

```bash
grep -i 'failed password' /var/log/auth.log
grep -nE 'error|warning' /var/log/app.log
grep -r --include='*.conf' 'AllowRootLogin' /etc
grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'
grep -A 3 -B 1 'CRITICAL' app.log
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' app.log | sort -u
grep -q 'error' app.log && echo 'found errors'
```

The fourth example removes comment lines (those starting with `#`) and blank lines to show only active configuration, a very common audit step. The sixth extracts IP addresses with an extended regex, then sorts and deduplicates them. The last uses the exit status in a shell conditional.

Common errors.

- Forgetting that basic grep uses basic regular expressions: in BRE, `+` and `?` are literal unless escaped. Use `-E` when you mean extended syntax.
- `grep: x: No such file or directory`: the path is wrong, or you forgot to pass `-r` for a directory.
- A pattern beginning with `-` being treated as an option: put `--` before it.
- Using `-P` on a system without GNU grep: it fails with "unsupported option".
- Matching too much because `.` matches any character: use `-F` for literal strings such as IP addresses or filenames with dots.
- Piping a large file into `grep -r` by mistake: `-r` expects directories and reads standard input only when no file is given; mixing the two can be confusing.

Security implications. `grep` is central to detection and incident response: searching logs for failed logins, unusual user agents, or known malicious strings is a daily task. Attackers use it too, to find credentials in configuration files or to locate interesting hosts. Use `-F` when searching for attacker-controlled strings to avoid regex injection, where a string containing regex metacharacters matches far more than intended. Recursive searches over untrusted filenames can produce control characters in output that affect a terminal; consider `-l` or careful quoting. Note that `grep` only reads; it never modifies files, so it is safe on evidence copies.

Verification. Cross-check a match count with `grep -c` and an independent tool such as `awk '/pattern/{n++} END{print n}'`. When using context options, confirm line numbers with `grep -n`. Test a regex against a small known input before running it over a large log. `grep --version` identifies the implementation and whether PCRE support is compiled in.

Related commands. `egrep` and `fgrep` are wrappers for `-E` and `-F`. `ripgrep` (`rg`) is a faster modern alternative. `sed` and `awk` process the lines that `grep` selects. `find` locates files to search. `less` pages grep output. `wc -l` counts matches when used in a pipeline.

Implementation differences. GNU grep supports `-P`, `--color`, `--exclude`, `--include`, `-z`, and `--line-buffered`. BSD grep (FreeBSD, macOS) does not support `-P` or `--color`, uses `--color` alternatives sparingly, and has different handling of some GNU long options. BusyBox grep supports `-i`, `-v`, `-r`, `-n`, `-c`, `-l`, `-E`, `-F`, `-w`, `-x`, `-A`, `-B`, and `-o` in typical builds but omits `-P` and most long options. The behaviour of `-r` with symlinks and the exact error messages differ. For portable scripts, stick to `-i`, `-v`, `-n`, `-c`, `-l`, `-E`, and `-F`.

---

## sed

Purpose. `sed` is a stream editor. It reads lines, applies a script of editing commands to each line in a pattern space (the current line being worked on), and writes the result. It is most often used for substitutions, deleting lines, and simple extraction. Unlike an interactive editor, it never modifies the original file unless you explicitly use the in-place option.

Syntax.

```text
sed [OPTION]... 'SCRIPT' [FILE]...
```

A common script form is an address followed by a command, for example `s/old/new/g` to substitute globally on every line, or `2,5d` to delete lines two through five.

Important options.

- `-n` / `--quiet` / `--silent`: suppress automatic printing of every line. Use this with the `p` command to print only what you select.
- `-e SCRIPT`: add a script to the commands to be executed. Multiple `-e` options can be combined.
- `-f FILE` / `--file=FILE`: read the script from a file instead of the command line.
- `-i[SUFFIX]` / `--in-place[=SUFFIX]`: edit files in place. GNU allows `-i` with no suffix; BSD requires an argument, so use `-i ''` on macOS and FreeBSD for no backup. This difference is one of the most common portability traps.
- `-E` / `-r` / `--regexp-extended`: use extended regular expressions. GNU accepts both `-E` and `-r`; BSD uses `-E` and treats `-r` differently.
- `-F` (GNU): separate fields with NUL, relevant for some flavours of awk-like use; rarely needed.
- `-z` / `--null-data` (GNU): separate records by NUL instead of newline.
- `--debug` and `--debug-trace` (GNU): explain script execution, useful for learning.

Important script commands.

- `s/PATTERN/REPLACEMENT/FLAGS`: substitute. Flags include `g` (all occurrences on the line), `i` (case-insensitive), `p` (print the line if a substitution happened), and a number (replace only that numbered occurrence).
- `p`: print the current pattern space.
- `d`: delete the current line and move to the next.
- `P` and `D`: print or delete only the first line of a multiline pattern space.
- `a TEXT`, `i TEXT`, `c TEXT`: append, insert, or change lines. GNU permits these with `a TEXT` syntax; BSD often needs a backslash and newline.
- `y/SET1/SET2/`: translate characters, similar to `tr` but line-scoped.
- `q`: quit.
- Addresses can be line numbers (`3`), ranges (`2,5`), a regex (`/error/`), or the special `$` for the last line. `!` negates an address.

Arguments. A script, then zero or more filenames. With no file, `sed` reads standard input.

Privileges. Reading requires read permission on the file. In-place editing requires write permission on the file and on its containing directory, because `sed` typically creates a temporary file and renames it.

Expected output (illustrative). Given a file containing `PermitRootLogin yes`, the command `sed 's/yes/no/' file` prints:

```text
PermitRootLogin no
```

With `sed -n '2,3p' file`, only lines two and three are printed. With `sed '/^#/d' file`, comment lines vanish from the output.

Practical examples.

```bash
sed 's/foo/bar/' file.txt
sed 's/foo/bar/g' file.txt
sed -n '10,20p' file.txt
sed '/^#/d' /etc/ssh/sshd_config
sed -i.bak 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sed -E 's/([0-9]{1,3}\.){3}[0-9]{1,3}/IP/g' log.txt
sed -n '/START/,/END/p' file.txt
```

The in-place example creates a backup named `sshd_config.bak`, which is the safe pattern. The range example prints everything between lines matching START and END, useful for extracting a section of a configuration file.

Common errors.

- Forgetting `-i` and expecting the file to change: without it, `sed` only writes to standard output. Redirect to a new file to save results.
- Using GNU-style `sed -i 's/a/b/' file` on macOS: BSD requires `-i '' 's/a/b/' file`. Without the suffix argument, the next argument is consumed as the suffix and the script is misinterpreted.
- Using basic regex with `+` and `?` unexpectedly: add `-E`.
- Forgetting `-n` with `p`: the line prints twice because automatic printing is still active.
- Missing a delimiter in a substitution, producing "unterminated `s' command".
- Editing a file that is a symlink with `-i`: GNU `sed` replaces the symlink itself with a regular file, which can surprise deployment scripts.

Security implications. `sed -i` can silently alter configuration files, so always keep a backup and review the change. In security work, `sed` is used both defensively (to harden configuration such as disabling root login) and offensively (attackers edit configuration or scripts to establish persistence). Because in-place editing replaces a file, it can change ownership, permissions, and inode, which may matter for SELinux contexts or service watching the file. Be cautious with substitutions built from untrusted input: a value containing the delimiter or backslashes can break the script or inject extra commands. Use `sed` on copies of forensic evidence, never on originals.

Verification. Preview the change without `-i`, then run with `-i.bak` and compare with `diff -u file.bak file`. Check permissions and ownership afterwards with `stat`. Confirm the intended lines changed with `grep -n` for the new value.

Related commands. `awk` is more powerful for field-based work. `grep` selects lines. `tr` translates single characters. `perl -pe` is a heavier alternative. `ed` is a true line editor. `diff` checks the result of an edit. `patch` applies structured changes.

Implementation differences. GNU sed supports `-i` with an optional suffix, `-E` and `-r`, `-z`, `--debug`, and GNU-specific escapes such as `\n` in replacements. BSD sed requires a suffix argument for `-i` (use an empty string for no backup), accepts `-E`, and treats `-r` differently. Many BSD sed versions cannot use `\n` directly in the replacement and require a literal newline. BusyBox sed supports `-n`, `-e`, `-f`, `-i`, `-r`, and basic `s`, `p`, `d`, `y` commands but omits many GNU extensions. For portable scripts, avoid `-i` or always provide an explicit backup suffix, and prefer `-E`.

---

## awk

Purpose. `awk` is a small programming language for processing text records. It splits each input line into fields, then applies patterns and actions supplied as a program. It excels at reports, column extraction, arithmetic, and summarizing data, tasks that are awkward with `sed`. Implementations include GNU awk (`gawk`), the original `awk`, `mawk`, and BusyBox awk, with gawk offering the most features.

Syntax.

```text
awk [OPTION]... 'PROGRAM' [FILE]...
```

A program is a series of `pattern { action }` rules. If the pattern is omitted, the action runs for every record. By default, a record is one line and fields are separated by whitespace, with `$1` the first field, `$2` the second, `$0` the whole line, and `NF` the number of fields.

Important options.

- `-F SEP` / `--field-separator=SEP`: set the field separator, for example `-F:` for colon-delimited files such as `/etc/passwd`.
- `-v var=value`: assign a variable before processing begins.
- `-f FILE`: read the program from a file.
- `-W VERSION` (gawk): request compatibility mode, for example `-W traditional`.
- `--posix` (gawk): restrict to POSIX awk behaviour.

Important built-in variables and constructs.

- `NR`: the number of the current record across all input files.
- `FNR`: the record number within the current file.
- `NF`: the number of fields in the current record.
- `FS`: the field separator, which `-F` sets.
- `OFS`: the output field separator, a space by default.
- `ORS`: the output record separator, a newline by default.
- `BEGIN { ... }`: a block run before any input is read, used for headers and initialisation.
- `END { ... }`: a block run after all input is read, used for totals and summaries.
- `print` outputs its arguments. `printf` gives formatted output.
- `length`, `substr`, `index`, `split`, `toupper`, `tolower`, `gsub`, and `sub` are common string functions.
- Associative arrays let you count or group: `count[$1]++` increments a counter keyed by the first field.

Arguments. A program (or `-f FILE`) followed by zero or more filenames. With no file, awk reads standard input. Variable assignments can also appear as arguments after the program.

Privileges. Read permission on each input file. No special privileges needed for processing; writing output to a protected file requires the usual permission.

Expected output (illustrative). Given `/etc/passwd`-style lines separated by colons, this program prints usernames and their shells:

```text
root:/bin/bash
student:/bin/bash
```

The corresponding command uses `-F:` to split on colons and `print $1 ":" $7`. The exact names shown depend on the system, so treat them as illustrative.

Practical examples.

```bash
awk -F: '{print $1, $3}' /etc/passwd
awk -F: '$3 >= 1000 {print $1}' /etc/passwd
awk '{sum += $1} END {print sum}' numbers.txt
awk '/error/ {count++} END {print count+0}' app.log
awk -F, 'NR > 1 {print $2}' data.csv | sort | uniq -c
awk 'BEGIN {print "user,count"} {c[$1]++} END {for (u in c) print u "," c[u]}' log.txt
awk 'length($0) > 200 {print NR ": " length($0)}' file.txt
```

The second example is a classic audit step: in `/etc/passwd`, field three is the numeric user identifier, and values of 1000 or above are typically regular users on Debian-based systems. The fourth demonstrates a counter in `END`, and the sixth builds a frequency table with an associative array.

Common errors.

- Using single quotes incorrectly: the program must be quoted so the shell does not expand `$1` and other special text. Use single quotes.
- Forgetting `-F` on delimited files: without it, awk splits on whitespace and fields are wrong.
- Off-by-one confusion: `NR` starts at 1, and `$1` is the first field, not `$0`.
- Using `==` where `=` was intended: `=` assigns, `==` compares. An assignment used as a pattern is always true, which surprises beginners.
- Expecting GNU features on mawk: functions such as `gensub`, `asort`, and time functions are gawk extensions and fail on mawk or BusyBox awk. Check with `awk -W version` or `awk --version`.
- Forgetting `+0` when printing an uninitialised counter: an unset variable prints as empty rather than zero.

Security implications. awk is powerful enough to read, transform, and write data, so scripts built from untrusted patterns or field positions can produce misleading results. When parsing logs for security decisions, validate that the assumed field layout is correct; a change in log format can silently break a detection rule. awk can also execute commands through `system()` and pipes in gawk, so never run an untrusted awk program. Attackers use awk to extract credentials from files and to summarise reconnaissance output. Defensively, awk is excellent for building quick statistics such as failed-login counts per source address, which feed into blocking decisions.

Verification. Test the program on a small known input first. Cross-check counts with `grep -c` or `wc -l`. Use `awk '{print NF}'` to confirm field splitting on a sample line. For numerical summaries, verify with an independent calculation. Use `awk --lint` on gawk to catch questionable constructs.

Related commands. `sed` handles line-oriented substitutions. `grep` selects lines. `cut` extracts fixed columns. `sort` and `uniq` order and deduplicate. `perl` and `python` handle more complex parsing. `column` formats output into aligned columns.

Implementation differences. GNU awk (`gawk`) supports `gensub`, `asort`, `asorti`, `match` with arrays, time functions such as `strftime`, network I/O through special files, and `--lint`. `mawk`, the default on minimal Debian systems, is small and fast but lacks most gawk extensions. The original one-true-awk and BSD awk fall between them. BusyBox awk supports core POSIX awk features and some gawk-like functions but not the extended ones. POSIX awk features — fields, `BEGIN`/`END`, arrays, and the standard string functions — work everywhere. Always check the implementation before relying on an extension.

---

## Cross-cutting notes for this group

Regular-expression dialects. Basic regular expressions (BRE, used by default in grep and sed) treat `+`, `?`, `|`, and parentheses as literal unless escaped. Extended regular expressions (ERE, enabled with grep -E or sed -E) make them special. Perl-compatible regular expressions (PCRE, grep -P on GNU systems) add lookahead and shortcuts such as `\\d`. Knowing which dialect a tool uses prevents most pattern bugs.

Building pipelines. A robust pattern is to select with grep, normalise with sed, and aggregate with awk. For example, to count failed logins per address: `grep 'Failed password' auth.log | sed -E 's/.*from ([0-9.]+).*/\\1/' | sort | uniq -c | sort -rn`. Each stage is simple and can be tested alone.

Quoting. Single-quote scripts and patterns so the shell passes them literally. Use double quotes only when you need variable expansion, and remember that a `$` inside double quotes may be expanded unexpectedly.

Authorized-lab framing. These commands read and transform text. Use them on your own logs and generated data in a personal VM. In-place editing of configuration should be done on lab systems with backups, and never on evidence or on systems outside your authorized scope.

## Related commands

- [[Text-Viewing-cat-less-head-tail]] for viewing the files before processing.
- [[Text-Utilities-cut-sort-uniq-tr-wc-diff-tee]] for the companion utilities in a pipeline.
- [[Find-Locate-File-Stat]] for finding files to process.
- [[Bash-Pipes]] and [[Bash-Redirection]] for composing filters (planned shell-concept notes in this module).

## References

- [GNU grep manual](https://www.gnu.org/software/grep/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: grep](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/grep.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [POSIX specification: sed](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sed.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [POSIX specification: awk](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/awk.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [FreeBSD manual: sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1) — FreeBSD Project, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
