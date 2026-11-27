---
title: SQL Injection Prevention Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, sql-injection, secure-coding, owasp, web-security]
url: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
related_modules: ["07-Web-Security", "08-Penetration-Testing"]
---

# SQL Injection Prevention Cheat Sheet

> [!info]+ Key idea
>
> SQL injection happens when untrusted input changes a database query. The main defence is to keep code and data separate with parameterized queries. Never build SQL by joining user text into a statement.

## 1. Topic and purpose

A database query is code. When an application inserts user input directly into that code, the input can change meaning. This is SQL injection. It can read hidden data, bypass login checks, or change records.

The fix is not to filter dangerous words. The fix is structural. A parameterized query sends the SQL statement and the values separately. The database treats values as data, not code. This removes the root cause.

This cheat sheet shows safe patterns in several languages. It also explains supporting controls. Examples use synthetic data and a local lab database.

## 2. Background

SQL injection has been known for decades and still appears in reports. It persists because string building is easy to write. A developer may trust a value that came from a hidden field or a cookie. Any input can be hostile.

Frameworks reduce the risk but do not remove it. An Object Relational Mapping tool, shortened to ORM, builds queries for you. It can still be misused with raw fragments. Understanding the principle is essential.

> [!important]+ Primary rule
>
> Keep query code separate from query data. Use prepared statements or well-used ORM methods for every value.

## 3. Prerequisites

- A local database such as SQLite or PostgreSQL in a lab.
- A small application you control.
- Basic SQL knowledge. See the SQL cheat sheet and `07-Web-Security/`.
- A test tool such as SQLMap for verification in the lab only.

## 4. Main defences

| Defence | Strength | Notes |
|---|---|---|
| Parameterized queries | Strongest | Separates code from data |
| Stored procedures | Strong | Still unsafe if built with string concatenation |
| ORM with safe API | Strong | Avoid raw SQL fragments |
| Allow-list validation | Helpful | Limits input to known values |
| Escaping | Weak | Only as a last resort |
| Least privilege | Helpful | Limits damage if injection occurs |
| Web application firewall | Helpful | Detects some attempts, not a fix |

## 5. Unsafe and safe syntax

```python
# UNSAFE: string concatenation with user input.
sql = "SELECT id FROM users WHERE name = '" + user_name + "'"
cursor.execute(sql)

# SAFE: a parameter placeholder keeps data separate.
sql = "SELECT id FROM users WHERE name = ?"
cursor.execute(sql, (user_name,))
```

```javascript
// UNSAFE: template literal inserted into SQL.
const sql = `SELECT id FROM users WHERE name = '${userName}'`;

// SAFE: parameterised query with node-postgres.
const sql = 'SELECT id FROM users WHERE name = $1';
const result = await client.query(sql, [userName]);
```

```text
// SAFE: JDBC prepared statement.
String sql = "SELECT id FROM users WHERE name = ?";
PreparedStatement stmt = connection.prepareStatement(sql);
stmt.setString(1, userName);
ResultSet rs = stmt.executeQuery();
```

Placeholders differ by driver. Question marks are common in SQLite and JDBC. Dollar-numbered placeholders are common in PostgreSQL drivers. Named placeholders are common in other libraries. Follow the driver documentation.

## 6. Parameters and data flow

A parameterized query has two parts. The statement contains placeholders. The call supplies a list of values. The driver sends them over separate channels or escapes them safely. The database parses the statement before it sees the values.

For an `IN` clause, use one placeholder per item. Do not join items into a single string. For an identifier such as a column name, parameters do not work. Use an allow-list of known identifiers instead.

Stored procedures help when they use parameters. A procedure that concatenates input into a query is still vulnerable. Check the procedure body, not just the call site.

## 7. Practical examples in an authorized lab

### Example A: build a vulnerable lab endpoint

Create a lab page that concatenates input into SQL. Use a synthetic table with three rows. Confirm that a crafted input changes the result. Keep this page offline and isolated.

### Example B: fix the endpoint

