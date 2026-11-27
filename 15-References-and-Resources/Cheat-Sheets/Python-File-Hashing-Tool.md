---
title: Python File Hashing Tool Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - hashing
  - forensics
  - script
url: https://docs.python.org/3/library/hashlib.html
related_modules:
  - 15-References-and-Resources/Documentation
  - 09-Digital-Forensics/Evidence-Collection
  - 04-Cryptography/Hashing-and-MAC
---

# Python File Hashing Tool Guide

> [!info]+ Key idea
>
> This guide builds a tool that computes a cryptographic hash for each file in a lab directory and writes the results to CSV. Chunked reading keeps memory use low even for large files.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. All file names and digest values shown are illustrative. Never present a hash as verified unless you generated it from the actual file.

---

## Purpose

A cryptographic hash is a fixed-length value computed from data. The same input always produces the same hash. A small change to the input produces a very different hash. Investigators use hashes to verify that a copy matches the original and to detect later changes.

This script computes one or more hashes for files in a directory and writes a CSV inventory. It is useful in a lab when you need to record hashes of many files before and after an exercise.

The script does not prove authenticity. A matching hash supports integrity. It cannot tell you whether the original was genuine. That distinction is covered in `09-Digital-Forensics/Evidence-Collection/` and in [[Evidence-Acquisition-Cheat-Sheet]].

---

## Script Workflow

```mermaid
flowchart TD
  A["List lab files"] --> B["Open each file read only"]
  B --> C["Update digest one chunk at a time"]
  C --> D["Collect digest and file size"]
  D --> E["Write CSV inventory"]
```

The diagram shows why memory use stays low. Each file is read in chunks and no full copy is kept. The inventory is written after all files are processed.

---

## Prerequisites

- Python 3.8 or newer.
- A directory of synthetic lab files. Do not hash real user data for a training exercise.
- Understanding of the output algorithm. This tool offers SHA-256, SHA-512, SHA3-256, and BLAKE2b.
- Enough time. Hashing large files takes time proportional to their size.

SHA-256 and SHA-512 are defined in FIPS 180-4. SHA3-256 is defined in FIPS 202. BLAKE2 is defined in RFC 7693. MD5 and SHA-1 are not offered here because both have known collision weaknesses. If you must compare against a legacy hash, use a separate, clearly labeled tool and record why.

---

## Dependencies and Installation

No third-party packages are required. The script imports `argparse`, `csv`, `hashlib`, `pathlib`, and `sys`.

Save the code as `lab_hasher.py` in your lab directory.

```bash
python3 --version
mkdir -p ~/lab/hashes/files && cd ~/lab/hashes
```

---

## Complete Code

