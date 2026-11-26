---
title: MFA Fatigue
aliases:
  - Push Bombing
  - MFA Prompt Bombing
tags:
  - web-security
  - authentication
  - mfa
  - social-engineering
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# MFA Fatigue

> [!info]+ Key idea
>
> MFA fatigue, also called push bombing, is an attack where an attacker repeats login requests until a tired or confused user approves one. The second factor is technically present, but the human decision has been worn down.

## 1. Fundamentals

### 1.1 Definition

MFA fatigue is a social engineering technique against push-based multi-factor authentication. An attacker who already has a username and password sends many login requests. Each request generates a push notification on the user's device. Most users deny or ignore the first requests. After many notifications, some users approve one to make them stop.

The attack does not break cryptography. It exploits human behavior. The authentication system treats the approval as valid because it came from the registered device.

### 1.2 Why it works

Push approvals are designed to be quick. A user sees a simple prompt and taps approve. Over time, users form a habit of approving without reading. Repeated notifications create annoyance and a desire to end the flow. Attackers rely on this habituation.

### 1.3 Simple example

An attacker buys a password from a credential leak. They log in to a service and trigger a push notification. The user denies it. The attacker triggers another. After twenty notifications late at night, the user approves just to stop the alerts. The attacker is logged in.

### 1.4 Terminology

- Push MFA: a second factor delivered as a notification to a registered device.
- Prompt bombing: sending many prompts in succession.
- Number matching: requiring the user to enter a number shown at login into the authenticator app.
- Habituation: the tendency to repeat an action without thinking after doing it many times.

### 1.5 Relationship to other attacks

MFA fatigue is distinct from phishing and from one-time-code interception. It does not require the user to visit a fake site. It exploits the real approval flow. See [[Push-Based-MFA]] and [[MFA-Bypass-Concepts]].

## 2. Architecture and Technical Internals

### 2.1 The attack sequence

```mermaid
flowchart LR
  A["Attacker Has Password"] --> B["Triggers Push Notification"]
  B --> C["User Denies or Ignores"]
  C --> B
  B --> D["User Approves to Stop Alerts"]
  D --> E["Attacker Session Established"]
```

The loop is the attack. Each iteration costs the attacker little, so they can sustain it longer than a user can.

### 2.2 Where the design fails

The approval prompt often shows minimal context. It may not show the attacker's location, the exact time, or the application name clearly. The user sees a generic request and has little information to judge it. The system also permits unlimited new requests, which gives the attacker the lever.

### 2.3 Number matching

Number matching changes the approval flow. The login page displays a number. The user must type that number into the authenticator app. An attacker who triggers a prompt cannot know the number shown to the user, so a blind approval fails. The user must look at the login screen, which encourages reading the context.

### 2.4 Contextual information

A good prompt shows the application name, the city or region of the request, a partial device or browser description, and the time. This information helps the user recognize an unfamiliar request. It is not a complete defense, because users may still ignore it, but it improves decisions.

### 2.5 Rate limiting

The identity provider should limit the number of pending prompts per account and the rate of new requests. After a threshold, it should block further attempts and alert the user. This directly attacks the repetition that makes the technique work.

## 3. Security Analysis

### 3.1 Root cause

The root cause is a confirmation step with weak binding to the login attempt and no limit on repetition. The user can approve a prompt without seeing the details of the request that generated it.

### 3.2 Prerequisites

The attacker needs valid first-factor credentials. Those may come from a breach, phishing, or purchase. This is why password protection still matters even when MFA is deployed.

### 3.3 Impact

A successful attack gives full account access within that session. Attackers often create persistent access, such as adding a new MFA method or an application credential, so the access survives password changes.

### 3.4 Detection

Detect by monitoring repeated denied prompts, many prompts from one source, prompts at unusual hours, and approvals followed by changes to security settings. Alert users through a separate channel when thresholds are crossed.

### 3.5 Prevention

Use number matching. Show rich context. Rate limit prompts. Allow users to report a suspicious prompt from the notification itself. Offer phishing-resistant methods such as passkeys, which remove the approval decision entirely.

### 3.6 Limitations of mitigations

Number matching and context reduce success but do not eliminate it. A determined attacker may still convince a user. Moving to an origin-bound credential is the stronger fix because no human approval is needed for each login.

## 4. Practical Implementation

### 4.1 Modeling prompt counts

```python
def allow_new_prompt(attempts, now, window=300, limit=3):
    recent = [t for t in attempts if now - t <= window]
    if len(recent) >= limit:
        return False, recent
    recent.append(now)
    return True, recent
```

Explanation: the function allows at most three prompts in a five-minute window. The dependency is the Python standard library. Expected output is a boolean and an updated list. A common error is to count all attempts forever, which would lock out legitimate users.

### 4.2 Generating a matching number

```python
import secrets

def new_matching_number():
    return f"{secrets.randbelow(100):02d}"
```

Explanation: the function generates a two-digit number from a secure source. Expected output is a string such as `42`. A common error is to derive the number from the time or the user ID, which an attacker could predict.

### 4.3 Vulnerable and corrected approval

