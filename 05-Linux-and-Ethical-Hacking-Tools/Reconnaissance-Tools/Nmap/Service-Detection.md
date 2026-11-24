---
title: Service Detection in Nmap
aliases:
  - Service Detection Nmap
  - Nmap Service Identification
tags:
  - nmap
  - service-detection
  - tcp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Service Detection in Nmap

> [!info]+ Key idea
>
> Service detection identifies which application is listening on an open port. Nmap combines a port-to-name table with active probes so that a reported service name is based on evidence rather than only on the port number.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. Service detection sends application-level probes and creates logs on the target. Never probe systems outside a written scope.

## Introduction

Finding an open port is only the first step. Port 80 usually means a web server, but an administrator can run any service on any port. Relying on the port number alone produces guesses. Nmap's service detection answers the question with evidence by sending probes and matching the responses against a signature database.

Service detection and version detection are closely related. Service detection establishes the name of the application, such as ssh or http. Version detection goes further and identifies the product, release, and other details. In practice both are enabled with `-sV`, and the XML output stores them in the same service element.

This note explains how service names are assigned, what probes are sent, how confidence is recorded, and how to interpret the result. The deeper version-identification process is covered in [[Version-Detection]].

## Why Port Numbers Are Not Enough

The file `nmap-services` maps port numbers to common service names and frequency values. It is useful for choosing which ports to scan and for labelling results, but it is only a convention. A service can be moved to a nonstandard port, and a standard port can be used by an unrelated application.

Nmap records the source of a service name in the `method` attribute of the XML service element. A value of `table` means the name came from the port table. A value of `probed` means a response matched a signature. A value of `wrapped` means the service was identified through a proxy protocol. Understanding this distinction is essential when reading a report.

> [!important]+ Table-based names are weak evidence
>
> A port labelled http because it is port 80 has not been confirmed by a probe. Treat it as a hint. A probed result is much stronger.

## Detection Architecture

Service detection runs after port scanning. It considers ports that are open or open|filtered and sends probes from `nmap-service-probes`. Each probe is a payload designed to provoke a response from a particular family of services.

```mermaid
flowchart TD
    A["Open port list"] --> B["Consult nmap-services for a hint"]
    B --> C["Send protocol probes from nmap-service-probes"]
    C --> D{"Response matches a signature?"}
    D -- "yes" --> E["Assign service name with method probed"]
    D -- "no" --> F["Fall back to table name with method table"]
```

The diagram shows that probing is attempted first and the table is a fallback. When a probe matches, Nmap can identify services running on unexpected ports.

## The Probe Database

The file `nmap-service-probes` contains entries in a simple text format. A probe entry specifies the protocol, the payload to send, and the ports on which it is likely to be useful. Match expressions describe response patterns and the service name to assign.

```bash
# Locate and inspect the probe database
ls -l /usr/share/nmap/nmap-service-probes
head -n 30 /usr/share/nmap/nmap-service-probes

# Find probes associated with HTTP
grep -n -m 10 '^Probe TCP' /usr/share/nmap/nmap-service-probes | head
```

The output of these commands shows the structure of the file. Probe lines begin with the word Probe, followed by the protocol and a name. Match lines begin with match and contain a regular expression plus the service identity. Softmatch lines provide weaker identification that is refined by later probes.

The exact location of the file varies by distribution. The commands assume a Debian-style installation.

## Probe Selection and Intensity

Nmap chooses probes based on the port number and protocol. Well-known ports trigger their most likely probes first. Unusual ports receive a broader set. The `--version-intensity` option controls how many probes are tried, from 0 to 9. Higher values are more thorough but slower and noisier.

```bash
# Service and version detection with default intensity
nmap -sV -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/service-basic.xml

# Light probing for a fragile lab service
nmap -sV --version-light -T3 -p 80 192.168.56.10

# Full probing in the lab
nmap -sV --version-all -T3 -p 22,80,443 192.168.56.10
```

