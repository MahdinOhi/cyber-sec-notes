---
title: Application Control
aliases:
  - Application Allowlisting
  - AppLocker and WDAC
tags:
  - system-security
  - endpoint-security
  - application-control
  - allowlisting
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Application Control

> [!info]+ Key idea
>
> Application control decides which programs may run on a device. A blocklist names what is forbidden; an allowlist names what is permitted and blocks everything else. Allowlisting is far stronger against unknown malware because an attacker's new binary is not on the approved list, but it demands careful inventory and maintenance.

This note explains the two models, the rule types used to express identity (hash, signature, and path), the two main Windows technologies (AppLocker and Windows Defender Application Control), enforcement modes, and the operational discipline needed to avoid breaking work. [[Host-Based-Firewalls]] controls traffic; this note controls execution.

---

## Allowlisting versus blocklisting

### Blocklisting

A blocklist (also called denylist or blacklist) says: everything is allowed except these specific items. Antivirus signatures are essentially a blocklist.

Strengths:

- Easy to start: no need to know every application in advance.
- Low disruption: normal software keeps working.
- Good for well-known bad items.

Weaknesses:

- incomplete by nature: anything not listed is allowed, so new malware passes.
- Requires constant updates.
- Attackers can trivially change a file's hash to escape a hash-based block.

### Allowlisting

An allowlist (whitelist) says: nothing runs unless it is on this list.

Strengths:

- Strong against unknown and novel malware, including ransomware payloads.
- Reduces the attack surface to a known set of programs.
- Provides auditable evidence of what is permitted.

Weaknesses:

- Requires an accurate inventory before enforcement.
- High maintenance: every update that changes a hash may need a rule change.
- Can break legitimate work if rules are too narrow or too strict.

A practical compromise is to allowlist by publisher or signer rather than by exact file hash, so a vendor's newer signed version is still accepted. Path rules are simpler but weaker, as explained below.

> [!important]+ The mental shift
>
> With a blocklist you chase the attacker. With an allowlist you define the environment and let the attacker fail. That is why allowlisting is a favorite control on high-value, stable systems such as domain controllers, kiosks, and industrial hosts.

---

## Rule types: how a program is identified

Application-control rules describe which files are allowed. The identity method determines both security strength and maintenance cost.

| Rule type | What it checks | Strength | Maintenance |
|---|---|---|---|
| Hash | Exact cryptographic fingerprint of a file | Very strong; unique to that file | High: changes with every update |
| Signature or publisher | Code-signing certificate and signer name | Strong; survives version changes with version ranges | Medium: depends on vendors signing code |
| Path | File location, for example `C:\Program Files\App\*` | Weak; attacker can write to the path if writable | Low |
| File name | Original filename attribute | Weak to medium | Low |
| Certificate / PCA | Certificate authority that signed the file | Medium; broad trust | Low |

### Hash rules

A hash rule records the cryptographic hash of an approved file. If the file changes by one byte, the hash changes and the rule no longer matches. This makes hash rules precise and brittle. They are good for a small set of fixed binaries and for verifying a specific known-good version.

### Signature and publisher rules

A digital signature is created with a private key and verified with a public key in a certificate. It proves that a file came from the signer and was not altered. Publisher rules use fields such as signer name, product name, and file version.

A version rule can allow "version 2.0 or higher", which reduces maintenance. But if a vendor signs malware by mistake or its signing key is stolen, the rule trusts the bad file too. Trust in the signer becomes part of your security assumption.

### Path rules

A path rule allows anything in a location. It is the easiest rule to write and the weakest, because it only protects the name of the place, not the content. If a user can write to an allowed directory, they can place an arbitrary executable there and it will run. Path rules are acceptable for tightly protected directories such as `%ProgramFiles%` on a system where users lack write access, but should be avoided for user-writable paths.

> [!warning+] Writable paths defeat allowlisting
>
> Never allow execution from a directory a standard user can write to. The control then becomes meaningless. Check effective permissions before writing a path rule.

---

## Windows AppLocker

AppLocker is Microsoft's application-control feature for Windows Enterprise and Education editions. It uses rules grouped into collections: executables, Windows Installer files, scripts, DLLs, and packaged applications. Rules can be allow or deny, and can be assigned to users or groups.

### Enforcement modes

AppLocker supports three modes at the rule-collection level:

- Not Configured: AppLocker does not enforce and does not audit that collection.
- Audit only: allowed and denied events are written to the event log, but nothing is blocked.
- Enforced: rules are applied and unapproved programs are blocked.

The standard deployment path is: inventory → create rules in audit mode → review events → enforce. Skipping the audit phase is the most common cause of broken deployments.

### Inspect and build a policy

Assumed OS: Windows 11 Enterprise 23H2 or Windows Server 2022, elevated PowerShell. Values are lab examples.

```powershell
# Show the effective AppLocker policy in XML form
Get-AppLockerPolicy -Effective -XML |
    Select-Object -First 1
```

