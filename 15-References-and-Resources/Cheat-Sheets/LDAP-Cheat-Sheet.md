---
title: LDAP Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, ldap, directory, identity, authentication]
url: https://www.rfc-editor.org/rfc/rfc4511
related_modules: ["11-Identity-and-Access-Management", "06-Operating-System-Security", "08-Penetration-Testing"]
---

# LDAP Cheat Sheet

> [!info]+ Key idea
>
> LDAP is a protocol for reading and changing entries in a directory. Each entry has a distinguished name and attributes. Use encrypted binds and careful filters in a lab.

## 1. Topic and purpose

Lightweight Directory Access Protocol, shortened to LDAP, reads and writes directory data. A directory is a hierarchical store of objects such as users, groups, and computers. Active Directory and OpenLDAP are common implementations.

LDAP is used for identity lookups and authentication. An application can query a directory to check group membership. A user can authenticate with a bind operation. Understanding LDAP helps with identity administration and with security reviews.

LDAP is defined in RFC 4511 and related RFCs. The protocol uses a tree structure. Each node is an entry.

## 2. Background

LDAP grew out of earlier directory protocols. It was designed to be lighter than its predecessors. Entries are described by a schema. A schema defines object classes and allowed attributes.

A directory is optimised for reading. It is not a general database. Writes are possible but less frequent. This design suits identity data, which changes less often than it is read.

> [!note]+ Directory versus database
>
> A directory stores identity objects in a tree. A relational database stores rows in tables. The tools and query styles differ.

## 3. Prerequisites

- An OpenLDAP or Active Directory lab instance.
- LDAP command-line tools installed.
- A synthetic directory tree with test users.
- Basic networking and X.500 naming concepts. See `11-Identity-and-Access-Management/`.

## 4. Core concepts

| Concept | Meaning |
|---|---|
| DIT | Directory Information Tree |
| DN | Distinguished Name, full path to an entry |
| RDN | Relative Distinguished Name, one path component |
| Object class | Defines allowed attributes for an entry |
| Attribute | Named value such as `cn` or `mail` |
| Schema | Set of object classes and attribute rules |
| LDIF | Text format for directory entries |
| Bind | Authentication operation |
| Base DN | Starting point for a search |

## 5. Syntax and commands

```bash
# Search a lab directory with a simple bind and a subtree search.
ldapsearch -H ldap://ldap.lab.local -x \
  -D "cn=admin,dc=lab,dc=local" -w 'SYNTHETIC_LAB_PASSWORD' \
  -b "dc=lab,dc=local" -s sub "(objectClass=person)"

# Search with a custom attribute list.
ldapsearch -H ldap://ldap.lab.local -x -D "cn=admin,dc=lab,dc=local" -w 'LAB_PASSWORD' \
  -b "dc=lab,dc=local" "(uid=labuser)" cn mail memberOf

# Add an entry from an LDIF file.
ldapadd -H ldap://ldap.lab.local -x -D "cn=admin,dc=lab,dc=local" -w 'LAB_PASSWORD' -f /labs/user.ldif

# Modify an entry.
ldapmodify -H ldap://ldap.lab.local -x -D "cn=admin,dc=lab,dc=local" -w 'LAB_PASSWORD' -f /labs/change.ldif

# Change a password.
ldappasswd -H ldap://ldap.lab.local -x -D "cn=admin,dc=lab,dc=local" -w 'LAB_PASSWORD' \
  -s 'NEW_SYNTHETIC_PASSWORD' "uid=labuser,ou=people,dc=lab,dc=local"
```

```text
Filter syntax examples:
(uid=labuser)
(&(objectClass=person)(mail=*lab.local*))
(|(uid=labuser)(uid=labadmin))
(!(objectClass=group))
```

The `-H` flag names the server. The `-x` flag selects a simple bind. `-D` supplies the bind DN. `-w` supplies the password. `-b` sets the base DN. `-s sub` searches the subtree. Filters use prefix notation with operators before operands.

## 6. Parameters explained

`-Z` requests StartTLS. `-ZZ` requires it. Use one of them when the server supports it. `ldapsearch` with `-LLL` produces LDIF output without comments. `-f` reads a file. `-a` controls alias handling.

A DN such as `uid=labuser,ou=people,dc=lab,dc=local` lists components from most specific to least specific. `dc` means domain component. `ou` means organisational unit. `cn` means common name.

