---
title: Service Detection Practical
aliases:
  - Nmap -sV Service Lab
  - Practical Service Identification
  - Nmap Service Names Lab
tags:
  - nmap
  - service-detection
  - enumeration
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Service Detection Practical

> [!info]+ Key idea
>
> Service detection replaces a guess based on a port number with evidence from the wire. In the lab you know which services are running, so you can watch Nmap probe a port, compare the returned banner with its probe database, and record how confident the identification is.

> [!warning]+ Authorized use only
>
> Every probe stays inside `192.168.56.0/24`. Use only services you started yourself on `192.168.56.20`, with dummy credentials. Never send probes to public systems. Take a snapshot before the exercises and restore it afterwards.

## Relationship to the theory path

The probe database, match strings, and the difference between a table-based guess and a probed match are explained in `Reconnaissance-Tools/Nmap/Service-Detection.md`. The version strings and CPE identifiers that follow from those probes are covered in `Reconnaissance-Tools/Nmap/Version-Detection.md`. This note is the hands-on layer: running `-sV`, controlling probe intensity, reading the service column, and reporting identification confidence. See [[Nmap-Practical-Overview]] for the shared lab and [[Version-Detection-Practical]] for the next step.

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. Output blocks labelled illustrative are interpretation examples, not captured results.

## Why a port number is not enough

Before probing, show what a plain scan reports:

```bash
nmap -sS -p 22,80,8080 192.168.56.20
```

`-sS` performs the SYN scan and `-p 22,80,8080` limits it to three ports. The `SERVICE` column in this output comes from Nmap's built-in port-to-name table. It is a convention, not proof. Port 8080 is frequently HTTP but can carry anything, and a service can listen on a non-standard port. Service detection probes the port and records how the answer was classified.

## Lab preparation

On the target, start the services you intend to identify and record them:

```bash
sudo ss -lntp
python3 -m http.server 8080 --bind 192.168.56.20
```

The first command lists listeners for ground truth. The second starts Python's simple HTTP server on port 8080 bound to the lab address, so it never leaves the host-only network. Run it in a terminal you can stop later with Ctrl+C. Do not place real credentials or sensitive files in the served directory.

```mermaid
flowchart TD
    A["Plain scan gives port and guessed name"] --> B["Run -sV"]
    B --> C["Nmap selects probes for each port"]
    C --> D["Target sends banner or response"]
    D --> E["Probe database produces match"]
    E --> F["Service column with method and confidence"]
    F --> G["Record name and confidence in report"]
```

The workflow shows where the extra evidence enters. Each arrow corresponds to something you can observe in verbose or trace output.

## Exercise 1: basic service detection

```bash
sudo nmap -sS -sV -p 22,80,8080 192.168.56.20 -oA nmap/services-basic
```

`-sS` establishes port state first. `-sV` then sends service detection probes to open ports. `-p 22,80,8080` limits the exercise to known listeners. `-oA nmap/services-basic` saves all output formats.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5
80/tcp   open  http    Apache httpd 2.4.58 ((Ubuntu))
8080/tcp open  http    SimpleHTTPServer 0.6 (Python 3.12.3)

Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

The `SERVICE` column is now derived from probes rather than the port table. The `VERSION` column is a product string; its detail belongs to [[Version-Detection-Practical]], but it appears here because `-sV` produces it. `Service Info` is a summary line that aggregates operating-system hints from detected services. Treat it as supporting evidence, not a full OS verdict; [[OS-Detection-Practical]] covers that separately.

## Reading the method and confidence in XML

Normal output shows the result but hides how Nmap reached it. XML exposes two important attributes: `method` and `conf`.

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<port protocol="tcp" portid="8080">
  <state state="open" reason="syn-ack" reason_ttl="64"/>
  <service name="http" method="probed" conf="10">
    <product>SimpleHTTPServer</product>
    <version>0.6</version>
    <extrainfo>Python 3.12.3</extrainfo>
    <cpe>cpe:/a:python:simple_http_server</cpe>
  </service>
