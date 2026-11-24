---
title: Process and Kernel Information - top, htop, ps, lsof, vmstat, iostat, dmesg
aliases:
  - top command
  - htop command
  - ps command
  - lsof command
  - vmstat command
  - iostat command
  - dmesg command
tags:
  - linux
  - command-reference
  - processes
  - monitoring
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process and Kernel Information: top, htop, ps, lsof, vmstat, iostat, dmesg

> [!info]+ Key idea
>
> `ps` takes a snapshot of processes, `top` and `htop` show them live, `lsof` lists open files and sockets, `vmstat` and `iostat` report memory and I/O over time, and `dmesg` reads kernel messages. Together they let you see what a machine is actually doing.

A process is an instance of a running program, with its own address space, file descriptors, and scheduling state. The kernel maintains a process table, and these commands read it in different ways. Understanding processes is central to security: malicious activity almost always appears as a process, an open socket, or a kernel warning.

A file descriptor is a number the kernel uses to refer to an open file, socket, or pipe on behalf of a process. Standard input, output, and error are descriptors 0, 1, and 2. Because network connections are represented as sockets and sockets are file descriptors, `lsof` can show which process owns a listening port.

```mermaid
flowchart TD
    PT["Kernel process table"] --> PS["ps snapshot"]
    PT --> TOP["top and htop live view"]
    FD["File descriptors and sockets"] --> LSOF["lsof open files"]
    K["Kernel counters and ring buffer"] --> VM["vmstat and iostat"]
    K --> DM["dmesg kernel messages"]
```

The diagram groups the commands by data source. Snapshot and live process views read the process table, lsof reads descriptor information, and the remaining commands read kernel counters and the kernel message buffer.

---

## top

Purpose. `top` displays a live, continuously updating view of running processes, sorted by CPU usage by default. It shows system summary information such as uptime, load average, task counts, CPU states, memory, and swap, plus a table of processes. It is the traditional first tool to run when a machine is slow.

Syntax.

```text
top [OPTION]...
```

Important options.

- `-d N` / `--delay=N`: set the update interval in seconds.
- `-p PID` / `--pid=PID`: monitor only the given process ID. Multiple `-p` options can be combined.
- `-u USER` / `--user=USER`: show only processes owned by USER.
- `-b` / `--batch`: run in batch mode, writing output in a form suitable for logging or piping. Useful for automation.
- `-n N` / `--iterations=N`: with `-b`, stop after N updates.
- `-H` / `--threads`: show individual threads rather than only processes.
- `-o FIELD` / `--sort=FIELD`: choose the initial sort field, for example `%MEM`.
- `-c` / `--command-line`: show the full command line rather than only the program name.

Interactive keys. Press `q` to quit, `P` to sort by CPU, `M` to sort by memory, `T` to sort by cumulative time, `1` to show each CPU core separately, `k` to send a signal to a process, `u` to filter by user, `h` for help, and `Space` to refresh immediately.

Arguments. None in the usual case; options control which processes are shown.

Privileges. Any user can run `top` and see their own processes. Root sees all processes; ordinary users see limited details for processes owned by others. Sending signals with `k` requires ownership or root.

Expected output (illustrative). The header of a `top` session looks like:

```text
top - 09:55:10 up  3:30,  2 users,  load average: 0.15, 0.10, 0.08
Tasks: 210 total,   1 running, 209 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.5 us,  0.8 sy,  0.0 ni, 96.5 id,  0.1 wa,  0.0 hi,  0.1 si,  0.0 st
MiB Mem :   3956.2 total,    620.1 free,   1100.4 used,   2235.7 buff/cache
```

The `us` field is user CPU time, `sy` is system CPU time, `id` is idle, and `wa` is time waiting for I/O. A high `wa` value suggests disk or network stalls rather than CPU-bound work.

Practical examples.

```bash
top
top -d 2
top -u student
top -b -n 1 > /tmp/top-snapshot.txt
top -p 1234
```

Batch mode with a single iteration is the safe way to capture a snapshot into a file for later analysis without an interactive terminal.

Common errors.

