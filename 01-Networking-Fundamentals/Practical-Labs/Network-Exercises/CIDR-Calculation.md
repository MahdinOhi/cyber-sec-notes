---
title: CIDR Calculation — Exercises
aliases:
  - CIDR Practice Problems
  - CIDR Calculation Exercises
  - Classless Inter-Domain Routing Practice
tags:
  - networking
  - exercises
  - cidr
  - ipv4
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# CIDR Calculation — Exercises

> [!info]+ Key idea
>
> CIDR (Classless Inter-Domain Routing, the modern way of writing networks and masks) replaces dotted masks with a prefix length: the number of leading 1 bits in the mask. Every calculation comes from writing those bits out and counting what remains. Review [[CIDR-Notation]], [[Subnet-Masks]], and [[IPv4-Address-Classes]] before starting.

## Instructions

Show your working for every question before opening the Solutions section. The answers are kept in a separate section at the end.

1. Write masks as 32 bits divided into four octets. Count the 1 bits to get the prefix; count the 0 bits to get the host bits.
2. Use powers of two for sizes: total addresses = 2 to the power of the host bits, and usable hosts = total minus 2 for ordinary subnets.
3. For route aggregation (combining several networks into one shorter prefix), write the changing octets in binary and count how many leading bits the networks share.
4. Work through Foundation, then Intermediate, then Challenge. Do not check your answers until a whole group is complete.
5. Verify each aggregation by expanding your answer back into a range and confirming that it contains every original network and nothing extra that you did not intend.

> [!note]+ Why classless matters
>
> Before CIDR, networks were locked into class A, B, and C sizes. CIDR lets an organisation request exactly the block it needs, and lets ISPs combine many small blocks into one shorter route. See [[IPv4-Address-Classes]] and [[CIDR-Notation]].

---

## Questions

### Foundation

1. Convert these prefixes to dotted-decimal masks, showing the binary in all four octets: /24, /26, /12, /20, /27.

2. Convert these dotted masks to prefixes, showing the binary: 255.255.0.0, 255.255.255.224, 255.255.255.252, 255.240.0.0.

3. For /24, /26, and /30, state the number of host bits, total addresses, and usable host addresses. Show the power of two for each.

4. How many total addresses are in a /8 and a /16? Express each as a power of two and as a full decimal number.

5. State the block size (number of addresses) for /27, /28, and /29. Give the matching dotted mask for each.

6. Express 255.255.255.128 as a prefix. State the total addresses and usable hosts in that block.

### Intermediate

7. The block 192.168.10.0/24 is assigned to a small office. State the first address, last address, usable host range, and number of usable hosts.

8. A host is configured as 192.168.1.99/27. Find its network address, broadcast address, and usable range. Show the binary AND on the last octet.

9. Combine 192.168.0.0/24 and 192.168.1.0/24 into a single CIDR block. Write the second octets of both networks in binary and count the shared leading bits.

10. Combine the four networks 172.16.0.0/24, 172.16.1.0/24, 172.16.2.0/24, and 172.16.3.0/24 into one CIDR block. Show the binary of the third octet and the resulting prefix.

11. An ISP holds 10.0.0.0/16 and 10.1.0.0/16. Show that these can be written as one /15 block, and state the full address range of that block.

12. What prefix length gives exactly 512 addresses? Show the power of two and the dotted mask.

13. A router has the network 10.20.30.0/24. State its range and usable host count, then write the network that immediately follows it in the same /23 block.

14. A /29 block is used for a small lab. State its mask, total addresses, and usable hosts. Then, for the host 203.0.113.10/29, find the network and broadcast addresses using binary.

15. In your own words, explain the difference between writing a network as 192.168.1.0/24 and saying "a class C network." Why did CIDR replace the class system?

### Challenge

16. Does the block 192.168.0.0/23 contain the address 192.168.1.200? Prove it with binary on the third octet and state the block's full range.

17. You are given 200.1.1.0/24 and must split it into blocks of exactly 32 addresses each. State the prefix, the dotted mask, and the number of blocks. List the first two blocks.

18. Summarise these four networks into the smallest single CIDR block: 10.1.4.0/24, 10.1.5.0/24, 10.1.6.0/24, 10.1.7.0/24. Show the binary of the third octet and verify by expanding the range.

19. The default route is written 0.0.0.0/0. Explain what the prefix means, how many addresses it covers, and why a router uses it.

20. Explain the special cases /31 and /32. How many addresses does each contain, and where are they used? Mention the relevant RFC for /31.

---

---

## Solutions

### Foundation — worked answers

