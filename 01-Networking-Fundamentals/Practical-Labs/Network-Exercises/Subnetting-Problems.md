---
title: Subnetting Problems — Exercises
aliases:
  - Subnetting Practice Problems
  - Subnetting Exercises
  - Subnet Calculation Practice
tags:
  - networking
  - exercises
  - subnetting
  - ipv4
  - practice
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Subnetting Problems — Exercises

> [!info]+ Key idea
>
> Subnetting is binary arithmetic, not memorisation. Every answer comes from three steps: write the relevant octet in binary, combine it with the mask, then count the host bits. Review [[IPv4-Addressing]], [[Subnet-Masks]], [[Subnetting-Fundamentals]], and [[Network-Address-and-Broadcast-Address]] before starting.

## Instructions

Write your working out for every question before reading the Solutions section. The solutions are deliberately placed at the end so you can test yourself properly.

1. Keep a scratch page for binary conversions. Write all 8 bits, including leading zeros.
2. Use the standard rules unless a question says otherwise: the network address has all host bits set to 0, the broadcast address has all host bits set to 1, and the first and last addresses in a range are not usable by hosts.
3. For "find the network" questions, show the bitwise AND of the IP octet and the mask octet. A bitwise AND writes a 1 only where both input bits are 1.
4. For "how many hosts" questions, show the formula 2 to the power of the number of host bits, minus 2.
5. Attempt Foundation, then Intermediate, then Challenge. Check answers only after finishing a whole group.
6. Verify each answer by confirming that the broadcast address is one less than the next network address, or that the network address is a multiple of the block size.

> [!tip]+ The three questions to ask every time
>
> How many bits are borrowed (prefix length), how many bits remain for hosts, and what is the block size in the octet that changed? If you can answer those three, every other value follows. See [[Subnetting-Fundamentals]].

---

## Questions

### Foundation

1. Convert each decimal octet to 8-bit binary: 192, 168, 10, 224, 240, 252.

2. Convert each 8-bit binary value to decimal: `11000000`, `10101000`, `11100000`, `11111100`, `10000010`.

3. Write the mask 255.255.255.192 in binary across all four octets and state its prefix length.

4. For a /26 network, state the number of host bits, the total number of addresses, and the number of usable host addresses. Show the powers of two you used.

5. Split 192.168.1.0/24 into four equal subnets. For each subnet give the network address, broadcast address, and usable host range.

6. For the host 192.168.1.130/26, find the network address, broadcast address, and usable host range. Show the AND operation on the last octet.

7. A mask of 255.255.255.240 is used on a /24 network. State the block size, the number of subnets created, and the number of usable hosts per subnet.

### Intermediate

8. For the host 192.168.5.77/27, find the network address, broadcast address, and usable host range. Show the binary AND.

9. For the host 172.16.130.5/20, find the network address, broadcast address, and usable host range.

10. For the host 192.168.100.200/28, find the network address, broadcast address, and usable host range.

11. Subnet 10.0.0.0/8 into 16 equal subnets. Give the number of borrowed bits, the new prefix, the dotted mask, the first three subnet network addresses, and the usable hosts per subnet.

12. You need at least 50 subnets from 172.16.0.0/16. How many bits must you borrow? Give the new prefix, dotted mask, block size in the third octet, and usable hosts per subnet.

13. From 192.168.10.0/24 you need subnets with at least 30 usable hosts each. Find the smallest prefix that works, the dotted mask, the number of subnets created, and the ranges of the first two subnets.

14. Split 192.168.1.0/24 into two equal halves. Give the prefix, mask, and the network, broadcast, and usable ranges of both halves.

15. For 192.168.1.17/30, give the network address, broadcast address, usable addresses, and explain where a /30 is normally used.

### Challenge

16. A device is configured with 203.0.113.64/26. Is 203.0.113.64 a usable host address? Explain using binary, and give the network, broadcast, and usable range.

17. You must create at least 6 subnets from 192.168.0.0/24, each with at least 25 usable hosts. Determine a prefix length that satisfies both requirements and prove it works.

18. Use variable-length subnet masking (VLSM, the practice of using different prefix lengths for different subnets) on 200.1.1.0/24. Allocate, in order: one subnet with at least 100 hosts, one with at least 50, and one with at least 20. Give each subnet's prefix, network, broadcast, and usable range, and state what address space remains.

---

---

## Solutions

### Foundation — worked answers

1. Method: add the power of two for each 1 bit, working left to right from 128 down to 1.

   | Decimal | Binary | Check |
   |---|---|---|
   | 192 | `11000000` | 128 + 64 = 192 |
   | 168 | `10101000` | 128 + 32 + 8 = 168 |
   | 10 | `00001010` | 8 + 2 = 10 |
   | 224 | `11100000` | 128 + 64 + 32 = 224 |
   | 240 | `11110000` | 128 + 64 + 32 + 16 = 240 |
   | 252 | `11111100` | 128 + 64 + 32 + 16 + 8 + 4 = 252 |

   The two masks 240 and 252 are easy to confuse. Always re-add the place values to check your binary before using it in a subnet calculation.

