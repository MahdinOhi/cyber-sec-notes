---
title: Password Complexity
aliases:
  - Password Composition Policy
  - Password Policy Rules
tags:
  - linux
  - passwords
  - policy
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Complexity

> [!info]+ Key idea
>
> Password complexity rules try to force users to choose stronger secrets, but rules about symbols, capitals, and rotation mostly change the appearance of passwords rather than their real entropy. Modern guidance prefers long passwords, screening against known weak choices, and multi-factor authentication.

> [!warning]+ Authorized environments only
>
> Examples use dummy accounts and locally generated test hashes. Never enumerate real users or collect real passwords when testing a policy. Change PAM settings only on a disposable virtual machine with a root session kept open.

## Introduction

A password policy is a set of rules that governs how passwords are created, changed, and maintained. Complexity is the part of the policy that constrains what characters a password may contain and how long it must be. Minimum length, required character classes, prohibited patterns, and rotation intervals are all complexity controls.

The history of these rules is instructive. Early systems had no policy at all, and users chose short words. Security teams responded with composition rules: at least eight characters, one uppercase letter, one lowercase letter, one digit, and one symbol. Periodic rotation was added on the theory that a stolen password would expire before an attacker could use it. For a while this looked like progress, because passwords visibly became harder to guess by a human reading them.

Research over the following two decades undermines that confidence. Users faced with composition rules reliably choose the minimum effort that satisfies them: a capital at the start, a digit at the end, and one symbol somewhere predictable. Attackers incorporate exactly those patterns into their rules. Rotation encourages incrementing a trailing number, which an attacker can guess trivially once one old password is known. The result is a policy that is annoying for users and only marginally helpful against real attacks.

NIST reflected this evidence in SP 800-63B. The 2017 revision recommended a minimum of eight characters, recommended allowing all printable characters including spaces, discouraged composition rules, discouraged periodic rotation, and introduced screening against a list of known breached passwords. Later revisions of the guidance kept that direction and added more detail about password managers and syncable authenticators.

## What complexity actually measures

Complexity and entropy are related but not the same. Entropy is a property of the process that generated a password. Complexity rules constrain the space of allowed strings, which can increase entropy if users choose uniformly within that space. The problem is that users do not choose uniformly.

Consider a rule requiring one digit. If the digit is placed at the end and is almost always 1 or 2 because that is the first thing people think of, the effective addition is close to one bit rather than the log base 2 of ten. Requiring a symbol adds little when most users pick "!" because it is near the Enter key on many layouts. Requiring a capital letter adds little when it always goes first.

This is why a 16-character lowercase passphrase is usually stronger than an 8-character mixed-class password. Length multiplies the uncertainty of each position; composition rules applied to a short string only rearrange a small space.

The following table summarises how common rules affect real-world strength.

| Rule | Intended effect | Observed effect |
|---|---|---|
| Minimum 8 characters | Prevent very short passwords | Users choose exactly 8, which is now too short |
| Require uppercase | Enlarge alphabet | Capital placed first, little added entropy |
| Require digit | Enlarge alphabet | Digit appended, often 1 or current year |
| Require symbol | Enlarge alphabet | Small set of common symbols used |
| Rotate every 90 days | Limit useful lifetime | Predictable increments, written-down passwords |
| Ban previous 5 passwords | Prevent reuse | Users cycle through a small set |
| Screen against breach lists | Block known weak choices | Strongest single policy measure |

## Designing a modern policy

A modern policy has four layers.

Length comes first. Set a minimum of at least 12 characters for user-chosen passwords, and higher for privileged accounts where feasible. Allow long passphrases and spaces. There should be a generous maximum length so password managers can generate long random strings; artificially truncating input at 16 characters can silently reduce strength and has caused real interoperability problems.

Screening comes second. Compare a candidate against a list of passwords known to be weak. The list may come from breached-password corpora that are handled under controlled conditions, or from a service that supports a privacy-preserving range query. The check happens at password creation and change time, never by storing the clear text password.

Unique salts and a strong KDF come third. The policy is not complete until the verifier is stored well; otherwise an attacker bypasses the policy entirely by cracking fast hashes. See [[Password-Storage]] and [[Password-Hashing]].

Multi-factor authentication comes fourth. Even a perfectly random password can be phished, so a second factor is the final control. See [[Multi-Factor-Authentication]].

