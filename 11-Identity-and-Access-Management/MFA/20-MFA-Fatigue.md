---
title: MFA Fatigue and Prompt Bombing
module: Identity and Access Management
category: Security
difficulty: Intermediate
tags:
  - mfa
  - fatigue
  - push-notification
  - social-engineering
  - detection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MFA Fatigue and Prompt Bombing

> [!info]+ Key idea
>
> MFA fatigue wears down a user with repeated approval prompts until one is accepted. The fix is to remove approval-only flows, require secret transfer, limit prompt rates, and treat unexpected prompts as a detection signal.

## Introduction

MFA fatigue, also called prompt bombing, is an attack against the user rather than the cryptography. An attacker who has a victim's password starts many login attempts. Each attempt sends a push notification to the victim's phone. After a stream of prompts, many users tap approve to stop the interruption. The attacker then has an authenticated session.

The attack works because an approval tap is ambiguous. It says the user interacted with the prompt, not that the user understood which session was being approved. NIST SP 800-63B responded by removing the older out-of-band pattern that asks users to compare secrets and approve on the secondary channel. The guideline says this pattern is no longer acceptable because it increases the likelihood that a subscriber approves without comparing, as observed in fatigue attacks.

This note explains the attack chain, why common defences fail, the controls that work, detection engineering, and incident response. It connects [[06-SMS-and-Email-OTP]], [[09-Push-Notification-MFA]], [[21-SIM-Swapping-and-OTP-Interception]], and [[22-Real-Time-Phishing-Proxies]].

## The Attack Chain

A typical fatigue attack follows a predictable sequence.

1. The attacker obtains a password through phishing, credential stuffing, or a breach.
2. The attacker confirms that MFA is enabled by observing the login response.
3. The attacker triggers login requests repeatedly, often overnight or during a busy period.
4. The victim receives many push prompts and becomes annoyed or confused.
5. The victim approves one prompt, sometimes believing it will stop the requests.
6. The attacker receives a session and begins account abuse.
7. The attacker may remove other factors or add a new one to persist.

The final step matters. A fatigue attack is often the entry point for account takeover. Detection must cover what happens after approval, not just the prompts.

```mermaid
flowchart TD
  P["Attacker obtains password"] --> T["Repeated login attempts triggered"]
  T --> N["Many push prompts sent to victim"]
  N --> F["User becomes fatigued"]
  F --> A["User taps approve once"]
  A --> S["Attacker receives authenticated session"]
  S --> C["Persistence: new factor bound or session reused"]
  R["Prompt rate limit and number matching"] --> T
  D["Alerting and session revocation"] --> S
```

The diagram shows two intervention points. Rate limits and number matching act before approval. Alerting and session controls act after approval. A robust design uses both.

## Why Approval-Only Prompts Fail

An approval-only prompt asks the user to make a security decision with almost no information. The user sees a service name and a request. There is no clear link to the login session that generated it. When prompts arrive in a burst, the user's goal becomes stopping the noise, not evaluating each request carefully.

NIST's conclusion is that this pattern is no longer acceptable. The guideline requires transfer of a secret between the primary and secondary channels so that the user must actively participate in binding the approval to the transaction. Presenting a short list of secrets for comparison is also insufficient, because the user may guess.

Fatigue is not limited to push prompts. SMS and email code floods can exhaust attention. Repeated recovery notifications can condition a user to ignore warnings. Any security control that depends on a user's careful response to frequent stimuli is vulnerable.

## Defences That Work

Remove approval-only flows. Require number matching or entry of a code shown on the login page into the authenticator app. This forces the user to interact with both channels and makes blind approval impossible.

Rate limit prompts. NIST states that verifiers sending push notifications should implement a reasonable limit on the rate or total number of push notifications since the last successful authentication. Cap pending challenges per account and per device. Apply a cooldown after a threshold.

Show context. Display the application, approximate location, and time. Provide a clear way to report an unexpected prompt.

Recheck the primary factor after a burst. If many challenges fail, require the user to enter the password again before another prompt is sent. An attacker with a stolen password can still do this, but the extra step adds delay and telemetry.

Use phishing-resistant methods for privileged accounts. A WebAuthn credential with user verification requires a physical or local action on the legitimate origin. It is not vulnerable to blind approval.

Offer a "not me" action that revokes sessions, disables the affected factor, and opens an incident. Turn the prompt into a report button.

## Defences That Do Not Work

User training alone is insufficient. Training helps, but an attacker can time a burst during a busy or tired moment.

