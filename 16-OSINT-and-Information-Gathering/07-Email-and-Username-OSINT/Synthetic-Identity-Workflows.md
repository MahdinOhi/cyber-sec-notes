---
title: Synthetic Identity Workflows
aliases:
  - Lab Persona Workflows
  - Synthetic Personas for OSINT Practice
tags:
  - osint
  - email
  - ethics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Synthetic Identity Workflows

> [!info]+ Key idea
>
> A synthetic identity is a persona created only for a lab. It lets a student practise email and username OSINT without targeting a real person. Every exercise in this module should start from an owned or synthetic identity.

Learning OSINT requires practice. Practice on real people causes harm and can break the law. The safe alternative is a synthetic persona. A synthetic persona has a name, an address, a handle, and a set of public artefacts that you control. You can publish pages, register for lab services, and then investigate the footprint you created.

This note explains how to build and use a persona. It does not help with impersonation of a real person. It does not provide ways to avoid service terms or to create accounts for deception.

## Fundamentals

### What a synthetic identity is

A synthetic identity is a set of identifiers that does not correspond to a real person you are targeting. It may use a fictional name and a reserved domain. It exists in a lab environment. You control the artefacts that reference it.

A synthetic identity is different from a fake account used to deceive. The difference is purpose and consent. A lab persona is used for training with public, owned, or authorised material. It is not used to gain trust, to bypass a platform rule, or to contact real people.

### Why it matters

A persona solves three problems. It gives you a target that you can investigate without privacy concerns. It gives you a ground truth, because you know which artefacts you created. It gives you a repeatable exercise, because you can add or remove artefacts and observe the effect.

Ground truth is especially valuable. When you find a hit, you can check whether it is one you planted. When you get a false positive, you can see why. That feedback is hard to get with a real subject.

### Boundaries

- Use reserved domains such as `example.com`, `example.org`, `example.net`, and `.test`.
- Use a lab email account you control, not a personal address.
- Do not use the name or photograph of a real person.
- Do not register on a public service if its terms forbid synthetic accounts.
- Do not use the persona to contact real people.

> [!warning]+ No impersonation
>
> A synthetic persona must not copy a real person's name, image, biography, or qualifications. Use original fictional details.

```mermaid
flowchart TD
  A["Define the learning goal"] --> B["Create fictional name and handle"]
  B --> C["Create owned lab address"]
  C --> D["Publish owned artefacts"]
  D --> E["Run the OSINT workflow"]
  E --> F["Compare findings with ground truth"]
  F --> G["Delete artefacts at cleanup"]
```

The workflow ends with cleanup. A lab persona should not persist after the exercise.

## Technical Internals

### Choosing reserved domains

RFC 2606 reserves `example.com`, `example.org`, and `example.net` for documentation. RFC 6761 reserves `.test` for testing. These names will not route to a real person's mailbox. They are ideal for examples. For a hands-on lab with DNS records, use a domain you own and keep it isolated from production.

A documentation address block also exists. RFC 5737 reserves IPv4 ranges for documentation. RFC 3849 reserves an IPv6 range. Use those addresses in records and sample outputs.

### Naming the persona

Choose a name that is clearly fictional. Avoid a name that matches a real person in your context. Use a handle with enough length to be distinctive, such as `osintlab2026`. Long handles reduce accidental collisions. Record the handle, the display name, and any variants in a persona sheet.

Do not use a generated photograph of a real person. If an avatar is needed, draw a simple icon or use a geometric shape. Keep it clearly synthetic.

### Persona artefacts

Useful artefacts include a lab webpage, a short biography, a public code repository profile, a document with a contact address, and a DNS record at a domain you own. Each artefact is a clue that you can later find. Plant a small number. Too many artefacts make the exercise unrealistic.

Keep a manifest that lists every artefact and where it was placed. The manifest is ground truth. At the end of the exercise, compare the findings with the manifest. Count true hits, missed hits, and false positives.

### Account separation

Use a dedicated browser profile for the persona. Use a password manager entry for any lab credential. Never reuse a personal password. Do not attach a personal phone number for recovery. If a service requires a phone number, skip that service and use a local mock instead.

Separation protects both the lab and the student. It prevents personal cookies from linking the research session to a real identity. It also prevents a lab account from taking over a personal account if a password is reused.

## Verification and Analysis

### Checking that the persona is safe

Before starting, check three things. Confirm that no artefact includes a real person's details. Confirm that the domain is reserved or owned. Confirm that the persona does not claim a real role or qualification. If any check fails, change the persona.

### Interpreting findings

When the workflow finds an artefact you planted, mark it as a true hit. When it finds something you did not plant, treat it as a false positive unless you can explain it. A false positive with a distinctive handle is a useful lesson. It shows how noisy real handle searches can be.

When the workflow misses a planted artefact, examine why. The page may not be indexed. The address may be obfuscated. The platform may require a login. Record the cause. That record is more valuable than the hit itself.

