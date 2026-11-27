---
title: OWASP Juice Shop and WebGoat
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Beginner
tags:
  - owasp
  - juice-shop
  - webgoat
  - deliberately-vulnerable
  - labs
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-juice-shop/
  - https://owasp.org/www-project-webgoat/
---

# OWASP Juice Shop and WebGoat

> [!info]+ Key idea
>
> Juice Shop and WebGoat are deliberately insecure applications. They give learners a safe local target with known weaknesses, so that testing skills can be practised without touching a real system.

## Introduction

Security skills need practice. Reading about injection is not the same as finding an injection flaw in a running application. But you cannot legally practise on a random website. Deliberately vulnerable applications solve this problem. They contain known weaknesses, run locally, and exist for learning.

OWASP hosts many such projects. Two of the best known are OWASP Juice Shop and OWASP WebGoat. They take different approaches. Juice Shop is an application with hacking challenges and a scoreboard. WebGoat is a set of guided lessons. Both are flagship or lab projects in the OWASP portfolio.

> [!warning]+ Local and isolated only
>
> Never expose these applications to the internet. WebGoat's official project page states that running the program makes the machine extremely vulnerable to attack and recommends disconnecting from the internet. Juice Shop is also intended for training, demos, and CTFs. Run both on localhost or an isolated host-only network.

## Purpose and Project Status

The two projects have different goals. Understanding the difference helps you choose the right one for a learning session.

| Aspect | Juice Shop | WebGoat |
|---|---|---|
| Primary form | Full application with challenges | Guided interactive lessons |
| Official description | Modern and sophisticated insecure web application | Deliberately insecure application for learning and testing |
| Technology | Node.js, Express, Angular, TypeScript | Described by OWASP as focused on Java-based applications |
| Progress tracking | Scoreboard and challenge list | Lesson completion and feedback |
| Best for | Open-ended exploration and tool practice | Structured learning of one concept at a time |
| Licence | MIT | Check the official repository |

The official Juice Shop project page lists version v20.2.0 as the latest release. It states that Juice Shop is written in Node.js, Express, and Angular, and that it was the first application written entirely in JavaScript listed in the OWASP Vulnerable Web Applications Directory. It covers vulnerabilities from the entire OWASP Top 10 plus many other flaws.

The official WebGoat project page does not display a version number in the text retrieved on 2026-11-27. Treat any specific WebGoat version claim as unverified and check the official GitHub releases page. The page also contains a metadata field listing JavaScript while the description discusses Java-based applications. Verify the implementation language from the repository if that detail matters to you.

> [!important]+ Verified version summary
>
> Juice Shop v20.2.0 is verified from the official project page. WebGoat version is not verified; do not assert one without checking the release page.

## Architecture and Learning Model

### Juice Shop

Juice Shop is a single application with a front end and a back end. The official page describes Node.js, Express, and Angular. Challenges are embedded in the application. Finding the scoreboard is itself one of the easy challenges, which teaches the learner to explore an application rather than only follow a list.

A challenge is a task with a known vulnerable path. Examples in the spirit of the project include logging in without valid credentials, finding hidden content, manipulating a request to change a price, or injecting a script that the application renders. Each solved challenge updates the scoreboard.

The architecture matters for tool practice. A JavaScript-heavy front end sends API requests asynchronously. A simple crawler may not discover all endpoints. This makes Juice Shop a useful target for learning proxy-based traffic analysis and for testing whether a scanner handles modern applications. See [[32-ZAP]].

```mermaid
flowchart TD
  A["Local browser"] --> B["Juice Shop front end"]
  B --> C["Node.js and Express back end"]
  C --> D["Local data store"]
  A --> E["Intercepting proxy"]
  E --> C
  C --> F["Scoreboard and challenge state"]
```

The diagram shows the learning loop. The learner interacts through a browser, often with a proxy in the middle. The back end holds data and challenge state. Solving a challenge changes the scoreboard, which gives immediate feedback.

### WebGoat

WebGoat is organized as lessons. Each lesson explains a weakness and asks the learner to perform a specific action against the local application. The project page describes WebGoat as an interactive teaching environment for web application security. It also mentions a companion application named WebWolf, which supports lessons that involve email or file handling.

The lesson structure suits beginners. A learner can complete one topic, such as injection or authentication bypass, without needing to understand the entire application. Feedback is immediate because the lesson checks whether the desired effect was achieved.

> [!note]+ Choose based on the task
>
> Use WebGoat when you want to learn a specific concept with guidance. Use Juice Shop when you want to find vulnerabilities without being told where they are. A good program uses both.

## Setting Up a Local Lab

The following commands are illustrative. They assume Docker is installed and that you have permission to run containers on your machine. Do not expose container ports to a public network.

