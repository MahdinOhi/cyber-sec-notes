---
title: SIM Swapping and OTP Interception
module: Identity and Access Management
category: Security
difficulty: Intermediate
tags:
  - mfa
  - sim-swap
  - sms
  - pstn
  - interception
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SIM Swapping and OTP Interception

> [!info]+ Key idea
>
> SIM swapping moves a victim's telephone number to an attacker-controlled device, so SMS codes arrive to the attacker. NIST classifies PSTN out-of-band authentication as restricted and requires alternatives, notice, and risk indicators.

## Introduction

A SIM swap occurs when a mobile carrier is persuaded to associate a subscriber's telephone number with a new subscriber identity module, shortened to SIM. The legitimate phone loses service. The attacker's device receives calls and messages sent to that number, including one-time passwords.

The attack targets the delivery channel, not the application. The verifier generates a correct code and sends it to the registered number. From the verifier's point of view, everything worked. The failure is that the number no longer identifies the intended person.

NIST SP 800-63B classifies use of the public switched telephone network, shortened to PSTN, for out-of-band authentication as restricted. At publication it is the only restricted authenticator listed. NIST requires organisations to assess and accept the risk, offer a non-restricted alternative, provide meaningful notice, and consider risk indicators such as device swap, SIM change, and number porting.

This note explains the attack variants, the trust boundaries, detection signals, defences, and incident response. It builds on [[06-SMS-and-Email-OTP]] and connects to [[02-Factor-Independence]] and [[04-Authentication-Assurance-Levels]].

## Attack Variants

SIM swap is the best-known variant, but several related attacks exist.

Number porting transfers a number from one carrier to another. An attacker with sufficient identity information can request a port. The victim's service moves to the attacker's carrier.

Signalling attacks exploit weaknesses in mobile network protocols such as SS7 and diameter. An attacker with access to signalling networks can redirect messages or calls without touching the victim's SIM. These attacks require more resources but have been demonstrated.

Malware on a phone can read SMS messages or notifications. An attacker who tricks a user into installing an application with notification access can capture codes without changing the SIM.

Social engineering at the carrier is the common path for SIM swap. The attacker uses personal information gathered from breaches or public sources to pass identity checks. Some attacks involve corrupted or bribed employees.

Email interception is the analogous attack for email OTP. An attacker who takes over a mailbox, sets forwarding rules, or resets the mailbox password receives the codes.

```mermaid
flowchart TD
  A["Attacker gathers identity information"] --> B["Carrier request to swap or port number"]
  B --> C["Number moved to attacker device"]
  V["Verifier generates valid SMS code"] --> D["PSTN delivers to registered number"]
  D --> C
  C --> E["Attacker submits code"]
  E --> F["Session granted to attacker"]
  G["Risk indicators and non-PSTN alternative"] --> B
```

The diagram shows that the verifier's process is correct. The trusted boundary is the telephone number, which changed underneath it.

## Why the Method Is Restricted

NIST defines restricted authenticators as those whose ability to resist attacks has degraded. Acceptance requires the organisation to assess, understand, and accept the risk and acknowledge that the risk will likely increase over time. Specific obligations include offering at least one non-restricted alternative, giving meaningful notice to subscribers, and considering risk indicators before using the channel.

Verifiers should ensure alternatives are available to all subscribers, particularly in areas with limited telephone coverage. Setting or changing a registered telephone number is binding a new authenticator and must follow the strong binding process.

NIST also states that federal agencies must offer phishing-resistant authentication for staff, contractors, and partners. SMS cannot satisfy that requirement.

## Trust Boundaries

The verifier trusts four things it does not control in an SMS flow: the carrier's identity process, the number-to-device mapping, the signalling network, and the handset. Each is a potential failure point.

A useful rule is to treat the telephone number as an address, not as an identity. An address can be reassigned. A cryptographic authenticator is bound to a key, which is much harder to reassign without detection.

This is why TOTP is stronger than SMS even though both produce a six-digit code. TOTP's bound object is a secret in the authenticator, which does not change when a phone number moves. [[07-TOTP]] explains the mechanism.

## Detection Signals

Verifiers have limited visibility into carrier events, but some signals are useful.

Carrier-provided indicators include recent SIM change, number porting, and device swap. Where these are available, check them before delivering a code to the number.

Application-level signals include a login from a new device or location, a code request soon after a profile change to the phone number, repeated code requests, and a change of number followed immediately by a successful login.

Behavioural signals include a session that begins on a familiar device but uses a number changed in the last hour, or a user who reports losing service before a login attempt.

