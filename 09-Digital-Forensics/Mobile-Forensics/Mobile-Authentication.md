---
title: Mobile Authentication
aliases:
  - Mobile Device Lock State
  - Passcodes and Biometrics Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - authentication
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Mobile Authentication

> [!info]+ Key idea
>
> Authentication state decides which keys a device can use. A locked device that has been unlocked since boot can expose more data than a device that rebooted moments ago, even though both show the same lock screen.

Authentication is the gate between an examiner and encrypted mobile data. Passcodes, patterns, biometrics, and device management rules all affect that gate. This note explains the states and their forensic meaning. Deep key handling is in [[iOS-Data-Protection]] and [[Android-Keystore]]. The vault does not provide methods for bypassing authentication.

## Fundamentals

### Definition and Purpose

Authentication is the process of confirming that the person using a device is authorized. A passcode, pattern, password, or biometric may serve this purpose. The device uses the result to release keys and allow actions.

For forensics, authentication matters because keys depend on it. The examiner records authentication state before any acquisition and avoids actions that change it.

### Key Terms

- Passcode is a short code used to unlock a device.
- Biometric is a physical characteristic used for matching, such as a fingerprint or face.
- Lock state describes whether the screen is currently locked.
- BFU means Before First Unlock, after boot but before a successful unlock.
- AFU means After First Unlock, after at least one unlock since boot.
- Rate limiting delays or blocks attempts after failures.
- Device management policy can enforce passcode rules.
- Keyguard is the Android component that manages the lock screen.

### Authentication Methods

| Method | Platform | Forensic note |
|---|---|---|
| Numeric passcode | Both | Participates in key derivation |
| Pattern | Android | Stored as a protected value |
| Alphanumeric password | Both | Stronger key material |
| Fingerprint | Both | Requires enclave or TEE matching |
| Face recognition | iOS and some Android | Requires secure matching |
| Device management pin | Managed devices | Policy controlled |

## Technical Internals

### iOS Authentication

A passcode is combined with device hardware material to derive keys. The Secure Enclave performs the operation and enforces rate limits. A successful unlock releases the system keybag for the current boot cycle. After a reboot, the passcode is required again before biometric unlock works.

A device in BFU state can expose only files in classes that do not require the passcode. A device in AFU state can expose classes available after first unlock. An unlocked device can expose more classes. A reboot moves AFU back to BFU.

### Android Authentication

Android uses a lock screen component called Keyguard. A PIN, pattern, or password unlocks the device. Biometrics can unlock a device after the user has authenticated once since boot. Credential encrypted files require the unlock. Device encrypted files are available before unlock.

Application keys may be bound to user authentication. A key that requires authentication cannot be used after a reboot until the user authenticates again. This is similar in effect to iOS protection classes.

### Rate Limiting and Lockout

Both platforms enforce increasing delays after failed attempts. A device may become disabled after many failures. A restore may be required, which can destroy data. An examiner must not perform repeated attempts.

A lockout state is evidence that failures occurred. It is not evidence of who caused them. Record the state and do not attempt to clear it.

### Biometric Constraints

Biometric matching happens in secure hardware. The main operating system receives a success or failure result. Templates are not exposed. A biometric match may satisfy an application key requirement.

An examiner must not use another person's biometric features to unlock a device. Lawful guidance varies. The vault does not provide such instructions.

### Device Management

Mobile device management can require a passcode of a certain length, set auto-lock time, and trigger remote wipe. A managed device may have policy records in its configuration. These records show policy state, not user action.

Remote wipe is a risk during acquisition. Network isolation may be considered before collection. Any decision must be recorded.

## Forensic Analysis

### Observable Evidence

Authentication evidence includes lock state, time since boot, enabled methods, failed attempt counters, and policy settings. Each is a state observation.

A failed attempt counter shows that failures were recorded. It does not identify the person. A policy setting shows configuration. It does not show who configured it.

### Mapping State to Method

A locked BFU device may only support a backup through a lawful password. An AFU device may support more file access. An unlocked device may support full file system extraction. The method follows the state.

### Supported and Unsupported Conclusions

An AFU state supports the conclusion that the device unlocked at least once since boot. It does not prove who unlocked it. An enabled biometric setting supports the conclusion that biometric unlock was configured. It does not prove that a biometric was used.

### Reliability and Correlation

State recorded by the operating system is structural. Application content is weaker. A cloud account record may corroborate an account but not a specific unlock.

## Practical Implementation

### Lab Environment

Use synthetic state records. Do not interrogate a real device with failed attempts.

### Example: Recording Authentication State

```text
Evidence ID: MOB-AUTH-0005
Device model: SYNTHETIC-TEST-DEVICE
Screen locked at collection: yes
Unlocked since boot: no
Reported methods: synthetic value
Failed attempt counter: not recorded in this lab exercise
Network state: isolated
Acquisition method: logical export from synthetic data
```

