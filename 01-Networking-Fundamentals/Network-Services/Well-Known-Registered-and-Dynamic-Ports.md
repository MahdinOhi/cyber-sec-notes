---
title: Well-Known, Registered, and Dynamic Ports
aliases:
  - Port Ranges
  - IANA Port Ranges
tags:
  - networking
  - network-services
  - ports
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Well-Known, Registered, and Dynamic Ports

The 65,536 available port numbers are not a free-for-all. IANA divides them into three ranges with different purposes and rules. Knowing which range a port belongs to tells you whether it is a fixed service address, an assigned application address, or a temporary value chosen for one conversation.

> [!info]+ Key idea
>
> IANA splits ports into well-known (0–1023), registered (1024–49151), and dynamic or ephemeral (49152–65535). Servers listen in the first two ranges; clients normally draw temporary source ports from the third. The rules come from RFC 6335.

## The Three Ranges

RFC 6335 defines the port number ranges and the procedures for assigning them. It uses formal names and several informal synonyms.

| Range | Formal name | Common names | Assignment |
|---|---|---|---|
| 0–1023 | System Ports | Well-known ports | Assigned by IANA |
| 1024–49151 | User Ports | Registered ports | Assigned by IANA |
| 49152–65535 | Dynamic Ports | Private or ephemeral ports | Never assigned |

### Well-Known Ports (0–1023)

These are the most famous port numbers, because they are the default addresses of common internet services. DNS uses 53, HTTP uses 80, HTTPS uses 443, SSH uses 22, and SMTP uses 25. Getting a port in this range requires a standards-level justification and a stable protocol specification, so the range is relatively small and carefully controlled.

On Unix-like systems, ports below 1024 are historically privileged: only a process with elevated rights can bind to them. This is a legacy security measure, not a modern access control boundary, but it still affects how services start up. A web server may need to begin as root (or gain the `CAP_NET_BIND_SERVICE` capability) to bind port 443, then drop privileges for normal operation.

Port 0 has a special meaning in programming. Asking the operating system to bind to port 0 means "assign me any available port." The system picks a free ephemeral port and reports it back. This is useful for tests and for clients that do not care which source port they use.

### Registered Ports (1024–49151)

Organizations can request assignment of a port in this range for a specific application. The requirements are lighter than for well-known ports, and the range is much larger. Examples include 3306 for MySQL, 3389 for Remote Desktop Protocol, 5432 for PostgreSQL, and 8080 as a common alternative HTTP port (8080 itself is registered for a service sometimes called `http-alt`).

An assignment in this range is a convention, not a lock. Another process on the same machine can use the port if no other process has bound it, and an administrator can configure a service to listen elsewhere. The registry prevents two published protocols from claiming the same number; it does not enforce anything on a running host.

### Dynamic or Ephemeral Ports (49152–65535)

IANA never assigns these ports. They exist for temporary use, almost always as the source port chosen by a client for an outgoing connection. When your browser connects to a web server, the destination port is 443 and the source port is a dynamic value picked by your operating system. After the connection ends, the port can be reused.

Because no service should permanently own a dynamic port, you should not rely on a particular value being available. RFC 6335 states this explicitly: a port in this range must not be used as a service identifier.

> [!note+] Why the boundary is 49152
>
> The 49152 lower bound comes from 65536 minus 16384 (2 to the power of 14). It is a convention adopted in the IANA procedures and reflected in RFC 6335. Some operating systems historically used a different ephemeral range, so you may see clients drawing source ports from the upper part of the registered range on older systems. This is why the Linux `ip_local_port_range` setting described below exists.

## Example Services by Port and Transport

The table below lists common services with their registered port and transport protocol. The protocol behavior is covered in the linked protocol notes; the purpose here is to show how ranges and transports line up.

| Service | Port | Transport | Range | Protocol note |
|---|---|---|---|---|
| Domain Name System (DNS) | 53 | UDP and TCP | Well-known | [[DNS]] |
| Dynamic Host Configuration Protocol (DHCP) | 67 (server), 68 (client) | UDP | Well-known | [[DHCP]] |
| File Transfer Protocol (FTP) control | 21 | TCP | Well-known | [[FTP]] |
| Secure Shell (SSH) | 22 | TCP | Well-known | [[SSH]] |
| Simple Mail Transfer Protocol (SMTP) | 25 | TCP | Well-known | [[SMTP]] |
| HTTP | 80 | TCP | Well-known | [[HTTP]] |
| HTTPS | 443 | TCP | Well-known | [[HTTPS]] |
| Simple Network Management Protocol (SNMP) | 161 | UDP | Well-known | [[SNMP]] |
| Network Time Protocol (NTP) | 123 | UDP | Well-known | [[NTP]] |
| MySQL database | 3306 | TCP | Registered | — |
| Remote Desktop Protocol | 3389 | TCP | Registered | — |
| PostgreSQL database | 5432 | TCP | Registered | — |
| HTTP alternative port | 8080 | TCP | Registered | [[HTTP]] |

