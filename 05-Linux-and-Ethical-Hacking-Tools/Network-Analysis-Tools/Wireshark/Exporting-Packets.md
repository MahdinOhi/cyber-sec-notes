---
title: Exporting Packets
aliases:
  - Wireshark Export Packets
  - Exporting Capture Data
tags:
  - wireshark
  - tools
  - export
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Exporting Packets

> [!info]+ Key idea
>
> Wireshark can export a subset of packets to a new capture file, export decoded packet details as text, CSV, JSON, or XML, export raw bytes, and extract transferred objects such as HTTP files. TShark and `editcap` reproduce these operations from the command line, which is how exports become repeatable lab steps.

## Introduction

Analysis often produces a smaller artifact: a trimmed capture containing only the relevant packets, a CSV table for a report, a text file of decoded fields, or a file extracted from a web response. Wireshark groups these operations under export menus, and each has a command-line equivalent.

This note distinguishes four jobs that are easy to confuse: saving the whole file under a new name, exporting selected packets into a new capture, exporting decoded dissections as text, and exporting raw bytes or objects.

> [!warning]+ Authorized use only
>
> Export only from prepared captures or traffic generated in your own lab. Exported streams, objects, and byte files can contain credentials and personal data, so store them in a restricted directory and delete them after the exercise.

## Save As Versus Export Specified Packets

File, then Save As, writes the current file under a new name. It can also choose a different file format and apply options such as compression. It does not remove packets based on a display filter unless you explicitly choose a packet range.

File, then Export Specified Packets, is the tool for creating a smaller capture. It offers:

- All packets, or only displayed packets, or a range.
- Selected packets only.
- A range using frame numbers such as `1-100`.
- Whether to preserve the original file or write a new one.
- The output format, normally pcapng or pcap.
- Options to discard unselected packets while keeping dependent packets such as fragments.

Displayed packets means the packets currently visible after applying a display filter. This is the quickest way to produce a file containing, for example, only DNS traffic.

```mermaid
flowchart TD
    A["Open prepared capture"] --> B["Apply display filter"]
    B --> C["File Export Specified Packets"]
    C --> D["Choose displayed packets or a frame range"]
    D --> E["Write a new pcapng file"]
    E --> F["Verify with capinfos and TShark"]
```

## Export Packet Dissections

File, then Export Packet Dissections, writes decoded information as text rather than raw packets. Formats include plain text, CSV, JSON, and XML, with options controlling how much of the tree to include.

This is the right choice when a report needs a readable table of field values. CSV is convenient for spreadsheets. JSON and XML preserve structure for programs. Plain text resembles TShark's `-V` output.

In TShark the equivalent is selected with `-T`:

```bash
# CSV-style field export with a header
tshark -r lab-export.pcapng -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst -e _ws.col.Protocol \
  > lab-export.csv

# Full detail as text
tshark -r lab-export.pcapng -V > lab-export-detail.txt

# Structured JSON
tshark -r lab-export.pcapng -T json > lab-export.json

# Packet Details Markup Language, an XML format
tshark -r lab-export.pcapng -T pdml > lab-export.pdml
```

Redirect standard output to a file because `-w` writes raw packet data, not text. Add `-Y` to limit the exported packets, and `-x` or `--hexdump` if you also need raw bytes in a text report.

## Exporting a Subset of Packets with TShark

When reading a file, TShark applies `-Y` before writing with `-w`. Packets that match are written; packets that do not match are discarded.

```bash
# Write only DNS packets to a new capture
tshark -r lab-export.pcapng -Y "dns" -w lab-dns-only.pcapng

# Write one TCP stream
tshark -r lab-export.pcapng -Y "tcp.stream eq 0" -w lab-stream0.pcapng

# Choose the output format explicitly
tshark -r lab-export.pcapng -Y "http" -F pcap -w lab-http.pcap

# Verify the result
capinfos lab-dns-only.pcapng
tshark -r lab-dns-only.pcapng -Y "dns"
```

The manual page notes that display filters are not supported when capturing and saving at the same time. The example above reads an existing file, so `-Y` works. For a live capture, use the capture filter `-f` to control what is saved.

## editcap for File-Level Operations

`editcap` is part of the Wireshark distribution and is designed for capture-file manipulation. It can select frame ranges, split files, change formats, shift timestamps, and drop duplicate packets.

```bash
# Select frames 1 through 50
editcap lab-export.pcapng lab-first50.pcapng 1-50

# Split into files of 100 packets each
editcap -c 100 lab-export.pcapng lab-part.pcapng

# Convert format
editcap -F pcap lab-export.pcapng lab-converted.pcap

# Remove duplicate packets
editcap -D lab-export.pcapng lab-dedup.pcapng
```

