---
title: System Information - uname, hostnamectl, uptime, free, df, du
aliases:
  - uname command
  - hostnamectl command
  - uptime command
  - free command
  - df command
  - du command
tags:
  - linux
  - command-reference
  - system-information
  - administration
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# System Information: uname, hostnamectl, uptime, free, df, du

> [!info]+ Key idea
>
> These commands answer basic questions about a machine: what kernel and architecture it runs (`uname`), what it is named (`hostnamectl`), how long it has been up (`uptime`), how much memory is free (`free`), how much disk space remains (`df`), and which directories consume space (`du`).

System inventory is the first step in both administration and security work. Before you install a tool, apply a patch, or investigate suspicious behaviour, you need to know the operating system, architecture, resource levels, and identity of the host. These six commands provide that baseline quickly and without changing anything.

They draw information from several places. `uname` calls a kernel function directly. `hostnamectl` talks to systemd over D-Bus (a system for communication between processes) and reads metadata files. `uptime` reads the kernel's uptime value and process counts. `free` reads memory statistics from `/proc/meminfo`. `df` reads filesystem statistics through the `statvfs` system call. `du` walks the directory tree and sums file sizes from metadata.

```mermaid
flowchart TD
    K["Kernel interfaces and proc filesystem"] --> U["uname and uptime"]
    K --> M["free reads meminfo"]
    K --> D["df reads filesystem statistics"]
    SD["systemd and D-Bus"] --> H["hostnamectl"]
    FS["Directory tree metadata"] --> DU["du walks files"]
```

The diagram separates sources: some commands ask the kernel directly, one asks systemd, and `du` does its own filesystem walk. This explains why `du` can be slow while the others are instant.

---

## uname

Purpose. `uname` prints basic information about the kernel and system. The name stands for "unix name". It is used to identify the operating system and hardware architecture, which matters when choosing packages, exploiting version-specific behaviour in a lab, or writing portable scripts.

Syntax.

```text
uname [OPTION]...
```

Important options.

- `-s` / `--kernel-name`: print the kernel name, for example `Linux`. This is the default.
- `-n` / `--nodename`: print the network node name, which is usually the hostname.
- `-r` / `--kernel-release`: print the kernel release version.
- `-v` / `--kernel-version`: print the kernel build version, including build date and compiler details.
- `-m` / `--machine`: print the machine hardware name, for example `x86_64` or `aarch64`.
- `-p` / `--processor`: print the processor type. On GNU systems this often reports `unknown` and `-m` is more useful.
- `-i` / `--hardware-platform`: print the hardware platform, often `unknown` on GNU systems.
- `-o` / `--operating-system`: print the operating system name, usually `GNU/Linux` on GNU systems.
- `-a` / `--all`: print all available information in a fixed order.

Arguments. No file arguments. When more than one option is given, GNU `uname` prints the requested fields in a fixed order regardless of the order on the command line.

Privileges. No special privileges.

Expected output (illustrative). A GNU `uname -a` on a 64-bit virtual machine might look like:

```text
Linux lab-vm 6.8.0-45-generic #45-Ubuntu SMP PREEMPT_DYNAMIC Fri Aug 30 12:02:04 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
```

The exact kernel version and build string depend on the system, so treat this as an example of shape.

Practical examples.

```bash
uname -a
uname -r
uname -m
uname -srm
cat /etc/os-release
```

`uname` reports the kernel and architecture but not the distribution, so reading `/etc/os-release` supplies that missing piece. A practical script pattern is:

```bash
case "$(uname -s)" in Linux) echo 'linux host';; Darwin) echo 'macOS host';; esac
```

Common errors.

- Expecting the distribution name from `uname`: it reports the kernel, not the distro. Use `cat /etc/os-release` or `lsb_release -a` where available.
- Relying on `-p` or `-i`: these frequently report `unknown` on Linux. Use `-m` for architecture.
- Assuming `-a` output is stable: the order and fields can differ between implementations, so scripts should request specific fields.
- Confusing kernel release with kernel version: `-r` gives the release used for module paths, while `-v` gives build details.

Security implications. Kernel version knowledge is a prerequisite for assessing exposure to known vulnerabilities, so `uname -r` is a routine step in patch verification. In the attacker workflow, kernel and architecture information guides which exploits or payloads are viable, which is why this note is framed for authorized labs only. On hardened systems, the kernel may be configured to restrict uname output, and container runtimes can present a spoofed kernel release to processes. Defensively, verify kernel versions through your package manager and trusted inventory rather than relying solely on uname.

