---
title: Authenticity
aliases:
  - Authenticity Objective
  - Proving Identity
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Authenticity

> [!info]+ Key idea
>
> Authenticity is the property that an entity is genuinely who or what it claims to be. It answers "is this person, host, or file real?" before the system decides what that entity is allowed to do.

## Definition and why it is separate

Authenticity is the property of being genuine and able to be verified and trusted. In security work it applies to three kinds of entity:

- People: the person logging in is the owner of the account.
- Hosts and services: the server you connected to is the real server, not an impostor.
- Artifacts: the file, package, or message came from the claimed source and was not substituted.

Authenticity is closely related to [[Integrity]] but not identical. Integrity says a message was not changed. A message can be perfectly intact and still come from an impostor. Authenticity says the origin is genuine. In practice the two are often delivered by the same mechanism — a digital signature binds a digest to a key holder, providing both.

It is also distinct from identification. Identification is a claim ("I am labuser"). Authentication is the process of verifying that claim with evidence. Authenticity is the resulting property: the claim has been verified. [[Accountability]] then depends on it, because logging the wrong identity is worse than logging nothing.

> [!note]+ Terminology in standards
>
> NIST SP 800-63-3 defined three levels for digital identity: identity proofing (IAL), authenticator assurance (AAL), and federation assurance (FAL). In August 2025 NIST superseded that revision with SP 800-63-4. Check the current revision before designing a system that must comply with a specific version.

## How authenticity is established

### Something you know, have, or are

Authentication evidence conventionally falls into three categories: something you know (a password or PIN), something you have (a smart card, hardware key, or phone), and something you are (a biometric such as a fingerprint). Combining categories gives multi-factor authentication, which is far more resistant to credential theft than a single password.

NIST SP 800-63B describes authenticator assurance levels and recommends rejecting known-compromised passwords, rate-limiting failed attempts, and allowing long passphrases and paste from password managers. It discourages arbitrary periodic password changes and composition rules that push users toward predictable patterns. These recommendations apply to the verifier — the system checking the claim — not just to the user.

### Credentials on a host

On Linux, local accounts and password hashes live in `/etc/passwd` and `/etc/shadow`; on Windows they live in the SAM database or in Active Directory. Pluggable Authentication Modules (PAM, a Linux framework that connects applications to authentication mechanisms) decide how a login is verified. SSH commonly uses public-key authentication: the server holds a public key, the client proves possession of the private key, and the private key never crosses the network.

Public-key authentication gives authenticity of both sides when host keys are verified. On first connection, SSH asks you to accept the server's host key. Blindly accepting it leaves you open to a man-in-the-middle attack, because you have no evidence you reached the real host.

```bash
# Example output on Ubuntu 24.04 (illustrative)
ssh-keygen -l -f /etc/ssh/ssh_host_ed25519_key.pub
# 256 SHA256:7sK9mQ2...labhost (ED25519)
```

`ssh-keygen -l` prints a fingerprint of a public key: a short digest that uniquely identifies it. `-f` names the file. Comparing the fingerprint against a trusted channel (an out-of-band confirmation from the server owner, for example) establishes host authenticity. The output includes the key size, the fingerprint, a comment, and the algorithm.

```bash
ssh-keyscan -t ed25519 192.168.56.10
# Example output (illustrative, lab host only)
# 192.168.56.10 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... 
```

`ssh-keyscan` retrieves a host key without logging in. Use it only on hosts you own or are authorised to examine; scanning arbitrary addresses is not appropriate. The retrieved key can be added to a known_hosts file after verification.

### Certificates and public-key infrastructure

A digital certificate is a signed statement that binds an identity (a hostname, person, or organisation) to a public key. A Certificate Authority (CA) issues the certificate after verifying the identity according to its policy. A relying party that trusts the CA can verify the signature and therefore believe the binding. This structure — CAs, certificates, revocation lists, and relying parties — is a public-key infrastructure (PKI).

TLS uses certificates to authenticate a server to a client and, optionally, the client to the server. Module 3 covers server configuration in [[TLS-Configuration]] and certificate lifecycle in [[Certificate-Management]]. The TLS handshake itself is documented in `01-Networking-Fundamentals/Protocols/TLS.md`.

On Linux you can inspect a certificate with OpenSSL:

```bash
# Example output (illustrative)
openssl x509 -in /etc/ssl/certs/lab-server.crt -noout -subject -issuer -dates
# subject=CN = lab-server.lab.local
# issuer=CN = Lab Internal CA
# notBefore=Nov 20 08:00:00 2026 GMT
# notAfter=Nov 20 08:00:00 2027 GMT
```

