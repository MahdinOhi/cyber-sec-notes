---
title: Android Keystore
aliases:
  - Android Key Store System
  - StrongBox Keystore
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - hardware-security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Android Keystore

> [!info]+ Key idea
>
> The Android Keystore lets applications generate and use keys without exposing the raw key material. Keys may live in a trusted execution environment or in StrongBox hardware, so an examiner can see that a key exists but cannot copy it from a file.

Android Keystore is the Android equivalent of the protected key facilities on iOS. It supports application cryptography while limiting key exposure. For forensics, it explains why credentials and tokens may be present as references without usable key material. Related notes include [[Secure-Enclave]], [[Encryption-Mobile]], and [[Mobile-Authentication]].

## Fundamentals

### Definition and Purpose

Android Keystore is a system service and storage area that manages cryptographic keys for applications. An application can ask the system to generate a key. The system stores the key in a protected location. The application can use the key through an API but cannot read the raw bytes.

The purpose is to protect keys from extraction. If an application is compromised, the attacker may use the key but not steal it. Some keys also require user authentication before use.

### Why It Matters Forensically

An examiner may find an encrypted token or a reference to a keystore alias in application data. The raw key is not in the file set. Without lawful access to the device and the required authentication, the content cannot be decrypted.

Keystore state also shows configuration. A key alias may indicate that an application set up credential storage. It does not prove when a user logged in.

### Key Terms

- Keystore alias is a name an application uses to refer to a key.
- TEE means trusted execution environment, an isolated processor area.
- StrongBox is dedicated hardware for key storage on some devices.
- Hardware-backed key is stored and used in secure hardware.
- Software-backed key is stored by the system in software.
- Key attestation is a signed statement about a key's properties.
- User authentication requirement means a key can only be used after unlock.
- Key invalidation is the removal or disabling of a key.

### Key Storage Tiers

| Tier | Where the key lives | Forensic consequence |
|---|---|---|
| Software-backed | System storage, protected by OS | May be recoverable with full access |
| TEE-backed | Trusted execution environment | Raw key not exposed to the OS |
| StrongBox | Dedicated secure hardware | Strongest isolation and rate limits |

## Technical Internals

### Keystore Architecture

An application calls the Keystore API to generate a key. The Keystore service passes the request to a backend. If the device has secure hardware, the backend may generate the key there. The key never leaves the secure area. The application receives only a reference called an alias.

Encryption operations are performed by the secure backend. The application supplies data and receives results. This is why a file copy of application data does not reveal the key.

Android documentation describes hardware-backed key stores and StrongBox. StrongBox provides isolated hardware with its own secure boot and storage. Not all devices support it. An application can request it and then check whether it is available.

### Authentication-Bound Keys

A key can be configured to require user authentication. When that flag is set, the key cannot be used until the user unlocks the device or authenticates with a biometric. After a reboot, a passcode may be required again.

Forensically, this links key availability to lock state. A device in Before First Unlock state may not be able to use a key that an unlocked device can use. Recording state is essential.

### Key Attestation

Key attestation produces a signed statement describing a key. It may show that a key is hardware-backed and what authentication it requires. The statement is created by secure hardware and verified with a certificate chain.

An attestation record in application data supports a conclusion about key configuration. It does not prove when a user used the key.

### Key Invalidation

Keys may be invalidated by an application update, a device reset, or a change in authentication state. An invalidated key cannot decrypt old content. This explains why a backup may contain ciphertext that cannot be read even on the original device after a restore.

### Relationship to File-Based Encryption

Android file-based encryption uses keys managed by the system. Credential encrypted files require the user passcode. Device encrypted files are available before unlock. Application keys in the Keystore are a separate layer. Both depend on device state, but they are not the same structure.

### Tokens and Credentials

Applications often store tokens encrypted with a Keystore key. The encrypted token may appear in a database. The key remains in secure hardware. An examiner may see the alias in preferences. Without the key and required authentication, the token cannot be decrypted.

## Forensic Analysis

### Observable Evidence

Keystore evidence includes aliases, key metadata, attestation records, and encrypted application values. Each is an observation with a limit.

An alias shows that a key was configured. It does not prove that the key was used. An attestation record shows key properties. It does not show user actions.

### Supported and Unsupported Conclusions

An application preference with a key alias supports the conclusion that the application referenced that alias. It does not prove that a person authenticated at a given time. An encrypted token supports the conclusion that the application stored encrypted data. It does not reveal the token value.

### Reliability and Correlation

Attestation records are structural. Application values are user or service controlled. A cloud record may corroborate an account but not a key use.

## Practical Implementation

### Lab Environment

Use synthetic keystore metadata. Do not attempt to extract keys from a real device.

### Example: Recording Keystore References

