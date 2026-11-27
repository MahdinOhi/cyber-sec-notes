---
title: "STIX Parsing Lab"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Advanced
tags:
  - mitre-attack
  - lab
  - stix
  - python
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://github.com/mitre-attack/attack-stix-data
---
# STIX Parsing Lab

> [!info]+ Key idea
>
> A STIX parser becomes trustworthy when it validates structure, indexes identifiers, and filters revoked objects before it answers a question. Parsing is separate from interpretation.

## Lab Title

STIX Parsing Lab

The title names the outcome, not the tool. A reader should be able to predict from the title what artifact the lab produces. In this lab the artifact is two identifier lists produced by a parser that validates the bundle structure. Keep that artifact in view while you work; an exercise that produces no reviewable output teaches little. Write the artifact name at the top of your notes before you begin.

## Objective

Parse the official MITRE ATT&CK v20.1 Enterprise STIX bundle with Python. Build indexes for public identifiers and relationship types. Use those indexes to answer two questions: which techniques belong to a chosen tactic, and which mitigations are linked to a chosen technique. Record skip counts and validate identifiers before producing output. No network access is required after the bundle is downloaded.

Objectives are written as verbs so that completion is observable. After the lab you should be able to demonstrate two identifier lists produced by a parser that validates the bundle structure without prompting. If you cannot explain a step to a colleague, treat that step as unfinished. Record your explanation in `run_notes.txt` before you move on. A clear objective also defines what the lab does not attempt: it does not certify an environment and it does not replace a real incident review.

## Difficulty

Advanced. The reader should understand basic Python data structures and the ATT&CK object model. Read [[10-STIX-and-TAXII]] and [[34-STIX-Parsing-with-Python]] first.

Difficulty is a planning aid. If STIX bundle parsing with Python indexes is new to you, read the linked notes first and allow extra time. If you are experienced, use the review questions to test depth rather than speed. The lab does not measure how quickly you finish. It measures whether another person can review your result and follow the reasoning behind each field.

## Estimated Duration

120 to 150 minutes. Allow 30 minutes for setup and structure checks, 45 minutes for indexes, 30 minutes for the two queries, 20 minutes for validation, and 15 minutes for review and cleanup.

Time estimates assume a quiet lab and one participant. A peer review adds time but improves quality. If you work in a group, assign roles: one operator, one recorder, and one reviewer. Rotate the roles so that every person practices the reasoning rather than only the commands. Record the actual time you spent and note which step took longest; that is usually where the concept needs more study.

## Required Knowledge

Know that a STIX bundle is JSON with an `objects` array. Know that a public identifier such as T1003 is stored in `external_references`, while relationships use internal UUIDs. Know that revoked and deprecated objects must be handled deliberately. Understand that parsing is separate from interpretation.

The linked notes are prerequisites because the lab assumes their vocabulary. If a term such as data component, mutable element, or confidence is unclear, pause and read the note again. STIX bundle parsing with Python indexes depends on precise language. A vague term produces a vague result, and a vague result cannot be reviewed. Write down any term you had to look up so that a later reader knows where the difficulty lay.

## Prerequisites

Python 3.9 or later and a text editor. Download the official `enterprise-attack-20.1.json` file from the MITRE ATT&CK STIX data repository into a lab folder named `attack-stix-lab`. Use a normal user account. Do not modify the downloaded file; keep it read-only. No third-party Python package is required.

Prerequisites exist to keep the lab isolated. A lab folder, a normal user account, and synthetic inputs are enough. Do not extend the exercise to a production system to make the result feel more realistic. The most useful result is a reproducible artifact, not a live finding. If a prerequisite is missing, stop and fix the lab environment instead of improvising with production data.

## Environment Setup

Create `attack-stix-lab` with the bundle and a file named `run_notes.txt`. Write the bundle file name, the source URL, the download date, and the ATT&CK version in the notes file. Create an output folder for generated text files. Confirm that Python can read the bundle by running a one-line command that prints the number of objects. Do not place the bundle in a cloud-synced folder if storage space is limited; the file is large.

Setup is part of the exercise. Record the exact file names, the source of any downloaded data, and the date. Those details make the result reproducible. A report that says only that data was downloaded cannot be checked later. `enterprise-attack-20.1.json`, `run_notes.txt`, and the two output text files are the inputs you will refer back to during verification. Keep them unchanged after the first run so that a difference in output has a clear cause.

## Tools

Python standard library only: `json`, `pathlib`, and `collections`. A text editor for scripts and notes. A JSON validator if needed. The official STIX bundle. No SIEM, no network calls from the scripts, and no credentials.