1. Method: write 1 bits from the left until the prefix length is reached, then fill the rest with 0 bits, then convert each octet to decimal.

   | Prefix | Binary mask | Dotted mask |
   |---|---|---|
   | /24 | `11111111.11111111.11111111.00000000` | 255.255.255.0 |
   | /26 | `11111111.11111111.11111111.11000000` | 255.255.255.192 (128+64) |
   | /12 | `11111111.11110000.00000000.00000000` | 255.240.0.0 (128+64+32+16) |
   | /20 | `11111111.11111111.11110000.00000000` | 255.255.240.0 |
   | /27 | `11111111.11111111.11111111.11100000` | 255.255.255.224 (128+64+32) |

2. Method: count the leading 1 bits in each octet and add them.

   | Dotted mask | Binary | Prefix |
   |---|---|---|
   | 255.255.0.0 | `11111111.11111111.00000000.00000000` | 8 + 8 = /16 |
   | 255.255.255.224 | `11111111.11111111.11111111.11100000` | 8 + 8 + 8 + 3 = /27 |
   | 255.255.255.252 | `11111111.11111111.11111111.11111100` | 8 + 8 + 8 + 6 = /30 |
   | 255.240.0.0 | `11111111.11110000.00000000.00000000` | 8 + 4 = /12 |

3. Host bits = 32 - prefix.

   | Prefix | Host bits | Total addresses | Usable hosts |
   |---|---|---|---|
   | /24 | 8 | 2^8 = 256 | 256 - 2 = 254 |
   | /26 | 6 | 2^6 = 64 | 64 - 2 = 62 |
   | /30 | 2 | 2^2 = 4 | 4 - 2 = 2 |

4. /8 has 32 - 8 = 24 host bits, so 2^24 = 16,777,216 addresses. /16 has 16 host bits, so 2^16 = 65,536 addresses. These are the historic class A and class B default sizes. See [[IPv4-Address-Classes]].

5. Block size is 2 to the power of the host bits, which also equals 256 minus the last-octet mask value.

   | Prefix | Host bits | Mask | Block size |
   |---|---|---|---|
   | /27 | 5 | 255.255.255.224 | 2^5 = 32 (256 - 224 = 32) |
   | /28 | 4 | 255.255.255.240 | 2^4 = 16 (256 - 240 = 16) |
   | /29 | 3 | 255.255.255.248 | 2^3 = 8 (256 - 248 = 8) |

6. 128 is `10000000`, one leading 1 bit in the last octet, so the prefix is 24 + 1 = /25. Host bits = 7, total addresses = 2^7 = 128, usable hosts = 126.

### Intermediate — worked answers

7. First address (network) = 192.168.10.0. Last address (broadcast) = 192.168.10.255. Usable hosts = 192.168.10.1 through 192.168.10.254, which is 254 addresses. Verification: 2^8 - 2 = 254.

8. The /27 last-octet mask is 224 = `11100000`, block size 32.

   ```text
   99  = 01100011
   224 = 11100000
   AND = 01100000 = 96  -> network 192.168.1.96
   Set 5 host bits to 1: 011 11111 = 01111111 = 127 -> broadcast 192.168.1.127
   ```

   Usable hosts: 192.168.1.97 through 192.168.1.126 (30 hosts). Verification: 96 is a multiple of 32, and the broadcast .127 is one less than the next network .128.

9. Second octets: 0 = `00000000` and 1 = `00000001`. They share their first 7 bits (all `0000000`) and differ in the last bit. So the common prefix is 8 bits from the first octet plus 7 from the second = /15. Combined block: 192.168.0.0/15, covering 192.168.0.0 through 192.169.255.255. Verification: the /15 has 17 host bits and contains exactly two /24-sized groups worth of second-octet values 0 and 1 at the top of the block. More precisely, a /15 spans two values in the second octet, so it holds both original /24s plus other smaller blocks in between; it is the smallest single block that contains both. See [[CIDR-Notation]].

   > [!note]+ Aggregation can include extra space
   >
   > A summary route is the smallest power-of-two block that contains all the original networks. It may also contain addresses that were not originally allocated. That is acceptable for routing as long as those addresses are either unused or routed consistently.

10. Third octets: 0 = `00000000`, 1 = `00000001`, 2 = `00000010`, 3 = `00000011`. They share the first 6 bits (`000000`) and differ in the last two. Common prefix = 8 + 8 + 6 = /22. Combined block: 172.16.0.0/22. Verification: a /22 has 10 host bits, 2^10 = 1024 addresses, which equals four /24 blocks of 256. Its range is 172.16.0.0 through 172.16.3.255, exactly the four originals.

11. Second octets: 0 = `00000000` and 1 = `00000001`. They share 7 leading bits, so the prefix is 8 + 7 = /15. Combined block: 10.0.0.0/15, range 10.0.0.0 through 10.1.255.255. Verification: 2^17 = 131,072 addresses, which is exactly two /16 blocks (2 x 65,536).

