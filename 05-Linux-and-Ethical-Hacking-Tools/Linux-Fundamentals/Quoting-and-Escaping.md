---
title: Quoting and Escaping in the Shell
aliases:
  - Shell Quoting
  - Quote Removal
tags:
  - linux
  - shell
  - expansion
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Quoting and Escaping in the Shell

> [!info]+ Key idea
>
> Quoting controls which expansions the shell performs on a word. Single quotes suppress all expansion, double quotes allow parameter and command expansion but prevent word splitting and globbing, and backslash escapes a single character. Quote removal then strips the quoting characters before the command sees its arguments.

## Introduction and purpose

New shell users often learn to quote by imitation, adding quotes until a command works. That approach fails in new situations because quoting is a precise mechanism with different rules for different quote types. Understanding it lets you predict how a command line will be interpreted, which is essential for handling filenames with spaces, building reliable scripts, and avoiding command injection.

Quoting is part of the expansion sequence described in [[Shell-Expansion]]. Its purpose is to protect characters that would otherwise have special meaning: spaces that would split words, asterisks that would expand as globs, dollar signs that would start parameter expansion, and semicolons that would separate commands. After all expansions, the shell removes the quote characters themselves, which is why the command never sees them. This final step is called quote removal.

The topic connects to [[Glob-Patterns]], [[Command-Substitution]], [[Environment-Variables-Linux]], [[Regular-Expressions]], and [[Shell-Scripts-Introduction]]. It is also central to security because incorrect quoting is a common cause of command injection and argument injection bugs.

## The three quoting mechanisms

Bash provides three main tools.

Single quotes preserve the literal value of every character between them. No expansion occurs inside single quotes, not even parameter or command substitution. A single quote cannot appear inside single quotes directly.

```bash
echo '$HOME *.txt'
```

Illustrative output:

```text
$HOME *.txt
```

Double quotes preserve the literal value of most characters but allow parameter expansion, command substitution, and arithmetic expansion. Within double quotes, word splitting and pathname expansion are suppressed. The backslash retains special meaning only before certain characters.

```bash
echo "$HOME *.txt"
```

Illustrative output:

```text
/home/alice *.txt
```

The variable expanded, but the asterisk remained literal because globbing is disabled inside double quotes.

Backslash escapes the following character, preserving its literal value. It is a single-character quoting mechanism.

```bash
echo \$HOME
echo a\ b
```

Illustrative output:

```text
$HOME
a b
```

An unquoted backslash before a newline acts as line continuation, joining the two lines into one command. This is used to break long commands across lines.

There is also ANSI-C quoting with `$'...'`, which interprets backslash escape sequences such as `\n` and `\t`:

```bash
echo $'line one\nline two'
```

Illustrative output:

```text
line one
line two
```

This is Bash-specific and useful when you need actual control characters in an argument.

## Word splitting and why quoting matters

After parameter expansion, command substitution, and arithmetic expansion, the shell performs word splitting on unquoted results. It uses the `IFS` variable, normally containing space, tab, and newline, to divide the text into words. Globbing then applies to those words.

Consider a variable containing spaces:

```bash
filename="my report.txt"
touch "$filename"
ls -l "$filename"
```

Illustrative output:

```text
-rw-r--r-- 1 alice alice 0 Nov 24 12:00 my report.txt
```

Quoting keeps the value as one argument. Without quotes:

```bash
touch $filename
```

The shell would split it into `my` and `report.txt`, creating two files. This is the single most common quoting bug.

The same principle applies to command substitution. As described in [[Command-Substitution]], an unquoted `$(...)` result is split and globbed. Always quote substitutions unless you deliberately want splitting.

In loops over positional parameters, `"$@"` preserves each argument as a separate word, while `$@` unquoted and `$*` both lose that property. Use `"$@"` as the default idiom:

```bash
for arg in "$@"; do
    printf '[%s]\n' "$arg"
done
```

## Quote removal

After all expansions, the shell removes the quote characters that were used. This is called quote removal. It applies to single quotes, double quotes, and backslashes that survived earlier steps. The command receives the arguments without any quote characters.

For example:

```bash
echo "hello"
```

The shell passes a single argument `hello` to echo, not `"hello"`. This explains why quoting is not visible in command output.

