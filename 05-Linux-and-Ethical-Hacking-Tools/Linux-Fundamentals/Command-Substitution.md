---
title: Command Substitution
aliases:
  - Dollar Parentheses
  - Backtick Substitution
tags:
  - linux
  - shell
  - expansion
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Command Substitution

> [!info]+ Key idea
>
> Command substitution replaces a command with its standard output, allowing the output to be used as an argument or assigned to a variable. The modern `$(command)` form is preferred over backticks, and because the result undergoes word splitting and globbing unless quoted, correct quoting determines whether the result stays intact.

## Introduction and purpose

Command substitution is one of the most useful shell features. It lets a command's output become part of another command:

```bash
echo "Today is $(date '+%Y-%m-%d')"
```

The shell runs `date`, captures its output, and substitutes that text into the argument list before executing `echo`. This makes it possible to build commands dynamically, store results in variables, and feed one program's output into another without a pipeline.

The older syntax uses backticks: `` echo `date` ``. It is still supported but is harder to read, difficult to nest, and has different escaping rules. Modern scripts should use `$(...)`, which is the form used throughout this note. [[Shell-Expansion]] places command substitution in the overall expansion order, and [[Quoting-and-Escaping]] explains how quoting controls the fate of the result.

Command substitution matters in security work because it is heavily used in scripts that parse tool output, and because unquoted substitution can turn a single value into multiple arguments, which can cause incorrect or dangerous behaviour. It is also a common location for command-injection bugs when untrusted data is interpolated into the substituted command.

## How it works internally

When the shell encounters `$(command)`, it performs these steps:

1. It parses the contents between the parentheses as a command.
2. It forks a subshell to run that command, connecting the subshell's standard output to a pipe or temporary file.
3. The command runs, and its output is collected.
4. Trailing newlines are removed from the collected output.
5. The resulting text is substituted into the original command line at the position of the substitution.
6. The substituted text then participates in subsequent expansion steps, notably word splitting and pathname expansion, unless it is quoted.

Because the command runs in a subshell, changes it makes to variables or the working directory do not affect the parent. This is the same subshell behaviour described in [[Command-Execution]] and [[Pipes]]. The exit status of a command substitution is not directly available through `$?` of the outer command; it is the status of the outer command that is reported. To capture both output and status, use a temporary variable and check explicitly.

A subtle detail is that embedded null bytes cannot be stored in shell variables, so command substitution of binary data is lossy. Shell variables are strings, not byte containers, which is why shell scripts are a poor choice for binary processing.

## Practical: using command substitution

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Assign output to a variable:

```bash
today=$(date '+%Y-%m-%d')
echo "Today is $today"
```

Illustrative output:

```text
Today is 2026-11-24
```

Use substitution inside an argument:

```bash
echo "There are $(wc -l < /etc/passwd) accounts"
```

Illustrative output:

```text
There are 45 accounts
```

Nest substitutions, which is straightforward with the modern syntax:

```bash
echo "$(basename "$(readlink -f /etc/passwd)")"
```

Illustrative output:

```text
passwd
```

Nested backticks require awkward escaping, which is one reason the modern form is preferred.

Capture multiple lines:

```bash
files=$(ls /etc)
echo "$files" | head -3
```

Illustrative output:

```text
adduser.conf
alternatives
apache2
```

Quoting `$files` in the echo preserves the newlines as part of one argument; without quotes, word splitting would turn them into many arguments and `head` would still work but the structure would differ.

Use substitution for arithmetic input:

```bash
count=$(grep -c 'bash' /etc/passwd)
echo "bash accounts: $count"
```

Illustrative output:

```text
bash accounts: 12
```

Use substitution in a loop condition:

```bash
while [ "$(stat -c '%s' /var/log/syslog)" -gt 1000000 ]; do
    echo "log is large"
    break
done
```

Use process substitution instead when you need a filename rather than text, as described in [[Redirection]]:

```bash
diff <(sort file1) <(sort file2)
```