Verification. Cross-check the kernel release with `/proc/version` and with `cat /etc/os-release` for distribution details. The architecture can be confirmed with `dpkg --print-architecture` on Debian systems or `rpm --eval '%{_arch}'` on Red Hat systems.

Related commands. `hostnamectl` shows kernel information alongside hostname and distribution metadata on systemd systems. `cat /etc/os-release` identifies the distribution. `lscpu` reports detailed processor information. `dmidecode` reports hardware details and needs root.

Implementation differences. POSIX specifies `-s`, `-n`, `-r`, `-v`, `-m`, `-p`, `-i`, and `-o`, but not `-a` or long option names. GNU adds `-a` and the long forms. BSD `uname` also supports `-a` and has slightly different defaults for some fields. BusyBox `uname` supports `-s`, `-n`, `-r`, `-v`, `-m`, and `-a` in typical builds. On macOS, `uname -v` reports a Darwin build string rather than a Linux-style kernel version.

---

## hostnamectl

Purpose. `hostnamectl` is a systemd utility that queries and changes the system hostname and related metadata. It can show the hostname, icon name, chassis type, machine ID, boot ID, operating system, and kernel, and it can set the hostname persistently. It replaces editing `/etc/hostname` directly on systemd systems.

Syntax.

```text
hostnamectl [OPTION...] [COMMAND] [NAME...]
```

Important options and commands.

- No arguments: show the current hostname and system metadata.
- `status`: explicitly show the current settings, identical to no arguments.
- `set-hostname NAME`: set the system hostname. Requires root.
- `set-icon-name NAME`: set the desktop icon name.
- `set-chassis TYPE`: set the chassis type, such as `vm`, `server`, or `laptop`.
- `set-deployment ENVIRONMENT`: set a deployment description.
- `set-location LOCATION`: set a physical location string.
- `-H` / `--host`: operate on a remote host over SSH.
- `--transient`: set a transient hostname that lasts only until the next boot.
- `--static`: set the static hostname stored on disk.
- `--pretty`: set a user-friendly hostname that may contain spaces and mixed case.
- `-P` / `--property=NAME`: print only one property, useful in scripts.

Arguments. For status, none. For set commands, the value to set.

Privileges. Viewing needs no special privileges. Setting the static or pretty hostname requires root, typically through `sudo`.

Expected output (illustrative). A status output on a systemd machine looks like:

```text
 Static hostname: lab-vm
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 2f1c9d8e7a6b4c3d8e1f0a2b3c4d5e6f
         Boot ID: 9a8b7c6d-5e4f-3a2b-1c0d-2e3f4a5b6c7d
  Operating System: Ubuntu 24.04 LTS
            Kernel: Linux 6.8.0-45-generic
      Architecture: x86-64
   Hardware Vendor: QEMU
    Hardware Model: Standard PC
```

Fields vary with hardware and distribution. The machine ID is a unique identifier stored in `/etc/machine-id`, and the boot ID changes each boot.

Practical examples.

```bash
hostnamectl
hostnamectl status
hostnamectl --property=StaticHostname
sudo hostnamectl set-hostname lab-vm
sudo hostnamectl set-hostname --pretty 'Lab Virtual Machine'
```

After setting the static hostname, check `/etc/hosts` as well, because some software resolves the local name through that file.

Common errors.

- `hostnamectl: command not found`: the system does not use systemd or the utility is not installed. Use `hostname` for a basic view.
- `Failed to set hostname: Permission denied`: you forgot `sudo`.
- Setting a pretty hostname with characters that break other tools: keep the static hostname simple, using letters, digits, and hyphens, and put descriptive text in the pretty name.
- Hostname changes not reflected in existing shells: the shell prompt may cache the old name until a new login.
- Using `hostname` to set a name persistently: on systemd systems the change may not survive reboot. Use `hostnamectl set-hostname`.

Security implications. The hostname appears in logs, certificates, and network discovery, so it is part of system identity. Changing it can disrupt log correlation, monitoring rules, and Kerberos or TLS configurations that depend on the name. Attackers often change hostnames during post-exploitation to confuse defenders, making hostname changes a useful detection signal. The machine ID is a stable identifier that can be used for tracking; treat it as sensitive in privacy contexts. Be cautious with the `--host` option: it connects to another machine over SSH and should only be used within authorized scope.

