# AGENTS.md — Cybersecurity Learning Vault

## 1. Project Overview

This repository is a personal, long-term cybersecurity learning notes and documentation vault built with Markdown and Obsidian.

Its primary purpose is to create a comprehensive, well-organized cybersecurity knowledge base that helps the owner learn cybersecurity from fundamental concepts to advanced topics.

This is not a collection of short summaries or copied tutorials.

Every note should function as a standalone learning resource that explains its subject in sufficient depth for someone with little or no prior knowledge.

### Main Objectives

- Build a structured cybersecurity knowledge base.
    
- Explain technical concepts **using simple, Super Detailed, Longer but to the point manner, with beginner-friendly English**.

- Provide detailed theoretical explanations and technical deep dives for intermediate to advance.
    
- Document cybersecurity tools, commands, techniques, algorithms, protocols, and methodologies.
    
- Include practical examples, diagrams, code snippets, and real-world scenarios.
    
- Connect related topics through Obsidian internal links.
    
- Maintain accurate, trustworthy, and verifiable technical information.
    
- Support continuous learning and future expansion.
    

### Target Audience

Assume the reader:

- Is learning cybersecurity from the fundamentals.
    
- May have super basic knowledge of the topic being discussed.
    
- Wants to understand how and why something works, not just memorize definitions.
    
- Wants both theoretical knowledge and practical implementation knowledge.
    

So write accordingly.

---

## 2. Vault Organization

The root directory contains the main project documentation:

|File|Purpose|
|---|---|
|`README.md`|Project overview, navigation, and vault usage instructions.|
|`AGENTS.md`|Main instructions and operating rules for AI agents.|
|`MEMORY.md`|Persistent project knowledge, important decisions, updates, and known issues.|
|`LOG.md`|Chronological record of changes performed by agents.|

> Keep `MEMORY.md` concise and decision-oriented. Put detailed technical knowledge in the actual notes and chronological activity in `LOG.md`. This prevents agent context from becoming unnecessarily large over time.

### Knowledge Domains

The vault is divided into the following primary domains:

1. Networking Fundamentals
    
2. System Security
    
3. Network Security
    
4. Cryptography
    
5. Linux and Ethical Hacking Tools
    
6. Operating System Security
    
7. Web Security
    
8. Penetration Testing
    
9. Digital Forensics
    
10. Malware Analysis
    
11. Identity and Access Management
    
12. Security Standards and Frameworks
    
13. Security Research and Case Studies
    
14. Practical Labs and CTFs
    
15. References and Resources
    

Each domain has its own directory and may contain additional subdirectories.

### Directory Management Rules

- Always inspect the existing directory structure before creating files.
    
- Place notes in their appropriate domain.
    
- **Do not create unnecessary directories.**
    
- Use descriptive filenames.
    
- Use PascalCase or kebab-case consistently with the existing directory naming conventions.
    
- Avoid duplicate notes covering the same subject.
    
- If a subject belongs to multiple domains, create its primary note in the most appropriate domain and link to it from other notes.
    
- Do not move or rename existing files without a clear reason.
    
- Never delete existing knowledge without explicit authorization.
    

---

## 3. Documentation Philosophy

The most important responsibility of an agent is producing high-quality educational documentation.

Notes must be descriptive, detailed, technically accurate, and easy to understand.

### 3.1 Beginner-Friendly Explanations

Use simple English throughout the vault.

Assume that the reader may be encountering the topic for the first time.

For every new technical concept:

1. Introduce the concept.
    
2. Explain what it means.
    
3. Explain why it exists.
    
4. Explain how it works.
    
5. Explain where it is used.
    
6. Explain its practical importance in cybersecurity.
7. Use callouts for most important text or topic overview or getting the point at a glance OR NOTES OR TLDR and callouts should be written like this:
	1. > [!title]+
	2. >
8. DO NOT EVER HIGHLIGHT ANY TEXT USING ==== TRY TO AVOID BOLD TEXTS TOO IF NEEDED TO BOLD TRY TO HAVE MINIMAL BOLD TEXT

Avoid unexplained technical language.

