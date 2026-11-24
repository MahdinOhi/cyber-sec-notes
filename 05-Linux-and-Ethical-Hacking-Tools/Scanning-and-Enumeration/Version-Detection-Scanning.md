---
title: Version Detection Scanning
aliases:
  - Service Version Detection
  - Nmap -sV
tags:
  - scanning
  - version-detection
  - nmap
  - fingerprinting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Version Detection Scanning

> [!info]+ Key idea
>
> Version detection sends application-layer probes to open ports and matches the replies against a database of signatures to identify the service, product name, version, and sometimes extra details such as host name or device type. It turns an open port into a specific software claim that can be checked against advisories.

## Introduction and purpose

An open port on 443 tells you a service accepts TLS connections, but not whether it runs Nginx, Apache, or a load balancer, nor which release. Version detection, enabled in Nmap with `-sV`, answers that question by speaking enough of each protocol to elicit a distinguishing reply. The result is a line such as `443/tcp open ssl/https nginx 1.24.0` rather than a bare port number.

The purpose is to support vulnerability mapping. A version string lets a tester look up known weaknesses for that product and release, which is far more efficient than testing every possible attack. It also guides further enumeration: knowing a service is Microsoft IIS rather than Apache changes which configuration questions are relevant. For a defender, version detection performed on your own hosts reveals outdated software that needs patching.

Version detection is a distinct stage between port discovery and service enumeration, but the boundary is soft. The probes it sends are themselves a form of enumeration, and the version it returns is one of the facts that [[Service-Enumeration]] collects. [[Operating-System-Fingerprinting]] asks a related question about the host instead of the application.

## History and evolution

Early port scanners reported only the service name inferred from the port number. This was accurate when nearly every service used its assigned port, but became unreliable as servers moved to non-standard ports and as a single port could host different software. Nmap introduced version detection to replace port-based guessing with evidence from the wire.

The mechanism relies on `nmap-service-probes`, a database shipped with Nmap that contains probe definitions and match patterns. Each probe describes what to send for a particular protocol, and each match pattern is a regular expression that recognises a reply and extracts the product and version. The database grows with each Nmap release as new products are added. An outdated database can identify a port as unknown even though the service is common.

Modern Nmap also performs version detection on some UDP services by sending protocol-specific payloads. Without these probes, a UDP port that returns no data cannot be classified as open. This is why `-sV` changes UDP results as well as TCP results.

## Technical internals: probes, matching, and confidence

Version detection follows a decision process for each open port. The scanner first selects a set of probes appropriate to the port number. If a low-priority probe produces no recognisable reply, Nmap tries higher-priority probes. When a reply matches a pattern, the scanner records the product name, version, and any extra fields the pattern extracts.

The probes are crafted to be harmless. An HTTP probe is a minimal `GET` request, an SSH probe reads the banner, and a DNS probe sends a version query for `version.bind` in the `CHAOS` class. None of these modify the service. Nmap assigns each probe a priority so that the most likely and least intrusive probes run first.

Matching uses regular expressions against the raw response, which may be text or binary. A pattern can capture fields such as the product name, version, host name, or device type. Nmap reports a confidence level for its conclusion; a fallback fingerprint that matches only a generic pattern is reported with lower confidence than a precise version match.

When no probe matches, Nmap still attempts to guess the service from the port number and reports a `?` suffix. It may also print a `fingerprint` string that a user can submit to Nmap's database project so future releases recognise the service. This is why an unknown result is useful information rather than a dead end.

```mermaid
flowchart TD
    A["Open port from scan"] --> B["Select probes for port"]
    B --> C["Send low priority probe"]
    C --> D{"Reply matches a pattern?"}
    D -->|"Yes"| E["Record product and version"]
    D -->|"No"| F{"More probes available?"}
    F -->|"Yes"| G["Send next probe"]
    G --> D
    F -->|"No"| H["Guess from port number"]
    H --> I["Report unknown with fingerprint"]
    E --> J["Map version to advisories"]
```

The diagram shows the iterative nature of detection. Probes continue until a match is found or the set is exhausted. The final branch records uncertainty explicitly rather than inventing a version.

## Controlling version detection

Nmap offers several flags to tune this stage.

- `-sV` enables version detection.
- `--version-intensity LEVEL` sets how many probes to try, from 0 (light) to 9 (all). The default is 7. Higher intensity is more thorough but slower and noisier.
- `--version-light` is shorthand for intensity 2, trying only the most likely probes.
- `--version-all` is shorthand for intensity 9, trying every applicable probe.
- `--version-trace` prints the probes and replies, which is essential for debugging an unexpected result.
- `-A` enables aggressive scanning, which includes version detection, OS detection, NSE scripts, and traceroute.

Choosing intensity is a trade-off. The default works for common services. Light mode is useful on many hosts where speed matters. All mode is appropriate when a rare service must be identified and the lab can tolerate the traffic. `--version-trace` does not change behaviour, only visibility; it is the best teaching flag because it shows exactly what was sent and received.

## Practical: version detection in the lab

