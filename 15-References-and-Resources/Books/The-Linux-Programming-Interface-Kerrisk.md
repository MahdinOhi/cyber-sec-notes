---
title: "The Linux Programming Interface (Kerrisk)"
module: References and Resources
category: Books
resource_type: book
difficulty: advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - book
  - linux
  - system-programming
  - system-calls
url: https://www.nostarch.com/linuxprogramming
related_modules:
  - 05-Linux-and-Ethical-Hacking-Tools
  - 06-Operating-System-Security
  - 15-References-and-Resources
---

# The Linux Programming Interface (Kerrisk)

> [!info]+ Key idea
>
> An exhaustive reference to the Linux and UNIX system programming interface. It explains system calls and library functions through precise descriptions and complete example programs.

---

## Purpose and audience

This book turns the gap between a command and a kernel service into readable material. It explains how processes, files, signals, threads, and sockets are actually exposed to a program. For security work this matters because privilege boundaries, file descriptors, and interprocess communication are where many real vulnerabilities arise.

The reader should know C and have used a Linux shell. It is a reference and a textbook at once. Beginners in programming should start with a C primer, while experienced UNIX programmers can use it as a lookup resource.

## Bibliographic record

The table below records only metadata that was confirmed from an official source.
A value of `not verified` means no official page available to this session confirmed the field.

| Field | Recorded value | Verification |
|---|---|---|
| Title | The Linux Programming Interface: A Linux and UNIX System Programming Handbook | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| Author | Michael Kerrisk | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| Publisher | No Starch Press | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| Edition | not verified | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| Year | October 2010 | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| ISBN | 9781593272203 | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |
| Official URL | https://www.nostarch.com/linuxprogramming | Title, author, publisher, year, and ISBN confirmed from the No Starch Press page; edition label not verified |

## Official source and verification

The No Starch Press product page was retrieved on 2026-11-27. It confirms the full title, author, publisher, October 2010 publication, 1552 pages, and ISBN-13 9781593272203. The page notes that the hardcover is out of stock while the ebook remains available. No separate edition number is stated on the page.

> [!note]+ Verification limit
>
> The interface evolves. Linux-specific facilities added after 2010 are not covered, and the book's standards baseline should be compared with current POSIX and Linux man-pages before implementation.

## Organization and main topics

The book follows the logic of the programming interface rather than a strict tutorial sequence. It starts with history and standards, moves through file input and output, processes, memory, users and credentials, and time. It then treats signals, clocks, threads, shared libraries, interprocess communication, and sockets. Appendices cover tracing and command-line parsing, and selected exercises have solutions. The publisher page lists more than 500 system calls and library functions and more than 200 example programs.

The following study map is a vault learning aid. It is not the publisher's table of contents.
Each entry names a subject and states the practical question that the subject answers.
Check the map against the book before relying on it for exam or course planning.

1. History and standards — how POSIX and the Single UNIX Specification relate to Linux.
2. File I/O — how descriptors, read, write, and buffering work.
3. Processes — how a process is created, terminated, and monitored.
4. Memory allocation — how heap allocation and virtual memory interact.
5. Users and groups — how identity is represented to a process.
6. Process credentials — how real, effective, and saved identifiers differ.
7. Time and clocks — how wall-clock and monotonic time are used.
8. System limits — how to query limits and options at runtime.
9. File systems and links — how directories, links, and metadata behave.
10. Signals — how asynchronous events are delivered and handled safely.
11. Timers — how interval timers and sleeping are implemented.
12. Threads — how POSIX threads synchronize and cancel work.
13. Process groups and sessions — how job control is structured.
14. Writing secure privileged programs — how to reduce the risk of set-user-ID code.
15. Capabilities — how root privileges are divided into distinct permissions.
16. Shared libraries and IPC — how code and data are shared between processes.
17. Sockets — how network applications are built with the socket API.
18. Alternative I/O models — how select, poll, and epoll differ.

