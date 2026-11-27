---
title: CTF Platforms
module: References and Resources
category: Useful Links
resource_type: practice-directory
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - ctf
  - practice
  - labs
  - hack-the-box
  - tryhackme
  - overthewire
url: https://ctftime.org/
related_modules:
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 08-Penetration-Testing/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# CTF Platforms

> [!info]+ Key idea
>
> Capture the Flag platforms provide authorized environments for practising security skills. This note records verified entry points and explains how to choose one.

## 1. Purpose and Scope

A Capture the Flag competition, abbreviated CTF, is an exercise where participants solve security challenges to find a flag, which is a secret string. CTFs provide permission by design. That makes them the safest way for a beginner to practise offensive techniques.

This note is a directory, not a review of every platform. It records four verified entry points:

- CTFtime at `https://ctftime.org/` — an event calendar and scoreboard for CTF competitions.
- Hack The Box at `https://www.hackthebox.com/` — a platform with practice machines and challenges.
- TryHackMe at `https://tryhackme.com/` — a guided learning platform with hosted rooms.
- OverTheWire Wargames at `https://overthewire.org/wargames/` — text based challenges focused on Linux and security fundamentals.

All four URLs returned HTTP 200 on 2026-11-27. A fifth address for a popular beginner CTF did not resolve from this environment and is therefore not listed.

> [!warning]+ Permission
>
> A platform grants permission only inside its own scope. Follow each platform's rules. Do not reuse a technique against a system outside the exercise.

## 2. Record

| Field | Value |
|---|---|
| Name | CTF Platforms (directory) |
| Official URL | https://ctftime.org/ |
| Organization | Multiple providers: CTFtime, Hack The Box, TryHackMe, OverTheWire |
| Category | Labs Datasets and Learning |
| Purpose | Provide authorized practice environments for security learners |
| Main features | Event calendar, scoreboards, guided rooms, vulnerable machines, wargames |
| Access requirements | Browser. Free tiers exist. Accounts may be required. Some features are paid. |
| Free or paid status | Free options exist on the verified platforms. Paid tiers are separate and not priced here. |
| API availability | Not verified for this directory note. Read each platform's documentation. |
| Practical use cases | Skill practice, CTF training, team exercises, beginner progression |
| Limitations | Platforms change content. Free tiers have limits. Not a substitute for structured study. |
| Related vault modules | `05-Linux-and-Ethical-Hacking-Tools/`, `08-Penetration-Testing/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

CTFtime aggregates event information. A learner can see upcoming competitions, past events, and scoreboards. It is a discovery tool rather than a lab host.

Hack The Box offers machines and challenges. A user connects through the platform's network or VPN. That creates a defined boundary. The platform is suitable after a learner understands basic Linux commands.

TryHackMe offers guided rooms. A beginner can follow a path with explanations and tasks. That structure is useful before attempting open ended CTFs.

OverTheWire Wargames are text based. They focus on command line skills, file permissions, and basic exploitation concepts. They are a good first step because they need only a secure shell client.

```mermaid
flowchart TD
  A["Beginner with basic Linux skills"] --> B["OverTheWire wargames"]
  B --> C["Guided rooms on a learning platform"]
  C --> D["Timed CTF event"]
  D --> E["Write a solve note"]
```

The diagram shows a progression. Each stage builds on the previous one. A solve note at the end turns play into learning.

## 4. Why This Resource Is Useful

CTFs supply permission. That is their greatest value. A learner can try a technique without legal risk when the platform grants scope.

They also build speed and confidence. Repeated practice makes command syntax familiar. A student who has solved a few small challenges reads a write up with much better understanding.

The variety supports the whole vault. Linux challenges support `05-Linux-and-Ethical-Hacking-Tools/`. Web challenges support `07-Web-Security/`. Forensics challenges support `09-Digital-Forensics/`.

## 5. Practical Use in Authorized Work

1. Choose a platform that matches your current level.
2. Read the rules and confirm the allowed scope.
3. Start with one beginner challenge.
4. Keep a lab notebook with commands, results, and mistakes.
5. Write a solve note in your own words, not a copied write up.
6. Identify the weakest step and study it in the relevant vault module.
7. Move to a harder challenge only after the note is complete.
8. Never apply a CTF technique to a real system.

A solve note should explain the why. A flag without understanding has little educational value.

## 6. Access Requirements and Cost

The verified platforms have public entry pages. Accounts are used to save progress. Free tiers exist. Paid subscriptions add content or features. This note does not quote prices because none were verified.

A virtual machine is recommended. Keep challenge work separate from personal accounts and files.

## 7. API Availability

No platform application programming interface was verified for this directory note. Each provider may publish its own documentation. A learner should read it before writing automation.

> [!warning+] Do not automate without permission
>
> Many platforms restrict automated scanning. Read the rules. Manual work is appropriate for learning.

## 8. Limitations and Cautions

Platform content changes. A challenge may be retired. Cite the platform and the date rather than a challenge name alone.

Free tiers have limits. A learner may need to wait or choose another platform. That is normal.

CTF problems are simplified. Real environments have logging, patching, and legal constraints. Use CTFs to build fundamentals, then study the domain modules for depth.

## 9. Reliability and Source Type

Directory of third party platforms. Verification used direct fetches of four entry URLs. All returned HTTP 200. One additional popular beginner CTF address failed to resolve and was excluded.

## 10. Related Vault Modules and Notes

- `05-Linux-and-Ethical-Hacking-Tools/` for command practice.
- `08-Penetration-Testing/` for methodology.
- `14-Practical-Labs-and-CTFs/` for study planning.
- `[[PortSwigger-Academy-Links]]` for web specific labs.
- `[[Digital-Corpora]]` for forensic datasets.

## 11. Verification Record

On 2026-11-27, `https://ctftime.org/`, `https://www.hackthebox.com/`, `https://tryhackme.com/`, and `https://overthewire.org/wargames/` returned HTTP 200. Status is `MAINTAINED`.