```bash
docker pull bkimminich/juice-shop
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Explanation: the first command downloads the official Juice Shop image. The second starts it and binds port 3000 to the loopback address only. The `127.0.0.1` prefix prevents exposure to other machines. The `--rm` flag removes the container when it stops. Check the official Juice Shop documentation for the current image name and any changed options.

```bash
docker run --rm -p 127.0.0.1:8080:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
```

Explanation: this illustrative command starts WebGoat and maps its web port and companion port to loopback addresses. Verify the image name and port numbers against the official WebGoat documentation before use. Expected output format: console startup messages ending with an indication that the application is listening. This note does not print invented startup logs.

Error handling: a port conflict means another service is using the port. Change the host port or stop the conflicting service. If the container exits immediately, inspect its logs. Limitations: these commands are not tested in this environment. Code status: NOT_TESTED.

> [!warning]+ Reset between learners
>
> A vulnerable application accumulates changed data. Use a fresh container or reset the application state between sessions so that a later learner starts from a clean state.

## Learning Workflow

A productive session follows a loop.

1. Start the local application and confirm that it is reachable.
2. Configure the browser to use the intercepting proxy.
3. Browse the application and observe traffic.
4. Choose a challenge or lesson.
5. Form a hypothesis about the weakness.
6. Change one request value and observe the response.
7. Confirm the result and record evidence.
8. Explain the root cause and the fix in your own words.
9. Reset the application and repeat with a different challenge.

The last step is the most important for learning. Finding a challenge is satisfying, but understanding the root cause is what transfers to real work. Connect each challenge to a risk and a requirement. Juice Shop challenges map broadly to [[04-OWASP-Top-10-2025-Overview]]. WebGoat lessons map to [[28-WSTG]] procedures.

```mermaid
flowchart LR
  A["Challenge or lesson"] --> B["Observe traffic"]
  B --> C["Form hypothesis"]
  C --> D["Send controlled variation"]
  D --> E["Confirm result"]
  E --> F["Explain root cause"]
  F --> G["Identify the fix"]
```

The diagram shows the learning loop as a sequence. Explanation and fix are part of the loop, not optional extras. Without them, the exercise produces a trick rather than knowledge.

## From Vulnerable to Corrected Code

The applications contain many weaknesses. You can study the pattern without copying their source. The following pair shows a typical authentication query and its corrected form.

```python
import sqlite3

def vulnerable_login(username: str, password: str):
    connection = sqlite3.connect("lab.db")
    cursor = connection.cursor()
    query = "SELECT id FROM users WHERE name = '" + username + "' AND pwd = '" + password + "'"
    cursor.execute(query)
    return cursor.fetchone()
```

Vulnerable version explanation: user input is concatenated into SQL. A value such as `' OR 1=1 --` can change the meaning of the query. Prerequisites: a local Python environment and a synthetic database. Dependency: the standard `sqlite3` module.

```python
import hmac
import sqlite3
from hashlib import pbkdf2_hmac

def corrected_login(username: str, password: str):
    connection = sqlite3.connect("lab.db")
    cursor = connection.cursor()
    cursor.execute("SELECT id, salt, hash FROM users WHERE name = ?", (username,))
    row = cursor.fetchone()
    if row is None:
        return None
    candidate = pbkdf2_hmac("sha256", password.encode(), row[1], 200000)
    if hmac.compare_digest(candidate, row[2]):
        return row[0]
    return None
```

Corrected version explanation: the query uses a bound parameter, so input cannot change its structure. The stored credential is a salted password hash rather than a plain password. `hmac.compare_digest` reduces timing differences during comparison. The application must add rate limiting and session rotation around this function; those belong in [[35-Secure-Authentication-Example]]. Expected output format: a user identifier on success or `None` on failure. Limitations: this is a teaching example, not a production credential system. Use a maintained password hashing library in real work. Code status: NOT_TESTED. See [[37-SQL-Parameterization]] and [[09-A05-2025-Injection]].

## Practical Use: Checking Lab Availability

The following script checks whether the two local applications are reachable. It is useful before a lab session.

Purpose: test local lab endpoints and report their status.
Prerequisites: Python 3.9 or later and the lab applications running on loopback. Dependencies: standard library only. Installation: none.

```python
from urllib.request import urlopen
from urllib.error import URLError

ENDPOINTS = {
    "juice-shop": "http://127.0.0.1:3000/",
    "webgoat": "http://127.0.0.1:8080/WebGoat/",
}

for name, url in ENDPOINTS.items():
    try:
        with urlopen(url, timeout=3) as response:
            print(f"{name}: reachable, status {response.status}")
    except URLError as error:
        print(f"{name}: not reachable ({error.reason})")
```