- Running `top` in a script without `-b -n 1`: it never exits and produces control characters. Always use batch mode for automation.
- Misreading `%MEM`: it is a percentage of total physical memory, not of free memory.
- Expecting to kill any process with `k`: permission checks still apply.
- High CPU shown for `top` itself on a very small interval: the tool's own overhead becomes significant.
- Zombie processes appearing: a zombie is a process that has exited but whose parent has not reaped it. A small number is normal; many indicate a bug in a parent process.

Security implications. `top` reveals running processes, command lines (with `-c`), and ownership, which is valuable for spotting unexpected binaries, crypto-miners, or reverse shells. Attackers use process listings to identify security tools and to check whether their own processes are visible. Because command lines may contain passwords or tokens passed as arguments, `top -c` output can leak credentials; treat saved snapshots as sensitive. In a lab, watch for unfamiliar processes after running a suspicious sample, and record a baseline first.

Verification. Cross-check a process with `ps -fp PID` for its full command line, and with `lsof -p PID` for its open files. Confirm CPU and memory figures with `vmstat` and `free`. For a single snapshot, compare with `ps aux --sort=-%cpu | head`.

Related commands. `htop` is a more user-friendly interactive alternative. `ps` takes static snapshots. `lsof` shows open files. `vmstat` and `iostat` provide counter-based views. `kill` sends signals. `pkill` and `killall` kill by name.

Implementation differences. The classic `top` comes from the `procps` package on Linux, with a different implementation on BSD and macOS. GNU/procps `top` supports `-d`, `-p`, `-u`, `-b`, `-n`, `-H`, `-o`, and `-c`. BSD `top` supports `-d`, `-p`, `-u`, and batch-like modes with different flags. BusyBox `top` is much simpler, often supporting only `-d`, `-n`, and `-p`, with a reduced interactive key set and no `-b`. The columns shown also differ; field names and sort keys are not fully portable.

---

## htop

Purpose. `htop` is an interactive process viewer that improves on `top` with colour, mouse support, scrollable process lists, tree view, and easier killing and filtering. It is not installed by default on many minimal systems but is available from standard repositories. Its purpose is the same: real-time visibility into processes and resource use.

Syntax.

```text
htop [OPTION]...
```

Important options.

- `-d N` / `--delay=N`: set the update delay in tenths of a second in older versions and microseconds in newer ones; check `htop --help` for the version-specific unit.
- `-p PID[,PID...]` / `--pid=...`: show only the listed process IDs.
- `-u USER` / `--user=USER`: show only processes owned by USER.
- `-s FIELD` / `--sort=FIELD`: choose the sort column, such as `PERCENT_CPU` or `PERCENT_MEM`.
- `-t` / `--tree`: show processes in a tree so parent-child relationships are visible.
- `-H` / `--highlight-changes`: highlight processes that changed since the last update.
- `-F FILTER` / `--filter=FILTER`: filter processes by a string in their command line.
- `--no-color` / `--no-colour`: disable colours, useful when output is redirected.
- `-C` / `--no-uchange`: an older option related to user-change highlighting; check local help.

Interactive keys. `F2` opens setup, `F3` searches, `F4` filters, `F5` toggles tree view, `F6` chooses the sort column, `F7` and `F8` adjust priority, `F9` sends a signal, `F10` or `q` quits. Arrow keys and the mouse navigate; the function keys are shown in a legend at the bottom.

Arguments. None normally; options restrict the view.

Privileges. Any user can run it for their own processes. Root sees everything. Actions such as sending signals respect normal permission checks.

Expected output (illustrative). `htop` is a full-screen coloured interface, not a fixed text block. A representative header shows CPU bars per core, memory and swap bars, and summary values such as:

```text
 1  [|||||          12.5%]   Tasks: 210, 430 thr; 1 running
 2  [||             4.0%]   Load average: 0.15 0.10 0.08
 Mem[||||||||||    1.10G/3.87G]
 Swp[                 0K/2.00G]
```

Practical examples.

```bash
htop
htop -t
htop -u student
htop -p 1234,1235
htop -s PERCENT_MEM
```

The tree view is especially useful for understanding which parent launched a suspicious child, for example a web server process spawning an unexpected shell.

Common errors.

