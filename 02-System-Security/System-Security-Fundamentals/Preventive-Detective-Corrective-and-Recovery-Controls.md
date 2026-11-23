---
title: Preventive, Detective, Corrective, and Recovery Controls
aliases:
  - Control Timing Categories
  - Preventive Detective Corrective Recovery
tags:
  - system-security
  - fundamentals
  - controls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Preventive, Detective, Corrective, and Recovery Controls

> [!info]+ Key idea
>
> Controls are also classified by when they act: before an event (preventive), while or after it happens (detective), to stop or undo it (corrective), and to restore normal operation (recovery). A complete design needs all four, because prevention will eventually fail.

## Timing as a classification axis

The earlier note [[Administrative-Technical-and-Physical-Controls]] classified controls by how they are enforced. Timing is a different axis: the same technical control can be preventive or detective depending on what it does. A firewall rule that blocks a connection is preventive; a firewall log that records a blocked attempt is detective.

The four categories are:

- Preventive controls stop an unwanted event from happening or limit its opportunity.
- Detective controls identify that an unwanted event is happening or has happened.
- Corrective controls stop an ongoing event and limit or undo its damage.
- Recovery controls restore the system to a working state after the event.

Some frameworks add a fifth, compensating controls, which are alternatives used when the preferred control is not feasible. That is a different idea — it describes a substitute rather than a time.

> [!note]+ Why the order matters
>
> Prevention is cheapest when it works, but it addresses only known or anticipated cases. Detection catches what prevention missed. Correction and recovery determine whether the incident becomes a brief interruption or a lasting loss.

## The timeline

The diagram places the four categories along an incident timeline.

```mermaid
timeline
    title Control timing around a security event
    section Before the event
        Preventive : Harden the host : Close ports : Restrict privileges : Train users
    section During the event
        Detective : Alert on failed logins : Notice unusual process : Detect file changes
        Corrective : Block the source : Isolate the host : Kill the process : Revoke the token
    section After the event
        Corrective : Remove the malware : Reset credentials : Patch the flaw
        Recovery : Restore from backup : Rebuild the host : Resume service : Review lessons
```

The boundaries between categories are not perfectly sharp. Isolating a host is corrective because it stops ongoing damage, and it is also part of recovery because it preserves a clean state for restoration. What matters is asking, for each control, "what does this do when an attack is already under way?"

## Preventive controls

Preventive controls reduce likelihood or opportunity. Examples at the host layer:

- Host firewall with default deny, from [[Fail-Safe-Defaults]].
- Service minimisation and patching, reducing [[Attack-Surface]].
- Least privilege and sudo delegation, from [[Principle-of-Least-Privilege]].
- Multi-factor authentication, from [[Authenticity]].
- Full disk encryption, from [[Confidentiality]].
- Secure Boot and signed packages, from [[Integrity]].
- Input validation in applications, from [[Input-Validation]].
- Training, from [[Security-Policies-and-Procedures]].

A verification check for a preventive control confirms that the restriction is actually in place:

```bash
sudo ufw status verbose | head -n 4
# Example output (illustrative)
# Status: active
# Default: deny (incoming), allow (outgoing), disabled (routed)
```

Preventive controls are often the first thing people think of as "security," but they have limits. They cannot stop an attack that uses legitimate credentials, a flaw in the control itself, or a path the control does not cover. This is the reason for [[Defense-in-Depth]].

## Detective controls

Detective controls reveal that something is happening or has happened. They do not by themselves stop harm; their value is in reducing the time between the start of an incident and a response.

Examples:

- Audit logging and log shipping, from [[Accountability]].
- File integrity monitoring, from [[Integrity]].
- Endpoint detection and response alerts, from [[Introduction-to-Endpoint-Security]].
- Intrusion detection signatures and behavioural analytics.
- Failed-login and privilege-use alerts.
- Vulnerability scanning, which detects weaknesses before attackers do; Module 5.
- Physical sensors such as cameras and door contacts.

A simple detective check on Linux:

```bash
journalctl -u ssh --since "1 hour ago" --no-pager | grep -i 'failed\|invalid' | tail -n 5
# Example output (illustrative, abbreviated)
# Nov 23 07:53:02 lab-host sshd[701]: Failed password for invalid user admin from 192.168.56.77
```

`journalctl -u ssh` filters to the SSH service; `--since` limits the time window; `grep -i` searches case-insensitively for failure terms; `tail -n 5` shows the last five matches. This is a manual detective activity. Production systems automate it with alerting.

Note the shared responsibility: a detective control that nobody reviews is just a log. [[Availability]] and [[Accountability]] both depend on monitoring that someone actually watches.

## Corrective controls

Corrective controls act during or after an event to stop it and limit damage. They differ from preventive controls because they respond to something that is already occurring.

Examples:

- Blocking an attacking IP at the firewall.
- Isolating a compromised host from the network.
- Terminating a malicious process.
- Revoking a stolen token or disabling a compromised account.
- Removing malware and persistence mechanisms.
- Applying an emergency patch after exploitation is detected.
- Rotating credentials that may have been exposed.

