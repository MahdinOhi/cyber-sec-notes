---
title: Airmon-ng
aliases:
  - airmon-ng tool
  - Monitor Mode Management
tags:
  - wireless
  - aircrack-ng
  - tool
  - monitor-mode
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Airmon-ng

> [!info]+ Key idea
>
> Airmon-ng is a script that prepares a wireless adapter for auditing by stopping conflicting processes and putting the interface into monitor mode. It reports what it changed, which you must verify with `iw`, because the tool's own status message does not confirm that the radio actually entered the requested state.

## 1. Introduction and purpose

Airmon-ng is a helper script in the Aircrack-ng suite that handles the unglamorous but essential preparation work without which the capture tools cannot function. It does not capture frames; it configures the interface so that other tools can. It lists wireless interfaces, identifies processes that may interfere with mode changes, stops those processes when asked, and creates a monitor-mode interface, as described in [[Monitor-Mode]], without capturing any frames itself. It can also reverse the change and restore managed mode, as described in [[Managed-Mode]], which is the step that closes a lab cleanly.

The tool exists because changing a wireless interface mode on Linux involves several steps that must be performed in the right order: bringing the interface down, stopping services that control it, changing the type, and bringing it back up. Airmon-ng packages these steps and reports what it did, but it cannot guarantee that a driver or service will cooperate. Airmon-ng automates this sequence and reports the result, but it cannot force a driver to cooperate. Understanding what it does internally matters because failures are common and the script's status message is not proof that the interface is ready for capture. Verification with `iw dev` is part of every use, as described in [[Wireless-Interface-Inspection]].

> [!warning]+ Authorized lab only
>
> Use airmon-ng only on adapters in an isolated lab you own. The `check kill` option stops system services and can disrupt normal networking, so it belongs in a dedicated lab machine or a dedicated adapter.

## 2. History and project status

Airmon-ng has been part of the Aircrack-ng suite since early releases. It originally wrapped older tools such as iwconfig and iwlist, and newer versions use `iw` where available. The interface names it creates, such as wlan0mon, are familiar to generations of users. The script remains actively maintained as part of the suite, and this note assumes Aircrack-ng 1.7.x, which is the version family used throughout this domain. Consult the official documentation for the exact options in your version.

The script's behaviour depends on the Linux distribution, especially in how it identifies and stops conflicting processes, so the same command can produce different warnings on two machines. Where a network manager controls wireless interfaces, airmon-ng may warn that a process is interfering. On a minimal lab image fewer conflicts appear. These differences are environmental, not tool bugs, and they are why a report should state the distribution and tool version.

## 3. Syntax and important options

Airmon-ng is invoked with a subcommand or with no arguments to list interfaces.

```bash
# List wireless interfaces and detect conflicts
sudo airmon-ng

# Check processes that may interfere
sudo airmon-ng check

# Stop those processes
sudo airmon-ng check kill

# Start monitor mode on an interface
sudo airmon-ng start wlan0

# Optionally select a channel at start
sudo airmon-ng start wlan0 6

# Stop monitor mode
sudo airmon-ng stop wlan0mon
```

With no arguments, the tool prints a table of interfaces, drivers, and chipsets, which is the quickest way to see which adapter is available before any change is made. `check` lists processes that may interfere, such as network managers and DHCP clients. `check kill` terminates them, which is useful in a lab but disruptive on a general-purpose machine. `start` creates a monitor-mode interface, and `stop` removes it. The optional number after `start` selects a channel, though locking the channel with `iw` afterwards is often clearer and easier to verify, as described in [[Wireless-Channel-Selection]].

Privileges are required for mode changes and for stopping processes, so all commands use `sudo`, while listing interfaces alone does not require elevated rights. Listing interfaces does not strictly require root, but running the tool consistently with sudo avoids confusing differences in output.

### 3.1 Option summary

| Option | Purpose |
|---|---|
| no arguments | List wireless interfaces |
| check | List potentially conflicting processes |
| check kill | Stop conflicting processes |
| start INTERFACE | Create a monitor-mode interface |
| start INTERFACE CHANNEL | Create a monitor interface on a channel |
| stop INTERFACE | Remove a monitor-mode interface |

