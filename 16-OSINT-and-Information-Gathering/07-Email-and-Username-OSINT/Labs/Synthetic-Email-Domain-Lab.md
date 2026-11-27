---
title: Synthetic Email Domain Lab
aliases:
  - Lab: Synthetic Email Domain
  - Synthetic Email Domain Exercise
tags:
  - osint
  - email
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Synthetic Email Domain Lab

> [!info]+ Key idea
>
> This lab builds a synthetic email domain and a small set of owned artefacts. The goal is to practise address structure and domain identification without targeting a real person or a live mailbox.

> [!warning]+ Authorization boundary
>
> Use a reserved documentation domain or a domain you own. Do not send mail to real recipients. Do not probe a third-party mail server. Do not use a personal address as the lab contact.

## Objective

The learner will create a synthetic email domain, define a small set of addresses, publish local artefacts that reference those addresses, and document a passive investigation of the domain. The lab covers the skills from [[Email-Address-Structure]] and [[Domain-Identification-Email]].

By the end of the exercise the learner can:

1. Explain the difference between the local part and the domain part of an address.
2. Identify a reserved domain and explain why it is safe for training.
3. Describe the DNS records that relate to mail routing.
4. Build a manifest that records the artefacts created for the lab.
5. Run a local exposure check and compare findings with the manifest.
6. State what a domain-level lookup does and does not prove.

The learning goal is careful reasoning, not tool speed. A learner who writes precise limitations has succeeded even if only a few artefacts are found.

## Difficulty

Beginner. The lab assumes basic command-line use and basic Python. No prior mail server administration is required. The optional DNS section needs a domain the learner controls and a local authoritative server, but it can be skipped.

Time estimate is 60 to 90 minutes for the core exercise. The optional DNS section may add another 45 minutes. A learner who is new to the command line should allow more time for the validation steps.

## Prerequisites

Before starting, the learner should be able to:

- Open a terminal and run a command.
- Create a directory and a text file.
- Run a short Python script.
- Explain what a DNS record is in general terms.
- Explain why an email address is not proof of identity.

Read [[Email-Address-Structure]], [[Domain-Identification-Email]], [[MX-Record-Analysis]], and [[Synthetic-Identity-Workflows]] first. Those notes supply the theory that this lab applies. Cross-domain DNS background is in `01-Networking-Fundamentals/` and `04-Domain-and-Website-OSINT/`.

A dedicated browser profile is recommended. A password manager is recommended if any lab account must be created. No personal credentials should be used.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.11 or later | Build manifests and scan local files | Preinstalled or from python.org |
| `dig` | Query DNS records | BIND utilities on Linux or macOS |
| `Resolve-DnsName` | Query DNS on Windows | Built into PowerShell |
| Text editor | Write artefacts and notes | Any editor |
| Local directory | Hold the lab files | Create in a working folder |

Optional tools include `dnspython` for DNS queries from Python and a local authoritative DNS server for the advanced section. Install `dnspython` into a virtual environment.

```bash
python3 -m pip install dnspython
```

The command installs a DNS library. It does not change system Python when run inside a virtual environment. The lab does not require a mail server, and no message is sent.

## Environment Setup

Create a working directory that is clearly separate from personal files. Use a name such as `osint-email-lab`. Inside it, create `artefacts`, `notes`, and `records` subdirectories. Do not place the lab inside a cloud-synced folder that might share the files automatically.

Choose a reserved domain for the core exercise. `example.test` is suitable because `.test` is reserved for testing by RFC 6761. Choose a synthetic handle that is distinctive, such as `osintlab2026`. Choose a local part that is clearly synthetic, such as `lab.user`. Combine them into an address like `lab.user@example.test`.

Write the persona sheet before any other file. The sheet records the handle, the address, the domain, the purpose, and the cleanup date. This sheet is the ground truth for the exercise.

```text
Persona: OSINT Email Lab
Handle: osintlab2026
Address: lab.user@example.test
Domain: example.test (reserved by RFC 6761)
Purpose: address structure and domain identification practice
Cleanup date: end of lab session
```

The sheet has no real personal data. Keep it in the `notes` directory.

If using Windows, the equivalent directory setup is shown below.

```powershell
New-Item -ItemType Directory -Force -Path .\osint-email-lab\artefacts, .\osint-email-lab\notes, .\osint-email-lab\records
```

The cmdlet creates three directories under the lab folder. The `-Force` switch allows existing folders to remain unchanged. Run it from a working directory that you own.

## Scope and Authorization

This lab is passive and local. The only external action is an optional DNS query for a reserved domain, which should return no useful answer. No mail is sent. No login is performed. No private account is accessed.

The allowed targets are the files created in the lab directory, reserved domains, and a domain that the learner owns. Anything else is out of scope. Do not search for a real person's address. Do not submit a real address to a notification service. Do not point `dig` at a domain you do not own for the purpose of enumerating mailboxes.

Thelab uses synthetic data by design. If a search result reveals a real person who happens to share the handle, record that the result is out of scope and do not investigate further. Delete the result from the notebook if it contains personal data.

