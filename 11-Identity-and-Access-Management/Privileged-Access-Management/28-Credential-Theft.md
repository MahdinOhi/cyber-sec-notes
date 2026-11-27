---
title: Credential Theft
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - credential-theft
  - attack
  - detection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - Microsoft Learn
  - NIST
---

# Credential Theft

> [!info]+ Key idea
>
> Credential theft is the theft of authentication material such as passwords, password hashes, tickets, or keys so an attacker can act as a legitimate identity. It is the entry point for most privileged access attacks because it turns a stolen secret into apparently normal access.

> [!warning]+ Authorized practice only
>
> Every technique described here is presented for detection and defense in an isolated Windows lab domain with synthetic identities. Do not apply any of it to systems you do not own or have written permission to test. Never place real credentials, tokens, or keys in notes or examples.

## Introduction

Privileged access management (PAM) rests on a simple assumption: if an administrator proves who they are, the system grants the rights tied to that identity. Credential theft breaks that assumption. An attacker who steals the proof does not need to break the authentication system. They reuse it.

This matters because privileged credentials are powerful. A stolen domain administrator hash or a stolen token for a secrets vault can open many systems at once. The attacker then looks less like an intruder and more like a normal administrator. Logs show a valid identity performing valid actions. That is why credential theft is usually the first step in a chain that ends with lateral movement, persistence, or data theft.

This note explains the assets attackers want, where those assets live, how they are stolen, and how defenders detect and respond. It keeps the mechanism at a conceptual level and focuses on detection engineering and mitigation. Related techniques are covered in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]], [[30-Kerberoasting|Kerberoasting]], [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]], and [[32-DCSync|DCSync]]. Defensive controls are described in [[26-Secrets-Protection|Secrets Protection]] and [[38-Secret-Rotation|Secret Rotation]].

## What Counts as a Credential

A credential is any piece of data that proves an identity. In modern systems the word covers more than a password.

- A plaintext password is the oldest form. It is rarely stored directly, but it appears in memory during logon, in scripts, and in configuration files.
- A password hash is the output of a one-way function applied to a password. In Windows, the NT hash (also called the NTLM hash) is a hash of the password using the NT algorithm. It is enough to authenticate with NTLM (NT LAN Manager, a challenge-response protocol). An attacker does not need to reverse it to use it.
- A Kerberos ticket is a time-limited credential issued by a domain controller. A ticket-granting ticket (TGT) proves a logon session. A service ticket proves the right to use one service. Both can be stolen from memory and replayed.
- A private key is the secret half of a key pair. It authenticates a user or host when the matching public key is trusted.
- An access token or session cookie is a bearer credential. Whoever holds it can present it. OAuth 2.0 bearer tokens are defined in RFC 6750.
- An application secret or API key is a long-lived string that authenticates a service or workload.

> [!note]+ Hash versus password
>
> A hash is not the password. It cannot usually be turned back into the password. But many systems accept the hash directly as proof. That is why stealing a hash can be as damaging as stealing a plaintext password.

## Where Credentials Live

To defend credentials, you must know where they exist. The list below is deliberately organized by where the secret rests, because each location needs a different control.

