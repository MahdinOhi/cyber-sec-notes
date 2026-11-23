---
title: Lab - SSH Host Key Verification
aliases:
  - SSH Host Key Fingerprint Lab
tags:
  - cryptography
  - protocols
  - lab
  - ssh
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - SSH Host Key Verification

> [!info]+ Key idea
>
> SSH host keys are the server's identity. Verifying their fingerprints out of band is what stops a machine-in-the-middle from impersonating a host, even before any password or user key is used.

## Lab Title

Generating local SSH host keys, verifying their fingerprints, recording them in a known_hosts file, and observing the warning produced when a host key changes.

## Objective

Create a local SSH server with dummy host keys, compute and compare fingerprints, connect with strict host-key checking, and simulate a changed host key to see how the client reacts.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- generate Ed25519 and RSA host keys for a local server;
- compute SHA-256 and MD5 style fingerprints of a host key;
- explain the role of the known_hosts file;
- distinguish `StrictHostKeyChecking=yes` from `accept-new` and `no`;
- describe when a changed host key is benign and when it indicates an attack;
- avoid disabling host-key verification as a routine fix.

## Prerequisites

- Module 5 notes on [[SSH]] and general key-verification concepts.
- An OpenSSH client and server available locally.

## Required Software

- OpenSSH 8.x or newer (`ssh`, `sshd`, `ssh-keygen`, `ssh-keyscan`)
- Python 3.11+ for fingerprint demonstration
- A Linux or macOS environment is assumed; Windows PowerShell can use the OpenSSH client with adjusted paths

## Environment Setup

```bash
mkdir -p ~/crypto-lab/ssh-hostkey
cd ~/crypto-lab/ssh-hostkey
ssh -V
```

## Initial State

No host keys exist yet. The lab creates keys under the local directory and runs `sshd` on a high port bound to 127.0.0.1. No real credentials are used.

## Step-by-Step Procedure

1. Generate dummy Ed25519 and RSA host keys.
2. Print their fingerprints and record the Ed25519 fingerprint as the expected value.
3. Start a local `sshd` on port 2222 with an isolated configuration.
4. Attempt a connection with strict checking before the key is recorded, and observe failure.
5. Record the key in a lab known_hosts file and connect successfully using key-based authentication with a dummy client key.
6. Replace the host key and observe the host-key-changed warning.
7. Stop the server and clean up.

## Commands and Code

Generate the host keys:

```bash
ssh-keygen -q -t ed25519 -N '' -f host_ed25519_key -C 'lab host key'
ssh-keygen -q -t rsa -b 3072 -N '' -f host_rsa_key -C 'lab rsa host key'
ssh-keygen -lf host_ed25519_key.pub
ssh-keygen -lf host_rsa_key.pub -E md5
```

The empty passphrase is acceptable only because these are disposable lab keys on loopback. Production host keys must be protected; see [[Key-Storage]].

Create an isolated server configuration file `sshd_config_lab`:

```text
Port 2222
ListenAddress 127.0.0.1
HostKey /absolute/path/to/host_ed25519_key
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile /absolute/path/to/authorized_keys
StrictModes no
PidFile /absolute/path/to/sshd_lab.pid
UsePAM no
```

Replace `/absolute/path/to` with the actual directory. Generate a dummy client key and authorise it:

```bash
ssh-keygen -q -t ed25519 -N '' -f client_key -C 'lab client key'
cp client_key.pub authorized_keys
chmod 600 client_key authorized_keys
```

Start the server:

```bash
/usr/sbin/sshd -f sshd_config_lab -D
```

In a second terminal, attempt a strict connection before the host key is known:

```bash
ssh -i client_key -p 2222 \
  -o StrictHostKeyChecking=yes \
  -o UserKnownHostsFile=./known_hosts_lab \
  -o BatchMode=yes \
  localhost true
```

Expected result is a failure with a message that the host key could not be verified. Now record the fingerprint obtained earlier:

```bash
echo "localhost ssh-ed25519 $(cut -d' ' -f2 host_ed25519_key.pub)" > known_hosts_lab
ssh -i client_key -p 2222 \
  -o StrictHostKeyChecking=yes \
  -o UserKnownHostsFile=./known_hosts_lab \
  -o BatchMode=yes \
  localhost 'echo ssh-lab-ok'
```

Fingerprints can also be computed in Python from the base64 key blob:

```python
import base64, hashlib
line = open("host_ed25519_key.pub").read().split()
blob = base64.b64decode(line[1])
print("SHA256 fingerprint:", base64.b64encode(hashlib.sha256(blob).digest()).decode().rstrip("="))
print("key type:", line[0].decode())
```

This matches the output of `ssh-keygen -lf` for the default fingerprint format.

## Expected Output

Illustrative output from a local run:

```text
256 SHA256:9mN0vV6dQ1sT8cXrZ2yH3pL4kF5gJ7wE6uA0bC3dO host_ed25519_key.pub (ED25519)
ssh-lab-ok
SHA256 fingerprint: 9mN0vV6dQ1sT8cXrZ2yH3pL4kF5gJ7wE6uA0bC3dO
```

The fingerprint string is specific to the generated key and will differ in your run. The important observation is that the Python value matches the `ssh-keygen` value for the same key.

When the host key is replaced, the client reports:

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!                 @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

The warning is the client refusing to continue, which is the desired behaviour.

## Technical Explanation

SSH authenticates the server using a long-lived host key. On first connection the client receives the host key and a signature over the exchange hash, proving that the server holds the corresponding private key. The client then records the key in `known_hosts`. On later connections it compares the presented key with the recorded one.

Fingerprints are short digests of the public key blob that humans can compare. A SHA-256 fingerprint is the base64-encoded hash of the base64-decoded key blob with trailing padding removed. An MD5 fingerprint is an older format retained for compatibility.

The host-key check is independent of user authentication. Even with a perfect client key or password, connecting to an unverified host means sending credentials to whoever controls that address. This is why `StrictHostKeyChecking=yes` matters.

A changed host key can be benign, for example after a server rebuild, but it can also mean an active attack. The correct response is to verify the new fingerprint through a channel independent of the connection, not to delete the old line automatically.

## Mathematical Explanation

The host key signature covers the exchange hash $H$, which includes the client and server ephemeral public values, the host key, and the shared secret:

\[
\sigma = \text{Sign}_{sk_{\text{host}}}(H)
\]

The client verifies with the recorded public key. Because $H$ binds the ephemeral Diffie-Hellman values to the host identity, an attacker who substitutes their own key exchange cannot reuse a captured signature. This combination of host authentication and ephemeral key exchange gives SSH its server-authentication and forward-secrecy properties.

## Security Analysis

The lab is isolated on loopback with dummy keys, so a compromised key has no value. The production lesson is that trust-on-first-use is a real trust decision. If the first connection is intercepted, the attacker's key is recorded and all later connections appear normal.

Mitigations include distributing host keys through configuration management, publishing fingerprints through an independent channel, and using certificate-based host authentication for large fleets. Never set `StrictHostKeyChecking=no` globally; `accept-new` is a reasonable convenience for ephemeral lab hosts but still accepts the first key without independent verification.

## Verification

Confirm four outcomes. First, a strict connection before recording the key fails. Second, the Python fingerprint equals the `ssh-keygen` fingerprint. Third, a strict connection after recording succeeds. Fourth, replacing the host key causes the client to refuse the connection. Record the exact warning text in your notes.

## Common Errors

- `Permission denied (publickey)` means the client key is not in `authorized_keys` or file permissions are too permissive. Use `chmod 600` on private keys.
- `Could not resolve hostname localhost` is unlikely locally but can happen with a broken hosts file; use 127.0.0.1 and add an IP SAN style entry if needed.
- The server fails to start because the configuration file contains relative paths. Use absolute paths for host keys, the PID file, and authorized keys.
- A fingerprint mismatch between Python and `ssh-keygen` usually means the wrong key file was read or line splitting failed.

## Troubleshooting

Run `sshd -t -f sshd_config_lab` to validate the configuration. Use `ssh -vvv` to see the exact point of failure. Check that port 2222 is free and that `sshd` is running as a user allowed to read the host keys.

## Cleanup

Stop the server using the PID file:

```bash
kill $(cat sshd_lab.pid)
rm -f host_ed25519_key* host_rsa_key* client_key* authorized_keys known_hosts_lab sshd_config_lab sshd_lab.pid
cd ~
```

## Knowledge Check

1. Why does host-key verification matter even when user authentication is strong?
2. What does a host key fingerprint represent?
3. What are two possible explanations for a changed host key?
4. Why is `accept-new` weaker than verifying a fingerprint out of band?

Answers: (1) without it, credentials can be sent to an impostor; (2) a short digest of the public key blob used for human comparison; (3) a legitimate server rebuild or an active impersonation attempt; (4) it records whatever key is presented on first contact, including an attacker's.

## References

- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-24.
- [RFC 4255: Using DNS to Securely Publish Secure Shell (SSH) Key Fingerprints](https://www.rfc-editor.org/rfc/rfc4255) — IETF, 2006. Accessed 2026-11-24.
- [RFC 8731: Secure Shell (SSH) Host Key and Host Certificate Algorithms Using Ed25519](https://www.rfc-editor.org/rfc/rfc8731) — IETF, 2020. Accessed 2026-11-24.
- [OpenSSH ssh-keygen manual](https://man.openbsd.org/ssh-keygen) — OpenBSD project, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
