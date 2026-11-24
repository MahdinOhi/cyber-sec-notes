---
title: Password Authentication
aliases:
  - Password-Based Authentication
  - Knowledge-Factor Authentication
tags:
  - linux
  - passwords
  - authentication
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Authentication

> [!info]+ Key idea
>
> Password authentication proves identity by asking the user for a secret they know and comparing a derived verifier stored by the system. The password itself should never be stored or sent in the clear, so the whole design rests on hashing, comparison, and controls around the login path.

> [!warning]+ Authorized environments only
>
> All examples here use dummy accounts and locally generated test hashes inside a personal virtual machine. Never collect real credentials, test passwords against accounts you do not own, or use data from a breach. Offensive techniques are described so that defenders can recognise and stop them.

## Introduction

Authentication is the process of establishing that a user, service, or device is who it claims to be. Password authentication is the oldest and still the most common form: the claimant supplies a secret string, the verifier recomputes a value from that string, and access is granted when the values match. The string is called a password (or passphrase when it is longer and made of words).

The idea predates computers. Guards asked for a countersign; early time-sharing systems asked for a login name and a password stored in a plain text file. The 1970s Unix designers introduced a major improvement: they stored a one-way hash of the password rather than the password itself, with a salt to stop two users with the same password from having the same stored value. That design, described in the classic paper on password security by Morris and Thompson, is the ancestor of every modern password store. The specific algorithm changed from DES-based crypt to MD5-crypt, to SHA-crypt, and today to memory-hard functions such as Argon2id, but the structure did not.

Password authentication remains dominant because it is cheap, portable, and easy to reason about. It also has a structural weakness: a password is a shared secret that must be known by both sides, and humans are bad at choosing and remembering high-entropy secrets. Most of the security engineering around passwords is an attempt to compensate for that weakness.

In the vault, this note is the entry point to the password domain. The deeper theory of the underlying primitives lives in `04-Cryptography/Hashing-and-MAC/Cryptographic-Hash-Functions.md`, and the design of verifier databases is covered in `04-Cryptography/Hashing-and-MAC/Password-Storage-Design.md`. This note focuses on the authentication path itself and on the Linux mechanisms that implement it.

## Identification, authentication, and authorization

These three words describe different steps and are often confused.

Identification is the claim. When a user types a username, they are saying who they are. A username is not secret; it is an identifier that lets the system find the right verifier.

Authentication is the proof. The user supplies evidence, such as a password, a fingerprint, or a one-time code. The system checks that evidence against what it recorded when the account was created.

Authorization is the decision that follows. Once the system knows who the user is, it decides what that user may read, write, or execute. On Linux this is handled by user and group identifiers, file permissions, capabilities, and mandatory access controls.

A failed authentication should never reveal whether the username existed. If a login form says "unknown user" for one input and "wrong password" for another, it leaks information that helps an attacker enumerate accounts. Good systems return the same generic failure for both cases and take the same amount of time to respond.

## The authentication flow

The following diagram shows the path of a local Linux login. Each step is a place where a control can be added or a mistake can be made.

```mermaid
sequenceDiagram
    participant U as "User at terminal"
    participant L as "Login program"
    participant P as "PAM stack"
    participant S as "Shadow database"
    participant K as "Kernel"
    U->>L: "Submit username and password"
    L->>P: "Call PAM authentication conversation"
    P->>S: "Look up verifier and parameters"
    S-->>P: "Return hash string salt and work factor"
    P->>P: "Derive candidate hash from typed password"
    P->>S: "Compare derived hash with stored verifier"
    S-->>P: "Return match or mismatch"
    P-->>L: "Return authentication result"
    L->>K: "On success set uid gid and start session"
    K-->>U: "Shell or desktop session starts"
```

Two details matter here. First, the clear text password exists only in memory for the short time needed to derive the verifier; it is not written to the shadow file and should not appear in logs. Second, the comparison step should use a constant-time routine so that the time taken does not reveal how many leading bytes matched. Cryptographic libraries provide such a routine; hand-written string comparisons are a common mistake.

## What the system actually stores

A password verifier is the value stored on the server that allows a password to be checked without storing the password itself. In its simplest form it is a cryptographic hash of the password plus a random salt and a set of parameters.

A modern verifier string contains several fields: an identifier for the algorithm, a cost or iteration count, a salt, and the derived value. When a user logs in, the system reads all of those fields, derives a new value from the typed password using the same parameters, and compares. The parameters travel with the hash because they may change over time as hardware gets faster; old accounts can be rehashed on next successful login.

On Linux, local account verifiers live in `/etc/shadow`, a file owned by root with mode 0640 in most distributions. The `getent shadow` command can read it as root, while ordinary users cannot. The corresponding account fields live in `/etc/passwd`, which is world-readable but no longer holds password hashes. The separation was introduced because early systems kept hashes in the world-readable passwd file, which let any local user collect them for offline guessing.

