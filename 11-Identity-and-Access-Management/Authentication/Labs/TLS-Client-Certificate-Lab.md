---
title: TLS Client Certificate Lab
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - tls
  - certificates
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenSSL documentation
  - RFC 5280
  - RFC 8446
---

# TLS Client Certificate Lab

> [!info]+ Key idea
>
> This lab creates a small test certificate authority, issues a client certificate, and verifies its chain. It shows that a client certificate is a transport-level identity that still needs application-level authorization.

> [!warning]+ Authorized lab only
>
> Perform this lab on a local machine or an isolated network that you own. Use only the synthetic identities provided below. Never point these commands at a production identity provider or a system that you do not control.

## Lab Title

This lab is named TLS Client Certificate Lab. It is part of the Authentication category of the Identity and Access Management learning path.
A note on evidence: this lab is written so that you can explain each result rather than merely reproduce it. When you report completion, describe the observation and the reason behind it. Do not claim that a command was executed here, because the instructions were authored without running them in your environment.

This lab is deliberately small so that each step can be inspected. The goal is understanding, not speed. Keep a short notebook beside the terminal and write down what you expected before you run each command. That habit makes surprises visible.

## Objective

Build a local certificate authority, issue a short-lived client certificate for a synthetic device, verify the chain, and inspect the fields that a server must check. By the end you can explain the difference between path validation and role mapping.
The objective also has a defensive half. The lab CA is not a production authority and must never be trusted by a real system. Keep private keys inside the lab directory. Do not publish a CRL from this authority. Delete all keys during cleanup. Understanding the defensive intent helps you recognise when a similar control is missing in a system you review later.

The objective is written as a behaviour you can demonstrate, not as a topic to skim. When you finish, you should be able to explain the result to somebody who has not run the lab and to point to the exact line of output that supports each claim. Issue and validate a synthetic client certificate using OpenSSL, then inspect the fields that a relying party must check.

## Difficulty

Difficulty: Advanced. The lab assumes that you can read basic Python or shell commands and that you understand the difference between a secret and a verifier.

If you are new to the topic, read the related notes first and work through the steps slowly. If you are experienced, try to predict each result before running the command. Both approaches use the same material but engage different parts of the learning process.

## Estimated Duration

Estimated duration: 60 to 80 minutes. Allow extra time for package installation and for reading the verification output carefully.

The estimate covers the commands and the reading, not a deep study of the surrounding theory. A local directory on a machine you control. All certificate authorities and identities are synthetic. Do not import the lab root into any system trust store and do not connect to a production endpoint. If you pause to explore an error message, record what you learned before moving on.

## Prerequisites

Before you begin, read the related concept notes named in the Test Identities section. You need a local Python environment, a terminal, and permission to install packages in a virtual environment. You do not need an internet-facing server.
- Read [[14-Mutual-TLS]], [[17-X509-Certificate-Fundamentals]], and [[18-Certificate-Chains-and-Validation]].
- Have OpenSSL command line tools available.
- Understand that a certificate proves key possession during a handshake, not application permission.

The prerequisites exist to keep the lab safe and reproducible. A virtual environment prevents package conflicts. An isolated directory prevents accidental changes to other work. Synthetic identities prevent real credentials from appearing in notes or logs.

## Environment

Environment: A local directory on a machine you control. All certificate authorities and identities are synthetic. Do not import the lab root into any system trust store and do not connect to a production endpoint.

Confirm the environment before you begin. A local directory on a machine you control. All certificate authorities and identities are synthetic. Do not import the lab root into any system trust store and do not connect to a production endpoint. If any part of that description does not match your setup, stop and correct it rather than adapting the commands to an unknown system.

## Required Tools

Required tools and why each one is needed.
- OpenSSL command line tools for key generation, signing, and verification.
- A text editor for reviewing the policy file.
- A terminal for running the commands in sequence.

Use the versions that are available in your environment and record them. Issue and validate a synthetic client certificate using OpenSSL, then inspect the fields that a relying party must check. A version mismatch is the most common reason that a correct command produces an unexpected result.

## Setup Instructions

Setup creates an isolated workspace and installs pinned dependencies. Run these commands from a terminal in a directory that you created for the lab.
```bash
mkdir -p tls-cert-lab && cd tls-cert-lab
openssl version
```If a command fails, read the error before repeating it. Most failures in this lab come from a missing virtual environment or an unavailable package index.

