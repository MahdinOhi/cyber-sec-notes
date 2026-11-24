---
title: Credential Reuse
aliases:
  - Password Reuse
  - Shared Password Across Services
tags:
  - linux
  - passwords
  - identity
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Credential Reuse

> [!info]+ Key idea
>
> Credential reuse means using the same password on more than one service. It turns a single breach anywhere into a potential compromise everywhere, and it is the main reason password-only security fails in practice.

> [!note+] Scope
>
> This note describes the behaviour and its defences. The automated attack that exploits it is covered in [[Credential-Stuffing]], and the related pattern of trying a few passwords across many accounts is in [[Password-Spraying]].

## Introduction

Humans have a limited capacity to remember secrets. Faced with dozens of accounts, most people adopt a strategy: one strong password for important accounts, one weaker password for everything else, or a small set of passwords varied by a simple rule such as appending the service name. Studies of large breach datasets consistently find high rates of reuse, including exact matches and easily derived variants.

Reuse is dangerous because it couples independent systems. A breach of a low-value forum can expose a password that unlocks a corporate mailbox or a bank account. The victim may never have used the compromised service in a sensitive context, yet the consequence lands there. Attackers understand this and actively test leaked pairs against other sites.

The problem is not solved by stronger hashing on the service that was breached. If an attacker already knows the plaintext password from another source, no KDF on your service matters; the password is simply submitted at the login form. This is why reuse is discussed separately from password storage. It is an online, identity-level problem rather than an offline, cryptographic one.

## Fundamentals

There are several patterns of reuse.

Exact reuse is the simplest: the same string everywhere. A single leaked pair transfers directly.

Variant reuse applies a rule, such as adding the site name, a digit, or a capital letter. Attackers model these variants with rules, which is why [[Rule-Based-Attacks]] matters even for defenders.

Tiered reuse means a few passwords of different strength used for different classes of account. This reduces damage compared with one password everywhere, but a breach of a high-tier account is still serious.

Family or shared reuse means credentials shared between people, such as a streaming account password passed around a household or a team account used by colleagues. This expands the number of people who can leak it and removes accountability.

The underlying cause is cognitive load. Password policies that require frequent changes and complex characters make memorisation harder and increase reuse. The practical answer is to remove the need to memorise: use a password manager to generate and store unique random passwords, and use single sign-on or passkeys where available.

## How reuse is discovered by attackers

An attacker who obtains a set of username and password pairs from one source does not need to crack anything. They feed the pairs into an automated tool that tries them against many other services. This is credential stuffing. Success rates are low per attempt, but the sheer volume makes it worthwhile.

Before attempting logins, attackers may normalise and classify the data. They strip whitespace, try common casing variants, and apply simple rules to generate related passwords. They prioritise high-value targets such as email providers, because control of a mailbox enables password resets elsewhere.

There is also a subtler form of reuse discovery: comparing verifiers across breaches. If two databases store hashes with the same algorithm and salt, identical derived values reveal that the same password was used. With unsalted hashes this comparison is trivial. This is another reason unique salts matter even when the password itself is unknown.

The following diagram shows the chain from one breach to many accounts.

```mermaid
flowchart TD
    B["Breach at low-value service"] --> L["Attacker obtains pairs"]
    L --> N["Normalise and generate variants"]
    N --> T["Try pairs at many services"]
    T --> S["Successful logins"]
    S --> E["Mailbox or data access"]
    E --> R["Password resets elsewhere"]
```

## Security analysis

### Impact

Reuse amplifies a breach from one organisation to many. It enables account takeover, business email compromise, data theft, and fraudulent transactions. For individuals, the effects can persist for years because old credentials remain in attacker databases.

The impact is not limited to the accounts that share the exact password. A variant such as adding a year can be guessed by rule-based attacks. A password derived from a predictable personal detail can be targeted with information gathered from social media.

### Detection

Organisations can check whether their users' passwords have appeared in known breaches. The privacy-preserving approach sends only a short prefix of a hash to a range service and compares suffixes locally, so the password is never transmitted. Accounts with a match should be forced to reset.

Another signal is a successful login from a new device or location shortly after a breach is announced. Correlating breach intelligence with authentication telemetry helps prioritise resets.

Within an organisation, administrators cannot see plaintext passwords, so they cannot directly detect reuse. They can, however, reduce it by providing a password manager and enforcing unique credentials for privileged systems.

