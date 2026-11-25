---
title: Identification and Authentication
aliases:
  - Identification and Authentication
  - Identity Proof
tags:
  - operating-system-security
  - access-control
  - identity
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Identification and Authentication

> [!info]+ Key idea
>
> Identification states who you claim to be; authentication proves that claim. An operating system first establishes an identity, then uses it for every later access decision, so a weak authentication step undermines all access control that follows.

## Introduction and purpose

Before a system can decide what you may do, it must know who you are. Identification is the act of presenting an identity, usually a user name or account name. Authentication is the act of proving that you are entitled to that identity, usually with a password, key, biometric, or token. The two steps are distinct: anyone can claim a name, but only the rightful user should pass the proof.

Operating systems treat authentication as the gateway to a session. A successful logon creates a security context, which is the set of identities and rights attached to the processes you start. Every later access check uses that context. If the gateway is weak, an attacker simply walks in and inherits all the rights of the legitimate user.

> [!note]+ Authentication versus authorization
>
> Authentication answers "who are you?" Authorization answers "what may you do?" A system can authenticate a user perfectly and still grant too much access if its authorization rules are wrong. Both must be correct. See [[Authorization]].

## Depth level 1: fundamentals

### Factors of authentication

Authentication methods are grouped by what they use.

- Something you know, such as a password or personal identification number.
- Something you have, such as a smart card, hardware key, or one-time code.
- Something you are, such as a fingerprint or face, called biometrics.

Using two or more factors is multi-factor authentication. It is stronger because an attacker must steal or guess more than one thing. A password plus a one-time code is a common example.

### Identifiers in operating systems

Linux uses a user name for humans and a numeric user ID (UID) for the kernel. A name is resolved to a number by files such as `/etc/passwd`. Windows uses a security identifier (SID), a unique value assigned when an account is created. Both systems also use groups to collect users. See [[Linux-UID-and-GID]], [[etc-passwd]], and [[Windows-SIDs]].

### The session

A session begins at successful authentication and ends at logoff. It holds the security context. On Linux the session is often managed by a display manager or a terminal login service. On Windows it is managed by Winlogon, a component that handles secure logon. See [[PAM-Architecture]] and `06-Windows-Security/` in this vault for Winlogon details.

## Depth level 2: technical internals

### Linux authentication flow

Linux separates authentication from the application through Pluggable Authentication Modules (PAM), a framework that lets administrators choose authentication methods without changing programs. A login program calls the PAM library, which reads configuration files and runs a stack of modules. Typical modules check the password, account status, and session setup. See [[PAM-Architecture]].

Password hashes are stored in `/etc/shadow`, a file readable only by root. For each user, the record contains a hashed password plus ageing fields. When a user types a password, the system hashes it with the stored salt and algorithm, then compares the result. The plaintext password is never stored. See [[etc-shadow]].

The diagram below shows the general flow on both systems.

```mermaid
flowchart TD
    A["User presents name and secret"] --> B["System resolves name to identity"]
    B --> C["Authentication module verifies secret"]
    C --> D{"Proof valid"}
    D -->|No| E["Log failure and deny session"]
    D -->|Yes| F["Build security context"]
    F --> G["Linux create credentials or Windows create logon session and token"]
    G --> H["Start user session"]
    H --> I["Record logon event in audit log"]
```

### Windows authentication flow

Windows authentication is handled by the Local Security Authority (LSA), a protected subsystem that verifies credentials and builds logon sessions. Interactive logon usually uses Kerberos (a ticket-based protocol) in a domain or NTLM (an older challenge-response protocol) in workgroup settings. After success, LSA creates a logon session and an access token that holds the user SID, group SIDs, and privileges. See [[Windows-Access-Tokens]] and `06-Windows-Security/` in this vault.

The credentials of logged-on users are held in LSASS, a privileged process. Attackers frequently target LSASS to steal credentials, which is why Credential Guard and protected process settings exist. This is a direct example of why authentication data needs access control of its own.

### From identity to access check

The output of authentication is a security context, not a decision. On Linux the context is the credentials structure of the first process. On Windows it is the primary access token. Child processes inherit the context, so one authentication can cover an entire session. See [[Process-Credentials-Linux]] and [[Windows-Access-Tokens]].

## Depth level 3: security analysis

### Threats to authentication

