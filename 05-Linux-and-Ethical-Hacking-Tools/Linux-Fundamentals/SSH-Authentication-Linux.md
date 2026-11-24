---
title: SSH Authentication on Linux
aliases:
  - SSH Keys Linux
  - sshd Authentication
tags:
  - linux
  - ssh
  - authentication
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSH Authentication on Linux

> [!info]+ Key idea
>
> SSH authentication on Linux proves a client's identity to the sshd daemon using passwords, public keys, or other methods, then establishes an encrypted session. Public-key authentication is preferred because it avoids transmitting reusable secrets and supports strong, revocable credentials.

## Introduction and purpose

Secure Shell, usually called SSH, is the standard way to access a Linux system remotely. It provides an encrypted channel over an untrusted network and a framework for authenticating both the server to the client and the client to the server. Authentication is the step that decides which user account the session will run as, so it is a direct extension of the Linux user model described in [[Users]] and [[Root-User]].

SSH supports several authentication methods. Password authentication sends a password over the encrypted channel, where sshd verifies it through PAM. Public-key authentication uses a private key held by the client and a public key stored in the user's `authorized_keys` file, proving possession without sending a secret. Other methods include host-based authentication, GSSAPI with Kerberos, certificates, and multifactor combinations.

The security of remote administration depends heavily on choosing and configuring these methods well. Password-only SSH is exposed to online guessing and credential stuffing. Key-based SSH with a strong private key and disabled password login removes that attack surface. This note connects to [[PAM]], [[Password-Management]], [[Login-Shells]], [[Root-User]], and the SSH hardening material in the security fundamentals part of this domain.

## How SSH authentication works

A simplified SSH connection proceeds in phases:

1. TCP connection is established, usually to port 22.
2. The two sides negotiate protocol version and cryptographic algorithms through the key exchange. They agree on symmetric encryption, message authentication, and key-exchange methods.
3. A Diffie-Hellman or elliptic-curve key exchange establishes a shared secret from which session keys are derived. The server proves possession of its host key, which the client checks against `known_hosts` or a certificate authority.
4. The user authentication phase begins. The client proposes methods, and the server accepts or rejects each according to its configuration.
5. On success, the server creates a session for the authenticated user, typically starting the user's login shell, as described in [[Login-Shells]].
6. The encrypted session carries interactive commands, file transfers, or port forwarding.

In public-key authentication, the client signs a challenge with the private key. The server verifies the signature using the corresponding public key from the user's `authorized_keys`. The private key never leaves the client. This is fundamentally stronger than a password because the secret is not transmitted and is not subject to offline guessing from intercepted traffic.

It is important to distinguish user authentication from host authentication. The server's host key proves that the client is talking to the intended server, protecting against man-in-the-middle attacks. The user's key proves identity to the server. Both are needed, and both can fail: accepting an unknown host key undermines the first, while a weak user key undermines the second.

## Practical: configuring key-based authentication

The following assumes Ubuntu 24.04 or Kali 2025.x. All examples use a lab VM and dummy credentials.

Generate a key pair on the client:

```bash
ssh-keygen -t ed25519 -C "alice@labvm"
```

Illustrative output:

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alice/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
```

Ed25519 is the recommended default because it is short, fast, and based on a well-studied elliptic curve. RSA with 3072 or 4096 bits is an alternative where Ed25519 is unavailable. The passphrase encrypts the private key at rest, so a stolen key file is not immediately usable. Use a passphrase in all but tightly controlled automation cases.

The command creates `~/.ssh/id_ed25519` (private, mode 600) and `~/.ssh/id_ed25519.pub` (public). Permissions matter: SSH refuses to use a private key that is group- or world-readable.

Copy the public key to the server:

```bash
ssh-copy-id alice@192.168.56.10
```

This appends the public key to `~/.ssh/authorized_keys` on the server and sets directory permissions. If the tool is unavailable, the manual equivalent is:

```bash
cat ~/.ssh/id_ed25519.pub | ssh alice@192.168.56.10 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```

Then fix permissions on the server:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

SSH is strict about these modes because a world-writable authorized_keys file would let any local user add a key.

Test the login:

```bash
ssh alice@192.168.56.10
```

Illustrative output on first connection:

```text
The authenticity of host '192.168.56.10 (192.168.56.10)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no)?
```

Verify the fingerprint through a trusted channel before accepting. After acceptance, the host key is stored in `~/.ssh/known_hosts`.

Use an SSH agent so the passphrase is entered once:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

The agent holds the decrypted key in memory and signs challenges on request, so the passphrase is not retyped for every connection. Forwarding the agent to a remote host is convenient but dangerous, because a root user on that host can use the forwarded agent to sign with your key. Disable agent forwarding unless needed.

> [!warning]+ Authorized use only
>
> Use SSH only against systems you own or have explicit permission to administer. Keep all testing inside a lab such as 192.168.56.0/24. Never use real credentials, never attempt to brute-force a third party's SSH service, and use dummy keys for labs.

## Server-side configuration

The sshd daemon reads `/etc/ssh/sshd_config`, with additional files often included from `/etc/ssh/sshd_config.d/`. Key settings include:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
AllowUsers alice bob
MaxAuthTries 3
X11Forwarding no
```