Longer prompts with more text do not solve ambiguity. The user still cannot tell which session is genuine.

Hiding the service name reduces information. It makes the decision harder.

Accepting a single approval and then asking questions later is too late. The session already exists.

A code sent by SMS with a prompt to approve is two weak signals, not a strong one.

## Detection Engineering

 Fatigue attacks produce distinctive telemetry. Useful signals include a burst of challenges for one account, many accounts targeted from one source, prompts at unusual hours, repeated failures followed by a success, and a success from a device or address different from the challenge origin.

Correlate challenge events with session creation. A success that follows a long failure burst deserves high priority. Alert on the event that should be rare: a code or approval accepted after many rejections.

Track prompt counts per account since last success. NIST explicitly recommends limiting this. Exceeding the limit should produce an alert, not merely a pause.

Monitor post-authentication behaviour. A session created after a fatigue burst that immediately changes recovery addresses or binds a new factor is a strong indicator of takeover. [[31-Authorization-Audit-Logging]] in the Authorization domain covers the logging model.

> [!important]+ Alert on the success, not only the failures
>
> Security teams often alert on failed MFA attempts. The attacker only needs one success. The successful approval after a burst is the highest-value signal.

## Incident Response

When a fatigue attack is suspected, revoke active sessions for the account, disable the affected factor temporarily, and notify the subscriber through a separate channel. Review recent binding and recovery events. If a new factor was added, treat it as malicious until proven otherwise.

Preserve logs with challenge identifiers, timestamps, source addresses, and outcomes. Do not log codes. Ask the user whether they approved a prompt and when, but do not blame them. The design placed an unreasonable decision on them.

Reset the password if there is evidence it was compromised, because the attacker still holds it. Changing only the MFA factor leaves the password in attacker hands.

## Comparison with Related Attacks

| Attack | Target | Similarity | Key difference |
|---|---|---|---|
| MFA fatigue | User attention | Both seek approval | Fatigue uses repetition |
| Real-time proxy | Session binding | Both defeat manual entry | Proxy uses one convincing session |
| SIM swap | Delivery channel | Both target out-of-band | Swap redirects the channel |
| Recovery abuse | Policy workflow | Both bypass factors | Recovery uses a different path |
| Password spraying | Password | Both use repeated attempts | Spraying targets many accounts |

Defences overlap. Phishing-resistant authentication stops both fatigue and proxy attacks. Strong recovery controls stop recovery abuse.

## Implementation Controls in Django

The following illustrative snippet enforces a prompt cap and detects a burst before success. It is `NOT_TESTED`.

```python
from django.utils import timezone
from datetime import timedelta

MAX_PROMPTS = 3
WINDOW = timedelta(minutes=15)

def may_send_prompt(challenges, max_prompts: int = MAX_PROMPTS) -> bool:
    recent = [c for c in challenges
              if c.created_at > timezone.now() - WINDOW]
    return len(recent) < max_prompts

def success_after_burst(failed_count: int) -> bool:
    return failed_count >= max_prompts
```

Explanation: `may_send_prompt` checks recent challenges before sending another. `success_after_burst` flags a success that follows several failures. Expected output is Boolean in both cases. Error handling should fail closed on missing timestamps. Security considerations: store counters server-side and share them across instances. Limitations: this example omits notification and revocation. Testing should assert that the fourth prompt in a window is blocked and that a success after three failures raises an alert.

## Common Mistakes

Treating fatigue as a user education problem ignores the design flaw.

Alerting only on failures misses the successful approval.

Leaving approval-only prompts enabled for administrators violates current guidance.

Allowing unlimited pending challenges gives the attacker a free channel.

Failing to reset the password after an attack leaves the first factor compromised.

## Deep Dive into the Psychology and Engineering of Approval

The fatigue attack succeeds because it shifts the user's goal. In normal use, the user's goal is to authenticate. Under a prompt flood, the goal becomes making the notifications stop. Tapping approve is the fastest path to that goal, even when the user knows something is wrong. Security design must not rely on users maintaining a different goal under stress.

This is not a matter of intelligence or training. Attackers time floods during meetings, travel, or late evenings, when attention is low. They may send a legitimate-looking prompt first to establish context, then follow with a burst. Some campaigns call the victim on the phone and claim to be support staff while the prompts arrive. The social and technical channels reinforce each other.

The engineering response is to make blind approval impossible and to make bursts expensive. Number matching turns a tap into a task that requires reading a value from the primary channel. A prompt cap turns an infinite stream into a finite one. A cooldown adds time between bursts, which gives the user a chance to think and the defender a chance to alert.

