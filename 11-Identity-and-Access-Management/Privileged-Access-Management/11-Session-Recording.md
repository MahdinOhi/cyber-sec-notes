---
title: Session Recording
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - session-recording
  - audit
  - monitoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8
---

# Session Recording

> [!info]+ Key idea
>
> Session recording captures what an administrator did during a privileged session, including commands, output, and often screen activity. It turns privileged access into durable evidence that supports investigation, auditing, and detection. A recording is useful only when it is complete, protected from tampering, and actually reviewed.

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab hosts only. Never record real production sessions in a note, and never include actual captured output containing secrets, personal data, or internal host names in documentation.

## Introduction

Session recording is the practice of capturing a privileged session so it can be reviewed later. It is distinct from ordinary logging. A log records discrete events, such as a sign-in or a policy decision. A recording reconstructs the experience of the session: what the administrator typed, what the system returned, and what appeared on screen.

The primary value is investigation. When an incident is discovered, responders need to know what an administrator did, whether a change was intentional, and whether a session was hijacked. A recording answers these questions far better than discrete logs. The secondary value is deterrence. When people know privileged sessions are recorded, careless and malicious behaviour becomes less likely.

Recording also supports compliance. Many frameworks require accountability for privileged actions. NIST SP 800-53 audit controls and the CIS Controls include expectations around logging and monitoring. A recording that ties actions to a named individual is strong evidence.

Recording is not a substitute for prevention. A recording may show a destructive action after the damage is done. It is also not a substitute for command auditing, which structures commands into searchable events; see `[[25-Command-Auditing]]`. The two are complementary: recording provides context, and command auditing provides searchable structure.

## Background: from terminal logs to full sessions

Early Unix systems recorded terminal sessions with utilities that captured all input and output to a file. These were useful but local, so a privileged user could delete them. Centralized logging improved this by sending events to a remote collector. A remote log survives tampering on the local host.

Graphical remote access created a new problem. A terminal log captures text, but a remote desktop session contains visual actions such as clicking through a configuration wizard. Products began recording screen updates in a compressed format that could be replayed. This gave investigators visibility into graphical tools that produced little useful text.

Modern PAM products combine both approaches. A terminal session produces a searchable transcript, and a graphical session produces a replayable video-like record. Metadata from the session manager ties both to the user, the target, the approval, and the vault retrieval. The trend is toward treating a recording as a security artifact with integrity protection, not merely a debugging file.

## What to record

A useful recording captures several layers.

- Authentication events, including the method used and the result.
- Policy decisions, including approvals and denials.
- Commands entered by the user and output returned by the target.
- Graphical screen updates where the protocol permits.
- Session metadata such as start time, end time, target, and session identifier.
- Administrative events such as credential retrieval and session termination.

Equally important is what not to record. Secrets typed into a privileged session may appear in the transcript. A password reset command may include the new value. A token displayed by a debugging command may be captured. Recording systems need redaction rules that replace sensitive patterns with a marker. Redaction must be tested, because an incomplete rule can turn the recording store into a secondary secret store.

> [!important]+ Recordings are sensitive data
>
> A recording of an administrative session may contain passwords, tokens, customer data, and internal structure. Protect it with access control, encryption, and a defined retention period.

## Architecture of a recording system

The diagram below shows how recording fits into a brokered session.

```mermaid
flowchart TD
  U["Administrator session"] --> B["Session manager broker"]
  B --> C["Command and output capture"]
  B --> G["Screen capture where supported"]
  C --> N["Redaction and normalization"]
  G --> N
  N --> E["Session record assembly"]
  E --> I["Integrity signing"]
  I --> S["Central append-only storage"]
  E --> X["Index for search"]
  X --> Q["Review and alert tools"]
  S --> Q
```

Capture happens at the broker because that is where the traffic passes. Redaction and normalization run before storage so that secrets are removed early. The session record is assembled with a common identifier, then signed so that later changes are detectable. Storage is append-only and central, which means the host running the session cannot erase the evidence. An index supports search, and review tools use both the index and the stored record.

Signing is important because a recording that can be silently edited has little evidentiary value. A hash or signature allows a reviewer to detect tampering. The keys used for signing must be protected separately from the storage system.

## Recording formats and trade-offs

Text transcripts are compact and searchable. They capture commands and output but miss graphical actions. They are also vulnerable to secret leakage if redaction fails. Screen recordings show everything the user saw, which is valuable for graphical tools, but they are large and hard to search. Structured command events are searchable and support analytics but require protocol awareness.

A mature deployment stores more than one form where possible. A transcript supports fast investigation, while a screen recording provides context. Because recordings consume significant storage, retention policies must define how long each form is kept. Short retention for high-volume screen data and longer retention for compact structured events is a common compromise.

