---
title: Viewing Text Files - cat, less, head, tail
aliases:
  - cat command
  - less command
  - head command
  - tail command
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

# Viewing Text Files: cat, less, head, tail

> [!info]+ Key idea
>
> `cat` prints a whole file, `less` displays it page by page with searching, `head` shows the beginning, and `tail` shows the end. Use `less` for reading, `head` and `tail` for quick checks and live logs, and `cat` mainly for small files and for feeding data into pipes.

Text files are sequences of bytes interpreted as characters, with lines separated by a newline byte. Linux configuration files, logs, scripts, and source code are text, which is why these four commands appear in almost every workflow. They all read from files named as arguments or from standard input when no file is given or when `-` is used as a filename.

A key idea in Unix is that commands are filters: they read a stream of bytes and write a stream of bytes. Standard input is the default input stream, standard output is the normal output stream, and standard error carries diagnostics. Pipes (`|`) connect the output of one command to the input of another. Understanding streams explains why `tail -f /var/log/syslog | grep error` works.

---

## cat

Purpose. `cat` concatenates files and prints them to standard output. The name comes from "concatenate". With one file it simply displays the content; with several it joins them in order. Because it writes raw content without paging, it is best for short files or for supplying data to another command. It can also append one file to another with shell redirection.

Syntax.

```text
cat [OPTION]... [FILE]...
```

Important options.

- `-n`: number all output lines, starting at 1.
- `-b`: number only non-empty lines, which is often more readable for files with blank lines. `-b` overrides `-n`.
- `-s` / `--squeeze-blank`: collapse multiple consecutive blank lines into one.
- `-A` / `--show-all`: equivalent to `-vET`, revealing non-printing characters and line endings.
- `-E` / `--show-ends`: display a dollar sign at the end of each line. This reveals whether a file uses Unix or Windows line endings.
- `-T` / `--show-tabs`: display tab characters as `^I`.
- `-v` / `--show-nonprinting`: show control characters using caret notation.
- `-u` (BSD): force unbuffered output, which is the default on GNU systems.

Arguments. Zero or more filenames. With no argument, or with `-`, `cat` reads from standard input until end of file.

Privileges. You need read permission on each file. Logs in `/var/log` often require root or membership in a suitable group.

Expected output (illustrative). For a tiny file named `notes.txt` containing two lines, `cat -n notes.txt` prints:

```text
     1  first line
     2  second line
```

With `cat -A`, a line ending with a carriage return from a Windows file shows as:

```text
first line^M$
```

Practical examples.

```bash
cat /etc/os-release
cat -n script.sh
cat -A config.ini
cat part1.txt part2.txt > combined.txt
cat new.txt >> combined.txt
cat << 'EOF' > notes.txt
first line
second line
EOF
```

The heredoc form writes multiple lines into a file without an editor. Quoting `EOF` prevents the shell from expanding variables inside the body. The append form with `>>` adds to the end, while `>` replaces the file entirely, so choose carefully.

Common errors.

- `cat: file: Permission denied`: you lack read permission on the file.
- `cat: file: No such file or directory`: the path is wrong or the file was moved.
- Dumping a huge or binary file to the terminal: this floods the screen and can leave the terminal in a strange state. Use `less` for large files and `file` to check the type first.
- Accidentally truncating a file: `cat file > file` empties it because the shell opens the destination for writing before `cat` reads the source. Use a different output name.
- Confusing `>` and `>>`: the first overwrites, the second appends.

Security implications. `cat` is used constantly to read configuration and credentials; typing `cat /etc/shadow` as a normal user fails, which is a useful permission check. Attackers use `cat` to read sensitive files once they have access, and defensive audit often checks which accounts can `cat` key files. Writing with `cat` and redirection can overwrite important files without warning, so verify the destination. When displaying a file that came from an untrusted source, be aware that escape sequences in the content can manipulate a terminal; `less` with options or `cat -v` reduces this risk.

Verification. Confirm the destination after a redirect with `ls -l` and `wc -l`, or compare with `sha256sum`. Use `cat -A` when you need to verify line endings or hidden control characters.

Related commands. `less` pages through long files. `head` and `tail` show portions. `tac` prints lines in reverse order. `nl` numbers lines with more formatting control. `sed` and `awk` transform text. `tee` writes to a file and standard output at once.

