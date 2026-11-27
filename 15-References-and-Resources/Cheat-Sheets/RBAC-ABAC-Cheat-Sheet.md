---
title: RBAC and ABAC Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, rbac, abac, authorization, access-control]
url: https://csrc.nist.gov/pubs/sp/800/162/final
related_modules: ["11-Identity-and-Access-Management", "06-Operating-System-Security", "12-Security-Standards-and-Frameworks"]
---

# RBAC and ABAC Cheat Sheet

> [!info]+ Key idea
>
> RBAC grants access through roles. ABAC grants access through attributes and policies. Use RBAC for simple structures and ABAC when decisions depend on context.

## 1. Topic and purpose

Authentication answers who a user is. Authorization answers what the user may do. Two common models are Role-Based Access Control, shortened to RBAC, and Attribute-Based Access Control, shortened to ABAC.

RBAC assigns permissions to roles. Users receive roles. Changing a role changes access for all its members. ABAC evaluates attributes of the user, resource, action, and environment. It supports finer decisions.

NIST SP 800-162 describes ABAC concepts. NIST RBAC models are described in earlier standards. This cheat sheet explains both and shows safe implementation patterns.

## 2. Background

Early systems used access control lists per user. That became hard to manage. RBAC grouped permissions into roles such as `reader` or `admin`. It is still the most common model.

ABAC grew with distributed systems. A rule might allow access only during work hours from a managed device. That decision needs more than a role. ABAC policies express such rules.

> [!important]+ Authentication is separate
>
> Neither model proves identity. Use a strong authentication system first. See the MFA and OIDC cheat sheets.

## 3. Core concepts

| Concept | RBAC | ABAC |
|---|---|---|
| Decision basis | Role membership | Attribute values |
| Unit of grant | Permission on a role | Policy rule |
| Administration | Assign roles | Maintain attributes and policies |
| Granularity | Medium | Fine |
| Complexity | Low | Higher |

## 4. RBAC elements

| Element | Meaning |
|---|---|
| User | Person or service |
| Role | Named job function |
| Permission | Allowed operation on a resource |
| Session | Active user-to-role mapping |
| Role hierarchy | Inheritance between roles |
| Constraint | Rule such as separation of duties |

A core principle is least privilege. Give each role only the permissions it needs. Add separation of duties so one person cannot complete a sensitive task alone.

## 5. ABAC elements

| Attribute type | Example |
|---|---|
| Subject | Department, clearance, role |
| Object | Classification, owner, project |
| Action | Read, write, delete |
| Context | Time, location, device state |
| Policy | Rule combining attributes |

A policy may state that a user may read a record when the user's department matches the record's department and the request comes from a managed device.

## 6. Syntax and examples

```text
 Illustrative ABAC policy in JSON:
{
  "effect": "permit",
  "subject": { "department": "lab" },
  "action": "read",
  "resource": { "classification": "internal" },
  "condition": "device.managed == true AND time.hour BETWEEN 8 AND 18"
}
```

```bash
# Show group membership for a lab user.
id labuser

# List groups for the current user.
groups

# Add a lab user to a role-like group.
sudo usermod -aG lab-readers labuser

# Show effective sudo permissions.
sudo -l -U labuser
```

```sql
-- Illustrative RBAC tables in a lab database.
CREATE TABLE role_permissions (role TEXT, permission TEXT);
INSERT INTO role_permissions VALUES ('lab-reader', 'record:read');

CREATE TABLE user_roles (username TEXT, role TEXT);
INSERT INTO user_roles VALUES ('labuser', 'lab-reader');
```

Linux groups are a simple RBAC-like mechanism. `id` shows group membership. `usermod -aG` adds a user to a group. `sudo -l` shows allowed commands. Use these only in a lab.

## 7. Parameters explained

In RBAC, a permission should describe an action and a resource. Avoid broad permissions such as `admin` on everything. Review role membership regularly. Remove roles when a user changes job.

In ABAC, attributes must be trustworthy. If an attribute comes from an unverified source, the policy can be bypassed. Define who may set each attribute. Keep policy rules short and testable.

Default decisions matter. A default deny is safer. Allow only what a policy explicitly permits.