A subtle consequence is that quotes cannot be used to pass quote characters themselves without escaping. To pass a literal double quote, use `\"` inside double quotes or place it inside single quotes:

```bash
echo '"quoted"'
```

Illustrative output:

```text
"quoted"
```

Quote removal happens last, which is why quoting decisions made early in the process still affect expansions that occur later. The full sequence is documented in [[Shell-Expansion]].

## Practical: quoting in common situations

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Handle filenames with spaces:

```bash
touch "file with spaces.txt"
ls -l "file with spaces.txt"
```

Use variables safely:

```bash
path="/etc/passwd"
cat "$path"
```

Use command substitution safely:

```bash
count="$(wc -l < /etc/passwd)"
echo "lines: $count"
```

Combine literal and variable text in double quotes:

```bash
echo "user is $USER, home is $HOME"
```

Illustrative output:

```text
user is alice, home is /home/alice
```

Pass a literal asterisk:

```bash
echo '*'
```

Illustrative output:

```text
*
```

Pass a regular expression with special characters:

```bash
grep -E '^root:.*:0:' /etc/passwd
```

Single quotes keep the regex intact, including the dollar signs and asterisks. Inside double quotes, parameter expansion might alter them.

Use backslash for single characters:

```bash
echo "a \"quoted\" word"
```

Illustrative output:

```text
a "quoted" word
```

> [!warning]+ Authorized use only
>
> Practise quoting with dummy files in a lab directory. Test patterns with `printf '%s\n'` before using destructive commands, and never construct privileged commands by interpolating untrusted text without validation and quoting.

## Quoting and security

Incorrect quoting is a direct cause of command injection. When untrusted input is inserted into a command line without quotes, the shell may interpret spaces, semicolons, ampersands, or command substitutions as syntax:

```bash
name="alice; rm -rf /tmp/lab"
grep "$name" /etc/passwd
```

With quotes, the semicolon is part of the pattern, not a command separator. Without quotes, it would separate commands. This is why every variable reference should be quoted by default.

However, quoting alone is not a complete defence. If untrusted text is placed inside a command substitution or used as the command name itself, quoting may not help. The robust approach is to validate input against an allowlist, pass data as separate arguments, avoid `eval`, and use tools that accept arguments rather than command strings. [[Command-Execution]] explains how the shell turns text into commands, and [[Privilege-Escalation-Misconfigurations]] discusses injection in privileged contexts.

A related issue is argument injection, where a value beginning with a hyphen is interpreted as an option. Quoting does not prevent this. Use `--` to end option parsing where the tool supports it:

```bash
rm -- "$filename"
```

This prevents a filename named `-rf` from being treated as options.

ShellCheck, introduced in [[Shell-Scripts-Introduction]], warns about unquoted variables and many related mistakes. Running it on scripts is one of the cheapest ways to improve their safety.

## Advanced: IFS and deliberate splitting

The `IFS` variable controls word splitting. Changing it lets a script split on a different delimiter:

```bash
IFS=: read -r user pass uid gid gecos home shell <<< "alice:x:1000:1000::/home/alice:/bin/bash"
echo "$user $uid $home"
```

Illustrative output:

```text
alice 1000 /home/alice
```

Here a single assignment prefixing the `read` command sets IFS only for that command, which is the safe pattern. Changing IFS globally in a script can break many unrelated operations, which is why local or per-command assignments are preferred.

Deliberate splitting is sometimes needed for comma-separated data. Set IFS to a comma, read into an array, then restore the default. Bash arrays preserve word boundaries cleanly and are preferable to string manipulation for structured data.

Another advanced topic is how quoting interacts with here documents. As described in [[Redirection]], an unquoted delimiter allows expansion in the body, while a quoted delimiter makes it literal. This is a form of quoting at the document level rather than per word.

Backslash behaviour inside double quotes is also worth noting. A backslash retains its special meaning only before `$`, backtick, double quote, backslash, or newline. Before other characters it remains literal:

```bash
echo "\q"
```

Illustrative output:

```text
\q
```

This differs from single quotes, where the backslash is always literal, and from unquoted text, where it escapes the next character.

## Common mistakes and misconceptions

Using double quotes when you want no expansion at all; single quotes are required for literal dollar signs and backticks.