- In memory. The Local Security Authority Subsystem Service (LSASS, the Windows process that enforces security policy) holds logon material for active sessions. This includes hashes and, in some configurations, plaintext-equivalent material.
- In the directory. Active Directory (AD, Microsoft's directory service) stores password hashes for domain accounts. Domain controllers hold a database named NTDS.dit.
- In the local account database. The Security Account Manager (SAM, the local account database on Windows) stores local account hashes.
- In cached logons. Windows can cache a verifier of a domain logon so a user can sign in when a domain controller is offline. This is the MSCACHE store.
- In configuration and code. Secrets appear in environment variables, connection strings, scripts, container definitions, and source repositories.
- In credential stores. Browsers, email clients, and operating systems keep saved credentials encrypted under a key derived from the user's logon.
- In backups. Copies of domain controller system state contain the same secrets as the live system.

The practical lesson is that credential theft is not a single problem. It is a family of problems across memory, storage, and human behavior.

## Threat Model and Trust Boundaries

A useful way to reason about credential theft is to ask what the attacker already has and what they want next.

- The attacker starts with code execution on one host, often a workstation. This is the initial access position.
- The attacker wants a credential that works somewhere else. That is the prize, because it enables lateral movement.
- The trust boundary is the point where one system accepts a credential issued by another. Examples include a member server trusting a domain controller, or an API trusting a bearer token.

Three properties make credential theft powerful. First, credentials are portable. A hash captured on one machine can authenticate to many others. Second, credentials are replayable within their lifetime. A ticket works until it expires. Third, credentials are hard to distinguish from legitimate use once replayed. A valid token produces a valid session.

> [!important]+ Defensive consequence
>
> Because replay looks legitimate, prevention alone is not enough. You must reduce where secrets exist, shorten how long they work, and monitor how they are used. These three ideas lead directly to credential vaults, rotation, and session logging.

## Mechanism: How Credentials Are Stolen

The exact tools used by attackers change often. The underlying mechanisms are stable. This note describes the mechanisms so that detection can target behavior rather than a specific tool name.

### Memory Capture

The most common path is to read the memory of the LSASS process. Because LSASS holds authentication material for logged-on users, a process with sufficient privileges can extract hashes or tickets. Attackers use a memory dump or direct memory reads. The dump may be written to disk and analyzed offline, or parsed in memory.

Prerequisites for memory capture are local administrative rights or the Debug privilege on the target host, plus a way to execute code. Defenders reduce this exposure with LSASS protection (RunAsPPL), Credential Guard, and by limiting who holds local administrator rights.

### Local Database and Cached Credential Theft

An attacker with local administrative access can read the SAM database to obtain local account hashes. They can also read cached domain logon verifiers. These are offline attacks: collect once, crack later. The value depends on password strength and on whether local administrator passwords are reused across hosts.

### Directory Replication Abuse

An attacker with replication rights can ask a domain controller to replicate directory data, including password hashes for all domain accounts. This is the DCSync technique described in [[32-DCSync|DCSync]]. It is especially dangerous because it can recover the hash of the KRBTGT account, which enables the Golden Ticket attack in [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]].

### Ticket Theft and Reuse

Kerberos tickets live in memory and can be exported and reused. This is Pass-the-Ticket, covered in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. Tickets are attractive because they are already valid and may carry high privileges.

### Phishing and Adversary-in-the-Middle

An attacker can trick a user into entering credentials on a fake sign-in page. A real-time adversary-in-the-middle proxy can relay the conversation to the real service and capture the resulting session cookie. This defeats many forms of multi-factor authentication because the attacker replays the completed session. See the Authentication domain note `Authentication/30-Phishing-and-AiTM.md` for the mechanism in detail.

### Secrets in Code and Configuration

Developers sometimes place secrets in source code, build scripts, or configuration files. Automated scanners find these secrets quickly. Public repositories are a common source. Internal repositories are also risky because many employees can read them.

## Security Impact

The impact of credential theft scales with the privileges of the stolen identity.

- A stolen standard user credential enables access to that user's mail, files, and applications. It may also enable a deeper attack through the user's connections.
- A stolen local administrator credential enables control of one host and often lateral movement if the same password is reused elsewhere.
- A stolen domain administrator credential enables control of the entire domain.
- A stolen service account credential can expose the systems that service can reach. Many service accounts are over-privileged, which makes this worse. See [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]].
- A stolen vault or secrets-manager credential can expose every secret in the vault. This is the worst case because one theft unlocks many systems.

The business consequences follow: data theft, ransomware deployment, fraud, and long-lived persistence. Credential theft also undermines audit integrity. If an attacker acts as a real administrator, investigators cannot easily separate the attacker's actions from normal work.

## Indicators of Compromise

Indicators are observable signs that theft may have happened. No single indicator proves an attack. Correlate several.

- A process other than `lsass.exe` holding an open handle to LSASS. This is a strong signal of memory capture.
- Unexpected creation of a dump file, such as a file with a name suggesting a process dump near a system directory.
- A logon of type 3 (network logon) using NTLM from an unusual workstation, especially using an administrative account.
- A spike in ticket requests, especially service ticket requests that use RC4 encryption. See [[30-Kerberoasting|Kerberoasting]].
- A domain controller receiving replication requests from a host that is not a domain controller. See [[32-DCSync|DCSync]].
- An account authenticating from two distant locations in a short time.
- A privileged account used outside its normal schedule or from an unexpected device.
- A secret appearing in a repository, log file, or artifact store.
- A service account performing interactive logon when it should never sign in interactively.

## Detection Sources

Effective detection combines several data sources. Each source answers a different question.

