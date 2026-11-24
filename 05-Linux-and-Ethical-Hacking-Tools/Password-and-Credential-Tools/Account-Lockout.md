---
title: Account Lockout
aliases:
  - Login Lockout Policy
  - Failed Login Lockout
tags:
  - linux
  - passwords
  - defense
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Account Lockout

> [!info]+ Key idea
>
> Account lockout disables login after a number of failed attempts. It stops sustained guessing against one account, but a fixed threshold can be abused to deny service to legitimate users, so modern designs use smart lockout and progressive delays instead.

> [!note+] Companion control
>
> Rate limiting caps the overall request flow and is described in [[Authentication-Rate-Limiting]]. Lockout is the per-account piece of the same defence.

## Introduction

If an attacker can make unlimited password guesses against a single account, even a moderately strong password may eventually fall. Account lockout limits the number of consecutive failures before the account is temporarily disabled. It is one of the oldest defences in authentication and still appears in standards and compliance checklists.

The basic policy is easy to state: after five failed attempts, lock the account for fifteen minutes. The difficulty is that the attacker controls the failures. If an adversary knows five usernames, they can lock five accounts and cause a support incident. If they automate this across a directory, they can deny service to an entire organisation. This is the lockout dilemma: the control that stops guessing can itself become a weapon.

Modern guidance therefore treats lockout as one signal among many. Smart lockout considers whether the failure came from a familiar location and device, whether the attempted password is known to be weak, and whether the source is associated with other suspicious activity. Progressive delays slow responses after failures without fully locking the account. Multi-factor authentication reduces reliance on lockout because a correct password is no longer sufficient.

## Fundamentals

A lockout policy has several parameters.

The threshold is the number of failures that triggers a lock. Low values stop guessing quickly but increase accidental lockouts. Values around five to ten are common in practice.

The duration is how long the lock lasts. A short duration limits attacker progress but allows many attempts over time. A long duration is inconvenient for users and increases the impact of denial-of-service abuse.

The counter reset rule decides when failures are forgotten. A counter that resets after a successful login is standard; a counter that never resets unless an administrator intervenes creates permanent helpdesk work.

The scope decides what is locked. Locking only password authentication leaves other paths open, such as API tokens or recovery codes. Locking the entire identity across all services is more consistent but may have a wider blast radius.

Administrative accounts deserve separate treatment. They are higher value and often targeted, so stricter thresholds may be justified, but locking a break-glass account during an incident can be catastrophic. Such accounts need documented recovery procedures.

The following diagram shows the state machine.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Normal: "Successful login resets counter"
    Normal --> Counting: "Failed login increments counter"
    Counting --> Normal: "Success or counter expiry"
    Counting --> Locked: "Threshold reached"
    Locked --> Normal: "Timer expires or admin unlock"
    Locked --> Locked: "Further attempts ignored"
