---
title: Troubleshooting Wireshark
aliases:
  - Wireshark Troubleshooting
  - Diagnosing Wireshark Problems
tags:
  - wireshark
  - tools
  - troubleshooting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting Wireshark

> [!info]+ Key idea
>
> Most Wireshark problems fall into a few classes: permission to capture, wrong interface, wrong filter language, wrong decode, truncated packets, or a capture host that could not keep up. A systematic check of version, file metadata, Expert Information, and field availability resolves nearly all of them.

## Introduction

Wireshark has many moving parts, which means many places for a beginner to get stuck. The good news is that the failures are predictable. This note gives a repeatable diagnostic workflow and maps symptoms to causes. It assumes Wireshark 4.x on Ubuntu 24.04 or Kali Linux 2025.x and prepared lab captures.

> [!warning]+ Authorized use only
>
> Troubleshoot only on your own lab machine and with prepared captures or locally generated traffic. Do not change capture settings on a network you do not control.

## A Diagnostic Workflow

Work from the outside in.

1. Record the version with `tshark --version`. Tutorials often assume a different release.
2. Confirm the file has packets with `capinfos`.
3. Check interface availability with `tshark -D` for live problems.
4. Apply an empty filter and confirm packets are visible.
5. Open Expert Information and read the messages.
6. Check the link type and snapshot length in `capinfos`.
7. Verify a field name with `tshark -G fields` or by right-clicking a field in the GUI.
8. Compare GUI results with a TShark command that uses the same profile.

```mermaid
flowchart TD
    A["Problem observed"] --> B["Record version"]
    B --> C{"Live capture or file?"}
    C -->|Live| D["Check tshark -D and permissions"]
    C -->|File| E["Check capinfos packet count"]
    D --> F["Check capture filter and interface"]
    E --> G["Check Expert Information"]
    F --> G
    G --> H["Check link type and snapshot length"]
    H --> I["Verify field names and profile"]
```

## Problem: Cannot Capture or Permission Denied

Symptoms include an error that the interface cannot be opened, or a message that the process lacks permission. The cause is usually that `dumpcap` has not been granted the required capabilities.

```bash
# Check capabilities on the capture engine
getcap /usr/bin/dumpcap

# Confirm interfaces are visible
tshark -D
```

If `getcap` reports no capabilities, install Wireshark from the official package and choose the capability method when prompted. Do not run the whole application as root as a routine workaround. If no interfaces appear at all, confirm libpcap or Npcap is installed and that the virtual adapter is connected in the hypervisor.

## Problem: Capture Contains No Packets

Check the interface first. A capture on `lo` will not see traffic between two external VMs, and a capture on the wrong virtual adapter will be empty. Use [[Capture-Interfaces]] to list and select interfaces.

Then check the capture filter. A filter such as `tcp port 8000` records nothing if no traffic uses that port. Temporarily capture with no filter and a short timeout to confirm that packets arrive at all.

Finally check promiscuous mode and the direction of traffic. On a switched network a host sees only traffic addressed to it, broadcast, and multicast. A span port or tap is needed to observe other hosts' conversations.

## Problem: Display Filter Turns Red

A red filter bar means a syntax error. Read the error text, which usually names the unknown field or the misplaced operator. Common causes are a typo, an unclosed parenthesis, and a string that is not quoted.

Field names change between versions. Confirm with the Display Filter Reference or `tshark -G fields`. Right-clicking a field in the Packet Details pane and choosing Prepare as Filter always inserts the correct name.

A green filter that returns nothing is different. Verify the protocol exists in the capture with a bare filter such as `dns`, then check that the field is present in a packet's tree. Remember the implicit existence rule from [[Display-Filters]]: `ip.addr != 192.168.56.10` excludes frames without an IP address.

## Problem: Packets Decode as Data

If the top protocol line is Data, Wireshark could not identify the payload. Use Analyze, then Decode As, to map the port to the expected protocol. Check that the capture contains payload bytes and was not truncated by a small snapshot length.

Heuristic dissectors can also misclassify traffic. Disable the relevant heuristic in the Enabled Protocols dialog described in [[Protocol-Dissection]].

## Problem: Fields Are Missing from the Tree

Fields that depend on reassembly or on later packets may be absent. Run TShark with `-2` on a saved file to enable two-pass analysis. Confirm the protocol is enabled in the active profile. If the GUI and TShark disagree, compare profiles with `-C`.

## Problem: Expert Information Reports Malformed Packets

A malformed packet may be genuinely broken, truncated, or decoded with the wrong dissector. Compare the tree with [[Packet-Bytes]]. Check `frame.cap_len` against `frame.len`; if they differ, recapture with a larger snapshot length. If a wrong decode is suspected, remove Decode As overrides and re-dissect.

## Problem: Checksums Appear Invalid

