---
title: CIS Control 10 — Malware Defenses
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-10
  - malware-defense
  - endpoint-protection
  - application-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 10: Malware Defenses

> [!info]+ Key idea
>
> CIS Control 10 asks an organization to prevent or control the installation, spread, and execution of malicious applications, code, or scripts on enterprise assets.

> [!note]+ Naming note
>
> The file name uses the earlier label "Data Protection." In CIS Controls v8.1, Control 10 is Malware Defenses. Data Protection is official Control 3 and is covered in [[11-Control-03-Data-Management]].

## Purpose and scope

The official description of Control 10 asks the organization to prevent or control the installation, spread, and execution of malicious applications, code, or scripts on enterprise assets.

Malware includes viruses, worms, trojans, ransomware, spyware, and malicious scripts. The Control covers three moments. Installation is the arrival and placement of the code. Spread is movement between assets. Execution is the running of the code.

The end state is not "no malware ever arrives." That goal is unrealistic. The end state is that malicious code cannot easily install, cannot move freely, and cannot run without detection.

## Threat scenarios

1. A user opens a malicious document. The macro downloads a payload and runs it.
2. Ransomware encrypts files on one host and spreads through shared folders.
3. A malicious script runs from a user's home directory. No execution policy blocks it.
4. A compromised USB drive introduces code to an air-gapped lab.
5. A legitimate tool is abused by an attacker to run commands. Signature-based detection misses it.

Control 10 addresses these paths with layered defenses. No single tool covers all of them.

## Defense layers

| Layer | Mechanism | Weakness it addresses |
|---|---|---|
| Prevention | Email and web filtering from Control 9 | Malware arrival |
| Detection | Antivirus and endpoint detection | Known and behavioral patterns |
| Execution control | Allowlisting and script policy | Unapproved code running |
| Spread control | Network segmentation from Control 12 | Lateral movement |
| Recovery | Backups from Control 11 | Ransomware impact |
| Response | Control 17 | Containment and learning |

This table shows why Control 10 cannot be implemented in isolation.

```mermaid
flowchart TD
  A["Malicious file arrives"] --> B["Email and web filters"]
  B --> C["Endpoint antivirus"]
  C --> D{"Detected?"}
  D -->|"yes"| E["Quarantine and alert"]
  D -->|"no"| F["Execution control"]
  F --> G{"Allowed?"}
  G -->|"no"| H["Block"]
  G -->|"yes"| I["Behavior monitoring"]
  I --> J["Alert and isolate"]
  E --> K["Incident process"]
  H --> K
  J --> K
```

The diagram shows layers. Each layer gives the next one a chance. Behavior monitoring catches some threats that pass earlier layers.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Deploy anti-malware defenses on in-scope assets | Deployment report |
| Maintain | Keep signatures and engines current | Update status report |
| Scan | Run scheduled scans | Scan log |
| Prevent execution | Control code execution | Policy export |
| Protect removable media | Manage USB and external devices | Device policy |
| Detect behavior | Monitor for suspicious behavior | Alert records |
| Remediate | Remove or contain detected code | Incident ticket |

The official document supplies numeric identifiers. This note does not reproduce them.

### Signature and behavior detection

Signature detection compares files or patterns with a database of known malware. It is fast and precise for known threats. It misses new or modified code.

Behavior detection watches actions such as unusual process launches, mass file encryption, or unexpected network connections. It can catch new threats. It produces more false positives.

A mature program uses both. It also uses execution control to reduce reliance on detection.

## Implementation steps

1. Define in-scope assets from Control 1.
2. Select endpoint protection that covers each platform.
3. Deploy agents with a central console.
4. Enable automatic signature updates.
5. Configure scheduled and on-access scanning.
6. Define exclusions carefully and document each one.
7. Enable behavior detection where stable.
8. Apply execution control on high-value servers first.
9. Manage removable media.
10. Route alerts into the incident process.

Step 6 deserves care. Broad exclusions create safe paths for malware. Document the reason and owner for every exclusion.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Antivirus | Platform endpoint product | Known malware detection |
| EDR | Endpoint detection and response | Behavior detection and response |
| Application control | AppLocker, WDAC, SELinux | Restrict execution |
| Script control | PowerShell Constrained Language | Limit abuse |
| Removable media control | Device policy | Block unauthorized storage |
| Sandbox | Detonation environment | Analyze suspicious files |

## Linux implementation

The following Bash script finds executable files in a user-writable lab directory and reports them for review. It is an audit aid, not a malware scanner.

```bash
#!/usr/bin/env bash
# List executable files in a lab user directory for review.
set -euo pipefail

ROOT="${1:-/tmp/lab-home}"
printf 'path,mode,owner\n'
find "$ROOT" -type f -perm /111 -print0 2>/dev/null |
  while IFS= read -r -d '' file; do
    mode="$(stat -c '%a' "$file")"
    owner="$(stat -c '%U' "$file")"
    printf '%s,%s,%s\n' "$file" "$mode" "$owner"
  done
```

