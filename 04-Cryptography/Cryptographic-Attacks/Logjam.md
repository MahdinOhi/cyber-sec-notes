---
title: Logjam Attack
aliases:
  - Weak DH export attack
  - CVE-2015-4000
tags:
  - cryptography
  - attacks
  - TLS
  - Diffie-Hellman
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Logjam Attack

> [!info]+ Key idea
>
> Logjam was a 2015 attack against Diffie-Hellman key exchange in TLS. It exploited export-grade 512-bit DH parameters that some servers still supported: an attacker could downgrade a connection to those weak parameters, then use precomputed discrete logarithms to recover the shared secret. It also revealed that widely reused 1024-bit groups were within reach of well-resourced precomputation.

> [!note]+ Attack class
>
> This is a protocol and parameter-strength attack. It does not break the mathematics of Diffie-Hellman in general; it exploits deliberately weakened export parameters and the reuse of common groups. TLS 1.3 uses strong standardized groups or elliptic curves and is not affected.

## Definition and overview

Diffie-Hellman key exchange derives a shared secret from public values in a finite field. Its security depends on the difficulty of the discrete logarithm problem in the chosen group. If the group is too small, an attacker can compute the discrete logarithm and recover the shared secret.

Export-grade cryptography, a relic of 1990s export controls, limited DH parameters to 512 bits. Some TLS servers continued to support these export suites for compatibility. Logjam, published in 2015 by David Adrian and colleagues, showed that an on-path attacker could downgrade a connection to export-grade DH, compute the discrete logarithm using precomputation, and decrypt or manipulate the session.

The broader finding was more alarming. Many servers reused the same 1024-bit DH group, and the researchers estimated that precomputation for such a common group, while expensive, was feasible for a nation-state. Once precomputation is done for a group, attacking any connection that uses it becomes fast. This led to the term "logjam" and the conclusion that 1024-bit DH should be retired.

## History

Logjam was disclosed in May 2015 alongside the FREAK attack, assigned CVE-2015-4000, and published in a paper titled "Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice" at ACM CCS 2015. The researchers measured that a significant fraction of HTTPS servers supported export-grade DH and that a small number of common groups were reused widely.

The response was rapid. Browsers and servers removed export cipher suites, and the use of 1024-bit DH groups declined. RFC 7919 later defined standardized finite-field DH groups with stronger sizes, and TLS 1.3, published in 2018, removed export suites entirely and recommended elliptic-curve or large standardized groups.

Logjam is a close relative of the FREAK attack, which forced export-grade RSA, and of [[Downgrade-Attacks-Crypto]] and [[Weak-Cipher-Suite-Negotiation]] more generally.

## Target and affected systems

The target is finite-field Diffie-Hellman with weak or shared parameters:

- TLS servers supporting DHE_EXPORT with 512-bit parameters.
- Servers using 1024-bit or smaller DH groups, especially common standardized groups reused across many hosts.
- Clients that still offer export-grade DH cipher suites.
- Protocols beyond TLS that reuse weak DH groups or allow downgrade to export parameters.

Systems using elliptic-curve Diffie-Hellman such as X25519, or 2048-bit and larger finite-field groups, are not affected by the classic Logjam attack. TLS 1.3 is not affected because it removed export suites and weak groups.

## Conditions required for the attack

Logjam needs:

- The attacker is on-path during the handshake and can modify the client's offered cipher suites or parameters.
- The server supports export-grade DH or a weak group that the attacker can target.
- The client can be downgraded to that weak option, or already accepts it.
- The attacker can perform or reuse precomputation for the target group.
- The server uses ephemeral DH so the connection's shared secret depends on the group and public values.

If the server only supports strong groups and the negotiation is authenticated, downgrade fails and the attack cannot start.

## Attacker capabilities and prerequisites

For the 512-bit export case, the attacker needs modest resources. Precomputing the discrete logarithm for a 512-bit group takes minutes to hours on commodity hardware, after which each individual connection can be broken quickly. This makes the attack practical for an individual with an on-path position.

For the 1024-bit case, the precomputation is a large project requiring significant compute resources, placing it in the nation-state category. However, because the same groups were reused by many servers, the payoff is large: one precomputation breaks many connections.

The attacker does not need keys or passwords. It needs an on-path position, the ability to rewrite negotiation messages, and either its own precomputation or access to precomputed tables for common groups.

## Technical and mathematical foundation

Diffie-Hellman works in a multiplicative group modulo a prime p with generator g. Alice sends g to the power a modulo p, Bob sends g to the power b modulo p, and both derive the shared value g to the power ab. An observer who can compute discrete logarithms can recover a from g to the power a and then compute the shared secret from Bob's public value.

The discrete logarithm problem in finite fields is solved with the number field sieve, or NFS. The NFS has two phases. The precomputation phase depends only on the group, not on the particular public value, and is the expensive part. Once precomputation is complete, the individual logarithm phase for any public value in that group is fast.

This structure is what makes common groups dangerous. If thousands of servers use the same 1024-bit prime, one precomputation compromises all of them. For 512-bit groups, even the precomputation is cheap.

The export downgrade works because TLS 1.2 and earlier let a client offer DHE_EXPORT suites and did not cryptographically bind the offered list at the right moment. An attacker could strip strong DHE suites from the ClientHello, leaving only the export option, and the server would comply. The shared secret derived from the 512-bit group could then be recovered by discrete logarithm, giving the attacker the session keys.

