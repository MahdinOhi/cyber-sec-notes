---
title: "Incident ATT&CK Mapping Lab"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - lab
  - incident-mapping
  - synthetic-data
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/tactics/enterprise/
---
# Incident ATT&CK Mapping Lab

> [!info]+ Key idea
>
> A technique map is an argument supported by evidence, not a label copied from a report. Record the observation, the candidate you rejected, and your confidence so another analyst can review the decision.

## Lab Title

Incident ATT&CK Mapping Lab

The title names the outcome, not the tool. A reader should be able to predict from the title what artifact the lab produces. In this lab the artifact is a mapping register with evidence, a primary technique, a rejected alternative, and a confidence statement. Keep that artifact in view while you work; an exercise that produces no reviewable output teaches little. Write the artifact name at the top of your notes before you begin.

## Objective

Map a synthetic incident to verified MITRE ATT&CK v20.1 techniques. Practice the difference between an observation and an interpretation. Produce a mapping register with evidence, candidates, a primary technique, a rejected alternative, and a confidence statement. Then generate a small Navigator layer from the result. The lab does not use real incident data and it does not require network access.

Objectives are written as verbs so that completion is observable. After the lab you should be able to demonstrate a mapping register with evidence, a primary technique, a rejected alternative, and a confidence statement without prompting. If you cannot explain a step to a colleague, treat that step as unfinished. Record your explanation in `run_notes.txt` before you move on. A clear objective also defines what the lab does not attempt: it does not certify an environment and it does not replace a real incident review.

## Difficulty

Intermediate. The reader should already understand tactics, techniques, and identifiers. No prior incident response experience is required. Python is used for a small validation script; the logic is explained line by line.

Difficulty is a planning aid. If technique mapping from incident evidence is new to you, read the linked notes first and allow extra time. If you are experienced, use the review questions to test depth rather than speed. The lab does not measure how quickly you finish. It measures whether another person can review your result and follow the reasoning behind each field.

## Estimated Duration

90 to 120 minutes. Allow 30 minutes for reading the synthetic log set, 40 minutes for mapping and peer review, 20 minutes for the script, and 20 minutes for the report and cleanup.

Time estimates assume a quiet lab and one participant. A peer review adds time but improves quality. If you work in a group, assign roles: one operator, one recorder, and one reviewer. Rotate the roles so that every person practices the reasoning rather than only the commands. Record the actual time you spent and note which step took longest; that is usually where the concept needs more study.

## Required Knowledge

Read [[03-Tactics-Techniques-and-Procedures]], [[09-Technique-Identifiers-and-Relationships]], and [[33-Technique-Mapping-Workflow]] before starting. Know that a tactic answers why and a technique answers what. Know that a mapping is an interpretation supported by evidence, not a fact published by MITRE.

The linked notes are prerequisites because the lab assumes their vocabulary. If a term such as data component, mutable element, or confidence is unclear, pause and read the note again. technique mapping from incident evidence depends on precise language. A vague term produces a vague result, and a vague result cannot be reviewed. Write down any term you had to look up so that a later reader knows where the difficulty lay.

## Prerequisites

A local workstation with Python 3.9 or later and a text editor. A copy of the official Enterprise ATT&CK v20.1 STIX bundle is helpful for identifier validation but not required for the manual exercise. Create a folder named `attack-mapping-lab` and keep all files there. Use a normal user account. Do not connect the lab to a production log store.

Prerequisites exist to keep the lab isolated. A lab folder, a normal user account, and synthetic inputs are enough. Do not extend the exercise to a production system to make the result feel more realistic. The most useful result is a reproducible artifact, not a live finding. If a prerequisite is missing, stop and fix the lab environment instead of improvising with production data.

## Environment Setup

Create the lab folder and two files. The first file is `incident_events.json`, a synthetic event list. The second file is `mapping_register.json`, which you will build during the exercise. Keep a third folder named `evidence` for copies of the raw events. Do not install any package for the manual steps. If you use the optional validation script, install nothing; it uses only the Python standard library. Record the date and the catalog version in a text file named `run_notes.txt`.

Setup is part of the exercise. Record the exact file names, the source of any downloaded data, and the date. Those details make the result reproducible. A report that says only that data was downloaded cannot be checked later. `incident_events.json`, `mapping_register.json`, and the evidence folder are the inputs you will refer back to during verification. Keep them unchanged after the first run so that a difference in output has a clear cause.

## Tools

A text editor for JSON files. Python 3.9 or later for the validation script. ATT&CK Navigator in a lab browser if you want to view the generated layer. The official Enterprise v20.1 STIX bundle if you want to validate identifiers locally. No security agent, SIEM, or production system is involved.

Each tool has one job. A text editor creates inputs, Python processes them, and a browser only displays a finished view. Keeping the roles separate makes errors easier to locate: a syntax error belongs to the editor stage, a logic error to the script stage, and a display error to the browser stage. Do not add a tool unless you can name the question it answers. Extra tooling in a lab usually adds setup time without adding evidence.

