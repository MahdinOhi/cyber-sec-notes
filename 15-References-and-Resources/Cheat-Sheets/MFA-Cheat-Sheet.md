---
title: MFA Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, mfa, authentication, nist, phishing-resistant]
url: https://pages.nist.gov/800-63-4/sp800-63b.html
related_modules: ["11-Identity-and-Access-Management", "06-Operating-System-Security", "12-Security-Standards-and-Frameworks"]
---

# MFA Cheat Sheet

> [!info]+ Key idea
>
> Multi-factor authentication requires more than one kind of evidence. Use phishing-resistant methods such as FIDO2 security keys where possible. Avoid SMS for sensitive accounts.

## 1. Topic and purpose

Multi-factor authentication, shortened to MFA, combines two or more types of evidence. The types are something you know, something you have, and something you are. A password alone is one factor. A password plus a one-time code is two factors.

MFA reduces the value of a stolen password. An attacker needs the second factor as well. Not all factors are equal. Some resist phishing better than others.

NIST SP 800-63B, part of Digital Identity Guidelines revision 4, describes authenticator requirements. Authenticator Assurance Levels, shortened to AAL, describe strength. WebAuthn Level 3 is a W3C Recommendation dated 25 August 2026.

## 2. Factor types

| Factor | Example | Strength notes |
|---|---|---|
| Knowledge | Password, PIN | Weak against phishing |
| Possession | Security key, phone, OTP app | Varies widely |
| Inherence | Fingerprint, face | Needs secure storage |
| Location | Network position | Helper only |
| Time | Context check | Helper only |

> [!warning]+ SMS codes
>
> SMS codes can be intercepted through SIM swap attacks. NIST discourages them for higher assurance. Use an authenticator app or a security key instead.

## 3. Authenticator summary

| Method | Phishing resistant | Notes |
|---|---|---|
| FIDO2/WebAuthn security key | Yes | Strongest common option |
| Platform authenticator | Often | Device-bound credential |
| TOTP app | No | Time-based codes |
| HOTP app | No | Counter-based codes |
| Push approval | Partly | Can be fatigued |
| SMS or voice | No | Interception risk |
| Biometric alone | No | Needs a possession factor |

## 4. Syntax and commands

```bash
# Generate a synthetic TOTP code with oathtool in a lab.
# The seed below is invented for the exercise.
oathtool --totp -b JBSWY3DPEHPK3PXP

# Generate a time-based code for a specific time.
oathtool --totp -b --now "2026-11-27 12:00:00" JBSWY3DPEHPK3PXP
```

```python
# Generate a TOTP code in Python with a synthetic seed.
import base64, hashlib, hmac, struct, time

seed = base64.b32decode("JBSWY3DPEHPK3PXP")
counter = int(time.time()) // 30
msg = struct.pack(">Q", counter)
digest = hmac.new(seed, msg, hashlib.sha1).digest()
offset = digest[-1] & 0x0F
code = (struct.unpack(">I", digest[offset:offset + 4])[0] & 0x7FFFFFFF) % 1000000
print(f"{code:06d}")
```

oathtool flags may vary by distribution. Check `oathtool --help`. Treat unchecked flags as `UNVERIFIED`. The seed is synthetic and must never be reused for a real account.

## 5. Parameters explained

TOTP uses a shared secret and the current time step. A typical step is 30 seconds. HOTP uses a counter instead of time. A small clock difference is accepted through a window of adjacent steps.

A security key uses public key cryptography. The key registers with a relying party. At login, the browser challenges the key. The key signs only for the correct site origin. That is why it resists phishing.

Recovery codes are single-use backups. Store them offline. Treat them as strong credentials.

Authenticator Assurance Level 2 requires two factors with replay resistance. AAL3 requires a verifier impersonation resistant authenticator, often a hardware key.

## 6. Practical examples in an authorized lab

### Example A: generate and verify a TOTP