Setup is part of the exercise. Read each command before running it and note which files it creates. A local directory on a machine you control. All certificate authorities and identities are synthetic. Do not import the lab root into any system trust store and do not connect to a production endpoint. If a step creates a key or a certificate, treat that artifact as synthetic and delete it during cleanup.

## Test Identities

Test identities are synthetic. They exist only inside this lab and must never be copied into a real directory.
| Identity | Purpose | Secret handling |
| --- | --- | --- |
| Lab Client CA | Synthetic certificate authority for the lab | Private key stays in the lab directory and is deleted at cleanup |
| device-lab-01 | Synthetic device identity in the client certificate | Private key is local to the lab |

Related concept notes: [[14-Mutual-TLS]], [[17-X509-Certificate-Fundamentals]], [[18-Certificate-Chains-and-Validation]], [[20-Client-Certificates]]

Keep the identity table visible while you work. It tells you which names are safe to use and where secret material is allowed to live. [[14-Mutual-TLS]], [[17-X509-Certificate-Fundamentals]], [[18-Certificate-Chains-and-Validation]], [[20-Client-Certificates]] contain the theory behind these identities.

## Step-by-Step Procedure

Follow the steps in order. Each step produces evidence that the next step uses.
1. Create the lab directory and confirm the OpenSSL version.
2. Generate a short-lived root certificate authority with a synthetic common name.
3. Create a client key and a signing request for device-lab-01.
4. Issue a one-day client certificate signed by the lab authority.
5. Verify the chain with openssl verify against the lab root.
6. Print the subject, issuer, dates, and subject alternative name.
7. Write a role mapping file that maps device-lab-01 to a read-only role.
8. Attempt verification with an unrelated root and confirm that it fails.

Do not skip a step because the output looks obvious. Each step sets up state that a later step depends on. The verification line ends with OK. The subject common name is device-lab-01 and the issuer is Lab Client CA. Exact dates depend on the run and must not be fabricated. If you need to repeat a step, clear the lab directory and start again so that old state cannot hide a mistake.

## Commands and Code

Purpose: Issue and validate a synthetic client certificate using OpenSSL, then inspect the fields that a relying party must check.
Prerequisites and dependencies: a working virtual environment and the packages installed in Setup Instructions. Installation is already complete, so no further packages are required.
```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 2 \
  -keyout ca.key -out ca.crt -subj "/CN=Lab Client CA"

openssl req -newkey rsa:2048 -nodes \
  -keyout client.key -out client.csr -subj "/CN=device-lab-01" \
  -addext "subjectAltName=DNS:device-lab-01"

openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -days 1 -out client.crt

openssl verify -CAfile ca.crt client.crt
openssl x509 -in client.crt -noout -subject -issuer -dates -ext subjectAltName
```

Explanation: The first command creates a test root valid for two days. The second creates a client key and request with a synthetic alternative name. The third signs the request for one day. The fourth checks the path to the lab root. The fifth prints selected fields so you can see what a server would validate.
Code validation status: NOT_TESTED in this vault. Output described here is illustrative and was not captured from an executed run.
Execution: Run the commands in order from the lab directory. The verify command should report OK for client.crt under the lab root.
Expected output format: OpenSSL progress messages followed by a verification line and text lines for subject, issuer, validity dates, and the DNS alternative name.

Read the code before you execute it. Identify every place where input enters, every place where a decision is made, and every place where output is written. The lab CA is not a production authority and must never be trusted by a real system. Keep private keys inside the lab directory. Do not publish a CRL from this authority. Delete all keys during cleanup. Marking those places in a printed copy is a useful revision technique.

## Expected Results

The verification line ends with OK. The subject common name is device-lab-01 and the issuer is Lab Client CA. Exact dates depend on the run and must not be fabricated.

Expected results are a prediction, not a guarantee. OpenSSL progress messages followed by a verification line and text lines for subject, issuer, validity dates, and the DNS alternative name. Compare the shape of your output with this description. If the values differ but the structure matches, the difference is often randomness or versioning rather than an error.

## Technical Explanation

