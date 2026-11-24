---
title: Version Detection in Nmap
aliases:
  - Version Detection Nmap
  - Nmap Service Version Detection
tags:
  - nmap
  - version-detection
  - services
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Version Detection in Nmap

> [!info]+ Key idea
>
> Version detection sends crafted probes to open ports and matches the responses against a signature database to identify the product, release, and related details. It turns a named service into a specific piece of software.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. Version probes create application-level traffic and may disturb fragile services. Never use them outside a written scope.

## Introduction

Knowing that a port runs a web server is useful. Knowing that it runs a particular release of a particular web server is more useful, because releases have known behaviour and known weaknesses. Version detection provides that detail by sending probes and matching responses against the `nmap-service-probes` database.

Version detection is enabled with `-sV`. It includes service detection, so the XML service element carries both the name and the version information. The output may also include extra information, a device type, and a Common Platform Enumeration identifier, usually shortened to CPE.

This note explains how probes are built, how matches are made, how intensity changes the process, and how to read the results. Service naming itself is covered in [[Service-Detection]].

## What Version Detection Produces

A version detection result can include several fields.

- Product, such as an application name.
- Version, such as a release number.
- Extra information, such as a protocol detail or operating system hint.
- Device type, such as router, webcam, or general-purpose host.
- CPE, a standard identifier for the product.
- Method and confidence, describing how the result was obtained.

Not every probe produces every field. A service that returns a simple banner may yield a product and version but no CPE. A service that requires authentication may yield nothing.

## The Signature Database

Nmap ships a file named `nmap-service-probes`. Each entry has a probe definition and a set of match expressions. A probe defines the protocol, the payload, and the ports where it should be tried. A match expression is a regular expression that identifies a response and assigns product and version fields.

```bash
# Inspect the beginning of the service probe file
head -n 40 /usr/share/nmap/nmap-service-probes

# Show how many match lines are present
grep -c '^match ' /usr/share/nmap/nmap-service-probes
```

The file is plain text and can be read directly. Looking at a few entries makes it clear why version detection sometimes fails: a service must return something that matches a known expression. A custom or heavily modified service may not match anything.

## Probe Flow

```mermaid
flowchart TD
    A["Open port"] --> B["Select likely probes by port and protocol"]
    B --> C["Send probe payload"]
    C --> D{"Response received?"}
    D -- "yes" --> E["Try match expressions in order"]
    E -- "match found" --> F["Report product, version, and CPE"]
    E -- "soft match" --> G["Try refined probes"]
    D -- "no" --> H["Try next probe up to intensity limit"]
```

The diagram shows that matching is iterative. A soft match narrows the likely service and triggers more specific probes. A full match ends the process.

## Probe Families

Probes are grouped by protocol. TCP probes send payloads to listening services. UDP probes send datagrams to UDP services and are slower because they often require a response. SSL probes detect TLS-wrapped services by initiating a handshake and reading the certificate and cipher information. RPC probes query portmapper services.

SSL detection is particularly useful in a lab. A service on port 443 may be HTTPS, but it could be another TLS-wrapped protocol. The TLS handshake reveals a certificate whose subject and issuer can be recorded as evidence.

## Intensity Levels

The `--version-intensity` option accepts values from 0 to 9. A higher value tries more probes and takes longer. Two shortcuts exist: `--version-light` uses a low intensity, and `--version-all` uses the maximum.

```bash
# Default intensity in the lab
nmap -sV -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/version-basic.xml

# Light probing for a sensitive lab service
nmap -sV --version-light -T3 -p 80 192.168.56.10

# Maximum probing in the lab only
nmap -sV --version-all -T3 -p 22,80,443 192.168.56.10
```

The light setting reduces both time and traffic but may miss a version string. The full setting is appropriate only when the target is yours and the service can tolerate it.

## Privileges and Timing

Version detection over a completed connection does not need raw privileges. It is usually combined with a SYN scan, which does. Running `-sT -sV` avoids the privilege requirement entirely.

Timing depends on the number of probes and the service's responsiveness. The `--version-timeout` option sets how long Nmap waits for a reply. A slow service can make version detection much slower than the port scan that preceded it.

