---
title: Profiles
aliases:
  - Wireshark Configuration Profiles
  - Wireshark Profiles
tags:
  - wireshark
  - tools
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Profiles

> [!info]+ Key idea
>
> A configuration profile is a named bundle of Wireshark settings, including preferences, saved display filters, colouring rules, columns, enabled protocols, and decode settings. Profiles let you keep a clean analysis environment for each task and make command-line results reproducible by selecting the same profile explicitly.

## Introduction

Wireshark has many settings. Once you start changing columns, adding filters, and enabling colouring rules, the interface can drift away from the defaults. A profile solves this by isolating those changes. Switching profiles changes the whole working environment without editing preferences one by one.

Profiles are documented in the User's Guide section on configuration profiles. They are available in both the graphical application and TShark through `-C`.

> [!warning]+ Authorized use only
>
> Use profiles only to organise work on prepared captures or lab traffic. A profile may contain saved filters that reveal which hosts or protocols you investigated, so avoid sharing one that includes sensitive details.

## What a Profile Contains

A profile can store:

- Protocol preferences, including port lists and dissection options.
- Saved display filters and filter buttons.
- Colouring rules.
- Column configuration and layout.
- The list of enabled protocols and Decode As settings.
- Name-resolution preferences, covered in [[Name-Resolution]].
- User tables and plugin settings.
- Themes, which are themselves managed and can be shared across profiles.

Not every setting is per profile; some application-wide options live outside the profile system. The User's Guide describes which entries can be inherited from parent profiles.

Profiles do not store packets. They configure how packets are displayed and decoded. This is why two people opening the same capture with different profiles can see different colours, columns, and even different decoded fields.

## The Default Profile

When Wireshark starts with no profile selected, it uses the Default profile. All changes made in Preferences are written to that profile unless you switch to another one first. A common mistake is spending time customising the interface and then discovering that a script using TShark produces different output because it runs with a different profile.

On Linux, personal configuration lives under `~/.config/wireshark/`, and individual profiles are stored in subdirectories such as `~/.config/wireshark/profiles/lab-dns/`. Global profiles installed with the application appear under a system directory such as `/usr/share/wireshark/profiles/`. Exact paths can vary by distribution and build.

## Creating and Managing Profiles

The profile selector sits in the status bar at the bottom of the main window. Clicking it opens a menu where you can create a new profile, duplicate an existing one, rename, delete, or import and export profiles.

A practical set for this course might include:

- A DNS profile with columns for `dns.qry.name` and `dns.flags.rcode`, and a saved filter for failures.
- A TCP profile with analysis flags visible and colouring rules for retransmissions.
- A TLS profile with name resolution disabled and decryption configured for lab keys.
- A clean profile with no custom rules, used when you want a neutral view.

Duplicating the Default profile and then customising the copy is easier than starting from scratch.

```mermaid
flowchart TD
    A["Default profile"] --> B["Duplicate for a task"]
    B --> C["Add columns filters and colours"]
    C --> D["Save capture and notes"]
    D --> E["Switch to another profile for a different task"]
    E --> F["Select the same profile in TShark with -C"]
```

## Profiles in TShark

TShark selects a profile with `-C`. This matters because a preference such as Decode As or relative TCP sequence numbering changes field values and display output.

```bash
# Run TShark with a named profile
tshark -C lab-dns -r lab-mixed.pcapng -Y "dns"

# Use a global profile instead of a personal one
tshark --global-profile -C lab-dns -r lab-mixed.pcapng

# Show the folders TShark uses for configuration
tshark -G folders
```

The `--global-profile` option loads the named profile from the global configuration directory rather than the personal one. `-G folders` prints the configuration paths, which is the safest way to find the correct directory on your system. TShark does not save preference changes, so `-o` overrides are temporary.

## Automatic Profile Switching

Wireshark supports automatic profile switching based on capture properties such as an interface or a filter. This can be useful when a machine captures on several different lab interfaces, but it can also surprise you because the interface appears to change on its own. For learning, keep automatic switching off and select profiles deliberately until you are confident.

## Prepared PCAP Exercise

