---
title: Kerberos Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, kerberos, authentication, active-directory, identity]
url: https://www.rfc-editor.org/rfc/rfc4120
related_modules: ["11-Identity-and-Access-Management", "06-Operating-System-Security", "08-Penetration-Testing"]
---

# Kerberos Cheat Sheet

> [!info]+ Key idea
>
> Kerberos is a network authentication protocol that uses tickets and a trusted Key Distribution Center. Passwords are not sent over the network. Time synchronization and strong encryption are essential.

## 1. Topic and purpose

Kerberos lets a user prove identity to a service without sending a password. A trusted third party called the Key Distribution Center, shortened to KDC, issues tickets. A ticket is a time-limited credential encrypted for a specific service.

Kerberos is the default authentication protocol in Active Directory. It is also used in Unix environments. Understanding it helps with identity administration and with analysis of credential attacks.

Kerberos is defined in RFC 4120. The current practice is described in later documents. This cheat sheet focuses on the core flow and common commands.

## 2. Background

Kerberos was developed at MIT. Version 5 is the widely deployed version. The design uses symmetric cryptography and timestamps. It assumes clocks are synchronized within a small window.

A realm is the authentication domain. A principal is a named identity such as `labuser@LAB.LOCAL`. A service principal names a service, such as `HTTP/lab-app.local@LAB.LOCAL`.

> [!note+] Time matters
>
> A clock difference beyond the allowed skew causes ticket rejection. Keep lab systems synchronized.

## 3. Ticket flow

```mermaid
flowchart TD
  A["User asks KDC for a ticket"] --> B["AS returns a TGT"]
  B --> C["User asks TGS for a service ticket"]
  C --> D["TGS returns a service ticket"]
  D --> E["User presents ticket to service"]
  E --> F["Service validates and grants access"]
```

The Authentication Service, shortened to AS, issues a Ticket Granting Ticket, shortened to TGT. The Ticket Granting Service, shortened to TGS, issues service tickets. The service validates the ticket. The user's password is never sent.

## 4. Terminology summary

| Term | Meaning |
|---|---|
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| Principal | Named identity in a realm |
| Realm | Kerberos domain |
| SPN | Service Principal Name |
| Keytab | File holding service keys |
| Ticket | Time-limited credential |

## 5. Syntax and commands

```bash
# Request a ticket for a lab principal.
kinit labuser@LAB.LOCAL

# List cached tickets.
klist

# Destroy cached tickets.
kdestroy

# Request a ticket for a specific service using a keytab.
kinit -k -t /labs/lab.keytab HTTP/lab-app.local@LAB.LOCAL

# Show details of a keytab.
ktutil
# Inside ktutil: read /labs/lab.keytab, list, quit
```

```text
Principal forms:
labuser@LAB.LOCAL
HTTP/lab-app.local@LAB.LOCAL
ldap/ldap.lab.local@LAB.LOCAL
```

The `kinit` command obtains a ticket. `klist` shows cached tickets and their expiry. `kdestroy` removes them. The `-k` flag uses a keytab instead of a password. The `-t` flag names the keytab file.

## 6. Parameters explained

A ticket has a lifetime. A renewable ticket can be renewed within a window. A forwardable ticket can be forwarded to another host. These flags are set in the KDC policy.

A keytab stores long-term keys for a service. It allows a service to start without a password prompt. Treat a keytab like a password. Restrict file permissions.

An SPN identifies a service instance. Correct SPNs matter for service ticket requests. A missing or duplicate SPN causes authentication failures.

Encryption types matter. Modern realms use AES-based types. Older types such as DES and RC4 are weak. Disable them where possible.

## 7. Practical examples in an authorized lab

### Example A: request and inspect a ticket

1. Run `kinit labuser@LAB.LOCAL` in the lab.
2. Enter the synthetic password.
3. Run `klist` and read the principal, issue time, and expiry.
4. Wait for expiry or run `kdestroy`.

### Example B: test time skew