Explanation: the script attempts a simple GET request to each loopback address. A short timeout keeps it quick. `URLError` covers connection refusal when an application is not running.

Expected output format: one line per application with either a status code or a reason. This note does not print results, because it was not executed. Error handling is in the `except` block. Limitations: a reachable endpoint does not prove that the application is ready; startup may still be in progress. Code status: NOT_TESTED.

Testing method: start one lab application and run the script. Confirm that the running application reports reachable and the other reports not reachable.

## Ethics, Safety, and Limitations

Deliberately vulnerable applications are safe tools used badly. Keep the following rules.

- Run them only on localhost or an isolated network. Do not expose them through a public interface.
- Do not place real personal data in the applications. Use synthetic records.
- Do not reuse credentials from other systems in a lab account.
- Do not apply a technique learned in a lab to a system without written authorization.
- Reset state between sessions.

The applications also have limits. They contain known, designed weaknesses; they do not represent the full range of real-world flaws. Business logic bugs in a production system can be far more subtle than a challenge. A clean run through a challenge list does not mean you are ready to assess a real application. It means you have practised a technique.

## Juice Shop Challenge Categories in Detail

Juice Shop challenges are deliberately spread across many weakness classes. The following groups describe the kinds of task a learner encounters. The exact list changes between releases, so treat this as a map of themes rather than a challenge index.

- Reconnaissance challenges ask the learner to find information that the application exposes unintentionally. This may be in client-side code, error messages, or API responses.
- Authentication challenges involve logging in without valid credentials, abusing a recovery flow, or bypassing a client-side check.
- Injection challenges involve SQL, NoSQL, command, or template injection. The goal is usually to make the application behave in a way that its design forbids.
- Authorization challenges involve accessing another user's data or a privileged function. These map to [[05-A01-2025-Broken-Access-Control]].
- Cross-site scripting challenges involve making the application render attacker-controlled content as executable script. See [[36-Input-Validation-and-Output-Encoding]].
- Client-side challenges involve manipulating JavaScript, local storage, or browser behaviour.
- API challenges involve calling endpoints directly, changing parameters, and observing inconsistent validation.

A useful study method is to solve one challenge from each group before revisiting a group. This builds breadth first. Then revisit a group and solve harder examples to build depth.

## WebGoat Lesson Structure in Detail

A WebGoat lesson usually has the same parts. An introduction explains the concept. A goal states what the learner must achieve. The application presents a form, a request, or a vulnerable function. Feedback appears when the goal is met or when an attempt fails.

The guided structure has an advantage: it tells you which concept is in play. This is useful when you are learning the vocabulary of a weakness. The disadvantage is that real assessments rarely tell you where to look. That is why WebGoat and Juice Shop complement each other.

WebWolf extends lessons that need a second system, such as a file upload that must be retrieved externally or an email that must be received. The companion application is part of the WebGoat project's teaching design. Use it only on loopback.

> [!tip]+ Write the fix before moving on
>
> After completing a lesson, write one paragraph describing the root cause and one describing the corrected design. If you cannot write both, you have memorised a step rather than learned a concept.

## Running Without Docker

Docker is convenient but not required. Both projects can be run as local processes when a suitable runtime is installed. Juice Shop needs a Node.js runtime; WebGoat needs a Java runtime and is commonly distributed as an executable JAR file.

The general pattern is the same. Download the official release, verify it from the official source, read the project's own start instructions, and bind the service to loopback. Avoid running the application with elevated privileges. Create a dedicated directory so that generated data is easy to remove later.

Because release commands and file names change, this note does not invent a specific command. Consult the official documentation for the version you downloaded. This is an honest limit: a fabricated command would be worse than no command.

## Mapping Challenges to Requirements

A challenge becomes educational value when you connect it to a risk and a requirement. The following table shows the pattern.

| Challenge theme | OWASP risk | Verification idea |
|---|---|---|
| Access another user's record | [[05-A01-2025-Broken-Access-Control]] | Server-side object authorization |
| Login bypass | [[11-A07-2025-Authentication-Failures]] | Credential verification and session rotation |
| Parameterized query failure | [[09-A05-2025-Injection]] | Bound parameters in data access code |
| Rendered script | [[36-Input-Validation-and-Output-Encoding]] | Contextual output encoding |
| Forged state change | [[38-CSRF-Protection]] | Token validation on state-changing requests |
| Missing headers | [[39-Security-Headers-and-CSP]] | Security response headers and policy |
| Unbounded request | [[20-API4-Unrestricted-Resource-Consumption]] | Rate limiting and size limits |

The middle column names the risk. The right column names the control idea. Once you can fill those columns yourself, you are ready to move from challenges to [[28-WSTG]] testing on a local application.

## Common Learner Mistakes