Implementation differences. `cat` is specified by POSIX, and `-n`, `-b`, `-s`, `-v`, `-E`, and `-T` are widely supported. GNU adds long option names and `-A`. BSD `cat` adds `-u` and sometimes `-e` as a synonym for `-vE` and `-t` for `-vT`. BusyBox `cat` supports the common short flags including `-n` and `-A` in typical builds. The output of `-n` uses right-aligned numbers with a tab separator on GNU systems, which is a formatting detail rather than a semantic difference.

---

## less

Purpose. `less` displays text one screen at a time and lets you scroll, search, and jump around. It is the standard pager on Unix-like systems and replaced the older `more` command, adding backward movement. It does not modify the file and reads it only as needed, so it handles very large logs efficiently.

Syntax.

```text
less [OPTION]... [FILE]...
```

Important options.

- `-N`: show line numbers.
- `-S`: chop long lines instead of wrapping them, so you can scroll horizontally.
- `-i`: make searches case-insensitive unless the search pattern contains uppercase letters.
- `-I`: force all searches to be case-insensitive.
- `-R`: allow raw ANSI colour escape sequences through instead of showing them as characters.
- `-F`: quit automatically if the whole file fits on one screen.
- `-X`: do not clear the screen when quitting, which keeps the displayed text visible.
- `+/PATTERN`: start at the first match of PATTERN.
- `+N`: start at line number N.

Arguments. One or more filenames. With no file, `less` reads standard input, which makes it useful at the end of a pipeline.

Interactive keys. Once inside `less`, press `Space` or `f` for the next page, `b` for the previous page, the arrow keys to move one line, `/pattern` to search forward, `?pattern` to search backward, `n` for the next match, `N` for the previous match, `g` to go to the start, `G` to go to the end, `q` to quit, and `h` for help. Press `F` to follow a growing file, similar to `tail -f`.

Privileges. You need read permission on the file. No special privileges for interaction.

Expected output (illustrative). `less` takes over the terminal screen rather than printing a fixed block, so there is no single illustrative snippet. A status line at the bottom shows the filename and position, for example:

```text
/var/log/syslog
```

Practical examples.

```bash
less /var/log/syslog
less -N /etc/ssh/sshd_config
less +/error /var/log/app.log
grep -i failed /var/log/auth.log | less -R
zcat access.log.gz | less
```

The pipeline example is a very common pattern: filter with `grep`, then page through the results. The `zcat` example reads a gzip-compressed log without decompressing it to disk.

Common errors.

- Pressing `q` does nothing: you may be in a pager invoked by another program, or the terminal is not sending keys. Check that `less` is actually running.
- A file that looks garbled: it may be binary. Press `q` and check with `file`.
- Long lines wrapping confusingly: press `-S` at the interactive prompt to chop them, then use the arrow keys to scroll sideways.
- Forgetting that `less` reads from standard input: piping into `less` works, but a pipeline that never ends will keep it waiting.
- Searching with a pattern containing special characters: regular-expression metacharacters are active in `less` searches; escape them if you want a literal match.

Security implications. `less` is safer than `cat` for untrusted files because it usually interprets fewer terminal escape sequences, though `-R` deliberately passes colour codes through and should be used with care. Its interactive `!command` feature can shell out to run commands, which is a risk if a hostile environment or configuration is involved; most modern builds restrict this. When reviewing logs for incidents, `less` lets you inspect large files without altering them, and its search helps locate indicators quickly. Be aware that simply opening a file with `less` may update the file's access time, which matters in forensic workflows.

Verification. Check the position shown in the status line and use `=` to display file information. Confirm you are viewing the intended file by checking the name in the status line or by running `less` with a known small file first. Compare specific lines with `sed -n 'Np'` if you need an independent read.

Related commands. `more` is the older, simpler pager. `head` and `tail` show fixed portions. `cat` prints everything. `zless` pages compressed files directly. `man` uses a pager automatically. `most` is an alternative pager with multiple windows.

Implementation differences. The reference `less` implementation is maintained in the `less` project and is used on GNU/Linux, BSD, and macOS. BusyBox includes a smaller pager named `less` in some builds, with a reduced key set and fewer options. BSD systems may ship a different pager as `more` but usually use the same `less`. Option letters such as `-N`, `-S`, `-i`, and `-F` are consistent across mainstream versions; check `less --version` if behaviour differs.

---

## head

Purpose. `head` prints the first part of one or more files, ten lines by default. It is used for quick previews, for reading headers of structured files, and for checking the beginning of a log without loading the whole file.