</port>
```

`method="probed"` means a service detection probe produced the match. A value of `table` would mean Nmap used only the port number. `conf="10"` is the highest confidence value on Nmap's zero-to-ten scale. Lower values mean a weaker match, often from a generic banner. A report should preserve both attributes when the identification matters.

## Exercise 2: control probe intensity

```bash
sudo nmap -sV --version-intensity 0 -p 22,80,8080 192.168.56.20
sudo nmap -sV --version-light -p 22,80,8080 192.168.56.20
sudo nmap -sV --version-all -p 22,80,8080 192.168.56.20
```

`--version-intensity 0` sends the minimal probe set, which is fast and least intrusive. `--version-light` is shorthand for intensity 2, sending only probes likely to yield a match. `--version-all` is shorthand for intensity 9, sending every applicable probe. Higher intensity increases the chance of identifying an unusual service but sends more traffic and produces more log entries.

Compare the three outputs side by side. In a quiet lab the service names usually agree while the version strings become richer as intensity rises. If a name appears only at intensity 9, record that fact: the identification depended on aggressive probing.

> [!tip]+ Start light, escalate deliberately
>
> Use `--version-light` for a first pass, then `--version-all` only on ports whose identity remains unclear. This habit keeps lab traffic predictable and makes the report explain why extra probes were used.

## Exercise 3: watch the probes

```bash
sudo nmap -sV --version-trace -p 8080 192.168.56.20
```

`--version-trace` prints diagnostic details about the probes sent and the responses received during version detection. It is verbose by design. Redirection keeps the result reviewable:

```bash
sudo nmap -sV --version-trace -p 8080 192.168.56.20 > nmap/version-trace.txt 2>&1
```

`>` writes standard output to the file and `2>&1` merges standard error into the same stream. Read the file with `less nmap/version-trace.txt` and look for lines naming the probe and the matching pattern. This is the clearest way to see that the `SERVICE` column is a conclusion drawn from data.

If the trace shows no response, confirm the service is still running:

```bash
curl -sS http://192.168.56.20:8080/ | head -n 5
```

`curl -sS` fetches the page silently but reports errors; `head -n 5` shows the first five lines. A successful fetch proves the listener exists even if Nmap's probe set failed to identify it.

## Exercise 4: service detection on UDP

```bash
sudo nmap -sU -sV -p 53 --version-intensity 5 192.168.56.20 -oA nmap/udp-service
```

`-sU` selects the UDP scan, `-sV` probes the discovered port, and `-p 53` targets the lab DNS service. UDP service detection often changes `open|filtered` into `open` because an application probe finally gets a reply. This behaviour is developed fully in [[UDP-Scanning-Practical]]; here the point is that the same `-sV` flag works across protocols.

## Reporting service identification

A useful service finding contains:

- Port number and protocol.
- Service name and the method that produced it (`probed` or `table`).
- Confidence value when available in XML.
- Product string and version, with the qualifier that version accuracy is a separate question.
- The command and intensity level used.

Example wording: "TCP port 8080 on 192.168.56.20 identified as `http` by probe (`method=probed`, `conf=10`) using `-sV --version-all`; banner indicates SimpleHTTPServer 0.6." It is specific, reproducible, and does not overstate certainty.

## Python XML parsing: service names and confidence

This script extracts service identity from XML and flags results that came only from the port table.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/services-basic.xml")
root = tree.getroot()

for host in root.findall("host"):
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        service = port.find("service")
        if service is None:
            continue
        portid = port.get("portid")
        protocol = port.get("protocol")
        name = service.get("name", "unknown")
        method = service.get("method", "unknown")
        confidence = service.get("conf", "?")
        flag = "TABLE-ONLY" if method == "table" else "probed"
        print(f"{portid}/{protocol:3} {name:12} "
              f"method={method:6} conf={confidence:2} {flag}")
```

`ET.parse` reads the `-oA` XML file. `port.find("service")` skips ports where no service element exists, such as closed ports. The `name`, `method`, and `conf` attributes are read directly. The `TABLE-ONLY` marker makes weak identifications visible during review, which is exactly what a report writer needs.

Expected behaviour with the illustrative scan is three `probed` rows. If you see `table`, either the service did not answer or you parsed XML from a scan without `-sV`.

## Security analysis

Service detection has two sides:

- For an operator, it reduces false assumptions. A port number alone can mislead; a probe-based match is evidence.
- For a defender, the probes are observable. Repeated unusual payloads to a single port are a recognisable pattern, and verbose HTTP servers log them.

Mitigation on real systems includes restricting which services are exposed, keeping banners minimal where policy allows, and monitoring for probe patterns. In the lab, verify observability with:

```bash
sudo journalctl -u ssh --since "10 minutes ago" | tail -n 20
```

`journalctl -u ssh` shows logs from the SSH service, `--since "10 minutes ago"` limits the window, and `tail -n 20` shows the latest lines. A connect-based scan may appear here; a SYN scan usually will not. The difference is a practical demonstration of scan visibility.

Limitations to state honestly: a service can deliberately return a false banner, a proxy can answer on behalf of a backend, and a weak match with low confidence is not an identification you should act on without confirmation.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| All `method=table` in XML | `-sV` omitted | Re-run with `-sV` and save new XML |
| Version line missing | Service did not answer probes | Check listener with `curl` or `ss` |
| Very slow scan | Intensity too high on many ports | Use `--version-light` or a smaller `-p` |
| Trace file is empty | Output redirected to wrong path | Check `ls nmap/` and shell quoting |
| Python script prints nothing | Parsed the TCP-only scan | Use the service-detection XML file |

