---
title: Shell Expansion
aliases:
  - Expansion Order
  - Word Expansion
tags:
  - linux
  - shell
  - expansion
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Shell Expansion

> [!info]+ Key idea
>
> Before a command runs, the shell transforms its words through a fixed sequence of expansions: brace, tilde, parameter, command substitution, arithmetic, word splitting, pathname expansion, and quote removal. Knowing this order explains why quotes, variables, wildcards, and command substitution interact the way they do.

## Introduction and purpose

A command line is not passed to a program as written. The shell rewrites it through several stages, and the order of those stages matters. A variable expanded in one stage may be split in a later stage; a wildcard produced by expansion may then be globbed; quotes that controlled earlier stages are removed at the end. Most puzzling shell behaviour comes from not knowing which stage produced which effect.

This note is the integrating view of the expansion machinery described individually in [[Environment-Variables-Linux]], [[Command-Substitution]], [[Glob-Patterns]], [[Quoting-and-Escaping]], and [[Regular-Expressions]]. It also connects to [[Command-Execution]], which takes over once expansion is complete, and [[PATH]], which resolves the resulting command name.

Understanding expansion matters for reliable scripting and for security. Many command-injection and argument-injection bugs arise because a value is split or globbed at an unexpected stage. Being able to predict the final argument list is the skill that prevents them.

## The expansion sequence in Bash

For each simple command, Bash performs expansions in this order:

1. Brace expansion
2. Tilde expansion
3. Parameter expansion
4. Command substitution
5. Arithmetic expansion
6. Word splitting
7. Pathname expansion, also called globbing
8. Quote removal

There are exceptions and additions. Alias expansion happens earlier, when the line is read, as described in [[Aliases]]. Process substitution can occur alongside parameter and command substitution. In assignments and certain contexts, some steps are skipped. The sequence above is the standard model and is sufficient for reasoning about most commands.

The key idea is that expansions happen to words, and quoting determines which expansions apply. Single quotes suppress all expansion. Double quotes allow parameter, command, and arithmetic expansion but suppress word splitting and pathname expansion. Unquoted words undergo everything.

## Brace expansion

Brace expansion generates strings from a comma-separated list or a range:

```bash
echo {alice,bob,carol}
```

Illustrative output:

```text
alice bob carol
```

Numeric and alphabetic ranges work:

```bash
echo {1..5}
echo {a..e}
```

Illustrative output:

```text
1 2 3 4 5
a b c d e
```

Brace expansion can be nested and can include a fixed prefix or suffix:

```bash
echo file{1,2}.txt
```

Illustrative output:

```text
file1.txt file2.txt
```

It happens before other expansions, so it works even where a variable would not:

```bash
prefix=file
echo {$prefix1,$prefix2}
```

The words generated at this stage are `$prefix1` and `$prefix2`, because brace expansion only manipulates text and does not understand variable syntax. Parameter expansion then looks for variables named `prefix1` and `prefix2`, which are normally unset, so the typical result is two empty words rather than `file1` and `file2`. To build those names from a variable, quote the expansion explicitly:

```bash
echo "${prefix}1" "${prefix}2"
```

Illustrative output:

```text
file1 file2
```

This example shows why knowing the order matters. Brace expansion runs before parameter expansion and cannot use variable values as text to brace-expand.

Brace expansion is Bash-specific and is not part of POSIX sh. [[Shell-Scripts-Introduction]] discusses portability.

## Tilde expansion

A tilde at the beginning of a word expands to a home directory:

```bash
echo ~
echo ~/Documents
```

Illustrative output:

```text
/home/alice
/home/alice/Documents
```

`~username` expands to that user's home directory:

```bash
echo ~root
```

Illustrative output:

```text
/root
```

The expansion uses the passwd database described in [[passwd-File]]. If the user does not exist, the tilde is left literal. Tilde expansion occurs only at the beginning of a word or after certain assignment separators, which is why `echo a~b` does not expand.

## Parameter expansion

Parameter expansion replaces `$name` and `${...}` constructs with their values. This includes shell variables, environment variables, and special parameters such as `$?`, `$$`, and `$#`. [[Environment-Variables-Linux]] covers variables, and [[Exit-Codes]] covers `$?`.

Bash provides powerful forms:

```bash
name="${USER:-guest}"
echo "${name^^}"
echo "${#name}"
```

Illustrative output:

```text
alice
ALICE
5
```

The `:-` operator supplies a default when a variable is unset or empty. The `^^` form uppercases the value, and `#` gives its length. These are Bash extensions, not POSIX features.

