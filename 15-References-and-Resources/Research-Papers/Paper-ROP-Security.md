---
title: Paper Summary - The Geometry of Innocent Flesh on the Bone
module: References and Resources
category: Research Papers
resource_type: paper-summary
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-paper
  - exploit
  - return-oriented-programming
  - memory-corruption
  - peer-reviewed
url: https://doi.org/10.1145/1315245.1315313
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 02-System-Security
  - 08-Penetration-Testing
---

# Paper Summary: The Geometry of Innocent Flesh on the Bone

> [!info]+ Key idea
>
> This paper shows how an attacker can run arbitrary computation on an x86 system without injecting any new code. It reuses short instruction sequences already present in program memory and links them by controlling the stack, defeating non-executable memory defenses.

> [!note]+ Source type
>
> This is a peer-reviewed conference paper. Crossref metadata was checked on 2026-11-27 and confirms the venue, year, pages, author, and DOI. Read the paper through the official publisher landing page. This vault does not host a copy.

---

## Paper Information

| Field | Verified value |
|---|---|
| Title | The geometry of innocent flesh on the bone: return-into-libc without function calls (on the x86) |
| Author | Hovav Shacham |
| Venue | Proceedings of the 14th ACM conference on Computer and communications security (CCS 2007) |
| Event | CCS07, Alexandria, Virginia, USA |
| Year | 2007 |
| Published | 28 October 2007 |
| Pages | 552-561 |
| DOI | 10.1145/1315245.1315313 |
| Publication type | Peer-reviewed proceedings article |
| Verification source | Crossref DOI record, checked 2026-11-27 |
| Status in this vault | ACTIVE |

The subtitle matters. "Return-into-libc without function calls (on the x86)" limits the claim. The paper demonstrates a technique on the x86 instruction set. It is not a universal claim about all processors. A careful citation keeps the subtitle or at least keeps the x86 qualification.

> [!warning+] Authorized use only
>
> The technique described here is studied for defense and for authorized labs. Do not use it against systems without explicit permission. Use an isolated virtual machine or an intentionally vulnerable application. See `AGENTS.md` for the vault's ethical boundaries.

---

## Research Motivation

A common memory-corruption exploit works by injecting shellcode (a small piece of attacker-written machine code) into a program's memory and then redirecting execution to it. Defenses appeared against that pattern. One defense marks memory regions as non-executable (often called NX, No eXecute, or DEP, Data Execution Prevention). If injected code lands in a non-executable region, the processor refuses to run it. Another defense is the stack canary, discussed in `[[Paper-StackGuard]]`.

Return-into-libc was an early answer to non-executable memory. Instead of injecting code, an attacker overwrites a return address so that execution jumps to a function that already exists in a library, such as `system`. The attacker arranges arguments on the stack. This reuses trusted code for an untrusted purpose. The classic form needs a useful function and a valid way to call it.

The problem addressed by this paper is whether the approach can go further. Can an attacker compute arbitrary results when no suitable library function is available? Can the attacker avoid calling whole functions and still perform a chosen sequence of operations? The title's phrase "innocent flesh" refers to code that is already present and seemingly harmless. The paper's position is that small fragments of legitimate code can be combined into harmful behavior.

This motivation is central to modern exploit research. A defense that blocks one pattern often shifts the attacker to another pattern. Understanding the shift is more valuable than memorizing the pattern itself.

---

## Core Contributions

The following claims come from the title, the subtitle, and the established scholarly record of this paper as confirmed by Crossref. Detailed experimental claims should be read in the full text.

1. The paper introduces a technique for executing code without injecting instructions. The attacker reuses instruction sequences that already exist in the target program or its libraries.
2. The technique chains those sequences by controlling return addresses on the stack. Each fragment ends with a return instruction, so the processor moves to the next address supplied by the attacker.
3. The paper demonstrates the approach on x86. The subtitle names the architecture explicitly.
4. The work shows that non-executable memory is not sufficient by itself. If all needed instructions already live in executable memory, the defense has nothing to block.

### Author claims versus own analysis

The claim that these fragments can be combined is the author's result. The claim that this changes the design of defenses is the vault author's analysis. The paper is widely cited as a turning point in exploit research, but this note does not add a citation count or an impact measure. The Crossref record does list a reference count, but that is a metadata field, not a quality judgment, and it changes over time. It is not used here as evidence of correctness.

---

## Technical Methodology

This section explains the general mechanism in beginner-friendly terms. It is educational analysis of the technique named in the verified paper. It is not a reproduction of the paper's exact experiments or a step-by-step exploit recipe.