Purpose: the record captures state that controls key availability. Interpretation: each line is an observation. Limitations: values are synthetic.

Validation status: NOT_TESTED.

### Example: Summarizing Synthetic State

```python
from pathlib import Path

source = Path.home() / "mobile-lab" / "authentication" / "states.txt"
lines = [line.strip() for line in source.read_text(encoding="utf-8").splitlines() if line.strip()]

states = {}
for line in lines:
    key, _, value = line.partition("=")
    states[key.strip()] = value.strip()

print("Locked:", states.get("locked", "unknown"))
print("Unlocked since boot:", states.get("afu", "unknown"))
```

Objective: the script parses a synthetic state file. Expected output is two labelled states. Interpretation: a state description is a snapshot at a time. Error handling: missing keys produce `unknown`. Limitations: the script does not validate values.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Reboot Risk

A reboot destroys memory resident keys. An examiner avoids reboots and records any unexpected restart. A device that reboots should be re-documented before further work.

### Lawful Access

When authentication blocks access, the correct action is to seek lawful disclosure of the passcode or use a supported service. The vault does not provide bypass instructions. A statement of limitation is better than an unsupported method.

### Limits to State

- Lock state and time since boot limited available keys.
- Biometric configuration does not prove biometric use.
- Rate limits prevent repeated attempts.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development

Early phones used simple PINs stored in vendor memory. A passcode protected access to contacts and messages. It did not participate in encryption. An examiner could often read storage without it.

Smartphones linked authentication to encryption. A passcode became part of key derivation. A locked device was no longer just a screen barrier. It was a cryptographic gate.

Biometrics added convenience. Fingerprint and face matching happened in secure hardware. A successful match could release keys without typing. A reboot usually required the passcode again.

Device management added policy. An organization could require a passcode length and set auto-lock. A managed device could be wiped remotely. Each change affected what an examiner could do.

### iOS Authentication in Detail

A passcode is combined with device hardware material to derive keys. The Secure Enclave performs the operation and enforces rate limits. A successful unlock releases the system keybag for that boot cycle. The keybag holds class keys used by Data Protection.

After a reboot, the passcode is required before biometric unlock works. This is why a device that rebooted exposes fewer files than one that was unlocked earlier. The examiner records time since boot.

A device in Before First Unlock state exposes only classes that need no passcode. An After First Unlock device exposes more. An unlocked device exposes more again. These states are not the same as the screen appearance.

### Android Authentication in Detail

Android uses the Keyguard component for the lock screen. A PIN, pattern, or password unlocks the device. Biometrics can unlock after a successful authentication since boot. Credential encrypted files require the unlock. Device encrypted files are available before it.

Application keys may be bound to user authentication. A key that requires authentication cannot be used after a reboot until the user authenticates again. This is similar in effect to an iOS protection class.

A device management policy may require a certain passcode complexity. The policy state is recorded by the system. It shows configuration, not user action.

### Rate Limiting and Lockout Details

Both platforms enforce delays after failed attempts. The delay grows with each failure. After many failures, a device can become disabled. A restore may be required and can destroy data.

An examiner must not perform repeated passcode attempts. A passcode used in acquisition must come from lawful disclosure. A device in a disabled state is recorded, not cleared.

A failed attempt counter is evidence that attempts occurred. It does not identify the person. An examiner does not interpret a high count as proof of an attack.

### Biometric Constraints

Biometric matching is performed in secure hardware. The template is not exposed. The main system receives a result. A biometric match may satisfy an application key requirement.

An examiner must not use another person's biometric features. Lawful guidance varies. The vault does not provide such instructions. A setting that biometric unlock is enabled shows configuration, not use.

### Device Management Effects

Mobile device management can require passcode rules, set auto-lock time, and trigger remote wipe. A managed device may show policy records. These records show configuration. They do not show who configured them.

Remote wipe is a risk during acquisition. Network isolation may be considered. A decision to isolate or not is recorded with its reason.

### State Mapping to Acquisition

A locked device that has never been unlocked since boot may only support a lawful backup. An After First Unlock device may support file system access. An unlocked device may support a broad extraction. The method follows the state.

A reboot moves the device backwards and destroys memory resident keys. An examiner avoids reboots. A device that powers off due to a dead battery has the same effect.

### Validation and Reporting

Validate state recording on a synthetic device profile. Record the state, the time since boot, and the method outcome. A tool that claims to determine state should be validated against a known profile.

A report should name the state at the start and end, the time since boot, the enabled methods, and the consequence for key availability. A passcode value is never written into the note.

### State Matrix in Detail