> [!important]+ User reporting is a control
>
> A prominent "This was not me" action turns an annoying prompt into a security event. It also gives the user a clear path that does not involve approving anything.

### Attack Sequence with Synthetic Identities

Scenario one: `barbara.liskov@example.test` receives three prompts while in a meeting. She ignores them. The attacker stops because the verifier caps pending challenges. No session is created.

Scenario two: `dennis.ritchie@example.test` receives a prompt, then a phone call from an attacker claiming to be from the help desk. The attacker asks him to approve the prompt to "clear a lock". He approves. The session is created and the attacker immediately changes the recovery address. The detection rule for recovery change within five minutes of a step-up should have fired. This shows why post-authentication monitoring matters.

Scenario three: `margaret.hamilton@example.test` uses a hardware key with user verification. The attacker has her password and floods push prompts, but she has no push factor registered. The attack cannot proceed. Removing an unnecessary method removed an attack surface.

### Detection Rule Design

Build detection around sequences, not single events. A single failed prompt is normal. A burst followed by a success is not. Define a rule that triggers when more than N challenges are issued within a window and one is then approved. Set N from local telemetry; three is a reasonable starting point.

Add a second rule for the post-authentication window. If a session created after a burst performs a recovery change, a new factor binding, or a bulk export within five minutes, alert at high priority. These actions are the attacker's objectives.

Track source diversity. A flood from one address is easier to block than a flood distributed across many proxies. A success from an address different from the challenge origin may indicate a relay, though proxies often relay through the victim's browser.

Do not alert on every failed prompt. Alert fatigue in the security operations centre is as real as user fatigue. Tune with labelled exercises.

### Defences Ranked by Effectiveness

| Defence | Stops blind approval | Stops relay | Operational cost |
|---|---|---|---|
| Remove approval-only push | Yes | No | Low |
| Number matching | Mostly | No | Low |
| Prompt rate cap | Partially | No | Low |
| WebAuthn with user verification | Yes | Yes | Medium |
| Transaction detail in prompt | Partially | No | Medium |
| User training alone | Weak | No | Low |

The table shows why a layered approach is necessary. No single control in the top three stops a relay. Only an origin-bound method does.

### Logging Fields

Log challenge identifier, account identifier, device identifier, time, source address, challenge type, outcome, and number of prior challenges in the window. Do not log the transferred number or code. Include a reason code that distinguishes expiry, wrong value, throttle rejection, and approval.

Retain logs long enough to investigate a campaign that spans days. Aggregate metrics can be retained longer than raw events.

### Incident Response Checklist

Revoke all active sessions for the affected account. Disable the push factor temporarily. Reset the password because the attacker holds it. Review factor bindings and recovery changes in the incident window. Notify the subscriber through a channel that is not the phone. Search for other accounts targeted by the same source range. Preserve logs.

### Standards Mapping

NIST SP 800-63B no longer accepts the compare-and-approve out-of-band pattern. It requires transfer of a secret between channels and recommends a limit on push notifications since the last successful authentication. It requires verifiers to offer a phishing-resistant option at AAL2. [[04-Authentication-Assurance-Levels]] explains where those requirements sit in the assurance model.

## Additional Detection and Response Practice

Detection should focus on sequences. Design a rule that fires when more than three challenges are issued for one account within fifteen minutes and one is then approved. Tune the threshold from telemetry. A single failure is normal; a burst followed by success is not. Alert quality matters more than alert quantity.

A second rule covers the aftermath. If a session created after a burst performs a recovery change, a new factor binding, or a bulk export within five minutes, raise a high-priority alert. These are the attacker's objectives and they are visible in application logs. [[29-MFA-Middleware]] describes how to require step-up for those actions.

Track prompt counts since last success, as NIST recommends a limit on push notifications. Exceeding the limit should produce both a technical pause and a security event. A user who receives many prompts is under attack even if they never approve one.

User reporting is a control. Provide a clear action in the app and in the login interface. Train support staff to treat a report as an incident, not as a nuisance. Tell users that the service will never ask them to approve a prompt over the phone. Many campaigns combine a call with a prompt flood.

Response should revoke sessions, disable the affected factor, reset the password, and review binding events. The attacker holds the password, so changing only MFA leaves the first factor compromised. Notify through a channel that is not the phone if the phone is the attacked factor.

Residual risk remains even with number matching. A real-time proxy can display the matching number on a fake page and relay the approval. This is why phishing-resistant methods matter for privileged accounts. [[22-Real-Time-Phishing-Proxies]] describes the relay in detail.

