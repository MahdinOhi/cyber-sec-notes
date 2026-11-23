---
title: Secure Shell (SSH) as a Cryptographic Protocol
aliases:
  - SSH Protocol Cryptography
  - SSH Key Exchange
tags:
  - cryptography
  - protocol
  - ssh
  - key-exchange
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Shell (SSH) as a Cryptographic Protocol

> [!info]+ Key idea
>
> SSH is a layered protocol that first builds an encrypted and integrity-protected transport using an authenticated Diffie-Hellman exchange, then authenticates the user over that already-secure channel. The cryptography lives mainly in the transport layer, where the exchange hash binds the negotiated algorithms, host key, and Diffie-Hellman values into every derived key.

## Purpose and scope of this note

SSH (Secure Shell) replaced cleartext remote login tools such as Telnet and rlogin with an encrypted, authenticated alternative. The general protocol, its port numbers, its three-layer architecture, and its everyday administrative use belong in the networking note at `01-Networking-Fundamentals/Protocols/SSH.md`. Deployment and monitoring of SSH in defended networks belong in `03-Network-Security/`. This note explains only the cryptographic machinery: how keys are exchanged, how the server is authenticated, how session keys are derived, how packets are protected, and what fails when the primitives are misconfigured.

The cryptographic core is standardised in RFC 4251 (architecture), RFC 4252 (user authentication), RFC 4253 (transport layer), and RFC 4254 (connection layer), all published in 2006. Later RFCs add specific algorithms: RFC 4419 for Diffie-Hellman group exchange, RFC 5656 for elliptic-curve Diffie-Hellman, RFC 8332 for RSA signatures with SHA-2, and RFC 8731 for the ChaCha20-Poly1305 cipher. The widely used `curve25519-sha256` key exchange is specified in an IETF working-group draft rather than a final RFC, which is a good example of implementations deploying a construction before the standards process finishes. OpenSSH is the dominant implementation, and its extensions are often deployed before they are standardised.

## Architecture, participants, and cryptographic boundaries

Three participants appear in a typical session: the client, the server, and an operator who manages keys and policy on both. The protocol separates concerns into three layers. The transport layer negotiates algorithms, performs key exchange, authenticates the server host key, and produces a secure byte stream. The user authentication layer runs inside that stream and proves the user's identity. The connection layer multiplexes the stream into channels for shells, commands, forwarded connections, and subsystems such as SFTP.

The cryptographic boundary is the transport layer. Everything above it sees a pipe that already provides confidentiality, integrity, and server authentication. This design matters because user authentication messages, including passwords, are never exposed to the network even if the user authentication method itself is weak.

```mermaid
flowchart LR
    A["Application layer: shell, SFTP, forwarding"] --> B["Connection layer RFC 4254: logical channels"]
    B --> C["Authentication layer RFC 4252: user proof inside the pipe"]
    C --> D["Transport layer RFC 4253: KEX, host key, encryption, MAC"]
    D --> E["TCP port 22: untrusted network"]
```

The diagram shows that trust is cumulative. The connection layer does not perform cryptography of its own. It relies on the transport layer to have already completed key exchange and host authentication before any channel is opened.

## Message sequence and the exchange hash

A connection begins with a TCP handshake and a cleartext version exchange, for example `SSH-2.0-OpenSSH_9.6`. Each side then sends a KEXINIT packet containing ordered name-lists for key exchange, server host key, encryption, MAC, compression, and languages. The client's order expresses preference; the server selects the first algorithm on the client list that it also implements.

The key exchange itself uses Diffie-Hellman or elliptic-curve Diffie-Hellman. Both sides generate ephemeral key pairs, exchange public values, and compute a shared secret $K$. The server signs a hash of the whole negotiation with its long-term host key. That hash, called the exchange hash $H$, is defined in RFC 4253 as:

$$
H = \text{HASH}(V_C \parallel V_S \parallel I_C \parallel I_S \parallel K_S \parallel e \parallel f \parallel K)
$$

Here $V_C$ and $V_S$ are the client and server version strings, $I_C$ and $I_S$ are the two KEXINIT payloads, $K_S$ is the server's host key public blob, $e$ and $f$ are the client and server ephemeral Diffie-Hellman public values, and $K$ is the shared secret. Concatenation is denoted by $\parallel$. Because $H$ covers the algorithm lists, an attacker cannot strip a strong algorithm from the list without changing the hash and invalidating the server's signature.

The first exchange hash becomes the session identifier. Later rekeys produce new values of $H$ but keep the original session identifier, which is used as input to user authentication signatures so that a signature cannot be replayed into a different connection.

