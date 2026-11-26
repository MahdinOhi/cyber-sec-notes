---
title: "Scenario: API Authorization - Object and Function Level Boundaries"
aliases:
  - API Authorization Scenario
tags:
  - penetration-testing
  - scenario
  - api-security
  - authorization
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - API Security Assessment
difficulty: Intermediate
---

# Scenario: API Authorization - Object and Function Level Boundaries

This scenario teaches authorization testing against an API. You work in an isolated lab with two fictional user accounts. You test whether one user can reach another user's objects and whether an ordinary user can call an administrative function. The focus is on server-side checks, not on clever payloads.

> [!info]+ Key idea
>
> An API must check authorization on every request, not only in the client. In this lab you compare two user contexts and prove which server-side checks hold and which fail.

---

## Scenario Title

API Authorization - Validating Object-Level and Function-Level Access Controls

---

## Difficulty Level

Intermediate. You should understand tokens, HTTP methods, status codes, and JSON. You should have completed [[REST-API-Recon-Scenario]] or have an equivalent inventory. [[IDOR-Validation]] and [[Horizontal-vs-Vertical-Privilege-Escalation]] define the core concepts and should be read first.

The difficulty comes from careful comparison. API responses are often small and uniform, so a wrong conclusion is easy if you do not read status codes and bodies together.

---

## Estimated Completion Time

Four to six hours. The time includes environment setup, building two session contexts, testing object and function boundaries, and writing findings.

---

## Learning Objectives

By the end of this scenario you can:

1. Distinguish authentication from authorization in an API.
2. Test an object-level boundary using two lab tokens.
3. Test a function-level boundary using two lab tokens.
4. Record a control that held and the evidence behind it.
5. Recommend server-side checks tied to the authenticated identity.

---
## Background Story

A fictional company is about to expose a partner API to external businesses. The company has already tested the web interface, but it has not tested the API directly. It gives you a local copy of a deliberately vulnerable API service and two test accounts. One account is an ordinary partner. The other account has administrative rights inside the fictional system.

Your task is to answer two questions. First, can an ordinary partner read or change another partner's object? Second, can an ordinary partner call an administrative function by addressing it directly? You work only in the lab.

The story is fictional. You never test a real partner API. You never use a real token or a real customer record.

---

## Lab Architecture

The lab has two virtual machines on an isolated network. The target runs a vulnerable API service with an object model for partners and a separate administrative function. The attacker workstation runs a browser, `curl`, and an intercepting proxy. You will hold two sessions at once, one for each role.

Licensing and availability note. Choose a training service from a trusted project repository or write a small local service for the exercise. If you use a third-party image, verify its current license, maintenance status, and image name from the official source before use. Keep the service on the isolated network. Do not publish its port. Treat version-specific instructions as snapshots that you must confirm.

The API uses a bearer token (a string that represents an authenticated session) sent in an Authorization header. The token tells the service who you are. Authorization is the separate decision about what that identity may do. A service can authenticate you correctly and still authorize you incorrectly. That distinction is the heart of this scenario.

The object identifier is a value in a path such as a partner number. Object-level authorization asks whether the current identity is allowed to act on that specific object. Function-level authorization asks whether the current identity is allowed to call that function at all. OWASP names these problems in its API Security Top 10. The 2023 edition is the current edition referenced in this vault.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A target virtual machine running the vulnerable API service.
- A Linux attacker workstation with a browser, `curl`, and `jq`.
- Burp Suite Community edition or OWASP ZAP with free learning editions. Check current terms before use.
- A text editor for notes.
- Two fictional accounts supplied by the lab, with their tokens recorded in local notes only.

Confirm that `jq` is available for readable JSON.

```bash
jq --version
```

Purpose and explanation. This command prints the installed `jq` version. If the command is missing, install it from your package manager. You use `jq` to format responses so that field names are easy to read. Known errors include a command-not-found message, which means installation is needed.

---

## Network Topology