| Data source | What it reveals | Typical location |
|---|---|---|
| Security event log | Logons, process creation, account changes | Windows Event Log |
| Sysmon | Process creation, handles to LSASS, network connections | Windows Event Log |
| Directory service logs | Kerberos ticket requests, replication requests | Domain controller event logs |
| Identity provider logs | Sign-ins, token issuance, impossible travel | IdP or cloud console |
| Endpoint detection agent | Memory access, suspicious process behavior | EDR console |
| Source control scan | Secrets committed to repositories | CI pipeline or scanner |
| Vault audit log | Secret retrieval by identity and time | Secrets manager |

> [!note]+ Event identifiers are version-sensitive
>
> Windows event IDs vary by operating system version and by which audit policies are enabled. Common examples include 4624 (logon), 4625 (failed logon), 4688 (process creation), 4768 (TGT request), 4769 (service ticket request), 4662 (directory object access), and Sysmon Event ID 10 (process access to another process). Verify the exact IDs and fields on your target version before building a production rule.

### Example: Hunting for LSASS Handle Access

The following PowerShell snippet reads Sysmon events that record one process opening a handle to another. It looks for access to LSASS. This is a defensive hunt query, not an attack. Run it in an isolated lab or SIEM with synthetic data.

```powershell
# Purpose: find Sysmon process-access events targeting LSASS.
# Prerequisites: Sysmon installed with process-access events enabled.
# Dependencies: built-in PowerShell only; no third-party module.
# Security: read-only query. Use synthetic lab data only.
$targetImage = "C:\Windows\System32\lsass.exe"
$events = Get-WinEvent -FilterHashtable @{
    LogName   = "Microsoft-Windows-Sysmon/Operational"
    Id        = 10
    StartTime = (Get-Date).AddHours(-24)
} -ErrorAction SilentlyContinue
$events | Where-Object {
    $_.Message -like "*$targetImage*"
} | Select-Object TimeCreated, Id, Message | Format-List
```

Explanation of the code: the `FilterHashtable` limits the query to Sysmon Event ID 10 within the last 24 hours. The `Where-Object` filter keeps events whose message mentions the LSASS image path. `Select-Object` and `Format-List` present the time, identifier, and full message. Expected output is a list of matching events; an empty list means no match in the window. Common errors include an absent Sysmon channel, which returns nothing, and insufficient rights to read the log. The limitation is that this query depends on Sysmon configuration and on the exact path string. Tune it to your environment. Code validation: `NOT_TESTED`.

### Example: Detecting Suspicious NTLM Network Logons

This Splunk-style search looks for network logons that use NTLM by an administrative account from an unusual source. It is illustrative and must be tuned to a baseline.

```text
index=windows EventCode=4624 LogonType=3 AuthenticationPackage=NTLM
| where TargetUser in ("svc_backup", "lab_admin")
| stats count by TargetUser, WorkstationName, SourceNetworkAddress
| where count > 5
```

Explanation: the search filters Windows security events to successful network logons (LogonType 3) that used NTLM. It keeps two synthetic administrative accounts, counts them by source workstation and address, and flags more than five events. Expected output is a table of accounts and source systems with counts. Limitations: account names are lab-only, thresholds need baselining, and a legitimate backup job can produce the same pattern. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

Defenses work best in layers. No single control stops all credential theft.

### Reduce What Exists

- Remove local administrator rights from daily-use accounts. Use separate administrative accounts as described in [[23-Privileged-Account-Separation|Privileged Account Separation]].
- Use unique local administrator passwords managed by Windows LAPS (Local Administrator Password Solution). This prevents one stolen local hash from unlocking every host.
- Prefer group managed service accounts (gMSA) where possible. A gMSA password is managed and changed automatically by Windows.
- Apply the Microsoft tiered administration model. Tier 0 controls the directory, Tier 1 controls servers, and Tier 2 controls workstations. Never use a Tier 0 account on a Tier 2 device.

### Protect What Exists

- Enable LSASS protection with RunAsPPL and enable Credential Guard where supported. These make memory capture much harder.
- Disable WDigest cleartext credential caching where it is not needed.
- Restrict the Debug privilege to the accounts that require it.
- Protect secrets in a vault as described in [[08-Credential-Vault-Architecture|Credential Vault Architecture]] and [[39-Vault-Secret-Retrieval|Vault Secret Retrieval]]. Never hardcode secrets.
- Enable multi-factor authentication for interactive access, but remember that MFA does not protect against replay of an already-issued session token.

### Shorten What Exists

