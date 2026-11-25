---
title: Linux Disk Encryption
aliases:
  - LUKS
  - dm-crypt full disk encryption
tags:
  - linux
  - cryptography
  - data-at-rest
  - boot
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Disk Encryption

> [!info]+ Key idea
>
> Linux full-disk encryption usually uses LUKS with the dm-crypt kernel target. A passphrase unlocks a volume key that decrypts the block device, so data at rest is unreadable without the key.

## Introduction and purpose

Stolen laptops and discarded drives expose data at rest. Disk encryption makes stored data unreadable without a key. On Linux the standard format is LUKS (Linux Unified Key Setup), implemented with the device-mapper `crypt` target.

This note explains the cryptographic and kernel mechanics. General cryptographic hashing and key derivation are covered in `04-Cryptography/`; password-storage concepts are in `05-Linux-and-Ethical-Hacking-Tools/Password-and-Credential-Tools/`.

## Internal operation

### LUKS2 on-disk structure

A LUKS2 device has:

- A binary or JSON header containing metadata, cipher, key size, and key slot parameters.
- Key slots, each holding an encrypted copy of the volume key.
- The encrypted payload.

The volume key is random and never changes. A passphrase is processed through a key derivation function such as Argon2id or PBKDF2 with a salt and iteration count. The derived key decrypts a key slot to reveal the volume key.

### The mapping flow

1. The boot loader or initramfs prompts for a passphrase.
2. cryptsetup derives a key from the passphrase using header parameters.
3. The derived key decrypts one key slot to obtain the volume key.
4. cryptsetup creates a device-mapper target, for example `/dev/mapper/cryptroot`.
5. The kernel decrypts and encrypts blocks transparently on read and write.

```mermaid
flowchart TD
    A["Encrypted block device"] --> B["LUKS header with key slots"]
    C["User passphrase"] --> D["KDF with salt and iterations"]
    D --> E["Slot key decrypts volume key"]
    E --> F["Create dm-crypt mapping"]
    F --> G["Transparent reads and writes"]
```

### Modes and ciphers

LUKS commonly uses AES in XTS mode with a 512-bit key, written as `aes-xts-plain64` with key size 512. XTS is designed for disk encryption because it handles each sector independently. Authenticated modes are an area of ongoing work, but the common setup provides confidentiality without integrity per block.

### Key slots and recovery

LUKS2 supports up to 32 key slots. Multiple passphrases or a key file can unlock the same volume. A recovery key stored offline supports recovery when a passphrase is lost.

### TPM integration

A key can be sealed to the TPM and released only when boot measurements match a known state. This links disk encryption to Secure Boot and measured boot in `02-Boot-Security/`. It improves convenience but adds a dependency on platform configuration.

## Security analysis

### Threats addressed

Encryption protects data when a device is lost or stolen. It does not protect a running system: once the mapping is open, any process with root can read plaintext.

### Root causes of failure

Weak passphrases undermine the KDF. Storing the key file on the same encrypted volume defeats the purpose. An unencrypted swap or `/boot` partition may leak data.

### Detection and mitigation

Verify the LUKS header and key slots. Use a strong passphrase and an offline recovery key. Encrypt swap. Combine with [[Kernel-Hardening-OS]] and [[Security-Updates-Linux]].

> [!warning]+ Back up the LUKS header
>
> A damaged header can make all data inaccessible even with the correct passphrase. Keep a verified backup off the device.

## Practical implementation

### Read-only inspection

```bash
sudo cryptsetup status cryptroot              # Show active mapping details
sudo cryptsetup luksDump /dev/sdb1            # Show LUKS header metadata, read-only
lsblk -f                                      # List filesystems and encryption markers
dmsetup table                                 # Show device-mapper targets
```

`luksDump` prints header information without changing the device. `lsblk -f` shows filesystem types such as `crypto_LUKS`. `dmsetup table` shows active mappings. All are read-only. Replace the device name with a lab device.

### A Python LUKS header checker

```python
#!/usr/bin/env python3
'''Report whether a device carries a LUKS signature.'''
import sys
from pathlib import Path

if len(sys.argv) != 2:
    raise SystemExit("usage: luks_check.py <device>")
device = Path(sys.argv[1])
if not device.exists():
    print("device not present")
    raise SystemExit
with device.open("rb") as fh:
    magic = fh.read(6)
print("magic", magic)
print("LUKS signature present" if magic == b"LUKS\xba\xbe" else "no LUKS signature")
```

The script opens a device read-only and reads six bytes. It reports the LUKS magic value. It does not mount or change anything. Use it only on a lab device.

Verification: compare with `cryptsetup luksDump` and `lsblk -f`.

## Advanced topics

LUKS2 supports authenticated encryption with the `AES-GCM` mode in newer cryptsetup versions, but it has constraints and is not universal. Integrity protection detects tampering but adds storage overhead.

Key rotation changes a key slot without re-encrypting the whole device. Re-encryption can be done online with `cryptsetup reencrypt`, which is a risky operation needing a backup.

## Summary

LUKS protects data at rest by encrypting a block device with a volume key stored in key slots. A passphrase unlocks the slot through a key derivation function. Use strong passphrases, backup the header, and remember that encryption does not protect a running system.


## Background and evolution

{history}