```mermaid
flowchart TD
    A["TCP connect and version banners"] --> B["KEXINIT: ordered algorithm name-lists"]
    B --> C["Exchange ephemeral DH public values e and f"]
    C --> D["Compute shared secret K and exchange hash H"]
    D --> E["Server signs H with its long-term host key"]
    E --> F["Derive six keys from K, H and session ID"]
    F --> G["Encrypted transport begins"]
    G --> H["User authentication, then channel open"]
```

The server signature over $H$ is the single most important authentication event in SSH. If the client does not verify that signature against a trusted host key, the entire protocol provides no protection against an active man in the middle, even though the encryption is strong.

## Cryptographic primitives and key derivation

SSH is algorithm-agile. A modern configuration uses curve25519-sha256 for key exchange, ed25519 for the host key and user keys, chacha20-poly1305 or aes256-gcm for encryption, and no separate MAC because those ciphers are AEAD constructions. Older configurations used diffie-hellman-group14-sha256, rsa-sha2-512, aes256-ctr, and hmac-sha2-512.

From $K$ and $H$, SSH derives separate keys for each direction of travel. RFC 4253 specifies the following pattern, where the letter identifies the purpose and the direction is client to server or server to client:

$$
K_{\text{key}} = \text{HASH}(K \parallel H \parallel \text{letter} \parallel \text{session ID})
$$

The letters are A and B for client-to-server and server-to-client encryption keys, C and D for the corresponding initial IVs, and E and F for the corresponding MAC keys. Deriving two full sets prevents an attacker from using a key guessed in one direction to attack the other. If the hash output is shorter than the required key, the construction is extended with additional hashes of $K \parallel H \parallel \text{letter} \parallel \text{previous output}$, as described in the RFC.

AEAD ciphers such as chacha20-poly1305@openssh.com use a different, implementation-specific key derivation defined by the OpenSSH specification: four keys are derived for the two directions, and the packet sequence number contributes to the nonce. This avoids reusing a nonce across directions or after rekeying.

## The binary packet protocol, encryption, and integrity

Each SSH packet has a 4-byte packet length, a 1-byte padding length, a payload, random padding, and an optional MAC. Padding is at least 4 bytes and is chosen so that the total packet length is a multiple of the cipher block size, or of 8 bytes for stream ciphers. Random padding frustrates traffic analysis by hiding the exact payload length within a small range.

Every packet is associated with a 32-bit sequence number that starts at zero and increases monotonically. The sequence number is not transmitted. It is included in the MAC computation and, in many cipher modes, used to construct the nonce or initialisation vector. Because the sequence number is implicit and never repeats within a rekey interval, an attacker cannot reorder packets without causing MAC failure.

Integrity is provided either by a separate HMAC over the unencrypted packet, with the sequence number included, or by the authentication tag of an AEAD cipher. When a separate MAC is used, encryption and MAC are independent primitives, and the encrypt-then-MAC ordering matters. OpenSSH's modern AEAD modes combine both operations and are preferred because they remove the risk of padding-oracle style mistakes.

Rekeying is triggered by a byte or packet limit, commonly configured as 1 GB of data or one hour, whichever comes first. A rekey performs a fresh Diffie-Hellman exchange and discards the old keys, giving SSH forward secrecy across rekey boundaries. The sequence number resets to zero after a rekey, which is why strict KEX handling matters.

## Authentication, trust model, and identity

Server authentication rests on the host key. On first contact, the client records the host key and its fingerprint in `known_hosts`. On later contacts it compares the presented key with the stored value. This is trust on first use: the first connection is trusted without cryptographic proof. Organisations can replace this with a SSH certificate authority that signs host keys, allowing clients to trust a CA public key instead of thousands of individual host keys. RFC 6187 describes X.509 certificates in SSH, although OpenSSH certificates are more common in practice.

User authentication runs after the encrypted transport exists. The public key method signs a structure containing the session identifier and the authentication request with the user's private key. The private key never leaves the client, and the signature cannot be replayed into another session because the session identifier differs. Password authentication sends the password inside the encrypted pipe; it is protected from sniffing but remains guessable, so rate limiting and key-only policies are preferred. Other methods include keyboard-interactive, hostbased, GSSAPI, and WebAuthn-backed SK keys such as `sk-ed25519`.

The trust model is therefore decentralised by default. There is no global directory and no certificate authority unless the operator deploys one. The client trusts whatever host key it recorded first, and the server trusts whatever public keys an administrator placed in `authorized_keys`. Compromise of the SSH agent on a client can let an attacker use loaded keys without extracting them, which is why agent forwarding should be disabled unless explicitly needed.

## Replay protection and freshness

