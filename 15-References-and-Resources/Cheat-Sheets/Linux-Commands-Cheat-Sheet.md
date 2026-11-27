---
title: Linux Commands Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - shell
  - commands
url: https://man7.org/linux/man-pages/index.html
related_modules:
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# Linux Commands Cheat Sheet

> [!info]+ Key idea
>
> Linux commands are small programs that read input, transform it, and write output. The shell connects them with pipes so that simple tools can be combined into powerful, auditable workflows.

## 1. Topic and Purpose

A shell is a program that reads commands and starts other programs. Bash, the Bourne Again SHell, is the default on many Linux distributions. A command consists of a program name, options called flags, and arguments. Flags beginning with two dashes are usually long options; single-dash flags are usually short options. A pipe, written `|`, sends the standard output of one command to the standard input of the next.

This cheat sheet collects the commands used most often during cybersecurity labs: navigation, inspection, search, text processing, file manipulation, permissions, processes, and archives. It explains each command and its important flags. Dedicated sheets cover [[File-Permissions-Cheat-Sheet]], [[User-and-Group-Cheat-Sheet]], [[Process-Management-Cheat-Sheet]], [[Linux-Logs-Cheat-Sheet]], and [[Bash-Scripting-Cheat-Sheet]] in more depth.

The purpose is to make the learner comfortable in a terminal before introducing security tools. Most security tooling on Linux is driven from the shell, and reading command output is a core skill.

> [!note]+ Version note
>
> Output formatting varies between distributions and coreutils versions. Flags shown here are common; verify with `--help` or the local man page on your lab system.

## 2. Prerequisites

- A Linux lab host or virtual machine.
- A terminal emulator and a user account.
- Basic idea of a file path, including `.` for the current directory and `..` for the parent.
- Willingness to read `--help` output. The help text is authoritative for the installed version.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `pwd` | Print the working directory | `pwd` |
| `ls` | List directory contents | `ls -la` |
| `cd` | Change directory | `cd /var/log` |
| `cat` | Print file contents | `cat file.txt` |
| `less` | Page through a file | `less file.txt` |
| `head`, `tail` | Print first or last lines | `tail -n 20 file.txt` |
| `grep` | Search text with patterns | `grep -n "error" file.txt` |
| `find` | Search the filesystem | `find /etc -name "*.conf"` |
| `wc` | Count lines, words, bytes | `wc -l file.txt` |
| `sort`, `uniq` | Sort lines and remove duplicates | `sort file.txt | uniq -c` |
| `awk` | Process fields in text | `awk '{print $1}' file.txt` |
| `sed` | Stream edit text | `sed 's/old/new/g' file.txt` |
| `cp`, `mv`, `rm` | Copy, move, remove | `cp -r src dst` |
| `tar` | Create or extract archives | `tar -czf out.tgz dir/` |
| `chmod`, `chown` | Change permissions and ownership | `chmod 640 file.txt` |
| `ps`, `kill` | Inspect and control processes | `ps aux` |
| `df`, `du` | Disk space usage | `df -h` |

## 4. Syntax and Parameters

### Navigation and listing

`pwd` prints the current directory. `cd` changes it; `cd -` returns to the previous directory. `ls` lists entries. `-l` uses a long format with permissions, owner, size, and date. `-a` includes hidden files whose names begin with a dot. `-h` prints human-readable sizes. `-R` recurses into subdirectories.

```bash
pwd
cd /etc
ls -lah
```

### Reading files

`cat` concatenates and prints files. `less` pages through output and supports search with `/pattern` and quit with `q`. `head -n N` prints the first N lines; `tail -n N` prints the last N lines. `tail -f` follows a file as it grows, which is useful for watching logs in a lab.

```bash
head -n 10 /etc/passwd
tail -f /var/log/syslog
```

The second command may require elevated privileges depending on log file permissions.

### Searching with grep

`grep` prints lines that match a pattern. `-i` ignores case. `-n` adds line numbers. `-v` inverts the match. `-r` searches recursively. `-E` enables extended regular expressions. `-c` counts matching lines. `-w` matches whole words.

```bash
grep -in "failed" /var/log/auth.log
grep -rE "TODO|FIXME" ./src/
```

### Finding files

`find` walks a directory tree. `-name` matches a filename pattern. `-type f` selects regular files; `-type d` selects directories. `-mtime -7` finds files modified in the last seven days. `-size +10M` finds files larger than ten megabytes. `-exec command {} +` runs a command on the matches.

```bash
find /etc -type f -name "*.conf"
find /var/log -type f -mtime -7
```

`locate` is a faster alternative that searches a prebuilt database, but the database may be stale.

### Text processing

`wc -l` counts lines. `sort` orders lines; `-n` sorts numerically and `-u` removes duplicates. `uniq -c` counts repeated adjacent lines, so it is usually paired with `sort`. `awk` processes line by line and separates fields into `$1`, `$2`, and so on. `sed` edits a stream; `s/old/new/g` substitutes globally on each line.

```bash
sort access.log | uniq -c | sort -nr | head -n 10
awk '{print $1, $7}' access.log
sed 's/DEBUG/INFO/g' app.log
```

The first pipeline finds the ten most frequent lines in a synthetic access log.

### Copy, move, and remove

`cp` copies files; `-r` copies directories recursively and `-v` prints each action. `mv` moves or renames. `rm` removes files; `-r` removes directories and `-i` asks for confirmation. `rm -rf` is destructive and must be used only in a lab with a verified path.

```bash
cp -v notes.txt notes.bak
mv labdir old-labdir
rm -i scratch.txt
```

### Archives

`tar` bundles files. `-c` creates, `-x` extracts, `-z` uses gzip, `-f` names the archive, and `-v` lists files. `tar -tzf archive.tgz` lists contents without extracting.

