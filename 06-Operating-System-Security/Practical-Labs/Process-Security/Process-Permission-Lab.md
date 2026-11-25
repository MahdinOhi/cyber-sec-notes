---
title: Process Permission Lab
aliases:
  - Linux Process Credentials Lab
  - Effective UID Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Permission Lab

> [!info]+ Key idea
>
> Linux checks permissions using a process's credentials, not the name of the human sitting at the keyboard. In this lab you inspect real, effective, and saved identifiers, build a local set-user-ID program, and compare it with a capability-based alternative so you can see exactly how privilege is attached to a process.

## Title and Objective

This lab is titled "Inspecting process credentials and permissions". Its objective is to show which credential fields the kernel uses during an access check. You will read identifiers from `id` and `/proc`, compile a small program that reports its real and effective user identifiers, and run it as a normal user with and without the set-user-ID bit.

By the end of this lab you will be able to:

1. Explain real UID, effective UID, and saved UID in plain language.
2. Read credential fields from `/proc/<pid>/status`.
3. Explain how the set-user-ID bit changes the effective UID at execution time.
4. Describe Linux capabilities and how they differ from full root privilege.
5. List the risks of set-user-ID programs and the safe alternatives.

The theory behind this lab is in [[Process-Credentials-Linux]], [[SUID]], [[Linux-Capabilities]], and [[Privilege-Dropping]].

## Difficulty

Intermediate. The lab creates a set-user-ID binary, so careful cleanup is part of the exercise.

## Learning Outcomes

