---
title: Password Audit Report Template
aliases:
  - Password Audit Report Template
  - Hash Audit Report Template
tags:
  - template
  - report
  - password
  - hashcat
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Audit Report Template

> [!info]+ Key idea
> A password audit report records a controlled recovery exercise against generated hashes, proves which hashes were recovered and how, assigns severity with a written rationale, recommends stronger storage and policy, and keeps command details in the appendix. This template supplies that structure with scope, methodology, findings with evidence, severity, remediation, and appendix.

> [!warning]+ Authorized scope
> Use only hashes you generated yourself for the exercise. Never use real password dumps, leaked databases, or credentials from any live account. Never publish recovered values outside the lab, and keep dummy credentials only.

## 1. Purpose of this template

Password auditing is easy to do badly. A learner can run a recovery tool, get a result, and conclude something dramatic that the evidence does not support. A report forces discipline. It states what hashes were tested, which attack mode was used, how long it ran, what was recovered, and what that result actually means for password storage.

This template requires the six report parts: scope, methodology, findings with evidence, severity with rationale, remediation, and appendix. It adds an executive summary and limitations. For password work, evidence means the hash format identifier, the tool and mode, the wordlist or rule set origin, the runtime, and the recovered count. Without those details the result cannot be interpreted or repeated.

The report also teaches an important distinction: recovery of a generated hash demonstrates that a chosen password is weak against a known attack. It does not prove that any real user's password is weak. The language of the report must preserve that distinction in every section.

## 2. When to use this template

Use this template after a Hashcat or John the Ripper lab that uses generated test hashes. It fits exercises in hash identification, attack mode selection, dictionary and rule based recovery, and comparison of hash algorithms. Use [[Vulnerability-Assessment-Report-Template]] when the finding is a system weakness rather than a password property, and [[Tool-Comparison-Template]] when comparing the two recovery tools rather than reporting results.

Do not use this template for a live credential test, a real incident, or any work involving leaked data. Do not use it for a lab procedure, which uses [[Practical-Lab-Template]].

## 3. The template structure

The block below is a complete worked skeleton using generated hashes only. Keep the required headings in a real report.

```text
# Password Audit Report: generated test set A

## 1. Executive Summary
A controlled recovery exercise was run against a set of hashes generated for
this lab. Of ten generated hashes, six were recovered using a dictionary and
rule attack. No real credential or leaked data was used at any point.

## 2. Scope
Evidence: test-set-A.txt, ten hashes generated during the lab.
Hash types: SHA-256 based examples created for teaching.
Excluded: real accounts, live systems, leaked databases, and public hash sets.
Environment: offline Ubuntu 24.04 lab VM with no network required.
Window: 2026-11-25 18:00 to 18:20 lab time.
Permission: lab exercise sheet LABS-17 signed by the instructor.

## 3. Methodology
Step 1: identify the hash format from its structure and confirm the tool mode.
Step 2: build a small wordlist from lab vocabulary and generate variants with a
rule set.
Step 3: run a dictionary and rule attack with Hashcat 6.2.x in a CPU only lab
configuration.
Step 4: record recovered hashes, runtime, and tool status output.
Tools and versions: Hashcat 6.2.x, John the Ripper for cross check.
Data source: a wordlist created for this exercise, not a leaked collection.

## 4. Findings and Evidence
H-01: Six of ten generated hashes were recovered in under two minutes.
Evidence: Hashcat status output shows six recovered hashes. The command line,
mode number, and wordlist path are in Appendix A.
H-02: Four generated hashes were not recovered with the chosen wordlist.
Evidence: the restore file and final status show four remaining. Appendix B.
H-03: Short lowercase passwords were recovered faster than longer variants.
Evidence: timing difference between two groups in the generated set. Appendix C.

## 5. Severity and Rationale
H-01: Medium. Rationale: the result shows that short, common generated passwords
fall quickly to a rule based attack. Severity would be high if these were real
account hashes with a fast hash function.
H-02: Informational. Rationale: non-recovery with one wordlist does not prove a
password is strong. It only proves this attack did not succeed.
H-03: Low. Rationale: length and unpredictability are known factors in resisting
dictionary attacks. This finding describes a property of the generated set.

## 6. Remediation
Use a slow, salted password hashing scheme such as Argon2id or bcrypt in real
systems. Enforce minimum length and screen new passwords against a breached
password list maintained by the organisation. Require multi factor authentication
where available. Verify by re-running the audit on a newly generated set with
longer passwords and comparing recovery counts.

## 7. Limitations
The exercise uses generated hashes and a small wordlist. Hardware was a CPU only
lab VM, so timings are not representative of dedicated hardware. Results apply
only to this test set.

## 8. Appendix
Appendix A: exact Hashcat command with mode number and wordlist path.
Appendix B: final status output and restore file name.
Appendix C: generated hash set description with the plain values sealed in the
lab evidence folder.
Appendix D: command list with timestamps.
```

## 4. How to fill each section

### 4.1 Executive summary and scope

The summary states the number of hashes, the number recovered, the attack used, and the safety boundary. Scope names the evidence file, the hash types, the exclusions, and the offline environment. Be explicit that the hashes were generated for the lab and that no real account or leaked database was involved. If the exercise used a prepared hash set supplied by the instructor, say so and confirm that it contains only generated values.

### 4.2 Methodology

Describe the four steps in order: identify the format, choose the mode and wordlist, run the attack, and record the result. Explain how the format was identified from structure and why the chosen tool mode matches it. Name the tool version, the hardware context, and the data source for the wordlist. Never write that a wordlist came from a leaked collection. A generated wordlist built from lab vocabulary is sufficient for teaching and keeps the exercise clean.