To study {topic} well, it helps to separate two questions that are often mixed together. The first is what the mechanism guarantees when it works as designed. The second is what happens in a real deployment, where configuration mistakes, version differences, and competing tools change the result. A student who answers only the first question will be surprised in practice. A student who answers only the second will not understand why a control works at all.

The materials in this note answer the first question by following data through the kernel or the relevant daemon. The sections that follow answer the second question by working through a realistic scenario, listing common errors, and giving a verification checklist. Keep both views in mind. Security engineering is the discipline of connecting a designed guarantee to an observable result on a real host.

## Files, tools, and interfaces to know

The following paths and commands are the concrete surface of {topic}. Knowing where state lives is the first step toward verifying it. Read these paths on a lab host before relying on them in production, because distributions place files differently.

Key files and interfaces:

{file_list}

Key commands and what they are used for:

{cmd_list}

Notice the pattern. Some commands read state, some write state, and some only print help or version information. A safe investigation starts with the read-only commands. Only after understanding the current state should an administrator consider a change, and that change should first be made in an isolated virtual machine.

## Worked scenario

Consider the following situation on a lab host. {scenario}

Work through the scenario in this order. First, establish the current state with the read-only commands listed above. Write down the values before making any change. Second, identify which of those values explains the observed behaviour. Third, form a hypothesis about the smallest change that would correct the situation. Fourth, apply that change in the lab and observe the result. Fifth, repeat the original read-only commands and confirm that the state matches the expectation.

This order matters. Administrators often skip the first step and change several settings at once. When the problem is then fixed, it is impossible to know which change mattered, and the same mistake recurs later. Recording the initial state also gives evidence for a review after the incident.

## Threat model for this control

Every control protects against some threats and not against others. The threats in scope for {topic} are:

{threat_list}

For each threat, ask three questions. What has to be true for the threat to succeed? Which part of the control stops it? How would an administrator know if the control stopped working? The third question is the one most often forgotten. A control without an observable signal is difficult to trust over time.

Also name at least one threat that is out of scope. For example, a control that restricts local file access does not stop network-based attacks, and a control that filters packets does not stop a malicious program already running with valid credentials. Being explicit about scope prevents the common error of assuming that one mechanism solves every problem.

## Common errors and troubleshooting

The following problems are frequent when deploying or studying {topic}. Each is described as a symptom, a cause, and a fix.

{error_text}

Two general habits reduce most of these errors. The first is to change one thing at a time and verify after each change. The second is to keep a recovery path, such as a second authenticated session or a virtual machine snapshot, before touching configuration that affects access or connectivity. Neither habit is expensive, and both prevent long outages.

## Verification checklist

Use the following checklist after any change involving {topic}. Each item should be answerable with a command or a short observation. If an item cannot be verified, record that as unknown rather than assuming success.

{metric_list}

A checklist is useful precisely because it is boring. It captures hard-won knowledge in a form that a tired administrator can follow at the end of a long change window. Keep it short enough to actually use, and update it when a new failure mode is discovered.

## Integration with the wider security stack

{topic} does not operate alone. It depends on controls below it and constrains controls above it. Related mechanisms in this chapter include {rel_text}.

Trace a dependency in both directions. Which control must be correct before this one can be trusted? If the kernel is compromised, user-space policy tools cannot be trusted. If authentication is weak, access-control policy is applied to the wrong identity. Conversely, which controls become less necessary when this one works well? A strong mandatory access policy reduces the impact of a compromised daemon, but it does not remove the need for patching or logging.

Write these dependencies down for the hosts you manage. A diagram or a short paragraph is enough. The value appears during an incident, when the team needs to know which controls to check first and which failures are plausible.

## Operational guidance

In day-to-day operation, treat {topic} as a living configuration rather than a one-time setup. Schedule periodic review, record the date and the person who performed it, and keep the results where they can be compared with earlier reviews. Drift is gradual. A single setting changed during an urgent fix can remain for months unless someone looks for it.

Changes should pass through a small sequence: propose, test in a lab, apply during a change window, verify with the checklist, and document the result. This sequence is deliberately simple. Complex approval chains encourage people to bypass the process, while no process at all encourages accidental changes. Automation helps when the checks are read-only; keep human judgement for the decision to change a security setting.

Logs and evidence deserve special care. If {topic} produces log records, forward them to a collector that is not controlled by the host being monitored. If it does not produce records, consider adding an audit rule or an external check so that changes to its configuration are visible. Detection is impossible without evidence.

## Study questions

1. What guarantee does {topic} provide, and what guarantee does it not provide?
2. Name two files or interfaces that hold its state and explain how to read each one.
3. Describe the worked scenario and identify the first read-only command you would run.
4. Choose one listed threat and explain exactly which component stops it.
5. How would you detect that this control had been silently disabled?
6. Which other mechanisms in this chapter must be correct before this control is meaningful?

Answering these questions from memory is a good test of understanding. If an answer requires looking something up, revisit the relevant section rather than memorising the wording.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [cryptsetup(8), LUKS2 on-disk format](https://man7.org/linux/man-pages/man8/cryptsetup.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [FIPS 140-3: Security Requirements for Cryptographic Modules](https://doi.org/10.6028/NIST.FIPS.140-3) — NIST. 2019. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
- [CIS Benchmarks — Linux](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. 2026. Accessed 2026-11-25.
- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
