---
title: AppArmor Profile Lab
aliases:
  - AppArmor Profile Lab
  - AppArmor Confinement Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - apparmor
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor Profile Lab

> [!info]+ Key idea
>
> AppArmor confines programs with profiles that list the files and capabilities they may use. This lab runs in a disposable Ubuntu VM and shows how to put a test program in complain mode, read the recorded accesses, build a narrow profile, and switch it to enforce mode.

## Title and Objective

This lab is called AppArmor Profile Lab. The objective is to understand how AppArmor profiles restrict a program. You will check AppArmor status, run a test program under a new profile, collect its denied accesses with `aa-logprof` or the audit log, refine the profile, and enforce it. All work is in an isolated virtual machine and uses a program you create for the lab.

The theory behind this lab is in [[AppArmor-Architecture]] and [[AppArmor-Profiles]]. Related practical work is in [[AppArmor-Configuration-Lab]].

## Difficulty

Intermediate to advanced. You need basic shell skills and familiarity with file paths and permissions.

## Learning Outcomes

After you finish this lab you can:

1. Explain how an AppArmor profile lists allowed file paths and capabilities.
2. Check AppArmor status and load a profile.
3. Distinguish complain mode from enforce mode.
4. Read a denial from the log and add a narrow rule.
5. Verify that an enforced profile blocks an access the program attempts.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `apparmor-vm` with a snapshot named `apparmor-clean`.
- AppArmor enabled with `apparmor` and `apparmor-utils` packages installed.
- The concept notes [[AppArmor-Architecture]] and [[AppArmor-Profiles]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `apparmor-vm`.
- The `apparmor-utils` package providing `aa-status`, `aa-complain`, `aa-enforce`, and `aa-logprof`.
- The `apparmor_parser` tool for loading profiles.
- Shell tools and a text editor.
- A hypervisor with snapshot support.

## Lab Environment

You work in `~/apparmor-lab` inside the VM. The test program is a small shell script that reads a file in its own directory and tries to read a second file outside it. The VM is isolated and needs no network access. Take the `apparmor-clean` snapshot before you create a profile.

The diagram shows how AppArmor decides access for a profiled program.

```mermaid
flowchart TD
    A["Program performs a file operation"] --> B["Kernel finds the matching profile"]
    B --> C["Path and permission allowed in profile"]
    B --> D["Path not allowed in profile"]
    C --> E["Access permitted"]
    D --> F["Complain mode logs only"]
    D --> G["Enforce mode blocks and logs"]
```

Complain mode is a learning tool. Enforce mode is the security control.

## Initial Configuration

Confirm AppArmor is active and install the utilities.

```bash
# Purpose: confirm AppArmor is enabled and show loaded profiles.
sudo aa-status
cat /sys/module/apparmor/parameters/enabled

# Purpose: install profile utilities and prepare the workspace.
sudo apt update
sudo apt install -y apparmor-utils
mkdir -p ~/apparmor-lab/allowed ~/apparmor-lab/denied
cd ~/apparmor-lab
echo "public lab data" > allowed/public.txt
echo "secret lab data" > denied/secret.txt
```

`aa-status` prints the AppArmor mode, the number of profiles, and which are enforce or complain. The sysfs parameter prints `Y` when AppArmor is enabled. `mkdir -p` creates two directories for the access test. These steps need `sudo` only for installation and status.

If `aa-status` reports that AppArmor is not enabled, check the kernel boot parameters in the VM. If the utility is missing, install `apparmor-utils`.

## Safety Requirements

> [!warning]+ Confinement experiment
>
> Work only inside `apparmor-vm`. Write profiles only in `~/apparmor-lab`. Do not modify existing system profiles or put a wildcard such as `/** rwk,` in a profile you write. Take the `apparmor-clean` snapshot before loading your profile. Remove the profile and unload it during cleanup.

- Confine only the test script created in this lab.
- Keep the profile narrow: list exact paths rather than directory wildcards.
- Use complain mode first, then enforce mode only after the profile is correct.
- If the VM becomes unusable, restore the snapshot rather than debugging on the host.

## Step-by-Step Procedure

1. Confirm AppArmor status and create the workspace as shown above.
2. Create a test script that reads `allowed/public.txt` and then tries `denied/secret.txt`.
3. Run the script with no profile and confirm both reads work.
4. Write a minimal profile that allows only the public path and the shell tools needed.
5. Load it in complain mode with `sudo apparmor_parser -C -a`.
6. Run the script and review the log for accesses the profile did not allow.
7. Add the narrow rules needed for normal operation and reload.
8. Switch to enforce mode with `sudo aa-enforce`.
9. Run the script again and confirm the read of `secret.txt` is blocked while `public.txt` still works.
10. Unload the profile, delete the files, and restore the snapshot.

## Commands and Scripts

The test script is a small Bash program. Save it as `~/apparmor-lab/test-app.sh`.

```bash
#!/bin/bash
# Purpose: read one allowed file and one file outside the profile.
# Authorized lab use only, inside apparmor-vm.
echo "Reading public file:"
cat /home/labuser/apparmor-lab/allowed/public.txt
echo "Attempting to read secret file:"
cat /home/labuser/apparmor-lab/denied/secret.txt
echo "Script finished"
```

Replace `labuser` with your own login name or use the output of `pwd` to set the correct path. Give it execute permission with `chmod +x test-app.sh`.

A minimal profile for this script goes in `/etc/apparmor.d/lab-test-app`. Create it with a text editor using `sudo`.

```text
#include <tunables/global>

profile lab-test-app /home/labuser/apparmor-lab/test-app.sh {
  #include <abstractions/base>
  #include <abstractions/bash>

  /home/labuser/apparmor-lab/test-app.sh r,
  /home/labuser/apparmor-lab/allowed/public.txt r,
}
```

The profile names the exact executable with a profile name and lists read-only rules for the script and the public file. It deliberately omits the secret path.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo aa-status` | Show profiles and modes | None | User or root | Counts of enforce and complain profiles |
| `sudo apparmor_parser -C -a FILE` | Load a profile in complain mode | `-C` complain, `-a` add | root | No output on success; parse error otherwise |
| `sudo apparmor_parser -r FILE` | Replace an existing profile | `-r` replace | root | No output on success; `profile not found` if absent |
| `sudo aa-enforce PROFILE` | Switch a profile to enforce mode | Profile name or path | root | Output naming the profile and new mode |
| `sudo aa-complain PROFILE` | Switch a profile to complain mode | Profile name or path | root | Output naming the profile and new mode |
| `sudo apparmor_parser -R FILE` | Remove a loaded profile | `-R` remove | root | No output on success |
| `sudo aa-logprof` | Interactively review logged accesses | None | root | Prompts for each new access; use with care in a lab |
| `journalctl -k | grep apparmor` | Read kernel AppArmor messages | `-k` kernel messages | User or `sudo` | Lines containing `apparmor="DENIED"` |
| `sudo aa-status | grep lab-test-app` | Confirm the profile mode | `grep` filters | User or root | The profile name with enforce or complain mode |

When using `aa-logprof`, accept only entries you understand. Every acceptance changes the profile file on disk.

## Expected Output

Illustrative `aa-status` excerpt before the lab profile:

```text
apparmor module is loaded.
37 profiles are loaded.
37 profiles are in enforce mode.
0 profiles are in complain mode.
```

Illustrative script output with no profile:

```text
Reading public file:
public lab data
Attempting to read secret file:
secret lab data
Script finished
```

Illustrative kernel log denial in complain mode:

```text
audit: type=1400 audit(1764028800.456:67): apparmor="ALLOWED"
operation="open" profile="lab-test-app" name="/home/labuser/apparmor-lab/denied/secret.txt"
pid=3123 comm="cat" requested_mask="r" denied_mask="r"
```

The word `ALLOWED` with a `denied_mask` means the access would have been blocked in enforce mode but was only logged. Illustrative output in enforce mode:

```text
Reading public file:
public lab data
Attempting to read secret file:
cat: /home/labuser/apparmor-lab/denied/secret.txt: Permission denied
Script finished
```

The script continues because the shell script does not stop on the failed command. All paths and numbers here are illustrative.

## Technical Explanation

AppArmor is a Linux Security Module that attaches a profile to a program by path. When the program performs an operation, a kernel hook asks AppArmor whether the profile allows it. Rules are written as path patterns with permission letters such as `r` for read, `w` for write, and `x` for execute. Profiles may include other files with the `#include` directive, which pulls in common rules from the abstractions directory.

A profile has two modes. In complain mode, denials are logged but not blocked, which lets you learn what a program needs. In enforce mode, denials are blocked and logged. The `apparmor_parser` tool compiles and loads a profile into the kernel, and `aa-enforce` and `aa-complain` switch modes without rewriting the file.

When AppArmor denies an access, the kernel writes an audit record containing the profile name, the operation, the path, the process identifier, the command name, and the requested and denied masks. This record is the input to `aa-logprof`, which suggests rules. Reading the record manually is safer because automated suggestions can be broad.

AppArmor differs from SELinux in what it labels. AppArmor confines a program by path, while SELinux labels every file and process with a context. Path-based confinement is simpler to deploy but can be bypassed if an attacker can move or replace the program path, so file permissions on the executable remain important.

## Security Analysis

AppArmor limits what a compromised program can do. A web server confined to its document root cannot read a user's home directory even if a bug gives it code execution as the service account. This is a mandatory control that the service account cannot disable at runtime.

The central mistake is writing a broad profile. A rule such as `/** rwk,` allows nearly everything and defeats confinement. Another mistake is leaving a profile in complain mode permanently, because denials are then logged but not stopped. Regular checks with `aa-status` should show the expected profiles in enforce mode.

Detection uses the AppArmor audit records in the kernel log. A denial from a confined service may be a misconfiguration or an attacker probing for files. Repeated denials for sensitive paths deserve investigation. Central log collection preserves these records if a host is compromised.

Mitigation is to keep profiles narrow, to review any new rule added by `aa-logprof`, and to ensure the executable path is not writable by untrusted users. A limitation is that path-based rules break when files move, so applications with dynamic paths can be harder to confine than with label-based systems.

## Verification

- `sudo aa-status | grep lab-test-app` shows the profile in complain mode and later in enforce mode.
- With no profile, the script prints both file contents.
- In complain mode, `journalctl -k` shows an `apparmor="ALLOWED"` record for the secret path.
- In enforce mode, the read of `secret.txt` fails with `Permission denied` while `public.txt` still prints.
- `sudo apparmor_parser -R /etc/apparmor.d/lab-test-app` removes the profile and the script works again.
- The profile file contains only exact paths and no broad wildcard rules.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `apparmor_parser` reports a parse error | Missing comma or brace in the profile | Check each rule ends with a comma and braces are balanced |
| The profile does not match the script | The path in the profile differs from the real path | Use the absolute path from `pwd` and reload with `-r` |
| The script still opens the secret file in enforce mode | The profile was not loaded or is in complain mode | Check `aa-status` and reload with `-r` |
| No AppArmor messages in the log | Kernel logging is filtered or profile is not attached | Confirm with `journalctl -k` and `aa-status` |
| `aa-logprof` suggests many rules | The profile is missing common abstractions | Add `#include <abstractions/base>` and `#include <abstractions/bash>` |
| The VM will not load profiles | AppArmor is disabled in the kernel | Check `/sys/module/apparmor/parameters/enabled` and the boot parameters |

## Cleanup

1. Remove the loaded profile with `sudo apparmor_parser -R /etc/apparmor.d/lab-test-app`.
2. Delete the profile file with `sudo rm -f /etc/apparmor.d/lab-test-app`.
3. Confirm with `sudo aa-status` that `lab-test-app` no longer appears.
4. Delete the workspace with `rm -rf ~/apparmor-lab`.
5. Shut down `apparmor-vm` and restore the `apparmor-clean` snapshot.

## Review Questions

1. How does AppArmor identify the program a profile applies to?
2. What is the difference between complain mode and enforce mode?
3. Which fields in an AppArmor denial help you decide whether a rule is needed?
4. Why is a profile with a rule such as `/** rwk,` unsafe?
5. How does AppArmor differ from SELinux in the way it labels objects?

## References

- [AppArmor documentation — AppArmor Project](https://gitlab.com/apparmor/apparmor/-/wikis/home), current. Accessed 2026-11-25.
- [apparmor_parser(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/apparmor_parser.8.html), current. Accessed 2026-11-25.
- [aa-status(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/aa-status.8.html), current. Accessed 2026-11-25.
- [aa-enforce(8) and aa-complain(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/aa-enforce.8.html), current. Accessed 2026-11-25.
- [Ubuntu AppArmor documentation — Canonical](https://documentation.ubuntu.com/server/how-to/security/apparmor/), current. Accessed 2026-11-25.
- [AppArmor Profile Language — AppArmor Project](https://gitlab.com/apparmor/apparmor/-/wikis/QuickProfileLanguage), current. Accessed 2026-11-25.
