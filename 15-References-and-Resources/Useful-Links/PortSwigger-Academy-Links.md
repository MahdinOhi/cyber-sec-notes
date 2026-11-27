---
title: PortSwigger Web Security Academy Links
module: References and Resources
category: Useful Links
resource_type: learning-platform
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - portswigger
  - web-security-academy
  - labs
  - burp-suite
  - practice
url: https://portswigger.net/web-security
related_modules:
  - 07-Web-Security/
  - 08-Penetration-Testing/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# PortSwigger Web Security Academy Links

> [!info]+ Key idea
>
> The Web Security Academy is PortSwigger's free training platform. It combines short reading material with browser based labs that run in an environment the provider owns.

## 1. Purpose and Scope

The Web Security Academy is hosted by PortSwigger, the company behind Burp Suite. The official entry point `https://portswigger.net/web-security` returned HTTP 200 on 2026-11-27.

The academy matters because it provides an authorized practice environment. A learner does not need to build a vulnerable web application from scratch. The labs are intentionally vulnerable and hosted for training. That makes them one of the safest places to practise web security techniques.

The material is organised into topics. Common subjects include injection, cross site scripting, cross site request forgery, server side request forgery, authentication flaws, and access control problems. Each topic usually has explanatory material and a set of labs with increasing difficulty.

This note is a directory entry. A detailed study guide already exists at `Courses/Learning-Guide-PortSwigger-Academy.md`. This note records the resource, its access model, and how to use it safely.

> [!note]+ Lab authorization
>
> The labs are provided for training. Use them as intended and follow the platform rules. Do not point lab tooling at any other website.

## 2. Record

| Field | Value |
|---|---|
| Name | PortSwigger Web Security Academy |
| Official URL | https://portswigger.net/web-security |
| Organization | PortSwigger |
| Category | Labs Datasets and Learning |
| Purpose | Teach web security through free articles and hosted vulnerable labs |
| Main features | Topic guides, interactive labs, learning paths, Burp Suite integration, exam preparation material |
| Access requirements | Browser and internet access. A free account is used to track progress. |
| Free or paid status | Academy material is free. Burp Suite Community is free. Burp Suite Professional is separate and not priced here. |
| API availability | No public academy API was verified. |
| Practical use cases | Safe web vulnerability practice, topic reinforcement, exam preparation |
| Limitations | Covers web vulnerabilities, not network or host security. Lab behaviour may change. |
| Related vault modules | `07-Web-Security/`, `08-Penetration-Testing/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The topic guides are the first feature. They explain a vulnerability class in a short, direct form. A learner can read a guide before attempting a lab. That is better than guessing.

The labs are the second feature. Each lab presents a small application with specific goal. The environment belongs to PortSwigger, so the learner has permission to test it. That is the key safety property.

Burp Suite integration is the third feature. The platform is designed to work with the Burp Suite proxy. A learner can intercept a request, modify it, and observe the result. The Community edition is sufficient for many labs.

Learning paths are the fourth feature. They organise topics for structured study. A beginner can follow a path instead of jumping randomly between subjects.

```mermaid
flowchart TD
  A["Read the topic guide"] --> B["Open the matching lab"]
  B --> C["Use a proxy on the lab only"]
  C --> D["Solve the objective"]
  D --> E["Write a note with the root cause"]
```

The diagram shows the study loop. The last step matters most. Solving a lab without understanding the cause does not build skill.

## 4. Why This Resource Is Useful

The academy removes the authorization problem. A beginner cannot legally practise against arbitrary websites. Hosted labs solve that. The learner gets repetition without risk.

The platform connects directly to `07-Web-Security/`. A student can read theory in the domain module and then test the same idea in a lab. That is the theory to practice bridge this vault aims for.

The labs also teach tooling. Using a proxy to inspect a request is a core skill. The academy teaches it in a controlled environment.

## 5. Practical Use in Authorized Work

1. Open the academy entry page and choose a beginner topic.
2. Read the guide and list the key idea in your own words.
3. Open the first lab and confirm it is on the provider's domain.
4. Use Burp Suite Community or a browser to inspect the lab.
5. Solve the objective without touching other sites.
6. Record the vulnerable parameter and the root cause.
7. Link the note to the matching cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.
8. Repeat with a harder lab in the same topic.

Never run an intercepting proxy against a site you do not own or have permission to test. Keep the lab browser profile separate from your normal browsing.

## 6. Access Requirements and Cost

A browser and internet connection are enough for reading. A free account is used for progress tracking. The academy content is free. Burp Suite Community is available at no cost. Burp Suite Professional is a separate commercial product and is not required for the basic workflow described here.

No price is quoted because no current price was verified on the checked page.

## 7. API Availability

No public academy API was verified. The platform is a website with hosted labs. A script should not automate lab solving or scrape content.

> [!warning+] Scope
>
> Only interact with the lab host. A browser extension or proxy stays active across tabs, so check the target before sending a request.

## 8. Limitations and Cautions

The academy covers web security. It does not replace network, host, or binary security practice. Use `[[CTF-Platforms]]` for broader practice.

Labs are simplified compared with real applications. A successful lab does not mean the technique will work elsewhere. Record that limitation in notes.

Lab content changes. A note should cite the topic name and the verification date rather than a lab number that may move.

## 9. Reliability and Source Type

Vendor operated training platform. Primary source for its own labs and guides. Verification used a direct fetch of the official entry page, which returned HTTP 200.

## 10. Related Vault Modules and Notes

- `07-Web-Security/` for theory.
- `08-Penetration-Testing/` for methodology.
- `14-Practical-Labs-and-CTFs/` for practice planning.
- `[[OWASP-Links]]` for risk lists and cheat sheets.
- `[[CTF-Platforms]]` for other practice environments.

## 11. Verification Record

The exact URL `https://portswigger.net/web-security` returned HTTP 200 on 2026-11-27. Status is `MAINTAINED`.