Verification. Run `hostnamectl status` again after a change, and confirm with `hostname` and `cat /etc/hostname`. For transient changes, reboot a lab VM and check that the static name returns. Check `/etc/hosts` to ensure local resolution still works.

Related commands. `hostname` shows or sets the kernel hostname. `dnsdomainname` reports the DNS domain. `/etc/hostname` stores the static name. `/etc/machine-id` holds the machine identifier. `timedatectl` and `localectl` are sibling systemd utilities. `uname` shows kernel information.

Implementation differences. `hostnamectl` is specific to systemd and is not present on BusyBox, sysvinit, or BSD systems. On those systems use `hostname`, edit `/etc/hostname` (Debian) or `/etc/hostname`/`/etc/rc.conf` (BSD), and consult distribution documentation. BusyBox provides `hostname` but not `hostnamectl`. The `hostnamectl` options shown are stable across recent systemd versions, but always check `hostnamectl --help` on older releases.

---

## uptime

Purpose. `uptime` reports how long the system has been running, the current time, the number of logged-in users, and the load average. It is a quick health check: a high load average on a machine with few users may indicate a runaway process or an attack such as crypto-mining.

Syntax.

```text
uptime [OPTION]...
```

Important options.

- `-p` / `--pretty`: print the uptime in a human-readable form such as `up 2 days, 3 hours`.
- `-s` / `--since`: print the date and time when the system started.
- `-V` / `--version` (GNU): show version information and exit.
- `-h` / `--help`: show help.

Arguments. None.

Privileges. No special privileges.

Expected output (illustrative). A typical output looks like:

```text
 09:42:10 up  3:17,  2 users,  load average: 0.08, 0.12, 0.09
```

The three load averages are for the last 1, 5, and 15 minutes. They represent the average number of processes that are runnable or waiting for I/O. On a single-core system, a load average above 1 means processes are queuing; on a four-core system the equivalent threshold is roughly 4.

Practical examples.

```bash
uptime
uptime -p
uptime -s
cat /proc/loadavg
watch -n 5 uptime
```

The `watch` example refreshes every five seconds, which is useful when watching load during a controlled stress test in a lab.

Common errors.

- Misreading load average without knowing the core count: check `nproc` first. A load of 4 is heavy on one core and light on eight.
- Expecting a user count that matches `who`: `uptime` counts login sessions, which may differ from process counts.
- Confusing uptime with time since last login: it measures since the last boot.
- Parsing the default output in a script: the spacing is aligned for humans. Use `-p` or `-s`, or read `/proc/uptime` directly for seconds.

Security implications. A sudden increase in load average on an otherwise quiet lab host can indicate malicious activity such as a cryptocurrency miner or a fork bomb. Uptime also reveals patch status indirectly: a machine that has been up for months may be missing kernel updates that require a reboot. In forensics, the boot time is part of the timeline, and `uptime -s` provides it. Attackers may try to hide activity by timing it to coincide with legitimate load, so combine uptime with process inspection from [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]].

Verification. Compare with `cat /proc/uptime` for the raw seconds since boot, and with `date` for the current time. Check core count with `nproc` before interpreting load. Cross-check boot time with `who -b`.

Related commands. `who -b` shows the last boot time. `date` shows the current time. `top` and `htop` show processes contributing to load. `nproc` reports the number of processing units. `vmstat` reports run and block queues.

Implementation differences. POSIX does not standardise `uptime`; it comes from the `procps` package on Linux and from BSD utilities elsewhere. GNU `uptime` provides `-p`, `-s`, `-V`, and `-h`. BSD `uptime` typically supports `-s` and a different set of flags, and may not have `-p`. BusyBox `uptime` supports `-p` in many builds but not `-s`. The default output format is similar across Linux and BSD but the alignment varies.

---

## free

Purpose. `free` displays the amount of free and used memory in the system, including physical RAM and swap space. It reads values from `/proc/meminfo` and presents them in a table. It helps answer whether a machine is under memory pressure, which can cause slowness or out-of-memory process kills.

Syntax.

```text
free [OPTION]...
```

Important options.

- `-h` / `--human`: print sizes in human-readable units such as `Mi` and `Gi`.
- `-b` / `--bytes`: print sizes in bytes.
- `-k` / `--kibi`: print sizes in kibibytes, the default.
- `-m` / `--mebi`: print sizes in mebibytes.
- `-g` / `--gibi`: print sizes in gibibytes.
- `-t` / `--total`: add a total row combining RAM and swap.
- `-s N` / `--seconds=N`: update every N seconds, similar to `watch`.
- `-c N` / `--count=N`: with `-s`, stop after N updates.
- `-l` / `--lohi` (GNU): show separate low and high memory statistics, relevant on 32-bit systems.
- `-w` / `--wide` (GNU): split buffers and cache into separate columns, giving a clearer picture on modern kernels.

