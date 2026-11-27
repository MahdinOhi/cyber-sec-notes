---
title: "Windows Internals (Russinovich and colleagues)"
module: References and Resources
category: Books
resource_type: book
difficulty: advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - book
  - windows
  - kernel
  - internals
url: https://www.microsoftpressstore.com/store/windows-internals-part-1-system-architecture-processes-9780735684188
related_modules:
  - 06-Operating-System-Security
  - 10-Malware-Analysis
  - 15-References-and-Resources
---

# Windows Internals (Russinovich and colleagues)

> [!info]+ Key idea
>
> A detailed account of Windows internals that explains how the kernel, executive, processes, memory manager, and security model work together.

---

## Purpose and audience

The book gives the reader a model of what the operating system is doing beneath an application. That model is essential for incident response, malware analysis, and hardening, because Windows behavior that looks mysterious at the interface is often a documented kernel mechanism. The focus is explanation rather than administration recipes.

The reader should be comfortable with operating-system concepts and with at least one systems language. It suits analysts, kernel developers, and advanced administrators. It is not an introductory Windows guide.

## Bibliographic record

The table below records only metadata that was confirmed from an official source.
A value of `not verified` means no official page available to this session confirmed the field.

| Field | Recorded value | Verification |
|---|---|---|
| Title | Windows Internals, Part 1: System architecture, processes, threads, memory management, and more, 7th Edition | All listed fields confirmed from the Microsoft Press Store product page |
| Author | Pavel Yosifovich, Mark E. Russinovich, Alex Ionescu, David A. Solomon | All listed fields confirmed from the Microsoft Press Store product page |
| Publisher | Microsoft Press | All listed fields confirmed from the Microsoft Press Store product page |
| Edition | 7th edition, Part 1 | All listed fields confirmed from the Microsoft Press Store product page |
| Year | 5 May 2017 | All listed fields confirmed from the Microsoft Press Store product page |
| ISBN | 978-0-7356-8418-8 | All listed fields confirmed from the Microsoft Press Store product page |
| Official URL | https://www.microsoftpressstore.com/store/windows-internals-part-1-system-architecture-processes-9780735684188 | All listed fields confirmed from the Microsoft Press Store product page |

## Official source and verification

The Microsoft Press Store product page was retrieved on 2026-11-27. It confirms the full Part 1 title, the four authors, seventh edition, publication date of 5 May 2017, 800 pages, and ISBN 978-0-7356-8418-8. The store search page also listed Part 2, seventh edition, published 1 October 2021, by Andrea Allievi, Mark E. Russinovich, Alex Ionescu, and David A. Solomon.

> [!note]+ Verification limit
>
> Part 1 and Part 2 are separate purchases. The edition predates later Windows releases, so version-specific structures should be checked against Microsoft Learn before being used in an investigation.

## Organization and main topics

Part 1 builds the foundation: system architecture, process and thread management, memory management, and related executive services. Part 2 continues with device drivers, file systems, networking, and startup and shutdown. Each topic is tied to tools that let the reader observe the mechanism on a live system. The combination of explanation and observability is the book's defining strength.

The following study map is a vault learning aid. It is not the publisher's table of contents.
Each entry names a subject and states the practical question that the subject answers.
Check the map against the book before relying on it for exam or course planning.

1. System architecture — how user mode and kernel mode are separated.
2. Executive and kernel — how the major kernel components divide responsibility.
3. Processes — how process objects, address spaces, and access tokens are created.
4. Threads — how scheduling, priority, and affinity work.
5. Virtual memory — how the memory manager maps and protects address space.
6. Heap management — how user-mode allocation is implemented.
7. System calls — how a user request crosses the kernel boundary.
8. Security model — how tokens, security descriptors, and access checks interact.
9. Integrity levels — how mandatory integrity policy restricts access.
10. Synchronization — how locks and dispatch objects prevent races.
11. I/O system — how requests travel through drivers and the object manager.
12. Registry — how configuration data is stored and protected.
13. Observability tools — how Process Explorer and related utilities expose internals.
14. Crash analysis — how a dump records the state of the system at failure.
15. Boot and shutdown — how the operating system reaches a usable state.
16. Version differences — how to avoid assuming that one Windows release matches another.

