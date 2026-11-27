---
title: Learning Guide Open Security Training
module: References and Resources
category: Courses
resource_type: learning-guide
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - learning-guide
  - open-security-training
  - reverse-engineering
  - exploitation
url: https://opensecuritytraining.info/
related_modules:
  - "10-Malware-Analysis/"
  - "06-Operating-System-Security/"
  - "05-Linux-and-Ethical-Hacking-Tools/"
  - "04-Cryptography/"
---

# Learning Guide Open Security Training

> [!info]+ Key idea
>
> This guide prepares a learner for the deep, free classes of OpenSecurityTraining2. It builds architecture, C, assembly, and lab discipline first, then follows one learning path. Every stage produces an artifact and connects to a vault module.

---

## 1. Guide purpose and scope

OpenSecurityTraining2 classes assume a strong base. A learner who starts a reverse engineering class without architecture knowledge will fail for reasons unrelated to the subject. This guide removes that failure mode.

The program has ten stages. It uses free and open materials throughout. The provider page states that classes are free, materials are open licensed, and self-paced classes can be taken at any time.

Three rules apply.

- Reproduce every example in a dedicated virtual machine.
- Record register, memory, or process values as observed data.
- Do not start a second path before finishing the first.

---

## 2. Prerequisites and preparation

The guide begins before the provider's classes. Required preparation includes the following.

- Familiarity with a Linux shell and a text editor.
- Basic C programming, including pointers and memory layout.
- Ability to read simple assembly instructions.
- A disposable virtual machine with a snapshot.

The vault's `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` and `06-Operating-System-Security/Memory-Protection/` provide the base.

> [!warning+] Isolated analysis host
>
> Use a disposable virtual machine for every class exercise. Do not analyse unknown samples on a host with personal data or an active network connection. Use only samples supplied by the class or synthetic examples.

---

## 3. Resources used

| Resource | Role | Access |
|---|---|---|
| OpenSecurityTraining2 classes and paths | Deep technical instruction | Free, open materials |
| `10-Malware-Analysis/` | Analysis theory and tool context | Local vault notes |
| `06-Operating-System-Security/` | Memory and platform protection theory | Local vault notes |
| `05-Linux-and-Ethical-Hacking-Tools/` | Shell and tool fluency | Local vault notes |
| `04-Cryptography/` | Cryptographic primitives where relevant | Local vault notes |
| [[Hack-The-Box-Academy]] | Earlier practical base if needed | Free tier plus paid |

---

## 4. Overall flow

```mermaid
flowchart TD
  A["Linux shell and tooling"] --> B["C and memory model"]
  B --> C["Assembly and architecture"]
  C --> D["Debugging practice"]
  D --> E{"Choose a path"}
  E -->|Reverse engineering| F["Malware analysis path"]
  E -->|Exploitation| G["Vulnerability hunting path"]
  E -->|Systems| H["Windows or system security path"]
  F --> I["Class projects and lab record"]
  G --> I
  H --> I
  I --> J["Synthesis and next step"]
```

All paths converge on the same lab record and synthesis. Depth matters more than path count.

---

## 5. Stage-by-stage plan

### Stage 1: Linux and tool setup

Goal: build a repeatable lab environment.