```text
Evidence ID: MOB-KS-0004
Package: com.example.synthetic
Key alias: synthetic-alias-1
Attestation present: yes, synthetic value
Authentication required: not recorded in this lab exercise
Key material present in extraction: no
Collection method: synthetic application file export
Limit: encrypted values not decrypted
```

Purpose: the record shows what was observed and what was not. Interpretation: each line is an observation. Limitations: values are synthetic and no real key handling was performed.

Validation status: NOT_TESTED.

### Example: Scanning for Alias References

```python
from pathlib import Path

root = Path.home() / "mobile-lab" / "android-keystore" / "working"
hits = []
for path in root.rglob("*"):
    if path.is_file():
        try:
            text = path.read_text(encoding="utf-8", errors="ignore")
        except OSError:
            continue
        if "alias" in text.lower():
            hits.append(str(path.relative_to(root)))

print("Files mentioning alias:", len(hits))
for hit in hits[:10]:
    print(hit)
```

Objective: the script finds synthetic files that mention an alias. Expected output is a count and up to ten paths. Interpretation: a mention is a lead, not proof of a key. Error handling: unreadable files are skipped and that should be logged in casework. Limitations: binary files may not yield text.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Lock State Revisited

A device that reboots may lose authentication-bound key availability. An examiner avoids reboots. If a reboot occurs, record it and describe which application values became unreadable.

### Validation

Validate any Keystore analysis tool on a synthetic application with a known alias and attestation. Confirm that the tool reports the alias without claiming key material. A tool that reports raw keys from a hardware-backed store should be treated as unreliable.

### Limits to State

- Raw keys in secure hardware are not present in a file extraction.
- Encrypted values require lawful access and authentication.
- Attestation records describe configuration, not use.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development

Android did not always have a hardware keystore. Applications stored keys in files or preferences. Those keys could be read by any process with file access. The Keystore system was introduced to give applications a safer way to manage keys.

Early keystores were software backed. Keys were protected by the operating system but present in files. Later devices added a trusted execution environment. Keys could be generated and used there without leaving secure hardware. StrongBox added dedicated hardware with its own isolation.

An application can request hardware backing but must check that it is available. A device without hardware support falls back to software. The forensic consequence differs. A software backed key may be recoverable from a file extraction. A hardware backed key is not.

### Keystore Architecture in Detail

An application calls the Keystore API with an alias. The service passes the request to a backend. The backend may be software, a TEE, or StrongBox. The key is generated in the backend. The application receives only the alias.

Operations are performed by the backend. The application supplies data and receives a result. Raw key bytes are never returned. This is why an extraction of application files does not reveal the key.

The Keystore service holds metadata such as the alias, the algorithm, and the authentication requirements. That metadata may be visible in a file extraction. It shows configuration, not use.

### Storage Tiers Compared

| Tier | Isolation | Rate limiting | Forensic access |
|---|---|---|---|
| Software | Operating system | No | Possibly readable with full access |
| TEE | Separate processor area | Device dependent | Raw key not exposed |
| StrongBox | Dedicated hardware | Yes | Raw key not exposed |

An examiner identifies the tier from device documentation or attestation. A claim about key availability without that identification is weak.

### Authentication-Bound Keys

A key can be configured to require user authentication. The key cannot be used until the user unlocks or authenticates with a biometric. After a reboot, authentication may be required again.

This links key availability to lock state. A device in Before First Unlock state cannot use a key that an unlocked device can use. An encrypted token protected by that key remains unreadable.

An examiner records authentication state at collection. A key that becomes unusable after a reboot is a state effect, not corruption.

### Key Attestation in Detail

Key attestation produces a signed statement about a key. It may show that the key is hardware backed. It may show the authentication requirement and the purpose. A certificate chain supports verification.

An attestation record in application data supports a conclusion about key configuration. It does not prove that the key was used. A key may exist and never be used.

A verifier can check the attestation against a hardware root. An examiner normally reads the stored statement rather than performing verification. The tool and version are recorded.

### Key Invalidation

Keys can be invalidated by an application update, a device reset, or a change in authentication state. An invalidated key cannot decrypt old content. A backup may contain ciphertext that cannot be read even on the restored device.

Invalidation explains some failed decryptions. It is not proof of tampering. The examiner lists it as an alternative.

### File-Based Encryption Relationship

Android file-based encryption uses system keys. Credential encrypted files require the passcode. Device encrypted files are available before unlock. Application keys in Keystore are a separate layer. Both depend on state, but they are not the same structure.

An examiner may collect device encrypted files and no credential encrypted files. An application database protected by a Keystore key may be present but unreadable. These are two different reasons for a gap.

### Validation and Reporting