Quoting matters here too. Unquoted parameter expansion results are subject to word splitting and globbing in later stages. [[Quoting-and-Escaping]] explains why `"$name"` is the safe default.

## Command substitution, arithmetic, and splitting

Command substitution and arithmetic expansion occur at the same stage in the sequence as parameter expansion in practical terms, before word splitting. [[Command-Substitution]] explains the `$(...)` mechanism, and arithmetic expansion uses `$((...))`:

```bash
echo $((2 + 3 * 4))
```

Illustrative output:

```text
14
```

Arithmetic is integer-only in Bash. For floating point, use an external tool such as `awk` or `bc`.

Word splitting then divides unquoted results using `IFS`, normally space, tab, and newline:

```bash
values="one two three"
for v in $values; do echo "[$v]"; done
```

Illustrative output:

```text
[one]
[two]
[three]
```

Quoting prevents the split:

```bash
for v in "$values"; do echo "[$v]"; done
```

Illustrative output:

```text
[one two three]
```

## Pathname expansion and quote removal

Pathname expansion, or globbing, turns unquoted patterns into matching filenames, as described in [[Glob-Patterns]]. It happens after word splitting, which means a variable containing a wildcard can produce a pattern that is then globbed:

```bash
pattern='*.txt'
printf '%s\n' $pattern
```

Illustrative output:

```text
notes.txt
report.txt
```

Quoting the variable keeps the asterisk literal. This interaction is a common source of bugs and is why quoting should be the default.

Finally, quote removal strips the quote characters that were used to control earlier stages. The command receives arguments with no quote characters, as explained in [[Quoting-and-Escaping]].

## Seeing expansions directly

Bash's `set -x` trace shows the command after expansion, which is the clearest way to learn the sequence:

```bash
set -x
name="my file.txt"
echo "$name"
echo $name
set +x
```

Illustrative trace:

```text
+ name='my file.txt'
+ echo 'my file.txt'
my file.txt
+ echo my file.txt
my file.txt
```

The trace shows that the quoted form produced one argument while the unquoted form produced two. [[Command-Execution]] explains how the resulting arguments are passed to the program.

For a more structured view, `printf '%q'` shows arguments in a form that can be reused as shell input:

```bash
printf '%q\n' "my file.txt" '*.txt'
```

Illustrative output:

```text
my\ file.txt
\*.txt
```

## Practical: expansion in automation

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Generate a list of hosts:

```bash
for host in web{1..3}.lab; do echo "$host"; done
```

Illustrative output:

```text
web1.lab
web2.lab
web3.lab
```

Construct a safe command with defaults:

```bash
target="${1:-127.0.0.1}"
echo "scanning $target"
```

Use parameter expansion to strip extensions:

```bash
file="report.txt"
echo "${file%.txt}"
```

Illustrative output:

```text
report
```

Combine command substitution with quoting:

```bash
echo "kernel: $(uname -r)"
```

Illustrative output:

```text
kernel: 6.8.0-45-generic
```

Avoid unintended globbing:

```bash
set -f
echo *.txt
set +f
```

Illustrative output:

```text
*.txt
```

The `set -f` option disables pathname expansion, which is useful when processing literal patterns. [[Glob-Patterns]] covers the related options.

> [!warning]+ Authorized use only
>
> Practise expansion examples only on local files and dummy data in a lab VM. Be especially careful with unquoted variables near destructive commands, and verify the expanded form with `set -x` or `printf` before running anything that modifies files.

## Security analysis

Expansion order is a security concern because unexpected splitting or globbing changes the arguments a command receives:

- An unquoted variable containing spaces can produce multiple arguments, enabling argument injection.
- An unquoted variable containing a wildcard can expand to filenames, potentially causing a command to operate on unintended files.
- Command substitution inside untrusted text executes commands, which is the basis of command injection when input is not validated.
- Brace expansion and tilde expansion are generally harmless but can surprise users when combined with variables, as shown above.
- `IFS` manipulation can change how unquoted data is split, which is why scripts should not change it globally.

Defensive practice is straightforward: quote all variable and command substitutions by default, use arrays for lists of arguments, avoid `eval`, validate untrusted input, and use `--` to end option parsing. ShellCheck detects many violations. [[Quoting-and-Escaping]] provides the detailed rules, and [[Privilege-Escalation-Misconfigurations]] explains the consequences in privileged scripts.

## Advanced: process substitution and evaluation order

Process substitution, written as `<(command)` or `>(command)`, creates a file descriptor or path that connects to a command's input or output. It occurs alongside the other substitution stages and is described in [[Redirection]]. It is not part of the basic eight-step sequence but is worth knowing because it is often used with expansion-sensitive code:

