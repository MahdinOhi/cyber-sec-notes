---
title: Standard Output
aliases:
  - stdout
  - fd 1
tags:
  - linux
  - shell
  - file-descriptors
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Standard Output

> [!info]+ Key idea
>
> Standard output is file descriptor 1, the default channel for a program's normal results. By default it goes to the terminal, but shells can redirect it to a file or connect it to another program's standard input through a pipe.

## What standard output is

Every process starts with descriptor 1 open. By convention, a program writes its normal, expected results there. Data that is not an error belongs on standard output, which is why tools such as `grep` send matches there and diagnostics go to standard error. This separation lets a user save results without capturing error messages, or filter one while ignoring the other.

The kernel plays no role in deciding what counts as normal output. The convention is followed by programs so that composition works. See [[File-Descriptors]] and [[Standard-Error]].

## The system-call basis

Writing to standard output uses the `write` system call, number 1 on x86-64 and 64 on ARM64. Its arguments are a descriptor, a buffer address, and a byte count. It returns the number of bytes written, which may be less than requested, so correct programs loop until all bytes are sent. A negative return indicates an error such as a closed pipe, which often results in SIGPIPE.

Library functions such as `printf` and `puts` build formatted text in user space and then call `write` on descriptor 1. The C library buffers output, so the actual write may happen later, when the buffer fills, when the program exits, or when `fflush` is called.

```c
#include <unistd.h>
#include <string.h>

int main(void) {
    const char message[] = "hello from fd 1\n";
    size_t total = 0;
    while (total < sizeof(message) - 1) {
        ssize_t n = write(1, message + total, sizeof(message) - 1 - total);
        if (n <= 0) break;
        total += (size_t)n;
    }
    return 0;
}
```

This program writes directly to standard output with `write`, looping over partial writes. Compile with `gcc out_fd.c -o out_fd` and run `./out_fd`. It shows that no special library is required; descriptor 1 and `write` are sufficient.

## Redirection and pipes

```bash
# Send output to a file, replacing its contents
printf 'lab line\n' > /tmp/lab_out.txt
cat /tmp/lab_out.txt

# Append instead of replacing
printf 'second line\n' >> /tmp/lab_out.txt
cat /tmp/lab_out.txt

# Connect output to another program's input
printf 'apple\nbanana\n' | grep -i banana

# Discard output
printf 'hidden\n' > /dev/null

rm -f /tmp/lab_out.txt
```

The `>` operator opens a file and connects descriptor 1 to it, truncating first. `>>` appends. The pipe connects the producer's descriptor 1 to the consumer's descriptor 0, usually via a `pipe` call and `dup2`. The special file `/dev/null` discards anything written to it. These are standard shell behaviours and safe in a lab.

> [!note]+ Truncation happens before the command runs
>
> With `command > file`, the shell opens and truncates the file before starting the command. If the command fails or is misspelled, the file may already be empty. Use `>>` to preserve existing content, and take snapshots in a lab.

## Buffering and ordering

Output buffering explains several surprises. When standard output is connected to a file, it is usually fully buffered, so output may not appear until the program exits. When it is a terminal, it is usually line buffered, so each newline flushes. Error output is typically unbuffered. This is why, in a program that writes to both streams, the error line may appear before the normal line when redirected.

```bash
# Buffering can change apparent order when redirected
python3 -c 'import sys; sys.stdout.write("out\n"); sys.stderr.write("err\n")' > /tmp/buf.txt 2>&1
cat /tmp/buf.txt
rm -f /tmp/buf.txt

# Force flushing from Python
python3 -c 'import sys; sys.stdout.write("out\n"); sys.stdout.flush(); sys.stderr.write("err\n")' 2>&1
```

The first command may show the error before the output because of buffering; the second forces a flush. Results vary with the runtime and environment, so treat this as an illustration rather than a fixed rule.

## Inspecting output destinations

```bash
# See where standard output points
readlink /proc/self/fd/1

# List all descriptors of the current shell
ls -l /proc/self/fd | head -n 15

# Confirm a program's output goes to the pipe we created
printf 'data\n' | python3 -c 'import os; print(os.readlink("/proc/self/fd/1"))'
```

`readlink /proc/self/fd/1` reports the target of descriptor 1, which is a terminal device when interactive or a pipe when piped. This is a useful debugging technique when output appears to vanish.

## Security analysis

Standard output is often the visible result of processing untrusted input, so it can become an injection vector in downstream tools. If a program prints data containing terminal escape sequences, a terminal may interpret them and mislead the user or, in some cases, trigger unintended behaviour. Tools that display logs should escape control characters. A classic defensive exercise is to examine untrusted text with `cat -v` or a hex dump before displaying it raw.