```mermaid
flowchart TD
  A["Architecture"]
  B["Processes"]
  A --> B
  C["Memory"]
  B --> C
  D["Security model"]
  C --> D
  E["Observation"]
  D --> E
```

The diagram follows a cause chain. Understanding architecture first prevents the reader from attributing user-mode symptoms to the wrong kernel component.

## Where this resource fits

The difficulty level recorded for this resource is `advanced`. That level describes the reading effort, not the importance of the subject. A resource at a higher level can still be useful to a beginner when it is consulted one section at a time.

The vault position of this note is in `15-References-and-Resources/Books`. The subject belongs primarily to 06-Operating-System-Security. Related notes listed below give alternative explanations or a structured revision plan. Read this note as a guide to choosing and using a resource, not as a replacement for the resource itself.

A learner should revisit this note after finishing the book. The verification fields record what was known at the time of writing. A later edition, a retired URL, or a corrected author list changes the record. Updating one field with evidence is better than replacing the entire note with a fresh but untraceable summary.

## Deep dive: concepts that matter

The paragraphs below explain the ideas that make this resource worth studying.
They are original vault writing. They do not reproduce or paraphrase the book's text.

Windows separates user mode from kernel mode to protect the operating system from applications. User-mode code runs with a restricted view of memory and must request privileged services through a defined boundary. Kernel-mode code has broad access and therefore must be treated as trusted. A learner should explain what happens when an application calls a system service and where the transition occurs. That explanation forms the basis for understanding both crashes and security boundaries.

The object manager gives the operating system a uniform way to represent resources. Files, processes, registry keys, and synchronization primitives are all objects with names, types, and security descriptors. A process accesses an object through a handle, which is an index into its own handle table. This design explains why access checks occur at handle creation and why closing a handle matters. A learner should trace a synthetic file open from name to handle to access check.

Access tokens carry identity and privilege information. When a process opens an object, the security reference monitor compares the token against the object's security descriptor. Integrity levels add a mandatory layer above discretionary permissions. A learner should describe why a process at a lower integrity level cannot write to a higher-level object even when the discretionary entry would allow it. The example shows that Windows authorization has more than one decision point.

Virtual memory gives each process its own address space and lets the memory manager map pages on demand. Protection bits prevent a process from writing to code pages or reading another process's private data. Demand paging introduces a performance cost when pages are not resident, which is why working-set behavior matters. A learner should sketch the address layout of a synthetic application and label which regions are private, shared, and executable.

Scheduling decides which thread runs on which processor. Priorities, affinity, and quantums shape that decision. A learner should explain why a high-priority thread can starve a lower-priority one and why the system raises priorities for interactive work. The subject matters to security because timing affects observable behavior. A race condition that appears only under load may be a scheduling effect rather than a logic error.

The I/O system routes requests through a stack of drivers. A read from an application becomes an I/O request packet that travels through several layers before reaching storage. Filters can observe or modify that request. This structure explains both legitimate tools such as backup agents and malicious tools that hide files. A learner should list the layers a request crosses and identify where an observation tool would attach.

The registry stores configuration in a hierarchical database. It is not a secret store, and sensitive values placed there can be read by accounts with the right permissions. A learner should distinguish configuration data from credential material and explain why the two need different protection. This distinction is practical, because many applications have historically placed secrets in locations that were easy to read.

Observability turns internals into evidence. Utilities that list processes, handles, and memory maps let a reader test a claim from the book against a running system. Version drift is the limit. A structure described for one Windows release may differ in another. A learner should record the exact operating-system build used for every exercise and check Microsoft Learn when a detail does not match. That habit prevents a lab note from becoming a false claim about current systems.

## Topic-to-module study table