2. Method: for each 1 bit, add its place value (128, 64, 32, 16, 8, 4, 2, 1).

   | Binary | Decimal | Working |
   |---|---|---|
   | `11000000` | 192 | 128 + 64 |
   | `10101000` | 168 | 128 + 32 + 8 |
   | `11100000` | 224 | 128 + 64 + 32 |
   | `11111100` | 252 | 128 + 64 + 32 + 16 + 8 + 4 |
   | `10000010` | 130 | 128 + 2 |

3. The first three octets are all ones. The last octet 192 is `11000000`.

   ```text
   255.255.255.192
   11111111.11111111.11111111.11000000
   ```

   Count the leading 1 bits: 8 + 8 + 8 + 2 = 26, so this is a /26 mask.

4. A /32 address has 32 bits. Host bits = 32 - 26 = 6. Total addresses = 2^6 = 64. Usable hosts = 64 - 2 = 62. The two lost addresses are the network address (all host bits 0) and the broadcast address (all host bits 1).

5. Starting from /24, borrowing 2 bits gives 2^2 = 4 subnets and a /26 prefix. The last octet mask is `11000000` = 192, so the block size is 256 - 192 = 64. Networks therefore step by 64.

   | Subnet | Network | Broadcast | Usable hosts |
   |---|---|---|---|
   | 1 | 192.168.1.0/26 | 192.168.1.63 | 192.168.1.1 - 192.168.1.62 |
   | 2 | 192.168.1.64/26 | 192.168.1.127 | 192.168.1.65 - 192.168.1.126 |
   | 3 | 192.168.1.128/26 | 192.168.1.191 | 192.168.1.129 - 192.168.1.190 |
   | 4 | 192.168.1.192/26 | 192.168.1.255 | 192.168.1.193 - 192.168.1.254 |

   Verification: each broadcast is one less than the next network (63 then 64, 127 then 128, and so on), and the final broadcast is .255. Each subnet has 2^6 - 2 = 62 hosts.

6. The /26 mask is `11111111.11111111.11111111.11000000`, so only the last octet changes.

   ```text
   IP last octet   130 = 10000010
   Mask last octet 192 = 11000000
   AND                   10000000 = 128  -> network 192.168.1.128
   Host bits are the last 6 bits, so set them all to 1:
   Network with host bits set: 10 111111 = 10111111 = 191 -> broadcast 192.168.1.191
   ```

   Usable hosts are 192.168.1.129 through 192.168.1.190. Verification: 128 + 64 = 192 is the next network, so .191 is correctly the broadcast, and usable count is 190 - 129 + 1 = 62.

7. 240 is `11110000`. Borrowed bits = 4 in the last octet, so the prefix is /28. Block size = 256 - 240 = 16. Subnets created = 2^4 = 16. Host bits = 4, so usable hosts = 2^4 - 2 = 14.

### Intermediate — worked answers

8. The /27 last-octet mask is `11100000` = 224, block size 256 - 224 = 32.

   ```text
   77  = 01001101
   224 = 11100000
   AND = 01000000 = 64  -> network 192.168.5.64
   Set the 5 host bits to 1: 010 11111 = 01011111 = 95 -> broadcast 192.168.5.95
   ```

   Usable hosts: 192.168.5.65 through 192.168.5.94, which is 94 - 65 + 1 = 30 hosts, matching 2^5 - 2 = 30. Verification: 64 is a multiple of 32.

9. The /20 mask is 255.255.240.0. The changing octet is the third: 240 = `11110000`, block size 16.

   ```text
   Third octet 130 = 10000010
   Mask        240 = 11110000
   AND             10000000 = 128 -> network 172.16.128.0
   Set 12 host bits (last 4 of octet 3 and all of octet 4) to 1:
   Third octet: 1000 1111 = 10001111 = 143, fourth octet 255
   -> broadcast 172.16.143.255
   ```

   Usable hosts: 172.16.128.1 through 172.16.143.254. Count = 2^12 - 2 = 4094. Verification: 128 + 16 = 144, so the broadcast octet 143 is one less than the next network.

10. The /28 last-octet mask is `11110000` = 240, block size 16.

    ```text
    200 = 11001000
    240 = 11110000
    AND = 11000000 = 192 -> network 192.168.100.192
    Set 4 host bits to 1: 1100 1111 = 11001111 = 207 -> broadcast 192.168.100.207
    ```

    Usable hosts: 192.168.100.193 through 192.168.100.206, which is 14 hosts. Verification: 192 is a multiple of 16.

11. Starting at /8, to make 16 subnets borrow 4 bits because 2^4 = 16. New prefix = 8 + 4 = /12. The second octet mask is `11110000` = 240, so the dotted mask is 255.240.0.0 and the block size in the second octet is 16. First three subnets: 10.0.0.0/12, 10.16.0.0/12, 10.32.0.0/12. Host bits = 32 - 12 = 20, so usable hosts = 2^20 - 2 = 1,048,576 - 2 = 1,048,574. Verification: the twelve 1 bits are 8 + 4, and each second-octet network is a multiple of 16.