| Condition | Screen | Keys in memory | Typical access |
|---|---|---|---|
| Powered off | Off | None | No user data |
| Booted, never unlocked | Locked | Hardware only | Classes needing no passcode |
| Unlocked once, now locked | Locked | Class keys resident | After-first-unlock classes |
| Currently unlocked | Unlocked | Full set | Complete protection classes |

The screen appearance alone cannot distinguish the second and third rows. A query about time since boot can. The examiner records both.

A device that reboots during examination moves from the third or fourth row to the second. The transition cannot be undone without the passcode. A reboot is a significant event and is documented.

### Passcode Policy Records

A device may store its passcode policy. A policy may require a minimum length or an alphanumeric code. The policy value shows what was required. It does not prove that the user chose such a code.

An auto-lock setting may be stored. A short auto-lock interval reduces the window in which a device is unlocked. It does not change the examiner's process.

### Failed Attempt Records

Some systems keep a count of failed attempts. A count shows that failures occurred. It does not show who caused them. A high count may result from a child playing with the phone or from a pocket dial.

The examiner reports the count as a state observation. An anti-forensic claim requires more support.

### Biometric Configuration Records

A settings database may show that Face ID, Touch ID, or fingerprint unlock is configured. It may show the number of enrolled fingerprints or faces. These values describe configuration.

A successful match count may exist in a secure log. It does not identify the person. A report should not claim that a named person unlocked the device from a match count alone.

### Common Student Errors

The first error is treating a locked screen as a single state. Time since boot matters. The second error is attempting repeated passcode guesses. The third error is assuming that biometric configuration proves biometric use.

A fourth error is rebooting a device to clear a lock state. That destroys keys. The examiner avoids it.

### Documentation Template

A careful record reads as follows. "Device state at collection: locked, not unlocked since boot as reported by the system query. Enabled methods: synthetic values from settings. Failed attempt counter: recorded as observed. Network state: isolated. Passcode disclosure: none. Consequence: only classes available before first unlock were readable. Alternative source: lawful backup requested." This is repeatable.

### Authentication and Cloud Services

A cloud account may have its own authentication separate from the device. A device passcode unlocks local keys. A cloud password protects service records. Lawful access to one does not grant access to the other.

A device that is signed in to a service may contain tokens. A token may allow the service to sync without the user typing a password. An examiner sees the token as state. It does not prove a specific login event.

Advanced protection settings may add a second layer. A provider export may contain fewer categories. State what was requested and received.

### Relationship to Acquisition Methods

A backup may work on a locked device when a lawful backup password is available. A file system extraction usually needs an unlocked device. A logical method through a provider may work on a device that was unlocked since boot. A physical copy rarely helps with a locked encrypted device.

The examiner chooses a method based on state. A method that requires a reboot is not acceptable on evidence. A method that installs an agent changes the device and is documented.

### Lawful Access Routes

When authentication blocks access, the correct routes are lawful disclosure of the passcode, a lawful backup password, or a provider export through legal process. The vault does not provide bypass instructions. A report of limitation is better than an unsupported method.

A passcode provided by a person should be recorded as disclosed, with the source and time. The value itself is kept according to case policy and not written into the note.

### Scope Note

This note covers authentication state. Apple key handling is in [[iOS-Data-Protection]]. Hardware enclave behavior is in [[Secure-Enclave]]. Android key storage is in [[Android-Keystore]]. Use those notes for depth.

### Final Review

Ask four questions of every authentication finding. What was the state at collection? Had the device unlocked since boot? What methods were enabled? What became unreadable? A report without those answers cannot explain the evidence.

### Practical Observation Techniques

Observe the screen without touching it when possible. Photograph the state with a timestamp. A written record made at that moment is more reliable than a later recollection. A device in a bag may hide the screen. Document the bag before recording an unknown state.

A system query can report time since boot on some platforms. The query itself is read-only. Save and hash its output. A query result is volatile output and must be labelled.

Do not press buttons to "check" the lock state. A press can trigger a biometric attempt, a camera shortcut, or an emergency call. The state record should come from observation and supported queries.

### Device Handling Risks

A device with a cracked screen may register touches. Placement in a case can press a button. Movement can wake the display. Each of these can create records. The examiner handles the device minimally and records the container used.

A device that is charging may be connected to a network through the charger in some environments. Use a data blocking cable when charging is necessary. Record the charging method.

### Closing Reflection

Authentication is the gate to encrypted evidence. The examiner cannot argue with the gate. Record where it stood, use lawful keys, and state what lay beyond it.

### Detailed State Transition Example

Consider a device collected at 09:00 while unlocked. A file system extraction runs until 09:20. At 09:25 the device reboots. At 09:30 a second acquisition returns fewer files. The report must record four events with times: the initial state, the extraction, the reboot, and the reduced result.

