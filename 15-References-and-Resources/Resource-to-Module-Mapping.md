---
title: Resource-to-Module Mapping
module: References and Resources
category: Master
resource_type: index
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - mapping
  - modules
  - navigation
url: https://attack.mitre.org/
related_modules:
  - "01-Networking-Fundamentals"
  - "02-System-Security"
  - "03-Network-Security"
  - "04-Cryptography"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "06-Operating-System-Security"
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "09-Digital-Forensics"
  - "10-Malware-Analysis"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "16-OSINT-and-Information-Gathering"
---

# Resource-to-Module Mapping

This note connects the reference library to the rest of the vault. It answers one question. When a reader finds a useful resource, which learning module does it support? The answer is a set of real folder names. Every folder name in this note was checked against the vault root directory.

> [!info]+ Key idea
>
> Each resource type maps to one primary module folder and several secondary module folders. Use only the 13 verified folder names listed here. Link resources with wiki links, and write module folders as path text.

---

## 1. Purpose and scope

A resource is useful only when a learner can place it. A book on TCP belongs near the networking notes. A cheat sheet on Burp Suite belongs near the web security notes. A standard such as NIST SP 800-63 belongs near identity notes. This mapping makes those placements explicit.

The mapping has two directions. The forward direction starts with a resource type and finds the modules it serves. The reverse direction starts with a module and finds the resources that serve it. Both directions are useful. A learner planning a topic uses the reverse direction. A cataloger adding a resource uses the forward direction.

The scope is limited on purpose. This note maps to 13 module folders. Those folders are the subject modules of the vault. Other folders exist at the vault root for dashboards, research and case studies, labs, archives, and personal work. They are outside the scope of this mapping and are not used as targets here. Keeping the target list small keeps the mapping reliable.

> [!warning]+ Real folder names only
>
> Do not create a wiki link to a module folder. Module folders are written as path text such as `01-Networking-Fundamentals/`. Wiki links are reserved for the 280 notes in the References and Resources inventory. Never invent a folder name.

---

## 2. Verified module folders

The table below lists every folder used as a mapping target. Each name was confirmed by listing the vault root directory. The count column is the numeric prefix. The prefix helps a reader find the folder in a file browser.

| Prefix | Folder name | Short subject |
|---:|---|---|
| 01 | `01-Networking-Fundamentals/` | Network basics, protocols, and addressing |
| 02 | `02-System-Security/` | Host and system hardening concepts |
| 03 | `03-Network-Security/` | Defensive network controls and monitoring |
| 04 | `04-Cryptography/` | Algorithms, keys, and protocols |
| 05 | `05-Linux-and-Ethical-Hacking-Tools/` | Linux practice and tool use |
| 06 | `06-Operating-System-Security/` | Windows and Linux platform security |
| 07 | `07-Web-Security/` | Web vulnerabilities and defenses |
| 08 | `08-Penetration-Testing/` | Authorized testing methodology |
| 09 | `09-Digital-Forensics/` | Evidence and investigation |
| 10 | `10-Malware-Analysis/` | Malware behavior and analysis |
| 11 | `11-Identity-and-Access-Management/` | Identity, authentication, and authorization |
| 12 | `12-Security-Standards-and-Frameworks/` | Standards, controls, and policy |
| 16 | `16-OSINT-and-Information-Gathering/` | Open source collection and analysis |

The numbering is not continuous in this mapping. Folder 13 and folder 14 exist in the vault but are not targets here. Folder 15 is this domain. Folder 16 is included because open source intelligence, abbreviated OSINT, is a learning subject that references support directly. The gap in numbering is not an error.

---

## 3. Mapping method

A resource rarely serves one module only. [[Wireshark-Filters-Cheat-Sheet]] serves networking, network security, forensics, and penetration testing. The mapping records a primary module and a list of secondary modules. The primary module is where the concept belongs. The secondary modules are where the resource is used.

Use these rules when you map a resource.

1. Identify the resource type. Is it a book, a cheat sheet, a course, documentation, a paper, a link, or a website?
2. State the main subject of the resource in one sentence.
3. Choose the primary module folder. Match the subject, not the tool. A tool sheet is often used in several modules.
4. Add secondary folders only when the resource is genuinely useful there. Do not add a folder just to be generous.
5. Verify that each folder name is in the table in section 2.
6. Write the folder as path text. Write the resource as a wiki link from the inventory.
7. Record the mapping in the relevant category index as well as here.

