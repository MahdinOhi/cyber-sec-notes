---
title: Glob Patterns in the Shell
aliases:
  - Globbing
  - Wildcards
  - Pathname Expansion
tags:
  - linux
  - shell
  - expansion
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Glob Patterns in the Shell

> [!info]+ Key idea
>
> A glob, or pathname expansion pattern, is a shell shortcut for matching filenames using wildcards such as `*`, `?`, and bracket expressions. The shell expands globs into a sorted list of matching paths before running the command, which is fundamentally different from regular expressions and happens late in the expansion sequence.

## Introduction and purpose

Typing `ls *.txt` does not pass the literal string `*.txt` to `ls`. The shell expands the pattern into every matching filename in the current directory and passes those names as separate arguments. This is why `rm *.log` can remove many files at once and why a pattern that matches nothing may be passed through literally, causing an error.

Globbing is one of the most frequently used shell features, yet it is often misunderstood. It is not the same as regular expressions: regex describes text within a string, while globbing matches whole pathnames against filesystem entries. The two use similar symbols with different meanings. For example, `*` in a regex means "zero or more of the previous character", while in a glob it means "any sequence of characters in a filename". [[Regular-Expressions]] covers the other pattern language.

Globbing matters in security work because commands that operate on files often use patterns, and a pattern that matches more than expected can be destructive. [[Shell-Expansion]] places globbing in the overall order, and [[Quoting-and-Escaping]] explains how to prevent it when you want a literal asterisk.

## The glob operators

The standard wildcard characters are:

- `*` matches any sequence of characters within a single pathname component, including an empty sequence. It does not cross directory separators unless recursive globbing is enabled.
- `?` matches exactly one character.
- `[...]` matches one character from a set or range, such as `[abc]` or `[0-9]`. A leading `!` or `^` negates the class.
- Character classes such as `[[:digit:]]` work inside brackets, just as in regex.
- Backslash escapes the next character, so `\*` matches a literal asterisk in a filename.

Bash extensions add more:

- `**` matches recursively across directories when the `globstar` option is enabled.
- `?(pattern)`, `*(pattern)`, `+(pattern)`, `@(pattern)`, and `!(pattern)` provide extended globbing when `extglob` is enabled.
- `~` at the start of a word expands to a home directory, which is tilde expansion rather than globbing but often discussed alongside it.

Zsh supports `**` natively and adds qualifiers that can filter by file type, size, or permissions, as described in [[Zsh]].

## Practical: using globs

The following assumes Ubuntu 24.04 or Kali 2025.x with Bash. Output is illustrative.

List text files:

```bash
ls *.txt
```

Match a single character:

```bash
ls file?.log
```

This matches `file1.log` and `fileA.log` but not `file10.log`.

Match a range:

```bash
ls [abc]*.txt
```

This matches files beginning with a, b, or c.

Match files with a digit:

```bash
ls *[0-9]*.log
```

Show what a pattern expands to without running a command:

```bash
printf '%s\n' *.txt
```

Illustrative output:

```text
notes.txt
report.txt
```

This is a useful way to verify a pattern before using it with a destructive command.

Enable recursive globbing:

```bash
shopt -s globstar
printf '%s\n' **/*.conf | head
```

Illustrative output:

```text
etc/app/app.conf
etc/ssh/sshd_config
```

Without `globstar`, `**` behaves like a single `*`, matching only one directory level.

Enable extended globbing:

```bash
shopt -s extglob
ls !(core).txt
```

Illustrative output:

```text
notes.txt
report.txt
```

This matches text files whose name is not exactly `core`.

Use nullglob to avoid literal patterns when nothing matches:

```bash
shopt -s nullglob
printf '%s\n' *.nomatch
```

Illustrative output:

```text
(no output)
```

Without `nullglob`, the literal string `*.nomatch` would be printed. This matters in loops where a literal pattern would be processed as a filename.

Use failglob to turn no match into an error:

```bash
shopt -s failglob
ls *.nomatch
```

Illustrative output:

```text
bash: no match: *.nomatch
```

