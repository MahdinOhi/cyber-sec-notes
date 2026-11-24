---
title: Finding Files and Reading Metadata - find, locate, file, stat
aliases:
  - find command
  - locate command
  - file command
  - stat command
tags:
  - linux
  - command-reference
  - filesystem
  - search
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Finding Files and Reading Metadata: find, locate, file, stat

> [!info]+ Key idea
>
> `find` walks the filesystem live and filters by many attributes, `locate` answers from a prebuilt index, `file` identifies a file's content type, and `stat` reports the kernel's metadata for one file. Use `find` for accuracy, `locate` for speed.

A filesystem stores two different kinds of information about a file. The data is the content you read with a text editor or a program. The metadata is information about that content: its name, size, owner, permissions, timestamps, and where its data blocks live. An inode (index node) is the on-disk structure that holds most of this metadata; the filename is just a human-readable label that points to an inode.

These four tools answer different questions. `find` asks "which files match these conditions right now?". `locate` asks "which paths in the last indexed snapshot contain this text?". `file` asks "what kind of data is actually inside this file?". `stat` asks "what exactly does the kernel know about this one object?". Understanding the difference prevents the common mistake of trusting `locate` for a file created a minute ago.

```mermaid
flowchart TD
    Q{"What do you need?"} -->|"Search by name, size, time, owner"| F["find - live tree walk"]
    Q -->|"Fast name guess from an index"| L["locate - indexed database"]
    Q -->|"Identify content type"| FI["file - magic and content inspection"]
    Q -->|"Exact metadata of one object"| S["stat - syscall result"]
```

The diagram emphasizes that these are complementary, not competing. In an investigation you might use `locate` to form a hypothesis, `find` to confirm it on the live tree, `file` to identify the content, and `stat` to record timestamps as evidence.

---

## find

Purpose. `find` searches a directory tree in real time, applying tests to each entry and performing actions on matches. It can filter by name, type, size, age, owner, permissions, and many other properties, then print, copy, delete, or execute something on each result. It is the most powerful and most dangerous of the four tools because it can act on everything it finds.

Syntax.

```text
find [STARTING-POINT...] [EXPRESSION]
```

The expression is made of tests (conditions), operators (`-and`, `-or`, `-not`), and actions (`-print`, `-delete`, `-exec`). If no expression is given, the default action is `-print`. If no starting point is given, the current directory is used.

Important options and tests.

- `-name PATTERN`: match the filename using shell-style wildcards. The pattern should be quoted so the shell does not expand it. `-iname` is the case-insensitive version.
- `-type X`: match by type, where `f` is a regular file, `d` a directory, `l` a symbolic link, `p` a named pipe, `s` a socket, `b` a block device, and `c` a character device.
- `-path PATTERN` / `-ipath`: match the entire path rather than just the final name. Useful for excluding whole directories.
- `-size N`: match by size. Suffixes are `c` for bytes, `k` for kibibytes, `M` for mebibytes, and `G` for gibibytes. A plain number means blocks of 512 bytes. A leading `+` means greater than and `-` means less than.
- `-mtime N`: modified N days ago (rounded down in 24-hour periods). `+N` means more than N days old, `-N` means less than N days. `-mmin N` uses minutes. `-atime` is access time and `-ctime` is status-change time.
- `-user NAME` / `-uid N`: match by owner name or numeric user identifier. `-group` and `-gid` do the same for groups.
- `-perm MODE`: match permissions. `-perm 644` means exactly that mode, `-perm -4000` means the set-user-ID bit is set, and `-perm /111` means any execute bit is set (GNU syntax).
- `-empty`: match files or directories that are empty.
- `-newer FILE`: match entries modified more recently than FILE. Very useful for "what changed since my baseline?".
- `-maxdepth N` / `-mindepth N`: limit or offset how deep the walk goes. Place them early in the expression because they are global options.
- `-print`: write the matched path followed by a newline. `-print0` writes a null byte instead, which is the safe form for filenames containing spaces or newlines.
- `-delete`: delete matches. This deletes depth-first and refuses to delete a non-empty directory unless it is empty afterwards. It is destructive and should be avoided until you have reviewed the matches with `-print`.
- `-exec COMMAND {} +` or `-exec COMMAND {} \;`: run a command on each match. `{}` is replaced by the path. The `+` form batches many paths into one command and is more efficient. The `\;` form runs once per match and must be escaped so the shell does not consume the semicolon.
- `-ok COMMAND {} \;`: like `-exec` but asks for confirmation first.
- `-prune`: stop descending into the current directory. Commonly combined with `-path` to skip directories such as `.git` or a mounted backup.
- `-L`: follow symbolic links. By default `find` does not follow them, which avoids loops and surprises.

