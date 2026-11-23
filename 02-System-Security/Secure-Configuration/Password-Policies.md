---
title: Password Policies
aliases:
  - Password Policy Configuration
  - PAM Password Quality
tags:
  - system-security
  - secure-configuration
  - passwords
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Password Policies

> [!info]+ Key idea
>
> A password policy defines how credentials must be created, changed, and protected. Modern guidance favours long passwords, screening against known-breached values, and multi-factor authentication over short, complex passwords changed frequently. This note shows how to express that policy on Linux with `pam_pwquality` and `chage`, and on Windows with Account Policy, then explains the NIST reasoning.

## Version assumptions

Assume Ubuntu 24.04 LTS with PAM 1.5.3 and shadow-utils 4.13, or Windows Server 2022. On Debian-family systems, `pam_pwquality` replaces the older `pam_cracklib`, and the obsolete `pam_tally2` is gone. Check with `dpkg -l libpam-modules` and `cat /etc/os-release`.

> [!warning]+ Options differ by version
>
> Password settings are split across files. `login.defs` supplies defaults for new accounts, PAM enforces quality at change time, and `chage` sets ageing on existing accounts. Editing only one of them can leave gaps. Confirm the version and then verify the effective policy on a test account.

## Password threats and policy goals

Passwords fail in several predictable ways: short values that can be brute-forced, common values that appear in breach lists, reuse across systems, and indefinite lifetime after a compromise. A password policy counters each with a specific rule.

- Length and character variety increase the search space, making guessing slower.
- Breached-password screening prevents the most common values regardless of length.
- History rules prevent cycling back to a recent password.
- Ageing limits how long a stolen password remains useful.
- Lockout limits online guessing, covered in [[Account-Lockout-Policies]].
- Hashing protects stored credentials, covered in [[User-and-Group-Configuration]].

On Linux these rules are enforced by different components in sequence. The diagram shows how a password change flows through them.

```mermaid
flowchart TD
    A["User attempts a password change"] --> B["pam_pwquality checks length and classes"]
    B --> C{"Meets quality rules?"}
    C -->|No| D["Reject and allow a retry"]
    C -->|Yes| E["pam_pwhistory checks recent passwords"]
    E --> F{"Recently used?"}
    F -->|Yes| D
    F -->|No| G["pam_unix stores the new salted hash"]
    G --> H["chage ageing values govern future expiry"]
```

The important detail is that every stage can reject the change. A weak value or a recently used value never reaches storage, which is why the modules must be chained correctly.

## NIST guidance: length versus complexity

NIST SP 800-63B, the Digital Identity Guidelines, changed password advice significantly. The current recommendations are:

- Favour long passwords, with a minimum of at least 8 characters for user-chosen secrets and a maximum of at least 64 so that long passphrases are accepted.
- Do not require arbitrary composition rules such as "one uppercase, one digit, one symbol." These push users toward predictable patterns like `Password1!` and reduce real entropy.
- Screen new passwords against a list of commonly used and compromised values.
- Do not require periodic rotation unless there is evidence of compromise. Rotation encourages small, predictable changes.
- Store passwords with a salted, slow, memory-hard hash.

Many compliance baselines still mandate complexity and 90-day rotation. That creates a genuine tension. The practical approach is to prefer length and screening first, add complexity only where a framework requires it, and document the deviation where possible. [[Security-Configuration-Baselines]] discusses tailoring a baseline to your obligations.

> [!note+] Entropy in plain language
>
> Entropy is a measure of how unpredictable a password is, usually expressed in bits. Each extra random character adds roughly 4 to 6 bits depending on the character set. A 14-character random password is vastly stronger than an 8-character one, which is why length matters more than forcing a symbol.

## Linux: pam_pwquality

`pam_pwquality` checks a proposed password in the password phase of PAM. Its configuration lives in `/etc/security/pwquality.conf` and can also be given as module arguments in `/etc/pam.d/common-password`.

INSECURE example, a short and unenforced policy:

```text
# Insecure /etc/security/pwquality.conf
minlen = 6
minclass = 1
difok = 0
dictcheck = 0
```

SECURE replacement:

```text
# Secure /etc/security/pwquality.conf (Ubuntu 24.04)
minlen = 14
minclass = 4
difok = 4
dictcheck = 1
usercheck = 1
enforce_for_root
retry = 3
```

What changed and why:

- `minlen = 14` requires fourteen characters. Longer is better; a passphrase is a good way to achieve this.
- `minclass = 4` requires characters from all four classes (lower, upper, digit, special). This reflects a common baseline requirement even though NIST no longer recommends composition rules; use `minclass = 1` with a large `minlen` if following NIST strictly.
- `difok = 4` requires at least four characters different from the old password, discouraging trivial changes.
- `dictcheck = 1` rejects passwords found in the system dictionary, and `usercheck = 1` rejects values containing the username.
- `enforce_for_root` applies the rules to root as well.
- `retry = 3` allows three attempts before the change fails.