- Rotate secrets on a schedule and immediately after suspected compromise. See [[38-Secret-Rotation|Secret Rotation]] and [[09-Password-Rotation|Password Rotation]].
- Reset the KRBTGT password twice, with a replication interval in between, after a suspected Golden Ticket incident. This invalidates forged tickets.
- Use short-lived, just-in-time privilege instead of permanent administrative membership. See [[05-Just-in-Time-Access|Just-in-Time Access]] and [[40-Temporary-Privileged-Access|Temporary Privileged Access]].

### Monitor Use

- Forward security, directory service, and Sysmon logs to a central store that the attacker cannot edit.
- Alert on the indicators listed above.
- Record privileged sessions as described in [[11-Session-Recording|Session Recording]] and [[41-Administrative-Session-Logging|Administrative Session Logging]].

## Incident Response

When credential theft is suspected, act in a deliberate order.

1. Contain the affected identity. Disable or reset the account, but first understand where it is used. A sudden reset can break services and alert the attacker.
2. Isolate the affected host from the network if active memory capture is suspected. Preserve memory and logs before rebooting, because a reboot destroys volatile evidence.
3. Identify the scope. Determine which accounts were exposed, which hosts the attacker reached, and whether replication or ticket forging occurred.
4. Revoke replayable credentials. InvalidateKerberos tickets by resetting the affected account. Reset KRBTGT twice if a Golden Ticket is suspected.
5. Rotate all secrets that the exposed identity could read, including vault contents if a vault credential was stolen.
6. Eradicate persistence. Look for new accounts, new privileged group memberships, scheduled tasks, and start-up entries.
7. Recover using clean administrative accounts, and verify that new credentials work before closing the incident.
8. Review and improve. Update detection rules and reduce the credential exposure that enabled the theft.

> [!important]+ Evidence order
>
> Collect volatile data before making changes that destroy it. A password reset is urgent, but it should follow memory and log collection when the attacker is still active. Balance containment against evidence preservation based on the situation.

## Advanced Considerations

### Offline versus Online Theft

Offline theft, such as reading a local database or an exported ticket, lets an attacker work without generating network traffic. Detection must therefore rely on host telemetry such as process behavior. Online theft, such as phishing or replication abuse, generates network and directory events that a SIEM can see.

### Credential Guard and Its Limits

Credential Guard isolates certain secrets in a virtualized environment so that processes on the host cannot read them. It raises the cost of memory theft substantially. It does not protect against a stolen session token, a phishing attack that captures a typed password, or a compromised identity provider. Defense still needs rotation and monitoring.

### Cloud and Hybrid Identity

In hybrid environments, credentials exist both on premises and in a cloud identity provider. A token for a cloud service may be replayed without touching the on-premises domain. Monitor both planes. Sync accounts are a bridge: compromise on one side can become compromise on the other.

### Detection Engineering Trade-offs

High-sensitivity rules produce noise. A spike in ticket requests can be a backup job. Focus on correlation: a process accessing LSASS followed by a new network logon from that host is stronger than either event alone. Document false-positive patterns and tune thresholds with real baselines.

## Common Mistakes and Misconceptions

- Believing that hashing passwords makes them safe to store anywhere. Hashes used for authentication are themselves credentials.
- Believing MFA stops all account takeover. It does not stop replay of a stolen session.
- Reusing local administrator passwords across hosts. This turns one theft into a domain-wide problem.
- Granting service accounts interactive logon rights. This widens the attack surface.
- Keeping permanent privileged group membership instead of just-in-time access.

## Relationship to Other Controls

Credential theft is the starting point for several later techniques. Pass-the-Hash and Pass-the-Ticket reuse stolen material in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. Kerberoasting and Golden Ticket attacks depend on stolen hashes or tickets in [[30-Kerberoasting|Kerberoasting]] and [[31-Golden-and-Silver-Ticket|Golden and Silver Ticket]]. DCSync both steals credentials and enables further attacks in [[32-DCSync|DCSync]]. Session hijacking in [[33-Session-Hijacking|Session Hijacking]] reuses a live session. Excessive permissions turn a small theft into a large breach in [[34-Secrets-Leakage-and-Excessive-Permissions|Secrets Leakage and Excessive Permissions]].

