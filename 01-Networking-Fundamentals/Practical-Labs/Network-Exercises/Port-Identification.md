---
title: Port Identification — Exercises
aliases:
  - Port Identification Exercises
  - Network Port Practice
  - Ports and Services Practice
tags:
  - networking
  - exercises
  - ports
  - transport-layer
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Port Identification — Exercises

> [!info]+ Key idea
>
> A port number is a 16-bit label that tells a host which application process should receive a TCP segment or UDP datagram. These exercises drill the common numbers, the transport protocol each service uses, and how ports appear in real command output. Review [[Ports-and-Port-Numbers]], [[Well-Known-Registered-and-Dynamic-Ports]], and [[TCP-and-UDP-Sockets]] first.

## Instructions

Answer every question before reading the Solutions section at the end of the note.

1. Give both the service name and the transport protocol (TCP or UDP) when you identify a port. Many services use one, and a few use both.
2. For calculation questions, show the range boundaries and explain where the port falls.
3. When interpreting output, label each field (local address, remote address, state) before drawing a conclusion.
4. Work through Foundation, then Intermediate, then Challenge. Check answers only after completing a group.
5. Remember that a well-known port identifies a conventional service, not proof that the service is really running. Attackers can run anything on any port.

> [!important]+ Ports belong to TCP and UDP
>
> ARP, ICMP, and IGMP have no port numbers because they are not carried in TCP or UDP. If a question asks for "the port for ICMP," the correct answer is that there is none. See [[Ports-and-Port-Numbers]].

---

## Questions

### Foundation

1. State the three IANA port ranges and their numeric boundaries.

2. Identify the service normally associated with each TCP port: 20, 21, 22, 23, 25, 53, 80, 110, 143, 443.

3. Identify the service normally associated with each port and state the transport: 67, 68, 69, 123, 161, 162, 514.

4. For each service, state TCP or UDP: FTP control connection, SSH, DNS lookup, DHCP server, HTTP, SNMP, HTTPS, NTP.

5. Define a socket. Then write the five values that uniquely identify a TCP connection.

6. Can TCP port 80 and UDP port 80 be in use on the same machine at the same time? Explain why or why not.

### Intermediate

7. Identify the service and likely transport for each port: 587, 993, 995, 445, 389, 3306, 3389, 5432.

8. Identify the service and likely transport for each port: 1433, 1521, 5900, 5060, 2049, 1812.

9. A connection is recorded as source 192.168.1.10:51000, destination 93.184.216.34:443, protocol TCP. Label the source port, destination port, and client and server. Which port is ephemeral, and which range does it fall in?

10. Why were ports 0 to 1023 traditionally reserved for well-known services? Does that reservation still matter on a modern server?

11. Explain how a stateful firewall can allow a reply from a web server on port 443 while blocking an unsolicited incoming connection to port 443 on the internal host.

12. A port scan reports: port 22 open, port 23 closed, port 3389 filtered. Explain what each of the three results means.

### Challenge

13. A web server listens on 8080 and another on 8443. Identify the likely services and explain why these ports are used instead of 80 and 443.

14. Two internal hosts, 192.168.1.10 and 192.168.1.11, both open a connection to a web server on port 443 and both choose source port 50000. Explain how PAT (Port Address Translation) keeps the two connections separate.

15. Interpret this output from a Linux host and state which entries are listening sockets and which are established connections:

    ```text
    Proto  Local Address          Foreign Address        State
    TCP    0.0.0.0:22             0.0.0.0:*              LISTEN
    TCP    192.168.1.10:51000     93.184.216.34:443      ESTABLISHED
    TCP    127.0.0.1:3306         0.0.0.0:*              LISTEN
    UDP    0.0.0.0:53             0.0.0.0:*
    ```

16. For each command, name the default port and transport it uses: `ssh server`, `nslookup example.com`, `curl http://example.com`, `curl https://example.com`.

17. A log shows a connection to destination port 4444. A colleague says "that is definitely a backdoor." Explain why that conclusion is too strong, and describe what extra evidence would make it convincing.

18. Explain the special cases of port 0 and port 65535. Can either be used as a normal destination port?

19. A capture line reads: `IP 10.0.0.5.49152 > 10.0.0.1.53: UDP`. Identify the client, the server, the service, and the direction of the request. Explain what the port numbers tell you.

20. Some older services rely on an RPC port mapper listening on port 111. Explain why a port mapper is needed and why dynamically assigned service ports make firewall rules harder.

---

---

## Solutions

### Foundation — worked answers

1. IANA defines three ranges:
   - Well-known ports: 0 to 1023. These are assigned to common services.
   - Registered (user) ports: 1024 to 49151. Organisations can register these for specific applications.
   - Dynamic (private or ephemeral) ports: 49152 to 65535. Operating systems use these for the client side of connections.
   Verification: 1023 + 1 = 1024, 49151 + 1 = 49152, and the maximum 16-bit value is 2^16 - 1 = 65535. See [[Well-Known-Registered-and-Dynamic-Ports]] and RFC 6335.