Forgetting to quote variables leads to word splitting and globbing, which corrupts values with spaces.

Assuming quote removal leaves quotes in the argument is wrong; the command never sees them.

Using `$*` instead of `"$@"` loses argument boundaries in loops.

Thinking quoting prevents option injection is wrong; use `--` where needed.

Using regular double quotes around a regex with backslashes can change the pattern; single quotes are usually safer.

## A worked example of building a safe argument list

To see how quoting affects real commands, consider building a safe search over filenames that may contain spaces. Suppose a lab directory contains a file named `report 2026.txt`. A naive loop might be written as:

```bash
for file in $(ls); do
    echo "processing $file"
done
```

This fails in several ways. Command substitution output is subject to word splitting, so the filename becomes two words. Pathname expansion may also apply. The loop therefore processes `report` and `2026.txt` as separate items. A safe version uses a glob and quotes each value:

```bash
for file in *; do
    echo "processing [$file]"
done
```

Illustrative output:

```text
processing [notes.txt]
processing [report 2026.txt]
```

In this form the shell expands the glob into correctly delimited filenames, and quoting the variable inside the loop preserves each name as one word. This is the standard pattern. When a list of filenames must be stored and reused, a Bash array is better than a string:

```bash
files=(*)
for file in "${files[@]}"; do
    printf 'file: %s\n' "$file"
done
```

The `"${files[@]}"` form preserves each element as a separate argument, which is the array equivalent of `"$@"` for positional parameters. [[Shell-Scripts-Introduction]] covers arrays and loops in more depth.

## Quoting in configuration files and command strings

Quoting rules change when commands are nested inside configuration files or other languages. A command placed in a systemd unit, a crontab, or an SSH forced command is first parsed by that service and then by the shell, and each layer may consume quotes. For example, a systemd `ExecStart=` line does not use a shell by default, so quotes are handled by systemd's own word splitting rules rather than by Bash. Writing a shell script and calling the script from the unit avoids this double-parsing problem.

Similarly, a cron line that contains a pipeline and quoted arguments is parsed by cron before the shell sees it, and the percent sign has a special meaning in crontab unless escaped. The robust pattern is to put complex logic in a script file and have cron call the script with a simple absolute path. [[PATH]] explains why absolute paths matter in scheduled jobs.

When constructing a command from a string in a script, prefer arrays over a single string:

```bash
args=(grep -E "^$user:" /etc/passwd)
"${args[@]}"
```

This keeps arguments distinct even if the user name contains spaces. Building one long string and passing it to `eval` or to `bash -c` creates an injection risk, because the shell will reparse the text and may interpret metacharacters. Avoiding reparsing is the single most effective quoting discipline.

## Common quoting errors and their symptoms

A command that reports "too many arguments" often has an unquoted variable that expanded to an empty value or to several words. A filename containing a space that appears as two files in `ls` output was almost certainly created by an unquoted variable. A regular expression that matches unexpectedly may have been placed in double quotes, allowing parameter expansion to alter it. A pattern that should be literal but matched files was left unquoted.

`set -x` is the fastest diagnostic because it shows the arguments after expansion. For example:

```bash
set -x
pattern='*.log'
ls $pattern
ls "$pattern"
set +x
```

The first `ls` receives the expanded list of log files; the second looks for a file literally named `*.log`. Seeing the trace makes the difference obvious. [[Command-Execution]] explains how the trace relates to process creation.

## Quoting and the shell options that change it

Bash options can modify expansion behaviour, which interacts with quoting. `set -f` disables pathname expansion entirely, so glob characters remain literal even unquoted. `shopt -s nullglob` makes non-matching globs expand to nothing, and `shopt -s failglob` makes them an error. These options are useful in scripts but should be set locally and restored afterwards, because they change how unrelated commands behave.

The `IFS` variable controls word splitting, as discussed in [[Shell-Expansion]]. Setting it to an empty string disables word splitting, which is sometimes used as a crude alternative to quoting. It is better to quote explicitly, because changing IFS globally affects many operations in ways that are hard to track. Zsh differs again, as noted in [[Zsh]], because it does not split unquoted parameters by default. Scripts intended to be portable should not rely on either shell's special behaviour.
## Quoting in command chains and conditionals