- Read `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.
- Create a disposable virtual machine and take a snapshot.
- Install a compiler, a debugger, and a disassembler from official sources.
- Deliverable: an environment note with tool versions and snapshot procedure.
- Checkpoint: can you rebuild the environment from your own note?

### Stage 2: C and the memory model

Goal: understand how data is laid out in memory.

- Write small C programs that use pointers, arrays, and structs.
- Read `06-Operating-System-Security/Memory-Protection/` notes on layout and protections.
- Inspect the compiled result with a debugger.
- Deliverable: a memory layout diagram annotated with observed addresses.
- Checkpoint: can you explain the difference between a stack and a heap variable?

### Stage 3: Architecture and assembly

Goal: read machine instructions without panic.

- Study registers, instruction forms, and calling conventions.
- Disassemble your own small C programs.
- Record each instruction with a plain-English meaning.
- Deliverable: an annotated disassembly of one function.
- Checkpoint: can you trace one function call from entry to return?

### Stage 4: Debugging practice

Goal: control execution and inspect state.

- Set breakpoints, step through instructions, and inspect registers.
- Cause a simple crash deliberately in the lab and find the cause.
- Read the vault notes on memory errors in `06-Operating-System-Security/`.
- Deliverable: a crash analysis with cause, observation, and correction.
- Checkpoint: can you identify the instruction that changed the control flow?

### Stage 5: Choose a path

Goal: select one learning path from the provider.

- Reverse engineering and malware analysis: choose this if analysis and binary understanding are the goal.
- Vulnerability hunting and exploitation: choose this if memory corruption is the goal.
- System security or Windows security: choose this if platform internals are the goal.
- Deliverable: a decision note naming the path and the reason.
- Checkpoint: can you list the skills the path should produce?

### Stage 6: First class

Goal: complete one class before adding another.

- Open the class list and choose an entry-level class in the selected path.
- Read the matching vault note before each lecture.
- Reproduce every exercise in the virtual machine.
- Deliverable: a class log with lecture, exercise, and observation.
- Checkpoint: can you explain one class exercise without the slides?

### Stage 7: Deep practice

Goal: work through the hardest exercises.

- Keep a snapshot before each exercise.
- Record every failure and its cause.
- Do not move to the next exercise until the current one is reproducible.
- Deliverable: a failure log with at least five entries and corrections.
- Checkpoint: can you reproduce an exercise from your own notes two days later?

### Stage 8: Cross-check with the vault

Goal: connect instruction-level detail to security principles.

- Re-read the relevant `10-Malware-Analysis/` or `06-Operating-System-Security/` notes.
- Write a paragraph that explains the class topic at concept level and at instruction level.
- Mark any claim that the class material did not verify.
- Deliverable: a two-level explanation document.
- Checkpoint: can you explain the topic to a beginner without assembly jargon?

### Stage 9: Path completion

Goal: finish the chosen path.

- Complete the remaining classes in the path in order.
- Keep one log per class.
- Review the full path log before moving on.
- Deliverable: a path summary with the three most important lessons.
- Checkpoint: can you state what changed in your reasoning since stage five?

### Stage 10: Synthesis and next step

Goal: decide what to study next.

- Re-read all deliverables.
- Rebuild the environment from your own note without help.
- Choose the next path only after the first is complete.
- Deliverable: a final review and a one-paragraph next-step plan.
- Checkpoint: can you name one topic where your knowledge is now deeper than a tutorial level?

---

## 6. Weekly rhythm

Use two lecture sessions, two lab sessions, and one writing session per week. Deep classes need long uninterrupted blocks. A thirty-minute session is rarely enough to trace a binary.

The provider states that self-paced classes are available at any time. Use that freedom to keep a fixed weekly schedule.

---

## 7. Lab safety and ethics

- Use only supplied or synthetic samples.
- Keep the analysis virtual machine isolated.
- Restore a snapshot after each exercise.
- Do not run a sample on a connected host.
- Do not share sample hashes or contents outside the class context unless permission allows.

The vault's `10-Malware-Analysis/` notes repeat the safe-handling rules. Apply them even to classroom samples.

---

## 8. Deliverables and portfolio

The guide produces eleven artifacts: an environment note, a memory layout diagram, an annotated disassembly, a crash analysis, a decision note, a class log, a failure log, a two-level explanation, a path summary, and a final review.

These artifacts demonstrate original work. They are not certifications. The provider page describes no certificate, and none is claimed here.

---

## 9. Assessment method

Use three checks per stage.

- Recall: answer the checkpoint without notes.
- Reproduction: rebuild or retrace the exercise from your own record.
- Explanation: describe the mechanism at both instruction level and concept level.

If reproduction fails, the environment record is incomplete. Fix the note before continuing.

---

## 10. Adaptations

Shorter route: stages one through four and stage eight form a compact introduction to binary reasoning.

Reverse engineering route: stages one through five with the reverse engineering path, then stages six through ten.

Exploitation route: stages one through five with the vulnerability path, then stages six through ten. Add extra memory protection reading from `06-Operating-System-Security/`.

Systems route: stages one through five with the Windows or system security path, then stages six through ten. Pair with `06-Operating-System-Security/Windows-Security/`.

---

## 11. Limitations and verification notes

- The provider URL, free access, open licensing, self-paced model, and path names were verified on 2026-11-27.
- Class titles, durations, lab formats, and certificate rules are `not verified`.
- The stage order is this guide's design, not an official provider curriculum.
- Tool commands and versions are environment-specific. Record your own versions.
- No class material is reproduced here.

---

## Common failure modes and fixes

- Failure: the learner cannot reproduce an exercise two days later. Cause: no written record of tool versions and register values. Fix: complete the lab record format before leaving the virtual machine.
- Failure: an example fails on a different compiler. Cause: version drift. Fix: keep one environment for a whole path and note every version.
- Failure: a deep class feels incomprehensible. Cause: missing architecture or C base. Fix: stop and work through stages one through four again.
- Failure: sample analysis is attempted on a connected host. Cause: lab discipline skipped. Fix: restore the snapshot rule and isolate the machine before continuing.
- Failure: two paths are started at once. Cause: interest in both. Fix: finish the first path and keep the second as a note.

## Example four-week calendar

Week one: stages one and two. Produce the environment note and the memory layout diagram.

Week two: stage three. Annotate one function disassembly line by line.

Week three: stage four. Produce the crash analysis with a prediction and a comparison.

Week four: stage five decision and the first class of the chosen path. Write the class log and review the annotated disassembly without notes.

At the end of week four, rebuild the lab environment from the environment note alone. If it fails, fix the note before starting deep classes.

## Detailed checkpoint rubric

Each stage passes at three levels.

- Recall: answer the checkpoint without notes.
- Reproduction: rebuild or retrace the exercise from the written record.
- Explanation: describe the mechanism at instruction level and at concept level.

The instruction-level explanation must name real registers or memory regions. The concept-level explanation must avoid assembly jargon. A learner who can do only one of the two has partial understanding.

## Adapting for different goals

For a malware analysis goal, choose the reverse engineering path and add `10-Malware-Analysis/` labs. Keep samples synthetic or class-supplied.

For an exploitation goal, choose the vulnerability path and add extra reading from `06-Operating-System-Security/Memory-Protection/`. Record every failed exploit attempt.

For a Windows internals goal, choose the system or Windows path and pair it with `06-Operating-System-Security/Windows-Security/`.

For a credential goal, finish one path first. Then use [[Offensive-Security-Courses]] or [[SANS-Courses]] for exam-focused preparation. This provider supplies knowledge, not proof.

## Evidence of progress

Use four measures rather than class count.

- An exercise reproduced from the lab record after two days.
- An annotated disassembly written without the class slides.
- A failure log with at least five hypotheses and corrections.
- A two-level explanation that covers instruction detail and concept.

Review these measures every fourth week. A learner who cannot reproduce an exercise has watched the class rather than worked through it.

## A second worked example: a stack layout exercise

A learner studies how a stack frame is built.

1. Read the memory protection notes in `06-Operating-System-Security/Memory-Protection/`.
2. Predict the order of a local buffer, a saved frame pointer, and a return address.
3. Compile a small function in the lab with symbols enabled.
4. Set a breakpoint at the function entry and record the stack addresses.
5. Step to the return and identify the value used as the return address.
6. Compare the observed layout with the prediction.
7. Write a paragraph that explains why an overflow of the buffer can reach the return address.

The comparison in step six is the learning moment. A wrong prediction identifies a specific false assumption about layout.

## Recovering from a long break

Return to the environment note and rebuild the lab. Then read the last lab record and reproduce one exercise. If both succeed, continue. If the environment fails, fix the note. If the exercise fails, reread the relevant vault note.

Deep technical knowledge decays at the level of detail, not at the level of principle. A short review of records restores detail faster than restarting a class.

## Verification of provider claims

The provider page states free access, open licensing, self-paced study, and the path list. Verify the specific class you plan to take and record its licence terms from its own page.

No certificate rule was stated. Keep `not verified` until an official page gives one. Do not describe a completed path as a certification.

## Final self-check

Before declaring the guide complete, answer five questions without notes.

- Why is a snapshot taken before each exercise?
- What is the difference between an observed register value and an interpretation?
- Why does a hypothesis before the step matter?
- What does a two-level explanation require?
- Which vault module supplies the concept-level explanation of your path?

Write two or three sentences for each. A weak answer identifies the stage to revisit. The two-level explanation from stage eight should answer the second and fourth questions without help.

## Closing portfolio review

Read the eleven deliverables in order. Check that each one records a tool version and an observed value. Replace any sentence that begins with "the class shows" with a sentence that begins with "I observed". A record of observation is reusable; a record of someone else's demonstration is not.

Keep all samples and binaries inside the isolated lab. If a path leads to a certification later, add the verification note as a separate file. Do not rewrite the study record to fit a credential narrative.

## Keeping the guide current

Review this guide every six months. Confirm that classes remain free and that the path names still appear on the provider page. Open the class list and check the entry point for each path you plan to use.

Material licences can differ between classes. Read the licence on the class page before reusing any content. Keep the lab record and two-level explanation methods unchanged. They are study habits, not provider-specific instructions, and they remain valid when a class is updated or replaced. The vault note for the topic is the stable anchor when a class title changes.

## References

- [OpenSecurityTraining2](https://opensecuritytraining.info/) — Accessed 2026-11-27.