> [!warning]+ Authorized use only
>
> Practise globbing on dummy files in a lab directory. Always verify a pattern with `printf '%s\n'` or `ls` before using it with `rm`, `chown`, or another destructive command, and never glob against paths you do not control.

## Expansion order and why it matters

Globbing occurs late in the shell's expansion sequence. The order in Bash is brace expansion, tilde expansion, parameter expansion, command substitution, arithmetic expansion, word splitting, pathname expansion, and finally quote removal. [[Shell-Expansion]] documents the full sequence.

This ordering has practical consequences. A variable whose value contains a wildcard is not globbed when the variable is assigned, but it is globbed when the variable is used unquoted:

```bash
pattern='*.txt'
echo $pattern
```

Illustrative output:

```text
notes.txt report.txt
```

The value of `pattern` became a pattern during pathname expansion. Quoting prevents it:

```bash
echo "$pattern"
```

Illustrative output:

```text
*.txt
```

This is why unquoted variables in scripts can produce unexpected filename lists and why quoting is a central scripting discipline. [[Quoting-and-Escaping]] explains the rule in detail.

Another consequence is that command substitution output can be globbed if unquoted, as described in [[Command-Substitution]]. The shell performs word splitting first, then globbing on the resulting words.

Hidden files, whose names begin with a dot, are excluded by default. A pattern beginning with a literal dot is required to match them:

```bash
ls .*
```

This includes `.` and `..`, which is why `ls .*` often produces surprising entries. Use `.[!.]*` or `shopt -s dotglob` to match hidden files without the special entries.

## Globs versus regex

| Aspect | Glob | Regular expression |
|---|---|---|
| Purpose | Match filenames | Match text within strings |
| `*` meaning | Any sequence of characters | Zero or more of preceding token |
| `?` meaning | Exactly one character | Zero or one of preceding token |
| Anchoring | Whole pathname implicitly | Explicit `^` and `$` |
| Evaluated by | The shell | Tools such as grep, sed, awk |
| Typical operator | None, automatic on unquoted words | `grep`, `=~`, `s///` |

The table highlights why `grep '*.txt'` does not search for text files: grep uses regex, where `*` applies to the preceding token, so this pattern matches a zero-length sequence of characters followed by `.txt`, not a filename wildcard. To list text files, use `ls *.txt` and let the shell do globbing.

## Security analysis

Globbing has several security implications:

- A pattern that matches more files than intended can cause destructive commands to affect the wrong data. This is especially dangerous with `rm *` and recursive globbing.
- Globs don't match hidden files by default, so a cleanup command might leave attacker-created dotfiles behind.
- An unquoted variable containing a wildcard can expand into a filename list, changing how a command interprets its arguments and potentially enabling argument injection.
- Filenames with leading hyphens can be interpreted as options by commands after expansion. Use `--` to end option parsing, for example `rm -- *.log`.
- Extended globbing and `dotglob` change default behaviour, so a script that enables them globally may behave differently than expected.

Defensive practice includes verifying patterns before destructive operations, quoting variables that should remain literal, using `--` with commands that parse options, and enabling `nullglob` or `failglob` in scripts so no-match behaviour is explicit. ShellCheck, introduced in [[Shell-Scripts-Introduction]], warns about many related issues. [[Privilege-Escalation-Misconfigurations]] covers the consequences of unsafe command construction in privileged scripts.

## Advanced: locale, sorting, and performance

Pathname expansion sorts matches according to the current locale. Setting `LC_ALL=C` changes the collation order and can produce different output, which matters in scripts that depend on ordering. [[Environment-Variables-Linux]] explains locale variables. For deterministic results, sort explicitly with `LC_ALL=C sort`.

Globbing reads directory entries and performs pattern matching in user space, which is efficient for typical directories. Very large directories with hundreds of thousands of entries can be slow, and shell option combinations such as `globstar` on a deep tree can traverse a great deal of the filesystem. Tools such as `find` are more appropriate when you need filtering by metadata, size, or modification time, which globs cannot express.

Bash's `extglob` patterns provide regex-like repetition for filenames. For example, `+(abc)` matches one or more occurrences of `abc`, and `!(pattern)` matches anything except the pattern. These are useful for precise filename selection but are Bash-specific, so scripts using them must not be run with `sh`. [[Zsh]] offers a different extended system, reinforcing the need to target a specific shell.