Treat signals as triggers for step-up or denial, not as proof. NIST allows fraud indicators to prompt additional controls but says they do not change the AAL and do not substitute for a factor. Assess efficacy and negative impact, and include them in a privacy risk assessment.

> [!important]+ Bind number changes strongly
>
> Changing the registered telephone number is a new authenticator binding. Require an authenticated session at the required level, verify a code at the new number, and notify the previous number where possible.

## Defences

The most effective defence is not to rely on PSTN. Offer TOTP, hardware keys, or passkeys. Make SMS an exception with notice.

If SMS must be used, require a second method for sensitive actions. Step-up to a phishing-resistant factor before changing recovery addresses, exporting data, or granting privileges.

Use carrier APIs where available to detect porting and SIM changes. Combine them with application signals.

Bind number changes to a strong session and notify the subscriber through email or another channel. Give a clear warning about the restricted status of SMS at enrollment.

Rate limit code requests and failed attempts. A SIM swap attack often includes a burst of attempts while the attacker tests access.

## Comparison of Channel Risks

| Channel | Reassignment risk | Third-party dependency | Phishing resistant |
|---|---|---|---|
| SMS to PSTN | High | Carrier and signalling network | No |
| Voice call to PSTN | High | Carrier | No |
| Email | Medium | Mail provider | No |
| TOTP application | Low if device is secure | None | No |
| Hardware key | Very low | None | Yes |
| Smart card certificate | Very low | CA for lifecycle | Yes |

## Incident Response

When a SIM swap is suspected, revoke active sessions, disable SMS as a factor for the account, and require recovery through a strong method. Notify the subscriber through a channel that is not the phone number, such as email or an already authenticated app.

Review recent events. Look for a number change, a new factor binding, recovery code use, and sensitive actions in the hours after the swap. If an attacker bound a factor, revoke it and require re-enrollment.

Reset the password if it may have been exposed, because the attacker often holds it. Report the swap to the carrier and preserve application logs with timestamps and source addresses.

Support staff must never accept a code from a caller. A user who has lost their phone cannot prove identity by reading a code from the attacker's device.

## Worked Scenarios with Synthetic Identities

Scenario one: `katherine.johnson@example.test` uses SMS as a second factor. An attacker swaps the SIM and receives a code. The service has no alternative and no porting signal. The attack succeeds. This illustrates why PSTN is restricted.

Scenario two: `grace.hopper@example.test` uses TOTP on a phone. The attacker swaps the SIM. The attacker receives no codes because TOTP does not use the network. The attack fails. This shows the value of local code generation.

Scenario three: `alan.turing@example.test` has SMS as a backup. The carrier reports a SIM change in the last hour. The verifier requires step-up with a WebAuthn credential before accepting an SMS code. The attacker cannot provide it.

## Implementation Guidance

Use a maintained library for code generation and hashing. Store challenge records with a short expiry and single-use enforcement as described in [[06-SMS-and-Email-OTP]]. Keep the registered number in a protected field and require step-up to change it.

If a carrier indicator is available, store the time it was checked and the result. A stale indicator should not be treated as current.

Log number changes, code requests, code outcomes, and step-up decisions. Do not log the code or the full telephone number in analytics.

## Common Mistakes

Treating SMS as phishing resistant is a policy error.

Binding a new number from a password-only session gives the attacker the factor.

Ignoring notice requirements for restricted authenticators creates compliance risk.

Assuming the user will notice a lost connection before the attacker acts is unsafe.

Failing to offer an alternative excludes users and violates the restricted-authenticator rules.

## Deep Dive into Channel Trust and Detection

A telephone number is an address, not an identity. The distinction is easy to state and easy to forget. A verifier that treats the number as proof of possession of a device trusts a mapping maintained by a carrier. That mapping can change without the verifier's knowledge.

The trust chain in an SMS flow has four links. The verifier generates a secret. The messaging provider sends it to a number. The carrier routes it to a SIM. The handset displays it. An attacker can attack any of the last three links. TOTP removes all three by generating the code on the device.

Signalling attacks deserve special mention because they do not require the victim to notice anything. Research has demonstrated interception through SS7 and diameter weaknesses. The cost is higher than a social engineering call, but the attack scales across victims on the same network. A verifier has almost no visibility into it. This is a major reason NIST restricts PSTN out-of-band authentication.

> [!warning]+ The restricted status is dynamic
>
> NIST states that it may adjust the restricted status of PSTN out-of-band authentication as the threat landscape evolves. Recheck the current publication before updating policy.

### Carrier Indicators