The diagram below shows the decision flow. It is a workflow for a cataloger. A learner does not need to follow it.

```mermaid
flowchart TD
  A["Start with a resource"] --> B["Identify its type"]
  B --> C["State its main subject"]
  C --> D["Choose one primary module"]
  C --> E["List genuine secondary modules"]
  D --> F["Check folder against verified list"]
  E --> F
  F --> G["Write folders as path text"]
  G --> H["Link the note with a wiki link"]
  H --> I["Update the category index"]
```

The flow has one decision point at the subject step. The subject decides the primary folder. The secondary list is built from real use, not from guesswork. The verification step stops a cataloger from writing a folder that does not exist. The final step keeps the category index in step with this note.

---

## 4. Resource type matrix

The matrix below is the forward mapping. Each row is a major resource type. The primary column holds the module where the type most often belongs. The secondary column holds other modules that use it. The example column holds wiki links to inventory notes.

| Resource type | Primary module folder | Secondary module folders | Example notes |
|---|---|---|---|
| Networking books | `01-Networking-Fundamentals/` | `03-Network-Security/`, `12-Security-Standards-and-Frameworks/` | [[Computer-Networks-Tanenbaum]], [[TCP-IP-Illustrated-Stevens]] |
| Systems books | `02-System-Security/` | `06-Operating-System-Security/`, `05-Linux-and-Ethical-Hacking-Tools/` | [[The-Linux-Programming-Interface-Kerrisk]], [[Windows-Internals-Russinovich]] |
| Cryptography books | `04-Cryptography/` | `07-Web-Security/`, `11-Identity-and-Access-Management/` | [[Applied-Cryptography-Schneier]], [[Cryptography-and-Network-Security-Stallings]] |
| Web security books | `07-Web-Security/` | `08-Penetration-Testing/`, `11-Identity-and-Access-Management/` | [[The-Web-Application-Hackers-Handbook]], [[Web-Application-Security-Book]] |
| Offensive books | `08-Penetration-Testing/` | `05-Linux-and-Ethical-Hacking-Tools/`, `16-OSINT-and-Information-Gathering/` | [[Gray-Hat-Hacking]], [[Metasploit-Penetration-Testing-Cookbook]] |
| Forensics books | `09-Digital-Forensics/` | `10-Malware-Analysis/`, `08-Penetration-Testing/` | [[The-Art-of-Memory-Forensics]], [[Digital-Forensics-with-Open-Source-Tools]] |
| Malware books | `10-Malware-Analysis/` | `09-Digital-Forensics/`, `02-System-Security/` | [[Practical-Malware-Analysis]], [[Malware-Analysts-Cookbook]] |
| Identity books | `11-Identity-and-Access-Management/` | `12-Security-Standards-and-Frameworks/`, `07-Web-Security/` | [[Identity-and-Access-Management-Book]], [[OSINT-Book]] |
| Networking cheat sheets | `01-Networking-Fundamentals/` | `03-Network-Security/`, `09-Digital-Forensics/` | [[TCP-IP-Cheat-Sheet]], [[DNS-Cheat-Sheet]] |
| Linux cheat sheets | `05-Linux-and-Ethical-Hacking-Tools/` | `06-Operating-System-Security/`, `02-System-Security/` | [[Linux-Commands-Cheat-Sheet]], [[Bash-Scripting-Cheat-Sheet]] |
| Windows cheat sheets | `06-Operating-System-Security/` | `02-System-Security/`, `11-Identity-and-Access-Management/` | [[Active-Directory-Cheat-Sheet]], [[Group-Policy-Cheat-Sheet]] |
| Security tool sheets | `08-Penetration-Testing/` | `03-Network-Security/`, `09-Digital-Forensics/`, `10-Malware-Analysis/` | [[Nmap-Cheat-Sheet]], [[Volatility-Cheat-Sheet]] |
| Web and crypto sheets | `07-Web-Security/` | `04-Cryptography/`, `11-Identity-and-Access-Management/` | [[JWT-Validation-Cheat-Sheet]], [[AES-Cheat-Sheet]] |
| Identity sheets | `11-Identity-and-Access-Management/` | `07-Web-Security/`, `12-Security-Standards-and-Frameworks/` | [[OAuth2-Cheat-Sheet]], [[Kerberos-Cheat-Sheet]] |
| Forensics sheets | `09-Digital-Forensics/` | `10-Malware-Analysis/`, `08-Penetration-Testing/` | [[Disk-Analysis-Cheat-Sheet]], [[PCAP-Analysis-Cheat-Sheet]] |
| Foundational courses | `12-Security-Standards-and-Frameworks/` | `01-Networking-Fundamentals/`, `05-Linux-and-Ethical-Hacking-Tools/` | [[Cisco-Networking-Academy]], [[MIT-OpenCourseWare-Security]] |
| Security courses | `08-Penetration-Testing/` | `07-Web-Security/`, `09-Digital-Forensics/` | [[TryHackMe]], [[PortSwigger-Web-Security-Academy]] |
| Standards documentation | `12-Security-Standards-and-Frameworks/` | all other modules | [[NIST-Publications]], [[OWASP-Documentation]] |
| Platform documentation | `06-Operating-System-Security/` | `05-Linux-and-Ethical-Hacking-Tools/`, `07-Web-Security/` | [[Linux-Documentation]], [[Python-Documentation]] |
| Tool documentation | `05-Linux-and-Ethical-Hacking-Tools/` | `08-Penetration-Testing/`, `09-Digital-Forensics/` | [[Nmap-Documentation]], [[Wireshark-Documentation]] |
| RFC notes | `01-Networking-Fundamentals/` | `04-Cryptography/`, `07-Web-Security/`, `11-Identity-and-Access-Management/` | [[RFC-793-TCP]], [[RFC-9700-OAuth-Security]] |
| Paper summaries | `12-Security-Standards-and-Frameworks/` | `10-Malware-Analysis/`, `09-Digital-Forensics/` | [[Paper-ATT-CK-Framework]], [[Paper-ROP-Security]] |
| Advisories and organizations | `12-Security-Standards-and-Frameworks/` | `03-Network-Security/`, `10-Malware-Analysis/` | [[CISA]], [[MITRE-ATT-CK]] |
| Threat intel links | `10-Malware-Analysis/` | `03-Network-Security/`, `16-OSINT-and-Information-Gathering/` | [[VirusTotal]], [[Shodan]] |
| Datasets and labs | `08-Penetration-Testing/` | `09-Digital-Forensics/`, `16-OSINT-and-Information-Gathering/` | [[CTF-Platforms]], [[NIST-CFReDS]] |
| Technical websites | `12-Security-Standards-and-Frameworks/` | `03-Network-Security/`, `08-Penetration-Testing/` | [[Krebs-on-Security]], [[Schneier-on-Security]] |