Arguments. None.

Privileges. No special privileges.

Expected output (illustrative). A human-readable output might look like:

```text
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       1.1Gi       612Mi        45Mi       2.1Gi       2.4Gi
Swap:          2.0Gi          0B       2.0Gi
```

The `available` column is the most useful estimate of memory that can be given to new applications without swapping. The `buff/cache` column counts memory used for buffers and page cache, which the kernel can reclaim when needed, so a low `free` value alone does not mean the system is short of memory.

Practical examples.

```bash
free -h
free -m
free -ht
free -h -s 2 -c 5
cat /proc/meminfo | head -20
```

The last command shows the raw values that `free` formats, including detailed fields such as `MemAvailable` and `SwapCached`.

Common errors.

- Treating low `free` as a problem: Linux uses spare memory for cache, so focus on `available` instead.
- Ignoring swap usage: growing swap use can indicate memory pressure even when RAM appears partly free.
- Using `-m` and expecting megabytes: the output is mebibytes, which is close but not identical.
- Confusing `-g` on small systems: values may show as zero because they round down.

Security implications. Memory exhaustion can be both a symptom and a weapon. A process that consumes all RAM may be a runaway application or a denial-of-service payload; combined with `ps` and `top`, `free` helps identify the cause. Some malware deliberately allocates memory to evade analysis or to disrupt a host. In labs, watch memory when running multiple virtual machines or capture tools, because exhaustion can corrupt experiments. Monitoring `available` memory over time is a simple capacity and integrity check.

Verification. Compare with `cat /proc/meminfo` for raw values and with `vmstat -s` for a summary. On cgroup-aware systems, container memory limits may mean `free` reports host memory rather than the container's limit; check `/sys/fs/cgroup/memory.max` inside containers.

Related commands. `vmstat` reports memory, processes, and I/O over time. `top` and `htop` show per-process memory use. `cat /proc/meminfo` is the raw source. `swapon -s` shows swap devices. `ps` can rank processes by memory.

Implementation differences. GNU `free` is part of `procps` and supports all the options listed. BSD `free` (FreeBSD) exists in recent versions but uses different options, often `-h`, `-b`, `-k`, `-m`, `-g`, and `-t`, without GNU's `-w` or `-l`. On macOS, use `vm_stat` and `memory_pressure` instead. BusyBox `free` supports `-b`, `-k`, `-m`, `-h`, `-t`, `-s`, and `-c` in typical builds. Column names and the presence of `available` depend on kernel version.

---

## df

Purpose. `df` reports disk space usage for mounted filesystems. The name stands for "disk free". It shows total size, used space, available space, usage percentage, and mount point for each filesystem, which is essential before installing software, capturing traffic, or storing logs.

Syntax.

```text
df [OPTION]... [FILE]...
```

Important options.

- `-h` / `--human-readable`: print sizes in human-readable units.
- `-H` / `--si`: use powers of 1000 instead of 1024, so `1G` means one gigabyte.
- `-T` / `--print-type`: include the filesystem type column, such as `ext4` or `tmpfs`.
- `-i` / `--inodes`: report inode usage instead of block usage. Running out of inodes can prevent file creation even when space remains.
- `-a` / `--all`: include filesystems with zero blocks, such as virtual filesystems.
- `-t TYPE` / `--type=TYPE`: show only filesystems of the given type.
- `-x TYPE` / `--exclude-type=TYPE`: exclude filesystems of the given type.
- `--total` (GNU): add a total row.
- `-P` / `--portability`: use the POSIX output format, which keeps long device names on one line.
- `--output=FIELD_LIST` (GNU): choose exactly which columns to print, such as `source,target,used,avail,pcent`.

Arguments. Optional file or directory paths. When paths are given, `df` reports the filesystem that contains each one. With no arguments, it reports all mounted filesystems.

Privileges. No special privileges for normal reporting. Some filesystems may not be readable without elevated rights, but the usage figures are generally available.