Arguments. One or more starting directories. Multiple starting points are searched in order.

Privileges. `find` can only descend into directories you have search permission on; unreadable ones produce errors on standard error but do not stop the rest of the walk. Tests that inspect ownership or permissions work on metadata you can normally read. Deleting requires write permission on the containing directory. Using `sudo find` lets it traverse the whole tree, which is how system-wide searches are done.

Expected output (illustrative). A search for recently changed config files might produce:

```text
/etc/ssh/sshd_config
/etc/apache2/sites-enabled/000-default.conf
```

With `-ls` or `-printf` (GNU only) the output is much richer, showing inode, permissions, owner, size, and time in one line per match.

Practical examples.

```bash
find . -name '*.log' -type f -print
find /etc -type f -mtime -7 -print
find /home -user student -size +10M -print
find . -type f -perm /111 -print
find . -path './.git' -prune -o -name '*.txt' -print
find . -type f -name '*.tmp' -exec rm -i {} \;
find /var/log -type f -newer /tmp/baseline.txt -print0 | xargs -0 ls -l
```

Read the prune example carefully. `-path './.git' -prune -o -name '*.txt' -print` means: if the path is the `.git` directory, stop descending; otherwise, if the name ends in `.txt`, print it. The `-o` is a logical OR, and the pruning trick works because the first branch succeeds for `.git` and never reaches the print branch.

The `-exec rm -i` form asks before each deletion, which is the safe pattern in a lab. The `-print0` plus `xargs -0` pattern is the correct way to hand arbitrary filenames to another command without breaking on spaces.

Common errors.

- Forgetting to quote `*.log`: the shell expands it first, so `find` receives a list of filenames from the current directory rather than the pattern you intended.
- `find: paths must precede expression`: an option was placed after a test in a way the parser rejects. Put global options such as `-maxdepth` and `-L` before the path or expression.
- Using `\;` without escaping in some contexts: the semicolon then terminates the shell command and `-exec` is incomplete.
- `find: ‘./dir’: Permission denied`: expected when scanning directories owned by others. Redirect standard error to a file to keep results clean while recording what was skipped.
- Running `-delete` before previewing: this is the single most dangerous mistake. Always run the identical command with `-print` first and inspect the list.
- Expecting `-printf` on BusyBox or BSD: it is a GNU extension and will be reported as an unknown predicate.

Security implications. `find` is a double-edged tool. Attackers use it after gaining access to locate configuration files, private keys, world-writable directories, and set-user-ID binaries that might help them escalate privileges. Defenders use the same tests to audit for exactly those conditions, for example `find / -perm -4000 -type f -print` to inventory set-user-ID programs, or `find / -perm -0002 -type d -print` to find world-writable directories. `-newer` and `-mtime` support incident response by identifying files changed around the time of a suspected compromise. The `-exec` action can run arbitrary commands, so never build a `find` expression from untrusted input. Remember that search results are evidence: record timestamps before modifying anything.

Verification. Preview every destructive expression with `-print` first. After a delete, rerun the same tests with `-print` and expect no output. Cross-check a specific match with `stat` for its timestamps and `file` for its content type. On GNU systems `find --version` confirms the implementation.

Related commands. `locate` performs a faster but stale name search. `stat` inspects one match in detail. `file` identifies content. `xargs` builds command lines from `find` output. `grep` filters text inside the matched files. `findmnt` and `lsblk` help understand mounted trees you may want to exclude with `-prune`.

Implementation differences. GNU findutils supports `-printf`, `-delete`, `-perm /MODE`, `-regextype`, and `-printf` format directives. BSD find (FreeBSD, macOS) supports `-E` for extended regular expressions, `-depth` semantics that differ subtly, and lacks `-printf` and the slash form of `-perm`; it uses `-perm +MODE` historically, though that form is deprecated even there. BusyBox `find` implements the common predicates (`-name`, `-type`, `-size`, `-mtime`, `-user`, `-perm`, `-exec`, `-print0`) but omits many GNU extensions and may not support `-delete` depending on build options.

---

## locate

Purpose. `locate` searches a database of filenames that was built in advance, so it is extremely fast. It does not inspect the live filesystem. The database is normally maintained by a background service and refreshed periodically, which means results can be missing newly created files or include recently deleted ones.

Syntax.

```text
locate [OPTION]... PATTERN...
```

Important options.

