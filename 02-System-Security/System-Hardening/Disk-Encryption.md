---
title: Disk Encryption
aliases:
  - Full Disk Encryption
  - LUKS and dm-crypt
  - BitLocker Fundamentals
tags:
  - system-security
  - hardening
  - encryption
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Disk Encryption

> [!info]+ Key idea
>
> Disk encryption makes stored data unreadable without the correct key, protecting it when a device is lost or stolen or when an attacker removes the disk. On Linux, LUKS provides key management on top of the dm-crypt kernel subsystem and is managed with `cryptsetup`; on Windows the equivalent is BitLocker. The keys and recovery material are as important as the encryption itself.

## What disk encryption protects and what it does not

Disk encryption, often called full disk encryption (FDE), transforms data on a storage device into ciphertext (scrambled data that cannot be read without a key). When the machine boots and the correct passphrase or key is supplied, the operating system sees a normal decrypted device and works as usual.

It protects against:

- Theft or loss of a laptop or disk, where the attacker has physical possession but no key.
- Removal of a disk from a server for offline inspection.
- Improper disposal of storage media, provided keys are destroyed.
- Access to data by someone who can boot a different operating system on the machine.

It does not protect against:

- An attacker who compromises the running system and reads files through the unlocked volume.
- Malware running as the legitimate user.
- A user who is coerced or tricked into revealing the passphrase.
- Advanced physical attacks such as capturing memory contents shortly after unlock, known as a cold-boot attack.
- Network exfiltration of data after it has been decrypted.

This distinction matters: disk encryption is a strong control for data at rest and a weak control against a live compromise. It complements the other controls in this module rather than replacing them.

> [!warning]+ Encryption operations can destroy data
>
> `cryptsetup luksFormat` overwrites the header and makes existing data unrecoverable unless you have a valid header backup and key. Losing a recovery key or a LUKS header can mean permanent data loss. Practise on a file-backed loop device in a lab, keep independent backups of important data, and store recovery material away from the encrypted host.

## How LUKS and dm-crypt work

Two layers are worth separating:

- dm-crypt is a device-mapper target in the Linux kernel. It presents a virtual block device; any data written to it is encrypted before reaching the physical disk, and data read from disk is decrypted on the way back. This is transparent to filesystems and applications.
- LUKS (Linux Unified Key Setup) is an on-disk format that standardises how keys are stored and managed. It stores a header at the start of the device containing the cipher settings, a master key encrypted by one or more user passphrases or key files, and metadata such as the UUID.

The practical benefit of LUKS over raw dm-crypt is multiple key slots and portability. A device can be unlocked by any enrolled passphrase, and a passphrase can be changed without re-encrypting the whole disk, because only the encrypted copy of the master key changes.

LUKS1 and LUKS2 are two versions of the format. LUKS2 adds features such as a more robust header with redundancy, an extensible metadata area, and modern key-derivation functions. The default used by `cryptsetup` depends on the version installed, so check `cryptsetup --version` and `cryptsetup luksDump` rather than assuming.

## Safe lab preparation with a loop device

The safest way to learn is to encrypt a file backed by a loop device rather than a real disk. The following creates a 64 MiB lab image on a network isolated VM:

```bash
# Purpose: create a lab-sized file and attach it as a loop block device.
# Privileges: root or sudo. WARNING: choose a path that is not a real disk.
sudo truncate -s 64M /var/tmp/lab-encrypted.img
sudo losetup -fP --show /var/tmp/lab-encrypted.img
# Example output (illustrative): /dev/loop0
```

`truncate` creates a sparse file of the requested size; `losetup -fP` finds a free loop device and attaches the file with partition scanning. Use the returned device name in the following commands.

## LUKS commands with `cryptsetup`

### Inspecting capabilities and a device

```bash
# Purpose: check the installed version and benchmark available ciphers.
cryptsetup --version
sudo cryptsetup benchmark

# Purpose: inspect a device for an existing LUKS header.
sudo cryptsetup isLuks /dev/loop0 && echo 'LUKS device'
sudo cryptsetup luksDump /dev/loop0
```

`cryptsetup benchmark` measures encryption and key-derivation throughput, which helps choose settings on low-power devices. `luksDump` shows the LUKS version, cipher, key slots, and key-derivation parameters. Possible errors: `Device /dev/loop0 is not a valid LUKS device` means the device has no header. Verification: the dump lists the expected version and slot information.

### `cryptsetup luksFormat` — initialising encryption

```bash
# WARNING: DESTRUCTIVE. This overwrites the device's header and data.
# Purpose: create a LUKS header and encrypt a device with a passphrase.
# Syntax: sudo cryptsetup luksFormat [options] <device>
sudo cryptsetup luksFormat /dev/loop0
# Prompt: Are you sure? (Type 'yes'): yes
# Prompt: Enter passphrase: (lab uses P@ssw0rd-Lab-Only)
```