Checksum offloading is the most common cause. A network interface may compute checksums after the capture point, so the captured bytes contain placeholder values. Confirm by capturing on a different device, such as a span port, before treating the packets as corrupt. The User's Guide explains this in its checksum section.

## Problem: Dropped Packets

Dropped packets are reported at the end of a TShark capture and in the Expert Information window. Remedies, in order:

- Add a capture filter with `-f` to reduce volume.
- Increase the buffer with `-B`.
- Disable name resolution with `-n`, especially external resolution.
- Write to a fast local disk.
- Avoid running the GUI during a high-rate capture; use `dumpcap` or TShark.

If drops persist, the host may not be fast enough for the link. A capture with drops cannot support conclusions about loss or rates.

## Problem: Output Differs Between GUI and TShark

The two front ends share dissectors but may use different profiles. Select the same profile with `-C`, confirm the same Wireshark version, and check name-resolution flags. TShark does not save preference changes, so `-o` overrides apply only to that run.

## Prepared PCAP Exercise

Use a prepared capture named `lab-troubleshoot.pcapng` that includes a truncated packet and a non-standard port carrying HTTP.

1. Run `capinfos lab-troubleshoot.pcapng` and record packet count, link type, and snapshot length.
2. Open the file and apply an empty filter. Confirm packets are visible.
3. Open Expert Information and find a message about a limited packet size.
4. Select that packet and compare `frame.len` with `frame.cap_len` in the tree.
5. Find a packet on a non-standard port that shows as Data. Apply Decode As to treat the port as HTTP.
6. Confirm that HTTP fields now appear and that a display filter such as `http` matches.
7. Reproduce steps 1 and 5 with TShark and compare results.
8. Record which problems were capture issues and which were interpretation issues.

```mermaid
flowchart TD
    A["Prepared capture with issues"] --> B["Check capinfos"]
    B --> C["Read Expert Information"]
    C --> D["Compare frame lengths for truncation"]
    C --> E["Apply Decode As for unknown port"]
    D --> F["Capture issue confirmed"]
    E --> G["Interpretation issue resolved"]
```

## Automation with Python

A diagnostic script can gather version, file metadata, and expert messages into one report.

```python
"""Collect quick diagnostics for a prepared capture."""
import subprocess

CAPTURE = "lab-troubleshoot.pcapng"

def run(command):
    result = subprocess.run(command, capture_output=True, text=True)
    return result.stdout.strip() or result.stderr.strip()

print("version:")
print(run(["tshark", "--version"]).splitlines()[0])
print("file metadata:")
print(run(["capinfos", CAPTURE]))
print("expert messages:")
print(
    run(
        ["tshark", "-n", "-r", CAPTURE, "-Y", "_ws.expert",
         "-T", "fields", "-e", "frame.number", "-e", "_ws.expert.message"]
    )
)
```

The helper returns standard error if standard output is empty, so failures are visible. Using `-n` avoids name-resolution delays during the check.

A second script verifies that a set of expected fields exists before a larger analysis run.

```python
"""Verify that key fields are present in a prepared capture."""
import subprocess

FIELDS = ["frame.number", "ip.src", "tcp.flags.syn", "dns.qry.name"]

for field in FIELDS:
    result = subprocess.run(
        ["tshark", "-n", "-r", "lab-troubleshoot.pcapng",
         "-T", "fields", "-e", field, "-c", "5"],
        capture_output=True, text=True,
    )
    present = any(line.strip() for line in result.stdout.splitlines())
    print(f"{field}: {'present' if present else 'not present'}")
```

This is useful when a script fails because a field was renamed in a different Wireshark version.

## Security Analysis

Troubleshooting itself has a security dimension. Disabling name resolution prevents leaks to external resolvers. Opening untrusted captures with an updated version reduces the risk from malicious packets. Running the GUI as root increases exposure, so use capabilities on `dumpcap` instead. Treat exported files and reassembled streams as sensitive data.

When a capture is part of an investigation, preserve the original file and work on copies. Record every Decode As override and display filter so another analyst can reproduce your view.

## When to Escalate

If Wireshark crashes while opening a capture, record the version, the file, and the console output, then try with the latest release. If a capture consistently fails on one interface, test with `dumpcap` alone to isolate the capture driver. If a dissector produces contradictory fields, consult the Display Filter Reference and the project issue tracker before assuming a bug.

## Summary

Follow a fixed order: version, file metadata, interface and permissions, filters, Expert Information, link type and snapshot length, field names, then profile differences. Most failures are configuration or interpretation issues, not missing data. Automate the checks with `tshark`, `capinfos`, and small Python wrappers.

## Worked Example: A Capture That Shows Nothing

A learner starts a capture on `enp0s8`, makes a request to a local server on `127.0.0.1`, and sees no packets. Work through the checks in order.

