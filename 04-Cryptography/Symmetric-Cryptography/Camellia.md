---
title: Camellia
aliases:
  - Camellia cipher
tags:
  - cryptography
  - symmetric
  - block-cipher
  - feistel
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Camellia

> [!info]+ Key idea
>
> Camellia is a Japanese 128-bit block cipher with 128, 192, or 256-bit keys. It uses an 18 or 24-round Feistel network, four S-boxes, key whitening, and extra key-dependent layers every six rounds. It was approved by NESSIE, CRYPTREC, and ISO/IEC, and is available under royalty-free terms.

## 1. Background

Camellia was developed jointly by Mitsubishi Electric and NTT, and first published in 2000. Its name comes from the flower Camellia japonica, reflecting the cipher's Japanese origins. It was designed to be suitable for a wide range of platforms, from low-cost smart cards to high-speed network equipment.

The cipher was evaluated and approved by several major standardisation efforts. It is part of the European NESSIE portfolio, the Japanese CRYPTREC recommendations, and ISO/IEC 18033-3:2010 for block ciphers. The IETF published a description in RFC 3713 and defined Camellia modes and protocol integration in several further RFCs, including TLS cipher suites in RFC 5932. NTT and Mitsubishi made the necessary patents available under royalty-free licences, which allowed Camellia to enter OpenSSL, GnuTLS, and other libraries.

Camellia never reached the deployment level of [[Advanced-Encryption-Standard]], partly because AES hardware acceleration became ubiquitous. It remains a respected, standardised alternative with security comparable to AES.

## 2. Parameters

| Property | Value |
|---|---|
| Block size | 128 bits |
| Key sizes | 128, 192, or 256 bits |
| Structure | Feistel network |
| Rounds | 18 for 128-bit keys, 24 for 192 and 256-bit keys |
| S-boxes | Four 8 by 8 S-boxes with affine input and output transforms |
| Extra layers | FL and FL inverse layers every six rounds |
| Whitening | Input and output key whitening |
| Standardisation | ISO/IEC 18033-3:2010, NESSIE, CRYPTREC, several IETF RFCs |

The round count scales with the key size in the same spirit as AES, though the numbers differ: 18 rounds for the smallest key and 24 for the two larger ones.

## 3. Overall structure

Camellia encrypts a 128-bit block using a Feistel network with two 64-bit halves. It applies input whitening before the rounds and output whitening afterwards, XORing subkeys with parts of the block. The rounds are grouped into blocks of six. Between groups, the algorithm inserts an FL layer or its inverse.

```mermaid
flowchart TD
    P["128-bit plaintext"] --> IW["Input key whitening"]
    IW --> G1["First six Feistel rounds"]
    G1 --> FL1["FL layer"]
    FL1 --> G2["Next six Feistel rounds"]
    G2 --> FL2["FL inverse layer"]
    FL2 --> G3["Final six Feistel rounds"]
    G3 --> OW["Output key whitening"]
    OW --> C["128-bit ciphertext"]
```

For 192 and 256-bit keys the structure has four groups of six rounds instead of three, with additional FL and FL inverse layers placed between them. The Feistel round itself applies an F function to one half and XORs the result into the other, then swaps halves, as in [[Feistel-Networks]].

The FL layers are notable because they are key-dependent and not Feistel rounds. They use AND, OR, and XOR operations with subkeys to provide additional nonlinear mixing that is cheap in both hardware and software. Their placement every six rounds breaks up the regular round structure, which helps resist attacks that exploit repetition.

## 4. The F function and S-boxes

Camellia's F function operates on a 64-bit input. It XORs the input with a round subkey, then applies a nonlinear layer built from four 8 by 8 S-boxes and a linear diffusion layer. The S-boxes are followed by affine transformations on their inputs and outputs, a design inherited from the MISTY1 cipher.

The diffusion layer is a linear transformation based on a matrix with branch number 5. As in [[AES-MixColumns]] and [[Twofish]], a branch number of 5 means that changing one input byte forces all four output bytes of the affected group to change. This gives strong diffusion and is the maximum achievable for the transformation's dimensions.