2. Service and transport for each TCP port:
   - 20: FTP data transfer (TCP).
   - 21: FTP control connection (TCP).
   - 22: SSH, also SFTP and SCP (TCP).
   - 23: Telnet (TCP, insecure and obsolete in favour of SSH).
   - 25: SMTP for mail relay (TCP).
   - 53: DNS (TCP is used for large responses and zone transfers; UDP 53 handles ordinary queries).
   - 80: HTTP (TCP).
   - 110: POP3 for retrieving mail (TCP).
   - 143: IMAP for retrieving mail (TCP).
   - 443: HTTPS, HTTP over TLS (TCP).

3. Service, transport, and reason:
   - 67: DHCP server (UDP). Clients broadcast because they do not yet have an IP address.
   - 68: DHCP client (UDP).
   - 69: TFTP (UDP), a minimal file transfer protocol used for booting devices.
   - 123: NTP for time synchronisation (UDP).
   - 161: SNMP agent (UDP), for network management queries.
   - 162: SNMP trap receiver (UDP), for unsolicited alerts from agents.
   - 514: syslog (traditionally UDP). Modern syslog can also use TCP, and TLS-encrypted syslog uses port 6514.

4. TCP: FTP control, SSH, HTTP, HTTPS. UDP: DNS ordinary lookup, DHCP server, SNMP, NTP. Remember that DNS is the classic exception: it uses UDP 53 for normal queries and TCP 53 for large answers and zone transfers. See [[DNS]], [[DHCP]], [[SNMP]], [[NTP]].

5. A socket is one endpoint of network communication, identified by an IP address and a port number, plus the transport protocol in use. A TCP connection is uniquely identified by five values: source IP address, source port, destination IP address, destination port, and protocol (TCP). This is called the 5-tuple. See [[TCP-and-UDP-Sockets]].

6. Yes. Ports are scoped by transport protocol. The operating system keeps separate tables for TCP and UDP, and the IP header's protocol field (6 for TCP, 17 for UDP) tells it which one to consult. A web server on TCP 80 and an unrelated UDP service on port 80 can coexist.

### Intermediate — worked answers

7. Service and transport:
   - 587: SMTP message submission (TCP), the modern port for mail clients sending mail.
   - 993: IMAPS, IMAP over TLS (TCP).
   - 995: POP3S, POP3 over TLS (TCP).
   - 445: SMB (TCP), used for Windows file and printer sharing and for Active Directory traffic.
   - 389: LDAP (TCP or UDP), directory access; LDAP over TLS uses 636.
   - 3306: MySQL database (TCP).
   - 3389: RDP, Remote Desktop Protocol (TCP, also uses UDP 3389 in newer versions).
   - 5432: PostgreSQL database (TCP).

8. Service and transport:
   - 1433: Microsoft SQL Server (TCP).
   - 1521: Oracle Database listener (TCP).
   - 5900: VNC remote desktop (TCP).
   - 5060: SIP, Session Initiation Protocol for VoIP signalling (TCP or UDP).
   - 2049: NFS, Network File System (TCP or UDP; TCP is typical on modern networks).
   - 1812: RADIUS authentication (UDP); 1813 is RADIUS accounting.

9. Client = 192.168.1.10, source port 51000. Server = 93.184.216.34, destination port 443. The destination port 443 identifies the service (HTTPS), and the source port 51000 is an ephemeral port chosen by the client. It falls in the IANA dynamic range 49152 to 65535, though many operating systems use a wider ephemeral range such as 32768 to 60999. The 5-tuple is (192.168.1.10, 51000, 93.184.216.34, 443, TCP). See [[Ports-and-Port-Numbers]].

10. Historically, servers ran as root and the operating system allowed only privileged processes to bind ports below 1024, which gave users confidence that a low port really was the official service. On modern systems the restriction is much weaker or configurable, and an unprivileged process can often bind a low port after a capability change. The range is still useful as a convention for documentation and firewall rules, but a low number is not proof of identity or trustworthiness.

11. A stateful firewall tracks the state of each connection. When an internal host sends a packet to a remote port 443, the firewall records the outbound 5-tuple and adds an entry to its state table. Returning packets matching that entry (source 443, destination 51000, same addresses and protocol) are allowed as ESTABLISHED traffic. A fresh inbound connection to an internal port 443 has no matching state entry, so it is treated as NEW and dropped by the default policy. See [[TCP-vs-UDP]] for the transport protocols involved.