`--version-light` is equivalent to a low intensity and tries only the most likely probes. `--version-all` tries every applicable probe. Use the light setting when a service is known to be fragile, and the full setting only in the lab.

## Privileges and Timing

Service detection itself does not require raw packets because it can work over a normal connection. However, it is usually combined with a SYN scan, which does require raw privileges. Running `-sV` with a connect scan avoids the privilege requirement.

```bash
# Service detection without raw privileges using a connect scan
nmap -sT -sV -T3 -p 80 192.168.56.10
```

Timing depends on the number of probes and how quickly the service responds. Each probe adds a round-trip. A slow service can make version detection take much longer than the port scan. The `--version-timeout` option controls how long Nmap waits for a response before moving on.

## Firewall Interaction

Firewalls and intrusion detection systems see service probes as application-level traffic. A web server logs the requests, an SSH daemon records the connection, and a detection system may identify the probe payloads. A firewall that allows a port but blocks the specific payload can prevent identification, leaving the table-based name as the only result.

Some services respond differently to probes from different source addresses. A load balancer may route probes to a backend that differs from the one an ordinary client reaches. Record the network path when a result is surprising.

## Practical Lab Commands

```bash
# Detect services on the lab host
nmap -sV -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/service-lab.xml

# Add OS detection and scripts in the lab
nmap -A -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/service-full.xml
```

The first command builds a service inventory. The second uses `-A`, which enables version detection, OS detection, scripts, and traceroute. It is a convenient lab command but is too noisy for routine use on systems you do not own.

Expected result in a prepared lab is a set of named services with method values indicating that probes succeeded. A service reported with method table only should be verified manually.

## Python: Reading Service Names and Methods

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "service-lab.xml"
root = ET.parse(path).getroot()

for port in root.findall(".//port"):
    service = port.find("service")
    if service is None:
        continue
    print(
        port.get("portid"),
        service.get("name", "unknown"),
        service.get("method", "not recorded"),
        service.get("conf", "not recorded"),
    )
