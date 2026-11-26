---
title: Gray-Box Testing
aliases:
  - Gray Box Penetration Test
  - Partial-Knowledge Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Gray-Box Testing

> [!info]+ Key idea
>
> Gray-box testing gives the tester partial knowledge and limited access, such as a standard user account or a network diagram. It balances the realism of an outside attack with the depth of internal insight, which is why most professional engagements use this model.

> [!warning]+ Authorization boundary
>
> Partial access must be defined in writing. A tester must not expand a standard account into administrative access unless the rules of engagement allow it. Use lab accounts and keep testing inside the authorized scope.

---

## 1. Definition and purpose

Gray-box testing is a method where the tester has some internal knowledge but not all of it. The name describes a middle state between black (no knowledge) and white (full knowledge). In practice, a gray-box tester might receive:

- A standard user account and password for the lab environment.
- A high-level network diagram or asset list.
- A list of technologies in use, but no source code.
- A statement of which internal network segments are in scope.
- Contact details for a client representative who can answer questions.

The purpose is balance. A black-box test is realistic but shallow. A white-box test is deep but slow and unrealistic. A gray-box test reaches useful depth quickly by giving the tester a foothold that a legitimate user would have.

> [!note]+ Common real-world form
>
> The most common gray-box scenario simulates a compromised user account. The tester starts with the access an employee has and asks how far it can go. This models a very common real threat: phishing, stolen credentials, or a malicious insider.

---

## 2. Why this model exists

Gray-box testing exists because many real attacks start after a boundary has already been crossed. An attacker may have a valid account, a compromised laptop, or access to an internal network. A purely external test skips this reality. A full white-box test overstates the attacker's knowledge.

The model also improves efficiency. Reconnaissance is the slowest part of a black-box test. By providing an asset list and a user account, the client lets the tester focus on the interesting question: what can be done with legitimate access?

A third reason is safety. A gray-box test can define precise boundaries, such as "use this account on this segment only." This reduces the risk of accidental impact compared with an open-ended black-box test.

---

## 3. What knowledge is typically shared

The exact package varies. Common items include:

- A user account with ordinary privileges.
- The internal address range in scope.
- A logical network diagram.
- A list of applications and their owners.
- Known technology versions or product names.
- A point of contact for clarification.

Items usually withheld include:

- Source code.
- Administrative credentials.
- Detailed security control configuration.
- Information about which defenses are active.

The shared package must be recorded in the rules of engagement. If the tester receives an account, the document must say which systems it may be used on and what actions it permits.

---

## 4. Inputs, outputs, and decision points

Inputs:

- Partial knowledge package described above.
- Written scope and rules.
- A lab environment with realistic user privileges.

Outputs:

- Findings reachable from the granted position.
- An attack path showing how access was used.
- Evidence of impact within scope.
- A limitations statement describing what was not provided.

Decision points:

- Does the test simulate a compromised user or a curious employee?
- May the tester attempt privilege escalation?
- May the tester move to other systems inside the scope?
- When must the tester stop and ask before expanding?

Dependencies:

- A working account that is representative of a real user.
- Labeled assets so the tester knows what is in scope.
- Monitoring so the client can observe the test.

```mermaid
flowchart TD
  A["Partial knowledge package"] --> B["Confirm scope with client"]
  B --> C["Enumerate from the granted position"]
  C --> D["Identify reachable assets"]
  D --> E["Test for excessive trust"]
  E --> F["Document attack path"]
  F --> G["Report with limitations"]
```

The diagram emphasizes scope confirmation first. Partial knowledge creates ambiguity, and ambiguity must be resolved before testing.

---

## 5. Depth level 1: fundamentals in practice

A beginner can build a gray-box lab with one local virtual machine and a standard user account.

Scenario: the tester receives a username and password for a lab Linux virtual machine on an internal network. The goal is to see what that account can read.

Step 1, confirm identity:

```bash
# Purpose: confirm which account the tester is using in the lab.
# Authorization: personal lab virtual machine only.
whoami
id
```

Expected output: the username and a list of user identifier (UID), group identifier (GID), and group memberships. Interpretation: group membership often determines access. Common errors: command not found is rare on Linux. Limitation: identity alone does not show permissions on files.

Step 2, inspect accessible files:

```bash
# Purpose: list files readable by the lab user in the home directory.
ls -la ~
```

Expected output: a directory listing with permissions. Interpretation: group-readable files may be shared. Defensive relevance: least privilege limits exposure.

The exercise teaches the gray-box idea: start with legitimate access and observe what it permits. Deeper privilege analysis belongs to Module 07.

---

## 6. Depth level 2: core theory

Gray-box testing relies on the concept of a starting foothold. A foothold is a position from which further action is possible. In a real attack, a foothold might come from a phishing email or a stolen session. In a test, it is granted deliberately.

From a foothold, the tester examines trust. Trust is the assumption that one system or identity is safe to rely on. Examples include a network segment that is assumed to be internal, a service that trusts a source address, or an application that trusts a role claimed in a token. Excessive trust is the root of many findings.

