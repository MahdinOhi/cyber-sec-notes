---
title: Learning Guide PortSwigger Academy
module: References and Resources
category: Courses
resource_type: learning-guide
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - learning-guide
  - web-security
  - portswigger
  - labs
url: https://portswigger.net/web-security
related_modules:
  - "07-Web-Security/"
  - "11-Identity-and-Access-Management/"
  - "08-Penetration-Testing/"
  - "15-References-and-Resources/"
---

# Learning Guide PortSwigger Academy

> [!info]+ Key idea
>
> This guide turns the free PortSwigger Web Security Academy into a staged study plan. Each stage pairs a vault theory note with a vulnerability topic and a set of labs. The goal is to explain a flaw, exploit it in an authorized lab, and write the prevention rule from memory.

---

## 1. Guide purpose and scope

The Academy supplies excellent labs. A lab list is not a curriculum. A learner who jumps between topics often solves individual puzzles without building a model of web security. This guide supplies the order.

The plan covers twelve stages. It assumes roughly three to six months of part-time study, but duration is a planning estimate and is `not verified` by the provider. Adjust the calendar to the time available. Keep the order.

Three rules govern every stage.

- Read the vault note before the Academy topic. Theory first, practice second.
- Solve labs without reading published solutions. Use hints before write-ups.
- Write a short deliverable after each stage. A deliverable is proof of understanding.

The guide uses only free content. PortSwigger states that the Academy is 100% free and that Burp Suite Community Edition is sufficient to start. No paid course material is needed.

---

## 2. Prerequisites and preparation

Before stage one, the learner should be able to do four things.

- Describe an HTTP request and response, including method, path, headers, status code, and body.
- Explain what a cookie and a session are.
- Open browser developer tools and inspect network traffic.
- Install and launch Burp Suite Community Edition.

If any item is unfamiliar, read `07-Web-Security/Web-Fundamentals/` first. That folder supplies the longest beginner-friendly explanation in the vault. Do not skip it to reach labs sooner.

> [!note]+ Tool setup
>
> Burp Suite Community Edition is free. Configure the browser proxy before the first lab and confirm that requests appear in the proxy history. A broken proxy setup wastes more time than the vulnerability itself.

---

## 3. Resources used

| Resource | Role | Access |
|---|---|---|
| PortSwigger Web Security Academy | Topics and interactive labs | Free, verified 2026-11-27 |
| Burp Suite Community Edition | Intercepting proxy | Free, referenced by the Academy page |
| `07-Web-Security/` | Mechanism-level theory | Local vault notes |
| `11-Identity-and-Access-Management/` | Authentication, OAuth, JWT theory | Local vault notes |
| `08-Penetration-Testing/` | Methodology and reporting | Local vault notes |
| [[OWASP-Learning-Resources]] | Standards language and prevention guidance | Free |

---

## 4. Overall flow

```mermaid
flowchart TD
  A["Read web fundamentals in the vault"] --> B["Essential skills and proxy setup"]
  B --> C["SQL injection"]
  C --> D["Cross site scripting"]
  D --> E["Access control and authentication"]
  E --> F["CSRF and XXE"]
  F --> G["SSRF and request smuggling"]
  G --> H["OAuth and JWT"]
  H --> I["API and client side topics"]
  I --> J["Emerging topics and review"]
```

Each box represents one stage. The arrows are a recommended order. A learner may repeat a stage but should not skip ahead. The final review stage is not optional. It converts separate labs into a connected skill.

---

## 5. Stage-by-stage plan

### Stage 1: Foundations and tools

Goal: make the lab environment reliable.

- Read `07-Web-Security/Web-Fundamentals/` notes on HTTP, headers, cookies, and sessions.
- Complete the Academy essential skills material.
- Configure the browser and proxy, then confirm interception.
- Deliverable: a one-page note that shows a request, a response, and one header explained in your own words.
- Checkpoint: can you change a request and see the changed response?

### Stage 2: SQL injection

Goal: understand how untrusted input changes a database query.

- Read the vault's SQL injection notes, including root cause and prevention.
- Study the Academy SQL injection topic. The page listed 16 labs at verification.
- Work through the labs in order. Record the exact injected value for each.
- Deliverable: a short table with lab name, root cause, key payload, and prevention rule.
- Checkpoint: can you explain why a prepared statement prevents the flaw?

### Stage 3: Cross-site scripting

Goal: distinguish stored, reflected, and DOM-based execution.

- Read the vault XSS notes. Pay attention to context: HTML body, attribute, script, and URL.
- Study the Academy XSS topic. The page listed 30 labs at verification.
- Group labs by context rather than solving them in published order.
- Deliverable: a diagram that maps each context to the encoding or escaping rule that protects it.
- Checkpoint: can you explain why output encoding must match context?

