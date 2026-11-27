---
title: SSH Public-Key Authentication Lab
module: Identity and Access Management
category: Authentication
difficulty: Beginner
tags:
  - iam
  - authentication
  - ssh
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenSSH manual
  - ssh-keygen manual
---

# SSH Public-Key Authentication Lab

> [!info]+ Key idea
>
> This lab generates an Ed25519 key pair, inspects its fingerprint, and builds a restricted authorized-keys entry. It shows that the server stores only a public key and that options can limit what the key may do.

> [!warning]+ Authorized lab only
>
> Perform this lab on a local machine or an isolated network that you own. Use only the synthetic identities provided below. Never point these commands at a production identity provider or a system that you do not control.

## Lab Title

This lab is named SSH Public-Key Authentication Lab. It is part of the Authentication category of the Identity and Access Management learning path.
A note on evidence: this lab is written so that you can explain each result rather than merely reproduce it. When you report completion, describe the observation and the reason behind it. Do not claim that a command was executed here, because the instructions were authored without running them in your environment.

This lab is deliberately small so that each step can be inspected. The goal is understanding, not speed. Keep a short notebook beside the terminal and write down what you expected before you run each command. That habit makes surprises visible.

## Objective

Create a synthetic SSH key pair, inspect the public key and fingerprint, and write a restricted authorized-keys entry for a local test account or a disposable virtual machine. By the end you can explain why the private key never leaves the client and how key options reduce risk.
The objective also has a defensive half. The empty passphrase is acceptable only because the key is generated for an isolated exercise. Real user keys should have a passphrase and an agent. Never commit the private key to a repository or share it in a note. Understanding the defensive intent helps you recognise when a similar control is missing in a system you review later.

The objective is written as a behaviour you can demonstrate, not as a topic to skim. When you finish, you should be able to explain the result to somebody who has not run the lab and to point to the exact line of output that supports each claim. Create a key pair and assemble a restricted authorized-keys entry that demonstrates least privilege.

## Difficulty

Difficulty: Beginner. The lab assumes that you can read basic Python or shell commands and that you understand the difference between a secret and a verifier.

If you are new to the topic, read the related notes first and work through the steps slowly. If you are experienced, try to predict each result before running the command. Both approaches use the same material but engage different parts of the learning process.

## Estimated Duration

Estimated duration: 40 to 55 minutes. Allow extra time for package installation and for reading the verification output carefully.

The estimate covers the commands and the reading, not a deep study of the surrounding theory. A local machine with OpenSSH client tools. If a server test is desired, use a disposable virtual machine on an isolated network with a synthetic user account. Never target a production host. If you pause to explore an error message, record what you learned before moving on.

## Prerequisites

Before you begin, read the related concept notes named in the Test Identities section. You need a local Python environment, a terminal, and permission to install packages in a virtual environment. You do not need an internet-facing server.
- Read [[15-SSH-Public-Key-Authentication]] and [[12-Public-Key-Cryptography-Authentication]].
- Have access to a disposable local virtual machine if you want to test a connection.
- Know how file permissions affect secret storage on Linux or macOS.

The prerequisites exist to keep the lab safe and reproducible. A virtual environment prevents package conflicts. An isolated directory prevents accidental changes to other work. Synthetic identities prevent real credentials from appearing in notes or logs.

## Environment

Environment: A local machine with OpenSSH client tools. If a server test is desired, use a disposable virtual machine on an isolated network with a synthetic user account. Never target a production host.

Confirm the environment before you begin. A local machine with OpenSSH client tools. If a server test is desired, use a disposable virtual machine on an isolated network with a synthetic user account. Never target a production host. If any part of that description does not match your setup, stop and correct it rather than adapting the commands to an unknown system.

## Required Tools

Required tools and why each one is needed.
- ssh-keygen, to create and inspect key pairs.
- ssh, to test a connection to the disposable host when available.
- A text editor, to review the authorized-keys entry.

Use the versions that are available in your environment and record them. Create a key pair and assemble a restricted authorized-keys entry that demonstrates least privilege. A version mismatch is the most common reason that a correct command produces an unexpected result.

## Setup Instructions