- `-i`: ignore case when matching.
- `-c`: print only the number of matches instead of the paths.
- `-l N` / `--limit=N`: limit the number of results.
- `-r REGEX` / `--regex`: treat the pattern as a regular expression instead of a glob.
- `-w` / `--wholename`: match against the whole path, which is the default on GNU locate.
- `-b` / `--basename`: match only against the final component of the path.
- `-e` / `--existing`: check that each matched path still exists before printing it. This trades some speed for accuracy.
- `-0` / `--null`: separate results with a null byte instead of a newline, for safe scripting.
- `-d PATH` / `--database=PATH`: use an alternative database file.

Arguments. One or more patterns. When multiple patterns are given, a path matches if it matches any of them. Shell wildcards in the pattern are interpreted by `locate` itself, so quote them to prevent the shell from expanding them first.

Privileges. Reading the database is allowed for all users, but the database is usually readable only in a way that hides files the current user cannot access; implementations vary, and some simply list everything. Updating the database requires root, normally through `updatedb`.

Expected output (illustrative). A search for a configuration file might produce one path per line:

```text
/etc/ssh/sshd_config
/usr/share/doc/openssh-client/examples/sshd_config
```

Practical examples.

```bash
locate sshd_config
locate -i 'readme'
locate -c '*.conf'
locate -e -n 20 'backup'
sudo updatedb && locate recently_created_file
```

The last command is the fix for a "file not found" result: refresh the index and search again. On distributions where the index updates daily, a file created minutes ago will not appear until the next run.

Common errors.

- `locate: can not stat () '/var/lib/mlocate/mlocate.db': No such file or directory`: the index has never been built. Run `sudo updatedb` if the tool is installed.
- No result for a file you know exists: the database is stale. Rebuild it or use `find`.
- Results for a file you just deleted: the database still contains the old entry. Add `-e` to filter by existence.
- Unexpected matches in wildcards: quote the pattern so `locate` receives the wildcard, not the shell's expanded list.

Security implications. The database can reveal the names of sensitive files anywhere on the system, including paths outside a user's normal access. This is an information-disclosure consideration on multi-user machines, and it is why some implementations restrict database readability. Attackers who gain a foothold use `locate` for rapid discovery, but because it is stale defenders should not treat it as authoritative evidence. Note also that the database itself is a file an attacker may try to read or tamper with, so its permissions matter.

Verification. Confirm any `locate` hit with `find / -name 'exactname'` or with `stat /full/path`, which checks the live filesystem. Use `locate -e` as a quick existence filter. Check when the database was last built by looking at its modification time with `stat`.

Related commands. `find` is the accurate live alternative. `updatedb` rebuilds the index on systems using mlocate or plocate. `which` and `command -v` locate executables on `PATH`. `whereis` finds binaries, sources, and manual pages.

Implementation differences. Traditional `locate` used the `slocate`/`mlocate` database at `/var/lib/mlocate/mlocate.db`; many modern distributions use `plocate`, which is much faster and supports most of the same options. GNU findutils also shipped a `locate` in the past. BusyBox has no `locate` by default. BSD systems have a `locate` implementation with a different database location and a smaller option set, typically offering `-i`, `-c`, and regular-expression matching but not GNU's `--null` or `--database` forms.

---

## file

Purpose. `file` identifies the type of data in a file by examining its content rather than trusting its name or extension. It reads the first bytes and compares them against a database of "magic" signatures, then applies additional tests for text encodings and other formats. This matters because a file named `photo.jpg` may actually be an executable, and a filename gives no guarantee about content.

Syntax.

```text
file [OPTION]... [FILE]...
```

Important options.

- `-b` / `--brief`: do not prefix each result line with the filename. Useful when processing a single file or when reading from standard input.
- `-i` / `--mime`: output a MIME type string such as `text/plain; charset=utf-8` instead of a human description. Useful for web and script integration.
- `-f FILE` / `--files-from=FILE`: read the list of filenames from FILE instead of the command line. Use `-f -` to read the list from standard input.
- `-z` / `--uncompress`: try to look inside compressed files such as gzip archives.
- `-L` / `--dereference`: follow symbolic links. By default `file` reports on the link itself.
- `-s` / `--special-files`: read block and character devices instead of reporting that they are special files. This can be slow or blocking on some devices.
- `-k` / `--keep-going`: do not stop after the first matching magic entry, so more specific matches can be reported.
- `--mime-type`: like `--mime` but omit the charset part.

Arguments. One or more filenames. A filename of `-` makes `file` read from standard input.

Privileges. No special privileges for ordinary files. Reading some devices or protected files may require elevated rights, and `-s` on a device can have side effects or hang.