### The stack and the return address

When a program calls a function, it places a return address on the stack. The return address tells the processor where to continue after the function finishes. When the function executes a return instruction, the processor pops that address and jumps to it. A stack-based buffer overflow (a write that goes past the end of a stack buffer) can overwrite the saved return address. If the attacker controls that value, the processor jumps where the attacker chooses.

### Gadgets

A gadget is a short sequence of instructions ending in a return. The sequence might load a register from the stack, add two registers, or write a value to memory. The key observation is that the attacker does not need to supply these instructions. They already exist somewhere in executable memory. The attacker only needs their addresses.

The paper's title uses geometry as a metaphor. The attacker searches the existing code for useful fragments, much as a geometer searches a shape for useful lines. The fragments are "innocent" because each one performs an ordinary operation in its original context.

### Chaining

Chaining means placing a list of gadget addresses on the stack in the order the attacker wants them to run. The first return sends execution to the first gadget. That gadget performs a small operation and returns. The return consumes the next address on the stack, which sends execution to the second gadget. Repeating this builds a program out of borrowed pieces.

```mermaid
flowchart TD
  A["Overflow a stack buffer"] --> B["Overwrite the saved return address"]
  B --> C["Point to the first gadget"]
  C --> D["Gadget performs one small operation"]
  D --> E["Return instruction reads the next address"]
  E --> F["Next gadget runs"]
  F --> G["Chain performs the chosen computation"]
```

The diagram shows the control flow. The important step is the return instruction. It is the connector that turns separate fragments into one sequence. The diagram does not show specific instructions or offsets, because those depend on the target binary and architecture.

### Why non-executable memory does not stop this

Non-executable memory blocks execution from data regions such as the stack. But the gadgets live in code regions that are already executable. The attacker's data on the stack is only used as addresses and arguments, not as instructions. The processor never executes the stack in this technique. So the defense addresses a different problem.

> [!note]+ Own analysis
>
> The explanation above is written for a learner. It describes the mechanism at a conceptual level. It does not provide a working exploit, payload, or offset. For authorized practice, use a purpose-built lab and follow local rules.

---

## Results

The paper's core reported result is the demonstration that the technique works on x86. The full paper contains the evaluation details. This summary does not claim specific success rates, test programs, or timing figures, because those details are not present in the verified metadata used for this note.

What can be stated from the verified record is the scoped claim in the title. The technique performs return-into-libc style computation without calling functions and is demonstrated on x86. The subtitle is the boundary of the result.

> [!warning]+ Verify before citing details
>
> If a report needs the exact experiments, open the official publisher page or an author-hosted version and record the details there. Do not fill this summary with assumed numbers.

### Own analysis of the result's meaning

The result matters because it changes what a defense must cover. A defense that only prevents code injection leaves code reuse available. A defense that only protects the return address leaves other control-flow data as a target. The practical lesson is layering. Modern systems combine non-executable memory, stack canaries, address-space randomization (see `[[Paper-ASLR-Effectiveness]]`), and control-flow integrity. Each layer blocks a different step in the chain.

---

## Limitations

### Limitations stated or implied by the verified record

The subtitle limits the demonstration to x86. A reader should not assume that the exact gadget-finding process transfers unchanged to other architectures. Different instruction sets have different instruction lengths and alignment rules, which change how easily gadgets can be found.

### Own analysis of further limits

A first limit is reliance on a stack overflow or another primitive that gives control of a return address. If that primitive is absent, the chain never starts. The technique is a second stage, not an entry point.

A second limit is the need for useful gadgets. If a program is small and contains few instruction sequences ending in return, the attacker has fewer building blocks. This is one reason that large libraries increase the attack surface.

A third limit is brittleness. Addresses depend on the exact binary and on memory layout. Address-space randomization can move the code, so a chain built for one run may fail in another. An attacker must first learn the layout, which is where information leaks become important. This is discussed in `[[Paper-ASLR-Effectiveness]]`.

A fourth limit is detection. A chain of short code fragments produces unusual control-flow behavior. Control-flow integrity defenses try to detect exactly that pattern. The paper predates widespread deployment of those defenses, so a modern reader should add that context.

---

## Research Opportunities

The following topics are the vault author's own analysis. They are not attributed to the paper.

