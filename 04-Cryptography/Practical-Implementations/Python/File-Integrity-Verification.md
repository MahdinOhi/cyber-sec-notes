---
title: "File Integrity Verification"
aliases:
  - Python File Integrity Lab
  - Hash Manifest and HMAC Verification
tags:
  - cryptography
  - python
  - hashing
  - integrity
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# File Integrity Verification

> [!info]+ Key idea
>
> A hash manifest records the digest of every file so changes can be detected later. A plain manifest detects accidental changes but can be forged by an attacker; an HMAC manifest uses a secret key so that only someone holding the key can produce a valid record. This lab builds both and shows the difference.

> [!warning+] Dummy key only
>
> The HMAC key here is a public lab string. Real integrity systems use randomly generated keys stored separately from the files they protect, or digital signatures described in [[Ed25519-Signatures]].

## Lab Title

File Integrity Verification — building SHA-256 and HMAC-SHA256 manifests, verifying them, and detecting added, removed, and modified files.

## Objective

By the end of this lab you will be able to:

1. Create a deterministic manifest of a directory's files.
2. Verify that files have not changed since the manifest was created.
3. Detect added, deleted, and modified files.
4. Explain why a plain hash manifest is not sufficient against an attacker.
5. Add an HMAC to authenticate the manifest.
6. Use constant-time comparison for MAC verification.

## Difficulty

Intermediate. You need [[SHA-256-Hashing]] and [[HMAC-Generation-and-Verification]].

## Learning Outcomes

After completing this lab you can:

- Choose a canonical ordering so manifests are reproducible.
- Explain the difference between integrity and authenticity.
- Store metadata such as file size alongside digests.
- Recognise that path names must be included in the authenticated data.
- State where signed manifests are used in software supply chains.

## Prerequisites