### Stage 4: Access control

Goal: recognise missing authorization checks.

- Read the vault access control notes.
- Study the Academy access control topic.
- Test horizontal and vertical privilege differences in labs.
- Deliverable: a checklist of places where authorization must be enforced.
- Checkpoint: can you explain the difference between authentication and authorization in one sentence?

### Stage 5: Authentication

Goal: understand login flow weaknesses.

- Read `11-Identity-and-Access-Management/Authentication/` notes.
- Study the Academy authentication topic.
- Focus on password reset, token handling, and multi-step login flows.
- Deliverable: a short report on one lab that describes the flaw without using a payload list.
- Checkpoint: can you name three controls that protect a login flow?

### Stage 6: CSRF and XXE

Goal: understand cross-site request forgery and XML external entity processing.

- Read the vault CSRF and XXE notes.
- Study the Academy CSRF topic, with 8 labs at verification, and the XXE topic, with 9 labs at verification.
- Compare the trust assumptions behind both flaws.
- Deliverable: a two-column table showing the trust boundary and the prevention control for each.
- Checkpoint: can you explain why a SameSite cookie helps but is not a complete CSRF defense?

### Stage 7: SSRF and request smuggling

Goal: understand server-side request manipulation and request boundary confusion.

- Read the vault SSRF and request smuggling notes.
- Study the matching Academy topics.
- Draw the request path for each lab before sending anything.
- Deliverable: a sequence diagram for one request smuggling lab.
- Checkpoint: can you explain why inconsistent front-end and back-end parsing creates the flaw?

### Stage 8: OAuth and JWT

Goal: connect web flaws to identity protocols.

- Read `11-Identity-and-Access-Management/OAuth2/` and JWT notes.
- Study the Academy OAuth authentication and JWT topics.
- Focus on redirect handling, state, token validation, and algorithm confusion.
- Deliverable: a validation checklist for a token or authorization response.
- Checkpoint: can you explain why a token must be validated and not merely decoded?

### Stage 9: API and client-side topics

Goal: extend the model beyond classic server-rendered pages.

- Read `07-Web-Security/API-Security/` notes.
- Study the Academy API testing, GraphQL, CORS, and DOM-based topics.
- Compare API behavior with browser page behavior.
- Deliverable: a short comparison table of where authorization belongs in each design.
- Checkpoint: can you explain why client-side checks are not security controls?

### Stage 10: Infrastructure and caching

Goal: understand host header and cache-related attacks.

- Read the vault notes on HTTP Host header attacks and web cache poisoning.
- Study the matching Academy topics, including web cache deception.
- Map each attack to the component that made the wrong assumption.
- Deliverable: a component diagram with the trust decision that failed.
- Checkpoint: can you explain how a cache key differs from a request target?

### Stage 11: Emerging topics

Goal: remain current without chasing trends.

- Study the Academy topics marked latest at verification, such as Web LLM attacks and MCP server vulnerabilities.
- Read only the vault notes that already have a stable explanation. Where the vault has no note, mark the area as evolving.
- Deliverable: a one-page note that separates established behavior from research claims.
- Checkpoint: can you state what is verified and what is speculative?

### Stage 12: Consolidation

Goal: convert labs into a reusable skill.

- Re-read every deliverable in order.
- Rewrite the three weakest explanations from memory.
- Re-solve one lab from each of stages two, three, four, and six without notes.
- Deliverable: a final index that links each vulnerability to root cause, detection, and prevention.
- Checkpoint: can you teach one topic to another person using only your own notes?

---

## 6. Weekly rhythm

A sustainable week has four sessions.

- Session one: read the vault note and write questions.
- Session two: read the Academy topic and solve two labs.
- Session three: solve two more labs and record errors.
- Session four: write the deliverable and review the checkpoint question.

This rhythm is a suggestion, not a provider requirement. The important part is the fourth session. Without it, lab completion becomes a checklist.

---

## 7. Lab safety and ethics

Every lab in this guide runs on PortSwigger-controlled systems designed for testing. That authorization does not extend elsewhere.

- Do not use payloads from a lab on a live site.
- Keep a separate lab browser profile.
- Do not store real credentials in Burp history or notes.
- Clear sensitive session data after a lab.
- Treat any discovered behavior on a third-party site as out of scope unless written permission exists.

The vault's `08-Penetration-Testing/Rules-of-Engagement/` folder defines the boundary in detail. Read it before the first lab if offensive work is new.

---

## 8. Deliverables and portfolio

By the end, the learner has twelve short documents. Together they form a personal web-security handbook.