```python
#!/usr/bin/env python3
"""Hash files in a lab directory and write a CSV inventory."""
import argparse
import csv
import hashlib
import sys
from pathlib import Path

ALGORITHMS = ["sha256", "sha512", "sha3_256", "blake2b"]
CHUNK_SIZE = 1024 * 1024  # one mebibyte per read


def hash_file(path, algorithm):
    """Return the hex digest of a file using chunked reads."""
    digest = hashlib.new(algorithm)
    with open(path, "rb") as handle:
        while True:
            chunk = handle.read(CHUNK_SIZE)
            if not chunk:
                break
            digest.update(chunk)
    return digest.hexdigest()


def collect_files(directory, recursive):
    """Return a sorted list of regular files."""
    base = Path(directory)
    if not base.is_dir():
        raise NotADirectoryError(directory)
    pattern = "**/*" if recursive else "*"
    return sorted(path for path in base.glob(pattern) if path.is_file())


def main():
    parser = argparse.ArgumentParser(description="Lab file hashing tool")
    parser.add_argument("directory", help="directory containing lab files")
    parser.add_argument("--algorithms", default="sha256",
                        help="comma separated algorithms from: " +
                             ",".join(ALGORITHMS))
    parser.add_argument("--recursive", action="store_true",
                        help="include subdirectories")
    parser.add_argument("--output", default="hashes.csv", help="CSV output path")
    args = parser.parse_args()

    requested = [name.strip() for name in args.algorithms.split(",")]
    unknown = [name for name in requested if name not in ALGORITHMS]
    if unknown:
        parser.error("unsupported algorithm: " + ", ".join(unknown))

    try:
        files = collect_files(args.directory, args.recursive)
    except (NotADirectoryError, PermissionError) as error:
        print("Cannot read directory: {}".format(error), file=sys.stderr)
        return 2

    rows = []
    for path in files:
        row = {"path": str(path), "size": path.stat().st_size}
        for algorithm in requested:
            try:
                row[algorithm] = hash_file(path, algorithm)
            except OSError as error:
                print("Cannot hash {}: {}".format(path, error), file=sys.stderr)
                row[algorithm] = "ERROR"
        rows.append(row)

    fields = ["path", "size"] + requested
    with open(args.output, "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=fields)
        writer.writeheader()
        writer.writerows(rows)

    print("hashed={} algorithms={} output={}".format(
        len(rows), ",".join(requested), args.output))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Code Explanation

`hashlib.new(algorithm)` creates a hash object for the requested algorithm. A hash object has an `update` method that accepts bytes. Calling `update` repeatedly is the same as calling it once with the concatenated bytes. That property allows chunked reading.

`CHUNK_SIZE` is one mebibyte, which is 1,048,576 bytes. The loop reads one chunk, stops on an empty chunk, and updates the digest otherwise. The file is opened in binary mode with `"rb"`. Text mode would change line endings on Windows and produce the wrong digest.

`collect_files` uses `pathlib.Path.glob`. With `--recursive` the pattern `**/*` walks subdirectories. Without it, only files directly in the directory are selected. `path.is_file()` excludes directories and special files.

The output CSV has one column per requested algorithm. If a file cannot be read, the value `ERROR` is written instead of a digest. That is deliberate. An empty cell could be mistaken for a successful result.

`DictWriter` writes the header from an explicit field list. Keeping a fixed order makes the output reproducible.

---

## Execution

Create two synthetic files with known content, then hash them with two algorithms.

```bash
mkdir -p ~/lab/hashes/files
printf 'abc' > ~/lab/hashes/files/sample-a.txt
printf 'hello lab' > ~/lab/hashes/files/sample-b.txt
cd ~/lab/hashes
python3 lab_hasher.py files --algorithms sha256,sha3_256 --output hashes.csv
```

To include subdirectories, add `--recursive`. Check the result with a separate command.

```bash
cat hashes.csv
```

The file `sample-a.txt` contains exactly the three bytes `abc` with no trailing newline. That matters because a newline changes the hash.

---

## Output Format

The console reports the number of files, the algorithms used, and the output path.

```text
hashed=2 algorithms=sha256,sha3_256 output=hashes.csv
```

The CSV has this shape.

```csv
path,size,sha256,sha3_256
files/sample-a.txt,3,ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad,<digest>
```

The SHA-256 value shown for `abc` is a published test vector from the Secure Hash Standard. It is included here as a verification target, not as output from this session. The `<digest>` placeholder is not a real value. Replace it only by running the tool.

Record these fields with every inventory: the tool name and version, the Python version, the directory path, the algorithms, and the date in UTC.

---

## Error Handling

The script handles an invalid directory by printing a message and returning exit code 2. Unsupported algorithm names produce an `argparse` error before any hashing starts. A file that cannot be read gets the literal value `ERROR` in that algorithm column, and the run continues.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| `Cannot read directory` | Wrong path or permissions | Check the path and access rights |
| `unsupported algorithm` | Typo in `--algorithms` | Use one of the four supported names |
| `ERROR` in a digest column | File unreadable during the run | Check permissions and rerun |
| Different digests for the same file | File changed between runs | Record the change and compare timestamps |
| Unexpected digest for `abc` | Trailing newline added | Check with `printf` and confirm exact bytes |

A mismatch is a finding, not an inconvenience. Do not overwrite an old inventory with a new one. Keep both and explain the difference.

---

## Security Considerations

- Hash synthetic lab files when learning. Real files may contain sensitive data, and their names alone can reveal information.
- The CSV contains paths. Store it with the same care as the files it describes.
- Do not use this tool to verify software downloads. Use the checksum published by the software vendor over an authenticated channel.
- MD5 and SHA-1 are deliberately excluded. Do not add them for security purposes.
- A hash does not detect a deliberate collision chosen by an attacker. For integrity against tampering, use a keyed mechanism such as HMAC or a signature.
- The script does not modify any input file. It opens everything read-only.

---

## API Limits

The tool calls no external API, sends no network traffic, and needs no credential. There is no rate limit. The only limits are disk read speed and CPU time. Very large directories produce large CSV files, so plan storage accordingly.

If you later add lookup of hashes against an online service, load any key from an environment variable and follow that service's rate limits and terms. Never upload lab evidence to a third-party service without authorization.

---

## Limitations

The script hashes regular files only. It does not hash directory metadata, file permissions, extended attributes, or symbolic link targets. Two directories with identical file hashes can still differ in metadata.

It does not sort by hash value, so duplicate detection requires a separate step. It does not compare against a previous inventory. Keep two CSV files and compare them with a spreadsheet or a small script.

The tool reads each file once per requested algorithm. Hashing with four algorithms reads the file four times. For very large files, a single pass updating four digest objects would be faster, but the version above is easier to read and verify.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the tool in your lab, follow these steps.

First, create `sample-a.txt` containing exactly `abc` with no newline, as shown in the execution section.

Second, run the tool with `--algorithms sha256`. The digest for that file must match the published test vector:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

Third, append one byte to the file and hash again. The digest must change completely. This demonstrates the avalanche property.

Fourth, add a unit test that does not depend on the script's own output.

```python
import hashlib
import tempfile
import unittest
from pathlib import Path


class HashTest(unittest.TestCase):
    def test_known_vector(self):
        self.assertEqual(
            hashlib.sha256(b"abc").hexdigest(),
            "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
        )

    def test_empty_file(self):
        with tempfile.TemporaryDirectory() as folder:
            path = Path(folder) / "empty.bin"
            path.write_bytes(b"")
            self.assertEqual(
                hash_file(path, "sha256"),
                "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
            )


if __name__ == "__main__":
    unittest.main()
```

The first test checks a published SHA-256 vector. The second checks the empty input vector. Record the Python version and date in your lab notes.

---

## Interpretation Guide

A hash inventory is useful only when you compare it with something. Save the first run as a baseline. After the lab exercise, run the tool again with the same arguments and compare the two CSV files.

A changed digest means the file bytes changed. It does not tell you why. The change can come from an edit, a backup restore, a log rotation, or malware. Record the path, the old digest, the new digest, and any known explanation.

A new file in the second inventory is as important as a changed one. The tool does not compare inventories for you. Use a spreadsheet or a small comparison script. Keep the full path column because two files with the same name in different directories are different objects.

A missing file is equally important. If a file disappears between runs, record that. The size column helps explain some changes. A file with the same size but a different digest has changed content, which is a common oversight.

Never compare a digest generated with one algorithm to a digest generated with another. The `sha256` and `sha3_256` columns are independent. If you change algorithms between runs, start a new baseline.

The `ERROR` value is not a digest. A row containing it means the file could not be read. Do not treat it as a match or a mismatch.

Keep the inventory beside the hashes, not inside the hashed directory. Hashing your own CSV would change it on the next run and create a confusing loop.

---

## Related Notes

- [[Evidence-Acquisition-Cheat-Sheet]] for the role of hashes in evidence handling.
- [[Disk-Analysis-Cheat-Sheet]] for hashing extracted files.
- [[Hashing-Cheat-Sheet]] for algorithm background.
- Path text: `04-Cryptography/Hashing-and-MAC/`, `09-Digital-Forensics/Evidence-Collection/`.

---

## References

- Python `hashlib` module documentation. https://docs.python.org/3/library/hashlib.html — Accessed 2026-11-27.
- FIPS 180-4, Secure Hash Standard. https://csrc.nist.gov/pubs/fips/180-4/upd1/final — status REVIEW_REQUIRED, not fetched during this pass.
- FIPS 202, SHA-3 Standard. https://csrc.nist.gov/pubs/fips/202/final — status REVIEW_REQUIRED, not fetched during this pass.
- RFC 7693, The BLAKE2 Cryptographic Hash and Message Authentication Code. https://datatracker.ietf.org/doc/html/rfc7693 — status REVIEW_REQUIRED, not fetched during this pass.
- Python `pathlib` module documentation. https://docs.python.org/3/library/pathlib.html — status REVIEW_REQUIRED, not fetched during this pass.
