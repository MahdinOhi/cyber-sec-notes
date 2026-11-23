---
title: Certificate Authorities
aliases:
  - CA
  - Certification Authority
tags:
  - cryptography
  - asymmetric
  - pki
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate Authorities

> [!info]+ Key idea
>
> A certificate authority is the trusted entity that signs public-key certificates after verifying the identity of the requester. Its signing key is the root of trust for everything below it, so CA key protection and validation practice are as important as the cryptographic algorithm itself.

## The role of a certificate authority

A certificate authority, or CA, is an entity that issues digital certificates. It receives a request containing a public key and a claimed identity, verifies the claim according to its published procedures, and if satisfied signs a certificate binding the key to the identity. The CA's signature is evidence that the verification happened.

A CA does not encrypt user data and does not hold user private keys. Its power comes entirely from its signing key. Anyone who can make the CA sign a certificate can cause relying parties to trust a key of their choosing. This is why CA signing keys are among the most valuable secrets in the Internet's security infrastructure. See [[Digital-Signatures]] and [[Public-Key-Infrastructure]].

CAs operate under a certification practice statement that describes how they identify requesters, how they protect keys, how they issue and revoke certificates, and how they handle compromises. For publicly trusted web certificates, the CA/Browser Forum baseline requirements define minimum practices, and browsers decide which CAs to include in their trust stores. A CA that violates requirements can be distrusted, which effectively puts it out of business.

## CA hierarchies

A single CA key signing every end-entity certificate would be a catastrophic single point of failure. Real PKIs use hierarchies.

- The root CA sits at the top. Its self-signed certificate is distributed to relying parties as a trust anchor. The root private key is normally kept offline in a hardware security module and is used only to sign intermediate certificates.
- Intermediate CAs are signed by the root or by another intermediate. They issue end-entity certificates. Because they are used more frequently, they are online or semi-online and are protected carefully.
- End-entity certificates belong to servers, people, or devices. They cannot issue further certificates.

The chain from an end entity up to a trust anchor is what a relying party validates. The separation limits damage: if an intermediate is compromised, it can be revoked without replacing the root, and browsers can push out a revocation or distrust update. The root remains hidden and safe.

Cross-signing is another technique. A new CA may have its root certificate signed by an established CA so that relying parties that trust the old root also trust the new one. This builds interoperability but also creates additional paths that must be validated carefully.

## What a CA actually verifies

The value of a certificate depends entirely on the validation performed before issuance. For TLS certificates there are three commonly discussed levels.

- Domain validation (DV): the CA verifies that the requester controls the domain name, typically by requiring a response to a challenge placed on the website, in DNS, or via email to a domain contact. Automated Certificate Management Environment, or ACME, automates this process. See RFC 8555.
- Organisation validation (OV): the CA also checks that the organisation exists and that the requester is authorised to act for it.
- Extended validation (EV): the CA applies stricter identity checks, including legal existence and operational presence. Browsers have reduced the visual distinction between EV and DV certificates in recent years, so EV provides less user-visible assurance than it once did.

For client and device certificates, validation may be tied to an employee directory, a hardware inventory, or a manufacturing process. For code-signing certificates, the CA checks the legal identity of the software publisher. The CA/Browser Forum has separate requirements for different certificate types, with code-signing keys subject to particularly strict storage and use rules.

> [!important]+ Validation is a human and procedural problem
>
> Signature verification proves that a CA signed a certificate. It does not prove that the CA's validation was correct. Most real PKI failures have involved weak validation, mis-issuance, or key compromise rather than a flaw in RSA or ECDSA.

## The issuance process step by step

1. The subscriber generates a key pair and keeps the private key secret. Best practice is to generate the key on the device where it will be used.
2. The subscriber creates a PKCS #10 certification request containing the public key, the subject name, and optional attributes, and signs it with the private key. This signature proves possession of the private key. See [[PKCS-Standards]].
3. The CA or registration authority checks the requester's identity and authority over the requested names.
4. The CA constructs a certificate with the subject, issuer, public key, serial number, validity period, and extensions, then signs it with its CA private key.
5. The certificate is delivered to the subscriber and may be published in a repository or certificate transparency log.
6. The subscriber installs the certificate and presents it in protocol handshakes.

The CA must ensure that the subject name and extensions are consistent with the validation performed. A CA that signs a certificate with unconstrained key usage or with a subject name it did not validate can create a powerful tool for attackers.