## Technical internals on Linux

Linux password policy is enforced mainly through PAM, the Pluggable Authentication Modules framework. When a user changes a password, the `passwd` command calls the password-management group of the PAM stack for that service. On Debian and Ubuntu, the relevant file is typically `/etc/pam.d/common-password`; on Red Hat family systems `authselect` manages `/etc/pam.d/system-auth` and related files.

The module that enforces quality is usually `pam_pwquality` on newer systems, the successor to `pam_cracklib`. Its configuration file is `/etc/security/pwquality.conf`. Important options include:

- `minlen` sets the minimum length, with credits sometimes added for character classes.
- `minclass` sets how many character classes must appear.
- `difok` sets how many characters must differ from the old password.
- `maxrepeat` limits repeated characters.
- `dictpath` points to a dictionary file for checking against word lists.
- `enforce_for_root` applies the rules to the root account as well.
- `retry` controls how many times a user is prompted.

A dangerous option in older configurations is `remember`, which keeps a history of previous passwords. It sounds useful but it requires storing old verifiers, which enlarges the value of the credential store. If history is required, store hashes only and protect them as carefully as current verifiers.

The following example shows a lab-only configuration. It sets a 12-character minimum, requires two character classes, blocks simple dictionary words, and avoids rotation rules.

```ini
# /etc/security/pwquality.conf — lab example
minlen = 12
minclass = 2
maxrepeat = 3
difok = 3
dictpath = /usr/share/dict/words
enforce_for_root
```

After editing, the PAM stack must include the module. On Debian family systems a line like the following appears in `/etc/pam.d/common-password`:

```text
password requisite pam_pwquality.so retry=3
```

`requisite` means that failure stops the password change immediately. `retry=3` gives the user three attempts. A typo here can prevent password changes, so keep a root shell open. Verify the effective behaviour with a dummy user:

```bash
sudo passwd labuser
```

Try a short password such as `short` and observe the rejection message; then try a long dummy passphrase such as `alpha-bravo-charlie-delta` and observe acceptance. The exact wording differs by version, so describe it rather than memorising it.

Checking the current settings without editing anything:

```bash
grep -R 'pam_pwquality\|pam_cracklib' /etc/pam.d/ /etc/security/pwquality.conf 2>/dev/null
```

This prints the lines that contain the quality module and its configuration path. If nothing is printed, the distribution may use a different module or `authselect` profile; inspect the actual stack before changing it.

## Privacy-preserving breach screening

Sending a password to a third-party service to check whether it appeared in a breach is dangerous: the service then sees the password. The k-anonymity approach avoids this. The client hashes the password with SHA-1, takes the first five characters of the hex digest, and sends only that prefix. The service returns all breached hash suffixes beginning with that prefix. The client compares locally and never sends the full digest or the password.

The following Python example implements the client side with only the standard library. It does not make a network request, so it is safe to run in a lab; the point is to show the transformation.

```python
import hashlib

password = "lab-only-dummy-1"
digest = hashlib.sha1(password.encode("utf-8")).hexdigest().upper()
prefix, suffix = digest[:5], digest[5:]
print(f"prefix sent to service: {prefix}")
print(f"suffix kept locally: {suffix}")
```

The real service would receive only the prefix. A match means the password should be rejected at creation time. Note that SHA-1 is used here for protocol compatibility with the range API, not for password storage. Using SHA-1 for storage would be a serious mistake; see [[Password-Hashing]].

## Security analysis

### Threats that complexity rules do address

Very short passwords can be exhausted by brute force even with a slow KDF, so a minimum length is worthwhile. Dictionary words and common passwords are eliminated by screening, which has a much larger effect than symbol requirements. Blocking passwords that are identical to the username or contain the username prevents a common targeted guess.

### Threats that complexity rules do not address

Phishing obtains the password directly, so no policy helps. Reuse means a breach elsewhere defeats the password locally. Keyloggers capture it at the endpoint. Social engineering reveals it through a support call. These require multi-factor authentication, process controls, and user education rather than character rules.

### Side effects of strict rules

Strict composition rules increase support costs because users forget passwords and lock accounts. They encourage unsafe workarounds such as writing passwords on paper or reusing a single base password with minor changes. They can also exclude users who use password managers that generate strings not matching the rule, for example a long string without digits. A policy that is technically stricter but operationally weaker is a net loss.