```mermaid
flowchart TD
  A["C basics"]
  B["File I/O"]
  A --> B
  C["Processes"]
  B --> C
  D["IPC"]
  C --> D
  E["Sockets"]
  D --> E
```

The diagram is a learning sequence. Mastering descriptors and process credentials before sockets makes privilege and resource-management bugs far easier to recognize.

## Where this resource fits

The difficulty level recorded for this resource is `advanced`. That level describes the reading effort, not the importance of the subject. A resource at a higher level can still be useful to a beginner when it is consulted one section at a time.

The vault position of this note is in `15-References-and-Resources/Books`. The subject belongs primarily to 05-Linux-and-Ethical-Hacking-Tools. Related notes listed below give alternative explanations or a structured revision plan. Read this note as a guide to choosing and using a resource, not as a replacement for the resource itself.

A learner should revisit this note after finishing the book. The verification fields record what was known at the time of writing. A later edition, a retired URL, or a corrected author list changes the record. Updating one field with evidence is better than replacing the entire note with a fresh but untraceable summary.

## Deep dive: concepts that matter

The paragraphs below explain the ideas that make this resource worth studying.
They are original vault writing. They do not reproduce or paraphrase the book's text.

The system call boundary is the point where a program asks the kernel to act on its behalf. User code cannot read another process's memory or write directly to a disk block. It issues a request, the kernel checks permissions and performs the operation, and a result is returned. Understanding this boundary explains why error handling is part of every serious program. A failed call is not an inconvenience; it is the mechanism by which the kernel reports that a requested action was not permitted or could not be completed.

File descriptors unify many resources. A file descriptor can refer to an open file, a pipe, a socket, or a terminal. Once a descriptor exists, the same read and write operations apply. That uniformity is powerful but easy to misuse. A learner should track where each descriptor came from, which process owns it, and whether it is inherited across a fork. Many security bugs arise from a descriptor that stays open longer than intended or is passed to a child that should not have it.

Process credentials determine what a program may do. Real, effective, and saved user identifiers serve different purposes, and the distinction matters when a program temporarily gains privilege. A secure design drops privilege as early as possible and never relies on the user interface to enforce a boundary. A learner should write the credential state at each step of a synthetic privileged program. The written state makes it obvious where an untrusted input could still be processed with elevated rights.

Signals are asynchronous events. A handler can run at almost any instruction boundary, so only a small set of operations is safe inside it. This constraint surprises programmers who expect ordinary control flow. A learner should practice describing a signal handler in terms of what it changes and what it must avoid. The discipline carries directly into security work, because signal handling in privileged daemons has historically produced race conditions and inconsistent state.

Threads share an address space, which makes them efficient and dangerous at the same time. Shared data requires synchronization, and incorrect synchronization produces races that are hard to reproduce. A learner should identify every mutable object shared by two threads in a small program and state which lock protects it. The exercise teaches a habit that applies to any concurrent system. It also explains why a single-threaded design is often the safer default when concurrency is not required.

Interprocess communication has several forms, each with a different trust assumption. Pipes carry bytes between related processes. Message queues preserve message boundaries. Shared memory is fast but provides no built-in synchronization. Semaphores coordinate access but do not protect the data itself. A learner should choose a mechanism for a synthetic task and justify the choice in terms of both performance and trust. That justification is the difference between using an API and designing a system.

Sockets extend the file-descriptor model to network communication. A server creates a socket, binds an address, listens, accepts a connection, and then reads and writes through the resulting descriptor. Each step introduces a failure mode that the program must handle. A learner should implement a small server in a lab and record how it behaves when a client disconnects unexpectedly. That record teaches more about robust networking than a memorized list of flags.

Standards orientation is one of the book's lasting values. The text distinguishes Linux-specific behavior from behavior required by POSIX and the Single UNIX Specification. A program that depends only on standardized interfaces is easier to move to another system. A learner should mark each API used in a sample program as standard or Linux-specific. The habit supports portability and also clarifies which behavior can be assumed when reviewing code on an unfamiliar platform.

## Topic-to-module study table