The exact output of each command depends on the system and the installed version and is therefore not reproduced here. Record what you observe in the lab, and verify every change with `iw dev`.

## 4. Internal working

Airmon-ng is a shell script rather than a compiled program. It queries interfaces, matches drivers, and calls system commands to change modes. When it creates a monitor-mode interface, it may create a new virtual interface rather than changing the original, depending on the driver. This is why the resulting name is often wlan0mon rather than wlan0. The new interface is the one later tools must use, and forgetting this is the most common reason a capture command appears to do nothing.

The script also warns about processes that hold the interface, such as a network manager that may try to reconnect automatically after the mode change. A network manager may restart a service after it is killed, which is why a monitor interface sometimes reverts to managed mode. This behaviour is described in [[Monitor-Mode-Problems]], and it is why a monitor interface should always be verified immediately after it is created. The script's warnings are informative, not guarantees, so verification remains necessary, and a clean warning-free run does not replace checking the interface state afterward.

```mermaid
flowchart TD
    START["airmon-ng start wlan0"] --> CHECK["Check conflicting processes"]
    CHECK --> DOWN["Bring interface down"]
    DOWN --> MODE["Set monitor mode"]
    MODE --> UP["Bring interface up"]
    UP --> VERIFY["Verify with iw dev"]
```

The diagram shows the internal steps. Each is simple, and a failure at any step leaves the interface in an unusable state. Knowing the steps makes troubleshooting systematic: check which step failed rather than repeating the whole command and hoping for a different outcome.

### 4.1 Why verification is mandatory

The script prints a message such as "monitor mode enabled," but that message reflects the command it issued and not a confirmed radio state, which is why it can be misleading on a misbehaving driver. A driver may accept the mode change but deliver no frames, or a conflicting service may revert it. The authoritative check is `iw dev wlan0mon info`, which reports the current type and frequency. Only after that check should a capture begin. See [[Wireless-Interface-Inspection]].

## 5. Practical: a complete workflow

The following sequence prepares, verifies, uses, and restores a monitor-mode interface on an owned lab adapter.

```bash
# Inspect before any change
iw dev
sudo airmon-ng

# Stop conflicting processes in the lab
sudo airmon-ng check kill

# Create the monitor interface
sudo airmon-ng start wlan0

# Record the new name and confirm the mode
iw dev
iw dev wlan0mon info
```

The final command should report `type monitor` and a frequency. If it reports a different name, use that name in all later commands. If it reports an error, the driver may not support monitor mode or a conflicting service may still hold the interface, as described in [[Driver-Compatibility]] and [[Monitor-Mode-Problems]].

Use the interface for a short survey to confirm frames arrive:

```bash
sudo timeout 15 airodump-ng wlan0mon
```

If networks appear, the interface is working and frames are reaching the capture tool on that channel, which is the only meaningful confirmation. Then lock to the lab channel for capture, as described in [[Airodump-ng]]. At the end of the lab, restore the original state:

```bash
# Remove the monitor interface
sudo airmon-ng stop wlan0mon

# Confirm restoration
iw dev
iw dev wlan0 info
```

The interface should be back in managed mode with its original name, ready for ordinary use. If it is not, the cleanup is incomplete, and the lab is not finished. Record the before and after states in the lab notes.

> [!tip]+ Record the exact name
>
> The monitor interface name is not guaranteed. Write down what `iw dev` reports after `airmon-ng start` and use that exact name in every later command.

## 6. Security analysis

Airmon-ng itself does not attack anything; it changes interface state. However, the resulting monitor interface enables passive capture and, on supported hardware, injection. The ethical boundary is therefore at the moment the tool is used: it belongs in a lab with owned equipment, and the same interface state on a machine near a third-party network would enable unacceptable observation. The `check kill` option has a side effect beyond security, because it terminates services that may be needed for normal connectivity. On a shared machine this can disrupt other work, which is a practical reason to use a dedicated lab adapter.

Leaving an adapter in monitor mode after a lab is a common mistake. It can prevent normal network access and may cause a later user to wonder why connectivity is broken. Cleanup is part of the task, and verification with `iw dev` makes it real. This discipline is required by the vault's lab standards.

