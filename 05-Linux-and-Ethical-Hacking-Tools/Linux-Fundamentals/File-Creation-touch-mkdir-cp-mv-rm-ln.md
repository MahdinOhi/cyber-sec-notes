---
title: Creating and Managing Files - touch, mkdir, cp, mv, rm, ln
aliases:
  - touch command
  - mkdir command
  - cp command
  - mv command
  - rm command
  - ln command
tags:
  - linux
  - command-reference
  - filesystem
  - file-management
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Creating and Managing Files: touch, mkdir, cp, mv, rm, ln

> [!info]+ Key idea
>
> `touch` creates empty files or updates timestamps, `mkdir` creates directories, `cp` copies, `mv` moves and renames, `rm` removes, and `ln` creates hard or symbolic links. These are the commands that change the filesystem tree.

Every file on a Unix-like system is an entry in a directory that points to an inode (the structure holding metadata and data locations). The six commands here manipulate those entries in different ways. Understanding what each one does to the inode versus the directory entry explains their options and their risks.

A hard link is an additional directory entry pointing to the same inode. Two hard-linked names are indistinguishable; deleting one name leaves the data reachable through the other. A symbolic link (symlink) is a small file that stores a path string pointing elsewhere; it can point across filesystems and can be broken if the target is removed. These two concepts are the main reason `ln` needs careful study.

```mermaid
flowchart TD
    A["Directory entry name"] --> B["Inode with metadata"]
    B --> C["Data blocks"]
    A -->|"second name, same inode"| B
    A -->|"symlink stores a path"| D["Target path string"]
    D --> E["Another directory entry"]
```

The diagram shows that a hard link adds another name for one inode, while a symlink stores a path that is resolved when you use it. This distinction drives the behaviour of `cp`, `mv`, and `rm` described below.

---

## touch

Purpose. `touch` has two jobs. If the named file does not exist, it creates an empty file. If it does exist, it updates its access time and modification time to the current time without changing its content. This is useful for creating placeholder files, for making a file appear recent, and for setting timestamps used by other tools such as `find -newer`.

Syntax.

```text
touch [OPTION]... FILE...
```

Important options.

- `-a`: change only the access time.
- `-m`: change only the modification time.
- `-t STAMP`: use a specified time instead of the current time. The format is `[[CC]YY]MMDDhhmm[.ss]`.
- `-d STRING` / `--date=STRING` (GNU): use a human-readable date string such as `"2026-11-25 09:30"`.
- `-c` / `--no-create`: do not create a file if it does not exist.
- `-r FILE` / `--reference=FILE`: use the timestamps of FILE instead of the current time.
- `-h` / `--no-dereference`: affect the symbolic link itself rather than its target (GNU extension).

Arguments. One or more filenames. All are processed in order.

Privileges. Creating a file requires write permission on the containing directory. Changing timestamps on an existing file requires ownership of the file or appropriate privileges, because the kernel treats timestamp changes as a form of metadata modification.

Expected output (illustrative). `touch` is silent on success. A failure looks like:

```text
touch: cannot touch 'locked/file': Permission denied
```

Practical examples.

```bash
touch notes.txt
touch -c maybe_missing.txt
touch -d '2026-11-25 09:30:00' report.txt
touch -r reference.txt copy.txt
touch -t 202611250930.00 oldstyle.txt
```

The `-r` example is a common build trick: copy a file and then give it the same timestamps as the original so tools that compare dates see them as equivalent.

Common errors.

- `touch: cannot touch 'file': Permission denied`: you lack write permission on the directory or ownership of the file. Check with `ls -ld` on the directory.
- Expecting content: `touch` creates a zero-length file. It does not open an editor. Use a text editor or a redirect to add content.
- Timestamps not changing as expected on a file you do not own: only the owner or root can change them.
- Confusing `-d` and `-t` formats: `-d` takes flexible text, `-t` takes a compact numeric form.

Security implications. `touch` can alter access and modification times, which are common forensic evidence. An attacker who modifies a file may use `touch -r` to restore an older timestamp and hide the change, a technique known as timestomping. The change time recorded by the kernel usually still reveals the manipulation because it cannot be set through normal commands. Defenders should compare all timestamps with `stat` and look for modification times that disagree with change times. Creating empty files with `touch` is also a simple way an attacker can reserve a filename or test writability of a directory.