Some providers expose signals about a number. Recent porting, SIM replacement, device change, and line type can inform risk decisions. Use them as triggers for step-up, not as proof. A legitimate user may replace a phone or change carriers.

When an indicator is available, store the time it was checked and the value. A stale indicator should not be treated as current. If the indicator service is unavailable, fail closed for high-value actions.

Privacy matters. Number intelligence can reveal sensitive information. Collect only what the policy needs, define retention, and include the use in a privacy assessment. NIST requires organisations to assess fraud indicators for efficacy and negative impact.

### Attack Sequence with Synthetic Identities

Scenario one: `grace.hopper@example.test` uses SMS as her only second factor. An attacker submits a porting request with personal data from a breach. The number moves to the attacker's device. The verifier sends a valid code to the registered number, which is now controlled by the attacker. The login succeeds.

Scenario two: `katherine.johnson@example.test` uses TOTP. The same porting attack occurs. The attacker receives no code because TOTP does not use the telephone network. The attack fails.

Scenario three: `alan.turing@example.test` has SMS as a backup. The carrier reports a SIM change one hour ago. The verifier requires step-up with a hardware key before accepting any SMS code. The attacker cannot provide it.

### Detection Rules

Alert on a number change followed by a login within one hour. Alert on a login from a new device when the number changed in the last day. Alert on repeated code requests from different source addresses for one account. Alert on a user report of lost service, because it may be the first sign of a swap.

Cross-account correlation helps. An attacker who swaps one number often targets several. A burst of number changes across accounts from one support channel or source range deserves investigation.

### Defences Ranked by Effectiveness

| Defence | Stops swap | Stops signalling interception | Cost |
|---|---|---|---|
| Remove PSTN as a factor | Yes | Yes | Medium |
| TOTP in dedicated app | Yes | Yes | Low |
| Hardware security key | Yes | Yes | Medium |
| Step-up on number change | Mostly | Partially | Low |
| Carrier porting indicator | Partially | No | Medium |
| User notice about risks | No | No | Low |

Notice and alternatives are compliance requirements, not sufficient defences on their own. NIST requires both.

### Incident Response Checklist

Revoke sessions, disable SMS as a factor, notify through email or an authenticated app, and review binding and recovery events. Reset the password if it may be compromised. Contact the carrier. Ask the subscriber whether they lost service. Preserve logs with number change timestamps.

### Standards Mapping

NIST SP 800-63B lists PSTN out-of-band authentication as a restricted authenticator. It requires an alternative, meaningful notice, risk indicators, and support for users with limited coverage. It also requires verifiers to consider device swap, SIM change, and number porting before using the channel. [[06-SMS-and-Email-OTP]] covers the implementation requirements for the codes themselves.

## Additional Detection and Response Practice

Detection starts with number changes. Treat a change of registered telephone number as a binding event requiring an authenticated session at adequate assurance and a confirmation code. Alert when a change is followed by a login within one hour. Alert when a login comes from a new device while the number changed recently. These sequences are rare in legitimate use.

Carrier indicators, where available, add a second layer. Recent porting, SIM replacement, and device swap can trigger step-up. Store the time of the check and the value. A stale indicator should not be treated as current. If the indicator service is unavailable, fail closed for high-value actions.

Cross-account correlation helps. An attacker who swaps one number often targets several accounts. A burst of number changes from one support channel or source range deserves investigation. Track the actor for agent-assisted changes.

Response should revoke sessions, disable SMS for the account, and notify through email or an authenticated app. Reset the password if it may be compromised. Review factor bindings and recovery events in the incident window. Contact the carrier and preserve logs with timestamps.

User guidance is part of the control. Explain that SMS is restricted because the number can be reassigned. Warn about unexpected loss of service, which may indicate a swap. Offer TOTP or a hardware key as an alternative. NIST requires both notice and an alternative.

Residual risk cannot be eliminated while PSTN is accepted. Signalling interception does not require the victim to notice anything, and the verifier has almost no visibility. This is the fundamental reason to prefer local code generation or public-key authentication. [[06-SMS-and-Email-OTP]] covers the implementation rules for codes.

## Case Studies and Response Exercises

Exercise one uses `grace.hopper@example.test` with SMS as the only second factor. A simulated port moves the number to a test device. The verifier sends a valid code to the registered number, which the test device receives. The login succeeds. The exercise demonstrates that the verifier's process was correct and the channel was not.

Exercise two uses `katherine.johnson@example.test` with TOTP. The same simulated port occurs. No code arrives on the test device because generation is local. The login fails. The contrast shows why removing the delivery channel is stronger than adding detection.