```bash
tar -czf lab-notes.tgz lab-notes/
tar -tzf lab-notes.tgz
```

### Command machinery

`which command` shows the executable path. `type command` reports whether it is a builtin or an external program. `man command` opens the manual. `command --help` prints a short summary. `history` lists previous commands. `echo $PATH` prints the executable search path.

```bash
which grep
man grep
echo "$PATH"
```

## 5. Practical Examples

### Example 1 — Summarize a synthetic log

```bash
cat lab.log | grep -i "denied" | wc -l
```

Purpose: count denied events. Explanation: `cat` emits the file, `grep` filters lines, and `wc -l` counts them. The same result can be written `grep -ic "denied" lab.log`.

### Example 2 — Find configuration files changed recently

```bash
find /etc -type f -mtime -7 -name "*.conf" -print
```

Purpose: locate recently modified configuration files in a lab. `-print` is the default action and is written explicitly for clarity.

### Example 3 — Extract the first field of each line

```bash
awk '{print $1}' /etc/hosts
```

`awk` splits each line on whitespace. `$1` is the first field. In `/etc/hosts`, that is usually the IP address.

### Example 4 — Check disk space

```bash
df -h
du -sh /var/log
```

`df` reports filesystem usage; `-h` uses human-readable units. `du` estimates directory usage; `-s` summarizes and `-h` uses readable units.

### Example 5 — Safe backup before editing

```bash
cp -p lab.conf lab.conf.bak
```

`-p` preserves mode, ownership, and timestamps. This gives a recovery point before an experiment.

## 6. Output Format

Illustrative `ls -l` line:

```text
-rw-r----- 1 labuser labgroup 1240 Nov 27 10:00 lab.conf
```

The first field encodes file type and permissions, explained in [[File-Permissions-Cheat-Sheet]]. The next fields are link count, owner, group, size, date, and name.

Illustrative pipeline output:

```text
  7 192.168.56.10
  3 192.168.56.11
```

This comes from a `sort | uniq -c` pipeline where the first column is a count and the second is an extracted address. All values are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `command not found` | Program not installed or not in `PATH` | Check `echo $PATH` and install the package in the lab |
| `Permission denied` | Insufficient rights | Use an authorized account or check file permissions |
| `No such file or directory` | Wrong path or spelling | Use `pwd` and `ls` to confirm the location |
| `grep: invalid option` | Pattern begins with a dash | Use `grep -- pattern` |
| `find: paths must precede expression` | Operator placed before a path | Put the starting path first |
| Empty pipeline output | Filter too narrow | Remove filters one at a time |
| `rm: cannot remove ... Is a directory` | Missing `-r` | Confirm the path and use `-r` only in the lab |
| Broken pipe message | Downstream command exited early | Usually harmless; check the last command |

## 8. Troubleshooting

1. Confirm the current directory with `pwd`.
2. Confirm the file exists with `ls -l`.
3. Read the tool's `--help` text for the exact flag name.
4. Test a pipeline one stage at a time.
5. Use `echo` to inspect variable values before running a script.
6. Add `-v` to copy commands to see what happened.
7. Keep a backup copy before changing configuration.
8. Record the command and output in the lab notebook.

## 9. Security Considerations

- `rm -rf` and wide `find -delete` operations can destroy data. Verify paths before running them.
- Command history can contain sensitive arguments. Do not paste real tokens into a shell.
- `grep` and `find` on system directories can be noisy and slow. Narrow the scope.
- Output from log files is untrusted data. Do not evaluate it as shell code.
- Be careful with wildcards; `*` expands before the command runs.
- Use synthetic data from RFC 5737 ranges in examples.
- Prefer read-only commands until the lab task requires change.

## 10. Related Notes

- [[File-Permissions-Cheat-Sheet]] — the first column of `ls -l`.
- [[User-and-Group-Cheat-Sheet]] — owners and groups.
- [[Process-Management-Cheat-Sheet]] — `ps` and `kill`.
- [[Bash-Scripting-Cheat-Sheet]] — combining commands into scripts.
- [[Linux-Logs-Cheat-Sheet]] — log inspection workflows.

## 11. Command Composition

The real power of the shell comes from composition. A pipeline passes standard output from one command to standard input of the next. Standard error passes separately and can be merged with `2>&1` when needed. Redirection with `>` writes output to a file and replaces its contents; `>>` appends. Input redirection with `<` reads from a file.

```bash
grep -i "denied" lab.log > denied.txt 2> errors.txt
wc -l < denied.txt
```

Globbing expands patterns before a command runs. `*.log` matches filenames ending in `.log`; `?` matches one character; `[abc]` matches one character from a set. If no file matches, many shells pass the literal pattern to the command, which can produce a confusing error.

Quoting controls expansion. Double quotes allow variable expansion but preserve spaces as part of one argument. Single quotes prevent all expansion. Backslash escapes a single character. A command in `$(...)` is evaluated before the outer command runs.

```bash
echo "Today is $(date +%F)"
echo 'Literal $(date +%F)'
```

Each command returns an exit status. `0` means success; a nonzero value indicates failure. `&&` runs the next command only on success, and `||` runs it only on failure. These operators are useful for guarded actions.

```bash
grep -q "denied" lab.log && echo "Found" || echo "Absent"
```

Some commands are shell builtins rather than external programs. `cd`, `echo`, `export`, and `test` are builtins in Bash. `type command` reports which kind it is. Builtins run inside the shell process, so changes such as `cd` affect the current session. External programs run as child processes and cannot change the parent's environment.

## References

- [Linux man-pages project index](https://man7.org/linux/man-pages/) — Michael Kerrisk. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) — Free Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27.
- [Python `ipaddress` documentation](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