Verification. Confirm creation with `ls -l` and check sizes and times with `stat`. To verify a timestamp you set, run `stat -c '%x %y' filename` on GNU systems. Compare against a reference file with `stat -c '%y' reference.txt`.

Related commands. `stat` shows the timestamps that `touch` changes. `cp -p` preserves timestamps during copies. `find -newer` uses timestamps for comparisons. `date` supplies time strings. `install` creates files with specific modes in one step.

Implementation differences. GNU `touch` supports `-d`, `--date`, `--reference`, `--no-create`, and `--no-dereference`. BSD `touch` supports `-a`, `-m`, `-f` (an alternative to `-t` using `[[CC]YY]MMDDhhmm[.SS]`), `-r`, and `-t`, but not GNU's flexible `-d` strings. BusyBox `touch` supports `-a`, `-m`, `-c`, `-t`, and `-r` in typical builds but not `-d`. The `-t` numeric form is the most portable choice.

---

## mkdir

Purpose. `mkdir` creates directories. A directory is a special file whose contents are the names of other files, so creating one adds a new branch to the filesystem tree. The `-p` option makes it create missing parent directories along the way, which is why it is used in setup scripts.

Syntax.

```text
mkdir [OPTION]... DIRECTORY...
```

Important options.

- `-p` / `--parents`: create parent directories as needed, and do not fail if the final directory already exists. This makes the command idempotent, meaning it can be run repeatedly with the same result.
- `-m MODE` / `--mode=MODE`: set the permission mode of the new directory, for example `-m 700` for owner-only access. Without this, the mode comes from the process umask (a value that masks out permission bits on newly created files).
- `-v` / `--verbose`: print a message for each directory created.
- `-Z` (GNU, SELinux systems): set the SELinux security context of the new directory.

Arguments. One or more directory paths. A path containing a slash will fail unless the parent exists or `-p` is used.

Privileges. You need write permission on the parent directory to create a new entry. Creating a directory deep in a system path such as `/etc` requires root. Removing that restriction is one reason labs use a home directory or a dedicated `/tmp` subdirectory.

Expected output (illustrative). With `-v`, each creation is reported:

```text
mkdir: created directory 'labs'
mkdir: created directory 'labs/network'
```

Without `-v`, success is silent. A failure looks like:

```text
mkdir: cannot create directory 'labs': File exists
```

Practical examples.

```bash
mkdir project
mkdir -p project/src project/docs
mkdir -m 700 private
mkdir -pv /tmp/lab/{logs,captures,reports}
```

The last example uses shell brace expansion to generate three directory names, which the shell passes as separate arguments to `mkdir -pv`. The `-p` ensures the parent exists and `-v` confirms each creation.

Common errors.

- `mkdir: cannot create directory 'x': File exists`: a file or directory with that name already exists. Use `-p` to tolerate this, or choose another name.
- `mkdir: cannot create directory 'x': No such file or directory`: a parent directory in the path is missing. Use `-p`.
- `mkdir: cannot create directory 'x': Permission denied`: the parent directory is not writable. Check with `ls -ld` on the parent and consider using your home directory.
- Expecting `-m` to affect parents: with `-p`, GNU `mkdir` applies `-m` only to the final directory; intermediate ones follow the umask.

Security implications. Directory permissions control who can list, create, and remove entries. Creating a shared directory with overly broad mode, such as 777, allows any user to add or delete files there and can enable symlink attacks. The sticky bit (mode 1777, as on `/tmp`) prevents users from deleting each other's files while allowing creation. Using `-m 700` for private working directories is a simple way to protect lab artifacts. Directory creation is also a step attackers perform to establish working space, so monitoring unexpected new directories in system paths can be useful.

Verification. List the new directory with `ls -ld name` to confirm its permissions, and use `find` to confirm the full tree when using `-p`. Check the applied mode with `stat -c '%a %A' name` on GNU systems.

Related commands. `rmdir` removes empty directories. `rm -r` removes directories and their contents. `install -d` creates a directory with a specified mode and owner in one step. `chmod` changes a directory's mode later. `umask` controls default modes.