Whenever a technical jargon or unfamiliar term is introduced, immediately explain it in parentheses.

Example:

> A firewall is a network security mechanism that monitors and controls incoming and outgoing network traffic based on predefined rules. It acts as a security barrier between trusted and untrusted networks.

Another example:

> A buffer overflow (a condition where a program writes more data into a memory area than it can hold) can cause unexpected program behavior and potentially allow an attacker to execute malicious code.

Do not assume that the reader already understands technical terminology.

### 3.2 Detailed Theoretical Explanations

Do not write notes as short dictionary definitions.

Explain topics in depth.

Where applicable, include:

- Historical background and evolution.
    
- Core principles.
    
- Internal architecture.
    
- Underlying mechanisms.
    
- Components and their responsibilities.
    
- Step-by-step working processes.
    
- Algorithms and mathematical foundations.
    
- Protocol behavior.
    
- Real-world applications.
    
- Security implications.
    
- Advantages and limitations.
    
- Common mistakes and misconceptions.
    
- Related technologies.
    
- Current industry practices.
    

The depth should match the complexity of the topic.

A simple concept does not need unnecessary sections. An advanced topic should receive a thorough explanation.

### 3.3 Theory and Practical Knowledge

Balance theoretical and practical explanations.

For example, a note about TCP should not only explain what TCP is.

It should also explain:

- Why TCP was designed.
    
- How a connection is established.
    
- The three-way handshake.
    
- Sequence and acknowledgment numbers.
    
- Reliability and retransmission.
    
- Flow control and congestion control.
    
- TCP packet structure.
    
- Common TCP-related attacks.
    
- How to inspect TCP traffic using Wireshark.
    
- Relevant Linux commands and practical examples.
    

Apply the same depth-oriented approach to other topics.

---

## 4. Note Formatting and Presentation

Notes must be visually organized and comfortable to read in Obsidian.

Do not force every note into a single rigid template.

Different topics require different documentation structures.

For example:

- Cryptographic algorithms need mathematical explanations and algorithm steps.
    
- Network protocols need packet structures, communication flows, and state diagrams.
    
- Linux tools need installation instructions, commands, flags, and practical examples.
    
- Vulnerabilities need causes, exploitation mechanisms, impacts, and mitigations.
    
- Security frameworks need their structure, objectives, controls, and implementation guidance.
    
- Case studies need timelines, attack paths, impact, and lessons learned.
    

Choose the most appropriate structure for each subject.

### 4.1 Headings

Use Markdown headings to establish a clear hierarchy.

Example:

# TCP Protocol

## Introduction

## Architecture

### TCP Header

### Connection Establishment

#### SYN

#### SYN-ACK

#### ACK

Avoid excessive heading nesting.

### 4.2 Paragraphs

Use descriptive theory paragraphs to explain concepts.

- Prefer short, readable paragraphs.
    
- Explain technical processes in logical order.
    
- Avoid unnecessarily long sentences.
    
- Do not replace all theoretical explanations with bullet points.
    
- Use paragraphs for concepts that require continuous explanation.
    

### 4.3 Bullet Points

Use bullet points for organized information.

Use nested bullet points when a concept has multiple subcomponents.

Example:

- TCP provides reliable communication.
    
    - Data is delivered in sequence.
        
    - Lost segments can be retransmitted.
        
    - Duplicate data can be detected.
        
- TCP uses flow control.
    
    - Prevents a sender from overwhelming a receiver.
        
    - Uses a sliding window mechanism.
        

Use numbered lists for ordered procedures and sequential processes.

Avoid giant unstructured bullet lists.

### 4.4 Tables

Use tables when they improve comparison or organization.

Suitable examples:

- TCP vs UDP.
    
- Symmetric vs asymmetric encryption.
    
- Linux vs Windows security.
    
- Authentication vs authorization.
    
- Security tools and their purposes.
    
- Cryptographic algorithm comparisons.
    

Do not turn long theoretical explanations into tables.

---

## 5. Mermaid Diagrams

Diagrams are strongly encouraged whenever they help explain a concept.

Use Mermaid diagrams directly inside Markdown files.

