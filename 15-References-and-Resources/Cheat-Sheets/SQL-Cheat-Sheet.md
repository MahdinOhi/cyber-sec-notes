---
title: SQL Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, sql, database, postgresql, queries]
url: https://www.postgresql.org/docs/current/
related_modules: ["07-Web-Security", "14-Practical-Labs-and-CTFs"]
---

# SQL Cheat Sheet

> [!info]+ Key idea
>
> SQL is the language for querying relational databases. Learn SELECT, joins, and transactions first. Keep user data out of query text with parameters.

## 1. Topic and purpose

Structured Query Language, shortened to SQL, reads and changes data in a relational database. Data is stored in tables with rows and columns. SQL describes what you want, not how to get it.

This cheat sheet covers common statements and a safe lab workflow with PostgreSQL. Examples use synthetic data only.

## 2. Prerequisites

- PostgreSQL installed locally or in a lab container.
- A database and a synthetic table.
- Basic command-line knowledge.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| Connect | `psql -d labdb -U labuser` | Open a database session |
| List databases | `\l` | Show databases in psql |
| List tables | `\dt` | Show tables in psql |
| Describe table | `\d tablename` | Show columns and indexes |
| Create table | `CREATE TABLE ...` | Define a new table |
| Insert | `INSERT INTO ...` | Add rows |
| Select | `SELECT ... FROM ...` | Read rows |
| Update | `UPDATE ... SET ... WHERE ...` | Change rows |
| Delete | `DELETE FROM ... WHERE ...` | Remove rows |
| Explain | `EXPLAIN SELECT ...` | Show query plan |

Backslash commands work inside psql. Check your PostgreSQL version documentation for exact behaviour.

## 4. Syntax basics

```sql
-- Create a synthetic table.
CREATE TABLE lab_users (
    id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    username TEXT NOT NULL UNIQUE,
    department TEXT NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE
);

-- Insert synthetic rows.
INSERT INTO lab_users (username, department) VALUES
    ('labuser1', 'lab'),
    ('labuser2', 'ops'),
    ('labuser3', 'lab');

-- Read rows with a condition.
SELECT id, username, department
FROM lab_users
WHERE active = TRUE
ORDER BY username;
```

```sql
-- Change one row.
UPDATE lab_users
SET department = 'sec'
WHERE username = 'labuser1';

-- Remove one row.
DELETE FROM lab_users
WHERE username = 'labuser3';
```

## 5. Parameters and clauses explained

`WHERE` filters rows. `ORDER BY` sorts them. `LIMIT` restricts the count. `GROUP BY` collects rows by a value. `HAVING` filters groups. `DISTINCT` removes duplicates.

A `JOIN` combines rows from two tables using a related column. An `INNER JOIN` returns matching rows. A `LEFT JOIN` keeps all rows from the left table.

```sql
-- Illustrative second table and join.
CREATE TABLE lab_sessions (
    id INTEGER PRIMARY KEY,
    username TEXT REFERENCES lab_users(username),
    action TEXT
);

SELECT u.username, s.action
FROM lab_users AS u
JOIN lab_sessions AS s ON s.username = u.username;
```

An aggregate function computes a summary. `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` are common.

```sql
SELECT department, COUNT(*) AS total
FROM lab_users
GROUP BY department;
```

## 6. Practical examples in an authorized lab

### Example A: create and query

1. Connect to a lab database.
2. Create the `lab_users` table.
3. Insert the synthetic rows.
4. Run a SELECT with a WHERE clause.
5. Record the row count.

### Example B: use a transaction

```sql
BEGIN;
UPDATE lab_users SET active = FALSE WHERE username = 'labuser2';
SELECT username, active FROM lab_users WHERE username = 'labuser2';
ROLLBACK;
SELECT username, active FROM lab_users WHERE username = 'labuser2';
```

`BEGIN` starts a transaction. `ROLLBACK` undoes it. `COMMIT` makes changes permanent. Use transactions for related changes.

### Example C: inspect a plan

```sql
EXPLAIN SELECT * FROM lab_users WHERE department = 'lab';
```

An index on `department` may change the plan. Create one in the lab and compare.

## 7. Output format and interpretation

psql prints results as an aligned table. It shows column names and a row count. `EXPLAIN` prints a tree of operations with estimated costs.

A constraint violation names the constraint. A syntax error names the position. Read the first error line.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Relation does not exist | Wrong table name or schema | Check `\dt` output |
| Duplicate key violation | Unique constraint | Use a different value |
| Syntax error near | Missing comma or quote | Read the reported position |
| Permission denied | Insufficient rights | Grant rights in the lab |
| Foreign key violation | Referenced value missing | Insert parent first |

## 9. Troubleshooting

Confirm the table exists. Confirm column names with `\d`. Check data types in conditions. Text values need quotes. Numbers do not.

For unexpected empty results, remove conditions one at a time. For slow queries, use `EXPLAIN` and check indexes.

## 10. Security considerations

- Use parameterized queries in application code.
- Use least-privilege database accounts.
- Do not grant DDL rights to applications.
- Keep database errors out of user responses.
- Back up the lab database before changes.
- Never use real personal data in exercises.

## 11. Limitations

SQL syntax differs between products. PostgreSQL, MySQL, and SQL Server have variations. Check the documentation for your system. SQL does not validate business meaning.

## 12. A repeatable learning workflow

1. Create a lab database.
2. Create a synthetic table.
3. Insert three rows.
4. Practice SELECT, UPDATE, and DELETE.
5. Join with a second table.
6. Use a transaction and roll it back.
7. Compare a query plan before and after an index.

## 13. Key terms

A table holds rows and columns. A row is one record. A primary key identifies a row uniquely. A foreign key references another table. A constraint enforces a rule.

A transaction groups changes. A join combines tables. An index speeds lookups. Use these terms in a database note.

## 14. Study questions

Question: What does WHERE do? Answer: It filters rows before the result is returned.

Question: What is a primary key? Answer: A column that uniquely identifies each row.

Question: Why use a transaction? Answer: Related changes succeed or fail together.

Question: What does JOIN do? Answer: It combines rows from tables using a related column.

Question: Why parameterize queries? Answer: It keeps user input out of SQL code.

## 15. Summary

SQL reads and changes relational data. Start with SELECT, WHERE, JOIN, and transactions. Use a lab database with synthetic rows. Use `EXPLAIN` to understand plans. In applications, always parameterize queries and grant least privilege.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The SQL topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to SQL and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise SQL. It keeps the exercise safe and repeatable.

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

The SQL material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## 23. Final practice notes

Keep a short record of each SQL exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## 24. Closing reminder

Practice with small inputs and check every result by hand. Growth in skill comes from explaining why a command works, not from memorising its spelling. Return to the official references whenever a detail is uncertain.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/) — PostgreSQL Global Development Group. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/SQL-Injection-Prevention-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/Python-Cheat-Sheet.md`.
