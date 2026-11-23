---
title: Network Troubleshooting Scenarios — Exercises
aliases:
  - Network Troubleshooting Exercises
  - Connectivity Troubleshooting Scenarios
  - Network Problem Diagnosis Practice
tags:
  - networking
  - exercises
  - troubleshooting
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Troubleshooting Scenarios — Exercises

> [!info]+ Key idea
>
> Good troubleshooting is a disciplined search, not a guess. Test one layer at a time, record what works, and let the failures narrow the cause. Each scenario below gives symptoms only; the worked answers show a structured diagnosis path and the likely root cause. Review [[ICMP]], [[ARP]], [[Default-Gateway]], [[DHCP]], [[Routing-Tables]], and [[NAT]] first.

## Instructions

For each scenario, write a diagnosis path before reading the Solutions section. A path means the ordered tests you would run and what each result would tell you.

1. Start either at Layer 1 and work upward, or at Layer 7 and work downward. Use the same direction consistently within one scenario.
2. For each test, state what a successful result proves and what a failed result proves.
3. Finish with one most likely root cause, a fix, and a verification test.
4. All commands shown are diagnostic and safe to run on a network you own or administer. Do not scan or test systems without permission.
5. Complete all twelve scenarios before checking any answers.

### Toolbox

These commands appear in the worked answers. Options vary slightly between operating systems.

```text
Windows:  ipconfig /all            show IP address, mask, gateway, and DNS settings
          ping <address>           send ICMP echo requests to test reachability
          nslookup <name>          query DNS directly and show which server answered
          arp -a                   display the IP-to-MAC mapping cache
          Test-NetConnection <host> -Port <port>   test TCP reachability to a port

Linux:    ip addr                  show interfaces and addresses
          ip route                 show the routing table
          ping <address>           send ICMP echo requests
          dig <name>               query DNS with detailed output
          ip neigh                 display the neighbour (ARP) cache
          ss -tulpn                list listening sockets and owning processes
```

Use `ping <gateway>` to test the local link, `ping <public-ip>` to test routing and translation, and `nslookup <name>` to separate naming from connectivity. A language-tagged example of a test sequence appears in scenario 3's solution.

### Shared topology

```mermaid
flowchart LR
    PCA[PC A - 192.168.10.20/24] --- SW1[Switch SW1]
    SRV[Server - 192.168.10.50/24] --- SW1
    SW1 --- R1[R1 - LAN 192.168.10.1/24]
    R1 ---|172.16.0.0/30| R2[R2 - ISP edge]
    R2 --- INET[Internet]
    INET --- DNS[Public DNS - 8.8.8.8]
    SW1 --- PCB[PC B - 192.168.10.21/24]
```

R1 is the default gateway for the 192.168.10.0/24 LAN and performs NAT for internet traffic. R2 connects to the ISP.

---

## Questions

### Foundation

1. PC A has no link light on its network port and cannot reach anything, including the switch. Give a bottom-up diagnosis path and the most likely root cause.

2. PC A shows an address of 169.254.10.5 with mask 255.255.0.0 and no default gateway. Other PCs on the same switch work normally. Diagnose the problem.

3. PC A can ping 192.168.10.1 but cannot ping 8.8.8.8. It can ping the server 192.168.10.50. Give a diagnosis path and two likely root causes.

4. PC A can ping 8.8.8.8 but cannot open https://www.example.com. Give a diagnosis path and the most likely root cause.

### Intermediate

5. PC A can reach the server at 192.168.10.50 by IP address, but `\\server\share` fails by name. Other users report the same problem. Diagnose it.

6. One user on SW1 cannot connect while every other user works. The port light is on. List four distinct causes at different layers and one test for each.

7. Users report intermittent slowness. On SW1, the counters for a particular port show increasing CRC errors and late collisions. Diagnose the problem.

8. A new branch network 192.168.20.0/24 has been added behind R2. PC A can reach 192.168.10.0/24 but not 192.168.20.0/24. R1 has no default route. Diagnose it.

9. PC A's ARP cache maps 192.168.10.1 to a MAC address that does not belong to R1. Users experience intermittent outages. Identify the attack or fault and the immediate checks you would make.

### Challenge

10. PC A is configured as 192.168.10.20 with mask 255.255.255.128, while the server is 192.168.10.50 with mask 255.255.255.0. Explain why communication may fail in one direction and give the fix.

11. Internal hosts can ping R1's LAN interface and R2's interface on the 172.16.0.0/30 link, but cannot reach any public address. R1 has a valid default route to R2. Diagnose the missing function and name the technology involved.

12. The server at 192.168.10.50 responds to ping, but a remote user cannot connect to RDP on TCP 3389. The service is running and listening locally. Give a diagnosis path and two likely causes.