1. Generate a synthetic seed in the lab.
2. Produce a code with `oathtool`.
3. Produce the same code with the Python function.
4. Confirm both match for the same time step.

### Example B: test a time window

1. Generate a code for one time step.
2. Try it in the next step.
3. Observe whether the application accepts it.
4. Record the window setting.

### Example C: register a security key

Use a lab account and a WebAuthn-capable browser. Register a security key. Log in and observe the challenge. Try the login from a lookalike domain in the lab and confirm the key does not sign.

## 7. Output format and interpretation

A TOTP code is usually six digits. It changes every time step. A security key produces a signature. The browser shows a prompt rather than raw output.

A failed login may report an invalid code or a replayed code. The difference matters. Invalid code means wrong value. Replayed means the code was already used.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Code always rejected | Clock skew or wrong seed | Synchronize time and recheck seed |
| Code rejected on second use | Replay protection | Use a new code |
| Security key not detected | Browser or driver issue | Check device and browser |
| Registration fails | Wrong origin | Use the correct lab domain |
| Recovery code fails | Already used | Use another code |

## 9. Troubleshooting

For TOTP, check the clock first. Then check the base32 seed and the time step. Confirm both sides use the same algorithm. If a code fails only sometimes, check the acceptance window.

For security keys, confirm the browser supports WebAuthn. Confirm the site uses HTTPS or a trusted lab origin. Check that the key is registered with the exact domain.

## 10. Security considerations

- Prefer FIDO2 or WebAuthn for privileged accounts.
- Use TOTP apps instead of SMS where possible.
- Disable SMS when a stronger option exists.
- Store recovery codes offline.
- Do not share authenticators between users.
- Enroll more than one authenticator for recovery.
- Log enrollment and use events.

## 11. Limitations

MFA does not fix all account attacks. Session theft can bypass a second factor. Push fatigue attacks trick users into approving prompts. Biometrics cannot be changed easily. A backup method can be the weakest link.

## 12. A repeatable learning workflow

1. Generate a synthetic TOTP seed.
2. Produce codes with two tools.
3. Compare the results.
4. Test a duplicate code for replay rejection.
5. Register a security key in a lab account.
6. Record which method resisted a lookalike domain.
7. Delete the seed and lab credentials.

## 13. Comparison: TOTP and WebAuthn

TOTP shares a secret with the server. A phishing site can ask for the code and forward it. WebAuthn binds the credential to an origin. The key will not sign for a different site. WebAuthn is phishing resistant.

## 14. Key terms

A factor is a category of evidence. An authenticator is a mechanism that provides evidence. TOTP is a time-based one-time password. A seed is a shared secret. A relying party is the service that verifies authentication.

Replay resistance stops reuse of a code. Phishing resistance means a fake site cannot obtain a usable credential. AAL is an authenticator assurance level. Use these terms in an identity control note.

## 15. Study questions

Question: Why is SMS weaker? Answer: Codes can be intercepted through SIM swap or message forwarding.

Question: What makes WebAuthn phishing resistant? Answer: The key signs only for the registered origin.

Question: What is a recovery code? Answer: A single-use backup credential stored offline.

Question: Why synchronize clocks for TOTP? Answer: Codes depend on the current time step.

Question: Does MFA stop session theft? Answer: Not always. An active session may remain valid after a stolen cookie.

## 16. Summary

MFA adds evidence beyond a password. Prefer phishing-resistant methods such as WebAuthn security keys. Use TOTP apps instead of SMS. Keep recovery codes offline and log enrollment. Test codes and keys in a lab with synthetic credentials only.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The MFA topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to MFA and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise MFA. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The MFA material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Prerequisites

Use a lab account with permission to change authentication settings. Obtain a synthetic seed for TOTP tests. Use a browser that supports WebAuthn if you test security keys. Keep backup codes offline and never enroll a real production account in the exercise.

## References

- [NIST SP 800-63B (Digital Identity Guidelines)](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`, `15-References-and-Resources/Cheat-Sheets/OIDC-Cheat-Sheet.md`.