Standards documentation differs from other rows. A standard can support every module. The row says all other modules rather than list them. This is a deliberate shorthand. It does not create a broken folder name.

### 4.1 How to read a row

A row has four columns. Read them in order. The resource type tells you what kind of note you are dealing with. The primary folder tells you where the concept belongs. The secondary folders tell you where the note is used. The example notes give you a concrete entry point.

The primary folder is a teaching decision. It answers the question, where would a learner first meet this idea? The secondary folders are usage decisions. They answer the question, where will this note be opened again? These two answers often differ. [[Wireshark-Filters-Cheat-Sheet]] teaches packet inspection. Its primary home is `01-Networking-Fundamentals/`. Its secondary homes are `03-Network-Security/`, `09-Digital-Forensics/`, and `08-Penetration-Testing/`. A learner meets the filters in networking. The same learner reopens the sheet during a detection exercise or a forensics case.

Do not read the matrix as a strict rule. It is a starting point. A book on offensive security can support a forensics learner who studies attacker behavior. The matrix records the common case. The module sections below record the detail.

### 4.2 Worked examples

Three examples show the method from section 3 in use. Each example starts with a real inventory note.

Example one. A cataloger adds [[Kerberos-Cheat-Sheet]]. The type is a cheat sheet. The main subject is a network authentication protocol. The primary folder is `11-Identity-and-Access-Management/`. The secondary folders are `12-Security-Standards-and-Frameworks/` and `06-Operating-System-Security/`, because directory services use Kerberos. All three folder names are in section 2. The note is written as a wiki link. The folders are written as path text.