- `Get-AppLockerPolicy` reads AppLocker policy; `-Effective` includes local and domain policy merged, and `-XML` outputs the policy as XML. The `Select-Object -First 1` keeps a single XML string readable in the console.

Expected output: an `<AppLockerPolicy>` document containing rule collections. Possible errors: an empty result means AppLocker is not configured. Verification: check for `EnforcementMode="Audit"` or `Enforced` in the output.

Create a simple publisher-and-hash allow policy from a set of files:

```powershell
# Generate file information for a small lab folder
$files = Get-ChildItem 'C:\LabApps\*.exe' |
    Get-AppLockerFileInformation

# Build an allow policy using publisher rules where available,
# hash rules otherwise, for the Everyone group
$policy = New-AppLockerPolicy -FileInformation $files `
    -RuleType Publisher, Hash -User Everyone `
    -RuleNamePrefix LabApps

# Preview the resulting rules
$policy.RuleCollections
```

Explanation:

- `Get-ChildItem` lists the lab executables. The objects are piped to `Get-AppLockerFileInformation`, which extracts publisher, path, and hash data.
- `New-AppLockerPolicy` builds rules from that information. `-RuleType Publisher, Hash` asks for publisher rules where possible and hash rules as a fallback. This ordering is documented by Microsoft.
- `-User Everyone` applies the rules to all users.
- `-RuleNamePrefix` makes rules easy to recognise.
- `$policy.RuleCollections` shows the generated rule collections.

Possible errors: `Get-AppLockerFileInformation : Access is denied` if the shell is not elevated; no rules generated if the files are unsigned and hash rules were not requested. Security implication: a policy built from only a few files will deny everything else once enforced, which is exactly why you test in audit mode first.

### Test before enforcing

```powershell
# Generate an XML policy from trusted lab applications and save it
Get-ChildItem 'C:\LabApps\*.exe' |
    Get-AppLockerFileInformation |
    New-AppLockerPolicy -RuleType Publisher, Hash -User Everyone `
        -RuleNamePrefix LabApps -XML |
    Set-Content -Path 'C:\Lab\LabAppsPolicy.xml'

# Test whether specific programs would be allowed under that saved policy
Test-AppLockerPolicy -XmlPolicy 'C:\Lab\LabAppsPolicy.xml' `
    -Path 'C:\LabApps\approved.exe',
          'C:\Users\labuser\Downloads\unapproved.exe' `
    -User labuser
```

Purpose: the first command builds an XML policy and writes it to a file with `Set-Content`; it does not change the device's effective policy. `Test-AppLockerPolicy` then evaluates paths against that saved policy and reports the decision for a given user. The documented decisions are `Allowed`, `Denied`, `AllowedByDefault`, and `DeniedByDefault`. `-Filter` can narrow the output to a specific decision.

Privileges: reading file information may require elevation. Expected output (lab VM):

```text
Path                                                  User    PolicyDecision
----                                                  ----    --------------
C:\LabApps\approved.exe                               labuser Allowed
C:\Users\labuser\Downloads\unapproved.exe             labuser DeniedByDefault
```

Interpretation: the approved file passes and the downloaded file is denied by default, which is the behaviour we want. Possible errors: `Cannot find path` means a test file does not exist; use dummy files you create in the lab. Verification: confirm both results, then check AppLocker event logs after enforcement.

> [!warning]+ Do not enforce a new policy on a production machine without a pilot
>
> Enforcement can block the tools you need to fix the problem. Use audit mode, a pilot group, and a documented rollback. On a lab VM, take a snapshot first.

---

## Windows Defender Application Control

Windows Defender Application Control (WDAC) is the more modern code-integrity policy engine. It can enforce both user-mode applications and kernel drivers and is the recommended choice for new deployments on supported Windows versions. AppLocker and WDAC can coexist, but overlapping rules add complexity, so plan which one is primary.

WDAC policies are XML files that are converted into a binary policy for deployment. A typical learning workflow is:

1. Build a baseline policy from a known-clean reference device.
2. Add rules for approved applications using rule levels such as Publisher or FilePublisher.
3. Deploy in audit mode and collect Code Integrity events.
4. Merge additional rules from those events.
5. Convert to binary and deploy in enforcement mode through Group Policy or MDM.

Create a baseline policy from a lab folder:

```powershell
# Create a WDAC policy from a lab software folder, publisher rules
# with hash fallback, including user-mode executables
New-CIPolicy -FilePath 'C:\Lab\WDAC-Baseline.xml' `
    -ScanPath 'C:\LabApps' `
    -Level Publisher -Fallback Hash `
    -UserPEs

# Convert the XML policy to a deployable binary file
ConvertFrom-CIPolicy -XmlFilePath 'C:\Lab\WDAC-Baseline.xml' `
    -BinaryFilePath 'C:\Lab\WDAC-Baseline.bin'
