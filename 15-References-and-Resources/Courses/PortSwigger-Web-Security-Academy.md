---
title: PortSwigger Web Security Academy
module: References and Resources
category: Courses
resource_type: course
difficulty: Beginner to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - courses
  - web-security
  - portswigger
  - free
  - labs
url: https://portswigger.net/web-security
related_modules:
  - "07-Web-Security/"
  - "11-Identity-and-Access-Management/"
  - "08-Penetration-Testing/"
---

# PortSwigger Web Security Academy

> [!info]+ Key idea
>
> The Web Security Academy is a free online training center from PortSwigger, the maker of Burp Suite. It combines written topics, short videos, and interactive labs. The provider page states that all content is free and that labs are safe and legal.

---

## 1. Course record

| Field | Value |
|---|---|
| Course name | Web Security Academy |
| Provider | PortSwigger |
| Official URL | https://portswigger.net/web-security |
| Difficulty | Beginner to Advanced; topics and labs are graded in depth |
| Prerequisites | HTTP basics, a browser, and willingness to use a proxy tool |
| Main topics | SQL injection, XSS, CSRF, XXE, SSRF, request smuggling, access control, authentication, OAuth, JWT, CORS, API testing, web cache attacks, and newer AI-related topics |
| Practical labs | Interactive lab exercises. The page lists 16 SQL injection labs, 30 XSS labs, 8 CSRF labs, and 9 XXE labs as examples at verification |
| Programming languages | No required language for most labs. Burp Suite Community Edition is free and sufficient to start |
| Estimated duration | `not verified` |
| Price or access model | Free. The provider page states the Academy is 100% free and that progress tracking uses a free account |
| Certificate availability | A certification path is advertised on the page. Exam price and rules: `not verified` |
| Last verified | 2026-11-27 |
| Relevant vault modules | `07-Web-Security/`, `11-Identity-and-Access-Management/`, `08-Penetration-Testing/` |
| Recommended learning order | Essential skills, SQL injection, XSS, access control, CSRF, then advanced topics |

The fetched page lists current topics including MCP server vulnerabilities, request smuggling, web cache deception, web LLM attacks, API testing, and NoSQL injection. Lab counts change as new labs are added. The counts above are a snapshot from 2026-11-27.

---

## 2. Why this resource is central

The Academy is the strongest free bridge between web security theory and practice in this vault. The vault explains a vulnerability in depth. The Academy gives a controlled application that contains that vulnerability. The learner reads, then attacks the lab, then returns to the vault to explain what happened.

This loop matters. A learner who only reads can repeat definitions. A learner who solves a lab must form a hypothesis, send requests, observe a response, and adjust. That is the actual work of web testing.

> [!warning]+ Authorized use only
>
> Labs run on PortSwigger-controlled systems that are designed for testing. Do not use the same techniques on a site without explicit written permission. This vault frames all offensive practice inside authorized labs, CTFs, and personal virtual machines.

---

## 3. Prerequisites and audience

A beginner needs four things.

- Understand a basic HTTP request and response, including status codes and headers.
- Know what a cookie and a session are.
- Be able to use a browser developer tool to inspect requests.
- Be willing to install Burp Suite Community Edition.

The Academy has an "Essential skills" topic for learners who lack this base. The vault's `07-Web-Security/Web-Fundamentals/` covers the same ground in greater depth. Read it first if the terms above are unfamiliar.

An intermediate learner can start at a specific vulnerability topic. An advanced learner can use mystery labs and newer topics such as web cache deception or Web LLM attacks.

---

## 4. Main topics and structure

The provider page groups content into topics. Each topic has explanatory material and a set of labs. The visible list includes the following.

- Injection: SQL injection, command injection, XXE, server-side template injection, NoSQL injection.
- Client-side: XSS, DOM-based vulnerabilities, clickjacking, CORS, CSRF.
- Access and identity: access control, authentication, OAuth authentication, JWT attacks.
- Protocol and infrastructure: request smuggling, HTTP Host header attacks, web cache poisoning, web cache deception.
- Emerging and special: API testing, GraphQL API vulnerabilities, Web LLM attacks, race conditions, prototype pollution, business logic vulnerabilities.

The Academy also has learning paths and a dashboard for progress tracking. Path details are `not verified` from the home page.

Mapping to the vault is straightforward. Most topics map to `07-Web-Security/Common-Vulnerabilities/`, `07-Web-Security/OWASP-Top-10/`, and `07-Web-Security/API-Security/`. OAuth and JWT topics map to `11-Identity-and-Access-Management/`.

---

## 5. Practical labs

Labs are the reason to use this provider. Each lab presents a vulnerable application with a stated objective. The learner uses a browser and an intercepting proxy to find and exploit the flaw.

A reliable lab method follows five steps.

1. Read the vault note for the vulnerability and write the root cause.
2. Open the lab and explore normally before sending crafted requests.
3. Form one hypothesis about where the flaw lives.
4. Test the hypothesis with a single change at a time.
5. Write the solution path in your own words after success.

Do not copy a published solution before attempting the lab. The learning happens in the failed attempts. If stuck for a long time, read the hint rather than a full write-up.