Example two. A cataloger adds [[RFC-9846-TLS-1-3]]. The type is a documentation note. The main subject is the TLS 1.3 specification. The primary folder is `04-Cryptography/`. The secondary folders are `07-Web-Security/` and `01-Networking-Fundamentals/`. The note records that this Request for Comments obsoletes an earlier specification. The status is checked before the note is marked current.

Example three. A cataloger adds [[MalwareBazaar]]. The type is a useful link. The main subject is a malware sample service. The primary folder is `10-Malware-Analysis/`. The secondary folders are `03-Network-Security/` and `16-OSINT-and-Information-Gathering/`. The note states the access model. The note also states that samples must be handled in an isolated lab.

These examples cover the three most common cases. A protocol note maps to identity or cryptography. A standard note maps to its subject and to governance. A service note maps to analysis and to collection. The same steps work for a book or a course.

---

## 5. Mapping by module

The forward matrix answers the cataloger's question. This section answers the learner's question. For each module, it lists the resource types that help and gives example notes. The folder names are path text. The example notes are wiki links from the inventory.

### 5.1 01-Networking-Fundamentals

Folder `01-Networking-Fundamentals/` is the home of protocol concepts. Networking books, networking cheat sheets, and core Request for Comments notes map here first. [[Computer-Networks-Tanenbaum]] gives the broad theory. [[OSI-Model-Cheat-Sheet]] and [[Subnetting-Cheat-Sheet]] support practice. [[RFC-791-IP]] and [[RFC-793-TCP]] give the official definitions. Network security notes in `03-Network-Security/` build on this base.

### 5.2 02-System-Security

Folder `02-System-Security/` covers host concepts. System books and platform cheat sheets map here. [[Practical-Unix-and-Internet-Security]] and [[Linux-Security-Hardening-Book]] are good book entries. [[File-Permissions-Cheat-Sheet]] and [[User-and-Group-Cheat-Sheet]] support lab work. The folder `06-Operating-System-Security/` handles the platform detail that follows these concepts.

### 5.3 03-Network-Security

Folder `03-Network-Security/` covers defense. Network cheat sheets, packet tool sheets, and advisory links map here. [[Wireshark-Filters-Cheat-Sheet]] and [[tcpdump-Cheat-Sheet]] support inspection. [[Suricata-Cheat-Sheet]] and [[Zeek-Cheat-Sheet]] support detection. [[CISA]] and [[Cisco-Talos]] give current advisories. The same tools also serve `09-Digital-Forensics/`.

### 5.4 04-Cryptography

Folder `04-Cryptography/` covers algorithms and keys. Cryptography books, crypto cheat sheets, and crypto RFC notes map here. [[Serious-Cryptography-Aumasson]] gives modern practice. [[Hashing-Cheat-Sheet]], [[AES-Cheat-Sheet]], and [[RSA-Cheat-Sheet]] give quick reference. [[RFC-7519-JWT]] and [[RFC-7636-PKCE]] connect crypto to web identity. The folder `11-Identity-and-Access-Management/` uses many of the same notes.

### 5.5 05-Linux-and-Ethical-Hacking-Tools

Folder `05-Linux-and-Ethical-Hacking-Tools/` is the practice home. Linux cheat sheets and tool documentation map here. [[Linux-Commands-Cheat-Sheet]] and [[Bash-Scripting-Cheat-Sheet]] build fluency. [[OpenSSH-Documentation]] and [[Nmap-Documentation]] explain tools from the source. The scripts in [[Python-Local-Network-Scanner]] must run only in an authorized local lab. This rule is repeated in every script note.

### 5.6 06-Operating-System-Security