- `htop: command not found`: install it from the distribution repository, for example `sudo apt install htop` or `sudo dnf install htop`.
- Unreadable colours on a dark or light terminal: use the setup screen to change the colour scheme, or start with `--no-color`.
- Confusing the delay units between versions: check `htop --help` rather than assuming.
- Expecting htop to be scriptable: it is interactive. Use `top -b -n 1` or `ps` for automation.
- Sending the wrong signal: the F9 menu offers several signals; `SIGTERM` (15) is polite, `SIGKILL` (9) is forceful and cannot be caught.

Security implications. `htop` gives deep visibility into process trees, command lines, and open files (through its details panel), which helps detect malicious processes and persistence mechanisms such as a parent process repeatedly respawning a child. As with `top`, command lines may contain secrets, so avoid sharing screenshots of production sessions. Attackers may install htop or similar tools on a compromised host for convenience, so an unfamiliar monitoring tool is not by itself evidence of compromise. Use htop in authorized labs to practise identifying and terminating a test process.

Verification. Confirm a process identity with `ps -fp PID` and inspect its open files with `lsof -p PID`. Compare resource figures with `top` and `vmstat`. After killing a process, verify it is gone with `ps -p PID`.

Related commands. `top` is the widely available alternative. `ps` for snapshots. `pstree` shows process ancestry in text form. `atop` and `bpytop` are other monitors. `kill` and `pkill` send signals.

Implementation differences. `htop` is a single cross-platform project (htop-dev) available on Linux, FreeBSD, and macOS, so behaviour is more consistent than `top`. Option names such as `--sort` and `--filter` are stable in recent releases, but the `-d` unit changed across versions, so verify locally. BusyBox does not include htop. Minimal container images usually omit it.

---

## ps

Purpose. `ps` reports a snapshot of currently running processes. Unlike `top`, it prints once and exits, which makes it ideal for scripts and for capturing evidence. It can show process IDs, parent process IDs, owners, CPU and memory usage, states, start times, and command lines.

Syntax. `ps` accepts three styles of options, which is a frequent source of confusion:

```text
ps [UNIX options]
ps [-] [BSD options]
ps [--] [GNU long options]
```

Important options.

- `-e` or `-A`: select every process.
- `-f` / `-F`: full-format listing, showing parent process ID (PPID), start time, and command line.
- `-l`: long format with process state and priority fields.
- `-u USER` or `-U USER`: select processes owned by USER.
- `-p PID`: select a specific process ID.
- `-C COMMAND`: select processes by command name.
- `--sort FIELD`: sort by a field, for example `--sort=-%cpu` for descending CPU.
- `-o FORMAT` / `-o FIELD1,FIELD2`: choose exactly which columns to print. Common fields are `pid`, `ppid`, `user`, `stat`, `%cpu`, `%mem`, `etime`, `cmd`, and `comm`.
- `--forest` or `f`: draw a tree of parent-child relationships.
- `-T`: show threads as well as processes.
- BSD-style `aux`: `a` shows processes of all users, `u` gives a user-oriented format, and `x` includes processes without a controlling terminal. `ps aux` is the most widely recognised invocation.
- `--ppid PID`: select children of a given process.

Arguments. Options select what to show; `ps` takes no file arguments.

Privileges. Any user can list their own processes. Root sees all. Without root, details for other users' processes may be limited.

Expected output (illustrative). A `ps -ef` listing has columns like:

```text
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 Nov24 ?        00:00:02 /sbin/init
student     1240    1238  0 09:10 pts/0    00:00:00 bash
student     1310    1240  1 09:20 pts/0    00:00:01 ps -ef
```

The PPID column shows the parent. Process 1 is the init process, usually systemd on modern distributions. A `ps aux` listing uses slightly different column names and orders, including `%CPU`, `%MEM`, and `STAT`.

Practical examples.

```bash
ps -ef
ps aux
ps -ef --forest
ps -p 1234 -o pid,ppid,user,stat,cmd
ps aux --sort=-%mem | head -10
ps -u student
ps -C sshd -o pid,ppid,cmd
```

The custom-format example is the most useful in scripts because it produces predictable columns. The `--forest` example reveals process ancestry, which helps trace a suspicious child back to its parent.

