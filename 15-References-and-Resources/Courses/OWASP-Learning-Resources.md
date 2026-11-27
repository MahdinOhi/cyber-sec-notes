---
title: OWASP Learning Resources
module: References and Resources
category: Courses
resource_type: course
difficulty: Beginner to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - courses
  - owasp
  - free
  - web-security
url: https://owasp.org/
related_modules:
  - "07-Web-Security/"
  - "12-Security-Standards-and-Frameworks/"
  - "14-Practical-Labs-and-CTFs/"
---

# OWASP Learning Resources

> [!info]+ Key idea
>
> OWASP is a nonprofit foundation that publishes free and open security projects, guides, tools, and intentionally vulnerable applications. The fetched page states that all resources are free and open to everyone. OWASP is a learning ecosystem rather than a single course.

---

## 1. Course record

| Field | Value |
|---|---|
| Course name | OWASP learning resources, projects, and training applications |
| Provider | OWASP Foundation |
| Official URL | https://owasp.org/ |
| Difficulty | Beginner to Advanced; resources span the full range |
| Prerequisites | Varies by resource. Web fundamentals are useful for most |
| Main topics | Web application security, API security, secure coding, vulnerability testing, software supply chain, and security education |
| Practical labs | Intentionally vulnerable applications such as OWASP Juice Shop and OWASP WebGoat; exact lab counts: `not verified` |
| Programming languages | Varies by project. JavaScript, Python, Java, and others appear across the ecosystem |
| Estimated duration | `not verified`. No single duration applies to an ecosystem |
| Price or access model | Free. The provider page states that all resources are free and open to everyone |
| Certificate availability | No general certificate is described on the home page. Individual training providers may issue credentials; those are separate |
| Last verified | 2026-11-27 |
| Relevant vault modules | `07-Web-Security/`, `12-Security-Standards-and-Frameworks/`, `14-Practical-Labs-and-CTFs/` |
| Recommended learning order | Read OWASP Top 10, then a cheat sheet, then a vulnerable application, then the testing guide |

The fetched page mentions current projects such as DependencyTrack 5.0, Juice Shop, Nettacker, OWASP ZAP, Bug Logging Tool, Nest, and PyGoat. It also describes community events, chapters, and conferences. Those names are a snapshot from 2026-11-27.

---

## 2. What OWASP provides

OWASP is not a course platform. It is a collection of resources with different purposes.

- Consensus documents such as the OWASP Top 10 and the API Security Top 10.
- Guidance such as the Web Security Testing Guide and the Cheat Sheet Series.
- Tools such as OWASP ZAP and DependencyTrack.
- Deliberately vulnerable applications such as Juice Shop, WebGoat, and PyGoat.
- Community through chapters, events, and conferences.

This mix makes OWASP the standards backbone of web security learning. A learner uses the documents for language, the tools for practice, and the community for currency.

> [!note]+ Document versus practice
>
> Reading the OWASP Top 10 gives vocabulary. It does not give skill. Pair every category with a vault note and a lab in an intentionally vulnerable application.

---

## 3. Prerequisites and audience

The audience is broad. Beginners can read the Top 10 with modest background. The testing guide and deep project documentation assume more experience.

A beginner should first understand the following.

- HTTP request and response structure.
- Cookies, sessions, and authentication basics.
- Basic JavaScript and SQL concepts.
- The client-server model.

These live in `07-Web-Security/Web-Fundamentals/`. The vault's OWASP Top 10 material in `07-Web-Security/OWASP-Top-10/` then explains each category in beginner-friendly language.

---

## 4. Main topics

The resource clusters map cleanly to the vault.

- OWASP Top 10. The current edition is 2025, as recorded in this vault. Pair with `07-Web-Security/OWASP-Top-10/`.
- OWASP API Security Top 10. The current edition is 2023. Pair with `07-Web-Security/API-Security/`.
- Web Security Testing Guide. A methodology for testing. Pair with `08-Penetration-Testing/Methodology/`.
- Cheat Sheet Series. Prevention guidance. Pair with `15-References-and-Resources/Cheat-Sheets/`.
- Vulnerable applications. Juice Shop, WebGoat, and PyGoat provide legal practice targets. Pair with `14-Practical-Labs-and-CTFs/`.
- Tools. ZAP supports intercepted testing; DependencyTrack supports software supply chain analysis.

Exact document versions should be rechecked on the official project pages before a claim is made in a report.

---

## 5. Practical labs

Intentionally vulnerable applications are the main practice resource. They are safe because they are designed to be attacked in a local or controlled environment.

A standard lab method follows five steps.

1. Choose one vulnerability category from the Top 10.
2. Read the matching vault note.
3. Read the relevant OWASP guide or cheat sheet.
4. Exploit the flaw in a local instance of a vulnerable application.
5. Write the prevention rule in your own words.

Run the application locally with Docker or in a personal virtual machine. Do not expose it to the public internet. Use synthetic data only.

> [!warning+] Lab scope
>
> Juice Shop and similar applications are safe practice targets. The same actions against a real website are illegal without permission. Keep all testing inside an authorized lab.

---

## 6. Programming languages and tools

The ecosystem uses many languages. Juice Shop uses JavaScript. PyGoat uses Python. ZAP is a Java-based tool with scripting support. A learner does not need to master all of them.

