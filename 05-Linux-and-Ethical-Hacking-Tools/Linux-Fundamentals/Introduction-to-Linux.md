---
title: Introduction to Linux
aliases:
  - What is Linux
  - Linux Basics
tags:
  - linux
  - fundamentals
  - introduction
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Introduction to Linux

> [!info]+ Key idea
>
> Linux is a free, open-source operating system kernel that, combined with user-space programs, forms a complete operating system used on servers, desktops, embedded devices, and security labs. Understanding it from the command line upward is the foundation for everything in this textbook.

## What Linux actually is

The word Linux is used in two related ways. Strictly, Linux is a kernel: the central piece of software that runs directly on the hardware and manages the CPU, memory, storage, and devices. A kernel on its own is not something a person can use interactively. To get a working operating system, the kernel is combined with a collection of user-space programs such as a shell, a C library, device utilities, compilers, and system services. Most of those programs come from the GNU project, which is why many people prefer the name GNU/Linux. This distinction is explored in [[GNU-and-Linux]] and [[Linux-Kernel]].

For a learner, the practical definition is simpler: Linux is an operating system that behaves in a consistent, scriptable, transparent way. Its behaviour is documented, its source code is readable, and its command-line tools can be chained together. Those properties are exactly why it is the default platform for cybersecurity professionals.

> [!note]+ Why this matters for cybersecurity
>
> Almost every security tool in this textbook runs on Linux, relies on Linux system calls, and exposes its results as text that can be parsed. If you understand how Linux starts programs, manages processes, opens files, and separates privileges, you can understand both how tools work and how attackers abuse the same mechanisms.

## A short history in one paragraph

Linux began in 1991 when Linus Torvalds, then a student in Finland, wrote a small kernel and announced it on the internet. He combined it with the GNU tools that already existed, and the result was the first complete free operating system. Since then it has grown into a family of distributions, been ported to nearly every architecture, and become the most widely deployed operating system in the world by number of installed systems. The full story is in [[History-of-Unix-and-Linux]].

## The layers of a Linux system

It helps to picture a Linux system as layers, each with a clear job.

```mermaid
flowchart TD
    APP["User applications such as a shell browser or security tool"]
    LIB["System libraries such as glibc"]
    SYS["System call interface"]
    KERN["Linux kernel"]
    HW["Physical hardware CPU memory disk network"]

    APP --> LIB
    LIB --> SYS
    APP --> SYS
    SYS --> KERN
    KERN --> HW
```

The application at the top never touches the hardware directly. It calls a library function, which usually turns into a system call, which the kernel services on behalf of the application. This arrangement protects the machine: a buggy application can corrupt only its own memory, not the whole system. The boundary between the upper and lower layers is explained in detail in [[Kernel-Space-and-User-Space]].

## Your first commands and what they really do

Every command you type into a shell is a program. The shell finds the program in one of the directories listed in the `PATH` environment variable, then asks the kernel to start it. The kernel loads the program's instructions into memory and gives it a process. Here are a few genuinely useful starting commands.

```bash
# Who am I and where am I
whoami
pwd
hostname

# What kernel is running and what distribution is installed
uname -a
cat /etc/os-release

# List files with details
ls -la /proc/self
```

The `whoami` command prints your effective username. The `pwd` command prints the present working directory. The `hostname` command prints the machine name. The `uname -a` command prints the kernel name, hostname, kernel release, kernel version, machine architecture, and operating system. The `cat /etc/os-release` command reads a small text file that every modern distribution provides, describing the distribution name and version. The `ls -la /proc/self` command lists the files that the kernel exposes for the current process.

Notice `/proc`. It is not a real directory on disk. It is a virtual filesystem created by the kernel that reports live information about processes and the system. Reading a file under `/proc` is really asking the kernel for current data. For example:

```bash
# Show the current shell process ID and its status
cat /proc/self/status | head -n 12

# Show the kernel version exactly as the kernel reports it
cat /proc/version

# Show total and free memory in kilobytes
head -n 3 /proc/meminfo
```

The file `/proc/self/status` contains fields such as `Pid`, `Uid`, `VmRSS`, and `Threads`. `Pid` is the process identifier. `VmRSS` is the resident set size, the amount of physical memory the process is currently using. `Threads` is the number of threads in the process. The file `/proc/version` prints the kernel version string and the compiler used to build it. The file `/proc/meminfo` is the source that utilities such as `free` read.

> [!warning]+ Illustrative output
>
> The exact numbers printed by these commands depend on your machine. The field names are stable; the values are not. Treat any output you see on your own system as the authoritative example, and label copied output in reports as illustrative.

