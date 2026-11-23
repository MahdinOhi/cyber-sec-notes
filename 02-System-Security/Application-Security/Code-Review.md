---
title: Code Review
aliases:
  - Security Code Review
  - Peer Review for Security
tags:
  - system-security
  - application-security
  - review
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Code Review

> [!info]+ Key idea
>
> A security code review is a deliberate reading of source code by someone other than the author, focused on finding flaws that could be abused. It catches logic errors, missing authorisation checks, and unsafe patterns that automated tools miss, and it works best as a short, checklist-driven habit rather than a rare, formal inspection.

## Why human review is still necessary

Automated tools are good at known patterns: a concatenation into a SQL string, a hardcoded password, a dependency with a published vulnerability. They are poor at questions that require understanding intent, such as whether this endpoint should let a user edit that record, whether the role check is in the right place, or whether a sequence of individually safe operations creates an unsafe whole.

Consider an endpoint that updates a user profile. A scanner sees parameterised queries and output escaping and reports nothing. A reviewer notices that the function takes `user_id` from the request body rather than from the session, so any user can change any profile by editing that value (an IDOR flaw). No tool pattern matches this because the code is syntactically normal. Human judgement about ownership is required.

Code review also spreads knowledge. When a reviewer explains why a pattern is dangerous, the author learns, and the whole team's code improves. This is why review is part of [[Secure-Software-Development-Lifecycle]] and complements [[Static-Application-Security-Testing]].

## The review process

An effective review has a clear scope, a method, and a recorded outcome.

1. Define the scope. Which files or changes are being reviewed, and what is the security context (for example, "new password-reset flow" or "all changes touching authorisation")? Small scopes are reviewed better; a diff of a few hundred lines is a practical target.

2. Understand the change. Read the related requirement, the design, and the threat model entry. A review without context becomes a style discussion.

3. Read the code with a security lens. Start at trust boundaries: where does input enter, where does data leave, where is a decision made about who may do what. Follow each path until it reaches a data store, a command, a response, or a log.

4. Record findings with severity, location, rationale, and a suggested fix. Distinguish a confirmed flaw from a question that needs clarification from the author.

5. Discuss and resolve. The author fixes or explains. Disagreements are settled by referring to the requirement or the design, not by seniority.

6. Verify the fix. Re-read the changed lines and, where possible, run a regression test that would have failed before. A review is not complete until the fix is confirmed.

7. Capture lessons. If a finding reveals a recurring pattern, add it to the checklist or write a test that catches it automatically next time.

> [!tip]+ Review is a conversation, not a gate to win
>
> The goal is correct software, not proving the author wrong. Reviews framed as collaboration produce more findings and better learning than adversarial ones. Reserve formal sign-off gates for high-risk changes; make everyday review lightweight.

## A practical security review checklist

A checklist keeps reviewers consistent and stops them relying on memory. Organise it by the questions a reviewer should ask.

### Input and boundaries

- Where does every new value come from? If it crosses a trust boundary, is it validated with an allowlist?
- Are type, length, range, and format checked server-side, not only in the browser?
- Is validation done before the value reaches a sensitive operation?
- Are canonicalisation issues considered, such as URL-encoded or Unicode variants?

### Output and rendering

- Is output encoded for the context where it lands: HTML body, attribute, script, URL, or CSS?
- Is the template engine's autoescaping enabled, and are there any raw-HTML escapes that are justified?
- Is user-controlled data ever written into `innerHTML`, `eval`, or a shell string?

### Authentication and session

- Are passwords handled with a memory-hard hash and unique salt, never stored or logged in plain text?
- Are session cookies set with `HttpOnly`, `Secure`, and `SameSite`, and regenerated on login?
- Are credential failures generic and rate-limited?
- Is multi-factor authentication enforced where the requirement demands it?

### Authorisation

- Is every protected operation checked against the authenticated identity on the server?
- Are object identifiers checked for ownership, not just presence of a session?
- Are roles derived from server-side state rather than request parameters?
- Is the default deny, so a new route without an explicit rule is not accidentally public?

### Data access and files

- Are all queries parameterised or ORM-based, with no string concatenation of user input?
- Are file paths derived server-side, with uploads stored outside the web root?
- Is deserialisation of untrusted data avoided or strictly schema-checked?

### Errors, logging, and configuration

- Do external errors avoid stack traces, SQL, paths, and versions?
- Are security-relevant events logged with actor, time, and source, without secrets or sensitive payloads?
- Is debug mode disabled in production configuration?
- Are secrets loaded from a store rather than present in the diff?

### Dependencies and supply chain

- Does the change add a new dependency, and if so is it necessary, maintained, and free of known critical vulnerabilities?
- Are lock files updated so builds are reproducible?

A reviewer does not ask every question on every diff. The checklist is a menu: pick the sections relevant to the change. Over time, findings that appear repeatedly should move into automated tests or lint rules so humans stop spending attention on them.

## Review patterns: recurring flaws worth recognising

Certain shapes appear again and again. Recognising them speeds review enormously.

- The tainted sink: a value from `request`, `argv`, an environment variable, or a message reaches `execute`, `system`, `innerHTML`, a file path, or a redirect without validation. Trace backwards from sinks, not forwards from sources, because sinks are fewer.

- The missing check: a function reads or modifies an object identified by a request parameter but never verifies the caller's right to that object. Look for every database lookup keyed by client input.

- The check in the wrong layer: authorisation enforced in the user interface or a client-side script but absent from the API. A reviewer should test the API path mentally.

