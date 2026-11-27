---
title: iOS Keychain
aliases:
  - Apple Keychain Forensics
  - iOS Keychain Analysis
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - keychain
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# iOS Keychain

> [!info]+ Key idea
>
> The iOS Keychain is an encrypted database that holds credentials, tokens, and keys for applications and the system. Items are wrapped with class keys whose availability depends on the passcode. For an examiner, a backup may contain Keychain items, but reading them usually needs the backup password and authorized handling.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What the Keychain Is

The Keychain is a secure storage service provided by iOS. Applications use it to store secrets that should not be kept in ordinary files. Examples include account passwords, authentication tokens, certificates, and cryptographic keys. The Keychain stores these items in an encrypted database. Each item has attributes that describe what it is and when it can be accessed.

The Keychain exists because storing secrets in plain files is unsafe. An application could read another application's files if the sandbox failed, or an attacker could read raw storage. The Keychain adds encryption and access controls. An item may require the device to be unlocked. A more sensitive item may require user presence through Face ID or Touch ID. These controls are enforced by the system.

For an examiner, the Keychain is both valuable and limited. It can hold credentials that explain access to accounts. It may appear in a backup. But items are wrapped with keys that are protected by the device passcode or the backup password. An examiner should not attempt to defeat those protections. Only passwords supplied through authorized channels may be used.

The Keychain is shared by the system and by applications. The system stores Wi-Fi passwords, account credentials, and certificates there. Applications store their own tokens using the same service. This mix matters to an examiner because a single Keychain export can contain both system configuration and application data. Record which items belong to which owner where the attributes allow it.

An item is not the same as a login. The presence of a credential shows that a secret was stored. It does not show that anyone used it. A token may have been created when an application was first set up and never used again. A password may have been synced from another device. An examiner should write the storage finding first and then list what additional evidence would be needed to claim use. This habit prevents the most common overstatement in Keychain reports.

Access to a Keychain item depends on the accessibility setting and on the key that wraps it. Record the setting reported by the tool. Treat it as a configuration fact. A setting that allows access after first unlock does not tell you when the item was read or by whom. Those claims need separate evidence from application logs or provider records.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| Keychain item | One secret stored in the Keychain database |
| Accessibility | A setting that decides when an item can be read |
| Class key | A key associated with a data protection class |
| Keybag | A structure that holds wrapped class keys |
| Wrapped key | A key encrypted with another key |
| SecItem | The API used by applications to access Keychain items |
| Keychain database | The encrypted file holding items on the device |
| Backup Keybag | A structure used when items are included in a backup |
| Entitlement | A permission that allows an application to access Keychain items |

### 1.2 A simple example

A mail application stores an account token in the Keychain. The token is marked accessible only after the device is unlocked. When the user unlocks the phone, the class key becomes available and the application can read the token. An examiner who makes a backup while the device is unlocked may get the item in wrapped form. To unwrap it, the examiner needs the backup password supplied through an authorized channel. Without that password, the item stays unreadable.

A second example involves a Wi-Fi password. The system stores it in the Keychain with a different accessibility setting. An examiner may find it in a backup and read it with the password. That fact shows that a credential was stored. It does not prove that a person connected to a particular network at a particular time.

### 1.3 Why the Keychain matters in forensics

Keychain items can explain how an application accessed a service. A token in the Keychain may correspond to a cloud record. A certificate may identify an enterprise enrollment. An examiner uses these items to understand capability and configuration. The items do not prove that a person performed an action. That requires separate evidence.

### 1.4 History and design intent

The Keychain predates iOS and originated on macOS. Apple adapted it for mobile use with stronger hardware protection. Over time, accessibility options were refined and the Secure Enclave was added. The design intent is that secrets remain usable by their owning application but hard to extract. This intent explains the limits an examiner faces. A feature that helps a user stay signed in also prevents an examiner from reading the secret without proper authority. Both effects come from the same design.

---

## 2. Technical Internals: Structure and Protection

### 2.1 The Keychain database

On the device, Keychain items are stored in a database under the Keychains directory. The database is encrypted. Records contain the item data and attributes such as the service, account, and accessibility setting. An examiner who obtains an image may see the file but not the items without keys. A backup may contain a copy of the database in a different structure.

### 2.2 Accessibility settings

Accessibility settings decide when an item may be read. Common settings include the following.

| Setting meaning | Availability |
|---|---|
| Always accessible | Available without passcode, less secure |
| After first unlock | Available after the first unlock following boot |
| While unlocked | Available only while the device is unlocked |
| User presence required | Requires biometric or passcode confirmation |