`PermitRootLogin no` blocks direct root login, forcing administrators to log in as a named user and then elevate with sudo, which preserves attribution. `PasswordAuthentication no` removes password guessing as an option. `PubkeyAuthentication yes` enables key login. `MaxAuthTries` limits attempts per connection. `AllowUsers` restricts which accounts may connect at all.

After changing the configuration, validate and restart:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

The `-t` flag tests syntax without applying changes, which prevents locking yourself out with a typo. Keep an existing SSH session open while testing a new configuration so you can revert if something goes wrong. On some systems the service is named `ssh` and on others `sshd`; check with `systemctl status ssh`.

Inspect authentication activity:

```bash
sudo tail -f /var/log/auth.log
```

Illustrative log lines include "Accepted publickey for alice from 192.168.56.10" and "Failed password for invalid user admin". On RHEL systems the log is `/var/log/secure`. These records are the primary detection source for SSH attacks.

## Security analysis

SSH authentication faces several threats:

- Online password guessing and credential stuffing against password-enabled servers.
- Theft of private keys from compromised clients, mitigated by passphrases and hardware tokens.
- Man-in-the-middle attacks, mitigated by verifying host keys or using certificates.
- Unauthorized key installation in `authorized_keys`, a common persistence technique after a compromise.
- Excessive reach through agent forwarding or SSH port forwarding.
- Weak key types or small key sizes, such as 1024-bit RSA or DSA, which are deprecated.

Detection commands on the server:

```bash
grep -E 'Accepted|Failed|Invalid user' /var/log/auth.log
find /home -name authorized_keys -exec ls -l {} \;
grep -R 'PermitRootLogin\|PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

The first reviews authentication events. The second inventories authorized keys and their permissions; unexpected keys are a strong persistence indicator. The third confirms the hardening settings actually in effect, since later include files can override earlier ones. Use `sshd -T` to see the effective configuration.

Remediation for a compromised key is to remove it from all `authorized_keys` files, revoke any certificates, and generate a new key pair. Remediation for password-enabled SSH is to distribute keys, verify key login works, then disable passwords. Remediation for root login is to create a named administrator account with sudo, verify it, then set `PermitRootLogin no`. These steps are expanded in the SSH hardening material in this domain. [[Privilege-Escalation-Misconfigurations]] discusses how SSH keys are used for persistence.

## Advanced: certificates, MFA, and multifactor policies

OpenSSH supports host and user certificates, where a trusted certificate authority signs keys. This removes the need to distribute `known_hosts` entries to every client and allows short-lived user certificates that expire automatically. In large fleets, certificates scale far better than static authorized keys, because revocation is handled by the CA rather than by editing every server.

Multifactor authentication can combine a public key with a one-time password or a hardware token. OpenSSH's `AuthenticationMethods` directive specifies required combinations, for example `publickey,password` to require both a key and a password. This mitigates the risk of a stolen key while retaining the benefits of key authentication. Integrating with PAM allows the second factor to be handled by modules such as `pam_google_authenticator` or a RADIUS client.

FIDO2 and hardware-backed keys deserve special mention. OpenSSH supports security-key-backed Ed25519 keys through `ssh-keygen -t ed25519-sk`. The private key cannot be extracted from the hardware device, so theft of the key file alone is insufficient; an attacker needs the physical token. This is one of the strongest practical options for administrative access.

The `authorized_keys` file supports options that restrict what a key can do. The `command=` option forces a specific command, `from=` limits source addresses, and `no-port-forwarding` disables forwarding. These are useful for automation keys and are a good example of least privilege applied to authentication. For example:

```text
from="192.168.56.0/24",no-pty,no-port-forwarding ssh-ed25519 AAAA... backup
```

This key can be used only from the lab network and cannot allocate a pseudo-terminal or forward ports.

Another advanced area is the interaction with centralized identity. Through SSSD and LDAP or Active Directory, SSH can authenticate users whose accounts are not local, with keys or certificates stored in the directory. PAM still handles the account and session stages, so expiry and access hours from the directory apply. [[PAM]] explains that integration.

## Host key management

Server identity is verified through host keys stored in `/etc/ssh/ssh_host_*` on the server and in `~/.ssh/known_hosts` on clients. When a server is reinstalled and its host keys change, clients warn about a possible man-in-the-middle attack. This is a genuine security signal and should not be dismissed automatically. The correct procedure is to verify the new key through a trusted channel, such as the cloud provider's console or an out-of-band management interface, before updating the client record.

For organizations with many hosts, maintaining `known_hosts` manually does not scale. OpenSSH supports DNS SSHFP records and certificates signed by a host certificate authority. With certificates, clients trust the CA and accept any host presenting a valid signed certificate, which removes per-host trust decisions and allows clean rotation. The same approach applies to user certificates, as discussed earlier.

The `StrictHostKeyChecking` client option controls behaviour with unknown hosts. Values of `yes` refuse unknown hosts, `ask` prompts, and `no` accepts automatically, which is convenient for ephemeral lab machines but unsafe in general. For lab automation against freshly created VMs, `StrictHostKeyChecking no` with `UserKnownHostsFile=/dev/null` is sometimes used, but it should never be applied to production hosts because it disables protection against server impersonation.

## Common SSH errors

`Permission denied (publickey,password)` means no authentication method succeeded. Check that the correct key is offered with `ssh -v`, that the public key is in the server's authorized_keys, and that file permissions are correct.

`Host key verification failed` means the server's host key does not match the stored record. Investigate before removing the old entry; a changed host key can indicate either a legitimate reinstall or an attack.

`Connection refused` means nothing is listening on the target port, or a firewall is dropping the connection. Check `systemctl status ssh` on the server and network reachability.

`Too many authentication failures` often occurs when an SSH agent offers many keys before the right one. Specify the key explicitly with `-i` or limit offerings with `IdentitiesOnly yes`.

`Authorized keys file permissions too open` or silent key rejection usually means `.ssh` is not mode 700 or authorized_keys is not mode 600. Fix with `chmod`.

## The relationship between sshd and PAM

OpenSSH delegates part of its decision-making to PAM when `UsePAM yes` is set, which is the default on Debian and Ubuntu. With this setting, sshd calls the PAM auth stack for password authentication and the account and session stacks regardless of the authentication method. This means account expiry, access-hour restrictions, resource limits, and session registration from [[PAM]] apply to SSH sessions. A locked password alone may not block key authentication, but an expired account is rejected at the PAM account stage even when a valid key is presented.

On RHEL systems, `UsePAM` is also normally enabled, but the PAM stack files are named `system-auth`, `password-auth`, and `sshd`, and their content differs from the Debian `common-*` files. Recognising this prevents applying Debian configuration advice to a RHEL host. When `UsePAM no` is set, PAM's account and session controls are skipped, so local account expiry may not be honoured by SSH. This is a meaningful hardening decision, not a cosmetic one.

The practical consequence for administrators is that SSH access is the product of sshd configuration, the user's account state, the contents of authorized_keys, and the PAM stack. A change to any of these can alter access. Testing from a second session before closing the first remains the safest procedure whenever SSH authentication settings are modified.

## Common mistakes and misconceptions

Generating a key without a passphrase means anyone who reads the key file can impersonate you.

Leaving `.ssh` or `authorized_keys` too permissive causes SSH to ignore the key or, worse, allows other local users to add their own.

Disabling password authentication before verifying key login works can lock you out remotely.

Accepting an unknown host key without verification defeats protection against man-in-the-middle attacks.

Assuming root login is safe because a strong password is set ignores the attribution benefits of named accounts.

Believing a locked password blocks SSH key login is wrong; key authentication does not use the password. This is why [[Account-Locking]] also requires key removal and account expiry.

## SSH configuration precedence

OpenSSH reads configuration from several locations, and the first value obtained for a keyword usually wins. On the server, `/etc/ssh/sshd_config` is read along with files in a directory specified by an `Include` directive, commonly `/etc/ssh/sshd_config.d/`. On Debian-based systems, cloud providers and packages may drop files there that set values such as `PasswordAuthentication`. This is why editing the main file and seeing no effect is a common frustration.

```bash
grep -R 'PasswordAuthentication\|PermitRootLogin' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'
```

Illustrative output:

```text
passwordauthentication no
permitrootlogin no
```

The `sshd -T` command prints the effective configuration after all includes are processed, which is the authoritative check. [[PAM]] explains the account-stage interaction, and [[Root-User]] explains why disabling root login matters.

On the client side, `/etc/ssh/ssh_config` and `~/.ssh/config` provide defaults, and command-line options override them. A `Host *` block near the end of the user file can override earlier specific settings if ordering is wrong, because OpenSSH uses the first obtained value. Check the effective client configuration with:

```bash
ssh -G example | grep -E '^(hostname|user|port|identityfile) '
```

Illustrative output shows the resolved values. This is useful when debugging a connection that behaves unexpectedly.

## Key rotation and revocation

Keys should be rotated when a user leaves, when a device is lost, or periodically for privileged accounts. Rotation means generating a new key, distributing the public part, verifying login, and removing the old public key from all authorized_keys files. Leaving the old key in place defeats the purpose. [[User-Deletion]] explains why SSH keys are a common oversight during offboarding.

In larger environments, certificates are easier to revoke than static keys. A short-lived user certificate expires automatically, and a compromised CA key can be replaced centrally. OpenSSH's certificate support is documented in the manual pages listed in the references. [[SSH-Authentication-Linux]] above introduced the concept. The `11-Identity-and-Access-Management/` domain covers the broader identity model.

## SSH hardening baseline

A reasonable baseline for a lab or server includes disabling root login, disabling password authentication once keys work, limiting authentication attempts, and restricting which users may connect:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
AllowUsers alice bob
```