First, run `tshark -D`. The interface exists, so the problem is not a missing adapter. Second, run a short capture without a filter: `tshark -i enp0s8 -a duration:5`. If this also shows nothing, the traffic is not reaching that interface. The request to `127.0.0.1` stays on loopback, so this is expected. The fix is to capture on `lo` for local traffic, or to request an address on `192.168.56.0/24` from another lab VM.

If the unfiltered capture shows packets but the original filtered one did not, the filter is the cause. A filter such as `tcp port 8000` matches only that port; a local server on port 8080 produces nothing. Use `tshark -i enp0s8 -a duration:5 -f "tcp"` to confirm that TCP traffic exists, then refine the port.

If packets appear in TShark but the GUI shows an empty list, check the display filter bar and the active profile. A saved profile may carry a filter or a Decode As rule that hides or reinterprets the traffic. Clear the filter and switch to Default, as explained in [[Profiles]].

Finally, if the file exists but a later analysis finds no application data, check the snapshot length with `capinfos`. A small value truncates payloads and produces the expert message described in [[Expert-Information]].

## Diagnostic Command Reference

Keep this short list handy when working through a fault.

```bash
tshark --version                       # exact version and libraries
tshark -D                              # interfaces available to the capture engine
tshark -i lo -c 5                      # proof that capture works at all
capinfos capture.pcapng               # packet count, link type, duration
tshark -r capture.pcapng -c 5          # proof that the file can be read
tshark -G fields,dns                   # verify a field abbreviation
tshark -n -r capture.pcapng -Y "_ws.expert"  # expert messages, no lookups
tshark -G folders                      # configuration and profile locations
```

Each command is read-only except the short capture, which writes no file because `-w` is omitted. Running them in this order separates installation problems, interface problems, file problems, and interpretation problems.

## Common Mistakes

Using a display filter where a capture filter is required is the most frequent mistake. A filter typed after capture cannot recover packets that were never stored. See [[Capture-Filters]] and [[Display-Filters]] for the two syntaxes.

Assuming an empty result means a broken tool is another. A valid filter can legitimately match no packets. Confirm with a broad filter and check the protocol with a tree view.

Running the GUI as root to fix permissions is unnecessary and increases risk. Grant capabilities to `dumpcap` instead.

Ignoring version differences leads to confusing errors. Field names, statistics options, and protocol abbreviations change across releases. Record `tshark --version` in every report.

Finally, forgetting the profile explains many GUI versus command-line disagreements. Select the same profile explicitly with `-C` when comparing results.

## Escalation Checklist

If the steps above do not resolve a problem, collect the following before asking for help: the Wireshark version, the exact command or filter, the interface name, the `capinfos` output, the relevant expert messages, and whether the issue occurs with a prepared capture as well as a live capture. This information distinguishes a local configuration fault from a reproducible tool issue.

## Further Practice

Work through these faults using prepared captures only.

1. Open a prepared file that contains a truncated packet. Use `capinfos` and the Frame node to prove that the payload was cut off, then explain why no display filter can restore it.
2. Open a file containing traffic on a non-standard port. Confirm that the tree shows Data, apply Decode As, and confirm that application fields appear. Remove the override and verify the fields disappear again.
3. Run the same TShark command under two different profiles and record any difference in output. Attribute each difference to a specific preference or saved setting.

Write down the symptom, the check you ran, and the conclusion. That three-column record is the habit that makes troubleshooting repeatable.

## A Short Fault Map

Empty capture: wrong interface, wrong capture filter, or no traffic generated. Check `tshark -D` and run an unfiltered short capture.

Red filter bar: syntax error. Read the message and confirm the field name with `tshark -G fields`.

Green filter with no results: the field may be absent or the expression may use the wrong direction. Open a packet and look for the field.

Data as top protocol: wrong port mapping or truncated payload. Use Decode As and check snapshot length.

Bad checksums: likely offloading. Confirm with a capture taken at a different point.

Dropped packets: volume too high for the host. Add a capture filter, increase the buffer, and disable name resolution.

GUI and TShark disagree: different profiles or name-resolution flags. Use `-C` and `-n` for comparison.

## Version and Compatibility Notes

Menu labels and option names vary between releases. The online User's Guide currently shows a newer major version than the 4.x series assumed here, so treat a missing menu item as a version difference before treating it as a broken installation.

Statistics options are especially version-sensitive. Use `tshark -z help` and `tshark -G help` to discover what your build supports. Core options such as `-i`, `-f`, `-Y`, `-r`, `-w`, and `-T` are stable.

Always record `tshark --version` when asking for help or writing a report. Many apparent bugs are differences between the version used to create a capture and the version used to open it.

## References

- [Wireshark User's Guide, Troubleshooting and Expert Information](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [dumpcap(1) manual page](https://www.wireshark.org/docs/man-pages/dumpcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