12. Method: use the standard nmap-style meanings.
   - Open: an application accepted the connection; a service is listening on port 22 (SSH).
   - Closed: the host replied, but no application is listening on port 23 (Telnet). A TCP RST is typical.
   - Filtered: no response was received, usually because a firewall dropped the probe. You cannot tell whether a service is listening on 3389. A firewall can also produce a distinct ICMP unreachable message that is reported as filtered.
   Note that an open port means "a service is listening," not necessarily "the service is safe." See [[Ports-and-Port-Numbers]].

### Challenge — worked answers

13. Port 8080 is a common alternative to HTTP port 80, and 8443 is a common alternative to HTTPS port 443. They are used when the official port is already occupied, when a non-privileged user needs to run a web service, or when a reverse proxy or development server is deliberately separated from the production web server. Firewall and browser configurations may also expect these numbers. The port does not change the protocol: a service on 8443 is still HTTP over TLS. See [[HTTP]] and [[HTTPS]].

14. If both internal hosts used source port 50000 and the router forwarded both packets with the same public IP and source port, the replies could not be matched to the right host. PAT solves this by changing the source port of one (or both) of the connections to a different unused value, for example 50001, and recording both translations. The mapping is keyed on the full 5-tuple, so even identical internal ports become distinct externally. Return traffic is translated back using the table. See [[PAT]].

15. Interpretation:
   - `0.0.0.0:22 LISTEN`: the SSH server is listening on TCP port 22 on all local interfaces. This is a listening socket, not a connection.
   - `192.168.1.10:51000 -> 93.184.216.34:443 ESTABLISHED`: an active outbound HTTPS connection from this host. The local port is ephemeral and the remote port identifies the service.
   - `127.0.0.1:3306 LISTEN`: a MySQL server is listening only on the loopback interface, so it is reachable only from this machine. This is a common and sensible hardening setting.
   - `0.0.0.0:53` with no state: a UDP socket listening on port 53 on all interfaces. UDP has no connection state, so no ESTABLISHED label appears.
   Method: read the protocol, then the local address and port, then the remote address and port, then the state. See [[Ports-and-Port-Numbers]].

16. Default ports and transports:
   - `ssh server`: TCP port 22.
   - `nslookup example.com`: UDP port 53 for the query, with a possible fallback to TCP 53 for large responses.
   - `curl http://example.com`: TCP port 80.
   - `curl https://example.com`: TCP port 443.
   The URL scheme chooses the default port, but an explicit port can override it, for example `curl http://example.com:8080`.

17. Port 4444 is widely known as a default handler port in the Metasploit Framework, so it is worth investigating, but any process can listen on it. Port numbers are conventions, not identities. Stronger evidence would include: which process owns the socket (for example `ss -tulp` on Linux or `netstat -ano` on Windows), the destination address, the payload contents, whether the connection is part of a beaconing pattern, and correlation with endpoint process logs. A legitimate application configured to use 4444 would produce a benign process owner and normal traffic. Treat the port as a lead, not a verdict.

18. Port 0 is reserved. A well-known socket API trick uses port 0 to mean "choose any available port" when binding locally, but a packet cannot legitimately use 0 as a destination port and it should not be assigned to a service. Port 65535 is the largest possible 16-bit value and is a perfectly valid port number, although it is uncommon for well-known services. Verification: the range is 0 through 2^16 - 1 = 65535. See RFC 6335.

19. Method: read `source > destination`.
   - Client: 10.0.0.5 using ephemeral source port 49152.
   - Server: 10.0.0.1 using well-known port 53, so the service is DNS.
   - Direction: this is a client-to-server DNS query. The small ephemeral source port and the well-known destination port identify the client and server roles. A reply would show the ports reversed. Because the protocol is UDP, this is an ordinary DNS lookup rather than a zone transfer. See [[DNS]] and [[Ports-and-Port-Numbers]].

20. RPC (Remote Procedure Call) programs historically did not have fixed ports. A port mapper (rpcbind) on port 111 acts as a directory: a client asks it which port a given RPC program is using, then connects to that returned port. This creates two problems for firewalls. First, the actual service port can change after a reboot, so a simple static rule may become wrong. Second, the firewall must inspect the port mapper reply or allow a wide range of ports, which weakens the rule set. Modern networks avoid this by assigning fixed ports or by encapsulating RPC traffic in a tunnel.

---

## References

Internal theory notes in this vault:

- [[Ports-and-Port-Numbers]] — what ports are and how they are used.
- [[Well-Known-Registered-and-Dynamic-Ports]] — the three IANA ranges.
- [[TCP-and-UDP-Sockets]] — sockets, the 5-tuple, and client/server roles.
- [[DNS]], [[DHCP]], [[SNMP]], [[NTP]], [[HTTP]], [[HTTPS]] — services whose ports appear above.
- [[NAT]], [[PAT]], [[Default-Routes]] — translation and firewall context.

Primary sources:

- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC 6335: Internet Assigned Numbers Authority (IANA) Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