Options commonly used:

- `--type luks2` or `--type luks1` selects the format version.
- `--cipher` and `--key-size` choose the cryptographic algorithm; the default is appropriate for most systems.
- `--pbkdf` and `--iter-time` tune the password-based key derivation, which makes guessing expensive.
- `--key-file` uses a file as a credential instead of an interactive passphrase, which is useful for automation but must be stored with strict permissions.

Security implication: a short passphrase undermines the whole design because an attacker can guess it offline against the header. Use a long, unique passphrase and keep it out of command-line arguments, which other users can see in `ps`.

Possible errors: "Device is busy" means a filesystem or mapping is still using it; check with `lsblk` and unmount. Verification: `cryptsetup isLuks` should succeed and `luksDump` should show one active key slot.

### `cryptsetup luksOpen` — unlocking

```bash
# Purpose: unlock a LUKS device and create a mapped device under /dev/mapper.
# Syntax: sudo cryptsetup luksOpen <device> <name>
sudo cryptsetup luksOpen /dev/loop0 labvol
# Prompt: Enter passphrase for /dev/loop0:

# Verify the mapping:
sudo cryptsetup status labvol
ls -l /dev/mapper/labvol
```

Illustrative `status` output:

```text
# Example output on Ubuntu 24.04 (illustrative)
/dev/mapper/labvol is active and is in use.
  type:    LUKS2
  cipher:  aes-xts-plain64
  keysize: 512 bits
  device:  /dev/loop0
  offset:  16384 sectors
  size:    114688 sectors
  mode:    read/write
```

After unlocking, create a filesystem on the mapped device and mount it:

```bash
sudo mkfs.ext4 /dev/mapper/labvol
sudo mkdir -p /mnt/labvol
sudo mount /dev/mapper/labvol /mnt/labvol
df -h /mnt/labvol
```

Possible errors: "No key available with this passphrase" means the passphrase is wrong or the header was changed; "Device already exists" means a mapping with that name is active, check `cryptsetup status <name>`. Verification: writing a test file and reading it back proves the mapping works.

### Closing and removing a mapping

```bash
# Purpose: unmount and close the encrypted mapping.
sudo umount /mnt/labvol
sudo cryptsetup luksClose labvol
sudo cryptsetup status labvol    # should report that the device is inactive
```

### Managing key slots and recovery keys

LUKS supports several passphrases or key files, each in a separate slot. This is how recovery keys work: an administrative recovery passphrase is stored securely away from the host, so data can be recovered if a user forgets their passphrase or leaves.

```bash
# Add a second passphrase (a recovery key) to a free slot:
sudo cryptsetup luksAddKey /dev/loop0

# Show slot usage:
sudo cryptsetup luksDump /dev/loop0 | grep -A12 'Keyslots'

# Remove a specific slot after confirming which one it is:
sudo cryptsetup luksKillSlot /dev/loop0 2
```

> [!important]+ Treat the recovery key as a production secret
>
> Store it in an encrypted password manager or a sealed physical process, not in the same room as the laptop and not in a plaintext file on the encrypted volume. Test it before you need it. A recovery key that has never been tested is an assumption, not a control.

### Backing up the LUKS header

The header contains the encrypted master key. If it is damaged, the data can become unrecoverable even with the correct passphrase. A header backup is therefore a critical part of encryption operations.

```bash
# Purpose: back up and restore the LUKS header.
# Privileges: root. Store the backup on separate, protected media.
sudo cryptsetup luksHeaderBackup /dev/loop0 \
    --header-backup-file /var/tmp/lab-luks-header-backup.img

# Verify the backup file exists and has a sensible size:
ls -lh /var/tmp/lab-luks-header-backup.img

# Restore only if the header is damaged; this is a recovery action:
# sudo cryptsetup luksHeaderRestore /dev/loop0 \
#     --header-backup-file /var/tmp/lab-luks-header-backup.img
```

Possible errors: "Failed to open file for writing" means the destination path is not writable. Security implication: the backup contains key material and must be protected like the passphrase. Verification: on a lab device, deliberately test a restore procedure before relying on it in production.

## Unlocking at boot and remote unlocking

For a full disk, the encrypted volume must be unlocked early in boot so the root filesystem can be mounted. Linux does this with an initramfs that prompts for the passphrase, guided by an entry in `/etc/crypttab`. The file-level details belong to Module 3's [[Operating-System-Configuration]]; the hardening decisions here are:

- Use a passphrase that can be typed at the console, or a key file stored on separate protected media.
- Keep an emergency shell or out-of-band access available, because a boot-time unlock failure cannot be fixed from within the locked system.
- For headless servers, consider network-bound unlocking with Tang and Clevis or a dropbear-based unlock service, so a reboot does not require a physical visit.
- Ensure the encryption key is not stored on the same unencrypted boot partition in a way that defeats the purpose; full-disk schemes with an encrypted boot partition handle this differently from an unencrypted `/boot`.

