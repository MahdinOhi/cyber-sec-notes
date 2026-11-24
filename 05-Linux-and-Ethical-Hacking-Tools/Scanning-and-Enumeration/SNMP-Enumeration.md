---
title: SNMP Enumeration
aliases:
  - Simple Network Management Protocol Enumeration
  - SNMP Scanning
tags:
  - scanning
  - enumeration
  - snmp
  - network-devices
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SNMP Enumeration

> [!info]+ Key idea
>
> SNMP enumeration queries a device's management agent with a community string to read its system description, interfaces, routing table, and other management data. Default or weak community strings make this one of the fastest ways to learn about network devices, and version 3 adds authentication and encryption that change the approach entirely.

## Introduction and purpose

Simple Network Management Protocol, abbreviated SNMP, is designed for monitoring and managing network devices such as routers, switches, printers, and servers. An SNMP agent listens on UDP port 161 and answers queries about its internal state. A management station sends a request containing a community string, which acts like a password in versions 1 and 2c, and receives structured data in reply.

SNMP enumeration asks what the device reveals to a known or guessed community string. The most common finding is that the default strings `public` for read access and `private` for write access are still enabled. With `public`, a tester can read the system description, host name, contact information, interface list, IP addresses, routing table, and installed software. With `private`, configuration could be changed, which is why write attempts are excluded from this domain.

The purpose in testing is to map devices and their configuration. For defenders, SNMP is a service that should be restricted to management networks and configured with strong version 3 credentials. Enumeration verifies whether that policy holds.

## History and version differences

SNMP version 1 was defined in RFC 1157 and uses community strings in clear text. Version 2c, specified in RFC 1901 and related documents, added improvements but kept community strings. Version 3, defined in RFC 3410 through RFC 3418, introduced a security model with authentication and encryption.

The version difference matters operationally. Versions 1 and 2c can be queried if you know the community string, which is why a guessed default is effective. Version 3 requires configuring a user name, authentication protocol and password, and privacy protocol and password, or at minimum a username matching a no-auth-no-priv user. A v3 agent that is misconfigured to accept no-auth-no-priv is a finding, but a properly configured v3 agent cannot be enumerated without credentials.

Nmap's SNMP scripts support all three versions. `snmp-sysdescr` reads the system description, `snmp-info` collects a set of common values, `snmp-interfaces` lists network interfaces, and `snmp-routes` reads the routing table. These scripts are in the safe category because they only read data.

## Technical internals: OIDs, MIBs, and the management information base

SNMP data is organised as a tree of object identifiers, abbreviated OIDs. Each OID is a dotted sequence of numbers such as `1.3.6.1.2.1.1.1.0`, which corresponds to the system description. A Management Information Base, abbreviated MIB, is a document that maps numeric OIDs to human-readable names and defines the data type of each value.

The standard MIB tree begins at `1.3.6.1`, administered by the Internet Assigned Numbers Authority. Under the `mgmt` branch, `1.3.6.1.2.1` contains the standard management objects. A few commonly enumerated OIDs are:

- `1.3.6.1.2.1.1.1.0` for the system description, often naming the OS and version.
- `1.3.6.1.2.1.1.5.0` for the system host name.
- `1.3.6.1.2.1.1.4.0` for the administrative contact.
- `1.3.6.1.2.1.2.2.1.2` for the interface description table.

A GET request asks for a specific OID. A GETNEXT request retrieves the next OID in the tree, and GETBULK in version 2c retrieves many at once. Tools translate numeric OIDs into names using MIB files installed on the scanning machine.

```mermaid
flowchart TD
    A["UDP port 161 reachable"] --> B["Determine SNMP version"]
    B --> C["Try known community strings"]
    C --> D{"Read access granted?"}
    D -->|"Yes"| E["Query system OIDs"]
    D -->|"No"| F["Record no access"]
    E --> G["Read interface and routing tables"]
    G --> H["Compile device inventory"]
    F --> H
```

The diagram shows that version and community string determine whether any data is available. Enumeration is read-only; attempts to set values with write community strings are out of scope.

## Practical: SNMP enumeration in the lab

The following uses a lab device or a Linux host running an SNMP agent at 192.168.56.10 on a private range. Nmap 7.9x and the Net-SNMP tools are assumed. Output is illustrative and not a recording of a specific machine.

Confirm that UDP port 161 answers with version detection:

```bash
sudo nmap -sU -p 161 -sV 192.168.56.10
```

Run the system description script with a common read community:

```bash
sudo nmap -sU -p 161 --script snmp-sysdescr --script-args snmpcommunity=public 192.168.56.10
```

Illustrative output:

```text
PORT    STATE SERVICE  VERSION
161/udp open  snmp
| snmp-sysdescr: Linux lab-router 6.8.0 #1 SMP
|_ 
```

This is illustrative and not a recording of a specific agent. The system description often contains the kernel version and host name.

Collect general information:

```bash
sudo nmap -sU -p 161 --script snmp-info --script-args snmpcommunity=public 192.168.56.10
```

List interfaces and routes:

```bash
sudo nmap -sU -p 161 --script snmp-interfaces --script-args snmpcommunity=public 192.168.56.10
sudo nmap -sU -p 161 --script snmp-routes --script-args snmpcommunity=public 192.168.56.10
```

Use Net-SNMP for a direct query:

```bash
snmpget -v2c -c public 192.168.56.10 1.3.6.1.2.1.1.1.0
```

The `-v2c` flag selects SNMP version 2c, `-c public` supplies the community string, and the final argument is the OID. A successful reply prints the value. A timeout means the community string was wrong or the agent is not listening.

Walk a subtree:

```bash
snmpwalk -v2c -c public 192.168.56.10 1.3.6.1.2.1.2.2.1.2
```

`snmpwalk` performs repeated GETNEXT requests to enumerate a table. Use it on the local lab device only and with a small subtree so the output stays manageable.

For version 3, query with a configured user:

```bash
snmpget -v3 -u labuser -l authPriv -a SHA -A 'lab-auth-pass' -x AES -X 'lab-priv-pass' 192.168.56.10 1.3.6.1.2.1.1.1.0
```

Here `-l authPriv` requests both authentication and privacy, `-a` and `-A` set the authentication protocol and password, and `-x` and `-X` set the privacy protocol and password. These are dummy credentials for the lab. A properly configured v3 agent refuses requests that do not match.

## Security analysis: exposure, detection, and mitigation

SNMP enumeration exposes device identity, software versions, internal addresses, and network topology. The attack surface is the community string for versions 1 and 2c, and the user and security level for version 3. A default `public` string is effectively no authentication.

Detection is possible through SNMP agent logs and network monitoring. Repeated GET or GETBULK requests from one source, especially with a wrong community string, are visible. Many agents log authentication failures. Network IDS rules can detect a sequence of SNMP requests to common OIDs from a source that is not the management station.

Mitigation is clear. Prefer SNMP version 3 with authentication and privacy enabled. If versions 1 or 2c must remain, use long non-default community strings and restrict access by source address. Limit SNMP to a dedicated management network and block UDP 161 from general user segments. Disable write access entirely unless it is required, and keep device firmware updated. Verify the running configuration with a query after changes.

> [!warning]+ Authorized use only
>
> Enumerate SNMP only on devices you own in a private lab range such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16, or on systems with written permission. Never query third-party devices, never attempt to set values or change configuration, and use dummy community strings and credentials only.

> [!important]+ Read only in this domain
>
> A write community string can change device configuration and disrupt a network. Enumeration here is strictly read-only. Do not use SET requests, and do not test `private` write access outside a disposable lab you control completely.

## Advanced: MIB handling, accuracy, and automation

MIB handling affects how readable the results are. Without MIB files, tools print numeric OIDs. Installing the standard MIB packages on the attack VM allows translation to names such as `sysDescr`. In a lab you can add a custom MIB for a deliberately exposed device and observe how the output changes. This teaches the relationship between the numeric tree and human-readable names.

Accuracy problems include version mismatches, truncated responses, and devices that return generic descriptions. UDP is connectionless, so a timeout may mean the agent is down or the community string is wrong. Try version 2c and version 3 separately and record each result. A device behind a firewall may answer from a management interface only, so the source address of the query matters.

Automation parses Nmap XML or Net-SNMP output into a device inventory. A Python script can call `snmpget` through `subprocess` for a small list of OIDs and write the results to a CSV, tagging each device with its system description and host name. Use the script only against authorized lab addresses, and validate those addresses with the `ipaddress` module before querying.

Detection engineering uses the lab agent's log. Run the enumeration commands, confirm the failed and successful authentication events, and build an alert for repeated requests from a non-management source. Capture a plaintext v2c query with tcpdump to show that the community string is visible on the wire, which is the clearest argument for version 3.

## Common mistakes and misconceptions

Believing that SNMP is harmless because it is read-only is wrong; the data can be highly sensitive. Assuming `public` will always work is wrong; many devices disable it. Confusing version 2c with version 3 is a frequent error; they have different security models. Forgetting that SNMP uses UDP leads to scans that appear to time out. Attempting SET requests outside a disposable lab is dangerous and out of scope.

## Summary

SNMP enumeration reads management data from agents on UDP port 161 using community strings in versions 1 and 2c or credentials in version 3. Common findings include default read strings, exposed system descriptions, and visible interface and routing tables. Nmap's SNMP scripts and Net-SNMP tools implement the workflow. Mitigation means preferring version 3 with authentication and privacy, restricting access to management networks, and removing default strings. All queries must stay in authorized labs and remain read-only. Continue with [[Directory-Enumeration]].

## Worked example: interpreting a system description

A successful SNMP read returns structured values that often reveal more than expected. A `snmpget` for the system description OID on the lab agent might return a string containing a Linux kernel version and a host name. The system name OID returns the configured host name. The contact OID may return an administrative email address, which in a real environment is personal data and should not be reproduced in a report. The interface table lists interface names, addresses, masks, and speeds. The routing table reveals internal network segments.