### Prevention and mitigation

Give users a password manager and encourage unique random passwords for every account. Adopt single sign-on so that users authenticate once to a trusted identity provider, reducing the number of secrets they must manage. Use multi-factor authentication, which limits the value of a reused password. Screen new passwords against breach lists. Replace passwords with passkeys where the service supports them.

For privileged accounts, use separate credentials from everyday accounts, store them in a managed vault, and require multi-factor authentication. Never reuse a personal password for an administrative account.

### Limitations

Technical controls inside one organisation cannot fix reuse on other sites. A password manager helps but must be adopted. Passkeys are not universally supported. Breached-password screening only detects passwords that are already known to be compromised, not newly chosen weak ones.

## Practical work in the lab

The following exercise uses only dummy strings. It demonstrates how a breach at one service leads to a match elsewhere, without any real data.

Create two dummy credential files representing two imaginary services:

```bash
cat > site-one-dummy.txt <<'EOF'
labuser:lab-only-dummy-1
EOF

cat > site-two-dummy.txt <<'EOF'
labuser:lab-only-dummy-1
otheruser:bravo2026
EOF
```

A simple comparison finds the reused value:

```bash
cut -d: -f2 site-one-dummy.txt | sort -u > /tmp/one-passwords
cut -d: -f2 site-two-dummy.txt | sort -u > /tmp/two-passwords
comm -12 /tmp/one-passwords /tmp/two-passwords
```

The output is the shared dummy password. In a real defensive tool, the comparison would be done on hashed values with a privacy-preserving protocol, never on plaintext. This lab demonstrates the concept only.

The next snippet shows the client side of a breach check with a dummy password and no network call:

```python
import hashlib

password = "lab-only-dummy-1"
digest = hashlib.sha1(password.encode()).hexdigest().upper()
print("prefix sent:", digest[:5])
print("suffix compared locally:", digest[5:])
```

The prefix is what a range service would receive; the suffix is compared locally against returned values. SHA-1 is used here only because that API is defined around SHA-1. It is not suitable for storage.

Clean up the dummy files when finished:

```bash
rm -f site-one-dummy.txt site-two-dummy.txt /tmp/one-passwords /tmp/two-passwords
```

## Advanced topics

### Password managers as a control

A password manager generates a unique random string for each account and stores it encrypted under a master password. This removes the memory burden that causes reuse. The master password must be strong and protected with multi-factor authentication, because it unlocks everything. Organisations can provide managed managers with recovery controls so that employees can leave without taking credentials with them.

### Passkeys and the end of shared secrets

Passkeys based on WebAuthn replace the reusable password with a per-site key pair. Because the private key never leaves the device and the signature is bound to the site's origin, there is nothing to reuse and nothing useful to phish. As support grows, passkeys are the most promising structural fix for reuse. See [[Multi-Factor-Authentication]].

### Enterprise identity federation

Single sign-on centralises authentication. Users remember one credential or use one authenticator, and applications receive assertions instead of passwords. This reduces the number of secrets that can be reused or leaked. The identity provider becomes a high-value target, so it needs strong protection, monitoring, and a documented recovery plan.

### Measuring reuse risk

Because organisations cannot see plaintext, they measure indirectly: the number of accounts flagged by breached-password checks, the fraction of privileged accounts using shared vault entries, and the outcome of phishing-resistant authentication adoption. A declining flag rate suggests the controls are working. Never attempt to reconstruct user passwords for measurement.

## Why policies fail to prevent reuse

Traditional password policy focuses on the shape of a single password. Reuse is a relationship between accounts, so a policy that examines only one string at creation time cannot see it. A service has no way to know that the password being chosen is also the password of the same user's email account elsewhere.

Even when a service wants to check, it faces a privacy problem. Asking users to enter credentials for another service would be a phishing-style request and should never be done. Hashing the candidate locally and comparing it with a local list of previously seen verifiers helps only if the same hash and salt are used, which a well-designed system never does. The practical answer is to remove the user's need to remember multiple secrets.

Composition rules make reuse more likely. When a user must include a capital, a digit, and a symbol, they construct one compliant password and then reuse it because creating a second compliant string is effortful. Frequent rotation makes it worse: the user changes one base password by incrementing a trailing digit across several sites. This is why modern guidance discourages both practices.