Dotglob and globstar interact with recursion. With both enabled, `**/*` matches hidden files at all depths, which can be useful for comprehensive inventories but surprising if unintended. Testing with `printf '%s\n'` before using a recursive pattern in a destructive command is strongly recommended.

## Common mistakes and misconceptions

Using regex syntax in a glob or glob syntax in grep produces completely wrong results.

Forgetting that `*` does not match hidden files leads to incomplete cleanup.

Using an unquoted variable containing a wildcard can expand into a list of filenames.

Assuming `**` is recursive without enabling `globstar` in Bash gives shallow matches only.

Running `rm *.log` without verifying the pattern first risks deleting unintended files.

## Globbing in scripts: safe patterns

Interactive globbing is convenient, but scripts need predictable behaviour. The default rule that a non-matching pattern is passed through literally is often the cause of bugs. A loop such as:

```bash
for file in *.log; do
    process "$file"
done
```

will call `process` with the literal string `*.log` if there are no log files. If `process` creates or modifies its argument, this can produce a file named `*.log`, which is surprising and potentially dangerous. Enabling `nullglob` makes the loop skip cleanly:

```bash
shopt -s nullglob
for file in *.log; do
    process "$file"
done
shopt -u nullglob
```

Restoring the option afterwards prevents the change from affecting later code. Alternatively, check explicitly:

```bash
for file in *.log; do
    [ -e "$file" ] || continue
    process "$file"
done
```

This works in any POSIX shell and is more portable. [[Shell-Scripts-Introduction]] discusses portable scripting patterns.

When a script needs to recurse through directories, `find` is usually a better tool than globbing. `find` can filter by type, size, modification time, and ownership, which globs cannot do. A typical safe pattern uses null-delimited output to handle all filenames correctly:

```bash
find /srv/data -type f -name '*.log' -print0 | while IFS= read -r -d '' file; do
    printf 'processing %s\n' "$file"
done
```

The `-print0` option terminates each name with a null byte, and `read -d ''` reads it back. Filenames containing newlines are handled correctly, which a line-based loop would not do. [[Pipes]] explains the pipeline mechanics.

## Hidden files and dotglob

By default, a glob does not match files whose names begin with a dot. This is a deliberate feature that prevents `*` from including shell configuration files in cleanup operations. To match hidden files explicitly, begin the pattern with a dot:

```bash
ls .config
ls .[!.]*
```

The second pattern matches names starting with a dot followed by something other than a dot, which excludes the special entries `.` and `..`. The `dotglob` option makes all globs include hidden files:

```bash
shopt -s dotglob
printf '%s\n' *
shopt -u dotglob
```

Use this sparingly. A cleanup command written with `dotglob` enabled can remove configuration files that the author did not intend to touch. As always, verify with `printf '%s\n'` before running a destructive command.

## Locale and sorting

Pathname expansion produces matches in sorted order, and the sort order depends on the locale. In some locales, case and punctuation are treated differently, so a script that assumes a particular order may behave differently on another machine. Setting `LC_ALL=C` forces byte-wise ordering:

```bash
LC_ALL=C printf '%s\n' *.txt
```

This is useful when deterministic output matters, for example when comparing inventories across hosts. [[Environment-Variables-Linux]] explains how locale variables are set and inherited.

Performance is another consideration. Globbing a directory with a very large number of entries requires reading and matching all of them, and recursive globbing with `globstar` can traverse a deep tree. When the selection criteria involve metadata rather than names, `find` is more efficient and more expressive. When they involve only names and the directory is modest, globbing is simpler and faster to write.

## Extglob and portability

Bash's extended globbing provides patterns similar to regex repetition:

```bash
shopt -s extglob
ls +(a|b)*.txt
```

This matches files beginning with one or more occurrences of `a` or `b`. The `!(pattern)` form is especially useful for excluding a name, as in `ls !(*.bak)`. These patterns are Bash-specific, so a script using them must be run with Bash and must not be invoked with `sh script.sh`. [[Shells]] discusses portability across shells.