### Confidence with a known ground truth

Because you know the artefacts, you can calibrate confidence. A bare handle match should still be low confidence. A handle plus a planted link should be high confidence within the lab. Do not let ground truth encourage overconfidence in real cases. The lab is easier than reality because the persona is distinctive.

## Practical Implementation

### Objective

Create a persona sheet and a small artefact set for a lab exercise. No external account registration is required.

### Dependencies

Use a text editor and a local directory. No installation is required.

### Persona sheet template

```text
Persona: OSINT Lab Student
Handle: osintlab2026
Email: lab.user@example.test
Domain: example.test (reserved per RFC 2606 and RFC 6761)
Artefacts:
  1. local page /notes/about.md
  2. local document /docs/profile.txt
Purpose: email and username OSINT practice only
Cleanup date: recorded by student
```

The template records the minimum needed for a lab. The address uses a reserved domain. The artefacts are local files. The purpose statement prevents scope creep.

### Generating a persona manifest with Python

```python
from pathlib import Path

MANIFEST = {
    "handle": "osintlab2026",
    "address": "lab.user@example.test",
    "files": ["notes/about.md", "docs/profile.txt"],
}

def write_manifest(root):
    """Write a persona manifest into a lab directory."""
    path = Path(root) / "persona-manifest.txt"
    lines = [f"{key}: {value}" for key, value in MANIFEST.items()]
    path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return path

print(write_manifest("./lab"))
```

The code writes the manifest to a local directory. It uses only the standard library. The output is illustrative because no directory was created here. The manifest supports the later comparison between findings and planted artefacts.

### Exercise sequence

1. Create the persona sheet.
2. Create two or three local artefacts.
3. Run the exposure check from [[Public-Email-Exposure]].
4. Run the handle check from [[Username-Reuse]] against a fixed local list.
5. Compare results with the manifest.
6. Record true hits, misses, and false positives.
7. Delete the lab directory at cleanup.

### Common errors

A handle that is too short produces collisions. A domain that is not reserved risks touching real infrastructure. A persona detail copied from a real profile becomes impersonation. A lab account registered with a personal address breaks separation. Fix each before the exercise begins.

## Advanced Considerations

### Automation limits

A persona is small by design. Do not scale it into a network of fake profiles. Large synthetic networks can be mistaken for real coordinated activity. They can also violate platform terms. Keep one persona and a handful of local artefacts.

### Researcher privacy and OPSEC

The persona is a privacy tool. Use it consistently. Do not switch between a personal and a persona identity in the same browser session. Do not reuse an avatar across the two. When a lab requires an external service, use a research profile and read its terms first.

### Legal and ethical limits

A synthetic identity is not a licence to deceive. Do not use it to bypass a platform rule, to test a third party's controls, or to contact someone. Do not attach it to a real organisation's name. If a service forbids automated or synthetic accounts, use a local mock instead.

### Defensive value

Building a persona teaches you what an attacker can see. After you plant a page, search for it. You will learn how little is needed to connect an address to a handle. That insight helps you advise others on reducing their own footprint.

### Connecting to the rest of the module

Every practical note in this module assumes a synthetic identity. See [[Public-Email-Exposure]], [[Username-Reuse]], [[Public-Account-Discovery]], [[Breach-Notification-Services]], and [[Email-Verification-Limits]]. The labs [[Synthetic-Email-Domain-Lab]], [[Email-Auth-Records-Lab]], and [[Username-Reuse-Lab]] use the same approach. Ethics guidance is in `01-OSINT-Fundamentals/`.

### Designing the exercise around ground truth

A good lab has a question. Examples include whether an exact address search finds a planted page, or whether a handle check finds an account you created. Write the question first. Then plant only the artefacts needed to answer it. A lab with too many artefacts becomes a scavenger hunt. A lab with too few produces no useful signal.

Ground truth is the manifest of planted artefacts. Compare findings with the manifest after the run. Classify each result as a true hit, a missed plant, or a false positive. A true hit is a found artefact that is in the manifest. A missed plant is an artefact in the manifest that was not found. A false positive is a found artefact that is not in the manifest. These three counts tell you more than a simple success or failure.

Record the method used for each search. If a planted page was missed because it was not indexed, note that. If a false positive appeared because of a common handle fragment, note that. The method note is what makes the exercise educational. It turns a personal result into a lesson about tool behaviour.

### Managing the persona lifecycle

A persona has four stages. It is created, used, reviewed, and retired. At creation, record the purpose and the artefacts. During use, keep all activity inside the lab. At review, compare findings with the manifest. At retirement, delete local files, remove any public artefacts you control, and close any lab accounts you created.

Retirement matters. A persona that is left behind can be mistaken for a real identity. It can be picked up by a scraper and indexed. It can be confused with a future persona. A short cleanup checklist prevents that. Keep the persona sheet in an archive only if you need to document the exercise. Remove credentials from the password manager.