## How Linux handles programs and resources

Linux treats almost everything as a file. Documents are files, directories are files, and hardware devices such as disks and terminals appear as files under `/dev`. Even system information appears as files under `/proc` and `/sys`. This design means the same small set of system calls can be used for many purposes. To read a document, a device, or process information, a program calls `open` and then `read`. To write output, it calls `write`.

Programs are started by a family of related mechanisms. A running process calls `fork` (or the more general `clone`) to create a child, then the child calls `execve` to replace itself with a new program, and the parent calls `wait4` to collect the child's exit status. On x86-64, `fork` is system call number 57, `clone` is 56, `vfork` is 58, `execve` is 59, and `wait4` is 61. These numbers are architecture specific, a topic returned to in [[System-Calls]].

Resources are protected by permissions. Every file has an owner, a group, and a set of read, write, and execute bits. Every process runs with a user identity and a group identity. The kernel checks these on each access. Security tools often need elevated privileges, which introduces the mechanisms of `sudo`, capabilities, and access-control systems covered later in the module.

## Five ways to look at the same system

The table below shows five common tasks and the commands that perform them. Each command is explained more fully in its own note later in this module.

| Task | Command | What it shows |
|---|---|---|
| Identify the kernel | `uname -r` | Kernel release string |
| Identify the distribution | `cat /etc/os-release` | Distribution name and version |
| Inspect running processes | `ps aux` | Process list with users and resource use |
| Inspect memory | `free -h` | Physical and swap memory totals |
| Inspect a live process | `ls /proc/PID` | Kernel-generated per-process files |

## Security relevance

A security professional reads a Linux system the way a mechanic reads an engine. Unexpected processes, unusual network sockets, modified system files, and strange scheduled tasks are all signs of compromise. Every one of those observations comes from the same interfaces introduced here: process listings, `/proc` entries, and configuration files. Later notes on [[Linux-in-Cybersecurity]], [[Processes]], and the security-mechanism notes build directly on these ideas.

> [!tip]+ Practice safely
>
> Do all exploration in a disposable virtual machine. Take a snapshot first. Nothing in this introductory note changes the system, but the habit of using an isolated lab is the single most important safety practice in this textbook.

## Common mistakes for beginners

New learners often confuse the kernel with the distribution, expect graphical tools to exist on a server, or assume that `root` is the only privileged account. Another frequent error is thinking that `/proc` files are stored on disk when they are generated on demand by the kernel. Keeping the layer model in mind avoids most of these mistakes.

## Where to go next

Read [[History-of-Unix-and-Linux]] for background, [[Linux-Distributions]] for the family tree of distributions, and [[Linux-Architecture]] for the full architectural picture. The command-line and scripting notes later in the module turn these ideas into practical skill.

## A guided first session

The fastest way to make the ideas above concrete is to sit at a terminal and work through a short session. The commands below are safe and read-only, so they can be run on a fresh lab VM without risk. Read each one, predict what it will print, then run it and compare.

```bash
# Step 1: establish where you are and who you are
pwd
whoami
id
echo "$HOME"

# Step 2: identify the machine and its software
hostname
uname -srm
cat /etc/os-release

# Step 3: look at the process that is running these commands
echo "my shell pid: $$"
ps -o pid,ppid,user,stat,cmd -p $$

# Step 4: inspect live kernel data about that process
cat /proc/$$/status | head -n 8
readlink /proc/$$/cwd
readlink /proc/$$/fd/0

# Step 5: look at the system as a whole
free -h
df -h
uptime
```

The `pwd` command prints the present working directory. `whoami` prints the effective user name, and `id` adds the numeric user and group identifiers plus group memberships. `echo "$HOME"` shows the home directory that the shell uses for tilde expansion. The `uname -srm` form prints the kernel name, machine architecture, and release in one line. Reading `/etc/os-release` identifies the distribution, which matters because command locations differ between families.

The `$$` variable holds the shell's process identifier. Passing it to `ps -p` shows that process and its parent. The `/proc/$$` directory is generated by the kernel at the moment you read it. The `cwd` link shows the process's current working directory, and `fd/0` shows where standard input is connected. The final three commands report memory usage, filesystem capacity, and how long the machine has been running. Together they form a quick health snapshot.

> [!tip]+ Prediction habit
>
> Before running each command, write down what you expect. When the result surprises you, investigate why. This habit turns passive reading into real understanding and is how experienced administrators learn new systems.

## How the shell finds and starts programs

Typing `ls` does not invoke a program named literally `ls` in the current directory. The shell searches a colon-separated list of directories stored in the `PATH` environment variable, in order, and runs the first executable file with that name it finds.