Setup creates an isolated workspace and installs pinned dependencies. Run these commands from a terminal in a directory that you created for the lab.
```bash
mkdir -p ~/ssh-lab && cd ~/ssh-lab
chmod 700 ~/ssh-lab
ssh-keygen -t ed25519 -f lab_ed25519 -C "lab-user@synthetic" -N ""
ssh-keygen -lf lab_ed25519.pub
```If a command fails, read the error before repeating it. Most failures in this lab come from a missing virtual environment or an unavailable package index.

Setup is part of the exercise. Read each command before running it and note which files it creates. A local machine with OpenSSH client tools. If a server test is desired, use a disposable virtual machine on an isolated network with a synthetic user account. Never target a production host. If a step creates a key or a certificate, treat that artifact as synthetic and delete it during cleanup.

## Test Identities

Test identities are synthetic. They exist only inside this lab and must never be copied into a real directory.
| Identity | Purpose | Secret handling |
| --- | --- | --- |
| lab-user | Synthetic account on the disposable host | Private key remains on the local machine |
| lab-admin | Synthetic account used to discuss privileged separation | No key is generated for this identity in the lab |

Related concept notes: [[15-SSH-Public-Key-Authentication]], [[12-Public-Key-Cryptography-Authentication]], [[21-Certificate-Lifecycle-Management]]

Keep the identity table visible while you work. It tells you which names are safe to use and where secret material is allowed to live. [[15-SSH-Public-Key-Authentication]], [[12-Public-Key-Cryptography-Authentication]], [[21-Certificate-Lifecycle-Management]] contain the theory behind these identities.

## Step-by-Step Procedure

Follow the steps in order. Each step produces evidence that the next step uses.
1. Create the lab directory and generate the Ed25519 key pair with an empty passphrase for this isolated exercise.
2. Print the fingerprint and record it in your notes as a synthetic identifier.
3. Inspect the public key file and confirm it contains only public data.
4. Build an authorized-keys entry with options that restrict the source address and a forced command.
5. Copy only the public key text to the disposable host if one is available.
6. Set correct permissions on the private key and the remote authorized-keys file.
7. Connect to the disposable host and confirm that the fingerprint is reported.
8. Verify that a key without the allowed source is refused when the option is configured.

Do not skip a step because the output looks obvious. Each step sets up state that a later step depends on. The entry begins with the from and command options. The fingerprint line contains a SHA-256 fingerprint of the generated key. Exact values depend on randomness and must not be fabricated. If you need to repeat a step, clear the lab directory and start again so that old state cannot hide a mistake.

## Commands and Code

Purpose: Create a key pair and assemble a restricted authorized-keys entry that demonstrates least privilege.
Prerequisites and dependencies: a working virtual environment and the packages installed in Setup Instructions. Installation is already complete, so no further packages are required.
```bash
PUB=$(cat lab_ed25519.pub)
printf '%s\n' "from="192.0.2.0/24" command="echo lab-ok" $PUB" > authorized_keys_entry.txt
chmod 600 lab_ed25519
chmod 644 lab_ed25519.pub
cat authorized_keys_entry.txt
ssh-keygen -lf lab_ed25519.pub
```

Explanation: The from option limits the source network to a documentation range that cannot be routed on the internet. The command option forces one command when the key is used. The private key file is readable only by its owner. The final command prints the fingerprint that can be compared during a connection.
Code validation status: NOT_TESTED in this vault. Output described here is illustrative and was not captured from an executed run.
Execution: Run the commands from the lab directory after generating the key pair. If you have a disposable host, append authorized_keys_entry.txt to that user's authorized_keys file and connect with ssh -i lab_ed25519 lab-user@host.
Expected output format: A text line containing options and the public key, followed by a fingerprint line with bit length, fingerprint, and comment.

Read the code before you execute it. Identify every place where input enters, every place where a decision is made, and every place where output is written. The empty passphrase is acceptable only because the key is generated for an isolated exercise. Real user keys should have a passphrase and an agent. Never commit the private key to a repository or share it in a note. Marking those places in a printed copy is a useful revision technique.

## Expected Results

The entry begins with the from and command options. The fingerprint line contains a SHA-256 fingerprint of the generated key. Exact values depend on randomness and must not be fabricated.

Expected results are a prediction, not a guarantee. A text line containing options and the public key, followed by a fingerprint line with bit length, fingerprint, and comment. Compare the shape of your output with this description. If the values differ but the structure matches, the difference is often randomness or versioning rather than an error.

## Technical Explanation