Folder `06-Operating-System-Security/` covers platform security. Windows cheat sheets and platform documentation map here. [[Windows-Administration-Cheat-Sheet]], [[Sysinternals-Cheat-Sheet]], and [[PowerShell-Cheat-Sheet]] support Windows study. [[Microsoft-Learn-Documentation]] is the official source. [[Active-Directory-Cheat-Sheet]] also serves `11-Identity-and-Access-Management/`.

### 5.7 07-Web-Security

Folder `07-Web-Security/` covers web flaws and defenses. Web cheat sheets, web books, and web courses map here. [[HTTP-Headers-Cheat-Sheet]], [[CORS-Cheat-Sheet]], and [[CSP-Cheat-Sheet]] give fast reference. [[XSS-Prevention-Cheat-Sheet]] and [[SQL-Injection-Prevention-Cheat-Sheet]] give defense steps. [[PortSwigger-Web-Security-Academy]] supplies labs. [[OWASP-Documentation]] supplies current guidance. The folder `12-Security-Standards-and-Frameworks/` owns the standard itself.

### 5.8 08-Penetration-Testing

Folder `08-Penetration-Testing/` covers authorized testing. Offensive books, security tool sheets, and labs map here. [[Gray-Hat-Hacking]] gives method. [[Metasploit-Cheat-Sheet]], [[Gobuster-Cheat-Sheet]], and [[SQLMap-Cheat-Sheet]] give tool steps. [[CTF-Platforms]] gives legal practice space. Every offensive note in this mapping assumes explicit permission. No note supports access to a real system without that permission.

### 5.9 09-Digital-Forensics

Folder `09-Digital-Forensics/` covers evidence work. Forensics books, forensics sheets, and dataset links map here. [[The-Art-of-Memory-Forensics]] gives depth. [[Evidence-Acquisition-Cheat-Sheet]] and [[Timeline-Analysis-Cheat-Sheet]] give practice steps. [[Autopsy-Cheat-Sheet]] and [[Volatility-Cheat-Sheet]] cover tools. [[DFRWS]] and [[Digital-Corpora]] provide community data. The folder `10-Malware-Analysis/` shares several tools.

### 5.10 10-Malware-Analysis

Folder `10-Malware-Analysis/` covers malicious code. Malware books, reversing tools, and threat intel map here. [[Practical-Malware-Analysis]] and [[Practical-Reverse-Engineering]] give method. [[YARA-Cheat-Sheet]] and [[Ghidra-Cheat-Sheet]] give tool steps. [[MalwareBazaar]], [[VirusTotal]], and [[URLhaus]] give samples and indicators. All analysis must run in an isolated lab.

### 5.11 11-Identity-and-Access-Management

Folder `11-Identity-and-Access-Management/` covers identity. Identity books, identity sheets, and identity RFC notes map here. [[OAuth2-Cheat-Sheet]], [[OIDC-Cheat-Sheet]], and [[SAML-Cheat-Sheet]] give protocol reference. [[RFC-9700-OAuth-Security]] records the current security best practice. [[RBAC-ABAC-Cheat-Sheet]] and [[MFA-Cheat-Sheet]] cover access models. The National Institute of Standards and Technology publication on digital identity supports this module through [[NIST-Publications]].

### 5.12 12-Security-Standards-and-Frameworks

Folder `12-Security-Standards-and-Frameworks/` covers governance. Standards documentation, paper summaries, advisories, and website notes map here. [[NIST-Publications]], [[OWASP-Documentation]], [[MITRE-Documentation]], and [[CIS-Documentation]] give the main frameworks. [[MITRE-ATT-CK]] gives adversary behavior. [[Paper-CVSS-Metrics]] gives scoring research. This module is the widest consumer of the reference library.

### 5.13 16-OSINT-and-Information-Gathering

Folder `16-OSINT-and-Information-Gathering/` covers public-source collection. OSINT books, search services, and recon tools map here. [[OSINT-Book]] gives method. [[Shodan]], [[Censys]], and [[GreyNoise]] give search services. Some common recon tools have no note in this inventory, so this mapping does not link to them. [[Nmap-Cheat-Sheet]] is used for authorized discovery only. The folder is new in the vault sequence but the reference support is real.

---

## 6. Reverse lookup

A learner who knows the module can use the table below. Each row names the module and the reference folders that serve it. The reference folders are path text inside this domain.

