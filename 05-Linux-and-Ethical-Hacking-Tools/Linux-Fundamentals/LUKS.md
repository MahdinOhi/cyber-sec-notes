---
title: LUKS
aliases:
  - Linux Unified Key Setup
  - dm-crypt LUKS
tags:
  - linux
  - security
  - cryptography
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# LUKS

> [!info]+ Key idea
> LUKS, short for Linux Unified Key Setup, is the standard format for encrypted block devices on Linux. It stores the encryption parameters and multiple passphrase slots in a header, then uses the device-mapper `dm-crypt` target to transparently encrypt and decrypt data. Inspect any encrypted device with `cryptsetup luksDump` before changing it.

## Fundamentals: protecting data at rest

Disk encryption protects data when a device is lost, stolen, or decommissioned without secure erasure. It does not protect a running system: once the volume is unlocked and mounted, any process with sufficient privileges can read the plaintext.

LUKS was created to standardise Linux disk encryption. Earlier tools had incompatible formats and limited key management. LUKS defines an on-disk header that records the cipher, key size, key derivation parameters, and up to eight independent key slots. Each slot can hold a different passphrase or key, which supports multiple users and revocation without re-encrypting the whole disk.

LUKS1 was the original format. LUKS2, introduced with cryptsetup 2.0 and now the default, adds a flexible header, Argon2 key derivation, metadata redundancy, and better recovery tools. Ubuntu 24.04 and Fedora 40 create LUKS2 volumes by default.

> [!important]+ Encryption protects lost devices, not running services
> A compromised service on an unlocked host can read decrypted files. Combine LUKS with [[Secure-Boot-Linux]], strong authentication, [[Audit-Framework]], and good filesystem permissions.

## Technical internals: headers, slots, and dm-crypt

### The LUKS header

The header sits at the beginning of the encrypted device. It contains:

- A magic identifier `LUKS` for version 1 or `LUKS\xba\xbe` for version 2.
- Version and cipher metadata, such as `aes-xts-plain64` with a 512-bit key.
- The UUID of the LUKS device.
- Key derivation function parameters, such as PBKDF2 or Argon2id with a memory and iteration cost.
- Key slots, each containing an encrypted copy of the master key.
- The master key checksum and digest used to verify a correct passphrase.

The master key is random and never changes for the lifetime of the volume. Passphrases unlock a copy of this master key, not the data directly. This design allows adding or removing passphrases without re-encrypting the disk.

Inspect a device:

```bash
sudo cryptsetup luksDump /dev/sdb1
```

Expected output includes version, cipher name, cipher mode, hash specification, PBKDF parameters, and a list of key slots with states such as `ENABLED` or `DISABLED`. No output or a device-type error means the device is not a LUKS volume.

### Key derivation

A passphrase is not used directly as an encryption key. A key derivation function, abbreviated KDF, stretches it into a strong key. LUKS1 commonly uses PBKDF2; LUKS2 can use Argon2id, which is deliberately memory-hard to resist GPU and hardware attacks.

Benchmark parameters on the target hardware:

```bash
sudo cryptsetup benchmark
```

This measures throughput for several ciphers and KDF settings. Use the results to choose a reasonable iteration or memory cost: high enough to slow attacks, low enough that boot remains practical.

### dm-crypt operation

When a passphrase unlocks a slot, cryptsetup creates a device-mapper device, for example `/dev/mapper/labvol`. Reads and writes to that device are transparently decrypted and encrypted by the kernel `dm-crypt` target.

The data path is:

```mermaid
flowchart TD
    A["Application writes plaintext"] --> B["Filesystem on /dev/mapper/labvol"]
    B --> C["Device mapper dm-crypt target"]
    C --> D["Encryption with master key"]
    D --> E["Ciphertext written to physical device"]
    F["Physical device read"] --> G["Decryption with master key"]
    G --> H["Plaintext returned to filesystem"]
```

The diagram shows why encryption is transparent after unlock. The filesystem sees a normal block device. Nothing about the encryption appears in file contents, which is convenient but also why a running infected system can read everything.

### Key slots and revocation

LUKS2 supports up to 32 key slots, though common configurations use fewer. Adding a slot creates a new passphrase that unlocks the same master key. Removing a slot destroys one copy of the master key and cannot be undone without a header backup.