> [!warning]+ Authorized use only
>
> Practise command substitution on local files in a lab VM. Avoid interpolating untrusted input into the substituted command, and never run generated command strings as root without reviewing them. Use dummy data for tests.

## Quoting and word splitting

The single most important rule about command substitution is to quote it when you want the output kept as one unit.

Consider a file containing a name with spaces:

```bash
filename="my report.txt"
echo $(basename "$filename")
```

Illustrative output:

```text
my report.txt
```

This appears to work, but the unquoted substitution produced two words, and `echo` simply printed them separated by a space. With a command that treats arguments differently, the difference matters:

```bash
touch "$(date '+%Y-%m-%d %H:%M')"
```

The quotes keep the timestamp, including its space, as a single filename. Without quotes, `touch` would receive two arguments and create two files.

Trailing newlines are stripped by command substitution, which is usually helpful but can surprise you when exact output matters. Embedded newlines inside the output remain. Pathname expansion applies to unquoted substitution results, so output containing `*` can expand into filenames:

```bash
pattern=$(echo '*')
echo $pattern
```

This may list files in the current directory rather than printing an asterisk. Quoting prevents it. [[Glob-Patterns]] and [[Quoting-and-Escaping]] cover these rules in depth.

## Command substitution versus pipelines

Both mechanisms use the output of one command as input to another, but they differ:

- A pipeline streams data. All stages run concurrently, and output can be large without being held in memory.
- Command substitution collects all output into a string, so the output size is limited by memory and trailing newlines are removed.
- A pipeline creates a process for each stage. Command substitution creates one subshell for the substituted command.
- Pipeline stages cannot change parent variables. Command substitution likewise runs in a subshell.
- A pipeline's status is the last stage's status by default. A command substitution's status is not directly returned.

Use a pipeline for streaming transformations and large data. Use command substitution when you need the text as an argument or variable. Choosing correctly affects performance and correctness. [[Pipes]] describes the streaming alternative.

## Security analysis

Command substitution is a frequent site of security bugs:

- If untrusted input is placed inside `$(...)`, the shell executes it as a command. For example, constructing `$(cat $userfile)` where the filename is attacker-controlled can read arbitrary files.
- Unquoted substitution can produce multiple arguments, changing how a command interprets input and enabling argument injection.
- Substitution output containing control characters or newlines can corrupt logs or configuration written from a script.
- Scripts that build commands using substitution and then pass them to `eval` create direct command-injection vulnerabilities.
- Output from tools that include colour escape sequences can pollute variables when colours are enabled; some tools disable colour when output is not a terminal, but not all.

Detection in a script review:

```bash
grep -Rn '\$(\|\`' scripts/ 2>/dev/null
grep -Rn 'eval' scripts/ 2>/dev/null
shellcheck scripts/*.sh
```

Review each substitution for quoting and for untrusted input in the command position. ShellCheck warns about many unsafe patterns and is introduced in [[Shell-Scripts-Introduction]]. [[Privilege-Escalation-Misconfigurations]] discusses how scripts invoked by privileged processes can be abused.

Remediation is to quote all substitutions, avoid `eval`, validate untrusted input against an allowlist, and prefer passing data as arguments rather than embedding it in command text. Where a command must be constructed dynamically, use arrays in Bash to keep arguments distinct.

## Advanced: exit status and performance

Capturing the status of a substituted command requires care. The status of `$(command)` is not available directly because `$?` after the assignment reports the assignment's status, which usually succeeds. The pattern is:

```bash
output=$(false) || status=$?
echo "status: ${status:-0}"
```

Illustrative output:

```text
status: 1
```

The `||` branch captures the failure. Alternatively, run the command with an explicit status marker. This matters in strict-mode scripts where silent failures are dangerous.

Performance is another consideration. Each command substitution creates a subshell and captures output through a pipe or temporary file, which is relatively expensive. In a loop processing many items, repeated substitutions can dominate runtime. Replacing them with a single awk or Python pass, as discussed in [[Pipes]] and [[Command-Execution]], is often dramatically faster.

