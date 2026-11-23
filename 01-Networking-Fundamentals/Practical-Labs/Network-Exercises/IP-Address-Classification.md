---
title: IP Address Classification — Exercises
aliases:
  - IP Address Classification Exercises
  - IPv4 Address Class Practice
  - Public and Private IP Practice
tags:
  - networking
  - exercises
  - ipv4
  - addressing
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IP Address Classification — Exercises

> [!info]+ Key idea
>
> These exercises test two different skills: recognising the historical IPv4 address classes, and deciding whether an address is public, private, or reserved for a special purpose. The class system is obsolete in modern networks, but you still need to recognise it in older documentation. Review [[IPv4-Address-Classes]], [[Public-and-Private-IP-Addresses]], and [[CIDR-Notation]] first.

## Instructions

Answer every question before reading the Solutions section, which is kept at the end of the note.

1. For class questions, look at the first octet and write its binary form. The leading bits determine the class.
2. For public/private questions, check the RFC 1918 ranges first, then the special-purpose ranges, then treat anything else as public.
3. Give the reason for each answer. "It is private" is not enough; say which range it falls in.
4. Complete Foundation, then Intermediate, then Challenge before checking any answers.
5. When reviewing, notice how often an address's class and its public/private status are unrelated. A 172.x address is a class B address whether it is private or public.

> [!warning]+ Classes are history, CIDR is current
>
> The class A/B/C/D/E scheme was replaced by CIDR in the 1990s. Recognise classes for exams and old documents, but use prefix lengths such as /24 when describing real networks today. See [[IPv4-Address-Classes]].

---

## Questions

### Foundation

1. For each first-octet value, state the class and the default mask: 10, 130, 200, 225, 245.

2. Classify each address by class and give its default mask: 10.1.2.3, 130.1.2.3, 200.1.2.3, 225.1.2.3, 250.1.2.3.

3. List the three private IPv4 ranges from RFC 1918, with their CIDR prefixes and default masks.

4. What is the special meaning of 127.0.0.1? What range is reserved for this purpose?

5. What is 169.254.0.0/16 used for, and what is the common name for an address in that range?

### Intermediate

6. For each address, state public, private, or special-purpose, and name the rule you applied: 8.8.8.8, 10.0.0.1, 172.20.5.5, 172.32.0.1, 192.168.1.1, 169.254.10.5, 127.0.0.1, 100.64.0.1, 203.0.113.5, 224.0.0.5.

7. Write the leading bit pattern for each class A through E in binary (for example, class A begins with 0). Then state the numeric first-octet range that each pattern produces.

8. A home router gives a device 192.168.1.10 with a default gateway of 192.168.1.1. The device can reach the internet. Explain how a private address can reach a public network, and name the technology involved.

9. Why can the 127.0.0.0/8 range never be used as ordinary host addresses on a physical network?

10. For the classful block 10.0.0.0/8, give its network address, broadcast address, and the number of usable addresses.

### Challenge

11. Show with binary arithmetic why the private range 172.16.0.0/12 stops at 172.31.255.255 and does not include 172.32.0.1.

12. An organisation needs about 1000 public addresses. Explain why requesting a whole class B block would waste addresses, and suggest a CIDR block that fits. Show the address count of your block.

13. A device reports its IPv4 address as 0.0.0.0. Explain what this value means and why it cannot be a normal host address. Do the same for 255.255.255.255.

14. Explain why class D and class E addresses are never assigned to ordinary hosts, and give one real use of a class D address.

---

---

## Solutions

### Foundation — worked answers

1. Method: convert the first octet to binary and look at the leading bits.

   | First octet | Binary | Leading bits | Class | Default mask |
   |---|---|---|---|---|
   | 10 | `00001010` | 0 | A | 255.0.0.0 (/8) |
   | 130 | `10000010` | 10 | B | 255.255.0.0 (/16) |
   | 200 | `11001000` | 110 | C | 255.255.255.0 (/24) |
   | 225 | `11100001` | 1110 | D | none (multicast) |
   | 245 | `11110101` | 1111 | E | none (reserved) |

2. The class depends only on the first octet, so the answers match question 1 for the same first-octet values:
   - 10.1.2.3: class A, default mask 255.0.0.0.
   - 130.1.2.3: class B, default mask 255.255.0.0.
   - 200.1.2.3: class C, default mask 255.255.255.0.
   - 225.1.2.3: class D, multicast, no host mask.
   - 250.1.2.3: class E, reserved for experimental use, no host mask.
   Note that a classful default mask is not necessarily the mask actually configured. A modern network might use 10.1.2.3/24. See [[Subnet-Masks]].

3. RFC 1918 private ranges:
   - 10.0.0.0/8, mask 255.0.0.0 (addresses 10.0.0.0 through 10.255.255.255).
   - 172.16.0.0/12, mask 255.240.0.0 (addresses 172.16.0.0 through 172.31.255.255).
   - 192.168.0.0/16, mask 255.255.0.0 (addresses 192.168.0.0 through 192.168.255.255).
   These addresses are not routable on the public internet and can be reused in every private network.

4. 127.0.0.1 is the loopback address. Traffic sent to it never leaves the machine; the operating system loops it back to the local TCP/IP stack. It is used to test whether a service is listening locally. The whole 127.0.0.0/8 range is reserved for loopback; 127.0.0.1 is simply the most commonly used address in it.