Zsh has its own extended glob syntax, including qualifiers that filter by file type or permissions, which is described in [[Zsh]]. Because the two systems are incompatible, scripts shared between environments should stick to the POSIX set of `*`, `?`, and bracket expressions. Where more complex selection is needed, `find` with `-regex` or a short Python script is more portable and easier to read.

Finally, remember that globbing happens only to unquoted words. A quoted pattern is passed literally to the command, which is exactly what tools such as `grep` need when they use their own pattern language. Confusing these two contexts is the reason `grep '*.txt'` does not list text files. [[Regular-Expressions]] and [[Quoting-and-Escaping]] cover the corresponding rules.
## Globs in shell options

Bash provides several options that change globbing behaviour. Understanding them prevents surprises when scripts move between environments:

| Option | Effect |
|---|---|
| nullglob | Non-matching patterns expand to nothing |
| failglob | Non-matching patterns cause an error |
| dotglob | Glob patterns match hidden files |
| globstar | `**` matches recursively |
| nocaseglob | Matching is case-insensitive |
| extglob | Extended pattern operators are enabled |

Set and inspect them with `shopt`:

```bash
shopt -s nullglob
shopt -p nullglob
shopt -u nullglob
```

Illustrative output:

```text
shopt -s nullglob
```

Enabling an option in a script changes behaviour only in that script's process, which is safe. Enabling it in an interactive shell persists for the session and may affect later commands in ways that are easy to forget. [[Shells]] and [[Bash]] describe shell options more generally.

## Brace expansion is not globbing

A common confusion is treating `{a,b}` as a glob. Brace expansion happens earlier in the expansion sequence and does not consult the filesystem, so it generates strings whether or not files exist:

```bash
echo {one,two}.txt
```

Illustrative output:

```text
one.txt two.txt
```

By contrast, `*.txt` only expands to files that exist, and passes through literally if none match. This difference is important when constructing argument lists. [[Shell-Expansion]] documents the order, and [[Zsh]] notes that Zsh has similar but not identical behaviour.

## Globbing and quoted variables revisited

A variable containing a wildcard is not expanded at assignment:

```bash
pattern='*.conf'
printf '%q\n' "$pattern"
```

Illustrative output:

```text
\*.conf
```

It becomes a pattern only when used unquoted in a context where pathname expansion applies:

```bash
set -- $pattern
printf '[%s]\n' "$@"
```

Illustrative output:

```text
[app.conf]
[ssh.conf]
```

This behaviour is a direct consequence of expansion order: parameter expansion produces `*.conf`, then pathname expansion turns it into filenames. Quoting prevents the second step. [[Quoting-and-Escaping]] explains the rule, and [[Command-Substitution]] shows the same effect with substituted output.

## Globs in permissions and security checks

Globs are often used to select files for permission changes. A pattern that matches more than intended can change the security properties of unrelated files. For example:

```bash
chmod 600 *conf
```

This matches any filename ending in `conf`, not only files named exactly `*.conf`. If a directory contains a file named `systemconf`, it will be affected. Verify first:

```bash
printf '%s\n' *conf
```

Illustrative output:

```text
app.conf
ssh.conf
systemconf
```

A tighter pattern such as `*.conf` would avoid the last entry. [[Privilege-Escalation-Misconfigurations]] explains how over-broad permission changes can create or remove security controls unexpectedly. [[Redirection]] and [[PATH]] discuss other cases where argument lists matter for safety.
## Summary

Globbing is shell pathname expansion: unquoted patterns are replaced with a sorted list of matching filenames before the command runs. The basic wildcards are `*`, `?`, and bracket expressions, with Bash adding `**` and extended patterns through shell options. Globbing happens after word splitting and before quote removal, which explains why unquoted variables can become patterns. Verifying patterns before destructive use and understanding the difference from regex are essential skills.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual — Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [glob(7) — Linux manual page](https://man7.org/linux/man-pages/man7/glob.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [POSIX shell command language — pathname expansion](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — globbing](https://wiki.bash-hackers.org/syntax/expansion/globs) — Bash community, current. Accessed 2026-11-25.
- [zsh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/zsh.1.html) — Zsh project, current. Accessed 2026-11-25.