### 4.3 Findings and evidence

Each finding states a measurable result and points to evidence. Record the recovery count, the tool status, the mode number, and the runtime. Findings about timing must name the groups being compared. Findings about non-recovery must be worded carefully: the attack did not succeed, which is not the same as the password being strong. Keep plain text passwords out of the body of the report; if they must be retained as evidence, store them in the lab evidence folder and say so without printing them.

### 4.4 Severity and rationale

Severity in a password audit refers to the strength of the storage and the passwords in the generated set, not to a real breach. Use the domain scale and explain the factor. A fast hash with short generated passwords is medium in this lab but would be high in a real system. State what would change the rating, such as a slow salted hash or longer generated values. Never imply that a recovered value belongs to a real person.

### 4.5 Remediation, limitations, and appendix

Remediation covers storage and policy: use a slow salted scheme, enforce length, screen against known weak passwords, and add multi factor authentication. Include a verification step, such as generating a new set with longer passwords and repeating the exercise. Limitations cover the small wordlist, CPU only hardware, and the generated nature of the data. The appendix stores the command, status output, restore file name, and a description of the generated set.

## 5. Worked example

The skeleton above shows how to report a successful recovery without overstating it. H-01 gives the count and conditions and ties them to a command in the appendix. H-02 refuses to equate non-recovery with strength. Remediation proposes storage and policy changes plus a way to verify them. That balance is the model to copy.

When you adapt the example, keep the numbering consistent with the password domain's own notes and link to the tool notes for syntax. If you compare Hashcat with John the Ripper, report each run separately in the appendix and keep the comparison in [[Tool-Comparison-Template]] rather than duplicating it here.

A short Mermaid flowchart can show the audit workflow in the methodology section. Keep labels quoted and free of semicolons.

```mermaid
flowchart TD
    n18["Generate test hashes"] --> n19["Identify format"]
    n20["Identify format"] --> n21["Choose mode and wordlist"]
    n22["Choose mode and wordlist"] --> n23["Run recovery"]
    n24["Run recovery"] --> n25["Record evidence"]
```

## 6. Common mistakes to avoid

The most serious mistake is using a real or leaked hash set. The second is implying that a generated result says something about real users. A third is omitting the tool mode, wordlist source, or runtime, which makes the result meaningless. A fourth is treating non-recovery as proof of strength. A fifth is printing recovered plain text passwords in the body of the report. Finally, do not claim hardware performance you did not measure.

## 7. Safety and ethics reminder

Put the authorized scope statement at the top and repeat the rule that all hashes were generated. Remind the reader that recovered values are dummy data and must not be reused on any live account. Keep evidence files in a limited access folder and delete them after the exercise. Where the report discusses weak passwords, pair the finding with remediation. Link to [[Practical-Lab-Template]] for the lab and to [[Tool-Comparison-Template]] for tool selection.

## Reporting recovery results without overstating them

A recovery count is only meaningful when the conditions are recorded. State the hash format, the tool and mode, the wordlist source, the rule set, the runtime, and the hardware context. A result of six recovered hashes in two minutes on a CPU only lab VM says something about those generated passwords under those conditions. It does not predict performance on a GPU, and it says nothing about other hash sets. Writing the conditions beside the count prevents the most common misreading of a password audit.

Non-recovery needs just as much care. When a generated hash is not recovered, the correct statement is that the chosen attack did not recover it. It is not correct to say the password is strong. A different wordlist, a rule set, or a longer run might succeed. This distinction matters because a learner can otherwise draw false comfort from a failed attack. Record the restore file or final status as evidence that the attempt actually finished rather than being stopped early.

The severity section should describe the storage design and the generated password choices, not a real breach. A fast unsalted hash with short generated values is a useful teaching example of weak storage. In a real system, a slow salted scheme such as Argon2id or bcrypt raises the cost of an attack substantially. A salt is a random value added to each password before hashing so that identical passwords produce different hashes. Explain that term the first time it appears. Pair every finding with a policy recommendation that a defender can apply and verify, such as a minimum length or screening against known weak passwords.

## Pre-save validation checklist

Confirm Scope states that all hashes were generated and that real credentials and leaked data are excluded. Check that Methodology records the format, mode, wordlist source, and hardware. Verify that findings include counts, runtime, and evidence pointers and that non-recovery is worded carefully. Check that severity entries have a rationale tied to the lab context and that remediation includes a verification step. Confirm plain text values are not in the body and that every reference ends with Accessed 2026-11-25.

## References

- Hashcat documentation — Hashcat Project, current. https://hashcat.net/wiki/. Accessed 2026-11-25.
- John the Ripper documentation — Openwall, current. https://www.openwall.com/john/doc/. Accessed 2026-11-25.
- NIST SP 800-63B Digital Identity Guidelines Authentication — NIST, current. https://pages.nist.gov/800-63-3/sp800-63b.html. Accessed 2026-11-25.
- OWASP Password Storage Cheat Sheet — OWASP, current. https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html. Accessed 2026-11-25.
- RFC 9106 Argon2 Memory Hard Function — IETF, 2021. https://www.rfc-editor.org/rfc/rfc9106. Accessed 2026-11-25.
- OWASP Cheat Sheet Series — OWASP, current. https://cheatsheetseries.owasp.org/. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- MITRE ATT&CK Brute Force — MITRE, current. https://attack.mitre.org/techniques/T1110/. Accessed 2026-11-25.