> [!note]+ Tool requirement
>
> Some labs require a proxy tool. The provider page states that Burp Suite Community Edition is free and works for experimentation. Burp Suite Professional is not required.

---

## 6. Programming languages and tools

Most labs need no programming. Some advanced labs benefit from short Python scripts for encoding, fuzzing, or token manipulation. The vault's `05-Linux-and-Ethical-Hacking-Tools/` supports those skills.

Tools used in the lab environment include the following.

- Burp Suite Community Edition for intercepting and repeating requests.
- Browser developer tools for client-side inspection.
- Optional Python for simple transformations.

Never hardcode a lab token or credential into a script that you share. Lab environments are temporary. Treat every captured request as sensitive while the lab is active.

---

## 7. Duration and pacing

No duration is stated on the fetched page. Record the value as `not verified`. Labs vary widely in difficulty, so an hour estimate would be misleading.

A practical weekly rhythm is one topic and three to five labs per week. Keep a lab journal with the vulnerability name, the root cause, the key request, and the lesson. Review the journal before moving to the next topic.

The [[Learning-Guide-PortSwigger-Academy]] note in this folder provides a longer schedule.

---

## 8. Certificate and credential options

The provider page shows a certification area with preparation and exam guidance. This is a paid credential path. The price, exam format, and renewal rules are `not verified` from the page text.

Keep two things apart.

- Free labs teach skill and can be recorded in a personal journal.
- A certification exam provides formal proof under separate rules.

Do not claim a certification from lab completion alone.

---

## 9. How this course supports the vault

- `07-Web-Security/` is the primary companion. Read the theory before the lab.
- `11-Identity-and-Access-Management/` supports authentication, OAuth, and JWT labs.
- `08-Penetration-Testing/` supplies the engagement methodology around the technical flaw.
- `00-Course-Index.md` in this folder compares this free provider with paid platforms.

Use path text for vault modules outside this domain.

---

## 10. Recommended learning order

1. Read `07-Web-Security/Web-Fundamentals/` and complete the Academy essential skills material.
2. Study SQL injection in the vault, then finish the 16 SQL injection labs.
3. Study XSS in the vault, then finish the XSS labs.
4. Study access control and authentication, then do the related labs.
5. Study CSRF and XXE, then do those labs.
6. Move to advanced topics such as request smuggling, web cache deception, and API testing.
7. Follow [[Learning-Guide-PortSwigger-Academy]] for the full staged plan.

---

## 11. Limitations and verification notes

- The URL was fetched successfully on 2026-11-27. Free access, topic list, lab counts, and Burp Community guidance come from that page.
- Duration, certification price, and path details are `not verified`.
- Lab counts and topics change often. Recheck before planning a fixed schedule.
- No solution write-ups or paid material are reproduced here.

---

## Building a lab journal that lasts

A solved lab is a short-lived event. A lab journal is a durable skill record. Use a fixed format so that entries can be compared months later.

Each entry has six lines.

- Lab name and topic.
- Root cause in one sentence.
- The request that changed the outcome.
- The response that confirmed the flaw.
- The mistake made before success.
- The prevention rule in your own words.

The fifth line is the one most learners omit. It is also the line that prevents repeated errors. A journal with fifty entries becomes a personal reference that no write-up can replace.

## Common mistakes

- Reading a full solution before attempting the lab. The puzzle is the learning. Use a hint instead.
- Changing several parameters at once. When the lab then works, the cause is unknown. Change one thing per request.
- Ignoring the normal behavior of the application. Explore before attacking. The baseline makes the abnormal visible.
- Treating a solved lab as proof of mastery. Mastery means solving a new lab of the same class without guidance.
- Skipping the vault note. The lab shows that a flaw exists; the note explains why it exists.

## Worked example: one SQL injection lab

A learner opens a lab with a product category filter.

1. Read the vault SQL injection note and write the root cause from memory.
2. Use the application normally and note the exact request generated by the filter.
3. Change one value to a single quote and observe the error.
4. Record the error text. Does it reveal a database type or a query fragment?
5. Adjust the value based on that single observation and repeat.
6. After success, write the prevention rule: parameterized queries separate code from data.
7. Explain why input filtering alone is weaker than parameterization.

The sequence demonstrates method. It does not depend on memorising a payload list.

## Choosing the next topic

Use the vault to decide. If a topic in `07-Web-Security/` is unclear, study the matching Academy topic. If a topic has already been explained well, go to the labs and test the explanation. Do not follow the Academy topic list blindly. The list is a catalog, not a personal plan.

The [[Learning-Guide-PortSwigger-Academy]] note in this folder supplies a complete order for learners who want one.

## Comparison with other practice platforms

PortSwigger is the most focused free resource for web application vulnerabilities. TryHackMe covers a wider range of roles and systems. Hack The Box Academy adds role paths and certification. OffSec and SANS are paid and deeper on methodology and exam preparation.

A learner can use PortSwigger for web depth and TryHackMe for general practice. That combination covers most beginner and intermediate needs without payment.

## References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Accessed 2026-11-27.
- [PortSwigger Burp Suite editions](https://portswigger.net/burp) — Referenced from the Academy page; not separately fetched for this note.