A written scope statement goes into the notebook before the first command.

```text
Scope: local lab files and reserved example.test domain only.
No real people, no private accounts, no credentials, no active mail probes.
```

## Procedure

Follow these steps in order. Record each step in the notebook with a timestamp.

1. Create the lab directories as described in the setup section.
2. Write the persona sheet in `notes/persona.txt`.
3. Write a short biography artefact in `artefacts/about.txt` that includes the synthetic address.
4. Write a second artefact in `artefacts/project.txt` that includes the handle but not the address.
5. Write a third artefact in `artefacts/unrelated.txt` that uses a similar but different handle. This will test false positives.
6. Build a manifest in `notes/manifest.txt` that lists all artefacts and the identifiers each contains.
7. Parse the address into its parts with a local Python script.
8. Scan the artefact directory for reserved-domain addresses.
9. Compare the scan results with the manifest.
10. If a domain you own is available, write the conceptual DNS records into `records/zone.txt`. Do not publish them.
11. Perform a passive DNS query for the reserved domain and record the answer.
12. Write a short findings note with true hits, missed artefacts, false positives, and limitations.
13. Delete the lab directory at cleanup.

Each step has a purpose. Steps three to five plant known clues. Steps seven and eight simulate discovery. Step nine is the calibration step that makes the lab educational. Step twelve forces the learner to write the boundary between observation and claim.

## Commands and Code

### Parsing the address

```python
from email.utils import parseaddr

raw = "OSINT Lab <lab.user@example.test>"
display, address = parseaddr(raw)
local, domain = address.rsplit("@", 1)
print(f"display={display}")
print(f"local={local}")
print(f"domain={domain}")
```

The code uses the standard library parser. `parseaddr` separates the display name from the address. `rsplit` splits at the last at sign. The output is illustrative because the input string is fixed in the code. The code is labelled NOT_TESTED because it was not executed in this environment.

Expected result is a display of `OSINT Lab`, a local part of `lab.user`, and a domain of `example.test`. If the parser returns an empty address, check the angle brackets in the input.

### Scanning the artefacts

```python
import re
from pathlib import Path

PATTERN = re.compile(r"[A-Za-z0-9._%+\-]+@example\.test", re.I)

ROOT = Path("./artefacts")
hits = []
for path in ROOT.glob("*.txt"):
    text = path.read_text(encoding="utf-8")
    for match in PATTERN.finditer(text):
        hits.append((path.name, match.group(0)))

for name, address in hits:
    print(f"{name}: {address}")
```

The code walks text files in the artefact directory. It matches only addresses at the reserved domain. It prints the file name and the address. The output is illustrative because the files are created by the learner. The code is labelled NOT_TESTED.

A common error is a pattern that is too broad. The pattern above is limited to the reserved domain so that a real address is never captured. Do not broaden it for this lab.

### Conceptual DNS records

```text
example.test.       3600 IN TXT   "This is a reserved documentation domain"
lab.example.test.   3600 IN MX 10 mail.example.test.
lab.example.test.   3600 IN TXT   "v=spf1 -all"
```

The text shows a zone fragment written for learning. The TXT record is descriptive, not an operational configuration. The MX record uses a name under the reserved domain. The SPF record ends with `-all`, which authorises no senders. These records are illustrative and are not published.

### Passive DNS query

```bash
dig +short example.test MX
```

The command requests MX records for the reserved domain. The answer may be empty. An empty answer is a valid result. The command is a syntax example and is labelled NOT_TESTED.

```powershell
Resolve-DnsName -Name example.test -Type MX
```

The Windows cmdlet performs the same lookup. Output formatting varies by version. Record the exact output in the notebook.

### Optional advanced setup with an owned domain

A learner who controls a domain may repeat part of the lab with real DNS records. Use a subdomain that is not used for production mail. Publish only TXT records that contain synthetic values. Do not publish an MX record that points to a real third-party server. Keep the zone isolated from any service that people rely on.

Write the intended records into `records/zone.txt` before publishing. Compare the file with the live zone after propagation. A difference may mean a typo or a cached old answer. Record the resolver used for the check and the time. Remove the records during cleanup and verify removal with a second query.

This optional step demonstrates a gap that the reserved-domain exercise cannot. A reserved domain returns no answer, so the learner never sees a successful TXT lookup. An owned domain makes the full path visible. It also adds responsibility. A record left behind after the lab becomes an artefact that no one intended to publish.

### Detailed observation record

A good notebook entry has a fixed shape. Record the command or script name. Record the exact output or a precise description of it. Record the time. Record the tool version if the tool reports one. Record the source of any file that was read. Then write one sentence that states what the observation supports.

For the parse step, the observation is the three printed values. The supported claim is that the string follows the expected structure. It does not support a claim that the address receives mail. For the scan step, the observation is the list of file and address pairs. The supported claim is that the pattern matched those files. It does not support a claim that the files are public on the web, because they are local.

For the DNS step, the observation may be an empty answer. The supported claim is that the resolver returned no MX records for the reserved domain at that time. It does not support a claim that the domain can never receive mail. Those separated statements are the core habit of evidence handling.