## Windows: BitLocker fundamentals

BitLocker is Microsoft's full volume encryption feature, available on Professional and Enterprise editions of Windows. It commonly stores its key in a TPM (Trusted Platform Module), so the volume unlocks automatically when the measured boot state is trusted; see [[Secure-Boot-Fundamentals]]. A PIN can be added for stronger protection, and a recovery key is generated for emergencies.

```powershell
# Purpose: inspect BitLocker status on Windows volumes.
# Syntax: Get-BitLockerVolume [-MountPoint <drive>]
# Privileges: administrator.
Get-BitLockerVolume | Select-Object MountPoint, ProtectionStatus, EncryptionPercentage, KeyProtector

# Command-line equivalent:
manage-bde -status C:
```

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
MountPoint       : C:
ProtectionStatus : On
EncryptionPercentage : 100
KeyProtector     : {Tpm, RecoveryPassword}
```

Enabling BitLocker is a significant change that requires a recovery key and sufficient free space or a supported device:

```powershell
# WARNING: back up the recovery key before enabling. Run elevated.
Enable-BitLocker -MountPoint 'C:' -EncryptionMethod XtsAes256 `
    -UsedSpaceOnly -TpmProtector
```

`-UsedSpaceOnly` encrypts only used space, which is faster but leaves deleted data on unused blocks unencrypted; full encryption is preferable when repurposing hardware. `-TpmAndPinProtector` adds a pre-boot PIN. Recovery key backup can be directed to Active Directory, Entra ID, a file, or printed, and should be verified.

Possible errors: "BitLocker cannot be enabled because the TPM is not ready" means initialise the TPM and confirm UEFI Secure Boot; "Access is denied" means PowerShell is not elevated. Verification: `Get-BitLockerVolume` shows protection on and 100% encryption.

> [!note+] Relationship to Module 6
>
> This note is the primary concept reference for disk encryption in the series. Module 6's `Endpoint-Disk-Encryption.md` covers endpoint deployment at scale, policy, key escrow, recovery workflows, and reporting. It links back here for LUKS concepts and does not repeat them.

## Security analysis and trade-offs

Threat model: an attacker with physical access but no key wants the data. Encryption forces them to attack the key, the implementation, or the running system, all harder than reading a disk. Attackers target weak passphrases, exposed key files, unencrypted swap or hibernation files, and boot paths that can be modified to capture the passphrase. Secure Boot and measured boot reduce the last risk.

Trade-offs:

- Performance overhead exists but is small on modern CPUs with hardware AES support; measure with `cryptsetup benchmark` on constrained hardware.
- Key management is the real cost. Lost keys mean lost data, and stored keys must be protected and rotated.
- Recovery complexity increases. Helpdesk procedures, escrow, and testing are necessary.
- Virtual machines add questions about where the key lives and whether the host administrator can read guest memory.

Common mistakes include enabling encryption without a tested recovery key, losing the LUKS header, using a short passphrase, storing the key file on the encrypted volume, forgetting to encrypt swap, and assuming encryption protects a running compromised system.

## Verification checklist

1. Confirm the device is a LUKS volume with `cryptsetup isLuks` or check BitLocker protection with `Get-BitLockerVolume`.
2. Confirm the mapping with `cryptsetup status` or the volume status.
3. Confirm a filesystem exists on the mapped device and mounts correctly.
4. Test all enrolled passphrases or key files, including the recovery key.
5. Confirm the header backup exists on separate protected media.
6. Record cipher settings and key-slot usage in the baseline evidence.

## Summary

Disk encryption protects data at rest by encrypting block devices through dm-crypt on Linux or BitLocker on Windows. LUKS adds portable key management with multiple slots, and is managed with `cryptsetup` commands including `luksFormat`, `luksOpen`, `status`, `luksAddKey`, and `luksHeaderBackup`. The encryption is only as strong as the passphrases and recovery procedures, so back up headers, test recovery keys, and combine encryption with Secure Boot and physical security.

## References

- [LUKS2 on-disk format specification](https://gitlab.com/cryptsetup/LUKS2-docs) — cryptsetup project, current. Accessed 2026-11-23.
- [cryptsetup(8) manual page](https://man7.org/linux/man-pages/man8/cryptsetup.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [dm-crypt documentation](https://gitlab.com/cryptsetup/cryptsetup/-/wikis/DMCrypt) — cryptsetup project, current. Accessed 2026-11-23.
- [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) — Microsoft Learn, current. Accessed 2026-11-23.
- [Get-BitLockerVolume (BitLocker)](https://learn.microsoft.com/en-us/powershell/module/bitlocker/get-bitlockervolume) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://doi.org/10.6028/NIST.SP.800-88r1) — NIST, 2014. Accessed 2026-11-23.