The most effective policy intervention is not a rule but a tool. Providing a password manager, integrating it with the browser, and generating unique credentials automatically removes the cognitive load. Organisations that deploy managed password managers see a measurable reduction in reuse because the path of least effort becomes the secure one.

## Variants and rule-derived reuse

Exact matches are only part of the problem. Attackers apply transformations to breached pairs to guess related passwords. If a user's leaked password is `bravo2026`, variants such as `Bravo2026`, `bravo2026!`, and `bravo2027` are likely to be tried.

These variants are encoded in rule sets. A rule that capitalises the first character, one that appends a symbol, and one that increments a trailing digit cover most of the space. This means that even a user who believes they are being careful by modifying a breached password remains exposed. The only reliable approach is to choose a completely new, unrelated password.

The following small Python example shows how a handful of transformations can be expressed. It uses dummy strings and no network access.

```python
base = "bravo2026"
variants = {
    base,
    base.capitalize(),
    base + "!",
    base[:-1] + str(int(base[-1]) + 1),
}
for value in sorted(variants):
    print(value)
```

The printed set contains the original and three common variants. In a real attack, a rule engine would apply dozens of transformations to millions of entries. The lesson is that modifying a known password is not the same as replacing it.

## Detection engineering for reuse

Because plaintext is not available, detection relies on indirect signals. The primary tool is a breach check at registration and password change. The client hashes the candidate, sends a short prefix, and compares the returned suffixes locally. Accounts that match should be forced to choose a different password immediately.

A second signal comes from authentication telemetry. A successful login from a device or location never seen for that account, followed by a change to recovery settings, is a strong indicator of takeover that may have begun with reuse. Correlating this with public breach announcements helps prioritise investigation.

A third signal is operational. If many users in an organisation share the same vault entry for a service, that is visible in a managed password manager and should be flagged. Shared credentials remove individual accountability and mean that a single departure or leak affects many people.

Alerting should be actionable. An alert that says a password appeared in a breach should trigger a reset, not a lengthy investigation. An alert about unusual login behaviour should include the device, location, and recent account changes so that an analyst can decide quickly.

## Privacy and ethics of breach checks

Sending a password to a third party for checking is unacceptable. The k-anonymity protocol exists specifically to avoid this, and any tool that claims to check passwords should be examined to confirm it uses the protocol rather than transmitting the full value.

Local breached-password lists also need care. If an organisation builds a list of hashed passwords from breached data, it must handle that data under a defined legal and ethical policy. This vault does not include such data. For learning, use a small list of dummy weak passwords created locally.

Users should be told why a breach check is performed and what is sent. Transparency builds trust and reduces the chance that a security control is mistaken for phishing. The message should state that the full password is never transmitted.

## Defensive takeaways

Reduce the number of secrets users must manage. Password managers, single sign-on, and passkeys each remove a different part of the problem. A password manager makes unique random passwords the easy path; single sign-on reduces the number of login endpoints; passkeys remove reusable secrets altogether. Deploying all three where possible gives the best result.

Screen at the moment of choice. A breach check at registration or password change stops a known-compromised password before it becomes a liability. Do it with a privacy-preserving protocol and explain the process to users so that it is not mistaken for phishing.

Assume variants are tried. Changing a breached password by adding a symbol or incrementing a digit does not create a new secret. Encourage users to replace it with something unrelated, and make that the default behaviour of the tools you provide.

Monitor for the consequences rather than the cause. Since plaintext is not visible, watch for new-device logins, changes to recovery settings, and unusual access patterns. Correlate with breach announcements to prioritise resets.

## Summary

Credential reuse couples otherwise independent accounts, so a breach anywhere can become a compromise everywhere. Exact reuse, variants, and shared team credentials are all common. Attackers exploit this with automated stuffing and rule-based variant generation. Defences remove the memory burden through password managers, single sign-on, and passkeys, and limit damage with breach screening and multi-factor authentication. Keep any demonstration inside the lab with dummy credentials only.

## Related notes

- [[Credential-Stuffing]]
- [[Password-Spraying]]
- [[Multi-Factor-Authentication]]
- [[Password-Complexity]]
- [[Secure-Credential-Storage]]

## References

- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) — T. Hunt, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Valid Accounts: Default Accounts](https://attack.mitre.org/techniques/T1078/) — MITRE, current. Accessed 2026-11-25.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, 2021. Accessed 2026-11-25.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