LDAP filters can include wildcard `*` for substring matching. An attacker may inject filter syntax into a search field. Escape special characters or validate input before building a filter.

## 7. Practical examples in an authorized lab

### Example A: create a synthetic user

```text
LDIF file content:
dn: uid=labuser,ou=people,dc=lab,dc=local
objectClass: inetOrgPerson
uid: labuser
cn: Lab User
sn: User
mail: labuser@lab.local
```

Save this as `/labs/user.ldif` and add it with `ldapadd`. Use only synthetic names.

### Example B: search by attribute

1. Run a search for `(uid=labuser)`.
2. Confirm the entry appears.
3. Add `cn mail` to the command and confirm only those attributes appear.
4. Search with `(mail=*lab.local*)` and confirm substring behaviour.

### Example C: test encryption

1. Run a search without TLS and capture traffic in the lab.
2. Run the same search with `-ZZ`.
3. Confirm the second connection is protected.

## 8. Output format and interpretation

`ldapsearch` prints LDIF by default. Each entry begins with `dn:`. Attributes follow as `name: value` lines. With `-LLL` the output is clean LDIF. With plain output, comments and result codes appear.

A result code of 0 means success. Code 32 means no such object. Code 49 means invalid credentials. Code 50 means insufficient access. Read the code before changing the command.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `Can't contact LDAP server` | Host or port wrong | Check server and `-H` |
| `Invalid credentials` (49) | Wrong bind DN or password | Check `-D` and `-w` |
| `No such object` (32) | Wrong base DN | Check naming context |
| `Insufficient access` (50) | Bind lacks rights | Use an authorized bind DN |
| No search results | Filter too strict | Simplify the filter |
| TLS failure | Certificate not trusted | Trust the lab CA in the lab |

## 10. Troubleshooting

Test connectivity to the LDAP port first. Then run a simple base search with a known DN. Confirm bind credentials. Then expand the search scope and filter one step at a time.

If TLS fails, confirm the server name matches the certificate. Check the port: LDAP commonly uses 389 and LDAPS uses 636. StartTLS upgrades a plain connection.

## 11. Security considerations

- Use StartTLS or LDAPS in real systems.
- Disable anonymous binds where they are not needed.
- Use a dedicated service account with least privilege.
- Never place a password on the command line in production. Use `-W` or a secret file.
- Escape user input used in filters.
- Store LDIF files securely; they may contain personal data.

## 12. Limitations

LDAP is not a relational database. Complex joins do not apply. Schema rules restrict attributes. Performance depends on indexing. LDAP alone does not define authorization policy. Applications must interpret the data correctly.

## 13. A repeatable learning workflow

1. Create a small synthetic directory tree.
2. Add one user from an LDIF file.
3. Search by uid and by mail.
4. Modify one attribute and confirm the change.
5. Run a search over TLS.
6. Record result codes for one success and one failure.
7. Delete the test entry.

## 14. Comparison: LDAP and Active Directory

Active Directory is a directory service that uses LDAP among other protocols. LDAP is the protocol used to query it. Active Directory also uses Kerberos for authentication. See the Kerberos cheat sheet for that part.

## 15. Key terms

A DN identifies an entry. A filter selects entries. A bind authenticates a client. A base DN is the search starting point. An object class defines allowed attributes. An LDIF file contains directory data in text form.

Schema is a set of rules for entries. A referral points to another directory. StartTLS upgrades a plain connection. Use these terms in an identity note.

## 16. Study questions

Question: What does `-b` set? Answer: The base DN where the search starts.

Question: What is the difference between LDAP and LDAPS? Answer: LDAPS uses TLS from the start on a separate port. StartTLS upgrades a normal LDAP connection.

Question: How do you combine two conditions in a filter? Answer: Use `&` before them, as in `(&(a=1)(b=2))`.

Question: What does result code 49 mean? Answer: Invalid credentials.

Question: Why escape filter input? Answer: A user could add filter syntax and change the query meaning.

## 17. Summary

LDAP reads and writes directory entries through a tree of distinguished names. Learn DN structure, filters, and the main commands. Use TLS and least-privilege binds. Test with synthetic users in a lab and read result codes carefully. Keep LDIF files secure.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The LDAP topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to LDAP and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise LDAP. It keeps the exercise safe and repeatable.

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

The LDAP material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [RFC 4511: LDAP Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/Kerberos-Cheat-Sheet.md`.
