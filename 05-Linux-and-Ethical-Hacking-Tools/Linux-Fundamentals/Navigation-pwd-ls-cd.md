---
title: Navigation Commands - pwd, ls, cd
aliases:
  - pwd command
  - ls command
  - cd command
  - Linux navigation commands
tags:
  - linux
  - command-reference
  - shell
  - navigation
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Navigation Commands: pwd, ls, cd

> [!info]+ Key idea
>
> `pwd` reports where you are in the filesystem, `ls` lists what is around you, and `cd` moves you somewhere else. Together they form the basic loop of every shell session: find your location, inspect it, then move.

Navigation is the first thing you do in a terminal and the last thing you verify before running a command that changes files. A directory (also called a folder) is a container that holds files and other directories. The filesystem is arranged as a single tree with one root directory written as `/`. Every file has a path, which is the sequence of directory names that leads to it.

A path can be absolute or relative. An absolute path starts at the root and works from anywhere, for example `/home/student/labs`. A relative path is interpreted from your current directory, for example `labs/notes.txt`. Two special entries exist in every directory: `.` means the directory itself, and `..` means its parent (the directory one level above). A tilde `~` is expanded by the shell to your home directory, and a single `-` used with `cd` means the previous directory.

`cd` is a shell builtin (a command implemented inside the shell process itself, not a separate program), while `pwd` and `ls` exist both as builtins and as external programs in most shells. This distinction matters for options and for scripts.

```mermaid
flowchart TD
    A["Start in a directory"] --> B["pwd shows current path"]
    B --> C["ls lists entries here"]
    C --> D{"Need to move?"}
    D -->|"Yes"| E["cd to a new path"]
    E --> B
    D -->|"No"| F["Run the real task"]
```

The diagram shows the mental loop: establish location, inspect contents, move if needed, then act. Skipping the first two steps is a common cause of running a command in the wrong directory.

---

## pwd

Purpose. `pwd` stands for "print working directory". It writes the full absolute path of your current directory to standard output. It exists because a shell prompt is often shortened (for example it may show only `~` or the last directory name), so you cannot always tell where you really are from the prompt alone. In cybersecurity work this is a safety check: before deleting, copying, or overwriting anything, you confirm the location.

Syntax.

```text
pwd [OPTION]
```

Important options.

- `-L` (logical): print the value of the `PWD` environment variable if it names the current directory. This is the default and preserves symbolic links in the displayed path. A symbolic link (often called a symlink) is a special file that points to another path.
- `-P` (physical): print the real path with all symbolic links resolved. Use this when you need the true location on disk.
- `--help`: display built-in help and exit (GNU external version).
- `--version`: display version information and exit (GNU external version).

Arguments. `pwd` takes no file arguments. Any extra operand is an error in the GNU version.

Privileges. No special privileges. Every user can run `pwd`.

Expected output (illustrative). After moving into a lab directory, the output is a single line:

```text
/home/student/labs/navigation
```

If the current directory is reached through a symlink, `pwd -L` may show the symlink path while `pwd -P` shows the resolved target. No other text is printed on success.

Practical examples.

```bash
pwd                 # Show the logical current directory
pwd -P              # Resolve symlinks and show the physical path
echo "$PWD"         # The shell maintains the same value in an environment variable
```

The first command is the one you will use constantly. The second is useful when a path contains symlinks and you need to know the real location, for example when writing service configuration that must not depend on a link. The third reads the shell variable directly and is how scripts usually obtain the location without starting a new process.

Common errors.

- `pwd: error retrieving current directory: getcwd: cannot access parent directories`: this happens when the directory you are in was deleted by another process, or when you lack search permission on a parent directory. Move out with `cd /` and then rebuild the path.
- Confusion between logical and physical paths: if `pwd` shows a path that does not match what `ls` shows on another terminal, one session is using a symlink path and the other is not. Compare `pwd` with `pwd -P`.
- In a script, relying on `pwd` when the script was started from a different directory. Use absolute paths or resolve the script's own location explicitly.

