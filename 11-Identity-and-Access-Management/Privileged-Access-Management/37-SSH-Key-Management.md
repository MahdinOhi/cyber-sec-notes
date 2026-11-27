---
title: SSH Key Management
module: Identity and Access Management
category: Privileged Access Management
difficulty: intermediate
tags:
  - privileged-access-management
  - ssh
  - keys
  - linux
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenSSH documentation
  - IETF RFC 4252
  - NIST
---

# SSH Key Management

> [!info]+ Key idea
>
> SSH key management is the lifecycle of generating, distributing, storing, rotating, and revoking the keys that authenticate SSH access. A well-managed key gives one identity access to one set of hosts for a defined period, and every access is traceable to a person or service.

> [!warning]+ Authorized practice only
>
> All examples use a local lab host and synthetic users such as `alice` and `svc_deploy`. Never copy a private key from a real system into notes or examples. Protect private keys with passphrases and restrict file permissions.

## Introduction

Secure Shell (SSH) is the standard protocol for remote administration of Linux and network devices. Public-key authentication is preferred over passwords because a private key is harder to guess and is not sent over the network. But a private key is a bearer credential. Whoever holds it can authenticate as the identity. Key management is therefore a privileged access concern.

Poor SSH key management causes real incidents. Keys are copied between hosts, shared among administrators, left unencrypted, and never rotated. A key created for a one-off task years ago may still grant access. Because keys do not expire by default, old access silently persists.

This note covers key algorithms, generation, passphrases, authorized keys, host keys, the SSH agent, rotation, revocation, and SSH certificates. Related controls are in [[26-Secrets-Protection|Secrets Protection]] and [[38-Secret-Rotation|Secret Rotation]].

## SSH Public-Key Authentication Basics

SSH uses asymmetric cryptography. Each user has a key pair:

- The private key is secret and stays with the owner.
- The public key is placed in the `authorized_keys` file of the target account.

During authentication, the server sends a challenge. The client signs it with the private key. The server verifies the signature with the stored public key. The private key never crosses the network. The user authentication protocol is specified in RFC 4252.

> [!note]+ The public key is not secret
>
> A public key can be shared freely. It is the private key that must be protected. Never place a private key in a repository, a note, or a shared directory.

### Key Algorithms

- Ed25519 is a modern elliptic curve algorithm with short keys and strong security. It is the preferred choice for new keys.
- RSA is widely compatible. Use at least 3072 bits, and 4096 bits where compatibility allows.
- ECDSA is supported but less preferred than Ed25519.
- DSA is obsolete and should not be used.

For new lab keys, choose Ed25519.

## Generating Keys Safely

```bash
# Purpose: generate an Ed25519 key pair for a synthetic lab user.
# Prerequisites: OpenSSH client installed; local lab host.
# Dependencies: ssh-keygen from the openssh-client package.
# Security: the passphrase is entered interactively, never hardcoded.
ssh-keygen -t ed25519 -a 100 -C "alice@lab" -f ~/.ssh/id_ed25519_lab
```

Explanation of flags:

- `-t ed25519` selects the Ed25519 algorithm.
- `-a 100` sets the number of key derivation rounds used when the private key is encrypted, increasing resistance to offline guessing.
- `-C "alice@lab"` adds a comment that identifies the key's owner and purpose.
- `-f` sets the output path.

The command prompts for a passphrase. Expected output includes a key fingerprint and a randomart image. Common errors include a file that already exists, which ssh-keygen will ask to overwrite. Code validation: `NOT_TESTED`.

> [!important]+ Always use a passphrase
>
> An unencrypted private key is a plaintext credential. Anyone who copies the file can authenticate as the owner. Use a passphrase and store it in a password manager, not in a note.

### File Permissions

```bash
# Purpose: enforce safe permissions on the SSH private key.
# Prerequisites: the key generated above.
# Security: prevents other local users from reading the key.
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_lab
chmod 644 ~/.ssh/id_ed25519_lab.pub
```

