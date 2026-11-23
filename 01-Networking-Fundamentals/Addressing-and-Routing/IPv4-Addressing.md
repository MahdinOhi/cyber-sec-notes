---
title: IPv4 Addressing
aliases:
  - IPv4 Address
  - IPv4 Fundamentals
  - Dotted Decimal Notation
tags:
  - networking
  - addressing
  - ipv4
  - fundamentals
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv4 Addressing

> [!info]+ Key idea
>
> An IPv4 address is a 32-bit number written as four decimal octets separated by dots. Those 32 bits are split into a network portion and a host portion, and that split is the foundation of subnetting, routing, and almost every network calculation you will do.

## What an IPv4 address is

The Internet Protocol version 4 (IPv4) was specified in RFC 791 in 1981. It identifies a network interface with a 32-bit number. A device that has two interfaces, such as a laptop with both Wi-Fi and Ethernet, has a different IPv4 address on each.

Computers work naturally with binary numbers (base 2, using only the digits 0 and 1), but long strings of 0s and 1s are hard for people to read and remember. IPv4 addresses are therefore written in dotted decimal notation: the 32 bits are divided into four groups of 8 bits, each group is converted to a decimal number, and the four numbers are separated by dots. An example is `192.168.1.10`.

Each 8-bit group is called an octet. Four octets of 8 bits make 32 bits:

```text
Full 32-bit address (binary):
11000000.10101000.00000001.00001010
|   8   |   8    |   8    |   8    |   bits per group

Dotted decimal form:
192      .168      .1       .10
```

The dots are only a writing convention. Inside the computer there are no dots; there is just one 32-bit binary number.

> [!note]+ Byte and octet
>
> In modern computing a byte is 8 bits, so byte and octet mean the same thing here. Networking literature uses the word octet because it is unambiguous: historically, some computers used bytes of other sizes.

## Binary arithmetic from scratch

If binary is new to you, this section teaches everything you need. It is worth slowing down here, because subnetting later is just binary arithmetic done with a mask.

### Place values in one octet

Decimal numbers use powers of 10. The number 345 means 3 hundreds, 4 tens, and 5 ones:

```text
Decimal:  3    4    5
          10²  10¹  10⁰
          100  10   1
Value = 3×100 + 4×10 + 5×1 = 345
```

Binary uses powers of 2, and each position holds either a 0 or a 1. For an 8-bit octet the place values, reading from left to right, are:

| Bit position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Power of 2 | 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

The largest value an octet can hold is 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255, which is `11111111` in binary. The smallest is 0, which is `00000000`. That is why each decimal group in an IPv4 address is always between 0 and 255.

### Converting binary to decimal

To convert a binary octet to decimal, write the place values above the bits and add the values where the bit is 1. Ignore the positions where the bit is 0.

Worked example 1: `11000000`

```text
Bits:    1    1    0    0    0    0    0    0
Values: 128   64   32   16    8    4    2    1
Add:     128 + 64                              = 192
```

Worked example 2: `10101000`

```text
Bits:    1    0    1    0    1    0    0    0
Values: 128   64   32   16    8    4    2    1
Add:     128      + 32      + 8                = 168
```

Worked example 3: `00001010`

```text
Bits:    0    0    0    0    1    0    1    0
Values: 128   64   32   16    8    4    2    1
Add:                         8      + 2       = 10
```

Putting those three together, `11000000.10101000.00000001.00001010` is `192.168.1.10`. You can check the last octet yourself: `00000001` is 1.

### Converting decimal to binary

The subtraction method is the easiest to do by hand. Starting from 128, ask "does this value fit into the number?" If yes, write a 1 and subtract it. If no, write a 0 and move to the next smaller value.

Worked example: convert 168 to binary.

| Step | Value to try | Does it fit in the remainder? | Bit written | Remainder |
|---|---|---|---|---|
| 1 | 128 | Yes: 168 − 128 = 40 | 1 | 40 |
| 2 | 64 | No: 40 < 64 | 0 | 40 |
| 3 | 32 | Yes: 40 − 32 = 8 | 1 | 8 |
| 4 | 16 | No: 8 < 16 | 0 | 8 |
| 5 | 8 | Yes: 8 − 8 = 0 | 1 | 0 |
| 6 | 4 | No | 0 | 0 |
| 7 | 2 | No | 0 | 0 |
| 8 | 1 | No | 0 | 0 |

Reading the bit column from top to bottom gives `10101000`, which matches the earlier example. This is a good way to check your own work: convert a number one way, then convert it back the other way.

A second worked example: 172.

```text
172 - 128 = 44   -> bit 1 is 1
44  <  64        -> bit 2 is 0
44  -  32 = 12   -> bit 3 is 1
12  <  16        -> bit 4 is 0
12  -   8 =  4   -> bit 5 is 1
4   fits exactly:      4 - 4 = 0 -> bit 6 is 1
remaining bits are 0
172 = 10101100
```

So the private address `172.16.0.0` begins with the binary octets `10101100.00010000`.

### A tiny program to check your arithmetic

You should be able to do conversions by hand for exams and troubleshooting, but a short script is useful for verification. This Python example uses the built-in `format` function with the `"08b"` specification, which means "format as binary, at least 8 characters wide, padded with leading zeros."

```python
# Convert each decimal octet to an 8-bit binary string
def octet_to_binary(value):
    return format(value, "08b")

address = [192, 168, 1, 10]
for octet in address:
    print(octet, octet_to_binary(octet))

print(".".join(octet_to_binary(o) for o in address))

# Convert a binary string back to a decimal integer
print(int("11000000", 2))
```