Security implications. `pwd` itself does not change anything and has no attack surface worth noting. Its security value is as a verification step: showing the current directory before a destructive command prevents accidental deletion or modification in the wrong location. In forensics, the working directory can also be evidence of where a process was launched.

Verification. Run `pwd` and compare it with the directory part of a known file you can see with `ls`. On Linux you can cross-check with `readlink /proc/self/cwd`, which reports the kernel's view of the current working directory. On macOS and BSD, `pwd -P` is the portable way to resolve links.

Related commands. `cd` changes the directory that `pwd` reports. `ls` lists the contents of the reported directory. `dirname` and `basename` split a path into its directory and final component. `realpath` resolves a path to its canonical absolute form.

---

## ls

Purpose. `ls` lists directory contents. It answers "what files and folders are here?" and, with options, shows their permissions, ownership, size, and timestamps. It is one of the most frequently used commands and also one of the most option-rich. The name comes from "list".

Syntax.

```text
ls [OPTION]... [FILE]...
```

With no arguments, `ls` lists the current directory. With one or more path arguments, it lists each named file or the contents of each named directory.

Important options.

- `-l`: long format. One entry per line with file type and permission string, link count, owner, group, size in bytes, modification time, and name. This is the form you will read most often.
- `-a`: include entries whose names begin with a dot. These hidden files are not shown by default. `-A` is similar but omits the special `.` and `..` entries.
- `-h`: with `-l`, print sizes in human-readable form using powers of 1024, for example `4.0K` or `12M`.
- `-R`: recurse into subdirectories and list their contents too.
- `-t`: sort by modification time, newest first. Combine with `-l`.
- `-r`: reverse the sort order. `-ltr` is a very common combination that shows the oldest entries first.
- `-S`: sort by file size, largest first.
- `-d`: list the directory itself instead of its contents. Essential when you want the permissions of a directory rather than a listing of what is inside it.
- `-i`: print each file's inode number (the internal identifier the filesystem uses for a file). Useful when studying hard links.
- `-F`: append a marker to entries: `/` for a directory, `*` for an executable, `@` for a symbolic link, `|` for a named pipe.
- `--color=auto`: colour output when writing to a terminal. GNU `ls` uses this; many distributions alias `ls` to `ls --color=auto`. BSD `ls` uses `-G` for the same effect.
- `--group-directories-first`: GNU-only option that lists directories before files.
- `--time=WORD`: GNU option to choose which timestamp is shown, for example `--time=atime` for access time or `--time=ctime` for status-change time.
- `--full-time`: GNU option to print the complete timestamp instead of the shortened form.

Arguments. Any number of files or directories. Multiple arguments are listed in groups with a blank line and a header such as `/path:`. A pattern containing wildcards is expanded by the shell before `ls` sees it, so `ls *.txt` passes a list of matching filenames to the command.

Privileges. Reading a directory listing requires read permission on that directory, and seeing the names requires execute (search) permission on its parents. You can always list a directory you own. `ls -l` shows more metadata but does not bypass permission checks; unreadable files are still listed by name if the directory itself is readable.

Expected output (illustrative). A long listing of a small directory might look like this:

```text
total 12
drwxr-xr-x 2 student student 4096 Nov 25 09:10 docs
-rw-r--r-- 1 student student  220 Nov 25 09:11 notes.txt
lrwxrwxrwx 1 student student   11 Nov 25 09:12 link -> notes.txt
```

Reading the first column: the leading `d` means directory, `-` means a regular file, and `l` means a symbolic link. The next nine characters are the read, write, and execute permissions for owner, group, and others. Later columns give the link count, owner name, group name, size in bytes, modification time, and name. The arrow on the last line shows where the symbolic link points.

Practical examples.

```bash
ls -la                    # Everything including hidden files, in long format
ls -lh /var/log            # Human-readable sizes in a system directory
ls -ld /etc                # Permissions of the directory itself
ls -ltR ~/projects         # Recursively, newest modified files first
ls -i                      # Show inode numbers to identify hard links
ls --color=auto -F         # Colour output with file-type markers
```

