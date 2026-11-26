---
title: "Scenario: WebGoat Access Control - Broken Access Control Validation"
aliases:
  - WebGoat Access Control Scenario
tags:
  - penetration-testing
  - scenario
  - web-application
  - webgoat
  - access-control
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Web Application Assessment
difficulty: Intermediate
---

# Scenario: WebGoat Access Control - Broken Access Control Validation

This scenario teaches broken access control in a web application. You work against a local OWASP WebGoat instance in an isolated lab. You examine horizontal and vertical boundaries, then validate them with minimal, non-destructive proof. The focus is on the decision process, not on a long chain of tricks.

> [!info]+ Key idea
>
> Access control fails when an application lets a user act outside their granted role. In this lab you compare what the interface offers with what the server actually enforces, and you prove any gap with evidence from your own lab.

---

## Scenario Title

WebGoat Access Control - Validating Horizontal and Vertical Authorization Boundaries

---

## Difficulty Level

Intermediate. You should already understand sessions, cookies, HTTP methods, and the difference between authentication and authorization. Read [[Horizontal-vs-Vertical-Privilege-Escalation]] and [[IDOR-Validation]] before starting. Those notes define the concepts that this scenario applies.

You do not need Java development experience. You do need patience, because access control tests often produce subtle responses rather than obvious errors.

---

## Estimated Completion Time

Four to six hours. The time includes setup, exploring two user contexts, testing several requests, and writing findings. Allow more time if you are new to the idea of an object identifier.

---

## Learning Objectives

By the end of this scenario you can:

1. Define horizontal and vertical authorization boundaries.
2. Compare the same request under two different user roles.
3. Validate a missing server-side check with minimal lab proof.
4. Report a control that held as a useful negative result.
5. Recommend centralized server-side authorization on every request.

---
## Background Story

A fictional software company is preparing an application for release. The company wants an independent check of its authorization logic before launch. It deploys a local copy of OWASP WebGoat as a teaching target and asks you to test two boundaries.

The first boundary is horizontal. One ordinary user must not be able to read another ordinary user's records. The second boundary is vertical. An ordinary user must not be able to reach an administrator function. The company gives you two lab accounts with different roles. You work only in the lab.

This story is fictional. WebGoat is a training application full of intentional weaknesses. You never test a real company system with these methods. You never access real user data.

---

## Lab Architecture

OWASP WebGoat is a deliberately insecure application maintained by the OWASP community. It is written in Java and commonly runs on a Spring Boot runtime. It ships as a runnable archive or as a container image. It organizes lessons into categories, including broken access control. Each lesson creates a small, isolated exercise inside the application.

Licensing and availability note. WebGoat is an open source project. Verify the current license text, the supported Java version, and the current distribution method from the official repository before you build the lab. Java runtimes have their own licenses and redistribution terms. Check those too. Because project packaging changes over time, treat any specific version instruction in a tutorial as a snapshot that you must confirm. The same caution applies to Burp Suite and OWASP ZAP editions.

The lab has two virtual machines on an isolated network. The target runs WebGoat. The attacker workstation runs a browser, an intercepting proxy, and `curl`. You will switch between two browser profiles so you can hold two sessions at once. Use separate profiles to avoid mixing cookies.

Take a snapshot of the target before you begin. Access control lessons can change application state.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A target virtual machine with a current Java runtime supported by the WebGoat release you choose.
- WebGoat from the official repository or a verified container image.
- A Linux attacker workstation with a browser and terminal.
- Two dedicated browser profiles for the two lab users.
- Burp Suite Community edition or OWASP ZAP. Both have free learning editions. Check current terms before use.
- `curl` for replaying requests outside the browser.

The following command illustrates a container start. Confirm the image name and tag from official documentation before use.

```bash
# Run on the target virtual machine, on the isolated lab network only.
docker network create labnet
docker run -d --name webgoat-lab --network labnet -p 8080:8080 webgoat/webgoat:latest
docker ps --filter name=webgoat-lab
```

Purpose and explanation. The first command creates an isolated bridge network. The second command starts the container, attaches it to the network, and maps port 8080. The third command verifies the container state. If you run the Java archive directly, use the command documented by the project instead. Do not publish the port to a public interface. Open the application from the attacker machine and confirm that the login page appears.

---

## Network Topology