Syntax.

```text
head [OPTION]... [FILE]...
```

Important options.

- `-n N` / `--lines=N`: print the first N lines. `head -5` is accepted as shorthand by GNU and BSD for `head -n 5`, but the explicit form is clearer and more portable.
- `-c N` / `--bytes=N`: print the first N bytes instead of lines.
- `-q` / `--quiet` / `--silent`: with multiple files, suppress the filename headers.
- `-v` / `--verbose`: with multiple files, always print filename headers.
- `-z` / `--zero-terminated` (GNU): treat lines as ending with a null byte rather than a newline.

Arguments. One or more filenames. With no file or with `-`, `head` reads standard input. With multiple files, output is grouped under headers such as `==> file <==` unless `-q` is used.

Privileges. Read permission on each file is required.

Expected output (illustrative). For a CSV file, `head -n 3 data.csv` might print:

```text
==> data.csv <==
timestamp,user,action
2026-11-25T09:00:00,alice,login
2026-11-25T09:01:12,bob,logout
```

Note that a single file still gets a header when more than one file was passed; with just one file, GNU `head` omits the header by default.

Practical examples.

```bash
head /etc/passwd
head -n 20 /var/log/auth.log
head -c 64 binaryfile | xxd
head -q *.log
ps aux | head
```

The `head -c 64 | xxd` pattern inspects the first bytes of a file as hexadecimal, which is a quick way to identify a file signature. `ps aux | head` shows the column header and a few processes without flooding the screen.

Common errors.

- `head: cannot open 'x' for reading: No such file or directory`: the path is wrong.
- Expecting headers with multiple files but not seeing them: you used `-q`, or your version suppresses them by default.
- Using `head -n -5`: GNU supports a leading minus to mean "all but the last five lines", but this is a GNU extension and will fail on BusyBox or BSD. Use `sed` or `awk` for portable equivalents.
- Piping a command that never finishes into `head`: once `head` has enough lines it exits, and the upstream command may receive a broken pipe error, which is normal.

Security implications. `head` is a read-only preview tool and is often the first step in inspecting an unfamiliar file safely. Viewing only the first lines of a suspicious script can reveal its interpreter line and purpose without executing it. In log analysis, `head` shows the earliest events, which helps establish a timeline. As with all text viewers, reading a file may update its access time, so use appropriate care with forensic images.

Verification. Compare with `sed -n '1,5p'` for the same first lines, and check the file's total length with `wc -l`. For byte counts, confirm with `stat -c '%s' file`.

Related commands. `tail` shows the end. `less` pages the whole file. `sed -n '1,10p'` selects a line range. `awk 'NR<=10'` does the same with a program. `tac` reverses line order before previewing.

Implementation differences. POSIX specifies `-n` and `-c` for `head`. GNU adds `-q`, `-v`, `-z`, and the negative count form `-n -N`. BSD `head` supports `-n`, `-c`, `-q`, and `-v` and also accepts the old `head -N` shorthand. BusyBox `head` supports `-n` and `-c` in typical builds but may omit `-v` and `-z`. Avoid the negative-count form if portability matters.

---

## tail

Purpose. `tail` prints the last part of one or more files, ten lines by default. Its most important feature is `-f`, which keeps the file open and prints new lines as they are appended. This makes `tail` the standard tool for watching logs live, a routine both for administrators and for security monitoring.

Syntax.

```text
tail [OPTION]... [FILE]...
```

Important options.

- `-n N` / `--lines=N`: print the last N lines. `tail -20` is accepted shorthand in many implementations.
- `-c N` / `--bytes=N`: print the last N bytes.
- `-f` / `--follow[=HOW]`: keep reading after reaching the end and print new data as it is written. `=descriptor` follows the file descriptor, `=name` follows by name (default), and GNU's `=pid` can stop when a process exits.
- `-F`: same as `--follow=name --retry`, so it keeps trying if the file is rotated or temporarily missing. Essential for long-running log monitoring.
- `-q` / `--quiet` / `--silent`: suppress filename headers with multiple files.
- `-v` / `--verbose`: always print filename headers.
- `--pid=PID` (GNU): stop following when PID terminates.
- `-s N` / `--sleep-interval=N`: change the polling interval in seconds when following by name.
- `-z` / `--zero-terminated` (GNU): use null bytes as line separators.

Arguments. One or more filenames. With no file or with `-`, `tail` reads standard input.