This table turns the study map into a plan. The module column names a vault folder as path text.
The exercise column points to one of the practical tasks listed earlier in this note.

| Subject | Vault module | Suggested exercise |
|---|---|---|
| System architecture | `06-Operating-System-Security` | Use a lab utility to list processes |
| Executive and kernel | `10-Malware-Analysis` | Map a simple file access to the security descriptor checks involved |
| Processes | `15-References-and-Resources` | Observe the virtual memory layout of a synthetic application |
| Threads | `06-Operating-System-Security` | Explain the difference between a user-mode |
| Virtual memory | `10-Malware-Analysis` | Write a short report that distinguishes observation from inference |
| Heap management | `15-References-and-Resources` | Use a lab utility to list processes |
| System calls | `06-Operating-System-Security` | Map a simple file access to the security descriptor checks involved |
| Security model | `10-Malware-Analysis` | Observe the virtual memory layout of a synthetic application |
| Integrity levels | `15-References-and-Resources` | Explain the difference between a user-mode |
| Synchronization | `06-Operating-System-Security` | Write a short report that distinguishes observation from inference |
| I/O system | `10-Malware-Analysis` | Use a lab utility to list processes |
| Registry | `15-References-and-Resources` | Map a simple file access to the security descriptor checks involved |

## Technical depth and learning curve

This is a deep technical text with detailed data structures and algorithms. It does not derive the structures mathematically; depth comes from precision and breadth of coverage. A reader who has studied operating-system theory gains the most, because the book maps abstract ideas onto a concrete implementation.

## Prerequisites

Readers who already know the items below move through Windows Internals (Russinovich and colleagues) without frequent interruptions.

- Operating-system fundamentals including scheduling and virtual memory
- Working knowledge of C or another systems language
- Familiarity with Windows administration
- Access to a lab Windows system for observation
- Understanding of access control terminology
- Willingness to consult Microsoft Learn for version details

## Exercises and practical work

1. Use a lab utility to list processes and identify one synthetic process token
2. Map a simple file access to the security descriptor checks involved
3. Observe the virtual memory layout of a synthetic application
4. Explain the difference between a user-mode and a kernel-mode failure
5. Write a short report that distinguishes observation from inference

Use a disposable Windows virtual machine with synthetic accounts. Do not attach a debugger to a production system or collect real user data.

## Programming languages and tools

The practical material associated with Windows Internals (Russinovich and colleagues) uses the following languages and tools.

- C is used in illustrative kernel examples
- Windows debugging tools are essential for observation
- PowerShell supports lab automation
- Sysinternals utilities support practical inspection
- Microsoft Learn is companion documentation

## Mapping to vault modules

The list below connects Windows Internals (Russinovich and colleagues) to the vault modules that teach the same concepts.

- `06-Operating-System-Security/Windows-Security` — access tokens and integrity policy.
- `06-Operating-System-Security/Process-Security` — process and thread isolation.
- `10-Malware-Analysis` — kernel mechanisms used by hostile code.
- `09-Digital-Forensics/Memory-Forensics` — structures recovered from a memory image.

Related notes inside this domain: [[The-Linux-Programming-Interface-Kerrisk]], [[00-Book-Index]].

## Strengths

- Authoritative explanation of Windows internals
- Connects documented structures to observable tools
- Strong coverage of processes and memory
- Full bibliographic record verified from the publisher
- Directly useful for advanced defense and analysis

## Limitations

- Two-volume set; neither volume alone is complete
- Seventh edition predates later Windows releases
- Dense data structures require slow reading
- Not a guide to administrative configuration
- Version-specific details need current Microsoft documentation

## Recommended reading order

Read Part 1 in order, starting with architecture and then processes, threads, and memory. Add the security model before moving to Part 2. Use a lab Windows virtual machine at every stage. Check Microsoft Learn whenever a structure differs from the book.

## Quick reference table

Use this table to find a subject and the question it answers. The module column gives a path text entry.