---

---

## Solutions

### Foundation — worked answers

1. Diagnosis path: check the cable and link lights at both ends; reseat the connector; try a known-good cable and a different switch port; check the interface is not administratively shut down; then check the NIC status in the operating system. Likely root cause: a Layer 1 fault, most commonly a damaged or unplugged cable, a failed NIC, or a disabled port. Verification: the link light turns solid, the interface reports up/up on the switch, and the PC can then ping 192.168.10.1. If a different cable fixes it, the original cable is faulty. See [[Physical-Layer]].

2. Diagnosis path: recognize 169.254.x.x as the IPv4 link-local range, which means the device assigned itself an address because DHCP failed. Check that the DHCP server is running, that its scope has free addresses, that the switch port is in the correct VLAN, and that UDP ports 67 and 68 are not blocked by an access control list. Compare with a working PC on the same switch. Likely root cause: DHCP discovery is not reaching a server, or the scope is exhausted. Fix the server, scope, or VLAN, then renew the lease with `ipconfig /renew` on Windows or `dhclient` on Linux. Verification: the PC receives an address in 192.168.10.0/24 with a default gateway of 192.168.10.1. See [[DHCP]].

3. Diagnosis path: a successful ping to the gateway proves Layers 1 to 3 on the local LAN work. A successful ping to another local host confirms switching. The failure to reach a public address means the problem is beyond the local subnet. Check the PC's default gateway setting, then check R1's routing table for a default route, then check R2 and the ISP link, and finally check NAT on R1. Two likely root causes: a missing or incorrect default gateway on R1, or a missing NAT/PAT translation for the LAN. A typical test sequence is:

   ```powershell
   ipconfig /all
   ping 192.168.10.1
   ping 8.8.8.8
   tracert 8.8.8.8
   ```

   Verification: after the fix, `ping 8.8.8.8` succeeds and `tracert 8.8.8.8` shows the path leaving R1. See [[Default-Routes]], [[NAT]], and [[Default-Gateway]].

4. Diagnosis path: a successful ping to 8.8.8.8 proves connectivity, routing, and NAT work, so the fault is name resolution. Run `nslookup www.example.com` and note which DNS server answers. Check the DNS server setting from `ipconfig /all` or `ip route`-adjacent configuration files, and try a known-good server such as 8.8.8.8. Likely root cause: an incorrect or unreachable DNS server address, or a firewall blocking UDP/TCP port 53. Fix the DNS setting and verify with `nslookup` followed by a browser request. See [[DNS]] and [[DNS-Services]].

### Intermediate — worked answers

5. Diagnosis path: IP connectivity is already proven, so test name resolution with `nslookup server` from PC A. If it fails, check the DNS suffix configured on the clients and whether a DNS record for the server exists. Try the fully qualified domain name, for example `server.example.local`. Likely root cause: the correct DNS search suffix is not being supplied by DHCP, or the server's DNS record is missing or stale. Fix the DHCP option or add the record, then flush the DNS cache with `ipconfig /flushdns` on Windows. Verification: `nslookup server` returns 192.168.10.50 and the share opens by name. See [[DNS]] and [[DNS-Services]].

6. Four distinct causes at different layers:
   - Layer 1: a faulty cable to that user's port. Test by swapping the cable with a known-good one.
   - Layer 2: the port is assigned to the wrong VLAN, or port security has shut it down after an unexpected MAC address appeared. Test by checking the switch port configuration and status.
   - Layer 3: the user has the wrong IP address, mask, or gateway. Test with `ipconfig /all` and compare to a working PC.
   - Layer 7: a host firewall or application policy blocks the traffic for that user's machine. Test by checking local firewall rules and by trying a different application.
   Add a Layer 4 possibility if relevant: a firewall rule blocking the service port. The point is to test one layer at a time rather than replacing equipment at random. See [[VLAN-Fundamentals]] and [[Common-Network-Service-Misconfigurations]].

7. Diagnosis path: CRC errors and late collisions indicate physical or duplex problems, not application faults. Check the speed and duplex setting on both ends of the link, inspect the cable and connector, and look for a wrong cable category or excessive length. Likely root cause: a duplex mismatch, where one side is set to full duplex and the other to half duplex, or a damaged cable. A duplex mismatch causes collisions and retransmissions and therefore slow, intermittent performance. Fix by using auto-negotiation on both ends or setting identical values, then replace the cable if errors continue. Verification: the CRC counter stops increasing and throughput becomes stable. See [[Full-Duplex-Half-Duplex-and-Simplex]] and [[Physical-Layer]].

