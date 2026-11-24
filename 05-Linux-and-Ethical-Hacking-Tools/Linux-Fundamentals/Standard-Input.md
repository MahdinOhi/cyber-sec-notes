---
title: Standard Input
aliases:
  - stdin
  - fd 0
tags:
  - linux
  - shell
  - file-descriptors
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Standard Input

> [!info]+ Key idea
>
> Standard input is file descriptor 0, the default source from which a program reads data. By default it comes from the terminal, but shells can redirect it from a file or connect it to another program's output with a pipe.

## What standard input is

When a program starts, the kernel gives it an open file descriptor numbered 0. By convention this is standard input, the channel through which the program receives data. A program that reads from descriptor 0 does not need to know whether the data comes from a keyboard, a file, or another process. The shell decides what descriptor 0 points to before the program runs.

The convention is not enforced by the kernel. Nothing stops a program from reading from descriptor 5 instead, but nearly all programs follow it, which is what makes command composition possible. See [[File-Descriptors]] for the underlying model.

## Where input comes from

There are three common sources.

- A terminal, when the user types interactively. The terminal driver processes keystrokes and delivers a line when Enter is pressed.
- A file, through input redirection such as `command < file`.
- Another program's output, through a pipe such as `producer | consumer`.

A fourth case is a here-document or here-string, where the shell supplies text directly. All four appear the same to the program: bytes arriving on descriptor 0.

## The system-call basis

Reading from standard input ultimately uses the `read` system call, number 0 on x86-64 and 63 on ARM64. Its arguments are a file descriptor, a buffer address, and the maximum number of bytes to read. It returns the number of bytes actually read, zero at end of file, or a negative error code. A program reading a terminal typically receives data a line at a time because the terminal is in canonical mode, while a program reading a pipe or file may receive available bytes in chunks.

```c
#include <unistd.h>
#include <stdio.h>

int main(void) {
    char buffer[128];
    ssize_t count;
    while ((count = read(0, buffer, sizeof(buffer))) > 0) {
        ssize_t written = 0;
        while (written < count) {
            written += write(1, buffer + written, (size_t)(count - written));
        }
    }
    if (count < 0) perror("read");
    return 0;
}
```

This tiny program copies standard input to standard output using `read` and `write` directly. The inner loop handles partial writes, which are possible. Compile with `gcc cat_fd.c -o cat_fd` and try `echo hello | ./cat_fd`. It demonstrates that no library input functions are needed; `read` on descriptor 0 is the whole mechanism.

## Shell redirection of input

```bash
# Read a file instead of the terminal
wc -l < /etc/hostname

# Provide a here-string
grep -i 'linux' <<< 'Linux fundamentals lab'

# Provide a here-document
cat <<'EOF' > /tmp/lab_input.txt
line one
line two
EOF
cat < /tmp/lab_input.txt
rm -f /tmp/lab_input.txt

# Show that a command with no input source waits at the terminal
cat
```

The `<` operator makes the shell open a file and connect it to descriptor 0. A here-string with `<<<` supplies a single line. A here-document with `<<` feeds multiple lines until a delimiter. Running `cat` with no redirection reads from the terminal until end of file, which is Ctrl-D on a Unix terminal; press it to continue. These are safe read-only demonstrations except for the temporary file, which is removed.

> [!note]+ Order of redirections
>
> Redirections are processed left to right. `< file 0<&0` and other combinations can be confusing; keep simple cases and verify with `/proc/PID/fd` when debugging.

## Buffering and the C library

Most programs use library functions such as `scanf`, `fgets`, or `getline` instead of calling `read` directly. The library wraps descriptor 0 in a `FILE` object and buffers input, reading a larger block from the kernel and serving smaller requests from that buffer. This reduces the number of system calls and is why mixing direct `read` calls with `fgets` on the same stream can produce surprising results.

Standard input is fully buffered when connected to a file and usually line buffered when connected to a terminal. The `setvbuf` function controls this. Understanding buffering matters when a program appears to ignore input or when output seems delayed.

## Interactive versus non-interactive programs

A program can check whether descriptor 0 refers to a terminal using `isatty`. Programs use this to decide whether to print prompts, colour output, or read interactively. This is why a command may behave differently in a script than at an interactive shell. Tools that expect a terminal may fail when run from automation, a common issue when scripting security tools.

```bash
# Check whether standard input is a terminal in this shell
test -t 0 && echo 'stdin is a terminal' || echo 'stdin is not a terminal'

# Demonstrate the same check through Python
python3 -c 'import sys; print("tty:", sys.stdin.isatty())'

# Pipe input to see the difference
printf 'lab\n' | python3 -c 'import sys; print("tty:", sys.stdin.isatty()); print(sys.stdin.read().strip())'
```