Implementation differences. `-p`, `-m`, and `-v` are specified by POSIX and work across GNU, BSD, and BusyBox implementations. GNU adds `-Z` for SELinux contexts and `--parents`/`--mode` long forms. BusyBox `mkdir` supports `-p`, `-m`, and `-v` but not `-Z`. The set of characters allowed in a directory name is the same regardless of implementation, limited mainly by `/` being a separator and a zero byte being forbidden.

---

## cp

Purpose. `cp` copies files and directories. By default it creates a new file with new metadata: the copy gets a fresh inode, current timestamps, and permissions derived from the source and the umask. Options let you preserve metadata, copy recursively, control behaviour when the destination exists, and create links instead of full copies.

Syntax.

```text
cp [OPTION]... SOURCE DEST
cp [OPTION]... SOURCE... DIRECTORY
```

In the first form, one source is copied to a destination name, which may be a new filename. In the second, multiple sources are copied into an existing directory.

Important options.

- `-r` / `-R` / `--recursive`: copy directories and their contents recursively. `-R` is the POSIX form.
- `-i` / `--interactive`: prompt before overwriting an existing destination. Strongly recommended in interactive use.
- `-n` / `--no-clobber`: never overwrite an existing destination. `-n` and `-i` conflict; the last one behaviour differs by version, so avoid combining them.
- `-f` / `--force`: remove an existing destination before copying if it cannot be opened. This is the opposite of safe.
- `-p` / `--preserve`: preserve modification and access times, ownership, and permissions. Without this, ownership becomes yours and times reflect the copy. GNU also has `--preserve=MODE,OWNERSHIP,TIMESTAMPS,LINKS,CONTEXT,XATTR,ALL` for fine control.
- `-a` / `--archive`: equivalent to `-dR --preserve=all` on GNU; preserves links, metadata, and recurses. This is the standard choice for backups.
- `-d` / `--no-dereference`: preserve symbolic links as links instead of copying their targets.
- `-L` / `--dereference`: always follow symbolic links in the source, which is the opposite of `-d`.
- `-l` / `--link`: create hard links instead of copying data. This is fast but means source and destination share an inode.
- `-s` / `--symbolic-link`: create symbolic links instead of copies.
- `-u` / `--update`: copy only when the source is newer than the destination or the destination is missing.
- `-v` / `--verbose`: explain what is being done.
- `-t DIRECTORY` / `--target-directory=DIRECTORY`: specify the destination directory up front, useful with `xargs`.
- `--backup[=CONTROL]`: keep a backup of an overwritten file. GNU option.

Arguments. At least one source and one destination. Copying a directory without `-r` fails with "omitting directory".

Privileges. You need read permission on each source file and write permission on the destination directory. Preserving ownership with `-p` requires root if you want to set ownership to another user; otherwise ownership is silently set to the copying user. Creating hard links is restricted to the same filesystem and requires appropriate permissions.

Expected output (illustrative). `cp` is normally silent. With `-v`:

```text
'notes.txt' -> 'backup/notes.txt'
'script.sh' -> 'backup/script.sh'
```

An overwrite prompt from `-i` looks like:

```text
cp: overwrite 'backup/notes.txt'?
```

Practical examples.

```bash
cp notes.txt notes.bak
cp -i *.conf /etc/labapp/
cp -a /etc/ssh /tmp/ssh-backup
cp -p source.log archive/source.log
cp -u source.txt dest.txt
cp -s /usr/bin/python3 python-link
find . -name '*.conf' -print0 | xargs -0 cp -t /tmp/configs/
```

Use `cp -a` for a faithful backup, `cp -p` when you only care about metadata, and `cp -i` when working interactively so you notice overwrites. The hard-link and symlink forms (`-l`, `-s`) are useful when you want another name for the same data rather than a duplicate.

Common errors.

- `cp: omitting directory 'dir'`: you tried to copy a directory without `-r`.
- `cp: cannot create regular file 'x': Permission denied`: the destination directory is not writable.
- Accidentally overwriting a file: without `-i` or `-n`, `cp` silently replaces an existing destination. This is why aliases to `cp -i` are common.
- Copying a symlink's target when you wanted the link itself: use `-d` or `-a` to preserve links.
- `cp: cannot stat 'file': No such file or directory`: the source path is wrong.
- Cross-device hard link failure with `-l`: hard links cannot span filesystems; use a symlink or a real copy instead.