Here is a vulnerable approval handler.

```python
# Vulnerable: any approval from the device is accepted.
def vulnerable_approve(device_id, prompt_id):
    return True
```

Here is the corrected handler.

```python
# Corrected: approval must match the number shown and the prompt must be fresh.
def safe_approve(device_id, prompt_id, entered_number, prompts, now):
    prompt = prompts.get(prompt_id)
    if not prompt or prompt["device"] != device_id:
        return False
    if now - prompt["created"] > 120:
        return False
    return entered_number == prompt["matching_number"]
```

The vulnerable handler ignores all context. The corrected handler checks the device, expiry, and matching number. A real system also consumes the prompt and logs the decision.

### 4.4 Lab verification checklist

1. Confirm a new prompt is rate limited after three attempts.
2. Confirm an approval without the matching number is rejected.
3. Confirm an old prompt is rejected.
4. Confirm the prompt shows application and location context.
5. Confirm repeated denials trigger an alert.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Policy options

An organization can require number matching for all push MFA, block prompts outside working hours where appropriate, and require a stronger method for privileged roles. Risk-based policies can raise the bar when a login comes from an unfamiliar network.

### 5.2 Migration to phishing-resistant methods

The long-term answer is to replace push approvals with passkeys or hardware keys. These methods require no repeated human decision and resist phishing. A phased migration can start with administrators.

### 5.3 User education

Teach users to deny unexpected prompts and to report them. Make reporting a one-tap action in the notification. Explain that a real service will not ask them to approve a request they did not start.

### 5.4 Standards direction

OWASP and vendor guidance recommend number matching and context. NIST SP 800-63B discusses the limits of out-of-band authentication. Readers should check current guidance because vendor implementations change.

## 6. Worked Examples and Deeper Analysis

### 6.1 An attack timeline

At 22:00 an attacker signs in with a leaked password. The service sends a push prompt. The user denies it. The attacker repeats every few seconds. By 22:03 the user has seen twenty notifications and taps approve to stop them. The attacker accesses the account and adds a new recovery method. The next day the user's password is changed, but the attacker still has access through the added method.

### 6.2 How number matching changes the timeline

With number matching, the login page shows `57`. The attacker's prompt asks the user to approve, but the user cannot see `57` because the attacker controls the login session. If the user opens the real login page, they see a different number. A blind approval fails, and the repeated prompts trigger rate limiting.

### 6.3 Case study: missing context

A push prompt shows only "Approve sign in?". A user approves because it looks routine. The service did not display the location or application. The fix is to include context and to require number matching.

### 6.4 Case study: persistent access

After a successful fatigue attack, the attacker registers a new MFA device. The user later changes the password, but the attacker still logs in. The fix is to alert on MFA enrollment and require reauthentication with an existing strong factor before adding a new one.

### 6.5 Testing locally

1. Build a local prompt simulator with a counter.
2. Confirm three prompts are allowed in five minutes.
3. Confirm a fourth is blocked.
4. Confirm approval without the number fails.
5. Confirm an expired prompt fails.
6. Confirm repeated denials generate an alert.

Record observed behavior and mark untested steps.

### 6.6 Common errors

- No rate limit on prompts. Fix: cap attempts.
- Approval without context. Fix: show location and application.
- No number matching. Fix: require it.
- Silent MFA enrollment. Fix: require strong reauthentication and notify.
- Treating push MFA as phishing resistant. Fix: describe it accurately.

## 7. Design Review Checklist

1. Confirm number matching is enabled.
2. Confirm prompts include application, location, and time.
3. Confirm rate limits and lockouts exist.
4. Confirm users can report suspicious prompts.
5. Confirm MFA enrollment requires strong verification.
6. Confirm repeated denials trigger alerts.
7. Confirm a path to phishing-resistant methods exists.
8. Confirm logs record prompt decisions.
9. Confirm user guidance is clear.
10. Test the attack sequence in a local lab.

## 8. Final Notes

MFA fatigue shows that adding a second factor is not enough if the factor depends on a tired human decision. Reduce repetition, add context, and bind approval to a number the user must read. The strongest fix is to remove the approval decision by using an origin-bound credential.

## 9. Extended Discussion

### 9.1 Why the attack is cheap

Each login attempt costs the attacker an automated request. Each notification costs the user attention. This asymmetry favors the attacker. Rate limiting restores balance by capping the number of attempts.

### 9.2 Habituation and interface design

Interfaces that show a single approve button encourage mindless tapping. Adding a number to type forces a brief pause and a look at the screen. This is an example of making the secure path the natural path through design rather than instruction.

### 9.3 Distinguishing legitimate repetition

A user may genuinely trigger several logins, for example across devices. Rate limits must not block normal behavior. Use a short window and a moderate threshold, and allow the user to see and clear pending requests.

### 9.4 Relationship to alerting

Alerts should go through a channel the attacker does not control. If the attacker has email access, an email alert may be ignored. A push notification to the registered device or a separate trusted channel is better.

### 9.5 Research direction