The fix has two parts: remove export suites and weak groups, and authenticate the negotiation so it cannot be rewritten. TLS 1.3 does both.

## Attack mechanism

The mechanism is downgrade to a weak group, then discrete logarithm.

```mermaid
flowchart TD
    A["Attacker strips strong DH suites from ClientHello"] --> B["Server selects export-grade 512-bit DH"]
    B --> C["Client and server derive weak shared secret"]
    C --> D["Attacker computes discrete log with precomputation"]
    D --> E["Recover shared secret and session keys"]
    E --> F["Decrypt and modify session traffic"]
```

The diagram shows why parameter strength is a security boundary. Once the group is weak, the rest of the cryptographic protocol collapses even though the handshake looks normal.

## Step-by-step conceptual demonstration

Conceptual walkthrough of the export variant:

1. The attacker sits on the path between client and server.
2. The client sends a ClientHello offering strong ECDHE and DHE suites plus an export DHE suite.
3. The attacker rewrites the ClientHello to remove the strong suites, leaving only the export option.
4. The server performs a 512-bit Diffie-Hellman exchange and sends its public value.
5. The attacker uses precomputed data for the 512-bit group to compute the discrete logarithm of the server's public value quickly.
6. From the resulting private exponent, the attacker computes the same shared secret as the client and server.
7. The attacker derives the TLS session keys and decrypts or modifies traffic.
8. With export suites removed and negotiation authenticated, step 3 fails and the attack cannot proceed.

For a local educational lab, use a small prime such as 23 or 101 and show how a discrete logarithm can be found by brute force, then note that 512-bit groups are found by the number field sieve rather than brute force. Use only locally generated parameters and label them educational.

## Impact

- Complete decryption of sessions that used downgraded export-grade DH.
- Ability to modify traffic and impersonate either party within the session.
- Retroactive decryption of recorded traffic if common weak groups were used and precomputation becomes available.
- Loss of confidence in finite-field DH parameters that were reused across many servers.
- Broad industry migration away from 1024-bit DH and toward elliptic curves and standardized groups.

## Detection

- Scan configurations for export cipher suites and for DH groups smaller than 2048 bits.
- Monitor handshakes for unexpectedly weak DH parameters or a sudden drop in group size.
- Look for the downgrade signature of strong suites being stripped or a client retrying with weaker options.
- Track which DH groups your servers use and avoid common groups where precomputation might exist.
- Verify that TLS_FALLBACK_SCSV and TLS 1.3 are in use where applicable.

## Prevention

- Disable all export cipher suites and forbid DH groups below 2048 bits.
- Prefer elliptic-curve Diffie-Hellman, especially X25519, or use standardized finite-field groups from RFC 7919 with at least 2048 bits.
- Deploy TLS 1.3, which removed export suites and weak groups.
- Authenticate the negotiation transcript so an on-path attacker cannot strip strong options.
- Generate unique groups where appropriate rather than reusing common ones, though standardized groups are generally preferred for interoperability and review.
- Follow the guidance in [[Weak-DH-Parameter-Attacks]] and [[TLS-Configuration-and-Testing]].

## Mitigation and incident response

- Immediately disable export suites and weak DH groups on affected servers.
- Move to TLS 1.3 or to strong ECDHE with X25519.
- Consider recorded sessions that used weak groups as exposed and rotate transmitted credentials.
- Check whether the affected servers shared common groups with many others, increasing the chance of precomputation.
- Update client configurations to stop offering export suites and to reject weak parameters.
- Verify the fix with a TLS scanner and confirm the negotiated group strength.

## Current relevance and practicality

Logjam is not practical against modern TLS 1.3 configurations, which use strong groups or X25519 and authenticate negotiation. It is also mitigated in properly configured TLS 1.2 that disables export suites and small groups. It remains relevant for legacy systems and as the definitive demonstration that parameter reuse and export-grade weaknesses can turn a strong key exchange into a breakable one.

The related topic [[Weak-DH-Parameter-Attacks]] covers other parameter mistakes such as small subgroups and invalid public values.

## Related attacks

- [[Weak-DH-Parameter-Attacks]] covers small subgroups and malformed public values.
- [[Downgrade-Attacks-Crypto]] is the first stage of Logjam.
- [[Weak-Cipher-Suite-Negotiation]] is also about export-grade negotiation.
- [[Shor-Algorithm]] is the quantum algorithm that solves discrete logarithms in polynomial time in the long term.
- [[Quantum-Cryptanalysis]] explains the broader threat to Diffie-Hellman.

## References

- Adrian, D. et al. "Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice." ACM CCS, 2015. https://weakdh.org/imperfect-forward-secrecy-ccs15.pdf. Accessed 2026-11-24.
- NIST. "CVE-2015-4000 Detail." National Vulnerability Database, 2015. https://nvd.nist.gov/vuln/detail/CVE-2015-4000. Accessed 2026-11-24.
- Gillmor, D. "RFC 7919: Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for Transport Layer Security." IETF, 2016. https://www.rfc-editor.org/rfc/rfc7919. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Langley, A. "On the Use of Diffie-Hellman in TLS." 2015. https://www.imperialviolet.org/2015/05/16/logjam.html. Accessed 2026-11-24.