## 8. Practical examples in an authorized lab

### Example A: build a simple RBAC model

1. Create two groups in the lab: `lab-readers` and `lab-writers`.
2. Add a synthetic user to `lab-readers`.
3. Create files readable by that group.
4. Confirm the user cannot write.

### Example B: simulate an ABAC decision

1. Define a synthetic policy with department and time conditions.
2. Write a small function that evaluates the attributes.
3. Test a permitted and a denied case.
4. Record the results.

```python
# Illustrative ABAC check using synthetic data.
def permitted(subject, action, resource, hour):
    return (
        subject["department"] == resource["department"]
        and action == "read"
        and 8 <= hour <= 18
    )

print(permitted({"department": "lab"}, "read", {"department": "lab"}, 10))
print(permitted({"department": "lab"}, "read", {"department": "lab"}, 22))
```

### Example C: test separation of duties

Create two roles where one creates a request and another approves it. Confirm the same user cannot do both.

## 9. Output format and interpretation

`id` prints a user id, group id, and group list. `sudo -l` lists commands a user may run. A denied operation usually produces a permission error. Check the effective roles before changing policy.

An ABAC decision can be logged with the attributes used. The log helps explain why access was granted. Avoid logging sensitive attribute values.

## 10. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| User has too much access | Role too broad | Split the role |
| Access denied unexpectedly | Missing role or attribute | Check assignments |
| ABAC rule never matches | Attribute type mismatch | Normalise values |
| Role explosion | Too many fine roles | Consider ABAC for context |
| Policy bypass | Untrusted attribute source | Validate attributes |

## 11. Security considerations

- Apply least privilege.
- Use default deny.
- Review role membership on a schedule.
- Remove access when a user leaves.
- Validate attributes used in ABAC.
- Log decisions for audit.
- Test policies with synthetic users before deployment.

## 12. Limitations

RBAC cannot express context without many roles. ABAC needs reliable attributes and careful policy design. Neither model fixes broken authentication. Policy errors can be subtle. Regular review is required.

## 13. A repeatable learning workflow

1. Create synthetic users and groups in a lab.
2. Assign a reader role and test access.
3. Add a writer role and test again.
4. Write a small ABAC function.
5. Test with different attributes.
6. Record which model handled each case better.
7. Remove the test accounts.

## 14. Comparison with ACLs

An access control list names subjects on each resource. RBAC names roles on each resource and assigns users to roles. ABAC uses policies that evaluate attributes. RBAC is easier to manage at scale. ABAC handles context.

## 15. Key terms

A role is a named set of permissions. A permission allows an action. A subject is the party requesting access. An object is the resource. A policy is a rule. An attribute is a named property.

Least privilege means granting only what is needed. Separation of duties divides a sensitive task. Default deny blocks anything not allowed. Use these terms in an access control review.

## 16. Study questions

Question: What is the main benefit of RBAC? Answer: Permissions are managed through roles instead of per user.

Question: When is ABAC useful? Answer: When decisions depend on context such as time, device, or classification.

Question: Why validate attributes? Answer: An attacker may control an attribute source and bypass policy.

Question: What does default deny mean? Answer: Access is blocked unless a rule explicitly allows it.

Question: Why review role membership? Answer: Users change jobs and accumulate old roles over time.

## 17. Summary

RBAC and ABAC are two models for authorization. RBAC is simple and works well with stable job functions. ABAC handles context through attributes and policies. Apply least privilege and default deny. Test with synthetic users in a lab and review access regularly.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The RBAC ABAC topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to RBAC ABAC and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise RBAC ABAC. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The RBAC ABAC material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Prerequisites

Create synthetic users and groups in a lab system. Define one small permission set for a reader and one for a writer. For ABAC, prepare a short list of synthetic attributes. Document the default decision before you add any rule.

## Troubleshooting

If access is denied, check role membership first. Then check whether the attribute used by a policy exists and has the expected value. For unexpected access, review broad roles and default allow rules. Test one rule at a time with a synthetic user.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [NIST SP 800-162 (ABAC)](https://csrc.nist.gov/pubs/sp/800/162/final) — NIST. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/MFA-Cheat-Sheet.md`.