SSH signs data derived from the established session, so a captured signature cannot open another session. The server verifies with the public key in authorized_keys. The private key remains local and is never transmitted. Restrictions such as from and command reduce the value of a stolen key because the attacker must also meet the options.
```mermaid
flowchart LR
  A["Generate Ed25519 key pair"] --> B["Install public key with options"]
  B --> C["Client signs session data"]
  C --> D["Server verifies with authorized key"]
```

The diagram below shows the components and the order of the checks. Only the public key is installed on the server. The private key stays local.

The explanation connects the observable output to the underlying mechanism. SSH signs data derived from the established session, so a captured signature cannot open another session. The server verifies with the public key in authorized_keys. The private key remains local and is never transmitted. Restrictions such as from and command reduce the value of a stolen key because the attacker must also meet the options. Try to restate that connection in one sentence before you continue, because the ability to do so is the real measure of understanding.

## Verification

Verification is the act of proving that the lab produced the intended result, not simply that a command exited without an error.
1. Confirm that the private key file permission is 600.
2. Confirm that the public key file contains no private material.
3. Confirm that the fingerprint printed locally matches the one reported by the disposable host when tested.
4. Confirm that the authorized-keys entry contains both restrictions.

Verification should include at least one negative case. A positive case can pass for the wrong reason, while a negative case shows that the control actually rejects what it should. The entry begins with the from and command options. The fingerprint line contains a SHA-256 fingerprint of the generated key. Exact values depend on randomness and must not be fabricated.

## Troubleshooting

Use this table to interpret common failures.
| Symptom | Likely cause | Action |
| --- | --- | --- |
| Permission denied on connection | Private key permissions are too open or the public key was copied incorrectly | Set 600 on the private key and recheck the authorized_keys entry |
| Agent refuses the key | The key has an unexpected format | Regenerate with ssh-keygen -t ed25519 |
| Fingerprint does not match | A different key file was used | Compare with ssh-keygen -lf on the exact public key file |


Work from the simplest explanation first. Check the directory, the environment, and the package installation before suspecting the logic. The entry begins with the from and command options. The fingerprint line contains a SHA-256 fingerprint of the generated key. Exact values depend on randomness and must not be fabricated. Record the fix you applied so that a future run does not repeat the same mistake.

## Security Considerations

This lab demonstrates defensive behaviour. The empty passphrase is acceptable only because the key is generated for an isolated exercise. Real user keys should have a passphrase and an agent. Never commit the private key to a repository or share it in a note.

The habits in this lab transfer to real work. The empty passphrase is acceptable only because the key is generated for an isolated exercise. Real user keys should have a passphrase and an agent. Never commit the private key to a repository or share it in a note. Never relax a control just because the lab data is synthetic, because the habit will follow you into production.

## Cleanup

Cleanup removes synthetic data and installed packages from the lab directory. It does not affect any other system.
```bash
shred -u lab_ed25519 2>/dev/null || rm lab_ed25519
rm -rf ~/ssh-lab
```
Cleanup is a control, not housekeeping. It removes credentials that were generated for the exercise and confirms that no synthetic secret remains on disk. The empty passphrase is acceptable only because the key is generated for an isolated exercise. Real user keys should have a passphrase and an agent. Never commit the private key to a repository or share it in a note.

## Review Questions

Answer the questions in your own words before reading the related notes again.
1. Why does the server not need the private key?
2. What does the from option protect against?
3. Why is a forced command useful for automation accounts?
4. What changes when the key has a passphrase?
If you cannot answer a question, return to the corresponding section rather than guessing. SSH signs data derived from the established session, so a captured signature cannot open another session. The server verifies with the public key in authorized_keys. The private key remains local and is never transmitted. Restrictions such as from and command reduce the value of a stolen key because the attacker must also meet the options. Explaining the mechanism in plain language is the most reliable test of learning in this lab.

Use the questions to check whether you can explain causes rather than recall commands. Create a synthetic SSH key pair, inspect the public key and fingerprint, and write a restricted authorized-keys entry for a local test account or a disposable virtual machine. By the end you can explain why the private key never leaves the client and how key options reduce risk.

## References

- [OpenSSH manual](https://man.openbsd.org/ssh) — OpenBSD. Accessed 2026-11-27.

- [ssh-keygen manual](https://man.openbsd.org/ssh-keygen) — OpenBSD. Accessed 2026-11-27.

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.