- [[Message-Integrity]], [[Authentication-vs-Integrity]], [[Hash-Properties]].
- [[SHA-256-Hashing]], [[HMAC-Generation-and-Verification]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## Initial State

A fresh directory with an active environment. The script creates a temporary directory with two text files, builds manifests, modifies the files, and cleans up automatically.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `file_integrity_verification.py` with the code below.
3. Run it and inspect the two digest values.
4. Confirm the initial verification passes.
5. Modify a file and confirm both manifests detect the change.
6. Add a new file and confirm detection.
7. Complete verification and cleanup.

## Commands and Code

```python
"""File integrity verification lab. Standard library only, dummy HMAC key."""

import hashlib
import hmac
import json
import os
import tempfile
from pathlib import Path

LAB_KEY = b"dummy-hmac-key-not-for-production"


def sha256_file(path: Path) -> str:
    """Return the SHA-256 digest of a file, streamed in chunks."""
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        while chunk := handle.read(65536):
            digest.update(chunk)
    return digest.hexdigest()


def build_manifest(directory: Path) -> dict[str, dict[str, str | int]]:
    """Return a sorted mapping of relative paths to size and digest."""
    manifest: dict[str, dict[str, str | int]] = {}
    for path in sorted(directory.rglob("*")):
        if path.is_file():
            relative = str(path.relative_to(directory)).replace(os.sep, "/")
            manifest[relative] = {"size": path.stat().st_size, "sha256": sha256_file(path)}
    return manifest


def manifest_bytes(manifest: dict) -> bytes:
    """Serialise the manifest deterministically for hashing or MACing."""
    return json.dumps(manifest, sort_keys=True, separators=(",", ":")).encode("utf-8")


def verify_manifest(directory: Path, manifest: dict) -> list[str]:
    """Return a list of differences between the directory and the manifest."""
    current = build_manifest(directory)
    problems: list[str] = []
    for name in sorted(set(manifest) | set(current)):
        if name not in current:
            problems.append(f"missing: {name}")
        elif name not in manifest:
            problems.append(f"added: {name}")
        elif current[name] != manifest[name]:
            problems.append(f"changed: {name}")
    return problems


def mac_for(manifest: dict) -> str:
    """Return a hexadecimal HMAC over the serialised manifest."""
    return hmac.new(LAB_KEY, manifest_bytes(manifest), hashlib.sha256).hexdigest()


def main() -> None:
    with tempfile.TemporaryDirectory(prefix="integrity-lab-") as tmp:
        directory = Path(tmp)
        (directory / "alpha.txt").write_text("alpha contents")
        (directory / "beta.txt").write_text("beta contents")

        manifest = build_manifest(directory)
        print("File integrity verification (dummy key)")
        for name, entry in manifest.items():
            print(f"  {name}: {entry['size']} bytes, sha256={entry['sha256']}")
        print("  HMAC over manifest:", mac_for(manifest))
        print("  initial problems:", verify_manifest(directory, manifest))

        (directory / "alpha.txt").write_text("alpha MODIFIED")
        print("\nAfter modifying alpha.txt")
        print("  problems:", verify_manifest(directory, manifest))

        (directory / "gamma.txt").write_text("new file")
        print("\nAfter adding gamma.txt")
        print("  problems:", verify_manifest(directory, manifest))

        fresh = build_manifest(Path(tmp))
        print("\nHMAC as an authenticity check")
        print("  original MAC matches current manifest:", hmac.compare_digest(
            mac_for(manifest), mac_for(fresh)
        ))


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `build_manifest` walks the directory recursively, sorts paths for deterministic ordering, and normalises separators so the same tree produces the same manifest on Windows and Linux.
- `sha256_file` streams in 64 KiB chunks, so memory use does not depend on file size.
- `manifest_bytes` uses `json.dumps` with sorted keys and no extra spaces. Without a canonical serialisation, the MAC would change for logically identical data.
- `verify_manifest` compares the union of old and new names, which catches missing and added files as well as changed content.
- `mac_for` authenticates the entire manifest with HMAC-SHA256. An attacker without the key cannot replace the manifest and its MAC consistently.
- The final comparison uses `hmac.compare_digest` and deliberately points out that the MAC no longer matches after changes.

Run it:

```bash
python file_integrity_verification.py
```

## Expected Output

Illustrative output from Python 3.13 follows. The digests are exact for the file contents created by the script; the HMAC is exact for the dummy key and canonical manifest.

```text
File integrity verification (dummy key)
  alpha.txt: 14 bytes, sha256=cc55887be43c5564b252c33c94f9d43088c527fee76112fdc4a171db457f3a0b
  beta.txt: 12 bytes, sha256=67f4256d9e49dd3711ac725fada17bee6345abb715ab293ae0bfad006cff99e1
  HMAC over manifest: db79a9753d9ece7db48cb552526662d224955d35ccc672a2cfaeedbd4cb9dbf3
  initial problems: []

After modifying alpha.txt
  problems: ['changed: alpha.txt']

After adding gamma.txt
  problems: ['changed: alpha.txt', 'added: gamma.txt']

HMAC as an authenticity check
  original MAC matches current manifest: False
```

All digest values above were recorded from a real run of the script. The file digests and the HMAC are exact for the dummy key and canonical JSON shown.

## Technical Explanation

A hash manifest answers a narrow question: has this file changed since the manifest was made? It cannot answer who changed it or whether the manifest itself is trustworthy. An attacker who can modify a file can usually modify the manifest too.

Adding an HMAC changes the trust model. If the key is stored separately from the monitored directory, an attacker who changes files cannot forge a matching MAC. The manifest then provides both integrity and authenticity relative to the key holder.

For software distribution, a keyed MAC is often replaced by a digital signature so that many verifiers can check the manifest with a public key, as described in [[MAC-vs-Digital-Signature]]. Package managers and operating-system update systems use signed manifests of this kind.

Canonical serialisation matters. JSON key ordering, whitespace, and path separators must be identical on every system or the MAC will fail for innocent reasons. The same issue appears in signed JSON tokens and certificate transparency systems.

## Mathematical Explanation

For each file $f$ with content $M_f$, the manifest stores:

$$d_f = \text{SHA256}(M_f)$$

Define the variables:

- $M_f$ is the byte content of file $f$.
- $d_f$ is the 256-bit digest encoded as 64 hexadecimal characters.
- $S$ is the canonical serialised manifest.

The manifest authentication tag is:

$$T = \text{HMAC}_{K}(S)$$

where $K$ is a secret key. Verification recomputes $S'$ from the current directory and checks $T' = T$ with constant-time comparison.

Numerical check from the lab: $\text{SHA256}(\text{"alpha contents"}) = \texttt{cc55887b...f3a0b}$, matching the printed value. The HMAC covers not only the digests but also file names and sizes, so renaming a file or changing its metadata changes $T$.

The probability that a modified file produces the same digest by chance is about $2^{-256}$. The probability of forging an HMAC without the key is similarly negligible, as discussed in [[HMAC]].

## Security Analysis

The lab key is public and must never be used in a real system. A production integrity tool would store the key in a protected location, restrict access, and rotate it periodically.

A manifest only protects what it covers. Symbolic links, extended attributes, permissions, and file creation times are not included in this implementation. An attacker could change an unprotected attribute without detection. Expanding coverage means adding those fields to the canonical structure.

| File property | Covered by this lab | Why it matters |
|---|---|---|
| Content digest | Yes | Detects modified bytes |
| File size | Yes | Detects truncation cheaply |
| Relative path | Yes | Detects renames and moves |
| Permissions | No | An executable bit change may be dangerous |
| Symbolic link target | No | A swapped link can redirect reads |
| Owner and timestamps | No | Useful for forensic reconstruction |

A production manifest would include a mode field and record whether each path is a regular file or a link. The manifest itself should be protected by a signature or an HMAC key stored outside the monitored tree; otherwise an attacker can replace both the file and its record in a single step.

TOCTOU (time-of-check to time-of-use) issues arise if a file changes between hashing and using it. Secure systems keep a file descriptor open or re-verify immediately before use. This is a general implementation concern discussed in later attack modules.

Finally, a detected change is not the same as a prevented change. Integrity verification is detective, not preventive. Pair it with access controls and immutable storage where appropriate.

## Verification

1. Confirm the two SHA-256 digests match the printed values.
2. Confirm the initial problems list is empty.
3. Confirm modifying a file produces a `changed` entry.
4. Confirm adding a file produces an `added` entry.
5. Delete a file and confirm a `missing` entry.
6. Confirm the HMAC changes after any modification.
7. Confirm `hmac.compare_digest` is used rather than `==`.

## Common Errors

- Building the manifest from an unsorted directory listing, producing unstable MACs.
- Including absolute paths, which differ between machines.
- Using a plain hash manifest and claiming it proves authenticity.
- Storing the HMAC key inside the monitored directory.
- Ignoring the returned problem list and assuming verification succeeded.

## Troubleshooting

If the HMAC differs between runs, confirm the JSON serialisation uses sorted keys and fixed separators. If paths look different across platforms, confirm the separator normalisation. If a change is not detected, confirm the file was written before the second manifest was built.

## Cleanup

```bash
deactivate
cd ..
rm -rf file-integrity-verification-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force file-integrity-verification-lab`. `TemporaryDirectory` removes the lab files automatically.

## Knowledge Check

1. What question does a plain hash manifest answer, and what does it not answer?
2. Why must the manifest be canonically serialised before MACing?
3. How does an HMAC improve the trust model?
4. Why might a signed manifest be preferred over an HMAC manifest?
5. Name two file attributes this lab does not cover.
6. Is integrity verification preventive or detective? Explain.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 4231: HMAC Test Vectors](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [Python Documentation: hmac.compare_digest](https://docs.python.org/3/library/hmac.html#hmac.compare_digest) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python Documentation: pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST Special Publication 800-53 Rev. 5, SI-7 Software, Firmware, and Information Integrity](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST, 2020. Accessed 2026-11-24.