Expected output (illustrative). A human-readable listing might look like:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        20G  7.3G   12G  39% /
tmpfs           1.9G     0  1.9G   0% /dev/shm
/dev/sdb1       100G   45G   55G  45% /mnt/data
```

Practical examples.

```bash
df -h
df -hT
df -i
df -h /var/log
df -h -x tmpfs -x devtmpfs
df --output=source,target,pcent
```

The `/var/log` example reports only the filesystem holding that directory, which is useful when deciding whether a logging job has room. Checking both `-h` and `-i` is good practice because either blocks or inodes can run out.

Common errors.

- Confusing `df` with `du`: `df` reports filesystem-level space, while `du` reports space used by a directory tree. They can disagree because of deleted-but-open files, reserved blocks, or files in other mounts.
- Forgetting `-h` and trying to interpret raw 1K-block counts.
- Running out of inodes: `df -h` looks fine but file creation fails with "No space left on device". Check `df -i`.
- Long device names breaking columns: use `-P` for a stable single-line format in scripts.
- Virtual filesystems cluttering output: exclude them with `-x tmpfs -x devtmpfs` or use `-t` to include only real filesystems.

Security implications. Disk capacity is an operational security concern: a full disk can stop logging, which blinds detection, and can cause database corruption. Attackers sometimes fill disks deliberately as a denial-of-service tactic, and ransomware may consume space during encryption. Monitoring `df` output is therefore part of defense. Capturing packet traces and saving tool output can quickly consume space, so check capacity before labs. Be cautious with the `--output` option in scripts, as column availability differs by version.

Verification. Cross-check with `du -sh /` for an approximate directory total, understanding they measure different things. Use `lsblk` and `findmnt` to confirm which device backs a mount point. Check for deleted-but-open files with `lsof | grep deleted` when `df` and `du` disagree significantly.

Related commands. `du` measures directory-level usage. `lsblk` lists block devices. `findmnt` shows mounted filesystems. `mount` manages mounts. `stat -f` reports filesystem metadata for one path. `lsof` finds open deleted files.

Implementation differences. POSIX specifies `-k`, `-P`, `-t`, and `-x` but not `-h` or `-T`. GNU adds `-h`, `-H`, `-i`, `-a`, `--total`, `--output`, and long options. BSD `df` supports `-h`, `-H`, `-i`, `-k`, `-t`, `-x`, and `-T` in recent versions but not GNU's `--output`. BusyBox `df` supports `-h`, `-k`, `-m`, `-i`, `-t`, `-x`, and `-P` in typical builds. The set of virtual filesystems shown by default differs between systems.

---

## du

Purpose. `du` estimates file and directory space usage by walking a directory tree and summing the sizes reported in file metadata. The name stands for "disk usage". It answers "which directory is eating the disk?", the question you ask after `df` tells you a filesystem is nearly full.

Syntax.

```text
du [OPTION]... [FILE]...
```

Important options.

- `-h` / `--human-readable`: print sizes in human-readable units.
- `-s` / `--summarize`: display only a total for each argument instead of every subdirectory.
- `-a` / `--all`: include files as well as directories instead of only directories.
- `-c` / `--total`: add a grand total line.
- `-d N` / `--max-depth=N` (GNU): show totals only for directories up to N levels deep. `-d 1` is a common choice.
- `--exclude=PATTERN` (GNU): skip files and directories matching PATTERN.
- `-x` / `--one-file-system`: do not cross filesystem boundaries, which avoids counting separate mounts under a directory.
- `-S` / `--separate-dirs`: do not include subdirectory sizes in a parent's total, so each line reflects only that directory's own files.
- `-L` / `--dereference`: follow symbolic links when computing sizes. By default `du` does not follow them.
- `--apparent-size`: report apparent file size rather than disk block usage. Sparse files, which have holes that consume no blocks, show a large apparent size but small disk usage.
- `-b` / `--bytes` (GNU): equivalent to `--apparent-size --block-size=1`.
- `--time` (GNU): show the modification time of the most recently changed file in each directory.

Arguments. One or more files or directories. With no argument, `du` summarises the current directory.

Privileges. Reading directory metadata requires search permission. Unreadable subdirectories produce warnings on standard error but do not necessarily stop the walk.

Expected output (illustrative). A `du -h --max-depth=1 /var` output might look like:

```text
4.0K    /var/tmp
12M     /var/cache
220M    /var/log
240M    /var
```

The last line is the total for the argument, and the earlier lines are immediate subdirectories. Exact sizes depend on the system.

Practical examples.

```bash
du -sh /home/student
du -h --max-depth=1 /var | sort -h
du -ah /tmp/lab | sort -h | tail -20
du -sh --exclude='*.log' /var/log
du -xhd1 /
du --apparent-size -sh sparsefile
```

The second example is the classic "find the big directory" command: summarise each immediate child of `/var`, then sort by human-readable size. The third lists all files and directories under a lab path and shows the twenty largest.

Common errors.

- Confusing apparent size with disk usage: sparse files and filesystem compression cause differences. Use `--apparent-size` deliberately.
- Using `du -sh *` in a directory with hidden files: the glob misses dotfiles. Use `du -sh .[!.]* *` or `du -h --max-depth=1 .`.
- Seeing permission warnings: redirect standard error if you only want usable numbers, but record what was skipped.
- Very slow scans on large trees: `du` must stat every file. Limit depth or exclude caches where possible.
- Hard links counted once per invocation: `du` avoids double-counting files that are hard-linked and already seen in the same run.

Security implications. `du` is read-only and helps detect unexpected growth, such as a large unknown directory that may hold dropped tools, captured data, or logs an attacker is generating. In incident response, identifying recently modified large files with `--time` can highlight payloads. Be careful when scanning directories that contain sensitive data, because the output reveals directory names and sizes. Running `du` across mounted network filesystems can be slow and may affect their performance, so use `-x` to stay on one filesystem.

Verification. Compare a summary with `df` for the same filesystem, understanding that `du` counts files while `df` reports allocated blocks and reserved space. Recheck a suspicious directory with `ls -lh` and `stat` for individual files. Cross-check with `ncdu` if installed for an interactive view.

Related commands. `df` reports filesystem-level capacity. `ncdu` provides an interactive disk usage browser. `lsblk` and `findmnt` show mounts. `stat` reports per-file block usage. `find -size` locates files above a threshold. `du` is not a substitute for quota tools such as `quota`.

Implementation differences. GNU `du` supports `-d`, `--exclude`, `--apparent-size`, `--time`, `-b`, and `--files0-from`. BSD `du` supports `-h`, `-s`, `-a`, `-c`, `-d`, `-x`, `-S`, and `-L` in recent versions, but the depth option is `-d` there too, while older systems used `-d` or a different form. BusyBox `du` supports `-h`, `-s`, `-a`, `-c`, `-d`, `-x`, `-L`, and `-k` in typical builds but omits `--time` and `--exclude`. The `-b` flag means bytes on GNU du but has a different meaning on some BSD versions, so prefer `--apparent-size --block-size=1` when portability matters.

---

## Cross-cutting notes for this group

Building an inventory. A useful first pass on a new lab machine is `uname -a`, `hostnamectl`, `uptime -p`, `free -h`, `df -hT`, and `du -sh /home`. Record the results as a baseline so later changes are noticeable. This is a routine step in both administration and authorized penetration testing.

Read-only by design. None of these commands modifies the system, so they are safe on production hosts and evidence copies. Their output can still be sensitive: hostnames, machine IDs, and directory names reveal structure that should not be shared carelessly.

Kernel interfaces. Several commands read from `/proc` and `/sys`, virtual filesystems that expose kernel data as files. Reading `/proc/meminfo` or `/proc/uptime` directly is a good way to understand what the tools are formatting.

Authorized-lab framing. All examples are safe in any environment. The security interpretations are meant for hosts you own or are authorized to assess. Use private lab ranges such as `192.168.56.0/24` when these commands are part of a network-lab exercise.

## Related commands

- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for investigating load and memory pressure revealed here.
- [[Identity-id-whoami-who-w-groups]] for the user counts shown by `uptime`.
- [[Service-Commands]] for systemd utilities related to `hostnamectl`.
- [[Navigation-pwd-ls-cd]] for moving to directories you want to measure with `du`.

## References

- [Linux man-pages: uname(2)](https://man7.org/linux/man-pages/man2/uname.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: uname invocation](https://www.gnu.org/software/coreutils/manual/html_node/uname-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [systemd documentation: hostnamectl](https://www.freedesktop.org/software/systemd/man/latest/hostnamectl.html) — systemd project, current. Accessed 2026-11-25.
- [procps-ng documentation](https://gitlab.com/procps-ng/procps) — procps-ng contributors, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: df invocation](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: du invocation](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [Linux kernel documentation: proc filesystem](https://www.kernel.org/doc/html/latest/filesystems/proc.html) — Linux kernel contributors, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