Privileges. Read permission on each file is required. Following logs in `/var/log` usually needs root or group membership.

Expected output (illustrative). With `-f`, `tail` first prints the existing last lines, then pauses. When a new log line is written, it appears immediately:

```text
Nov 25 09:20:01 host sshd[1234]: Accepted publickey for student from 192.168.56.10 port 54321
```

Practical examples.

```bash
tail /var/log/syslog
tail -n 50 /var/log/auth.log
tail -f /var/log/app.log
tail -F /var/log/app.log
tail -f /var/log/app.log | grep --line-buffered 'ERROR'
journalctl -u ssh -f
```

The `--line-buffered` option on `grep` matters: without it, `grep` buffers output when writing to a pipe and you may not see matches immediately. `journalctl -f` is the systemd-aware alternative for services, covered in [[Service-Commands]].

Common errors.

- `tail: cannot open 'x' for reading: No such file or directory`: the file does not exist yet. With `-F`, `tail` will retry instead of exiting.
- Following a rotated log with plain `-f`: when the log is renamed and a new one created, `tail -f` keeps watching the old file descriptor and stops showing new events. Use `-F`.
- No output from a piped `grep`: buffering. Add `--line-buffered` to `grep`.
- Watching a file you cannot read: check permissions and group membership.
- Stopping a follow: press `Ctrl+C` in the terminal.

Security implications. Live log following is a core detection activity: watching authentication logs reveals brute-force attempts, and watching web logs reveals scanning. Attackers who gain access often try to edit or truncate logs; `tail -F` on a centralized log stream is more resilient because a local attacker cannot alter a remote copy. Be careful that following a log does not itself create noise or expose sensitive data on a shared screen. In authorized labs, use `tail -f` against your own services and private ranges only.

Verification. Confirm you are following the intended file by noting the initial lines printed. Check that new events appear after generating a test event, for example by logging in again or by using `logger 'test message'`. Compare a saved slice with `sed -n 'START,ENDp'` to validate exact content.

Related commands. `head` shows the beginning. `less` pages interactively and can follow with `F`. `journalctl -f` follows systemd logs. `multitail` watches several logs at once. `grep` filters followed output. `logrotate` manages the rotation that makes `-F` necessary.

Implementation differences. POSIX specifies `-n`, `-c`, and `-f`. GNU adds `-F`, `--follow=HOW`, `--pid`, `-s`, `-q`, `-v`, and `-z`. BSD `tail` supports `-n`, `-c`, `-f`, `-q`, `-r` (reverse line order), and `-F` in recent versions, but not GNU's `--follow=descriptor` syntax or `--pid`. BusyBox `tail` supports `-n`, `-c`, `-f`, and `-F` in many builds. For portable log following, `-f` is safe; use `-F` when you know the implementation supports it.

---

## Cross-cutting notes for this group

Pipelines and filters. All four commands work as filters. A typical investigation chain is `tail -n 200 /var/log/auth.log | grep 'Failed password' | less`, which takes a recent slice, filters it, and pages the result. Each stage reads standard input and writes standard output.

Choosing a tool. Use `head` or `tail` when you want a fixed number of lines and need a predictable, scriptable output. Use `less` when a human will read and search. Use `cat` for small files and for constructing or combining files with redirection.

Line endings and encoding. Files copied from Windows may contain carriage returns that make scripts misbehave. `cat -A` reveals them as `^M$`. Convert with `dos2unix` if needed, and prefer UTF-8 text throughout the vault.

Authorized-lab framing. These commands are read-only except when combined with redirection. Practise in a personal VM using your own log files or generated test data. Do not read logs or configuration on systems you do not own or administer without authorization, and never alter log files on a system under investigation.

## Related commands

- [[Text-Processing-grep-sed-awk]] for transforming and filtering the text you view.
- [[Text-Utilities-cut-sort-uniq-tr-wc-diff-tee]] for field extraction, counting, comparison, and tee.
- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for reading system information files with these viewers.
- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for kernel messages with `dmesg` and live process views.

## References

- [GNU Coreutils Manual: cat invocation](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: head invocation](https://www.gnu.org/software/coreutils/manual/html_node/head-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: tail invocation](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [less(1) manual page](https://man7.org/linux/man-pages/man1/less.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU less source and documentation](https://www.greenwoodsoftware.com/less/) — Mark Nudelman, current. Accessed 2026-11-25.
- [POSIX specification: cat](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cat.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [POSIX specification: head](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/head.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