The `test -t 0` command asks whether descriptor 0 is a terminal. The Python example uses `isatty`. Piping data makes the check false. These commands are read-only.

## Security analysis

Standard input is a trust boundary. A program that reads untrusted input and passes it to a shell, a command, or a parser without validation creates an injection vulnerability. Classic examples include command injection through a web form and format-string bugs where user input is used as a format specifier. Input validation, length limits, and avoiding shell interpolation are the standard defences.

Input also matters for privilege escalation. A SUID program that reads from standard input must treat it as attacker-controlled, because any user can supply data. Attackers have historically exploited SUID programs that trusted input to overwrite memory or execute commands. Defensive review focuses on how the program processes bytes from descriptor 0.

From a detection perspective, a process whose input comes from an unexpected source can be suspicious. For example, a shell spawned by a network service with its input connected to a socket is a common sign of a reverse shell. Inspecting `/proc/PID/fd/0` with `readlink` reveals the source in a lab investigation.

## Practical verification

```bash
# See where a process's standard input points
readlink /proc/self/fd/0

# Count lines read from standard input
printf 'one\ntwo\nthree\n' | wc -l

# Demonstrate end of file handling
printf 'data' | od -An -tx1
```

`readlink` on `/proc/self/fd/0` shows the current input source, often the terminal device or a pipe. The other commands demonstrate line counting and byte inspection. All are safe in a lab.

## Advanced topics

Terminals operate in canonical or raw mode. Canonical mode processes line editing and delivers a line at a time; raw mode delivers keystrokes immediately and is used by editors and interactive tools. The `termios` interface controls this. Job control interacts with input: a background process that tries to read from the terminal receives SIGTTIN and stops. Non-blocking input uses `fcntl` to set the O_NONBLOCK flag or the `select`, `poll`, and `epoll` families to wait for readiness. High-performance servers combine non-blocking descriptors with event loops.

## Common misconceptions

A common misconception is that standard input always means the keyboard; redirection and pipes change it. Another is that `read` returns a whole line; it returns whatever bytes are available, up to the requested size. A third is that buffering is a property of the kernel; it is usually a property of the C library.

## Related notes

See [[Standard-Output]], [[Standard-Error]], [[File-Descriptors]], [[System-Calls]], [[Processes]], and [[Inter-Process-Communication]].

## Terminal modes and canonical input

A terminal connected to a process can operate in canonical or raw mode. In canonical mode, the terminal driver buffers a line of input, processes editing keys such as Backspace, and delivers the line when Enter is pressed. In raw mode, keystrokes are delivered immediately without editing. Interactive editors and terminal user interfaces switch to raw mode; ordinary commands use canonical mode. This is why a program reading from a terminal often sees a whole line, while one reading from a pipe sees chunks of arbitrary size.

```bash
# Inspect terminal settings for the current session
stty -a 2>/dev/null | head -n 10

# Check whether standard input is a terminal
test -t 0 && echo 'terminal' || echo 'not a terminal'

# Observe line-oriented input from a pipe versus a here-string
printf 'alpha\nbeta\n' | while read -r line; do echo "got: $line"; done
```

`stty -a` reports the terminal configuration, including canonical mode flags. `test -t 0` checks descriptor 0. The loop reads lines from a pipe, showing line-oriented processing in a script. These commands are safe in a lab shell.

## Reading strategies in programs

A program that reads input must decide how much to request and how to detect the end. The `read` call returns the number of bytes obtained, zero at end of file, or a negative error. A loop should handle short reads and continue until it has enough data or reaches end of file. Library functions such as `fgets` and `getline` handle this for line-oriented input, while `fread` handles blocks.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char *line = NULL;
    size_t capacity = 0;
    ssize_t length;
    while ((length = getline(&line, &capacity, stdin)) != -1) {
        printf("read %zd bytes: %s", length, line);
    }
    free(line);
    return 0;
}
```

`getline` allocates and grows a buffer as needed, so it avoids a fixed limit. Compile with `gcc getline_demo.c -o getline_demo` and feed it a few lines with a pipe. It demonstrates robust line input without manual buffer management.

## Here-documents and here-strings in scripts

Shells provide convenient ways to feed text into a command without a file. A here-string with `<<<` supplies one line; a here-document with `<<` supplies multiple lines until a delimiter. Quoting the delimiter prevents expansion inside the document, which matters when the text contains dollar signs or backticks.

```bash
# Quoted delimiter preserves literal content
cat <<'EOF'
literal $HOME and `id`
EOF