An examiner should record the accessibility attribute reported by a tool. The attribute describes when the system allowed access. It is not proof that anyone accessed the item.

### 2.3 Class keys and keybags

Items are encrypted with class keys. The class keys are themselves wrapped and stored in keybags. A keybag is a structure that holds these wrapped keys. On the device, the keybag is protected by the passcode and hardware. In a backup, the keybag is protected by the backup password. An examiner without the password can still examine the structure but not the item contents.

### 2.4 The role of the Secure Enclave

The Secure Enclave holds device keys and performs cryptographic operations. Keys generated inside it cannot be exported. User presence checks are tied to it. An examiner cannot extract these keys through acquisition. This is why a physical image is rarely enough to read Keychain items. See [[Secure-Enclave]] for more detail.

### 2.5 Application access and entitlements

Applications access Keychain items through the SecItem API. Access is normally limited to items created by the same application. Groups of applications from one developer can share items through keychain access groups. An entitlement grants this sharing. An examiner who finds a shared item should identify the group and the applications in it. This explains how two applications can hold the same credential.

The diagram below shows the protection chain for a Keychain item.

```mermaid
flowchart TD
  APP["Application requests item"] --> API["SecItem API"]
  API --> ACC["Check accessibility setting"]
  ACC --> KDB["Encrypted Keychain database"]
  KDB --> CLASS["Class key"]
  CLASS --> KB["Keybag with wrapped keys"]
  KB --> SE["Secure Enclave and passcode"]
  SE --> UNLOCK["Key available when conditions met"]
  UNLOCK --> PLAIN["Item readable by application"]
```

The diagram shows that reading an item requires several conditions. The application must be entitled, the accessibility rule must allow it, and the class key must be available. An examiner faces the same conditions plus the backup password.

### 2.6 Backup representation

When a device is backed up, Keychain items may be included. They are written into a separate file with a backup keybag. If the backup is encrypted, more items are included. If it is not, some items are omitted. An examiner should record whether the backup was encrypted and whether a password was supplied. The presence of a Keychain file does not mean all items are readable.

### 2.7 iCloud Keychain

iCloud Keychain syncs credentials across devices. A credential found locally may have originated on another device. An examiner should treat a synced item as a cloud-sourced artifact. Provider records obtained through lawful process may show the sync history. Keep the two sources separate. A synced item does not identify which device first created it without that history.

---

## 3. Forensic Analysis: Interpreting Keychain Evidence

### 3.1 Observable evidence

Observable facts include the presence of a Keychain file in a backup, its size and hash, the number of items reported by a tool, item attributes, and accessibility values. Decrypted values are observations only when a password was lawfully supplied.

- Observation: a backup contains a Keychain file with items marked after first unlock.
- Interpretation: the device stored credentials with that accessibility setting.
- Assumption to avoid: assuming a person used the credential.

### 3.2 Artifact creation and storage

Items are created when applications or the system store secrets. They are updated when credentials change. Deleted items may leave residual structures but are not reliably recoverable. A backup captures the state at backup time. An image captures raw storage that may be encrypted.

### 3.3 Supported conclusions

From an item the examiner can support a claim that a credential was stored. From an accessibility attribute the examiner can describe when it was readable. From a tool output the examiner can describe item counts. None of these proves that a person used the credential. State the claim at the artifact level.

### 3.4 Unsupported conclusions and alternatives

A stored password does not prove a login. A token does not prove that it was used. A shared item does not prove that both applications were used. Alternative explanations include cloud sync, automatic configuration, and enterprise enrollment. List plausible alternatives.

### 3.5 Reliability and limitations

Keychain analysis depends on the password and the tool. An examiner may see items but not values. Tool output may omit items with certain settings. Correlate with application data and provider records where in scope. Record what could not be read.

### 3.6 Correlation with other evidence

Correlate Keychain account names with application databases from [[iOS-SQLite-Artifacts]]. Correlate certificates with MDM records from [[Mobile-Device-Management]]. Correlate tokens with provider logs where in scope. Each source must be documented separately.

### 3.7 Worked example

An examiner has an authorized encrypted backup and a password supplied through proper authority. A Keychain item contains an account name and a token. The examiner reports that the backup contained that item and that the value was recovered with the supplied password. The examiner does not state that the account was used on the device. A cloud log would be needed for that. The report notes that the password source is documented in the authorization record.

### 3.8 Documentation checklist

Record the backup path and hash, whether it was encrypted, the source of the password, the tool name and version, the item attributes observed, and which values were readable. Keep decrypted values in a protected working file with restricted access. State the limitations in the report. Record the exact command used and the time of the analysis. Add the iOS version from the backup metadata so that tool coverage can be checked later.