The four S-boxes have a structure similar to the AES S-box. This has a practical consequence: software implementations can accelerate Camellia using AES instruction sets such as AES-NI or GFNI through an affine isomorphism. In plain language, the two ciphers' S-boxes are related by a reversible linear change of representation, so hardware built for one can be reused for the other with appropriate conversions.

## 5. Key schedule

The Camellia key schedule derives subkeys for the Feistel rounds and for the whitening and FL layers. It is built around the same 64-bit Feistel-like structure as the encryption rounds, using the key and fixed constants. The exact construction is specified in RFC 3713 and the ISO standard.

Input and output whitening ensure that the first and last operations of the cipher depend on the key. The FL layer subkeys are derived separately. The schedule is more elaborate than AES's but considerably faster to set up than Blowfish's.

## 6. Security

No attack breaks the full Camellia cipher in a practically relevant way. Published results include:

- Truncated differential cryptanalysis of reduced-round variants, with results on 7 and 8 rounds of a modified cipher.
- Impossible differential attacks on 12 rounds of Camellia-192 and 14 rounds of Camellia-256, well below the full 24 rounds.
- Impossible differential attacks on 12 rounds of Camellia without the FL and FL inverse layers, showing that those layers contribute meaningfully to security.

Camellia is considered to offer security comparable to AES. Its key sizes give the same brute-force margins discussed in [[AES-Key-Sizes-and-Rounds]]. Implementation-level attacks such as cache timing have been studied; a 2009 paper reported cache timing concerns for some implementations, which is a reminder that the security of a cipher depends on how it is coded. See [[Side-Channel-Attacks]].

## 7. Standardisation and protocol integration

Camellia appears in several IETF standards:

- RFC 3713 describes the algorithm itself, informational.
- RFC 3657 covers its use in Cryptographic Message Syntax.
- RFC 4312 and RFC 5529 cover IPsec.
- RFC 5528 defines counter mode and counter-with-CBC-MAC mode.
- RFC 5932 defines TLS cipher suites.
- RFC 6803 covers Kerberos.
- RFC 9580 includes Camellia in OpenPGP.

ISO/IEC 18033-3:2010 is the international block cipher standard that includes Camellia alongside other algorithms. CRYPTREC, the Japanese government's cryptographic evaluation project, selected Camellia for its recommended cipher list.

As with AES, a block cipher by itself is not an encryption scheme. Secure deployment requires a proper mode and authentication. RFC 5528's counter with CBC-MAC mode is an authenticated encryption construction; [[GCM]] and [[AES-CBC-with-Authentication]] discuss the general principles.

## 8. Adoption in practice

Camellia has appeared in Mozilla Firefox, FreeBSD's geli disk encryption, GnuPG, VeraCrypt, and libraries such as Crypto++, GnuTLS, mbed TLS, and OpenSSL. Firefox enabled Camellia cipher suites by default in earlier versions, disabled them in 2014, and removed them in 2015 as part of a general cleanup of rarely used cipher suites.

This history illustrates an important point: standardisation and technical quality do not guarantee deployment. AES won because of a combination of early selection, hardware support, and ecosystem momentum. Camellia remains available where it is needed for interoperability or regional policy reasons.

## 9. Camellia compared with AES and Twofish

| Property | Camellia | AES | Twofish |
|---|---|---|---|
| Block size | 128 bits | 128 bits | 128 bits |
| Key sizes | 128, 192, 256 | 128, 192, 256 | 128, 192, 256 |
| Rounds | 18 or 24 | 10, 12, 14 | 16 |
| Structure | Feistel | SPN | Feistel |
| Extra layers | FL every six rounds | None | None |
| S-boxes | Four, affine-wrapped | One fixed | Four key-dependent |
| Hardware help | Possible via AES-NI isomorphism | Native AES-NI | None common |

All three are considered secure. The practical choice usually follows available library and hardware support.

## 10. The FL layer in more detail