Security implications. `cp` can silently overwrite important files, so `-i` or `-n` is a safety habit. Copying files from untrusted sources can propagate malware or malicious configuration, and preserving permissions with `-p` or `-a` can carry unsafe modes into a new location. When copying into a shared directory, be aware that a symlink placed at the destination by another user could redirect your write to an unexpected file. Preserving set-user-ID bits with `-a` can create a new privilege-escalation path if the copied binary is placed where others can run it. In forensics, copying with `-a` preserves evidence metadata, but the access time of the source may change during reading unless special precautions are taken.

Verification. Compare the source and destination with `cmp` for byte equality, `sha256sum` for cryptographic confirmation, and `stat` for metadata. After `cp -a`, check `ls -l` and `stat` to confirm that permissions and timestamps were preserved.

Related commands. `mv` moves instead of copying. `install` copies with mode and ownership control. `rsync` copies efficiently and can preserve metadata over a network. `scp` and `sftp` copy over SSH. `dd` copies raw data including devices. `cmp` and `diff` compare files. `ln` creates links directly.

Implementation differences. POSIX defines `-r` (recursive), `-p` (preserve), `-i`, `-f`, and `-R`. GNU adds `-a`, `-d`, `-l`, `-s`, `-u`, `-t`, `--backup`, and the extended `--preserve` list. BSD `cp` (macOS, FreeBSD) also supports `-a` but defines it slightly differently and offers `-c` for copy-on-write clones on some filesystems. BusyBox `cp` supports `-r`, `-i`, `-f`, `-p`, `-a` in many builds but may omit `-l`, `-s`, and `--backup`. For portable scripts, stick to the POSIX subset.

---

## mv

Purpose. `mv` moves files and directories to a new location or renames them. Within the same filesystem, a rename usually changes only the directory entry and is effectively instant; across filesystems, the kernel performs a copy followed by a delete. `mv` can also prompt before overwriting and can back up existing destinations.

Syntax.

```text
mv [OPTION]... SOURCE DEST
mv [OPTION]... SOURCE... DIRECTORY
```

Important options.

- `-i` / `--interactive`: prompt before overwriting an existing destination.
- `-n` / `--no-clobber`: do not overwrite an existing file. Avoid combining with `-i` because behaviour varies.
- `-f` / `--force`: overwrite without prompting and suppress some error messages.
- `-v` / `--verbose`: show each move as it happens.
- `-t DIRECTORY` / `--target-directory`: specify the destination directory first.
- `-T` / `--no-target-directory`: treat the destination as a normal file rather than a directory, which forces a rename instead of a move-into.
- `--backup[=CONTROL]` (GNU): keep a backup of overwritten files.
- `--suffix=SUFFIX` (GNU): change the backup suffix, which is `~` by default.

Arguments. One or more sources and a destination. If the destination is an existing directory, sources are moved into it; otherwise the single source is renamed to the destination name.

Privileges. You need write permission on the source directory and on the destination directory. Renaming a file does not require permission on the file itself, only on the directories involved. Moving a file you do not own out of a directory you can write is therefore possible, which is why sticky-bit directories such as `/tmp` exist.

Expected output (illustrative). With `-v`:

```text
renamed 'old.txt' -> 'new.txt'
```

Without `-v`, success is silent. An overwrite prompt from `-i` looks like:

```text
mv: overwrite 'dest/existing.txt'?
```

Practical examples.

```bash
mv old.txt new.txt
mv -i report.txt /tmp/
mv -v notes.txt archive/
mv -T dir1 dir2
mv --backup=numbered config.conf config.conf
```

The `-T` example matters when `dir2` already exists: without `-T`, GNU `mv` would move `dir1` inside `dir2`; with `-T`, it tries to rename `dir1` to `dir2` and fails if `dir2` exists. Being explicit avoids surprises in scripts.

Common errors.