| Module folder | Reference folders that serve it |
|---|---|
| `01-Networking-Fundamentals/` | `Books/`, `Cheat-Sheets/`, `Documentation/` |
| `02-System-Security/` | `Books/`, `Cheat-Sheets/`, `Documentation/` |
| `03-Network-Security/` | `Cheat-Sheets/`, `Documentation/`, `Useful-Links/` |
| `04-Cryptography/` | `Books/`, `Cheat-Sheets/`, `Documentation/` |
| `05-Linux-and-Ethical-Hacking-Tools/` | `Cheat-Sheets/`, `Documentation/`, `Courses/` |
| `06-Operating-System-Security/` | `Books/`, `Cheat-Sheets/`, `Documentation/` |
| `07-Web-Security/` | `Books/`, `Cheat-Sheets/`, `Courses/`, `Documentation/` |
| `08-Penetration-Testing/` | `Books/`, `Cheat-Sheets/`, `Courses/`, `Useful-Links/` |
| `09-Digital-Forensics/` | `Books/`, `Cheat-Sheets/`, `Useful-Links/`, `Research-Papers/` |
| `10-Malware-Analysis/` | `Books/`, `Cheat-Sheets/`, `Useful-Links/`, `Research-Papers/` |
| `11-Identity-and-Access-Management/` | `Books/`, `Cheat-Sheets/`, `Documentation/` |
| `12-Security-Standards-and-Frameworks/` | `Documentation/`, `Useful-Links/`, `Websites/`, `Research-Papers/` |
| `16-OSINT-and-Information-Gathering/` | `Books/`, `Useful-Links/`, `Cheat-Sheets/` |

The reverse table is broad by design. Most modules draw from three or four reference folders. A learner should start with the cheat sheet folder when speed matters. Start with books when depth matters. Start with documentation when exact syntax or official status matters.

A module can also be reached from more than one row in the forward matrix. This is expected. The rows describe resources, not modules. Two resource types can serve the same module in different ways. A book gives the theory and a cheat sheet gives the command. The learner needs both. The reverse table collapses those rows into one line per module so the view stays short. Use the forward matrix when you hold a resource in your hand. Use this reverse table when you hold a topic in your head.

---

## 7. Rules and common errors

Keep these rules when you add a mapping.

1. Do not link to a folder that does not exist. Check section 2 first.
2. Do not use a wiki link for a folder. Use path text.
3. Do not link to a note outside the 280-note inventory. A missing note is not a planned note unless the plan says so.
4. Do not invent a tool name. In section 5.13, a common recon tool was intentionally not linked because it has no inventory note.
5. Do not map an offensive resource to a real target. Offensive notes assume a lab or explicit permission.
6. Do not claim that a standard is current without a verification date.

Three errors appear often. The first is mapping by tool name instead of subject. A scanner used in a lab is not automatically a network security resource. The second is adding too many secondary folders. A resource that serves every module serves none well. The third is stale status. A course that changed provider or price must be updated in its own note and in the category index.

> [!important]+ Permission boundary
>
> Penetration testing and OSINT resources in this mapping are for authorized work only. Use personal virtual machines, vulnerable labs, CTF platforms, or systems with written permission. This note never supports unauthorized access.

---

## 8. Maintenance

When a new module folder is created in the vault, add it to section 2 only after you confirm it exists on disk. Then decide which resource types map to it. When a resource note is added, update the forward matrix and the matching module subsection. When a resource note is retired, remove its wiki links here and in the category index.

This note does not edit the root records. The project owner maintains `MEMORY.md` and `LOG.md`. Issues with links belong in `15-References-and-Resources/ISSUES.md`. The overall build plan stays in `15-References-and-Resources/LEARNING-PLAN.md`.

Use [[Resource-Quality-Framework]] to judge any resource before you add it to this mapping. Use [[00-Master-Resource-Index]] to find its category index. Those two notes and this one form the navigation layer of the domain.

---

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27. Verified reachable.
- [RFC Editor](https://www.rfc-editor.org/) — Internet Engineering Task Force. Accessed 2026-11-27.
- [National Institute of Standards and Technology](https://www.nist.gov/) — NIST. Accessed 2026-11-27. Verified reachable.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