This table turns the study map into a plan. The module column names a vault folder as path text.
The exercise column points to one of the practical tasks listed earlier in this note.

| Subject | Vault module | Suggested exercise |
|---|---|---|
| History and standards | `05-Linux-and-Ethical-Hacking-Tools` | Compile |
| File I/O | `06-Operating-System-Security` | Modify a synthetic program to drop privileges before handling untrusted input |
| Processes | `15-References-and-Resources` | Build a small signal handler |
| Memory allocation | `05-Linux-and-Ethical-Hacking-Tools` | Write a pipe-based example that passes synthetic records between two processes |
| Users and groups | `06-Operating-System-Security` | Create a minimal socket server |
| Process credentials | `15-References-and-Resources` | Compile |
| Time and clocks | `05-Linux-and-Ethical-Hacking-Tools` | Modify a synthetic program to drop privileges before handling untrusted input |
| System limits | `06-Operating-System-Security` | Build a small signal handler |
| File systems and links | `15-References-and-Resources` | Write a pipe-based example that passes synthetic records between two processes |
| Signals | `05-Linux-and-Ethical-Hacking-Tools` | Create a minimal socket server |
| Timers | `06-Operating-System-Security` | Compile |
| Threads | `15-References-and-Resources` | Modify a synthetic program to drop privileges before handling untrusted input |

## Technical depth and learning curve

The depth is exceptional. Each function is described with parameters, return values, errors, and standards conformance. Example programs are complete rather than fragments. The main difficulty is volume, not obscurity. Readers should work through selected chapters rather than attempt to memorize the whole text.

## Prerequisites

Readers who already know the items below move through The Linux Programming Interface (Kerrisk) without frequent interruptions.

- Working knowledge of the C programming language
- Use of a Linux shell and basic commands
- Understanding of compilation and linking
- Familiarity with the concept of a system call
- Access to a Linux lab for compiling examples
- Willingness to read man-pages alongside the book

## Exercises and practical work

1. Compile and run a file-copy program that uses only read and write
2. Modify a synthetic program to drop privileges before handling untrusted input
3. Build a small signal handler and explain which functions are safe inside it
4. Write a pipe-based example that passes synthetic records between two processes
5. Create a minimal socket server and inspect its descriptors with a local tool

Keep all programs in a disposable lab. Do not attach set-user-ID bits to experimental binaries on a shared machine.

## Programming languages and tools

The practical material associated with The Linux Programming Interface (Kerrisk) uses the following languages and tools.

- C is the primary language
- POSIX shell commands support the examples
- Makefiles are useful for building sample programs
- Python is suitable for comparing high-level behavior
- GDB and strace support the tracing appendices

## Mapping to vault modules

The list below connects The Linux Programming Interface (Kerrisk) to the vault modules that teach the same concepts.

- `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals` — descriptor and process concepts.
- `06-Operating-System-Security/Linux-Security` — credentials, capabilities, and privilege.
- `06-Operating-System-Security/Process-Security` — process creation and isolation.
- `02-System-Security/Secure-Configuration` — secure privileged-program habits.

Related notes inside this domain: [[00-Book-Index]], [[Practical-Unix-and-Internet-Security]].

## Strengths

- Precision on system calls and library functions
- Complete example programs rather than snippets
- Strong standards orientation
- Full bibliographic record verified from the publisher
- Direct support for low-level security reasoning

## Limitations

- Publication date is 2010, so newer interfaces are absent
- Very long reference; chapter selection is essential
- Not a security book; threat modeling must come from elsewhere
- Hardcover availability was limited at verification time
- Some examples assume an older toolchain

## Recommended reading order

Read the first chapters on history and concepts. Continue with file I/O, processes, and credentials. Then study signals and threads. Move to shared libraries and interprocess communication before sockets. Use the man-pages for anything added after 2010.

## Quick reference table

Use this table to find a subject and the question it answers. The module column gives a path text entry.