- `mv: cannot stat 'x': No such file or directory`: the source does not exist or the path was mistyped.
- `mv: cannot move 'x' to 'y': Permission denied`: you lack write permission on one of the directories.
- `mv: cannot move 'x' to 'y': Device or resource busy`: the source is a mount point or otherwise in use. Unmount it first.
- Silent overwrite: without `-i` or `-n`, an existing destination is replaced. Use `-i` interactively.
- Unexpected nesting: without `-T`, moving into an existing directory places the source inside it rather than replacing it.

Security implications. `mv` can destroy data by overwriting, so the same safety options apply as for `cp`. Moving files into or out of shared, world-writable directories can be abused through symlink races: an attacker who can predict a destination name may plant a symlink so your `mv` writes somewhere unintended. The sticky bit on `/tmp` limits who can delete or rename other users' files there. Renaming a file does not change its content or inode on the same filesystem, so forensic metadata such as change time can reveal the rename. Attackers use `mv` to stage files into system paths or to hide tools under innocent names, so monitoring unexpected renames in sensitive directories is valuable.

Verification. Check the new location with `ls -l` or `stat` and confirm the old path is gone. If the move crossed filesystems, compare checksums with `sha256sum` before and after, because a cross-device move is a copy plus delete. Use `find` to confirm a tree moved intact.

Related commands. `cp` copies instead of moving. `rename` (or `mmv`) renames many files with pattern rules. `install` can move with mode control. `rsync` can move with `--remove-source-files`. `rm` removes after copying if you do it manually.

Implementation differences. POSIX defines `-i`, `-f`, and the basic two forms. GNU adds `-n`, `-t`, `-T`, `-v`, and `--backup`. BSD `mv` supports `-i`, `-f`, `-n`, and `-v` and also `-h` on some systems to not follow a trailing symlink. BusyBox `mv` supports `-i`, `-f`, `-n`, `-v`, and `-T` in typical builds but not GNU's `--backup`. The `-n` versus `-i` precedence differs between GNU and BSD, so do not combine them if portability matters.

---

## rm

Purpose. `rm` removes directory entries and, when the last link to an inode is gone, frees the file's data blocks. It is one of the most dangerous commands because deletions are normally permanent: there is no recycle bin on a Unix filesystem. The `-r` option removes directory trees, and `-f` suppresses prompts and errors, which is why combinations like `rm -rf` require great care.

Syntax.

```text
rm [OPTION]... FILE...
```

Important options.

- `-i` / `--interactive`: prompt before each removal.
- `-I` (GNU): prompt once before removing more than three files or a recursive removal, offering a good balance between safety and convenience.
- `-f` / `--force`: ignore nonexistent files and suppress permission prompts. This is the risky option.
- `-r` / `-R` / `--recursive`: remove directories and their contents recursively.
- `-d` / `--dir`: remove empty directories. `rmdir` is the dedicated tool for this.
- `-v` / `--verbose`: explain what is being removed.
- `--one-file-system` (GNU): when recursing, do not cross filesystem boundaries. Useful to avoid deleting mounted partitions.
- `--preserve-root` (GNU, default): refuse to operate recursively on `/`. This guard prevents catastrophic `rm -rf /` mistakes.
- `--` : end option parsing, needed for names beginning with a dash.

Arguments. One or more files or directories. Removing a non-empty directory requires `-r`.

Privileges. You need write and execute permission on the directory containing the entry. You do not need permission on the file itself; the directory entry is what is being removed. This is why sticky-bit directories exist, to stop one user from removing another user's files. Removing a read-only file still succeeds if the directory is writable, though `rm` may prompt when standard input is a terminal and the file is not writable.

Expected output (illustrative). With `-v`:

```text
removed 'old.log'
removed 'cache'
```

With `-i`, a prompt appears for each file:

```text
rm: remove regular file 'notes.txt'?
```

Practical examples.

```bash
rm temp.txt
rm -i *.tmp
rm -I -r build/
rm -rf /tmp/lab-session
rm -- -weirdname
find . -name '*.tmp' -print0 | xargs -0 rm -i
```

The `find ... -print0 | xargs -0 rm -i` pattern is the safe way to delete matching files across a tree, because it handles spaces and newlines correctly and asks for confirmation. The `-I` option is a good default for recursive removal of a directory you have just inspected.

Common errors.