Output redirection itself has security implications. Writing to a predictable file path in a world-writable directory can be abused through symbolic-link attacks: an attacker pre-creates a link so the program overwrites a sensitive file. Privileged programs should create files safely with restricted permissions and avoid following links. The `/dev/null` sink is safe, but redirecting to a user-controlled path is not.

In an authorized lab, a useful exercise is to run a command whose output is redirected, inspect the resulting file permissions, and verify that no sensitive data was written to a shared location. Detection of abnormal output behaviour, such as a service writing to unexpected files, starts with listing descriptors and file destinations.

## Advanced topics

The `dup2` call, number 33 on x86-64, is what implements `>` and pipes: the shell duplicates an opened file or pipe end onto descriptor 1 in the child before `execve`. Non-blocking output and event loops use `poll` or `epoll` to write when a descriptor is ready. The `writev` call, number 20, writes multiple buffers in one system call, which reduces overhead. Terminal colour and cursor control rely on escape sequences written to descriptor 1, which is why untrusted data should be escaped. Tee-like behaviour can be produced with the `tee` command, which writes to both a file and standard output.

## Common misconceptions

A common misconception is that standard output always goes to the screen; redirection and pipes change it. Another is that one `write` always sends the whole buffer; partial writes are normal. A third is that `printf` writes immediately; buffering may delay it. A fourth is that error messages appear on standard output; by convention they do not.

## Related notes

See [[Standard-Input]], [[Standard-Error]], [[File-Descriptors]], [[System-Calls]], [[Processes]], and [[Inter-Process-Communication]].

## Formatting and structured output

Modern tools increasingly emit structured data such as JSON so that other programs can consume it reliably. The principle is the same as text output: write bytes to descriptor 1. The difference is that the format carries self-describing structure, which avoids fragile parsing with regular expressions. A tool that offers both human-readable and structured modes is preferable in automation.

```bash
# Produce structured output with JSON and parse it safely with Python
printf '{"host":"lab","port":22}\n' | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["host"], d["port"])'

# Compare with a text format that needs parsing
printf 'host=lab port=22\n' | awk '{print $1, $2}'
```

The JSON example parses a structured object with a real parser. The text example uses field positions, which break if spacing changes. Choosing a structured format is a design decision that reduces future failures.

## Buffering control in programs

The C library decides when buffered output reaches the kernel. Standard output is line buffered on a terminal and fully buffered on a file or pipe. A program can change this with `setvbuf` or force a flush with `fflush`. Long-running services that write status lines usually flush each line so a reader sees progress immediately.

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    setvbuf(stdout, NULL, _IOLBF, 0);
    for (int i = 0; i < 3; i++) {
        printf("progress %d\n", i);
        sleep(1);
    }
    return 0;
}
```

`_IOLBF` requests line buffering. Compile with `gcc progress_demo.c -o progress_demo` and pipe it through `cat` while watching the lines arrive. Without the setting, output might appear all at once when the program exits.

## Redirection edge cases

Several redirection forms are worth practising because they appear in scripts. Appending with `>>` preserves existing content. Writing and reading the same file with `<>` can be confusing. Redirecting to `/dev/null` discards output. Using `tee` writes to both a file and the terminal. The order of redirections changes the result when merging streams.

```bash
# Write to a file and the terminal at the same time
printf 'visible and saved\n' | tee /tmp/lab_tee.txt
cat /tmp/lab_tee.txt

# Append a second line
printf 'second\n' | tee -a /tmp/lab_tee.txt
cat /tmp/lab_tee.txt

# Discard output explicitly
printf 'discarded\n' > /dev/null
rm -f /tmp/lab_tee.txt
```

`tee` is useful when you want evidence saved while still seeing progress. The `-a` option appends. These are safe lab commands.

## Security analysis continued

Output can be an injection vector in downstream consumers. Terminal escape sequences in untrusted text can alter what a user sees, redirect cursor position, or overwrite displayed lines, which has been used to disguise malicious output. Displaying untrusted text with `cat -v`, a hex dump, or a parser that escapes control characters is safer. Log viewers and dashboards should escape rather than interpret such sequences.

Redirection to predictable paths in writable directories can be abused through symbolic links: an attacker creates a link at the expected path so the program overwrites a sensitive file. Privileged programs should create files with restricted permissions and refuse to follow links. In a lab, inspect the permissions of files created by redirection and verify that no unexpected path was followed.

## Summary and study path

Standard output is descriptor 1, carrying a program's normal results. Shell redirection and pipes change its destination using `dup2`, while library buffering controls when bytes are written. Structured formats and safe display practices matter in automation and analysis. Continue with [[Standard-Input]], [[Standard-Error]], [[File-Descriptors]], and [[Inter-Process-Communication]].

## Output in pipelines and partial writes

A program writing to a pipe may perform a partial write if the pipe buffer fills or if the requested count is large. Correct code loops until all bytes are written or an error occurs. Ignoring a short write silently loses data. The standard library usually handles this, but code using `write` directly must handle it explicitly.

```c
#include <unistd.h>
#include <string.h>