Several lessons emerge from the table. First, the same port number can be used with both TCP and UDP, as with DNS, but that is two distinct endpoints. Second, DHCP uses two related well-known ports, one for the server and one for the client. Third, well-known ports cluster around the oldest and most fundamental internet services, while newer or vendor-specific applications typically occupy the registered range.

> [!note]+ The port does not prove the service
>
> The table shows the registered default, not a guarantee. An administrator can run SSH on port 2222 or a web server on port 8443. Port numbers are clues that scanners use to guess services; reliable identification requires looking at the actual traffic. This point is developed further in [[Ports-and-Port-Numbers]].

## Ephemeral Port Behavior

When a client program creates an outbound TCP or UDP connection without binding a specific local port, the operating system allocates a free ephemeral port. That port becomes the source port in the 4-tuple of the conversation described in [[TCP-and-UDP-Sockets]]. It stays reserved until the connection is closed and, for TCP, until any required TIME_WAIT period expires.

### Linux ip_local_port_range

Linux exposes the ephemeral range through a kernel parameter. You can read it with:

```bash
sysctl net.ipv4.ip_local_port_range
```

The command prints a kernel setting. `sysctl` reads or changes kernel parameters at runtime; the name `net.ipv4.ip_local_port_range` refers to the range of ports Linux uses for automatic allocation. On many modern Linux systems the output is:

```text
net.ipv4.ip_local_port_range = 32768	60999
```

This means the system draws ephemeral ports from 32768 through 60999. The kernel picks a free value inside that window. The default has changed across kernel versions and distributions, so always check the actual value rather than assuming one.

An administrator can widen the range for a busy system:

```bash
sudo sysctl -w net.ipv4.ip_local_port_range="10240 65000"
```

Here `-w` tells `sysctl` to write a new value, and the quoted pair is the new low and high bound. To make the change persistent, it must be placed in a configuration file under `/etc/sysctl.d/`. This is safe to do on a lab machine; on a production server it changes how many simultaneous outbound connections the host can sustain and should be planned. Widening the range reduces the chance of ephemeral port exhaustion, which is discussed in [[TCP-and-UDP-Sockets]].

> [!warning]+ Do not lower the bound without thought
>
> Setting the lower bound too low can make the system allocate ports that a local service expects to own. The Linux kernel avoids ports that are already bound, but a narrow or careless range can still cause conflicts and complicate firewall rules. Keep the range away from ports used by local services.

### Ephemeral Ports and Firewalls

Stateful firewalls and NAT devices rely on ephemeral ports. When an internal client connects out, the device records the 5-tuple and allows the return traffic addressed to the client's ephemeral port. Understanding this is essential when writing egress rules or troubleshooting why a reply is being dropped. The same principle is used in [[Network-Address-Translation-Services]].

## Privileged Port Rules on Unix

The rule that ports below 1024 are privileged is a historical Unix convention preserved in modern systems. In practice:

- A process running as root, or one granted the `CAP_NET_BIND_SERVICE` capability on Linux, may bind to ports below 1024.
- An unprivileged process attempting to bind to such a port normally receives a permission error.
- Common workarounds include starting as root and dropping privileges after the bind, granting the capability to the specific binary, or using a higher port behind a redirect.

Windows does not apply the same rule in the same form. This difference matters when you read configuration guides written for a particular operating system. The behavior stems from early Unix trust models where a low port was taken as evidence that the server was trustworthy, an assumption that is no longer sound.

## Security Notes

- Scanning focuses on well-known and registered ports first. Because these ranges correspond to common services, a scanner finds the most likely attack surface quickly. Running a service on an unusual port reduces automated noise but is not a security control.
- Unexpected listeners are a red flag. A process listening on a high port that no one deployed may be a temporary test service or malware. Maintaining an inventory of approved listening ports and comparing it against `ss -tulpen` (Linux) or `Get-NetTCPConnection` (PowerShell) is a practical defense.
- Ephemeral range size affects capacity. A proxy, load balancer, or NAT gateway handling many short-lived connections can exhaust its available ports. Monitoring port usage and tuning the range is part of capacity planning.
- Port numbers are not authentication. Anyone can bind a service to a port they control. Access control, authentication, and encryption are what actually protect a service, as emphasized in [[Common-Network-Service-Misconfigurations]].

## Summary

IANA divides ports into well-known (0–1023), registered (1024–49151), and dynamic (49152–65535). Servers listen in the first two ranges; clients draw temporary source ports from the third. Unix systems restrict low ports to privileged processes, and Linux exposes its ephemeral window through `net.ipv4.ip_local_port_range`. Port ranges inform scanning, firewall design, and capacity planning, but they are conventions rather than security guarantees. This completes the addressing foundation of the module; the next notes apply it to real services.

## References

- [RFC 6335: IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux kernel documentation: ip_sysctl - ip_local_port_range](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt)
- [Linux man-pages: services(5) - service name database](https://man7.org/linux/man-pages/man5/services.5.html)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