1. Using a payload copied from the internet without understanding it. This produces accidental results and teaches nothing.
2. Changing many values at once. The result becomes impossible to interpret.
3. Skipping the explanation step. The challenge is solved but the concept is not learned.
4. Running the application on a public interface. This creates real risk for no benefit.
5. Using real personal data in the application. Lab data should always be synthetic.
6. Assuming that solving challenges proves professional readiness. It proves practice with known weaknesses.
7. Forgetting to reset state. Later learners inherit a broken or already-solved application.

## Using the Applications with a Scanner

Both projects are useful targets for security tools. The Juice Shop project page explicitly describes the application as a volunteer guinea pig for security tools and DevSecOps pipelines, and notes that scanners can use it to check how well they handle JavaScript-heavy front ends and REST APIs.

A good scanner exercise has three phases. First, configure the tool with a tight scope that contains only the loopback address. Second, run a passive scan while browsing the application, then review the observations. Third, run a controlled active scan with exclusions for any state-changing endpoint you do not want modified. Compare the tool's alerts with the challenges you solved manually.

The comparison is instructive. Some challenges will be found automatically. Others will not. Business logic challenges usually need human reasoning. This is the practical proof that a scanner is a helper, not a replacement for a tester. See [[32-ZAP]] for the tool architecture and [[42-ZAP-Baseline-Scanning]] for a baseline procedure.

> [!note]+ Expect noise
>
> A scanner may report many informational alerts on a deliberately vulnerable application. That is expected. Group alerts by type and focus on the ones that map to a concept you are studying.

## Recording a Learning Session

Keep a short learning record for each session. This turns practice into reusable knowledge.

| Field | What to write |
|---|---|
| Application and version | Juice Shop v20.2.0 or the WebGoat version you verified |
| Challenge or lesson | The exact task name |
| Observation | What you saw in the response or interface |
| Hypothesis | What you thought the weakness was |
| Root cause | The actual design or implementation mistake |
| Fix | The corrected design in your own words |
| Related requirement | An [[27-ASVS]] requirement or a [[28-WSTG]] test |
| Evidence reference | Where you stored the redacted request and response |

A record with these fields can later become a study note, a lab report, or evidence of practice. It also makes it easy to see which weakness classes you have covered and which need more work.

## Running a CTF-Style Session

A Capture The Flag (CTF) session turns practice into a game. Use one application, a fixed time box, and a short list of challenge themes. Give each learner the same starting state. Ask them to record evidence for each solved challenge rather than only the score.

A good debrief has three parts. First, compare which challenges were solved. Second, ask each learner to explain one root cause. Third, ask what control would have prevented it. The debrief is where the learning happens; the scoreboard is only motivation.

Keep the session local. Do not connect the lab application to a public network so that scores can be shared online. If you want a shared event, use a dedicated isolated network that the organizers control.

## Measuring Your Own Progress

Keep a simple log across sessions. Record the date, the application version, the challenges attempted, and the confidence level after each one. A useful confidence scale has three values: solved with help, solved independently, and can explain the fix.

Review the log after several sessions. If many challenges remain at "solved with help", revisit the underlying concept with [[29-Cheat-Sheet-Series]] or [[28-WSTG]]. If most are at "can explain the fix", move to a different application or a more open-ended target.

## Building a Study Plan

A short plan keeps practice focused. Choose four themes for a first cycle: information gathering, authentication, injection, and authorization. Spend one session on each. For every challenge, write the root cause and the fix before moving to the next theme.

In a second cycle, add cross-site scripting, client-side manipulation, and business logic. These are harder because they depend on browser behaviour and application-specific rules. By then you will have the vocabulary from the first cycle.

Keep the plan visible and mark progress honestly. A challenge solved with a hint from documentation is still useful, but it belongs in a different column from one solved independently. The distinction tells you what to study next.

## Final Advice for Learners

Work slowly and write things down. A challenge solved in five minutes with no explanation teaches less than one solved in twenty minutes with a clear root cause. The goal is not to finish the list. The goal is to recognise the same weakness in a different application later.

When you are stuck, change one thing and observe the result. Read the error message. Look at the request in the proxy. Check whether the value is used on the server or only in the browser. These habits are more valuable than any single payload.

## Summary

Juice Shop and WebGoat turn abstract security concepts into hands-on practice. Use WebGoat for guided lessons and Juice Shop for open-ended discovery. Keep both local, record the root cause of every challenge, and connect each exercise to a requirement and a fix.

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Juice Shop Documentation](https://pwning.owasp-juice.shop/) — Juice Shop project. Accessed 2026-11-27.
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP WebGoat GitHub Repository](https://github.com/WebGoat/WebGoat) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP ZAP](https://www.zaproxy.org/) — ZAP Dev Team. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
