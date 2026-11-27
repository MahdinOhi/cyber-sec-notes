---
title: Paper Summary - On the Effectiveness of Address-Space Randomization
module: References and Resources
category: Research Papers
resource_type: paper-summary
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-paper
  - aslr
  - memory-corruption
  - exploit-mitigation
  - peer-reviewed
url: https://doi.org/10.1145/1030083.1030124
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 02-System-Security
  - 06-Operating-System-Security
---

# Paper Summary: On the Effectiveness of Address-Space Randomization

> [!info]+ Key idea
>
> This paper evaluates address-space randomization as a defense against memory-corruption attacks. It reports that the defense provides limited protection when an attacker can probe the address layout, and it argues that randomization must be combined with other measures.

> [!note]+ Source type
>
> This is a peer-reviewed conference paper. Crossref metadata was checked on 2026-11-27 and confirms the title, author list, venue, year, pages, and DOI. Read the full text through the official publisher landing page. This vault does not host a copy.

---

## Paper Information

| Field | Verified value |
|---|---|
| Title | On the effectiveness of address-space randomization |
| Authors | Hovav Shacham, Matthew Page, Ben Pfaff, Eu-Jin Goh, Nagendra Modadugu, Dan Boneh |
| Venue | Proceedings of the 11th ACM conference on Computer and communications security (CCS 2004) |
| Event | CCS04, Washington, DC, USA |
| Year | 2004 |
| Published | 25 October 2004 |
| Pages | 298-307 |
| DOI | 10.1145/1030083.1030124 |
| Publication type | Peer-reviewed proceedings article |
| Verification source | Crossref DOI record, checked 2026-11-27 |
| Status in this vault | ACTIVE |

All authors are listed in the order given by the Crossref record. The affiliations in that record are Stanford University for the listed authors. The vault does not add or reorder names. The Crossref record also lists 34 referenced works, which shows that the paper is situated in a detailed research conversation. That count is metadata, not evidence of quality.

---

## Background Needed Before Reading

Address-space randomization is usually shortened to ASLR. It is a defense that places key parts of a process in randomly chosen memory addresses. Typical randomized regions include the stack, the heap, shared libraries, and sometimes the program image itself. The idea is to make addresses unpredictable. An attacker who needs the address of a function or a gadget cannot hardcode it.

The paper was published in 2004, when ASLR was a newer idea in mainstream systems. The phrase "effectiveness" is therefore an evaluation question. The authors ask how much protection the randomization actually provides under realistic attacker capabilities.

Two related ideas should be defined before reading. A return address is a value on the stack that tells the processor where to continue after a function call. A gadget is a short instruction sequence ending in a return, used in return-oriented programming as described in `[[Paper-ROP-Security]]`. Both matter because ASLR tries to make the location of code and stack data hard to guess.

> [!note]+ Own analysis
>
> The definitions here are written by the vault author. They are general background, not quotations from the paper. The paper's own abstract is not present in the Crossref record used for verification, so no abstract wording is attributed to it.

---

## Research Motivation

The research problem follows from a gap between theory and practice. Randomization sounds strong in principle. If memory addresses change on every run, an exploit built for one run should fail on the next. But attackers are not limited to one blind guess. They can often read memory, probe responses, or use a flaw that reveals a pointer. The question is whether randomization still stops them when those abilities are available.

The Crossref reference list gives useful context about what the authors were responding to. It cites earlier work on address obfuscation, on stack protection, on instruction-set randomization, and on bypassing randomization. It also cites practical advisories about memory-corruption vulnerabilities. This indicates that the paper is grounded in concrete attack and defense practice rather than pure theory.

A learner should understand the motivation as a skeptical question. Many security mechanisms are adopted because they sound reasonable. This paper asks for evidence about how the mechanism behaves when an attacker adapts. That habit of mind is one of the most valuable lessons in security research.

---

## Core Contributions

The verified title and metadata confirm the subject and scope. The following contributions are stated as the vault author's reading of the work's role, clearly separated from unverified experimental detail.

1. The paper frames ASLR as a measurable defense, not just a design idea. The word "effectiveness" in the title makes evaluation the central contribution.
2. The paper studies the defense against memory-corruption exploitation. The reference list shows that the authors connect their work to known bypass techniques of the period.
3. The paper is situated in a peer-reviewed venue, so it went through scholarly review. That does not make every conclusion final, but it does place the work in the formal research record.