Validate a Keystore analysis on a synthetic application with a known alias and attestation. Confirm that the tool reports the alias and does not claim raw key material. A tool that claims to extract hardware keys should be treated as unreliable.

A report should name the application, the alias, the attestation status, the authentication requirement, and the state at collection. Encrypted values are reported as limits.

### Tokens and Credentials in Practice

An application often stores a credential in encrypted form. The key is an alias in the Keystore. The encrypted value appears in a database or preference file. The examiner may see the alias and the encrypted blob.

An alias supports the conclusion that the application configured a key. It does not prove that the key was used successfully. A token may be refreshed or revoked. An old encrypted token may no longer grant access.

A cloud record may corroborate an account. It does not prove that the local key was used at a particular time. Each source stays separate.

### StrongBox Details

StrongBox is a dedicated hardware environment for keys. It has its own secure boot and storage. It can enforce rate limiting for authentication. Not all devices support it. An application can request it and check whether the request succeeded.

A StrongBox key cannot be read by the main operating system. An examiner with a full file system extraction still cannot copy it. Access is through operations that the hardware performs.

### Common Student Errors

The first error is treating an alias as a key value. It is a name. The second error is assuming all keys are hardware backed. Software backed keys exist. The third error is reporting that a credential was used because an encrypted blob exists. Storage does not prove use.

A fourth error is ignoring authentication requirements. A key that requires unlock produces different access before and after a reboot. The examiner records state.

### Scope Note

This note covers the Android Keystore. Apple hardware key storage is in [[Secure-Enclave]]. Encryption models are in [[Encryption-Mobile]]. Authentication state is in [[Mobile-Authentication]]. Use those notes for depth.

### Documentation Template

A careful record reads as follows. "Package: com.example.synthetic. Alias observed in preference file. Attestation record present with hardware backed flag as reported by tool. Authentication requirement: recorded from metadata. Key material not present in extraction. Encrypted value cited by database path and row. Lock state at collection recorded. Coverage limit: token value not decrypted." This is repeatable.

### Keystore Metadata Locations

Keystore metadata may appear in system directories and in application preferences. An application may store the alias it uses. A system store may hold entries describing key properties. A file extraction can show these records without revealing key bytes.

A metadata entry may include an algorithm name, a creation value, and flags. These fields describe configuration. An examiner does not infer user action from them.

A backup may include an application preference with an alias. It may not include the system keystore metadata. A backup and a file extraction can therefore disagree about what is known.

### Decryption Attempts and Limits

An examiner may attempt to decrypt an application value using a lawful key and a validated method. An attempt that fails may reflect invalidation, a different alias, or an authentication requirement. Each failed attempt is recorded with its reason.

Repeated guessing is not acceptable. A key bound to authentication may become unavailable after too many failures. Lawful disclosure is the correct route. The vault does not provide bypass methods.

### Cross-Source Correlation

A keystore alias in preferences can be compared with an encrypted value in a database. A matching alias supports a relationship. It does not prove that the value was encrypted with that key at the time of interest. A key may be rotated.

A cloud account record may corroborate a service. It does not prove local key use. The examiner writes both sources separately.

### Final Review

Ask four questions of every Keystore finding. What alias was observed? What hardware tier applies? Was authentication required? What value remained encrypted? A report without those answers cannot explain what was available.

### Detailed Authentication Binding

A key can require authentication for every use or for a period after authentication. The setting is recorded in key metadata. A key that requires authentication every time is unavailable on a locked device. A key with a time window may remain usable for a short period after unlock.

This detail matters during acquisition. A device that was unlocked minutes before collection may allow use of a key. A device that rebooted will not. The examiner records the time of last unlock when available.

An application may fall back to a different key when the authenticated key is unavailable. That fallback may produce a different encrypted value. An examiner who sees two values should consider key rotation rather than assuming edit.

### Comparison with iOS Keychain

The iOS keychain also holds credentials with protection classes. The Secure Enclave participates in unlocking them. A local backup may contain some items. An encrypted backup protects more.

Both platforms separate the credential store from the file store. Both tie availability to authentication. The difference is in the API and the hardware implementation. An examiner applies the same caution to both.

### Practical Path Notes

Application preferences may contain an alias string. A database may contain an encrypted blob. A system directory may hold key metadata. A file extraction can show all three. A backup may show only the first two.

The examiner records each path. A single alias without a corresponding value proves little. A single encrypted value without an alias leaves the key unknown. Both together build a configuration finding.

### Closing Reflection

The Keystore is a control surface, not a data store for user content. It tells the examiner what protections an application configured. It rarely reveals the protected content. A report that describes the configuration and the limit is accurate.

### Validation Exercise Detail