1. Open a prepared capture named `lab-profiles.pcapng` and note the default columns and colours.
2. Create a new profile named `lab-tcp` by duplicating Default.
3. Add a column for `tcp.flags.str` and a colouring rule for `tcp.analysis.retransmission`.
4. Save a display filter named `SYN Only` with the expression `tcp.flags.syn == 1 and tcp.flags.ack == 0`.
5. Switch back to Default and confirm that the new column, rule, and filter are not present.
6. Switch to `lab-tcp` and confirm they reappear.
7. Run `tshark -C lab-tcp -r lab-profiles.pcapng -Y "tcp.flags.syn == 1 and tcp.flags.ack == 0"` and compare with the GUI view.
8. Use `tshark -G folders` to locate the profile directory and list it with `ls` or PowerShell.

```mermaid
flowchart TD
    A["Open prepared capture"] --> B["Duplicate Default into lab-tcp"]
    B --> C["Add column colour and saved filter"]
    C --> D["Switch profiles and observe changes"]
    D --> E["Select lab-tcp explicitly in TShark"]
```

## Automation with Python

A script can verify which profile is in use and record it in a report, which helps reproducibility.

```python
"""Record TShark configuration folders and selected profile."""
import subprocess

command = ["tshark", "-G", "folders"]
result = subprocess.run(command, capture_output=True, text=True, check=True)
for line in result.stdout.splitlines():
    if "Personal configuration" in line or "Global configuration" in line:
        print(line.rstrip())
```

This reads the folders TShark actually uses, avoiding guesses about distribution-specific paths.

A second example runs the same command under two profiles and compares output.

```python
"""Compare field output from two profiles on the same capture."""
import subprocess

CAPTURE = "lab-profiles.pcapng"

def run(profile):
    command = [
        "tshark", "-C", profile, "-n", "-r", CAPTURE,
        "-T", "fields", "-e", "frame.number", "-e", "tcp.flags.str",
        "-c", "5",
    ]
    result = subprocess.run(command, capture_output=True, text=True)
    return result.stdout, result.stderr

for profile in ("Default", "lab-tcp"):
    output, errors = run(profile)
    print(f"profile {profile}: {len(output.splitlines())} lines")
    if errors.strip():
        print(f"stderr: {errors.strip()}")
```

If a profile name does not exist, TShark writes an error to standard error. Capturing it prevents the script from silently comparing empty results. The comparison shows that the profile can affect which fields and preferences are applied.

## Security Considerations

Profiles can contain preferences that weaken analysis, such as disabled protocol validation or permissive decode settings. Before sharing a capture or a finding, note which profile was used. In a team, keeping a reviewed profile under version control is safer than relying on individual setups.

Saved filters and filter buttons can reveal the focus of an investigation. Treat exported profiles as internal working material, not as public artifacts.

## Common Errors

If a saved filter is missing, you may be in a different profile. Check the status bar selector.

If TShark output differs from the GUI, confirm the profile with `-C` or note that TShark uses the Default profile when none is given.

If a profile cannot be found, check `tshark -G folders` for the correct personal or global directory and confirm spelling.

If a colouring rule appears reversed, check the theme. Colours depend on both the rule and the theme, as described in the User's Guide.

## Performance Notes

Profiles do not affect capture speed, but a profile with many colouring rules and complex filters can slow rendering in the GUI. TShark ignores colouring rules, so scripts are unaffected by them.

## Summary

Profiles bundle preferences, filters, colours, columns, and decode settings so that each analysis task has a consistent environment. Create them by duplicating Default, select them with `-C` in TShark, and record the profile in your notes so results can be reproduced.

## What Is and Is Not Stored in a Profile

It helps to be precise about the boundary between profile data and global application data. Preferences that describe how a protocol is dissected, such as the list of ports treated as HTTP or whether TCP checksums are validated, are per profile. Display filters saved through the filter bar, colouring rules, column definitions, and the enabled-protocols list are also per profile. TShark reads the same files, which is why `-C` can change a field value.

Some things are not per profile. The set of installed plugins and dissectors comes from the installation. The manufacturer table used for Ethernet address resolution is shared, although preferences about whether to use it are not. Window geometry may be stored separately depending on the build. The capture file itself is never part of a profile; it is an independent artifact that you open under whichever profile is active.

Profiles can inherit entries from parent profiles. The User's Guide describes how a child profile falls back to a parent when a preference is not explicitly set. This is useful for a team that wants a common baseline with task-specific overrides, but it can confuse a beginner who changes a setting in the child and cannot find where the original was defined. When in doubt, create a fresh profile by duplicating Default rather than nesting profiles.

## Building a Reusable Lab Profile

A concrete example shows why profiles are worth the setup time. Suppose you spend a lab session analysing local DNS and HTTP traffic. Create a profile named `lab-web` by duplicating Default, then make these changes.