```

## Technical internals on Linux

PAM provides lockout through `pam_faillock` on most current distributions. It records failures in a tally directory under `/var/run/faillock` or a similar path, so counters survive process restarts but not reboots unless configured otherwise.

A typical Debian family configuration in `/etc/pam.d/common-auth` looks like this:

```text
auth required pam_faillock.so preauth silent deny=5 unlock_time=900 fail_interval=900
auth sufficient pam_unix.so
auth [default=die] pam_faillock.so authfail deny=5 unlock_time=900 fail_interval=900
auth optional pam_faillock.so authsucc
```

`deny=5` sets the threshold. `unlock_time=900` unlocks after fifteen minutes. `fail_interval=900` means failures older than fifteen minutes are not counted. `silent` suppresses messages during the pre-auth check. The `default=die` control stops the stack immediately on a locked account.

Inspecting and resetting a dummy user's tally:

```bash
faillock --user labuser
sudo faillock --user labuser --reset
```

The first command shows the failure records for the dummy account; the second clears them. On some systems the tool is `pam_tally2`; check the installed utilities with `compgen -c | grep -E 'faillock|tally'`. Keep a root session open while editing PAM files, because a syntax error can block logins.

Red Hat family systems often manage PAM configuration with `authselect`, and lockout settings may be applied through `authselect` features or directly in `/etc/security/faillock.conf`. Read the distribution documentation rather than copying a configuration blindly.

Application-level lockout is implemented differently. A web service stores a failure count and a lock timestamp in its database or a shared cache. It must update the counter atomically so that concurrent requests cannot race past the threshold. It should also avoid revealing whether an account is locked, because that confirms the username exists; a generic failure message is preferable.

## Security analysis

### Prerequisites and mechanism

Lockout assumes that failures are attributable to an account. The attacker supplies the username, so they can choose which accounts to target. The mechanism is a counter in a store that the authentication path trusts.

### Impact

A correctly configured lockout stops sustained brute force against one account. A poorly configured one enables denial of service and creates helpdesk workload. If the store of failure counters is lost or reset, the protection disappears temporarily.

### Detection

Monitor lockout events in aggregate. A sudden spike across many accounts suggests a spraying or denial-of-service campaign. A single account locking repeatedly may indicate a misconfigured client that is caching old credentials. Log the source of failures so that an analyst can distinguish a distributed attack from a local problem.

### Mitigation of the trade-off

Use smart lockout where the platform supports it: failures from unfamiliar locations or with known weak passwords count more heavily, while failures from familiar devices count less. Add progressive delays instead of immediate locks for low-risk failures. Pair with multi-factor authentication so that the attacker gains nothing from a correct password under the threshold. Complement with rate limiting to cap the overall request flow.

### Limitations

Lockout does not stop credential stuffing when each account sees only one attempt. It does not stop spraying when the per-account count stays below the threshold. It does not help against offline cracking. It cannot distinguish a user who forgot a password from an attacker without additional signals.

## Practical lab exercise

On a disposable VM with a dummy account, deliberately fail authentication five times and observe the lock:

```bash
for i in 1 2 3 4 5; do
  su - labuser -c true <<< 'wrong-dummy-password'