A typical audit habit is `ls -la` in a home directory to reveal hidden configuration files such as `.ssh` or `.bashrc`, because a dot-prefixed file can easily be missed otherwise. The `ls -ld` form is the correct way to inspect why access to a directory is denied.

Common errors.

- `ls: cannot access 'foo': No such file or directory`: the path does not exist, or you mistyped it. Check with `pwd` and `ls -a`.
- `ls: cannot open directory '.': Permission denied`: you lack read permission on the directory. This is expected when listing another user's private directory without sufficient rights.
- Expecting hidden files to appear: plain `ls` omits them. Add `-a`.
- Piping `ls` into another program and parsing the output: filenames can contain spaces and newlines, so line-based parsing is unreliable. For scripts, prefer `find ... -print0` with a null-delimited reader.
- Aliases change behaviour: on many distributions `ls` is aliased to include `--color=auto`. Use `command ls` or `/bin/ls` to bypass an alias when testing exact output.

Security implications. `ls` is a read-only information-gathering command, and attackers use it heavily during the enumeration phase of an intrusion to discover configuration files, scripts, credentials stored in plain text, and backup archives. Defensively, the same command lets a learner verify that sensitive files are not world-readable (look for permissions ending in `r--` for "others") and that hidden directories are not accidentally exposed. Long listings reveal ownership and timestamps, which can expose which accounts maintain a service. `ls` does not bypass permissions, so it cannot read a directory that the kernel denies.

Verification. To confirm what `ls` reports, compare with `stat` for sizes and timestamps of a single file, or with `find` for a recursive inventory. On GNU systems `ls --version` confirms the implementation; BusyBox `ls --help` shows a much shorter option list.

Related commands. `pwd` shows the directory that `ls` lists by default. `cd` moves into a listed directory. `stat` gives detailed metadata for one file. `find` searches recursively with far more control. `tree` displays the same structure graphically if installed. `dir` is a near-synonym provided by GNU coreutils.

Implementation differences. GNU coreutils `ls` supports `--color`, `--group-directories-first`, `--time`, and long options such as `--full-time`. BusyBox `ls` supports the common short flags (`-l`, `-a`, `-h`, `-R`, `-t`, `-i`) but omits many GNU long options and may not colour output. BSD `ls` (FreeBSD, macOS) uses `-G` instead of `--color=auto`, does not support `--group-directories-first`, and has a slightly different long-format header (it may add columns such as flags). The `-l` output format itself is broadly compatible because it follows POSIX conventions.

---

## cd

Purpose. `cd` changes the shell's current working directory. Every relative path you type afterwards is resolved from this new location. It is a shell builtin, which means it must be built into the shell: a separate process cannot change the working directory of its parent shell.

Syntax.

```text
cd [OPTION] [DIRECTORY]
```

With no argument, `cd` returns you to your home directory. With `-` as the argument, it returns to the previous working directory. With a path argument, it changes to that path.

Important options.

- `-L` (logical, default): follow symbolic links in the path as written, so the logical path is preserved. If a component is a symlink, `PWD` keeps the symlink name.
- `-P` (physical): resolve symbolic links before changing, so you end up in the real target directory.
- `--`: end option parsing, needed when a directory name begins with a dash.
- In bash, `cd -` is not an option but a special operand meaning "the directory stored in `OLDPWD`". The shell prints that path after switching.

Arguments. A directory path, which may be absolute (`/var/log`) or relative (`../docs`). The shell refuses to change into a path that does not exist or is not a directory.

Privileges. You need execute (search) permission on every directory in the path. You do not need read permission on the target directory itself to change into it, only search permission, though you will need read permission to list its contents with `ls`.

Expected output (illustrative). `cd` is normally silent. The exception is `cd -`, which prints the new directory before the prompt returns:

```text
/home/student
```

Practical examples.