| Subject | Question answered | Vault module |
|---|---|---|
| History and standards | how POSIX and the Single UNIX Specification relate to Linux. | `05-Linux-and-Ethical-Hacking-Tools` |
| File I/O | how descriptors, read, write, and buffering work. | `05-Linux-and-Ethical-Hacking-Tools` |
| Processes | how a process is created, terminated, and monitored. | `05-Linux-and-Ethical-Hacking-Tools` |
| Memory allocation | how heap allocation and virtual memory interact. | `05-Linux-and-Ethical-Hacking-Tools` |
| Users and groups | how identity is represented to a process. | `05-Linux-and-Ethical-Hacking-Tools` |
| Process credentials | how real, effective, and saved identifiers differ. | `05-Linux-and-Ethical-Hacking-Tools` |
| Time and clocks | how wall-clock and monotonic time are used. | `05-Linux-and-Ethical-Hacking-Tools` |
| System limits | how to query limits and options at runtime. | `05-Linux-and-Ethical-Hacking-Tools` |
| File systems and links | how directories, links, and metadata behave. | `05-Linux-and-Ethical-Hacking-Tools` |
| Signals | how asynchronous events are delivered and handled safely. | `05-Linux-and-Ethical-Hacking-Tools` |
| Timers | how interval timers and sleeping are implemented. | `05-Linux-and-Ethical-Hacking-Tools` |
| Threads | how POSIX threads synchronize and cancel work. | `05-Linux-and-Ethical-Hacking-Tools` |

## Study session workflow

Before reading, open the bibliographic record and the verification section of this note. Decide whether the status is strong enough for your purpose. If the status is `UNVERIFIED`, treat the description as a learning goal rather than as a statement about a specific publication. Confirm the official URL yourself when the field is `not verified`.

During reading, keep the study map beside you. Mark each topic that you can explain without looking at another source. Return to the deep-dive paragraphs for the topics you cannot yet explain. Write a short answer in your own words and record where you found the evidence.

After reading, choose one exercise from this note and one vault module from the mapping section. Complete the exercise in an isolated lab using synthetic data. Record what you observed separately from what you inferred. That separation is the habit that makes security study reliable.

## Study checklist

Use these questions to test understanding after each reading session.
Answer them in your own words and check each answer against the official source listed below.

1. Explain in your own words: History and standards?
2. Explain in your own words: File I/O?
3. Explain in your own words: Processes?
4. Explain in your own words: Memory allocation?
5. Explain in your own words: Users and groups?
6. Explain in your own words: Process credentials?
7. Explain in your own words: Time and clocks?
8. Explain in your own words: System limits?
9. Explain in your own words: File systems and links?
10. Explain in your own words: Signals?
11. Explain in your own words: Timers?
12. Explain in your own words: Threads?
13. Explain in your own words: Process groups and sessions?
14. Explain in your own words: Writing secure privileged programs?
15. Explain in your own words: Capabilities?
16. Explain in your own words: Shared libraries and IPC?
17. Explain in your own words: Sockets?
18. Explain in your own words: Alternative I/O models?

## Verification checklist for future maintainers

Run through these checks before changing a field in this note.

1. Open the official URL listed in the frontmatter and confirm that it still resolves.
2. Confirm that the page names the same title: The Linux Programming Interface: A Linux and UNIX System Programming Handbook.
3. Confirm the author field against the same page before changing it.
4. Check whether a newer edition exists and record the publisher's own wording.
5. Compare the edition field with the page: not verified.
6. Compare the year field with the page: October 2010.
7. Verify the ISBN before using it in a purchase or library request.
8. Update `last_verified` only on the day the check is actually performed.

## Verification status

Status is `ACTIVE`. The No Starch Press page was retrieved on 2026-11-27 and confirmed title, author, publisher, publication month and year, page count, and ISBN. The page did not state an edition number, so that field is `not verified`.

## References

- - [The Linux Programming Interface](https://www.nostarch.com/linuxprogramming) — No Starch Press. Accessed 2026-11-27.
- `15-References-and-Resources/LEARNING-PLAN.md` — vault planning document and quality framework. Accessed 2026-11-27.