done
faillock --user labuser
```

`su` with a here-string supplies a wrong password for the dummy account. The loop creates five failures; `faillock` shows the records. A sixth attempt should be denied before the password is even checked. Reset the counter with `faillock --user labuser --reset` and confirm the account works again with the correct dummy password.

Because `su` behaviour and PAM stacks differ by distribution, treat this as an observation exercise: describe what your own machine does rather than assuming a specific error string. Clean up by removing the dummy account when finished:

```bash
sudo userdel -r labuser
```

## Advanced topics

### Smart lockout in cloud identity providers

Large identity platforms can evaluate many signals at login time: IP reputation, device registration, past behaviour, and the attempted password's presence in a breached list. A failure that looks risky moves the account toward lockout quickly, while a benign typo from a known device does not. This reduces both attack success and user friction. The exact policy is provider-specific and should be documented and reviewed.

### Progressive delay

Instead of a binary lock, the service increases response time after each failure: one second, then two, then four. A legitimate user who mistypes experiences a small delay; an attacker's throughput collapses. This avoids the denial-of-service problem of a hard lock while still making guessing expensive. The delay should be applied server-side and logged.

### Recovery and helpdesk process

Every lockout policy needs a recovery process. Users must be able to prove their identity and regain access without weakening the control. Automated self-service reset should itself require multi-factor authentication. Track lockout volume as an operational metric; a sudden rise may be an attack rather than user error.

### Relationship to compliance

Frameworks often require a lockout threshold, but the exact number is less important than the surrounding controls. Document the chosen value, the rationale, the recovery process, and the monitoring. An auditor will ask for evidence that the policy is enforced and reviewed, not just a number in a configuration file.

## Comparing lockout strategies

Organisations choose among several strategies, each with a different balance between security and availability.

A hard lock after a fixed number of failures is the traditional approach. It is easy to implement and explain, and it stops brute force decisively. Its weakness is that an attacker can trigger it deliberately, turning a security control into a denial-of-service tool. It also creates helpdesk work when legitimate users lock themselves out.

Timed lockout releases the account automatically after a period. This reduces helpdesk load but still allows denial of service for the duration of the lock. A short duration limits that impact but also limits how much the lock slows an attacker.

Progressive delay increases the response time after each failure instead of blocking access. A legitimate user experiences a growing but tolerable pause; an attacker's request rate collapses. This avoids a hard denial of service and is often a better default for internet-facing services.

Smart lockout weighs contextual signals before locking. A failure from a known device on a familiar network may count less than one from an unknown address with a password that appears in a breach list. This reduces false positives while still stopping high-risk attempts. It requires a platform that can evaluate the signals and a policy that is documented and reviewed.

No-lockout designs rely entirely on rate limiting and multi-factor authentication. They avoid denial of service completely and are reasonable when MFA is mandatory and well implemented. They are harder to justify when passwords are the only factor.

The following table summarises the trade-offs.

| Strategy | Stops brute force | Denial-of-service risk | User friction | Operational cost |
|---|---|---|---|---|
| Hard lock | Strong | High | High | High |
| Timed lock | Moderate | Moderate | Moderate | Moderate |
| Progressive delay | Moderate | Low | Low | Low |
| Smart lockout | Strong | Low | Low | Moderate |
| No lockout plus MFA | Strong at MFA | None | Low | Moderate |

## A worked denial-of-service scenario

Consider a lab service with a hard lockout at five failures and a fifteen-minute lock duration. An attacker who knows three usernames sends five wrong passwords for each account every fifteen minutes. Three accounts are unusable for as long as the attacker continues. The attacker needs no credentials and no sophistication.

With progressive delay, the same attempts make the service respond ever more slowly for those accounts while never fully blocking them. A legitimate user who knows the correct password can still get in, albeit after a pause. With smart lockout, the failures come from an unfamiliar source and count fully, so the accounts are still protected; however, the platform can also detect the pattern across many accounts and raise an alert rather than treating it as three unrelated events.

With mandatory phishing-resistant MFA, a correct password alone is not enough, so the attacker's failures are irrelevant. The service still needs rate limiting to avoid resource exhaustion, but account lockout is no longer the primary defence.

This scenario explains why lockout should never be evaluated in isolation. The right question is what remains when an attacker tries to abuse the control itself.

## Operational metrics

Track lockout volume as a time series. A stable low level reflects normal user error. A sharp rise across many accounts suggests spraying or a deliberate denial-of-service attempt. A single account locking repeatedly may indicate a client with a stale saved password.

Measure the proportion of lockouts that are followed by a successful login after the lock expires. A high value suggests users are recovering on their own, perhaps after remembering the correct password. A low value suggests helpdesk involvement or that the account is targeted.

Track the time to unlock and the helpdesk workload associated with lockouts. These are real costs that should be weighed when choosing a threshold. If a policy generates a large support burden without a measurable security benefit, it should be reconsidered.

Audit changes to lockout settings. A threshold raised quietly can remove a control without anyone noticing. Change control and periodic review are part of a defensible policy.

## Common misconceptions

A lower threshold is not automatically safer. It stops guessing sooner but makes denial of service easier and increases user friction. The security value must be weighed against availability.

Lockout does not replace MFA. With MFA, a correct password under the threshold still fails at the second factor. Without MFA, a single correct guess below the threshold succeeds.

Permanent lockout is rarely appropriate. It creates permanent helpdesk work and can be triggered maliciously. A temporary lock with a documented recovery path is usually better.

Lockout does not protect against offline cracking. A stolen verifier database is attacked locally with no interaction with the service, so no lockout policy applies. Offline defence is the job of the KDF and storage design.

## Defensive takeaways

Choose a lockout strategy that tolerates abuse. A fixed hard lock gives an attacker a simple way to deny service to any account whose username they know. Progressive delay and smart lockout keep most of the security value with much less availability risk.

Instrument the policy. Record every lock and unlock, the source of the failures, and whether a successful login followed. A time series of these events turns a configuration value into an observable control and makes it possible to spot a campaign in progress.

Protect privileged and break-glass accounts separately. They need stricter thresholds because they are more valuable, but they also need a recovery path that works during an incident. Test that path in a lab so that an administrator is not locked out at the moment the account is needed most.

Remember the boundary of the control. Lockout addresses online guessing against one account. It does not address spraying, stuffing, offline cracking, or phishing. Rate limiting, MFA, and strong verifier storage are required alongside it.

## Summary

Account lockout stops repeated failures against one account but can be abused to deny service. Configure threshold, duration, and reset rules deliberately, and separate policies for privileged accounts. Prefer smart lockout and progressive delays over rigid thresholds, and combine with rate limiting and multi-factor authentication. On Linux, `pam_faillock` implements the control; test only with dummy accounts and keep a root session open while editing PAM configuration.

## Related notes

- [[Authentication-Rate-Limiting]]
- [[Password-Spraying]]
- [[Credential-Stuffing]]
- [[Password-Authentication]]

## References

- [pam_faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Microsoft guidance on smart lockout](https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-sspr-lockout) — Microsoft, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/) — MITRE, current. Accessed 2026-11-25.