The attacker holds two sessions. The proxy records every request. The target enforces, or fails to enforce, authorization before it touches application data.

```mermaid
flowchart TD
  A["Attacker virtual machine"] --> B["User one browser profile"]
  A["Attacker virtual machine"] --> C["User two browser profile"]
  B["User one browser profile"] --> D["Intercepting proxy"]
  C["User two browser profile"] --> D["Intercepting proxy"]
  D["Intercepting proxy"] --> E["Isolated lab network"]
  E["Isolated lab network"] --> F["WebGoat application"]
  F["WebGoat application"] --> G["Authorization check"]
  G["Authorization check"] --> H["Application data store"]
```

Read the diagram from top to bottom. Two browser profiles feed one proxy. The proxy forwards requests over the isolated network. WebGoat performs an authorization check before it returns data. Your task is to see whether that check works for every request, not only for the links shown in the interface.

Verify the topology with a reachability check before you test. Confirm that both browser profiles can log in to their own accounts.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One WebGoat instance at your lab address.
- Authorized accounts. Two accounts supplied by the instructor, with ordinary and elevated roles as described in the lab brief.
- Allowed activity. Reading and replaying requests for the broken access control lessons. Comparing responses between the two sessions. Non-destructive validation of authorization gaps.
- Prohibited activity. Testing lessons outside the access control category. Modifying another account's profile permanently. Scanning outside the lab subnet. Testing any public system.
- Test window. A recorded time block.
- Emergency stop. Stop if the application becomes unstable or if a request reaches an address outside the lab.

Use [[Scope-Definition]] and [[Technical-Access-vs-Authorization]] as references. Two accounts in your hand do not grant permission to test anything beyond the written scope. Keep the scope file with your evidence.

> [!warning]+ Bounded permission
>
> This permission covers only the local WebGoat target. Broken access control testing against a system you do not own can be a criminal act in many places. Never carry a lab request into a real application.

---

## Initial Conditions

Set up these conditions.

- WebGoat is running and both lab accounts can log in.
- The broken access control lessons are available.
- Two browser profiles are configured with the proxy.
- A snapshot exists for the target virtual machine.
- Your notes contain the scope summary and a timestamp.
- The proxy is recording requests to a dedicated project.

Confirm reachability with a status check.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://192.168.56.22:8080/WebGoat/login
```

Purpose and explanation. This command prints the status code for the login endpoint. A 200 code means the application answers. A 404 code may mean the context path differs in your build. Check the official documentation and adjust the path. Do not proceed until the target answers from your own lab.

---

## Starting Information

You receive the following brief.

- The application is WebGoat, a training target.
- Two accounts exist. One has an ordinary role. One has an elevated role.
- The access control lessons are in scope.
- No source code is provided.
- The client wants a clear statement of which boundaries hold and which fail.

This is a gray-box start. You know roles and goals but not implementation. [[Gray-Box-Testing]] describes the style. Write down your assumptions about object identifiers and role checks. You will test them rather than trust them.

---

## Reconnaissance Tasks

Start with observation only.

1. Log in as the ordinary user. Walk the in-scope lessons and note the links and forms you see.
2. Log in as the elevated user in the second profile. Walk the same lessons.
3. Compare the two views. Note any function shown only to the elevated user.
4. In the proxy, record the requests behind each lesson. Note how the application identifies the current user.
5. Note how object identifiers appear. They may be numbers, names, or opaque values.

Use `curl` to fetch a page as one session and compare it with the other session. Store session values only in your local lab notes.

```bash
curl -sS "http://192.168.56.22:8080/WebGoat/attack lesson" \
  -H "Cookie: JSESSIONID=lab-session-placeholder" | head -n 30
