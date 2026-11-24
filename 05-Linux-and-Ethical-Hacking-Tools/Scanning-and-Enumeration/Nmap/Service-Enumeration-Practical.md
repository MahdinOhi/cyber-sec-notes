---
title: Service Enumeration Practical
aliases:
  - Nmap Service Enumeration Lab
  - Practical Banner Collection
  - Nmap -sV -sC Workflow
tags:
  - nmap
  - enumeration
  - service-detection
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Service Enumeration Practical

> [!info]+ Key idea
>
> Service enumeration is the step that turns a list of open ports into a description of what each service announces. In the lab you combine `-sV`, safe NSE scripts, and independent clients, then write a table that separates observed facts from interpretation.

> [!warning]+ Authorized use only
>
> Enumerate only `192.168.56.20` inside `192.168.56.0/24`. Use dummy accounts and local services you started. Never collect real credentials or query public systems. Use safe and discovery scripts only, and restore snapshots afterwards.

## Relationship to the theory path

The theory of probes and matches is in `Reconnaissance-Tools/Nmap/Service-Detection.md`, version strings and CPE are in `Reconnaissance-Tools/Nmap/Version-Detection.md`, and script mechanics are in `Reconnaissance-Tools/Nmap/NSE.md`. This note is the practical assembly step: building one enumeration command, validating each result, and producing a structured report. Earlier single-topic exercises are in [[Service-Detection-Practical]], [[Version-Detection-Practical]], and [[NSE-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify script names with `nmap --script-help` in your lab. Illustrative output is labelled and is not captured from a live scan.

## What enumeration adds

A port scan answers "which doors are open". Enumeration answers "what does each door say when addressed politely". The answer is assembled from three sources:

- Service probes from `-sV`, which identify product and version.
- Safe NSE scripts, which read headers, titles, or key fingerprints.
- Independent clients such as `curl`, `nc`, and `dig`, which confirm what Nmap reported.

```mermaid
flowchart TD
    A["Open ports from -sS"] --> B["Service probes with -sV"]
    B --> C["Safe scripts with -sC"]
    C --> D["Independent client checks"]
    D --> E["Merge into evidence table"]
    E --> F["Mark confirmed and unconfirmed fields"]
    F --> G["Write enumeration report"]
```

The diagram emphasises the merge step. A report is built from multiple sources, not from a single command's output copied verbatim.

## Lab preparation

Prepare a small, known service set on the target `192.168.56.20`:

```bash
sudo systemctl start ssh
python3 -m http.server 8080 --bind 192.168.56.20
sudo ss -lntp
```

`systemctl start ssh` starts the SSH service. The Python command serves a directory over HTTP on the lab address only. `ss -lntp` lists the resulting TCP listeners for ground truth. Keep the served directory empty of sensitive files.

From the scanner, save a fresh port scan before enumerating:

```bash
sudo nmap -sS -p 21,22,53,80,443,445,8080 192.168.56.20 -oA nmap/enum-ports
```

`-sS` gives clean port states, and the `-p` list covers common services plus the lab HTTP port. `-oA nmap/enum-ports` saves the baseline. Enumeration should act only on ports this scan reports as open.

## Exercise 1: combined service and script enumeration

```bash
sudo nmap -sS -sV -sC -p 22,80,8080 --version-light 192.168.56.20 -oA nmap/enum-main
```

`-sS` establishes port state. `-sV` probes services for product and version. `-sC` runs default scripts on the discovered services. `-p 22,80,8080` limits work to the known listeners. `--version-light` keeps probe count modest for the first pass. `-oA nmap/enum-main` saves all output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5
| ssh-hostkey:
|   3072 aa:bb:cc:dd:ee:ff:00:11:22:33:44:55:66:77:88:99 (RSA)
|_  256 11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff:00:11 (ED25519)
80/tcp   open  http    SimpleHTTPServer 0.6 (Python 3.12.3)
|_http-title: Lab test page
8080/tcp open  http    SimpleHTTPServer 0.6 (Python 3.12.3)
|_http-title: Lab test page
```

Read each block as separate evidence. The `VERSION` column comes from `-sV`. The `ssh-hostkey` block comes from a script and reports fingerprints that you can compare with the target's `/etc/ssh/ssh_host_*_key.pub` files. The `http-title` lines come from another script and report page titles only.

## Exercise 2: enumerate HTTP headers

```bash
nmap -sV --script "http-title,http-headers" -p 80,8080 192.168.56.20
```

`--script "http-title,http-headers"` selects two safe HTTP scripts and quotes the list so the shell passes it intact. `-p 80,8080` limits the experiment to web ports. `-sV` provides service context.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE
80/tcp   open  http
| http-headers:
|   HTTP/1.0 200 OK
|   Server: SimpleHTTP/0.6 Python/3.12.3
|   Content-type: text/html
|_  (Request type: GET)
|_http-title: Lab test page
```

Confirm with an independent client:

```bash
curl -sSI http://192.168.56.20:8080/
```

`curl -sSI` sends a HEAD request, prints only headers, and suppresses progress output. Compare the `Server` line with Nmap's output. Agreement increases confidence; disagreement means one tool saw a different response, which belongs in the report as a discrepancy.

## Exercise 3: enumerate SSH safely

```bash
nmap --script ssh-hostkey --script-args "ssh_hostkey=full" -p 22 192.168.56.20
```

`--script ssh-hostkey` selects the script that retrieves server key fingerprints. `--script-args "ssh_hostkey=full"` asks it to print full fingerprints; this is a display option, not an authentication attempt. `-p 22` limits the target port.

Verify locally on the target:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

`ssh-keygen -lf` prints the fingerprint of a public key file. If the fingerprint matches Nmap's ED25519 line, the script observed the real host key. This is a strong, reproducible enumeration result with no credentials involved.

## Exercise 4: check anonymous access without real credentials

```bash
nmap -sV --script ftp-anon -p 21 192.168.56.20
```

`--script ftp-anon` runs a script that tests whether an FTP server allows anonymous login. In this lab no FTP server is running, so the port should be closed and the script should not run. That is the point: a script only acts on a port reported open. If you deliberately start a lab FTP server for this exercise, configure it with a dummy shared directory and no real data, then record the exact script output rather than assuming a result.

Do not add credentials with `--script-args` in this path. Any argument containing a password would be visible in process listings and saved logs, which is exactly the habit a lab should not teach.

## Exercise 5: validate with independent clients

```bash
curl -sS http://192.168.56.20:80/ | head -n 5
nc -vz 192.168.56.20 22
```

`curl -sS` fetches the lab page and reports errors; `head -n 5` shows the first lines. `nc -vz` attempts a TCP connection to port 22 without sending data and prints the result verbosely. These checks prove reachability and service response without relying on Nmap's interpretation.

## Building the evidence table

A useful enumeration report is a table with one row per service:

| Port | State | Service name | Product | Version evidence | Script evidence | Confirmed by |
|---|---|---|---|---|---|---|
| 22/tcp | open | ssh | OpenSSH | 9.6p1 Ubuntu 3ubuntu13.5 | ssh-hostkey fingerprints | `ssh-keygen -lf` |
| 80/tcp | open | http | SimpleHTTPServer | 0.6 Python 3.12.3 | http-title `Lab test page` | `curl` |
| 8080/tcp | open | http | SimpleHTTPServer | 0.6 Python 3.12.3 | http-headers `Server` line | `curl -sSI` |

Each column has a source. The report writer should never fill a cell with an assumption. When evidence is missing, write "not observed" rather than guessing.

## Python XML parsing: a combined enumeration table

This script joins service data and script output from the same XML file into tab-separated rows.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/enum-main.xml")
root = tree.getroot()

for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        state = port.find("state")
        if state is None or state.get("state") != "open":
            continue
        service = port.find("service")
        name = service.get("name", "?") if service is not None else "?"
        product = service.findtext("product", "") if service is not None else ""
        version = service.findtext("version", "") if service is not None else ""
        scripts = port.findall("script")
        script_names = ",".join(s.get("id", "?") for s in scripts)
        outputs = " | ".join(s.get("output", "") for s in scripts)
        print(f"{ip}\t{port.get('portid')}/{port.get('protocol')}\t"
              f"{name}\t{product}\t{version}\t{script_names}\t{outputs}")
```

`ET.parse` loads the combined scan. The `state` check keeps only open ports, which matches the rule that scripts act on discovered services. `service.findtext` reads product and version with a safe default. `port.findall("script")` collects every script result for that port; names and outputs are joined into single cells with commas and pipes. The tab separator makes the result easy to paste into a spreadsheet.

Expected behaviour with the illustrative scan is three open-port rows, including SSH and two HTTP rows. If script columns are empty, check that `-sC` or `--script` was used.

## Security analysis

Enumeration is more revealing than a port scan and therefore more visible:

- Version probes send malformed or unusual requests that web servers may log.
- Scripts often set distinctive User-Agent strings.
- Independent clients create normal application log entries that can be correlated with the scan window.

Defensive measures include restricting management services to authorised networks, logging request patterns, and keeping dummy or minimal banners on lab services. In a real environment, patch decisions should come from installed package inventories, not from banners collected this way.

Limitations to state in the report: a banner is a claim by the service, a script may fail silently, a proxy can change responses, and enumeration is a snapshot. Never claim that a service is vulnerable based only on its version string.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| Script output missing | Ran `-sV` without `-sC` or `--script` | Add scripts and re-scan |
| SSH fingerprint mismatch | Compared key type incorrectly | Match the algorithm label as well as the hex |
| HTTP title empty | Server returned no HTML title | Use `curl` to inspect the response body |
| Port not enumerated | Not open in baseline scan | Return to [[TCP-Scanning-Practical]] |
| Python script prints only service rows | No script elements in XML | Verify the `-sC` scan file name |

## Option-by-option reference

Enumeration combines flags from several earlier notes. The table explains each one in the context of a combined run.

| Option | Role | Practical consequence |
|---|---|---|
| `-sS` | SYN scan | Establishes the open-port list that enumeration acts on |
| `-sV` | Version detection | Adds product, version, and CPE fields |
| `-sC` | Default scripts | Runs standard safe scripts on discovered services |
| `--script` | Script selection | Names specific scripts such as `http-title` |
| `--script-args` | Script arguments | Supplies dummy values only; never real credentials |
| `--version-light` | Intensity 2 | Reduces probe count for a first enumeration pass |
| `--version-all` | Intensity 9 | Increases detail when a version is important |
| `-p` | Port specification | Keeps scripts away from services you did not prepare |
| `-oA` | All formats | Saves text, XML, and grepable output together |

The order of flags does not change the packets, but a consistent order makes commands reviewable: scan type, detection, scripts, ports, output, target. Report writers should copy the exact command line from the `args` attribute of the XML root rather than retyping it from memory.

One practical caution about `-sC`: default scripts can change between Nmap releases because the category assignment is maintained by the project. A report should therefore name both the Nmap version and the scripts that actually produced output, which you can read from XML. This is more reliable than assuming that `-sC` always runs the same set.

## Verification checklist

Use this checklist to validate an enumeration report:

1. Confirm the open-port list with `sudo nmap -sS -p ...` before enumerating.
2. Record ground truth on the target with `sudo ss -lntp`.
3. Run `-sV -sC` on the open ports only, saving with `-oA`.
4. For each service, note the product, version, and script output separately.
5. Confirm at least one HTTP result with `curl -sSI` or `curl -sS`.
6. Confirm an SSH fingerprint with `ssh-keygen -lf` on the target.
7. Parse the XML and verify that every reported script id exists in the file.
8. Mark any field that lacks independent confirmation as unconfirmed.
9. Stop temporary services and restore snapshots.

The last two steps protect the report from exaggeration. It is common for a script to return an empty string or a partial banner; that is still evidence, but it does not support a strong statement about the service. Writing "unconfirmed" is more useful than filling the gap with an assumption.

## Advanced: an evidence CSV with confirmation flags

The table earlier in this note was written by hand. This small script produces a similar table from XML and lets you add a confirmation column after review.

```python
#!/usr/bin/env python3
import csv
import xml.etree.ElementTree as ET

root = ET.parse("nmap/enum-main.xml").getroot()
rows = []
for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        state = port.find("state")
        if state is None or state.get("state") != "open":
            continue
        service = port.find("service")
        name = service.get("name", "?") if service is not None else "?"
        version = service.findtext("version", "") if service is not None else ""
        scripts = port.findall("script")
        ids = ",".join(s.get("id", "?") for s in scripts)
        rows.append([ip, port.get("portid"), name, version, ids, ""])

with open("nmap/enum-evidence.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["ip", "port", "service", "version", "scripts", "confirmed"])
    writer.writerows(rows)
```

`csv.writer` writes a header and one row per open port. The final `confirmed` column is left empty on purpose: you fill it after checking each service with `curl`, `nc`, or `ssh-keygen`. Keeping the confirmation step manual is deliberate, because an automated script cannot know which independent check you actually performed. `newline=""` follows the documented pattern for cross-platform CSV output.

## Scope discipline during enumeration

Enumeration is the point in the workflow where curiosity most often leads to unintended targets. A script expression can expand to dozens of scripts, and a broad port range can open services you did not prepare. Keep the lab rule simple: enumerate only ports that appeared open in the saved baseline scan, and only with scripts whose category you have reviewed.

Write the baseline file name at the top of your working notes. When you add a script, record its name and the reason you chose it next to the service it targets. If a script produces no output, that is a result too; it does not justify widening the target range or switching to a more intrusive category.

This discipline also improves the final report. A reader can follow a chain from scope to baseline scan to selected scripts to evidence table. Breaking that chain by enumerating everything at once produces a large amount of output that is difficult to attribute and easy to over-interpret. Small, explained steps are faster to review than one broad command.

## Cleanup

Stop the Python HTTP server with Ctrl+C, restore snapshots, and keep the XML and table for [[Result-Analysis-Practical]]. Remove any dummy argument files you created.

## Knowledge check

1. Which three evidence sources feed an enumeration report?
2. Why should scripts run only on ports reported open?
3. What does `ssh-keygen -lf` verify in this lab?
4. Why must a version string not be treated as a vulnerability?
5. How does the Python script join services and scripts from XML?

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine Documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: NSE Script Selection](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [cURL Manual](https://curl.se/docs/manpage.html) — Daniel Stenberg and contributors, current. Accessed 2026-11-25.
- [OpenSSH `ssh-keygen` Manual](https://man.openbsd.org/ssh-keygen.1) — OpenBSD project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