static int write_all(int fd, const char *data, size_t length) {
    size_t done = 0;
    while (done < length) {
        ssize_t n = write(fd, data + done, length - done);
        if (n < 0) return -1;
        if (n == 0) return -1;
        done += (size_t)n;
    }
    return 0;
}

int main(void) {
    const char text[] = "reliable output\n";
    return write_all(1, text, strlen(text));
}
```

`write_all` loops over partial writes. Compile with `gcc write_all.c -o write_all` and try it with a pipe. This pattern appears in nearly every robust program that writes raw bytes.

## Controlling output with environment and locale

Output formatting can depend on locale settings. Sorting order, number formatting, and date representation change with `LC_ALL` and related variables. A script that parses tool output should set a stable locale, commonly `C`, so that results are reproducible across machines.

```bash
# Compare sort order under different locales
printf 'a\nB\nb\nA\n' | LC_ALL=C sort
printf 'a\nB\nb\nA\n' | LC_ALL=en_US.UTF-8 sort 2>/dev/null || true

# Show the current locale settings
locale | head -n 8
```

The two sort commands may produce different orders. Setting `LC_ALL=C` in scripts is a simple reproducibility measure that belongs alongside recording tool versions.

## Terminal colour and control characters

Programs often write escape sequences to standard output to colour text. These sequences are bytes interpreted by the terminal, not by the program. When output is redirected to a file, the sequences remain in the file. Stripping them requires a filter, and treating untrusted output containing them is a security concern because a terminal can be misled about what it displays.

```bash
# Generate coloured output and inspect the raw bytes
printf '\033[31mred\033[0m\n' > /tmp/lab_color.txt
od -An -tx1 /tmp/lab_color.txt | head -n 3

# Display it safely as visible escape notation
cat -v /tmp/lab_color.txt
rm -f /tmp/lab_color.txt
```

`od` shows the hexadecimal bytes and `cat -v` renders escape characters visibly. This is a practical demonstration for anyone who later parses untrusted tool output.

## Summary continued

Standard output is descriptor 1 and carries normal results. Redirection, pipes, buffering, partial writes, locale, and control characters all affect what a consumer sees. Structured output and safe display practices make automation reliable. Continue with [[Standard-Input]], [[Standard-Error]], [[File-Descriptors]], and [[Inter-Process-Communication]].

## Verification checklist

Check where descriptor 1 points, confirm buffering behaviour under redirection, and verify that partial writes are handled in code you write. Record the locale when parsing output so results remain reproducible.

```bash
readlink /proc/self/fd/1
printf 'out\nerr\n' > /tmp/lab_stream.txt 2>/dev/null
cat /tmp/lab_stream.txt
rm -f /tmp/lab_stream.txt
locale | head -n 5
```

A common mistake is assuming output is always a terminal; pipes and files change buffering. Another is ignoring short writes in raw code, which loses data. A third is displaying untrusted output containing escape sequences without escaping them, which can mislead a user.

## Study path

See [[Standard-Input]], [[Standard-Error]], [[File-Descriptors]], and [[Inter-Process-Communication]] for the rest of the stream model.

## Summary and further context

Standard output is descriptor 1, the conventional channel for normal results. Programs write to it with `write` through library functions, and the shell can redirect it to a file, append to a file, or connect it to another program's standard input with a pipe. All of this works because descriptor numbers are indices into a per-process table and `dup2` can change what a number refers to before a program starts.

Buffering determines when bytes actually leave the process. A terminal usually gives line buffering, while a file or pipe gives full buffering, which is why redirecting a command can change the apparent order of its messages. Correct programs handle partial writes by looping, and robust scripts set a stable locale and prefer structured output so a consumer does not depend on fragile text parsing.

The security dimension is easy to overlook. Output containing terminal escape sequences can mislead anyone who displays it, and redirecting to a predictable path in a writable directory can be abused through symbolic links. Treat output as data to be escaped and verified, not as something safe to display or write blindly. In an authorized lab, practise capturing both streams, recording versions, and writing a short interpretation of what you observed.

## References

- [write(2) — Linux manual page](https://man7.org/linux/man-pages/man2/write.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [stdout(3) — Linux manual page](https://man7.org/linux/man-pages/man3/stdout.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page, redirection section](https://man7.org/linux/man-pages/man1/bash.1.html) — GNU Project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pipe(2) — Linux manual page](https://man7.org/linux/man-pages/man2/pipe.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
