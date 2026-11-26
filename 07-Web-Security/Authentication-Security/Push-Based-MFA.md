---
title: Push Based MFA
aliases:
  - Push Notification MFA
  - Push Approval
tags:
  - web-security
  - authentication
  - mfa
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Push Based MFA

> [!info]+ Key idea
>
> Push MFA sends an approval request to a registered device as a notification. It is convenient and widely used, but the approval is a human decision that attackers can wear down or phish, so it is weaker than an origin-bound credential.

## 1. Fundamentals

### 1.1 Definition

Push-based multi-factor authentication is a method where a login triggers a notification on a device the user previously registered. The notification shows a request to approve or deny the login. The user's response is sent back to the identity provider, which completes the authentication.

Unlike TOTP, the user does not type a code. Unlike WebAuthn, the user makes an explicit approval decision. That decision is both the convenience and the weakness.

### 1.2 Simple example

A user enters a username and password on a website. The site sends a push request through an identity provider. The user's phone shows a notification with the application name and location. The user taps approve. The site creates a session.

### 1.3 Why it became popular

Push approvals are easy for users. There is no code to copy and no device to carry beyond the phone most people already have. For organizations, push MFA raised the bar over password-only login and reduced help desk calls compared with hardware tokens.

### 1.4 Terminology

- Enrolled device: a device registered to receive approval requests.
- Push provider: the service that delivers the notification.
- Approval decision: the user's accept or deny action.
- Number matching: requiring the user to enter a number shown at login.
- Out-of-band: a channel separate from the browser session.

### 1.5 Comparison with other second factors

| Method | User action | Phishing resistant | Fatigue resistant |
|---|---|---|---|
| SMS code | Read and type code | No | Partial |
| TOTP app | Read and type code | No | Partial |
| Push approval | Tap approve or deny | No | No, unless number matching |
| WebAuthn passkey | Local biometric or PIN | Yes | Yes |

## 2. Architecture and Technical Internals

### 2.1 The flow

```mermaid
sequenceDiagram
  participant U as User Browser
  participant IDP as Identity Provider
  participant D as Enrolled Device
  U->>IDP: Submit username and password
  IDP->>D: Send push approval request
  D->>U: Show notification with context
  U->>D: User approves or denies
  D->>IDP: Return decision
  IDP->>U: Create session or reject
```

The identity provider waits for the decision. Some implementations poll for a result; others use a callback from the push service.

### 2.2 Enrollment

During enrollment, the device registers with the identity provider and receives a device identifier and a push token. The provider stores the mapping between the user and the device. Enrollment must be protected, because an attacker who enrolls their own device gains control of future approvals.

A strong enrollment flow requires an existing credential and a confirmation on the device. It should notify the user through other channels.

### 2.3 Notification content

A useful notification includes the application name, a general location derived from the login IP, a timestamp, and a device or browser description. Number matching adds a number the user must enter into the app. The notification should also offer a deny button and a way to report suspicious activity.

### 2.4 Binding to the login session

The approval request must be tied to a specific login attempt. A random request identifier links the browser session to the pending approval. Without this binding, an approval could be applied to a different session.

### 2.5 Server-side state

The provider stores pending requests with a short expiry. After a decision, the request is consumed. Repeated approvals of the same request must fail. This prevents replay of an approval response.

## 3. Security Analysis

### 3.1 Approval fatigue

An attacker with valid credentials sends many requests. The user eventually approves one. See [[MFA-Fatigue]]. Mitigation: number matching, rate limits, context, and rich notifications.

### 3.2 Phishing and relay

A user tricked by a fake login page may approve a push request that corresponds to the attacker's session. The notification context may not be enough for the user to notice. Number matching helps because the number on the real login page differs from the attacker's page.

### 3.3 Enrollment attack

An attacker who can enroll a device receives future approval requests. Mitigation: require strong reauthentication before enrollment and notify the user.

### 3.4 Device compromise

Malware on the enrolled device can approve requests without the user's knowledge. Mitigation: device health checks where available and phishing-resistant alternatives for high-value accounts.

### 3.5 Detection

Log pending requests, decisions, denials, and expiry. Alert on repeated requests, approvals from new devices, and approvals followed by security setting changes.

## 4. Practical Implementation

### 4.1 Creating a pending request

```python
import secrets
import time

def create_request(user_id, context, store, ttl=120):
    request_id = secrets.token_urlsafe(24)
    store[request_id] = {
        "user": user_id,
        "context": context,
        "created": time.time(),
        "expires": time.time() + ttl,
        "status": "pending",
    }
    return request_id
```

Explanation: the function creates a random request identifier and stores the login context. The dependency is the Python standard library. Expected output is a request identifier. A common error is to use a predictable identifier.

### 4.2 Resolving a decision

```python
def resolve_request(request_id, decision, store, user_id):
    record = store.pop(request_id, None)
    if not record or record["user"] != user_id:
        return False
    if time.time() > record["expires"]:
        return False
    return decision == "approve"
```

Explanation: the function consumes the request and checks user, expiry, and decision. Expected output is a boolean. A common error is to leave the request in the store after a decision, which permits replay.

