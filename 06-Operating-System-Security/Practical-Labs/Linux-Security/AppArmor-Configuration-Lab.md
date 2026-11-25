---
title: AppArmor Configuration Lab
aliases:
  - AppArmor Configuration Lab
  - AppArmor Enforcement Lab
tags:
  - operating-system-security
  - linux-security
  - apparmor
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor Configuration Lab

> [!info]+ Key idea
>
> AppArmor profiles need a learning cycle before they can enforce safely. This lab walks through that cycle in a disposable Ubuntu VM: generate events, review them, refine the profile, enforce it, and confirm that an unwanted access is blocked.

## Title and Objective

This lab is called AppArmor Configuration Lab. The objective is to configure an AppArmor profile through its full lifecycle in an isolated virtual machine. You will work with a test program, collect access events in complain mode, add only the rules the program needs, switch the profile to enforce mode, and verify the result. The lab follows [[AppArmor-Profile-Lab]] with emphasis on safe configuration practice.

The theory behind this lab is in [[AppArmor-Architecture]] and [[AppArmor-Profiles]].

## Difficulty

Intermediate to advanced. You need shell skills and the basics from [[AppArmor-Profile-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Describe the AppArmor profile lifecycle from complain mode to enforcement.
2. Collect access events for a confined program from the log.
3. Add narrow path rules instead of broad wildcards.
4. Enforce a profile and confirm it blocks an unapproved access.
5. Verify and document the final profile state.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `apparmor-cfg-vm` with a snapshot named `apparmor-cfg-clean`.
- AppArmor enabled and `apparmor-utils` installed.
- Completion of [[AppArmor-Profile-Lab]] or equivalent familiarity.
- The concept notes [[AppArmor-Architecture]] and [[AppArmor-Profiles]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `apparmor-cfg-vm`.
- The `apparmor-utils` and `apparmor_parser` tools.
- `journalctl` and a text editor.
- A test script created in the lab.
- Hypervisor snapshot support.

## Lab Environment

You work in `~/apparmor-cfg-lab` inside the VM. The test program reads a file it is allowed to read and attempts to read one it should not. Take the `apparmor-cfg-clean` snapshot before you write or load any profile.

The diagram shows the lifecycle used in this lab.

```mermaid
flowchart TD
    A["Write an initial profile"] --> B["Load in complain mode"]
    B --> C["Run the program and collect events"]
    C --> D["Add only necessary rules"]
    D --> E["Switch to enforce mode"]
    E --> F["Test allowed and denied actions"]
    F --> G["Document the final profile"]
```

Skipping the collection step usually produces a profile that either blocks legitimate work or allows too much.

## Initial Configuration

Confirm AppArmor is active and create the workspace.

```bash
# Purpose: confirm AppArmor is enabled and list existing profiles.
sudo aa-status | head -5
cat /sys/module/apparmor/parameters/enabled

# Purpose: create the workspace and two test files.
mkdir -p ~/apparmor-cfg-lab/allowed ~/apparmor-cfg-lab/denied
echo "allowed content" > ~/apparmor-cfg-lab/allowed/data.txt
echo "denied content" > ~/apparmor-cfg-lab/denied/secret.txt
```

`aa-status` shows loaded profiles and their modes. The sysfs parameter prints `Y` when AppArmor is enabled. `mkdir -p` and `echo` create the test data. These steps need `sudo` only for the status command.

If AppArmor is not enabled, check the kernel boot parameters in the VM. If the utilities are missing, install `apparmor-utils`.

## Safety Requirements

> [!warning]+ Narrow and reversible changes
>
> Work only inside `apparmor-cfg-vm`. Write profiles only under `/etc/apparmor.d` with names beginning `lab-`. Do not edit existing system profiles. Do not use directory wildcards such as `/home/*/** rwk,` in a lab profile. Take the `apparmor-cfg-clean` snapshot before loading a profile, and remove it during cleanup.

- Start in complain mode and move to enforce only after reviewing events.
- Add one rule at a time and verify it.
- Do not accept automated suggestions you do not understand.
- Restore the snapshot if the VM misbehaves.

## Step-by-Step Procedure

1. Confirm AppArmor status and create the workspace as shown above.
2. Create a test script that reads the allowed file and then attempts the denied file.
3. Write an initial profile that lists the executable, common abstractions, and the allowed file only.
4. Load the profile in complain mode with `sudo apparmor_parser -C -a`.
5. Run the script and collect AppArmor events with `journalctl -k`.
6. Review each event and add only the rules needed for the allowed actions. Do not add the denied path.
7. Reload the refined profile with `sudo apparmor_parser -r` and confirm it is in complain mode.
8. Switch to enforce mode with `sudo aa-enforce lab-cfg-app`.
9. Run the script again and confirm the allowed read works while the denied read fails.
10. Unload the profile, delete all files, and restore the snapshot.

## Commands and Scripts

The test script reads one allowed path and one denied path. Save it as `~/apparmor-cfg-lab/cfg-app.sh` and make it executable with `chmod +x`.

```bash
#!/bin/bash
# Purpose: exercise allowed and denied paths under an AppArmor profile.
# Authorized lab use only, inside apparmor-cfg-vm.
cat /home/labuser/apparmor-cfg-lab/allowed/data.txt
cat /home/labuser/apparmor-cfg-lab/denied/secret.txt
echo "done"
```

Replace `labuser` with your login name. The profile is saved as `/etc/apparmor.d/lab-cfg-app`.

```text
#include <tunables/global>

profile lab-cfg-app /home/labuser/apparmor-cfg-lab/cfg-app.sh {
  #include <abstractions/base>
  #include <abstractions/bash>

  /home/labuser/apparmor-cfg-lab/cfg-app.sh r,
  /home/labuser/apparmor-cfg-lab/allowed/data.txt r,
}
```

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo apparmor_parser -C -a FILE` | Load a profile in complain mode | `-C` complain, `-a` add | root | No output on success; parse error otherwise |
| `sudo apparmor_parser -r FILE` | Replace a loaded profile | `-r` replace | root | No output on success; not found if absent |
| `sudo aa-enforce lab-cfg-app` | Switch a profile to enforce | Takes profile name | root | A line naming the profile and new mode |
| `sudo aa-complain lab-cfg-app` | Switch back to complain | Takes profile name | root | A line naming the profile and new mode |
| `sudo aa-status` | List profiles and modes | None | root or user | Sections for enforce and complain modes |
| `journalctl -k | grep apparmor` | Collect profile events | `-k` kernel messages | User or root | Lines with `apparmor="ALLOWED"` or `DENIED` |
| `sudo apparmor_parser -R FILE` | Unload a profile | `-R` remove | root | No output on success |
| `chmod +x cfg-app.sh` | Make the test script executable | `+x` adds execute | Owner | No output |

A helper script can collect only the relevant events. Save it as `~/apparmor-cfg-lab/events.sh`.

```bash
#!/bin/bash
# Purpose: print AppArmor events for the lab profile only.
# Authorized lab use only, inside apparmor-cfg-vm.
set -euo pipefail
journalctl -k 2>/dev/null | grep 'lab-cfg-app' | tail -20 || echo "no events for lab-cfg-app"
```

Run it after each test execution. The `grep` filters to the lab profile so system events do not obscure your results.

## Expected Output

Illustrative complain-mode event for an unapproved path:

```text
audit: apparmor="ALLOWED" operation="open" profile="lab-cfg-app"
name="/home/labuser/apparmor-cfg-lab/denied/secret.txt" comm="cat"
requested_mask="r" denied_mask="r"
```

Illustrative `aa-status` line after enforcement:

```text
1 profiles are in enforce mode.
   lab-cfg-app
```

Illustrative script output in enforce mode:

```text
allowed content
cat: /home/labuser/apparmor-cfg-lab/denied/secret.txt: Permission denied
done
```

Illustrative parse error from an incomplete rule:

```text
AppArmor parser error for /etc/apparmor.d/lab-cfg-app: syntax error near line 9
```

Paths and messages are illustrative. Your output depends on the login name and paths you use.

## Technical Explanation

The AppArmor lifecycle exists because a profile must describe the legitimate behaviour of a program before it can block anything. In complain mode, the kernel logs what the program would have been denied but allows the operation. This produces a complete list of the paths and capabilities the program uses. The analyst reviews that list, keeps only what the program needs, and then enforces the profile.

A profile rule is a path pattern plus permissions. Common permissions are `r` for read, `w` for write, `a` for append, and `x` for execute. Abstractions are reusable rule files included with `#include`, such as `base` for standard libraries and `bash` for shell scripts. Using abstractions avoids a long list of basic paths.

When the kernel denies an operation in enforce mode, it writes an audit record with the profile name, operation, path, command, and requested and denied masks. The `requested_mask` tells you what the program wanted, and `denied_mask` tells you what the profile refused. This is the information needed to decide whether a rule is required.

`apparmor_parser` compiles and loads the profile. The `-C` option loads in complain mode, `-r` replaces a loaded profile, and `-R` removes it. `aa-enforce` changes mode without rewriting the file. Verifying with `aa-status` confirms the mode that is actually active.

## Security Analysis

A well-configured AppArmor profile limits the damage a compromised program can cause. A script confined to one directory cannot read secrets elsewhere, even if it runs with the user's rights. This is a mandatory control that the program cannot turn off.

The primary risk is an over-broad profile. A rule such as `/home/*/** rwk,` gives wide access to every home directory and defeats the purpose of confinement. The second risk is leaving a profile in complain mode, because the denials are recorded but not stopped. Regular checks with `aa-status` should show expected profiles in enforce mode.

Detection uses AppArmor audit events. A denial from a confined application may be a new legitimate behaviour after an update or an attacker probing the filesystem. Repeated denials for sensitive paths deserve review. Central logging preserves the events if the host is compromised.

Mitigation is to keep profiles narrow, review any automated suggestions, and ensure the profiled executable is not writable by untrusted users. A limitation is that path-based confinement depends on stable paths. Programs that move themselves or use temporary paths are harder to confine, and a path-based profile does not protect against a binary replaced at the same path by a privileged attacker.

## Verification

- `sudo aa-status` shows `lab-cfg-app` in complain mode and later in enforce mode.
- The events script lists AppArmor events for the lab profile during the learning phase.
- The final profile contains only exact paths and no broad wildcards.
- In enforce mode the allowed file prints its content and the denied file produces `Permission denied`.
- `sudo apparmor_parser -R /etc/apparmor.d/lab-cfg-app` removes the profile and the script works again.
- The first and last `aa-status` readings differ only by the lab profile.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Parser reports a syntax error | Missing comma or unbalanced brace | Check each rule ends with a comma and braces match |
| No events appear | Profile not attached or log filter wrong | Confirm with `aa-status` and search the full kernel log |
| The denied file is still readable in enforce mode | Profile is in complain mode or not loaded | Check with `aa-status` and reload |
| The allowed file is blocked | Rule path does not match the real path | Compare with `pwd` and add the exact path |
| `aa-enforce` reports profile not found | Wrong profile name | Copy the exact name from `aa-status` |
| The script cannot run at all | Missing abstractions for the shell | Add `base` and `bash` includes and reload |

## Cleanup

1. Remove the loaded profile with `sudo apparmor_parser -R /etc/apparmor.d/lab-cfg-app`.
2. Delete the profile file with `sudo rm -f /etc/apparmor.d/lab-cfg-app`.
3. Confirm with `sudo aa-status` that the lab profile no longer appears.
4. Delete the workspace with `rm -rf ~/apparmor-cfg-lab`.
5. Shut down `apparmor-cfg-vm` and restore the `apparmor-cfg-clean` snapshot.

## Review Questions

1. Why does a new profile start in complain mode?
2. What do `requested_mask` and `denied_mask` tell you?
3. Why are broad home-directory wildcards unsafe in a profile?
4. How do abstractions simplify a profile?
5. What does `aa-status` confirm after enforcement?

## References

- [AppArmor documentation — AppArmor Project](https://gitlab.com/apparmor/apparmor/-/wikis/home), current. Accessed 2026-11-25.
- [apparmor_parser(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/apparmor_parser.8.html), current. Accessed 2026-11-25.
- [aa-enforce(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/aa-enforce.8.html), current. Accessed 2026-11-25.
- [Ubuntu AppArmor documentation — Canonical](https://documentation.ubuntu.com/server/how-to/security/apparmor/), current. Accessed 2026-11-25.
- [AppArmor Profile Language — AppArmor Project](https://gitlab.com/apparmor/apparmor/-/wikis/QuickProfileLanguage), current. Accessed 2026-11-25.