## Extended Study Notes

### Guided Session

Open the academy entry page and choose one topic that matches your current vault module. Read the guide before the lab. Write the key idea in one sentence. If you cannot, read the guide again before touching the lab.

Create a separate browser profile for labs. Confirm the lab address belongs to the provider. An intercepting proxy stays active across tabs, so a separate profile is the safest habit. Check the target before every request.

Start with the easiest lab in the topic. Use Burp Suite Community or the browser to inspect one request. Identify the parameter that carries the untrusted input. Write the parameter name in your notebook.

Change one value at a time and observe the response. A single change per request makes cause and effect visible. Changing several values at once produces confusing results.

Solve the objective. Then write the root cause in your own words. Name the missing control. If you cannot name it, return to the guide. The flag is not the goal.

Compare your note with the explanation on the topic page. Add one sentence about what you missed. That sentence is often the most valuable part of the exercise.

Move to the next lab only after the note is complete. A stack of unsolved labs is not progress. A small set of explained labs is.

### Terms and Meanings

A lab is a hosted intentionally vulnerable application. The provider owns it, so testing is authorized within the lab rules.

A proxy intercepts requests between the browser and the application. It lets a learner inspect and modify traffic.

A parameter is a named value in a request. Untrusted parameters are a common source of web flaws.

A learning path is an ordered set of topics and labs. It removes guesswork from study.

A root cause is the missing or incorrect control that allowed the flaw. A note should name it.

### Comparison Table

| Source | Type | Best use | Limitation |
|---|---|---|---|
| Web Security Academy | Training platform | Safe interactive web labs | Web scope only |
| `[[CTF-Platforms]]` | Practice directory | Broad skill practice | Variable structure |
| `[[OWASP-Links]]` | Community guidance | Risk lists and cheat sheets | No hosted labs |
| `[[MITRE-CWE]]` | Weakness taxonomy | Root cause language | No labs |

### Common Mistakes

1. Opening a proxy on your normal browser profile. Keep lab work separate.
2. Solving a lab without writing the root cause. That is flag collection.
3. Reading the solution before attempting. It removes the learning step.
4. Using the lab technique on another website. That would be unauthorized.
## Additional Exercises and FAQ

### Exercises

1. Write a pre-lab checklist that includes profile isolation, rule reading, and target confirmation.
2. Solve one lab and write the root cause without using the word "payload".
3. Describe one request modification and the response it produced.
4. Compare a topic guide with a cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.
5. Explain why a hosted lab is safer than an unknown target for a first exercise.

### Frequently Asked Questions

Is the academy free? The material is free. A free account tracks progress. Burp Suite Professional is separate.

Do I need Burp Suite Professional? Many labs work with the Community edition. Read the lab requirements.

What if I cannot solve a lab? Read the hint first. If needed, read the solution and then write the root cause in your own words.

Can I use the technique on my own application? Yes, if you own it. Do not use it on a third party site.

Why keep a separate browser profile? Cookies and sessions from a lab should not mix with personal accounts.

What should a lab note contain? The topic, the objective, one request change, the result, and the root cause.
## Final Review Notes

The academy is most useful when paired with a theory note. Read the module first, then the academy guide, then the lab. That order gives the learner a reason for each step. Reversing the order produces flag collecting.

Keep lab work isolated. A separate profile, a separate browser session, and a clear target check prevent accidents. An intercepting proxy is a powerful tool. It should be pointed only where you have permission.

Write notes in a consistent shape. Topic, objective, one request change, result, root cause, and missing control. Six lines are enough. A short note that is complete beats a long note that is vague.

Use the free resources first. Burp Suite Community is sufficient for many labs. A paid tool is not required for the learning outcomes in this vault. No price is quoted here because none was verified.

Finish each session by linking the note to both the cheat sheet folder and the domain module. That creates the bridge between practice and theory that the vault is built around.
## Review Questions and Answers

Question: What should be checked before the first lab request? Answer: That the target belongs to the provider and that the browser profile is isolated from personal accounts.

Question: Why change one parameter at a time? Answer: It makes cause and effect visible. Changing several values at once hides which one mattered.

Question: What is the most important line in a lab note? Answer: The root cause. It converts a solved challenge into knowledge.

Question: Does a paid tool improve the learning outcome? Answer: Not for the basics described here. Community tooling is sufficient for many labs.

Question: Where should the note link? Answer: To the matching cheat sheet and to the domain module that owns the theory.
## Final Verification Reminder

The entry point was checked on 2026-11-27 and returned HTTP 200. No account requirement was observed for reading the entry page. Progress tracking uses a free account. A price was not quoted because none was verified. Any future note should re-check the page rather than rely on this snapshot.
## References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger. Accessed 2026-11-27.
- [OWASP home page](https://owasp.org/) — OWASP Foundation, theory source. Accessed 2026-11-27.