Each tool has one job. A text editor creates inputs, Python processes them, and a browser only displays a finished view. Keeping the roles separate makes errors easier to locate: a syntax error belongs to the editor stage, a logic error to the script stage, and a display error to the browser stage. Do not add a tool unless you can name the question it answers. Extra tooling in a lab usually adds setup time without adding evidence.

## Dataset or Sample Configuration

The dataset is the official Enterprise STIX bundle for v20.1. It contains techniques, sub-techniques, tactics, mitigations, groups, software, detection strategies, analytics, and relationship objects. The lab uses verified identifiers only. The tactic short name `credential-access` is used for the first query. The technique identifier T1003 is used for the second query. Both are verified in the official data.

The dataset uses synthetic values on purpose. the tactic short name `credential-access` and the technique identifier T1003 are verified identifiers, while the hosts, accounts, and rules are invented. This separation lets you share the result without exposing real information. When you change the data for a second run, change only one field at a time so that you can explain the difference. A dataset that is too small will hide edge cases; a dataset that is too large will slow review. The size here is chosen for teaching, not for production measurement.

## Step-by-Step Procedure

1. Load the bundle and check that the `objects` key exists. Stop with a clear message if it does not.
2. Count objects by type and record the counts in `run_notes.txt`.
3. Build a map from each object UUID to its public identifier when one exists.
4. Build a set of active technique object UUIDs. Exclude revoked and deprecated objects.
5. Build a relationship index grouped by relationship type.
6. Answer query one: list active public technique identifiers whose kill chain phases include `credential-access`.
7. Answer query two: list mitigations linked by `mitigates` relationships to T1003.
8. Write both answer sets to text files in the output folder.
9. Validate that every printed public identifier exists in the bundle index.
10. Run the script twice and compare outputs. Any difference is a bug.

The steps are ordered because later steps depend on earlier decisions. Skipping a written rule definition makes the report uninterpretable. Skipping peer review leaves assumptions unchallenged. Work in order and write a short note after each step that states what you decided and why. If you must leave the lab midway, note the last completed step so that you can resume without guessing which artifacts are final.

## Commands and Code

The following script is complete. It uses only the Python standard library. Mark output NOT_TESTED until you execute it.

```python
import json
from collections import Counter, defaultdict
from pathlib import Path

BUNDLE = Path("enterprise-attack-20.1.json")
PHASE = "credential-access"
TARGET = "T1003"

data = json.loads(BUNDLE.read_text(encoding="utf-8"))
if "objects" not in data:
    raise SystemExit("Not a STIX bundle: objects array missing")
objects = data["objects"]

print("objects by type:")
for kind, count in Counter(o.get("type") for o in objects).most_common(8):
    print(f"  {kind}: {count}")

public = {}
active = set()
for obj in objects:
    oid = obj.get("id")
    if not oid:
        continue
    for ref in obj.get("external_references", []):
        if ref.get("source_name") == "mitre-attack" and ref.get("external_id"):
            public[oid] = ref["external_id"]
    if obj.get("type") == "attack-pattern" and not obj.get("revoked") and not obj.get("x_mitre_deprecated"):
        active.add(oid)

relationships = defaultdict(list)
for obj in objects:
    if obj.get("type") == "relationship":
        relationships[obj.get("relationship_type")].append(obj)

tactic_techniques = []
for oid in active:
    obj = next(o for o in objects if o.get("id") == oid)
    phases = [p.get("phase_name") for p in obj.get("kill_chain_phases", [])
              if p.get("kill_chain_name") == "mitre-attack"]
    if PHASE in phases and oid in public:
        tactic_techniques.append(public[oid])

target_ids = {oid for oid, pid in public.items() if pid == TARGET}
mitigations = []
for rel in relationships.get("mitigates", []):
    if rel.get("target_ref") in target_ids:
        source = rel.get("source_ref")
        mitigations.append(public.get(source, source))

Path("tactic_techniques.txt").write_text("\n".join(sorted(tactic_techniques)) + "\n", encoding="utf-8")
Path("technique_mitigations.txt").write_text("\n".join(sorted(mitigations)) + "\n", encoding="utf-8")
print("tactic techniques:", len(tactic_techniques))
print("mitigations:", len(mitigations))
```

The script counts object types, builds an identifier map and an active technique set, groups relationships, and answers both queries. The `next` lookup is simple but slow on a large bundle; a production parser should build an object map once. The two output files contain one public identifier per line.

Code in this lab is deliberately small. Read it before running it and predict the output. Then run it and compare. A mismatch between prediction and result is a learning opportunity; investigate the inputs before changing the code. The code uses no secrets and makes no network calls. Keep a copy of the exact script you ran with the output, because a report is only reproducible when both are preserved together.

## Expected Results