Replace the concatenated query with a parameterized one. Repeat the crafted input. Confirm the result no longer changes. Compare the two code versions in your notes.

### Example C: verify with a tool

```bash
# Verify the fixed lab endpoint with a low-risk scan.
sqlmap -u "http://lab-app.local/user?id=1" --risk=1 --level=1 --batch
```

Run this only against your lab endpoint. A safe endpoint should not be reported as injectable. Keep the output for your study notes.

## 8. Output and verification

A successful fix produces the same result for normal input and an error or harmless string for crafted input. Check application logs. The query should appear with a placeholder or a safely escaped value.

A failure shows the original rows for an injected condition. If that happens, find the remaining concatenation. Search the code for string building near SQL keywords.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Parameter not substituted | Wrong placeholder style | Check driver syntax |
| Error on `IN` clause | One value used for a list | Use one placeholder per item |
| Injection still works | Another query is unsafe | Search all query sites |
| Identifier injection possible | Dynamic column name | Use an allow-list |
| Error after fix | Type mismatch | Convert input to the expected type |

## 10. Troubleshooting

Find every query that uses input. Search for concatenation and string formatting near SQL text. Replace each one. Then test with a crafted value. If a result still changes, another path remains.

Check framework logs for the actual SQL. Many frameworks log the statement and values separately. That confirms the parameter was used.

## 11. Security considerations

- Use least privilege for the application database account.
- Do not grant DDL rights to the application user.
- Validate types such as integers before binding.
- Use allow-lists for sort columns and directions.
- Keep database errors out of user-facing responses.
- Apply the same rules to stored procedures.

## 12. Limitations

Parameterized queries stop injection in the statement where they are used. They do not fix authorization flaws. A user may still read another user's row by changing an id. Parameterization does not protect against that. Add object-level authorization checks.

## 13. A repeatable learning workflow

1. Create a synthetic lab table.
2. Build a vulnerable query in a lab page.
3. Observe an injected result.
4. Rewrite the query with parameters.
5. Repeat the input and confirm no change.
6. Add an allow-list for a dynamic column.
7. Run a low-risk tool check in the lab.
8. Write the before and after code in your notes.

## 14. Comparison: escaping and parameters

Escaping adds special characters to input so the database treats it as data. It depends on the database and encoding. A mistake in one place can break the protection. Parameterization separates code from data at the protocol level. It is the recommended approach. Use escaping only when a driver offers no other option.

## 15. Key terms

A prepared statement is a SQL statement parsed before values are added. A placeholder is a marker for a value. Concatenation is joining strings. An allow-list is a set of approved values. An ORM maps objects to database rows.

Least privilege means granting only the rights needed. A stored procedure is a named routine in the database. A payload is crafted input used in a test. Use these terms in a secure code review.

## 16. Study questions

Question: Why does filtering words fail? Answer: SQL has many equivalent forms. An attacker can encode or rearrange input. Structural separation is reliable.

Question: Can parameters protect a column name? Answer: No. Use an allow-list of known column names.

Question: Are stored procedures always safe? Answer: No. A procedure that concatenates input is vulnerable.

Question: What does least privilege limit? Answer: It limits the damage if injection succeeds. It does not prevent injection.

Question: Why check authorization separately? Answer: A valid parameter can still point at another user's data. Injection and access control are different issues.

## 17. Summary

Prevent SQL injection by keeping code and data apart. Use parameterized queries for every value. Use allow-lists for identifiers. Add least privilege and authorization checks as supporting layers. Test in a lab by comparing vulnerable and fixed versions. Never rely on filtering alone.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The SQL Injection Prevention topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to SQL Injection Prevention and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise SQL Injection Prevention. It keeps the exercise safe and repeatable.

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

The SQL Injection Prevention material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## Output format

A safe query returns the same result for normal input and no extra rows for crafted input. Framework logs show the statement and the bound values separately. A tool check in the lab should report the parameter as not injectable. Record the before and after code in your notes.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/SQL-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/SQLMap-Cheat-Sheet.md`.
