---
title: Trusted Platform Modules
aliases:
  - TPM
  - Trusted Platform Module
tags:
  - cryptography
  - key-management
  - hardware
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Trusted Platform Modules

> [!info]+ Key idea
>
> A trusted platform module is a chip on a computer's motherboard that anchors secrets to the measured state of the machine, so a key can be used only when the system boots in an expected configuration.

## Introduction and purpose

A trusted platform module (TPM) is a dedicated secure cryptoprocessor specified by the Trusted Computing Group and standardised as ISO/IEC 11889. Unlike a hardware security module, which is typically a separate device serving many clients, a TPM is bound to one platform. Its distinctive features are a hardware root of trust, platform configuration registers (PCRs) that store measurements of boot components, and sealed storage that releases a secret only when those measurements match a policy.

The TPM helps solve a problem that ordinary key storage cannot: how to prevent a key from being used after malware has modified the boot chain. Sealing ties the key to a measurement, so a modified bootloader or kernel produces different PCR values and the secret is not released.

This note connects to [[Hardware-Security-Modules]] for the broader hardware boundary and to [[Key-Storage]] for the placement of secrets in the lifecycle.

## The complete key lifecycle in context

A TPM supports generation, storage, use, and destruction of keys, with the added dimension of platform state.

```mermaid
flowchart TD
    A["1 Plan and policy: algorithm, key size, lifetime"] --> B["2 Generate: unpredictable random keying material"]
    B --> C["3 Register and label: owner, purpose, ID, dates"]
    C --> D["4 Distribute and install: secure channel to authorised entity"]
    D --> E["5 Store and protect: secrets inside a trust boundary"]
    E --> F["6 Use: encrypt, decrypt, sign, verify, derive"]
    F --> G{"7 Rotate: replace at end of crypto period"}
    G -->|"still valid"| F
    G -->|"new key active"| H["8 Retire old key from new operations"]
    H --> I["9 Expire: reach end of lifetime"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    I --> K["11 Revoke: emergency invalidation"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

The TPM's main contribution is at stage 5, storage bound to platform state, and stage 12, destruction by evicting a key from TPM non-volatile memory. At stage 2 it can generate keys whose private portion never leaves the chip.

## How failures defeat strong algorithms

A TPM does not change AES or RSA strength. It protects secrets against software compromise on the host. Failures that defeat it include:

- Sealing a key to no PCRs, so the secret is released regardless of platform state, reducing the TPM to an expensive password store.
- Sealing to PCRs that change frequently, so legitimate updates brick the system and users disable the check.
- Allowing a recovery path that exports the sealed secret without measuring state.
- Ignoring the Trusted Computing Base size: a compromised application running after the key is released can still use it.
- Assuming a TPM protects against physical attacks by a determined adversary with direct chip access. It offers limited physical protection compared with a validated HSM.

The algorithm remains correct while the binding that gave the TPM its value is absent.

## Core concepts

PCRs are registers that accumulate measurements through a hash extension operation. Extending a PCR with a value $m$ computes $\text{PCR}_{new} = \text{SHA256}(\text{PCR}_{old} \| m)$. Because hashing is one-way, the order of measurements cannot be reversed or rearranged without changing the result. At boot, firmware, bootloader, and kernel measure each other into PCRs.

Sealing encrypts a secret under a key whose access policy references PCR values. If the current PCRs match the policy, the TPM unseals the secret; otherwise it refuses. This is the mechanism behind measured boot and full-disk encryption systems such as LUKS with TPM unlock.

Attestation is the related ability to report PCR values to a remote party, signed by an attestation key. A verifier can decide whether the platform is in an acceptable state before releasing a network credential.

TPM 2.0 introduced a flexible hierarchy model with primary keys derived from a seed, plus derived objects and policy-based authorisation rather than fixed PCR rules. Key formats are defined by the TPM 2.0 Library Specification.

## Practical procedure with a local simulator

Hardware is not required to learn the concepts. `swtpm` provides a software TPM emulator on Linux, and `tpm2-tools` provides the command-line interface. The commands below are illustrative and assume those tools are installed; output will vary by version.

```bash
mkdir -p /tmp/lab-tpm-state
swtpm socket --tpm2 --tpmstate dir=/tmp/lab-tpm-state --ctrl type=tcp,port=2322 --server type=tcp,port=2321 --daemon
export TPM2TOOLS_TCTI="swtpm:host=localhost,port=2321"
tpm2_startup -c
tpm2_getrandom 16
```

The `TPM2TOOLS_TCTI` variable selects the software simulator as the transport. `tpm2_startup -c` initialises the simulated chip. `tpm2_getrandom 16` asks the TPM's random number generator for 16 bytes. This output is unpredictable within the simulator model, but a software simulator is for learning only and provides no hardware assurance.

Sealing a dummy secret to PCR 0 demonstrates the binding:

```bash
printf 'lab-secret-123' > /tmp/lab-secret.txt
tpm2_pcrread sha256:0
tpm2_createprimary -C o -c /tmp/lab-primary.ctx
tpm2_create -C /tmp/lab-primary.ctx -u /tmp/lab-seal.pub -r /tmp/lab-seal.priv \
  -i /tmp/lab-secret.txt -L 'sha256:0=0000000000000000000000000000000000000000000000000000000000000000'