```bash
diff <(sort file1) <(sort file2)
```

The expansion produces paths such as `/dev/fd/63`, which `diff` treats as filenames. No temporary files are needed.

Alias expansion occurs before all of the above, when the shell reads a line, which is why alias changes within a single compound command may not take effect. [[Aliases]] explains this quirk.

Another advanced point is that different shells implement expansions differently. Zsh does not perform word splitting on unquoted parameter expansions by default, which makes many Bash-style quoting habits unnecessary but changes behaviour. [[Zsh]] covers these differences. Scripts intended for multiple shells should stick to POSIX behaviour and test carefully.

Evaluation order also matters for arithmetic with command substitution nested inside, and for parameter expansions whose indices come from other expansions. When in doubt, use `set -x` to see the result and break complex expressions into simpler steps with named variables. Readable scripts are easier to verify and therefore safer.

## Common mistakes and misconceptions

Expecting brace expansion to understand variables is wrong; it manipulates text before parameter expansion.

Forgetting that unquoted variables are split and globbed leads to argument and path confusion.

Using `$*` where `"$@"` is needed loses argument boundaries.

Assuming all shells expand the same way is wrong; Zsh differs significantly on word splitting.

Relying on a tilde inside quotes or mid-word does not expand as expected.

## Expansion in assignments versus commands

Expansion behaves differently in assignment contexts. In a simple assignment, word splitting and pathname expansion are not performed:

```bash
value='*.txt'
echo "$value"
```

Illustrative output:

```text
*.txt
```

The assignment stores the literal pattern. When the variable is used unquoted as a command word, pathname expansion applies and the pattern may match files. This difference between assignment and use is a common source of confusion and is why quoting at the point of use matters. [[Quoting-and-Escaping]] covers the rule in detail.

Assignments that prefix a command are placed in that command's environment and do not change the shell:

```bash
LANG=C sort file.txt
echo "shell locale is still $LANG"
```

Illustrative output:

```text
shell locale is still en_US.UTF-8
```

The temporary assignment affects only `sort`. This is useful for controlling locale-sensitive operations without changing the session. [[Environment-Variables-Linux]] explains inheritance.

## Expansion of arrays

Bash arrays interact with expansion in ways that are worth understanding. The quoted form `"${array[@]}"` expands to one word per element, preserving boundaries:

```bash
arr=("first item" "second item")
printf '[%s]\n' "${arr[@]}"
```

Illustrative output:

```text
[first item]
[second item]
```

The unquoted form `${arr[@]}` undergoes word splitting and can break elements containing spaces. The form `${arr[*]}` joins all elements into a single string using the first character of IFS. These distinctions explain why `"$@"` is recommended for positional parameters and `"${arr[@]}"` for arrays. [[Shell-Scripts-Introduction]] introduces arrays; the adjacent Bash scripting notes cover them in depth.

## Order-dependent examples

A few examples make the order unmistakable. Brace expansion happens first, so it sees unexpanded text:

```bash
x=1
echo {$x,2}
```

Illustrative output:

```text
1 2
```

Here the braces generated the words `$x` and `2`, then parameter expansion replaced `$x` with `1`. If you expected the literal text `1` and `2`, this works, but the mechanism is different from expanding a variable named `x1`. A more revealing case is:

```bash
prefix=file
echo {$prefix1,$prefix2}
```

Illustrative output may be two empty words, because the shell looks for variables named `prefix1` and `prefix2`, not `prefix` followed by a digit. This demonstrates that brace expansion does not understand variables.

Word splitting happens before globbing, so a variable containing a space and a wildcard can produce two words, one of which is then globbed:

```bash
pattern='*.txt other'
printf '%q\n' $pattern
```

Illustrative output:

```text
\144\145\163\153\164\157\160\056\164\170\164
other
```

The exact representation from `%q` varies, but the key point is that `*.txt` was expanded to matching filenames while `other` remained a literal word. Quoting the variable would have produced one literal argument. [[Glob-Patterns]] explains the wildcard behaviour.

## Expansion in other shells

The eight-step sequence is Bash's model. POSIX sh follows a similar order, which is why scripts using standard constructs behave consistently. Zsh differs in notable ways: it does not split unquoted parameter expansions by default, and it performs globbing with different flags. These differences are described in [[Zsh]]. Fish uses a completely different parsing model and is not compatible with shell scripts written for POSIX shells.

When a script must behave identically across systems, the safest approach is to write POSIX sh, quote every expansion explicitly, avoid Bash-only features such as brace expansion and arrays, and test under the target shell. Tools such as `shellcheck` can identify constructs that are not portable. [[Shell-Scripts-Introduction]] discusses portability and static analysis.