Expected output:

```text
192 11000000
168 10101000
1 00000001
10 00001010
11000000.10101000.00000001.00001010
192
```

The second argument to `int(..., 2)` tells Python that the string is base 2. The script needs no installation beyond a normal Python 3 environment, and it only reads numbers you type, so it is safe to run anywhere.

## How many IPv4 addresses exist

An address has 32 bits, and each bit has two possible values. The total number of distinct combinations is 2 multiplied by itself 32 times:

```text
2^32 = 2^10 × 2^10 × 2^10 × 2^2
     ≈ 1024 × 1024 × 1024 × 4
     = 4,294,967,296 addresses
```

That is about 4.3 billion addresses. It seemed enormous in 1981, but the growth of the internet consumed the globally routable supply, which is why [[Public-and-Private-IP-Addresses]], [[NAT]], and [[IPv6-Addressing]] all exist.

## The network and host portions

A 32-bit address is not one flat number. It is divided into two parts:

- The network portion identifies which logical network the interface belongs to. All devices on the same local network share these leading bits.
- The host portion identifies a particular interface inside that network.

For example, in `192.168.1.10/24`, the `/24` means the first 24 bits are the network portion and the remaining 8 bits are the host portion:

```text
Address: 11000000.10101000.00000001.00001010
Network: 11000000.10101000.00000001  (first 24 bits)
Host:                             00001010  (last 8 bits)
```

Splitting the address this way produces two useful facts. First, every device in the `192.168.1.0/24` network starts with the same 24 bits. Second, only the last 8 bits vary inside that network, so the block contains 2⁸ = 256 possible addresses.

You will notice that the host portion ends in `.0` for the network's identifier and `.255` for its broadcast address. Those two values are reserved and are not assigned to normal devices, leaving 254 usable addresses. The calculation is explained carefully in [[Network-Address-and-Broadcast-Address]].

> [!warning]+ Do not add leading zeros to octets
>
> Writing an address as `192.168.001.010` looks harmless, but older software interpreted a leading zero as octal (base 8), so `010` could be read as 8 rather than 10. Modern tools usually reject such addresses. Always write each octet with no leading zeros: `192.168.1.10`.

## Address types in IPv4

IPv4 addresses fall into several roles, which you will meet in later notes:

- Unicast addresses identify one interface. Traffic sent to one goes to that one device. Most addresses you configure are unicast.
- Broadcast addresses reach every device on a network. The limited broadcast address `255.255.255.255` is described in [[Network-Address-and-Broadcast-Address]].
- Multicast addresses reach a group of interested devices, defined in RFC 1112 and used by protocols such as OSPF. See [[Unicast-Broadcast-Multicast-and-Anycast]].
- Special-use addresses include loopback (`127.0.0.0/8`), link-local (`169.254.0.0/16`), and documentation ranges. These are listed in [[Public-and-Private-IP-Addresses]].

## Security connection

Knowing how an address is built lets you read security data correctly. A firewall log entry such as `192.168.1.10` tells you the device was on the `192.168.1.0/24` local network if that is your addressing plan. An unexpected address in that same range may indicate a rogue device or a spoofed source. An address outside your plan may indicate misconfiguration or an attack. None of those judgements are possible until you can see the network and host portions of the address.

## Practice exercises

Work through these before moving to [[Subnet-Masks]]. Answers follow the questions; try to solve them first.

1. Convert `11001100` to decimal.
2. Convert `11111110` to decimal.
3. Convert `10000001` to decimal.
4. Convert `01101101` to decimal.
5. Convert decimal 224 to an 8-bit binary octet.
6. Convert decimal 191 to an 8-bit binary octet.
7. Convert decimal 172 to an 8-bit binary octet.
8. How many total addresses are in a block with an 8-bit host portion? How many are usable for hosts?

### Answers

1. `11001100` = 128 + 64 + 8 + 4 = 204.
2. `11111110` = 254 (all bits set except the last one).
3. `10000001` = 128 + 1 = 129.
4. `01101101` = 64 + 32 + 8 + 4 + 1 = 109.
5. 224 = 128 + 64 + 32, so `11100000`.
6. 191 = 128 + 32 + 16 + 8 + 4 + 2 + 1, so `10111111`.
7. 172 = 128 + 32 + 8 + 4, so `10101100`.
8. 2⁸ = 256 total addresses. Two are reserved (network and broadcast), leaving 254 usable host addresses.

If any answer does not match yours, redo the conversion with the subtraction table and check it in the reverse direction. This skill is used directly in [[Subnetting-Fundamentals]].

## Summary

An IPv4 address is a 32-bit number shown as four decimal octets from 0 to 255. Binary uses place values 128, 64, 32, 16, 8, 4, 2, and 1 in each octet. The address is divided into a network portion and a host portion, indicated by a prefix length such as `/24`. That division controls how many devices a network can hold and how routers summarize it.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — the original definition of the 32-bit IPv4 address, version field, and address structure.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements for IPv4 addressing and address classes.
- [RFC 1112: Host Extensions for IP Multicasting](https://www.rfc-editor.org/rfc/rfc1112) — defines IPv4 multicast addressing and the Class D range.
- [Python documentation: Built-in Types, `int()` and `format()`](https://docs.python.org/3/library/stdtypes.html) — reference for the conversion helpers used in the verification script.