```

Purpose and explanation. This command requests a lesson page with a session cookie. The placeholder value is fictional. Replace it with a value from your own browser profile. The `head` command limits output. Compare the response with the other session's response. A difference may reflect a role check, or it may only reflect a different menu. Do not conclude authorization failure from a visual difference alone.

---

## Enumeration Tasks

Build a structured inventory of authorization-relevant requests.

1. List each request in the access control lessons. Include method, path, parameters, and the role that can see it.
2. Identify every object identifier in those requests. Record where it appears and how it changes.
3. Identify every role marker. Note whether the role appears in the URL, a parameter, a cookie, or a response body.
4. Record the response status and a short summary for each request under both sessions.
5. Note any request that the interface hides but that you observed in the proxy history.

Use an HTTP block to document one request shape. The values shown are illustrative.

```http
GET /WebGoat/attack?Screen=placeholder&menu=placeholder HTTP/1.1
Host: 192.168.56.22:8080
Cookie: JSESSIONID=lab-session-placeholder
Accept: text/html
```

Purpose and explanation. This block records the structure of a request. It helps you replay the request later with a changed identifier. Do not treat the placeholder values as captured data. Your own proxy history is the authoritative source.

Keep the inventory in a table. A clean table makes the later comparison much faster than scrolling through proxy history.

---

## Vulnerability Analysis Tasks

Turn the inventory into hypotheses about authorization.

For the horizontal boundary, ask the following.

1. Does a request include an identifier that points to a specific user's record?
2. Does the server check whether the current session owns that record?
3. What response would prove that the check is missing?

For the vertical boundary, ask the following.

1. Is there a request for an administrator function that the ordinary interface does not show?
2. Does the server check the role, or does it only hide the link?
3. What response would prove that the role check is missing?

Write each hypothesis with a precondition and a predicted observation. For example: if the server trusts the identifier without an ownership check, then replaying a request with another user's identifier will return that user's data. Do not run the replay yet. Record the hypothesis and the evidence you would accept as proof. [[Vulnerability-vs-Threat-vs-Risk]] explains how to keep these layers separate.

Also record at least one hypothesis that you expect to be disproved. A test plan that only looks for failures is biased. Professional work tries to falsify its own ideas.

---

## Exploitation Validation Tasks

Now validate each hypothesis inside the lab.

Rules for validation.

- Use only the two authorized accounts.
- Change only identifiers and role markers inside in-scope requests.
- Do not permanently delete or overwrite another account's data. If a lesson writes data, use a fresh test value and restore it afterward.
- Stop when you have one clear piece of evidence per hypothesis.
- Record the exact request and response for each result.

For the horizontal case, proof means that a request using the ordinary session returned data belonging to the other user. For the vertical case, proof means that a request from the ordinary session reached a function that should require the elevated role. A generic error page is not proof. A clear data response or a clear state change in the lab is proof.

If a hypothesis fails, record that too. A disproved hypothesis is useful information. It shows that a control works for that request.

> [!note]+ Keep the walkthrough elsewhere
>
> This scenario does not include a full replay sequence. The point is to make you decide which request to change and what result would count. If your instructor supplies a Solutions note for this exercise, use it only after your own hypotheses are written.

Where a real application is concerned, the fix is a server-side authorization check on every request. Hiding links in the interface is not a control. OWASP documents this pattern in its access control guidance. [[IDOR-Validation]] discusses the object-level case in depth.

---

## Privilege Analysis Tasks

Analyze what authorization failure means for roles.

1. Identify the role model. List roles and the functions each should perform.
2. Decide whether each validated gap is horizontal or vertical. Justify the choice.
3. Explain why client-side role markers cannot be trusted. A value in a cookie or a hidden field is under user control.
4. Describe the path from a low-privilege user to an elevated function in this lab. Keep this as a diagram in your notes, not as a chain of commands aimed elsewhere.
5. Note how a defect in one endpoint can affect other endpoints that share the same check. [[Permission-Misconfigurations]] covers the general pattern.

Do not attempt to turn an application-level gap into operating system access. That step is outside this scenario. [[Windows-Security-Token-Model]] and [[Linux-Privilege-Model]] describe the host-level models if you want background reading.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document and a timestamp.
- The inventory table of in-scope requests.
- One request and response pair for each validated horizontal gap.
- One request and response pair for each validated vertical gap.
- One request and response pair for a hypothesis that was disproved.
- Screenshots only where a response cannot be captured as text.

Redact session cookies from any evidence you share. A cookie is a credential. Store the full value only in your local lab notes if you need it to reproduce a test. [[Evidence-Collection-PE]] explains how to keep evidence minimal.

Never fabricate a response. If you reconstructed a request for clarity, say so and keep the original capture. A report that mixes real and invented material cannot be trusted.

---

## Reporting Tasks

Write a short report with two findings if both gaps validated, or one finding and one negative result if only one did.

Each finding should include the following.

1. Title that names the boundary and the function.
2. Scope statement with the authorized target and accounts.
3. Precondition, including the role of the session used.
4. Reproduction steps written so another student can follow them.
5. Evidence reference.
6. Root cause. State that the server trusted a client-supplied identifier or role marker without an independent check.
7. Impact. Describe what a real user could see or do if this were production. Keep the claim tied to the evidence.
8. Remediation. Recommend server-side authorization checks tied to the session identity, applied to every request. See [[IDOR-Validation]] and [[Authentication-Bypass-Validation]] for related discussion.
9. Severity. Use [[CVSS-v4.0]] with the current v4.0 metric set. Add business context rather than relying on a number alone. [[Vulnerability-Prioritization]] explains how to rank multiple findings.

The negative result section matters. State which control held and what evidence supports that conclusion. A client needs to know what worked as well as what failed. Use [[Reporting-in-Penetration-Testing]] for the report structure.

---

## Expected Observations

You should observe the following in a typical WebGoat access control lesson.

- The interface shows different menus to different roles.
- Some requests contain an object identifier that can be changed.
- At least one lesson fails to check whether the current user owns the object.
- At least one lesson hides an elevated function from the ordinary interface but does not enforce the role on the server.

You should not observe permanent damage to another account. You should not observe access to any system outside the lab. If either happens, stop and restore the snapshot.

WebGoat lessons change between releases. Your own observations are authoritative. Do not force your results to match this list.

---

## Hints

- If both sessions look identical, confirm that the second profile is really logged in as the second account.
- If a changed identifier returns an error, read the full response body before you conclude that the control works.
- If a response shows data, check whether it belongs to the other account before you claim a horizontal gap.
- If an elevated function is hidden, look for its request in the elevated user's proxy history.
- If a test writes data, use a unique lab value and remove it afterward.
- Write your disproved hypothesis in the report. It shows that you tested fairly.
- Read [[IDOR-Validation]] only after you can explain the difference between authentication and authorization in your own words.

---

## Common Mistakes

- Confusing a hidden link with an enforced control.
- Treating a client-side role value as a trusted authority.
- Permanently changing another lab account's data.
- Reporting a horizontal gap as vertical, or the reverse.
- Reusing a session cookie from the wrong browser profile.
- Ignoring a disproved hypothesis because it is less exciting.
- Copying proxy output into a report without redacting session values.
- Claiming a severity before you have checked scope and precondition.
- Testing a public application with the same request pattern.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Close both browser profiles and stop the proxy.
2. Save notes and evidence in the dedicated folder.
3. Restore any lesson data you changed, using the application's reset option where available.
4. Restore the target virtual machine snapshot.
5. Remove the container if you created it for this session.

```bash
docker stop webgoat-lab
docker rm webgoat-lab
```

Purpose and explanation. The first command stops the WebGoat container. The second command removes it and discards its writable layer. The image remains for a clean run. If you installed from a Java archive, stop the process and restore the snapshot. Confirm that no port is published to a public interface. Delete shared screenshots that contain session values. [[Cleanup-and-Restoration]] covers the professional rationale.

---

## Discussion Questions

1. Why does hiding a link not protect a function?
2. What evidence would change your mind about a suspected authorization gap?
3. How would you test the same boundary if the identifier were an opaque value?
4. Why is a disproved hypothesis worth reporting?
5. Which boundary is more dangerous in a real application, and why?
6. How would a centralized authorization check reduce the chance of a missed endpoint?
7. What would you include in a retest plan after the developers fix the gap?

---

## Further Learning Resources

- [[Horizontal-vs-Vertical-Privilege-Escalation]] for the two boundary types.
- [[IDOR-Validation]] for object-level authorization testing.
- [[Authentication-Bypass-Validation]] for related access control tests.
- [[Web-Application-Penetration-Testing]] for methodology context.
- [[Juice-Shop-Basics-Scenario]] for a broader observation-first pass before focused access control testing.
- `07-Web-Security/` in this vault for session and authorization internals.
- Official WebGoat repository and lesson documentation. Verify current license, Java version, and distribution method before use.

## References
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) — OWASP. Project page. Accessed 2026-11-26.
- [WebGoat source repository](https://github.com/WebGoat/WebGoat) — OWASP WebGoat team. Verify current license and runtime requirements. Accessed 2026-11-26.
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP. Broken access control category. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