5. 169.254.0.0/16 is the IPv4 link-local range. A device uses an address in this range when it cannot obtain one from DHCP. The feature is commonly called APIPA (Automatic Private IP Addressing). It lets devices on one local link talk to each other, but it does not provide internet access and there is no default gateway. See [[DHCP]] and [[Public-and-Private-IP-Addresses]].

### Intermediate — worked answers

6. Method: check RFC 1918, then special-purpose ranges, then public.
   - 8.8.8.8: public. It is not in any private or reserved range; it is one of Google's public DNS servers.
   - 10.0.0.1: private, inside 10.0.0.0/8.
   - 172.20.5.5: private, inside 172.16.0.0/12 (second octet 20 is between 16 and 31).
   - 172.32.0.1: public. Second octet 32 is just outside the /12 private range, though it is still a class B address.
   - 192.168.1.1: private, inside 192.168.0.0/16.
   - 169.254.10.5: special-purpose link-local (APIPA), not private RFC 1918 and not public.
   - 127.0.0.1: special-purpose loopback.
   - 100.64.0.1: special-purpose, carrier-grade NAT (CGNAT) space defined in RFC 6598, used by ISPs between customer routers and the public internet.
   - 203.0.113.5: special-purpose documentation address from TEST-NET-3 (RFC 5737), reserved for examples and never routed publicly.
   - 224.0.0.5: special-purpose multicast, the "all OSPF routers" multicast group.

7. Class A: first bit 0, giving first octets 0 to 127 (0 and 127 are reserved, so usable host networks are 1 to 126). Class B: first two bits 10, giving 128 to 191. Class C: first three bits 110, giving 192 to 223. Class D: first four bits 1110, giving 224 to 239. Class E: first four bits 1111, giving 240 to 255. See [[IPv4-Address-Classes]].

8. The home router performs NAT (Network Address Translation), specifically PAT (Port Address Translation, also called NAT overload). It replaces the private source address and port with its own public address and a unique port, keeps a translation table, and reverses the change for returning traffic. Thousands of private devices can share one public address. See [[NAT]] and [[PAT]].

9. By definition, any packet with a destination in 127.0.0.0/8 is delivered back to the local machine before it reaches a network interface. No router will forward it and no other host will ever receive it, so the range is useless for communication between machines. Using it as a host address on a LAN would simply mean the machine talks to itself.

10. Network address 10.0.0.0, broadcast address 10.255.255.255. With /8 there are 24 host bits, so 2^24 = 16,777,216 total addresses and 16,777,214 usable ones. Verification: 2^24 = 16,777,216.

### Challenge — worked answers

11. The /12 mask is 255.240.0.0, so the second octet mask is 240 = `11110000`. Only the first 4 bits of the second octet matter.

    ```text
    Second octet 16 = 00010000
    Mask         240 = 11110000
    AND              00010000 = 16 -> inside the block

    Second octet 31 = 00011111
    Mask         240 = 11110000
    AND              00010000 = 16 -> inside the block

    Second octet 32 = 00100000
    Mask         240 = 11110000
    AND              00100000 = 32 -> different network, outside the block
    ```

    So 172.16.0.0/12 covers second octets 16 through 31, and 172.32.0.1 lies in the next /12 block (172.32.0.0/12). Verification: 2^(32-12) = 2^20 = 1,048,576 addresses. Dividing by 2^8 addresses per /24 gives 2^12 = 4096 /24-sized blocks, which is 16 second-octet values multiplied by 256 third-octet values.

12. A class B default block (/16) holds 2^16 = 65,536 addresses. Taking one for an organisation needing about 1000 wastes more than 98 percent of it. A /22 has 32 - 22 = 10 host bits, so 2^10 = 1024 addresses, of which 1022 are usable. That is the smallest power-of-two block that comfortably fits 1000 hosts. This flexibility is exactly why CIDR replaced classes. See [[CIDR-Notation]].

13. 0.0.0.0 means "no address" or "this network" depending on context. A host that has not yet received a DHCP address may show 0.0.0.0; it is not a valid destination for normal traffic, and in a routing table 0.0.0.0/0 is the default route. 255.255.255.255 is the limited broadcast address. It is sent to every host on the local broadcast domain and is never forwarded by routers. Neither can be assigned to a single host interface because they carry special meaning. See [[Default-Routes]].

14. Class D (224.0.0.0/4) is reserved for multicast, where one packet is delivered to a group of interested receivers. Multicast addresses identify groups, not individual interfaces, so they cannot be a host's source address. Class E (240.0.0.0/4) is reserved for experimental and future use and is not allocated for general use. A real class D address is 224.0.0.5, the all-OSPF-routers multicast group; routers running OSPF listen on it. See [[Unicast-Broadcast-Multicast-and-Anycast]] and [[OSPF]].

---

## References

Internal theory notes in this vault:

- [[IPv4-Address-Classes]] — the historical class A to E system.
- [[Public-and-Private-IP-Addresses]] — RFC 1918 ranges and special-purpose addresses.
- [[CIDR-Notation]] — why prefix lengths replaced classes.
- [[NAT]] and [[PAT]] — how private addresses reach the internet.
- [[Default-Routes]], [[DHCP]], [[OSPF]], [[Unicast-Broadcast-Multicast-and-Anycast]] — concepts used in the answers.

Primary sources:

- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)
- [RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space](https://www.rfc-editor.org/rfc/rfc6598)
- [RFC 3927: Dynamic Configuration of IPv4 Link-Local Addresses](https://www.rfc-editor.org/rfc/rfc3927)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