- Password guessing, where an attacker tries many candidate secrets.
- Credential stuffing, where passwords leaked from another site are tried.
- Phishing, where a user is tricked into entering a secret at a fake prompt.
- Token theft, where a session token or ticket is stolen and replayed.
- Shoulder surfing and keylogging, which capture the secret as it is entered.

### Defensive controls

Rate limiting and account lockout slow guessing. Multi-factor authentication blocks stolen passwords. Salted, slow password hashes make offline cracking expensive. Transport encryption protects secrets in transit. Logging and alerting catch patterns such as many failures from one address.

> [!warning]+ Lockout tradeoff
>
> Aggressive account lockout can be turned into a denial of service: an attacker deliberately fails many times to lock a legitimate user out. Balanced policies lock after a moderate number of attempts and use exponential delays. Document the chosen policy.

### Weak hashes and offline attack

If an attacker reads the password hash file, they can test guesses offline at high speed. Modern systems use deliberately slow hash functions such as Argon2, scrypt, or bcrypt with a per-user salt. Older formats such as DES-based crypt are fast and unsafe. Linux configurations select the algorithm through PAM and the shadow file format. See [[etc-shadow]].

### Detection

Authentication events are high-value audit records. Linux records them through PAM and the audit subsystem. Windows writes event IDs for successful and failed logons in the Security log. A spike in failures, logons at unusual hours, or logons from unexpected locations deserve investigation. See [[Accounting-and-Auditing]] and [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab for the Bash commands and a Windows evaluation virtual machine for the PowerShell commands.

### Linux identity and authentication settings

```bash
# Show your current login identity and the last logon time
whoami
lastlog -u alice

# Display password ageing policy for a user
chage -l alice

# Show the PAM configuration for the login service
cat /etc/pam.d/login
```

- `whoami` prints the effective user name.
- `lastlog -u alice` shows the most recent logon for user alice, based on the lastlog database. The `-u` flag selects a user.
- `chage -l alice` lists password ageing information such as last change date, expiry, and warning period. The `-l` flag means list.
- `cat /etc/pam.d/login` prints the PAM stack used by console login. Each line names a module type, a control flag, and a module path.

Expected output for `chage -l` is a set of labelled date lines. For `lastlog` you will see a table with a username and a time or the word "Never". Reading PAM configuration needs no special rights. Do not edit it without a snapshot. See [[PAM-Architecture]].

### Windows identity and logon events

```powershell
# Show the current identity
whoami

# List recent failed and successful logon events from the Security log
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625
} -MaxEvents 10 | Select-Object TimeCreated, Id, ProviderName
```

- `whoami` prints the current Windows user in domain form.
- `Get-WinEvent` reads Windows event logs. `-FilterHashtable` selects a log by name and event IDs. ID 4624 is a successful logon and 4625 is a failed logon.
- `-MaxEvents 10` limits the result to ten records so the command stays quick.
- `Select-Object TimeCreated, Id, ProviderName` prints three columns from each event.

Reading the Security log usually requires administrator rights or membership in the Event Log Readers group. Expected output is a short table. If you see "No events were found", the audit policy may not log logons, or the log may have been cleared. On a domain-joined machine, successful logons are common; on a standalone lab, logon events appear at each interactive sign-in. See [[Accounting-and-Auditing]].

## Depth level 5: advanced topics

### Passwordless and modern authentication

Many organisations are moving away from passwords. Hardware security keys use public-key cryptography so no shared secret is stored on the server. Certificate-based logon uses a private key held on a smart card or trusted platform module. Biometrics with platform authenticators store templates locally and release a signed assertion rather than the biometric data. These methods resist phishing and credential stuffing because there is no reusable secret to steal.

### Kerberos in outline

Kerberos is a network authentication protocol that uses tickets issued by a trusted key distribution centre. A user obtains a ticket-granting ticket after proving identity, then requests service tickets for individual services. Tickets have limited lifetimes, which reduces replay. Windows uses Kerberos as its default domain protocol. The protocol is described in RFC 4120 and in Microsoft documentation.

### Authentication in containers and automation

Services and automated jobs cannot type passwords. They use API tokens, service accounts, or short-lived certificates managed by a secret store. The security principle is the same: present an identity, prove it, and receive a scoped context. Short-lived credentials limit the value of a leak. See `11-Identity-and-Access-Management/` in this vault.

### Hardware roots of trust for authentication

A Trusted Platform Module can hold a key that never leaves the chip. Signing operations happen inside the hardware, so malware cannot copy the key. Windows Hello uses this pattern to bind credentials to a device. The same hardware can attest to boot state before releasing a key, linking authentication to platform integrity. See `02-Boot-Security/` in this vault.

## Linux and Windows authentication compared

The two operating systems solve the same problem with different components. Knowing the mapping helps you read documentation from either vendor.

| Aspect | Linux | Windows |
|---|---|---|
| Configuration framework | PAM stacks in `/etc/pam.d` | LSA and authentication packages |
| Account database | `/etc/passwd` and `/etc/shadow` | SAM database or Active Directory |
| Password hash location | `/etc/shadow` | SAM or domain controller |
| Default network protocol | Varies, often Kerberos via PAM | Kerberos in a domain, NTLM in a workgroup |
| Resulting security context | Process credentials | Logon session and access token |
| Credential cache | Various, for example Kerberos tickets in a cache | LSASS memory and ticket cache |

Both systems ultimately produce a context that the kernel uses for access checks. The difference is in the path to that context. Linux favours small pluggable modules that can be rearranged; Windows centralises the work in protected subsystems. Neither approach is strictly stronger; their security depends on configuration and patching. See [[PAM-Architecture]] and [[Windows-Access-Tokens]].

### A note on biometrics

Biometrics are convenient but not secret. A fingerprint can be left on a surface, and a face can be photographed. For that reason, biometric systems should not store a raw template that can be replayed. Good designs keep the template in secure hardware and release only a signed result when a match occurs. Treat biometrics as a way to unlock a local key, not as a password sent to a server. When a biometric method fails, a strong fallback such as a hardware key is better than a plain password.

## The logon session lifecycle

A logon session is more than a single moment. Understanding its stages helps you see when identity is fixed and when it can change.

1. Credential collection. The system prompts for a secret or accepts an assertion from an identity provider. In a graphical logon, a trusted component called a credential provider gathers the input through a secure path so that other programs cannot read it.
2. Verification. The authentication package checks the secret against the account database or contacts a domain controller. A hash comparison or a ticket exchange happens here.
3. Context creation. On success, the system builds a logon session. Windows calls LSA to create a token that records the user SID, group SIDs, and privileges. Linux sets up the first process credentials and, in many distributions, opens a PAM session that may mount a home directory or set resource limits.
4. Session use. Applications inherit the context. On Windows, each new process gets a copy of the primary token unless an explicit token is supplied. On Linux, child processes inherit credentials through process creation and may change them only through controlled system calls. See [[Process-Credentials-Linux]].
5. Teardown. At logoff, the session is destroyed, tickets and cached credentials are discarded, and an event is written. Lingering tokens are a security problem, so robust systems clear them on screen lock and logout.

Several properties are fixed at stage three. Windows tokens record group membership at logon, so a later group change does not alter an existing token. This is why an administrator often asks a user to sign out and back in after adding a group. Linux resolves some group information more dynamically, but a long-running service may still cache identity. Knowing which stage freezes which attribute saves hours of confusion during troubleshooting.

> [!note]+ Impersonation within a session
>
> A server thread can temporarily adopt a client's identity through impersonation. This is useful when a service must access resources on behalf of many clients, but it demands careful checking. The thread must verify the client's rights before acting, or it becomes a confused deputy. See [[Subjects-and-Objects]].

## Common mistakes and misconceptions

- Treating a user name as proof of identity. A name is only a claim.
- Storing passwords in plaintext or with a fast hash. Use a slow salted function.
- Believing multi-factor authentication is unbreakable. Session tokens can still be stolen after a successful logon.
- Forgetting to log failed attempts. Failures are often the first sign of an attack.

## Summary

Identification claims an identity and authentication proves it. Linux uses PAM and shadow hashes; Windows uses LSA with Kerberos or NTLM. Success produces a security context that drives every later access check. Strong factors, slow salted hashes, rate limiting, and careful logging protect the gateway.

## References

- [PAM(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pam.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Windows authentication](https://learn.microsoft.com/en-us/windows/security/identity-protection/) — Microsoft. Accessed 2026-11-25.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://doi.org/10.6028/NIST.SP.800-63b-4) — NIST. Accessed 2026-11-25.
- [[Authorization]]