- `rm: cannot remove 'x': Is a directory`: you need `-r` or `-d`.
- `rm: cannot remove 'x': Permission denied`: the containing directory is not writable.
- `rm: missing operand`: you forgot to name a file.
- Typing `rm -rf *` in the wrong directory: this is the classic destructive mistake. Run `pwd` and `ls` first, and prefer a specific path over a wildcard.
- Expecting recovery: `rm` unlinks data; recovery tools may work only until the blocks are reused. Take a snapshot before destructive lab work.
- Trying `rm -rf /` on a modern GNU system: `--preserve-root` refuses by default. Do not test this even in a lab.

Security implications. `rm` is both a routine tool and an anti-forensics tool: attackers delete logs, dropped payloads, and shell history to hide activity. Defenders should centralise logging so local deletion does not erase evidence. Wide use of `rm -rf` in scripts is a risk if a variable expands to an empty string or `/`; always validate variables before using them in a removal command. Removing files in a shared directory can be blocked by the sticky bit, and a symlink planted at a destination can cause surprising deletions, so resolve paths carefully. Because deletion is permanent, authorized lab work should use snapshots and dedicated scratch directories.

Verification. After removal, confirm the path is gone with `ls -l` or `test -e`. When recursing, rerun a `find` for the old pattern and expect no output. If you need assurance before deleting, list exactly what the command will act on by substituting `echo` or `ls` for `rm` in a dry run.

Related commands. `rmdir` removes only empty directories. `unlink` removes a single directory entry. `shred` overwrites data before removal on supporting filesystems. `trash-put` moves files to a trash area if installed. `find -delete` deletes matches during a search. `mv` can move files to a quarantine directory instead of deleting them.

Implementation differences. POSIX defines `-i`, `-f`, `-r`, `-d`, and `-R`. GNU adds `-I`, `-v`, `--one-file-system`, and `--preserve-root`. BSD `rm` supports `-i`, `-f`, `-r`, `-d`, and `-v` and also has `-P`, which prompts and overwrites in a single action on some systems. BusyBox `rm` supports `-i`, `-f`, `-r`, `-R`, and `-v` in typical builds. The behaviour of `-r` on symbolic links is consistent: it removes the link, not the target.

---

## ln

Purpose. `ln` creates links between filenames. By default it creates a hard link, which is another directory entry for an existing inode. With `-s` it creates a symbolic link, which is a small file containing a path to another file. Links are fundamental to how Unix filesystems work and are used for versioned libraries, configuration switching, and space-efficient snapshots.

Syntax.

```text
ln [OPTION]... TARGET [LINK_NAME]
ln [OPTION]... TARGET... DIRECTORY
```

Important options.

- `-s` / `--symbolic`: create a symbolic link instead of a hard link.
- `-f` / `--force`: remove an existing destination link before creating the new one.
- `-i` / `--interactive`: prompt before removing an existing destination.
- `-n` / `--no-dereference`: when the destination is a symlink to a directory, treat it as a file rather than following it. Important in scripts.
- `-v` / `--verbose`: show each link created.
- `-L` / `--logical` and `-P` / `--physical` (GNU, with `-s`): choose whether the target stored in a symlink is the logical or resolved path.
- `-b` / `--backup` (GNU): back up an existing destination.
- `-t DIRECTORY` / `--target-directory`: place links in the given directory.

Arguments. A target path and an optional link name. With multiple targets, the last argument must be an existing directory. If the link name is omitted, `ln` uses the final component of the target name in the current directory.

Privileges. Creating a hard link requires write permission on the directory where the link is placed and usually ownership of the target or appropriate privileges, because linking can affect file lifetime. Hard links cannot cross filesystems and normally cannot point to directories. Creating a symbolic link requires only write permission on the destination directory and can point to any path, even one that does not yet exist.

Expected output (illustrative). `ln` is silent on success. With `-v`:

```text
'notes.txt' -> 'notes-link'
```

A broken symlink listed with `ls -l` looks like:

```text
lrwxrwxrwx 1 student student 12 Nov 25 09:30 broken -> /no/such/path
```

Practical examples.

```bash
ln original.txt hardlink.txt
ln -s /etc/ssh/sshd_config config-link
ln -sf /etc/ssh/sshd_config config-link
ln -sv targetdir current
readlink -f config-link
```