### 4.3 Vulnerable and corrected approval

Here is a vulnerable handler.

```python
# Vulnerable: approval is accepted without binding to a request.
def vulnerable_approve(decision):
    return decision == "approve"
```

Here is the corrected handler.

```python
# Corrected: request binding, number matching, and expiry are required.
def safe_approve(request_id, decision, entered_number, store, user_id):
    record = store.get(request_id)
    if not record or record["user"] != user_id:
        return False
    if record["status"] != "pending" or time.time() > record["expires"]:
        return False
    if decision == "approve" and entered_number != record["matching_number"]:
        return False
    return resolve_request(request_id, decision, store, user_id)
```

The vulnerable handler accepts any approval string. The corrected handler checks binding, state, expiry, and the matching number.

### 4.4 Lab verification checklist

1. Confirm each request has a random identifier.
2. Confirm an expired request is rejected.
3. Confirm a request can be resolved only once.
4. Confirm approval without the matching number is rejected.
5. Confirm the notification includes context.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Policy configuration

Organizations should require number matching, limit pending requests, and set a short expiry. Privileged accounts should use phishing-resistant methods instead of push approvals.

### 5.2 Push provider trust

The organization trusts the push provider to deliver messages and report decisions. That provider becomes part of the authentication chain. Availability incidents can block logins, so plan a fallback that does not weaken security.

### 5.3 Risk-based decisions

An identity provider can evaluate the login risk before sending a push. A familiar device and network may require fewer steps. An unfamiliar context may require a stronger method. This reduces unnecessary prompts and fatigue.

### 5.4 Standards direction

NIST SP 800-63B treats out-of-band authentication as a lower assurance method. OWASP recommends number matching and careful enrollment. Readers should check vendor guidance for current implementation details.

## 6. Worked Examples and Deeper Analysis

### 6.1 A normal approval

A user signs in from a laptop at a familiar location. The provider creates a pending request with a random number `34`. The phone shows the application name, the city, and the number. The user types `34` into the app and approves. The provider consumes the request and creates a session.

### 6.2 An attack blocked by number matching

An attacker with the user's password starts a login. The provider shows a number to the attacker, not to the user. The user's phone shows a prompt, but the attacker cannot tell the user the correct number. The user either denies or enters the number from the real login page, which differs. Approval fails.

### 6.3 Case study: missing request binding

A provider uses a single pending request per account. An attacker starts two logins quickly. The second approval resolves both. The fix is a unique request identifier per login attempt.

### 6.4 Case study: enrollment without notification

An attacker enrolls a device using a stolen password. The user receives no notice. The attacker then approves their own logins. The fix is to require an existing strong factor and to notify through multiple channels after enrollment.

### 6.5 Testing locally

1. Build a local request store using the functions above.
2. Confirm random identifiers.
3. Confirm expiry behavior.
4. Confirm single use.
5. Confirm number matching rejects a wrong number.
6. Confirm notifications contain context.

Record observed behavior and mark untested steps.

### 6.6 Common errors

- No number matching. Fix: require it.
- No request binding. Fix: use unique identifiers.
- Long expiry. Fix: keep it short.
- Weak enrollment. Fix: require strong reauthentication.
- Treating push as phishing resistant. Fix: describe it accurately.

## 7. Design Review Checklist

1. Confirm number matching is enabled.
2. Confirm each login has a unique request identifier.
3. Confirm requests expire quickly and are consumed once.
4. Confirm notifications include context and a report option.
5. Confirm enrollment requires strong verification.
6. Confirm rate limits restrict repeated prompts.
7. Confirm logs capture decisions.
8. Confirm privileged accounts use stronger methods.
9. Confirm users receive enrollment and approval notices.
10. Test the full flow in a local lab.

## 8. Final Notes

Push MFA improved on password-only login but still depends on a human decision. Number matching and context reduce mistakes and fatigue. The strongest deployments move sensitive accounts to origin-bound credentials that remove the approval decision entirely.

## 9. Extended Discussion

### 9.1 Why push is convenient but limited

A push approval requires no code entry and works with a phone the user already carries. This explains its popularity. The limitation is that the user must decide under uncertain conditions. Attackers exploit that uncertainty. A method that removes the decision is inherently stronger.

### 9.2 Designing better notifications

Good notifications are specific. They name the application, show the time, show a coarse location, and include a number to type. They also provide a deny button and a report link. A vague notification trains users to approve without reading.

### 9.3 Handling offline devices

If the user's device is offline, the approval cannot be delivered. The provider should expire the request and let the user retry. A fallback method should be documented and should not silently reduce assurance.

### 9.4 Monitoring approval patterns

Approvals that arrive seconds after a prompt may indicate automated approval on a compromised device. Repeated denials followed by an approval indicate fatigue. These patterns are useful signals in a security monitoring system.

### 9.5 Learning path

A student can build a local push simulator with a request store, add a matching number, add expiry, and add context fields. Each step demonstrates one defense without needing an external push service.

## 10. Deep Dive

### 10.1 The enrollment chain