12. Borrow bits until 2^n is at least 50. 2^5 = 32 is too few; 2^6 = 64 is enough. Borrow 6 bits. New prefix = 16 + 6 = /22. The third octet mask is `11111100` = 252, so the dotted mask is 255.255.252.0 and the block size in the third octet is 256 - 252 = 4. Subnets step 172.16.0.0, 172.16.4.0, 172.16.8.0 and so on. Host bits = 32 - 22 = 10, so usable hosts = 2^10 - 2 = 1024 - 2 = 1022. Verification: 64 subnets of 4 in the third octet gives 64 x 4 = 256, covering the whole third octet.

13. Work from the host requirement. 2^4 - 2 = 14 is too few; 2^5 - 2 = 30 is exactly enough. So 5 host bits are needed and the prefix is 32 - 5 = /27. Dotted mask: `11100000` = 224, so 255.255.255.224. Borrowed bits = 27 - 24 = 3, giving 2^3 = 8 subnets. Block size = 32. First subnet: 192.168.10.0/27, broadcast .31, hosts .1-.30. Second subnet: 192.168.10.32/27, broadcast .63, hosts .33-.62. Verification: 8 subnets x 32 addresses = 256.

14. Borrow 1 bit from /24 to get /25. The last-octet mask is `10000000` = 128, block size 128, 2 subnets, each with 2^7 - 2 = 126 hosts. First half: network 192.168.1.0/25, broadcast .127, hosts .1-.126. Second half: network 192.168.1.128/25, broadcast .255, hosts .129-.254. Verification: 128 + 128 = 256.

15. The /30 last-octet mask is `11111100` = 252, block size 4. 17 in binary is `00010001`; AND with `11111100` gives `00010000` = 16, so the network is 192.168.1.16/30. Setting the 2 host bits to 1 gives `00010011` = 19, so the broadcast is .19. Usable addresses are .17 and .18, exactly 2^2 - 2 = 2. A /30 is the traditional choice for a point-to-point link between two routers, where only two addresses are needed. See [[Default-Routes]] and [[Routing-Fundamentals]].

### Challenge — worked answers

16. Method: check whether the address is a multiple of the block size. /26 has block size 64, and 64 divided by 64 is a whole number, so 203.0.113.64 is a network boundary, not a host.

    ```text
    64  = 01000000
    192 = 11000000
    AND = 01000000 = 64 -> network 203.0.113.64
    Set 6 host bits to 1: 01 111111 = 01111111 = 127 -> broadcast 203.0.113.127
    ```

    So the address is the network address of 203.0.113.64/26 and is not assignable to a device. Usable hosts are 203.0.113.65 through 203.0.113.126. Verification: the broadcast .127 is one less than the next network .128.

17. Method: test the two requirements separately.

    - Subnet count: need at least 6, so 2^n >= 6 gives n = 3 borrowed bits and a /27. (n = 2 gives only 4.)
    - Host count: /27 leaves 5 host bits, so 2^5 - 2 = 30 usable hosts, which is at least 25.

    Both conditions are satisfied by /27 with room to spare. A shorter prefix such as /26 would give only 4 subnets (too few), and a longer prefix such as /28 gives only 14 hosts (too few). Therefore /27, mask 255.255.255.224, is the answer: 8 subnets of 30 hosts each. Verification: 8 x 32 = 256 addresses in the /24.

18. Method: allocate largest first so that smaller subnets fit into the leftover space.

    - Requirement 1 (at least 100 hosts): 2^6 - 2 = 62 is too few; 2^7 - 2 = 126 works. Use 7 host bits, prefix /25, mask 255.255.255.128. Assign 200.1.1.0/25: network .0, broadcast .127, hosts .1-.126.
    - Requirement 2 (at least 50 hosts): 2^5 - 2 = 30 is too few; 2^6 - 2 = 62 works. Use /26, mask 255.255.255.192. Assign the next free block at .128: network 200.1.1.128/26, broadcast .191, hosts .129-.190.
    - Requirement 3 (at least 20 hosts): 2^4 - 2 = 14 is too few; 2^5 - 2 = 30 works. Use /27, mask 255.255.255.224. Assign the next free block at .192: network 200.1.1.192/27, broadcast .223, hosts .193-.222.
    - Remaining space: 200.1.1.224/27, network .224, broadcast .255, hosts .225-.254. It could be split further later.

    Verification: block sizes 128 + 64 + 32 + 32 = 256, which exactly fills the /24. See [[VLSM]].

---

## References

Internal theory notes in this vault:

- [[Subnetting-Fundamentals]] — borrowing bits, block sizes, and worked subnetting.
- [[Subnet-Masks]] — how dotted masks and prefixes relate.
- [[IPv4-Addressing]] — binary representation of IPv4 addresses.
- [[Network-Address-and-Broadcast-Address]] — why the first and last addresses are not usable.
- [[CIDR-Notation]] and [[VLSM]] — prefix notation and mixed-size subnets.

Primary sources:

- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950)
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — the definition of the IPv4 address format.