Create a synthetic application with a known alias and a synthetic encrypted blob. Record which fields the tool reports. Confirm that the tool does not claim to recover key bytes. Run the same tool after changing the alias to confirm that the finding changes. Record the tool version and the result in the lab notes.

### Final Review Questions

Which alias was observed? Which hardware tier applies? Was authentication required? Which value remained encrypted? A report without those answers cannot describe the protection.

### Closing Reflection

The Keystore is a control surface. It tells the examiner what protections an application configured. It rarely reveals the protected content. Describe the configuration and the limit.

### Additional Practice Note

A fallback key may be used when an authentication-bound key is unavailable. Two encrypted values in the same application may therefore represent two generations of protection. The examiner records both rather than discarding one.

## Case Study: An Encrypted Token

A synthetic application database contains a token field with unreadable bytes. A preference file contains an alias string. A system metadata file reports that the key is hardware backed and requires user authentication.

The observations are the encrypted blob, the alias, and the metadata flags. The interpretation is that the application configured a protected key and stored a value encrypted under it. The assumption that the token was used at a particular time is not supported.

The device was locked and had not been unlocked since boot at collection. The examiner records that the authentication requirement could not be satisfied. No attempt is made to guess a passcode.

Alternative explanations for the unreadable bytes include an invalidated key and a different alias. The examiner compares the alias in the preference file with the alias in the metadata. They match. Invalidation remains possible and is stated.

A lawful backup from an earlier date contains the same token in readable form. The report cites the backup as a separate source with its own date. The Keystore finding describes configuration and limit. The backup finding describes content at backup time.

### Review Questions

What is a keystore alias? How do TEE and StrongBox differ from software backing? Why does an authentication-bound key depend on lock state? What does key attestation prove? Why is an encrypted token not proof of use? Answering these questions confirms the Keystore model.

A student who can answer them will describe a configuration finding without claiming content access. That is the reporting discipline this note requires.

### Final Note on Key Rotation

An application may rotate a key. An older encrypted value remains under the old alias. A newer value uses a new alias. Both can exist in one database. The examiner reports each with its alias and does not treat the difference as tampering.

### Final Note on Reporting

Write the alias, the hardware tier, the authentication rule, and the encrypted value's path. Stop there. A claim that the credential was used needs a second source. The Keystore shows configuration, not behavior.

### Final Note on Validation

A tool that reports key material from a hardware backed store should be rejected. Hardware keys are used through operations, not exported. A validation exercise with a known synthetic alias will expose an unreliable tool before casework.

### Closing Note on Evidence Categories

The alias is a configuration record. The encrypted value is application content. The attestation is a structural statement. The key itself is outside the extraction. Four different facts sit in one application directory. The examiner names each without merging them.

### Closing Note on Method

A Keystore finding rarely ends with decrypted content. It ends with a description of protection. That is a valid finding. A report that claims more than the Keystore showed is a report that will not survive review.

### Closing Note on Hardware Variance

Not every Android device has the same hardware tier. A tool that reports hardware backing on one model may report software backing on another. Record the model and the reported tier. A reader should see why the finding differs between devices.

### Final Note on Comparison

Compare the alias in application preferences with the alias in system key metadata. A match supports a relationship. A mismatch may indicate a rotated key or a stale preference. Neither case proves use of a credential at a given time.

### Final Note on Reporting Limits

An encrypted token with a known alias is a clear finding. A claim that the token was used on a particular day is not. The Keystore records configuration. It does not record the time a person authenticated.

### Final Note on Evidence Handling

Keep the alias record, the encrypted value, and the attestation in the derived folder with their source paths. A hash of each supports integrity. A report that cites one without the others leaves the reader unable to check the relationship.

### Final Note on Reporting

The Keystore answer is usually a configuration answer. A key exists with certain properties. A value is encrypted under it. Those two facts are enough for a clear finding. A claim about use needs a different source.

### Final Note on Tools

A parser that reports a key value from hardware is not credible. A key generated in secure hardware is used through operations. It is not exported. Validate the tool on a synthetic alias before casework.

### Final Note on Findings

A Keystore finding describes a protection. It does not describe a person. Keep that distinction in every sentence.

### Final Reminder

Keep the alias and the encrypted value linked by their source paths. A relationship needs both endpoints.

## Summary

Android Keystore protects application keys in software, a TEE, or StrongBox hardware. An examiner can observe aliases and attestation records but not raw hardware keys. Lock state determines whether authentication-bound keys can be used. Report encrypted values as limits.

## References

- [Android Developers: Android Keystore system](https://developer.android.com/privacy-and-security/keystore) — Google. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [Android Developers: Key attestation](https://developer.android.com/training/articles/security-key-attestation) — Google. Accessed 2026-11-27.
- [Apple Platform Security: The Secure Enclave](https://support.apple.com/guide/security/secure-enclave/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