The useful core skills are HTTP inspection, JavaScript reading, basic SQL, and command-line use. The vault's `05-Linux-and-Ethical-Hacking-Tools/` and `07-Web-Security/` cover them.

---

## 7. Duration and pacing

No duration applies to an ecosystem. Record the value as `not verified`. A learner should set a personal pace by category rather than by platform.

A practical cycle is one Top 10 category per week. Each week includes the vault note, the OWASP document, and one lab in a vulnerable application. This produces ten weeks of structured practice.

---

## 8. Certificate and credential options

OWASP does not present a general certification on the fetched page. Record certificate availability as `not verified`. Some community or training partners may issue their own credentials, but those are separate from OWASP projects.

Do not describe OWASP guide reading as certification. The value is shared, vendor-neutral knowledge.

---

## 9. How this resource supports the vault

- `07-Web-Security/` is the primary companion. The vault explains each category in depth.
- `12-Security-Standards-and-Frameworks/` connects OWASP guidance to broader frameworks.
- `14-Practical-Labs-and-CTFs/` hosts local lab exercises.
- `15-References-and-Resources/Documentation/OWASP-Documentation.md` is the planned documentation companion.
- [[PortSwigger-Web-Security-Academy]] supplies guided labs that complement OWASP's self-directed applications.

Use path text for vault modules outside this domain.

---

## 10. Recommended learning order

1. Read the web fundamentals notes in `07-Web-Security/`.
2. Read the vault's OWASP Top 10 notes, one category at a time.
3. Read the matching OWASP document or cheat sheet.
4. Run a local vulnerable application and reproduce the category.
5. Move to the API Security Top 10 and the API security vault module.
6. Use ZAP and the testing guide once the basics are reliable.

---

## 11. Limitations and verification notes

- The URL was fetched successfully on 2026-11-27. Free access, project names, and community description come from that page.
- Project versions, lab counts, and document editions need checking on their own pages.
- Deep links to project pages were not fetched for this note. Only the verified foundation URL is listed as accessed.
- No project content is reproduced here. Original explanation is used throughout.

---

## A ten-week study cycle

A simple cycle turns the OWASP ecosystem into a course without paying anything.

- Week one: read the web fundamentals notes in `07-Web-Security/`.
- Weeks two to eleven: one Top 10 category per week. Read the vault note first, then the OWASP material, then reproduce the flaw in a local vulnerable application.
- Week twelve: read the API Security Top 10 and compare it with the web categories.
- Week thirteen: write a personal prevention checklist and test it against the labs.

Each weekly entry produces four lines: category, root cause, observed behavior, prevention rule. Thirteen weeks of entries is a strong portfolio artifact.

## Common mistakes

- Reading the Top 10 as a complete security education. It is a communication document, not a curriculum.
- Using an outdated edition. The vault records OWASP Top 10 2025 and API Security Top 10 2023 as current. Recheck on the official site.
- Exposing a vulnerable application to the public internet. Run it locally.
- Treating a cheat sheet as a complete design guide. A cheat sheet assumes background that the vault supplies.
- Copying OWASP text into personal notes without attribution. Summarise in original words and cite the page.

## Worked example: one category

A learner studies a broken access control category.

1. Read the vault note that explains the category and its common causes.
2. Write the difference between authentication and authorization in one sentence.
3. Read the OWASP category page and list the examples it gives.
4. Open a local vulnerable application and test one horizontal access scenario.
5. Record the request that succeeded and the request that should have been denied.
6. Write the prevention rule in plain English without copying wording from the page.
7. State one limitation of the lab compared with a real application.

The limitation line keeps the learner honest about what a practice target can prove.

## Using the tools

OWASP ZAP is useful for intercepting and repeating requests. DependencyTrack addresses software supply chain analysis. These tools are not required for the study cycle above. Add them after the basics are reliable.

Keep all tool use inside the local lab. Use synthetic dependencies and sample data. Read the tool documentation rather than trusting a blog post.

## Comparison with guided labs

OWASP is self-directed. PortSwigger Web Security Academy is guided and interactive. A learner who needs structure should use PortSwigger first and OWASP for standards language. A learner who prefers to choose their own targets can start with OWASP and use the [[Learning-Guide-PortSwigger-Academy]] later.

The two are not alternatives in the deep sense. They teach different things: one teaches a shared language, the other teaches a testing habit.

## A second worked example: a cheat sheet and a lab

A learner studies cross-site request forgery.

1. Read the CSRF note in `07-Web-Security/Common-Vulnerabilities/`.
2. Read the relevant OWASP cheat sheet and list its recommendations in your own words.
3. Change one recommendation into a test: for example, check whether a state-changing request requires a token.
4. Run that test in a local vulnerable application.
5. Record the request before and after the protection is applied.
6. Write one sentence on what the cheat sheet assumes the reader already knows.
7. Add the tested recommendation to the personal prevention checklist.

The sixth step keeps the guide honest. A cheat sheet is a reminder for a practitioner, not a first explanation. The vault supplies the first explanation.

## Rechecking this note

Document editions and project versions change. Before citing a Top 10 category in a report, open the official OWASP page and confirm the current edition. This vault records 2025 for the Web Top 10 and 2023 for the API Top 10, but those dates must be rechecked on a later date.

The foundation URL was verified. Deep project pages were not fetched for this note, so only the foundation link carries an access date. Add project links after checking them directly.

## References

- [OWASP Foundation](https://owasp.org/) — Accessed 2026-11-27.