Frame numbers are those shown in the Wireshark packet list and in `frame.number`. After editing, verify with `capinfos` and confirm the expected protocols still appear with a display filter.

## Export Selected Packet Bytes

Right-clicking a field in the Packet Details pane and choosing Export Selected Packet Bytes writes only those bytes to a binary file. File, then Export Packet Dissections, also offers an option to export selected packet bytes.

From the command line, use TShark field output with the `@` prefix, which prints raw bytes as hexadecimal, or JSON with `-x` for whole frames.

```bash
# Raw bytes of a TCP payload as hexadecimal
tshark -r lab-export.pcapng -Y "tcp.len > 0" \
  -T fields -e @tcp.payload | head -n 5

# Whole frame raw hex from JSON
tshark -r lab-export.pcapng -c 1 -T json -x
```

The `@` operator is documented in the TShark manual page and in [[Packet-Bytes]]. It returns the undecoded bytes of the field, which is what you want for binary payloads.

## Export Objects

File, then Export Objects, extracts files transferred by protocols such as HTTP, SMB, and TFTP. For HTTP it lists objects seen in the capture and lets you save them individually. This is useful in a lab when a local server delivered a file you want to inspect.

TShark exposes some of this through `-z` export functions and the `-U` tap option. Use `tshark -z help` and an empty tap name to see which taps exist in your version.

```bash
# Discover available taps and export-related statistics
tshark -U ? 2>&1 | head -n 20
tshark -z help | findstr /i "export http object"
```

The second command uses Windows PowerShell string filtering; on Linux use `grep -i` instead. Exact tap names vary by version, so treat this as a discovery step rather than a fixed command.

## Export TLS Session Keys

Wireshark can export TLS session keys from a capture when it has the necessary secrets. The resulting file can be reused with the decryption settings in [[TLS-Analysis-Wireshark]]. Keep such files inside the lab and delete them afterwards because they allow decryption of the associated sessions.

## Prepared PCAP Exercise

1. Start a local HTTP server on `127.0.0.1:8000` and capture with `tshark -i lo -a duration:20 -w lab-export.pcapng` while making a few requests.
2. Apply the display filter `http` in the GUI and export displayed packets to `lab-http-only.pcapng`.
3. Verify the new file with `capinfos` and confirm that a non-HTTP filter returns nothing.
4. Export packet dissections as CSV and open the result in a text editor.
5. Right-click an HTTP header field and export the selected bytes. Inspect the file with a hex viewer.
6. Reproduce steps 2 and 4 from the command line using the TShark commands above.
7. Use `editcap` to split the original file into parts of ten packets and verify each part.

```mermaid
flowchart TD
    A["Prepared mixed capture"] --> B["Filter to displayed packets"]
    B --> C["Export subset to new pcapng"]
    C --> D["Export dissections as CSV"]
    D --> E["Export selected bytes"]
    E --> F["Verify with capinfos and TShark"]
```

## Automation with Python

A Python script can export a filtered capture and then parse the exported CSV in one pass.

```python
"""Export HTTP packets and parse their fields as CSV."""
import csv
import io
import subprocess

SOURCE = "lab-export.pcapng"
SUBSET = "lab-http-export.pcapng"

subprocess.run(
    [
        "tshark", "-r", SOURCE, "-Y", "http", "-w", SUBSET
    ],
    capture_output=True, text=True, check=True,
)

result = subprocess.run(
    [
        "tshark", "-r", SUBSET, "-n",
        "-T", "fields", "-E", "header=y", "-E", "separator=,", "-E", "quote=d",
        "-e", "frame.number", "-e", "http.request.method", "-e", "http.host",
    ],
    capture_output=True, text=True, check=True,
)
rows = list(csv.DictReader(io.StringIO(result.stdout)))
print(f"exported {len(rows)} HTTP rows")
```

The export step happens first, so all later analysis works on the smaller file. This pattern is useful for producing evidence bundles from a large capture.

A second script uses `editcap` to select a frame range and verifies the result.

```python
"""Create a frame-range subset and report its packet count."""
import subprocess

subprocess.run(
    ["editcap", "lab-export.pcapng", "lab-range.pcapng", "1-20"],
    capture_output=True, text=True, check=True,
)

result = subprocess.run(
    ["capinfos", "-c", "lab-range.pcapng"],
    capture_output=True, text=True, check=True,
)
print(result.stdout.strip())
```

`capinfos -c` prints only the packet count. A result of twenty confirms the range selection worked, assuming the source file has at least twenty frames.

## Common Errors

If an exported capture appears empty, check that a display filter was active and matched packets. Exporting selected packets with no selection produces an empty file.

If CSV output has broken columns, add `-E quote=d` and parse with a CSV library rather than splitting on commas.