1. Gadget scarcity measurement. Study how the number and quality of gadgets vary across compilers, optimization levels, and architectures.
2. Automated gadget classification. Build a taxonomy of gadget types by the operation they perform and test whether a classifier can find them reliably.
3. Defense evaluation under realistic binaries. Test whether a proposed defense holds against chains built from real applications rather than toy programs.
4. Control-flow integrity coverage. Study which control-flow transfers remain unprotected in common implementations and whether they can be chained.
5. Information-leak interaction. Combine layout disclosure with code reuse and measure how much a leak improves reliability.
6. Reproducible lab design. Create a documented, isolated lab that demonstrates the concept without exposing a real service. This supports teaching while respecting ethical boundaries.

Use `[[Methodology-Comparison]]` to compare proposed defenses and `[[Evaluation-Metric-Reference]]` to choose fair measures.

---

## Related Work

- `[[Paper-ASLR-Effectiveness]]` evaluates a defense that is often paired with non-executable memory. It is the closest companion note in this folder.
- `[[Paper-StackGuard]]` covers a defense at the entry point of the chain. Its metadata could not be verified, so it is marked UNVERIFIED.
- `[[Paper-Sandbox-Isolation]]` presents a different strategy. Instead of making reuse hard, isolation restricts what code can do even if it runs.

The follow-up paper "Return-Oriented Programming: Systems, Languages, and Applications" is by the same author with coauthors and appeared in a journal in 2012. It is not summarized here because this note does not include a verified record for it. A reader can find it through the DOI resolver if needed. The vault avoids adding unverified references.

---

## Practical Use in This Vault

A learner in `08-Penetration-Testing/` or `02-System-Security/` should read this paper to understand why single-layer memory defenses failed. The correct takeaway is not a set of commands. It is a model of attacker reasoning. The attacker looks for existing code, treats the stack as a control channel, and composes small operations into a program.

In `13-Security-Research-and-Case-Studies/`, this paper serves as an example of a short, high-impact conference paper. Its structure is worth studying: a clear problem, a scoped claim, and a demonstration. Students can compare that structure with the survey style of `[[Paper-ATT-CK-Framework]]`.

---

## Reading Guide for the Full Paper

The Crossref record gives verified bibliographic facts but no abstract. A reader should use the following questions when opening the paper.

1. What exact x86 property makes the technique practical? Variable-length instructions and alignment rules affect where usable sequences appear.
2. How does the author find candidate gadgets? The search procedure determines which sequences are available to the chain.
3. What qualifies a sequence as a gadget? The definition usually requires an ending return, but other constraints may apply.
4. How is a chain constructed and tested? The full text should describe the demonstration program and the target environment.
5. Which existing defenses are in scope? The relevant contrast is with non-executable memory and with ordinary return-into-libc.
6. Does the work require a stack overflow specifically? Any primitive that controls a return address could serve, but the paper should state its assumption.
7. What limitations does the author state about portability? The subtitle limits the claim to x86, and the paper should explain why.
8. How does the work relate to the earlier return-into-libc literature cited in its reference list? The Crossref record lists several such works, including a 2001 case study and a 2004 Phrack article.
9. What evaluation supports the claim of arbitrary computation? A demonstration is evidence, but its scope matters.
10. Which later defenses address this pattern? A 2026 reader should add control-flow integrity and related mechanisms from other sources.

> [!note]+ Own guidance
>
> These questions are written by the vault author. They are a reading aid, not a claim about the paper's content.

### Historical context and modern meaning

The paper appeared at CCS 2007. The Crossref record confirms the venue, the date, and the pages. Its reference list shows a field in transition. It cites early stack-smashing material, several Phrack articles on return-into-libc, work on bypassing non-executable stacks, and work on software fault isolation. That mixture is a good picture of security research in the mid-2000s. Much of the practical knowledge lived in technical magazines and advisories, and formal research was beginning to absorb it.

The durable lesson is about assumptions. A defense is defined relative to an attack model. Non-executable memory was designed to stop injected instructions. Code reuse violates that model without violating the memory permission rules. A learner should ask, for every defense, what attack model it assumes and what remains outside it.

The paper also illustrates why architecture matters in security. A technique that is easy on one processor may be hard on another. The subtitle is therefore not a small detail. It is a boundary condition on the result.

---

## References

- [The geometry of innocent flesh on the bone: return-into-libc without function calls (on the x86), DOI 10.1145/1315245.1315313](https://doi.org/10.1145/1315245.1315313) — Hovav Shacham, ACM CCS 2007. Accessed 2026-11-27.
- [Crossref metadata record for the paper](https://api.crossref.org/works/10.1145/1315245.1315313) — Crossref. Accessed 2026-11-27.
- [ACM Digital Library landing page](https://dl.acm.org/doi/10.1145/1315245.1315313) — ACM. Accessed 2026-11-27.