## Option-by-option reference

Service detection uses a small set of flags, but their effect on both evidence and traffic is significant. Review this table before each run.

| Option | Role | Practical consequence |
|---|---|---|
| `-sV` | Enable service detection | Sends probes and fills product, version, and CPE fields |
| `-sS` | SYN scan | Establishes port state before probes are sent |
| `-p` | Port specification | Limits probing to services you started in the lab |
| `--version-intensity 0` | Minimal probes | Fast and least intrusive; often identifies only common services |
| `--version-light` | Intensity 2 | Sends only high-yield probes; good first pass |
| `--version-all` | Intensity 9 | Sends every applicable probe; more detail and more traffic |
| `--version-trace` | Probe diagnostics | Prints probe and response details for learning |
| `-sU` | UDP scan | Allows the same detection workflow on UDP services |
| `-oA` | All formats | Saves text, XML, and grepable output |
| `-v` | Verbose | Shows progress and detection notices |

Two practical distinctions matter. First, `-sV` does not run NSE scripts; scripts are enabled with `-sC` or `--script`, which is covered in [[NSE-Practical]]. Second, service detection acts only on ports Nmap considers open or open|filtered. If a port is reported closed, no probes are sent to it, so a missing service name is not evidence that probing failed.

The XML attributes `method` and `conf` deserve a place in every report that depends on service identity. `method="table"` means the name came from the port number alone; `method="probed"` means a response produced the match. `conf="10"` is the strongest match, while lower values signal a generic or partial match. A finding based on a weak match should be described as tentative.

## Verification checklist

Use these checks to validate a service identification:

1. Run a plain `-sS` scan and record which ports are open.
2. Run `-sV --version-light` first and save the output.
3. Escalate to `--version-all` only for ports whose identity is unclear.
4. Compare each service name with ground truth from `sudo ss -lntp` on the target.
5. Confirm at least one result with an independent client such as `curl` or `nc`.
6. Parse the XML and check `method` and `conf` for each identified service.
7. Record the exact intensity used in the report.
8. Stop temporary services and restore snapshots.

If the independent client succeeds but Nmap reports no service, the probe set did not match the response. That is a limitation of the probe database, not proof that the service is absent. Write both observations in the report.

## Advanced: comparing probe sets automatically

A quick way to learn what extra probes buy you is to compare intensity settings and inspect the differences.

```bash
sudo nmap -sV --version-light -p 22,80,8080 192.168.56.20 \
  -oA nmap/svc-light
sudo nmap -sV --version-all -p 22,80,8080 192.168.56.20 \
  -oA nmap/svc-all
diff -u nmap/svc-light.nmap nmap/svc-all.nmap
```

`--version-light` limits probes to high-yield cases. `--version-all` sends every applicable probe. The backslash continues each long command onto the next line. `diff -u` prints a unified comparison so you can see exactly which version strings appeared only at higher intensity.

The same comparison can be done in Python by reading both XML files and printing the version fields side by side. That approach scales better when several ports are involved and produces a table you can paste into a report. Keep the parsing code small: read the `service` element for each port, collect `product` and `version`, and print one row per port with the value from each scan.

## Failure cases worth recognising

Three service-detection failures appear often enough to deserve their own notes. First, a service may listen but answer no probe because it expects a valid protocol handshake. Nmap then reports a port as open with an empty or generic service field. Running `curl` or a protocol-specific client confirms reachability even when detection fails. Record both facts rather than choosing one.

Second, a banner may be misleading. An application can advertise a generic string, and a frontend can return a header belonging to a proxy rather than the backend. The `conf` value in XML helps here: a low confidence match should be reported as tentative. A high value still means a pattern matched, not that the software was independently verified.

Third, a timeout under aggressive timing can cut a probe short. If `--version-intensity 9` produces fewer fields than intensity 5, check verbose output for timing-related notices and repeat at `-T3` before concluding that the service is unidentifiable. All three cases are normal in a lab and are good practice for interpreting real scans where you cannot inspect the target directly.

## Cleanup

Stop the HTTP server with Ctrl+C, restore snapshots, and remove trace files if they contain no evidence you need. Keep the service XML for [[Version-Detection-Practical]] and [[Service-Enumeration-Practical]].

## Knowledge check

1. What does `method="probed"` prove that `method="table"` does not?
2. Which flag is shorthand for version intensity 2?
3. Why should intensity 9 be reserved for unclear services?
4. What does `--version-trace` add to a report?
5. How can a defender observe service detection probes?

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Service Detection Documentation](https://nmap.org/book/vscan.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Service and Application Version Detection Details](https://nmap.org/book/vscan-technique.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `ss` Manual](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Scan Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