## Dataset or Sample Configuration

The dataset is a fictional intrusion at a company named Northstar Labs. Seven events describe a user opening a message, a scripting interpreter starting, account enumeration, a sensitive file read, an outbound connection, a staged archive, and a backup deletion. All addresses and host names are invented. The events use identifiers T1566, T1059, T1087, T1003, T1071, T1560, and T1490. Each identifier is verified in the official v20.1 Enterprise catalog.

The dataset uses synthetic values on purpose. T1566, T1059, T1087, T1003, T1071, T1560, and T1490 are verified identifiers, while the hosts, accounts, and rules are invented. This separation lets you share the result without exposing real information. When you change the data for a second run, change only one field at a time so that you can explain the difference. A dataset that is too small will hide edge cases; a dataset that is too large will slow review. The size here is chosen for teaching, not for production measurement.

## Step-by-Step Procedure

1. Read `incident_events.json` from top to bottom. Do not map anything yet. Write a one-sentence summary of what happened.
2. For each event, copy the observation into `mapping_register.json` without using a technique name. Use the exact field values from the event.
3. Choose a tactic for each observation. If two tactics fit, record both and explain why one is primary.
4. Search the official technique list for two candidates per observation. Write both candidates in the register.
5. Compare the behavior description of each candidate with the observation. Choose one and write the rejection reason for the other.
6. Assign a confidence value. Write the evidence that supports the value.
7. Ask a colleague to challenge at least two entries. Record the challenge and your response.
8. Run the validation script to check that every technique identifier exists in the local v20.1 bundle.
9. Generate a small Navigator layer from the register. Open it in Navigator and confirm that the techniques appear in the expected columns.
10. Write a short conclusion that states what the mapping supports and what it does not prove.

The steps are ordered because later steps depend on earlier decisions. Skipping a written rule definition makes the report uninterpretable. Skipping peer review leaves assumptions unchallenged. Work in order and write a short note after each step that states what you decided and why. If you must leave the lab midway, note the last completed step so that you can resume without guessing which artifacts are final.

## Commands and Code

The sample event file and the validation script are shown below. Both use synthetic data and no secrets. Mark all results NOT_TESTED until you execute the steps yourself.

Sample `incident_events.json`:

```json
[
  {"event_id": "EVT-001", "host": "LAB-WS-01", "user": "synthetic.user", "observation": "mail client opened an attachment and started a script interpreter", "time": "2026-11-27T09:12:00Z"},
  {"event_id": "EVT-002", "host": "LAB-WS-01", "user": "synthetic.user", "observation": "script interpreter listed local account names", "time": "2026-11-27T09:12:04Z"},
  {"event_id": "EVT-003", "host": "LAB-WS-01", "user": "synthetic.user", "observation": "process opened a handle to a sensitive credential store", "time": "2026-11-27T09:12:09Z"},
  {"event_id": "EVT-004", "host": "LAB-WS-01", "user": "synthetic.user", "observation": "outbound HTTPS connection to a rare destination", "time": "2026-11-27T09:12:15Z"},
  {"event_id": "EVT-005", "host": "LAB-FS-02", "user": "synthetic.user", "observation": "many documents read and combined into an archive", "time": "2026-11-27T09:14:00Z"},
  {"event_id": "EVT-006", "host": "LAB-FS-02", "user": "synthetic.user", "observation": "backup catalog deletion command executed", "time": "2026-11-27T09:15:00Z"}
]
```

Validation script `validate_mapping.py`:

```python
import json
from pathlib import Path

register = json.loads(Path("mapping_register.json").read_text(encoding="utf-8"))
bundle = json.loads(Path("enterprise-attack-20.1.json").read_text(encoding="utf-8"))
valid = set()
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern" or obj.get("revoked"):
        continue
    for ref in obj.get("external_references", []):
        if ref.get("source_name") == "mitre-attack":
            valid.add(ref["external_id"])

for entry in register["entries"]:
    tid = entry["primary_technique"]
    status = "OK" if tid in valid else "UNKNOWN OR REVOKED"
    print(entry["event_id"], tid, status)
```

The script reads the register and the official bundle. It builds a set of active technique identifiers, then prints each mapped identifier with a status. It does not modify files and it makes no network calls. The `run_notes.txt` file should record the bundle file name and the date of the run.

Code in this lab is deliberately small. Read it before running it and predict the output. Then run it and compare. A mismatch between prediction and result is a learning opportunity; investigate the inputs before changing the code. The code uses no secrets and makes no network calls. Keep a copy of the exact script you ran with the output, because a report is only reproducible when both are preserved together.

## Expected Results

You should produce six register entries. Reasonable primary techniques are T1566 for the first event, T1059 for the second, T1003 for the third, T1071 for the fourth, T1560 for the fifth, and T1490 for the sixth. Alternative candidates may include T1087 for account enumeration and T1486 for the impact preparation. Different choices are acceptable when the rejection reason is sound. The validation script should print OK for every verified identifier. If you deliberately insert an invalid identifier, it should print UNKNOWN OR REVOKED. Treat all output as illustrative until you run the script.