Common errors.

- Mixing option styles incorrectly, such as `ps -aux` on a BSD-influenced system: on GNU `ps`, `-aux` is interpreted differently from `aux` and may warn. Prefer `ps aux` or `ps -ef` consistently.
- Expecting the same columns from `ps aux` and `ps -ef`: they use different format presets.
- Assuming `ps` shows everything in a container: it shows only processes visible in the container's PID namespace, which may be a subset of the host's processes.
- Parsing the default output in scripts: use `-o` with explicit fields instead.
- Missing short-lived processes: a snapshot can miss a process that starts and exits between samples. Use `top`, auditing, or repeated sampling.

Security implications. `ps` is a core detection tool: unexpected processes, odd parent-child relationships, and command lines containing network addresses or decoding commands can indicate compromise. Attackers use `ps` to enumerate security agents and to verify their own payloads. Because command lines can contain passwords passed as arguments, `ps aux` output may leak secrets. In containers, process visibility is limited by namespaces, so a defender must also check the host. Record a baseline process list in your lab so changes stand out.

Verification. Cross-check with `top` for a live view and with `lsof -p PID` for files and sockets. Use `/proc/PID/cmdline` for the exact command line of a process on Linux; the bytes are NUL-separated. Confirm that a killed process is gone with `ps -p PID`.

Related commands. `top` and `htop` for live views. `pstree` for a graphical process tree. `lsof` for open descriptors. `kill` and `pkill` for signalling. `/proc` is the Linux source of process data. `pgrep` finds process IDs by name.

Implementation differences. GNU `ps` (procps) accepts UNIX, BSD, and GNU long options as shown. BSD `ps` uses BSD-style options by default, supports `-ef` for compatibility, and has different default columns. BusyBox `ps` typically supports `ps`, `ps -ef`, `ps aux`-like forms, and a limited `-o` set. The `STAT` column uses single-letter codes such as `R` for running, `S` for sleeping, `Z` for zombie, and `T` for stopped; a trailing `s` means session leader and `<` means high priority. These codes are consistent across implementations.

---

## lsof

Purpose. `lsof` lists open files for processes. On Unix, the phrase "open files" includes regular files, directories, devices, pipes, and network sockets, because all are represented through file descriptors. This makes `lsof` the go-to tool for answering "which process is using this file?" and "which process is listening on this port?".

Syntax.

```text
lsof [OPTION]... [NAME]
```

Important options.

- `-i` / `-iADDRESS`: list internet sockets. `-iTCP`, `-iUDP`, `-i:PORT`, and `-i@HOST` refine the selection.
- `-p PID` / `-p ^PID`: list files opened by a process, or exclude a process with the caret form.
- `-u USER`: list files opened by USER.
- `NAME`: list processes that have the named file open.
- `+D DIR` / `+d DIR`: search recursively or non-recursively for open files under DIR.
- `-t` / `--terse`: print only process IDs, which is convenient for scripting.
- `-n`: do not resolve network numbers to names, which speeds up output and avoids DNS queries.
- `-P`: do not convert port numbers to service names.
- `-a`: AND the selection criteria together instead of OR-ing them. Without `-a`, multiple selection options are combined with OR.
- `-r N` / `+r N`: repeat the listing every N seconds, with `+r` stopping when no open files are found.
- `-c COMMAND`: select processes whose command name begins with COMMAND.
- `-F FORMAT`: produce machine-readable output with one field per line.

Arguments. Optional file names or selection options. With just `lsof`, every open file of every process is listed, which is a very large output.

Privileges. Any user can list their own processes' files. Root is needed for a complete system view; ordinary users see limited information about other users' processes and receive warnings that some files could not be inspected.

Expected output (illustrative). A port query might produce a line like:

```text
COMMAND   PID    USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
sshd      842    root    3u  IPv4  31234      0t0  TCP *:22 (LISTEN)
```

The FD column is the file descriptor; `3u` means descriptor 3 opened for read and write. The NAME column shows the socket or file path.

Practical examples.

```bash
lsof -i :22
lsof -iTCP -sTCP:LISTEN -n -P
lsof -p 1234
lsof /var/log/auth.log
lsof +D /tmp/lab
lsof -u student -a -i
lsof -t -i :8080
```