- The inconsistent failure path: one branch of an error handler logs in and continues without the security check that other branches performed. This is a common way fail-open behaviour appears.

- The refreshed secret leak: a credential pasted into a test or fixture that looks harmless but is the real production value. Any string resembling a key in a diff deserves a question.

- The dependency surprise: a feature added with a new package that pulls in a large transitive tree. Check the lock file and vulnerability status.

## Tools that support review

Tools do not replace reviewers, but they prepare the ground.

- Static application security testing (SAST) flags candidate flaws in the diff before review. See [[Static-Application-Security-Testing]].
- Secret scanners and dependency auditors catch leaked credentials and known-vulnerable packages. See [[Secrets-Detection]] and [[Dependency-Security]].
- Linters and formatters remove style noise so the reviewer can focus on behaviour.
- Code hosting platforms can require reviews and show scan results inline, making security findings visible at the decision point.
- A threat model or requirement identifier in the change description tells the reviewer which threats matter for this code. See [[Threat-Modeling-for-Applications]].

A useful workflow is: author runs SAST and secret scanning locally, the pipeline repeats them, and the review begins with those results already attached. The reviewer then spends their attention on logic and design rather than re-finding what a tool already reported.

## Metrics for review quality

Measure whether review is working, not just whether it happened.

- Defect detection rate: security defects found in review versus found later in testing or production. A healthy process finds more earlier.
- Review coverage: the share of changes that received a review, especially changes to sensitive areas such as authentication and authorisation.
- Time to first review: long queues encourage authors to bypass review or rush.
- Finding recurrence: the same flaw class appearing repeatedly suggests a need for training, a checklist update, or an automated rule.
- False-positive rate of review comments: a very high rate may mean reviewers are guessing rather than reasoning from evidence.

Avoid using the number of findings as a performance target. It rewards nitpicking and hides real issues. Use the metrics to improve the process, not to rank people.

## Worked example: reviewing a profile-update handler

A change adds this simplified Django-style view. The reviewer has the requirement that users may edit only their own profile.

```python
# Code under review - contains a flaw
@login_required
def update_profile(request):
    target_id = request.POST["user_id"]
    profile = Profile.objects.get(id=target_id)
    profile.bio = request.POST["bio"]
    profile.save()
    return redirect("/profile/" + target_id)
```

Review findings:

1. Authorisation, high severity: `target_id` comes from `request.POST`, so any authenticated user can submit another user's ID and overwrite their bio. This is the missing-check pattern. The requirement says users edit only their own profile. Fix: derive the identity from `request.user` and never accept an ID from the client.

2. Output, medium severity: `redirect("/profile/" + target_id)` concatenates untrusted input into a URL. Although the value was used as a database ID, it is still attacker-controlled text and should not be trusted as a path component. Fix: build the URL from the known object returned by the query, or use the framework's URL-reversing helper.

3. Error handling, low severity: `Profile.objects.get` raises an exception if the ID is invalid, which may produce a 500 response and log noise. Fix: handle the absent case explicitly.

Corrected version:

```python
# Corrected version
from django.shortcuts import get_object_or_404, redirect

@login_required
def update_profile(request):
    profile = get_object_or_404(Profile, id=request.user.id)
    profile.bio = request.POST["bio"]
    profile.save()
    return redirect("profile_view", user_id=profile.id)
```

Line-by-line: `get_object_or_404(Profile, id=request.user.id)` derives the identity from the authenticated session and returns a 404 if the record is absent, addressing findings 1 and 3. `redirect("profile_view", user_id=profile.id)` uses the framework's URL builder with the server-derived identifier, addressing finding 2. A further improvement would validate the length and content of `bio`, which belongs to [[Input-Validation]].

How to verify: write a test with two dummy users; log in as user A, POST user B's ID, and assert that B's bio is unchanged and the response is not a redirect to B's profile. This regression test would fail against the original code and pass against the corrected code.

## Common mistakes in code review

- Reviewing only for style and missing the security logic.
- Reviewing huge diffs, which exhausts attention and misses findings.
- Accepting "the framework handles it" without checking how it is configured.
- Treating an automated clean scan as proof of safety.
- Leaving findings vague, such as "this looks unsafe," without a location and a reason.
- Skipping verification of the fix, so the same issue returns.

## Limitations

Code review cannot find every flaw. Reviewers miss things, especially in unfamiliar code or under time pressure. It is also weak against design flaws, because the code may faithfully implement a bad design; that is what [[Secure-Design]] and [[Threat-Modeling-for-Applications]] are for. Combine review with automated testing, dynamic testing, and periodic training, and keep reviews small and frequent.

## Summary

Security code review is a structured reading of code by someone other than the author, aimed at flaws with security impact. The process defines scope, gathers context, reads from trust boundaries and sinks, records findings with severity and fixes, verifies fixes, and captures lessons. A checklist covering input, output, authentication, authorisation, data access, errors, and dependencies keeps reviews consistent. Recognising recurring patterns such as tainted sinks and missing ownership checks makes reviewers faster. Tools prepare the ground but human judgement handles logic and intent. Keep reviews small, measure outcomes rather than finding counts, and verify every fix.

## References

- [OWASP Code Review Guide 2.1](https://owasp.org/www-project-code-review-guide/) — OWASP, 2017. Accessed 2026-11-23.
- [OWASP Secure Coding Practices Quick Reference Guide](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/) — OWASP, 2010. Accessed 2026-11-23.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