If a service does not allow account deletion, avoid that service in the first place. Use a local mock instead. This is a reason to prefer local artefacts over external registrations.

### A worked lab session

A student creates the persona `osintlab2026` with the address `lab.user@example.test`. They write two local files. The first is a short biography that includes the address. The second is a profile page with the handle. They do not register on any external site. They run an exact phrase search in a local index they built from their own files. The search finds both files.

They then add a third file that mentions a variant handle with an underscore. The search for the exact handle misses it. They record this as a missed artefact. They add a fourth file from a different persona that uses a similar handle. The search finds it as a false positive. They record why. The final report states that exact matching works well for planted strings and misses variants, and that similar handles create noise.

The student then deletes the lab directory. The report contains no real personal data. It can be shared as a teaching example.

### Lab versus real targets

| Property | Synthetic lab | Real investigation |
|---|---|---|
| Ground truth | Known | Unknown |
| Consent | Controlled by you | Usually absent |
| Distinctiveness | High | Often low |
| False positive rate | Low | High |
| Cleanup | Possible | Not possible |
| Ethical risk | Minimal | Significant |

The table explains why the lab is easier. A student should not carry confidence from the lab into a real case. A distinctive handle that worked in the lab will not work on a common name. A high-confidence lab result depends on a manifest. Real work has no manifest.

### Common mistakes and corrections

The first mistake is using a real person's details in a persona. The second is registering a synthetic account on a service that forbids it. The third is reusing a personal password. The fourth is keeping the persona active after the lab. The fifth is treating lab confidence as real-world confidence.

Correct the first by writing original fictional details. Correct the second by using local mocks. Correct the third with a password manager entry that is unique to the lab. Correct the fourth with a cleanup checklist. Correct the fifth by writing a limitation statement in every lab report.

### Extended worked example with DNS records

A more advanced lab uses a domain the student owns. The student creates a subdomain for lab use, such as `lab.example-owned.test` in a local zone that they control. They publish a synthetic TXT record that contains the persona handle. They publish a local web page that lists the persona address. They generate a conceptual SPF record that authorises a documentation address block. They do not send real mail.

The exercise then asks the student to find the artefacts using only public-style methods. They query the local DNS zone with `dig` pointed at their own authoritative server. They search their local page set for the address. They compare results with the manifest. Because they control the zone, they can change one variable at a time. They can remove the TXT record and see how the workflow changes. That is a controlled experiment.

The student records each command and its result. They mark the output as illustrative because it came from a local lab rather than a public target. They note that the same commands could be pointed at a public domain, but that they will not do so for a persona that is not authorised. The discipline of staying local is part of the lesson.

### Handling false positives in a lab

Even a distinctive handle can produce false positives. A word in a filename may match. A generic token in a configuration file may match. A copied template may include the same placeholder. When a false positive appears, record the exact string and the reason. Then adjust the search rule. A narrow rule that misses a plant is usually better than a broad rule that floods the notebook.

False positives teach an important lesson about real work. A search result is not an answer. It is a candidate that needs review. A student who learns this with a safe persona is less likely to overclaim with a real target.

### Documentation and reporting the lab

A lab report should contain the question, the persona description, the list of artefacts, the methods, the results, and the cleanup statement. It should state that no real person was targeted. It should state that no credentials or private data were collected. It should list true hits, missed plants, and false positives. It should include at least one limitation.

The report can be shared because it contains no private data. That makes it useful for peer review. A classmate can repeat the exercise with a different persona and compare results. The comparison often reveals how much the outcome depends on handle choice and artefact placement.

### Final checklist before starting

Check the domain name against the reserved lists. Check that the name and avatar are original. Check that the handle is distinctive. Check that the browser profile is separate. Check that the password manager entry is unique. Check that the artefact list is small. Check that a cleanup date is written down. If any check fails, fix it before publishing anything. A final review of the manifest against the planned artefacts prevents a stray real detail from slipping into the lab. Keep the checklist short enough that it will actually be used at the start of every exercise. A persona that passes all checks gives a safe target for the workflow in [[Synthetic-Email-Domain-Lab]] and the other labs in this module. A persona is a teaching instrument. It serves its purpose when it lets a learner make mistakes safely and then clean them up completely. Record what the exercise taught, then let the persona go. A useful final line in the notebook states which artefact produced the strongest hit and why. That line turns an exercise into a reusable lesson. It also reminds the learner that ground truth is a privilege of the lab, not something available in real investigations. Carry the habit of listing alternatives into every later report.

## References

- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [RFC 6761 — Special-Use Domain Names](https://www.rfc-editor.org/rfc/rfc6761) — IETF. 2013. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. 2010. Accessed 2026-11-27.
- [RFC 3849 — IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849) — IETF. 2004. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. 2026. Accessed 2026-11-27.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