Between each group of six Feistel rounds, Camellia inserts an FL layer or its inverse. FL is a key-dependent mixing function that uses bitwise AND, OR, and XOR with subkeys. It is deliberately simpler than a full F-function round, which keeps it cheap in both hardware and software.

Its purpose is structural. A pure Feistel network has a very regular round function, and many cryptanalytic techniques exploit that regularity to construct characteristics that repeat. Inserting a different, key-dependent transformation every six rounds breaks the repetition. The fact that published impossible differential attacks work against 12-round Camellia with the FL layers removed, but not against the full cipher, supports the designers' reasoning.

The placement also interacts with the key schedule. FL subkeys are derived from the same master key but serve a different role from the Feistel round subkeys, adding another dimension of key dependence.

## 11. Standardisation details and deployment history

Camellia's approvals are worth distinguishing. NESSIE, the European project, selected it in 2003 as one of its recommended block ciphers. CRYPTREC, the Japanese evaluation project, included it in its recommended list and selected it again in 2013 for the e-Government recommended ciphers list. ISO/IEC 18033-3:2010 is the formal international standard for block ciphers that includes it.

At the IETF, RFC 3713 describes the algorithm, while later RFCs integrate it into specific protocols. RFC 5528 defines counter mode and counter with CBC-MAC, RFC 4312 and RFC 5529 cover IPsec, RFC 5932 covers TLS, RFC 6803 covers Kerberos, and RFC 9580 includes it in OpenPGP. This breadth of standardisation is a sign of the cipher's quality even though deployment has remained limited.

OpenSSL has included Camellia since 2006, and NTT released the patents under royalty-free terms in 2001, which removed licensing as a barrier. Firefox shipped Camellia cipher suites from version 3, disabled them by default in 2014, and removed them in 2015. That sequence reflects general cipher-suite pruning rather than a security problem.

## 12. Common misconceptions

- Camellia is not a Japanese government standard exclusively. It is also an ISO/IEC and NESSIE-approved cipher.
- The 18 or 24 rounds are not directly comparable with AES's 10 to 14 rounds, because the round structures differ.
- Camellia is patented but licensed royalty-free, so it can be used without licence fees.
- Its lower deployment does not imply a security weakness.

## 13. Summary

Camellia is a 128-bit block cipher with 18 or 24 Feistel rounds, four S-boxes, key whitening, and FL layers inserted every six rounds. It is standardised by ISO/IEC, NESSIE, CRYPTREC, and the IETF, and is available royalty-free. It has no practical full-cipher attack and offers security comparable to AES, though AES hardware support makes it the more common choice.

## References

- Matsui, Mitsuru, Nakajima, Junko, and Moriai, Shiho. RFC 3713: A Description of the Camellia Encryption Algorithm. IETF, April 2004. https://www.rfc-editor.org/rfc/rfc3713. Accessed 2026-11-24.
- Kato, A., Kanda, M., and Kanno, S. RFC 5528: Camellia Counter Mode and Camellia Counter with CBC-MAC Mode Algorithms. IETF, April 2009. https://www.rfc-editor.org/rfc/rfc5528. Accessed 2026-11-24.
- Kato, A., Kanda, M., and Kanno, S. RFC 5932: Camellia Cipher Suites for TLS. IETF, June 2010. https://www.rfc-editor.org/rfc/rfc5932. Accessed 2026-11-24.
- International Organization for Standardization. ISO/IEC 18033-3:2010, Information technology, Security techniques, Encryption algorithms, Part 3, Block ciphers. 2010. https://www.iso.org/standard/54531.html. Accessed 2026-11-24.
- Aoki, Kazumaro et al. Camellia: A 128-Bit Block Cipher Suitable for Multiple Platforms, Design and Analysis. Selected Areas in Cryptography 2000, Springer. Accessed 2026-11-24.
- Blondeau, Celine et al. Impossible differential attack on 13-round Camellia-192. Information Processing Letters, 2015. https://doi.org/10.1016/j.ipl.2015.03.008. Accessed 2026-11-24.
- NTT. Camellia standardisation information. Current. https://info.isl.ntt.co.jp/crypt/eng/camellia/standard.html. Accessed 2026-11-24.