### Detection and monitoring

Watch for many failed password changes from one account, which may indicate an attacker trying to set a known password after taking over a session. Log policy rejections in aggregate rather than recording the rejected password itself. Track the fraction of users with very short passwords still in the verifier store; a large number suggests a recent policy change that has not been propagated. After a breach, check whether any verifiers correspond to passwords on the weak list and force resets for those accounts.

## Advanced topics

### Strength meters

A strength meter gives feedback at creation time. Good meters are based on a model that knows about dictionaries, common patterns, and character sequences, and they return a coarse classification rather than a precise number. A bad meter that reports a password as strong because it contains a symbol encourages exactly the wrong behaviour. If you build one, use a maintained library that implements a probabilistic model, keep the model on the server or download it carefully, and never transmit the candidate password to an untrusted service.

### Adaptive policy

Some systems vary requirements by context. Administrative accounts get longer minimums and mandatory multi-factor authentication; service accounts get machine-generated credentials with no human interaction; temporary accounts get short lifetimes. This is more effective than one rule for everyone because it concentrates effort where the impact of compromise is highest.

### Migration strategy

Moving from an old composition policy to a modern one should be gradual. First add breach screening, which gives an immediate benefit. Then raise the minimum length for new passwords without forcing everyone to change. Then retire rotation and composition rules. Finally rehash existing verifiers to a stronger KDF as users log in. Communicate the reasons to users, because a policy change without explanation looks like a reduction in security.

## Communicating a policy change

A policy change that looks like a reduction in security will be resisted unless the reasoning is shared. Explain that composition rules and rotation add friction without stopping real attacks, and that the new policy replaces them with length, screening, and an additional factor. Show the evidence in plain language: a twelve-character phrase of ordinary words chosen at random has more unpredictability than an eight-character string with one symbol.

Give users tools at the same time. A password manager makes unique long passwords easy, and a passphrase generator makes random word sequences available. Without a tool, telling users to create longer passwords simply shifts the burden.

Publish the new rules clearly, including the minimum length, the characters that are allowed, and what happens if a password matches a weak list. State that spaces are allowed and that very long passwords will not be truncated. Users who have been burned by arbitrary limits will appreciate the explicit statement.

## Measuring whether the policy works

A policy is successful when weak passwords disappear from new accounts and users can still access the service. Track the fraction of new passwords rejected by screening, the number of reset requests, and the outcomes of a controlled lab exercise on generated test hashes. A falling rejection rate over time suggests users are learning what is acceptable.

Avoid measuring success by counting composition characters. A password with four character classes is not evidence of strength if it follows a predictable pattern. The meaningful measure is how many dummy accounts fall within a fixed guess budget under a realistic attack simulation on hashes you generated yourself.

Review the policy annually. Guidance changes, hardware improves, and the services an organisation uses evolve. A policy that has not been reviewed in several years is likely to contain rules that nobody can justify.

## Common misconceptions

Longer is not always stronger when the extra length is predictable. Ten characters made from a word and a year can be weaker than eight random characters. Length matters most when the characters are chosen independently.

Breach screening is not the same as blocking all weak passwords. It catches passwords already known to be weak. Combine it with a minimum length and, ideally, multi-factor authentication.

Disabling rotation does not mean passwords are never changed. They should be changed immediately when compromise is suspected and whenever a breach indicates that a password is no longer trustworthy.

## Summary

Password complexity policy should optimise for real unpredictability, not visual difficulty. Length and screening against weak passwords are the strongest levers; symbol and capital requirements add little because users follow predictable patterns. On Linux the policy is enforced through PAM and the `pam_pwquality` module, which should be tested on a dummy account. Combine the policy with strong verifier storage and multi-factor authentication, and avoid rotation rules that encourage predictable changes.

## Related notes

- [[Password-Entropy]]
- [[Password-Authentication]]
- [[Password-Hashing]]
- [[Multi-Factor-Authentication]]
- [[Password-Storage]]

## References

- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [pam_pwquality(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_pwquality.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pwquality.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/pwquality.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux-PAM System Administrators' Guide](http://www.linux-pam.org/Linux-PAM-html/) — The Linux-PAM Project, current. Accessed 2026-11-25.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) — T. Hunt, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