```bash
cd                     # Go to your home directory
cd /var/log            # Absolute path
cd ../docs             # One level up, then into docs
cd -                   # Return to the previous directory and print it
cd ~/labs/target       # Tilde expands to the home directory
cd -P /some/symlink    # End in the physical target, not the link path
```

A useful lab pattern is `cd /var/log && ls -la`, where `&&` runs the second command only if the first succeeds. This avoids listing the wrong directory when a path is mistyped.

Common errors.

- `cd: no such file or directory: ...`: the target path does not exist. Check spelling and case, because Linux filenames are case-sensitive.
- `cd: not a directory: ...`: you tried to enter a regular file.
- `cd: permission denied`: you lack search permission on some component of the path. Use `namei -l /path` to find which directory blocks you.
- Trying to `cd` into a directory from a script and expecting the change to persist in the parent shell. It does not; a child process cannot modify its parent's working directory. Source the script with `.` if you intend that effect.
- A directory whose name begins with `-` is interpreted as an option. Prefix it with `./` or use `cd -- -weirdname`.

Security implications. `cd` changes no file and grants no privilege, but it controls which relative paths later commands will affect. Accidentally changing into an unexpected directory is a classic way to run `rm` or a package command in the wrong place, so verify with `pwd` after a surprising `cd`. The `OLDPWD` variable updated by `cd -` can also leak a sensitive path in shared screen recordings or logs. Be aware that `cd` follows symlinks by default, so a path may resolve somewhere unexpected if a symlink was planted in a writable directory.

Verification. Run `pwd` immediately after `cd` to confirm the new location. Compare `pwd` with `pwd -P` if symlinks are involved. In scripts, test the result with `[ "$PWD" = "/expected/path" ]` before acting on files.

Related commands. `pwd` reports the directory that `cd` changes. `ls` lists the new location. `pushd` and `popd` maintain a directory stack for multi-step navigation. `dirname` and `basename` manipulate path strings. `realpath` resolves a path without changing directories.

Implementation differences. `cd` is defined by POSIX and behaves consistently across bash, dash, zsh, fish, and the POSIX shell. Fish uses a different syntax for some path operations but keeps `cd`. The `-L` and `-P` options are part of the POSIX specification, so BusyBox ash and BSD shells provide them too. The `cd -` shortcut is also widely supported, though the exact printed output can differ slightly between shells.

---

## Cross-cutting notes for this group

Handling spaces and special characters. Filenames on Linux may contain spaces, tabs, newlines, and leading dashes. Always quote variables used as paths, for example `ls "$dir"`, and use `--` before a path that might start with a dash. Never parse `ls` output in a script when correctness matters; use `find -print0` with a null-aware reader instead.

Environment influence. The shell expands `~`, `$HOME`, and variables before these commands run, and an alias can silently add options to `ls`. Use `type ls` to see whether an alias or function is active, and `command ls` to bypass it.

Where to practise. All three commands are safe in any directory and need no special environment. For the authorized lab habit of verifying location before acting, work inside a dedicated directory under your home folder or a private lab path such as `192.168.56.0/24` only applies to network tools, not to navigation. Snapshot a VM before any exercise that modifies files.

## Related commands

- [[Find-Locate-File-Stat]] for metadata and recursive searching.
- [[File-Creation-touch-mkdir-cp-mv-rm-ln]] for commands that create and remove the entries you see with `ls`.
- [[Text-Viewing-cat-less-head-tail]] for reading the files you discover.
- [[Identity-id-whoami-who-w-groups]] to understand the ownership shown by `ls -l`.

## References

- [GNU Coreutils Manual: pwd invocation](https://www.gnu.org/software/coreutils/manual/html_node/pwd-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: ls invocation](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: cd](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/cd.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [POSIX specification: pwd](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/pwd.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [Linux man-pages: getcwd(3)](https://man7.org/linux/man-pages/man3/getcwd.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Bash Reference Manual: Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
- [FreeBSD manual: ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1) — FreeBSD Project, current. Accessed 2026-11-25.