## Firewall Interaction

A firewall that permits a port may still block the probe payload. When that happens, Nmap cannot match a signature and falls back to a table-based name. An intrusion detection system may recognise probe payloads and alert. A load balancer may answer on behalf of the backend and reveal its own version instead.

The result describes the endpoint that answered, which may not be the origin application. Record the network path when reporting a version finding.

## Practical Lab Commands

```bash
# Version detection on common lab ports
nmap -sV -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/version-lab.xml

# Trace probe decisions for learning purposes
nmap -sV --version-trace -T3 -p 80 192.168.56.10
```

`--version-trace` prints detailed information about which probes were sent and which responses were received. It is valuable for learning but produces a large amount of output. Use it on a single port in the lab.

Expected result in a prepared lab is a product and version for deliberately configured services. A service with no match should be reported as unknown rather than guessed from the port number.

## Python: Extracting Version Details

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "version-lab.xml"
root = ET.parse(path).getroot()

for port in root.findall(".//port"):
    service = port.find("service")
    if service is None:
        continue
    product = service.get("product", "")
    version = service.get("version", "")
    if not product:
        continue
    cpes = [element.text for element in service.findall("cpe")]
    print(
        port.get("portid"),
        service.get("name", "unknown"),
        product,
        version,
        "cpe=" + ",".join(cpes) if cpes else "cpe=none",
    )
```

`ET.parse` loads the XML, and each service element provides product and version attributes. CPE identifiers are stored as child elements named cpe, so `findall` collects them. Expected output is one line per service with a matched product. Services with no product are skipped.

## Detection and Remediation

Version probes are recognisable. Web servers log the unusual requests, and intrusion detection systems can match payloads from the probe database. A sequence of probes across several services is a strong indicator of a scanner.

Mitigation includes keeping software patched so that a known version does not imply an easy exploit, changing default banners where practical, and alerting on probe patterns. Removing unnecessary services reduces the number of opportunities for identification.

## Limitations

A banner can be deliberately false. A patched service may still report an old version. A service behind a proxy may reveal the proxy's version. Custom applications may match no signature at all. A version result is therefore a lead, not proof of a vulnerability.

## Common Errors

One error is treating a version string as a confirmed vulnerability. Another is using maximum intensity on a fragile service. A third is ignoring the distinction between method probed and method table.

## Historical Context

Version detection was added to Nmap to move beyond port-based guesses. The signature database grew with contributions from users who encountered new services. Its structure reflects the simple idea that a distinctive response can identify software.

## Advanced Considerations

CPE identifiers allow version findings to be correlated with vulnerability databases. A tester can extract CPE values from XML and compare them with a local catalogue. This is a powerful automation pattern but requires care because a CPE match does not prove that the associated vulnerability is exploitable in the target configuration.

## Extended Discussion: Verification

Before reporting a version, verify it with an independent method. A manual connection to the service may show a banner. A TLS certificate may show an issuer. A web page may include a generator tag. Agreement between independent signals increases confidence.

## Summary

Version detection sends probes and matches responses to identify products and releases. It is enabled with `-sV`, uses the `nmap-service-probes` database, and stores results in the service element of the XML output. Results are evidence, not proof of vulnerability.

## Historical Context

Version detection was introduced to answer a question that service detection alone could not. A service name tells a tester which protocol is in use, but not which implementation. That distinction became important as the number of software releases grew and known weaknesses became tied to specific versions.

The database was built from responses observed in real deployments. Each match expression captures a distinctive string or pattern. Over time, contributors added entries for new products, and the process became more accurate. The design remains simple enough that a learner can read the file and understand how a match is made.

## Verification With a Trace

The `--version-trace` option exposes the probe sequence and the responses.

```bash
# Trace version detection on one lab service
nmap -sV --version-trace -T3 -p 22 192.168.56.10
```

The trace shows each probe, the payload, and whether a match expression was found. A successful result can be traced to a specific line in the signature database. That is valuable evidence because it shows that the version came from a response, not from a guess.

## Detailed Analysis of Match Expressions

A match expression is a regular expression combined with a service identity. When a probe response arrives, Nmap tries the expressions associated with that probe. The first full match wins. A soft match narrows the service family and triggers additional probes that can produce a full match.

This design explains several common outcomes. A service with a generic banner may produce only a soft match and no version. A service with a detailed banner may match immediately. A modified service may match nothing, leaving the port labelled only by its table name.

## Comparison With Manual Banner Reading

A tester can often read a banner by connecting with Netcat. That manual method is useful for verification but does not scale. Nmap's version detection automates the same idea across many ports and stores the result in a structured format.

```bash
# Manual banner check on a lab service
nc -v 192.168.56.10 22
```

The manual result should agree with the automated one. A disagreement may mean that the probe triggered a different response than a normal connection, which is worth recording.

## Security Analysis for Defenders

Version probes leave traces. Web servers log the requests, and detection systems can match payloads. A defender can use these signals to identify scanning early. The practical mitigation is to keep software patched and to avoid publishing detailed version banners where doing so is safe.

## Extended Discussion: CPE and Vulnerability Correlation

A CPE identifier is a standardised name for a product. Nmap can include one in the XML output when a match expression provides it. Automation can extract these identifiers and compare them with a local vulnerability catalogue.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "version-lab.xml"
root = ET.parse(path).getroot()

for service in root.findall(".//service"):
    cpes = [node.text for node in service.findall("cpe") if node.text]
    if cpes:
        print(service.get("product", "unknown"), cpes)
```