First, add columns. In the column preferences, add a custom column named Query with type Custom and field `dns.qry.name`, and another named Status with field `http.response.code`. Columns are visible without opening a packet, so these two additions turn the packet list into a quick summary of the lab.

Second, save filters. Type `dns.flags.response == 0` into the filter bar, click the filter indicator at the right, and choose to save it as `DNS Queries`. Repeat for `http.response.code >= 400` named `HTTP Errors`. Saved filters appear in the drop-down next time, which removes the risk of mistyping during an exercise.

Third, add one colouring rule. Create a rule with the filter `tcp.analysis.retransmission` and a distinct background. This makes loss visible without a separate window. In the TCP-specific profile you might add rules for SYN and RST packets instead.

Fourth, set name resolution deliberately. For a lab capture, disable external resolution and keep only MAC and port resolution. This makes output deterministic and avoids generating DNS queries from the analysis host, as explained in [[Name-Resolution]].

Fifth, disable any protocol you do not need. If the lab has no wireless traffic, disabling the WLAN dissector reduces the tree and removes confusing top-level nodes. Record what you disabled, because a later capture with wireless traffic will need a different profile.

## Sharing and Versioning Profiles

A profile directory can be exported from the graphical application and copied to another machine. This is convenient when a class uses the same setup, but treat the export as internal working material. Saved filters encode the hosts and protocols you investigated, and colour rules can reveal what you considered important.

For personal use, keeping a profile directory in a version-controlled folder is practical. Commit the preference and filter files, not any capture files. After a Wireshark upgrade, compare the files with the new defaults; preference names occasionally change, and a stale key is usually ignored rather than causing an error.

Record the profile name in every report. A statement such as "analysed with profile lab-web under Wireshark 4.x" lets a reviewer reproduce the view. Without it, a difference in Decode As or relative sequence numbering can make two analysts disagree about the same file.

## Common Mistakes

The most frequent mistake is customising the Default profile for one task and then reusing it for everything. The interface gradually accumulates rules that bias analysis. Create a task profile before changing settings.

The second mistake is assuming that a profile change alters the capture. It never does. A profile changes interpretation and display only, so a colleague can open the same file with a neutral profile and verify your findings.

The third mistake is forgetting that TShark does not save preferences. A `-o` override applies to one run, while `-C` loads a stored profile. Confusing the two produces scripts that work interactively but differ when scheduled.

The fourth mistake is relying on colour alone. Colours depend on the active theme as well as the profile, so always state the filter that generated a highlight.

## Further Practice

Use the prepared capture `lab-profiles.pcapng` for these exercises.

1. Create a profile named `lab-clean` with no custom columns and name resolution disabled. Open the capture and record the first five summary lines.
2. Duplicate it into `lab-dns`, add a column for `dns.qry.name`, and save a filter for `dns.flags.response == 0`. Confirm that the first profile is unchanged.
3. Run TShark twice with `-C lab-clean` and `-C lab-dns` using `-T fields` and the same field list. Explain any difference in output.

Record the profile name beside every result you keep. Settings that are invisible in a screenshot can change decoded values.

## Version and Compatibility Notes

Profile directories and the profile selector are stable in Wireshark 4.x, but the exact set of settings stored per profile has grown over time. Themes, filter buttons, and some user tables were added in later releases. If a setting seems missing in your build, consult the User's Guide edition matching your version.

`--global-profile` and `-C` behave as documented in the TShark manual page. A global profile is useful in a shared lab machine where personal configuration is not persistent; a personal profile is better for individual work.

TShark does not save preferences. Use a profile for settings you want to keep and `-o` only for a single-run override. Confusing the two is a common reason why a script behaves differently from the GUI.

## Quick Reference

| Task | Method |
|---|---|
| Create a task profile | Click the status bar selector, then New |
| Copy an existing setup | Duplicate Default |
| Select it in TShark | `-C profile-name` |
| Find the profile directory | `tshark -G folders` |
| Use a shared profile | `--global-profile -C name` |

A profile changes interpretation and display, never the captured bytes. Record the profile name with every result so another person can reproduce the view. If a filter or colour is missing, check the selector before assuming it was never created. A neutral profile kept unchanged is useful as a control when a custom profile produces a surprising result.

## References

- [Wireshark User's Guide, Configuration Profiles](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark wiki home](https://gitlab.com/wireshark/wireshark/-/wikis/home) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