The `-sf` combination replaces an existing symlink in one step, which is how deployment scripts switch a `current` link to a new version directory. Use `readlink -f` to see where a symlink ultimately resolves.

Common errors.

- `ln: failed to create hard link 'x' => 'y': Invalid cross-device link`: the two paths are on different filesystems. Use `-s`.
- `ln: failed to create hard link 'x' => 'dir': Operation not permitted`: hard links to directories are disallowed for ordinary users.
- `ln: failed to create symbolic link 'x': File exists`: the destination exists. Add `-f` if replacing it is intended.
- Creating a symlink with a relative target and then moving the link: the target is interpreted relative to the link's directory, so a moved link may break. Use an absolute target, or recalculate it.
- Confusing hard and soft links: removing the original leaves a hard link working but breaks a symlink.

Security implications. Symlinks are a classic vector for local privilege escalation and file-confusion attacks. If a privileged process writes to a predictable path in a world-writable directory, an attacker can replace that path with a symlink to a sensitive file, causing the process to overwrite it. The sticky bit and careful use of O_NOFOLLOW in programs mitigate this. Symbolic links can also hide the true target of an executable or configuration file, so always resolve them with `readlink -f` before trusting a path. Hard links can give a user continued access to a file after the original owner removes the name, which is why some systems restrict hard-link creation on sensitive files. In forensics, link counts and inode numbers from `stat` help identify hard-linked evidence copies.

Verification. Confirm a hard link by comparing inode numbers with `ls -i` or `stat -c '%i'`. Confirm a symlink with `ls -l` (shows the arrow) and resolve it with `readlink -f`. Test that editing through one hard link is visible through the other. Check that a symlink is not broken with `test -e link`.

Related commands. `stat` and `ls -i` reveal inode numbers and link counts. `readlink` prints a symlink's target. `realpath` resolves a path fully. `unlink` removes a single link. `find -type l` locates symbolic links. `cp -l` and `cp -s` create links as part of copying.

Implementation differences. POSIX defines hard links and `-s` for symbolic links, plus `-f`. GNU adds `-i`, `-n`, `-v`, `-t`, `-b`, `-L`, `-P`, and long options. BSD `ln` supports `-s`, `-f`, `-i`, `-n`, `-v`, and the link-resolution flags with slightly different names in some versions. BusyBox `ln` supports `-s`, `-f`, `-i`, `-n`, and `-v`. Symbolic links themselves behave consistently across Linux, BSD, and macOS; the differences are in option spelling and in filesystem-specific limits on hard links to directories.

---

## Cross-cutting notes for this group

Destructive-command safety. Run `pwd` and `ls` before any `rm`, and preview wildcard expansions with `echo` first. Prefer explicit paths and `-i` or `-I` over blind `-f`. Keep snapshots of lab VMs so mistakes are reversible.

Copying versus linking. `cp` duplicates data and creates a new inode. `ln` without `-s` adds a name for the same inode. `ln -s` stores a path. Choosing correctly affects disk usage, behaviour after deletion, and whether changes are shared.

Metadata and evidence. `cp -a`, `cp -p`, and `touch -r` let you control timestamps, which is useful for backups and for lab realism but can also be used to hide activity. Compare modify, access, and change times with `stat` when something looks wrong.

Authorized-lab framing. All examples are safe in a personal VM or a scratch directory under your home. Do not remove, rename, or copy files on systems you do not own or administer, and never use these commands to alter evidence on a system under investigation.

## Related commands

- [[Find-Locate-File-Stat]] for locating and inspecting the files you create here.
- [[Permission-Commands]] for changing the modes that these commands set or preserve.
- [[Navigation-pwd-ls-cd]] for confirming the directory you are operating in.
- [[Text-Viewing-cat-less-head-tail]] for reading the files after creation.

## References

- [GNU Coreutils Manual: touch invocation](https://www.gnu.org/software/coreutils/manual/html_node/touch-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: mkdir invocation](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: cp invocation](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: mv invocation](https://www.gnu.org/software/coreutils/manual/html_node/mv-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: rm invocation](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: ln invocation](https://www.gnu.org/software/coreutils/manual/html_node/ln-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: ln](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ln.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [Linux man-pages: symlink(7)](https://man7.org/linux/man-pages/man7/symlink.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