The last example prints only the PID of whatever listens on port 8080, which can be fed into another command. The `-n -P` combination avoids name resolution and is important when you do not want `lsof` to generate DNS traffic while you are analysing a host.

Common errors.

- `lsof: command not found`: install it from the distribution repository, for example `sudo apt install lsof`.
- Permission warnings about other users' processes: run with `sudo` for a complete view.
- Slow output when name resolution is enabled: add `-n -P`.
- Misunderstanding multiple selection options: without `-a`, `lsof -u student -i` shows files matching either criterion, not both. Add `-a` for the intersection.
- A file shown as deleted but still open: the process holds a descriptor to an unlinked file. Disk space is not freed until the descriptor closes; this explains `df` and `du` disagreements.

Security implications. `lsof` exposes which files and sockets processes use, making it valuable for detecting reverse shells (an unexpected process with an outbound socket), data exfiltration (a process holding a sensitive file open), and rogue listeners. Attackers use it for the same reconnaissance. Because `lsof` can enumerate open files across the system, restrict its use to authorized hosts. On systems with SELinux or strict ptrace settings, some information may be hidden. When investigating, prefer `-n -P` to avoid altering DNS caches or generating network traffic that could affect the evidence.

Verification. Cross-check a listening port with `ss -ltnp` and a process ID with `ps -fp PID`. Confirm a deleted-but-open file with the `(deleted)` marker in the NAME column and check space with `df`. Use `/proc/PID/fd/` on Linux as an independent source.

Related commands. `ss` and `netstat` show sockets. `fuser` identifies processes using a file or socket. `ps` lists processes. `find` searches files. `pstree` shows ancestry. `/proc/PID/fd` is the Linux interface behind lsof.

Implementation differences. `lsof` is a portable tool available on GNU/Linux, BSD, macOS, and Solaris, with implementation-specific columns. BusyBox does not include lsof; on minimal systems use `/proc/*/fd` and `ss` instead. Option letters such as `-i`, `-p`, `-u`, `-n`, `-P`, `-t`, and `-a` are broadly consistent. FreeBSD's `lsof` may require the `lsof` package and shows IPv6 information slightly differently. The `-sTCP:LISTEN` state filter is common to recent versions.

---

## vmstat

Purpose. `vmstat` reports information about processes, memory, paging, block I/O, traps, and CPU activity. The name stands for "virtual memory statistics". When given an interval, it samples repeatedly, which makes it useful for spotting trends that a single snapshot misses.

Syntax.

```text
vmstat [OPTION]... [DELAY [COUNT]]
```

Important options.

- `DELAY`: the interval in seconds between reports. With no delay, `vmstat` prints one report averaged since boot.
- `COUNT`: the number of reports to produce. Without a count but with a delay, it runs until interrupted.
- `-a` / `--active`: show active and inactive memory instead of buffers and cache.
- `-f` / `--forks`: show the number of forks since boot.
- `-s` / `--stats`: display a summary table of events and memory statistics.
- `-d` / `--disk`: display disk statistics.
- `-p PARTITION` / `--partition=PARTITION`: display detailed statistics for a partition.
- `-S UNIT` / `--unit=UNIT`: choose the unit for memory and swap columns, with `k` (default, 1000 bytes), `K` (1024), `m`, and `M`.
- `-t` / `--timestamp`: add a timestamp column, useful when correlating with logs.
- `-w` / `--wide` (procps): use wide output so long field names are not truncated.

Arguments. Optional delay and count as described.

Privileges. No special privileges for basic statistics.