---

## 4. Practical Implementation: Working with Backups

The commands below are for an authorized backup you created. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Locating Keychain files in a backup

```bash
find backup_folder -iname "*keychain*" -o -iname "*keybag*"
```

Purpose: find files related to Keychain storage. Expected output is a list of paths. Interpretation: a file name suggests a Keychain structure but does not prove readable content. Errors: an empty result means none were found in that folder. Limitations: encrypted backups store items differently.

### 4.2 Listing items with a forensic tool

```bash
# Run a maintained Keychain parser on a working copy only.
keychain_tool -b backup_folder -p "$BACKUP_PASSWORD" --list
```

Purpose: list Keychain items from a backup. Privileges: the password must come from an authorized source. Expected output is a list of item attributes. Interpretation: each row is a reported item. Errors: a wrong password fails. Limitations: tool coverage varies by iOS version. Never store the password in a script.

### 4.3 A Python check for item attributes

Objective: count attribute keys in a parsed JSON export. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import json
import sys
from collections import Counter
from pathlib import Path

items = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
counts = Counter()
for item in items:
    for key in item:
        counts[key] += 1
for key, value in counts.most_common(20):
    print(f"{key}: {value}")
```

The script reads a JSON export and counts how often each attribute appears. Execution: `python3 attr_counts.py items.json`. Expected output is attribute names with counts. Interpretation: common attributes reveal the structure. Error handling: invalid JSON fails clearly. Evidence integrity: the export is read-only input. Limitation: the export format depends on the tool.

### 4.4 Handling passwords safely

Never write a password into a script, command history, or report. Supply it through an environment variable or a prompt. Record only the fact that a password was supplied through an authorized channel and the time. Restrict access to any decrypted output. This protects the investigation and respects the scope of the authority. If a tool requires a password in a command line, clear the history afterwards and note that step in the case record. Prefer tools that accept input through a prompt or environment variable.

---

## 5. Advanced: Keychain Evidence in Context

### 5.1 Automation of item inventory

A script can list Keychain items, count attributes, and export structured tables. Store the raw tool output and the parsed table separately. Hash both. Automation helps large backups but requires review of each item type.

### 5.2 Timeline construction

Items may carry creation and modification dates. Convert these to one timezone and keep originals. An item date records when the system stored the item. It does not prove when a person used it. Label each date with its source.

### 5.3 Cross-source correlation

Correlate account names with application databases. Correlate certificates with management records. Correlate tokens with provider logs where lawful. Agreement strengthens a finding. Disagreement may result from sync timing or multiple accounts.

### 5.4 Encrypted evidence and lawful limits

An examiner must not guess a backup password or extract device keys. Use only passwords provided through authorized channels. Record what could not be read. If a provider record is in scope, treat it as a separate source.

### 5.5 Anti-forensic indicators

An unusually small Keychain or many deleted item structures may be significant. Each has a legitimate explanation, such as a device reset. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet backups can be inventoried with standard tools. Store each Keychain export with its backup hash and access record. Derived tables support queries across devices. Keep raw outputs untouched.

### 5.7 Research considerations

Keychain formats and protection classes change with iOS releases. Verify tool support before relying on results. Treat new claims as hypotheses until tested on a controlled backup.

### 5.8 Final caution

A Keychain item is a stored secret. It is not proof of a person's action. Keep observation, interpretation, and uncertainty separate. A reader should see which items were found, which values were read, and what authority allowed that reading. Anything less leaves the finding open to challenge.

### 5.9 Accessibility and what it really means

An accessibility setting tells the examiner when the system allowed an item to be read. It does not tell who read it or when. An item marked accessible after first unlock may have been read many times or never. An item requiring user presence may never have been presented to a user. Write the attribute as a fact about configuration. Avoid turning it into a claim about behavior. This distinction is especially important in reports that will be read by people unfamiliar with the platform.

### 5.10 Shared keychain groups

Applications from the same developer can share Keychain items through an access group. An examiner who finds the same account in two applications should check whether they share a group. If so, the shared item explains the duplication. If not, the two items were stored independently. The group name is a useful fact to record. It is a configuration detail, not proof of a person's action.

### 5.11 Backup password handling

An encrypted backup protects Keychain items more strongly than an unencrypted one. The password is a sensitive piece of information. It must be obtained through an authorized channel and handled under the case record. An examiner should not record the password itself in the report. Record that it was supplied, by whom, and when. Any decrypted output should be stored with restricted access and hashed. These steps protect both the investigation and the people involved.

### 5.12 Cloud-sourced items

iCloud Keychain can place an item on a device that never created it. An examiner should consider sync when interpreting an item. A provider record may show when the item was added to the account. Keep the provider record separate from the device artifact. State each source. Do not describe a synced item as created on the device without evidence.

### 5.13 A case-style scenario

An authorized examination has an encrypted backup and a password supplied through proper authority. The Keychain contains a certificate and an account token. The certificate matches an MDM enrollment record in scope. The examiner reports that the backup contained the certificate and token and that the certificate matched the enrollment record. The examiner does not state that a person installed the management profile. The report notes that the password source is recorded and that decrypted values are stored separately.

### 5.14 Final integrity reminder

Keychain evidence is sensitive. Preserve the backup, work on copies, hash outputs, and restrict access to decrypted values. Separate what the tool reported from what the examiner inferred. State clearly when a value could not be read.

### 5.15 Understanding the backup keybag

A backup contains a structure called a keybag that holds wrapped class keys for the Keychain items. The keybag is protected by the backup password. When the correct password is supplied, the system derives a key and unwraps the class keys. Those class keys then decrypt individual items. An examiner without the password can still see the keybag structure and report its presence. That observation supports a claim that the backup included Keychain data. It does not reveal the contents. The distinction is important because a report that says "Keychain present" may be read as "credentials recovered."

### 5.16 Item classes and their evidence value

Keychain items are grouped into classes such as passwords, certificates, keys, and notes. Each class has a different evidence value. A password item may link an account to an application. A certificate may link the device to an organisation. A private key may indicate that the device held a cryptographic identity. An examiner should record the class of each item and avoid treating all items alike. A key item without a certificate may be hard to interpret without additional context.

### 5.17 The difference between stored and used

A recovered credential is evidence of storage. It is not evidence of use. An account token may have been obtained automatically when an application was set up. It may have been synced from another device. It may never have been used on this device. To claim use, an examiner needs application logs, provider records, or other independent evidence. Write the storage finding first and then state what additional evidence would be needed to go further. This habit prevents overstatement.

### 5.18 Password recovery limits

An examiner must not attempt to recover an unknown backup password by guessing or by using cracking tools. That activity exceeds the authorized scope and may change evidence. If the password is unavailable, record the limitation and continue with other sources. A report that states "Keychain items were present but not decrypted because no password was supplied" is accurate and defensible. It also tells the reader exactly what would be needed.

### 5.19 Working with application-specific items

Applications often store their own tokens in the Keychain under a service name that identifies the application. An examiner can use the service name to map an item to an application. The mapping is useful for scoping. A token belonging to a social application may suggest that application was configured. It does not show message content or user activity. Pair the item with application databases where in scope.

### 5.20 Reporting Keychain findings

A clear Keychain finding has four parts. First, identify the backup and its hash. Second, state that the password was supplied through an authorized channel, without recording the value. Third, list the item classes and attributes observed. Fourth, state the interpretation and limitations. Keep decrypted values in a restricted working file and hash it. Do not paste secrets into the report. This structure protects sensitive data and keeps the finding defensible.

### 5.17a Why item counts can mislead

A tool may report a number of Keychain items. That number depends on the tool, the iOS version, and the password. A low count may mean that few items were stored, or that the tool could not read certain classes. A high count may include system items that have little case relevance. An examiner should report the count with the tool name and version and avoid comparing counts across different tools. A count is a tool observation, not a property of the device alone.

### 5.17b Deleted items and residual data

When a Keychain item is deleted, the system may remove its record from the active database. Fragments may remain in unused space. Recovery is uncertain and may produce partial values. An examiner should treat such fragments as possible remnants and not as confirmed credentials. Report them only when they can be validated against another source. Preserve the integrity rule by working on a copy and never modifying the original backup.

### 5.21 Final caution on sensitivity

Keychain output can contain live credentials. Treat it as sensitive material. Limit access to the working folder. Do not copy values into shared notes or reports. Destroy working copies according to the case policy when the examination is complete, while preserving the original backup. These steps protect the people whose data appears in the evidence and keep the examination within its authorization.

> [!note]+ Key limitation
>
> Never guess a password, extract device keys, or bypass Keychain protections. Use only passwords provided through authorized channels. All examples here assume an authorized backup you created.

---

## References

- [Keychain Data Protection](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Secure Enclave](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/web) — Apple. Accessed 2026-11-27.
- [SecItem API](https://developer.apple.com/documentation/security/keychain_services) — Apple Developer. Accessed 2026-11-27.
- [iCloud Keychain](https://support.apple.com/en-us/102391) — Apple. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