Explanation: `700` on the directory allows only the owner to enter it. `600` on the private key prevents group and other access. `644` on the public key is safe because it is not secret. Expected result: `ls -l` shows the correct modes. Common errors: ssh refuses to use a key whose permissions are too open. Code validation: `NOT_TESTED`.

## Installing the Public Key

The public key is appended to the target account's `authorized_keys` file.

```bash
# Purpose: install a public key for the synthetic user alice on a lab host.
# Prerequisites: access to alice's account on the lab host.
# Dependencies: ssh-copy-id from openssh-client, or manual copy.
# Security: only the public key is copied; no private key leaves the client.
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub alice@lab-host-01
```

Explanation: `ssh-copy-id` connects to the lab host and appends the public key to `~/.ssh/authorized_keys`. Expected output is a message reporting the number of keys added. Common errors include password authentication being disabled before the key is installed. Code validation: `NOT_TESTED`.

For manual installation, append the public key text to `~/.ssh/authorized_keys` and set its mode to `600`.

### Restricting Authorized Keys

OpenSSH supports options before the key in `authorized_keys`. These limits are powerful:

```text
from="192.168.56.10",no-pty,no-port-forwarding ssh-ed25519 AAAA... alice@lab
```

Explanation: `from=` restricts the source address. `no-pty` prevents an interactive shell. `no-port-forwarding` blocks forwarding. The key data is shown as a placeholder and must be replaced with a real public key in the lab. Expected effect: the key works only from the listed address and only for non-interactive commands. Limitations: source restrictions depend on the remote address seen by the server, which can be affected by NAT. Code validation: `NOT_TESTED`.

## Server Hardening

The SSH daemon configuration file is `/etc/ssh/sshd_config`. A hardened lab baseline includes:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice svc_deploy
MaxAuthTries 3
LoginGraceTime 30
AuthorizedKeysFile .ssh/authorized_keys
```

Explanation of each directive:

- `PermitRootLogin no` prevents direct root login. Administrators sign in as a named user and elevate with sudo.
- `PasswordAuthentication no` removes password guessing as an option. Enable this only after key access is verified.
- `PubkeyAuthentication yes` allows key-based login.
- `AllowUsers` limits which accounts can sign in.
- `MaxAuthTries` limits attempts per connection.
- `LoginGraceTime` limits how long authentication can take.
- `AuthorizedKeysFile` fixes where public keys are read from.

Apply with `sshd -t` to test syntax, then restart the daemon. Expected result: key login works, password login fails. Common errors include locking yourself out by disabling passwords before confirming key access. Code validation: `NOT_TESTED`.

## The SSH Agent

The SSH agent holds decrypted private keys in memory so a passphrase is entered once per session.

```bash
# Purpose: load a lab key into the agent and list loaded keys.
# Prerequisites: ssh-agent running in the shell session.
# Dependencies: ssh-add from openssh-client.
# Security: the key is decrypted only in agent memory.
ssh-add ~/.ssh/id_ed25519_lab
ssh-add -l
```

Explanation: `ssh-add` prompts for the passphrase and loads the key. `ssh-add -l` lists fingerprints of loaded keys. Expected output is a fingerprint line. Common errors include an agent that is not running, reported as a connection error. Security consideration: agent forwarding to a remote host can allow that host to use your keys. Enable it only where needed. Code validation: `NOT_TESTED`.

## Rotation and Revocation

### Rotating a Key

1. Generate a new key pair with a new comment that includes the date.
2. Install the new public key on all authorized hosts.
3. Verify that the new key authenticates successfully.
4. Remove the old public key from `authorized_keys` on every host.
5. Delete the old private key from the client and from any agent.

This overlap sequence prevents an outage. See [[38-Secret-Rotation|Secret Rotation]] for the general pattern.

### Revoking a Key promptly

Remove the public key from every `authorized_keys` file. For larger fleets, use configuration management to distribute the change. A stolen private key remains usable until the corresponding public key is removed. There is no global revocation list in basic SSH.

### SSH Certificates

OpenSSH supports certificates that solve the distribution problem. A certificate authority (CA) signs a user's public key with a validity period and principal list. Hosts trust the CA public key. A short-lived certificate removes the need to update every host when a key is added or revoked.

```bash
# Purpose: sign a lab user public key with an SSH CA for 8 hours.
# Prerequisites: a lab CA key stored securely, not on a regular workstation.
# Dependencies: ssh-keygen with certificate support.
# Security: the CA private key must be protected at rest and in an offline store.
ssh-keygen -s /secure/lab_ca -I alice_lab -n alice \
  -V +8h ~/.ssh/id_ed25519_lab.pub