The script should print object type counts, the number of techniques with the `credential-access` phase, and the number of mitigations linked to T1003. The two text files should contain sorted identifiers. Exact numbers depend on the release file and must be quoted only with the version name. If you substitute another verified tactic short name, the first output should change while the second stays the same.

Expected results are a target, not a script to copy. If your result differs, check the inputs and the evidence rule first. A difference may be correct if you chose a different but defensible mapping or threshold. Record the difference and the reason instead of forcing the output to match. A result that matches perfectly is still worth questioning: confirm that the script did not simply restate the input.

## Technical Explanation

The lab demonstrates two design lessons. First, public identifiers live in external references and relationship objects use UUIDs, so an index is necessary. Second, filtering revoked and deprecated objects changes the result. A report that includes them will count techniques that are no longer current. Grouping relationships by type makes queries cheap after the initial scan.

Explanation connects the artifact back to the model. STIX bundle parsing with Python indexes is useful only when the reasoning behind each field is visible. Name the data component or the evidence rule that supports each claim. A reader who can follow that chain can review the work. A reader who cannot will trust a color or a number without understanding it. That is the same failure mode seen in real coverage reports, which is why the habit matters here.

## Verification

Verify the script in four ways. Check that the object count matches a direct JSON inspection. Check that every identifier in the output files appears in the public identifier map. Change `PHASE` to a nonexistent value and confirm the first output becomes empty. Change `TARGET` to a verified identifier with no mitigation links and confirm the second output becomes empty. Restore the original values afterward.

Verification is different from repetition. Running the same script twice proves determinism, not correctness. Correctness needs an independent check: inspect a raw record, ask a colleague, or compare with an official source. Keep the verification notes with the artifact so that a later reviewer can see what was checked. State explicitly which checks passed and which were not performed; silence about an unchecked item is easy to misread as success.

## Troubleshooting

FileNotFoundError means the bundle is not in the working folder. JSONDecodeError means the download is incomplete; re-download it. An empty tactic list usually means the short name is wrong. An empty mitigation list can mean the identifier is revoked or that the relationship type differs in the selected file. A slow run is expected because the script uses a linear search for each active technique; do not treat slowness as an error.

Troubleshoot from the input forward. Check the file name, then the file format, then the field names, then the logic. Changing the logic first hides input errors. Write down each attempted fix and its result. That record prevents repeated attempts and helps a colleague who inherits the lab. If a fix requires changing an official identifier or a rule definition, stop and review the assumption instead of applying a quick patch.

## Security Considerations

The bundle is public data. The scripts read local files and write text outputs. They make no network calls and need no credentials. Keep the input file read-only so that a script bug cannot corrupt it. Do not store personal data in the output folder.

Even a lab has boundaries. Synthetic data keeps the exercise safe, but the habits matter: use a normal account, avoid real secrets, and do not paste internal information into a hosted tool. These habits transfer to real work, where the same shortcuts cause real incidents. If you would not put a value in a public shared document, do not put it into a lab artifact that you may later share.

## Cleanup

Keep the scripts and output files as study artifacts. Remove any copied bundle from temporary folders if storage is tight. Close the editor. Do not leave a script configured to read from a production directory. If you created a second copy of the bundle for the empty-output test, delete it after the test.

Cleanup is a control, not housekeeping. Leaving a script pointed at the wrong directory or a view containing real names creates a future error. Remove temporary artifacts, keep the reproducible set, and record where the final files live. A colleague should be able to rerun the lab from your notes. Delete any output you created only to test a failure case, because a failing artifact can be mistaken for a real result.

## Review Questions

1. Why is a UUID-to-public-identifier map needed?
2. What is the effect of filtering revoked and deprecated objects?
3. Why should parsing be separated from reporting?
4. How would you make the `next` lookup faster?
5. What does a nonempty output prove about your environment?

Use the questions aloud. Answering in a sentence reveals gaps that silent agreement hides. If an answer depends on a term you cannot define, return to the linked note. The purpose is not a perfect score. It is a clear statement of what you can and cannot claim from the lab. Write your shortest answer for each question at the end of `run_notes.txt` and compare it with the expected result section.

## References

- [MITRE ATT&CK STIX Data](https://github.com/mitre-attack/attack-stix-data) — official data repository. Accessed 2026-11-27.
- [OASIS STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — standard specification. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — v20.1 release date. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — identifier verification. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — mitigation verification. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — official tool list. Accessed 2026-11-27.

References are the source of truth for identifiers and versions. The links above are official MITRE or standards sources and were accessed on 2026-11-27. When you quote a number from the lab, name the version and the source. An unattributed number will be wrong sooner or later. If a linked page has moved, search the official site for the current page rather than citing a copy hosted elsewhere.