A monitor interface captures frames from every network within range on the tuned channel, not only your lab, which is why physical containment and filtering matter even in a controlled exercise. If neighbours are in range, their identifiers may be recorded. Filter captures by BSSID and restrict file permissions, as described in [[BSSID-and-Client-Analysis]] and [[Wireless-Monitoring]].

## 7. Advanced: working without airmon-ng

Airmon-ng is a convenience, not a requirement, and knowing the manual equivalent makes you independent of the script's behaviour. The same result can be achieved directly with `ip` and `iw`, as described in [[Monitor-Mode]]. This is useful when the script behaves unexpectedly or when a distribution does not include it. The manual steps are to bring the interface down, set the type with `iw dev INTERFACE set type monitor`, and bring it up again. Verification is identical.

Manual control gives finer handling of virtual interfaces and channel selection. A learner should perform the operation both ways once, recording each command and the resulting `iw dev` output. This removes dependence on a script and deepens understanding of the interface state. The manual method is also easier to automate in a small script because each step has a clear failure point and a distinct command whose result can be checked.

For automation, a script can run `airmon-ng check kill`, start the interface, confirm the type with `iw`, and exit with a clear error if any check fails. Keep the script simple, log each step, and use a dedicated adapter. Label educational scripts as such and never point them at hardware connected to production networks.

## 8. A worked lab session with airmon-ng

A learner begins by recording the original state with `iw dev` and `sudo airmon-ng`. The output shows the adapter name, its driver, and any process that may control it. In a lab image there may be few conflicts, but on a full desktop distribution a network manager often appears. Deciding whether to stop it is part of the exercise: on a dedicated lab adapter it is safe, while on the machine's only connection it is not. The learner records the decision and its reason.

After stopping conflicts, `airmon-ng start wlan0` is run and the new interface name is recorded from `iw dev`. The learner then checks the type and frequency with `iw dev wlan0mon info`. If the type is monitor and the frequency matches the lab access point's channel, preparation is complete. A short airodump-ng survey confirms that frames arrive. Each verification produces a value that goes into the lab notes, so the session is reproducible.

The capture itself follows the workflow in [[Airodump-ng]]. When it is finished, the learner runs `airmon-ng stop wlan0mon` and verifies that the interface is back in managed mode. A final `iw dev` shows the original state and confirms that the adapter is ready for ordinary use again. If a conflicting process was stopped, the learner restarts it according to the distribution's documented method. The lab notes should state that cleanup was performed and verified, not merely intended.

This routine, repeated until it becomes automatic, is what separates careful work from trial and error in every later exercise. The same sequence applies on any distribution, with only the conflict-handling details changing. Recording tool versions and exact commands makes the result portable across machines and supports the reporting standards of this vault.

## 9. Common failure patterns

One pattern is that `airmon-ng start` reports success but `iw dev` still shows managed mode. This usually means a service reclaimed the interface. The response is to identify and stop the conflicting process again, or to use manual mode setting, as described in [[Monitor-Mode-Problems]]. Repeating the start command without diagnosing the cause rarely helps.

A second pattern is that the monitor interface exists but receives no frames. This often means the channel is wrong, the regulatory domain blocks it, or the driver reports monitor mode without delivering frames to userspace. Check the frequency with `iw dev`, then verify with a short airodump-ng survey. A driver limitation is described in [[Driver-Compatibility]].

A third pattern is that injection fails while capture works. This is a separate capability and not a fault in airmon-ng. Confirm injection support in `iw list` and with a controlled test on your own access point, as described in [[Aireplay-ng]]. Understanding which stage fails prevents misplaced troubleshooting.

## 10. Common mistakes

A common mistake is using the original interface name after airmon-ng created a new one. Always confirm with `iw dev`.

Another mistake is running `check kill` on a machine whose normal connectivity you need. Use a dedicated lab adapter or image.

A third mistake is treating the script's success message as proof. Verify the mode and channel with `iw` before capturing, because the message reports an attempted command rather than the resulting radio state.

A fourth and final mistake is skipping cleanup after the exercise is complete. An adapter left in monitor mode is a visible sign of an unfinished lab and can prevent the machine from reconnecting normally.

## References

- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `ip(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ip.8.html. Accessed 2026-11-25.
- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Supported cards" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=compatibility_drivers. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