Expected output (illustrative). Descriptions vary slightly by version and database, so treat these as examples of shape rather than exact text:

```text
notes.txt: ASCII text
image.png: PNG image data, 800 x 600, 8-bit/color RGB, non-interlaced
program:   ELF 64-bit LSB pie executable, x86-64, dynamically linked
archive.gz: gzip compressed data
```

Practical examples.

```bash
file /etc/passwd
file -i suspicious.dat
file -z backup.tar.gz
file -f - <<< '/bin/ls'
find /tmp -type f -print0 | xargs -0 file
```

The last pipeline is a common triage step: inventory every regular file in a directory and classify its content in one pass. The `-i` form is what a script would use when it needs a machine-readable type.

Common errors.

- `file: cannot open 'x' (No such file or directory)`: the path is wrong or unreadable. Check with `ls -l`.
- A surprising result such as "ASCII text" for a file you expected to be binary: the file may actually be plain text, or it may be a script. Inspect it with `head` and `xxd`.
- Depending on the extension: `file` deliberately ignores extensions. Trust its content-based answer.
- Very large or special files taking a long time: use `-k` sparingly and avoid `-s` on devices unless you know the device is safe to read.

Security implications. `file` is a standard triage tool in malware analysis and forensics because it quickly reveals mislabeled executables, scripts hidden behind document extensions, and archive types. Attackers can evade naive classification by crafting headers or padding files, so `file` is a hint, not proof; confirm with hex inspection and, for executables, with tools such as `readelf` or `strings`. Reading untrusted files with tools that parse deeply can itself be risky, though `file` only samples the header and is relatively safe. Classifying every file in a writable directory can reveal dropped payloads during incident response.

Verification. Compare with `stat` for size and type metadata, and inspect the first bytes with `xxd -l 64 filename` or `od -An -tx1 -N16 filename`. For executables, confirm with `readelf -h`. On GNU systems `file --version` reports the version and magic database path can be shown with `file --debug`.

Related commands. `stat` shows metadata for one file. `xxd` and `od` display raw bytes. `strings` extracts printable text. `identify` (ImageMagick) specialises in images. `binwalk` inspects firmware and embedded file systems.

Implementation differences. The reference implementation is the `file` command from the `file` project using libmagic, available on GNU/Linux, BSD, and macOS. BusyBox ships a much smaller `file` that supports `-b`, `-i`, and `-z` in many builds but lacks `--mime-type`, `--keep-going`, and `--files-from`. The exact descriptive text differs between versions and magic database updates, so never match on the full string in a script; prefer `-i` output.

---

## stat

Purpose. `stat` displays detailed metadata for a file or filesystem by calling the `stat` system call and formatting the result. Where `ls -l` gives a practical summary, `stat` exposes the raw fields: inode number, exact permissions in octal, link count, all three timestamps with nanosecond precision, block allocation, and device identifiers. It can also report filesystem-wide information with `-f`.

Syntax.

```text
stat [OPTION]... FILE...
```

Important options.

- `-c FORMAT` / `--format=FORMAT` (GNU): print using a custom format string. Common directives are `%n` (name), `%s` (size), `%a` (permissions in octal), `%A` (permissions symbolic), `%U` (owner name), `%u` (owner id), `%G` (group name), `%g` (group id), `%i` (inode), `%h` (hard link count), `%y` (human-readable modification time), `%Y` (modification time as seconds since the epoch), `%x` (access time), and `%w` (birth time, if available).
- `-f` / `--file-system`: report about the filesystem containing FILE rather than the file itself, including type, block size, total blocks, and free blocks.
- `-L` / `--dereference`: follow a symbolic link and report about its target instead of the link.
- `-t` / `--terse`: print the output on a single line, which is convenient for parsing.
- `--printf=FORMAT`: like `-c` but interprets backslash escapes and does not automatically append a newline.

Arguments. One or more paths. With several paths, each gets its own output block.

Privileges. Reading metadata requires search permission on the parent directories but not read permission on the file itself. This means you can often `stat` a file you cannot open. Birth time may be unavailable depending on the filesystem and kernel.

Expected output (illustrative). A GNU `stat` on one file looks like this:

```text
  File: notes.txt
  Size: 220           Blocks: 8          IO Block: 4096   regular file
Device: 801h/2049d     Inode: 263184      Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/student)  Gid: ( 1000/student)
Access: 2026-11-25 09:11:02.000000000 +0000
Modify: 2026-11-25 09:10:47.000000000 +0000
Change: 2026-11-25 09:10:47.000000000 +0000
 Birth: 2026-11-24 18:02:10.000000000 +0000
```