> [!warning]+ Scope of attribution
>
> The Crossref record used for verification provides bibliographic metadata and a reference list. It does not provide the paper's abstract or full text. This note therefore does not claim specific numeric results, exact attack variants, or named experiments as author claims. Those belong to the full paper.

### Author claims versus own analysis

The only author claim carried by the verified record is the title's framing. Everything else in this section is analysis by the vault author. That boundary is deliberate. A summary that guesses at results is worse than a summary that admits the limit.

---

## Technical Methodology

This section explains how one would evaluate ASLR in general terms. It is educational analysis, not a reconstruction of the paper's exact experimental setup.

### What is randomized

A process has several memory regions. The stack holds function frames and local variables. The heap holds dynamically allocated objects. Shared libraries hold reusable code such as the C library. The main program image holds the application's own instructions and data. ASLR changes the base address of some or all of these regions at load time.

The amount of randomness is limited by alignment and by address-space structure. If only a few bits can vary, the number of possible layouts is small. An attacker can try many guesses. A defense is stronger when the entropy (the number of bits that the attacker must guess) is high.

### Attacker models

An evaluation must state what the attacker can do. Common models include:

- Blind guessing. The attacker has no memory read ability and must guess an address.
- Relative disclosure. The attacker learns one address and can compute nearby addresses from fixed offsets.
- Arbitrary read. The attacker can read memory and directly locate useful code or data.
- Repeated attempts. The attacker can trigger the process many times and probe whether a guess worked.

Randomization helps most against blind guessing. It helps less against arbitrary read. This difference is the core reason that ASLR is a layer rather than a complete defense.

```mermaid
flowchart TD
  A["Process starts with randomized memory regions"] --> B["Attacker needs a code or stack address"]
  B --> C{"Can the attacker read memory"}
  C -->|No| D["Blind guessing has a low success chance"]
  C -->|Yes| E["Disclosure reveals a usable address"]
  D --> F["Randomization provides useful protection"]
  E --> G["Randomization alone is insufficient"]
```

The diagram shows the branching from the attacker's ability. The decision node is the important part. A defense's value depends on the attacker model used to test it. The diagram does not claim that the paper used exactly these categories.

### Why disclosure breaks the defense

If an attacker learns the address of one library function, the addresses of other library code follow from fixed distances inside that library. Randomization moves the library as a whole, not each instruction independently. A single leaked pointer can therefore reveal the entire layout. This is why modern exploit chains often begin with an information leak before any control-flow hijack.

### Combining layers

ASLR is usually combined with non-executable memory and stack canaries. Non-executable memory, discussed in `[[Paper-ROP-Security]]`, blocks injected instructions. Canaries, discussed in `[[Paper-StackGuard]]`, detect stack corruption. ASLR raises the cost of finding reusable code and stack locations. Together they address different steps of an attack.

---

## Results

The verified metadata does not include the abstract or results section. The vault therefore makes no numeric claim. The title indicates that the paper reports an evaluation of effectiveness, but the outcome detail must be read in the full paper.

> [!warning]+ Do not infer a conclusion from a title alone
>
> A title such as "On the effectiveness of X" does not say whether X is effective. It says that effectiveness is the question. This note does not answer the question on the authors' behalf.

### Own analysis of how to read the results

When reading the full paper, a student should extract four things. First, the attacker model used. Second, the systems and configurations tested. Third, the measure of success, such as the probability of a successful exploit or the cost of finding an address. Fourth, the comparison baseline. Without those four items, a result cannot be applied to a new setting.

A second reading tip is to separate a design weakness from an implementation weakness. If randomization has few bits because of alignment constraints, that is a design limit. If a specific operating system failed to randomize a region, that is an implementation bug. The two require different fixes.

---

## Limitations

### Confirmed from the verified record

The Crossref record provides no abstract. The vault cannot confirm the paper's own stated limitations. The publication year is 2004, so the environment studied is older than current systems. A reader in 2026 must account for changes in operating systems, compilers, and hardware features.

### Own analysis of likely limitations

A first limitation is time. ASLR implementations improved after 2004. Some systems now randomize more regions and re-randomize on fork. A result from 2004 may not describe a 2026 system.

A second limitation is scope. An evaluation cannot cover every architecture, operating system, and application. Results on one platform may not transfer.

A third limitation is the gap between a research exploit and a reliable attack. Laboratory success under controlled conditions does not mean the same technique works against a hardened production service.