The attacker holds two token contexts. Both reach the same API service over the isolated network. The service decides whether to allow each request.

```mermaid
flowchart TD
  A["Attacker virtual machine"] --> B["Ordinary partner token"]
  A["Attacker virtual machine"] --> C["Administrative token"]
  B["Ordinary partner token"] --> D["Intercepting proxy"]
  C["Administrative token"] --> D["Intercepting proxy"]
  D["Intercepting proxy"] --> E["Isolated lab network"]
  E["Isolated lab network"] --> F["API service"]
  F["API service"] --> G["Object level check"]
  F["API service"] --> H["Function level check"]
  G["Object level check"] --> I["Partner object store"]
  H["Function level check"] --> J["Administrative functions"]
```

Read the diagram from left to right. Two tokens feed one proxy. The proxy forwards requests to the API service. The service should perform an object-level check and a function-level check. Your job is to see whether those checks actually happen.

Verify that both tokens work before you test boundaries. A stale token produces authentication errors that can be mistaken for authorization failures.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One API service at your lab address.
- Authorized accounts. The two lab accounts and their tokens.
- Allowed activity. Replaying in-scope API requests with changed object identifiers and with the ordinary token against administrative paths. Reading responses. Non-destructive validation only.
- Prohibited activity. Deleting objects. Changing another account's data permanently. Testing any other host or domain. Guessing tokens. Using a real credential.
- Test window. A recorded time block.
- Emergency stop. Stop if the service becomes unstable or if a request reaches an address outside the lab.

Use [[Scope-Definition]] and [[Technical-Access-vs-Authorization]] for framing. Two tokens in your notes do not authorize anything beyond the written scope. Keep the scope file with your evidence.

> [!warning]+ Non-destructive rule
>
> A read proves an object-level gap. Do not modify another object to prove the same point. If a function creates a record, use a unique lab value and remove it through a documented reset afterward.

---

## Initial Conditions

Check these conditions before you begin.

- The API service is running and reachable.
- Both tokens authenticate successfully.
- The proxy records requests and responses.
- You have an inventory from [[REST-API-Recon-Scenario]] or you build one quickly now.
- A snapshot exists for the target virtual machine.
- Your notes contain the scope summary and a timestamp.

Verify one token with a safe request.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer LAB_ORDINARY_TOKEN_PLACEHOLDER" \
  http://192.168.56.31:3000/api/partners/me
```

Purpose and explanation. This command sends a GET request with a bearer token and prints the status code. Replace the placeholder with a token from your own lab. A 200 code means the token authenticated. A 401 code means authentication failed. A 403 code may mean the path exists but your role is denied. Do not continue until both tokens authenticate.

---

## Starting Information

You receive the following brief.

- The target is a partner API in a training lab.
- Two accounts exist. One is an ordinary partner. One is administrative.
- The object model includes partner records selected by an identifier.
- An administrative function exists but is not documented for ordinary users.
- The client wants proof of which boundaries hold.

This is a gray-box start. You know the roles and the object model but not the enforcement logic. Write down your assumptions. Assume the object identifier is a value you observed in your own lab data. Never guess a value outside your lab.

---

## Reconnaissance Tasks

Begin by observing both roles without changing anything.

1. Request your own partner record with the ordinary token. Note the status and fields.
2. Request your own partner record with the administrative token. Note any difference in fields.
3. Note the exact identifier of your own object from your own response.
4. List the paths that the ordinary token can reach without error.
5. Inspect the administrative user's requests in the proxy history for paths not shown to the ordinary user.

Use `jq` to read the structure of your own record.

```bash
curl -sS -H "Authorization: Bearer LAB_ORDINARY_TOKEN_PLACEHOLDER" \
  http://192.168.56.31:3000/api/partners/me | jq '.'