```bash
echo "$PATH"
type -a ls
command -v python3
which -a ls 2>/dev/null || true
```

`echo "$PATH"` shows the search list. `type -a ls` reports every meaning the shell has for the name, including aliases and functions, which is more accurate than `which`. `command -v` reports the executable that would run. When two directories in the path contain the same program name, the earlier one wins, which is why adding a directory at the front of `PATH` can unexpectedly change behaviour.

Once the shell has a path, it calls `fork` to create a child and `execve` in that child to load the program. On x86-64, `fork` is system call 57, `clone` is 56, `execve` is 59, `wait4` is 61, and `exit` is 60. The parent usually waits for the child with `wait4` and receives an exit status. The shell then prints the next prompt. This is the same mechanism used by every program that starts another program, including malware and security tools, and it is examined in detail in [[Processes]] and [[System-Calls]].

The exit status is a small integer available in the shell as `$?`. Zero conventionally means success. Scripts branch on this value, so understanding it is essential for automation.

```bash
ls /definitely_not_a_real_path 2>/dev/null
echo "status was: $?"
true
echo "status after true: $?"
```

## The parts of the filesystem tree you will use most

A new user can ignore most of the directory tree at first and focus on a handful of locations. The table below is a practical map.

| Path | What you do there |
|---|---|
| `/home/yourname` | Your files, scripts, and lab notes |
| `/etc` | Configuration files for the host and services |
| `/var/log` | Log files produced by services |
| `/tmp` | Temporary files that do not need to survive reboot |
| `/proc` | Live process and kernel information |
| `/boot` | Kernel images and bootloader files |
| `/usr/bin` and `/bin` | Installed command executables |
| `/dev` | Device files representing hardware |

Directories such as `/proc` and `/dev` are not stored on disk in the ordinary way. They are virtual filesystems that the kernel implements with the same operations used for real files, which is why the usual commands work on them. This design is explored in the filesystem notes later in this module.

## Building a safe study lab

Every exercise in this textbook should happen in an isolated environment. A comfortable beginner setup is one virtual machine running Ubuntu 24.04 or Kali Linux 2025.x, with a host-only network adapter and a snapshot taken before each chapter. A host-only network lets the VM reach your host but keeps it off the internet and away from other machines.

```bash
# Confirm the VM is on a private address before starting any lab
ip -brief address show

# Record a baseline of the machine's identity
uname -a > ~/baseline_kernel.txt
cat /etc/os-release > ~/baseline_os.txt
```

The `ip -brief address show` command prints interfaces and addresses in a compact form. A private address such as `192.168.56.10` confirms the host-only network. Saving a baseline lets you compare later and notice changes. Never scan or connect to addresses outside the private range you control.

> [!warning]+ Authorized scope
>
> Use only local VMs, private ranges such as 192.168.56.0/24 and 10.0.0.0/24, intentionally vulnerable applications, prepared captures, generated hashes, and owned wireless equipment. Never point a tool at a public address or a third-party network.

## Glossary of recurring terms

The following terms appear throughout the series and are worth learning early.

- Kernel: the privileged software that manages hardware and provides services to programs.
- User space: the environment in which ordinary programs run, with restricted privileges.
- System call: the controlled request by which a program asks the kernel for a service.
- Process: an instance of a running program with its own address space and resources.
- Shell: a program that reads commands and starts other programs.
- File descriptor: a small integer that a process uses to refer to an open file or socket.
- Distribution: a complete operating system assembled from a kernel, libraries, and tools.
- Root: the administrative account with user identifier 0 on Unix-like systems.
- init system: the first user-space process, responsible for starting services.

Each term has a dedicated note in this module. Returning to this glossary when a term feels unclear will keep later notes readable.

## Where to go next

Read [[History-of-Unix-and-Linux]] to understand why the system is shaped this way, then [[Linux-Distributions]] to see how the pieces are packaged. [[Linux-Architecture]] gives the full layer model, and the command-line notes later in the module turn these observations into repeatable skill.

## References

- [Linux Kernel Archives](https://www.kernel.org/) — Linus Torvalds and the Linux kernel community, current. Accessed 2026-11-25.
- [The Linux Documentation Project: Introduction](https://www.tldp.org/) — TLDP contributors, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [uname(1) — Linux manual page](https://man7.org/linux/man-pages/man1/uname.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Operating System](https://www.gnu.org/) — Free Software Foundation, current. Accessed 2026-11-25.
- [Linux Insides: A Guided Tour of the Linux Kernel](https://0xax.gitbooks.io/linux-insides/) — Kobylyansky, current. Accessed 2026-11-25.