Exercise three uses `alan.turing@example.test` with SMS as a backup and a carrier porting indicator. The indicator triggers step-up with a hardware key. The simulated attacker cannot provide it. The exercise shows how an indicator can raise a requirement without becoming a factor.

Document each result with the synthetic identity, the signal observed, and the decision made. Never test against real telephone numbers. Use a lab simulator for all message delivery.

### Policy Language Example

Write policy in plain language. State that PSTN out-of-band authentication is accepted only as a backup, that users receive notice of its risks, that a non-restricted alternative is always offered, and that number changes require an authenticated session at adequate assurance with confirmation. State that porting or SIM change indicators trigger step-up. State that recovery uses a separate channel.

A policy that names the standard and the date is easier to review. NIST may change the restricted status of PSTN out-of-band authentication as threats evolve, so include a review date.

### Residual Risk Statement

Even with all controls, a signalling interception may be invisible to the verifier. The honest residual risk statement is that SMS authentication provides protection against opportunistic password theft but not against a targeted attacker with carrier or signalling access. Document this rather than claiming strong MFA. Offer a stronger method and measure adoption.

## Additional Notes on Programme Governance

Maintain a written list of accepted channels by assurance level. State that PSTN out-of-band is a backup with notice and an alternative, that TOTP is acceptable in combination with a password, and that public-key methods are preferred for privileged access. Link the list to NIST SP 800-63B and set a review date.

Include the carrier in the incident runbook. Know how to report a suspected swap, what information the carrier requires, and how quickly it can act. The organisation cannot control the carrier, but it can reduce delay.

Train support staff to recognise the signs. A user who suddenly loses service and reports an unexpected login may be a victim. The agent should revoke sessions and disable SMS without asking the user to read any code.

Review adoption of alternatives. A service that offers TOTP but has only a small fraction of users enrolled still carries most of the risk. Track the percentage of accounts with a non-PSTN factor and set a target.

## Last Review Point

The telephone number is an address that can be reassigned. Treat it as a risk signal and a delivery destination, not as proof of possession. Offer TOTP or public-key authentication as the primary path, keep SMS as a documented restricted exception with notice, verify number changes in an authenticated session, and check porting indicators where available. Respond to a suspected swap by revoking sessions and notifying through another channel.

## Additional Review Material

Consider the case of a corporate-managed phone. Mobile device management may detect a SIM change or enforce a policy that blocks enrollment on an unmanaged device. Use these capabilities where available. They add a signal that the verifier would otherwise lack.

Consider the case of a user travelling internationally. A legitimate roaming change can resemble a port. Treat travel as a reason to step up, not to deny. A strict rule that blocks all foreign logouts will harm users and provide little security because attackers can route through domestic proxies.

Consider voice calls as an alternative to SMS. They share the same PSTN trust problem and add the risk of caller ID spoofing. Voice biometrics are prohibited by NIST in this context. Treat voice as a restricted delivery channel, not as a stronger factor.

Consider the audit record. Log the registered number as a masked value, the time of change, the verification method, and the actor. Do not store the full number in analytics. A number is personal data even though it is not a cryptographic secret.

## Closing Summary Extension

A final operational rule is to measure adoption of the alternative. A service that offers TOTP but leaves most users on SMS has not reduced risk much. Track the share of accounts with a non-PSTN factor and set a migration target. Make the stronger method the default at enrollment and keep SMS as an explicit choice with notice. This is consistent with the NIST requirement to offer a non-restricted authenticator and with the broader principle in [[13-MFA-Method-Comparison]].

## Final Validation Note

Before closing the review, confirm that the service masks telephone numbers in every user-facing surface and log. A number displayed in full in a support dashboard is personal data that does not need to be there. Keep only the last digits where a human needs to identify the destination. This small change reduces the value of a dashboard screenshot and supports the privacy assessment NIST requires for fraud indicators.

## Summary

SIM swapping and OTP interception redirect the delivery channel rather than breaking the code. NIST restricts PSTN out-of-band authentication and requires alternatives, notice, risk assessment, and strong binding of numbers. Prefer TOTP or public-key methods, check SIM and porting indicators where available, step up for sensitive actions, and respond to suspected swaps by revoking sessions and reviewing binding events. Continue with [[06-SMS-and-Email-OTP]] and [[22-Real-Time-Phishing-Proxies]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [CISA: Multi-Factor Authentication guidance](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
- [FTC guidance on SIM swapping](https://consumer.ftc.gov/articles/what-know-about-sim-swapping-and-how-protect-yourself) — FTC. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