Each value has a defensive interpretation. A kernel version identifies patch level. A host name reveals naming conventions. An internal address range reveals network topology. A contact string may be a real person. Record only what the engagement needs, and redact personal data. In the lab, configure synthetic contact values so this problem cannot arise.

Illustrative values in this paragraph are examples, not a recording of a specific agent.

## The management information tree in practice

OIDs are organised as a tree. The root has three branches: `0` for the International Telecommunication Union, `1` for the Internet Assigned Numbers Authority, and `2` for joint ITU and ISO numbering. Under `1.3.6.1` sit the Internet-standard management objects. The `1.3.6.1.2.1` subtree is the MIB II set of standard objects, which is where most enumeration queries land. Enterprise-specific objects live under `1.3.6.1.4.1`, indexed by private enterprise numbers.

A GET request retrieves one OID. A GETNEXT request retrieves the next OID in lexicographic order, and GETBULK in version 2c retrieves a block. `snmpwalk` repeatedly issues GETNEXT to traverse a subtree. Understanding this explains why a walk of the interface table can produce hundreds of lines: every interface contributes several columns.

MIB files translate numeric OIDs to names. Without them, output is a list of dotted numbers. Installing the standard MIB packages on the lab attack VM improves readability. A custom MIB for a lab device can be written as a text file and placed in the MIB search path, which is a useful exercise in understanding the mapping.

## SNMPv3 security levels

Version 3 separates authentication and privacy. The security level `noAuthNoPriv` provides neither, `authNoPriv` authenticates but does not encrypt, and `authPriv` provides both. A user configured at the lowest level is equivalent in exposure to a version 2c community string. A user at `authPriv` requires authentication credentials and encrypts the request.

The command form in the lab example uses `-l authPriv`, an authentication protocol and password, and a privacy protocol and password. All values are synthetic. A correctly configured v3 agent refuses requests that do not match a known user, so a tester without credentials obtains nothing. This is the desired state and the reason to prefer version 3.

A subtle issue is that some devices ship with a default v3 user or an easily guessed password. Enumeration in a lab can demonstrate that by querying a deliberately weak configuration, then verifying that replacing it stops the read. Do not attempt this on any device you do not own.

## Extended detection and remediation

Agents can log authentication failures and successful reads from unfamiliar sources. A burst of GET requests for common OIDs from one address is the signature of enumeration, and a failed community string attempt is a precursor. In the lab, enable logging on the agent, run the scripts, and confirm the events appear. Build an alert for repeated failed community strings from a single source.

Remediation is verified by repeating the probe. Remove the public community, require version 3 with authPriv, and restrict the agent to a management network. Re-run `snmpget -v2c -c public` and confirm failure. Re-run the v3 query with correct synthetic credentials and confirm success. Re-run it with incorrect credentials and confirm refusal. These three observations form a complete before-and-after picture.

Network controls matter too. Blocking UDP 161 from general user segments prevents casual enumeration and reduces the attack surface. A default-deny rule with an explicit allowlist for the management station is the standard design. Verify the live firewall state rather than reading the configuration file, because a rule that was not committed changes nothing.

## Advanced: accuracy and integration

UDP has no connection state, so a timeout has several causes: the agent is down, the community string is wrong, the request was dropped, or the response was filtered. Cross-check with a version detection scan and with a direct `snmpget` using a known-good string. Record all outcomes rather than collapsing them into one result.

Automation can query a small set of OIDs across several lab hosts and build an inventory of device type, host name, and software version. Use short timeouts and low concurrency because agents and network devices may be modest. Validate each target address against the authorized range before querying. [[Automation-Gobuster]] describes the same scope-enforcement pattern for HTTP.

Detection engineering can replay a saved query sequence against the lab agent and measure alert coverage. Capturing a plaintext version 2c request with tcpdump shows the community string in the clear, which is the clearest argument for version 3. Comparing a v3 authPriv capture demonstrates which fields become opaque.

## Common mistakes extended

Believing SNMP is read-only and harmless is wrong; the data reveals topology and identities. Believing `public` is always accepted is wrong; many agents disable it. Confusing versions leads to using the wrong command form. Ignoring UDP timeouts as failures without cross-checking is unreliable. Attempting SET requests outside a disposable lab is dangerous and out of scope. Reproducing a real contact address from a production agent in a report is an ethical failure.

## References

- [RFC 3411: An Architecture for Describing SNMP Management Frameworks](https://www.rfc-editor.org/rfc/rfc3411) — IETF, 2002. Accessed 2026-11-25.
- [RFC 1901: Introduction to Community-based SNMPv2](https://www.rfc-editor.org/rfc/rfc1901) — IETF, 1996. Accessed 2026-11-25.
- [RFC 1157: Simple Network Management Protocol](https://www.rfc-editor.org/rfc/rfc1157) — IETF, 1990. Accessed 2026-11-25.
- [Net-SNMP documentation](http://www.net-snmp.org/docs/) — Net-SNMP project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/) — MITRE, current. Accessed 2026-11-25.