Verify the effective policy by attempting a change with a lab account:

```bash
sudo passwd labuser       # try a short value; it should be rejected
passwd -S labuser         # show status, not the hash
```

Expected result: a short or dictionary password is rejected with a message from `pam_pwquality`. Common error: putting options both in `pwquality.conf` and in the PAM module line with conflicting values; module arguments take precedence, so keep one source of truth.

The PAM line that activates the module in `/etc/pam.d/common-password` is:

```text
password  requisite  pam_pwquality.so retry=3
```

## Linux: password ageing with chage

`chage` sets password and account ageing for an existing user.

INSECURE example, a password that never expires and no warning:

```bash
# Insecure: no expiry on an existing account
sudo chage -M -1 -m 0 -W 0 labuser
```

SECURE replacement:

```bash
# Secure: 90-day maximum, 1-day minimum, 14-day warning
sudo chage -M 90 -m 1 -W 14 -E -1 labuser
chage -l labuser
```

What changed and why:

- `-M 90` sets the maximum lifetime. `-M -1` disables expiry, which is acceptable only for tightly controlled service accounts.
- `-m 1` prevents changing the password again for one day, blocking rapid cycling.
- `-W 14` warns for two weeks before expiry.
- `-E -1` sets no account expiry date; use a concrete date for temporary accounts.
- `chage -l` lists the effective values.

Required privileges: root for other users; a normal user can view their own with `chage -l`. Common error: setting a maximum smaller than the minimum, which produces inconsistent behavior.

`/etc/login.defs` supplies the equivalent defaults for accounts created later, as shown in [[Linux-Security-Configuration]].

## Windows password policy

Windows password policy is set under Local Security Policy → Account Policies → Password Policy, or through a domain GPO.

INSECURE example:

```text
Enforce password history = 0 passwords remembered
Minimum password length = 0
Passwords must meet complexity requirements = Disabled
Maximum password age = 0 (never expires)
```

SECURE replacement:

```text
Enforce password history = 24 passwords remembered
Minimum password length = 14
Passwords must meet complexity requirements = Enabled
Maximum password age = 90 days
Minimum password age = 1 day
Store passwords using reversible encryption = Disabled
```

What changed and why:

- A 24-entry history prevents reuse of recent passwords.
- A length of 14 and complexity reflect a common baseline; as with Linux, NIST would prefer length plus breached-password screening over composition rules.
- Reversible encryption must stay disabled because it stores passwords in a form that can be recovered, equivalent to storing plaintext.
- The ageing values mirror the Linux example and have the same trade-off.

Verify with PowerShell and the security template export:

```powershell
# Read the effective local password policy
Get-LocalUser | Select-Object Name, PasswordLastSet, PasswordRequired
secedit /export /cfg C:\lab\secpol-check.inf /areas SECURITYPOLICY
Select-String -Path C:\lab\secpol-check.inf -Pattern 'MinimumPasswordLength','PasswordComplexity','MaximumPasswordAge'
```

Expected result: the exported INF shows the configured values. Common error: on a domain-joined machine, local values are ignored; use `gpresult /h` to find the governing GPO. [[Windows-Security-Configuration]] explains this.

> [!warning+] Lockout is separate
>
> Password policy does not limit failed attempts; that is the Account Lockout Policy in [[Account-Lockout-Policies]]. Setting a strong password policy without lockout still allows unlimited online guessing.

## Password storage

A policy is only as good as the hash behind it. Linux uses SHA-512 (`$6$`) or yescrypt depending on version; Windows uses NT hashes derived with NTLM, which are fast and vulnerable to offline cracking if captured. Protect the stores: `/etc/shadow` must be mode 0640, and Windows credential material in the SAM and LSASS should be shielded with features such as LSA protection (RunAsPPL) and Credential Guard. See [[Registry-Security]] and [[Secrets-Management]].

## Summary

Password policy balances strength and usability. NIST now prioritises long passwords, screening against breached values, and MFA, while discouraging arbitrary composition rules and routine rotation. Linux implements quality with `pam_pwquality`, ageing with `chage` and `login.defs`, and history with `pam_pwhistory`. Windows implements the same ideas in Account Policy and GPO. Verify the effective values on a test account and remember that lockout and secure hashing are separate, essential controls.

## References

- [NIST SP 800-63B — Digital Identity Guidelines: Authentication and Authenticator Management](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
- [Linux man-pages: pam_pwquality(8)](https://man7.org/linux/man-pages/man8/pam_pwquality.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: chage(1)](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: login.defs(5)](https://man7.org/linux/man-pages/man5/login.defs.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Microsoft Learn — Password Policy](https://learn.microsoft.com/en-us/windows/security/operating-system-security/account-management/password-policies) — Microsoft, current. Accessed 2026-11-23.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