Expected output (illustrative). A sampled report looks like:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 612340 102400 2100200    0    0     2     5  120  240  3  1 95  1  0
```

Key columns: `r` is the number of runnable processes, `b` is processes in uninterruptible sleep (usually waiting for I/O), `si` and `so` are memory swapped in and out, `bi` and `bo` are blocks received and sent, `us` and `sy` are user and system CPU time, and `wa` is I/O wait.

Practical examples.

```bash
vmstat
vmstat 2 5
vmstat -a 1
vmstat -s
vmstat -d
vmstat 1 -t
```

The `vmstat 2 5` form produces five samples two seconds apart, which is ideal for capturing a short burst of activity without leaving a process running.

Common errors.

- Reading the first sampled row as current: the first row of a sampled run is averages since boot, and later rows are interval values. This is a classic mistake.
- Confusing units: the default block size depends on the kernel, commonly 1024 bytes. Use `-S` to make units explicit.
- Expecting `si`/`so` to be zero on all healthy systems: some swapping is normal, but sustained non-zero values indicate pressure.
- Interpreting a high `r` without knowing the core count: compare with `nproc`.
- Running `vmstat` continuously and forgetting to stop it: use a count or press `Ctrl+C`.

Security implications. Sustained changes in run queue, swap activity, or I/O wait can indicate a denial-of-service condition, runaway malware, or an attacker copying large amounts of data. `vmstat -f` shows fork counts, which can reveal a fork bomb. Because it samples over time, vmstat is better than a single snapshot at detecting bursts. In labs, use it while running a controlled workload to learn the normal signature of each resource type. Record baselines so deviations are meaningful.

Verification. Cross-check memory with `free -m`, CPU with `top`, and disk activity with `iostat`. Use `-t` timestamps to align samples with log entries. Compare with values in `/proc/stat` and `/proc/meminfo`.

Related commands. `iostat` focuses on devices. `free` for a memory snapshot. `top` and `htop` for per-process detail. `mpstat` for per-CPU statistics. `sar` for historical data collection.

Implementation differences. procps `vmstat` on Linux supports `-a`, `-f`, `-s`, `-d`, `-p`, `-S`, `-t`, and `-w`. BSD `vmstat` has a different column set and options such as `-w` for wait channels rather than wide output, and `-z` to omit zero columns. BusyBox `vmstat` supports a limited form, often only the delay and count arguments with a reduced column set. The meaning of columns is broadly similar for `r`, `b`, memory, and CPU, but exact names differ.

---

## iostat

Purpose. `iostat` reports CPU statistics and input/output statistics for devices and partitions. It is part of the `sysstat` package. By watching transfer rates and utilisation over time, you can tell whether an application is limited by disk performance and whether a device is saturated.

Syntax.

```text
iostat [OPTION]... [DEVICE...] [DELAY [COUNT]]
```

Important options.

- `DELAY` and `COUNT`: interval in seconds and number of reports, like vmstat.
- `-c` / `--cpu`: show only the CPU report.
- `-d` / `--disk`: show only the device report.
- `-x` / `--extended`: show extended device statistics, including utilisation and service times. This is the most informative mode.
- `-k` / `--kilobytes` and `-m` / `--megabytes`: choose units for transfer counts instead of blocks or sectors.
- `-t` / `--timestamp`: print the time with each report.
- `-p DEVICE` / `--partition=DEVICE`: show statistics for a device and all its partitions. Use `-p ALL` for all devices.
- `-N` / `--nodename`: with device mapper names, show the mapped names.
- `-y` / `--omit-first`: omit the first report, which covers the period since boot and is often not useful.
- `-z` / `--zero`: omit devices with no activity during the interval.

Arguments. Optional device names, then optional delay and count. With no device, all devices are reported.

Privileges. No special privileges for reading statistics.

Expected output (illustrative). An extended report includes columns like:

```text
Device  r/s   rkB/s  rrqm/s  %rrqm  r_await rareq-sz  w/s   wkB/s  wrqm/s  %wrqm  w_await wareq-sz  util
sda     2.10  84.00   0.10   4.55   1.20   40.00  1.40  56.00   0.30  17.65   2.30   40.00  0.85
```

The `util` column is the percentage of time the device had requests outstanding. Values near 100 percent suggest saturation. `await` is the average time for requests, including queue time. High await with high util means a busy device; high await with low util may indicate a problem elsewhere such as a network storage path.

Practical examples.

```bash
iostat
iostat -x 2 5
iostat -xd -m 1
iostat -c 1 3
iostat -p ALL 2
iostat -xz 1
```

The `-xz 1` combination gives a clean live view of only active devices with utilisation figures, which is the most common interactive form.

Common errors.

- `iostat: command not found`: install the `sysstat` package.
- Reading the first report as current: as with vmstat, the first report averages since boot. Use `-y` to skip it.
- Confusing `-p` meaning across tools: in iostat, `-p` selects partitions, not process IDs.
- Interpreting `util` on virtual devices: percentages may not map cleanly to physical capacity in virtualised or network storage.
- Running with a very short interval: the overhead is small but the numbers become noisy.

Security implications. Unusual disk activity can indicate data exfiltration, log tampering, or ransomware encryption. A steady high write rate on an unexpected device is worth investigating with `lsof` and `ps` to find the responsible process. Attackers may generate I/O to overload storage as a denial-of-service tactic. In authorized labs, use iostat to observe the I/O signature of controlled file-copy or hashing workloads. Be careful when interpreting counters in containers, where device statistics may reflect host-wide activity.

Verification. Cross-check with `vmstat -d`, `sar -d` if sysstat data collection is enabled, and `/proc/diskstats`. Find the responsible process with `lsof` on the device or with `pidstat -d`. Confirm device names with `lsblk`.

Related commands. `vmstat` for a broader view. `pidstat -d` for per-process I/O. `iotop` for interactive per-process disk use. `lsblk` for device mapping. `sar` for historical trends. `df` for capacity.

Implementation differences. Linux `iostat` is part of sysstat and supports all the options listed. BSD systems do not ship GNU iostat; FreeBSD uses `iostat` with a different option set and column names, and macOS uses `iostat` with flags such as `-d`, `-n`, and `-w`. BusyBox does not include iostat. Because output columns differ substantially, scripts should avoid parsing the default header and instead use sysstat's `-o JSON` option where available.

---

## dmesg

Purpose. `dmesg` prints messages from the kernel ring buffer, a fixed-size area in kernel memory where the kernel records events such as hardware detection, driver loading, filesystem errors, and security messages. It is the first place to look after a crash, a device failure, or a kernel-level security event.

Syntax.

```text
dmesg [OPTION]...
```

Important options.

- `-f` / `--facility=LIST` (util-linux): filter by facility, for example `kern`, `user`, or `daemon`.
- `-l` / `--level=LIST` (util-linux): filter by log level, such as `err`, `warn`, `info`, and `debug`.
- `-n LEVEL` / `--console-level=LEVEL`: set the console log level, which controls what appears on the physical console. Requires root.
- `-c` / `--clear`: clear the ring buffer after reading. Requires root and destroys evidence, so avoid it on systems under investigation.
- `-C` / `--clear-complete`: clear only complete messages.
- `-T` / `--ctime`: print human-readable timestamps instead of seconds since boot.
- `-t` / `--notime`: omit timestamps.
- `-w` / `--follow`: wait for new messages and print them as they arrive, similar to `tail -f`.
- `-s SIZE` / `--buffer-size=SIZE`: use a larger buffer when reading, useful when messages are being overwritten quickly.
- `-x` / `--decode-level`: decode the facility and level names in the output.
- `-r` / `--raw`: print the raw messages as delivered by the kernel.

Arguments. None. Filtering is done with options and by piping into `grep`.

Privileges. Historically any user could read the ring buffer. Recent kernels restrict access with the `kernel.dmesg_restrict` sysctl; when enabled, root or the `systemd-journal` group is required. Clearing always requires root.

Expected output (illustrative). Kernel messages include a timestamp in seconds since boot and a message:

```text
[    1.234567] EXT4-fs (sda1): mounted filesystem with ordered data mode
[   12.345678] usb 1-2: new high-speed USB device number 3 using xhci_hcd
[  123.456789] eth0:Link Down
```

The exact messages depend entirely on hardware and drivers, so these are examples of format, not fixed output.

Practical examples.

```bash
dmesg | tail -30
dmesg -T | grep -i error
dmesg -l err,warn
dmesg -w
sudo dmesg -c
```

The last command clears the buffer and should only be run in a lab when you intentionally want to start a fresh capture. Preserve a copy first with `dmesg > dmesg-before.txt` if the messages matter.

Common errors.

- `dmesg: read kernel buffer failed: Operation not permitted`: the kernel restricts access. Use `sudo dmesg` or read `journalctl -k` if permitted.
- Timestamps shown as seconds since boot: add `-T` for wall-clock time, though the mapping can be approximate after suspend.
- Missing older messages: the ring buffer has finite size and overwrites old entries. Increase it with the `log_buf_len` kernel parameter if needed.
- Accidentally clearing the buffer with `-c`: this destroys evidence. Prefer reading into a file.
- Reading dmesg on a container: you see the host kernel's messages, which may reveal information about the host but not the container's own applications.

Security implications. The kernel ring buffer can contain evidence of security-relevant events: firewall rejections, SELinux or AppArmor denials, out-of-memory kills, suspicious USB device attachment, and driver errors. It is a useful source during incident response, but it is volatile and easily overwritten or cleared, so copy it to a file early. Attackers may clear dmesg to hide traces, making absence of messages not proof of absence of activity. The `dmesg_restrict` sysctl is a hardening measure that reduces information leakage to unprivileged users. Monitor for unexpected USB devices in high-security labs using dmesg or udev logs.

Verification. Cross-check with `journalctl -k` for the same kernel messages with better timestamp handling. With `-T`, compare timestamps with `uptime -s` and system logs. Confirm the state of the restriction with `sysctl kernel.dmesg_restrict`.

Related commands. `journalctl -k` reads the systemd journal's kernel messages. `sysctl` inspects kernel parameters. `lspci` and `lsusb` identify hardware. `tail -f /var/log/kern.log` on systems that persist kernel logs. `strace` traces a process's system calls.

Implementation differences. util-linux `dmesg` on GNU/Linux supports the options listed, including `-T`, `-w`, `-l`, `-f`, and `-x`. BusyBox `dmesg` supports a smaller set, often `-c`, `-n`, `-s`, and basic output, without `-T` or `-w`. BSD systems have a different `dmesg` with fewer options; the output is read from `/var/run/dmesg.boot`. The kernel restriction behaviour depends on kernel version and distribution, so `dmesg_restrict` may be 0 or 1 by default.

---

## Cross-cutting notes for this group

Choosing a tool. Use `ps` or `top -b -n 1` for a scriptable snapshot, `top` or `htop` for interactive investigation, `lsof` when the question involves a file or port, `vmstat` and `iostat` for trends over time, and `dmesg` for kernel-level events. Use more than one source when confirming a suspicion.

Sample over time. Single snapshots miss short-lived events. A pattern such as `vmstat 1 10` or `iostat -xz 1 10` gives a ten-second window that is often enough to catch a burst while remaining bounded.

Volatile evidence. Process lists, socket tables, and the kernel ring buffer disappear on reboot and can be altered by an attacker. Capture them to files with timestamps before making changes to a system under investigation.

Authorized-lab framing. All commands here are read-only except `dmesg -c` and signalling from within `top`/`htop`. Use them on hosts you own or are authorized to assess, and restrict live monitoring and process termination to lab systems. When analysing suspicious samples, snapshot the VM first.

## Related commands

- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for the baseline these tools extend.
- [[Network-ip-ss-ping-traceroute-tracepath]] for socket-level network inspection complementary to `lsof -i`.
- [[Job-Control-Commands]] for managing processes you start from the shell.
- [[Service-Commands]] for inspecting processes managed by systemd.

## References

- [procps-ng source and documentation](https://gitlab.com/procps-ng/procps) — procps-ng contributors, current. Accessed 2026-11-25.
- [Linux man-pages: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [htop documentation](https://htop.dev/) — htop-dev, current. Accessed 2026-11-25.
- [lsof documentation and FAQ](https://lsof.itap.purdue.edu/pub/tools/unix/lsof/FAQ) — Purdue University, current. Accessed 2026-11-25.
- [sysstat documentation](https://sebastien.godard.pagesperso-orange.fr/documentation.html) — Sebastien Godard, current. Accessed 2026-11-25.
- [util-linux dmesg manual](https://man7.org/linux/man-pages/man1/dmesg.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel documentation: dmesg and the kernel ring buffer](https://www.kernel.org/doc/html/latest/core-api/printk-basics.html) — Linux kernel contributors, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