SSH has three distinct freshness mechanisms. First, the sequence number prevents packet replay and reordering within a connection. Second, the session identifier binds user authentication signatures to one specific transport session. Third, ephemeral Diffie-Hellman values mean that recording a session does not allow later decryption, even if a long-term host key is eventually stolen.

There is no standalone nonce in the user authentication request, but the session identifier serves the same role because it is derived from fresh random Diffie-Hellman contributions from both parties. During rekeying, the new exchange hash is not used as the session identifier; keeping the original value ensures that authentication bindings remain stable for the life of the connection.

## Security assumptions

SSH assumes that the client's random number generator produces unpredictable ephemeral keys, that the host key private material stays on the server, that the hash and signature algorithms are collision-resistant and unforgeable, and that the client correctly verifies the host key signature. It also assumes that the version and KEXINIT exchange cannot be modified without being reflected in $H$. This last assumption was challenged in practice, as described below.

The protocol does not hide who is connecting or when, does not hide IP addresses, and does not provide perfect forward secrecy for the user's long-term authentication key. It does provide forward secrecy for session content because of ephemeral Diffie-Hellman.

## Common attacks and protocol weaknesses

Algorithm downgrade is the classic protocol-level concern. Because the algorithm lists travel in cleartext before $H$ is computed, an active attacker who can modify those packets can try to remove strong algorithms. The exchange hash normally detects this, but only if the client insists that the server's selected algorithm was actually present in its own list and if the signature check is strict.

The Terrapin attack, published in 2023 as CVE-2023-48795, exploited a flaw in how sequence numbers were handled around the end of key exchange. By injecting and dropping certain early packets, an attacker could truncate the sequence number space without changing $H$, breaking integrity guarantees for the first bytes of the encrypted stream. The fix, known as strict KEX, resets sequence numbers at key exchange and forbids non-KEX packets before the exchange completes. OpenSSH 9.6 and later implement it, and peers must both support it to gain full protection.

Other practical weaknesses are mostly configuration failures. Deprecated host key algorithms such as ssh-dss and RSA with SHA-1 should be disabled. Small Diffie-Hellman groups, notably group1 with 768 bits, are vulnerable to precomputation and downgrade. Weak passwords defeat public key policy if password authentication remains enabled. Unverified host keys make the entire exchange vulnerable to an active impostor. Agent forwarding turns a compromised remote host into a client-key oracle.

## Defensive configuration and practical implementation

A hardened server prefers modern algorithms and removes legacy ones. The following excerpt illustrates the relevant directives in `/etc/ssh/sshd_config`:

```text
HostKey /etc/ssh/ssh_host_ed25519_key
KexAlgorithms curve25519-sha256,diffie-hellman-group16-sha512
HostKeyAlgorithms ssh-ed25519,rsa-sha2-512
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowAgentForwarding no
RekeyLimit 1G 1h
```

Each directive narrows the algorithm set to primitives with strong security margins. The `etm` MAC suffix means encrypt-then-MAC, which authenticates the ciphertext rather than the plaintext. `RekeyLimit` bounds the amount of data protected by one set of keys.

The client can inspect its own capabilities and negotiate settings with the following commands:

```bash
ssh -Q cipher
ssh -Q kex
ssh -Q key
ssh -vvv -o PreferredAuthentications=publickey user@host.example
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519
ssh-keyscan -t ed25519 host.example
```

The `-Q` queries list algorithms compiled into the local OpenSSH build. The verbose handshake output shows the actual algorithm selection and host key fingerprint, which is the practical way to confirm that policy is taking effect. `ssh-keygen -a 100` increases the number of bcrypt rounds applied to the private key passphrase, slowing offline guessing if the key file is stolen.

## Worked walkthrough of one key exchange

It is worth following a single exchange in slow motion, because the relationships between the values are easy to lose in a list of names. Suppose the client offers `curve25519-sha256` first and the server supports it. Both sides generate a random 32-byte scalar, clamp it as required by X25519, and compute a public value from the base point. They exchange those public values in cleartext. Each side then multiplies its own private scalar by the other's public value, producing the same 32-byte shared secret $K$. An observer sees the two public values but cannot compute $K$ without solving the elliptic-curve discrete logarithm problem.

The client and server now assemble $H$. They concatenate the two version strings, the complete KEXINIT payloads, the server's host key blob, the client's ephemeral public value, the server's ephemeral public value, and $K$. Hashing that byte string with SHA-256 gives a 32-byte digest. The server signs this digest with its Ed25519 host key and sends the signature plus its host key in the KEX reply. The client checks three things in order: that the host key matches the one recorded for this hostname, that the signature verifies under that host key, and that the algorithm chosen by the server appears in the client's own offer. Only then does it accept $K$.