```

Explanation:

- `New-CIPolicy` creates a code-integrity policy XML. `-ScanPath` points to the folder to scan.
- `-Level Publisher` asks for publisher rules; `-Fallback Hash` uses hash rules for files that cannot produce a publisher rule. Both values are documented accepted rule levels.
- `-UserPEs` includes user-mode portable executables, not only kernel drivers.
- `ConvertFrom-CIPolicy` turns the XML into the binary format Windows consumes.

Expected output: `Scan completed successfully` and two files on disk. Possible errors: a message that rules could not be generated for some files means the fallback level was insufficient; inspect the listed files. Security implication: a policy built from a narrow scan will block everything else when enforced, so audit first.

> [!note]+ Deployment is deliberately not shown
>
> Deploying a binary WDAC policy changes how the device boots and can render it unusable if the policy is wrong. That procedure belongs in a supervised lab with a recovery plan and is beyond the scope of this introductory note. The commands above only generate files.

### Choosing rule levels

Microsoft documents several rule levels. From broadest to most specific, common ones include:

- RootCertificate or PcaCertificate: trusts everything signed by a certificate authority. Broad and convenient, high trust.
- Publisher or FilePublisher: uses signer name and product/file name with version rules. A good balance.
- SignedVersion or FileName: narrower.
- Hash: exact file. Strongest per file, highest maintenance.

A sensible enterprise baseline uses publisher-level rules for known vendors and hash rules for unsigned but necessary internal tools.

---

## Linux application control concepts

Linux distributions use mandatory access control frameworks rather than the same tools. AppArmor (used by Ubuntu) associates a profile with a program and restricts what that program can do, including which files it may read or write and which capabilities it may use. SELinux (common on RHEL-family systems) applies labels and policies at a finer granularity.

These are not identical to allowlisting a whole application catalogue, but they achieve a similar goal: even if an attacker runs a command, the policy limits what it can access. Module 2 covers [[Linux-Security-Configuration]] and the hardening context; AppArmor is mentioned in Ubuntu's security documentation. Full profile authoring is beyond this note.

A read-only inspection command on Ubuntu:

```bash
# Show loaded AppArmor profiles and their modes
sudo aa-status
```

Purpose: `aa-status` reports which profiles are loaded and whether each is in enforce or complain mode. Privileges: root. Illustrative output (lab VM):

```text
apparmor module is loaded.
12 profiles are loaded.
12 profiles are in enforce mode.
0 profiles are in complain mode.
```

Possible errors: `command not found` means AppArmor utilities are not installed; install in a lab with `sudo apt install apparmor-utils`. Security implication: a profile in complain mode only logs violations and does not block them. Verification: compare profile counts before and after adding a profile.

---

## Limitations and common mistakes

- Enforcing before auditing. This is the classic way to break a fleet.
- Path rules over user-writable directories. This defeats the control.
- Ignoring unsigned software. Every unsigned tool needs a hash rule and a maintenance owner.
- Forgetting that allowlisting does not stop misuse of an approved program. An attacker can use an approved scripting host to do harm; this is where behavioural detection matters.
- Treating code signing as absolute truth. Keys can be stolen; certificates can be misused.
- No exception process. Users will find workarounds if there is no fast, auditable way to request an approved application.

---

## Advanced considerations

- Managed installer and intelligent rules: some products automatically trust software deployed by an approved software-distribution system, reducing rule maintenance.
- Kernel-mode protection: WDAC can block malicious drivers, which antivirus cannot easily remove. [[Rootkit-Detection]] covers the threat.
- Policy merging: maintaining a base policy plus supplemental policies for different departments is easier than one giant policy.
- Supply chain: allowlisting helps against a malicious update only if the update is not signed by a trusted signer or delivered by a trusted installer. [[Endpoint-Threat-Landscape]] explains the limitation.
- Measurement: track how many blocks occur in audit mode and how long exception requests take; these numbers show whether the policy is realistic.
- Rollback plans: keep the previous policy and a recovery method that does not depend on the blocked software.

---

## Where to go next

Read [[Device-Control]] and [[USB-Security]] for control over hardware, [[Introduction-to-Application-Security]] in Module 7 for the software side, and [[Windows-Defender-Architecture]] for platform detail. [[Host-Based-Firewalls]] complements this note at the network layer.

---

## References

- [Microsoft Learn: AppLocker overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows Defender Application Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/windows-defender-application-control/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: New-AppLockerPolicy](https://learn.microsoft.com/en-us/powershell/module/applocker/new-applockerpolicy) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: Test-AppLockerPolicy](https://learn.microsoft.com/en-us/powershell/module/applocker/test-applockerpolicy) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: New-CIPolicy (ConfigCI)](https://learn.microsoft.com/en-us/powershell/module/configci/new-cipolicy) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: Authenticode signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode) — Microsoft, current. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