Expected results are a target, not a script to copy. If your result differs, check the inputs and the evidence rule first. A difference may be correct if you chose a different but defensible mapping or threshold. Record the difference and the reason instead of forcing the output to match. A result that matches perfectly is still worth questioning: confirm that the script did not simply restate the input.

## Technical Explanation

The ordering of events resembles an intrusion, but the matrix is not a timeline. The mapping exercise matters because each technique suggests different telemetry. Execution requires process creation. Credential access requires sensitive handle telemetry. Collection requires file access and archive creation. Backup deletion requires recovery log review. A team that maps only the last event will focus on impact and miss the earlier opportunities for detection. The register makes the chain visible and reviewable.

Explanation connects the artifact back to the model. technique mapping from incident evidence is useful only when the reasoning behind each field is visible. Name the data component or the evidence rule that supports each claim. A reader who can follow that chain can review the work. A reader who cannot will trust a color or a number without understanding it. That is the same failure mode seen in real coverage reports, which is why the habit matters here.

## Verification

Check four things. First, every entry has a direct quote from the event file. Second, every entry has a rejected alternative with a reason. Third, every confidence value has a supporting reason. Fourth, the validation script reports no unknown identifiers. If any check fails, revise the register and re-run the validation. Keep the original version so that the revision history is visible.

Verification is different from repetition. Running the same script twice proves determinism, not correctness. Correctness needs an independent check: inspect a raw record, ask a colleague, or compare with an official source. Keep the verification notes with the artifact so that a later reviewer can see what was checked. State explicitly which checks passed and which were not performed; silence about an unchecked item is easy to misread as success.

## Troubleshooting

If the script reports FileNotFoundError, confirm that both JSON files are in the working folder. If it reports a JSON parse error, remove trailing commas from the edited register. If every identifier is reported as unknown, you may have loaded a different STIX bundle; confirm that the file is the Enterprise collection for v20.1. If a mapping is disputed, return to the raw event and agree on the observation before debating the technique.

Troubleshoot from the input forward. Check the file name, then the file format, then the field names, then the logic. Changing the logic first hides input errors. Write down each attempted fix and its result. That record prevents repeated attempts and helps a colleague who inherits the lab. If a fix requires changing an official identifier or a rule definition, stop and review the assumption instead of applying a quick patch.

## Security Considerations

Use only synthetic data. Do not import real incident records, customer names, or credentials into the lab. The register is a teaching artifact; a real incident register may be subject to legal hold and access restrictions. The script reads local files only and does not exfiltrate data. If you open Navigator in a browser, use a normal lab profile and do not paste internal data into hosted services.

Even a lab has boundaries. Synthetic data keeps the exercise safe, but the habits matter: use a normal account, avoid real secrets, and do not paste internal information into a hosted tool. These habits transfer to real work, where the same shortcuts cause real incidents. If you would not put a value in a public shared document, do not put it into a lab artifact that you may later share.

## Cleanup

Close the browser tab used for Navigator. Keep the lab folder as a study artifact, or delete it if it is no longer needed. Remove any temporary copies of the incident events from the system clipboard. If you downloaded the STIX bundle, keep it read-only for future labs. Do not leave a validation script pointing at a production directory.

Cleanup is a control, not housekeeping. Leaving a script pointed at the wrong directory or a view containing real names creates a future error. Remove temporary artifacts, keep the reproducible set, and record where the final files live. A colleague should be able to rerun the lab from your notes. Delete any output you created only to test a failure case, because a failing artifact can be mistaken for a real result.

## Review Questions

1. Why is an observation kept separate from an interpretation?
2. What is the value of recording a rejected alternative technique?
3. Which data component would be required to confirm the credential access event?
4. Why does the matrix order not prove that the events happened in that order?
5. What does a high-confidence mapping allow you to claim, and what does it not allow?

Use the questions aloud. Answering in a sentence reveals gaps that silent agreement hides. If an answer depends on a term you cannot define, return to the linked note. The purpose is not a perfect score. It is a clear statement of what you can and cannot claim from the lab. Write your shortest answer for each question at the end of `run_notes.txt` and compare it with the expected result section.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — official catalog. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — tactic identifiers and descriptions. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — technique identifiers and behavior descriptions. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — v20.1 release date. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data](https://github.com/mitre-attack/attack-stix-data) — official data repository. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) — official layer tool. Accessed 2026-11-27.
- [OASIS STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — data format specification. Accessed 2026-11-27.

References are the source of truth for identifiers and versions. The links above are official MITRE or standards sources and were accessed on 2026-11-27. When you quote a number from the lab, name the version and the source. An unattributed number will be wrong sooner or later. If a linked page has moved, search the official site for the current page rather than citing a copy hosted elsewhere.