12. 512 = 2^9, so 9 host bits are needed and the prefix is 32 - 9 = /23. Dotted mask: `11111111.11111111.11111110.00000000` = 255.255.254.0. Verification: 256 - 254 = 2 values in the third octet, and 2 x 256 = 512.

13. Range: 10.20.30.0 through 10.20.30.255, with 254 usable hosts. In the same /23 block (which spans third octets 30 and 31), the network that follows is 10.20.31.0/24. Verification: a /23 mask of 255.255.254.0 has block size 2 in the third octet, so 30 is the even (network) value.

14. A /29 mask is `11111111.11111111.11111111.11111000` = 255.255.255.248. Host bits = 3, total addresses = 8, usable hosts = 6.

    ```text
    10  = 00001010
    248 = 11111000
    AND = 00001000 = 8  -> network 203.0.113.8
    Set 3 host bits to 1: 00001 111 = 00001111 = 15 -> broadcast 203.0.113.15
    ```

    Usable hosts: 203.0.113.9 through 203.0.113.14. Verification: 8 is a multiple of 8 and 15 is one less than 16.

15. "Class C" is a historical label from the original classful system: any address whose first octet is 192 to 223, with a fixed /24 mask. Writing 192.168.1.0/24 states the exact prefix explicitly and carries no assumption about the first octet. CIDR replaced classes because fixed sizes wasted address space: a company needing 300 addresses had to take a whole class B (65,536 addresses) if a class C (256) was too small. CIDR allows any prefix length, so a /23 can supply exactly 512 addresses. See [[IPv4-Address-Classes]] and [[CIDR-Notation]].

### Challenge — worked answers

16. The /23 mask is 255.255.254.0, so the third-octet mask is 254 = `11111110`.

    ```text
    Network third octet 0 = 00000000
    Mask                   11111110
    AND                    00000000 = 0

    Address third octet 1 = 00000001
    Mask                   11111110
    AND                    00000000 = 0
    ```

    Both the network's third octet and 1.200's third octet AND to 0, so both belong to 192.168.0.0/23. The block range is 192.168.0.0 through 192.168.1.255, so 192.168.1.200 is inside it. Verification: the block size in the third octet is 256 - 254 = 2, giving third octets 0 and 1.

17. 32 addresses = 2^5, so 5 host bits and prefix 32 - 5 = /27. Dotted mask 255.255.255.224. Number of blocks = 256 / 32 = 8. First two blocks: 200.1.1.0/27 (network .0, broadcast .31, hosts .1-.30) and 200.1.1.32/27 (network .32, broadcast .63, hosts .33-.62). Verification: 8 x 32 = 256 addresses in the original /24.

18. Third octets in binary: 4 = `00000100`, 5 = `00000101`, 6 = `00000110`, 7 = `00000111`. All four share the leading 6 bits `000001` and differ only in the final two bits. Common prefix = 8 + 8 + 6 = /22. Smallest summary block: 10.1.4.0/22. Expanded range: 10.1.4.0 through 10.1.7.255 (third octets 4, 5, 6 and 7), which contains all four original /24 networks exactly and no others. Verification: 2^10 = 1024 addresses = 4 x 256.

19. A /0 mask has zero 1 bits and 32 host bits, so it covers 2^32 = 4,294,967,296 addresses, which is the entire IPv4 address space. Every destination matches it. A router uses 0.0.0.0/0 as the default route (gateway of last resort): if no more specific entry matches a packet, the router sends it along this route toward an upstream provider. See [[Default-Routes]] and [[Routing-Tables]].

20. /31 has 1 host bit and 2 addresses; /32 has 0 host bits and 1 address. Traditionally neither had usable hosts because the network and broadcast addresses were subtracted. RFC 3021 defines an exception allowing both addresses of a /31 to be used on a point-to-point link between two routers, which saves address space compared with a /30. A /32 is a single host route, used for loopback interfaces (for example 192.168.1.1/32 on a router) and for advertising one specific address. Verification: 2^1 = 2 and 2^0 = 1. See [[Routing-Tables]].

---

## References

Internal theory notes in this vault:

- [[CIDR-Notation]] — prefix lengths, masks, and route aggregation.
- [[Subnet-Masks]] — how a dotted mask maps to bits.
- [[Subnetting-Fundamentals]] — the block-size and host-count calculations reused here.
- [[IPv4-Address-Classes]] — why the class system was replaced.
- [[Default-Routes]] and [[Routing-Tables]] — 0.0.0.0/0 and /32 host routes.

Primary sources:

- [RFC 4632: Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950)
- [RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021)
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