`x509` selects certificate handling; `-in` reads the file; `-noout` suppresses the encoded certificate; `-subject` and `-issuer` print who the certificate identifies and who signed it; `-dates` shows validity. A certificate whose issuer is not trusted, whose name does not match the host, or whose dates have expired fails authenticity even if its mathematics is sound.

On Windows, PowerShell lists certificates in a store:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Issuer, NotAfter
# Subject                      Issuer                    NotAfter
# -------                      ------                    --------
# CN=lab-server.lab.local      CN=Lab Internal CA        11/20/2027 8:00:00 AM
```

`Cert:\LocalMachine\My` is the local machine's personal certificate store. Auditing unexpected certificates matters because an attacker may install one to make a malicious service look legitimate.

### Signatures for artifacts

A signature over a file or package proves that the holder of a private key approved those exact bytes. Package managers verify signatures before installing, operating systems verify boot components, and code signing verifies software publishers. Verifying a signature is distinct from trusting the signer: you must already trust the key.

```bash
# Example output (illustrative)
gpg --verify package.tar.gz.sig package.tar.gz
# gpg: Signature made Mon 23 Nov 2026 08:14:02 UTC
# gpg:                using RSA key A1B2C3D4E5F6...
# gpg: Good signature from "Lab Signing Key <lab@lab.local>"
```

`gpg --verify` checks the signature file against the data. Look for "Good signature" and check which key made it; a valid signature from an unknown or untrusted key is not evidence of authenticity.

## Device and host identity

Machines need identities too. Common approaches include:

- Cryptographic host keys, as in SSH, where the key is generated on first boot and accepted by clients.
- Device certificates issued during manufacturing or enrolment, used by device management and network access control.
- Hardware roots of trust such as a TPM (Trusted Platform Module), which can hold keys that never leave the chip and provide measurements of the boot state.
- Attestation, where a host reports its measured boot state to a verifier that decides whether it is trustworthy enough to receive credentials or join a network.

These mechanisms matter because identity in a system is not always a person. A service account authenticating to a database is an identity, and so is a virtual machine calling a cloud API. Each needs credentials, rotation, and revocation.

## Authenticity versus authorisation

These two are frequently confused, and the distinction is essential.

Authenticity answers: who are you, and can we verify it? Authorisation answers: what are you allowed to do? Authentication normally happens first; authorisation uses the verified identity to make a decision.

| Question | Property | Typical mechanism | Failure example |
|---|---|---|---|
| Are you who you claim? | Authenticity | Password, key, certificate, signature | Attacker uses a stolen password |
| What may you do? | Authorisation | Permissions, roles, access control lists | Valid user can read every file on the host |

An attacker with a valid credential but excessive permissions passes authenticity and exploits weak authorisation. Conversely, a system that uses a shared account may authorise correctly in the abstract but cannot distinguish which person is acting, so authenticity is weak even though the permission bits are correct. Both failures appear in [[Principle-of-Least-Privilege]] and [[Accountability]].

> [!tip]+ A one-line test
>
> If the system can tell who is making a request but not whether the request should be allowed, the problem is authorisation. If it cannot reliably tell who is making the request, the problem is authenticity.

## Attacks against authenticity

- Credential theft: phishing, keylogging, or password reuse gives an attacker a valid identity.
- Impersonation and man-in-the-middle: an attacker presents a fake server or relays traffic. Unverified host keys and ignored certificate warnings make this possible.
- Replay: a captured authentication message is resent later. Nonces, timestamps, and challenge-response protocols prevent this.
- Key compromise: a stolen private key lets an attacker sign anything the real key holder could sign. Revocation and key rotation limit the damage.
- Certificate misuse: a CA that issues a certificate without proper verification undermines every relying party that trusts it.
- Weak proofing: an enrolment process that does not verify identity means the credential proves very little.

## Detection and mitigation

- Enforce multi-factor authentication for privileged and remote access.
- Verify host fingerprints and restrict which CAs are trusted.
- Monitor for failed logins, new credentials, unexpected certificates, and use of service accounts from unusual locations.
- Rotate and revoke credentials promptly when people leave or keys may have leaked.
- Use short-lived certificates or tokens where possible, so a stolen credential has a limited lifetime.
- Separate identity from authorisation in design, so a verified identity still faces a narrow, explicit permission check.

## Summary

Authenticity establishes that a person, host, or artifact is genuine. It rests on credentials, certificates, signatures, and hardware roots of trust, and it is distinct from authorisation, which decides what a verified entity may do. Weak authenticity makes every downstream control unreliable because the system is enforcing rules for the wrong identity.

## References

- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology, June 2017, updated March 2020; superseded by SP 800-63-4 in August 2025. Accessed 2026-11-23.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology, 2025. Accessed 2026-11-23.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — R. Shirey, IETF, August 2007. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [OpenSSH manual pages](https://man.openbsd.org/ssh) — OpenBSD Project, current. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
