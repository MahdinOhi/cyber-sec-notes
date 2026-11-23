---
title: Public-Key Infrastructure
aliases:
  - PKI
tags:
  - cryptography
  - asymmetric
  - pki
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Public-Key Infrastructure

> [!info]+ Key idea
>
> Public-key infrastructure is the set of policies, procedures, and software that binds public keys to identities and lets relying parties verify that binding. Its core is a hierarchy of trusted certificate authorities whose signatures create a chain from a trusted root to an end-entity key.

## Why infrastructure is needed

A public key is just a number. Distributing it openly is easy, but proving who owns it is hard. If a web browser accepts any public key claiming to belong to a bank, an attacker can substitute their own key, intercept the connection, and read or modify traffic while appearing legitimate. This key-substitution problem was introduced in [[Public-and-Private-Keys]].

Public-key infrastructure, or PKI, solves the problem by introducing trusted third parties. A certificate authority, or CA, verifies the identity of a key owner and issues a digital certificate: a signed statement that binds a public key to a name, with a validity period and usage constraints. A relying party that trusts the CA can verify the CA's signature and therefore trust the binding.

PKI is not a single algorithm. It is a system made of components, roles, procedures, and standards. The dominant standard is X.509, specified for Internet use by RFC 5280. The related formats and encoding rules are described in [[Key-Formats]], [[PEM-and-DER]], and [[PKCS-Standards]].

## Main components of a PKI

| Component | Role | Example |
|---|---|---|
| Subscriber or end entity | Owns a key pair and requests certificates | A web server, a person, a device |
| Registration authority | Checks identity and forwards approved requests to the CA | An HR system or a validation team |
| Certificate authority | Issues and signs certificates, publishes revocation information | A public CA or an organisation's internal CA |
| Repository | Stores and distributes certificates and revocation data | LDAP directory, website, certificate transparency log |
| Relying party | Uses certificates to make trust decisions | A browser, an operating system, a VPN client |
| Trust anchor | The root key that the relying party trusts without further proof | A preinstalled root CA certificate |

The registration authority may be a separate service or a function inside the CA. Its job is to establish that the requester really is who they claim to be. For a domain-validated TLS certificate this may mean proving control of a DNS name by responding to a challenge. For an extended validation certificate or an employee certificate it may involve documentary checks. The strength of a PKI depends heavily on the quality of this step: a CA that issues certificates after weak validation undermines every relying party.

## The trust hierarchy and certificate chains

Most PKIs use a hierarchy. At the top is a root CA whose self-signed certificate is distributed to relying parties as a trust anchor. The root signs one or more intermediate CA certificates. Intermediates sign end-entity certificates. A relying party validates a chain by checking each signature from the end entity up to a trusted root.

```mermaid
flowchart TD
    ROOT["Root CA certificate, self signed and preinstalled as trust anchor"]
    INT1["Intermediate CA certificate, signed by root"]
    INT2["Second intermediate CA certificate, signed by first intermediate"]
    LEAF["End entity certificate, signed by second intermediate"]
    SERVER["TLS server holding the private key for the leaf certificate"]
    RP["Relying party such as a browser"]

    ROOT -->|"signs"| INT1
    INT1 -->|"signs"| INT2
    INT2 -->|"signs"| LEAF
    SERVER -->|"presents"| LEAF
    LEAF -->|"chain sent to"| RP
    ROOT -.->|"trusted locally"| RP
    RP -->|"verifies signatures upward"| ROOT
```

The chain matters operationally. Root keys are kept offline and used rarely, so they are harder to steal. Intermediate keys are used more often and can be revoked if compromised without replacing every certificate in the world. A server typically sends its leaf certificate and any intermediates, but not the root, because the relying party already has the root.

Chain validation is more than checking signatures. The relying party must also verify that each certificate is within its validity period, that the issuing CA is allowed to issue certificates, that usage constraints are satisfied, and that no certificate in the path has been revoked. The detailed algorithm is in [[Public-Key-Certificates]] and [[Certificate-Authorities]].

## The lifecycle of a certificate

1. Key generation: the subscriber generates a key pair, keeping the private key secret.
2. Enrolment: the subscriber creates a certificate signing request containing the public key and requested names. See [[PKCS-Standards]] for PKCS #10.
3. Validation: the registration authority verifies the subscriber's identity and authority over the requested names.
4. Issuance: the CA signs a certificate containing the public key, subject name, issuer name, serial number, validity dates, and extensions.
5. Distribution: the certificate is published in a repository and delivered to the subscriber.
6. Use: the subscriber presents the certificate during protocol handshakes or uses it for signing.
7. Renewal: a new certificate is issued before the old one expires, often with a new key pair.
8. Revocation: the certificate is invalidated early if the private key is compromised or the identity changes.
9. Expiry and archival: expired certificates may be kept for verifying old signatures but are no longer trusted for new operations.

Automation matters at scale. The ACME protocol, standardised in RFC 8555, automates domain validation and certificate issuance for web servers. Manual issuance does not scale to millions of certificates and leads to expired certificates and outages.