The reboot explains the difference. It does not mean that files were deleted. The examiner writes that the second result reflects a Before First Unlock state after a reboot. A reader can then interpret the gap correctly.

### Validation Exercise

Create a synthetic state profile with a known lock state and time since boot. Run the documentation workflow. Confirm that the state fields are captured. Confirm that the tool used to read state does not modify it. Record the tool version.

### Review Questions for the Student

Why does a locked device sometimes yield more data than another locked device? What happens to keys when a device reboots? Why is a biometric configuration record not proof of use? Which lawful routes exist when authentication blocks access? Answering these questions shows mastery of the topic.

### Final Review Questions

What was the state at collection? Had the device unlocked since boot? Which methods were enabled? What became unreadable? A report without those answers cannot explain the evidence.

### Closing Reflection

Authentication is a gate to encrypted evidence. Record where it stood. Use lawful keys. State what lay beyond it. This is more useful than any attempt to move the gate.

### Additional Practice Note

A passcode disclosed lawfully should be recorded as disclosed with a source and time. The value is stored under case policy and is not written into the note. A reader should be able to see that access was lawful without learning the secret.

## Case Study: Two Locked Devices

A laboratory has two synthetic devices. Both show a locked screen. Device A booted ten minutes ago and has never been unlocked. Device B booted an hour ago and was unlocked shortly after boot, then locked again.

An examiner queries time since boot and records both answers. A file extraction on Device A returns only device encrypted files. The same extraction on Device B returns application databases. Both devices were locked at the moment of collection.

The observations are the two state records and the two file sets. The interpretation is that class keys were resident on Device B. The assumption that Device A had no application data is not supported.

Alternative explanations include an unsupported tool and a different OS version. The examiner confirms that both devices use the same build and the same tool version. The state difference explains the result.

The report includes a state table with times. A reader can see why two locked devices yielded different evidence. This case is the clearest demonstration that lock state is a technical variable, not a simple yes or no.

### Review Questions

Why do two locked devices yield different files? What does time since boot establish? Why must an examiner avoid repeated passcode attempts? Why is biometric configuration not proof of use? Which lawful routes exist when authentication blocks access? Answering these questions confirms the authentication model.

A student who can answer them will record state before choosing a method. That is the practical habit this note builds.

### Final Note on Records

The state record is volatile. Save it with a timestamp and timezone. A note written hours later is weaker. A photograph of the screen is useful when it shows the state without touching the device.

### Final Note on Scope

This note does not explain how to defeat a passcode. It explains how to record and interpret authentication state. Lawful disclosure and supported services are the routes for access. A limit statement is the correct output when those routes are unavailable.

### Final Note on Training

Practice on a synthetic profile with a known lock state. Compare the state query with the expected answer. Run the same query on a second profile with a different state. The exercise shows that identical screens can hide different key availability.

### Closing Note on Terminology

Say what was observed. A screen was locked. A query reported time since boot. A file was readable. A file was not readable. Those are observations. A claim about who unlocked the device is an interpretation that needs support. Keeping the words precise prevents a small state record from becoming a large accusation.

### Closing Note on Ethics

Repeated passcode attempts can disable a device and destroy evidence. The examiner does not perform them. A passcode obtained lawfully is recorded as disclosed. The vault does not provide bypass instructions. This boundary protects both the evidence and the person examined.

### Final Note on Correlation

An authentication state record can corroborate an acquisition result. A device that reports first unlock at a given time should expose files consistent with that state. A mismatch is an observation to investigate. It may reflect a wrong clock or an incomplete extraction. Do not call it tampering without support.

### Final Note on Documentation

Record the source of every state claim. A query result, a screen photograph, and a device setting are different sources. The report should say which one supplied each fact. A reader can then judge the strength of the claim.

### Final Note on Evidence Value

Authentication state is a small record with large consequences. It explains why files appear in one extraction and not another. Record it with a timestamp and a source. A reader who has both can judge the finding.

### Final Note on State

State changes with time. A record without a time is only half a record. Write both.

### Final Note on Ethics

The boundary is not an obstacle to be clever around. It is a rule that protects evidence and people. Work within it and report what it allowed.

### Final Reminder

Record the source of every state claim made during the examination. A query is one source. A photograph is another. Name the one used.

## Summary

Authentication state controls which keys a device can use. Locked, AFU, and unlocked states are different, and a reboot changes them. An examiner records state, avoids lockout, and reports the limits created by passcodes and biometrics.

## References

- [Apple Platform Security: Passcodes and passwords](https://support.apple.com/guide/security/passcodes-and-passwords/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Apple Platform Security: Optic ID, Face ID, and Touch ID](https://support.apple.com/guide/security/optic-id-face-id-touch-id/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [Android Developers: Android Keystore system](https://developer.android.com/privacy-and-security/keystore) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