The script reads CPE child elements from each service. Expected output is a list of products and identifiers. A matched CPE is useful for prioritisation but does not prove that a vulnerability is present or exploitable.

## Summary of Practice

Use `-sV` for routine detection, `--version-light` for fragile services, and `--version-all` only in the lab. Verify important findings with an independent method. Store the XML output and preserve the method and confidence values.

## Additional Practical Notes

Version detection is most effective when combined with a narrow port list. A full range scan with high intensity can take a long time because every open port receives several probes. Start with the ports that matter to the exercise, then expand if needed.

```bash
# Focused version detection on a small set of lab ports
nmap -sV -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/version-focused.xml
```

The `--version-timeout` option can be increased for a slow service. A too-short timeout can cause Nmap to give up before the service replies, producing an unknown result. A too-long timeout wastes time on services that will never respond.

## Final Considerations

A version string is evidence about what a service said, not proof of what it is. Corroborate important findings with a second signal such as a certificate, a manual banner, or a configuration file you are authorized to read. Record the source of each signal in the report.

## Final Note

A version result is a claim supported by a match expression. Store it with the method and confidence so that a reader can judge its strength. Corroborate important findings with an independent signal.

## Additional Discussion

The value of a version result depends on the strength of the match. A full match against a distinctive banner is stronger than a soft match that only narrows the service family. The XML output records confidence, and a report should preserve it so that findings can be ranked.

A final practical note is that a version result from a soft match should be reported as tentative. A full match with high confidence is stronger but still not proof of a vulnerability. Both should be corroborated when the finding matters.

A final practical habit is to read the full match line in `--version-trace` before accepting a version as evidence. It shows exactly which response pattern produced the result.

The database is the limit of what version detection can identify. A custom service will not match, and the honest result is an unidentified service rather than a guess.

A version finding should always be paired with the evidence that produced it.

Corroborate before reporting.

The result is evidence, not proof.

## Final Summary

Version detection turns an open port into a named product and release by matching probe responses against a signature database. It is enabled with `-sV`, stores results in the service element of the XML output, and produces leads that should be verified before being reported as findings.

## Knowledge Check

- Which option enables version detection?
- Which file holds the probes and match expressions?
- What does a soft match do?
- Why is a version string not proof of a vulnerability?

## References

- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Source Repository](https://github.com/nmap/nmap) — Nmap Project, current. Accessed 2026-11-25.
- [NIST CPE Specification](https://cpe.mitre.org/specification/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Host Information T1592](https://attack.mitre.org/techniques/T1592/) — MITRE, current. Accessed 2026-11-25.