## Revocation

A certificate is supposed to be valid until its expiry date, but compromises happen. Revocation mechanisms let a CA declare that a certificate must no longer be trusted.

- Certificate revocation lists, or CRLs, are signed lists of revoked certificate serial numbers published periodically. Relying parties download and check them. Their weakness is staleness between publications and their growing size.
- The Online Certificate Status Protocol, or OCSP, lets a relying party ask a server whether a specific certificate is still valid. It reduces staleness but introduces a network dependency and a privacy leak, because the CA learns which sites a client visits.
- OCSP stapling lets the TLS server fetch a signed status response and include it in the handshake, so the client does not contact the CA directly.
- Certificate transparency logs are append-only public ledgers of issued certificates. They do not revoke certificates by themselves but make mis-issuance visible. Browsers require certificate transparency for publicly trusted TLS certificates.

In practice, browser revocation checking has been imperfect, and short certificate lifetimes have become an important complement. Public TLS certificates are now commonly valid for about a year or less, which limits the window in which a revoked certificate could be abused.

## Trust models beyond hierarchical PKI

Hierarchical PKI is dominant on the web but not the only model.

- Web of Trust: used by OpenPGP, users sign each other's public keys, and trust is computed from paths between users. There is no central authority. It fits decentralized email use but is hard for ordinary users to manage. See [[Public-Key-Certificates]] and RFC 4880.
- Direct trust or pinning: an application is configured with an exact public key or certificate fingerprint. This is strong and simple but inflexible, because key rotation requires an update. Certificate pinning is covered in Module 5.
- Certificate transparency with monitoring: relying parties and monitors watch public logs for certificates issued for their domains, detecting mis-issuance after the fact.
- Decentralized identifiers and verifiable credentials: emerging models that use distributed ledgers or self-controlled identifiers. These are evolving areas and should not be described as settled standards.

Each model trades off scalability, resilience, and usability. Hierarchical PKI is centralised and efficient but concentrates power in CAs. Web of Trust is distributed but places a heavy burden on users.

## Security considerations and real failures

PKI security depends on the whole chain of trust, not just the mathematics of signatures.

- A CA that issues a certificate without proper validation can enable impersonation. Several public CA failures have led to browsers removing trust in the CA entirely.
- A stolen intermediate CA key allows an attacker to issue certificates for any domain. This is why intermediate keys are protected in hardware and why certificate transparency exists.
- Weak hash functions in certificates have been exploited to create colliding certificates. MD5 was used in a practical CA collision attack in 2008, and SHA-1 deprecation followed a similar trajectory. See [[Collision-Attacks]].
- Improper chain validation, such as accepting a chain without checking basic constraints, has allowed attackers to use a leaf certificate as if it were a CA.
- Name constraints and usage extensions that are ignored by a client can turn a limited certificate into a powerful one.

> [!warning]+ Trust is a decision, not a proof
>
> A valid certificate means that a CA followed its procedures to bind a key to a name. It does not mean the site is honest, secure, or safe to use. Users still need to decide whether to trust the CA set, the identity, and the application.

## PKI in practice

PKI appears in many familiar places. Web TLS certificates chain to public roots preinstalled in browsers and operating systems. Enterprise networks use private PKIs to authenticate users and devices, often with mutual TLS where both sides present certificates. Code signing uses certificates with usage extensions that authorise signing executables. Email security uses S/MIME certificates or OpenPGP keys. Device manufacturing uses PKI to provision unique identity certificates during production.

The identity and access management domain of this vault, `11-Identity-and-Access-Management/`, covers how organisations integrate certificates into authentication and authorisation systems. Network security coverage of TLS monitoring appears in `03-Network-Security/`.

## Standards

The core standards for Internet PKI are RFC 5280 for the X.509 certificate and CRL profile, RFC 5280's companion RFC 5246-era algorithm identifiers now updated by later RFCs, RFC 6960 for OCSP, and RFC 8555 for ACME. Certificate transparency is specified in RFC 6962 and its successors. PKCS standards define the container formats and request messages, collected in [[PKCS-Standards]]. FIPS 186-5 specifies the signature algorithms a CA may use for digital signatures in a compliant deployment.

## Summary

PKI binds public keys to identities through certificates signed by certificate authorities. The main components are subscribers, registration authorities, CAs, repositories, relying parties, and trust anchors. Hierarchical chains from roots through intermediates to end entities allow scalable trust, provided that chain validation checks signatures, validity, constraints, and revocation. Alternative trust models exist but are harder to operate at web scale. The next notes examine certificate authorities and certificates in detail.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555) — R. Barnes et al., IETF, 2019. Accessed 2026-11-24.
- [RFC 6960: X.509 Internet Public Key Infrastructure Online Certificate Status Protocol (OCSP)](https://www.rfc-editor.org/rfc/rfc6960) — S. Santesson et al., IETF, 2013. Accessed 2026-11-24.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — B. Laurie, A. Langley, and E. Kasper, IETF, 2013. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