8. Diagnosis path: local subnet access works, so local switching and the PC's IP settings are fine. Check R1's routing table for 192.168.20.0/24; the question states there is no default route. Determine whether R2 knows how to reach the new branch and whether R1 has a specific route to it. Likely root cause: R1 has no route to 192.168.20.0/24 and no default route, so it drops the packets. Fix by adding a static route on R1 pointing to R2, for example `ip route 192.168.20.0 255.255.255.0 172.16.0.2`, or by enabling a dynamic routing protocol. Verification: `show ip route` on R1 includes the new prefix and a ping to a branch host succeeds. See [[Static-Routing]] and [[Routing-Tables]].

9. Diagnosis path: compare the ARP cache entry with R1's actual MAC address from its interface output. Check the network for a device sending unsolicited ARP replies or many gratuitous ARPs with the gateway's IP address. Check whether users' traffic is being redirected through an unexpected MAC address. Likely root cause: ARP spoofing (ARP cache poisoning), where an attacker claims the gateway's IP address to intercept traffic, or less commonly a duplicate IP address configuration. Immediate checks: examine ARP tables on several hosts, look for one MAC address answering for many IPs, and verify switch port security and Dynamic ARP Inspection settings. Fix the offending port and clear the poisoned caches. Reproduce only in a controlled lab. See [[ARP]].

### Challenge — worked answers

10. Method: apply each mask to see what each host believes is local. PC A with /25 treats 192.168.10.0 to 192.168.10.127 as local. The server 192.168.10.50 falls in that range, so PC A sends directly and ARP works. The server with /24 also treats 192.168.10.20 as local, so it replies directly. In this particular pair, direct communication can actually work because both consider the other local. Failures appear when the addresses straddle the /25 boundary: for example, PC A at .20 talking to a host at .200. PC A sees .200 as remote because it lies outside .0-.127, so it sends to its default gateway, while the .200 host sees .20 as local and replies directly, producing asymmetric traffic that stateful firewalls may drop. The clean fix is to use one consistent mask, typically 255.255.255.0 (/24), on every host in the VLAN. Verification: compare `ipconfig /all` on all hosts and confirm identical masks. See [[Subnet-Masks]] and [[Network-Address-and-Broadcast-Address]].

11. Diagnosis path: local and link addresses work, so Layers 1 to 3 and the default route are fine. Packets reach R1 and are forwarded toward R2, but no reply comes back from the internet. Check R1's NAT configuration: the inside and outside interfaces, the access control list defining which internal addresses may be translated, and the translation table. Likely root cause: NAT or PAT is not configured, or its ACL does not include 192.168.10.0/24. Without translation, private source addresses are sent to the ISP, which cannot route replies back. Fix by configuring PAT overload on R1 for the LAN subnet. Verification: `show ip nat translations` shows entries for internal hosts, and `ping 8.8.8.8` from a PC succeeds. See [[NAT]] and [[PAT]].

12. Diagnosis path: ping success proves the host is reachable and ICMP is allowed, but ping says nothing about a specific TCP service. From a machine on the same LAN, use `Test-NetConnection 192.168.10.50 -Port 3389` on Windows or `nc -vz 192.168.10.50 3389` on Linux to test the port locally. Then repeat from the remote network. On the server, confirm the service is listening with `ss -tulpn` or the Windows equivalent, and inspect the host firewall rules. Two likely causes: a host firewall or network firewall blocking TCP 3389, or the RDP service bound only to a specific interface or configured to allow connections from a restricted set of addresses. A third possibility is that an upstream device performs destination NAT incorrectly. Verification: the port test succeeds from the remote network and the RDP login prompt appears. See [[Ports-and-Port-Numbers]] and [[Common-Network-Service-Misconfigurations]].

---

## References

Internal theory notes in this vault:

- [[ICMP]] and [[Traceroute-and-Packet-Forwarding]] — ping and path discovery.
- [[ARP]] — address resolution and ARP spoofing.
- [[DHCP]] — lease assignment and the DORA exchange.
- [[Default-Gateway]], [[Routing-Tables]], [[Default-Routes]], [[Static-Routing]] — path selection and missing routes.
- [[NAT]], [[PAT]] — translation of private addresses.
- [[DNS]], [[DNS-Services]] — name resolution.
- [[Subnet-Masks]], [[Network-Address-and-Broadcast-Address]], [[VLAN-Fundamentals]], [[Full-Duplex-Half-Duplex-and-Simplex]], [[Physical-Layer]], [[Ports-and-Port-Numbers]] — causes used across the scenarios.

Primary sources:

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [Cisco: Troubleshooting Network Connectivity](https://www.cisco.com/c/en/us/support/docs/network-management/connectivity-troubleshooting/20043-troubleshooting.html)
- [Linux `ip` manual page](https://man7.org/linux/man-pages/man8/ip.8.html)