## Extended Study Notes

### Guided Session

Begin by writing down your current skill level and the module you are studying. A learner who has just finished basic Linux commands should start with text based wargames. A learner who has studied web vulnerabilities should start with guided web rooms. This choice prevents frustration and wasted time.

Create a dedicated lab profile in your browser and a separate virtual machine. Never reuse a personal browser session for a challenge. The habit protects your accounts from a malicious page and keeps challenge cookies separate from real ones.

Read the rules of the platform before the first task. Rules define the allowed scope. A rule that forbids automated scanning must be obeyed. A rule that restricts a machine to one network must be respected. Write the rules in your lab notebook.

Start with the easiest challenge in the chosen topic. Set a time limit of thirty minutes. If you cannot solve it, read the hint rather than a full write up. A hint preserves the learning step that a full solution removes.

Record every command you run and what it returned. A command list without interpretation is not a study note. Add one sentence after each command explaining what you learned. That habit turns repetition into knowledge.

After solving, write the root cause in your own words. Identify the mistake or misconfiguration that made the challenge possible. Map it to a module in the vault. That step connects play to the rest of your learning.

Compare your solution with one published write up only after you have finished. Note what the author saw that you missed. Record it as a technique, not as a feeling.

Repeat with a harder challenge in the same topic. The second challenge should reveal whether the first lesson was understood. If it does not, revisit the module instead of collecting more flags.

### Terms and Meanings

A flag is the secret string that marks a solved challenge. It proves that the objective was reached. It does not prove that the learner understood the method.

A jeopardy style event presents independent challenges across categories. A participant can choose the order. This format is common in beginner competitions.

An attack and defence event gives each team a service to defend and time to attack others. It teaches both sides of an operation. It requires more preparation than a jeopardy event.

A room is a guided unit on a learning platform. It usually includes explanation, tasks, and a final objective. Rooms are a good bridge between reading and open ended challenges.

A machine is a virtual system with a defined objective. It may require enumeration and exploitation. Use only the network provided by the platform.

A write up is someone else's solution. It is useful after an attempt. Reading one first removes the problem solving practice.

### Review Questions

1. Why is permission by design the main advantage of a CTF platform?
2. Name two differences between a guided room and a jeopardy challenge.
3. What should you record after each command in a challenge?
4. Why should a full write up wait until after your attempt?
5. How would you map a solved challenge to a vault module?
6. What rule would stop you from scanning a platform network?
## Worked Scenario and Comparison

### Scenario: A First Weekend Lab

A learner has completed basic Linux exercises and wants a first challenge. They choose a text based wargame because it needs only a terminal. They create a new virtual machine and record its snapshot name in a notebook. They open the first level and read the description twice. The description mentions a hidden file. Instead of guessing, the learner lists all files including hidden ones and records the output.

The next level involves file permissions. The learner reviews the permissions cheat sheet in `15-References-and-Resources/Cheat-Sheets/` before acting. They write one sentence explaining why a world readable file matters. After solving the level, they write the flag and the command in the notebook. They also write the mistake they made on the first attempt.

On the second day, the learner tries a web room. They create a separate browser profile. They read the room rules and confirm that the target belongs to the platform. They solve the first task and write the root cause in their notebook. They do not open a write up. The comparison between the two platforms becomes a note: one teaches command fluency, the other teaches application behaviour.

### Comparison Table

| Platform | Entry point | Best first use | Main caution |
|---|---|---|---|
| OverTheWire Wargames | `https://overthewire.org/wargames/` | Linux and shell fundamentals | Text only, no guided hints |
| TryHackMe | `https://tryhackme.com/` | Guided learning paths | Free tier limits |
| Hack The Box | `https://www.hackthebox.com/` | Machines after fundamentals | Requires network setup |
| CTFtime | `https://ctftime.org/` | Finding events | Calendar, not a lab host |

### Common Mistakes

1. Collecting flags without notes. The flag is a checkpoint, not the lesson.
2. Using a personal browser profile. Cookies and credentials can leak into a challenge.
3. Running a scanner on a platform network when the rules forbid it. Read the rules first.
4. Reading a full write up before trying. That converts an exercise into copying.
5. Treating one success as mastery. Repeat the topic with a harder challenge.
## Final Review Notes

A CTF platform is a practice environment, not a career goal. The value is in the explanation you write after each challenge. A learner who solves fifty challenges without notes has collected flags. A learner who solves five with complete notes has built knowledge.

Start with the simplest platform that matches your current level. Text based wargames teach the command line. Guided rooms teach structure. Machines teach open ended thinking. Timed events teach prioritisation. Each stage has a place in the learning plan.

Never leave the platform scope. A technique learned in a challenge is not permission to try the same thing elsewhere. Written authorization and a defined boundary are required for real systems.

Record the platform rules in your notebook. Rules change. A rule you read last month may not apply today. Re-read before each session.

Link each solved challenge to a vault module. If you cannot decide which module, the challenge may be too far from your current studies. That is useful feedback.
## References

- [CTFtime](https://ctftime.org/) — CTFtime. Accessed 2026-11-27.
- [Hack The Box](https://www.hackthebox.com/) — Hack The Box. Accessed 2026-11-27.
- [TryHackMe](https://tryhackme.com/) — TryHackMe. Accessed 2026-11-27.
- [OverTheWire Wargames](https://overthewire.org/wargames/) — OverTheWire. Accessed 2026-11-27.