```

`ET.parse` loads the XML, and each port's service child supplies the name, method, and confidence. The method attribute distinguishes probed results from table-based guesses. The confidence value is a numeric score that reflects how strong the match was.

Expected output is one line per identified service. In the lab, the method should be `probed` for deliberately configured services. A `table` method on an open port indicates that Nmap could not confirm the service.

## Detection and Remediation

Service detection creates identifiable traffic. Web servers record the probe requests, and intrusion detection systems can match known probe payloads. A defender can detect the activity through unusual requests to open services.

Mitigation includes keeping services patched, configuring custom banners where possible, and alerting on probe patterns. Because the probes are part of a scan sequence, correlation with port scanning makes detection more reliable.

## Limitations

A service can return a misleading banner. A proxy can identify itself instead of the backend. A custom application can ignore probes entirely, leaving only the port-based guess. Detection may fail when a service requires authentication before it responds.

## Common Errors

One error is treating a service name from the port table as confirmed. Another is using full intensity on a fragile service. A third is ignoring the method and confidence fields in the XML output.

## Historical Context

Early scanners labelled services using port tables only. Nmap introduced active probing to verify those labels and to identify services on nonstandard ports. The probe database grew over time as new protocols and signatures were added. That history explains why service detection is a separate stage in the pipeline rather than part of port scanning.

## Advanced Considerations

RPC detection uses `-sR` to query portmapper services and ask which RPC programs are available. This is a specialised form of service detection that can reveal services on high-numbered ports. It is described in the Nmap reference guide and is useful in lab environments that run network file services.

## Extended Discussion: Evidence Hierarchy

A service finding has three possible strengths. A probed match is strong. A wrapped identification is medium because it describes a proxy. A table-based name is weak. A report should state which level applies to each port so that a reader knows how much weight to give it.

This hierarchy is a practical application of the broader principle that a conclusion must carry its source. A list of service names without methods hides the difference between observation and convention.

## Summary

Service detection confirms which application listens on an open port by probing it and matching responses. A probed result is stronger than a table-based name. It is usually run with `-sV` and creates application-level traffic.

## Historical Context

Early port scanners relied entirely on a list that mapped port numbers to names. That list was useful but produced confident-looking answers that were often wrong. A service on port 8080 might be a proxy, a development web server, or something unrelated. Nmap introduced active probing to replace the guess with evidence.

The `nmap-service-probes` file grew over time as new protocols were documented and contributed by users. Its design is intentionally simple: a probe payload and a match expression. That simplicity makes it easy to study and easy to extend, which is why it has remained the core of service identification.

## Verification With Verbose Output

The `--version-trace` option shows the probes that were sent and how Nmap interpreted the responses. It is the clearest way to learn what service detection actually does.

```bash
# Trace service detection on a single lab port
nmap -sV --version-trace -T3 -p 80 192.168.56.10
```

The trace lists the probe name, the payload, and the response. A successful match shows which expression was used. A failure shows that no expression matched. Reading one trace is more instructive than memorising a list of probe names.

## Detailed Analysis of Confidence

The `conf` attribute in the XML service element is a numeric confidence value. A high value means that a strong match expression was found. A low value means the identification is weaker, perhaps because only a soft match or a port table entry was available.

A report should preserve this information. Two services with the same name but different confidence values are not equally certain. A careful tester states which one was confirmed by a probe and which one was inferred from convention.

## Security Analysis for Defenders

Service probes are visible in application logs and intrusion detection systems. A web server records the unusual requests, and a detection system may match the payloads. A burst of such requests across several services is a strong indicator of a scanner.

Mitigation includes alerting on probe patterns, keeping services patched, and using custom responses where possible so that generic signatures do not match. Correlation with port scanning improves detection because the two stages usually occur close together.

## Extended Discussion: Unknown Services

When no probe matches, Nmap reports the port with a table-based name or leaves the service unknown. That is a correct result. A custom application on a nonstandard port may not resemble anything in the signature database. The tester can investigate manually with a normal connection and record the observed response.

```bash
# Manual observation of an unknown lab service
nc -v 192.168.56.10 8080
```

This command opens a connection and shows any banner the service sends. It is a manual complement to automated probing and should be used only in the lab or an authorized engagement.

## Summary of Evidence Levels

A service name backed by a probed match is strong evidence. A wrapped identification is medium. A table-based name is weak. This hierarchy should appear in reports so that readers can judge each finding correctly.

## Additional Practical Notes

Service detection works only on ports that are open or open|filtered. A closed port produces no probe. This is why a SYN or connect scan must precede it. A filtered port may be classified as open|filtered by a UDP scan, which allows version probes to be sent in the hope of resolving the ambiguity.

The order of stages matters for another reason. An open port that is actually a firewall proxy may respond to service probes with the proxy's identity. A tester should record that the observation was made through the network path rather than directly against an origin host.

## Final Considerations

A service name is a claim supported by a method. Always record the method with the name. A report that lists names alone hides the difference between a confirmed probe match and a convention based on a port number.

## Final Note

Service detection converts an open port into a named service with a stated method. The method is part of the evidence and should appear in any report that uses the result.

## Additional Discussion

A service name is a claim with a source. The method attribute is that source. A report that includes it lets a reader distinguish a probed identification from a convention based on a port number. This distinction is small in a lab but important in a professional assessment.

A final practical note is that a service name with method table can still be useful as a hypothesis. It should simply be labelled as unconfirmed and, when it matters, checked with a probe or a manual connection.

A service name is only as strong as its method, and the method should travel with the name into every report.

## Knowledge Check

- What does the method attribute table mean in the XML output?
- Which file contains the probes used for service detection?
- What does `--version-light` change?
- Why is a port number not reliable evidence of a service?

## References

- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Source Repository](https://github.com/nmap/nmap) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Host Information T1592](https://attack.mitre.org/techniques/T1592/) — MITRE, current. Accessed 2026-11-25.