| Subject | Question answered | Vault module |
|---|---|---|
| System architecture | how user mode and kernel mode are separated. | `06-Operating-System-Security` |
| Executive and kernel | how the major kernel components divide responsibility. | `06-Operating-System-Security` |
| Processes | how process objects, address spaces, and access tokens are created. | `06-Operating-System-Security` |
| Threads | how scheduling, priority, and affinity work. | `06-Operating-System-Security` |
| Virtual memory | how the memory manager maps and protects address space. | `06-Operating-System-Security` |
| Heap management | how user-mode allocation is implemented. | `06-Operating-System-Security` |
| System calls | how a user request crosses the kernel boundary. | `06-Operating-System-Security` |
| Security model | how tokens, security descriptors, and access checks interact. | `06-Operating-System-Security` |
| Integrity levels | how mandatory integrity policy restricts access. | `06-Operating-System-Security` |
| Synchronization | how locks and dispatch objects prevent races. | `06-Operating-System-Security` |
| I/O system | how requests travel through drivers and the object manager. | `06-Operating-System-Security` |
| Registry | how configuration data is stored and protected. | `06-Operating-System-Security` |

## Study session workflow

Before reading, open the bibliographic record and the verification section of this note. Decide whether the status is strong enough for your purpose. If the status is `UNVERIFIED`, treat the description as a learning goal rather than as a statement about a specific publication. Confirm the official URL yourself when the field is `not verified`.

During reading, keep the study map beside you. Mark each topic that you can explain without looking at another source. Return to the deep-dive paragraphs for the topics you cannot yet explain. Write a short answer in your own words and record where you found the evidence.

After reading, choose one exercise from this note and one vault module from the mapping section. Complete the exercise in an isolated lab using synthetic data. Record what you observed separately from what you inferred. That separation is the habit that makes security study reliable.

## Study checklist

Use these questions to test understanding after each reading session.
Answer them in your own words and check each answer against the official source listed below.

1. Explain in your own words: System architecture?
2. Explain in your own words: Executive and kernel?
3. Explain in your own words: Processes?
4. Explain in your own words: Threads?
5. Explain in your own words: Virtual memory?
6. Explain in your own words: Heap management?
7. Explain in your own words: System calls?
8. Explain in your own words: Security model?
9. Explain in your own words: Integrity levels?
10. Explain in your own words: Synchronization?
11. Explain in your own words: I/O system?
12. Explain in your own words: Registry?
13. Explain in your own words: Observability tools?
14. Explain in your own words: Crash analysis?
15. Explain in your own words: Boot and shutdown?
16. Explain in your own words: Version differences?

## Verification checklist for future maintainers

Run through these checks before changing a field in this note.

1. Open the official URL listed in the frontmatter and confirm that it still resolves.
2. Confirm that the page names the same title: Windows Internals, Part 1: System architecture, processes, threads, memory management, and more, 7th Edition.
3. Confirm the author field against the same page before changing it.
4. Check whether a newer edition exists and record the publisher's own wording.
5. Compare the edition field with the page: 7th edition, Part 1.
6. Compare the year field with the page: 5 May 2017.
7. Verify the ISBN before using it in a purchase or library request.
8. Update `last_verified` only on the day the check is actually performed.

## Verification status

Status is `ACTIVE`. The Microsoft Press Store product page was retrieved on 2026-11-27 and confirmed all bibliographic fields listed above. Part 2 details came from the same store's search result and are described in the note but not used as the primary record.

## References

- - [Windows Internals, Part 1, 7th Edition](https://www.microsoftpressstore.com/store/windows-internals-part-1-system-architecture-processes-9780735684188) — Microsoft Press Store. Accessed 2026-11-27.
- - [Microsoft Press Store search for Windows Internals](https://www.microsoftpressstore.com/search/?query=windows%20internals) — Microsoft Press Store. Accessed 2026-11-27.
- `15-References-and-Resources/LEARNING-PLAN.md` — vault planning document and quality framework. Accessed 2026-11-27.