## Practical debugging technique

To understand any confusing command, reduce it to its expansion result. Replace the command with `printf '%q\n'` and keep the arguments unchanged:

```bash
name="my file"
pattern='*.txt'
printf '%q\n' "$name" $pattern
```

The output shows exactly what the command would receive, with special characters escaped. This is often faster than reasoning through the sequence abstractly. Combine it with `set -x` when the command is part of a larger script. [[Command-Execution]] explains how the resulting argument vector is handed to the program.
## Expansion in here strings and here documents

Here strings and here documents pass text to a command through standard input, and expansion rules differ depending on quoting. [[Redirection]] introduced the operators. A here string performs parameter expansion, command substitution, and arithmetic expansion on its content:

```bash
name=alice
cat <<< "hello $name"
```

Illustrative output:

```text
hello alice
```

A here document with an unquoted delimiter does the same for every line, while a quoted delimiter makes the body literal. This is a form of quoting applied to a block of text rather than a single word. [[Quoting-and-Escaping]] explains the underlying rules. Scripts that generate configuration with variable values use unquoted delimiters; scripts that document commands literally use quoted ones.

## Arithmetic expansion details

Arithmetic expansion uses `$((...))` and supports integer operations with C-like syntax:

```bash
a=5
b=2
echo $((a + b)) $((a * b)) $((a / b)) $((a % b))
```

Illustrative output:

```text
7 10 2 1
```

Variables referenced inside arithmetic expansion do not need a dollar sign, and undefined variables evaluate to zero. Division by zero causes an error. Only integers are supported, which is why floating-point work needs an external tool such as `awk` or `bc`. [[Regular-Expressions]] and [[Pipes]] show those tools in use.

Arithmetic expansion can also operate on variables with assignment forms:

```bash
count=0
echo $((++count)) $((count += 5))
```

Illustrative output:

```text
1 6
```

These forms are convenient but reduce readability in complex expressions. Breaking a calculation into named steps is usually clearer. [[Shell-Scripts-Introduction]] emphasises readable scripts.

## Expansion and the command name

The first word of a command is subject to expansion like any other, but the result must name an existing command. A variable can supply the command name:

```bash
cmd=echo
"$cmd" hello
```

Illustrative output:

```text
hello
```

Quoting is essential here, because an unquoted variable would be split before command resolution. Using a variable for a command name is occasionally useful in dispatch logic but can be dangerous with untrusted input, because it becomes a form of arbitrary command execution. Validate the value against an allowlist first. [[Command-Execution]] explains how the resolved name is executed, and [[PATH]] explains lookup.

Arguments can be supplied through an array to keep them distinct:

```bash
args=(printf '%s\n' "one two" three)
"${args[@]}"
```

Illustrative output:

```text
one two
three
```

This pattern is the safest way to construct a command dynamically, because it avoids re-parsing a string. It is the recommended alternative to `eval`. [[Quoting-and-Escaping]] explains why `"${args[@]}"` preserves boundaries.

## Expansion debugging checklist

When a command does not do what you expect, work through the sequence: check brace output, check tilde resolution, inspect parameter values with `printf '%q'`, verify command substitution output, confirm whether word splitting occurred, test whether globbing matched, and remember that quotes were removed. `set -x` shows most of this in one step, and `shellcheck` catches many static mistakes. [[Bash]] introduces the trace option, and [[Shell-Scripts-Introduction]] recommends static analysis.

A specific check for globbing is `set -f`, which disables pathname expansion:

```bash
set -f
echo *.txt
set +f
```

Illustrative output:

```text
*.txt
```

If the output changes when expansion is disabled, globbing was responsible. [[Glob-Patterns]] covers the options that control this behaviour. [[Shell-Expansion]] above lists the full order.
## Summary

Shell expansion is a fixed sequence: brace, tilde, parameter, command substitution, arithmetic, word splitting, pathname expansion, and quote removal. Each stage feeds the next, so a value produced early can be split or globbed later. Quoting controls which stages apply, and `set -x` reveals the final arguments. Mastering the order explains most shell surprises and prevents the injection bugs that come from unexpected splitting and globbing.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual — Shell Expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX shell command language — word expansions](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — Expansion](https://wiki.bash-hackers.org/syntax/expansion/intro) — Bash community, current. Accessed 2026-11-25.
- [Quoting — GNU Bash manual](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Command and Scripting Interpreter, T1059](https://attack.mitre.org/techniques/T1059/) — MITRE, current. Accessed 2026-11-25.