```powershell
# Windows lab example: stop a suspicious service and block an address.
Stop-Service -Name LabSuspicious -Force
New-NetFirewallRule -DisplayName "Lab block attacker" -Direction Inbound `
  -RemoteAddress 192.168.56.77 -Action Block
```

`Stop-Service -Force` stops the service immediately; `New-NetFirewallRule` creates an inbound block rule for one lab address. The backtick continues the command on the next line in PowerShell. These actions can disrupt legitimate traffic and must be used only in an authorised lab with a documented reason. Record what you changed so it can be reversed.

Corrective action depends on detection. If monitoring is slow or noisy, the most elegant response plan never runs. This is why detective and corrective controls are designed together.

## Recovery controls

Recovery controls restore the system to a working state. They are the last line when prevention, detection, and correction were insufficient.

Examples:

- Restoring files from tested backups.
- Rebuilding a host from a known-good image.
- Failing over to a standby system, from [[Availability]].
- Re-enrolling devices whose credentials were compromised.
- Reissuing certificates and keys, from [[Certificate-Management]].
- Post-incident review and improvement, recorded in [[Security-Lifecycle]].

Recovery is measured by RTO and RPO, defined in [[Availability]]. A backup is a recovery control only if restoration has been tested. A restored host must also be verified as clean before it rejoins the environment, or the incident repeats.

> [!warning]+ Do not rebuild onto a compromised foundation
>
> If firmware or the boot chain was altered, reinstalling the operating system may not help — a point made in [[What-Is-a-Computer-System]]. Recovery must address the lowest compromised layer.

## Mapping categories to a scenario

Return to the fictional incident in [[Introduction-to-System-Security]]: an unpatched web service is exploited, the service account is privileged, backups are reachable, and data is encrypted.

| Phase | Control that was missing | Category it should have been |
|---|---|---|
| Attacker scans for vulnerable service | Patch management and exposure reduction | Preventive |
| Service runs with administrative rights | Least privilege | Preventive |
| Exploit succeeds | Secure coding and patching | Preventive |
| Attacker disables the EDR agent | Tamper protection and privileged separation | Preventive and detective |
| Logs show unusual activity | Alerting and off-host log review | Detective |
| Backups are encrypted | Isolation and immutable copies | Preventive and recovery |
| Files are encrypted | EDR behavioural detection and response | Detective and corrective |
| Service must be restored | Tested offline backups and rebuild procedure | Recovery |

The table shows that real incidents are multi-phase. A single category cannot cover them. It also shows that controls appear more than once: isolation of backups is both preventive (stops the attacker reaching them) and recovery (makes restoration possible).

## Selection and balance

A reasonable design budget allocates effort across all four categories. Over-investing in prevention leaves you blind when a novel attack succeeds. Over-investing in detection without response produces alerts nobody can act on. Over-investing in recovery without prevention makes incidents frequent.

Ask four questions for each important asset:

1. How do we stop the unwanted event?
2. How would we know it happened?
3. What do we do while it is happening?
4. How do we get back to normal?

If any question has no answer, the design has a gap. [[Security-Controls]] covers how to select and document controls; [[Security-Assessment-Fundamentals]] covers how to verify them.

## Measuring the balance

A quick self-check is to list your controls for one important asset and count how many sit in each category. A list with fifteen preventive items, two detective ones, and no recovery control is fragile: it assumes prevention never fails. A list dominated by detection and correction suggests that known weaknesses are being tolerated. There is no ideal ratio, but the distribution reveals where the design is relying on hope.

Another check is timing. For each category, ask how long it takes to work. A preventive control acts continuously. A detective control is only as fast as its collection interval and the time someone takes to review it. Corrective action depends on an operator or an automated playbook being available. Recovery is measured by RTO and RPO, as defined in [[Availability]]. When these times are written down, gaps become obvious — for example, a backup that runs nightly cannot meet a fifteen-minute RPO.

Record the answer for each asset in the control catalogue from [[Security-Controls]]. This makes the timing model part of normal governance rather than a one-time exercise.

## Advanced considerations

These categories map to the NIST Cybersecurity Framework 2.0 functions. Protect corresponds mainly to preventive controls, Detect to detective, Respond to corrective, and Recover to recovery. Govern and Identify support all four. Using the mapping makes it easier to explain a technical control in terms a risk or governance audience understands.

Modern endpoint products combine categories in one platform: they prevent execution, detect behaviour, and trigger automated correction. That integration is convenient but reintroduces a single point of failure — if the agent is disabled, all three functions go away at once. [[Defense-in-Depth]] explains why independent layers still matter.

Automation shortens the gap between detection and correction, but it also raises the cost of false positives. An automated block based on a bad signal can deny service to legitimate users, the availability trade-off discussed in [[Security-Objectives-CIA-Triad]]. Start with alert-only mode, tune, then enable automated response for high-confidence cases.

## Summary

Preventive controls stop events, detective controls reveal them, corrective controls limit or undo them, and recovery controls restore normal operation. Each addresses a different phase and has distinct failure modes. Design for all four, verify each with evidence, and remember that an unmonitored detective control or an untested backup is not a working control.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, February 2024. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, August 2012. Accessed 2026-11-23.
- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://doi.org/10.6028/NIST.SP.800-34r1) — National Institute of Standards and Technology, May 2010. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
