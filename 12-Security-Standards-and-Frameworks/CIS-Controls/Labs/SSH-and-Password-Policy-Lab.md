---
title: SSH and Password Policy Lab
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - lab
  - ssh
  - password-policy
  - linux
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# SSH and Password Policy Lab

> [!info]+ Key idea
>
> This lab hardens SSH and password policy in an isolated Linux VM, then verifies the settings with read-only checks. It shows how Control 4, Control 5, and Control 6 meet in one system.

## Lab Title

SSH and Password Policy Lab: apply, test, and verify authentication hardening.

## Objective

By the end of this lab the learner can:

1. Back up an SSH configuration file.
2. Apply synthetic SSH hardening settings.
3. Set password aging for a synthetic lab user.
4. Verify settings with read-only commands.
5. Test that key-based login still works before disabling passwords.
6. Explain the risk of lockout and the need for a break-glass path.

## Difficulty

Intermediate. The learner needs Linux shell skills and basic SSH knowledge.

## Estimated Duration

90 minutes.

## Required Knowledge

- SSH key pairs and how authentication works.
- Password aging concepts from `chage`.
- Account management from [[13-Control-05-Access-Control-Management]] and [[14-Control-06-Access-Control-Administration]].

## Prerequisites

- An isolated Linux virtual machine with a snapshot.
- A lab user account named `labuser`.
- An SSH key pair generated inside the lab.
- A console or hypervisor session available in case SSH access breaks.
- Written authorization to change the lab VM.

> [!warning]+ Lockout risk
>
> Disabling password authentication can lock you out if keys are not working. Keep a console session open and test a new connection before closing the current one.

## Environment Setup

1. Start the VM and log in through the console.
2. Create the lab folder and back up the SSH config.

```bash
mkdir -p "$HOME/ssh-lab"
cd "$HOME/ssh-lab"
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.lab-backup
```

3. Create a synthetic lab user if needed.

```bash
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
```

The password must be a synthetic value used only in the lab. Do not reuse a real password.

4. Generate a key pair for the lab user.

```bash
sudo -u labuser ssh-keygen -t ed25519 -N '' -f /home/labuser/.ssh/id_ed25519
sudo -u labuser cp /home/labuser/.ssh/id_ed25519.pub /home/labuser/.ssh/authorized_keys
```

An empty passphrase is acceptable only in an isolated lab.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| `sshd` | SSH daemon | openssh-server |
| `ssh-keygen` | Generate lab keys | openssh-client |
| `chage` | Manage password aging | passwd package |
| `sshd -T` | Show effective SSH config | openssh-server |
| Text editor | Edit config | Any |

## Dataset or Sample Configuration

The synthetic target settings follow. They are illustrative and not official Benchmark text.

```text
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
```

Password aging for `labuser` will be set to a maximum of 90 days with a 14-day warning.

## Step-by-Step Procedure

1. Confirm key-based login works before making changes.
2. Open a second terminal connection and keep it open.
3. Back up the SSH configuration.
4. Apply the synthetic SSH settings.
5. Check the configuration syntax with `sshd -t`.
6. Restart the SSH service.
7. Open a third connection using the key. Confirm it works.
8. Only then close the first two sessions.
9. Set password aging for `labuser`.
10. Verify all settings with read-only commands.
11. Restore the backup and the VM snapshot.

Step 1 and step 7 protect against lockout. Never disable password authentication without a working key path.

## Commands and Code

Apply the SSH settings.

```bash
#!/usr/bin/env bash
# Apply synthetic SSH hardening in the lab.
set -euo pipefail

CONF="/etc/ssh/sshd_config"
sudo cp "$CONF" "${CONF}.pre-hardening"

sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' "$CONF"
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' "$CONF"
sudo sed -i 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords no/' "$CONF"
sudo sed -i 's/^#\?MaxAuthTries.*/MaxAuthTries 3/' "$CONF"

sudo sshd -t
sudo systemctl restart ssh
echo 'synthetic SSH settings applied'
```

Set password aging.

```bash
# Set synthetic password aging for the lab user.
sudo chage -M 90 -W 14 -m 7 labuser
sudo chage -l labuser
```

Verify the settings.

```bash
#!/usr/bin/env bash
# Verify synthetic SSH and password settings in the lab.
set -uo pipefail

echo 'effective SSH values:'
sudo sshd -T 2>/dev/null | grep -Ei '^(permitrootlogin|passwordauthentication|permitemptypasswords|maxauthtries) '

echo 'password aging:'
sudo chage -l labuser 2>/dev/null | grep -E 'Maximum number of days|Number of days of warning'
```