## Security analysis: risks and failure modes

The main risks are lost passphrases, damaged headers, weak key derivation parameters, and exposure of the master key while the system runs.

Scenario one: header corruption. The LUKS header is not redundant in LUKS1 and only partially redundant in LUKS2. If it is overwritten, the master key cannot be recovered even with the correct passphrase. Detection uses `cryptsetup luksDump` and header checksums. Remediation restores from a header backup created with `cryptsetup luksHeaderBackup`.

Scenario two: weak passphrase. A short passphrase is vulnerable to offline guessing once an attacker has the header. Detection uses a passphrase policy review. Remediation adds a strong passphrase and removes the weak slot with `cryptsetup luksRemoveKey`.

Scenario three: low KDF cost. An old volume may have weak PBKDF2 parameters. Detection uses `cryptsetup luksDump` and inspecting iteration counts. Remediation migrates to LUKS2 or re-keys with updated parameters.

Scenario four: unlocked volume on a compromised host. Detection uses `lsblk` and `dmsetup ls`. Remediation requires incident response, because encryption cannot protect data from a process on the running host.

Scenario five: key material left in an initramfs or key file with weak permissions. Detection uses `find / -name '*.key'` in a lab and reviewing `/etc/crypttab`. Remediation uses root-only permissions, an external key device, or TPM-backed unlock with `systemd-cryptenroll`.

> [!warning]+ Authorized practice only
> Perform LUKS exercises on disposable loop devices or VMs you own. Never experiment on a production disk. Store header backups and recovery keys securely, and use only synthetic data in labs.

### Detection engineering

Audit LUKS management commands:

```bash
sudo auditctl -w /usr/sbin/cryptsetup -p x -k luks_change
sudo auditctl -w /etc/crypttab -p wa -k luks_change
sudo ausearch -k luks_change -i
```

Unexpected use of `cryptsetup` can indicate tampering or credential access.

## Practical: create and manage a lab LUKS volume

Commands assume Ubuntu 24.04 with `cryptsetup` installed. Fedora uses the same commands with `luksFormat` defaults set by its installer.

### Create a loop-file backed volume

```bash
sudo apt-get install -y cryptsetup
truncate -s 256M /tmp/lab-luks.img
sudo cryptsetup luksFormat /tmp/lab-luks.img
```

`truncate` creates a sparse 256 MiB file. `luksFormat` initialises the LUKS header and prompts for a passphrase. Use a dummy lab passphrase, never a real one. Confirm by typing `YES` when asked.

Expected output is minimal. Verify the header:

```bash
sudo cryptsetup luksDump /tmp/lab-luks.img | head -n 30
```

### Open, format, mount, and use the volume

```bash
sudo cryptsetup open /tmp/lab-luks.img labvol
sudo mkfs.ext4 /dev/mapper/labvol
sudo mkdir -p /mnt/labluks
sudo mount /dev/mapper/labvol /mnt/labluks
echo 'lab data' | sudo tee /mnt/labluks/note.txt
df -h /mnt/labluks
```

Purpose: unlock the container, create an ext4 filesystem on the mapped device, mount it, and write test data. The mapped device appears under `/dev/mapper/`.

Close it:

```bash
sudo umount /mnt/labluks
sudo cryptsetup close labvol
```

After closing, reading the raw image with `strings /tmp/lab-luks.img | grep 'lab data'` should not reveal the plaintext.

### Manage key slots

```bash
sudo cryptsetup luksAddKey /tmp/lab-luks.img
sudo cryptsetup luksDump /tmp/lab-luks.img | grep -A1 'Keyslots'
sudo cryptsetup luksRemoveKey /tmp/lab-luks.img
```

`luksAddKey` prompts for an existing passphrase and then a new one. `luksRemoveKey` prompts for the passphrase to remove. Removing the last slot makes the data permanently inaccessible, so keep at least one valid slot.

### Back up the header

```bash
sudo cryptsetup luksHeaderBackup /tmp/lab-luks.img \
  --header-backup-file /root/lab-luks-header.bak
ls -l /root/lab-luks-header.bak
```

Purpose: save the header so a future overwrite can be repaired. Store the backup on separate, physically secured media, not on the encrypted volume itself. Restore with `luksHeaderRestore` only after confirming the backup is correct.