Bash also supports a variant that reads a command's output into an array using `mapfile` with process substitution, which preserves line boundaries:

```bash
mapfile -t lines < <(printf 'a\nb\n')
printf '%s\n' "${lines[@]}"
```

Illustrative output:

```text
a
b
```

This avoids newline-stripping surprises and is useful for structured data.

Another advanced detail is that command substitution happens before word splitting, so quoting the outer context controls whether the result is split. This ordering is part of the expansion sequence documented in [[Shell-Expansion]], and understanding it resolves most puzzling cases.

## Common mistakes and misconceptions

Using backticks in new scripts is unnecessary; `$(...)` is clearer and nests properly.

Forgetting to quote a substitution allows word splitting and globbing on the result.

Expecting `$?` after an assignment to report the substituted command's status is wrong; capture it explicitly.

Using command substitution for large or streaming output is inefficient; use a pipeline instead.

Embedding untrusted input inside `$(...)` creates command injection; never do it.

## Capturing output and status together

A frequent scripting need is to obtain both a command's output and its exit status. Because command substitution runs in a subshell and the assignment reports its own status, the status must be captured explicitly. The common pattern is:

```bash
if output=$(grep -c 'root' /etc/passwd); then
    echo "count: $output"
else
    echo "grep failed with status $?"
fi
```

Placing the assignment in an `if` condition tests the status of the substituted command, which is more reliable than checking `$?` after a plain assignment. Illustrative output:

```text
count: 1
```

This pattern is worth memorising for scripts that parse tool output, because silently treating a failed command as an empty result leads to incorrect conclusions. [[Exit-Codes]] explains status values in detail.

When a command may write to standard error, decide deliberately whether to capture it. Redirecting `2>&1` into the substitution mixes errors into the output, which can corrupt parsing. Usually it is better to let errors go to the terminal or a log file and check status separately. [[Redirection]] explains the ordering rules.

## Substitution versus variables in real workflows

Consider a script that reports disk usage for a lab directory. A substitution-based version:

```bash
usage=$(du -sh /srv/lab 2>/dev/null | cut -f1)
echo "lab uses $usage"
```

Illustrative output:

```text
lab uses 4.2G
```

Each pipeline stage runs in its own process, as described in [[Pipes]], and the final output is captured. The command substitution strips trailing newlines, which is convenient here. For large or streaming output, a pipeline is preferable because substitution collects everything into memory. A substitution that captures gigabytes of output can exhaust memory, which is why it should never be used for unbounded data.

Another practical pattern is using substitution to build paths:

```bash
backup="/srv/backups/$(hostname)/$(date '+%Y%m%d')"
mkdir -p "$backup"
echo "$backup"
```

Illustrative output:

```text
/srv/backups/labvm/20261124
```

The substitutions are quoted as part of a larger double-quoted string, so their output cannot be split. This is the safe default. [[Quoting-and-Escaping]] explains why.

## Nested substitutions and readability

The `$(...)` syntax nests cleanly, but deep nesting harms readability. This:

```bash
echo "$(basename "$(readlink -f /etc/passwd)")"
```

is correct but easier to understand as two steps:

```bash
target=$(readlink -f /etc/passwd)
name=$(basename "$target")
echo "$name"
```

Breaking complex expressions into named variables also makes it possible to check intermediate status and values, which is valuable in scripts that handle important data. Readability is a security property: code that a reviewer can understand is code whose bugs are more likely to be found. [[Shell-Scripts-Introduction]] emphasises this point.

Backticks, the older syntax, cannot nest cleanly and require escaping that is easy to get wrong. They remain in legacy scripts, so it is worth recognising them, but new code should always use `$(...)`. POSIX sh supports the modern form, so there is no portability reason to prefer backticks.

## Diagnosing substitution problems

`set -x` shows the substituted command and its result, which is the best way to diagnose unexpected values. A common surprise is trailing whitespace or embedded newlines in the captured text. Use `printf '%q'` to reveal hidden characters:

```bash
value=$(printf 'a b\n')
printf '%q\n' "$value"
```