tpm2_load -C /tmp/lab-primary.ctx -u /tmp/lab-seal.pub -r /tmp/lab-seal.priv -c /tmp/lab-seal.ctx
tpm2_unseal -c /tmp/lab-seal.ctx
```

The policy value in the example is a dummy all-zero digest used only to show the command shape. In a real deployment the expected PCR digest comes from a measured boot policy, and the secret is a disk-encryption passphrase or a key-encryption key, never a literal password in a text file.

A simpler Python-level illustration of PCR extension shows the one-way accumulation:

```python
import hashlib
pcr = bytes(32)
measurements = [b"firmware-lab", b"bootloader-lab", b"kernel-lab"]
for m in measurements:
    pcr = hashlib.sha256(pcr + m).digest()
print("final PCR:", pcr.hex())
replayed = bytes(32)
for m in reversed(measurements):
    replayed = hashlib.sha256(replayed + m).digest()
print("reordered measurement matches:", replayed == pcr)
```

The reordered measurement does not match, which is why PCRs preserve the boot sequence.

## Verification

Verify that the sealed object unseals when PCRs match and fails when the policy is changed. With a simulator you can extend a PCR and repeat `tpm2_unseal`; the command should fail. In a real system, also verify that firmware updates update the stored policy, otherwise legitimate maintenance causes a denial of service.

## Security analysis

The TPM protects a narrow but important boundary: secrets on a platform whose boot state can be measured. Its limitations are equally important. It does not protect a key after the secret has been unsealed and handed to an application, it does not stop a malicious kernel that was measured and approved, and it provides limited physical tamper resistance compared with a FIPS-validated HSM.

Use TPM sealing where platform-state binding is valuable, such as full-disk encryption and device identity. Use a hardware security module or cloud KMS where keys must be shared across many machines or where strong physical protection is required.

## Common errors and troubleshooting

- A sealed object will not unseal because a firmware update changed the PCR values. Update the sealing policy after verifying the new measurements.
- The TPM tools cannot find the simulator. Check `TPM2TOOLS_TCTI` and that the `swtpm` process is running.
- Authorization fails because the hierarchy hierarchy or PIN is wrong. Confirm which hierarchy owns the object.
- A Python PCR demonstration differs from `tpm2_pcrread` because a real PCR includes many measurements beyond the three illustrated here.

## Summary

A trusted platform module anchors secrets to platform measurements. PCRs accumulate boot measurements through hash extension, and sealed storage releases a key only when the machine is in an expected state. This makes the TPM valuable for device-bound keys and full-disk encryption, while its limitations mean it is not a replacement for a hardware security module in high-assurance, multi-system environments.

## References

- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group, current. Accessed 2026-11-24.
- [ISO/IEC 11889-1:2015 Information technology, Trusted platform module](https://www.iso.org/standard/66574.html) — ISO/IEC, 2015. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/en/latest/) — tpm2-tools project, current. Accessed 2026-11-24.
- [swtpm project](https://github.com/stefanberger/swtpm) — Stefan Berger, current. Accessed 2026-11-24.