### Check status and mapped devices

```bash
sudo cryptsetup status labvol
sudo dmsetup ls
lsblk -f
```

Purpose: inspect the active mapping and its cipher parameters. Common error: `Device labvol does not exist` means the volume is closed or was opened under a different name.

### Automated unlock with crypttab

For a permanent secondary disk, `/etc/crypttab` describes the mapping:

```text
labcrypt UUID=1234-5678 none luks,discard
```

Apply with:

```bash
sudo update-initramfs -u
```

on Debian-family systems, or `sudo dracut -f` on Fedora. Rebuild the initramfs only for root-volume changes; adding an entry for a non-root disk may not require it.

> [!tip]+ Disable discard unless you accept the leak
> The `discard` option passes TRIM to the encrypted device, which can reveal which blocks are unused. Enable it only when the confidentiality trade-off is understood.

## Advanced: TPM and performance

`systemd-cryptenroll` can bind a LUKS slot to TPM PCR values so the volume unlocks automatically when the measured boot state matches:

```bash
systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 /dev/sdb1
```

Purpose: enrol a TPM-backed key using PCR 0 for firmware and PCR 7 for Secure Boot state. Combine with [[Secure-Boot-Linux]] so that a tampered boot chain prevents automatic unlock. Keep a recovery passphrase in a separate slot.

Performance overhead comes from encryption and decryption on every I/O. Modern CPUs with AES-NI make this small, often a few percent. Check support with:

```bash
grep -m1 -o aes /proc/cpuinfo
cryptsetup benchmark
```

On systems without hardware acceleration, choose a cipher with acceptable throughput or accept the cost.

## Summary

LUKS provides standard encrypted block devices on Linux through a header containing cipher metadata and multiple key slots, with encryption performed by the kernel dm-crypt target. Use `cryptsetup luksDump` to inspect, `luksFormat` to create, `open` and `close` to manage mappings, and `luksAddKey` and `luksRemoveKey` for key management. LUKS2 with Argon2id is the modern default. Back up the header, use strong passphrases, keep at least one recovery slot, and combine with Secure Boot and TPM measurement where automatic unlock is needed. Remember that encryption protects offline data, not a running host.

## Worked example: key slot lifecycle and recovery

This example walks through a complete key-slot lifecycle on the lab image created earlier. Each command changes only the loop file.

Open the volume and confirm the initial state:

```bash
sudo cryptsetup open /tmp/lab-luks.img labvol
sudo cryptsetup luksDump /tmp/lab-luks.img | grep -A4 Keyslots
sudo cryptsetup status labvol
```

Add a second passphrase, then verify the slot count:

```bash
sudo cryptsetup luksAddKey /tmp/lab-luks.img
sudo cryptsetup luksDump /tmp/lab-luks.img | grep -A6 Keyslots
```

Purpose: prove that a second independent credential unlocks the same master key without re-encrypting data. Test it by closing and reopening with the new passphrase:

```bash
sudo cryptsetup close labvol
sudo cryptsetup open /tmp/lab-luks.img labvol
```

### Recovering a removed passphrase from a header backup

Take a backup before removing a slot:

```bash
sudo cryptsetup luksHeaderBackup /tmp/lab-luks.img \
  --header-backup-file /root/lab-header-before.bak
sudo cryptsetup luksRemoveKey /tmp/lab-luks.img
```

If the removed passphrase is needed later, the older header can be restored because it still contains that slot:

```bash
sudo cryptsetup close labvol
sudo cryptsetup luksHeaderRestore /tmp/lab-luks.img \
  --header-backup-file /root/lab-header-before.bak
sudo cryptsetup open /tmp/lab-luks.img labvol
```

This works because the master key and the encrypted slot data are preserved in the backup. It does not work if the backup was taken after the slot was removed, and it cannot help if every passphrase is lost without any backup. Store header backups separately from the encrypted device and protect them as secrets.

## Troubleshooting common LUKS problems

A wrong passphrase produces `No key available with this passphrase`. Check the keyboard layout and confirm the correct slot with `luksDump`. Repeated failures may indicate a damaged header.

The error `Device or resource busy` when closing a mapping means a process still has the device open. Find it with:

```bash
sudo lsof /dev/mapper/labvol
sudo fuser -v /mnt/labluks
```