1. Change the lab clock by a small amount outside the allowed window.
2. Try `kinit`.
3. Observe the failure.
4. Restore the clock and confirm success.

### Example C: use a keytab

1. Create a synthetic service principal in the lab KDC.
2. Export a keytab into a protected directory.
3. Use `kinit -k -t` to authenticate as that service.
4. Confirm the ticket appears in `klist`.

## 8. Output format and interpretation

`klist` shows the default realm, the client principal, the service principal, the issue time, and the expiry time. It also shows encryption types and flags. A typical entry names `krbtgt/LAB.LOCAL@LAB.LOCAL`, which is the TGT.

A failed `kinit` prints a short error. It may name a wrong password, a clock skew, or a missing KDC. Read it before changing configuration.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `Clock skew too great` | System clocks differ | Synchronize time |
| `Password incorrect` | Wrong password or principal | Check both |
| `Cannot find KDC` | DNS or config wrong | Check realm configuration |
| `Server not found in Kerberos database` | Missing SPN | Register the SPN in the lab |
| Ticket expired | Lifetime passed | Run `kinit` again |
| Keytab error | Wrong path or permissions | Check keytab file |

## 10. Troubleshooting

Confirm time synchronization first. Then confirm DNS and realm settings. Then check the principal and password. For service tickets, confirm the SPN and the keytab.

If a service fails to accept a ticket, check its keytab encryption types. A mismatch between client and service configuration causes failure. Compare `klist` output on both sides.

## 11. Security considerations

- Synchronize clocks with a trusted time source.
- Disable weak encryption types.
- Protect keytab files with strict permissions.
- Use strong passwords for privileged principals.
- Monitor unusual ticket requests.
- Rotate service keys when a keytab may be exposed.
- Keep cached tickets short-lived.

## 12. Limitations

Kerberos depends on a trusted KDC. If the KDC is compromised, the whole realm is at risk. It does not provide authorization by itself. Applications must decide what an authenticated user may do. It also does not work well across untrusted networks without additional configuration.

## 13. A repeatable learning workflow

1. Confirm lab time synchronization.
2. Request a ticket with `kinit`.
3. Inspect it with `klist`.
4. Destroy it with `kdestroy`.
5. Create a synthetic service principal and keytab.
6. Authenticate with the keytab.
7. Record the ticket fields you observed.

## 14. Comparison: Kerberos and LDAP

LDAP queries directory data. Kerberos proves identity. Active Directory combines them. An application may use Kerberos to authenticate a user and LDAP to read group membership. They solve different problems.

## 15. Key terms

A ticket is a time-limited credential. A realm is an authentication domain. A principal names a user or service. A keytab holds service keys. A TGT grants further tickets.

An SPN names a service instance. A KDC issues tickets. Clock skew is a time difference. A lifetime limits ticket validity. Use these terms in an identity report.

## 16. Study questions

Question: Is a password sent during Kerberos authentication? Answer: No. The client proves knowledge without sending it.

Question: Why is time synchronization required? Answer: Tickets include timestamps. A large skew makes them invalid.

Question: What is a keytab? Answer: A file with service keys. Protect it like a password.

Question: What does a TGT do? Answer: It lets a client request service tickets from the TGS.

Question: Does Kerberos handle authorization? Answer: No. It proves identity. Applications decide access.

## 17. Summary

Kerberos provides strong network authentication with tickets and a KDC. Learn the AS, TGS, and service flow. Use `kinit`, `klist`, and `kdestroy` in a lab. Keep clocks synchronized and weak encryption disabled. Protect keytabs and remember that authorization is separate.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Kerberos topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Kerberos and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Kerberos. It keeps the exercise safe and repeatable.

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

The Kerberos material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

Use a lab realm with a synthetic user and a test service. Install the Kerberos client tools. Synchronize the clock on every lab machine. Record the realm name and the principal you plan to use. Do not connect the lab realm to a production identity system.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [RFC 4120: Kerberos Version 5](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/LDAP-Cheat-Sheet.md`.