Purpose. The scripts apply and verify a small set of authentication settings. Prerequisites. Linux lab VM with OpenSSH and sudo. Dependencies. `sed`, `systemctl`, `sshd`, `chage`. Installation. Install openssh-server with the package manager if missing. Explanation. `sed` replaces a line whether it is commented or active. `sshd -t` validates syntax before restart. `sshd -T` prints effective values after parsing include files. `chage -l` reports aging. Execution. Run the apply script, then verify from a new connection. Expected output. Effective values showing `permitrootlogin no`, `passwordauthentication no`, `permitemptypasswords no`, and `maxauthtries 3`, plus aging values. Error handling. If `sshd -t` fails, the script stops before restart because of `set -e`. Security considerations. Keep a console session open. Use synthetic credentials. Limitations. The script edits the main config file only. Some distributions use include files that override values. Validation. Re-enable one value in the lab and confirm `sshd -T` reflects it. Code status: NOT_TESTED.

## Expected Results

A successful lab produces the following evidence.

```text
effective SSH values:
permitrootlogin no
passwordauthentication no
permitemptypasswords no
maxauthtries 3
password aging:
Maximum number of days between password change : 90
Number of days of warning before password expires : 14
```

The exact format depends on the distribution. A key-based login from a new terminal should succeed. A password-only login should fail.

## Technical Explanation

This lab sits at the intersection of three Controls. Control 4 covers the secure configuration. Control 5 covers account and credential management. Control 6 covers access control practice such as limiting root login.

Disabling password authentication reduces the risk of credential guessing. It shifts risk to key management. A lost private key can lock out the user. A stolen key can grant access. Key rotation and protection therefore become more important.

Password aging has trade-offs. Frequent forced changes encourage weak patterns. Modern guidance often favors long unique passwords and multi-factor authentication over aggressive rotation. The lab uses a 90-day maximum as a synthetic exercise. Align real policy with current organizational guidance and applicable regulation.

`sshd -T` is more reliable than reading the config file directly. It resolves include files and defaults. This is an example of verifying effective state rather than intended state.

## Verification

1. Confirm `sshd -t` reports no syntax error.
2. Confirm `sshd -T` shows the four target values.
3. Open a new terminal and log in with the key. Confirm success.
4. Attempt a password-only login from the lab. Confirm failure.
5. Confirm `chage -l labuser` shows the aging values.
6. Restore the backup and confirm `sshd -T` returns to the original values.

## Troubleshooting

- If `sshd -t` fails, inspect the edited lines for duplicate entries.
- If key login fails, check file permissions on `.ssh` and `authorized_keys`.
- If you are locked out, use the hypervisor console and restore the backup file.
- If `sshd -T` shows an unexpected value, look for an include file under `/etc/ssh/sshd_config.d`.
- If `chage` reports no change, confirm the user name and sudo rights.

## Security Considerations

- Keep a console path open during the whole exercise.
- Use synthetic keys and passwords only.
- Do not copy lab keys to a real system.
- Delete the private key during cleanup.
- Record the change in a lab ticket with an owner and time.

## Cleanup

1. Restore the SSH configuration from the backup.

```bash
sudo cp /etc/ssh/sshd_config.lab-backup /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl restart ssh
```

2. Remove the lab folder and the synthetic user.

```bash
sudo userdel -r labuser
rm -rf "$HOME/ssh-lab"
```

3. Revert the VM to the pre-lab snapshot.
4. Confirm no lab keys remain on any system.

## Review Questions

1. Why test key login before disabling passwords?
2. What does `sshd -T` show that reading the config file does not?
3. Which Controls does this lab touch?
4. What new risk appears when password login is disabled?
5. Why is a break-glass path needed?
6. What is the trade-off with aggressive password aging?

### Extended practice

### Testing the effective configuration

```bash
# Compare intended and effective SSH settings.
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config
```

Explain why the two outputs can differ. Explain which one reflects actual behavior.

### Adding a fifth setting

Add `MaxSessions 4` to the synthetic baseline. Apply it in the lab. Verify it with `sshd -T`. Discuss the trade-off between limiting sessions and user convenience.

### Recording evidence

```bash
# Collect a dated evidence file.
{
  echo "collected $(date -u +%Y-%m-%dT%H:%M:%SZ)"
  sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|permitemptypasswords|maxauthtries|maxsessions) '
} > evidence.txt
sha256sum evidence.txt
```

Explain where the evidence file should be stored. Explain why the hash is recorded separately.

### Discussion prompts

1. Why keep a console session open during the lab?
2. What risk moves from passwords to keys when password login is disabled?
3. How would you rotate a compromised lab key?
4. Which Controls does the password aging setting touch?
5. Why is effective state more important than intended state?

### Connection to the module

This lab crosses several Controls. The SSH settings support Control 4. The account and key handling support Control 5. The restriction on root login supports Control 6. A single system change can produce evidence for several safeguards.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD. Accessed 2026-11-27.
- [OpenSSH sshd -T documentation](https://man.openbsd.org/sshd#T) — OpenBSD. Accessed 2026-11-27.
- [Linux chage manual](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-63B](https://csrc.nist.gov/pubs/sp/800/63/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