```

Explanation: `-s` names the CA private key. `-I` sets a certificate identity for logging. `-n` lists the principals, here the synthetic user `alice`. `-V +8h` limits validity to eight hours from signing. Expected output is a signed certificate file with a `-cert.pub` suffix. Limitations: the CA key path is illustrative; in a real lab store the CA key offline and restrict access. Code validation: `NOT_TESTED`.

Servers trust the CA by setting `TrustedUserCAKeys` in `sshd_config`. This is a strong model for temporary privileged access because access expires automatically.

## Inventory and Auditing

Maintain an inventory of keys: owner, purpose, hosts, creation date, and last rotation. Review it on a schedule. Remove keys for departed users and forgotten projects.

Audit host keys as well. `known_hosts` records the public keys of hosts you have connected to. A changed host key can indicate a man-in-the-middle attack or a legitimate rebuild. Verify out of band before accepting a changed key.

```bash
# Purpose: show fingerprints of known host keys for review.
# Prerequisites: existing known_hosts entries for lab hosts.
# Security: read-only; no secrets displayed.
ssh-keygen -lf ~/.ssh/known_hosts
```

Explanation: `ssh-keygen -lf` prints fingerprints and algorithms for known hosts. Expected output is one line per host key. Limitations: hashed hostnames appear as hashes. Code validation: `NOT_TESTED`.

## Common Mistakes and Misconceptions

- Sharing one private key among several administrators. This destroys accountability.
- Using keys without passphrases.
- Leaving old keys authorized after rotation.
- Enabling agent forwarding on untrusted hosts.
- Disabling password authentication before verifying key access.
- Using obsolete key algorithms such as DSA or short RSA keys.
- Ignoring host key changes.

## Relationship to Other Controls

SSH keys are secrets, so protection follows [[26-Secrets-Protection|Secrets Protection]]. Rotation follows [[38-Secret-Rotation|Secret Rotation]] and [[09-Password-Rotation|Password Rotation]]. Short-lived certificates implement [[05-Just-in-Time-Access|Just-in-Time Access]] and [[40-Temporary-Privileged-Access|Temporary Privileged Access]]. Key login replaces password login described in the Authentication domain; see `Authentication/15-SSH-Public-Key-Authentication.md` by path. sudo elevation after login is covered in [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]].

## Key Generation Internals

When ssh-keygen creates an Ed25519 key, it derives a private key from random seed material and a passphrase-derived encryption key. The `-a` option controls the number of key derivation rounds applied to the passphrase. More rounds make offline guessing of a stolen encrypted key slower. This is why the lab example uses `-a 100`.

The public key is derived mathematically from the private key. It cannot be used to recover the private key, which is why it can be shared. The comment attached to a key has no cryptographic meaning. Use it to record the owner, purpose, and creation date so that an inventory is possible.

Entropy at generation time matters. Generate keys on a trusted machine with a working random number generator. Avoid generating privileged keys in a container or an environment where randomness may be weak. Do not generate a key on a host you do not trust, because the private key could be copied during creation.

## authorized_keys Options in Detail

OpenSSH supports options before the key in an authorized_keys entry. These are enforced by the server. Common options include `from` to restrict source addresses, `no-pty` to prevent an interactive shell, `no-port-forwarding` to block forwarding, `no-agent-forwarding` to prevent use of the agent, and `command` to force a specific command.

Use these options for automation keys. A backup script key should not allow a pty or port forwarding. A monitoring key should be restricted to a single command. A deployment key should be restricted to a known source address. These restrictions limit what an attacker can do with a stolen key.

Source restrictions have limits. The address seen by the server may be affected by network address translation. A key used from a jump host will appear to come from the jump host, not from the operator's workstation. Test restrictions in the lab and document the expected source.

## Server Hardening Line by Line

The hardened configuration in this note uses several directives. `PermitRootLogin no` forces administrators to sign in as a named user, which makes logs meaningful. Elevation then happens through sudo, covered in [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]]. `PasswordAuthentication no` removes password guessing entirely, so key hygiene becomes critical. `PubkeyAuthentication yes` enables key login. `AllowUsers` limits the accounts that can sign in. `MaxAuthTries` and `LoginGraceTime` limit the opportunity for automated guessing.

Before disabling passwords, confirm that every authorized user has a working key. Keep an out-of-band path to the console in case the configuration is wrong. Test with `sshd -t` before restarting the daemon. A broken configuration can lock out all remote access.

For high-value hosts, add `AllowGroups` so membership in an administrative group is required. This lets you use group membership as the single control point for access changes. Combine it with just-in-time group membership from [[40-Temporary-Privileged-Access|Temporary Privileged Access]] for time-bounded access.

## SSH Certificate Authority Design

A certificate authority changes the trust model. Instead of distributing every public key to every host, you distribute the CA public key once. The CA signs user keys with a principal list and a validity period. Hosts trust any key signed by the CA for a matching principal.

Design the CA as a Tier 0 asset. Store the CA private key offline or in a hardware-backed store. Use a separate CA for user certificates and host certificates. Limit who can sign. Log every signing operation with the principal and validity period.

Short validity is the main benefit. An eight-hour certificate expires at the end of a workday. A stolen private key is useless after expiry unless the attacker can get it signed again. This implements just-in-time access without touching every host. Test the full lifecycle in the lab: sign, use, expire, and confirm denial.

## Key Inventory Template

Maintain a record for every privileged key. A useful template includes the key fingerprint, algorithm, owner, purpose, authorized hosts, creation date, last rotation, passphrase owner, and a review date. The fingerprint identifies the key without exposing secret material.

Review the inventory quarterly. Remove keys for users who have left and keys associated with retired projects. Compare the inventory with the authorized_keys files on hosts. Any key present on a host but absent from the inventory is a finding. Configuration management can automate this comparison.

## Migrating from Passwords to Keys

Migration should be gradual. First, deploy keys alongside passwords and confirm that all administrators can authenticate. Second, enforce key-only authentication for a small group of lab hosts. Third, expand to all hosts. Fourth, disable password authentication. Fifth, remove any temporary accounts created for the migration.

During the transition, watch for failed logons and helpdesk tickets. An administrator who cannot authenticate may fall back to an insecure path unless you prevent it. Keep a documented break-glass procedure in the lab, following [[03-Shared-and-Break-Glass-Accounts|Shared and Break-Glass Accounts]].

## Common Errors and Their Meaning

The error `Permissions 0644 for private key are too open` means the private key is readable by group or other users. Fix it with `chmod 600`. The error `No such file or directory` for a public key means the path is wrong or the file was not created. A denial after installing a key often means the server configuration does not point to the expected authorized_keys file. A host key warning means the server identity changed, which may be a legitimate rebuild or an interception attempt. Verify out of band before accepting it.

## Extended Lab Scenarios

Work through these scenarios in the lab to make the controls concrete.

First, generate two keys for the same synthetic user with different comments. Install only one on the lab host. Confirm that the other key is denied. This shows that the public key on the server is what matters, not the comment. Then remove the installed key and confirm that access stops immediately. This demonstrates the revocation model: removing the public key is the revocation.

Second, add a source restriction to an authorized_keys entry using the lab host address. Confirm that authentication works from the allowed address and fails from another lab address. Then remove the restriction and confirm the difference. Note that a source restriction is only as strong as the address the server sees.

Third, create a short-lived certificate with the lab CA and use it to authenticate. Wait for expiry and confirm that authentication fails even though the underlying private key is unchanged. This is the clearest demonstration of why certificates implement just-in-time access. Then sign a new certificate and confirm access returns.

Fourth, load a key into the agent and enable agent forwarding on a lab host. From that host, connect to a second lab host using the forwarded agent. Observe that the second host can use your key without having the private key. This is useful for legitimate multi-hop administration and dangerous on an untrusted host. Disable forwarding and confirm the difference.

Fifth, change the host key on a lab server by regenerating it. Observe the warning on the client. Practice verifying the new fingerprint out of band before accepting it. This builds the habit that prevents man-in-the-middle acceptance.

## Questions Practitioners Ask

Should every administrator have a separate key? Yes. A shared key destroys attribution. If two people use one key, logs cannot tell them apart. Use one key per person per role, and record the owner.

Is an unencrypted key ever acceptable? Only for a non-interactive automation identity on a tightly controlled host, and even then a passphrase is preferable. For human administrators, an unencrypted private key is a credential that anyone with file access can use.

How often should keys rotate? At least annually for administrative keys, and immediately when a private key may have been exposed, when an administrator leaves, or when a role changes. Short-lived certificates remove the calendar problem.

What is the safest way to distribute a public key? Through configuration management or an approved channel that records the change. The public key is not secret, but an unauthorized public key is a backdoor. Treat authorized_keys as a security-sensitive file and monitor changes to it.

Why does ssh refuse my key with a permissions error? Because the private key is readable by group or other users. Set the private key to mode 600 and the `.ssh` directory to mode 700. This is a deliberate safety check, not an inconvenience.


## Final Review Points

An SSH private key is a bearer credential with no built-in expiry. That single fact explains most of the management burden. Because it does not expire, you must track it, restrict it, rotate it, and revoke it. Because it is a bearer credential, anyone holding it can use it. Passphrases, file permissions, and source restrictions are the practical protections.

The strongest design is a short-lived certificate issued by a protected authority. It removes the need to update every host when access changes and makes expiry automatic. The authority becomes a Tier 0 asset, so protect it accordingly. Where certificates are not possible, maintain a rigorous inventory and rotate keys on a schedule.

Remember the two trust directions. User keys authenticate people to hosts. Host keys authenticate hosts to people. Neglecting host keys allows interception even when user keys are perfect. Verify changed host fingerprints out of band.

In the lab, practice the full lifecycle at least once: generate, install, restrict, use, expire or revoke, and confirm denial. Record each step with the fingerprint rather than the key value. The fingerprint identifies a key without exposing anything secret.


A final lab hint: when you revoke a key, remove its public key from every authorized_keys file where it was installed, not just the one host you remember. A key copied to several hosts during a project is a common source of lingering access. Keep the inventory you built as the checklist for revocation, and confirm with a connection attempt from the client after removal. A key that still authenticates somewhere means the cleanup is incomplete. Do this in the isolated lab until the habit is automatic, because a missed host is invisible until an attacker finds it.

## Summary

SSH keys are powerful bearer credentials. Use Ed25519 with passphrases, restrict file permissions, install only public keys on servers, harden the daemon, and keep an inventory. Rotate by installing the new key before removing the old one. SSH certificates with short validity are the strongest model because access expires automatically.

## References

- [OpenSSH: ssh-keygen manual](https://man.openbsd.org/ssh-keygen) — OpenBSD. Accessed 2026-11-27.
- [OpenSSH: sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD. Accessed 2026-11-27.
- [OpenSSH: ssh-add manual](https://man.openbsd.org/ssh_add) — OpenBSD. Accessed 2026-11-27.
- [IETF RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252) — IETF. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Mozilla: OpenSSH server configuration recommendations](https://infosec.mozilla.org/guidelines/openssh.html) — Mozilla. Accessed 2026-11-27.