Quoting interacts with the operators that separate commands. Placing a semicolon inside quotes makes it part of an argument rather than a separator:

```bash
echo 'hello; echo world'
```

Illustrative output:

```text
hello; echo world
```

Without quotes, the shell would have run two commands. The same applies to ampersands, pipes, and parentheses. This is why variable references containing such characters must be quoted when they should be treated as data. [[Command-Execution]] explains how the shell parses operators.

Conditionals add another layer. Test operators are ordinary arguments to `[` or `test`, so an unquoted empty variable changes the argument count:

```bash
name=""
[ -n $name ] && echo "set" || echo "empty"
```

Illustrative output:

```text
bash: [: -n: binary operator expected
empty
```

The error arises because the empty variable disappeared, leaving `-n` alone. The correct form quotes it:

```bash
[ -n "$name" ] && echo "set" || echo "empty"
```

Illustrative output:

```text
empty
```

Using `[[ ... ]]` in Bash avoids some of these problems because it is a keyword with different parsing rules, but quoting remains good practice. [[Exit-Codes]] explains how the conditional uses status.

## Escaping in regular expressions and tool arguments

Different layers of escaping often stack. To pass a literal backslash to a tool that itself uses backslashes, such as grep with a regex, you may need escaping at both the shell and regex levels. For example, to match a literal dot:

```bash
grep -E 'file\.txt' filelist.txt
```

Inside single quotes, the shell passes `file\.txt` unchanged, and grep's regex engine interprets `\.` as a literal dot. Inside double quotes, `\.` is not a recognised escape in Bash double-quote rules, so it is also passed through, but other backslash sequences may differ. [[Regular-Expressions]] covers the regex side.

When passing a pattern through a variable, quote the variable at use time and avoid additional backslashes:

```bash
pattern='^root:.*:0:'
grep -E "$pattern" /etc/passwd
```

Illustrative output:

```text
root:x:0:0:root:/root:/bin/bash
```

The single quotes at assignment prevent expansion, and the double quotes at use prevent word splitting without altering the backslashes. This assignment-then-quote pattern is the clearest way to handle complex patterns in scripts.

## Quoting and Windows paths in cross-platform scripts

Scripts that run under both Linux and a Windows shell face an additional quoting challenge because the backslash is a path separator on Windows and an escape character in Bash. A path such as `C:\Users\alice` loses its backslashes when written unquoted in Bash. Use single quotes and forward slashes where the tool accepts them, or escape each backslash:

```bash
echo 'C:\Users\alice'
```

Illustrative output:

```text
C:\Users\alice
```

This is relevant when managing mixed environments from a Linux jump host or when writing paths in configuration files that both systems read. [[Terminal-Emulators]] notes that Windows Terminal provides a modern host, but the shell's quoting rules still apply once inside a Linux shell.

## Quick reference table

| Goal | Correct form |
|---|---|
| Keep everything literal | `'text'` |
| Expand variables but keep one argument | `"$var"` |
| Expand variables and allow splitting | `$var` unquoted, rarely intended |
| Pass a literal dollar sign | `"\$"` or `'$'` |
| Pass a literal single quote | `"it's"` |
| Keep a wildcard literal | `'*.txt'` |
| Preserve list arguments | `"$@"` |
| End option parsing | `-- "$file"` |

This table summarises the practical rules. When in doubt, quote, then test with `set -x` or `printf '%q'` to see what the command actually receives. [[Shell-Expansion]] gives the full ordering, and [[Glob-Patterns]] explains what happens to unquoted wildcards.
## Summary

Quoting controls expansion. Single quotes suppress everything, double quotes allow parameter and command expansion but block word splitting and globbing, and backslash escapes one character. After expansions, quote removal strips the quoting characters before the command runs. Quoting variables and substitutions by default, using `"$@"` for argument lists, and adding `--` where options could be injected are habits that make scripts both reliable and secure.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual — Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX shell command language — quoting](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — Quoting and literals](https://wiki.bash-hackers.org/syntax/quoting) — Bash community, current. Accessed 2026-11-25.
- [ShellCheck documentation](https://github.com/koalaman/shellcheck) — ShellCheck project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Command Injection, CWE-78 reference](https://attack.mitre.org/techniques/T1059/) — MITRE, current. Accessed 2026-11-25.