Another core idea is privilege boundary. A privilege boundary separates what an identity can do from what it cannot. A gray-box test checks whether the boundary holds. If a standard user can read an administrator-only file, the boundary failed.

Attack paths connect these ideas. A path might be: standard account, readable configuration file, discovered internal service, weak credential, deeper access. Each step is a small failure. Chaining them is where gray-box testing is strongest.

---

## 7. Depth level 3: technical internals

Technical internals of gray-box work include the following.

In Linux, a user's effective permissions depend on UID, GID, supplementary groups, file mode bits, and access control lists (ACLs, extended permission rules). A tester reads these with native commands. A misconfigured group can grant unintended access without changing file permissions.

In Windows, an access token contains the user security identifier (SID), group SIDs, and privileges. Every object has a security descriptor with an access control list. Access is decided by comparing the token to the descriptor. A tester observes this with native commands and notes where a standard user holds excessive rights.

In web applications, gray-box testing often starts with a real session cookie. The tester observes how the application identifies the user, then checks whether changing an identifier lets the account access another user's data. This is an insecure direct object reference (IDOR) test.

In cloud environments, the tester receives a role with limited permissions. The tester reads the attached policy, written in JSON (JavaScript Object Notation, a text format for data), and checks whether it allows more than intended. Wildcards in actions or resources are common causes of excess.

In networks, a tester on an internal segment can observe protocols hidden from the internet, such as Server Message Block (SMB), Lightweight Directory Access Protocol (LDAP), and internal DNS. These protocols carry identity and configuration data.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: test excessive trust in a lab web application using a standard user session.

Assume the lab application runs at `http://192.168.56.40` on the internal network. The tester has a standard account.

Step 1, capture a request with a browser or an intercepting proxy in the lab. Inspect how the application identifies the user. A typical request may include a session cookie and a numeric user identifier in the URL.

Step 2, test ownership logic with a harmless change:

```bash
# Purpose: check whether the lab application enforces object ownership.
# Authorization: isolated lab application and test accounts only.
curl -s -b "session=LAB_TEST_SESSION" \
  http://192.168.56.40/profile?id=1002
```

Expected output: the profile page for the account the tester owns, or a denial. Interpretation: if the response shows another test user's data, an IDOR flaw exists. Common errors: an expired session returns a login page. Limitation: a single identifier change does not prove all endpoints are affected. Defensive relevance: server logs record the request and detection rules can flag repeated identifier changes.

> [!important]+ Harmless proof only
>
> Use only test accounts created for the lab. Never access real personal data. Do not change or delete any record. The proof is reading a known test value, not extracting sensitive information.

Step 3, write the finding with evidence: the request, the response, and the account context. State that the test started from a standard user account, which is the gray-box limitation.

---

## 9. Depth level 5: advanced practice

At an advanced level, gray-box tests are designed as insider-threat simulations. The client chooses a realistic role, such as a help desk worker, a contractor, or a developer. The tester receives exactly the access that role has.

Automation can enumerate accessible resources from that role. Scripts compare the role's permissions against a baseline of what the role should have. Deviations become findings.

Purple team integration is common. Because the tester starts inside, the blue team has a realistic detection challenge: can they notice a legitimate account behaving unusually? This connects to [[Red-Team-vs-Blue-Team-vs-Purple-Team]].

Cloud gray-box tests use a limited identity and test for privilege escalation through attached policies, trust relationships, and workload identities. The tester must follow provider rules and often notify the provider. See [[Cloud-Penetration-Testing]].

Reporting must be precise about the granted knowledge. A reader needs to know that the tester was given an account. Otherwise the findings look more impressive than they are. Honest framing builds trust.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Treating the granted account as permission to access anything.
- Expanding scope without a written change request.
- Assuming all users have the same privileges as the test account.
- Forgetting to state what knowledge was provided.
- Using a test account with unusual privileges that no real user has.
- Ignoring detection gaps during the test.

Decision points:

- Which role does the test account represent?
- Is privilege escalation allowed?
- Which internal segments are in scope?
- When must the tester pause for client approval?

Completion criteria for this note:

1. Define gray-box testing and give two examples of shared knowledge.
2. Explain foothold, trust, and privilege boundary.
3. Describe a safe IDOR test with a standard account.
4. State why most engagements use this model.

---

## 11. Connection to Module 01

Gray-box testing sits between [[Black-Box-Testing]] and [[White-Box-Testing]]. It is a core model in [[Types-of-Penetration-Testing]]. It feeds [[Internal-vs-External-Penetration-Testing]], [[Threat-Modeling-for-Penetration-Testers]], and [[Exploitation-Phase]]. Privilege details are developed in Module 07.

Prerequisite reading uses path text: `06-Operating-System-Security/` for identity and permissions, `07-Web-Security/` for session and authorization concepts.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP API Security Top 10](https://owasp.org/API-Security/) — OWASP, 2023. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