## Protecting CA keys

CA signing keys are high-value targets and are protected more strictly than ordinary keys.

- Hardware security modules store the key and perform signing inside tamper-resistant hardware. The key cannot be exported.
- Root keys are generated offline in a controlled ceremony with multiple people present, often called a key ceremony. The hardware is stored in a secure facility and disconnected from networks.
- Multi-person control requires several authorised operators to cooperate before a signing operation is allowed. This reduces the risk of a single insider abusing the key.
- Audit logging records every signing operation, including the request, the operator, and the resulting certificate.
- Algorithms and key sizes follow current standards. Publicly trusted CAs use approved signatures such as RSA with SHA-256, ECDSA, or EdDSA under current rules; deprecated algorithms such as MD5 and SHA-1 are no longer acceptable. See [[RSA-Digital-Signatures]] and [[Collision-Attacks]].

A CA key compromise is handled by revoking certificates signed with the key, distrusting the CA in browser and operating system trust stores, and reissuing affected certificates under a different hierarchy. The operational cost is enormous, which is why prevention receives so much attention.

## Notable classes of CA failure

Several historical incidents illustrate the stakes without requiring any mathematical breakthrough.

- A CA was tricked into issuing certificates for high-profile domains after inadequate validation. The certificates were detected, revoked, and the CA was eventually removed from major trust stores.
- A CA's intermediate signing key was compromised, allowing the attacker to issue certificates for arbitrary domains. Detection came from certificate transparency monitoring.
- A CA used the weak MD5 hash in certificates, enabling researchers to construct a colliding certificate in 2008 and demonstrate practical forgery.
- Misissued certificates with incorrect or missing extensions have allowed a certificate intended for one purpose to be used for another.

These incidents motivated certificate transparency, stricter baseline requirements, shorter certificate lifetimes, and better tamper monitoring. Public TLS certificate lifetimes are currently capped at roughly one year under CA/Browser Forum rules; readers should recheck the exact limit because it has been reduced over time and further reductions have been proposed.

## Public versus private CAs

A public CA is trusted by browsers and operating systems and can issue certificates for publicly reachable domain names. It must undergo audits and follow baseline requirements. A private CA is operated by an organisation for its own users and devices. Relying parties in the organisation are configured to trust the private root.

Private CAs are useful for internal services, VPN authentication, and device identity. They give the organisation full control over issuance and naming, but they also place the burden of key protection, revocation, and client configuration on the organisation. A poorly run private CA is just as dangerous as a compromised public one, because every device that trusts its root accepts its certificates.

## Revocation responsibilities

The CA is responsible for publishing revocation information promptly. When a private key is suspected compromised, the subscriber requests revocation and the CA adds the certificate serial number to its CRL and OCSP responder. Relying parties must then check revocation, which introduces availability and privacy concerns discussed in [[Public-Key-Infrastructure]].

Because revocation checking is imperfect, short-lived certificates have become a complementary strategy. If a certificate expires in days rather than years, a compromised key has a small window of usefulness. Automation through ACME makes short lifetimes practical.

## Relationship to other PKI components

The CA sits between the registration authority, which performs identity checks, and the relying party, which validates chains. The repository distributes certificates and revocation data. The trust store on the relying party determines which CA roots are accepted. Certificates themselves are the data objects, described in [[Public-Key-Certificates]]. The formats in which keys and certificates are stored are described in [[Key-Formats]], [[PEM-and-DER]], and [[PKCS-Standards]].

## Summary

Certificate authorities issue signed certificates after validating identity, and their signing keys anchor the trust of every certificate below them. Hierarchies with offline roots and online intermediates limit the damage of a compromise. The practical strength of a CA depends on validation procedures, key protection, audit, and revocation, not on the signature algorithm alone. Historical CA failures have driven certificate transparency, shorter lifetimes, and stricter baseline requirements. The next note examines the certificate object itself and the chain validation algorithm in detail.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555) — R. Barnes et al., IETF, 2019. Accessed 2026-11-24.
- [Baseline Requirements for the Issuance and Management of Publicly-Trusted Certificates](https://cabforum.org/baseline-requirements-documents/) — CA/Browser Forum, current. Accessed 2026-11-24.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — B. Laurie, A. Langley, and E. Kasper, IETF, 2013. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