Illustrative output:

```text
a\ b
```

Note that the trailing newline was stripped by command substitution, while the internal space remains. [[Shell-Expansion]] places this behaviour in the full expansion sequence.

If a substitution appears to produce no output, check whether the command writes to standard error instead of standard output. Many tools do this for diagnostics. If the command is not found, the shell prints an error and the substitution is empty, which is another reason to check status. ShellCheck, described in [[Shell-Scripts-Introduction]], flags many substitution mistakes automatically.
## Substitution and command length limits

The shell does not impose a small limit on substitution output, but the operating system limits the total size of an argument list and environment passed to a program. A substitution that captures a very large output and then uses it as a single argument can fail with "Argument list too long". This is a practical limit that appears when processing large inventories.

```bash
getconf ARG_MAX
```

Illustrative output:

```text
2097152
```

The value is the maximum argument and environment size in bytes on many Linux systems. When a substitution might approach this, stream the data through a pipeline instead, as described in [[Pipes]]. [[Command-Execution]] explains how arguments are passed to execve.

A related issue is that command substitution strips trailing newlines but preserves internal ones. When a list of filenames is captured into a variable and later split, names containing newlines are handled incorrectly. Use null-delimited data with `find -print0` and `read -d ''` for such cases. [[Redirection]] covers the null-delimited pattern.

## Substitution in conditionals

Command substitution is often used inside conditions to test a computed value:

```bash
if [ "$(id -u)" -eq 0 ]; then
    echo "running as root"
else
    echo "running as a normal user"
fi
```

Illustrative output:

```text
running as a normal user
```

Quoting the substitution protects the test from word splitting. The same pattern works with strings:

```bash
if [ "$(systemctl is-active ssh)" = "active" ]; then
    echo "ssh is running"
fi
```

Illustrative output:

```text
ssh is running
```

Using `grep -q` directly in an `if` is usually preferable to capturing output with `grep -c`, because it avoids creating a large string and stops at the first match. [[Exit-Codes]] explains why status testing is the idiomatic form.

## Substitution and localisation

When a command's output depends on the locale, a substitution captures the localised form, which may not be suitable for parsing. For example, date formats and decimal separators vary. Set the locale explicitly on the command when the output will be parsed:

```bash
size=$(LC_ALL=C du -sk /srv/lab | awk '{print $1}')
echo "$size"
```

Illustrative output:

```text
4352
```

The `LC_ALL=C` prefix applies only to `du`, so the rest of the script keeps the user's locale. [[Environment-Variables-Linux]] explains locale inheritance, and [[Regular-Expressions]] notes the same issue for pattern matching. This habit makes substitutions deterministic across machines.

## Recognising substitution in legacy scripts

Older scripts use backticks, which can be hard to read when nested:

```bash
echo `basename \`pwd\``
```

Illustrative output:

```text
alice
```

The modern equivalent is clearer:

```bash
echo "$(basename "$(pwd)")"
```

Both are valid, but the modern form handles nesting without escaping and is supported by POSIX sh. When reviewing legacy scripts, converting backticks to `$(...)` improves readability and reduces the chance of escaping mistakes. [[Shell-Expansion]] places substitution in the expansion sequence, and [[Shell-Scripts-Introduction]] recommends ShellCheck, which can flag problematic constructs.
## Summary

Command substitution replaces `$(command)` with the command's standard output, minus trailing newlines. It runs in a subshell, and its result is subject to word splitting and globbing unless quoted. Use it for values and arguments, use pipelines for streaming data, and always quote substitutions in scripts. Capturing status explicitly and avoiding untrusted input inside the substituted command are essential for reliable and secure scripting.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual — Command Substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — Command substitution](https://wiki.bash-hackers.org/syntax/expansion/cmdsubst) — Bash community, current. Accessed 2026-11-25.
- [ShellCheck documentation](https://github.com/koalaman/shellcheck) — ShellCheck project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Command Injection, T1059](https://attack.mitre.org/techniques/T1059/) — MITRE, current. Accessed 2026-11-25.