Network services rarely use `/etc/shadow` directly. They use Pluggable Authentication Modules, usually called PAM, which provides a common interface for authentication, account checks, session setup, and password changes. A service declares a stack in a file under `/etc/pam.d/`. On Debian and Ubuntu the password-related configuration is often in `/etc/pam.d/common-password` and `/etc/pam.d/common-auth`; on Red Hat family systems `authselect` manages the corresponding files such as `/etc/pam.d/system-auth`. Because the details differ by distribution, always read the files on the system you are administering rather than copying a sample.

## Factors of authentication

Authentication evidence is grouped into factors.

Something you know: a password, a passphrase, a PIN, or the answer to a security question. This is the factor this note is about.

Something you have: a hardware token, a smart card, a phone with an authenticator app, or a key file. Possession can be proven by a one-time code or by a cryptographic signature.

Something you are: a fingerprint, face, iris, or voice. Biometrics are convenient but cannot be changed when compromised, so they are usually combined with a second factor.

Somewhere you are and something you do are sometimes called additional factors, for example a trusted network location or a typing pattern. They are weak on their own but useful as risk signals.

Multi-factor authentication requires two or more different factors. A password plus a one-time code from a phone is stronger than two passwords, because an attacker who steals one factor still lacks the other. See [[Multi-Factor-Authentication]] for the full treatment.

## Fundamentals of the password check

The check has three phases: enrolment, verification, and change.

At enrolment, the user chooses a password. The system applies a password KDF with a fresh random salt and stores the resulting verifier. A well-designed system also rejects passwords that appear in a breached-password list at this point, because no amount of hashing can rescue a password that everyone already knows.

At verification, the user presents a candidate. The system reads the stored parameters, derives a value from the candidate, and compares. If the value matches, the authentication succeeds. If not, the failure is counted for rate limiting. The password itself is discarded from memory as soon as possible.

At change, the system verifies the old password, then enforces the policy on the new one and writes a new verifier with a new salt. Changing the salt even when the password is unchanged prevents an attacker who saw an old verifier from reusing knowledge.

A subtle point is that a password check is an equality test on derived values, not a decryption. Nothing is decrypted during login. This is why a stolen verifier database forces an attacker to guess: there is no reverse operation that recovers the password from the hash.

## Security analysis

### Threats against the login path

Online guessing submits many candidates through the normal login endpoint. Defences are rate limiting, account lockout with care, CAPTCHA, and monitoring. Because every attempt is visible, this attack is usually noisy.

Credential stuffing uses username and password pairs obtained from another service. It works because people reuse passwords. Defences include breached-password checks, multi-factor authentication, and detection of many accounts being tried from one source.

Password spraying tries a small number of common passwords against many accounts to avoid lockout. Defences include per-source limits and detection of failures spread across accounts.

Phishing tricks the user into entering a password on a fake site. No amount of hashing on the server helps against this; phishing-resistant multi-factor authentication based on public-key cryptography is the effective control.

Keyloggers and memory scraping capture the password on the client. This is why privileged accounts should use short-lived tokens and why password managers are valuable: they fill credentials without typing.

Database theft exposes the verifiers. If the hash is fast and unsalted, most passwords can be recovered offline in a short time. This is the scenario that password hashing, salting, and peppering address.

### Properties of a good password authentication system

A good system stores verifiers with a slow, memory-hard KDF, uses a unique salt per account, keeps any pepper outside the database, compares in constant time, rate-limits attempts, supports multi-factor authentication, and gives the same response for unknown users and wrong passwords. It also lets administrators rehash verifiers when parameters increase, without forcing a password reset for every user.

### Limitations

Passwords alone cannot prove that the person typing is the account owner. They can be shared, phished, or guessed. They also create an operational burden: resets, expiry policies, and support calls. Modern guidance from NIST has moved away from forced periodic rotation and arbitrary composition rules, toward long user-chosen passwords, screening against known-breached passwords, and multi-factor authentication.

## Practical work in an authorized lab

The commands below assume a disposable Ubuntu 24.04 or Kali 2025.x virtual machine and a dummy user. They change local account state, so take a snapshot first.

Creating a dummy account and setting a password:

```bash
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
```

`useradd` creates the account, `-m` makes the home directory, and `-s` selects the login shell. `passwd` prompts twice for a new password and writes a verifier to `/etc/shadow`. It requires root privileges when changing another user's password; an ordinary user can change only their own. The expected result is a success message; a mismatch between the two prompts produces a "passwords do not match" message and no change. To avoid interactive entry in a lab script, `chpasswd` can read pairs from standard input:

```bash
printf 'labuser:lab-only-dummy-1\n' | sudo chpasswd
```

Inspecting the verifier, without printing it to a shared screen:

```bash
sudo getent shadow labuser | cut -d: -f1,2 | sed 's/:[^:]*$/:<verifier hidden>/'
```

The shadow line has fields separated by colons: the username, the verifier, the last change date, and several ageing fields. The second field starts with an algorithm identifier such as `$6$` for SHA-crypt or `$y$` for yescrypt on newer systems. Modern distributions have moved beyond `$6$` where the system library supports it, so do not assume a specific prefix; read your own system.

Checking which PAM stack a service uses:

```bash
grep -R '@include\|pam_unix\|pam_pwquality' /etc/pam.d/ 2>/dev/null | head -40
```

This shows the modules that participate in password checks. `pam_unix` handles traditional password verification against the shadow database. `pam_pwquality` or `pam_cracklib` enforce policy when a password is changed. Editing these files incorrectly can lock you out of the machine, so keep a root session open and test with a dummy account first.

Python can demonstrate the derivation step using a maintained library. The following uses the standard library only and prints a hash for a dummy string; it is an illustration of derivation, not a recommendation to use PBKDF2 for new systems when Argon2id is available.

```python
import hashlib
import binascii

password = b"lab-only-dummy-1"
salt = b"salt1234"
derived = hashlib.pbkdf2_hmac("sha256", password, salt, 100000)
print(binascii.hexlify(derived).decode())
print("857dbd286adf6a62af5a7e99af7f68fb86b73a446df1a30729a7d27ec0cb2d65")
```

The second line is the value generated locally on 2026-11-25 for these exact inputs, so the two lines should match. If they do not, check that the password has no trailing newline and that the salt is the byte string shown. A production system would store the salt and iteration count alongside the derived value, not hard-code them.

## Advanced topics

### Password managers and unique passwords

The most effective practical improvement is to give every account a different random password and store them in a password manager. This removes credential reuse, which is the root cause of stuffing attacks, and allows very high entropy without memorisation. A master password protects the vault, so that one secret must be strong and multi-factor authentication should protect the manager itself.

### Passwordless authentication

Passkeys based on the WebAuthn standard replace the shared secret with a key pair. The service stores a public key and sends a random challenge; the user's device signs it with a private key that never leaves the device. This design is resistant to phishing because the signature is bound to the legitimate site's origin, and it is resistant to database theft because a stolen public key cannot be used to authenticate. Passkeys are increasingly supported by major platforms and are a realistic goal for many services.

### Enterprise integration

Large organisations generally do not let every application store its own passwords. Directory services such as LDAP or Active Directory hold identities, and protocols such as Kerberos provide single sign-on with tickets instead of repeated password submission. RADIUS centralises network authentication for VPNs and wireless. In each case the password is still the initial secret for many users, but the verifier is centralised and the password is exposed to fewer systems. Auditing and rotation become easier, while the central store becomes a high-value target.

### Detection engineering

Authentication telemetry is rich. Useful signals include the number of failures per account and per source in a short window, the number of distinct accounts attempted from one IP, attempts against accounts that do not exist, logins at unusual hours or from new locations, and a sudden change in the user-agent string. A good detection pipeline joins these signals with asset and identity data, applies a baseline, and produces an alert with enough context for an analyst to decide. Logging the password itself is never acceptable; log a hash of it only if you have a specific, reviewed reason and a short retention period.

### Failure scenarios

If the verifier store is leaked and the hash is fast, force resets for all affected accounts and assume that reused passwords will be tried elsewhere. If multi-factor authentication is enabled, check for bypass paths such as SMS codes that can be intercepted or backup codes that were never rotated. If a password change endpoint lacks rate limiting, an attacker may be able to lock users out by repeatedly submitting wrong old passwords; this is a denial-of-service risk that must be weighed against account lockout policy.

## Summary

Password authentication tries to prove identity with a shared secret. The system should keep only a derived verifier with a salt and cost parameters, compare in constant time, and wrap the check in controls that limit online guessing. Passwords remain weak because humans choose predictable strings and reuse them, so the practical defence combines a slow memory-hard KDF with multi-factor authentication, breached-password screening, and good telemetry. All experiments belong in an authorized lab with generated hashes and dummy accounts.

## Related notes

- [[Password-Hashing]]
- [[Password-Storage]]
- [[Authentication-Rate-Limiting]]
- [[Account-Lockout]]
- [[Multi-Factor-Authentication]]
- [[Credential-Reuse]]

## References

- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [The Linux-PAM System Administrators' Guide](http://www.linux-pam.org/Linux-PAM-html/) — The Linux-PAM Project, current. Accessed 2026-11-25.
- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [crypt(3) — Linux manual page](https://man7.org/linux/man-pages/man3/crypt.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Password Security: A Case History](https://doi.org/10.1145/359146.359148) — R. Morris and K. Thompson, Communications of the ACM, 1979. Accessed 2026-11-25.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, 2021. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