Key derivation follows the lettered pattern. Taking the letter A as an example, the client-to-server encryption key is $\text{SHA256}(K \parallel H \parallel \text{"A"} \parallel S)$, where $S$ is the session identifier, equal to the first $H$. The server-to-client key uses B, and the IV and MAC keys use C through F. If a 32-byte key is required and SHA-256 yields exactly 32 bytes, no extension is needed. For a 64-byte key, the construction hashes $K \parallel H \parallel \text{"A"} \parallel S$ and then hashes $K \parallel H \parallel \text{"A"} \parallel$ that first result, concatenating the two outputs. This is the general extension rule in RFC 4253.

The session identifier deserves special attention. It is fixed at the first key exchange and never changes, even after rekeying. User authentication signatures include it, which is what prevents an attacker from recording a valid public-key authentication message from one connection and replaying it in another. The exchange hash, by contrast, changes on every rekey. Keeping the two concepts separate is a common stumbling block when reading packet traces.

## Rekeying, sequence numbers, and strict KEX

Rekeying replaces the transport keys without dropping the connection. One side sends a KEXINIT, the other replies, and a fresh Diffie-Hellman exchange occurs inside the existing encrypted stream. At a defined point the new keys take effect for both directions, and the packet sequence number resets to zero. The exchange hash from the rekey is not adopted as the session identifier.

The reset of the sequence number is precisely where Terrapin caused trouble. Because the sequence number contributes to the MAC and to the nonce, an attacker who could make one side reset earlier than the other could insert packets whose effects were not covered by the expected MAC checks. Strict KEX closes this by forbidding any non-KEX packets between KEXINIT and NEWKEYS, and by resetting sequence numbers at a well-defined boundary. Both peers must implement it. A deployment that has upgraded only the server still has a vulnerable client side.

The practical lesson is that protocol upgrades are not complete until every participant supports the fix. This pattern recurs elsewhere in the vault: TLS downgrade defenses, DNSSEC algorithm rollover, and OAuth redirect validation all depend on both ends enforcing the new rule.

## Comparing SSH and TLS at the cryptographic level

Both SSH and TLS use ephemeral Diffie-Hellman, a transcript hash, and symmetric AEAD encryption, but they differ in trust anchors and in where authentication happens. TLS usually authenticates the server with an X.509 certificate chains and optionally the client with a second certificate. SSH authenticates the server with a host key recorded on first use and the user with a key or password inside the tunnel. TLS authenticates before application data; SSH authenticates the server before encryption starts and the user only after the tunnel exists. TLS derives one set of traffic secrets from a structured HKDF schedule; SSH derives six values from a hash of the shared secret and the exchange hash.

| Property | SSH transport | TLS 1.3 |
|---|---|---|
| Server identity | Host key with trust on first use | X.509 certificate chain |
| Client identity | Inside encrypted channel | Optional certificate during handshake |
| Key derivation | Hash of shared secret and exchange hash | HKDF with labeled stages |
| Algorithm negotiation | Ordered name-lists in KEXINIT | Cipher suites and extensions |
| Forward secrecy | Ephemeral DH per exchange and rekey | Ephemeral DH by default |

The table is a summary only. The detailed mechanics of TLS are in [[TLS-1.3]] and the handshake note in this module.

## Relationship to the rest of the vault

The packet and channel mechanics are covered in `01-Networking-Fundamentals/Protocols/SSH.md`. The related transport security model is explained in [[Introduction-to-TLS]] and [[TLS-1.3]]; the key exchange primitives are derived in [[X25519]] and [[Ed25519]]; the MAC and AEAD constructions are covered in [[HMAC]] and [[AEAD]]. Monitoring and hardening SSH in production belongs in `03-Network-Security/`, and credential handling belongs in `06-Operating-System-Security/`.

## References

- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — IETF, 2006. Accessed 2026-11-24.
- [RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252) — IETF, 2006. Accessed 2026-11-24.
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-24.
- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254) — IETF, 2006. Accessed 2026-11-24.
- [RFC 4419: Diffie-Hellman Group Exchange for the Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4419) — IETF, 2006. Accessed 2026-11-24.
- [RFC 8332: Use of RSA Keys with SHA-256 and SHA-512 in SSH](https://www.rfc-editor.org/rfc/rfc8332) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8731: The ChaCha20-Poly1305 Cipher for SSH](https://www.rfc-editor.org/rfc/rfc8731) — IETF, 2020. Accessed 2026-11-24.
- [OpenSSH Protocol Documentation](https://www.openssh.com/specs.html) — OpenSSH Project, current. Accessed 2026-11-24.