Unmount and stop the process before closing. Forcibly removing a mounted mapping can corrupt the filesystem.

A root volume that fails to unlock at boot usually has a mismatched initramfs. Rebuild it after changing `/etc/crypttab` or key files. On Debian-family systems use `sudo update-initramfs -u`; on Fedora use `sudo dracut -f`. Keep one working initramfs entry until the new one is proven.

The `benchmark` output may show much lower throughput than expected on a VM without AES-NI. This is an environment limitation, not a configuration error.

> [!warning]+ Do not overwrite the header
> Tools such as `dd`, bootloader installers, and disk partition editors can overwrite the first megabytes of a LUKS device. Always record the partition boundaries before resizing and keep a verified header backup.

## Comparison of key management options

| Method | Convenience | Security consideration |
|---|---|---|
| Passphrase in a key slot | High | Depends entirely on passphrase strength |
| Key file with root-only permissions | High | Stolen file grants access immediately |
| TPM-bound slot | Very high | Depends on measured boot integrity |
| Remote unlocking via network | Medium | Adds network attack surface |
| Detached header | Medium | Header loss means data loss |

A strong design uses at least one high-entropy passphrase stored securely, a TPM-bound slot for convenience where hardware supports it, and an offline header backup. Avoid storing a key file on the same encrypted volume it unlocks.

## Common mistakes checklist

- Removing the last key slot without a backup. This destroys access permanently even though the ciphertext remains intact.
- Storing a header backup on the encrypted volume it protects. A disk failure loses both.
- Enabling `discard` without accepting that TRIM reveals unused-block patterns.
- Assuming a passphrase in a key file is strong because the file is long. A random 256-bit key file is strong; a text file containing a short word is not.
- Rebuilding the initramfs without keeping a known-good entry, which can leave a root volume unbootable.
- Forgetting that an unlocked volume offers no protection against a process on the running host.

A compact health check for a lab volume:

```bash
sudo cryptsetup luksDump /tmp/lab-luks.img | grep -E 'Version|Keyslots|PBKDF'
sudo cryptsetup status labvol 2>/dev/null
ls -l /root/lab-luks-header.bak
```

Purpose: confirm the format version, count enabled slots, identify the KDF, verify whether the mapping is active, and confirm a header backup exists. Record all four facts in the assessment.

### Relationship to other controls

LUKS protects data when the system is off. [[Secure-Boot-Linux]] protects the code that asks for the passphrase. [[Audit-Framework]] records who unlocked a volume and when, if appropriate rules are installed. Together they address offline theft, boot tampering, and accountability, but none of them protects plaintext from an already compromised running system.

## Final assessment notes

Document the LUKS version, the enabled key slots, the KDF parameters, and whether a verified header backup exists. A volume with one weak passphrase and no backup is a fragile configuration even though the cipher is strong. The strength of the encryption is rarely the weakest link; key management and recovery planning usually are.

State clearly that encryption protects offline data only. If an assessment finds disk encryption enabled on a host with a compromised service, that service can still read plaintext from the mounted filesystem. The correct mitigation is incident response and access control, not a different cipher.

## References

- [LUKS2 specification](https://gitlab.com/cryptsetup/LUKS2-docs) — cryptsetup project, current. Accessed 2026-11-25.
- [cryptsetup man page](https://man7.org/linux/man-pages/man8/cryptsetup.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [cryptsetup FAQ](https://gitlab.com/cryptsetup/cryptsetup/wikis/FrequentlyAskedQuestions) — cryptsetup project, current. Accessed 2026-11-25.
- [dm-crypt documentation](https://docs.kernel.org/admin-guide/device-mapper/dm-crypt.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Ubuntu full disk encryption documentation](https://documentation.ubuntu.com/server/how-to/security/full-disk-encryption/) — Canonical, current. Accessed 2026-11-25.
- [Fedora encryption documentation](https://docs.fedoraproject.org/en-US/fedora/latest/system-administrators-guide/install-system-administration/) — Fedora Project, current. Accessed 2026-11-25.
- [systemd-cryptenroll man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html) — systemd project, current. Accessed 2026-11-25.
- [NIST SP 800-111 Storage Encryption Technologies](https://csrc.nist.gov/pubs/sp/800/111/final) — NIST, 2007. Accessed 2026-11-25.