After this lab you can distinguish identity from authorisation in a Linux process, verify a set-user-ID bit with `ls -l`, explain why the kernel consults the effective UID, and use `setcap` to grant a narrow capability instead of full root powers. You can also explain why set-user-ID shell scripts are unsafe.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x and the `libcap2-bin` package for `getcap` and `setcap`.
- Ability to use `sudo` inside the VM to create a test user and set ownership.
- Completion of [[Linux-Users-and-Groups-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `id` | Show current user and group identifiers | `id` |
| `ls` | Reveal the set-user-ID bit as an `s` in permissions | `ls -l ./cred_demo` |
| `getcap` / `setcap` | Inspect and assign file capabilities | `getcap --version` |
| `capsh` | Display capability sets in readable form | `capsh --print` |
| `gcc` | Build the credential reporting program | `gcc --version` |

Install missing tools inside the VM with `sudo apt install build-essential libcap2-bin util-linux`.

## Lab Environment

> [!warning+] Privilege experiment inside a VM only
>
> Take a snapshot named `procperm-clean`. The lab intentionally gives a small binary root ownership and the set-user-ID bit. This is safe only because the VM is disposable and the program prints fixed text. Never place a set-user-ID bit on a script or on code you did not write. Restore the snapshot at the end. All output is illustrative and was not generated in the writing environment.

Create a dedicated unprivileged user inside the VM:

```bash
# Purpose: create a lab-only account used to run the demonstration.
sudo useradd -m -s /bin/bash labuser
sudo id labuser
```

Work in `~/oslabs/process-perm` and make the directory readable and traversable by `labuser` so the binary can be executed.

## Initial Configuration

Prepare the workspace and install tools:

```bash
# Purpose: create the directory and confirm the capability utilities.
mkdir -p ~/oslabs/process-perm
cd ~/oslabs/process-perm
chmod 755 ~/oslabs ~/oslabs/process-perm
gcc --version | head -n 1
command -v getcap
command -v setcap
```

## Safety Requirements

- Perform all set-user-ID and capability changes inside the VM.
- Use only the compiled binary from this lab; never set the bit on a shell script.
- Remove the set-user-ID bit and delete the binary during cleanup.
- Run the privileged binary with no user-controlled arguments.
- Treat all identifiers and output values as illustrative.

## Step-by-Step Procedure

1. Create `cred_demo.c` from the Commands and Scripts section.
2. Compile it as your normal lab account and run it. Record the real and effective identifiers.
3. Inspect your own credentials with `id` and `grep -E 'Uid|Gid|Cap' /proc/self/status`.
4. Use `sudo chown root:root cred_demo` and `sudo chmod 4755 cred_demo` to add the set-user-ID bit.
5. Confirm the permission string shows `-rwsr-xr-x`.
6. Run the binary as `labuser` with `sudo -u labuser ./cred_demo` and record the new effective UID.
7. Run `id` as `labuser` in the same shell to show that the real UID did not change.
8. Copy the binary to `cap_demo`, remove the set-user-ID bit, and grant one narrow capability with `sudo setcap cap_net_raw+ep cap_demo`.
9. Inspect the result with `getcap cap_demo` and run the program as `labuser` again.
10. Explain in your notes why a capability is narrower than the set-user-ID root bit.

## Commands and Scripts

Save this as `cred_demo.c`:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main(void)
{
    printf("real UID:     %d\n", (int)getuid());
    printf("effective UID:%d\n", (int)geteuid());
    printf("saved UID:    see /proc/self/status Uid field\n");
    printf("real GID:     %d\n", (int)getgid());
    printf("effective GID:%d\n", (int)getegid());
    return 0;
}
```

The saved identifier is not exposed by a simple C function, so the program prints a hint and you read the real value from `/proc` in step 3.

Build, inspect, and run:

```bash
# Purpose: compile and run with normal user credentials.
gcc -O0 -o cred_demo cred_demo.c
./cred_demo
id
grep -E '^(Uid|Gid|CapEff|CapPrm):' /proc/self/status

# Purpose: add root ownership and the set-user-ID bit inside the VM.
sudo chown root:root cred_demo
sudo chmod 4755 cred_demo
ls -l cred_demo

# Purpose: run as an unprivileged user and compare identifiers.
sudo -u labuser ./cred_demo
sudo -u labuser id

# Purpose: demonstrate a narrow capability instead of full root.
cp cred_demo cap_demo
sudo chmod 4755 cap_demo
sudo setcap cap_net_raw+ep cap_demo
sudo chmod 0755 cap_demo
getcap cap_demo
sudo -u labuser ./cap_demo
sudo -u labuser capsh --print | grep -i current
```

The `4` in `4755` is the set-user-ID bit. The `+ep` suffix adds the capability to both the effective and permitted sets.

## Expected Output

Illustrative normal run:

```text
$ ./cred_demo
real UID:     1000
effective UID:1000
saved UID:    see /proc/self/status Uid field
real GID:     1000
effective GID:1000
```

Illustrative `/proc/self/status` excerpt:

```text
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
CapPrm: 0000000000000000
CapEff: 0000000000000000
```

The four identifier values are real, effective, saved, and filesystem identifiers. A normal unprivileged process has no capabilities in its effective set.

Illustrative set-user-ID run:

```text
$ ls -l cred_demo
-rwsr-xr-x 1 root root 15944 Nov 25 12:00 cred_demo

$ sudo -u labuser ./cred_demo
real UID:     1001
effective UID:0
saved UID:    see /proc/self/status Uid field
real GID:     1001
effective GID:1001
```

The real UID remains the account that ran the program, while the effective UID becomes zero. Linux access checks use the effective UID, so this process can act as root for the lifetime of the program.

Illustrative capability result:

```text
$ getcap cap_demo
cap_demo cap_net_raw+ep

$ sudo -u labuser ./cap_demo
real UID:     1001
effective UID:1001
```

The effective UID stays unprivileged. Only the single named capability is granted, which is a much smaller grant than full root.

## Technical Explanation

Every Linux process carries a set of credentials. The real UID identifies who started the process. The effective UID is the identity the kernel uses for most permission checks. The saved UID allows a privileged program to temporarily drop and later restore elevated privileges. Filesystem UID is used for file access checks in some cases, mainly with NFS.

When the kernel executes a file with the set-user-ID bit set, it copies the file's owner identifier into the effective UID of the new process. The program then runs with that authority. This mechanism underpins tools such as `sudo` and `passwd`, which need to modify privileged files on behalf of ordinary users.

Capabilities split root's authority into named units. Instead of granting all powers, a file can carry one capability such as `cap_net_raw`, which permits raw socket use. The kernel checks the effective capability set during the relevant operation. This reduces the damage if the program is compromised.

```mermaid
flowchart TD
    A["User executes binary"] --> B{"Set user ID bit set?"}
    B -->|"no"| C["Effective UID equals real UID"]
    B -->|"yes"| D["Effective UID becomes file owner"]
    C --> E{"File capabilities present?"}
    D --> E
    E -->|"yes"| F["Effective capability set gains named rights"]
    E -->|"no"| G["No extra capabilities"]
    F --> H["Kernel uses effective credentials for checks"]
    G --> H
```

## Security Analysis

Set-user-ID programs are powerful and dangerous. Any flaw that lets an attacker influence the program can turn into root access. For that reason set-user-ID programs must accept minimal input, avoid invoking a shell, use absolute paths, validate the environment, and drop privileges as soon as possible after the privileged operation. Shell scripts cannot safely use the set-user-ID bit because the interpreter is chosen by the kernel and the script content can be influenced by environment variables.

The effective UID is the field that matters for most checks, which is why the lab compares it with the real UID. An analyst examining a process should read the full credential line, not just the user name, because a process can display one identity while holding another. Capabilities add another dimension: a process with no root UID can still hold a dangerous capability such as `cap_sys_admin`.

Audit controls include regularly listing set-user-ID and set-group-ID files, restricting who can write them, and preferring capabilities or service accounts where possible. Detection includes monitoring for new set-user-ID files and for processes whose effective UID differs from expectations. Theory on this topic is in `05-Linux-and-Ethical-Hacking-Tools/` path text for privilege analysis commands.

## Verification

- The initial run shows equal real and effective user identifiers.
- `/proc/self/status` shows four identifier values in the `Uid` line.
- The set-user-ID run as `labuser` shows an effective UID of zero and a real UID of `1001`.
- `ls -l` shows the `s` character in the owner execute position.
- The capability run keeps the effective UID unprivileged.
- `getcap` reports exactly `cap_net_raw+ep`.
- The set-user-ID bit is removed during cleanup and `ls -l` no longer shows `s`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `sudo -u labuser ./cred_demo` reports permission denied | Directory is not traversable by `labuser` | Run `chmod 755` on each parent directory as shown |
| Set-user-ID run still shows effective UID 1001 | Bit not applied or filesystem disallows it | Check `ls -l` and confirm the VM filesystem supports set-user-ID |
| `setcap` reports `Operation not supported` | Filesystem or kernel lacks capability support | Use the VM ext4 filesystem and skip this step if unsupported |
| `capsh --print` shows no change | Capability applies to the file, not the invoking shell | Inspect the child process with `getpcaps <pid>` instead |
| `useradd` says the user exists | Lab user was created in a previous run | Use the existing user or restore the snapshot |
| Binary cannot be removed during cleanup | Root owns the file | Prefix `rm` with `sudo` inside the VM |

## Cleanup

1. Remove the file capabilities and the set-user-ID bit:
   `sudo setcap -r cap_demo; sudo chmod 0755 cred_demo cap_demo`.
2. Delete the binaries and source: `sudo rm -rf ~/oslabs/process-perm`.
3. Remove the lab user if you created it: `sudo userdel -r labuser`.
4. Shut down the VM and restore the `procperm-clean` snapshot.

## Review Questions

1. Which credential does the kernel use for most permission checks?
2. What is the purpose of the saved UID?
3. Why must a set-user-ID program drop privileges after the privileged work is done?
4. Why are set-user-ID shell scripts unsafe?
5. How does a file capability reduce risk compared with a set-user-ID root binary?
6. What would an auditor look for when hunting new set-user-ID files?

## References

- [credentials(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [setuid(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/setuid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [setcap(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/setcap.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [CWE-250: Execution with Unnecessary Privileges](https://cwe.mitre.org/data/definitions/250.html) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6 Least Privilege](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