### Calibrating the false positive rate

The third artefact exists to create a false positive. A learner who uses a broad handle pattern will match it. A learner who uses the full address pattern will not. Compare the two outcomes. The difference shows why scope matters more than tool power.

Write the false positive count in the findings note. A high count from a broad pattern is not a failure. It is a measurement. It tells the learner what to expect when a real search uses a short or common identifier. A low count from a narrow pattern is also useful. It shows the cost of precision, which is missed variants.

### Why the manifest matters

The manifest converts a vague exercise into an experiment. Without it, the learner cannot tell a miss from a correct negative. If a handle-only artefact does not match an address pattern, that is correct behaviour, not a missed clue. The manifest records which identifier is in which file, so the classification is unambiguous.

Keep the manifest simple. A list of file names and identifiers is enough. Do not add interpretation to it. Interpretation belongs in the findings note. Mixing the two makes it hard to review the work later. Store the manifest outside the artefact directory so that a scan does not find it and turn it into an unintended clue. A second copy in the notes directory is useful if the learner wants to compare two runs with different patterns. Label each copy with the run date so that a later reader can tell which manifest belonged to which set of observations. Delete both copies at cleanup because the manifest describes a persona that no longer exists.

## Expected Output

The parse step should produce three lines. The scan step should find the address in `about.txt` and should not find it in `project.txt`, because that artefact contains only the handle. The third artefact should not match the address pattern. This outcome is illustrative because the learner writes the files.

The DNS query may return no answer. That result is expected for a reserved domain. A learner should not interpret it as a failed command. A learner who owns a real test domain may see a real answer there, but that domain is handled in the optional section only.

The comparison table in the notebook should have one true hit for the address, one missed artefact if the learner expected the handle-only file to match the address pattern, and one false positive if a broad handle search was used. The exact counts depend on the artefacts created. State them as observed values, not as fixed expectations.

## Interpretation

The lab shows that structure matters. Splitting an address into local part and domain tells the learner which part can be checked through DNS. The domain can be examined. The local part cannot. This is the central idea of [[Email-Address-Structure]].

The scan shows that a pattern finds only what it is written to find. A narrow address pattern found one artefact. A handle would require a different pattern. A similar but different handle produced noise when a broad pattern was used. This is the false positive lesson from [[Public-Email-Exposure]].

The DNS query shows that a reserved domain returns little. That is the point. A reserved domain is safe because it does not route to real infrastructure. A learner should not conclude that mail is impossible in general. [[MX-Record-Analysis]] explains implicit fallback and null MX.

Write three claim types in the findings note. An observed fact is the exact output of a command. An assessment is the conclusion that the pattern missed a handle-only artefact. A limit is the statement that no mailbox was verified. Keep them in separate paragraphs.

## Limitations

The lab does not send mail. It cannot show real delivery behaviour. It does not test SMTP commands such as VRFY. Those are covered conceptually in [[Email-Verification-Limits]] and should only be tested on a server the learner controls.

The reserved domain does not publish live records for the lab. A student who wants to examine real DNS records must use a domain they own. Even then, the records describe the domain, not a mailbox.

All output in this note is illustrative. No command was executed in this environment. The code is labelled NOT_TESTED. Word counts and record values depend on the learner's artefacts.

The lab does not cover authentication records in depth. That is the purpose of [[Email-Auth-Records-Lab]]. It does not cover handle checking across platforms. That is the purpose of [[Username-Reuse-Lab]].

## Cleanup

1. Delete the `osint-email-lab` directory and all artefacts.
2. Remove any lab account created for an optional step.
3. Remove the lab browser profile if one was created.
4. Delete any exported search results.
5. Confirm that the notebook contains no personal data.
6. Record the cleanup date in the persona sheet before deleting it, or keep an empty record that the lab was closed.

Cleanup is not optional. A persona left behind can be indexed or mistaken for a real identity. If a real domain was used for optional DNS work, remove the records after the exercise and verify removal with a query.

## Review Questions

1. What are the two visible parts of an email address, and which one can be checked through DNS?
2. Why is `example.test` safe for a lab? Cite the RFC that reserves it.
3. What does an empty MX answer for a reserved domain prove, and what does it not prove?
4. Why did the address pattern miss the artefact that contained only a handle?
5. What is the difference between an observed fact and an assessment in the findings note?
6. Why must the lab avoid testing VRFY or RCPT responses on a public server?
7. What would change if the learner used a domain they own instead of a reserved domain?
8. List two artefacts that would create a false positive and explain why.

## References

- [RFC 5322 — Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — IETF. 2008. Accessed 2026-11-27.
- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 6761 — Special-Use Domain Names](https://www.rfc-editor.org/rfc/rfc6761) — IETF. 2013. Accessed 2026-11-27.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [Python email.utils documentation](https://docs.python.org/3/library/email.utils.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
- [BIND 9 ARM — dig](https://www.isc.org/bind-9-11-arm/) — Internet Systems Consortium. 2026. Accessed 2026-11-27.