Enrollment is the foundation of push MFA. The user installs an application, proves identity with an existing credential, and registers a device identifier. The provider stores a mapping from the user to that device and a token used for delivery. If an attacker can complete enrollment, every later approval belongs to them. This is why enrollment should require reauthentication with an existing strong factor and should notify the user through a channel that is not part of the enrollment flow.

Organizations should also define what happens when a device is lost. The user needs a quick way to revoke the registration. The revocation should invalidate pending requests and all active sessions. A lost device that remains registered is a standing risk.

### 10.2 Notification delivery and latency

The approval path depends on an external delivery service. A push message may be delayed or lost. The provider must expire pending requests and allow the user to retry. A short expiry limits the window in which an attacker can use a captured approval. A long expiry improves usability but increases risk.

Latency also affects user perception. If a prompt arrives long after the login attempt, the user cannot connect the two events. The notification should include the time and the application so the user can judge it.

### 10.3 Device binding

A strong implementation binds the approval to the specific enrolled device, not just to the user account. The device holds a private key or token that signs the decision. The provider verifies that signature before accepting the approval. Without this binding, an attacker who learns a request identifier might forge an approval from another context.

### 10.4 Social engineering scenarios

An attacker may call the user and claim to be support staff, asking them to approve a prompt. Another scenario is a fake login page that displays a real number matching value obtained through a relay. Number matching raises the bar but does not eliminate determined social engineering. User education and addressable report buttons in notifications help.

### 10.5 Interaction with identity federation

Push MFA is often provided by an identity provider that also issues OpenID Connect tokens. See [[OpenID-Connect]]. The MFA decision becomes an input to the token issuance process. Downstream applications receive a token but do not know which factor was used unless the provider includes an assurance claim. This matters when an application needs to enforce a stronger method for a sensitive action.

### 10.6 Monitoring and incident response

A useful monitoring rule alerts when many prompts are denied in a short time, when a prompt is approved from a new device, or when approval is followed by a change to recovery settings. Incident responders should know how to revoke device registrations and invalidate sessions quickly. Practice the procedure before an incident.

### 10.7 Comparison with TOTP

Both push MFA and TOTP depend on a shared secret or a registered device. TOTP requires typing a code, which slows the user but also forces attention. Push approval is faster but easier to perform without reading. Number matching restores some of the attention by requiring a value from the login screen. See [[TOTP-and-HOTP]].

### 10.8 Planning a migration

An organization may begin with push MFA, add number matching, and then move privileged users to passkeys. Each step reduces a different risk. The migration plan should include user communication, enrollment support, and a clearance date for the older method. Leaving both methods active indefinitely preserves the weaker path.

### 10.9 Final checklist for learners

1. Enroll devices only after strong reauthentication.
2. Bind each approval to a unique login request.
3. Require number matching and show rich context.
4. Expire pending requests quickly and consume them once.
5. Rate limit prompts and alert on bursts.
6. Notify users after enrollment and approval.
7. Offer an origin-bound alternative for sensitive accounts.

### 10.10 Closing reflection

Push MFA sits in an interesting position. It is much better than password-only login and much weaker than passkeys. A learner should be able to explain both sides. It adds a second channel, which stops many simple attacks. But the approval decision is a human action that can be worn down or tricked.

When advising an organization, start from the threat model. For general users with low-value accounts, push MFA with number matching may be an acceptable balance. For administrators and anyone with access to sensitive data, prefer origin-bound credentials. State the reasoning explicitly so the choice can be reviewed later.

### 10.11 Additional scenarios for study

A user changes phones. The new device must be enrolled before the old one is wiped. A good flow supports two enrolled devices during the transition. A tester should confirm that both work and that the old one can be removed afterward.

A user travels and receives a prompt from a new location. Context helps them decide whether the request is theirs. If the location is wrong, they should deny and report. The report should trigger an investigation rather than simply silence notifications.

A push provider has an outage. Logins fail because the notification cannot be delivered. A documented fallback is needed, but it must not be a silent downgrade to a weaker method. Users should see a clear message and the organization should know that its authentication depended on an external service.

### 10.12 Final comparison

| Property | Push MFA | Passkey |
|---|---|---|
| User action per login | Approve prompt | Local biometric or PIN |
| Phishing resistant | No | Yes |
| Fatigue risk | High | None |
| Setup complexity | Low | Low to medium |

Push MFA is a practical step up from passwords. Passkeys are a better destination. Explain both honestly to users.

### 10.13 Last reminder

A pending request that never expires is a standing opportunity for replay. Always pair a pending approval with a short lifetime and a consumed state.

### 10.14 Closing thought

The notification is part of the security boundary. If it is delayed, lost, or unclear, the user cannot make a good decision. Test the delivery path as well as the approval logic.

## Summary

Push MFA approves logins through a notification on a registered device. It is convenient but vulnerable to fatigue and phishing. Number matching, request binding, context, rate limits, and strong enrollment improve it. Origin-bound credentials are the stronger long-term choice.

## References

- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [Microsoft Learn: Number matching for MFA push notifications](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match) — Microsoft. Accessed 2026-11-26.
- [FIDO Alliance Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-26.