Choose the diagram type according to the subject.

Supported examples:

- Flowcharts for processes.
    
- Sequence diagrams for communication.
    
- State diagrams for protocol states.
    
- Class diagrams for architecture.
    
- Entity relationship diagrams for data relationships.
    
- Mindmaps for conceptual organization.
    
- Timeline diagrams for historical events.
    

### Example: TCP Three-Way Handshake

```mermaid
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

### Diagram Rules

- Diagrams must accurately represent the underlying technical process.
    
- Add descriptive labels.
    
- Keep complex diagrams logically organized.
    
- Explain important diagram components in the surrounding text.
    
- Do not create diagrams merely for decoration.
    
- Use multiple smaller diagrams when a single diagram becomes difficult to understand.
    
- Validate Mermaid syntax before saving.
    

---

## 6. Code Blocks and Command Examples

Whenever code, commands, configuration, or scripts are relevant, include properly formatted code blocks.

Always specify the appropriate language identifier.

Examples:

Python:

```python
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

Bash:

```bash
[object Object],[object Object]
```

PowerShell:

```powershell
[object Object]
```

C:

```c
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

JSON:

```json
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

### Code Documentation Rules

- Explain what the code does.
    
- Explain important parameters and arguments.
    
- Explain the expected output.
    
- Include prerequisites when necessary.
    
- Include relevant installation instructions.
    
- Explain common errors.
    
- Use realistic examples.
    
- Avoid unexplained code dumps.
    
- Never present pseudocode as executable code.
    
- Use comments when they improve understanding.
    

For command-line tools, explain:

- Command syntax.
    
- Important flags.
    
- Purpose of each flag.
    
- Expected output.
    
- Practical use cases.
    
- Potential risks.
    

Clearly distinguish commands intended for authorized lab environments from commands that could affect real systems.

---

## 7. Images and External Visual Resources

Agents may use relevant online images when they materially improve understanding.

Possible image sources include:

- Official technical documentation.
    
- Official project repositories.
    
- Standards documentation.
    
- Reputable educational websites.
    
- Original diagrams from trustworthy research publications.
    

### Image Rules

- Prefer original diagrams and illustrations.
    
- Use images only when they add educational value.
    
- Never use irrelevant decorative images.
    
- Prefer high-resolution and readable images.
    
- Verify the image source.
    
- Respect copyright and licensing requirements.
    
- Attribute external images with a source link and relevant credits.
    
- Never hotlink an image from an unknown or unreliable website.
    
- Prefer downloading permitted images into a suitable `Assets/` subdirectory.
    
- Use descriptive filenames.
    

Embed images using Obsidian-compatible Markdown:

```markdown
[object Object]
```

For external images, include the source immediately below the image:

```markdown
[object Object],[object Object],[object Object]
```

Do not fabricate image sources or citations.

If a suitable image cannot be obtained, use a Mermaid diagram instead.

---

## 8. Obsidian Compatibility and Internal Linking

The vault must remain fully compatible with Obsidian.

Use internal links to connect related concepts.

Example:

```markdown
[object Object]
```

Link related concepts wherever they genuinely improve navigation.

### Linking Rules

- Use `[[Note Name]]` for internal links.
    
- Use aliases when a more readable label is needed.
    
- Avoid broken links.
    
- Do not create links to nonexistent notes unless the referenced note is intentionally planned.
    
- Prefer linking to existing notes.
    
- Connect foundational concepts to advanced topics.
    
- Avoid excessive linking that makes paragraphs difficult to read.
    

Example:

```markdown
[object Object]
```

### Frontmatter

Use YAML frontmatter when it provides useful metadata.

Example:

```yaml
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

Metadata values must be accurate.

Do not add unnecessary metadata fields to every note.

---

## 9. Research and Information Accuracy

Technical accuracy is mandatory SO HAVE LINKED REFERENCES AFTER EACH NOTES WITH CITATIONS.

Agents must research unfamiliar or potentially changing subjects before writing.

### Preferred Sources

Prioritize:

1. Official standards and RFC documents.
    
2. Official vendor documentation.
    
3. Official project documentation.
    
4. Peer-reviewed research papers.
    
5. Reputable cybersecurity organizations.
    
6. Established technical publications.
    
7. Trusted educational resources.
    

Examples of useful sources:

- IETF
    
- NIST
    
- OWASP
    
- MITRE
    
- CISA
    
- FIRST
    
- Linux man-pages
    
- Microsoft Learn
    
- OpenSSL Documentation
    
- Wireshark Documentation
    
- Official GitHub repositories
    

### Research Rules

- Verify technical claims before documenting them.
    
- Include references for important claims.
    
- Prefer primary sources over articles repeating other articles.
    
- Mention the version when version differences matter.
    
- Include publication or update dates when relevant.
    
- Distinguish established facts from research hypotheses.
    
- Never invent standards, CVEs, algorithm properties, commands, or specifications.
    
- If information cannot be verified, clearly state the uncertainty.
    
- Recheck time-sensitive security information before updating it.
    

### References Section

Include references at the end of substantive technical notes.

Example:

```markdown
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

Use direct and relevant references whenever possible.

---

## 10. Cybersecurity Practical Documentation

Practical documentation is an important part of this vault.

When documenting tools, techniques, vulnerabilities, and attack methodologies:

- Explain the underlying concept before showing commands.
    
- Explain the purpose of each technique.
    
- Describe the environment and prerequisites.
    
- Include reproducible examples.
    
- Explain expected results.
    
- Include detection and mitigation techniques.
    
- Explain limitations and potential side effects.
    

### Ethical and Legal Boundaries

All offensive security learning must be framed around authorized environments.

Acceptable environments include:

- Personal virtual machines.
    
- Intentionally vulnerable applications.
    
- Local Docker labs.
    
- CTF platforms.
    
- Authorized penetration testing environments.
    
- Systems for which explicit testing permission exists.
    

Do not encourage unauthorized access, disruption, data theft, or attacks against real systems.

For potentially dangerous procedures, include a clear safety warning and use isolated lab examples.

### Vulnerability Documentation

Where applicable, explain:

1. Vulnerability overview.
    
2. Root cause.
    
3. Affected components.
    
4. Attack prerequisites.
    
5. Technical mechanism.
    
6. Safe reproduction in a lab.
    
7. Potential impact.
    
8. Detection.
    
9. Mitigation.
    
10. References.
    

### Tool Documentation

Where applicable, explain:

1. Tool overview.
    
2. Purpose and use cases.
    
3. Installation.
    
4. Requirements.
    
5. Architecture or working mechanism.
    
6. Important commands.
    
7. Command flags.
    
8. Practical examples.
    
9. Expected output.
    
10. Common errors.
    
11. Limitations.
    
12. Defensive considerations.
    
13. References.
    

---

## 11. MEMORY.md — Persistent Project Memory

`MEMORY.md` is the persistent knowledge file for the vault.

It exists to ensure future agents understand important decisions and changes without having to reconstruct the entire project history.

It is not a duplicate of `LOG.md`.

### What Belongs in MEMORY.md

Record important information such as:

- Changes to vault architecture.
    
- Directory structure modifications.
    
- Documentation conventions.
    
- Important decisions.
    
- New research directions.
    
- Major documentation improvements.
    
- Known inaccuracies.
    
- Unresolved technical questions.
    
- Important bugs and their status.
    
- Deprecated documentation practices.
    
- Important cross-domain relationships.
    
- Changes to agent instructions.
    

### Memory Update Rules

- Read `MEMORY.md` before performing significant work.
    
- Update it when new information will materially affect future work.
    
- Keep entries concise but informative.
    
- Remove or mark obsolete information when it is no longer applicable.
    
- Preserve important historical decisions when they explain current architecture.
    
- Never store every minor file modification here.
    
- Never use memory as a replacement for actual technical documentation.
    

Suggested structure:

```markdown
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

---

## 12. LOG.md — Change History

`LOG.md` records meaningful actions performed by AI agents.

Every agent must append an entry after completing a meaningful task.

Never rewrite the entire log.

### What to Record

- Date and time.
    
- Action performed.
    
- Files created.
    
- Files modified.
    
- Files moved or renamed.
    
- Research completed.
    
- Important corrections.
    
- Issues discovered.
    
- Validation performed.
    

### Log Format

Use reverse chronological order, with the newest entry at the top.

Example:

```markdown
[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]
```

### Logging Rules

- Append a new entry for every meaningful completed task.
    
- Group related file changes into one entry.
    
- Do not log every individual line edit.
    
- Never fabricate completed work.
    
- Clearly distinguish completed, partial, and failed tasks.
    
- Record unresolved problems.
    
- Do not delete previous log entries.
    

---

## 13. Workflow for AI Agents

Follow this workflow whenever a task is assigned.

### Step 1 — Understand

- Read this `AGENTS.md`.
    
- Read `MEMORY.md`.
    
- Inspect the relevant directories.
    
- Check existing notes for overlapping content.
    
- Understand the requested subject.
    

### Step 2 — Research

- Identify the topic's prerequisites.
    
- Find reliable references.
    
- Verify important technical details.
    
- Identify related existing notes.
    
- Determine whether diagrams, code, tables, or images would improve the explanation.
    

### Step 3 — Plan

Determine:

- Which file should be created or updated.
    
- Which concepts should be covered.
    
- Which diagrams are needed.
    
- Which practical examples are relevant.
    
- Which existing notes should be linked.
    

Do not overcomplicate simple tasks.

### Step 4 — Write

Create or update the documentation.

Ensure that:

- The explanation is beginner-friendly.
    
- The theory is sufficiently detailed.
    
- Technical terminology is explained.
    
- The structure fits the topic.
    
- Diagrams are accurate.
    
- Code examples are properly labeled.
    
- Internal links are valid.
    
- References are included.
    

### Step 5 — Validate

Before finishing:

- Check Markdown formatting.
    
- Check YAML frontmatter where used.
    
- Validate Mermaid diagrams.
    
- Check code blocks.
    
- Check internal links.
    
- Verify references.
    
- Check for duplicate explanations.
    
- Ensure the note is saved in the correct directory.
    

### Step 6 — Update Project Records

- Update `MEMORY.md` if persistent project knowledge changed.
    
- Append a meaningful entry to `LOG.md`.
    
- Update relevant dashboard or index files when necessary.
    

### Step 7 — Report

Provide a concise completion report containing:

- Files created.
    
- Files updated.
    
- Main topics covered.
    
- Research references used.
    
- Validation performed.
    
- Remaining issues.
    

Never report work as completed if it has not been completed or validated.

---

## 14. Quality Standards

Every substantive note should meet these standards:

|Quality Area|Requirement|
|---|---|
|Accuracy|Technically verified|
|Readability|Simple, clear English|
|Depth|Detailed explanations|
|Structure|Logical and topic-specific|
|Theory|Explains how and why|
|Practicality|Relevant examples and exercises|
|Diagrams|Mermaid where useful|
|Code|Correct language identifiers|
|Linking|Relevant Obsidian links|
|References|Trustworthy sources|
|Maintenance|Updated when necessary|

### Avoid These Practices

- Writing extremely short notes for complex subjects.
    
- Copying content without understanding or verifying it.
    
- Using unexplained jargon.
    
- Generating repetitive filler paragraphs.
    
- Creating unnecessary headings.
    
- Using a rigid template for every topic.
    
- Adding meaningless diagrams.
    
- Including code without explaining it.
    
- Using outdated or deprecated commands without warnings.
    
- Inventing references.
    
- Duplicating existing notes.
    
- Marking unverified information as verified.
    

---

## 15. Final Operating Principle

The primary objective is understanding, not simply accumulating Markdown files.

A successful note should allow a beginner to understand the subject, explain it to someone else, recognize it in a real technical environment, and apply the knowledge in an appropriate practical setting.

Prioritize:

**Accuracy → Understanding → Depth → Practical Application → Organization**

Treat this vault as a continuously maintained cybersecurity textbook and personal research knowledge base.

Every contribution must improve its educational value.