## Practical example: a synthetic recording policy

This policy defines recording settings for a lab session. It contains no secrets.

Purpose: express recording scope, redaction, and retention in a reviewable form.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none. The file is plain JSON text.

```json
{
  "policy_id": "PAM-REC-LAB-021",
  "session_types": ["ssh", "rdp"],
  "capture": {
    "commands": true,
    "output": true,
    "screen": true
  },
  "redaction": {
    "enabled": true,
    "patterns": ["password", "token", "api_key", "secret"],
    "replacement": "[REDACTED_SYNTHETIC]"
  },
  "integrity": "signed_hash",
  "storage": "central_append_only",
  "retention_days": 90,
  "review_trigger": "privileged_session_flagged"
}
```

Explanation of the fields. `session_types` lists the protocols covered. The `capture` object enables commands, output, and screen capture. `redaction` names patterns that should be replaced and the marker used. `integrity` requires a signed hash. `storage` requires a central append-only store. `retention_days` bounds how long sensitive recordings are kept. `review_trigger` connects recording to the detection process.

Execution. A lab validator can confirm that redaction is enabled and that retention is not zero. Do not place real captured data in this file.

Expected output format. A validator should print violations such as `redaction: disabled`. No captured output is shown. This example is NOT_TESTED; treat behaviour as illustrative.

Error handling. Missing capture fields must be treated as recording disabled, which should block the session in a strict policy. Malformed JSON must be rejected.

Security considerations. The policy file is not secret but reveals what is captured. Limit read access. The redaction marker must be recognizable during review so that analysts know information was removed.

Limitations. Pattern-based redaction is imperfect. A secret that does not use a listed word may pass through. Mature systems combine patterns with structured knowledge of which commands produce secrets.

Testing. Set redaction to disabled and confirm a validator reports a violation. Set retention to zero and confirm a second violation.

## Practical example: validating a synthetic transcript record

This Python script checks that a transcript record has the fields needed for correlation. It reads no secrets.