- One request and response annotation.
- One SQL injection table.
- One XSS context diagram.
- One access control checklist.
- One authentication flaw report.
- One CSRF and XXE comparison table.
- One request smuggling sequence diagram.
- One token validation checklist.
- One API comparison table.
- One cache component diagram.
- One emerging-topics note.
- One final vulnerability index.

These are portfolio artifacts, not certifications. Label them honestly. They demonstrate personal study and original explanation.

---

## 9. Assessment method

Use three levels of proof.

- Recall: answer the checkpoint question without notes.
- Application: solve one new lab of the same topic without a write-up.
- Explanation: write the root cause and prevention in plain English for a beginner.

A topic is complete only when all three pass. If recall fails, reread the vault note. If application fails, solve more labs. If explanation fails, the learner has memorised steps instead of understanding the mechanism.

---

## 10. Adaptations

If time is limited, keep stages one through six and stage twelve. They cover the most common vulnerabilities and the consolidation habit.

If a paid tool is unavailable, use Burp Suite Community Edition. The Academy page states that it works for experimentation. Do not delay study for a professional licence.

If the reader prefers documentation-first learning, add [[OWASP-Learning-Resources]] after each stage. Read the matching cheat sheet and compare it with the personal deliverable.

If the goal is a formal credential, complete this guide first, then review the certification information on the Academy page. Certification rules and prices are `not verified` here and must be checked separately.

---

## 11. Limitations and verification notes

- The Academy URL and free-access claim were verified on 2026-11-27. Lab counts are a snapshot and may change.
- The twelve-stage order is this guide's design, not an official PortSwigger curriculum.
- Duration figures are planning estimates and are not provider claims.
- No lab solutions or paid material are reproduced here.
- Links to vault modules use path text because they are outside this domain.

---

## Common failure modes and fixes

- Failure: labs are solved but the checkpoint cannot be answered. Cause: the learner followed a pattern without reading the explanation. Fix: reread the vault note and write the root cause before solving another lab in that topic.
- Failure: the same class of lab takes as long as the first one every time. Cause: no journal review. Fix: read the previous three journal entries before the next lab and state the pattern in one sentence.
- Failure: the proxy shows no requests. Cause: browser proxy settings or an intercept toggle. Fix: verify interception on a harmless page before opening a lab. Do not debug the proxy while also debugging a vulnerability.
- Failure: a topic feels easy and the learner skips ahead. Cause: recognition mistaken for skill. Fix: solve one lab from the skipped topic without notes. If it fails, the topic is not complete.
- Failure: motivation drops after the first difficult stage. Cause: the stage order was chosen for difficulty rather than interest. Fix: keep the order but add one easy lab from a favourite topic as a reward session.

These failures are normal. The fix is always a change in method, not an increase in hours.

## Example four-week calendar

Week one: stage one, then the first half of stage two. Three lab sessions and one writing session. Deliverables are the request annotation and the first SQL injection table.

Week two: finish stage two and begin stage three. Group XSS labs by context rather than by number. Deliverable is the XSS context diagram.

Week three: finish stage three and complete stage four. Write the authorization checklist. Review week one's request annotation without notes.

Week four: stages five and six. Write the authentication report and the CSRF and XXE comparison table. At the end of week four, attempt one lab from each completed stage without notes. Record the results.

The calendar shows the pace. It is not a provider schedule. Adjust the number of labs per session to the time available and keep the writing session fixed.

## Detailed checkpoint rubric

A checkpoint passes at three levels.

- Level one, recall: the learner states the checkpoint answer in two or three sentences without notes.
- Level two, application: the learner solves a new lab of the same class within one session and without a write-up.
- Level three, explanation: the learner writes the root cause, the impact, and the prevention rule in plain English for a beginner.

Level one alone is not a pass. A learner who can recite a definition but cannot solve a new lab has memorised language. A learner who can solve labs but cannot explain prevention has a tool skill rather than a security skill. All three levels are required before moving on.

## Adapting for different goals

For a bug bounty goal, add stage nine and stage ten earlier. Focus on business logic and caching topics, but do not skip injection fundamentals.

For a defensive development goal, use every deliverable as a prevention checklist. After each stage, write how a developer would avoid the flaw rather than how an attacker finds it.

For an exam goal, finish stages one through ten first. Then read the certification information on the provider page. Do not treat this guide as exam preparation. It builds the understanding that makes exam preparation meaningful.

For a teaching goal, use the checkpoint questions as lesson prompts. A topic is ready to teach when it passes all three rubric levels.

## References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Accessed 2026-11-27.
- [OWASP Foundation](https://owasp.org/) — Accessed 2026-11-27.