If `-Y` appears to be ignored during export, confirm you are reading a file with `-r`. Display filters are not applied when capturing directly to a file.

If an exported object is incomplete, the capture may have truncated the payload. Check the frame length fields as described in [[Packet-Bytes]].

## Security Notes

Exported files are copies of evidence. Keep an unmodified original and work on copies. Record the display filter, frame range, and tool version used for each export so another person can reproduce it. Delete exported credentials or objects after the exercise.

## Summary

Use Export Specified Packets or TShark with `-Y` and `-w` to create a smaller capture, `-T` formats for decoded text, the `@` operator for raw bytes, and Export Objects for transferred files. Verify every export with `capinfos` and a follow-up display filter, and automate the steps in Python for repeatability.

## Worked Example: Building an Evidence Bundle

A lab exercise asks for a small package that supports one finding: a local web server returned an error to a client. Start from the prepared capture and build the bundle in a dedicated directory.

First, preserve the original file unchanged. Copy it into the directory and record its size with `capinfos`. Never edit the only copy.

Second, apply the display filter `http.response.code >= 400` and export displayed packets to `errors.pcapng`. Verify with `capinfos` that the new file has fewer packets than the original, then confirm with `tshark -r errors.pcapng -Y "http"` that only HTTP packets remain.

Third, export a CSV table of the relevant fields: frame number, request URI, and status code. Use `-E header=y -E quote=d` so the table parses cleanly.

Fourth, follow the TCP stream of one error and save the reassembled dialogue as `stream.txt`. Note the stream number in the report, so a reviewer can reproduce the view from `errors.pcapng` with `tcp.stream eq N`.

Fifth, write a short text file listing the exact commands, the Wireshark version, and the profile used. An export without its command line is difficult to reproduce.

The result is a bundle containing the original, a filtered subset, a structured table, a readable stream, and a command log. Each artifact answers a different question and all of them point back to the same frames.

## Advanced Export Techniques

Selecting packets by frame range is useful when a finding is confined to a known interval. `editcap` accepts ranges such as `1-50` and can also split a file into equal parts with `-c`. After any structural edit, verify with `capinfos` and confirm the expected protocols with a display filter; a wrong range is easy to spot at that point.

When exporting fields, remember that some fields occur more than once. TShark joins multiple occurrences with an aggregator character, which defaults to a comma. Use `-E aggregator=/s` to switch to a space if comma-separated output would be ambiguous, and quote values with `-E quote=d` for CSV.

Raw byte export deserves care with encoding. The `@` prefix prints hexadecimal, which is unambiguous. Writing a payload directly to a binary file and then treating it as text can produce unreadable results when the payload contains compression or encryption.

Merging captures before export is sometimes necessary when a conversation spans two files, such as captures taken on two interfaces. `mergecap` orders packets by timestamp. Check that the link-layer types match, or the merged file will decode inconsistently.

## Common Mistakes

Exporting with no packets selected produces an empty file. Check the displayed packet count before starting.

Confusing Save As with Export Specified Packets is common. Save As writes the whole file under a new name; the export dialog is what applies the current display filter or range.

Using `-w` for text output is a frequent scripting error. The manual page is explicit that `-w` writes raw packet data. Redirect standard output for text formats.

Finally, treating an exported file as the original is a mistake in any investigative workflow. Keep the unmodified capture and work on copies, recording every transformation.

## Further Practice

Use the prepared capture `lab-export.pcapng` for these exercises.

1. Export displayed packets after the filter `tcp.flags.syn == 1`. Verify with `capinfos` that the subset is smaller and with a display filter that it contains only SYN packets.
2. Export the same subset as CSV with `-E header=y -E quote=d`, then parse it in Python with `csv.DictReader`. Confirm the row count equals the packet count from `capinfos`.
3. Use `editcap -c 10` to split the original into files of ten packets. Check the first and last frame numbers in each part with TShark field output.

Record the display filter, frame range, and format for every export. These three details define what the artifact contains.

## Version and Compatibility Notes

The export dialog labels are stable across Wireshark 4.x, but some TShark statistics and tap names for object export vary. Use `tshark -z help` and `tshark -U ?` to discover what your build supports. The GUI Export Objects window is the most portable way to extract HTTP files.

`-E` options are stable and well documented in the manual page. When a field contains a comma, always add `-E quote=d` and parse with a real CSV library; splitting on commas silently corrupts data.

Format conversion preserves bytes but not metadata that the target format cannot hold. Converting pcapng to classic pcap loses interface names, comments, and multiple-interface structure. Verify with `capinfos` after conversion.

## References

- [Wireshark User's Guide, File Input Output and Printing](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [editcap(1) manual page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