Path validation confirms that a chain from the leaf reaches a trusted anchor and that signatures and dates are valid. It does not decide what the client may do. A relying party must separately check the name against policy, check revocation, and map the identity to a role. In this lab the mapping is a text file; in a real system it is an authoritative store under change control.
```mermaid
flowchart LR
  A["Lab CA issues client certificate"] --> B["Client presents certificate in handshake"]
  B --> C["Server builds path to lab root"]
  C --> D["Server maps identity to role"]
```

The diagram below shows the components and the order of the checks. Path validation and role mapping are separate decisions in the lab.

The explanation connects the observable output to the underlying mechanism. Path validation confirms that a chain from the leaf reaches a trusted anchor and that signatures and dates are valid. It does not decide what the client may do. A relying party must separately check the name against policy, check revocation, and map the identity to a role. In this lab the mapping is a text file; in a real system it is an authoritative store under change control. Try to restate that connection in one sentence before you continue, because the ability to do so is the real measure of understanding.

## Verification

Verification is the act of proving that the lab produced the intended result, not simply that a command exited without an error.
1. Confirm that openssl verify reports OK against the lab root.
2. Confirm that the printed subject alternative name matches device-lab-01.
3. Create a different root and confirm that verification of client.crt fails against it.
4. Confirm that the role mapping contains only synthetic identifiers.

Verification should include at least one negative case. A positive case can pass for the wrong reason, while a negative case shows that the control actually rejects what it should. The verification line ends with OK. The subject common name is device-lab-01 and the issuer is Lab Client CA. Exact dates depend on the run and must not be fabricated.

## Troubleshooting

Use this table to interpret common failures.
| Symptom | Likely cause | Action |
| --- | --- | --- |
| verify fails with unable to get local issuer | The CA certificate was not supplied with -CAfile | Pass the exact ca.crt created in this lab |
| addext option not recognised | Older OpenSSL version | Check openssl version and use a configuration file instead |
| Certificate already expired | More than one day passed since issuance | Issue a fresh certificate and rerun verification |


Work from the simplest explanation first. Check the directory, the environment, and the package installation before suspecting the logic. The verification line ends with OK. The subject common name is device-lab-01 and the issuer is Lab Client CA. Exact dates depend on the run and must not be fabricated. Record the fix you applied so that a future run does not repeat the same mistake.

## Security Considerations

This lab demonstrates defensive behaviour. The lab CA is not a production authority and must never be trusted by a real system. Keep private keys inside the lab directory. Do not publish a CRL from this authority. Delete all keys during cleanup.

The habits in this lab transfer to real work. The lab CA is not a production authority and must never be trusted by a real system. Keep private keys inside the lab directory. Do not publish a CRL from this authority. Delete all keys during cleanup. Never relax a control just because the lab data is synthetic, because the habit will follow you into production.

## Cleanup

Cleanup removes synthetic data and installed packages from the lab directory. It does not affect any other system.
```bash
rm -f ca.key ca.srl client.key client.csr client.crt ca.crt
cd .. && rm -rf tls-cert-lab
```
Cleanup is a control, not housekeeping. It removes credentials that were generated for the exercise and confirms that no synthetic secret remains on disk. The lab CA is not a production authority and must never be trusted by a real system. Keep private keys inside the lab directory. Do not publish a CRL from this authority. Delete all keys during cleanup.

## Review Questions

Answer the questions in your own words before reading the related notes again.
1. What does openssl verify establish, and what does it not establish?
2. Why is subject alternative name preferable to the common name for identity checks?
3. Why is role mapping a separate step from certificate validation?
4. How would short certificate lifetimes change revocation requirements?
If you cannot answer a question, return to the corresponding section rather than guessing. Path validation confirms that a chain from the leaf reaches a trusted anchor and that signatures and dates are valid. It does not decide what the client may do. A relying party must separately check the name against policy, check revocation, and map the identity to a role. In this lab the mapping is a text file; in a real system it is an authoritative store under change control. Explaining the mechanism in plain language is the most reliable test of learning in this lab.

Use the questions to check whether you can explain causes rather than recall commands. Build a local certificate authority, issue a short-lived client certificate for a synthetic device, verify the chain, and inspect the fields that a server must check. By the end you can explain the difference between path validation and role mapping.

## References

- [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) — IETF. Accessed 2026-11-27.

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Accessed 2026-11-27.

- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-27.

- [RFC 6960](https://www.rfc-editor.org/rfc/rfc6960) — IETF. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