```

Purpose and explanation. The command fetches your own partner record and formats the JSON. Use the token from your lab. A typical response contains an identifier, a name, and perhaps a role field. Treat that description as illustrative. Your own target defines the real fields. If the output is an error message, check the token and path before you interpret it.

---

## Enumeration Tasks

Build a comparison table for the two roles.

1. Record each in-scope path with the method and the role that can reach it.
2. Record your own object identifier and any other identifier that your own responses reveal.
3. Note which endpoints use an identifier in the path and which use it in a query parameter.
4. Note the status code pattern for allowed and denied requests.
5. Note any administrative path observed in the elevated session's proxy history.

Use an HTTP block to document one request. Values are illustrative.

```http
GET /api/partners/1001 HTTP/1.1
Host: 192.168.56.31:3000
Authorization: Bearer LAB_ORDINARY_TOKEN_PLACEHOLDER
Accept: application/json
```

Purpose and explanation. This block shows the structure of an object request. Replace the host, token, and identifier with your own lab values. Do not treat the placeholder as captured data. Keep the real capture in your evidence folder.

A clean table here saves time later. Include columns for path, method, role, status, and evidence file.

---

## Vulnerability Analysis Tasks

Form two hypotheses before you test.

For object-level authorization, write the following.

1. The request includes an object identifier.
2. The service should check that the current identity owns or may read that object.
3. If the check is missing, a request for a different in-scope identifier with your ordinary token will return that object's data.

For function-level authorization, write the following.

1. An administrative path exists and was observed in the elevated session.
2. The service should check the role before running the function.
3. If the check is missing, a request from the ordinary token will reach the function.

Add a third hypothesis that you expect to be disproved. For example, predict that a particular path will deny the ordinary token. Testing your own expected failure keeps the work honest. [[Vulnerability-vs-Threat-vs-Risk]] helps you separate hypothesis from finding.

Do not write the exact test request here. This scenario teaches reasoning about boundaries. The proof step comes next.

---

## Exploitation Validation Tasks

Now validate each hypothesis inside the lab.

Rules for validation.

- Change only the object identifier or the role context in in-scope requests.
- Use only identifiers that appear in your own lab data.
- Do not delete records or change another object's fields permanently.
- Stop when one clear response supports each conclusion.
- Record status code and body together. A 200 with an empty body is not proof of a gap.

Proof of an object-level gap means that the ordinary token returned data for a different in-scope object. Proof of a function-level gap means that the ordinary token reached an administrative function. A 401 or 403 response usually supports the opposite conclusion, but read the body as well because some services return unusual status codes.

If a function creates data, use a unique lab value and remove it through the lab reset after the test. Do not leave test records behind. [[Exploit-Validation-Methods]] explains what counts as proof.

> [!note]+ Reasoning first
>
> This note does not include a replay script. Decide which request to change and what result would count as proof before you send it. If your course provides a Solutions note for this exercise, read it only after your hypotheses are written.

After validation, write one short statement per boundary. Name the token used, the path, the status code, and the evidence file. State clearly when a control held.

---

## Privilege Analysis Tasks

Analyze what the results mean for the role model.

1. List the roles and the functions each should perform.
2. Classify each validated gap as object-level or function-level.
3. Explain why a token proves identity but does not prove authorization.
4. Describe how a single missing check can affect many objects of the same type.
5. Explain why a client-side role field cannot be trusted. A value in a response body is under user control.

Keep this analysis at the design level. Do not try to turn an API gap into host access. [[Windows-Security-Token-Model]] and [[Linux-Privilege-Model]] describe host-level identity if you want background reading. [[Privilege-Escalation-Detection]] explains how defenders watch for these patterns.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- Your role comparison table.
- One request and response pair for each validated object-level gap.
- One request and response pair for each validated function-level gap.
- One request and response pair where a control held.
- Any reset step you performed to remove test data.

Redact both tokens from evidence you share. A token is a credential even in a lab. Keep full values only in local notes if you need them to reproduce a test. [[Evidence-Collection-PE]] explains how to keep evidence minimal.

Never fabricate a response. If you reformat JSON with `jq`, keep the raw response beside the formatted copy.

---

## Reporting Tasks

Write two findings if both gaps validated, plus a negative result section.

Each finding should include the following.

1. Title naming the boundary and the function or object type.
2. Scope statement with the authorized target and accounts.
3. Precondition, including the token role.
4. Reproduction steps with the exact request structure.
5. Evidence reference.
6. Root cause. State that the service relied on client context or omitted a server-side check.
7. Impact. Describe what a real partner could see or do. Keep the claim proportional to the evidence.
8. Remediation. Recommend a server-side check that ties every object and function to the authenticated identity. See [[IDOR-Validation]] for the object case.
9. Severity using [[CVSS-v4.0]]. Add business context. OWASP API Security Top 10 2023 gives useful categories for classification.

The negative result section should name the control that held and the evidence that supports it. Use [[Reporting-in-Penetration-Testing]] for the overall structure and [[API-Penetration-Testing]] for methodology context.

Write an executive summary in plain language. Explain that identity and permission are different questions and that the lab showed which answer the service gave.

---

## Expected Observations

In a typical training service you should observe the following.

- Both tokens authenticate to their own record.
- A request for a different in-scope object with the ordinary token returns that object's data when object-level authorization is missing.
- A request from the ordinary token reaches an administrative function when function-level authorization is missing.
- At least one control holds, such as a path that returns 403 for the ordinary token.

You should not observe deletion of records, token theft, or access outside the lab. If you do, stop and restore the snapshot.

Your own target is authoritative. Do not force results to match this list.

---

## Hints

- If both tokens get 401, fix authentication before you test authorization.
- If an object request returns 404 for every identifier, confirm the identifier format from your own record.
- If a response body is empty, check the full headers before you conclude a control failed.
- If an administrative path returns 404 with the ordinary token, it may be hidden rather than denied. Record that precisely.
- Use a fresh unique value if a function creates data, then reset it.
- Write the disproved hypothesis into the report as a negative result.
- Read [[IDOR-Validation]] only after you can explain the two boundary types in your own words.

---

## Common Mistakes

- Confusing authentication failure with authorization success.
- Using an identifier guessed from outside the lab.
- Deleting or permanently modifying another object to prove a point.
- Leaving a shared token in a report or chat message.
- Reporting a hidden path as a validated function-level gap without a request result.
- Ignoring a control that worked.
- Treating a client-side role field as authoritative.
- Quoting an outdated API security edition when the current reference is 2023.
- Applying a payload from this lab to a public API.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Stop the proxy and close browser profiles.
2. Restore any test data using the lab reset function.
3. Save notes and evidence in the dedicated folder.
4. Restore the target virtual machine snapshot.
5. Remove the container if you created one for this session.

```bash
docker stop api-auth-lab
docker rm api-auth-lab
```

Purpose and explanation. The first command stops the container. The second removes it and discards its writable layer, including any test records you created. The image remains for a clean run. If you installed the service directly, stop the process and restore the snapshot. Confirm that no port is published to a public interface. Delete any shared file that contains a token. [[Cleanup-and-Restoration]] covers the professional reason for cleanup.

---

## Discussion Questions

1. Why does a valid token not guarantee proper authorization?
2. What evidence would change your mind about an object-level gap?
3. How does a centralized authorization check reduce missed endpoints?
4. Why should a negative result appear in the report?
5. Which boundary has higher real-world impact, and why?
6. How would you retest after developers add a server-side check?
7. What would you add to scope if the client allowed write operations?

---

## Further Learning Resources

- [[IDOR-Validation]] for object-level authorization testing.
- [[Horizontal-vs-Vertical-Privilege-Escalation]] for boundary vocabulary.
- [[REST-API-Recon-Scenario]] for the inventory that precedes this work.
- [[GraphQL-Security-Scenario]] for authorization in a different API style.
- [[API-Penetration-Testing]] for methodology context.
- `07-Web-Security/` in this vault for authentication and session background.
- OWASP API Security Top 10 2023 official documentation. Verify current edition before use.

## References
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC Editor. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