# Unquoted delimiter expands variables
cat <<EOF
home is $HOME
EOF

# Here-string feeds one line
grep -o 'linux' <<< 'learn linux fundamentals'
```

These constructs are widely used in lab scripts to provide configuration or test data. They are implemented by the shell creating a temporary pipe or file and connecting it to descriptor 0 before starting the command.

## Security analysis continued

Standard input is untrusted whenever it originates outside the program. Injection occurs when input is passed to a shell command, a format string, or a parser without validation. A classic example is a script that builds a command by concatenating user text and invoking a shell; a semicolon in the text becomes a command separator. The defence is to avoid shell interpolation, pass arguments as separate values, and validate expected formats.

Input can also be used to exhaust resources. A program that reads without a length limit into a fixed buffer can overflow, and one that allocates based on a claimed size can be tricked into huge allocations. Bounded reads and validation are essential. Privileged programs that read standard input are especially sensitive because any user can supply data.

In an authorized lab, test a small script with harmless but unusual input such as spaces, quotes, and semicolons, and observe where it breaks. Fix it by changing the design rather than filtering specific characters. Record the before and after behaviour as evidence of the vulnerability and the remediation.

## Summary and study path

Standard input is descriptor 0, connected by default to the terminal and redirectable to files, pipes, or here-documents. Its behaviour depends on terminal mode and library buffering, and it is a trust boundary requiring validation. Continue with [[Standard-Output]], [[Standard-Error]], [[File-Descriptors]], and [[System-Calls]].

## Input redirection implemented with dup2

The shell's `<` operator is implemented by opening a file and duplicating its descriptor onto descriptor 0 in the child process before `execve`. The program then reads from descriptor 0 with no knowledge that a file was substituted. The same mechanism supports pipes, here-documents, and here-strings. Understanding this makes redirection predictable rather than mysterious.

```bash
# Show that a program sees the same descriptor number after redirection
python3 -c 'import os; print(os.readlink("/proc/self/fd/0"))' < /etc/hostname

# Compare with terminal input
python3 -c 'import os; print(os.readlink("/proc/self/fd/0"))'
```

The first line reports the redirected file as the source of descriptor 0. The second reports the terminal. In both cases the program uses the same descriptor number.

## Batch input and interactive prompts

A program that prints a prompt and waits for input behaves differently when input is piped. The prompt still goes to standard output, but the input arrives immediately from the pipe. If a program uses a library that checks whether standard input is a terminal, it may suppress prompts in non-interactive mode. Scripts that automate such programs must either provide input explicitly or use options that disable prompts.

```bash
# Demonstrate a program reading piped input without a terminal
printf 'yes\n' | bash -c 'read -r answer; echo "answer was: $answer"'

# Show how a missing input source causes immediate end of file
bash -c 'read -r answer; echo "status: $? answer: $answer"' < /dev/null
```

The first command supplies a line through a pipe. The second redirects from `/dev/null`, giving immediate end of file; `read` returns a non-zero status and an empty answer. Scripts must handle this case.

## Input validation and quoting in scripts

A shell script that reads input and uses it in a command must quote expansions correctly. An unquoted variable undergoes word splitting and globbing, which can change the number of arguments. A value containing spaces or wildcard characters can therefore be interpreted as several arguments or as a pattern. Quoting double quotes preserves the value as one argument while allowing intended variable expansion.

```bash
# Safe versus unsafe use of a variable in a command
lab_value='two words'
printf '[%s]\n' $lab_value
printf '[%s]\n' "$lab_value"

# Prevent globbing by quoting
lab_glob='*'
printf '%s\n' $lab_glob | head -n 3
printf '%s\n' "$lab_glob"
```

The first pair shows word splitting, and the second shows globbing. These are shell behaviours, not kernel ones, but they are a frequent source of injection bugs in automation.

## Summary continued

Standard input is descriptor 0 and can be connected to a terminal, file, pipe, here-document, or here-string. Terminal modes and library buffering shape what a program receives, and untrusted input requires validation and careful quoting. Continue with [[Standard-Output]], [[Standard-Error]], [[File-Descriptors]], and [[System-Calls]].

## References

- [read(2) — Linux manual page](https://man7.org/linux/man-pages/man2/read.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [stdin(3) — Linux manual page](https://man7.org/linux/man-pages/man3/stdin.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page, redirection section](https://man7.org/linux/man-pages/man1/bash.1.html) — GNU Project, current. Accessed 2026-11-25.
- [isatty(3) — Linux manual page](https://man7.org/linux/man-pages/man3/isatty.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [termios(3) — Linux manual page](https://man7.org/linux/man-pages/man3/termios.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