## Case Studies and Response Exercises

Exercise one uses `ada.lovelace@example.test` with approval-only push. The lab sends five prompts in ten minutes and records that one is approved. The team then enables number matching and repeats the exercise. The approval rate falls. Finally the team adds a prompt cap of three and a success-after-burst alert. Each control is measured separately so the team knows which one provided the benefit.

Exercise two uses `grace.hopper@example.test` with WebAuthn. The same prompt flood has no effect because no push factor is registered. The attacker then tries a phishing page. The browser refuses to call the authenticator for the wrong origin. The exercise shows that removing an attack surface can be more effective than hardening it.

Exercise three uses `alan.turing@example.test` with number matching. A simulated proxy displays the matching number on a fake page and relays the approval. The login succeeds. The team adds step-up for recovery changes and a short session timeout. The attacker can enter the account but cannot complete the objective. This is defence in depth rather than a single fix.

After each exercise, write down what was observed, which control stopped which step, and what remained possible. This record becomes the threat model for the next review. Do not run exercises against accounts you do not own or have written permission to test.

### User Communication Templates

A notification about an unexpected prompt should say that someone may have the user's password, that they should not approve the request, and that they can report it with one action. It should not ask them to confirm any code. Support scripts should repeat the same message. A user who is told what to do is more likely to report than to approve out of frustration.

Training should be short and scenario based. Show an example of a flood, explain why tapping approve is harmful, and demonstrate the reporting action. Avoid technical detail about protocols. The message is simple: if you did not start the login, deny it and report it.

### Metrics Review

Review prompt counts, approval rates, abandonment rates, and the number of success-after-burst alerts each week. A falling prompt count after a cap indicates the control works. A rising alert count may indicate a campaign or a rule that is too broad. Compare with support tickets to distinguish attacks from user confusion.

## Additional Notes on Programme Governance

Treat prompt flooding as an incident class with its own runbook. The runbook should name the detection rule, the person who can revoke sessions, the notification channel, and the password reset step. A user who reports an unexpected prompt should not have to explain cryptography to get help.

Include fatigue in the threat model explicitly. Many teams model phishing as a single fake page and miss the repetition dimension. Write the attack chain into the model with the user as the targeted component. Record which controls act before approval and which act after. This makes it clear why notification and session revocation are part of the design.

Review the method inventory each year. If approval-only push is still enabled for any group, remove it. If a privileged group still relies on a manually entered code, plan migration to WebAuthn. [[13-MFA-Method-Comparison]] provides the comparison framework.

Measure training effectiveness through reporting rates rather than quiz scores. A user who reports an unexpected prompt is succeeding. A user who silently approves to stop noise is the failure the design must prevent.

## Last Review Point

A fatigue campaign is a race between the attacker's persistence and the user's patience. Design so the user never has to win that race. Remove approval-only prompts, cap the number of challenges, and make a report the easiest action. Add alerting on a success after a burst and revoke sessions when an attack is suspected. Phishing-resistant authentication removes the attack surface entirely for privileged groups.

## Additional Review Material

Consider how a mobile operating system groups notifications. A flood may be collapsed into a single summary, which reduces visible noise but also hides the individual prompts. Designers should not treat notification grouping as a defence. The verifier still receives each approval and creates a session.

Consider the difference between denial and abandonment. A user who taps deny is making a security decision. A user who ignores a prompt has not. Metrics should distinguish them. A high ignore rate with a later approval suggests the user was worn down rather than persuaded.

Consider the insider scenario. A support agent who can trigger prompts on behalf of a user can reproduce a fatigue attack without a password. Limit this capability, log it, and require a reason. An agent who initiates many challenges for one account should be reviewed.

Consider the recovery aftermath. After a fatigue attack, the attacker often changes recovery addresses. [[24-Weak-Enrollment-and-Recovery]] explains why recovery notifications are mandatory. A service that alerts on the prompt but not on the subsequent recovery has missed the most important signal.

## Summary

MFA fatigue exploits user attention with repeated approval prompts. NIST no longer accepts approval-only out-of-band flows. Require secret transfer, cap prompt rates, show context, alert on a success after a failure burst, and revoke sessions when an attack is suspected. Use phishing-resistant methods for privileged accounts. Continue with [[09-Push-Notification-MFA]], [[22-Real-Time-Phishing-Proxies]], and [[24-Weak-Enrollment-and-Recovery]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [CISA: Multi-Factor Authentication guidance](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