The following assumes a target at 192.168.56.10 on a private lab range, Nmap 7.9x, and an intentionally vulnerable local web application such as DVWA or Juice Shop. All output is illustrative and not a recording of a specific machine.

Run version detection over the ports found earlier:

```bash
sudo nmap -sV -p 22,80,3306,8080 192.168.56.10
```

Illustrative output:

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 4ubuntu0.1
80/tcp   open  http    Apache httpd 2.4.58
3306/tcp open  mysql   MySQL 8.0.36-0ubuntu0.24.04.1
8080/tcp open  http    nginx 1.24.0
```

Now observe the probes themselves with tracing. Limit the port list so the output stays readable:

```bash
sudo nmap -sV --version-trace -p 80 192.168.56.10
```

The trace shows a request line such as `GET / HTTP/1.1` with a user agent, followed by the raw HTTP response headers Nmap received. Comparing those headers with the `Server` field reported in the summary explains how the conclusion was reached. If the header has been changed by an administrator, the trace reveals the discrepancy.

Test light versus full intensity on the same port:

```bash
sudo nmap -sV --version-light -p 80 192.168.56.10
sudo nmap -sV --version-all -p 80 192.168.56.10
```

On a standard Apache server both give the same answer. On a rare service, light mode may report unknown while all mode finds a match. Record the intensity you used with every result.

For UDP, combine version detection with a UDP scan so the crafted probes run:

```bash
sudo nmap -sU -sV --version-light -p 53,161 192.168.56.10
```

A DNS version probe queries `version.bind` in the `CHAOS` class, which some servers answer with their implementation string. Many modern servers refuse this query, so an unknown result is expected and is not a scan failure. See [[DNS-Enumeration-Scanning]] for other ways to learn a name server's identity.

## Security analysis: attack surface and limits of the version claim

The attack surface created by version detection is information disclosure. A service that announces its product and release lowers the effort needed to select an exploit. Banner suppression and generic error pages raise that effort, but do not remove the underlying vulnerability if one exists.

Detection is straightforward from the target's perspective. Version detection sends more requests than a plain port scan, and the requests are distinctive: an HTTP probe with Nmap's user agent, a DNS CHAOS query, or an SSH banner read followed by no authentication. Web access logs and IDS rules can alert on the Nmap user agent and on the sequence of probes. A defender who sees a connect scan immediately followed by version probes can attribute both to the same tool with reasonable confidence.

Mitigation operates on two levels. Removing or altering version banners reduces direct disclosure; for example, Apache's `ServerTokens Prod` and `ServerSignature Off` limit what the `Server` header reveals. Keeping software patched is the real control, because a hidden version is still a vulnerable one. Rate limiting and web application firewalls can slow or block automated probing, though a patient tester can still identify a product by behaviour.

> [!warning]+ Authorized use only
>
> Run version detection only against local VMs, intentionally vulnerable applications running locally, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never probe public services to collect version data. Use dummy credentials and synthetic data in the lab.

> [!important]+ A version is a claim, not a vulnerability proof
>
> Vendors backport fixes without always changing the version string, and administrators can edit banners. Confirm any version-based finding against the vendor advisory and, where safe in the lab, behavioural tests before reporting it as a vulnerability.

## Advanced: signature databases, custom probes, and automation

Understanding the signature database helps when a result is wrong. The file `nmap-service-probes` is plain text and can be read directly from the Nmap installation. It lists probes with directives such as `Probe`, `match`, `softmatch`, and `ports`. A `match` line contains a regular expression and replacement fields for product, version, and extra information. Reading a few lines for HTTP or SSH shows exactly which response strings trigger a version conclusion.

Custom probes can be added to a local copy of the database to recognise an in-house service. This is useful in a lab where a deliberately vulnerable application has a unique banner. The format requires care: a probe declares the protocol, the payload with escape sequences, and the ports it applies to, followed by match patterns. Testing with `--version-trace` confirms that the custom probe is selected.

Automation parses version results into an inventory. Nmap's XML output records service name, product, version, and extra fields as attributes and child elements of each `port` element. A Python script using `xml.etree.ElementTree` can extract these into rows and compare them against a local list of known versions. Scheduled scans should be rate-limited and their source allowlisted in monitoring so they do not trigger detection rules.

Integration with detection engineering is valuable. A blue team can run `-sV --version-trace` against its own lab host, capture the traffic with tcpdump, and write rules that match the probe signatures. Measuring whether an alert fires before the scan completes gives a concrete detection-coverage metric. The same exercise shows which probes slip past existing rules.

## Common mistakes and misconceptions

Believing that `-sV` finds vulnerabilities is wrong. It finds versions; a human must map those versions to advisories. Believing that a changed banner hides a service is only partly true, because behaviour-based probes can still identify it. Believing that higher intensity is always better is wrong; it is slower, noisier, and can confuse some fragile services. Interpreting `?` in the service field as a scanning failure is wrong; it means the port number was used for a guess because no probe matched.

Another frequent error is trusting a single HTTP `Server` header. It is one of the easiest fields to change. Cross-check with response behaviour, cookies, and other ports before drawing a conclusion.

## Summary

Version detection sends crafted application-layer probes and matches replies against Nmap's signature database to identify products and versions. It refines port results into specific software claims, supports vulnerability mapping, and differs from operating system fingerprinting by targeting the application rather than the host. Flags such as `-sV`, `--version-intensity`, `--version-light`, `--version-all`, and `--version-trace` control depth and visibility. Version claims are evidence, not proof of vulnerability, and must be verified against advisories and behaviour. All detection must stay in authorized scope and be paired with banner-suppression and patching guidance. The next step is [[Operating-System-Fingerprinting]], then the protocol-specific enumeration notes.

## How probes are selected

Probe selection begins with the port number. Nmap maintains a mapping from common ports to likely protocols, so port 80 triggers HTTP probes and port 22 triggers SSH probes. If the service runs on a non-standard port, Nmap may initially choose the wrong probe family and report unknown. The `--version-intensity` setting controls how many additional probe families it tries, which is why a higher intensity can identify a service on an unusual port.

Probes have priorities. Low-priority probes are general and safe, such as a minimal HTTP GET or a banner read. High-priority probes are more specialised and may carry protocol-specific payloads. Nmap tries them in order and stops when a match is found. This design keeps routine scans fast while allowing thorough identification when needed.

A fallback guess from the port number is reported with a question mark. That marker is useful: it tells the reader that no probe matched and the service name is an inference. A finding built on an inferred service is weaker than one built on a matched probe. Record the distinction.

## Confidence and multiple matches

A reply may match several signatures. Nmap reports the best match and a confidence percentage, and may list alternatives. A 100 percent match means the observed fields exactly matched one stored fingerprint, not that the identification is certain. A 70 percent match means several candidates were close.

Confidence depends on how distinctive the response is. A generic HTTP header such as `Server: Apache` matches many versions, so the version field may be absent. A detailed banner with a build number and a distribution tag is more distinctive. Behavioural probes, such as the format of a 404 page or the order of SSH algorithms, add evidence that a single header cannot.

When no signature matches, Nmap prints a fingerprint that can be submitted to the project. In a lab with a custom application, reading that fingerprint teaches which fields a signature would need. Do not submit fingerprints from systems you do not own, and remove identifying host names before submission.

## Version claims and advisories

A version string is a claim made by the service. It can be wrong for two reasons: an administrator changed it, or a vendor backported a fix without changing the number. A tester who maps a version to a CVE without checking the vendor advisory may report a false positive. The correct sequence is to record the observed version, consult the advisory, and check whether the specific build is affected.

A backported fix is common in long-term-support distributions. The package version in the banner may appear old while the security patch is present. In a lab, demonstrate this by comparing a stock package version with a patched one. The lesson is that version detection produces leads, not vulnerability verdicts.

Behavioural verification is stronger. If a banner claims a version that lacks a security fix but the lab service refuses the request that would exploit the issue, the behaviour contradicts the banner. Record both observations. See [[Scan-Result-Analysis]] for the confidence framework.

## Extended detection and remediation detail

Version detection is noisier than a plain port scan because it sends multiple probes to each open port. Web access logs show a request with a distinctive user agent, DNS logs show a CHAOS-class version query, and other services record a connection that closes after a probe. A defender can alert on the sequence of probes from one source. Changing the user agent removes one signal but not the pattern.

Remediation focuses on disclosure and patching. Suppress headers where practical, remove version strings from custom error pages, and restrict access to services that reveal detailed configuration. Then patch. Verification is a repeat of the same `-sV` command: the reported version should change or disappear. Record both results as evidence.

A limitation is that suppressing a banner may make version detection report the service as unknown, which reduces the tester's ability to identify it. That is the intended effect of the control. A defender should not interpret an unknown result as an absence of software; it means the service declined to identify itself.

## Advanced: custom probes and lab experiments

A custom probe can be added to a local copy of the Nmap service probe database to recognise a lab application. The file is plain text with directives that define the protocol, payload, matching ports, and regular expressions for the reply. Testing with `--version-trace` confirms that the custom probe is selected and that the match pattern captures the expected fields. This is a practical exercise in understanding how structured identification works.

A useful lab experiment scans the same service at intensity 2, 7, and 9 and compares the results. A common service is identified at all three levels; a rare one may need full intensity. Record the intensity with the result. Another experiment changes the lab application's banner and observes that Nmap still identifies the product from behaviour, which demonstrates why banner suppression is only defence in depth.

## Common mistakes extended

Assuming higher intensity is always better ignores speed and noise. Believing a matched version proves a vulnerability is wrong. Interpreting a question-mark service name as a confirmed identification is wrong. Trusting a single HTTP header is risky because it is editable. Ignoring backports leads to false positives. Forgetting to record intensity makes a result less reproducible. Submitting fingerprints from systems you do not own is inappropriate.

## References

- [Nmap Reference Guide — Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Service and Application Version Detection](https://nmap.org/book/vscan.html) — Gordon Lyon, Nmap Project. Accessed 2026-11-25.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [Apache HTTP Server documentation — ServerTokens directive](https://httpd.apache.org/docs/2.4/mod/core.html#servertokens) — Apache Software Foundation, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