Purpose: show how recording metadata can be checked before acceptance into storage.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Validate synthetic session recording metadata."""
import json
import os
import sys

REQUIRED = ("session_id", "user", "target", "started", "ended", "hash", "storage")


def validate(record):
    """Return missing or inconsistent fields in a recording record."""
    problems = [field for field in REQUIRED if not str(record.get(field, "")).strip()]
    if record.get("started") and record.get("ended") and record["ended"] < record["started"]:
        problems.append("ended before started")
    if record.get("redaction_applied") is not True:
        problems.append("redaction not confirmed")
    return problems


def main():
    path = os.environ.get("PAM_RECORDING_RECORD")
    if not path:
        print("Set PAM_RECORDING_RECORD to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        record = json.load(handle)
    problems = validate(record)
    print(f"Problems: {len(problems)}")
    for problem in problems:
        print(problem)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script requires seven metadata fields and checks that the end time is not before the start time. It also requires explicit confirmation that redaction ran. Requiring an explicit flag prevents a silent assumption that redaction happened.

Execution. Create a synthetic JSON record, set `PAM_RECORDING_RECORD`, and run `python3 recording_check.py`.

Expected output format. A count of problems followed by one line per problem. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error.

Security considerations. The metadata file contains no secret values. Do not add recorded commands containing real data to a lab file.

Limitations. The checker validates structure, not the quality of redaction or the strength of the hash. Those require separate review.

Testing. Create a complete record and confirm zero problems. Set `redaction_applied` to false and confirm a finding. Reverse the times and confirm a second finding.

## Security analysis

Assets. Recordings, integrity keys, the index, and access to the review tools are the assets.

Threats. An attacker may disable recording, edit a recording, steal recordings from weak storage, exploit redaction gaps to hide commands, or overwhelm storage with noise. A malicious insider with review access may delete or ignore evidence.

Trust boundaries. Boundaries exist between the broker and the capture component, between capture and redaction, between redaction and storage, and between storage and review. Each boundary must preserve integrity and confidentiality.

STRIDE summary. Spoofing of recordings is addressed by strong identity binding and signing. Tampering is addressed by append-only storage and hashes. Repudiation is directly addressed by recording user actions. Information disclosure is addressed by redaction and access control. Denial of service is addressed by capacity planning. Elevation of privilege is addressed by restricting review and deletion rights.

Residual risks. Redaction can miss secrets. Recordings can be incomplete if capture is disabled for a protocol. Reviewers can fail to notice important events. These risks justify sampling, automated alerts, and periodic testing.

## Common mistakes

Mistake one: storing recordings on the same host as the session manager. A compromise of that host destroys both the session and the evidence.

Mistake two: no redaction. Recordings then become a convenient repository of secrets.

Mistake three: recording everything forever. Retention without limit increases exposure and cost. Define a period based on policy and regulation.

Mistake four: collecting recordings without review. A recording that nobody examines provides deterrence but little detection. Define triggers and assign reviewers.

Mistake five: assuming screen recording replaces command auditing. Graphical records are hard to search at scale; structured command events are still needed.

## Advanced considerations

Behavioral analytics can process structured session events to detect anomalies. A privileged account that suddenly runs commands it has never used, or connects to an unusual target, is worth investigating. Recording provides the context once an alert fires. This combination of structured detection and rich evidence is a strong pattern.

Legal and privacy considerations matter. Recordings may contain personal data from customer systems. Access to recordings should be limited to investigators and auditors with a legitimate need, and retention should match policy. Some jurisdictions restrict monitoring, so legal review is appropriate before deployment.

Integrity verification should be routine. A process that periodically checks hashes of stored recordings detects corruption and tampering. The check should run independently of the storage system.

At scale, indexing becomes the main usability challenge. A recording is only useful if an investigator can find it. Index by user, target, time, session identifier, and flagged commands.

## A synthetic operational scenario

A lab operator performs a maintenance task on a database host. The session is recorded with commands, output, and screen updates. During the session, the operator runs a command that prints a synthetic connection string. The redaction pattern for the word `secret` catches part of it, but the value uses a different label and passes through. A reviewer notices this during a weekly sample and updates the redaction rules. This illustrates why redaction must be tested with realistic synthetic data.

Later, an alert flags an unusual command from the same operator on a different day. An investigator opens the correlated recording, sees the full sequence of commands, and confirms the action was part of an approved change. The recording prevents a false alarm from becoming a prolonged incident. Without it, the investigator would have only isolated log events.

## Audit and compliance view

Auditors ask whether privileged sessions are recorded, whether records are protected from tampering, and whether anyone reviews them. A program that records but never reviews will be judged weak. Define review triggers, document who performs reviews, and retain evidence of the reviews themselves.

NIST SP 800-53 audit controls and the CIS Controls monitoring guidance support this design. A lab demonstration that produces a signed recording, a redaction confirmation, and a review record shows the control end to end.


## Evolution of the control

The development of session recording mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on local terminal logs kept on the target host. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, a privileged user could delete the evidence. Second, graphical actions produced no useful text record. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by central log collectors that survived local tampering. The second generation added screen capture that made graphical tools observable, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with redaction, integrity signing, and indexing of session records. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, recordings are themselves sensitive data. Second, a record that nobody reviews provides deterrence only. Third, integrity protection is what makes a record evidentiary. Together they explain why current guidance emphasizes protected, searchable evidence instead of unprotected raw captures. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside session recording.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Text transcript | Compact and searchable | Misses graphical actions | Terminal sessions |
| Screen capture | Shows everything the user saw | Large and hard to search | Graphical tools |
| Structured events | Detection-ready | Needs protocol awareness | Analytics workflows |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For session recording, the most common combination is a transcript for search plus a screen record for context.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how session recording behaves across a complete task.

1. a lab operator starts a recorded session through the gateway
2. capture begins before the first command is entered
3. a command prints a synthetic connection string and redaction masks the value
4. the record is signed and written to a central append-only store
5. an analyst uses the index to open the record during a later alert

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for session recording rests on three questions. First, how do we know recording was active for the whole session Second, how do we know secrets were removed before storage Third, how do we know the record was not edited afterwards A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include recording policies, redaction test results, signed session records, and review logs. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that recordings exist but no trigger or owner defines who reviews them. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in session recording deployments.

- redaction rules are never tested with realistic synthetic values
- recordings are stored on the session manager host
- retention is unlimited because nobody chose a period
- a failed recording does not prevent the session
- the session identifier is missing from one of the components

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Key takeaways

1. Recording captures commands, output, and screen activity for later investigation.
2. Recordings are sensitive data and require redaction, encryption, and retention limits.
3. Store recordings centrally with append-only semantics and integrity checks.
4. Use a common session identifier to correlate all events.
5. Recording supports investigation and deterrence but does not prevent damage by itself.
6. Define review triggers; unexamined recordings provide little detection value.

## References

- [NIST SP 800-53 Rev. 5: AU-12 Audit Generation](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 8 Audit Log Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/ssh) — OpenBSD project. Accessed 2026-11-27.
- [MITRE ATT&CK: Credential Access Tactic](https://attack.mitre.org/tactics/TA0006/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