After changing the file, validate and reload:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

Illustrative output is silent on success. Keep an existing session open while testing so a mistake can be corrected without losing access. [[Account-Locking]] explains why a locked password alone does not block key login, and [[Privilege-Escalation-Misconfigurations]] explains how unexpected authorized keys indicate compromise.

## Log messages worth knowing

Successful key authentication produces a line containing "Accepted publickey" with the user and source address. Failed passwords produce "Failed password", and attempts against nonexistent accounts produce "Invalid user". Repeated "Invalid user" entries from one address are a strong indicator of automated scanning. On Debian the file is `/var/log/auth.log`, and on RHEL it is `/var/log/secure`.

```bash
sudo grep -E 'Accepted|Failed|Invalid user' /var/log/auth.log | tail -20
```

Illustrative output shows recent events. Forwarding these logs off-host is important because a compromised root user can delete local files. [[Linux-Logging]] and [[Audit-Framework]] cover centralized logging. [[SSH-Authentication-Linux]] above listed additional detection commands.
## Summary

SSH authentication on Linux combines encrypted transport with user authentication through passwords, keys, or other methods. Public-key authentication with strong keys and passphrases is the preferred approach, and server settings such as disabling root login and password authentication remove common attack paths. Effective defence also requires host-key verification, careful authorized-keys management, log monitoring, and, where possible, certificates or multifactor authentication.

## References

- [ssh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ssh.1.html) — OpenBSD project, current. Accessed 2026-11-25.
- [sshd(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sshd.8.html) — OpenBSD project, current. Accessed 2026-11-25.
- [sshd_config(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sshd_config.5.html) — OpenBSD project, current. Accessed 2026-11-25.
- [ssh-keygen(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ssh-keygen.1.html) — OpenBSD project, current. Accessed 2026-11-25.
- [OpenSSH manual and documentation](https://www.openssh.com/manual.html) — OpenBSD project, current. Accessed 2026-11-25.
- [Mozilla SSH recommendations](https://infosec.mozilla.org/guidelines/openssh.html) — Mozilla, current. Accessed 2026-11-25.