Purpose. The script surfaces executable files in a place where users can write. Prerequisites. A Linux lab host with `find` and `stat`. Dependencies. Coreutils. Installation. Save and mark executable. Explanation. `-perm /111` matches any executable bit. The output includes mode and owner. Execution. Create `/tmp/lab-home` with a synthetic script, then run `./find_executables.sh /tmp/lab-home`. Expected output. A CSV header and one row per executable file. Error handling. `2>/dev/null` hides permission errors. Security considerations. Inspect only authorized directories. Limitations. The script does not judge whether a file is malicious. It produces a review list. Validation. Remove the executable bit and confirm the row disappears. Code status: NOT_TESTED.

## Windows implementation

PowerShell can check that real-time protection is enabled on a lab host.

```powershell
# Check Microsoft Defender status on a Windows lab host.
try {
  Get-MpComputerStatus |
    Select-Object RealTimeProtectionEnabled, AntivirusEnabled,
                  AntivirusSignatureLastUpdated |
    Format-List
} catch {
  Write-Output 'Defender cmdlets unavailable on this host'
}
```

Run with rights to query the product. The output shows whether protection is on and how current the signatures are. Extend with application control policy checks in a managed lab.

## Cloud implementation

Cloud malware defense includes image scanning and object scanning. A synthetic policy record follows.

```json
{
  "scope": "synthetic-lab-account",
  "image_scanning": true,
  "object_scanning": true,
  "quarantine_on_detection": true,
  "alert_destination": "central-log-store",
  "owner": "lab-team"
}
```

Use provider-native settings in production. Keep credentials out of the file.

## Verification and monitoring

Verification uses a safe synthetic test file, such as an EICAR test string, in a lab. The endpoint product should detect it. Do not use real malware for verification.

Monitoring should track four items.

1. Agent health by asset.
2. Signature age.
3. Detection and containment rate.
4. Exclusion count and age.

A growing exclusion list often means a detection rule is causing operational pain. Review it.

> [!warning]+ Safe testing only
>
> Use standardized benign test files to verify detection. Never deploy real malware outside an isolated, authorized lab.

## Common mistakes

- Relying on signatures alone.
- Allowing users to approve exclusions.
- Ignoring agent health reports.
- Skipping removable media controls.
- Treating an alert as a resolved incident.

## Limitations

Endpoint protection can be bypassed. Attackers use living-off-the-land techniques that abuse legitimate tools. Application control helps but needs maintenance. Control 13 adds network visibility.

## Related controls

Control 2 informs execution control. Control 9 reduces arrival. Control 12 limits spread. Control 11 supports recovery. Control 17 handles containment.

Read [[17-Control-09-Email-Protection]], [[20-Control-12-Boundary-Protection]], [[21-Control-13-Data-Recovery]], and [[24-Control-16-Secure-Account-Practices]] in this domain.

## Advanced malware defense operations

### Layering detection methods

A single engine gives a single point of failure. A practical program layers signature detection, reputation, behavior monitoring, and execution control. Each layer catches what the previous layer misses.

Signature detection is strong on known malware. Reputation helps with known bad files and sites. Behavior detection catches unusual actions. Execution control blocks unapproved code regardless of whether it is known.

The cost of layering is complexity. More tools mean more alerts and more tuning. A small team should start with one endpoint product that covers several layers, then add controls for high-risk systems.

### Managing exclusions

Exclusions are a necessary weakness. Each one should have an owner, a reason, and a review date. A broad exclusion such as an entire folder is dangerous because it creates a safe place for malware.

A useful metric is the age of exclusions. An exclusion older than a year may no longer be needed. Remove it in a lab test first.

### Application control design

Application control is strongest on servers with a stable software set. Start there. Use audit mode to learn what runs. Build an allowlist from observed behavior. Move to enforcement after the list is complete.

End-user devices need a lighter approach because software changes often. A request process keeps users honest. A slow process pushes them to bypass the control.

### Removable media

USB drives can carry malware into isolated networks. A policy should define which devices are allowed. Where practical, scan media on a dedicated station before it enters a sensitive environment.

### Safe verification

Use standard benign test files to verify detection. EICAR provides a recognized test string. Never use real malware outside an isolated lab. Record the test result as evidence with a date and product version.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Defender documentation](https://learn.microsoft.com/en-us/defender-endpoint/) — Microsoft. Accessed 2026-11-27.
- [Microsoft AppLocker documentation](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-locker) — Microsoft. Accessed 2026-11-27.
- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-27.
- [EICAR test file](https://www.eicar.org/download-anti-malware-testfile/) — EICAR. Accessed 2026-11-27.