The defensive side is equally connected. Vaults, rotation, temporary access, and session logging are implemented in [[08-Credential-Vault-Architecture|Credential Vault Architecture]], [[38-Secret-Rotation|Secret Rotation]], [[40-Temporary-Privileged-Access|Temporary Privileged Access]], and [[41-Administrative-Session-Logging|Administrative Session Logging]]. For the wider Windows context, see the Active Directory domain notes under `Active-Directory/` and the Authentication domain note `Authentication/33-Kerberos-Attacks-and-Pass-the-Hash.md`.

## Where Credential Theft Fits in an Intrusion

Credential theft rarely ends the attack. It begins a chain. A realistic chain in an isolated lab looks like this. The attacker starts with code execution on one workstation after a phishing message. They enumerate the local machine and discover that the user is a local administrator. They capture a hash from memory and reuse it against a second host where the same local password works. On that host they find a service account with a service principal name and request service tickets. One password is weak, so an offline guess succeeds. The service account is a member of a privileged group, so the attacker now has directory-wide rights. They replicate directory data to obtain the KRBTGT hash and forge a ticket that survives password resets.

Each stage depends on a different weakness, but the first stage is always credential theft. If the attacker cannot obtain reusable authentication material, the chain stops. This is why PAM spends so much effort on where credentials live and how long they work.

The chain also shows why layered defense matters. Strong passwords help at the offline guessing stage. Unique local administrator passwords help at the lateral movement stage. Credential Guard helps at the memory capture stage. Just-in-time privilege helps at the directory rights stage. No single control stops the whole chain.

## Time Value of Stolen Material

Different credentials remain useful for different periods. Understanding this helps you prioritize.

| Material | Typical useful life after theft | Main defense |
|---|---|---|
| Plaintext password | Until the next password change | Rotation and MFA |
| NT hash | Until the account password changes | Unique passwords, Credential Guard |
| TGT | Ticket lifetime, often hours | Short lifetimes, reset account |
| Service ticket | Ticket lifetime | Short lifetimes, AES |
| Session cookie | Session lifetime or idle timeout | Short sessions, revocation |
| API key | Until revoked | Rotation, vault retrieval |
| Private key | Until the public key is removed | Passphrase, inventory, rotation |
| KRBTGT key | Until the double reset completes | Protected Tier 0, double reset |

The table explains an important asymmetry. A stolen hash can often be used immediately and repeatedly. A stolen ticket is bounded by its lifetime. A stolen API key may work for months. Prioritize long-lived, high-privilege material in both prevention and incident response.

## Building a Credential Theft Detection Program

Detection works best when it is built as a program rather than a collection of rules. Start by defining the questions the program must answer. Which privileged accounts exist? Where can they authenticate? What does normal behavior look like for each? Which hosts hold the most valuable material?

Next, map each question to a data source. Directory changes come from domain controller logs. Local privileged activity comes from Sysmon and sudo logs. Cloud sign-ins come from the identity provider. Secret retrieval comes from the vault audit device. Forward everything to a store that the administrators being monitored cannot edit.

Then build correlations instead of single-signal rules. A process accessing LSASS is interesting. A process accessing LSASS followed by a network logon from that host using a privileged account is a high-confidence alert. A service ticket spike is interesting. A service ticket spike from a workstation that never runs that service is stronger. Add endpoint context where available.

Tune with a baseline. Run rules in monitor-only mode for a period, review the alerts, and record legitimate causes. Exclude known-good management systems carefully, and revisit exclusions after every major change. Measure the program with coverage indicators: what percentage of Tier 0 hosts forward process telemetry, what percentage of privileged accounts have behavior baselines, and how quickly alerts are triaged.

Finally, test the program with controlled exercises in the lab. Generate the indicators described in this note and confirm that alerts fire. A rule that has never been tested is an assumption, not a control.

## Summary

Credential theft turns stolen authentication material into legitimate-looking access. The assets include passwords, hashes, tickets, keys, and tokens. They live in memory, in directories, in local databases, in configuration, and in vaults. Attackers steal them through memory capture, offline database reads, replication abuse, phishing, and source code scanning. Defenders reduce exposure, protect remaining secrets, shorten lifetimes, and monitor use. Incident response must preserve volatile evidence while containing the identity and revoking replayable credentials.

## References

- [MITRE ATT&CK: OS Credential Dumping (T1003)](https://attack.mitre.org/techniques/T1003/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: Use Alternate Authentication Material (T1550)](https://attack.mitre.org/techniques/T1550/) — The MITRE Corporation. Accessed 2026-11-27.
- [Microsoft: Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [Microsoft: LSASS protection (RunAsPPL)](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