The three timestamps are easy to confuse. Access time is when the content was last read. Modify time is when the content was last changed. Change time is when the metadata (permissions, owner, link count) was last changed, and it cannot be set by a user. Birth time is when the inode was created, if the filesystem records it.

Practical examples.

```bash
stat notes.txt
stat -c '%n %a %U %s bytes' /etc/passwd
stat -f /
stat -L link_to_file
stat -c '%Y' /var/log/syslog
```

The last example returns the modification time as an integer, which is ideal for comparisons in scripts. The `-f /` form shows total and free blocks on the root filesystem, useful when you need more detail than `df` provides.

Common errors.

- `stat: cannot statx 'x': No such file or directory`: the path does not exist or a parent directory is not searchable.
- Confusing modify and change times after `chmod`: changing permissions updates change time but not modify time.
- Expecting a birth time on filesystems or kernels that do not store it: the field shows a dash or is omitted.
- Using GNU `-c` directives on BSD: the format specifiers are entirely different, so the command fails or prints nonsense.

Security implications. `stat` is central to forensic timelines because modification, access, change, and birth times help reconstruct what happened and when. An attacker may use tools that alter access and modification times (timestomping) to hide activity, but change time usually betrays the manipulation because it cannot be set directly through normal interfaces. Defenders should compare all timestamps and treat inconsistencies as suspicious. `stat` also reveals set-user-ID and set-group-ID bits in the octal mode, helping audit privilege-escalation risks.

Verification. Cross-check size and timestamps against `ls -l --full-time` and `ls -lu` (access time) or `ls -lc` (change time). For inode numbers, compare with `ls -i`. On GNU systems `stat --version` identifies the implementation.

Related commands. `ls -l` gives a summary of the same metadata. `touch` changes access and modification times. `chmod` and `chown` change the fields reflected in change time. `df` and `du` report filesystem and directory usage. `debugfs` and `xfs_db` inspect filesystem structures directly.

Implementation differences. GNU `stat` uses `-c`/`--format` with percent directives as shown above. BSD `stat` (FreeBSD, macOS) uses `-f FORMAT` with different specifiers such as `%N` for name, `%z` for size, `%p` for mode, `%Su` for owner, `%Sm` for modification time, and `%i` for inode; the GNU `-c` form is not available. BusyBox `stat` supports `-c` with a subset of GNU directives and `-f` for filesystem information, but not `--printf`. Because of these differences, portable scripts avoid custom formats or detect the implementation first.

---

## Cross-cutting notes for this group

Choosing the right tool. Use `locate` for a quick guess when you do not need guaranteed freshness, then confirm with `find` or `stat`. Use `find` when you need live, attribute-rich results, and always preview destructive actions with `-print`. Use `file` when a name or extension is untrustworthy. Use `stat` when you need precise metadata or a machine-readable timestamp.

Safe scripting. Prefer `find -print0` piped into `xargs -0` so that spaces and newlines in filenames cannot split arguments. Quote every pattern passed to `find` and `locate`. Never build a command string from filenames without null delimiters.

Authorized-lab framing. All examples above are read-only or use `-i` confirmation and are safe in a personal VM. Any exercise that searches the whole filesystem or changes timestamps should be done in a snapshot-protected lab. Do not run file-discovery sweeps against systems you do not own or administer.

## Related commands

- [[Navigation-pwd-ls-cd]] for the directory context these searches start from.
- [[Text-Processing-grep-sed-awk]] for searching inside the files you find.
- [[File-Creation-touch-mkdir-cp-mv-rm-ln]] for creating and removing files, including the timestamp effects of `touch`.
- [[Permission-Commands]] for interpreting and changing the modes reported by `stat`.

## References

- [GNU Findutils Manual: find](https://www.gnu.org/software/findutils/manual/html_node/find_html/) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Findutils Manual: locate](https://www.gnu.org/software/findutils/manual/html_node/find_html/locate.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [Linux man-pages: stat(2)](https://man7.org/linux/man-pages/man2/stat.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: stat invocation](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [file(1) manual page](https://man7.org/linux/man-pages/man1/file.1.html) — Linux man-pages project / file project, current. Accessed 2026-11-25.
- [FreeBSD manual: stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1) — FreeBSD Project, current. Accessed 2026-11-25.
- [POSIX specification: find](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/find.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [NIST Guide to Integrating Forensic Techniques into Incident Response, SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST, 2006. Accessed 2026-11-25.