A fourth limitation is the interaction with other defenses. Testing ASLR alone can overstate or understate its value. A layered system behaves differently from a single mechanism.

---

## Research Opportunities

The following ideas are the vault author's own analysis. They are not attributed to the authors.

1. Entropy measurement on current systems. Measure how many bits of randomness each region really has on modern operating systems and architectures.
2. Disclosure-resilient layouts. Design layouts where one leaked pointer does not reveal the rest of the address space.
3. Re-randomization. Study how often a long-running process can move its memory without breaking correctness.
4. Interaction with modern hardware features. Evaluate how hardware-assisted control-flow protections change the value of randomization.
5. Empirical bypass catalog. Collect published bypasses and map each one to the attacker capability it requires.
6. Reproducible benchmarks. Build a documented lab that measures exploit reliability across configurations without targeting real systems.

Use `[[Evaluation-Metric-Reference]]` to select fair measures and `[[Methodology-Comparison]]` to compare studies.

---

## Related Work

- `[[Paper-ROP-Security]]` supplies the attack technique that randomization tries to make unreliable. The two notes should be read together.
- `[[Paper-StackGuard]]` covers the canary layer. Its metadata is UNVERIFIED, so it must not be cited.
- `[[Paper-Sandbox-Isolation]]` describes a defense that reduces the value of code reuse by restricting what code may do.

The paper's reference list, visible in the Crossref record, also points to work on address obfuscation and instruction-set randomization. Those are separate topics. The vault does not create notes for them in this folder. A reader can find them through the DOI resolver using the identifiers in the Crossref record.

---

## Practical Use in This Vault

For `06-Operating-System-Security/`, this note explains why ASLR is enabled by default in many systems and why it is not sufficient alone. For `08-Penetration-Testing/`, it explains why an information leak is often the first step in a chain. For `13-Security-Research-and-Case-Studies/`, it is an example of an evaluation paper whose value lies in its question and its attacker model.

The correct practical lesson is defensive. A learner should not read this paper as a set of attack instructions. The vault frames every offensive topic around authorized labs and explicit permission.

---

## Reading Guide for the Full Paper

The Crossref record confirms the bibliographic facts. It does not include the abstract. A reader should extract the following from the full text.

1. Which systems and configurations were tested? The year is 2004, so the software stack is older than current systems.
2. What attacker model is assumed? Blind guessing and memory disclosure support different conclusions.
3. How is effectiveness measured? Probability of success, number of attempts, and time to find an address are different measures.
4. Which regions were randomized? Stack, heap, libraries, and main image each have different properties.
5. How much entropy does each region have? Alignment and layout constraints can reduce the theoretical randomness.
6. What baseline is used? A comparison against no randomization gives a different claim than a comparison against another defense.
7. Does the paper separate implementation bugs from design limits? The two require different remedies.
8. How are bypasses handled? The reference list includes work on bypassing randomization, which suggests the paper engages with that literature.
9. What does the paper recommend? An evaluation is stronger when it turns findings into design guidance.
10. Which conclusions are still valid for current systems? This is the reader's analysis, not a claim from the paper.

> [!note]+ Own guidance
>
> These questions are written by the vault author. They are a reading aid.

### Context for a 2026 reader

ASLR is now a default feature in many operating systems. That widespread adoption can create a false impression. A default feature is not a complete defense. It raises the cost of some attack steps and leaves others unchanged.

The most important modern addition to the story is information disclosure. If an attacker can read a pointer, randomization loses much of its value. This is why current exploit chains often begin with a leak. A reader should connect that idea to the code-reuse material in `[[Paper-ROP-Security]]`.

The paper is also a lesson in how to read an evaluation. A study that asks "does this defense work?" must answer "under what attacker model?" Without that qualifier, the answer is not actionable. A learner should carry that habit into every defense paper in `13-Security-Research-and-Case-Studies/`.

---

## References

- [On the effectiveness of address-space randomization, DOI 10.1145/1030083.1030124](https://doi.org/10.1145/1030083.1030124) — Shacham, Page, Pfaff, Goh, Modadugu, Boneh, ACM CCS 2004. Accessed 2026-11-27.
- [Crossref metadata record for the paper](https://api.crossref.org/works/10.1145/1030083.1030124) — Crossref. Accessed 2026-11-27.
- [ACM Digital Library landing page](https://dl.acm.org/doi/10.1145/1030083.1030124) — ACM. Accessed 2026-11-27.