Research continues into usable second factors that resist both phishing and fatigue. Passkeys and other origin-bound credentials are the leading direction because they remove per-login approvals.

## 10. Deep Dive

### 10.1 The economics of prompt bombing

The attacker's cost per prompt is tiny. A script can send many requests with little effort. The user's cost per prompt is attention and interruption. This asymmetry is what makes the attack effective. Rate limiting changes the economics by capping the number of prompts that can reach the user. Notification grouping also helps by presenting several attempts as one alert.

### 10.2 Why users approve

Users approve for several reasons. They may believe the request is a glitch. They may want the notifications to stop. They may think a colleague triggered it. They may be tired or distracted. None of these reasons reflect a security decision. A design that relies on careful judgment under repeated interruption will fail for some users.

### 10.3 Number matching in detail

Number matching requires the login page to display a value and the authenticator app to accept that value. The attacker's session shows a different value from the user's view of the real site. The user must look at the screen and transfer the number, which interrupts habituation. Implementations should generate the number with secure randomness and expire it with the request.

### 10.4 Contextual signals

A prompt can include a map pin, a city, a browser type, and an application name. These signals help users recognize their own login. They are not perfect because location can be approximate and attackers can use proxies. A report button lets users flag a suspicious prompt even when they are unsure.

### 10.5 Detecting an active campaign

A campaign shows a burst of denials followed by an approval. It may come from one IP range or several. The account may then show immediate changes to recovery methods or new device enrollment. A monitoring rule that combines these signals can identify the attack quickly. Auto-blocking further prompts after a threshold is a strong control.

### 10.6 Post-incident actions

After a successful fatigue attack, revoke all sessions, remove newly added MFA methods, review recovery settings, and check for durable access such as application credentials. Reset the password because the attacker likely has it. Notify the user and explain what happened. See [[Session-Revocation-and-Monitoring]].

### 10.7 Limitations of education

Training users to deny unexpected prompts is useful but unreliable under pressure. Technical controls should carry the defense. Number matching and rate limits work even when a user is tired. The strongest control is removing the decision through an origin-bound credential.

### 10.8 Relationship to phishing

A phishing page that collects a password can lead to a push prompt. The user may approve because the prompt appears at the same time as their own login attempt. The two attacks chain together. This is another reason to prefer credentials that cannot be used on a fake origin.

### 10.9 Final checklist for learners

1. Require number matching on every push approval.
2. Show application, location, and time in the prompt.
3. Cap pending requests and rate limit new ones.
4. Provide a one-tap report action.
5. Require a strong factor before enrolling a new device.
6. Alert on bursts of denials followed by approval.
7. Move privileged accounts to passkeys or hardware keys.

### 10.10 Closing reflection

MFA fatigue is a reminder that a security control can be present and still ineffective. The second factor exists, the notification arrives, and the user approves. The system behaves exactly as designed. The flaw is in the design assumption that a human will make a careful decision under repeated interruption.

The broader lesson is to prefer controls that do not depend on perfect human behavior. Number matching improves the situation because it forces a look at the screen. Origin-bound credentials remove the decision entirely. When evaluating any authentication method, ask what the user must do correctly for the security to hold. The fewer decisions, the more robust the design.

### 10.11 Additional scenarios for study

A holiday period is a common time for fatigue attacks because users are distracted and support is thin. An attacker who knows this can time a campaign for weekends. Defenses should not depend on staff being available to respond. Automated rate limits and blocks work at any hour.

A second scenario is a user who manages many accounts. Each service may send its own push prompt. The user may confuse one service's request with another. Clear application names in the notification reduce this confusion. A generic prompt that says only Approve is especially dangerous.

A third scenario is a help desk that receives a call from an attacker claiming the prompts are their own. Verification is essential. The help desk should never approve a reset or enroll a device based only on a phone call.

### 10.12 Final comparison

| Defense | Effect on fatigue | Effect on phishing |
|---|---|---|
| Number matching | Strong reduction | Moderate reduction |
| Rich context | Moderate reduction | Moderate reduction |
| Rate limiting | Strong reduction | Little |
| Passkeys | Removes decision | Strong resistance |

Number matching is the best quick fix. Passkeys are the strongest long-term answer because they remove the repeated approval entirely.

### 10.13 Last reminder

An alert that fires after many denials is only useful if someone acts on it. Assign an owner and a response time to every fatigue rule.

### 10.14 Closing thought

A fatigue campaign is cheap for the attacker and costly for the user. Rate limiting restores the balance. Treat it as a required control, not an optional tuning parameter.

### 10.15 Final note

If a service reports that a user approved a suspicious prompt, treat it like a credential compromise. Revoke sessions, remove newly added factors, and review recovery settings. The approval gave the attacker a valid authentication decision.

## Summary

MFA fatigue wears down the human approval step in push authentication. Attackers repeat prompts until a user approves. Defenses include number matching, rich context, rate limiting, reporting, and migration to phishing-resistant credentials.

## References

- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [Microsoft Learn: Number matching for MFA push notifications](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match) — Microsoft. Accessed 2026-11-26.
- [FIDO Alliance Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-26.
